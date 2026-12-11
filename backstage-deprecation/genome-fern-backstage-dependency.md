# Genome and Fern vs the DevProd Backstage instance

Research date: 2026-12-08. Question: does Genome (Helix's service catalog, SRE) or Fern (DevProd Test Infrastructure, DEVPROD-45007) read anything from the DevProd Backstage instance at runtime: the catalog API, the `mothra-teams-prod` S3 exports, or the mesh? The instance is 10gen/devprod-idp, prod host `app.backstage.prod.corp.mongodb.com`, in-cluster `backstage-web-app.backstage.svc.cluster.local`.

Working definition used throughout: a runtime dependency is code that fetches from one of those three surfaces. Using the Backstage entity format (`apiVersion: backstage.io/v1alpha1`) in repo YAMLs, or running a separate Backstage-style catalog of one's own, is a convention, not a dependency on this instance. Both Genome and Fern do the former and not the latter.

## 1. Answers

**Genome: does not depend.** Genome runs its own Backstage instance (UI at `genome.corp.mongodb.com`) with its own catalog. Its ingestion model is repository scanning: Genome "scans tenant repositories for catalog entities" and its Argonaut plugin converts them into Kubernetes CRs. Its entity sources are tenant repos such as `xgen-cloud/gosre` `.infra/catalog/`, never the devprod-idp catalog. No Genome code, host, or service account appears against the devprod-idp catalog API, the `mothra-teams-prod` bucket, or the prod mesh. The 2025-2026 attempt to merge the two platforms (DEVPROD-40644) was Canceled without the platforms ever communicating.

**Fern: does not depend.** Fern's Go package `pkg/backstage` (10gen/fern, vendored into 10gen/mms at `.vendor/fern+/pkg/backstage`) loads entities from local files under a workspace's `.infra/catalog/` directory using `filepath.WalkDir` and `os.ReadFile`. There is no HTTP client to any catalog host, no reference to `app.backstage.prod.corp.mongodb.com`, `backstage-web-app.backstage.svc.cluster.local`, `/api/catalog`, or `mothra-teams`. DEVPROD-45007, the ticket often cited for "Fern and Backstage", is a file-layout migration from `fern/catalog/` to `.infra/catalog/`; no live instance is involved in it.

## 2. Evidence

### Genome is its own instance with repo-scanned ingestion

- SRE-19993, "Update Backstage to read state from Kube objects" (Needs Triage): "Update SRE [Genome](https://genome.corp.mongodb.com/) UI to read catalog state from Kube objects. Read-only Kube data source. Genome's catalog model is backed by a Kube plugin instead of the Argonaut ingestion pipeline." This names Genome's UI host and its current ingestion pipeline. https://jira.mongodb.org/browse/SRE-19993
- Genome architecture writeup (Jaseem Abid proposal, indexed in Glean from GitHub, doc "Current Architecture"): "Genome scans tenant repositories for catalog entities. Argonaut plugin `catalog-backend-module-xgen-argonaut` creates CRs and pushes them to k8s via Argonaut's HTTP proxy API", with source links into `github.com/xgen-cloud/genome/blob/master/plugins/catalog-backend-module-xgen-argonaut/src/cronjob/reconciler.ts`. Retrieved 2026-12-08 via Glean code search ("wfutils genome backstage catalog").
- Genome proposal doc (https://docs.google.com/document/d/17fAHEB1xNoEY8pn6rmdD_dJOj5-EHAD6VXywyl__C68, read 2026-12-08): all catalog definitions "should be placed beneath `<repository>/**/.infra/catalog/**/*.yaml`"; "This location should be treated as the source-of-truth convention"; entities "Must not be manually registered as individual Genome entities; discovery should remain repository-based and reconciliable." The doc describes no fetch from any Backstage host; the only `app.backstage.prod.corp.mongodb.com` strings near Genome material are user-guide links telling readers to visit the DevProd portal UI.
- SRE-25641 (Resolved): entity examples live in `xgen-cloud/gosre` at `.infra/catalog/tetragon/component_tetragon.yaml` with the annotation `genome.10gen.cc/skip-argonaut-reconcile: "true"`, and links `github.com/xgen-cloud/gosre/pull/26273`. This shows Genome entities are authored in the gosre repo and reconciled by Argonaut, not pulled from devprod-idp. https://jira.mongodb.org/browse/SRE-25641
- SRE-25601 (In Code Review) and SRE-25600 (Backlog) are about where to *store* Genome's Backstage-format entities in Kubernetes (as CRs, in DeployCtrl), confirming the entity model is internal to Genome/Helix. https://jira.mongodb.org/browse/SRE-25601 , https://jira.mongodb.org/browse/SRE-25600

### Genome does not appear on any of the three surfaces

- Catalog API: GitHub code search over xgen-cloud returned zero hits for `devprod-idp`, `backstage.prod.corp`, `mothra-teams`, and `backstage.svc.cluster.local` (run 2026-12-08; `env -u GITHUB_TOKEN gh search code --owner xgen-cloud <term>` for each). The xgen-cloud repos are not visible to my token (`gh api repos/xgen-cloud/gosre` returns 404), so repo-level reads were not possible; the searches above plus Glean are the available coverage.
- Mesh: `kubectl --context api.prod.corp.mongodb.com -n backstage get authorizationpolicies.security.istio.io` (2026-12-08) lists 16 policies. The ten external callers are unchanged from the 2026-11-24 read: Foliage web app plus two Foliage crons (`cloud-build/sa/foliage-*`), Mothra cron and web app (`dbeng-pm/sa/mothra-*`), URP API and synctool (`devprod-infra/sa/urp-*`), DevProd MCP gateway, Minos backend, Secateur worker. A grep for `genome|fern|helix|gosre` over the same list matches nothing.
- S3 export: Glean code search for "mothra-teams S3 exports" (2026-12-08, 15 documents) returns only devprod-idp plugin sources (`MothraS3Exporter.ts`), `mongodb/mongo` `buildscripts`, evergreen_yml_components, and `10gen/mothra` team YAML paths. Zero hits for `genome`, `xgen-cloud`, `fern`, or `helix`.

### Fern reads files, not the instance

- Loader is file-based: `10gen/fern` `pkg/backstage/backstage.go` discovers catalog directories with `filepath.WalkDir(catalogPath, ...)` and parses with `os.ReadFile` / `fs.ReadFile` (viewed via `gh api repos/10gen/fern/contents/pkg/backstage/backstage.go`, 2026-12-08). It also looks under `.infra/idp`.
- `10gen/fern` `pkg/svc/sources/helix_backstage.go`: "HelixBackstageSource loads service configuration from Backstage components paired with Helix deployments. It requires a Backstage Component in `.infra/catalog/*.yaml` plus matching chart data"; the `backstage.Catalog` is built from `InfraDirs` with a per-infraDir `catalogCache`. Same content in the mms vendored copy (`.vendor/fern+/pkg/backstage/backstage.go`, `.vendor/fern+/pkg/svc/sources/helix_backstage.go`).
- GitHub code search over 10gen/fern (2026-12-08): zero hits for `backstage.prod.corp`, `mothra-teams`, `api/catalog`, `backstage.svc.cluster.local`, `devprod-idp`.
- Fern's own doc, `10gen/fern` `docs/04-how-to/helix.md`: "This guide covers setting up and migrating services to use Backstage catalog and Helix Helm charts with Fern"; the "Backstage component" is a `.infra/catalog/my-service.yaml` file; it links to `helix.corp.mongodb.com/docs/runtime/infra-directory/` (Helix docs), not to any Backstage instance URL.
- DEVPROD-45007 (Backlog, Tianyu Wang): the migration is "from legacy fern catalog to Helix as source of truth", i.e. from `fern/catalog/payments/service.yaml` to `.infra/catalog/payments/payments-service.yaml` plus `.infra/helm/`. Steps are local validation (`fern services payments start`, `fern catalog validate --all`). No live instance appears in the ticket. https://jira.mongodb.org/browse/DEVPROD-45007

### History of the failed integration (short)

DEVPROD-40644, epic "Genome / Helix Integration" (Created 2025-04-06, Canceled; https://jira.mongodb.org/browse/DEVPROD-40644). The project was to move DevProd's Backstage instance off Kanopy into Helix and "combine Genome with DevProd's Backstage instance to create a unified website for developers." A Helix-hosted Backstage existed in staging and prod (at the legacy host `backstage.corp.mongodb.com`), and "all genome plugins and modules are ported over to devprod-idp". Blockers recorded: "helix/kanopy SRE have not found a way for us to have each platform communicate with each other" and no way to roll back bad RDS states. The epic was Canceled. Today there is no genome or argonaut code in 10gen/devprod-idp on main (`gh search code --owner 10gen --repo 10gen/devprod-idp` for `genome` and `argonaut`: zero hits, 2026-12-08). The only remaining `xgen-cloud` strings in devprod-idp are the GitHub discovery org allow-list (`backstage/app-config.production.yaml`) and a read-only `reference-repos/gosre` submodule for local investigation.

Note the direction on that allow-list: devprod-idp ingests `catalog-info.yaml` files from the `xgen-cloud` org. That is devprod-idp reading Genome tenant repos, the reverse of the question, and it stops mattering the moment Genome stops wanting devprod-idp to see its repos.

## 3. What I checked and found nothing in

- 10gen/fern (whole repo, GitHub code search): no catalog API calls, no Backstage hostnames, no mothra-teams references.
- 10gen/mms `.vendor/fern+/pkg/backstage` and `pkg/svc/sources/helix_backstage.go`: file-based loaders only.
- xgen-cloud org via GitHub code search (four hostname/path queries): no hits. Direct repo reads were not possible (no token access to xgen-cloud/gosre or xgen-cloud/genome).
- Glean code search over Genome material (three queries): no `devprod-idp`, `app.backstage`, `backstage.svc`, or `mothra-teams` references in any indexed Genome/Helix source or proposal.
- Genome proposal doc (Google Doc): repo-file conventions only; no devprod-idp host.
- Prod mesh AuthorizationPolicies in namespace `backstage` (kubectl, 2026-12-08): no Genome, Helix, Fern, or gosre caller.
- Jira: DEVPROD-45007, SRE-19993, SRE-25600, SRE-25601, SRE-25641, DEVPROD-40644; none describes or tickets a live read of devprod-idp by Genome or Fern.
- Glean search for integration history: the only attempted integration found is DEVPROD-40644, and it ran in the direction of hosting Genome inside devprod-idp, not Genome reading devprod-idp.

## 4. What would still settle anything left unconfirmed

- Direct reads of `xgen-cloud/genome` and `xgen-cloud/gosre` (repos are inaccessible to my GitHub token; access via the Mana resource https://mana.corp.mongodb.com/resources/627160bc3a947eef9cabe119, `xgen-cloud/gosre-ro`). Two things to check there: that Genome's own catalog config has no URL location or processor pointing at `app.backstage.prod.corp.mongodb.com` or `backstage-web-app.backstage.svc.cluster.local`, and that wfutils touches only repo files. The POCs are Drew Michel (Helix/Genome) and Tianyu Wang (Fern).
- Staging cluster mesh policies were not checked (`api.staging.corp.mongodb.com`); prod is the surface that matters for deprecation but staging would close the loop.
- A longer Splunk window of catalog audit events (the 2026-11-24 query in stop-onboarding-research.md) could run again to confirm no new callers appeared since; as of 2026-12-08 the mesh policy list has not changed, which bounds who *can* call regardless of logging.
