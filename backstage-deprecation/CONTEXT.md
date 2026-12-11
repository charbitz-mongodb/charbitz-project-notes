# DevProd Backstage shutdown

The project that retires the DevProd Backstage portal (`10gen/devprod-idp`) and everything that exists only to support it. "DevProd Backstage shutdown" is the project name in Jira and in all project documents.

## Language

### Scope

**Integration**:
A piece of `devprod-idp` that talks to another system, such as a proxy, a catalog provider, or a scheduled sync.
_Avoid_: Integrated service, component, plugin

**Consumer**:
A system outside `devprod-idp` that reads Backstage or data that Backstage produces.
_Avoid_: Dependent, client, caller

**Portal feature**:
A user-facing Backstage page or entity tab, such as TechDocs, search, or the security-data view.
_Avoid_: Plugin, view

**Workstream**:
A group of integrations, consumers and portal features that are retired together, with one POC and one exit condition.
_Avoid_: Phase, track, component

### People

**Backstage admins**:
The members of the Kanopy group `10gen-kanopy-backstage-admins`, any of whom can do the work that has no outside owner.
_Avoid_: Platform owners, infra POCs

### Milestones

**Onboarding freeze**:
The point after which no one can add a new entity by hand (the onboarding template, `/catalog-import`, the MCP registration actions). GitHub discovery keeps adding entities from `catalog-info.yaml` files until the read-only milestone, and existing entities stay editable.
_Avoid_: Stop onboarding, phase 1

**Read-only milestone**:
The point at which Backstage accepts no writes and serves no integration, but its UI is still up.
_Avoid_: Soft shutdown

**Shutdown**:
The end state, in which every Backstage artifact is gone: the deployment, its data stores and buckets, the namespace, DNS, secrets, and the repo, which is archived.
_Avoid_: Deprecation (for the end state), sunset
