# Mothra Webhook Queue Backend

* Caroline Harbitz

Date: 2026-12-07
Context: [DEVPROD-48378](https://jira.mongodb.org/browse/DEVPROD-48378) (work item 2, cost comparison)

## Summary

Mothra's webhook queue uses a new collection in the Atlas database that already holds webhook dedup (`mothra_ops` on `cluster0.ltena.mongodb.net`). It needs no new infrastructure, secret, access request or AWS account, and an Atlas outage falls back to processing in the request, as Mothra does today.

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
* `boto3` is a dependency. The only AWS use is SES: the IRSA roles `kanopy-prod-irsa-ses` and `kanopy-staging-irsa-ses` assume `ses-delegate-axis-mothra` (`services/aws/ses.py`).
* Those roles are in AWS account `156041409820`, the "Backstage" account. Its team email is devprod-devex@mongodb.com ([ENTSEC-164](https://jira.mongodb.org/browse/ENTSEC-164)), and the `devprod-infrastructure-team` Okta group controls access to it (devprod-idp TechDocs, "AWS"). Backstage is being deprecated (DEVPROD-45721).
* Mothra has no Redis.
* Tests fake the dedup collection with `MagicMock` (`tests/test_webhook_dedup.py`). There is no mongomock, moto or fakeredis.

What the platforms offer:

* Kanopy IRSA maps a service account to an IAM role "in your team's AWS account" ([Kanopy IRSA docs](https://kanopy.corp.mongodb.com/docs/security/workload_identity/irsa/)).
* Kanopy has no managed Redis. A namespace can run its own database pod, for example "pgsql/redis" ([self-managed ServiceCatalogEntry](https://kanopy.corp.mongodb.com/docs/ingress/service_catalog/self_managed/)), with EBS volumes through the web-app chart's `persistence` values ([Kanopy storage](https://kanopy.corp.mongodb.com/docs/production/storage/)).
* The `web-app` chart can run a second release from the same image with its own `command` and no HTTP probes (10gen/helm-charts `charts/web-app/README.md`). All three options need this worker release, so its cost is the same for each option and is left out below.

Constraints:

* The app's data is Confidential, with designations MI, MSI and CI (`environments/production.yml`, `security:`). A queue that stores full payloads stores VULN and HELP data at rest.
* Confidential data needs MongoDB-only access for authorized users, an entitlement review, and secure disposal. Encryption at rest is recommended (ISQMS v7.0).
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

The web tier inserts the event into a new `webhook_queue` collection (`staging_webhook_queue` outside production, the same pattern as dedup) after `reserve` succeeds, and returns 202. The worker claims the oldest pending event with `find_one_and_update`, which sets the status and the claim time in one atomic write. Then it runs the router and marks the event done or failed. A TTL index removes done events.

Setup needs no new secret, client, AWS account or access request. The service user already writes to `mothra_ops`. One check remains: confirm that its role covers a new collection, with one enqueue in staging. The team writes the queue logic itself: claim, reclaim of stale claims, retry with a delay, a `failed` status, and depth and age metrics from count queries. These parts are small, but their correctness depends on real MongoDB behavior. A `MagicMock` collection cannot test an atomic claim, so the worker tests need a real `mongod` in CI. That is a new test dependency.

Atlas is already on the webhook path. If Atlas is down, dedup fails open and the enqueue fails, and the web tier processes the event in the request, as it does today. So this option adds no new dependency to the webhook path. For classification, full payloads go into Cluster0. Before rollout, the team must confirm encryption at rest and the access list in the Atlas UI (open item 3 in the handoff).

Infrastructure cost is the extra storage and the worker's polling queries. The storage is the number of retained events times the average payload size. The payload size is not measured. Cluster0's tier is not verified either, and it decides whether queries and storage cost anything extra. On a dedicated tier, both are part of the tier price.

For the on-call, human access to this Atlas org is read-only today ("TPM Insights Read Only", 10gen/mothra#2393). An on-call can see waiting and failed events but cannot edit them by hand. Reprocessing needs a script or an admin route that runs with the service credentials.

### Option 2: SQS

The web tier sends the payload to an SQS queue and returns 202. The worker long-polls, runs the router and deletes the message. A redrive policy moves a message to a dead-letter queue after N receives. SQS gives visibility timeouts, retries, dead-letter queues and redrive without code from the team. A FIFO queue with the issue key as the message group keeps per-issue order across more than one worker. SSE-SQS encrypts messages at rest.

Setup starts with an AWS account. The only AWS account Mothra uses is the Backstage account. Its access is controlled by `devprod-infrastructure-team`, and the account belongs to a product that is being deprecated. So the queue needs either IAM and SQS changes from that account's admins, or a new AWS account for Mothra. Either way, the IRSA roles (today named for SES) need SQS permissions in staging and production. Staging needs a second queue. Tests need moto or a hand-written fake. Alerts need extra work: queue depth and the age of the oldest message are CloudWatch metrics, and Mothra alerts in Prometheus and Splunk. So the worker must read `GetQueueAttributes` and export the values, or the team must run CloudWatch alarms outside its alert stack.

SQS adds STS and SQS to the webhook path, and dedup stays in Atlas. When either one is down, the web tier still needs the inline fallback. Infrastructure cost is small. AWS's price list (published 2026-11-25) gives \$0.40 per million standard requests and \$0.50 per million FIFO requests in us-east-1, with each 64 KB of payload billed as one request and 1 million free requests per month per account. Estimate, not measured: if the 46K reservations in 48 h on 2026-12-04 are typical, a month is about 690,000 events, about 2.1 million send, receive and delete calls, and about 130,000 empty 20 s long polls for one worker. That is less than $1.10 a month before the free tier. On-call access to inspect and redrive messages needs AWS console access to the account.

### Option 3: RQ with Redis in Kanopy

The web tier enqueues an RQ job and returns 202. The RQ worker runs the router. RQ gives retries, a failed-job registry and a FIFO queue.

Kanopy has no managed Redis. The team runs Redis as a pod in its own namespace with an EBS volume, or uses ElastiCache in an AWS account, which brings the same account question as Option 2 plus a network path from Kanopy that we have not checked. A Redis pod needs a password secret, persistence settings (AOF) so that a restart does not lose waiting events, memory limits, and image patching for CVEs. A single Redis pod is a new single point of failure on the webhook path. The inline fallback covers it, but the team owns its alerts and restarts. Tests need fakeredis, and two new dependencies (`rq`, `redis`) go into the app. Classification needs a check of whether the EBS volume is encrypted at rest, which we have not verified for Kanopy. The infrastructure cost is one pod and one volume in the namespace, and we have not priced it. The maintenance cost is the highest of the three options, because it is a stateful service that the team must operate.

## Evaluation

| Criterion | Atlas collection | SQS | RQ/Redis |
|-|-|-|-|
| 1. No loss when unavailable (mandatory) | Yes: inline fallback; no new dependency | Yes, with inline fallback; adds STS + SQS | Yes, with inline fallback; adds Redis pod |
| 2. Confidential storage (mandatory) | Yes, if the Cluster0 encryption check passes | Yes, with SSE-SQS | Unverified: EBS encryption in Kanopy |
| 3. Setup needs no other team | Yes | No: Backstage account admins or a new AWS account | Yes for a Redis pod; no for ElastiCache |
| Setup: secrets and access | None new | IAM policy changes, a queue per env, console access | Redis password secret, volume |
| Setup: code and tests | Claim, reclaim, retry, failed status, metrics; real `mongod` in CI | Producer/consumer, metric export; moto | RQ integration; fakeredis; 2 new deps |
| 4. Maintenance | None beyond today's Atlas use | Low: AWS runs it; account lifecycle risk | High: patching, persistence, memory, restarts |
| 5. On-call with existing access | Read: yes. Reprocess: needs a script or admin route | Needs AWS console access | `kubectl exec` with namespace access |
| 6. Built-in queue features | No: team writes them | Yes, including FIFO per-issue order | Partly: retries, failed registry |
| 7. Infrastructure cost | Storage + polling; payload size and tier unmeasured | Estimate: < $1.10/month | One pod + EBS volume; not priced |

## Conclusion

We use an Atlas collection in `mothra_ops`. It is the only option that meets both mandatory criteria and needs no access, account or approval from another team. It also adds no new dependency to the webhook path, because dedup already depends on the same cluster, and the inline fallback covers an Atlas outage the same way dedup covers it today. The cost of this choice is code that SQS would give us: the claim, reclaim, retry and failed-event handling, plus a real `mongod` in CI to test it. That code is small, and the worker runs as one process at first, so the claim logic does not have to handle per-issue ordering yet.

The recommendation moved from the 2026-11-30 discussion (SQS or RQ) for two reasons found after it. The only AWS account Mothra uses belongs to Backstage, which is being deprecated, and Mothra does not control its IAM. Kanopy has no managed Redis, so RQ means operating a stateful service. Neither problem applies to Atlas.

The risks and how we manage them are as follows. The payload size and Cluster0's tier are not measured, so the storage cost is unknown. Before rollout, we read both in the Atlas UI and set the TTL on done events from them. The Cluster0 encryption and access check (handoff open item 3) must pass before payloads are stored. If it fails, we store only the event keys and fetch each issue again in the worker. Human Atlas access is read-only, so the runbook's reprocess step uses a script with the service credentials, and the runbook says so. If Mothra later needs more than one worker with per-issue order, SQS FIFO becomes the better fit. The web tier's enqueue call is the only place that changes, so we keep it behind one function to make that switch small.
