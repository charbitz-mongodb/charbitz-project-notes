# Mothra dropped Jira webhooks, 2026-11-14 — evidence

Written 2026-12-01 by Caroline Harbitz. Read-only investigation; nothing was changed. All Slack quotes are paraphrased and attributed by role; every thread is linked.

## TL;DR on the framing question

The Slack threads in `C0BH4K37UQ1` do **not** describe a loss caused by the 2026-11-25 Honeycomb ingest outage. They describe Jira→Mothra webhooks that were never delivered, for VULN tickets created 2026-11-14. The dropped data is Jira webhook events (VULN ticket creations), not telemetry. Mothra sends nothing to Honeycomb, so the Honeycomb outage could not have dropped Mothra data. The two events merely share the same investigation thread on 2026-11-25 (PST afternoon, after Honeycomb recovered at 18:07 UTC).

## Sources read

1. Slack `C0BH4K37UQ1` thread p1796054615.553619 ("Are we checking for availability of the Mothra back end?", 2026-11-30 08:03 PST, 30 replies).
2. Slack `C0BH4K37UQ1` thread p1796054555.729059 ("Can someone tell me about the Mothra back end? The Jira team tells us we're missing webhooks because Mothra is timing out", 2026-11-30 08:02 PST, 5 replies).
3. Slack `C0UK2L7RC` thread p1795639319.182769 (April → Jira team, 2026-11-25 12:41 PST, 8 replies) — the Jira-side log evidence.
4. Slack `C69UXN1CP` thread p1795615211.682419 (Product Security request via Sharon Torello, 2026-11-25 06:00 PST, 2 replies) — the affected ticket list.
5. Mothra repo `~/IdeaProjects/mothra` (10gen/mothra): config, app, Jira handlers, dedup guard, git log.
6. Live cluster (read-only kubectl, prod context `api.prod.corp.mongodb.com`, namespace `dbeng-pm`).
7. Honeycomb MCP: workspace context + full production dataset list (2026-12-01).
8. Jira: GETENG-9975, IP-573 (via Glean), VULN-6353, JQL searches (via DevProd gateway; the direct `mcp__jira__jira_get_issue` tool returned 401).

## What the Slack threads say (by role)

**Product Security request (2026-11-25 06:00 PST, C69UXN1CP).** Ask Product Security forwarded a question: a list of VULN tickets (VULN-6353, 6354, 6357–6359, 6361, 6363, 6364, 6366, 6368, 6371–6373, 6374, 6375, 6376, 6377 — "6356..." truncated in the message) "don't have any CLOUDP attached to them". These tickets should generate mirror issues on the CloudP project and did not. The Ask-Sage bot guessed a missing `project_per_repo` entry in `services/jira/issues/vuln.py`; no one confirmed that, and the Jira-side evidence below points elsewhere.

**The DevProd AXIS PM (2026-11-25 12:41 PST, C0UK2L7RC).** "It looks like all of these were delivered in the same window on Nov 14th. We can't find the incoming webhook call we were supposed to get from Jira in our logs." I.e., the VULN tickets were created in one window on 2026-11-14, and Mothra's logs show no incoming webhook POSTs for them.

**A Jira platform engineer (2026-11-25 14:18–18:35 PST, same thread).** Found in the Jira log:

```
2026-11-26 01:18:52,378+0000 webhook-dispatcher:thread-23 DEBUG
  Skipping webhook invocation [75b17126-…] to <https://mothra.corp.mongodb.com/jira/issue/${issue.key}>
  (Webhook failed too many times. Skipping this webhook for the next 2818771ms)
2026-11-26 01:18:47,455+0000 webhook-dispatcher:thread-38 WARN
  Request to <https://mothra.corp.mongodb.com/jira/issue/$CLOUDP-431839> resulted in an error:
  Webhook failed too many times. Skipping this webhook for the next 2823694ms
```

Quoted Atlassian docs: "Starting with Jira 10, webhook variable substitution no longer accepts the `$` character." The engineer removed the `$` from the webhook (named `WARNING: Mothra - Issue Endpoint (DO NOT MODIFY)`) on 2026-11-25 ~17:57 PST and said the WARN count dropped, but failures continued without the `$`:

```
2026-11-26 01:54:33,633+0000 ... Request to <https://mothra.corp.mongodb.com/jira/issue/BF-42155>
  resulted in an error: Webhook failed too many times. Skipping this webhook for the next 677516ms
2026-11-26 02:13:59,928+0000 ... Webhook invocation [cbac1668-…] to <https://mothra.corp.mongodb.com/jira/link>
  failed ... java.net.SocketTimeoutException: 20,000 milliseconds timeout on connection http-outgoing-142806 [ACTIVE]
2026-11-26 02:12:14,866+0000 ... Webhook invocation [929b05c5-…] to <https://mothra.corp.mongodb.com/jira/issue/{issue.key}>
  failed ... java.net.SocketTimeoutException: 20,000 milliseconds timeout
```

