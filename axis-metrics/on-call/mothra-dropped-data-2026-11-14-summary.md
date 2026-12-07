# Mothra missed Jira webhooks, 2026-11-14: what was lost and what to do

Written 2026-12-01. This is the short version. The evidence is in [mothra-dropped-data-2026-11-14.md](mothra-dropped-data-2026-11-14.md) (the "full doc"). It has all the queries, commands, code references, and links. The steps to check the open items are in [mothra-dropped-data-2026-11-14-verification.md](mothra-dropped-data-2026-11-14-verification.md).

"Measured" means a query, a command, a log, or code shows it. "Inference" means the data fits, but nothing shows it directly.

## Summary

On 2026-11-14, Jira created a batch of VULN tickets. Mothra did not receive the `created` webhooks for some of them. For those tickets, Mothra did not create the CLOUDP mirror tickets or their "causes" links. Product Security found the problem on 2026-11-25.

The data was lost in Jira, before it reached Mothra. When a webhook fails too many times, Jira stops sending to it for a period of time. Jira's logs show periods of 11 and 47 minutes for the Mothra webhooks. Jira does not send the events from those periods again (Measured: Atlassian docs). The failures came from slow responses. Jira stops waiting after 20 seconds. Mothra has two pods with one gunicorn worker each, and each request is processed before Mothra sends a response.

One Mothra webhook URL had a `$` in `${issue.key}`, which Jira does not support since Jira 10. A Jira platform engineer removed it on 2026-11-25. It did not cause the failures: Jira still filled in the key, and Mothra does not use the key in the URL.

We must recreate the missing mirrors. We must also add a queue in front of the worker, so that Mothra responds to Jira before the 20-second timeout. Mothra does not send data to Honeycomb, so the 2026-11-25 Honeycomb outage did not cause this loss.

## 1. Timeline

UTC first, then Pacific (PST, UTC−8).

