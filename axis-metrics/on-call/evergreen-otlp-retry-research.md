# Do the Evergreen app server and agent retry OTLP telemetry the collector refuses?

Research for DEVPROD-48223 (adding `memory_limiter` to the devprod-otel-collector). Work item: "Confirm that the Evergreen OTLP exporter retries refused data."

Researched 2026-12-01. All code citations are read-only source reads; Honeycomb queries were run read-only against the `production` environment. Nothing was posted or written outside this file.

## Answer

| Signal | Sender | Transport / exporter | Retries refused data? | Retry budget per batch | After the budget is used up |
|---|---|---|---|---|---|
| Traces | App server (`service.name=evergreen`), `initTracer` | gRPC, `otlptracegrpc`, default client config | Yes, by default | Bounded by the batch processor's 30s export timeout (default retry config allows up to 1 min, but the batch processor cancels the export context at 30s) | Batch is dropped; the error goes to the SDK error handler, which Evergreen wires to `grip.Error` ("otel error") |
| Traces | Agent (`service.name=evergreen-agent`), `initOtel` | gRPC, `otlptracegrpc` over a shared `grpc.ClientConn`, default client config | Yes, by default | Same as above (default batch span processor, 30s export timeout) | Same as above |
| Traces | Agent task-output upload (`build/OTelTraces` files) | gRPC, raw `otlptrace.Client.UploadTraces`, default client config | Yes, by default, per 512-span batch | Only the client's retry budget (~1 min) applies; there is no batch processor timeout on this path. A failed upload aborts the file's remaining batches, and the task-output directory is removed afterward, so anything still unuploaded is deleted | Records lost |
| Metrics | Agent (`startMetrics`) | gRPC, `otlpmetricgrpc` with a periodic reader (15s interval, 30s timeout set in code) | Yes, by default | 30s (the periodic reader's export timeout, set to `exportTimeout` in `agent/otel.go`) | That collection interval's datapoints are dropped; error goes through `otel.Handle` |
| Metrics | App server | None. The app server does not create an OTLP metrics exporter; the collector scrapes Evergreen container metrics via the `prometheus` receiver (`evergreen-metrics` federate job) | n/a | n/a | n/a |
| Logs | App server, agent | None. Neither process has an `otlplog`/`sdklog` dependency; `go.mod` (`/tmp` clone of evergreen-ci/evergreen at `db168ad1`) lists only `otlptracegrpc`, `otlpmetricgrpc`, and the SDK trace/metric packages. App and agent logs go to Splunk through grip senders. The collector's `docs/data-flow.md` says the same: "Our logging is nearly entirely done in Splunk. We do not use the logging features of OTel very much, if at all." | n/a | n/a | n/a |

Short version: for the signals Evergreen's own SDKs send (traces, and agent metrics), the answer is yes — the OTLP gRPC exporters run with the SDK default retry configuration, which is enabled and retries `Unavailable` (the status the collector returns for a `memory_limiter` refusal). The retry window per batch is short: about 30s for span batches, about 1 min worst case. The 1.1M refused log records from the 2026-11-25 incident were not sent by Evergreen at all, so that incident neither confirms nor refutes the retry behavior empirically (see "What the 2026-11-25 incident data shows").

## How refusal reaches the sender

Chain verified in opentelemetry-collector v0.136.0 (`a2b837e7af3f3ca67c8c7dd725f3b8867e85d27a`):

1. `memorylimiterprocessor` returns the plain error `memorylimiter.ErrDataRefused` ("data refused due to high memory usage") from `ConsumeTraces`/`ConsumeMetrics`/`ConsumeLogs` (`processor/memorylimiterprocessor/memorylimiter.go:58,73,88,103`; error defined at `internal/memorylimiter/memorylimiter.go:26-28`). It is not a `consumererror` permanent error.
2. The OTLP receiver converts the consume error to a gRPC status with `errors.GetStatusFromError` (`receiver/otlpreceiver/internal/errors/errors.go:16-28`): if the error is not already a gRPC status and is not permanent, it gets `codes.Unavailable` ("Default to a retryable error", per the OTLP spec). The same mapping is applied for traces, metrics, and logs (`receiver/otlpreceiver/internal/{trace,metrics,logs}/otlp.go` around line 48: "NonPermanent errors will be converted to codes.Unavailable").
3. A downstream exporter `sending_queue` full (`ErrQueueIsFull`, `exporter/exporterhelper/internal/queue/queue.go:37`) is also a plain error, so it reaches the sender the same way: `codes.Unavailable`. This matches the incident, where `otelcol_receiver_refused_log_records` and `otelcol_exporter_enqueue_failed_log_records` stepped together.
4. The collector does not attach a `RetryInfo` detail to these statuses, so the client falls back to its own backoff schedule.

OTel Go SDK v1.39.0 (`6ce14298b9d58647295280560205307768400496`), which is what Evergreen pins (`go.opentelemetry.io/otel/* v1.39.0` in `go.mod`):

- Default retry config (`exporters/otlp/otlptrace/otlptracegrpc/internal/retry/retry.go:20-26`): `Enabled: true`, `InitialInterval: 5s`, `MaxInterval: 30s`, `MaxElapsedTime: 1m`. The same generated defaults exist for `otlpmetricgrpc`. Note the SDK default retry budget is 1 minute, not the 5 minutes the collector's own `retry_on_failure` default uses.
- Retryable gRPC codes (`exporters/otlp/otlptrace/otlptracegrpc/internal/retry` evaluate in `client.go:276-306`): `Canceled`, `DeadlineExceeded`, `Aborted`, `OutOfRange`, `Unavailable`, `DataLoss` are retryable; `ResourceExhausted` is retryable only when the server attaches a `RetryInfo` throttle delay (the collector does not). Everything else (`Internal`, `InvalidArgument`, `Unauthenticated`, ...) is not retried.
- So a `memory_limiter` refusal → `Unavailable` → retried, with exponential backoff 5s/10s/20s capped at 30s per wait.
- Exhaustion: when `MaxElapsedTime` (1m) is exceeded or the caller's context is canceled first, `RequestFunc` returns `"max retry time elapsed: ..."` and the batch is discarded (`retry.go:80-84`).
- Span-batch specifics (`sdk/trace/batch_span_processor.go`): defaults are queue 2048 batches, batch size 512 spans, schedule delay 5s, export timeout 30s (lines 20-27). Each export runs under a 30s `WithTimeoutCause` (line 293), which caps the retry loop for span batches at roughly 3 attempts (t=0, ~5s, ~15s). A span dropped because the queue is full is counted in the processor's `dropped` counter (line 426) and reported only through `global.Debug` ("exporting spans ... total_dropped"); it does not go through `otel.Handle`. A batch whose export ultimately fails does surface through `otel.Handle` (line 352 area).
- Metric specifics (`sdk/metric/periodic_reader.go`): a failed periodic export is passed to `otel.Handle` (line 191) and that interval's datapoints are gone.

Evergreen installs its own `otel.ErrorHandler` in both processes, so export failures that reach the SDK land in Evergreen's log pipeline as `grip.Error(... "otel error")` (`environment.go:1131-1133` for the app server, `agent/otel.go:88-90` for the agent) — i.e. Splunk, not Honeycomb.

## Evergreen exporter configuration (citations)

All paths relative to evergreen-ci/evergreen at `db168ad14cad3978a36e17226a7bf3145ffb2a19` (main, 2026-12-01). No `WithRetry`, custom batcher, or queue-size override exists anywhere in the repo.

- App server traces — `environment.go` `initTracer` (lines 1081-1143): gated on `settings.Tracer.Enabled`; resource `service.name=evergreen`; `otlptracegrpc.NewClient` with only endpoint + insecure-or-API-key options (lines 1100-1110); `sdktrace.NewTracerProvider(sdktrace.WithBatcher(exp), ...)` (lines 1125-1131) — all batch processor settings are SDK defaults. Internal-DNS deployments use `settings.Tracer.CollectorInternalEndpoint` (`config_tracer.go:15`) with `WithInsecure()`.
- App server startup traces — `operations/service_web.go` `startupTracerProvider` (lines 47-68), same exporter, endpoint from the `TraceEndpoint` env var.
- Agent traces — `agent/otel.go` `initOtel` (lines 62-107): gated on `opts.TraceCollectorEndpoint` (delivered in agent setup data, `apimodels/agent_models.go:255`); one `grpc.DialContext` with TLS shared by all signals; `otlptracegrpc.NewClient(otlptracegrpc.WithGRPCConn(...))` (line 77); `WithBatcher` (line 83) — defaults again; `service.name=evergreen-agent` (`hostResource`, lines 552-556).
- Agent metrics — `agent/otel.go` `startMetrics` (lines 109-132): `otlpmetricgrpc.New(ctx, WithGRPCConn(...))` (line 114) with a periodic reader at `exportInterval` = 15s and `WithTimeout(exportTimeout)` = 30s (lines 34-35, 126).
- Agent task-output trace files — `agent/internal/taskoutput/otel.go` `run` (lines 45-97): reads collector `file`-exporter JSON from `build/OTelTraces`, batches at `trace.DefaultMaxExportBatchSize` (512) to fit the 4MB gRPC message limit (lines 79-87, 110-119), uploads with a plain `otlptracegrpc` client (`agent/agent.go:576`). On any failed batch the worker returns and the file is not removed; but `Directory.Run` then calls `os.RemoveAll(d.root)` unconditionally (`agent/internal/taskoutput/directory.go:110-118`), so a file that failed mid-upload is deleted with the directory. The only retry is the client's in-call default retry per batch.

Collector config for reference (10gen/devprod-otel-collector at `a2247e9`, which is the DEVPROD-48223 commit itself, merged to main; whether it is deployed to staging/prod yet is not checked here): `environments/values.yaml` defines `memory_limiter` (check_interval 1s, limit_percentage 80, spike_limit 20) first in every receiver-fed pipeline (lines 69-74, 391-462), and `otlp/honeycomb` with a byte-sized `sending_queue` (lines 279-287).

## What the 2026-11-25 incident data shows

All queries below were run 2026-12-01 against Honeycomb environment `production` (team `mongodb-4b`); run_pks are given so results can be reopened.

1. Only log records were refused. In dataset `metrics`, 14:00-16:00 UTC: `MAX(otelcol_receiver_refused_spans_total)` stayed 0 the whole window, while `MAX(otelcol_receiver_refused_log_records_total)` stepped from 0 starting ~15:23 and kept stepping until ~15:32 (run `nCgySaNevPU`, https://ui.honeycomb.io/mongodb-4b/environments/production/datasets/metrics/result/nCgySaNevPU). The cumulative counters use the `_total` suffix on that date; the non-`_total` variants (`otelcol_receiver_refused_log_records`) are 0 there and were last written 2026-11-30, consistent with a metric-name change at the 0.136.0 upgrade. Note for future queries: the metric is cumulative, so read the step, not the level; peak step observed 33,804.67 (sample-rate weighted).
2. Export failures: `send_failed_log_records`/`send_failed_spans` stepped from ~14:45 through ~15:35, `enqueue_failed_log_records` stepped ~15:23-15:32, `enqueue_failed_spans` stayed 0 (run `mVeQbyXkxjy`). So the outage sequence was: Honeycomb export failures from ~14:45, collector queue absorbing, queue full + memory pressure → receiver refusing log records 15:23-15:32.
3. The refused log records are not Evergreen's. In dataset `evergreen`, records with `severity_code` present (log records) have no `service.name=evergreen` or `evergreen-agent` at all in 15:00-16:00 (0 rows; run `2U18kzh8Lvo`). Sampled log records are Kubernetes events and container logs from operator e2e test clusters — namespaces like `a-1795620552-*`, `kind-control-plane` events for `mongodb-kubernetes-operator` tasks — carrying an `evergreen.task.id` attribute (runs `tayBeWDoSSb`, `AVNzB4eS1Ph`). The sender is a per-task log shipper inside operator e2e tasks, which is not the Evergreen app server or agent SDK. Which component that is (it looks like a collector agent DaemonSet inside the task's kind cluster) is unconfirmed.
4. The reported "service.name evergreen ~10.6M record spike at 15:23" counts spans, not log records — the `evergreen` dataset mixes both, and spans carry `service.name`. Span volume was near zero from ~15:00 to 15:22 and jumped to 100k-1.2M weighted records/min from 15:23 through ~15:45 (run `u8bNh9Srw3j`). Since spans were never refused by the receiver and never failed to enqueue, this pattern fits backlog release: the collector's `otlp/honeycomb` sending queue held spans during the Honeycomb outage and flushed them after recovery, with original event timestamps. (Inference, not verified.) The earlier 15:00-15:23 low counts are explained by Honeycomb dropping data it could not ingest during the outage. For comparison, the same hours on 2026-11-24 ran 1.1M-4.9M weighted spans per 5 minutes (run `ChssPGdhoW3`), so the post-recovery plateau is in the normal busy range.
5. Because spans were never refused on 2026-11-25, the incident contains no empirical test of whether Evergreen's span exporter retries a receiver refusal. The retry answer rests on the code reading above.

## Verification queries (to run when needed)

Honeycomb, environment `production` (all read-only):

1. Refusals per collector, per minute:
   - Dataset `metrics`, granularity 60s. `MAX(otelcol_receiver_refused_log_records_total)`, `MAX(otelcol_receiver_refused_spans_total)`, `MAX(otelcol_receiver_accepted_log_records_total)`, `MAX(otelcol_receiver_accepted_spans_total)`, breakdown by `service.instance.id` (collector pod) if per-pod behavior matters. Read deltas of the cumulative counters between consecutive minutes. A step in refused with no later matching accepted increase means data was lost.
2. After a future memory_limiter rollout, the retry check: for a window where refused spans step up, verify the accepted-spans counter keeps rising afterward by about the refused amount (within ~1-2 minutes of backoff plus queue flush). If refused rises and accepted flatlines, senders gave up. Do this breakdown by `receiver` (`otlp`) and `transport` (`grpc` vs `http`).
3. Evergreen span catch-up: dataset `evergreen`, `COUNT` filtered `service.name=evergreen` and `service.name=evergreen-agent`, granularity 60s, compared with the same hour on adjacent days. During a refusal window, a retrying sender shows no event-time hole (backfilled by retries); a non-retrying sender shows a permanent hole at the refusal timestamps.
4. SDK export-error logs (method, not runnable here): Evergreen wires `otel.Handle` to `grip.Error` with the wrapper text "otel error" in both processes. Those messages go to the app's/agent's Splunk output, not to Honeycomb. In Splunk, search the Evergreen app index (and the agent/task log paths) for `"otel error"`, `"max retry time elapsed"`, `"exporter export timeout"`, and `"rpc error.*Unavailable"` around the incident window. The index name was not looked up in this session (see Gaps).

Staging reproduction (code-level test idea, not run):

1. Deploy the DEVPROD-48223 collector config to staging.
2. Run a load generator that mimics the app server: an OTel Go v1.39.0 SDK with `otlptracegrpc` defaults, pointed at the staging collector, pushing steady span volume.
3. Force the refusal path: either shrink the collector pod's memory limit so `memory_limiter` trips, or (cleaner) point the exporter at an unreachable endpoint to fill `sending_queue`, then watch `otelcol_receiver_refused_spans_total` step while the sender is still producing.
4. Verify the SDK side with the generator's `otel error` output: within ~30s of each refusal burst, either a retry succeeds (accepted counter catches up) or the run logs `max retry time elapsed` and the batch is gone. That measures the real durability window rather than trusting the 1-minute default.

## Gaps / what remains unverified

- No empirical confirmation that the Go SDK retries a real receiver refusal: the 2026-11-25 incident refused only log records, which Evergreen does not send. The staging reproduction above would close this.
- Which component ships the K8s logs/events with `evergreen.task.id` into the `evergreen` dataset, and whether it retries (its 1.1M refused records are the concrete data-loss case from the incident). The image set (`otel-collector-opentelemetry-collector-agent` pods in a `honeycomb` namespace inside task clusters) suggests a per-task collector agent, unconfirmed.
- Whether the DEVPROD-48223 commit (`a2247e9`) is deployed to staging/production yet; the research used it as the source of truth for the future config.
- Splunk index/search not run: the Evergreen app log index was not identified in this session. The `"otel error"` search in the Splunk method section would confirm dropped-batch messages from the 2026-11-25 window (spans were buffered collector-side that day, so `max retry time elapsed` messages are not expected from that incident specifically).
- `MaxElapsedTime` is 1 minute in the v1.39.0 default retry config. Older OTel Go documentation versions state 5 minutes for some exporters; the value cited here was read from the pinned source (`retry.go:24`), but the otlpmetric and otlptrace templates were spot-checked rather than byte-diffed against each other.

## Sources

- evergreen-ci/evergreen `db168ad14cad3978a36e17226a7bf3145ffb2a19`: `environment.go` (initTracer 1081-1143), `agent/otel.go` (initOtel 62-107, startMetrics 109-132, hostResource 552-565), `agent/internal/taskoutput/otel.go` (run 45-97), `agent/internal/taskoutput/directory.go` (Run 99-119), `agent/agent.go` (line 576), `operations/service_web.go` (47-68), `config_tracer.go` (15), `apimodels/agent_models.go` (255), `go.mod` (otel v1.39.0 lines 49-56).
- opentelemetry-go v1.39.0 (`6ce14298b9d58647295280560205307768400496`): `exporters/otlp/otlptrace/otlptracegrpc/internal/retry/retry.go` (20-26, 68-99), `exporters/otlp/otlptrace/otlptracegrpc/client.go` (276-306), `exporters/otlp/otlpmetric/otlpmetricgrpc/internal/retry/retry.go` (22-25), `sdk/trace/batch_span_processor.go` (20-27, 293, 352, 426), `sdk/metric/periodic_reader.go` (185-191).
- opentelemetry-collector v0.136.0 (`a2b837e7af3f3ca67c8c7dd725f3b8867e85d27a`): `receiver/otlpreceiver/internal/errors/errors.go` (16-28), `receiver/otlpreceiver/internal/{logs,metrics,trace}/otlp.go` (~44-52), `processor/memorylimiterprocessor/memorylimiter.go` (58, 73, 88, 103), `internal/memorylimiter/memorylimiter.go` (26-28), `exporter/exporterhelper/internal/queue/queue.go` (33-37), `consumer/consumererror/error.go` (147-169).
- 10gen/devprod-otel-collector `a2247e9`: `environments/values.yaml` (memory_limiter 69-74, exporters 268-302, pipelines 391-462), `docs/data-flow.md` (logging statement, line 48-50), `CLAUDE.md`.
- Honeycomb queries (environment `production`): run_pks `nCgySaNevPU`, `mVeQbyXkxjy`, `u8bNh9Srw3j`, `ChssPGdhoW3`, `2U18kzh8Lvo`, `tayBeWDoSSb`, `AVNzB4eS1Ph`, `o9gecxz6Xau`, `whomN5QuXMG`.
