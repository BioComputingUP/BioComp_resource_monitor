# BioComp resource monitor status

[![monitoring](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/monitoring.json)](https://github.com/BioComputingUP/BioComp_resource_monitor/actions/workflows/monitor-check.yml) [![up](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/up.json)](#all-resources) [![api](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/api.json)](#all-resources) [![down](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/down.json)](#needs-attention) [![runs 24h](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/runs-24h.json)](https://github.com/BioComputingUP/BioComp_resource_monitor/actions/workflows/monitor-check.yml) [![activity](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/activity.json)](#repository-activity)

## 🟢 Monitoring is ACTIVE

| | |
|---|---|
| **Monitored** | 32 websites and 9 APIs — every one, every 20 minutes, continuously |
| **Last check** | 2026-12-18T23:55:38Z (0 min ago) |
| **Runs in the last 24 h** | 89 of a target 72 |
| **Checks recorded** | 3913 runs since monitoring began |
| **Runs on** | [GitHub Actions → monitor-check](https://github.com/BioComputingUP/BioComp_resource_monitor/actions/workflows/monitor-check.yml) |
| **Visual dashboard** | https://biocomputingup.github.io/BioComp_resource_monitor/ |

### Right now

🟢 up **32** · 🟡 challenged **0** · 🔴 down **0** · ⚪ never checked **0** · 🔗 check URL to review **0**

**APIs:** 🟢 OK **9** of 9 · 🔴 down **0** (of which 🟠 responding with the wrong payload **0**)

An API counts as up only when it answers 2xx with JSON that matches its `api.expect` in resources.yml; a `bad_payload:*` reason means it answered, but with the wrong content. Uptime = (up + challenged) ÷ recorded checks. Coverage = recorded ÷ expected checks. 99.00% is a reference line only; it sorts the list below. Full definitions: [monitor/README.md](https://github.com/BioComputingUP/BioComp_resource_monitor/blob/main/monitor/README.md).

---

## Repository activity

`Last push` is the latest push to **any** branch; `Head commit` is the tip of the default branch. The full timeline is in [activity_history.jsonl](https://github.com/BioComputingUP/BioComp_resource_monitor/blob/monitor-data/activity_history.jsonl).

| Resource | Repository | Last push | Activity | Head commit |
|---|---|---|---|---|
| MobiDB | [BioComputingUP/mobidb-ui](https://github.com/BioComputingUP/mobidb-ui) | — (never) | ⚪ unknown ⚠️ 404: repository not found or private; the token cannot read it (set the ACTIVITY_TOKEN secret) | — |
| PED | [BioComputingUP/ped5-ui](https://github.com/BioComputingUP/ped5-ui) `main` | 2026-09-07T12:26:09Z (102 days ago) | 🔴 quiet (≥30 d) | [`40b2996`](https://github.com/BioComputingUP/ped5-ui/commit/40b2996038ee81412725d4737d6e4d3f67f287a3) Test local configuration — Ivan Mičetić, 2026-09-07 |
| APICURON | [BioComputingUP/apicuron](https://github.com/BioComputingUP/apicuron) `master` | 2026-12-18T17:13:28Z (6 h ago) | 🟢 active (<7 d) | [`88a6360`](https://github.com/BioComputingUP/apicuron/commit/88a63600ce6fd3d4ebc00f4e7dbbbdc5343eadef) Merge pull request #44 from BioComputingUP/hotfix/about-funding-and-preservation — Mehdi Zoubiri, 2026-12-18 |
| RING | [BioComputingUP/ring-ui](https://github.com/BioComputingUP/ring-ui) | — (never) | ⚪ unknown ⚠️ 404: repository not found or private; the token cannot read it (set the ACTIVITY_TOKEN secret) | — |
| BioComputing UP website | [BioComputingUP/bup-ui](https://github.com/BioComputingUP/bup-ui) | — (never) | ⚪ unknown ⚠️ 404: repository not found or private; the token cannot read it (set the ACTIVITY_TOKEN secret) | — |
| NTO Registry | [BioComputingUP/nto-registry](https://github.com/BioComputingUP/nto-registry) `main` | 2026-10-22T15:37:29Z (57 days ago) | 🔴 quiet (≥30 d) | [`9057881`](https://github.com/BioComputingUP/nto-registry/commit/90578813a42b509c956b8ddfe0a72f05351166fd) Security: update site dependencies to clear npm audit advisories — Gavin Farrell, 2026-10-22 |
| DOME-ML website | [BioComputingUP/dome-ml-ui](https://github.com/BioComputingUP/dome-ml-ui) | — (never) | ⚪ unknown ⚠️ 404: repository not found or private; the token cannot read it (set the ACTIVITY_TOKEN secret) | — |
| DOME Registry | [BioComputingUP/dome-registry](https://github.com/BioComputingUP/dome-registry) `main` | 2026-12-18T18:39:40Z (5 h ago) | 🟢 active (<7 d) | [`69c8bdc`](https://github.com/BioComputingUP/dome-registry/commit/69c8bdc172043fb67631858522f75e6bccebf960) AI disclaimer update — abdelghaniomar, 2026-12-14 |
| DOME Copilot | [IFCA-Advanced-Computing/dome-copilot](https://github.com/IFCA-Advanced-Computing/dome-copilot) `master` | 2026-03-30T11:32:42Z (263 days ago) | 🔴 quiet (≥30 d) ⚠️ API error, showing last known | [`e157c7b`](https://github.com/IFCA-Advanced-Computing/dome-copilot/commit/e157c7b56b2ef326dd9b3523b270591ba65a3542) feat: make the model names configurable — Ignacio Heredia, 2026-03-30 |
| OSAI | [BioComputingUP/dome-ml-osai-ui](https://github.com/BioComputingUP/dome-ml-osai-ui) | — (never) | ⚪ unknown ⚠️ 404: repository not found or private; the token cannot read it (set the ACTIVITY_TOKEN secret) | — |
| DOME Observatory | [BioComputingUP/dome-ml-observatory](https://github.com/BioComputingUP/dome-ml-observatory) `main` | 2026-12-18T02:07:49Z (21 h ago) | 🟢 active (<7 d) | [`d24725e`](https://github.com/BioComputingUP/dome-ml-observatory/commit/d24725e16c4533f53aaa906ab3e675320a2369a2) Search: drop a needless escape in the Model type word match, which failed lint — gavinfarrell, 2026-12-18 |

---

## Needs attention

### 🔴 Currently down

None — every monitored website and API is up.

### 🔗 Check URL needs review

None.

### 📉 Below 99.00% over the last 30 days

**4** resources, worst first.

| Resource | 30d uptime | 30d coverage | Down checks |
|---|---|---|---|
| [BLUUES](http://old.protein.bio.unipd.it/bluues/) | 98.61% | 100.00% | 34 |
| [PASTA 2.0](http://old.protein.bio.unipd.it/pasta2/) | 98.65% | 100.00% | 33 |
| [PED API](https://deposition.proteinensemble.org/api/entries/PED00001) | 98.69% | 100.00% | 32 |
| [BioComputing UP website](https://biocomputingup.it/) | 98.69% | 100.00% | 32 |

---

## All resources

All 32 websites and 9 APIs, sorted by name. Sortable and searchable on the [dashboard](https://biocomputingup.github.io/BioComp_resource_monitor/).

| Resource | State | Today | 7d | 30d | 90d | 365d | Coverage 30d | p95 30d |
|---|---|---|---|---|---|---|---|---|
| [Align2](http://old.protein.bio.unipd.it/align2/) | 🟢 up | 100.00% | 100.00% | 99.92% | 99.95% | 99.95% | 100.00% | ≤5000 ms |
| [APICURON](https://apicuron.org/) | 🟢 up | 100.00% | 99.47% | 99.18% | 99.44% | 99.44% | 100.00% | ≤2000 ms |
| [APICURON API](https://apicuron.org/api/home) | 🟢 up | 100.00% | 100.00% | 99.27% | 99.49% | 99.49% | 100.00% | ≤2000 ms |
| [BioComputing UP website](https://biocomputingup.it/) | 🟢 up | 92.05% | 95.10% | 98.69% | 98.85% | 98.85% | 100.00% | ≤5000 ms |
| [BLUUES](https://bluues.biocomputingup.it/) | 🟢 up | 100.00% | 99.65% | 99.27% | 99.49% | 99.49% | 100.00% | ≤2000 ms |
| [BLUUES](http://old.protein.bio.unipd.it/bluues/) | 🟢 up | 92.05% | 95.10% | 98.61% | 99.13% | 99.13% | 100.00% | ≤10000 ms |
| [CAID](https://caid.idpcentral.org/) | 🟢 up | 100.00% | 99.47% | 99.27% | 99.49% | 99.49% | 100.00% | ≤2000 ms |
| [CAID API](https://caid.idpcentral.org/dataset-repository/api/dataset/) | 🟢 up | 100.00% | 99.65% | 99.22% | 99.46% | 99.46% | 100.00% | ≤2000 ms |
| [DisProt](https://disprot.org/) | 🟢 up | 100.00% | 99.82% | 99.27% | 99.49% | 99.49% | 100.00% | ≤2000 ms |
| [DisProt API](https://disprot.org/api/DP00003) | 🟢 up | 100.00% | 99.82% | 99.14% | 99.41% | 99.41% | 100.00% | ≤2000 ms |
| [DOME Copilot](https://copilot.dome-ml.org/) | 🟢 up | 100.00% | 99.65% | 99.27% | 96.83% | 96.83% | 100.00% | ≤2000 ms |
| [DOME Observatory](https://observatory.dome-ml.org/) | 🟢 up | 100.00% | 99.82% | 99.31% | 99.54% | 99.54% | 100.00% | ≤2000 ms |
| [DOME Registry](https://registry.dome-ml.org/) | 🟢 up | 100.00% | 99.82% | 99.18% | 99.46% | 99.46% | 100.00% | ≤2000 ms |
| [DOME Registry API](https://registry.dome-ml.org/api/review?skip=0&limit=1) | 🟢 up | 100.00% | 99.82% | 99.14% | 99.44% | 99.44% | 100.00% | ≤2000 ms |
| [DOME-ML website](https://dome-ml.org/) | 🟢 up | 100.00% | 99.65% | 99.22% | 99.46% | 99.46% | 100.00% | ≤2000 ms |
| [FELLS](http://old.protein.bio.unipd.it/fells/) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.97% | 99.97% | 100.00% | ≤5000 ms |
| [FELLS API](http://old.protein.bio.unipd.it/fellsws/status/123456789012345678901234) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.96% | 99.96% | 100.00% | ≤2000 ms |
| [FuzDB](https://fuzdb.org/) | 🟢 up | 100.00% | 99.82% | 99.35% | 99.54% | 99.54% | 100.00% | ≤2000 ms |
| [FuzDB API](https://fuzdb.org/api/entries?entry_id=FC00001) | 🟢 up | 100.00% | 99.82% | 99.35% | 99.54% | 99.54% | 100.00% | ≤2000 ms |
| [FuzDrop](https://fuzdrop.bio.unipd.it/) | 🟢 up | 100.00% | 99.82% | 99.27% | 99.49% | 99.49% | 100.00% | ≤2000 ms |
| [FuzPred](https://fuzpred.bio.unipd.it/predictor) | 🟢 up | 100.00% | 100.00% | 99.31% | 99.51% | 99.51% | 100.00% | ≤2000 ms |
| [IDPcentral](https://idpcentral.org/) | 🟢 up | 100.00% | 99.82% | 99.27% | 99.44% | 99.44% | 100.00% | ≤5000 ms |
| [INGA](https://inga.bio.unipd.it/) | 🟢 up | 100.00% | 99.82% | 99.22% | 99.46% | 99.46% | 100.00% | ≤2000 ms |
| [MobiDB](https://mobidb.org/) | 🟢 up | 100.00% | 100.00% | 99.35% | 99.54% | 99.54% | 100.00% | ≤2000 ms |
| [MobiDB API](https://mobidb.org/api/download?acc=P04637&format=json) | 🟢 up | 100.00% | 99.82% | 99.31% | 99.51% | 99.51% | 100.00% | ≤2000 ms |
| [NEEMO](http://old.protein.bio.unipd.it/neemo/) | 🟢 up | 100.00% | 100.00% | 99.92% | 99.95% | 99.95% | 100.00% | ≤2000 ms |
| [NTO Registry](https://nto-registry.org/) | 🟢 up | 100.00% | 100.00% | 100.00% | 100.00% | 100.00% | 100.00% | ≤1000 ms |
| [OSAI](https://osai.dome-ml.org/) | 🟢 up | 100.00% | 100.00% | 99.35% | 99.57% | 99.57% | 100.00% | ≤2000 ms |
| [PASTA](https://pasta.biocomputingup.it/) | 🟢 up | 100.00% | 99.65% | 99.27% | 99.49% | 99.49% | 100.00% | ≤2000 ms |
| [PASTA 2.0](http://old.protein.bio.unipd.it/pasta2/) | 🟢 up | 92.05% | 95.10% | 98.65% | 99.16% | 99.16% | 100.00% | ≤10000 ms |
| [PED](https://proteinensemble.org/) | 🟢 up | 100.00% | 99.82% | 99.22% | 99.46% | 99.46% | 100.00% | ≤2000 ms |
| [PED API](https://deposition.proteinensemble.org/api/entries/PED00001) | 🟢 up | 100.00% | 99.65% | 98.69% | 99.05% | 99.05% | 100.00% | ≤5000 ms |
| [PhytotypeDB](http://phytotypedb.bio.unipd.it/) | 🟢 up | 100.00% | 100.00% | 99.47% | 99.67% | 99.67% | 100.00% | ≤2000 ms |
| [RAPHAEL](http://old.protein.bio.unipd.it/raphael/) | 🟢 up | 100.00% | 100.00% | 99.92% | 99.95% | 99.95% | 100.00% | ≤2000 ms |
| [RepeatsDB](https://repeatsdb.org/) | 🟢 up | 100.00% | 99.82% | 99.27% | 98.88% | 98.88% | 100.00% | ≤2000 ms |
| [RepeatsDB API](https://repeatsdb.org/api/production/annotations?skip=0&limit=1) | 🟢 up | 100.00% | 99.82% | 99.27% | 98.88% | 98.88% | 100.00% | ≤5000 ms |
| [RepeatsDB-lite](http://old.protein.bio.unipd.it/repeatsdb-lite/) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.97% | 99.97% | 100.00% | ≤2000 ms |
| [RING](https://ring.biocomputingup.it/) | 🟢 up | 100.00% | 99.82% | 99.27% | 99.49% | 99.49% | 100.00% | ≤2000 ms |
| [RUBI](http://old.protein.bio.unipd.it/rubi/) | 🟢 up | 100.00% | 100.00% | 99.92% | 99.95% | 99.95% | 100.00% | ≤5000 ms |
| [SODA](http://old.protein.bio.unipd.it/soda/) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.97% | 99.97% | 100.00% | ≤2000 ms |
| [VHLdb](https://vhldb.org/) | 🟢 up | 100.00% | 99.47% | 99.22% | 99.46% | 99.46% | 100.00% | ≤2000 ms |

---

## Recent state changes

The newest entries from `events.jsonl`, the full audit trail of every state change.

| When (UTC) | Resource | Change | Detail |
|---|---|---|---|
| 2026-12-18T20:41:39Z | PASTA 2.0 | 🔴 down → 🟢 up | `ok` |
| 2026-12-18T20:41:39Z | BLUUES | 🔴 down → 🟢 up | `ok` |
| 2026-12-18T20:41:39Z | BioComputing UP website | 🔴 down → 🟢 up | `ok` |
| 2026-12-18T20:35:40Z | PASTA 2.0 | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-18T20:35:40Z | BLUUES | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-18T20:35:40Z | BioComputing UP website | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-18T18:29:38Z | PASTA 2.0 | 🔴 down → 🟢 up | `http_403` |
| 2026-12-18T18:29:38Z | BLUUES | 🔴 down → 🟢 up | `http_403` |
| 2026-12-18T18:29:38Z | BioComputing UP website | 🔴 down → 🟢 up | `http_403` |
| 2026-12-18T18:22:53Z | PASTA 2.0 | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-18T18:22:53Z | BLUUES | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-18T18:22:53Z | BioComputing UP website | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-18T15:15:29Z | PASTA 2.0 | 🔴 down → 🟢 up | `ok` |
| 2026-12-18T15:15:29Z | BLUUES | 🔴 down → 🟢 up | `ok` |
| 2026-12-18T15:15:29Z | BioComputing UP website | 🔴 down → 🟢 up | `ok` |
| 2026-12-18T14:55:49Z | PASTA 2.0 | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-18T14:55:49Z | BLUUES | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-18T14:55:49Z | BioComputing UP website | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-18T13:55:24Z | PASTA 2.0 | 🔴 down → 🟢 up | `ok` |
| 2026-12-18T13:55:24Z | BLUUES | 🔴 down → 🟢 up | `ok` |
| 2026-12-18T13:55:24Z | BioComputing UP website | 🔴 down → 🟢 up | `ok` |
| 2026-12-18T13:35:37Z | PASTA 2.0 | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-18T13:35:37Z | BLUUES | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-18T13:35:37Z | BioComputing UP website | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-18T06:55:25Z | PASTA 2.0 | 🔴 down → 🟢 up | `ok` |

---

Generated by [monitor/scripts/summarize.py](https://github.com/BioComputingUP/BioComp_resource_monitor/blob/main/monitor/scripts/summarize.py) at **2026-12-18T23:55:47Z**, and rewritten after every check. Machine-readable: [summary.json](https://github.com/BioComputingUP/BioComp_resource_monitor/blob/monitor-data/summary.json).
