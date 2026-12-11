# DevProd Backstage Shutdown Plan

| | |
|---|---|
| Author | Caroline Harbitz (DevProd AXIS) |
| Sign-off | William Wu, Stephen Yee |
| Status | Draft |
| Last updated | 2026-12-08 |

## Deliverable Criteria

Following the DevProd reorganization last summer, the Backstage portal is being retired. This plan moves the systems that still depend on Backstage to new homes and then shuts it down.

The project is done when the portal (`10gen/devprod-idp`, `app.backstage.prod.corp.mongodb.com`) and the services that exist only to support it are gone:

- The Backstage, Treebeard and Autoflow deployments in the `backstage` namespace.
- The data stores: the PostgreSQL database, the Elasticsearch domain and the S3 buckets.
- The Kanopy namespace, ingress, DNS records, secrets and mesh entitlements.
- The Drone pipeline and the `10gen/devprod-idp` and `10gen/devprod-idp-catalogs` repos, which we archive.

The read-only milestone comes before shutdown. At that point, Backstage accepts no writes and serves no integrations, and its UI is still up. The work after the milestone only removes infrastructure and needs no changes from other teams.

## Non-Goals

- Delete the `catalog-info.yaml` files in other teams' repos. After shutdown nothing reads them, and the shutdown announcement tells owners they can delete them. On 2026-12-10, the catalog had entities from these files in 78 repos, DevProd's included.

## Definitions

The full glossary is in [CONTEXT.md](CONTEXT.md).

| Term | Meaning |
|---|---|
| Integration | A part of `devprod-idp` that talks to another system, for example a proxy, a catalog provider or a scheduled sync. |
| Consumer | A system outside `devprod-idp` that reads Backstage, or reads data that Backstage produces. |
| Portal feature | A user-facing Backstage page or entity tab, for example TechDocs or search. |
| Workstream | A group of integrations, consumers and portal features that we remove together. Each workstream has one POC and one exit condition. |
| Backstage admins | The members of the Kanopy group `10gen-kanopy-backstage-admins`. Any of them can do the work that has no outside owner. |

## Workstreams and POCs

Each workstream has a POC. Before you start work on a workstream, talk to its POC for context. Each POC reviews the section for their workstream. Only William Wu and Stephen Yee sign off on the plan.

| Workstream | What it contains | POC | Exit condition |
|---|---|---|---|
| 1. Onboarding freeze | The manual paths that add new entities to the catalog: the onboarding template, `/catalog-import` and the MCP registration actions | Caroline Harbitz | No one can add a new entity by hand. GitHub discovery still adds entities from repos until the read-only milestone. |
| 2. URP | The `urp` and `urp-backend` plugins, the `/urp` and `/jira-oauth` proxies, `releaseConfigSync`, the URP synctool catalog reads, URP token validation | Joe DiPilato, Tural Farhadov (DevProd Release Infrastructure) | URP does not call Backstage, and Backstage does not call URP. |
| 3. Autoflow | Evergreen S3 bucket provisioning: the Autoflow pages, modules and service (`10gen/autoflow`) | Andrew Duncan. Trellis: Jason Walsh. Evergreen UI link: Chaya Malik | Users get buckets from Trellis. The Autoflow service is off. |
| 4. Mothra | The Mothra team data that Backstage holds and exports, and its consumers | Sophia Yang, Andrew Duncan (DevProd AXIS). Ron Neuman, Lisbeth Lazala, Geoff Mishkin (Services & Integrations) | Mothra team data has a source of truth outside Backstage. No consumer reads Mothra team data from Backstage. |
| 5. Other consumers | Secateur, Minos, the DevProd MCP Gateway, Evergreen, the Evergreen UI | Valentin Leon (Secateur), Thanh Nguyen (Minos), Sophia Yang (MCP Gateway), Kim Tao (Evergreen), Chaya Malik (Evergreen UI) | No consumer outside workstream 4 calls Backstage or links to it. |
| 6. Portal features | TechDocs, search, Honeycomb tabs, security data, CloudQuery views, announcements | Backstage admins | Users had 4 weeks of notice. The features are removed. |
| 7. Shutdown | The data export, Treebeard and its MARS jobs, the Mana sync, the Backstage GitHub Apps, the Backstage telemetry and alerts in Honeycomb, and all infrastructure | Backstage admins | All artifacts in the deliverable criteria are gone. |

