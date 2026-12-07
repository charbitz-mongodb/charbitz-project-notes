# Mothra Webhook Queue Backend

* Caroline Harbitz

Date: 2026-12-07
Context: [DEVPROD-48378](https://jira.mongodb.org/browse/DEVPROD-48378) (work item 2, cost comparison). Open blockers: [mothra-webhook-queue-blockers-2026-12-07.md](mothra-webhook-queue-blockers-2026-12-07.md). Evidence for each fact: [Appendix](#appendix-evidence).

## Summary

Mothra finishes processing each Jira webhook before Mothra sends its HTTP response to Jira, so a slow handler makes Jira time out and drop events, as it did for VULN tickets on 2026-11-14. We add a queue: Mothra saves each event to a new collection in the Atlas database it already uses, sends its response to Jira at once, and processes the event afterwards. Atlas needs no new infrastructure, no help from another team and no extra cost. SQS would need an AWS account that another team controls, and Redis would be a new service for the team to run. The first release queues Jira link webhooks, which contain only ids, so the queue stores no ticket text and needs no new security review. We then measure the other webhook routes. If they come close to the 20 s limit, we give Mothra more workers, and we queue issue webhooks only if the issue handler itself is slow.

## Background

Mothra processes each webhook before it responds:

* 2 pods, 1 worker each
* Jira stops waiting after 20 s
* After repeated failures, Jira skips the webhook for a period and does not resend the skipped events
* 2026-11-14: Mothra missed `created` webhooks for VULN tickets ([summary](mothra-dropped-data-2026-11-14-summary.md))

DEVPROD-48378 adds a queue: the web tier stores each event and responds at once, and a worker processes the stored events. The 2026-11-30 discussion suggested SQS or RQ with Redis. The ticket asks for the setup and maintenance cost of each option before we choose. It also requires tests for the case where the queue is unavailable, and alerts on waiting events, wait time and failed events.

What we have today:

* Webhook dedup already uses Atlas: `mothra_ops` on Cluster0, a dedicated M10 with 10 GB included in its price.
* Cluster0 is encrypted at rest. A Mana group controls read access, and sign-in uses Okta with MFA.
* Mothra's only AWS account is the Backstage account. Another team controls it, and Backstage is being deprecated.
* Kanopy has no managed Redis.

Constraints:

* Mothra's data is classified Confidential, with MSI (VULN data) and CI (HELP data).
* MongoDB policy: "If you don't need it, don't collect it." Standalone ids are Internal Use Only. Confidential data needs entitlement reviews, documented controls, logged access and a defined retention period.
* A full Jira issue payload can hold customer data, for example a log pasted into a HELP comment. That makes it Highly Confidential, which also needs a CISO risk assessment and per-person access approval. A security review of new storage for this data takes a long time.
* Jira link payloads contain only ids and link type names (114,389 events in 30 days).
* For issue events, Jira Data Center cannot return one changelog entry by id, so a queued issue event must keep the changelog values the handlers use. Some of those values are employee names, which are MSI.
* The GitHub `push`, Aha and Monday handlers read payload content that no API returns later.
* Each pod runs one sync worker, so a handler that stays in the request still blocks the requests behind it, including the step that queues a link event.
* Money does not decide this choice: every option costs little.

## Problem

We must choose where queued webhook events are stored and what each stored event contains. The choice decides what the team sets up before the work starts, what it operates after it ships, and which classification rules apply.

## Decision evaluation criteria

Ranked in priority order:

1. **Mandatory: no event loss when the queue is unavailable.**
2. **Mandatory: stored data meets its classification's handling requirements.**
3. Setup needs no access or approval from another team.
4. Low maintenance: no new stateful service to patch, back up or page on.
5. The on-call can inspect, drain and reprocess events with existing access.
6. Queue features come built in: retries, dead-letter handling, per-issue ordering.
7. Low infrastructure cost.

## Solutions

### Option 1: Atlas collection, link events first

The web tier writes each `/jira/link` event to a new collection in `mothra_ops`, exactly as it arrives, and returns 202. A worker processes the stored events with the existing link handler. The records hold only ids and link type names, which are Internal Use Only, the same class as the dedup keys already in `mothra_ops`. So the queue stores no ticket text, needs no allowlist and no Jira fetch, and adds no new classification.

The work then goes in three steps. First, we measure the time per request for `/jira/issue`, `/github/`, `/aha/` and `/monday/`; Mothra already records it. Second, if any of those routes comes close to 20 s, we raise Mothra's worker or thread count, which is a configuration change and adds no storage. Third, we queue issue events only if the issue handler itself is slow. An issue record would keep the issue key, the event type and the changed field names, with old and new values only for structured fields such as status and labels. The worker would fetch the issue's current fields from Jira. That record holds employee names from assignee changes, which are MSI, so this step needs documented controls and retention periods.

This option needs no new secret, account or access. The team writes the queue logic itself (claim, retry, failed status, metrics) and needs a real MongoDB in CI to test it. Human access to the database is read-only, so reprocessing needs a script or an admin route.

### Option 1b: Atlas collection, encrypted full payloads (not pursued)

This option stores the full payload of every webhook, encrypted by the app with client-side field-level encryption. The handlers run unchanged, replay is exact, and GitHub, Aha and Monday can use the queue too.

We do not pursue it. A full payload can hold customer data, so it must meet the Highly Confidential requirements. Four are not met today, and each needs another team: entitlement-review scope for the Mana group, the Secure Internal Deployment Standards, a CISO risk assessment, and per-person access approval. That review takes a long time. The sources it would add are low volume (Monday had 21 events in 30 days) and did not cause the incidents, and more workers protect the other routes without storing anything. It also goes against "If you don't need it, don't collect it". We would reconsider it only if a GitHub, Aha or Monday handler is measured near 20 s and more workers do not fix it.

### Option 2: SQS

SQS gives retries, dead-letter queues and per-issue ordering without code from the team, and costs \$0.40 to \$0.50 per million requests. The queue must live in an AWS account. Mothra's only account belongs to Backstage, which another team controls and which is being deprecated, so this option needs that team's IAM changes or a new AWS account. It also adds AWS to the webhook path, and its queue metrics are in CloudWatch, outside Mothra's Prometheus and Splunk alerts.

### Option 3: RQ with Redis

RQ gives retries and a failed-job registry. Kanopy has no managed Redis, so the team runs Redis itself: a pod with a persistent volume, a password secret, memory limits and image patching. That is a new stateful service and a new point of failure on the webhook path, with the highest maintenance cost of the options.

## Evaluation

| Criterion | 1: Atlas, links first | 1b: Atlas, encrypted payloads | 2: SQS | 3: RQ/Redis |
|-|-|-|-|-|
| 1. No loss when unavailable | Yes | Yes | Yes; adds AWS to the path | Yes; adds a Redis pod |
| 2. Meets handling requirements | Yes: link records are Internal Use; issue records need documented controls | Not yet: 4 items need other teams | Yes | Not checked |
| 3. No other team needed | Yes | No | No: AWS account | Yes |
| 4. Maintenance | None beyond today | Key rotation, audit review | Low; account risk | High |
| 5. On-call with existing access | Read yes; reprocess by script | Read ids only; reprocess by script | Needs AWS console | Needs `kubectl exec` |
| 6. Built-in queue features | No | No | Yes | Partly |
| 7. Infrastructure cost | None extra | Auditing adds 10% to the project's cluster cost | \$0.40–\$0.50 per million requests | Not priced |
| Sources in the first release | Jira links | All | Not assessed | Not assessed |

## Conclusion

We use Option 1 and start with Jira link events. It is the only option that meets both mandatory criteria and needs no other team. Link records hold only ids, so the queue stores nothing more sensitive than Mothra already stores, and no new security review is needed. It adds no dependency to the webhook path, because dedup already uses the same cluster. Compared with SQS, we write the retry and failure handling ourselves, which is small for one worker.

The recommendation moved away from the 2026-11-30 discussion for two reasons found after it. SQS needs an AWS account that Mothra does not control and that is being deprecated. RQ needs a Redis service that the team would have to operate.

We do not pursue Option 1b. Storing full payloads would start a long security review, for sources that are low volume and did not cause the incidents.

The risk of link-first is that the other routes still run in the request on one worker per pod. A slow issue, GitHub or Aha handler can still delay the requests behind it past 20 s, and the ticket's "Done when" (no 20 s timeouts for 30 days) would fail. We manage it in order: measure those routes, add workers if they come close to 20 s, and queue issue events if the issue handler itself is slow. The entitlement-review gap for the Mana group applies to the data Mothra stores today, so it gets its own ticket now. If Mothra later needs several workers with per-issue ordering, SQS becomes the better fit, so the enqueue call sits behind one function.

## Appendix: evidence

Mothra and Atlas (checked 2026-12-03 to 2026-12-07):

* All webhook routes go through `_dispatch_with_dedup` in `mothra/app.py`. Dedup is `mothra_ops.webhook_dedup`, with a 48 h TTL, and fails open when Atlas is unreachable (`services/webhook_dedup.py`). The service user inserts and creates indexes there on every webhook. On 2026-12-04 the collection held 46K documents (3.13 MB) of keys and hashes.
* Cluster0: dedicated M10, 2 GB RAM, 10 GB storage included, from \$0.08/hr, auto-scaling M10 to M20. Encrypted at rest by default; no customer-managed keys (Atlas UI, 2026-12-07).
* Access: a [Mana group](https://mana.corp.mongodb.com/resources/67325ff252ad435b45172176). Atlas UI data roles apply to the whole project, so every member can read every collection in Data Explorer. The org signs in through Okta with MFA. The group is probably not in entitlement-review scope (not confirmed). Database auditing can be turned on for one collection on an M10. Its settings apply to every cluster in the project, and it adds 10% to the hourly cost of the project's dedicated clusters ([Atlas database auditing](https://www.mongodb.com/docs/atlas/database-auditing/), [Atlas additional services](https://www.mongodb.com/docs/atlas/billing/additional-services/)). Not checked: whether explicit field-level encryption needs anything from Atlas on an M10.
* Tests fake the dedup collection with `MagicMock` (`tests/test_webhook_dedup.py`).
* Every route records `mothra_http_request_duration_seconds` (`mothra/app.py:399`), and the Aha, Jira and Monday routes also have their own histograms. The metric measures time inside Flask only, not the time a request waits behind the busy worker, so it is lower than the time Jira waits.
* Production runs gunicorn with `--workers=1` (sync) on 2 replicas (`environments/production.yml`).

AWS and Kanopy:

* The only AWS use is SES. The IRSA roles `kanopy-prod-irsa-ses` and `kanopy-staging-irsa-ses` are in account `156041409820`, the "Backstage" account ([ENTSEC-164](https://jira.mongodb.org/browse/ENTSEC-164)). The `devprod-infrastructure-team` Okta group controls access to it, and Backstage is being deprecated (DEVPROD-45721).
* Kanopy IRSA maps to an IAM role "in your team's AWS account" ([Kanopy IRSA docs](https://kanopy.corp.mongodb.com/docs/security/workload_identity/irsa/)).
* Kanopy has no managed Redis. A namespace can run its own database pod with EBS volumes ([self-managed ServiceCatalogEntry](https://kanopy.corp.mongodb.com/docs/ingress/service_catalog/self_managed/), [Kanopy storage](https://kanopy.corp.mongodb.com/docs/production/storage/)).
* The `web-app` chart can run the worker as a second release from the same image (10gen/helm-charts `charts/web-app/README.md`). Every option needs it.
* SQS prices: \$0.40 per million standard and \$0.50 per million FIFO requests in us-east-1; each 64 KB of payload is one request; 1 million free requests per month per account (AWS price list, 2026-11-25).

Policy:

* Mothra's classification: Confidential, MI/MSI/CI (`environments/production.yml`, `security:`).
* ISQMS v7.0, Annex A table 1: "Standalone IDs: Account/cluster IDs, support case IDs etc., without being linked to any customer/customer sensitive information" are Internal Use Only, and so are employee work email addresses. Customer system data, support metadata and PII that customers give MongoDB are Confidential. Customer data such as logs, and PII of our customers' consumers, are Highly Confidential.
* ISQMS v7.0, Annex A table 3: Confidential needs MongoDB-only access, entitlement reviews and secure disposal. Highly Confidential adds MFA, logged and monitored access, and required encryption. Section 7: an application that stores CSI or MSI must follow the Secure Internal Deployment Standards. That page was not readable on 2026-12-07.
* [Information Classification and Handling Procedure v6.0](https://drive.google.com/file/d/11K1BCl6_lhXZTXX92PZXGqC8wHY1z_ge/view): "If you don't need it, don't collect it" and entitlement reviews for every system with non-public information (section 3). Documented controls, logged access, and a CISO risk assessment for Highly Confidential (section 4.2). Customer Information generally falls under Highly Confidential, with per-person access approval (section 5). Systems with CSI or MSI need integrity and audit controls, AES-128 or stronger at rest, and retention controls (section 6). No indefinite retention; temporary customer data is wiped within 180 days (section 7). We have not read the logging and monitoring policy, so whether Okta sign-in logs meet "logged access" is open.
* [Information Asset Management Policy v7.0](https://drive.google.com/file/d/1hWn5nxWZo_xMCeImF4kbkYS8XgM2-pmJ/view), table 1: employee names, email addresses and telephone numbers are MSI.

HELP and VULN fields (Jira, 2026-12-07; JQL `is not EMPTY` counts on 17 customer and contact fields; no ticket content read):

* VULN: none of the 17 fields is set.
* HELP: only "Customer Name" is set, on 34,925 of 103,678 issues. The one value read is a company name. HELP summaries name customer clusters and Atlas project IDs.
* Not checked: free text, the "Organizations" field, and each Mothra webhook's JQL filter.
* Jira webhook payloads carry the names and email addresses of the employees on the issue (Atlassian webhook docs; no Mothra sample checked).

Jira Data Center changelog (jira.mongodb.org 11.3.14, read-only checks, 2026-12-07):

* `expand=changelog` returns the full history and ignores `startAt` and `maxResults` ([DC REST 9.17.0](https://docs.atlassian.com/software/jira/docs/api/REST/9.17.0/)). `fields=none` makes the response small, but the server still builds the full history.
* There is no changelog endpoint and no lookup by id. The request for one, [JRASERVER-59998](https://jira.atlassian.com/browse/JRASERVER-59998), has been open since 2016.
* [JRASERVER-79125](https://jira.atlassian.com/browse/JRASERVER-79125), fixed in 11.3.0, limits changelog items in webhook payloads. One real 11.3 webhook will confirm the handlers still get what they need.
* Handlers read field names only for `description` and `summary`, and old and new values for structured fields such as status, labels and assignee. The allowlist is not final; the [blockers notes](mothra-webhook-queue-blockers-2026-12-07.md) list the missing fields.

Other webhook handlers (code at `origin/main`, 2026-12-07):

* GitHub `pull_request` fetches the PR again. GitHub `push` reads commit messages and changed paths from the payload only.
* Aha reads old and new values from `changes[]`, removed values on destroy events, contributor names, and idea descriptions. Mothra has no Aha audits client.
* Monday reads `previousValue.url` on unlink, and `delete_pulse` refers to an item that no longer exists.

Mothra's logs (Splunk, `index=dbeng-pm-prod sourcetype="kube:container:mothra"`, 30 days to 2026-12-07):

* Only the `/jira/link` line (`mothra/app.py:270`) and the Monday line (`mothra/app.py:315`) carry payload data.
* `/jira/link`: 114,389 events, all with the same 15 keys: ids, link type names and flags. No user and no issue content.
* Monday: 21 events. Ids plus item names, titles, link text, label text and a project scope value. No names or email addresses.
* The Jira issue and version routes do not log payloads.
