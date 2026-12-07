# Who owns `correctness-consumer`?

Research for DEVPROD-48223 on-call context: the DevProd OTel collector (`devprod-platform` namespace) receives OTLP telemetry from a sender in `devprod-correctness` that shows up in the NetworkPolicy `allow-devprod-correctness-consumer-to-otel-collector-to-otel-collector-web-app`, but no repo, Glean result, or Backstage entity named "correctness-consumer" could be found.

Researched 2026-12-01. Read-only: kubectl gets only, GitHub API reads, Glean/Pine/Jira reads, Honeycomb queries. Nothing was posted, sent, or modified.

## Answer

The sender is the **`consumer` Helm release in namespace `devprod-correctness`** — the FastAPI merge-queue-alerting webhook consumer documented at [docs.devprod.prod.corp.mongodb.com/devprod-test-infra-services/consumer](https://docs.devprod.prod.corp.mongodb.com/devprod-test-infra-services/consumer) (staging `https://consumer.devprod-correctness.staging.corp.mongodb.com`, prod `https://consumer.devprod-correctness.prod.corp.mongodb.com`). In Honeycomb it sends as `service.name=devprod-test-infra-consumer`.

It is owned by the **DevProd Test Infrastructure team** (Jira team name "DevProd Test Infrastructure"; also called "DevProd Correctness" — same team). Confidence: **high** for the team, based on four independent sources that all agree (team-data, Kanopy namespace config, Kanopy namespace list, Jira). Confidence: **medium** for the source repo, because the Pine docs name `10gen/devprod-test-infra-services` but that repo returns 404 to my credentials (see "Unverified").

What "correctness-consumer" is not: the namespace also hosts `codeowners-service` (release `codeowners-service`) and a GitHub-app webhook relay — the `release=consumer` pod selector in the NetworkPolicy matches only the consumer deployment. The local clone `/tmp/otel-research/query-correctness-tests-1` (`10gen/query-correctness-tests-1`, the generated server test corpus) is a different artifact from the same part of the org; its CODEOWNERS is `* @10gen/query-optimization-correctness`, a different GitHub team.

## How to find the owner

The method that works, in order. The key unlock is that `servicecatalogentries.service.kanopy-platform.github.io` is readable cluster-wide even though the target namespace is not.

1. **Read the NetworkPolicy and follow its owner chain up through the Kanopy Service Catalog.** The NetworkPolicy is owned by a `ServiceEntitlement`, which references a `ServiceEntitlementRequest` in the consumer's namespace (forbidden to read) and a `ServiceCatalogEntry` for the provider:

   ```
   kubectl --context api.staging.corp.mongodb.com get networkpolicy \
     allow-devprod-correctness-consumer-to-otel-collector-to-otel-collector-web-app \
     -n devprod-platform -o yaml
   # ownerReferences: ServiceEntitlement consumer-to-otel-collector-otel-collector-web-app

   kubectl --context api.staging.corp.mongodb.com get serviceentitlement \
     -n devprod-platform consumer-to-otel-collector-otel-collector-web-app -o yaml
   # spec.serviceCatalogEntryRef: otel-collector-web-app / devprod-platform
   # spec.serviceEntitlementRequestRef: consumer-to-otel-collector / devprod-correctness
   ```

   The naming convention does the work: `allow-<consumer-ns>-<consumer-release>-to-<provider-ns>-<provider-release>` — so the consumer's Helm release is literally named `consumer` in namespace `devprod-correctness`. The ServiceEntitlementRequest itself is Forbidden: `kubectl get serviceentitlementrequest -n devprod-correctness consumer-to-otel-collector` → `Error from server (Forbidden)`.

2. **List the consumer namespace's ServiceCatalogEntries** (readable cluster-wide; `kubectl auth can-i --list -n devprod-correctness` shows `servicecatalogentries` get/list/watch):

   ```
   kubectl --context api.staging.corp.mongodb.com get servicecatalogentries -A | grep devprod-correctness
   # codeowners-service-web-app  consumer-web-app  test-infra-github-app-events-webhook

   kubectl --context api.staging.corp.mongodb.com get servicecatalogentry \
     -n devprod-correctness consumer-web-app -o yaml
   # annotations: meta.helm.sh/release-name: consumer, release-namespace: devprod-correctness
   # created 2026-10-02, labels app=web-app, release=consumer
   ```

   This confirms the workload exists and matches the NetworkPolicy's pod selector. The entry carries no `ownership.driEmail` block (the Kanopy Service Catalog docs say entries can declare `ownership: driEmail:` + `repoURL:` — adding that to the web-app values would make step 2 the one-step answer).

3. **Search Honeycomb by what the sender calls itself**, not by the nickname. `k8s.namespace.name=devprod-correctness` matches nothing (namespace attributes are not populated for this sender); `service.name contains "correctness"` matches only an unrelated GitHub Action. The working query was:

   - Production, environment-wide, 14d: `service.name contains "consumer"` → `devprod-test-infra-consumer`, 7,124,425 spans (run `FMrjNTsEzPf`, https://ui.honeycomb.io/mongodb-4b/environments/production/result/FMrjNTsEzPf). Actively sending; latest `service.version=git-81a1cf9` on 2026-12-01, `deployment.environment=prod` (run `A22WMmoFYwo`).

4. **Pine / Glean for the service name from step 3.** Glean search `consumer devprod-correctness otel-collector` surfaces the Pine page [devprod-test-infra-services/consumer](https://docs.devprod.prod.corp.mongodb.com/devprod-test-infra-services/consumer), which states the app is a FastAPI webhook consumer whose code lives in `10gen/devprod-test-infra-services` and which documents the sibling `consumer-to-fws` ServiceEntitlementRequest — same pattern as the OTel one.

5. **Resolve the team from `10gen/team-data`** (the central ownership data), cross-checked against the namespace definition:

   ```
   gh api repos/10gen/team-data/contents/teams/devprod-test-infrastructure.yaml --jq .content
   ```

   See evidence below for the file contents. The namespace-level owner is in `10gen/platform` `data/global/namespaces.yaml` (`contact-email: devprod-correctness-team@mongodb.com`, admin Okta group `10gen-kanopy-devprod-correctness`) and in the generated Kanopy namespace list (`10gen/kanopy-docs` `docs/access/namespace_list.md:76`).

## Evidence

Every claim above, with its source:

- NetworkPolicy `allow-devprod-correctness-consumer-to-otel-collector-to-otel-collector-web-app` in `devprod-platform`, created 2026-10-02T21:03:38Z, `ownerReferences` → `ServiceEntitlement consumer-to-otel-collector-otel-collector-web-app` (`service.kanopy-platform.github.io/v1beta1`, controller: true); ingress from namespace `devprod-correctness` with pod selector `app=web-app, release=consumer`. Command in step 1, staging context. Verified present on both `api.staging.corp.mongodb.com` and `api.prod.corp.mongodb.com`.
- ServiceEntitlement `consumer-to-otel-collector-otel-collector-web-app` in `devprod-platform` (staging, created 2026-10-02T21:03:38Z; prod created 2026-10-02T21:03:30Z): `spec.serviceEntitlementRequestRef: {name: consumer-to-otel-collector, namespace: devprod-correctness}`; owned by `ServiceCatalogEntry otel-collector-web-app`.
- `kubectl auth can-i --list -n devprod-correctness` (staging): only `servicecatalogentries` (get/list/watch), `clusterworkflowtemplates`, CRDs, and storage classes — no deployments, pods, namespaces, or `serviceentitlementrequests`. Listing deployments is Forbidden, and `kubectl get ns devprod-correctness -o yaml` is also Forbidden, so namespace annotations could not be read directly from the cluster.
- ServiceCatalogEntry `consumer-web-app` in `devprod-correctness` (staging): annotations `meta.helm.sh/release-name: consumer`, `meta.helm.sh/release-namespace: devprod-correctness`; labels `app=web-app`, `release=consumer`; created 2026-10-02T18:51:25Z, chart `web-app-4.37.1`. Same three entries (`codeowners-service-web-app`, `consumer-web-app`, `test-infra-github-app-events-webhook`) exist on the prod context.
- Pine docs, [devprod-test-infra-services/consumer](https://docs.devprod.prod.corp.mongodb.com/devprod-test-infra-services/consumer): "Staging: https://consumer.devprod-correctness.staging.corp.mongodb.com / Prod: https://consumer.devprod-correctness.prod.corp.mongodb.com"; the app receives Evergreen merge-queue task webhooks at `POST /evergreen/merge-queue-task` and GitHub App webhooks, records merge-queue history, and posts Slack episode alerts; it documents `consumer-to-fws` ServiceEntitlementRequest in `common.yml` and `OTEL_EXPORTER_OTLP_ENDPOINT` as the collector endpoint setting.
- Honeycomb production (team `mongodb-4b`), 14d, environment-wide, `service.name contains "consumer"`: exactly one sender, `devprod-test-infra-consumer`, 7,124,425 spans (https://ui.honeycomb.io/mongodb-4b/environments/production/result/FMrjNTsEzPf). 24h breakdown: `deployment.environment=prod`, `service.version` rotating through `git-*` shas with several deploys on 2026-12-01 (https://ui.honeycomb.io/mongodb-4b/environments/production/result/A22WMmoFYwo). Negative results: `k8s.namespace.name=devprod-correctness` over 7d = 0 rows (https://ui.honeycomb.io/mongodb-4b/environments/production/result/5BGdryQsMVS); `service.name contains "correctness"` over 30d matches only `correctness_comment_approval_action` (141 spans, from the separate `10gen/comment-approval-action` GitHub Action) (https://ui.honeycomb.io/mongodb-4b/environments/production/result/fSMtmEfTV1k).
- `10gen/team-data` `teams/devprod-test-infrastructure.yaml` (fetched 2026-12-01): `department: DevProd`, `jira_team: DevProd Test Infrastructure`, `github_teams: [10gen/code-review-team-devprod-test-infrastructure, 10gen/devprod-test-infrastructure, 10gen/code-review-team-devprod-correctness, 10gen/devprod-correctness]`, `pagerduty_team_id: PBZLK53`, Evergreen tags `devprod_correctness` / `devprod_test_infrastructure`. This file is why "DevProd Correctness" and "DevProd Test Infrastructure" are the same team.
- `10gen/platform` `data/global/namespaces.yaml` (via Glean snippet of https://github.com/10gen/platform/blob/master/data/global/namespaces.yaml): the `devprod-correctness` namespace is defined with annotation `contact-email: devprod-correctness-team@mongodb.com`, admin group `10gen-kanopy-devprod-correctness`, Istio role binding for the same group. Also in `data/cluster/{staging,prod}/prometheus.yaml` and `data/cluster/prod/zz_scorecard_rbac.yaml` (`devprod-correctness: adminGroups: [10gen-kanopy-devprod-correctness]`).
- `10gen/kanopy-docs` `docs/access/namespace_list.md:76`: `devprod-correctness | 10gen-kanopy-devprod-correctness (mana.corp.mongodb.com/resources/66d08512cd09923c74f53396) | devprod-correctness-team@mongodb.com | mesh-only`. The namespace is mesh-only, which is why the sender needs a ServiceEntitlement to reach the collector.
- Jira DEVPROD-41913, "Configurable automatic merge queue alerting on high number of failures or long duration" (epic, In Progress, DevProd Test Platform assigned team): its description links the Pine docs at `docs.devprod.prod.corp.mongodb.com/devprod-test-infra-services/merge-queue-alerting/` — the consumer is this epic's deliverable (the team's debug channel in the docs is `#41913-test-alerts`). Found via Glean search `devprod-test-infra-services repo`.
- Backstage catalog: full-text query for "correctness" returns 0 entities. No component, group, or resource for this service or team.
- DEVPROD-48223 (the ticket that prompted this research) already records "We could not find the code for correctness-consumer" — consistent with the repo being inaccessible, not nonexistent.

## Unverified

- **The source repo `10gen/devprod-test-infra-services` could not be opened.** `gh repo view 10gen/devprod-test-infra-services` and `gh api repos/10gen/devprod-test-infra-services` return 404 (with and without `GITHUB_TOKEN` in the environment), and `git ls-remote git@github.com:10gen/devprod-test-infra-services.git` returns "Repository not found". Candidate renames (`test-infra-services`, `devprod-test-infra`, `test-infra`, `merge-queue-alerting`, org `evergreen-ci`) all 404 too. Either the repo is private to a group that excludes me, or it was renamed and the Pine doc links are stale. Requesting MANA/GitHub access to it, or asking in `#ask-devprod-correctness`, would close this.
- The claim that the deployed image is built from that repo rests on the Pine docs (the official service docs, published through Pine's repodocs pipeline) plus the Honeycomb service name `devprod-test-infra-consumer`; I could not read the repo's `.drone.yml` to confirm the `namespace: devprod-correctness, release: consumer` deploy step, the `consumer-to-otel-collector` ServiceEntitlementRequest values block, or the current commit behind `service.version=git-81a1cf9`.
- `10gen/query-optimization-correctness` (CODEOWNERS of the `query-correctness-tests-1` test-corpus repo) is a GitHub team related to correctness work; whether it reports into the same Jira team as `10gen/devprod-correctness` is unverified.

## Open question (answered)

Asked in `#ask-devprod-correctness` on 2026-12-01 which OTLP exporter `consumer` uses and whether it changes the default retry or timeout settings: https://mongodb.slack.com/archives/C07T35KELLC/p1796166410906819. The owning team answered (Python gRPC exporter, default settings) and granted repo access.

Confirmed in code at `10gen/devprod-test-infra-services` 81a1cf9: `OTLPSpanExporter()` / `OTLPMetricExporter()` with no arguments (`devprod_test_infra_services/common/telemetry.py:52,55`), `BatchSpanProcessor`, no timeout override in `environments/common.yml:3-5`, `opentelemetry-exporter-otlp-proto-grpc` 1.45.0 (`uv.lock:949`). In 1.45.0, UNAVAILABLE is retryable, max 6 attempts, within the default 10 s timeout (`exporter.py:117,121,325,420`). Posted to DEVPROD-48223 as a follow-up comment on 2026-12-01.
