# BioComp resource monitor status

[![monitoring](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/monitoring.json)](https://github.com/BioComputingUP/BioComp_resource_monitor/actions/workflows/monitor-check.yml) [![up](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/up.json)](#all-resources) [![api](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/api.json)](#all-resources) [![down](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/down.json)](#needs-attention) [![runs 24h](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/runs-24h.json)](https://github.com/BioComputingUP/BioComp_resource_monitor/actions/workflows/monitor-check.yml) [![activity](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/activity.json)](#repository-activity)

## 🟢 Monitoring is ACTIVE

| | |
|---|---|
| **Monitored** | 30 websites and 9 APIs — every one, every 20 minutes, continuously |
| **Last check** | 2026-12-25T23:55:26Z (0 min ago) |
| **Runs in the last 24 h** | 87 of a target 72 |
| **Checks recorded** | 4532 runs since monitoring began |
| **Runs on** | [GitHub Actions → monitor-check](https://github.com/BioComputingUP/BioComp_resource_monitor/actions/workflows/monitor-check.yml) |
| **Visual dashboard** | https://biocomputingup.github.io/BioComp_resource_monitor/ |

### Right now

🟢 up **30** · 🟡 challenged **0** · 🔴 down **0** · ⚪ never checked **0** · 🔗 check URL to review **0**

**APIs:** 🟢 OK **9** of 9 · 🔴 down **0** (of which 🟠 responding with the wrong payload **0**)

An API counts as up only when it answers 2xx with JSON that matches its `api.expect` in resources.yml; a `bad_payload:*` reason means it answered, but with the wrong content. Uptime = (up + challenged) ÷ recorded checks. Coverage = recorded ÷ expected checks. 99.00% is a reference line only; it sorts the list below. Full definitions: [monitor/README.md](https://github.com/BioComputingUP/BioComp_resource_monitor/blob/main/monitor/README.md).

---

## Repository activity

`Last push` is the latest push to **any** branch; `Head commit` is the tip of the default branch. The full timeline is in [activity_history.jsonl](https://github.com/BioComputingUP/BioComp_resource_monitor/blob/monitor-data/activity_history.jsonl).

| Resource | Repository | Last push | Activity | Head commit |
|---|---|---|---|---|
| MobiDB | [BioComputingUP/mobidb-ui](https://github.com/BioComputingUP/mobidb-ui) | — (never) | ⚪ unknown ⚠️ 404: repository not found or private; the token cannot read it (set the ACTIVITY_TOKEN secret) | — |
| PED | [BioComputingUP/ped5-ui](https://github.com/BioComputingUP/ped5-ui) `main` | 2026-09-07T12:26:09Z (109 days ago) | 🔴 quiet (≥30 d) | [`40b2996`](https://github.com/BioComputingUP/ped5-ui/commit/40b2996038ee81412725d4737d6e4d3f67f287a3) Test local configuration — Ivan Mičetić, 2026-09-07 |
| APICURON | [BioComputingUP/apicuron](https://github.com/BioComputingUP/apicuron) `master` | 2026-12-22T11:20:27Z (3 days ago) | 🟢 active (<7 d) | [`9856076`](https://github.com/BioComputingUP/apicuron/commit/98560762d6422610051c606e6ff992132232d7e2) fix(widget): call the APICURON API instead of the embedding page's origin — Adel Bouhraoua, 2026-12-22 |
| RING | [BioComputingUP/ring-ui](https://github.com/BioComputingUP/ring-ui) | — (never) | ⚪ unknown ⚠️ 404: repository not found or private; the token cannot read it (set the ACTIVITY_TOKEN secret) | — |
| BioComputing UP website | [BioComputingUP/bup-ui](https://github.com/BioComputingUP/bup-ui) | — (never) | ⚪ unknown ⚠️ 404: repository not found or private; the token cannot read it (set the ACTIVITY_TOKEN secret) | — |
| NTO Registry | [BioComputingUP/nto-registry](https://github.com/BioComputingUP/nto-registry) `main` | 2026-10-22T15:37:29Z (64 days ago) | 🔴 quiet (≥30 d) | [`9057881`](https://github.com/BioComputingUP/nto-registry/commit/90578813a42b509c956b8ddfe0a72f05351166fd) Security: update site dependencies to clear npm audit advisories — Gavin Farrell, 2026-10-22 |
| DOME-ML website | [BioComputingUP/dome-ml-ui](https://github.com/BioComputingUP/dome-ml-ui) | — (never) | ⚪ unknown ⚠️ 404: repository not found or private; the token cannot read it (set the ACTIVITY_TOKEN secret) | — |
| DOME Registry | [BioComputingUP/dome-registry](https://github.com/BioComputingUP/dome-registry) `main` | 2026-12-18T18:39:40Z (7 days ago) | 🟡 recent (<30 d) | [`69c8bdc`](https://github.com/BioComputingUP/dome-registry/commit/69c8bdc172043fb67631858522f75e6bccebf960) AI disclaimer update — abdelghaniomar, 2026-12-14 |
| DOME Copilot | [IFCA-Advanced-Computing/dome-copilot](https://github.com/IFCA-Advanced-Computing/dome-copilot) `master` | 2026-03-30T11:32:42Z (270 days ago) | 🔴 quiet (≥30 d) ⚠️ API error, showing last known | [`e157c7b`](https://github.com/IFCA-Advanced-Computing/dome-copilot/commit/e157c7b56b2ef326dd9b3523b270591ba65a3542) feat: make the model names configurable — Ignacio Heredia, 2026-03-30 |
| OSAI | [BioComputingUP/dome-ml-osai-ui](https://github.com/BioComputingUP/dome-ml-osai-ui) | — (never) | ⚪ unknown ⚠️ 404: repository not found or private; the token cannot read it (set the ACTIVITY_TOKEN secret) | — |
| DOME Observatory | [BioComputingUP/dome-ml-observatory](https://github.com/BioComputingUP/dome-ml-observatory) `main` | 2026-12-18T02:07:49Z (7 days ago) | 🟡 recent (<30 d) | [`d24725e`](https://github.com/BioComputingUP/dome-ml-observatory/commit/d24725e16c4533f53aaa906ab3e675320a2369a2) Search: drop a needless escape in the Model type word match, which failed lint — gavinfarrell, 2026-12-18 |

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
| [BioComputing UP website](https://biocomputingup.it/) | 96.82% | 100.00% | 79 |
| [PED API](https://deposition.proteinensemble.org/api/entries/PED00001) | 98.75% | 100.00% | 31 |
| [APICURON API](https://apicuron.org/api/home) | 98.83% | 100.00% | 29 |
| [DOME Copilot](https://copilot.dome-ml.org/) | 98.99% | 100.00% | 25 |

---

## All resources

All 30 websites and 9 APIs, sorted by name. Sortable and searchable on the [dashboard](https://biocomputingup.github.io/BioComp_resource_monitor/).

| Resource | State | Today | 7d | 30d | 90d | 365d | Coverage 30d | p95 30d |
|---|---|---|---|---|---|---|---|---|
| [Align2](http://old.protein.bio.unipd.it/align2/) | 🟢 up | 100.00% | 100.00% | 99.92% | 99.96% | 99.96% | 100.00% | ≤2000 ms |
| [APICURON](https://apicuron.org/) | 🟢 up | 100.00% | 99.03% | 99.07% | 99.38% | 99.38% | 100.00% | ≤2000 ms |
| [APICURON API](https://apicuron.org/api/home) | 🟢 up | 100.00% | 97.74% | 98.83% | 99.25% | 99.25% | 100.00% | ≤2000 ms |
| [BioComputing UP website](https://biocomputingup.it/) | 🟢 up | 96.55% | 92.41% | 96.82% | 97.97% | 97.97% | 100.00% | ≤5000 ms |
| [Bluues](https://bluues.biocomputingup.it/) | 🟢 up | 100.00% | 99.35% | 99.19% | 99.47% | 99.47% | 100.00% | ≤2000 ms |
| [CAID](https://caid.idpcentral.org/) | 🟢 up | 100.00% | 99.84% | 99.31% | 99.54% | 99.54% | 100.00% | ≤2000 ms |
| [CAID API](https://caid.idpcentral.org/dataset-repository/api/dataset/) | 🟢 up | 100.00% | 99.84% | 99.31% | 99.51% | 99.51% | 100.00% | ≤2000 ms |
| [DisProt](https://disprot.org/) | 🟢 up | 100.00% | 99.19% | 99.19% | 99.45% | 99.45% | 100.00% | ≤2000 ms |
| [DisProt API](https://disprot.org/api/DP00003) | 🟢 up | 100.00% | 99.03% | 99.11% | 99.36% | 99.36% | 100.00% | ≤2000 ms |
| [DOME Copilot](https://copilot.dome-ml.org/) | 🟢 up | 100.00% | 98.55% | 98.99% | 97.06% | 97.06% | 100.00% | ≤2000 ms |
| [DOME Observatory](https://observatory.dome-ml.org/) | 🟢 up | 100.00% | 99.68% | 99.31% | 99.56% | 99.56% | 100.00% | ≤2000 ms |
| [DOME Registry](https://registry.dome-ml.org/) | 🟢 up | 100.00% | 99.19% | 99.15% | 99.43% | 99.43% | 100.00% | ≤2000 ms |
| [DOME Registry API](https://registry.dome-ml.org/api/review?skip=0&limit=1) | 🟢 up | 100.00% | 99.52% | 99.11% | 99.45% | 99.45% | 100.00% | ≤2000 ms |
| [DOME-ML website](https://dome-ml.org/) | 🟢 up | 100.00% | 99.84% | 99.31% | 99.51% | 99.51% | 100.00% | ≤2000 ms |
| [FELLS](http://old.protein.bio.unipd.it/fells/) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.98% | 99.98% | 100.00% | ≤2000 ms |
| [FELLS API](http://old.protein.bio.unipd.it/fellsws/status/123456789012345678901234) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.97% | 99.97% | 100.00% | ≤2000 ms |
| [FuzDB](https://fuzdb.org/) | 🟢 up | 100.00% | 99.35% | 99.23% | 99.51% | 99.51% | 100.00% | ≤2000 ms |
| [FuzDB API](https://fuzdb.org/api/entries?entry_id=FC00001) | 🟢 up | 100.00% | 99.52% | 99.27% | 99.54% | 99.54% | 100.00% | ≤2000 ms |
| [FuzDrop](https://fuzdrop.bio.unipd.it/) | 🟢 up | 100.00% | 99.84% | 99.31% | 99.54% | 99.54% | 100.00% | ≤2000 ms |
| [FuzPred](https://fuzpred.bio.unipd.it/predictor) | 🟢 up | 100.00% | 99.84% | 99.36% | 99.56% | 99.56% | 100.00% | ≤2000 ms |
| [IDPcentral](https://idpcentral.org/) | 🟢 up | 100.00% | 99.52% | 99.19% | 99.45% | 99.45% | 100.00% | ≤5000 ms |
| [INGA](https://inga.bio.unipd.it/) | 🟢 up | 100.00% | 99.19% | 99.19% | 99.43% | 99.43% | 100.00% | ≤2000 ms |
| [MobiDB](https://mobidb.org/) | 🟢 up | 100.00% | 99.52% | 99.27% | 99.54% | 99.54% | 100.00% | ≤2000 ms |
| [MobiDB API](https://mobidb.org/api/download?acc=P04637&format=json) | 🟢 up | 100.00% | 99.19% | 99.19% | 99.47% | 99.47% | 100.00% | ≤2000 ms |
| [NEEMO](http://old.protein.bio.unipd.it/neemo/) | 🟢 up | 100.00% | 100.00% | 99.92% | 99.96% | 99.96% | 100.00% | ≤2000 ms |
| [NTO Registry](https://nto-registry.org/) | 🟢 up | 100.00% | 100.00% | 100.00% | 100.00% | 100.00% | 100.00% | ≤1000 ms |
| [OSAI](https://osai.dome-ml.org/) | 🟢 up | 100.00% | 99.52% | 99.31% | 99.56% | 99.56% | 100.00% | ≤2000 ms |
| [PASTA](https://pasta.biocomputingup.it/) | 🟢 up | 100.00% | 99.52% | 99.23% | 99.49% | 99.49% | 100.00% | ≤2000 ms |
| [PED](https://proteinensemble.org/) | 🟢 up | 100.00% | 98.87% | 99.07% | 99.38% | 99.38% | 100.00% | ≤2000 ms |
| [PED API](https://deposition.proteinensemble.org/api/entries/PED00001) | 🟢 up | 100.00% | 99.19% | 98.75% | 99.07% | 99.07% | 100.00% | ≤5000 ms |
| [PhytotypeDB](http://phytotypedb.bio.unipd.it/) | 🟢 up | 100.00% | 100.00% | 99.48% | 99.71% | 99.71% | 100.00% | ≤2000 ms |
| [RAPHAEL](http://old.protein.bio.unipd.it/raphael/) | 🟢 up | 100.00% | 100.00% | 99.92% | 99.96% | 99.96% | 100.00% | ≤2000 ms |
| [RepeatsDB](https://repeatsdb.org/) | 🟢 up | 100.00% | 99.19% | 99.19% | 98.92% | 98.92% | 100.00% | ≤2000 ms |
| [RepeatsDB API](https://repeatsdb.org/api/production/annotations?skip=0&limit=1) | 🟢 up | 100.00% | 99.35% | 99.23% | 98.94% | 98.94% | 100.00% | ≤5000 ms |
| [RepeatsDB-lite](http://old.protein.bio.unipd.it/repeatsdb-lite/) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.98% | 99.98% | 100.00% | ≤2000 ms |
| [RING](https://ring.biocomputingup.it/) | 🟢 up | 100.00% | 99.35% | 99.23% | 99.47% | 99.47% | 100.00% | ≤2000 ms |
| [RUBI](http://old.protein.bio.unipd.it/rubi/) | 🟢 up | 100.00% | 100.00% | 99.92% | 99.96% | 99.96% | 100.00% | ≤5000 ms |
| [SODA](http://old.protein.bio.unipd.it/soda/) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.98% | 99.98% | 100.00% | ≤2000 ms |
| [VHLdb](https://vhldb.org/) | 🟢 up | 100.00% | 99.03% | 99.11% | 99.40% | 99.40% | 100.00% | ≤2000 ms |

---

## Recent state changes

The newest entries from `events.jsonl`, the full audit trail of every state change.

| When (UTC) | Resource | Change | Detail |
|---|---|---|---|
| 2026-12-25T17:35:44Z | BioComputing UP website | 🔴 down → 🟢 up | `http_403` |
| 2026-12-25T17:15:39Z | BioComputing UP website | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-25T06:15:29Z | BioComputing UP website | 🔴 down → 🟢 up | `ok` |
| 2026-12-25T05:55:37Z | BioComputing UP website | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-25T04:35:28Z | BioComputing UP website | 🔴 down → 🟢 up | `ok` |
| 2026-12-25T04:15:41Z | BioComputing UP website | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-24T18:59:08Z | BioComputing UP website | 🔴 down → 🟢 up | `http_403` |
| 2026-12-24T18:55:38Z | BioComputing UP website | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-24T16:56:11Z | BioComputing UP website | 🔴 down → 🟢 up | `ok` |
| 2026-12-24T16:54:38Z | BioComputing UP website | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-24T16:35:26Z | BioComputing UP website | 🔴 down → 🟢 up | `ok` |
| 2026-12-24T16:24:21Z | BioComputing UP website | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-24T15:35:24Z | BioComputing UP website | 🔴 down → 🟢 up | `ok` |
| 2026-12-24T15:15:42Z | BioComputing UP website | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-24T14:55:21Z | DOME Copilot | 🔴 down → 🟢 up | `ok` |
| 2026-12-24T14:35:26Z | DOME Copilot | reason changed: `read_timeout` → `http_503` | `http_503` |
| 2026-12-24T12:55:20Z | DOME Copilot | 🟢 up → 🔴 down | `read_timeout` |
| 2026-12-24T08:55:27Z | BioComputing UP website | 🔴 down → 🟢 up | `ok` |
| 2026-12-24T08:44:08Z | BioComputing UP website | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-24T04:15:28Z | BioComputing UP website | 🔴 down → 🟢 up | `http_403` |
| 2026-12-24T03:55:39Z | BioComputing UP website | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-23T16:35:23Z | BioComputing UP website | 🔴 down → 🟢 up | `ok` |
| 2026-12-23T16:15:33Z | BioComputing UP website | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-23T12:55:22Z | BioComputing UP website | 🔴 down → 🟢 up | `ok` |
| 2026-12-23T12:35:43Z | BioComputing UP website | 🟢 up → 🔴 down | `connect_timeout` |

---

Generated by [monitor/scripts/summarize.py](https://github.com/BioComputingUP/BioComp_resource_monitor/blob/main/monitor/scripts/summarize.py) at **2026-12-25T23:55:35Z**, and rewritten after every check. Machine-readable: [summary.json](https://github.com/BioComputingUP/BioComp_resource_monitor/blob/monitor-data/summary.json).