## Order of Work

Workstreams 1 to 6 run at the same time and must all finish before the read-only milestone. Shutdown (workstream 7) starts after it. The Mothra decision takes the longest, so that discussion starts in week 1, and the Mothra code changes start after the decision.

```mermaid
flowchart LR
    F["1. Onboarding freeze"]

    UP["URP team changes<br/>DEVPROD-47430, DEVPROD-48276,<br/>token validation"]
    U["2. URP<br/>Backstage side"]

    T["Trellis ready (DEVPROD-46885)<br/>Evergreen UI link (DEVPROD-47624)<br/>legacy buckets (DEVPROD-47346)"]
    A["3. Autoflow"]

    MD["4a. Mothra:<br/>decide source of truth<br/>with Services & Integrations"]
    MC["4b. Mothra:<br/>move consumers,<br/>remove Backstage side"]

    SC["Secateur:<br/>new source for product groups"]
    C["5. Other consumers"]

    P["6. Portal features<br/>4-week notice, then removal"]

    RO(("Read-only<br/>milestone"))
    S["7. Shutdown<br/>export, Treebeard, Mana sync,<br/>infrastructure"]

    F --> RO
    UP --> U --> RO
    T --> A --> RO
    MD --> MC --> RO
    SC --> C --> RO
    P --> RO
    RO --> S
```

## Timeline

Assumptions: Caroline Harbitz spends about 50% of her time on this plan, and workstreams 2 to 6 start on 2027-01-04. Andrew Duncan and Joe DiPilato check the Autoflow and URP estimates.

