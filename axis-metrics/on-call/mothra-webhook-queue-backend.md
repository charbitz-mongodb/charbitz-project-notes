# Mothra Webhook Queue Backend

* Caroline Harbitz

Date: 2026-12-07
Context: [DEVPROD-48378](https://jira.mongodb.org/browse/DEVPROD-48378) (work item 2, cost comparison)

## Summary

Mothra's webhook queue uses a new collection in the Atlas database that already holds webhook dedup (`mothra_ops` on `cluster0.ltena.mongodb.net`). It needs no new infrastructure, secret, access request or AWS account, and an Atlas outage falls back to processing in the request, as Mothra does today. The queue stores event keys, ids and the structured parts of the Jira changelog, not payloads, and the worker fetches each issue's current fields again from Jira. The first release queues Jira webhooks only.

## Background

Mothra processes each webhook before it responds:

* 2 pods, 1 sync gunicorn worker each (`environments/production.yml`)
* Jira stops waiting after 20 s
* After repeated failures, Jira skips the webhook for a period
* Jira does not resend skipped events
* 2026-11-14: missed `created` webhooks for VULN tickets ([summary](mothra-dropped-data-2026-11-14-summary.md))

DEVPROD-48378 adds a queue: the web tier stores each event and responds at once, and a worker processes the stored events. The 2026-11-30 discussion suggested SQS, or RQ with Redis in Kanopy. Before the backend is chosen, the ticket asks for the cost of each option for setup (effort, infrastructure config, secrets, access) and maintenance (infrastructure cost, upkeep).

What Mothra has today (checked 2026-12-03 to 2026-12-07):

* All webhook routes go through `_dispatch_with_dedup` in `mothra/app.py`.
* Dedup is a pymongo collection, `mothra_ops.webhook_dedup`, with a 48 h TTL. It reaches Atlas through `AtlasService.tpm_org_client` and fails open when Atlas is unreachable (`services/webhook_dedup.py`).
* Mothra's service user already inserts into `mothra_ops` and creates indexes there on every webhook.
* On 2026-12-04, the Atlas UI showed `webhook_dedup` with 46K documents (3.13 MB). Dedup stores only keys and hashes, not payloads.
* Cluster0 is a dedicated M10 cluster: 2 GB RAM, 10 GB storage included in the base price, from \$0.08/hr, compute auto-scaling from M10 to M20 (Atlas UI, 2026-12-07).
* Atlas encrypts all cluster storage and backups at rest by default. Cluster0 does not use customer-managed keys ("Manage your own encryption keys" is off, Atlas UI, 2026-12-07).
* A Mana group controls access to `mothra_ops` ([Mana resource](https://mana.corp.mongodb.com/resources/67325ff252ad435b45172176)). Atlas UI data roles apply to the whole project, so every member of the group can read every collection in `mothra_ops` in Data Explorer.
* The Atlas org signs in through Okta federation with MFA.
* The Mana group is probably not in the scope of a user entitlement review (UER). This is not confirmed.
* Atlas database auditing can be turned on for one collection on an M10 cluster.
* `boto3` is a dependency. The only AWS use is SES: the IRSA roles `kanopy-prod-irsa-ses` and `kanopy-staging-irsa-ses` assume `ses-delegate-axis-mothra` (`services/aws/ses.py`).
* Those roles are in AWS account `156041409820`, the "Backstage" account. Its team email is devprod-devex@mongodb.com ([ENTSEC-164](https://jira.mongodb.org/browse/ENTSEC-164)), and the `devprod-infrastructure-team` Okta group controls access to it (devprod-idp TechDocs, "AWS"). Backstage is being deprecated (DEVPROD-45721).
* Mothra has no Redis.
* Tests fake the dedup collection with `MagicMock` (`tests/test_webhook_dedup.py`). There is no mongomock, moto or fakeredis.

What the platforms offer:

* Kanopy IRSA maps a service account to an IAM role "in your team's AWS account" ([Kanopy IRSA docs](https://kanopy.corp.mongodb.com/docs/security/workload_identity/irsa/)).
* Kanopy has no managed Redis. A namespace can run its own database pod, for example "pgsql/redis" ([self-managed ServiceCatalogEntry](https://kanopy.corp.mongodb.com/docs/ingress/service_catalog/self_managed/)), with EBS volumes through the web-app chart's `persistence` values ([Kanopy storage](https://kanopy.corp.mongodb.com/docs/production/storage/)).
* The `web-app` chart can run a second release from the same image with its own `command` and no HTTP probes (10gen/helm-charts `charts/web-app/README.md`). Every option needs this worker release, so its cost is the same for each option and is left out below.

Constraints:

* The app's data is Confidential, with designations MI, MSI and CI (`environments/production.yml`, `security:`). A queue that stores full payloads stores VULN and HELP data at rest.
* ISQMS v7.0, Annex A table 1:
  * Employee work email addresses are Internal Use Only.
  * Data about customer systems, support metadata, and PII that customers give MongoDB to provide services are Confidential.
  * Customer data such as logs, and PII of our customers' consumers, are Highly Confidential.
* ISQMS v7.0, Annex A table 3:
  * Confidential needs MongoDB-only access for authorized users, UERs, and secure disposal. Encryption at rest and in transit is recommended.
  * Highly Confidential also needs MFA, access that is logged and monitored, and encryption at rest and in transit.
* An application that stores CSI or MSI must follow the Secure Internal Deployment Standards (ISQMS section 7). We have not read them: the policy page was not readable on 2026-12-07.
* [Information Classification and Handling Procedure v6.0](https://drive.google.com/file/d/11K1BCl6_lhXZTXX92PZXGqC8wHY1z_ge/view):
  * "If you don't need it, don't collect it" (section 3).
  * Every system with non-public information must have periodic entitlement reviews (section 3).
  * An application that stores Confidential or Highly Confidential information must document its controls. Access to that information must be logged under the logging and monitoring policy (section 4.2).
  * An application that uses Highly Confidential information must have a CISO risk assessment (section 4.2).
  * Customer Information in general falls under the Highly Confidential requirements. Each named employee's access needs a ticket or a prior approval from Senior Management (section 5).
  * A system that stores CSI or MSI needs integrity controls, audit controls that identify who signed in, encryption at rest with AES-128 or stronger, and retention controls for data that is processed only for a short time (section 6).
  * Confidential and Highly Confidential information must not be kept indefinitely. Each type needs a defined retention period, and temporary customer information is wiped within 180 days (section 7).
* [Information Asset Management Policy v7.0](https://drive.google.com/file/d/1hWn5nxWZo_xMCeImF4kbkYS8XgM2-pmJ/view), table 1: employee names, email addresses and telephone numbers are MSI.
* Blockers for this work are tracked in [mothra-webhook-queue-blockers-2026-12-07.md](mothra-webhook-queue-blockers-2026-12-07.md).
* Monetary cost does not decide this choice. Cluster0's 10 GB is included in the M10 price, and the queue is not expected to come near it.

What the HELP and VULN payloads hold (Jira, 2026-12-07). We checked 17 custom fields for customer and contact data (for example Customer, Customer Name, Contact Email, Phone, Atlas Org ID, Atlas Hostnames, PII) with JQL `is not EMPTY` counts. We did not read ticket content.

* VULN: none of the 17 fields is set on any issue.
* HELP: only "Customer Name" (`customfield_14353`) is set, on 34,925 of 103,678 issues. The one value we read is a company name, not a person.
* HELP summaries name customer clusters and Atlas project IDs (25 most recent summaries).
* "Organizations" (`customfield_15851`) could not be checked: JQL does not support `is not EMPTY` on it.
* Not checked: free text (description, comments, environment), and which projects each Mothra webhook's JQL filter sends.
* Jira webhook payloads also carry the names and email addresses of the employees who changed, reported or are assigned to the issue (Atlassian webhook docs; not checked against a Mothra payload).

What Jira Data Center returns for the changelog (jira.mongodb.org runs 11.3.14; read-only checks on 2026-12-07):

* `GET /rest/api/2/issue/{key}?expand=changelog` returns the full history. It ignores `startAt` and `maxResults`, and the DC REST docs give no cap ([DC REST 9.17.0](https://docs.atlassian.com/software/jira/docs/api/REST/9.17.0/), the newest hosted version).
* DC has no changelog endpoint. `GET .../issue/{key}/changelog` and `POST .../changelog/list` return 404. The request for them, [JRASERVER-59998](https://jira.atlassian.com/browse/JRASERVER-59998), has been open since 2016.
* No API returns one history entry by id.
* `fields=none&expand=changelog` returns a small response, but the server still builds the full history.
* [JRASERVER-79125](https://jira.atlassian.com/browse/JRASERVER-79125), fixed in 11.3.0, limits changelog items in webhook payloads.

What the Jira handlers read from the changelog (`mothra/jira_listeners`, `services/jira`):

* Field name only: `description`, `summary` (`has_field_change`).
* Old and new values: status transitions (`has_transition_to_status`), labels, assignee, assigned teams, required lgtms, sprint, component, severity type, score.

What the other webhook handlers read (2026-12-07, code at `origin/main`):

* GitHub `pull_request` fetches the PR again (`services/github/backport_approver.py`). GitHub `push` reads `commits[].message` and changed file paths from the payload only (`db_version_sync.py`, `disagg_storage.py`).
* Aha reads `changes[]` old and new values (feature type, name, workflow status, idea promotion), removed values on destroy events, `contributors[].user.name` for @-mentions, and idea `description` text (`services/aha`). Mothra has no Aha audits client to fetch these again.
* Monday reads `previousValue.url` on unlink, and `delete_pulse` refers to an item that no longer exists (`services/monday/boards.py`).

What Mothra's logs show about payloads (Splunk, `index=dbeng-pm-prod sourcetype="kube:container:mothra"`, 30 days to 2026-12-07):

* Only two log lines carry payload data: the `/jira/link` line (`mothra/app.py:270`) and the Monday line (`mothra/app.py:315`). A search for `webhookEvent`, `emailAddress`, `displayName`, `pulseName` and `fromString` matched no other log line.
* `/jira/link`: 114,389 events. Every payload has the same 15 keys: `timestamp`, `webhookEvent`, and the `issueLink` ids (link, source issue, destination issue, link type) with the link type names and flags. No `user` block and no issue content.
* Monday: 21 events. Ids (`pulseId`, `boardId`, `groupId`, `columnId`, `userId`, `personsAndTeams` ids), plus content: item names (`pulseName`), column and group titles, link text and URLs, label text, and a project scope value. No names or email addresses.
* The Jira issue and version routes do not log payloads, so Splunk has no sample of them.
* The ticket requires tests for the case where the queue is not available.
* The ticket requires alerts on waiting events, wait time and failed events. Mothra's alerts are in Prometheus and Splunk.

## Problem

We must choose the storage for queued webhook events: an Atlas collection, an SQS queue, or Redis with RQ. The choice decides what the team sets up before the work can start and what the team operates after it ships.

## Decision evaluation criteria

Ranked in priority order:

1. **Mandatory: no event loss when the queue is unavailable.** The web tier must still handle the event.
2. **Mandatory: payload storage meets the Confidential handling requirements.**
3. Setup needs no access or approval from another team.
4. Low maintenance work for the team: no new stateful service to patch, back up or page on.
5. The on-call can inspect, drain and reprocess events with access the team already has (ticket step 6).
6. Queue features come built in: visibility timeout, retries, dead-letter handling, per-issue ordering for more than one worker.
7. Low infrastructure cost.

## Solutions

### Option 1: Atlas collection in `mothra_ops`

The web tier inserts an event record into a new `webhook_queue` collection (`staging_webhook_queue` outside production, the same pattern as dedup) after `reserve` succeeds, and returns 202. For `/jira/link`, the record holds the payload as it arrives, because the link payload has ids and link type names only (see Background). For issue events, the record holds source, `webhookEvent`, issue id and key, and changelog id. It also holds the changelog items from the webhook, because Jira DC cannot return one history entry by id (see Background). For each item, the record keeps the `field` name. It keeps the from and to values only for an allowlist of structured fields: status, labels, assignee, assigned teams, required lgtms, sprint, component, severity type and score. For free-text fields such as description, summary and environment, the record shows that the field changed and keeps no values. The record holds no issue fields and no comments. The worker fetches the issue's current fields with a limited `fields=` list, adds the stored changelog items, and builds the webhook-shaped `event_json` that `IssueEvent` reads, so the routers do not change. Delete events cannot be fetched again, so they run on the ids in the record. The worker claims the oldest pending event with `find_one_and_update`, which sets the status and the claim time in one atomic write. Then it runs the router and marks the event done or failed. A TTL index removes done events.

Setup needs no new secret, client, AWS account or access request. The service user already writes to `mothra_ops`. One check remains: confirm that its role covers a new collection, with one enqueue in staging. The team writes the queue logic itself: claim, reclaim of stale claims, retry with a delay, a `failed` status, and depth and age metrics from count queries. These parts are small, but their correctness depends on real MongoDB behavior. A `MagicMock` collection cannot test an atomic claim, so the worker tests need a real `mongod` in CI. That is a new test dependency.

Atlas is already on the webhook path. If Atlas is down, dedup fails open and the enqueue fails, and the web tier processes the event in the request, as it does today. So this option adds no new dependency to the webhook path. For classification, the queue stores the same kind of data as dedup: keys and ids, no payloads. HELP free text is not checked for customer PII (see Background), and PII can be added to any ticket later, so the queue does not store ticket content. Cluster0 is encrypted at rest, and a Mana group controls who can read `mothra_ops`.

The record still holds MSI. Assignee and required lgtms values in the changelog are employee display names, and employee names are MSI (Information Asset Management Policy, table 1). Mothra is already declared MSI, so the Handling Procedure's section 6 controls apply to Mothra today. Before the queue ships, the team writes down its controls (section 4.2) and its retention periods: a TTL on done events and a fixed period for failed events of no more than 180 days (section 7). One check remains: whether the Okta sign-in logs meet the access-logging requirement in section 4.2. That needs the logging and monitoring policy, which we have not read.

Fetching the issue again costs one Jira call per event in the worker. The worker does not use `expand=changelog`, because it builds the full history, which is slow for a large hub issue such as `CVE-2026`. It limits the fields it requests, as DEVPROD-48525 does for link routing. The fetch returns the issue as it is now, not as it was when the event fired. The stored changelog items are exact, but issue fields can be newer when several updates for one issue are waiting. The allowlist must cover every changelog value a handler reads. The handlers call `from_string` 22 times and `to_string` 25 times, and these calls are not yet traced to their fields.

The first release queues the Jira routes only (`/jira/issue`, `/jira/link`, `/jira/version`). GitHub `push`, Aha and Monday handlers read content from the payload that no API returns later (see Background), so they keep processing in the request until each one has its own design. GitHub `pull_request` already fetches the PR again and can move to the queue with ids only.

Infrastructure cost is zero extra. Cluster0 is a dedicated M10, so queries and the first 10 GB of storage are part of the tier price.

For the on-call, human access to this Atlas org is read-only today ("TPM Insights Read Only", 10gen/mothra#2393). An on-call can see waiting and failed events but cannot edit them by hand. Reprocessing needs a script or an admin route that runs with the service credentials.

### Option 1b: Atlas collection with encrypted full payloads

This option uses the same collection, claim and retry logic as Option 1, but the record holds the full webhook payload, encrypted. The web tier encrypts the payload field with pymongo explicit client-side field-level encryption before the insert. The data key is in a key vault collection, and the master key is in a Kanopy secret. Only the app can decrypt the payload. A person who reads the collection in Data Explorer sees ciphertext, so the project-wide Mana group cannot read the payloads. The worker decrypts the payload and calls the router with it unchanged. Mothra fetches nothing from Jira, and no allowlist is needed. Replay is exact, and GitHub `push`, Aha and Monday can use the queue in the first release, because their handlers get the payload they read today.

We cannot rule out Highly Confidential data in a full payload, for example a customer log pasted into a HELP comment, so this option must meet the Highly Confidential handling requirements. Encryption at rest is met by Atlas by default, and Okta federation gives MFA. Database auditing can be turned on for the queue collection. The payload is removed when the event is done, and failed events keep it for a fixed number of days for replay. Cluster0's backup snapshots keep payloads after the queue removes them, unless the payloads in the snapshots are encrypted. With field-level encryption, they are. Four requirements are not met today. The Mana group needs to be in UER scope, and the Secure Internal Deployment Standards are not read. The CISO team must do a risk assessment of an application that uses Highly Confidential information. HELP payloads hold Customer Information, so each named employee's access needs a ticket or a prior approval from Senior Management (Handling Procedure, sections 4.2 and 5). Each of the four needs another team.

The setup cost is larger than Option 1's. It adds a dependency (`pymongo[encryption]`, which brings libmongocrypt), a key vault collection, a master-key secret per environment, and a key rotation step in the runbook. It also needs tests with a real `mongod` and a local master key. We have not checked whether explicit encryption needs anything from Atlas on an M10.

### Option 2: SQS

The web tier sends the payload to an SQS queue and returns 202. The worker long-polls, runs the router and deletes the message. A redrive policy moves a message to a dead-letter queue after N receives. SQS gives visibility timeouts, retries, dead-letter queues and redrive without code from the team. A FIFO queue with the issue key as the message group keeps per-issue order across more than one worker. SSE-SQS encrypts messages at rest.

Setup starts with an AWS account. The only AWS account Mothra uses is the Backstage account. Its access is controlled by `devprod-infrastructure-team`, and the account belongs to a product that is being deprecated. So the queue needs either IAM and SQS changes from that account's admins, or a new AWS account for Mothra. Either way, the IRSA roles (today named for SES) need SQS permissions in staging and production. Staging needs a second queue. Tests need moto or a hand-written fake. Alerts need extra work: queue depth and the age of the oldest message are CloudWatch metrics, and Mothra alerts in Prometheus and Splunk. So the worker must read `GetQueueAttributes` and export the values, or the team must run CloudWatch alarms outside its alert stack.

SQS adds STS and SQS to the webhook path, and dedup stays in Atlas. When either one is down, the web tier still needs the inline fallback. Infrastructure cost is small. AWS's price list (published 2026-11-25) gives \$0.40 per million standard requests and \$0.50 per million FIFO requests in us-east-1, with each 64 KB of payload billed as one request and 1 million free requests per month per account. On-call access to inspect and redrive messages needs AWS console access to the account.

### Option 3: RQ with Redis in Kanopy

The web tier enqueues an RQ job and returns 202. The RQ worker runs the router. RQ gives retries, a failed-job registry and a FIFO queue.

Kanopy has no managed Redis. The team runs Redis as a pod in its own namespace with an EBS volume, or uses ElastiCache in an AWS account, which brings the same account question as Option 2 plus a network path from Kanopy that we have not checked. A Redis pod needs a password secret, persistence settings (AOF) so that a restart does not lose waiting events, memory limits, and image patching for CVEs. A single Redis pod is a new single point of failure on the webhook path. The inline fallback covers it, but the team owns its alerts and restarts. Tests need fakeredis, and two new dependencies (`rq`, `redis`) go into the app. Classification needs a check of whether the EBS volume is encrypted at rest, which we have not verified for Kanopy. The infrastructure cost is one pod and one volume in the namespace, and we have not priced it. The maintenance cost is the highest of the options, because it is a stateful service that the team must operate.

## Evaluation

| Criterion | Atlas collection | Atlas, encrypted payloads | SQS | RQ/Redis |
|-|-|-|-|-|
| 1. No loss when unavailable (mandatory) | Yes: inline fallback; no new dependency | Yes: inline fallback; no new dependency | Yes, with inline fallback; adds STS + SQS | Yes, with inline fallback; adds Redis pod |
| 2. Confidential storage (mandatory) | Yes: keys, ids and structured changelog values; encrypted at rest; access through a Mana group | Must meet Highly Confidential: needs UER scope, the deployment standards, a CISO risk assessment and per-person access approval | Yes, with SSE-SQS | Unverified: EBS encryption in Kanopy |
| 3. Setup needs no other team | Yes | No: UER scope, CISO risk assessment, access approvals | No: Backstage account admins or a new AWS account | Yes for a Redis pod; no for ElastiCache |
| Setup: secrets and access | None new | Master-key secret per environment; key vault collection | IAM policy changes, a queue per env, console access | Redis password secret, volume |
| Setup: code and tests | Claim, reclaim, retry, failed status, metrics; Jira fetch and changelog allowlist; real `mongod` in CI | Claim, reclaim, retry, failed status, metrics; encryption; real `mongod` in CI | Producer/consumer, metric export; moto | RQ integration; fakeredis; 2 new deps |
| 4. Maintenance | None beyond today's Atlas use | Key rotation; audit log review | Low: AWS runs it; account lifecycle risk | High: patching, persistence, memory, restarts |
| 5. On-call with existing access | Read: yes. Reprocess: needs a script or admin route | Read: ids only. Reprocess: needs a script or admin route | Needs AWS console access | `kubectl exec` with namespace access |
| 6. Built-in queue features | No: team writes them | No: team writes them | Yes, including FIFO per-issue order | Partly: retries, failed registry |
| Sources in the first release | Jira | Jira, GitHub, Aha, Monday | Not assessed | Not assessed |
| 7. Infrastructure cost | None extra: included in the M10 price | None extra; audit log cost not checked | \$0.40 (standard) or \$0.50 (FIFO) per million requests | One pod + EBS volume; not priced |

## Conclusion

We use an Atlas collection in `mothra_ops`. It is the only option that meets both mandatory criteria and needs no access, account or approval from another team. It also adds no new dependency to the webhook path, because dedup already depends on the same cluster, and the inline fallback covers an Atlas outage the same way dedup covers it today. The cost of this choice is code that SQS would give us: the claim, reclaim, retry and failed-event handling, plus a real `mongod` in CI to test it. That code is small, and the worker runs as one process at first, so the claim logic does not have to handle per-issue ordering yet.

The recommendation moved from the 2026-11-30 discussion (SQS or RQ) for two reasons found after it. The only AWS account Mothra uses belongs to Backstage, which is being deprecated, and Mothra does not control its IAM. Kanopy has no managed Redis, so RQ means operating a stateful service. Neither problem applies to Atlas.

The queue stores keys, ids and the structured changelog values, not payloads. HELP free text can hold customer PII now or later, and Mothra has no reason to keep a copy of it. The cost is one Jira fetch per event in the worker, the work to rebuild the webhook shape from it, and an allowlist of changelog fields that must stay in step with the handlers. The first release queues Jira only.

Option 1b is the plan for GitHub `push`, Aha and Monday, because their handlers read payload content that no API returns later. Four items must be done before it, and each needs another team. The Mana group goes into UER scope. We read the Secure Internal Deployment Standards. The CISO team does a risk assessment. Access to the Customer Information in HELP payloads gets per-person approval. The Handling Procedure requires entitlement reviews for every system with non-public information, so the UER gap applies to the data in `mothra_ops` today, not only to the queue. The same procedure's first rule, "If you don't need it, don't collect it", supports Option 1 for Jira.

The risks and how we manage them are as follows. A slow fetch for a large issue delays only the worker, and the wait-time alert shows it. A delete event cannot be fetched, so its record keeps the ids the handler needs. A handler that starts to read a changelog value outside the allowlist gets no value, so a test compares the allowlist with the fields the handlers read. JRASERVER-79125 limits changelog items in webhook payloads, so before rollout we confirm with one real 11.3 webhook that the items the handlers need are present. Human Atlas access is read-only, so the runbook's reprocess step uses a script with the service credentials, and the runbook says so. If Mothra later needs more than one worker with per-issue order, SQS FIFO becomes the better fit. The web tier's enqueue call is the only place that changes, so we keep it behind one function to make that switch small.