And: "Mothra is unresponsive now." Also noted: two other Mothra webhooks use substitution without `$`.

**The same two threads, 2026-11-30 (C0BH4K37UQ1).** Key messages:

- PM: Jira is seeing timeouts at 20,000 ms; last week VULN tickets were not assigned because "we didn't get a request from Jira so the workflow never triggered"; the Jira team said "we tried but Mothra timed out". Asks: "So I am looking for evidence that we'd even know timeouts are occurring."
- A Mothra engineer: pods are running, in the `dbeng-mp` namespace (the deploy config says `dbeng-pm`; the Slack spelling is a typo). "Maybe ingress rules?"
- Another Mothra engineer spot-checked one ticket and did find log mentions — the Mothra engineer who owns the VULN workflow explained: "those are expected, that's when Mothra processed the comment on the ticket. However, it never processed the original creation of the VULN ticket which is when it's supposed to created and link the CLOUDP ticket." On monitoring: "The default Prometheus rules are on, and there's also checks in Grafana for different behaviors. They're not complete or perfect though. There hasn't been prioritization to fix it or move to Honeycomb." Hypotheses offered: "It's possible this is before the PDB and a pod wasn't available so the request got stuck. It's also possible a request took a long time and the Jira request was never handled due to a single worker implementation."
- Asked about recent OOM errors, the same engineer: "No OOM in Mothra, that was Backstage. Yes everything is a single threaded gunicorn worker. When we took over Mothra we only tossed the idea around of changing that. To be honest there's been no desire from leadership to have those types of things prioritized."
- Another engineer: "IIRC the whole thing is single threaded... I think the only parallelism is the two pods."
- A third engineer found the Grafana dashboard [Mothra application metrics](https://grafana.corp.mongodb.com/d/2GOuhah7z/mothra-application-metrics?orgId=63). The PM's reaction to it ([with a screenshot](https://mongodb.slack.com/archives/C0BH4K37UQ1/p1796056645678689?thread_ts=1796054555.729059&cid=C0BH4K37UQ1)): "Oof, that's not pretty."
- Remediation direction: an SQS (or RQ + Redis in Kanopy) queue between Jira's webhooks and the single-threaded worker. PM: "The goal is just to decouple the web requests from the single threaded worker. That feels less risky than trying to make Mothra multithreaded." The PM is socializing it with the team's lead ("Already am", 09:06 PST 2026-11-30). No DEVPROD ticket exists yet (JQL search 2026-12-01, see below).

## The Grafana screenshot (measured)

[Screenshot posted in Slack](https://mongodb.slack.com/archives/C0BH4K37UQ1/p1796056645678689?thread_ts=1796054555.729059&cid=C0BH4K37UQ1) on 2026-11-30 08:37 PST, from the Mothra application metrics dashboard, panel **"Percent (%) of Requests Handled Faster Than 500ms"**, x-axis 2026-11-24 00:00 → 2026-11-30 00:00, series per route: `/home`, `/metrics`, `/jira/link`, `/jira/issue`, `/aha`:

- `/jira/issue` (orange) and `/aha` (red) sit at ~99–100% almost the whole week.
- `/jira/link` (light blue) sits at ~78–90% and drops repeatedly: to ~22% around 11/25 evening, ~22% at 11/26 00:00 UTC, ~10–12% near 11/26 midday UTC, and ~48% at 11/27 00:00 UTC, each followed by a slow recovery over hours.

So the slow route is `/jira/link`, matching the Jira-side 20-second timeouts to `/jira/link`. The screenshot is shared with Pacific-time awareness not stated; the x-axis labels read as UTC (the dips align with the Jira log timestamps of 2026-11-26 01:18–02:14 UTC).

## Mothra source (file:line, local repo at `~/IdeaProjects/mothra`)

- `environments/production.yml`: `GUNICORN_CMD_ARGS: --workers=1 --bind=0.0.0.0:8080 --timeout=3600`; `replicaCount: 2`; `podDisruptionBudget: minAvailable: 1` (added after the incident — see git log); `resources: limits.memory 1Gi, requests 750Mi`; ingress host `mothra.dbeng-pm.prod.corp.mongodb.com`; `metrics: enabled: true, path: /metrics`; probes comment: "gunicorn runs a single sync worker... so one in-flight webhook blocks /healthz and tight thresholds would restart pods mid-request."
- `mothra/app.py` (read 2026-12-01): `/jira/issue/<issue_key>` route at line 187; `_dispatch_with_dedup` at line 80 runs the handler synchronously inside the request. A 500 from the handler releases the dedup reservation so a genuine retry reprocesses; duplicates answer 200.
- `services/webhook_dedup.py`: `TTL_SECONDS = 48 * 60 * 60` (line 38) — dedup reservations expire after 48 hours. Fail-open design: if the store is unreachable, the event is processed anyway. Introduced in commit `d0ca3dd3` (2026-07-29, DEVPROD-37857).
- `mothra/jira_listeners/vuln.py` `handler()` at line 1834: on `action == "created"` and type `Vulnerability`, dispatches to `SCAVulnHandler` (line 1541) or `SASTVulnHandler` (line 776). Both inherit `NewVulnHandler.create_project_specific_vuln_ticket_if_needed` (line 638): if the repo has a `project_per_repo` mapping (e.g. `CLOUDP`, `services/jira/issues/vuln.py` line 151), and the VULN issue has no existing "causes" link, it creates the mirror ticket and a "causes" link (`create_caused_ticket`, line 700). If a causes link already exists it returns without creating — the mirror step is safe to re-run.
- No Honeycomb/OTel code: `grep -rni "honeycomb|otel|opentelemetry"` over `*.py`, `*.yml`, `*.toml` returns nothing.

## Commands run and their results

- `git log --oneline --since=2026-11-01 --until=2026-11-25` (mothra): the only operational change near the window is `e2d4b04e` "DEVPROD-47487: Add pod disruption budget to Mothra web app (#2357)", committed 2026-11-17 10:41 EST — three days after the drop window, matching the engineer's "before the PDB" hypothesis.
- `kubectl --context api.prod.corp.mongodb.com -n dbeng-pm get deploy mothra-web-app -o jsonpath=...`: replicas 2, container args `--workers=1 --bind=0.0.0.0:8080 --timeout=3600` — the deployed config matches the repo. `get pods` shows the usual cronjob pods; the web-app pods were not individually inspected (restart counts reset on deploy, so they say nothing about 2026-11-14).
- Honeycomb `get_workspace_context` + `get_environment(production)` (2026-12-01): 101 datasets in `production`; none named `mothra` or similar. The dataset list matches the shared collector's consumers in [honeycomb-outage-otel-collector-oom-2026-11-25.md](honeycomb-outage-otel-collector-oom-2026-11-25.md) (evergreen, spruce, parsley, backstage, mongod/mongos/resmoke, devprod-mcp-gateway, ...). Conclusion: Mothra emits no telemetry to Honeycomb, and its business data (Jira webhooks) never touches Honeycomb. No Honeycomb queries around the outage window can show anything about Mothra.
- Jira (DevProd MCP gateway): `VULN-6353` — created `2026-11-14T17:18:25.923+0000`, type Vulnerability, status "Needs Triage". JQL `project = VULN AND created >= "2026-11-14 00:00" AND created <= "2026-11-15 23:59"` → 95 issues, mostly Kondukto-sourced Vulnerability and Static Code Analysis Finding tickets, consistent with a scan burst on Nov 14–15. The gateway does not return `issuelinks`, so I could not check whether the affected tickets have CLOUDP mirrors today. The direct Jira MCP tool (`mcp__jira__jira_get_issue`) failed with 401 (expired token).
- JQL `project = DEVPROD AND (summary ~ "mothra webhook" OR summary ~ "mothra timeout" OR summary ~ "mothra queue")`: no open ticket covers this incident or the queue proposal. Closed/backlog items found: DEVPROD-45844 (Sentry check-in timeouts, closed), DEVPROD-44584 (dedup key release, closed), DEVPROD-44778 (dedupe race conditions, backlog), DEVPROD-37561 (stale webhooks, closed).
- Glean search surfaced the Jira upgrade history: [GETENG-9975](https://jira.mongodb.org/browse/GETENG-9975) "Jira upgrade from v10.3.22 to v11.3.11" (Done, last updated 2026-10-02) and [IP-573](https://jira.mongodb.org/browse/IP-573) "Webhooks lost when upgrading Jira to v10" (P1 incident, closed: only 85 of 225 webhooks migrated correctly; Atlassian bug JRASERVER-78741; the list of lost webhooks includes `WARNING: Mothra - Version Endpoint (DO NOT MODIFY)` and two disabled Mothra dev webhooks). IP-573 was opened 2025-05-11 and is caused by [IP-562](https://jira.mongodb.org/browse/IP-562) "Upgrade the Jira-Production instance to Jira v10" (created 2025-03-18). So production has been on Jira 10, and the `$` rule has applied, since about 2025-05-11. GETENG-9975 starts from 10.3.22, so it did not introduce the `$` rule. The wiki post ["Jira 11 upgrade"](https://wiki.corp.mongodb.com/spaces/TOGETHER/blog/2026/08/03/559778664/Jira+11+upgrade) exists.

## Reconstructed chain of failure (inference where marked)

1. Production moved to Jira 10 around 2025-05-11 (IP-562, IP-573) and to 11.3.11 around 2026-10-02 (GETENG-9975). The `$` rule dates from Jira 10. Under it, Jira filled in `{issue.key}` and kept the `$`: the log shows a request to `/jira/issue/$CLOUDP-431839` (Measured: log line). That URL still reaches Mothra. The route `/jira/issue/<issue_key>` (`mothra/app.py:185`) accepts it, `issue_router(event_json)` reads the issue from the body, and `verify_webhook` checks an HMAC over the body only (`mothra/webhook_auth.py`). The URL key is used for logs, Sentry tags, and the dedup key (Measured: code). The error on the `$` log line is the skip message, not a `$` error. So the `$` is not a cause of the failures. No Mothra log for a `$` request was read; that part is Inference.
2. When deliveries to that webhook fail repeatedly, Jira's `DefaultWebhookDispatcher` puts the webhook in a backoff state and **skips** further invocations — measured skip windows in the logs are ~11 minutes (677,516 ms) to ~47 minutes (2,818,771 ms). Invocations skipped this way are never delivered and are not retried as individual events (Measured: the log lines; "skipping this webhook for the next Nms" semantics is inference from the message text).
3. Separately, Mothra answers too slowly under load: one sync gunicorn worker per pod, two pods, and every handler runs synchronously inside the request (`environments/production.yml`; `mothra/app.py` line 80). Jira's webhook HTTP timeout is 20,000 ms, and its logs show 20-second `SocketTimeoutException`s to `/jira/link` and `/jira/issue/{issue.key}` on 2026-11-26 01:12–02:14 UTC (Measured: Jira logs quoted in Slack). The Grafana panel shows the share of `/jira/link` requests faster than 500 ms falling to 10–48% at four points (Measured: screenshot).
4. On 2026-11-14, a burst of ~95 VULN tickets was created (Measured: JQL count). The create webhooks for the affected subset never arrived at Mothra (Measured: PM's statement that Mothra's logs show no incoming call; no CLOUDP mirrors exist for those tickets as of 2026-11-25). Which failure mode dropped them (backoff from timeouts, or a pod unavailable before the PDB) is not determined per ticket (Inference; the timeouts are measured, and the PDB was added after the window).

## What is recoverable

- The dropped events are Jira issue-created webhooks. The payloads are reconstructable: the VULN tickets still exist in Jira with their original content.
- Mothra's mirror step is safe to re-run: `create_project_specific_vuln_ticket_if_needed` skips creation when a "causes" link already exists (`mothra/jira_listeners/vuln.py` line 660–669), so re-delivery cannot duplicate mirrors (Measured: code).
- Mothra's dedup guard would not block a replay: reservations expire after 48 h (`services/webhook_dedup.py` line 38) and the affected events are 17 days old (Measured: code + dates).
- Delivery mechanism for a replay: Jira DC's webhook admin UI records invocations and supports resending (Inference — not verified against this instance); otherwise any Jira edit that re-fires the webhook with the original `action=created` payload, or a small one-off script in Mothra's `one_off_scripts` pattern, would re-trigger the handler. Not attempted (read-only investigation).
- Whether the mirrors were already created for the listed tickets between 2026-11-25 and today could not be checked: the DevProd Jira gateway does not return `issuelinks`, and the direct Jira MCP tool is returning 401.

## Access gaps

- Grafana (browser SSO) — the live [Mothra application metrics](https://grafana.corp.mongodb.com/d/2GOuhah7z/mothra-application-metrics?orgId=63) board; only the Slack screenshot was read.
- Prometheus/Thanos for `dbeng-pm` — Mothra pod restarts, gunicorn worker utilization, and `/jira/*` request durations around 2026-11-14 15:00–20:00 UTC were not pulled. The board's panels exist; the queries are visible in Grafana with a browser login.
- Splunk — Mothra container logs for 2026-11-14 (no Splunk MCP access, same as the 2026-11-25 investigation).
- Jira's own webhook invocation history for 2026-11-14 (Jira admin UI; the Jira team read it on 2026-11-25).
- Jira issue links on the affected VULN tickets (no working Jira credential in this session for `issuelinks`).
