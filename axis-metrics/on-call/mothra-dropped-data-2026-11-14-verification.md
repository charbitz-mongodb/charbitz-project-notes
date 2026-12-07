# Verifying the unverified items, Mothra dropped webhooks 2026-11-14

Written 2026-12-01. Companion to [mothra-dropped-data-2026-11-14.md](mothra-dropped-data-2026-11-14.md) and the summary. Read-only checks; nothing was changed, posted, or filed.

"Measured" means a query, a command, a code read, or a doc text shows it in this session. "Inference" means the conclusion rests on interpretation.

## Item 1: Do VULN-6353 to VULN-6377 have CLOUDP mirror tickets or "causes" links today?

**Result so far: Measured — no. All 17 listed tickets have zero linked issues today (2026-12-01).**

Checked keys (the list from the Product Security message): VULN-6353, 6354, 6357, 6358, 6359, 6361, 6363, 6364, 6366, 6368, 6371, 6372, 6373, 6374, 6375, 6376, 6377.

### How to verify

1. Use the DevProd MCP gateway's `jira_search_issues` (read-only) with the `linkedIssues()` JQL function, one call per ticket:
   `issue in linkedIssues("VULN-6353")` — repeat for each key.
2. Validate the method with a control ticket that Mothra processed before the incident window. This step matters: an empty result can mean "no links" or "the function does not work here". Control: `issue in linkedIssues("VULN-5963")` returns `CLOUDP-455678` (the mirror with the "causes" link, link type "Problem/Incident"). So the function works on this instance, and an empty result is a real negative. Measured.
3. Cross-check by summary, because Mothra copies the VULN summary onto the mirror (`prep_caused_ticket` calls `set_summary(self.issue.summary)`, `mothra/jira_listeners/vuln.py`). Search all projects, not only CLOUDP: `summary ~ "CVE-2026-118581"`. For VULN-6353 this returns only VULN-6353 and VULN-6376. No mirror in any project. Measured.
4. In the Jira UI, the same check per ticket: open `https://jira.mongodb.org/browse/VULN-6353` and read the "links" panel on the right side; or open one ticket and use `https://jira.mongodb.org/rest/api/2/issue/VULN-6353?fields=issuelinks` in the same browser session.
5. Do not rely on the gateway's `jira_get_issue` for links: it omits `issuelinks` even when requested through its `fields` parameter. Measured: `fields: ["issuelinks"]` and `fields: ["issue_links"]` both returned no link data for VULN-6353.

### Access needed

- The DevProd MCP gateway Jira tools (caroline.harbitz has them). No extra grant.
- For the Jira UI or REST in a browser: an ordinary jira.mongodb.org login with SSO. Read access to VULN and CLOUDP projects. No admin rights needed.

### Result so far

Measured. The `linkedIssues()` queries for all 17 keys return empty, and the method is validated by the control. No mirror exists for any of the listed tickets as of 2026-12-01. This confirms the summary ("not created as of 2026-11-25. Status today not checked."); the status today is now checked. The summary does not need a correction.

Two side facts, both Measured:

- The direct REST call from this session fails: `GET https://jira.mongodb.org/rest/api/2/issue/VULN-6353?fields=issuelinks` with the environment token returns HTTP 404, and the same URL without a token also returns 404. The API path is blocked at the edge or needs VPN. Use a browser session instead.
- Mothra did create mirrors for some other tickets in the same window: CLOUDP-478043 to CLOUDP-478055 were created 2026-11-14 17:18 to 17:19 UTC, one minute after the VULN burst began (VULN-6353 created 17:18:25 UTC). So Mothra processed some `created` webhooks while others were lost.

### Sources

- DevProd MCP gateway `jira_search_issues`, `jira_get_issue`, `jira_list_link_types` (2026-12-01). Link type: "Problem/Incident" (id 10520), outward "causes".
- `mothra/jira_listeners/vuln.py`, `prep_caused_ticket` and `create_caused_ticket` (local repo `~/IdeaProjects/mothra`).
- Jira REST API returns in this session (see step 5).

## Item 2: Jira webhook invocation history for 2026-11-14, and can Jira DC resend a past invocation?

**Result so far: Measured from the official docs — the docs describe no invocation-history UI and no resend/replay feature for past webhook invocations. Invocation evidence lives in `atlassian-jira.log` only.**

### How to verify

