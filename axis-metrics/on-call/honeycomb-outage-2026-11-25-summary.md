# Honeycomb outage, 2026-11-25: what happened to our OTel collectors

Written 2026-11-30. This is the short version. The evidence is in two files in this folder:

- [honeycomb-outage-otel-collector-oom-2026-11-25.md](honeycomb-outage-otel-collector-oom-2026-11-25.md) (the "full doc"). It has all the queries, commands, and links.
- [honeycomb-canvas-investigation-2026-11-25.md](honeycomb-canvas-investigation-2026-11-25.md) (the "canvas"). It is a copy of Honeycomb's AI investigation. One of its conclusions is wrong; see "Timeline", row 15:22.

"Measured" means a query, a command, or a log shows it. "Inference" means the data fits, but nothing shows it directly.

## Summary

On 2026-11-25, Honeycomb rejected most incoming data for about one hour (14:32–15:24 UTC). For the last 10 minutes of that hour (15:14–15:24 UTC), it rejected all incoming data. Our collectors kept the rejected data in memory and tried to send it again. When Honeycomb rejected all data, memory on the collectors climbed to the 4 GiB container limit. Kubernetes then killed each of the 14 collectors for exceeding the limit (OOMKilled) and restarted it. All 14 kills happened within 91 seconds (15:22–15:23 UTC), 1–2 minutes before Honeycomb accepted data again.

As a result, about 5.0 million spans and 1.16 million log records never reached Honeycomb. Honeycomb stored every event that it accepted, so the loss happened in our collectors, which dropped the events that Honeycomb rejected. The collectors' exports to S3 and Splunk reported no failures. Honeycomb caused the outage. Our collector configuration made the impact worse: it has no setting that stops a collector before it runs out of memory.

Additionally, this was not a one-time event. On 2026-11-10, a traffic surge with no outage caused 20 OOM kills. All 35 collector restarts in the last 30 days were OOM kills. A small configuration change fixes this.

## 1. Timeline

All times are on 2026-11-25. UTC first, then Pacific (PST, UTC−8).

| UTC | PST | Event | Basis |
|---|---|---|---|
| ~14:25 | 06:25 | Our collectors start to fail when they send to Honeycomb. | Measured: first span drops at 14:30. Drops occur 5 minutes after the first failure. |
| 14:30–14:32 | 06:30–06:32 | The worst 2 minutes of the day for span drops: 367,960 spans. | Measured |
| 14:32 | 06:32 | Honeycomb's status page reports severe ingest degradation. | Honeycomb status page |
| 14:35 | 06:35 | Alert "Export failures (spans) spiking" fires in #devprod-axis-alerts. | Measured (Slack) |
| 14:39 | 06:39 | The Honeycomb send queue starts to fill and empty again and again (0–200 of 1000). | Measured |
| 15:02, 15:12 | 07:02, 07:12 | Alert "Queues are Growing" fires two times. | Measured (Slack) |
| 15:12–15:18 | 07:12–07:18 | The 14 collectors stop reporting their own metrics. They continue to run. | Measured. The gap occurs because the collectors drop their own metrics too. |
| 15:14 | 07:14 | Honeycomb pauses all ingest. In the same minute, memory on all 14 collectors starts to climb from ~0.7–1.1 GB. | Honeycomb status page; measured (Thanos container memory) |
| 15:17–15:23 | 07:17–07:23 | Memory on the 14 collectors reaches ~3.4–4.2 GB (limit: 4.29 GB). | Measured (Thanos container memory) |
| 15:17:44–15:17:59 | 07:17:44–07:17:59 | The autoscaler adds 4 pods. Their memory also climbs fast, to 3.1–4.0 GB by 15:23. All 4 survive. | Measured (Thanos pod creation times and container memory) |
| ~15:20 | ~07:20 | The Honeycomb log queue becomes full (1000 of 1000). New log records are refused. | Measured |
| 15:22:04–15:23:35 | 07:22:04–07:23:35 | Kubernetes kills all 14 original collector pods because they use too much memory (OOMKilled). All 14 kills occur in 91 seconds. Each container restarts in its pod. The canvas says "no OOM kill". That is wrong. | Measured (Thanos: termination reason and time per pod; kubectl for `cc7sq`) |
| 15:23–15:28 | 07:23–07:28 | Alert "Metrics dashboard: health checks stopped" fires and resolves. | Measured (Slack) |
| 15:23–15:25 | 07:23–07:25 | The largest burst of refused log records. These are Kubernetes events and container logs from test clusters, sent by a per-task log shipper. They are not from Evergreen's own telemetry. This burst starts after the memory climb, so it is not the main cause of the kills. | Measured (canvas and Honeycomb); "not the main cause" is inference. |
| 15:24 | 07:24 | Honeycomb accepts data again. Memory on the collectors drops to ~0.6 GB in 2 minutes. | Measured |
| 15:25:00 | 07:25:00 | The autoscaler adds 6 more pods. Their memory stays near 0.5 GB. The fleet now has 24 pods. | Measured (Thanos pod creation times and container memory) |
| 15:34 | 07:34 | Alert "Memory pressure / OOM risk" fires. This alert starts the Slack thread. | Measured (Slack) |
| 15:35 | 07:35 | Alert "Export failures (spans) spiking" resolves. | Measured (Slack) |
| 15:49 | 07:49 | Alert "Memory pressure / OOM risk" resolves. | Measured (Slack) |
| 15:54 | 07:54 | The team identifies the Honeycomb outage in #devprod-axis-alerts. The first impact estimates follow in the thread: collector OOM kills and about 5M dropped spans. Both estimates are later confirmed. | Slack |
| 18:07 | 10:07 | Honeycomb marks the incident resolved. | Honeycomb status page |

