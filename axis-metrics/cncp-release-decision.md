# CNCP Excluded From First Release

List of participants: 
* Caroline Harbitz
* Matthew Lewandowski
* Stephen Yee

Date: 2026-10-29
Context: [DEVPROD-46015](https://jira.mongodb.org/browse/DEVPROD-46015) (CNCP sign-off)

## Summary

The first release of the DevProd metrics dashboard shows the CI (conitnuous integration) failures metric for Evergreen only. CNCP gets a separate metric, the pipeline failure
rate, in a later release.

## Background

We want to know how often a commit fails between its merge to `master` and its
deployment to production. The dashboard's metric for this is **CI failures
after PR approval**: the share of CI runs on approved changes that end in a
failure that the change caused, at merge and after merge. On Evergreen, it
counts tasks. On CNCP, the dashboard computes two job rates: one for test jobs and one
for deploy jobs (see Constraints). 

Evergreen is mainly CI:

* Evergreen builds and tests.
* Evergreen does not deploy most services.
* GitHub Actions and Argo deploy `10gen/mms`.
* Drone deploys Evergreen.
* Only the `evergreen-ui` project deploys from tasks.

CNCP is mainly CD (continuous deployment), with CI built in. One system workflow (`systems-<name>-deploy.yml` in
`10gen/mms`) does both:

    push to master
      -> lint, unit tests, integration tests, build
      -> deploy dev -> deploy qa -> deploy staging -> deploy prod
         (some systems also deploy to GovCloud)

    A failed job at any step stops the chain.

On CNCP, most failures occur in the CD part. Data from 2026-09-28 to
2026-10-25, push-to-master runs:

| Item | Count |
|---|---|
| System workflow runs | 1,960, in 91 workflows |
| Tested commits (runs with test jobs, 57 workflows) | 1,456 |
| Tested commits with a failed test job, last attempt | 7 (0.5%) |
| Deploy-stage failures (dev, qa, staging, prod, prod-gov, build) | 108 |
| Deploy jobs that failed on two or more commits in sequence | 10 |
| Runs with a re-run | 183 (9%) |
| Re-runs started by `mms-deploy-trigger[bot]` / by people | 136 / 47 |

Last-attempt run conclusions in the same window:

| Conclusion | Runs |
|---|---|
| `success` | 1,216 |
| `cancelled` | 465 |
| `failure` | 154 |
| not finished | 125 |
| `startup_failure` | 0 |

We first built the CNCP method from the Evergreen method
([`docs/ci-failures-cncp-methodology-one-pager.md`](https://github.com/10gen/devprod-metrics-dashboard/blob/main/docs/ci-failures-cncp-methodology-one-pager.md) in the dashboard repo): a
tested commit gets at most one failure (proposal 1), only the last attempt
counts (proposal 2), and a failure counts only if the commit caused it
(proposal 3). With these rules, the metric tells whether a change broke CI.

The CNE team reviewed the method, and their feedback on proposals 2 and 3 is
that these rules leave out CNCP failures that matter. For CNCP, they count
every failure that stopped the pipeline, including a failure that a
re-run later cleared and a failure that the commit did not cause, because each
of these failures stopped or delayed a deployment.

With the CNE rules, the metric tells whether a pipeline run got through to
production. That question includes the deploy stages, where most CNCP failures
occur: in the same four weeks there were 108 deploy-stage failures and 7 test
failures. Evergreen does not deploy most services, so the CI failures metric
cannot answer the same question for Evergreen, and one metric cannot measure
the same thing on both systems.

The CNE team calls this measure "change failure rate". It is close to DORA's
change fail rate, which DORA defines as "the ratio of deployments that require
immediate intervention following a deployment"
([dora.dev](https://dora.dev/guides/dora-metrics-four-keys/)), but DORA counts
deployments and we count pipeline runs. To prevent confusion with DORA, this
memo calls it the **pipeline failure rate**.

Constraints:

* The data warehouse (`iceberg.raw_github`) usually keeps only the last
  attempt of a run. Of 183 runs with a re-run, only 11 have jobs from an
  earlier attempt. The runs table also keeps only the last attempt.
* The Data Pipelines Engineering team (DPIPE) owns the `raw_github` tables
  and their loader, the
  [`raw_github` DAG](https://github.com/10gen/dw-airflow/blob/staging/dags/raw_github.py)
  in `10gen/dw-airflow`
  ([Pipelines and Processes](https://wiki.corp.mongodb.com/spaces/ADS/pages/385851483/Pipelines+and+Processes#PipelinesandProcesses-GitHub)).
* The loader loses earlier attempts in two ways:
  * The runs table uses `run_id` as its primcommary key and replaces the row on
    each load, so a re-run overwrites the earlier attempt.
  * The jobs table uses `job_id` as its primary key. The jobs of each attempt
    have new IDs, so no load overwrites them, but the loader does not read
    them. The GitHub jobs API returns them only with `filter=all`, and the
    loader probably uses the default, `filter=latest`. We have not seen the
    extraction code to confirm this.
* The jobs carry `run_attempt`, so the pipeline failure rate needs only the
  jobs table fix.
* The dashboard's own collector already reads `actions/runs` in `10gen/mms`
  from the GitHub API, with its own GitHub App credential.
* The dashboard computes two CNCP rates, after merge only, last attempt
  only: failed test jobs / test jobs, and failed deploy jobs / deploy
  jobs. These rates are not in prod yet.
* No other dashboard metric measures CNCP pipeline failures.

## Problem

The CI failures metric asks whether a change broke CI, while the CNE team asks
whether a pipeline run got through to production. We must decide whether the
first release includes CNCP in the CI failures metric, and whether it shows
the two CNCP rates that the dashboard computes.

## Decision evaluation criteria

Ranked in priority order:
1. The CNE team, as the owner of CNCP, signs off on the method.
   We propose the method and the CNE team reviews it, so that the number
   shows how CNCP is doing.
2. The data that exists at release can produce the number as its definition states it.
3. A reader can compare the number across CI systems.
4. Low cost before the first release.

## Solutions

### Option 1: CNCP excluded from the first release, pipeline failure rate is a fast-follow

This option shows the CI failures metric for Evergreen only, and the CNCP "Test jobs"
and "Deploy jobs" series stay out of the UI. On the backend, the CNCP collector and the
`gha_job_failure_rate` processor continue to run, because this costs little
and keeps the last-attempt test and deploy counts.

In a later release, CNCP gets a pipeline failure rate. Its unit is the
**pipeline run**, one system workflow run on push to `master`, which also
covers the 34 workflows that deploy but run no test jobs. A pipeline run fails
if a failed job in any attempt stopped it, and a cancelled run is left out of
both the numerator and the denominator. We propose this unit, and the CNE
team reviews it.

Before we can build the later metric, the data must keep every attempt. There
are two ways to get this data:

* **The loader change.** DPIPE changes the `raw_github` loader to read jobs
  with `filter=all`. The change is probably small, and we know whom to ask,
  but the work is on DPIPE's schedule. The runs table fix (a primary key of
  `run_id` and `run_attempt`) is not necessary for this metric.
* **The collector-side workaround.** The dashboard's collector reads the jobs
  of each `systems-*-deploy.yml` run on push to `master` with `filter=all`, and
  writes them to its own collection. The collector already calls the GitHub
  API for `10gen/mms`, so this needs no new credential and no other team.
  The volume is about 2,000 runs in four weeks. GitHub keeps run data for a
  year, so the collector can also backfill a year of history. The cost is that
  we own one more ingestion path.

We start with the collector-side workaround, because it does not depend on
another team's schedule. If the loader change lands later, we can move to the loader and
remove the workaround.

### Option 2: CNCP included in the CI failures metric, proposals as written

This option ships proposals 1 to 4 as the one-pager gives them, which gives 7 of 1,456
tested commits (0.5%). The CNE feedback is that proposals 2 and 3 leave out
failures that matter for CNCP, and the number also leaves out deploy failures,
which are most of the CNCP failures.

### Option 3: Ship CNCP pipeline rate now, from run conclusions

This option is based on the last-attempt run conclusion, which is available now: 154 runs ended
`failure`. A failure that a re-run cleared is not visible in this data, though,
and the CNE feedback is that this failure counts. 172 of the 183 runs with a
re-run have no jobs from an earlier attempt.

The CI failures metric uses the last attempt on Evergreen too, so the last
attempt can seem enough here. But the two metrics ask different questions. The
CI failures metric asks whether the change broke CI. A failure that passes on a
re-run of the same code does not show that the change broke CI, so the last
attempt leaves it out. The pipeline failure rate asks whether a run got
through to production without intervention. A re-run is an intervention: a
person or `mms-deploy-trigger[bot]` retried the run, and the deployment was
delayed. For this question, the failure that the re-run cleared is the signal.

The size of the gap is large. With the last attempt only, 154 of 1,370
finished runs that were not cancelled failed (11%). Another 101 runs passed
only after a re-run, and each of them can hide a failure. Thus the pipeline
failure rate in the same four weeks is between 11% and 19%, and the current
data cannot say where. If we ship 11% now as a lower bound, the number can rise
by up to 7 points when the attempt data arrives.

## Evaluation

| Option | CNE sign-off | Correct with current data | Comparable across CI systems | Low cost now |
|-|-|-|-|-|
| **1: out now, pipeline rate later** | Possible, we propose the method and the CNE team reviews it | Yes, nothing ships until the data is complete | No | Yes, hide UI series |
| **2: proposals as written** | Not as written, the feedback asks for re-run, not-caused and deploy failures | Yes, for the CI part | No, see the one-pager | Yes, small processor change |
| **3: run conclusions now** | Not as written, the feedback asks for re-run failures | No, earlier attempts are missing | No | Medium, new processor |

Options 2 and 3 each fail a mandatory criterion, while option 1 meets both. No
option meets the comparability criterion.

## Conclusion

We choose option 1: the first release shows the CI failures metric for
Evergreen only, and CNCP gets a pipeline failure rate in a later release.

The CNE team owns CNCP, and their feedback is that the CI failures metric does
not show how CNCP is doing. The metric leaves out failures that a re-run
cleared and failures that the commit did not cause, and it stops before the
deploy stages, where most CNCP failures occur. Because the
data cannot count every attempt today, no correct pipeline number is possible
until we load every attempt.

Some readers will want the CI part of CNCP on the CI failures page, next to
Evergreen. The data can give this number: it is option 2, 7 of 1,456 tested
commits (0.5%). The first release does not show it, for three reasons:

* The CI part has about 6% of the CNCP failures: 7 test failures, against 108
  deploy-stage failures in the same four weeks. A page that shows CNCP at 0.5%
  tells readers that CNCP is healthy, but most of its failures are in the
  deploy stages.
* Next to Evergreen, the number invites a comparison that is not correct. The
  CNCP one-pager says that the two systems test different code with different
  jobs. Also, the CNCP pull request workflows run the same test jobs before
  merge, so the number after merge is low by design.
* The CNE team's feedback is that this number does not show how CNCP is doing,
  so it fails the first criterion.

The CI part of CNCP gets a place in the later release instead. The pipeline
failure rate can show the failures by stage (test, dev, qa, staging, prod), so
the test stage appears next to the deploy stages.

### Known risks

These are the known risks that come from choosing option 1:

1. We haven't yet estimated the complexity of the loader change. The cause
   (`filter=latest`) is our inference from the data, and we have not seen the
   extraction code. The collector-side workaround does not depend on a loader change, but only if we plan it into the next release.
2. The project delivery date slips further, at a time when the project is
   already delayed. Option 1 keeps the first release closer to on-schedule because the
   first release does not depend on CNCP. 

### Open questions

We also have four questions for the CNE team about the pipeline failure rate:

1. Does a deploy failure that the environment caused count? The
`voyage-entitlements` QA deploy, for example, failed on 8 of 19 commits, and 7
of those failures came directly after another failure. 
2. How do we count a run that waits for a prod approval, given that 125 runs had no conclusion
when they were last loaded? 
3. Does a re-run by `mms-deploy-trigger[bot]`,
which started 136 of the 183 re-runs, mean that an earlier attempt failed?
4. Is a run with a higher `run_number` always a later commit, given that
some workflows use `cancel-in-progress: false`?