| Workstream | Estimate (weeks) | Depends on |
|---|---|---|
| 1. Onboarding freeze | 2 to 3 | None |
| 2. URP | 1 to 2 | URP team changes, not yet estimated |
| 3. Autoflow | 3 to 6 | [DEVPROD-46885](https://jira.mongodb.org/browse/DEVPROD-46885), [DEVPROD-47624](https://jira.mongodb.org/browse/DEVPROD-47624), [DEVPROD-47346](https://jira.mongodb.org/browse/DEVPROD-47346) |
| 4a. Mothra: decision | 2 to 6 | Services & Integrations |
| 4b. Mothra: cutover | 4 to 8 | Foliage Web Services, Minos, `mongodb/mongo`, `10gen/mms` |
| 5. Other consumers | 2 to 4 | ProdSec, for the Secateur source |
| 6. Portal features | 4 of notice, then 1 to 2 | None |
| 7. Shutdown | 2 to 3 | Read-only milestone |

Mothra sets the end date: **2027-03-01** at the earliest (2 + 4 + 2 weeks) and **2027-05-03** at the latest (6 + 8 + 3 weeks). The other workstreams finish within 2 months.

The chart below shows the high end of each range. Green bars set the end date: the Mothra work, then shutdown. The other workstreams finish weeks earlier. The URP team bar is a 4-week placeholder.

```mermaid
%%{init: {"theme": "base", "fontFamily": "Arial, sans-serif", "gantt": {"leftPadding": 190}, "themeCSS": "text, .taskText, .taskTextOutsideRight, .taskTextOutsideLeft, .sectionTitle, .titleText { font-family: Arial, sans-serif !important; } .grid .tick line { stroke: #e1e0d9 !important; } .grid path { stroke-width: 0; }", "themeVariables": {"fontFamily": "Arial, sans-serif", "primaryTextColor": "#0b0b0b", "taskBkgColor": "#4a3aa7", "taskBorderColor": "#4a3aa7", "taskTextColor": "#ffffff", "taskTextLightColor": "#ffffff", "taskTextDarkColor": "#0b0b0b", "taskTextOutsideColor": "#0b0b0b", "critBkgColor": "#008300", "critBorderColor": "#008300", "sectionBkgColor": "#f4f4f2", "altSectionBkgColor": "#ffffff", "sectionBkgColor2": "#f4f4f2", "gridColor": "#e1e0d9", "titleColor": "#0b0b0b"}}}%%
gantt
    title DevProd Backstage shutdown timeline. Green: sets the end date. Purple: other work.
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    todayMarker off

    section 1. Onboarding freeze
    Freeze (in progress)            :f1, 2026-12-08, 2027-01-15

    section 2. URP
    URP team work                   :u1, 2027-01-04, 4w
    Removal                         :u2, after u1, 2w

    section 3. Autoflow
    Trellis, buckets, removal       :a1, 2027-01-04, 6w

    section 4. Mothra
    Decide source of truth          :crit, m1, 2027-01-04, 6w
    Move consumers, then remove     :crit, m2, after m1, 8w

    section 5. Other consumers
    Consumers                       :c1, 2027-01-04, 4w

    section 6. Portal features
    Notice                          :p1, 2027-01-04, 4w
    Removal                         :p2, after p1, 2w

    section 7. Shutdown
    Read-only milestone             :crit, milestone, ro, after m2, 0d
    Shut down                       :crit, s1, after m2, 3w
```

## Key Tech Decisions

### Open

1. **Where Mothra team data lives after Backstage.** Backstage holds the Mothra team data today. The data moves either to the `10gen/team-data` repo or back to the YAML files in `10gen/mothra`. DevProd AXIS and Services & Integrations make this choice together. The choice also decides what happens to the copy of the team data that Backstage writes to S3, and to the AWS role that lets Evergreen read that copy. Until then, keep the `mongodb/mongo` changes that read the copy ([#62252](https://github.com/10gen/mongo/pull/62252), [#62691](https://github.com/10gen/mongo/pull/62691)).
2. **Where Secateur gets its product groups.** Every hour, Secateur reads the product areas and their components from Backstage and uses them to group repos by product. ProdSec chooses the new source.

### Decided

1. **We export the catalog before we delete its database.** The export holds every catalog entry and the history of team changes made in Backstage, which exists nowhere else. It goes to storage outside the Backstage AWS account, so the data is still available after shutdown.
2. **We remove the portal features.** TechDocs readers can move to Glean or Pine. The security data and CloudQuery views have no replacement.
3. **The URP team makes the URP changes.** URP must stop syncing from Backstage and stop checking user tokens against Backstage. Both changes are in the URP team's repo, `10gen/devprod-urp`. After they ship, we remove the URP code from Backstage.

## Risks

| Risk | Effect | Action |
|---|---|---|
| The Mothra decision takes more than 6 weeks. | The shutdown date moves later by the same amount. | Start the discussion in week 1. Show the decision status in each update. |
| The URP team cannot schedule [DEVPROD-47430](https://jira.mongodb.org/browse/DEVPROD-47430), [DEVPROD-48276](https://jira.mongodb.org/browse/DEVPROD-48276) or the token change. | Workstream 2 cannot finish, and the read-only milestone moves. | Ask the URP team for dates during the plan review. |
| A person uses the catalog API from a script or a tool. | That script or tool stops working at the read-only milestone. | A 30-day Splunk query (2026-11-09 to 2026-12-08) found 486 catalog reads with a user token from a client that is not a browser. 484 came from inside the Backstage pod: the TechDocs and scaffolder backends load an entity with the credentials of the person who opens the page. 2 came from `kanopy-mcp/0.8.0`, for 1 user. None of these requests changed an entity. Include Kanopy MCP clients in the MCP Gateway notice in workstream 5. |
| Backports to `mongodb/mongo` release branches take about 2 weeks. | Mothra cutover takes longer. | Start the `mongodb/mongo` change first in workstream 4b. |

## Target Features

Do the tasks in each workstream in the order shown.

### 1. Onboarding freeze

| Task | Ticket |
|---|---|
| Remove the manual registration paths: the `/catalog-import` page and the MCP registration actions (`catalog:register-entity`, `catalog:register`). GitHub discovery is unaffected. | [DEVPROD-48611](https://jira.mongodb.org/browse/DEVPROD-48611) |
| Make the onboarding template edit-only. | [DEVPROD-48612](https://jira.mongodb.org/browse/DEVPROD-48612) |
| Add deprecation notices to the two Backstage Confluence pages, at the same time as [DEVPROD-48612](https://jira.mongodb.org/browse/DEVPROD-48612). | None yet |

### 2. URP

The URP UI already moved to its own deployment in [DEVPROD-44089](https://jira.mongodb.org/browse/DEVPROD-44089).

| Task | Owner | Ticket |
|---|---|---|
| Stop the URP project sync from Backstage. | URP team | [DEVPROD-47430](https://jira.mongodb.org/browse/DEVPROD-47430) |
| Move all URP projects to the URP config repo. | URP team | [DEVPROD-48276](https://jira.mongodb.org/browse/DEVPROD-48276) |
| Stop validating URP user tokens against the Backstage JWKS endpoint. | URP team | None yet. The URP team creates it. |
| Remove the `urp-backend` plugin. This task has no prerequisites. | Backstage admins | None yet |
| Remove the `urp` plugin, the `/urp` proxy and the `/jira-oauth` proxy. | Backstage admins | None yet |
| Remove `releaseConfigSync` and the URP OpenAPI spec location. | Backstage admins | None yet |
| Remove the URP mesh entitlements (`urp-api-to-backstage-web-app`, `urp-synctool-to-backstage-web-app`) and the synctool service account. | URP team, Backstage admins | None yet |

### 3. Autoflow

| Task | Owner | Ticket |
|---|---|---|
| Make Trellis ready for new Evergreen project buckets. | Jason Walsh | [DEVPROD-46885](https://jira.mongodb.org/browse/DEVPROD-46885) |
| Change the Evergreen new project modal to link to Trellis. | Chaya Malik | [DEVPROD-47624](https://jira.mongodb.org/browse/DEVPROD-47624) |
| Migrate the legacy buckets. | Jason Walsh | [DEVPROD-47346](https://jira.mongodb.org/browse/DEVPROD-47346) |
| Remove the "Evergreen Bucket Creation" menu item, the `/autoflow` pages and the `/autoflow` proxy. | Andrew Duncan | None yet |
| Remove the Autoflow catalog, notification and scaffolder modules. | Andrew Duncan | None yet |
| Turn off the Autoflow service. | Andrew Duncan | None yet |

### 4. Mothra

| Task | Owner | Ticket |
|---|---|---|
| Decide the source of truth for Mothra team data (Key Tech Decision 1). | DevProd AXIS, Services & Integrations | None yet |
| Copy the Mothra team data that exists only in Backstage to the new source, and compare the two before any consumer moves. Team edits made in Backstage are stored as Treebeard overlays and are not in the `mothra/teams` YAML files. | DevProd AXIS, Services & Integrations | None yet |
| Move the Mothra service off the Backstage catalog (`TEAMS_DATA_SOURCE`). | DevProd AXIS | None yet |
| Move Foliage Web Services off the Backstage catalog. | Services & Integrations | None yet |
| Move the Minos team lookups to the new source. | ProdSec | None yet |
| Move `mongodb/mongo` task generation and its copies off the S3 export. | DevProd AXIS | None yet |
| Move `step_assignment_tags.py` in `10gen/mms` and the `sentry-mothra-jira-routing` skill to the new source. | Services & Integrations | None yet |
| Remove Mothra team creation, `mothraYamlSync`, the overlays provider, the refresh call, the validation module and the S3 exporter from Backstage. | DevProd AXIS | None yet |
| Remove or move the `mothra-teams-prod` and `mothra-teams-staging` buckets and the `mothra-teams-prod-evergreen-reader` role. The wildcard entries in the role's trust policy go away with the role. [DEVPROD-48714](https://jira.mongodb.org/browse/DEVPROD-48714) added the most recent entry. | DevProd AXIS | None yet |

### 5. Other consumers

| Task | Owner | Ticket |
|---|---|---|
| Tell ProdSec that new repos stop reaching Secateur product groups at the read-only milestone, when GitHub discovery is turned off. | Caroline Harbitz | [DEVPROD-48614](https://jira.mongodb.org/browse/DEVPROD-48614) |
| Move Secateur to the new product group source (Key Tech Decision 2). | ProdSec | None yet |
| Move the Minos repo-to-team fallback off Backstage Components. | ProdSec | None yet |
| Tell MCP Gateway users that the `backstage_*` tools will stop working, then remove them. | DevProd AXIS | None yet |
| Remove the Backstage links from the Evergreen UI. | Chaya Malik | None yet |
| Remove the Evergreen `backstage_variables` route and the `backstage` user. | Kim Tao | None yet |

### 6. Portal features

| Task | Owner | Ticket |
|---|---|---|
| Announce the removal in `#ask-devprod`, with a banner on the affected pages and a notice on Confluence. Point TechDocs users to Glean and Pine. | Backstage admins | None yet |
| Tell the owners of the components with the most TechDocs readers to move their docs to Glean or Pine. In 30 days (2026-11-09 to 2026-12-08), `devprod-mcp-gateway` (owner `group:devprod-axis-team`) had 39 readers and `observability-flink-jobs` had 12 readers. Contact the `observability-flink-jobs` team in `#ask-observability`. | Backstage admins | None yet |
| After 4 weeks, remove TechDocs, search, the Honeycomb tabs, the security data and CloudQuery views, and announcements. | Backstage admins | None yet |
| Revoke the Honeycomb query API key (`HONEYCOMB_QUERY_API_KEY`). The Honeycomb tabs are its only user. | Backstage admins | None yet |
| Disable the MARS jobs that write data to Treebeard for Backstage pages: `materialize_treebeard_evergreen_project_cost` and `materialize_treebeard_security_data`. `materialize_treebeard_evergreen_project_stats` is already inactive ([DEVPROD-41684](https://jira.mongodb.org/browse/DEVPROD-41684)). | Backstage admins | None yet |

### 7. Shutdown

| Task | Owner | Ticket |
|---|---|---|
| At the read-only milestone, turn off GitHub discovery, so Backstage stops adding entities from `catalog-info.yaml` files. | Backstage admins | [DEVPROD-48613](https://jira.mongodb.org/browse/DEVPROD-48613) |
| At the read-only milestone, delete the Argo Events pipeline in production and staging, in this order: the EventSource (`backstage-github-webhook`), the Sensor (`github-to-backstage-sensor`), then the EventBus (`backstage-eventbus`). In any other order, GitHub events pile up in the EventBus and its pods run out of memory. If the 10gen org webhook stays after the EventSource is gone, GitHub sends events to a dead endpoint until the GitHub App uninstall below. That does no harm. | Backstage admins | None yet |
| Disable the 4 Backstage triggers in Honeycomb production (entity count drop, HTTP 5xx, RDS connection error, catalog backend errors), so the shutdown does not alert `#backstage-alerts` and the on-call. | Backstage admins | None yet |
| Export the catalog entities and the Mothra overlay history (Decided 1). | Backstage admins | None yet |
| Turn off Treebeard. | Backstage admins | None yet |
| Delete the MARS jobs `materialize_treebeard_evergreen_project_cost`, `materialize_treebeard_security_data` and `materialize_treebeard_evergreen_project_stats`. | Backstage admins | None yet |
| Turn off the Mana sync and delete the `mana-cache` bucket. Tell Services & Integrations. | Backstage admins | None yet |
| Delete the Backstage deployment, the RDS database, the Elasticsearch domain and the TechDocs buckets. | Backstage admins | None yet |
| Delete the Backstage data in Honeycomb: the `backstage` and `backstage-metrics` datasets in production and staging, the `backstage-april`, `backstage-april-metrics` and `april-backstage` datasets in dev, the "Backstage" and "Backstage (Staging)" boards, the 4 triggers, and the ingest key (`HONEYCOMB_KEY`). Delete the `#backstage-alerts` recipient if no other trigger uses it. Do this after the deployment is gone, because the deployment keeps writing to the datasets. | Backstage admins | None yet |
| Ask IT to uninstall the `mongodb-backstage` and `mongodb-backstage-staging` GitHub Apps from every org they are installed in (IT portal, "github programmatic access requests"). Do this after the deployment is gone: until the read-only milestone the apps read `catalog-info.yaml` files for GitHub discovery. | Backstage admins, IT | None yet |
| Delete the namespace, the ingress, the DNS records, the secrets and the mesh entitlements. | Backstage admins | [SRE-25873](https://jira.mongodb.org/browse/SRE-25873) covers the old `backstage.corp.mongodb.com` host. |
| Remove the Drone pipeline. Archive `10gen/devprod-idp` and `10gen/devprod-idp-catalogs`. Archive the Confluence pages. | Backstage admins | None yet |
| Delete `catalog-info.yaml` from the repos DevProd owns. | Backstage admins | None yet |
| In the shutdown announcement in `#ask-devprod`, tell repo owners that Backstage no longer reads `catalog-info.yaml` and that they can delete theirs. | Backstage admins | None yet |

## Appendix

The research behind this plan, with file and line references for each integration and consumer, is in [stop-onboarding-research.md](stop-onboarding-research.md):

- Section 2: the onboarding paths.
- Section 5: the integrations in `devprod-idp`.
- Section 6: the consumers outside `devprod-idp`, the mesh callers and the Splunk results.