| UTC | Pacific | Event | Basis |
|---|---|---|---|
| about 2025-05-11 | | The Jira platform team upgrades production to Jira 10 (IP-562). Starting with Jira 10, Jira does not accept `$` in webhook variables. The same upgrade loses the `WARNING: Mothra - Version Endpoint` webhook (IP-573). | Measured (IP-562, IP-573, Atlassian docs); the date is when IP-573 was opened |
| about 2026-10-02 | | Jira is upgraded from 10.3.22 to 11.3.11 (GETENG-9975). This upgrade does not change how Jira handles `$`. | Measured (ticket; exact cutover time not read) |
| 2026-11-14 to 11-15 | | 95 VULN tickets are created, mostly from Kondukto scans. VULN-6353 is created at 17:18:25 UTC. Mothra's logs show no incoming webhook for the affected tickets. | Measured (JQL count; PM's statement about the logs) |
| 2026-11-17 | | A pod disruption budget is added to Mothra (DEVPROD-47487, `e2d4b04e`). This is after the tickets were created. | Measured (git log) |
| 11-25 14:00 | 06:00 | Product Security reports that the VULN tickets do not have CLOUDP mirrors. | Slack |
| 11-25 20:41 | 12:41 | The DevProd AXIS PM asks the Jira team for help. | Slack |
| 11-26 01:18 | 11-25 17:18 | Jira log: "Webhook failed too many times. Skipping this webhook for the next 2818771ms" (47 min) for the URL that has `${issue.key}`. The request URL is `/jira/issue/$CLOUDP-431839`, so Jira filled in the key and kept the `$`. | Measured (Jira log in Slack) |
| 11-26 01:54 | 11-25 17:54 | Jira log: a skip of 677516 ms (11 min) for a URL that does not have `$`. | Measured (Jira log in Slack) |
| about 11-26 01:57 | about 11-25 17:57 | The Jira engineer removes the `$` from the `WARNING: Mothra - Issue Endpoint` webhook. The number of warnings decreases. Failures continue. | Slack |
| 11-26 02:12–02:14 | 11-25 18:12–18:14 | Jira log: 20,000 ms `SocketTimeoutException` on `/jira/link` and `/jira/issue/{issue.key}`. | Measured (Jira log in Slack) |
| 11-26 02:35 | 11-25 18:35 | The Jira engineer: "Mothra is unresponsive now." | Slack |
| 11-25 to 11-27 | | Mothra Grafana panel "Percent of Requests Handled Faster Than 500ms": `/jira/link` drops from about 80–90% to 10–48% four times. `/jira/issue` and `/aha` stay near 100%. | Measured ([screenshot in Slack](https://mongodb.slack.com/archives/C0BH4K37UQ1/p1796056645678689?thread_ts=1796054555.729059&cid=C0BH4K37UQ1), 2026-11-30 08:37 PST); the axis time zone is Inference |
| 11-30 16:02 | 08:02 | The two threads in C0BH4K37UQ1. A Mothra engineer confirms one worker per pod, no Mothra OOM, and alerts from the default Prometheus rules only. The thread proposes a queue in front of the worker. No one objects. | Slack |

## 2. Impact

### Did we lose data?

Yes. The lost data is the `created` webhook events for some of the VULN tickets from 2026-11-14 and 2026-11-15. Mothra did not receive them, so Mothra has no copy of them. The VULN tickets themselves are not lost.

| Data | Lost? | Basis |
|---|---|---|
| `created` webhooks for the affected VULN tickets | Yes. Mothra did not receive them. | Measured (no incoming call in Mothra logs) |
| CLOUDP mirror tickets and "causes" links | Not created. None of the 17 listed tickets has a linked issue on 2026-12-01. | Measured (JQL `issue in linkedIssues(...)`, with a control ticket) |
| The VULN tickets | No | Measured (VULN-6353 exists, status "Needs Triage") |
| Mothra data in Honeycomb | Mothra sends no data to Honeycomb | Measured (no Mothra dataset in 101 production datasets; no OTel code in the repo) |

### What the loss means for people

- The teams that own the CVEs did not get CLOUDP tickets, so they did not start work on them. The VULN tickets were still in "Needs Triage" on 2026-12-01.
- The problem continues. Jira logged skips and timeouts on 2026-11-26. The Grafana panel shows slow `/jira/link` requests through 2026-11-27. A new burst of tickets can cause the same loss.

### Some data may be recoverable

The VULN tickets are still in Jira, so Mothra can create the mirrors now. Jira cannot resend the lost webhooks (Measured: Atlassian docs). Mothra has its own re-run path: when someone adds the label `mothra-rerun` to a VULN ticket, Mothra runs the same handler as for a `created` event, and that handler creates the mirror (`mothra/jira_listeners/vuln.py`, `handle_enrichment_rerun`, line 379). Measured. It is safe to run the mirror step again:

- Mothra does not create a mirror if the VULN ticket already has a "causes" link (`mothra/jira_listeners/vuln.py`, `create_project_specific_vuln_ticket_if_needed`, lines 660–669). Measured.
- Mothra's duplicate check keeps a record for 48 hours only (`services/webhook_dedup.py:38`). The events are 17 days old, so the check does not stop them. Measured.

## 3. Why it happened

1. **Jira skips webhooks that fail too often.** After repeated failures, Jira stops sending to that webhook for minutes at a time. This is where the data was lost. (Measured: Jira logs.)
2. **Mothra responds too slowly.** Each pod runs one synchronous gunicorn worker (`--workers=1`, two replicas). Each handler runs to completion before Mothra sends a response. When a handler takes more than 20 seconds, Jira records a failure. (Measured: deploy config, `kubectl`, Jira logs.)
3. **No alert fired.** Mothra uses the default Prometheus rules and some Grafana checks. A Mothra engineer said that they are "not complete or perfect". Product Security found the problem 11 days later. (Measured: Slack.)

The `$` in the Issue Endpoint URL is not a cause. Jira sent requests such as `/jira/issue/$CLOUDP-431839` (Measured: Jira log). Mothra's route accepts any key in the URL (`mothra/app.py:185`). It reads the event from the request body, and its signature check covers only the body (`mothra/webhook_auth.py`). The key in the URL is used only for logs and the duplicate check (Measured: code). Mothra also created mirrors from this webhook after the Jira 10 upgrade, for example for VULN-5963 (Measured: Jira). No Mothra log for a `$` request was read (Inference).

Jira's logs from 2026-11-26 show Mothra responding too slowly and Jira pausing delivery as a result. We have not seen Jira's logs from 2026-11-14, so we cannot confirm that the same thing happened then. One other cause is possible: if both copies of Mothra were down at the same time, Jira could not reach Mothra. Until 2026-11-17, routine cluster maintenance could restart both copies together. We found nothing that shows this happened on 2026-11-14. (Inference.)

## 4. Remediation

### Step 1: Recreate the missing CLOUDP mirrors

Add the label `mothra-rerun` to each affected VULN ticket that has no "causes" link. On 2026-12-01, none of the 17 listed tickets had one. Product Security's list in Slack is cut off, so ask them for the full list first.

Add the label to one ticket first. Make sure that the CLOUDP mirror and the "causes" link appear. Then do the other tickets in small groups. The label change sends an `updated` webhook, and Jira can skip that webhook too if Mothra is slow.

The re-run also sets the due date, SLA status, description, summary, and assignee again. For tickets in "Needs Triage", this is the work that the lost `created` event would have done (Inference). The "causes" link check prevents duplicate mirrors.

### Step 2: Add a queue in front of the worker

Put a queue between the web requests and the worker. The web tier accepts the Jira webhook, adds the event to the queue, and responds at once. The worker processes the events from the queue. The 2026-11-30 thread proposed SQS, or RQ with Redis in Kanopy. Make a DEVPROD ticket for this work. No ticket exists now (JQL search, 2026-12-01).

### Step 3: Add an alert on `/jira/link` latency

The Grafana panel shows the problem, but no alert uses it. Add an alert when the share of `/jira/link` requests faster than 500 ms falls below a threshold. Keep it until the queue is in production.

### Step 4: Check the other Mothra webhooks

The Jira engineer said that two other Mothra webhooks use variables without `$`. Ask the Jira team to check whether Jira currently skips any Mothra webhook.

### Do not do these now

- **Do not make Mothra multithreaded.** A queue is less risky. It does not change how the handlers run.
- **Do not change the OTel collectors for this problem.** No Mothra data goes through them. The collector work stays in [DEVPROD-44596](https://jira.mongodb.org/browse/DEVPROD-44596).

## Open items

| Item | How to close it | Blocker |
|---|---|---|
| Which VULN tickets are affected? | Ask Product Security for the full list. The list in Slack is cut off. | None |
| Which failure dropped each 2026-11-14 webhook? | Ask the Jira platform team for `atlassian-jira.log` from 2026-11-14, if they still have it. Jira has no webhook history page. Compare it with the Splunk search in the verification doc. | Splunk needs the `10gen-kanopy-dbeng-pm-view` group |
| Was a Mothra pod unavailable on 2026-11-14? | Query Prometheus for pod readiness in `dbeng-pm`, 2026-11-14 14:00–20:00 UTC. | Thanos needs browser SSO |