1. Read the official docs (all fetched 2026-12-01):
   - Admin doc "Managing webhooks", Jira Data Center admin docs (applies to the current DC version, 11.3): <https://confluence.atlassian.com/adminjiraserver/managing-webhooks-938846912.html>. It says: "Log in as a user with the Jira Administrators. Under Advanced (the left-side panel), select WebHooks to open the Webhooks page, which shows a list of all existing webhooks." The page covers edit, delete, disable, and secrets. It says nothing about invocation history, retries, or resending.
   - KB "Tuning webhook performance parameters in Jira Data Center": <https://support.atlassian.com/jira/kb/tuning-webhook-performance-parameters-in-jira-data-center/>. Quotes:
     - "Jira considers a webhook invocation 'failed' if it fails to receive a valid, 2xx response."
     - "Backoff trigger count — webhooks.backoff.trigger.count — The maximum number of consecutive failures before a webhook is deemed unhealthy and subsequently skipped. A single successful dispatch will mark the webhook as healthy." Default 5.
     - "Backoff initial delay — webhooks.backoff.initial.delay.seconds — How long (seconds) an unhealthy webhook is skipped when first deemed unhealthy." Default 10.
     - "Backoff max delay — webhooks.backoff.max.delay.hours — The maximum duration for which an unhealthy webhook is skipped." Default 2.
     - On the processing queue: "Any additional pending requests will be dropped and unrecoverable." On the dispatch limit: "Any additional requests will be dropped and unrecoverable."
   - KB "Troubleshooting webhooks in Jira Data Center": <https://support.atlassian.com/jira/kb/troubleshooting-webhooks-in-jira-data-center/>. To see delivery attempts, enable DEBUG on `com.atlassian.webhooks` and read `atlassian-jira.log`. Again no history UI and no resend.
   - Developer doc "Webhooks" (server): <https://developer.atlassian.com/server/jira/platform/webhooks/>. On a missed delivery: "In this case, Jira will log an error in the log file `atlassian-jira.log`." No retry, history, or resend section.
2. For the invocation history of 2026-11-14: ask the Jira platform team to search `atlassian-jira.log` for `webhook-dispatcher` and `Skipping webhook invocation` on 2026-11-14, same as they did for 2026-11-25. Whether the 2026-11-14 lines still exist depends on the instance's log rotation. That retention is not public. Ask the Jira platform team. (Inference: the Jira team read 11-25 lines on 11-25, so retention is at least hours; 17 days is not known.)
3. For a resend: the docs show no way to replay a past invocation. Mothra has its own re-run path, so no resend is needed. Add the label `mothra-rerun` to a VULN ticket. Jira sends an `updated` webhook, and Mothra runs the same SCA or SAST handler that the `created` event runs, which includes `create_project_specific_vuln_ticket_if_needed` (`mothra/jira_listeners/vuln.py`: `handler()` line 1853, `handle_enrichment_rerun` line 379, SCA `handle()` line 1806, SAST `handle()` line 880; added in `11a3091e`, PLATFORMS-2063). Measured (code). An edit without this label does not create a mirror: the `updated` branch does not call the mirror step. Measured (code). The re-run also sets the due date, SLA status, description, summary, and assignee again. For tickets still in "Needs Triage", this is the work that the lost `created` event would have done. Inference.

### What this settles

- "Jira does not resend skipped events": the official docs support this. Skipped means not delivered; queued or over-limit events are "dropped and unrecoverable"; no doc mentions replay. This upgrades the claim from Inference to "Measured (doc text), for the documented behavior". It is still worth one confirmation from the Jira platform team, because doc absence is not instance proof.
- The measured skip windows in the incident (11 min and 47 min) sit inside the documented backoff range (initial 10 s, max 2 h, exponent 1.2). Consistent.

### Access needed

- Docs: public, no access needed.
- Instance logs for 2026-11-14: the Jira platform team (Global Enterprise Technology). They hold Jira Administrators and log access. Ask in the existing thread C0UK2L7RC or file through their queue.
- Webhook admin UI `https://jira.mongodb.org/plugins/servlet/webhooks` (URL pattern measured from the internal Hyperion thread; staging instance uses `/plugins/servlet/webhooks#88`): needs the "Jira Administrators" global permission. The Jira platform team grants it; do not request it for a read-only check.

### Sources

- The four doc URLs above (fetched 2026-12-01 via the Confluence REST content API).
- Slack thread C0UK2L7RC (Jira team, 2026-11-25) for the log evidence and the webhook name.
- CLOUDOPS-17823 for the internal precedent: after a webhook outage, deliveries resumed only going forward after disable/re-enable; no past events were replayed.

## Item 3: Mothra container logs for 2026-11-14 in Splunk

**Result so far: index and retention Measured from docs and the Mothra repo; the search itself not run (no Splunk access in this session).**

### How to verify

