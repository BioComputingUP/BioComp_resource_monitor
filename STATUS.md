# BioComp resource monitor status

[![monitoring](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/monitoring.json)](https://github.com/BioComputingUP/BioComp_resource_monitor/actions/workflows/monitor-check.yml) [![up](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/up.json)](#all-resources) [![api](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/api.json)](#all-resources) [![down](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/down.json)](#needs-attention) [![runs 24h](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/runs-24h.json)](https://github.com/BioComputingUP/BioComp_resource_monitor/actions/workflows/monitor-check.yml) [![activity](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/activity.json)](#repository-activity)

## 🟢 Monitoring is ACTIVE

| | |
|---|---|
| **Monitored** | 30 websites and 9 APIs — every one, every 20 minutes, continuously |
| **Last check** | 2026-12-29T23:58:54Z (1 min ago) |
| **Runs in the last 24 h** | 86 of a target 72 |
| **Checks recorded** | 4881 runs since monitoring began |
| **Runs on** | [GitHub Actions → monitor-check](https://github.com/BioComputingUP/BioComp_resource_monitor/actions/workflows/monitor-check.yml) |
| **Visual dashboard** | https://biocomputingup.github.io/BioComp_resource_monitor/ |

### Right now

🟢 up **22** · 🟡 challenged **0** · 🔴 down **8** · ⚪ never checked **0** · 🔗 check URL to review **0**

**APIs:** 🟢 OK **9** of 9 · 🔴 down **0** (of which 🟠 responding with the wrong payload **0**)

An API counts as up only when it answers 2xx with JSON that matches its `api.expect` in resources.yml; a `bad_payload:*` reason means it answered, but with the wrong content. Uptime = (up + challenged) ÷ recorded checks. Coverage = recorded ÷ expected checks. 99.00% is a reference line only; it sorts the list below. Full definitions: [monitor/README.md](https://github.com/BioComputingUP/BioComp_resource_monitor/blob/main/monitor/README.md).

---

## Repository activity

`Last push` is the latest push to **any** branch; `Head commit` is the tip of the default branch. The full timeline is in [activity_history.jsonl](https://github.com/BioComputingUP/BioComp_resource_monitor/blob/monitor-data/activity_history.jsonl).

| Resource | Repository | Last push | Activity | Head commit |
|---|---|---|---|---|
| MobiDB | [BioComputingUP/mobidb-ui](https://github.com/BioComputingUP/mobidb-ui) | — (never) | ⚪ unknown ⚠️ 404: repository not found or private; the token cannot read it (set the ACTIVITY_TOKEN secret) | — |
| PED | [BioComputingUP/ped5-ui](https://github.com/BioComputingUP/ped5-ui) `main` | 2026-09-07T12:26:09Z (113 days ago) | 🔴 quiet (≥30 d) | [`40b2996`](https://github.com/BioComputingUP/ped5-ui/commit/40b2996038ee81412725d4737d6e4d3f67f287a3) Test local configuration — Ivan Mičetić, 2026-09-07 |
| APICURON | [BioComputingUP/apicuron](https://github.com/BioComputingUP/apicuron) `master` | 2026-12-22T11:20:27Z (7 days ago) | 🟡 recent (<30 d) | [`9856076`](https://github.com/BioComputingUP/apicuron/commit/98560762d6422610051c606e6ff992132232d7e2) fix(widget): call the APICURON API instead of the embedding page's origin — Adel Bouhraoua, 2026-12-22 |
| RING | [BioComputingUP/ring-ui](https://github.com/BioComputingUP/ring-ui) | — (never) | ⚪ unknown ⚠️ 404: repository not found or private; the token cannot read it (set the ACTIVITY_TOKEN secret) | — |
| BioComputing UP website | [BioComputingUP/bup-ui](https://github.com/BioComputingUP/bup-ui) | — (never) | ⚪ unknown ⚠️ 404: repository not found or private; the token cannot read it (set the ACTIVITY_TOKEN secret) | — |
| NTO Registry | [BioComputingUP/nto-registry](https://github.com/BioComputingUP/nto-registry) `main` | 2026-10-22T15:37:29Z (68 days ago) | 🔴 quiet (≥30 d) | [`9057881`](https://github.com/BioComputingUP/nto-registry/commit/90578813a42b509c956b8ddfe0a72f05351166fd) Security: update site dependencies to clear npm audit advisories — Gavin Farrell, 2026-10-22 |
| DOME-ML website | [BioComputingUP/dome-ml-ui](https://github.com/BioComputingUP/dome-ml-ui) | — (never) | ⚪ unknown ⚠️ 404: repository not found or private; the token cannot read it (set the ACTIVITY_TOKEN secret) | — |
| DOME Registry | [BioComputingUP/dome-registry](https://github.com/BioComputingUP/dome-registry) `main` | 2026-12-18T18:39:40Z (11 days ago) | 🟡 recent (<30 d) | [`69c8bdc`](https://github.com/BioComputingUP/dome-registry/commit/69c8bdc172043fb67631858522f75e6bccebf960) AI disclaimer update — abdelghaniomar, 2026-12-14 |
| DOME Copilot | [IFCA-Advanced-Computing/dome-copilot](https://github.com/IFCA-Advanced-Computing/dome-copilot) `master` | 2026-03-30T11:32:42Z (274 days ago) | 🔴 quiet (≥30 d) ⚠️ API error, showing last known | [`e157c7b`](https://github.com/IFCA-Advanced-Computing/dome-copilot/commit/e157c7b56b2ef326dd9b3523b270591ba65a3542) feat: make the model names configurable — Ignacio Heredia, 2026-03-30 |
| OSAI | [BioComputingUP/dome-ml-osai-ui](https://github.com/BioComputingUP/dome-ml-osai-ui) | — (never) | ⚪ unknown ⚠️ 404: repository not found or private; the token cannot read it (set the ACTIVITY_TOKEN secret) | — |
| DOME Observatory | [BioComputingUP/dome-ml-observatory](https://github.com/BioComputingUP/dome-ml-observatory) `main` | 2026-12-18T02:07:49Z (11 days ago) | 🟡 recent (<30 d) | [`d24725e`](https://github.com/BioComputingUP/dome-ml-observatory/commit/d24725e16c4533f53aaa906ab3e675320a2369a2) Search: drop a needless escape in the Model type word match, which failed lint — gavinfarrell, 2026-12-18 |

---

## Needs attention

### 🔴 Currently down

**8** of 39 websites and APIs are down.

| Resource | Since (UTC) | Reason | 30d uptime |
|---|---|---|---|
| [PED](https://proteinensemble.org/) | 2026-12-29T23:58:54Z | `connection_error` | 98.52% |
| [FuzDB](https://fuzdb.org/) | 2026-12-29T23:58:54Z | `connection_error` | 98.64% |
| [CAID](https://caid.idpcentral.org/) | 2026-12-29T23:58:54Z | `connection_error` | 98.64% |
| [IDPcentral](https://idpcentral.org/) | 2026-12-29T23:58:54Z | `connection_error` | 98.64% |
| [FuzPred](https://fuzpred.bio.unipd.it/predictor) | 2026-12-29T23:58:54Z | `connection_error` | 98.72% |
| [Bluues](https://bluues.biocomputingup.it/) | 2026-12-29T23:58:54Z | `connection_error` | 98.60% |
| [DOME-ML website](https://dome-ml.org/) | 2026-12-29T23:58:54Z | `connection_error` | 98.64% |
| [DOME Registry](https://registry.dome-ml.org/) | 2026-12-29T23:58:54Z | `connection_error` | 98.56% |

🔗 = the check URL returns 404/410; see below.

### 🔗 Check URL needs review

None.

### 📉 Below 99.00% over the last 30 days

**30** resources, worst first.

| Resource | 30d uptime | 30d coverage | Down checks |
|---|---|---|---|
| [BioComputing UP website](https://biocomputingup.it/) | 95.79% | 100.00% | 105 |
| [APICURON API](https://apicuron.org/api/home) | 98.12% | 100.00% | 47 |
| [PED API](https://deposition.proteinensemble.org/api/entries/PED00001) | 98.40% | 100.00% | 40 |
| [APICURON](https://apicuron.org/) | 98.44% | 100.00% | 39 |
| [DOME Copilot](https://copilot.dome-ml.org/) | 98.44% | 100.00% | 39 |
| [DisProt API](https://disprot.org/api/DP00003) | 98.48% | 100.00% | 38 |
| [FuzDB API](https://fuzdb.org/api/entries?entry_id=FC00001) | 98.48% | 100.00% | 38 |
| [CAID API](https://caid.idpcentral.org/dataset-repository/api/dataset/) | 98.48% | 100.00% | 38 |
| [PED](https://proteinensemble.org/) | 98.52% | 100.00% | 37 |
| [VHLdb](https://vhldb.org/) | 98.56% | 100.00% | 36 |
| [DOME Registry](https://registry.dome-ml.org/) | 98.56% | 100.00% | 36 |
| [DOME Registry API](https://registry.dome-ml.org/api/review?skip=0&limit=1) | 98.56% | 100.00% | 36 |
| [Bluues](https://bluues.biocomputingup.it/) | 98.60% | 100.00% | 35 |
| [RepeatsDB](https://repeatsdb.org/) | 98.60% | 100.00% | 35 |
| [INGA](https://inga.bio.unipd.it/) | 98.60% | 100.00% | 35 |
| [DisProt](https://disprot.org/) | 98.64% | 100.00% | 34 |
| [MobiDB API](https://mobidb.org/api/download?acc=P04637&format=json) | 98.64% | 100.00% | 34 |
| [FuzDB](https://fuzdb.org/) | 98.64% | 100.00% | 34 |
| [CAID](https://caid.idpcentral.org/) | 98.64% | 100.00% | 34 |
| [IDPcentral](https://idpcentral.org/) | 98.64% | 100.00% | 34 |
| [RING](https://ring.biocomputingup.it/) | 98.64% | 100.00% | 34 |
| [DOME-ML website](https://dome-ml.org/) | 98.64% | 100.00% | 34 |
| [MobiDB](https://mobidb.org/) | 98.68% | 100.00% | 33 |
| [RepeatsDB API](https://repeatsdb.org/api/production/annotations?skip=0&limit=1) | 98.68% | 100.00% | 33 |
| [FuzDrop](https://fuzdrop.bio.unipd.it/) | 98.68% | 100.00% | 33 |
| [FuzPred](https://fuzpred.bio.unipd.it/predictor) | 98.72% | 100.00% | 32 |
| [PASTA](https://pasta.biocomputingup.it/) | 98.72% | 100.00% | 32 |
| [DOME Observatory](https://observatory.dome-ml.org/) | 98.72% | 100.00% | 32 |
| [OSAI](https://osai.dome-ml.org/) | 98.76% | 100.00% | 31 |
| [PhytotypeDB](http://phytotypedb.bio.unipd.it/) | 98.92% | 100.00% | 27 |

---

## All resources

All 30 websites and 9 APIs, sorted by name. Sortable and searchable on the [dashboard](https://biocomputingup.github.io/BioComp_resource_monitor/).

| Resource | State | Today | 7d | 30d | 90d | 365d | Coverage 30d | p95 30d |
|---|---|---|---|---|---|---|---|---|
| [Align2](http://old.protein.bio.unipd.it/align2/) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.96% | 99.96% | 100.00% | ≤2000 ms |
| [APICURON](https://apicuron.org/) | 🟢 up | 96.51% | 97.05% | 98.44% | 99.08% | 99.08% | 100.00% | ≤2000 ms |
| [APICURON API](https://apicuron.org/api/home) | 🟢 up | 95.35% | 96.73% | 98.12% | 98.89% | 98.89% | 100.00% | ≤2000 ms |
| [BioComputing UP website](https://biocomputingup.it/) | 🟢 up | 94.19% | 93.45% | 95.79% | 97.58% | 97.58% | 100.00% | ≤5000 ms |
| [Bluues](https://bluues.biocomputingup.it/) | 🔴 down | 98.84% | 97.22% | 98.60% | 99.18% | 99.18% | 100.00% | ≤2000 ms |
| [CAID](https://caid.idpcentral.org/) | 🔴 down | 96.51% | 97.05% | 98.64% | 99.22% | 99.22% | 100.00% | ≤2000 ms |
| [CAID API](https://caid.idpcentral.org/dataset-repository/api/dataset/) | 🟢 up | 94.19% | 96.40% | 98.48% | 99.10% | 99.10% | 100.00% | ≤2000 ms |
| [DisProt](https://disprot.org/) | 🟢 up | 100.00% | 97.55% | 98.64% | 99.20% | 99.20% | 100.00% | ≤2000 ms |
| [DisProt API](https://disprot.org/api/DP00003) | 🟢 up | 97.67% | 96.89% | 98.48% | 99.04% | 99.04% | 100.00% | ≤2000 ms |
| [DOME Copilot](https://copilot.dome-ml.org/) | 🟢 up | 98.84% | 96.56% | 98.44% | 96.97% | 96.97% | 100.00% | ≤2000 ms |
| [DOME Observatory](https://observatory.dome-ml.org/) | 🟢 up | 98.84% | 97.22% | 98.72% | 99.26% | 99.26% | 100.00% | ≤2000 ms |
| [DOME Registry](https://registry.dome-ml.org/) | 🔴 down | 97.67% | 97.22% | 98.56% | 99.14% | 99.14% | 100.00% | ≤2000 ms |
| [DOME Registry API](https://registry.dome-ml.org/api/review?skip=0&limit=1) | 🟢 up | 98.84% | 97.38% | 98.56% | 99.18% | 99.18% | 100.00% | ≤2000 ms |
| [DOME-ML website](https://dome-ml.org/) | 🔴 down | 96.51% | 97.05% | 98.64% | 99.20% | 99.20% | 100.00% | ≤2000 ms |
| [FELLS](http://old.protein.bio.unipd.it/fells/) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.98% | 99.98% | 100.00% | ≤2000 ms |
| [FELLS API](http://old.protein.bio.unipd.it/fellsws/status/123456789012345678901234) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.97% | 99.97% | 100.00% | ≤2000 ms |
| [FuzDB](https://fuzdb.org/) | 🔴 down | 97.67% | 97.38% | 98.64% | 99.22% | 99.22% | 100.00% | ≤2000 ms |
| [FuzDB API](https://fuzdb.org/api/entries?entry_id=FC00001) | 🟢 up | 95.35% | 96.56% | 98.48% | 99.14% | 99.14% | 100.00% | ≤2000 ms |
| [FuzDrop](https://fuzdrop.bio.unipd.it/) | 🟢 up | 95.35% | 97.05% | 98.68% | 99.20% | 99.20% | 100.00% | ≤2000 ms |
| [FuzPred](https://fuzpred.bio.unipd.it/predictor) | 🔴 down | 96.51% | 96.89% | 98.72% | 99.22% | 99.22% | 100.00% | ≤2000 ms |
| [IDPcentral](https://idpcentral.org/) | 🔴 down | 96.51% | 97.22% | 98.64% | 99.14% | 99.14% | 100.00% | ≤5000 ms |
| [INGA](https://inga.bio.unipd.it/) | 🟢 up | 98.84% | 97.22% | 98.60% | 99.14% | 99.14% | 100.00% | ≤2000 ms |
| [MobiDB](https://mobidb.org/) | 🟢 up | 97.67% | 97.38% | 98.68% | 99.24% | 99.24% | 100.00% | ≤2000 ms |
| [MobiDB API](https://mobidb.org/api/download?acc=P04637&format=json) | 🟢 up | 98.84% | 97.55% | 98.64% | 99.20% | 99.20% | 100.00% | ≤2000 ms |
| [NEEMO](http://old.protein.bio.unipd.it/neemo/) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.96% | 99.96% | 100.00% | ≤2000 ms |
| [NTO Registry](https://nto-registry.org/) | 🟢 up | 100.00% | 100.00% | 100.00% | 100.00% | 100.00% | 100.00% | ≤1000 ms |
| [OSAI](https://osai.dome-ml.org/) | 🟢 up | 98.84% | 97.55% | 98.76% | 99.28% | 99.28% | 100.00% | ≤2000 ms |
| [PASTA](https://pasta.biocomputingup.it/) | 🟢 up | 100.00% | 97.71% | 98.72% | 99.24% | 99.24% | 100.00% | ≤2000 ms |
| [PED](https://proteinensemble.org/) | 🔴 down | 98.84% | 97.38% | 98.52% | 99.10% | 99.10% | 100.00% | ≤2000 ms |
| [PED API](https://deposition.proteinensemble.org/api/entries/PED00001) | 🟢 up | 95.35% | 96.73% | 98.40% | 98.75% | 98.75% | 100.00% | ≤5000 ms |
| [PhytotypeDB](http://phytotypedb.bio.unipd.it/) | 🟢 up | 100.00% | 97.71% | 98.92% | 99.45% | 99.45% | 100.00% | ≤2000 ms |
| [RAPHAEL](http://old.protein.bio.unipd.it/raphael/) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.96% | 99.96% | 100.00% | ≤2000 ms |
| [RepeatsDB](https://repeatsdb.org/) | 🟢 up | 100.00% | 97.38% | 98.60% | 98.67% | 98.67% | 100.00% | ≤2000 ms |
| [RepeatsDB API](https://repeatsdb.org/api/production/annotations?skip=0&limit=1) | 🟢 up | 98.84% | 97.55% | 98.68% | 98.71% | 98.71% | 100.00% | ≤5000 ms |
| [RepeatsDB-lite](http://old.protein.bio.unipd.it/repeatsdb-lite/) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.98% | 99.98% | 100.00% | ≤2000 ms |
| [RING](https://ring.biocomputingup.it/) | 🟢 up | 98.84% | 97.22% | 98.64% | 99.18% | 99.18% | 100.00% | ≤2000 ms |
| [RUBI](http://old.protein.bio.unipd.it/rubi/) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.96% | 99.96% | 100.00% | ≤5000 ms |
| [SODA](http://old.protein.bio.unipd.it/soda/) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.98% | 99.98% | 100.00% | ≤2000 ms |
| [VHLdb](https://vhldb.org/) | 🟢 up | 100.00% | 97.55% | 98.56% | 99.16% | 99.16% | 100.00% | ≤2000 ms |

---

## Recent state changes

The newest entries from `events.jsonl`, the full audit trail of every state change.

| When (UTC) | Resource | Change | Detail |
|---|---|---|---|
| 2026-12-29T23:58:54Z | DOME Registry | 🟢 up → 🔴 down | `connection_error` |
| 2026-12-29T23:58:54Z | DOME-ML website | 🟢 up → 🔴 down | `connection_error` |
| 2026-12-29T23:58:54Z | Bluues | 🟢 up → 🔴 down | `connection_error` |
| 2026-12-29T23:58:54Z | FuzPred | 🟢 up → 🔴 down | `connection_error` |
| 2026-12-29T23:58:54Z | IDPcentral | 🟢 up → 🔴 down | `connection_error` |
| 2026-12-29T23:58:54Z | CAID | 🟢 up → 🔴 down | `connection_error` |
| 2026-12-29T23:58:54Z | APICURON API | 🔴 down → 🟢 up | `ok` |
| 2026-12-29T23:58:54Z | FuzDB | 🟢 up → 🔴 down | `connection_error` |
| 2026-12-29T23:58:54Z | PED | 🟢 up → 🔴 down | `connection_error` |
| 2026-12-29T23:55:24Z | APICURON API | 🟢 up → 🔴 down | `connection_error` |
| 2026-12-29T23:35:24Z | FuzDrop | 🔴 down → 🟢 up | `ok` |
| 2026-12-29T23:28:22Z | FuzDrop | 🟢 up → 🔴 down | `connection_error` |
| 2026-12-29T22:35:25Z | DOME Observatory | 🔴 down → 🟢 up | `ok` |
| 2026-12-29T22:35:25Z | OSAI | 🔴 down → 🟢 up | `ok` |
| 2026-12-29T22:35:25Z | CAID | 🔴 down → 🟢 up | `ok` |
| 2026-12-29T22:35:25Z | RepeatsDB API | 🔴 down → 🟢 up | `ok` |
| 2026-12-29T22:15:50Z | DOME Observatory | 🟢 up → 🔴 down | `connection_error` |
| 2026-12-29T22:15:50Z | OSAI | 🟢 up → 🔴 down | `connection_error` |
| 2026-12-29T22:15:50Z | CAID | 🟢 up → 🔴 down | `connection_error` |
| 2026-12-29T22:15:50Z | FuzDB API | 🔴 down → 🟢 up | `ok` |
| 2026-12-29T22:15:50Z | RepeatsDB API | 🟢 up → 🔴 down | `connection_error` |
| 2026-12-29T21:55:28Z | FuzDB API | 🟢 up → 🔴 down | `connection_error` |
| 2026-12-29T21:15:26Z | CAID API | 🔴 down → 🟢 up | `ok` |
| 2026-12-29T21:15:26Z | FuzDB API | 🔴 down → 🟢 up | `ok` |
| 2026-12-29T21:15:26Z | FuzDB | 🔴 down → 🟢 up | `ok` |

---

Generated by [monitor/scripts/summarize.py](https://github.com/BioComputingUP/BioComp_resource_monitor/blob/main/monitor/scripts/summarize.py) at **2026-12-29T23:59:55Z**, and rewritten after every check. Machine-readable: [summary.json](https://github.com/BioComputingUP/BioComp_resource_monitor/blob/monitor-data/summary.json).
