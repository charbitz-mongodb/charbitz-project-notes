# Mothra Webhook Queue Backend

* Caroline Harbitz

Date: 2026-12-07
Context: [DEVPROD-48378](https://jira.mongodb.org/browse/DEVPROD-48378) (work item 2, cost comparison). Open blockers: [mothra-webhook-queue-blockers-2026-12-07.md](mothra-webhook-queue-blockers-2026-12-07.md). Evidence for each fact: [Appendix](#appendix-evidence).

## Summary

Mothra finishes processing each Jira webhook before Mothra sends its HTTP response to Jira, so a slow handler makes Jira time out and drop events, as it did for VULN tickets on 2026-11-14. We add a queue: Mothra saves each event to a new collection in the Atlas database it already uses, sends its response to Jira at once, and processes the event afterwards. Atlas needs no new infrastructure, no help from another team and no extra cost. SQS would need an AWS account that another team controls, and Redis would be a new service for the team to run. The queue does not store ticket text: it keeps ids and the fields Mothra needs, and looks up the rest in Jira when it processes the event. The first release covers Jira webhooks; GitHub, Aha and Monday come later.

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
* MongoDB policy: "If you don't need it, don't collect it." Confidential data needs entitlement reviews, documented controls, logged access and a defined retention period.
* A full Jira payload can hold customer data, for example a log pasted into a HELP comment. That makes it Highly Confidential, which also needs a CISO risk assessment and per-person access approval.
* Jira Data Center cannot return one changelog entry by id, so the queue must keep the changelog data the handlers use.
* The GitHub `push`, Aha and Monday handlers read payload content that no API returns later.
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

### Option 1: Atlas collection, ids and structured changelog values

The web tier writes an event record to a new collection in `mothra_ops` and returns 202. Link events are stored as they arrive, because they contain only ids. Issue events keep the issue key, the event type and the changelog items. For each changed field the record keeps the field name, and it keeps the old and new values only for structured fields such as status, labels and assignee. Free-text fields such as description are recorded as changed, with no text. The worker fetches the issue's current fields from Jira, rebuilds the event, and calls the existing handlers unchanged.

This option needs no new secret, account or access. The team writes the queue logic itself (claim, retry, failed status, metrics) and needs a real MongoDB in CI to test it. The costs are one Jira call per event in the worker, an allowlist of structured fields that must stay in step with the handlers, and issue fields that can be newer than the event. The record still holds employee names (assignee values), which are MSI, so the team documents its controls and retention periods before it ships. Human access to the database is read-only, so reprocessing needs a script or an admin route.

### Option 1b: Atlas collection, encrypted full payloads

This option uses the same collection and logic as Option 1, but stores the full payload, encrypted by the app with client-side field-level encryption. People who read the collection see ciphertext. The worker decrypts the payload and calls the handlers unchanged, so there is no Jira fetch and no allowlist, replay is exact, and GitHub, Aha and Monday can use the queue too.

A full payload can hold customer data, so this option must meet the Highly Confidential requirements. Four are not met today, and each needs another team: the Mana group must be in entitlement-review scope, the Secure Internal Deployment Standards must be read, the CISO team must do a risk assessment, and each person's access needs approval. Setup also adds an encryption library, a key secret per environment, and key rotation.

### Option 2: SQS

SQS gives retries, dead-letter queues and per-issue ordering without code from the team, and costs \$0.40 to \$0.50 per million requests. The queue must live in an AWS account. Mothra's only account belongs to Backstage, which another team controls and which is being deprecated, so this option needs that team's IAM changes or a new AWS account. It also adds AWS to the webhook path, and its queue metrics are in CloudWatch, outside Mothra's Prometheus and Splunk alerts.

### Option 3: RQ with Redis

RQ gives retries and a failed-job registry. Kanopy has no managed Redis, so the team runs Redis itself: a pod with a persistent volume, a password secret, memory limits and image patching. That is a new stateful service and a new point of failure on the webhook path, with the highest maintenance cost of the options.

## Evaluation

| Criterion | 1: Atlas, ids | 1b: Atlas, encrypted payloads | 2: SQS | 3: RQ/Redis |
|-|-|-|-|-|
| 1. No loss when unavailable | Yes | Yes | Yes; adds AWS to the path | Yes; adds a Redis pod |
| 2. Meets handling requirements | Yes, with documented controls and retention | Not yet: 4 items need other teams | Yes | Not checked |
| 3. No other team needed | Yes | No | No: AWS account | Yes |
| 4. Maintenance | None beyond today | Key rotation, audit review | Low; account risk | High |
| 5. On-call with existing access | Read yes; reprocess by script | Read ids only; reprocess by script | Needs AWS console | Needs `kubectl exec` |
| 6. Built-in queue features | No | No | Yes | Partly |
| 7. Infrastructure cost | None extra | Auditing adds 10% to the project's cluster cost | \$0.40–\$0.50 per million requests | Not priced |
| Sources in the first release | Jira | All | Not assessed | Not assessed |

## Conclusion

We use Option 1 for Jira. It is the only option that meets both mandatory criteria and needs no other team. It adds no dependency to the webhook path, because dedup already uses the same cluster. It also follows the policy rule not to collect what we do not need: Mothra keeps no ticket text. Compared with SQS, we write the retry and failure handling ourselves, which is small for one worker.

The recommendation moved away from the 2026-11-30 discussion for two reasons found after it. SQS needs an AWS account that Mothra does not control and that is being deprecated. RQ needs a Redis service that the team would have to operate.

Option 1b is the later plan for GitHub `push`, Aha and Monday, whose handlers need payload content that no API returns later. It waits on four items from other teams. One of them, the entitlement reviews, is also a gap for the data Mothra stores today, so it gets its own ticket now.

The risks and how we manage them are as follows. If a handler starts to read a changelog value outside the allowlist, it gets nothing, so a test compares the allowlist with what the handlers read. A slow Jira fetch delays only the worker, and the wait-time alert shows it. A deleted issue cannot be fetched, so its record keeps the ids the handler needs. If Mothra later needs several workers with per-issue ordering, SQS becomes the better fit, so the enqueue call sits behind one function.

## Appendix: evidence

Mothra and Atlas (checked 2026-12-03 to 2026-12-07):

* All webhook routes go through `_dispatch_with_dedup` in `mothra/app.py`. Dedup is `mothra_ops.webhook_dedup`, with a 48 h TTL, and fails open when Atlas is unreachable (`services/webhook_dedup.py`). The service user inserts and creates indexes there on every webhook. On 2026-12-04 the collection held 46K documents (3.13 MB) of keys and hashes.
* Cluster0: dedicated M10, 2 GB RAM, 10 GB storage included, from \$0.08/hr, auto-scaling M10 to M20. Encrypted at rest by default; no customer-managed keys (Atlas UI, 2026-12-07).
* Access: a [Mana group](https://mana.corp.mongodb.com/resources/67325ff252ad435b45172176). Atlas UI data roles apply to the whole project, so every member can read every collection in Data Explorer. The org signs in through Okta with MFA. The group is probably not in entitlement-review scope (not confirmed). Database auditing can be turned on for one collection on an M10. Its settings apply to every cluster in the project, and it adds 10% to the hourly cost of the project's dedicated clusters ([Atlas database auditing](https://www.mongodb.com/docs/atlas/database-auditing/), [Atlas additional services](https://www.mongodb.com/docs/atlas/billing/additional-services/)). Not checked: whether explicit field-level encryption needs anything from Atlas on an M10.
* Tests fake the dedup collection with `MagicMock` (`tests/test_webhook_dedup.py`).

AWS and Kanopy:

* The only AWS use is SES. The IRSA roles `kanopy-prod-irsa-ses` and `kanopy-staging-irsa-ses` are in account `156041409820`, the "Backstage" account ([ENTSEC-164](https://jira.mongodb.org/browse/ENTSEC-164)). The `devprod-infrastructure-team` Okta group controls access to it, and Backstage is being deprecated (DEVPROD-45721).
* Kanopy IRSA maps to an IAM role "in your team's AWS account" ([Kanopy IRSA docs](https://kanopy.corp.mongodb.com/docs/security/workload_identity/irsa/)).
* Kanopy has no managed Redis. A namespace can run its own database pod with EBS volumes ([self-managed ServiceCatalogEntry](https://kanopy.corp.mongodb.com/docs/ingress/service_catalog/self_managed/), [Kanopy storage](https://kanopy.corp.mongodb.com/docs/production/storage/)).
* The `web-app` chart can run the worker as a second release from the same image (10gen/helm-charts `charts/web-app/README.md`). Every option needs it.
* SQS prices: \$0.40 per million standard and \$0.50 per million FIFO requests in us-east-1; each 64 KB of payload is one request; 1 million free requests per month per account (AWS price list, 2026-11-25).

Policy:

* Mothra's classification: Confidential, MI/MSI/CI (`environments/production.yml`, `security:`).
* ISQMS v7.0, Annex A table 1: employee work email addresses are Internal Use Only. Customer system data, support metadata and PII that customers give MongoDB are Confidential. Customer data such as logs, and PII of our customers' consumers, are Highly Confidential.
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