1. Index: Kanopy names the index after the namespace plus the environment suffix. For namespace `dbeng-pm` in prod the index is `dbeng-pm-prod`. Measured twice: the Kanopy logging doc, and Mothra's own release checklist, which links to `index=dbeng-pm-prod source=mothra-web-app`.
2. Source/sourcetype: `source="mothra-web-app"` (the deployment name), or `sourcetype="kube:container:mothra-web-app"` (Kanopy pattern `kube:container:<container>`). Indexed fields include `namespace`, `pod`, `container_name`, `cluster_name`.
3. Route names, from the code (Measured, `mothra/app.py`): the real routes are `/jira/issue/<issue_key>` (line 187), `/jira/link` (line 257), `/jira/version/<project_key>/<version_id>` (line 222), plus `/aha/`, `/github/`, `/monday/`. There is no `/jira/vuln` route. The `created` webhook for a VULN ticket arrives as `POST /jira/issue/VULN-<n>`.
4. Splunk query for incoming create webhooks in the affected window (2026-11-14 14:00 to 2026-11-16 00:00 UTC):

   ```
   index=dbeng-pm-prod source="mothra-web-app" earliest="11/14/2026:14:00:00" latest="11/16/2026:00:00:00"
   "POST /jira/issue/VULN"
   | timechart span=10m count
   ```

5. Check which of the affected keys appear at all (any log line, so the comment-processing mentions that a Mothra engineer saw are separated from the missing `created` POSTs):

   ```
   index=dbeng-pm-prod source="mothra-web-app" earliest="11/14/2026:14:00:00" latest="11/16/2026:00:00:00"
   ("VULN-6353" OR "VULN-6354" OR "VULN-6357" OR "VULN-6358" OR "VULN-6359" OR "VULN-6361"
     OR "VULN-6363" OR "VULN-6364" OR "VULN-6366" OR "VULN-6368" OR "VULN-6371" OR "VULN-6372"
     OR "VULN-6373" OR "VULN-6374" OR "VULN-6375" OR "VULN-6376" OR "VULN-6377")
   | rex "VULN-(?<vuln>\d+)"
   | stats count by vuln, source
   ```

   A key with comment mentions but no `POST /jira/issue/VULN-<key>` line is a dropped-create signal.

6. Retention: the Kanopy logging doc says production indexes keep 90 days of daily searchable retention. 2026-11-14 is 17 days before 2026-12-01, so the window is inside retention. Measured (doc).

### Access needed

- Splunk at <https://mongodb.splunkcloud.com> with browser Okta SSO.
- Index read access comes from the Okta group `10gen-kanopy-dbeng-pm-view` (view access to the dbeng Splunk indexes), granted through MANA resource <https://mana.corp.mongodbgov.com/resources/666a001448efb30123b4748b>. The admin group `10gen-kanopy-dbeng-pm` (namespace admin plus index view) is restricted to Mothra maintainers; the view group is enough for these searches. Request the view group through MANA; the Mothra team owns the resource.

### Sources

- Kanopy docs, "Logging in Kanopy": <https://kanopy.corp.mongodb.com/docs/observability/logging/> (index naming, retention, indexed fields).
- Mothra `docs/CONTRIBUTE.md` (Splunk URL, `index=dbeng-pm-prod source=mothra-web-app`, Okta groups).
- `mothra/app.py` routes.

## Item 4: Live Grafana/Prometheus data — `/jira/link` latency panel, dashboard time zone, pod readiness 2026-11-14 14:00 to 20:00 UTC

**Result so far: the PromQL is Measured from the Mothra repo. The dashboard queries, time zone, and the 2026-11-14 data are not run — they need a browser SSO session. kubectl access to Prometheus/Thanos is ruled out (Measured).**

### How to verify

1. The metrics behind the dashboard (Measured, `mothra/prometheus_config.py` and `docs/OBSERVABILITY.md`):
   - `mothra_http_request_duration_seconds` — Histogram, labels `route`, `method`, buckets include `0.5`. Introduced 2026-07-31 (commit `b362fe79`, DEVPROD-37553), so it existed on 2026-11-14.
   - The `route` label is the Flask rule, not the path: `/jira/link`, `/jira/issue`, `/metrics`, `/home`. Measured (`docs/OBSERVABILITY.md` and the hardcoded labels in `app.py`).
   - The "Percent of Requests Handled Faster Than 500ms" panel is therefore, in Prometheus syntax:

     ```
     100
       * sum by (route) (rate(mothra_http_request_duration_seconds_bucket{route="/jira/link", le="0.5"}[5m]))
       / sum by (route) (rate(mothra_http_request_duration_seconds_bucket{route="/jira/link"}[5m]))
     ```

   - The panel's exact query is visible in the Grafana UI: open the dashboard, click the panel title, then Edit. The query text and the legend appear there.
