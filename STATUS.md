# BioComp resource monitor status

[![monitoring](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/monitoring.json)](https://github.com/BioComputingUP/BioComp_resource_monitor/actions/workflows/monitor-check.yml) [![up](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/up.json)](#all-resources) [![api](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/api.json)](#all-resources) [![down](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/down.json)](#needs-attention) [![runs 24h](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/runs-24h.json)](https://github.com/BioComputingUP/BioComp_resource_monitor/actions/workflows/monitor-check.yml) [![activity](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/activity.json)](#repository-activity)

## 🟢 Monitoring is ACTIVE

| | |
|---|---|
| **Monitored** | 30 websites and 9 APIs — every one, every 20 minutes, continuously |
| **Last check** | 2027-01-02T20:57:43Z (2 min ago) |
| **Runs in the last 24 h** | 87 of a target 72 |
| **Checks recorded** | 5214 runs since monitoring began |
| **Runs on** | [GitHub Actions → monitor-check](https://github.com/BioComputingUP/BioComp_resource_monitor/actions/workflows/monitor-check.yml) |
| **Visual dashboard** | https://biocomputingup.github.io/BioComp_resource_monitor/ |

### Right now

🟢 up **30** · 🟡 challenged **0** · 🔴 down **0** · ⚪ never checked **0** · 🔗 check URL to review **0**

**APIs:** 🟢 OK **8** of 9 · 🔴 down **1** (of which 🟠 responding with the wrong payload **0**)

An API counts as up only when it answers 2xx with JSON that matches its `api.expect` in resources.yml; a `bad_payload:*` reason means it answered, but with the wrong content. Uptime = (up + challenged) ÷ recorded checks. Coverage = recorded ÷ expected checks. 99.00% is a reference line only; it sorts the list below. Full definitions: [monitor/README.md](https://github.com/BioComputingUP/BioComp_resource_monitor/blob/main/monitor/README.md).

---

## Repository activity

`Last push` is the latest push to **any** branch; `Head commit` is the tip of the default branch. The full timeline is in [activity_history.jsonl](https://github.com/BioComputingUP/BioComp_resource_monitor/blob/monitor-data/activity_history.jsonl).

| Resource | Repository | Last push | Activity | Head commit |
|---|---|---|---|---|
| MobiDB | [BioComputingUP/mobidb-ui](https://github.com/BioComputingUP/mobidb-ui) | — (never) | ⚪ unknown ⚠️ 404: repository not found or private; the token cannot read it (set the ACTIVITY_TOKEN secret) | — |
| PED | [BioComputingUP/ped5-ui](https://github.com/BioComputingUP/ped5-ui) `main` | 2026-09-07T12:26:09Z (117 days ago) | 🔴 quiet (≥30 d) | [`40b2996`](https://github.com/BioComputingUP/ped5-ui/commit/40b2996038ee81412725d4737d6e4d3f67f287a3) Test local configuration — Ivan Mičetić, 2026-09-07 |
| APICURON | [BioComputingUP/apicuron](https://github.com/BioComputingUP/apicuron) `master` | 2026-12-22T11:20:27Z (11 days ago) | 🟡 recent (<30 d) | [`9856076`](https://github.com/BioComputingUP/apicuron/commit/98560762d6422610051c606e6ff992132232d7e2) fix(widget): call the APICURON API instead of the embedding page's origin — Adel Bouhraoua, 2026-12-22 |
| RING | [BioComputingUP/ring-ui](https://github.com/BioComputingUP/ring-ui) | — (never) | ⚪ unknown ⚠️ 404: repository not found or private; the token cannot read it (set the ACTIVITY_TOKEN secret) | — |
| BioComputing UP website | [BioComputingUP/bup-ui](https://github.com/BioComputingUP/bup-ui) | — (never) | ⚪ unknown ⚠️ 404: repository not found or private; the token cannot read it (set the ACTIVITY_TOKEN secret) | — |
| NTO Registry | [BioComputingUP/nto-registry](https://github.com/BioComputingUP/nto-registry) `main` | 2026-10-22T15:37:29Z (72 days ago) | 🔴 quiet (≥30 d) | [`9057881`](https://github.com/BioComputingUP/nto-registry/commit/90578813a42b509c956b8ddfe0a72f05351166fd) Security: update site dependencies to clear npm audit advisories — Gavin Farrell, 2026-10-22 |
| DOME-ML website | [BioComputingUP/dome-ml-ui](https://github.com/BioComputingUP/dome-ml-ui) | — (never) | ⚪ unknown ⚠️ 404: repository not found or private; the token cannot read it (set the ACTIVITY_TOKEN secret) | — |
| DOME Registry | [BioComputingUP/dome-registry](https://github.com/BioComputingUP/dome-registry) `main` | 2026-12-18T18:39:40Z (15 days ago) | 🟡 recent (<30 d) | [`69c8bdc`](https://github.com/BioComputingUP/dome-registry/commit/69c8bdc172043fb67631858522f75e6bccebf960) AI disclaimer update — abdelghaniomar, 2026-12-14 |
| DOME Copilot | [IFCA-Advanced-Computing/dome-copilot](https://github.com/IFCA-Advanced-Computing/dome-copilot) `master` | 2026-03-30T11:32:42Z (278 days ago) | 🔴 quiet (≥30 d) ⚠️ API error, showing last known | [`e157c7b`](https://github.com/IFCA-Advanced-Computing/dome-copilot/commit/e157c7b56b2ef326dd9b3523b270591ba65a3542) feat: make the model names configurable — Ignacio Heredia, 2026-03-30 |
| OSAI | [BioComputingUP/dome-ml-osai-ui](https://github.com/BioComputingUP/dome-ml-osai-ui) | — (never) | ⚪ unknown ⚠️ 404: repository not found or private; the token cannot read it (set the ACTIVITY_TOKEN secret) | — |
| DOME Observatory | [BioComputingUP/dome-ml-observatory](https://github.com/BioComputingUP/dome-ml-observatory) `main` | 2026-12-18T02:07:49Z (15 days ago) | 🟡 recent (<30 d) | [`d24725e`](https://github.com/BioComputingUP/dome-ml-observatory/commit/d24725e16c4533f53aaa906ab3e675320a2369a2) Search: drop a needless escape in the Model type word match, which failed lint — gavinfarrell, 2026-12-18 |

---

## Needs attention

### 🔴 Currently down

**1** of 39 websites and APIs are down.

| Resource | Since (UTC) | Reason | 30d uptime |
|---|---|---|---|
| [APICURON API](https://apicuron.org/api/home) | 2027-01-02T20:55:34Z | `read_timeout` | 97.86% |

🔗 = the check URL returns 404/410; see below.

### 🔗 Check URL needs review

None.

### 📉 Below 99.00% over the last 30 days

**30** resources, worst first.

| Resource | 30d uptime | 30d coverage | Down checks |
|---|---|---|---|
| [BioComputing UP website](https://biocomputingup.it/) | 95.39% | 100.00% | 116 |
| [APICURON API](https://apicuron.org/api/home) | 97.86% | 100.00% | 54 |
| [PED API](https://deposition.proteinensemble.org/api/entries/PED00001) | 98.25% | 100.00% | 44 |
| [APICURON](https://apicuron.org/) | 98.25% | 100.00% | 44 |
| [MobiDB API](https://mobidb.org/api/download?acc=P04637&format=json) | 98.41% | 100.00% | 40 |
| [FuzDB API](https://fuzdb.org/api/entries?entry_id=FC00001) | 98.41% | 100.00% | 40 |
| [DisProt API](https://disprot.org/api/DP00003) | 98.45% | 100.00% | 39 |
| [CAID API](https://caid.idpcentral.org/dataset-repository/api/dataset/) | 98.45% | 100.00% | 39 |
| [DOME Copilot](https://copilot.dome-ml.org/) | 98.45% | 100.00% | 39 |
| [PED](https://proteinensemble.org/) | 98.49% | 100.00% | 38 |
| [DOME Registry](https://registry.dome-ml.org/) | 98.49% | 100.00% | 38 |
| [Bluues](https://bluues.biocomputingup.it/) | 98.53% | 100.00% | 37 |
| [DisProt](https://disprot.org/) | 98.53% | 100.00% | 37 |
| [CAID](https://caid.idpcentral.org/) | 98.53% | 100.00% | 37 |
| [IDPcentral](https://idpcentral.org/) | 98.53% | 100.00% | 37 |
| [VHLdb](https://vhldb.org/) | 98.53% | 100.00% | 37 |
| [RepeatsDB](https://repeatsdb.org/) | 98.57% | 100.00% | 36 |
| [RepeatsDB API](https://repeatsdb.org/api/production/annotations?skip=0&limit=1) | 98.57% | 100.00% | 36 |
| [FuzDB](https://fuzdb.org/) | 98.57% | 100.00% | 36 |
| [RING](https://ring.biocomputingup.it/) | 98.57% | 100.00% | 36 |
| [INGA](https://inga.bio.unipd.it/) | 98.57% | 100.00% | 36 |
| [MobiDB](https://mobidb.org/) | 98.61% | 100.00% | 35 |
| [FuzDrop](https://fuzdrop.bio.unipd.it/) | 98.61% | 100.00% | 35 |
| [DOME-ML website](https://dome-ml.org/) | 98.61% | 100.00% | 35 |
| [PASTA](https://pasta.biocomputingup.it/) | 98.65% | 100.00% | 34 |
| [DOME Observatory](https://observatory.dome-ml.org/) | 98.65% | 100.00% | 34 |
| [FuzPred](https://fuzpred.bio.unipd.it/predictor) | 98.69% | 100.00% | 33 |
| [DOME Registry API](https://registry.dome-ml.org/api/review?skip=0&limit=1) | 98.69% | 100.00% | 33 |
| [OSAI](https://osai.dome-ml.org/) | 98.69% | 100.00% | 33 |
| [PhytotypeDB](http://phytotypedb.bio.unipd.it/) | 98.93% | 100.00% | 27 |

---

## All resources

All 30 websites and 9 APIs, sorted by name. Sortable and searchable on the [dashboard](https://biocomputingup.github.io/BioComp_resource_monitor/).

| Resource | State | Today | 7d | 30d | 90d | 365d | Coverage 30d | p95 30d |
|---|---|---|---|---|---|---|---|---|
| [Align2](http://old.protein.bio.unipd.it/align2/) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.96% | 99.96% | 100.00% | ≤2000 ms |
| [APICURON](https://apicuron.org/) | 🟢 up | 98.70% | 98.65% | 98.25% | 99.04% | 99.04% | 100.00% | ≤2000 ms |
| [APICURON API](https://apicuron.org/api/home) | 🔴 down | 97.40% | 98.14% | 97.86% | 98.83% | 98.83% | 100.00% | ≤2000 ms |
| [BioComputing UP website](https://biocomputingup.it/) | 🟢 up | 97.40% | 95.10% | 95.39% | 97.51% | 97.51% | 100.00% | ≤5000 ms |
| [Bluues](https://bluues.biocomputingup.it/) | 🟢 up | 100.00% | 99.49% | 98.53% | 99.19% | 99.19% | 100.00% | ≤5000 ms |
| [CAID](https://caid.idpcentral.org/) | 🟢 up | 100.00% | 98.99% | 98.53% | 99.21% | 99.21% | 100.00% | ≤5000 ms |
| [CAID API](https://caid.idpcentral.org/dataset-repository/api/dataset/) | 🟢 up | 100.00% | 98.99% | 98.45% | 99.14% | 99.14% | 100.00% | ≤5000 ms |
| [DisProt](https://disprot.org/) | 🟢 up | 98.70% | 99.49% | 98.53% | 99.19% | 99.19% | 100.00% | ≤5000 ms |
| [DisProt API](https://disprot.org/api/DP00003) | 🟢 up | 100.00% | 99.49% | 98.45% | 99.08% | 99.08% | 100.00% | ≤5000 ms |
| [DOME Copilot](https://copilot.dome-ml.org/) | 🟢 up | 100.00% | 99.83% | 98.45% | 97.16% | 97.16% | 100.00% | ≤2000 ms |
| [DOME Observatory](https://observatory.dome-ml.org/) | 🟢 up | 100.00% | 99.49% | 98.65% | 99.27% | 99.27% | 100.00% | ≤5000 ms |
| [DOME Registry](https://registry.dome-ml.org/) | 🟢 up | 98.70% | 99.16% | 98.49% | 99.14% | 99.14% | 100.00% | ≤2000 ms |
| [DOME Registry API](https://registry.dome-ml.org/api/review?skip=0&limit=1) | 🟢 up | 100.00% | 99.66% | 98.69% | 99.21% | 99.21% | 100.00% | ≤5000 ms |
| [DOME-ML website](https://dome-ml.org/) | 🟢 up | 100.00% | 99.32% | 98.61% | 99.23% | 99.23% | 100.00% | ≤2000 ms |
| [FELLS](http://old.protein.bio.unipd.it/fells/) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.98% | 99.98% | 100.00% | ≤2000 ms |
| [FELLS API](http://old.protein.bio.unipd.it/fellsws/status/123456789012345678901234) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.97% | 99.97% | 100.00% | ≤2000 ms |
| [FuzDB](https://fuzdb.org/) | 🟢 up | 100.00% | 99.32% | 98.57% | 99.23% | 99.23% | 100.00% | ≤5000 ms |
| [FuzDB API](https://fuzdb.org/api/entries?entry_id=FC00001) | 🟢 up | 100.00% | 98.99% | 98.41% | 99.16% | 99.16% | 100.00% | ≤5000 ms |
| [FuzDrop](https://fuzdrop.bio.unipd.it/) | 🟢 up | 98.70% | 98.99% | 98.61% | 99.21% | 99.21% | 100.00% | ≤5000 ms |
| [FuzPred](https://fuzpred.bio.unipd.it/predictor) | 🟢 up | 100.00% | 99.32% | 98.69% | 99.25% | 99.25% | 100.00% | ≤5000 ms |
| [IDPcentral](https://idpcentral.org/) | 🟢 up | 98.70% | 98.99% | 98.53% | 99.14% | 99.14% | 100.00% | ≤5000 ms |
| [INGA](https://inga.bio.unipd.it/) | 🟢 up | 100.00% | 99.66% | 98.57% | 99.18% | 99.18% | 100.00% | ≤5000 ms |
| [MobiDB](https://mobidb.org/) | 🟢 up | 98.70% | 99.32% | 98.61% | 99.25% | 99.25% | 100.00% | ≤5000 ms |
| [MobiDB API](https://mobidb.org/api/download?acc=P04637&format=json) | 🟢 up | 100.00% | 98.82% | 98.41% | 99.14% | 99.14% | 100.00% | ≤5000 ms |
| [NEEMO](http://old.protein.bio.unipd.it/neemo/) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.96% | 99.96% | 100.00% | ≤2000 ms |
| [NTO Registry](https://nto-registry.org/) | 🟢 up | 100.00% | 100.00% | 100.00% | 100.00% | 100.00% | 100.00% | ≤1000 ms |
| [OSAI](https://osai.dome-ml.org/) | 🟢 up | 100.00% | 99.49% | 98.69% | 99.29% | 99.29% | 100.00% | ≤5000 ms |
| [PASTA](https://pasta.biocomputingup.it/) | 🟢 up | 98.70% | 99.66% | 98.65% | 99.25% | 99.25% | 100.00% | ≤5000 ms |
| [PED](https://proteinensemble.org/) | 🟢 up | 100.00% | 99.66% | 98.49% | 99.14% | 99.14% | 100.00% | ≤2000 ms |
| [PED API](https://deposition.proteinensemble.org/api/entries/PED00001) | 🟢 up | 98.70% | 98.48% | 98.25% | 98.73% | 98.73% | 100.00% | ≤5000 ms |
| [PhytotypeDB](http://phytotypedb.bio.unipd.it/) | 🟢 up | 100.00% | 100.00% | 98.93% | 99.48% | 99.48% | 100.00% | ≤2000 ms |
| [RAPHAEL](http://old.protein.bio.unipd.it/raphael/) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.96% | 99.96% | 100.00% | ≤2000 ms |
| [RepeatsDB](https://repeatsdb.org/) | 🟢 up | 100.00% | 99.83% | 98.57% | 98.73% | 98.73% | 100.00% | ≤5000 ms |
| [RepeatsDB API](https://repeatsdb.org/api/production/annotations?skip=0&limit=1) | 🟢 up | 100.00% | 99.32% | 98.57% | 98.73% | 98.73% | 100.00% | ≤5000 ms |
| [RepeatsDB-lite](http://old.protein.bio.unipd.it/repeatsdb-lite/) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.98% | 99.98% | 100.00% | ≤2000 ms |
| [RING](https://ring.biocomputingup.it/) | 🟢 up | 98.70% | 99.49% | 98.57% | 99.19% | 99.19% | 100.00% | ≤5000 ms |
| [RUBI](http://old.protein.bio.unipd.it/rubi/) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.96% | 99.96% | 100.00% | ≤5000 ms |
| [SODA](http://old.protein.bio.unipd.it/soda/) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.98% | 99.98% | 100.00% | ≤2000 ms |
| [VHLdb](https://vhldb.org/) | 🟢 up | 100.00% | 99.83% | 98.53% | 99.19% | 99.19% | 100.00% | ≤5000 ms |

---

## Recent state changes

The newest entries from `events.jsonl`, the full audit trail of every state change.

| When (UTC) | Resource | Change | Detail |
|---|---|---|---|
| 2027-01-02T20:57:43Z | BioComputing UP website | 🔴 down → 🟢 up | `ok` |
| 2027-01-02T20:55:34Z | BioComputing UP website | 🟢 up → 🔴 down | `connect_timeout` |
| 2027-01-02T20:55:34Z | APICURON API | 🟢 up → 🔴 down | `read_timeout` |
| 2027-01-02T15:49:08Z | APICURON | 🔴 down → 🟢 up | `ok` |
| 2027-01-02T15:49:08Z | MobiDB | 🔴 down → 🟢 up | `ok` |
| 2027-01-02T15:35:21Z | DOME Registry | 🔴 down → 🟢 up | `ok` |
| 2027-01-02T15:35:21Z | IDPcentral | 🔴 down → 🟢 up | `ok` |
| 2027-01-02T15:35:21Z | APICURON | 🟢 up → 🔴 down | `connection_error` |
| 2027-01-02T15:35:21Z | MobiDB | 🟢 up → 🔴 down | `connection_error` |
| 2027-01-02T15:35:21Z | DisProt | 🔴 down → 🟢 up | `ok` |
| 2027-01-02T15:32:45Z | DOME Registry | 🟢 up → 🔴 down | `connection_error` |
| 2027-01-02T15:32:45Z | IDPcentral | 🟢 up → 🔴 down | `connection_error` |
| 2027-01-02T15:32:45Z | DisProt | 🟢 up → 🔴 down | `connection_error` |
| 2027-01-02T14:56:17Z | BioComputing UP website | 🔴 down → 🟢 up | `ok` |
| 2027-01-02T14:54:47Z | BioComputing UP website | 🟢 up → 🔴 down | `connect_timeout` |
| 2027-01-02T02:35:21Z | PASTA | 🔴 down → 🟢 up | `ok` |
| 2027-01-02T02:35:21Z | FuzDrop | 🔴 down → 🟢 up | `ok` |
| 2027-01-02T02:35:21Z | RING | 🔴 down → 🟢 up | `ok` |
| 2027-01-02T02:35:21Z | PED API | 🔴 down → 🟢 up | `ok` |
| 2027-01-02T02:15:24Z | PASTA | 🟢 up → 🔴 down | `connection_error` |
| 2027-01-02T02:15:24Z | FuzDrop | 🟢 up → 🔴 down | `connection_error` |
| 2027-01-02T02:15:24Z | RING | 🟢 up → 🔴 down | `connection_error` |
| 2027-01-02T02:15:24Z | PED API | 🟢 up → 🔴 down | `connection_error` |
| 2027-01-01T22:35:21Z | BioComputing UP website | 🔴 down → 🟢 up | `ok` |
| 2027-01-01T22:15:45Z | BioComputing UP website | 🟢 up → 🔴 down | `connect_timeout` |

---

Generated by [monitor/scripts/summarize.py](https://github.com/BioComputingUP/BioComp_resource_monitor/blob/main/monitor/scripts/summarize.py) at **2027-01-02T20:59:37Z**, and rewritten after every check. Machine-readable: [summary.json](https://github.com/BioComputingUP/BioComp_resource_monitor/blob/monitor-data/summary.json).
