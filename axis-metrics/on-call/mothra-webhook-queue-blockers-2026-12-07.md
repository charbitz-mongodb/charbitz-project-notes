# Mothra webhook queue: blockers and the split design, 2026-12-07

Context: [DEVPROD-48378](https://jira.mongodb.org/browse/DEVPROD-48378), design in [mothra-webhook-queue-backend.md](mothra-webhook-queue-backend.md).

Labels: **Measured** = read in code, a log or a live system on 2026-12-07. **Documented** = stated by a primary source (linked). **Inferred** = follows from the evidence, but nothing shows it directly. Code references are to `~/IdeaProjects/mothra`, which matches `origin/main` except for docs.

## Summary

No blocker that only another team can clear stops the Jira-first release from starting. What stops a clean start is three gaps in our own design. The changelog allowlist is incomplete. The record design says nothing about `/jira/version` events or the webhook actor that a BF handler reads. The ticket's Goal says "all webhook processing", but the plan covers Jira only. Two items depend on other teams: the Mana group's UER scope, which is a gap Mothra already has, not one the queue creates, and the Jira server logs for the first "Done when" check. Neither blocks implementation. The split between Jira and the other sources is right, because the evidence for each source differs. The split inside Jira (link as received, issue events rebuilt) is the brittle part. It can collapse into one Jira rule.

## Update: link-first decision (later on 2026-12-07)

The plan changed after this research ([memo](mothra-webhook-queue-backend.md), Option 1 and Conclusion):

* The first release queues `/jira/link` only, with each payload stored as it arrives. Link payloads hold ids and link type names only (114,389 events in 30 days, Splunk), which ISQMS Annex A table 1 lists as Internal Use Only ("Standalone IDs"). No new security review is needed.
* Issue events are queued later, and only if the issue handler itself is measured slow. Until then, sections 1.2 and 1.3 (allowlist, actor, `/jira/version`) and the round-trip test are deferred, not dropped.
* Option 1b (encrypted full payloads) is not pursued. Section 2.3 and items 14-15 in section 3 no longer apply.
* New risk: GitHub, Aha, Monday and issue handlers still run in the request on one sync worker per pod (`environments/production.yml`, `--workers=1`). A slow one delays the requests behind it, including link enqueues, so the "Done when" can still fail. `mothra_http_request_duration_seconds` (`mothra/app.py:399`) measures time inside Flask only, so it is lower than the time Jira waits.
* Separate finding: Sentry probably receives parts of Jira issue payloads today. `stack_frame_variables` is in denylist mode (`mothra/sentry_config.py:33-36`, Measured). The denylist holds only credential keys and IP headers (`REDACTION_DENYLIST` and `DEFAULT_PII_DENYLIST`, `mothra/log_redaction.py`, Measured). Request bodies are off (`http_bodies: []` and `max_request_body_size="never"`, `mothra/sentry_config.py:27,177`, Measured). So on a handler exception, the frame's local variables, including `event_json` and the parsed issue objects, go to Sentry. Sentry shortens long values by default, so these would be partial payloads. Confirmed on 2026-12-07 in Sentry issue MOTHRA-2B (`/jira/issue`, VULN handler, event of 2026-12-04 02:03 UTC, Measured): the frame variables of `services/jira/issues/builder.py` hold the new ticket's fields, including the full description text copied from the VULN ticket (repository URL and the CVE table), cut off with "...". The breadcrumbs also hold Mothra's log lines for the request. Response headers show as `[REDACTED]`. Not checked: the variables of the frames below `mothra/jira_listeners/vuln.py`, for example `event_json` in `mothra/app.py`. This copy of ticket data exists whatever the queue stores. Fix: put `stack_frame_variables` in allowlist mode, or turn it off for the web app.

Link-first next steps:

| # | Action | Owner | Blocker? |
|-|-|-|-|
| A | Edit the ticket Goal to the link-first plan; file a follow-up for issue events and the other sources | Team | Yes, for start |
| B | Measure p99 and max request time for `/jira/issue`, `/github/`, `/aha/` and `/monday/` over 30 days | Team | Yes, for ship (decides C and D) |
| C | If a route comes close to 20 s, raise gunicorn's worker or thread count | Team | Yes, for ship if B finds a slow route |
| D | If the issue handler itself is slow, queue issue events (sections 1.2, 1.3) | Team | No for link-first |
| E | One staging enqueue to check the service user's role (1.5) | Team (project owner if it fails) | Yes, for ship if it fails |
| F | Queue logic, the queue-unavailable test, alerts in staging, and the runbook (1.7, 1.8) | Team | Work items |
| G | Retention for done and failed link records (1.11) | Team | Yes, for ship |
| H | File the UER-scope ticket for the Mana group (1.9; a gap Mothra already has) | Whoever runs Mana UERs | No |
| I | Ask the Jira platform team to check webhook timeouts 30 days after rollout (1.8) | Jira platform team | No; needed to close |
| J | Sentry frame variables hold ticket text (confirmed in MOTHRA-2B). No change planned: the team judged it not critical | Team | No (separate from the queue) |

## 1. Blockers

### 1.1 What blocks what

| # | Item | Blocks | Who clears it | Status | Evidence |
|-|-|-|-|-|-|
| 1 | Changelog allowlist is incomplete | Start (design) | Team | **Open gap** | Section 1.2 |
| 2 | Record content for `/jira/version` and the webhook actor is not designed | Start (design) | Team | **Open gap** | Section 1.3 |
| 3 | Ticket Goal says "all webhook processing"; plan queues Jira only | Start (scope) | Team | **Decision needed** | Section 1.4 |
| 4 | Service user's role covers a new collection in `mothra_ops` | Ship | Team checks; a project owner changes the role if it fails | Open check | Section 1.5 |
| 5 | JRASERVER-79125 webhook changelog limit | Ship (verify) | Team | Open check, low risk | Section 1.6 |
| 6 | Worker Kanopy release | Ship | Team | Not a blocker | Section 1.7 |
| 7 | "Done when": alerts fire in a staging test; runbook linked from each alert | Ship | Team | Work item, not a blocker | Section 1.8 |
| 8 | "Done when": no 20 s timeouts in Jira's logs for 30 days | Close the ticket | Jira platform team reads the logs | Dependency, not a blocker | Section 1.8 |
| 9 | Mana group not in UER scope | Nothing in the first release; blocks Option 1b | Whoever runs Mana UERs | Gap Mothra already has | Section 1.9 |
| 10 | Secure Internal Deployment Policy | Nothing in the first release; blocks Option 1b | Enterprise Security (read access) | Not readable | Section 1.10 |
| 11 | Documented controls for the queue's data | Ship | Team | Work item, not a blocker | Section 1.11 |
| 12 | Defined retention periods for done and failed events | Ship | Team | Work item, not a blocker | Section 1.11 |
| 13 | Access logging for Confidential data: do Okta sign-in logs meet the logging and monitoring policy? | Ship (verify) | Team reads the policy | Open check | Section 1.11 |
| 14 | CISO risk assessment and per-person access approval for Highly Confidential data | Nothing in the first release; blocks Option 1b | CISO team | Not started | Section 1.11 |

### 1.2 The changelog allowlist is incomplete

The memo's allowlist is: status, labels, assignee, assigned teams, required lgtms, sprint, component, severity type, score ([memo](mothra-webhook-queue-backend.md), Option 1).

`Changelog` keys items by the lowercased `field` name (`services/jira/changelog.py:176-183`, Measured). The generic accessors (`has_field_change_to`, `has_field_change_from`, `dates_field_changed_*`, `values_field_changed_*`, `first_field_change_to_excludes`) take the field name as an argument (`services/jira/changelog.py:264-381`, Measured). So the allowlist must cover every field name that code passes to them, not only the 22 `from_string` and 25 `to_string` call sites.

Field names found in calls (Measured, grep of `mothra/` and `services/`):

| Field | Values read | Where (examples) | In memo allowlist |
|-|-|-|-|
| status | from, to | `changelog.py:117-150`; `issues/document.py:71`; `issues/vuln.py:46`; `issues/bf.py:155` | Yes |
| labels | from, to | `changelog.py:208-237` | Yes |
| assignee | from, to strings and raw `from`/`to` (user keys) | `bf_changelog.py:83-173`; `jira_listeners/help.py:31-79`; `issues/issue.py:438,569` | Yes, but raw values not named |
| assigned teams | from, to | `bf_changelog.py:122-191` | Yes |
| required lgtms | from, to | `jira_listeners/common.py:164-165`; `issues/document.py:79` | Yes |
| sprint | raw `from`/`to` (sprint ids) | `changelog.py:362-375`; `sprints/StorageEnginesSprint.py:92`; `jira_listeners/help.py:88` | Yes, but raw values not named |
| component / components | to | `changelog.py:240-245`; `issues/help.py:70` | `component` only |
| severity type | to | `bf_changelog.py:36-45`; `issues/bf.py:176-248` | Yes |
| score | from, to | `bf_changelog.py:17-29` | Yes |
| **resolution** | from, to | `jira_listeners/database.py:345-407`; `common/releases/common.py:446-447` | **No** |
| **priority** | to | `jira_listeners/help.py:85-86`; `issues/bf.py:184` | **No** |
| **duedate** | from, to (dates) | `issues/document.py:347-357` | **No** |
| **key** | from | `issues/issue.py:586` | **No** |
| description, summary, primary category, business criticality, Document URL, `customfield_24853` | field name only | `has_field_change` calls | Name-only rule covers them |

Gaps (Measured): resolution, priority, duedate, key, `components`, and the raw `from`/`to` values for assignee and sprint.

Not traced: which of these calls run on the webhook path and which run only in cronjobs on a full history fetched from the API (`issues/issue.py:52-62`). Including every field above is the safe choice (Inferred).

Two findings outside this ticket (Inferred, not tested):

* `has_field_change(CF.JUSTIFICATION)` (`jira_listeners/vuln.py:1966`) passes `customfield_24853` (`services/jira/custom_fields.py:47`), but items are keyed by field name. It probably never matches.
* `values_field_changed_to_excluding("components", None)` (`issues/help.py:70`) and `items.get("component")` (`changelog.py:242`) use different names. Only one of them can match the webhook's field name.

The allowlist also stores employee data. Assignee and required lgtms strings are display names (`bf_changelog.py:49-55`, Measured). ISQMS lists a name as PII ([ISQMS v7.0](https://docs.google.com/document/d/1lA7rqCEnaao70ya5CesDxqdCCrL1q83qZMbSMVnwyz4), Annex A table 2, Documented). So "keys only" does not mean "no PII". It means no free text.

### 1.3 Webhook data outside the changelog

* **Actor:** the BF handler reads the webhook's `user.key` to skip changes made by named bot and service accounts (`mothra/jira_listeners/bf.py:120-123`; `services/jira/events.py:90-95`, Measured). No API returns the actor of a past change by changelog id (the Jira DC finding in the memo, from conversation, not re-verified here). The record must keep `user.key`.
* **`/jira/version`:** the route is `/jira/version/<project_key>/<version_id>` (`mothra/app.py:222`). `VersionEvent` reads `timestamp`, `webhookEvent` and the `version` object (`services/jira/events.py:98-107`). Only CLOUDP has a handler (`services/jira/routers.py:175-177`) (all Measured). The memo gives no record rule for version events. A version object is release metadata, not ticket text (Inferred). Storing it as received is the simplest rule.

### 1.4 Scope against the ticket

The ticket's Goal says: "Take all webhook processing off the single worker." Its "Done when" names only Jira: "Jira's logs show no 20-second timeouts for the Mothra webhooks for 30 days after rollout" (DEVPROD-48378 description, read 2026-12-07, Measured). A Jira-only release meets "Done when" but not the Goal as written. The team owns the ticket, so the fix is an edit to the Goal or a follow-up ticket for the other sources (Inferred).

### 1.5 Service user role

The service user creates the TTL index on `mothra_ops.webhook_dedup` on first use (`services/webhook_dedup.py:121-127`, Measured). Whether its role is database-wide (`readWrite` on `mothra_ops`) or limited to that one collection is not checked. One enqueue in staging answers it. If the role is collection-scoped, someone with project-owner rights must change it. Human access through the Mana group is read-only (from conversation, not re-verified).

### 1.6 JRASERVER-79125

Summary: "Webhook payloads do not limit changelog items, causing performance and scalability issues." The problem: "all changelog entries for an issue are processed" when Jira serializes issue payloads. Fixed in 10.3.13, 11.1.2, 11.2.0 and 11.3.0. The ticket gives no number and does not say which items are dropped ([JRASERVER-79125](https://jira.atlassian.com/browse/JRASERVER-79125), Documented).

For webhook events, Mothra reads the top-level `changelog.items` of the one change (`services/jira/issues/issue.py:64-72`, Measured), not the issue's history. The fix is about the history inside the issue payload, so it probably does not affect Mothra (Inferred). One real 11.3 payload confirms it.

### 1.7 Worker Kanopy release

The `web-app` chart has `command` and `args` values, and `probes.enabled` defaults to `false` (10gen/helm-charts `charts/web-app/README.md` lines 41, 55-56, read 2026-12-07, Measured). A second release from the same image is wiring work for the team.

### 1.8 "Done when"

* Alerts fire in a staging test, and the runbook is in the Mothra docs with a link from each alert: team work items (DEVPROD-48378, Measured).
* "No 20-second timeouts in Jira's logs for 30 days": in the 2026-11-14 incident, the Jira logs came from a Jira platform engineer in Slack ([incident summary](mothra-dropped-data-2026-11-14-summary.md), timeline, Measured). Mothra's team cannot read Jira's server logs (from conversation, not re-verified). This depends on the Jira platform team at close, not at ship. Mothra's own wait-time metric can show the same thing from Mothra's side.

### 1.9 UER scope

ISQMS Annex A table 3 requires UERs for Internal Use Only data on all production systems, and for Confidential data ([ISQMS v7.0](https://docs.google.com/document/d/1lA7rqCEnaao70ya5CesDxqdCCrL1q83qZMbSMVnwyz4), Documented). `mothra_ops` already holds Mothra data, and the app is declared Confidential (`environments/production.yml`, `security:`, from conversation, not re-verified). The Handling Procedure states it for every system: "Process(es) and system(s) that provide access to non-public information, MUST undergo periodic entitlement reviews" ([Information Classification and Handling Procedure v6.0](https://drive.google.com/file/d/11K1BCl6_lhXZTXX92PZXGqC8wHY1z_ge/view), section 3, Documented). If the Mana group is not in UER scope (the user is 90% sure it is not), the gap exists today, with or without the queue. The Option 1 record holds the same data class as Mothra already stores (Inferred), so the gap does not block the first release. It is a blocker for Option 1b, which must meet Highly Confidential ("UERs required, logged and monitored", Documented).

### 1.10 Secure Internal Deployment Policy

ISQMS section 7: an application that stores CSI or MSI "must follow the Secure Internal Deployment Standards" (Documented). The page ([Secure Internal Deployment Policy](https://wiki.corp.mongodb.com/display/SEC/Secure+Internal+Deployment+Policy), linked from CORPSEC-20771) returned NO_PERMISSION_OR_DELETED through Glean on 2026-12-07 (Measured). Not read.

The [Internal Application Security Baseline](https://wiki.corp.mongodb.com/spaces/SEC/pages/427459308/Internal+Application+Security+Baseline) (Enterprise Application Security, updated 2026-07-20) is readable. Its relevant steps (Documented):

* Step 7: "Static credentials (API keys, service account passwords) must not be used." Mothra reaches Atlas with a username and password from envSecrets (`services/atlas/atlas.py:103-135`, Measured). That is an existing gap. Option 1b's local master key would be one more static secret (Inferred).
* Step 8: "Security audit logs must be retained for a minimum of 6 months." The Atlas auditing page says nothing about retention (Documented, below). Option 1b would need the audit logs exported (Inferred).

Mothra already stores MSI (VULN data), so the policy applies to Mothra today (Inferred). It does not change for the first release. It needs to be read before Option 1b.

### 1.11 Handling Procedure and Asset Management Policy

Sources: [Information Classification and Handling Procedure v6.0](https://drive.google.com/file/d/11K1BCl6_lhXZTXX92PZXGqC8wHY1z_ge/view) ("Procedure") and [Information Asset Management Policy v7.0](https://drive.google.com/file/d/1hWn5nxWZo_xMCeImF4kbkYS8XgM2-pmJ/view) ("Asset Policy"), both read 2026-12-07. Neither covers the Secure Internal Deployment Standards (1.10).

What they require (all Documented):

* Collection: "If you don't need it, don't collect it" (Procedure, section 3).
* Entitlement reviews for every system with non-public information (Procedure, section 3). See 1.9.
* Applications that store Confidential or Highly Confidential information "MUST document what control(s) are in place to protect this information" (Procedure, section 4.2).
* "Access to Confidential Information and Highly Confidential information must be logged in accordance with MongoDB's logging and monitoring policies" (Procedure, section 4.2). This covers Confidential too, so it can apply to Option 1. The logging and monitoring policy is not read.
* MFA for systems with Highly Confidential information or Customer Information (Procedure, section 4.2).
* Applications that use Highly Confidential information "MUST undergo a risk assessment by the CISO team" (Procedure, section 4.2).
* "In general, 'Customer Information' will fall under the requirements for Highly Confidential Information." Access to it must be logged, and each named employee's access needs a ticket or a prior approval from Senior Management (Procedure, section 5).
* Systems that store CSI or MSI need integrity controls, audit controls that identify who authenticated, encryption at rest with AES-128 or stronger, and retention controls for data that is processed only for a short time (Procedure, section 6).
* Confidential and Highly Confidential information "MUST NOT be kept indefinitely". Each type needs a defined retention period. Temporary customer information is wiped automatically within 180 days or less (Procedure, section 7).
* Secrets must not be in source code. They are deployed through secret management tools (Procedure, section 4.2).
* Employee names, email addresses and telephone numbers are MSI (Asset Policy, table 1).

What this changes:

* **Option 1 holds MSI.** The allowlist keeps assignee and required lgtms display names (1.2), and employee names are MSI. So the section 6 controls apply to the queue collection. Mothra is already declared MSI (`environments/production.yml`, `security:`, from conversation, not re-verified), so the controls apply to Mothra today (Inferred). Atlas's encryption cipher is not checked against the AES-128 minimum.
* **Ship items for Option 1 (team):** a documented-controls section in the runbook or the design; a TTL on done events and a fixed retention for failed events, 180 days or less.
* **Open check for Option 1:** whether the existing Okta sign-in logs meet "access ... must be logged". Read the logging and monitoring policy.
* **Option 1b gets two more other-team blockers:** a CISO risk assessment, and per-person access approval for the Customer Information in HELP payloads.
* **The principle in section 3** supports keys plus allowlist (Option 1) over full payloads (Option 1b).

## 2. Is the split brittle?

### 2.1 What the split is today

| Source / route | Rule in the memo | Why |
|-|-|-|
| `/jira/link` | Store as received | Payload is ids and link type names only (Splunk, 114,389 events in 30 days, from conversation, not re-verified) |
| `/jira/issue` | Keys + allowlisted changelog values; worker fetches fields | Free text in `issue` and `comment`; Jira DC has no changelog lookup by id |
| `/jira/version` | Not specified | Gap (1.3) |
| GitHub `pull_request` | Can move later with ids only | Handler fetches the PR again (`services/github/backport_approver.py:259-263`, from the handler survey, not re-verified) |
| GitHub `push`, Aha, Monday | Stay in the request; Option 1b later | Handlers read content that no API returns later (from the handler survey, not re-verified) |

### 2.2 Failure modes of the split, and whether a test catches them

| Failure mode | Effect | Test can catch it? |
|-|-|-|
| A handler starts to read a changelog field not on the allowlist | The value is empty, so the handler takes the wrong branch, with no error | Partly. A static test can compare string literals passed to `Changelog` accessors with the allowlist. It misses constants and variables, for example `CF.JUSTIFICATION` (1.2) |
| A handler starts to read other webhook-only data (`user`, `comment`, `timestamp`) | Missing in the rebuilt event | Yes, if a round-trip test sends each fixture through record and rebuild and compares the handler calls with the direct path. Only as good as the fixtures (`tests/data_samples/`) |
| The fetch returns newer fields than the event | A handler acts on a later state | No. It is a behavior change, not a bug a test finds (Inferred) |
| The fetch fails (deleted issue, permission, slow hub issue) | Retry, then `failed` | Yes, with a mocked Jira client |
| The inline fallback and the queued path drift apart | The fallback runs only when Atlas is down, so a drift shows up during an outage | Yes, with the same round-trip test. Every design keeps the inline path as the fallback, but only the rebuild designs make the two paths differ (Inferred) |
| Free-text field added to the allowlist by mistake | PII stored | Partly: a test can assert the allowlist has no known free-text field names |

### 2.3 Alternative (a): Option 1b for every source

One rule: encrypt the payload as received, decrypt in the worker, call the router unchanged.

Removed: the allowlist, the rebuild, the Jira fetch, state drift, the version and actor gaps, and the fallback drift. The worker path equals the inline path. All sources, including GitHub `push`, Aha and Monday, can move in the first release.

Added:

* Encryption. Explicit encryption is available on Community, Enterprise and Atlas ([manual encryption](https://www.mongodb.com/docs/manual/core/csfle/fundamentals/manual-encryption/), Documented). Python needs `pymongocrypt`, a wrapper for `libmongocrypt` ([CSFLE install](https://www.mongodb.com/docs/manual/core/csfle/install.md), Documented). A key vault collection, a master key, and rotation.
* The master key. A local key in a Kanopy secret is a static secret (baseline step 7). An AWS KMS key needs an AWS account, which brings back the Backstage-account problem from the memo (Inferred).
* Highly Confidential handling: MFA (met through Okta, user statement), UERs (not met, 1.9), logged and monitored access, 6-month audit retention (baseline step 8).
* Auditing. Not available on Free or Flex. Settings apply "across all clusters in the Atlas project" with a rolling update and at least one election per replica set. Read auditing (`auditAuthorizationSuccess`) "might severely impact cluster performance". Retention is not stated ([Atlas database auditing](https://www.mongodb.com/docs/atlas/database-auditing/), Documented). Auditing adds a 10% uplift to the hourly cost of all dedicated clusters in the project ([Atlas additional services](https://www.mongodb.com/docs/atlas/billing/additional-services/), Documented). The project holds other jobs' databases (from conversation, not re-verified), so the change reaches them too (Inferred).
* The user's principle: "we shouldn't be in the business of storing it." Option 1b stores it, encrypted.

Net: 1b removes more code complexity than it adds. But it moves the start date behind two other-team items (UER scope, the deployment policy) and a key-management choice. So it blocks the start (Inferred).

### 2.4 Alternative (b): keys + allowlist for every source

One rule in name, but each source needs its own allowlist and its own rebuild:

* GitHub `push`: commit messages and changed paths come only from the payload. A rebuild needs the before and after SHAs, which the model does not parse, then a compare call. A force push or a deleted branch can break it (handler survey, not re-verified; Inferred).
* Aha: `changes[]` old and new values, removed values on destroy, and `contributors[].user.name`. Mothra has no Aha audits client (handler survey, not re-verified). Whether Aha's API has an audits endpoint that returns them is not checked.
* Monday: `previousValue.url` on unlink, and `delete_pulse` for an item that no longer exists (handler survey, not re-verified).

Several "keys" would be content (Aha old names, goal names). Net: (b) gives the most brittleness: four allowlists, four rebuilds, and the 2.2 failure modes for each source.

### 2.5 Recommendation

Keep the split by source: Jira now, the other sources later. Remove the split inside Jira. Use one Jira rule:

1. Drop the `issue` and `comment` blocks.
2. In `changelog.items`, keep `field` always. Keep `from`/`to`/`fromString`/`toString` only for allowlisted fields (the full list in 1.2).
3. Keep everything else as received: `timestamp`, `webhookEvent`, `user.key`, `issueLink`, `version`.
4. In the worker, fetch `issue.fields` only when the original event had an `issue` block.

This one function handles issue, link and version events. Link events pass through unchanged because they have no `issue` block, and the actor and version gaps close. The failure modes in 2.2 stay, and two tests cover most of them: the static allowlist test and the record/rebuild round-trip test over the fixtures.

Do not move to Option 1b everywhere now. It is the simplest code, but it can't start until another team acts. Revisit it for GitHub `push`, Aha and Monday after the UER scope and the deployment policy are settled. Those sources are not part of the measured timeout problem: Monday had 21 events in 30 days (from conversation, not re-verified), and the incident was Jira.

## 3. What to do next

| # | Action | Owner | Blocker? |
|-|-|-|-|
| 1 | Decide the scope: edit the ticket Goal to Jira, or file a follow-up for the other sources | Team | Yes, for start |
| 2 | Adopt the single Jira rule (2.5); add resolution, priority, duedate, key, `components`, and raw `from`/`to` for assignee and sprint to the allowlist; keep `user.key` and `version` | Team | Yes, for start |
| 3 | Write the static allowlist test and the record/rebuild round-trip test | Team | Yes, for ship |
| 4 | One staging enqueue to check the service user's role on a new collection | Team (project owner if it fails) | Yes, for ship if it fails |
| 5 | Check one real 11.3 issue webhook for `changelog.items` (JRASERVER-79125) | Team | No |
| 6 | Wire the worker as a second `web-app` release | Team | No (work item) |
| 7 | Alerts and runbook, tested in staging | Team | No (work item) |
| 8 | Ask the Jira platform team to check webhook timeouts 30 days after rollout | Jira platform team | No; needed to close |
| 9 | File a ticket to put the Mana group in UER scope (gap Mothra already has) | Whoever runs Mana UERs | No for Option 1; yes for 1b |
| 10 | Get read access to the Secure Internal Deployment Policy | Enterprise Security | No for Option 1; yes for 1b |
| 11 | Separate tickets: `CF.JUSTIFICATION` match and `component`/`components` name (1.2) | Team | No |
| 12 | Write the documented-controls section and the retention periods (1.11) | Team | Yes, for ship |
| 13 | Read the logging and monitoring policy; confirm whether Okta sign-in logs cover access logging (1.11) | Team | Open check, for ship |
| 14 | Decide whether the allowlist keeps display names or only user keys (both are employee data, 1.11) | Team | No |
| 15 | Before Option 1b: CISO risk assessment and per-person access approval (1.11) | CISO team | No for Option 1; yes for 1b |