2. Dashboard time zone: it is a dashboard setting, not a server default. Two ways to read it:
   - UI: open the dashboard, open the time picker (bottom right of the top bar), then "Change time settings". The "Time zone" field shows the setting ("Default" means the browser's zone; UTC shows UTC).
   - API: `GET /api/dashboards/uid/2GOuhah7z` on grafana.corp.mongodb.com with a browser session; the response holds the dashboard JSON with the time zone option. API tokens do not work on this Grafana (browser CorpSecure cookie only; Measured in the 2026-11-25 investigation). Until read, keep the summary's label ("axis time zone is Inference").
3. Pod readiness in `dbeng-pm` for 2026-11-14 14:00 to 20:00 UTC. Open Grafana Explore (<https://grafana.corp.mongodb.com/explore>, prod data source, browser SSO) or the Thanos UI (<https://thanos.prod.corp.mongodb.com>; `prometheus.prod.corp.mongodb.com` redirects there), set the time range, and run:

   ```
   kube_pod_status_ready{namespace="dbeng-pm", pod=~"mothra-web-app-.*", condition="true"}
   increase(kube_pod_container_status_restarts_total{namespace="dbeng-pm", pod=~"mothra-web-app-.*"}[6h])
   kube_deployment_status_replicas_available{namespace="dbeng-pm", deployment="mothra-web-app"}
   ```

   The first query answers "was a pod unavailable": a pod dropping out of `condition="true"`, or available replicas below 2, in the window.
4. kubectl route: ruled out. Measured with `kubectl auth can-i` on context `api.prod.corp.mongodb.com`: `list pods` and `create pods/portforward` in namespace `monitoring` are both denied; `get pods` and port-forward in `dbeng-pm` are allowed. Prometheus and Thanos run in `monitoring`, so a port-forward to their query endpoints is not possible with current access. Port-forwarding Mothra's own `/metrics` in `dbeng-pm` works but shows only current values, nothing for 2026-11-14.
5. Retention: local Prometheus on prod keeps 7 days (`retention: 7d`, `10gen/platform` `data/cluster/prod/prometheus.yaml`), with the Thanos sidecar uploading blocks to S3. The 2023 prod Prometheus postmortem states prod stores about 90 days of metrics; the Thanos store holds downsampled data for about 1 year. 2026-11-14 is 17 days back, so the data is in Thanos, not in local Prometheus. The browser route in step 3 queries Thanos, so it covers the window. Measured (config and docs); the exact Thanos object-store retention on prod should be confirmed by the Kanopy team if this matters later.

### Access needed

- Grafana or Thanos browser session: Okta SSO plus VPN, plus Grafana access to org 63. The Mothra dashboard lives under the dbeng-pm org; membership in `10gen-kanopy-dbeng-pm` or the Grafana viewer group for that org (`10gen-kanopy-dbeng-pm` per the prod Grafana config) grants it. Request through MANA like the Splunk view group.
- Prometheus/Thanos via kubectl: not grantable usefully here; browser access is the working route. If direct API access is wanted later, ask the Kanopy (data platform) team for query access to the `monitoring` namespace, not to Mothra.

### Sources

- `mothra/prometheus_config.py`, `mothra/app.py`, `docs/OBSERVABILITY.md` (local repo).
- `kubectl auth can-i` results (2026-12-01).
- Kanopy docs "Custom metrics" and "Application Telemetry" (<https://kanopy.corp.mongodb.com/docs/observability/custom_metrics/>, `/docs/observability/application_telemetry/`); `10gen/platform` `docs/kanopy-observability/metrics.md` (Thanos endpoints and components).
- `10gen/platform` `data/cluster/prod/prometheus.yaml` (retention 7d, Thanos S3 bucket); 2023-08-22 prod Prometheus postmortem (90 days in prod); VictoriaMetrics investigation doc (Thanos S3 about 1 year downsampled).
- The Grafana org routing note in `10gen/employees` (grafana.corp.mongodb.com accepts browser CorpSecure cookies only).

## Open after this pass

| Item | Status |
|---|---|
| Mirrors for the 17 tickets | Closed. Measured: none exist (2026-12-01). |
| Jira resend of past invocations | Closed at doc level: no resend feature documented. Instance log retention for 2026-11-14 still needs the Jira platform team. |
| Splunk evidence for 2026-11-14 | Method ready, queries written. Needs the `10gen-kanopy-dbeng-pm-view` Okta group. |
| Grafana/Prometheus data for 2026-11-14 | Method ready, PromQL written. Needs a browser SSO session. kubectl route ruled out. |