There was no deployment on 2026-11-25. The last production deploy was on 2026-11-23 (Drone #520, commit `9496174b`).

## 2. Impact

### Did we lose data?

Yes, in Honeycomb. For S3 and Splunk, the exporters reported no failures. The 14 OOM kills also deleted data that was still in memory, before any exporter got it. No metric counts that data so its size is not known.

| Data | Failures reported by the exporter | Basis |
|---|---|---|
| Spans (traces) | 4,980,079 on `otlp/honeycomb`, and 1,771 on `otlp/refinery` | Measured. The real number is a little higher, because counters reset when a collector restarts. |
| Log records | ~1.16 million (1,123,507 refused because the queue was full, and 38,219 failed after retries) | Measured |
| S3 copy (`awss3/traces`, `awss3/logs`) | 0 | Measured |
| Splunk (`splunk_hec/mcp-gateway`) | 0 | Measured |

Honeycomb stored every event that it accepted. During the outage, it rejected new events. Our collectors could not hold the rejected events until Honeycomb recovered, so the collectors dropped them.

### What the loss means for people

- Traces and logs from Evergreen, Spruce, Parsley, Backstage, mongod/resmoke, and the MCP gateway have gaps in Honeycomb. The gaps are from about 14:25 to 15:30 UTC on 2026-11-25.
- The metrics dashboard health-check telemetry stopped for about 10 minutes.
- Nobody reported a problem to a customer or a user. Nothing customer-facing broke.

### Some data may be recoverable

These two points are inference. Do a check before you rely on them.

- **Spans:** each span goes to Honeycomb and to S3 at the same time. S3 had 0 failures. Thus, most of the 5 million spans that Honeycomb did not get are probably in the S3 data pipes. Spans that were in memory when a pod was killed are not in S3 either.
- **Logs:** the collector refused 1.1 million log records and returned a retryable error to the sender. These records are Kubernetes events and container logs from test clusters, sent by a per-task log shipper. If that shipper sent them again, some arrived later. Which component ships these logs, and whether it retries, is not yet known.

## 3. Why it happened

Honeycomb's failure was not ours. These parts are in our control:

1. **The collectors have no memory safety limit.** A collector can pause intake for a moment when its memory runs low. Ours do not. They keep taking in data until Kubernetes kills them. OpenTelemetry recommends this safety limit for every collector, and our configuration does not turn it on.
2. **The queue of unsent data has no size limit in bytes.** Each collector holds up to 1,000 groups of data that wait to be sent. A group can be small or large, so nobody knows in advance how much memory a full queue uses.
3. **When Kubernetes kills a collector, the data that it holds is gone.** Kubernetes stops the process at once, with no chance to save anything. The collector can save its queue to disk, but we have not turned that feature on.

This exact same issue has happened before. In July 2026 a commit increased the memory request and said "We're having OOMKills in production" (commit `8691d2af`). In the 30 days to 2026-11-30, the collector containers restarted 35 times. All 35 restarts were OOM kills (measured in Thanos):

- 2026-11-09, 21:01 UTC: 1 OOM kill.
- 2026-11-10 to early 2026-11-11 UTC: 20 OOM kills on 14 pods. 6 pods were killed two times, at about 21:35 and 23:45 UTC (13:35 and 15:45 PST). These times match two of the memory alerts.
- 2026-11-25: 14 OOM kills, one on each pod.

On 2026-11-10 there was no Honeycomb outage. An emergency server release sent a large burst of telemetry. The memory alert fired three times that day, at up to 4.42 GB. Thus, the collectors run out of memory under a traffic surge alone. This is the second fleet-wide OOM event in about two weeks.

## 4. Remediation

These are the proposed steps, in order of value.

"Do nothing" does not seem like a good option. The fleet was OOM-killed two times in about two weeks: on 2026-11-10 (traffic surge, no outage) and on 2026-11-25 (Honeycomb outage). Steps 1 and 2 are small, and they stop the whole fleet from dying in both cases.

### Step 1: Add a memory limit inside the collector

- In `environments/values.yaml` (repo `10gen/devprod-otel-collector`), add `memory_limiter` as the first processor in each pipeline.
- Set the environment variable `GOMEMLIMIT` to about 80% of the 4 GiB limit (about 3200MiB).
- Result: when memory is high, the collector refuses new data for a short time. It does not die.
- Tradeoff: refused data is lost if the sender does not retry. Today the collector dies, and it loses all of its queued data.

### Step 2: Set an explicit queue size in bytes

- On the Honeycomb exporters, set `sending_queue` with `sizer: bytes`.
- Choose a `queue_size` that fits below the memory limit from step 1.
- Result: the largest queue becomes a number that we chose, rather than a pre-configured default value.

### Step 3: Verify that senders retry refused data

- Evergreen's own telemetry retries refused data for about 30 seconds, then drops it. This applies to traces from the app server and the agent, and to agent metrics. Evergreen does not send logs to the collector. See [evergreen-otlp-retry-research.md](evergreen-otlp-retry-research.md).
- Identify the log shipper that sends the test-cluster Kubernetes logs, and find out if it retries refused data. These were the 1.1 million log records refused on 2026-11-25.
- When a sender retries, refused data arrives late and is not lost. This makes step 1 safe.

### Step 4: Test the change in staging before production

- In staging, block the collector's traffic to Honeycomb for 10 minutes.
- Monitor memory, refused data, and restarts.
- Pass: memory stays below the limit, and no pod is OOMKilled.

### Step 5: Clean up the alerts

- Alert `7i6UYWZYJXm` ("dropping spans on Export") fired on 2026-11-10, but it did not fire on 2026-11-25. The exporter names changed after the 2026-11-13 deploy. Examine its query, then fix it or remove it under [DEVPROD-44596](https://jira.mongodb.org/browse/DEVPROD-44596).
- The other three alerts fired correctly. "Queues are Growing" gave about 20 minutes of warning.

### Do not do these now

- **Do not add disk queues (`file_storage`) yet.** They add a volume to each pod. For a 10-minute outage, the queue holds only minutes of data. Do this again only if a longer outage occurs.
- **Do not increase the 5-minute retry limit yet.** The queue cannot hold data longer than that until steps 1 and 2 are done.

## Open items

| Item | How to close it | Blocker |
|---|---|---|
| Does S3 have the spans that Honeycomb is missing? | Query the S3 data pipes for spans from 14:25–15:30 UTC. Compare the counts with Honeycomb. The difference also shows how much data the OOM kills deleted from memory. | No known blockers; not started |
| Which component ships the test-cluster Kubernetes logs, and does it retry refused data? | Find the per-task log shipper that tags logs with `evergreen.task.id`, then read its exporter retry settings. | No known blockers; not started |
| Does Honeycomb's follow-up report include sender-side retry or queue guidance? | Read the report on the [incident page](https://status.honeycomb.io/incidents/ry1gjcjn4nq7) when it is published. | Report not yet published |
