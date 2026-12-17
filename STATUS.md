# BioComp resource monitor status

[![monitoring](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/monitoring.json)](https://github.com/BioComputingUP/BioComp_resource_monitor/actions/workflows/monitor-check.yml) [![up](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/up.json)](#all-resources) [![api](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/api.json)](#all-resources) [![down](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/down.json)](#needs-attention) [![runs 24h](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/runs-24h.json)](https://github.com/BioComputingUP/BioComp_resource_monitor/actions/workflows/monitor-check.yml) [![activity](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/BioComputingUP/BioComp_resource_monitor/monitor-data/badges/activity.json)](#repository-activity)

## 🟢 Monitoring is ACTIVE

| | |
|---|---|
| **Monitored** | 32 websites and 9 APIs — every one, every 20 minutes, continuously |
| **Last check** | 2026-12-17T23:59:03Z (0 min ago) |
| **Runs in the last 24 h** | 91 of a target 72 |
| **Checks recorded** | 3825 runs since monitoring began |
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
| PED | [BioComputingUP/ped5-ui](https://github.com/BioComputingUP/ped5-ui) `main` | 2026-09-07T12:26:09Z (101 days ago) | 🔴 quiet (≥30 d) | [`40b2996`](https://github.com/BioComputingUP/ped5-ui/commit/40b2996038ee81412725d4737d6e4d3f67f287a3) Test local configuration — Ivan Mičetić, 2026-09-07 |
| APICURON | [BioComputingUP/apicuron](https://github.com/BioComputingUP/apicuron) `master` | 2026-12-14T13:30:40Z (3 days ago) | 🟢 active (<7 d) | [`23cf10b`](https://github.com/BioComputingUP/apicuron/commit/23cf10bdd84b42b70a1aacf745ed76ec29ea660e) Merge pull request #39 from BioComputingUP/feat/credit-policy-as-data — Mehdi Zoubiri, 2026-12-14 |
| RING | [BioComputingUP/ring-ui](https://github.com/BioComputingUP/ring-ui) | — (never) | ⚪ unknown ⚠️ 404: repository not found or private; the token cannot read it (set the ACTIVITY_TOKEN secret) | — |
| BioComputing UP website | [BioComputingUP/bup-ui](https://github.com/BioComputingUP/bup-ui) | — (never) | ⚪ unknown ⚠️ 404: repository not found or private; the token cannot read it (set the ACTIVITY_TOKEN secret) | — |
| NTO Registry | [BioComputingUP/nto-registry](https://github.com/BioComputingUP/nto-registry) `main` | 2026-10-22T15:37:29Z (56 days ago) | 🔴 quiet (≥30 d) | [`9057881`](https://github.com/BioComputingUP/nto-registry/commit/90578813a42b509c956b8ddfe0a72f05351166fd) Security: update site dependencies to clear npm audit advisories — Gavin Farrell, 2026-10-22 |
| DOME-ML website | [BioComputingUP/dome-ml-ui](https://github.com/BioComputingUP/dome-ml-ui) | — (never) | ⚪ unknown ⚠️ 404: repository not found or private; the token cannot read it (set the ACTIVITY_TOKEN secret) | — |
| DOME Registry | [BioComputingUP/dome-registry](https://github.com/BioComputingUP/dome-registry) `main` | 2026-12-14T17:06:58Z (3 days ago) | 🟢 active (<7 d) | [`69c8bdc`](https://github.com/BioComputingUP/dome-registry/commit/69c8bdc172043fb67631858522f75e6bccebf960) AI disclaimer update — abdelghaniomar, 2026-12-14 |
| DOME Copilot | [IFCA-Advanced-Computing/dome-copilot](https://github.com/IFCA-Advanced-Computing/dome-copilot) `master` | 2026-03-30T11:32:42Z (262 days ago) | 🔴 quiet (≥30 d) ⚠️ API error, showing last known | [`e157c7b`](https://github.com/IFCA-Advanced-Computing/dome-copilot/commit/e157c7b56b2ef326dd9b3523b270591ba65a3542) feat: make the model names configurable — Ignacio Heredia, 2026-03-30 |
| OSAI | [BioComputingUP/dome-ml-osai-ui](https://github.com/BioComputingUP/dome-ml-osai-ui) | — (never) | ⚪ unknown ⚠️ 404: repository not found or private; the token cannot read it (set the ACTIVITY_TOKEN secret) | — |
| DOME Observatory | [BioComputingUP/dome-ml-observatory](https://github.com/BioComputingUP/dome-ml-observatory) `main` | 2026-12-17T22:22:31Z (1 h ago) | 🟢 active (<7 d) | [`8a20dbb`](https://github.com/BioComputingUP/dome-ml-observatory/commit/8a20dbbe76850f537baa9346371dfe73a0a1490d) UI: give icons their own colour where it is part of what they show — gavinfarrell, 2026-12-17 |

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
| [PED API](https://deposition.proteinensemble.org/api/entries/PED00001) | 98.69% | 100.00% | 32 |
| [BLUUES](http://old.protein.bio.unipd.it/bluues/) | 98.90% | 100.00% | 27 |
| [PASTA 2.0](http://old.protein.bio.unipd.it/pasta2/) | 98.94% | 100.00% | 26 |
| [BioComputing UP website](https://biocomputingup.it/) | 98.98% | 100.00% | 25 |

---

## All resources

All 32 websites and 9 APIs, sorted by name. Sortable and searchable on the [dashboard](https://biocomputingup.github.io/BioComp_resource_monitor/).

| Resource | State | Today | 7d | 30d | 90d | 365d | Coverage 30d | p95 30d |
|---|---|---|---|---|---|---|---|---|
| [Align2](http://old.protein.bio.unipd.it/align2/) | 🟢 up | 100.00% | 100.00% | 99.92% | 99.95% | 99.95% | 100.00% | ≤5000 ms |
| [APICURON](https://apicuron.org/) | 🟢 up | 100.00% | 99.47% | 99.18% | 99.42% | 99.42% | 100.00% | ≤2000 ms |
| [APICURON API](https://apicuron.org/api/home) | 🟢 up | 100.00% | 100.00% | 99.26% | 99.48% | 99.48% | 100.00% | ≤2000 ms |
| [BioComputing UP website](https://biocomputingup.it/) | 🟢 up | 93.41% | 96.26% | 98.98% | 99.01% | 99.01% | 100.00% | ≤5000 ms |
| [BLUUES](https://bluues.biocomputingup.it/) | 🟢 up | 100.00% | 99.64% | 99.26% | 99.48% | 99.48% | 100.00% | ≤2000 ms |
| [BLUUES](http://old.protein.bio.unipd.it/bluues/) | 🟢 up | 93.41% | 96.26% | 98.90% | 99.29% | 99.29% | 100.00% | ≤10000 ms |
| [CAID](https://caid.idpcentral.org/) | 🟢 up | 100.00% | 99.47% | 99.26% | 99.48% | 99.48% | 100.00% | ≤2000 ms |
| [CAID API](https://caid.idpcentral.org/dataset-repository/api/dataset/) | 🟢 up | 100.00% | 99.64% | 99.22% | 99.45% | 99.45% | 100.00% | ≤2000 ms |
| [DisProt](https://disprot.org/) | 🟢 up | 100.00% | 99.82% | 99.26% | 99.48% | 99.48% | 100.00% | ≤2000 ms |
| [DisProt API](https://disprot.org/api/DP00003) | 🟢 up | 100.00% | 99.82% | 99.14% | 99.40% | 99.40% | 100.00% | ≤2000 ms |
| [DOME Copilot](https://copilot.dome-ml.org/) | 🟢 up | 100.00% | 99.64% | 99.26% | 96.76% | 96.76% | 100.00% | ≤2000 ms |
| [DOME Observatory](https://observatory.dome-ml.org/) | 🟢 up | 100.00% | 99.82% | 99.30% | 99.53% | 99.53% | 100.00% | ≤2000 ms |
| [DOME Registry](https://registry.dome-ml.org/) | 🟢 up | 100.00% | 99.82% | 99.18% | 99.45% | 99.45% | 100.00% | ≤2000 ms |
| [DOME Registry API](https://registry.dome-ml.org/api/review?skip=0&limit=1) | 🟢 up | 100.00% | 99.82% | 99.14% | 99.42% | 99.42% | 100.00% | ≤2000 ms |
| [DOME-ML website](https://dome-ml.org/) | 🟢 up | 100.00% | 99.64% | 99.22% | 99.45% | 99.45% | 100.00% | ≤2000 ms |
| [FELLS](http://old.protein.bio.unipd.it/fells/) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.97% | 99.97% | 100.00% | ≤5000 ms |
| [FELLS API](http://old.protein.bio.unipd.it/fellsws/status/123456789012345678901234) | 🟢 up | 100.00% | 100.00% | 99.95% | 99.95% | 99.95% | 100.00% | ≤2000 ms |
| [FuzDB](https://fuzdb.org/) | 🟢 up | 100.00% | 99.82% | 99.35% | 99.53% | 99.53% | 100.00% | ≤2000 ms |
| [FuzDB API](https://fuzdb.org/api/entries?entry_id=FC00001) | 🟢 up | 100.00% | 99.82% | 99.35% | 99.53% | 99.53% | 100.00% | ≤2000 ms |
| [FuzDrop](https://fuzdrop.bio.unipd.it/) | 🟢 up | 100.00% | 99.82% | 99.26% | 99.48% | 99.48% | 100.00% | ≤2000 ms |
| [FuzPred](https://fuzpred.bio.unipd.it/predictor) | 🟢 up | 100.00% | 100.00% | 99.30% | 99.50% | 99.50% | 100.00% | ≤2000 ms |
| [IDPcentral](https://idpcentral.org/) | 🟢 up | 100.00% | 99.82% | 99.26% | 99.42% | 99.42% | 100.00% | ≤5000 ms |
| [INGA](https://inga.bio.unipd.it/) | 🟢 up | 100.00% | 99.82% | 99.22% | 99.45% | 99.45% | 100.00% | ≤2000 ms |
| [MobiDB](https://mobidb.org/) | 🟢 up | 100.00% | 100.00% | 99.35% | 99.53% | 99.53% | 100.00% | ≤2000 ms |
| [MobiDB API](https://mobidb.org/api/download?acc=P04637&format=json) | 🟢 up | 100.00% | 99.82% | 99.30% | 99.50% | 99.50% | 100.00% | ≤2000 ms |
| [NEEMO](http://old.protein.bio.unipd.it/neemo/) | 🟢 up | 100.00% | 100.00% | 99.92% | 99.95% | 99.95% | 100.00% | ≤2000 ms |
| [NTO Registry](https://nto-registry.org/) | 🟢 up | 100.00% | 100.00% | 100.00% | 100.00% | 100.00% | 100.00% | ≤1000 ms |
| [OSAI](https://osai.dome-ml.org/) | 🟢 up | 100.00% | 100.00% | 99.35% | 99.56% | 99.56% | 100.00% | ≤2000 ms |
| [PASTA](https://pasta.biocomputingup.it/) | 🟢 up | 100.00% | 99.64% | 99.26% | 99.48% | 99.48% | 100.00% | ≤2000 ms |
| [PASTA 2.0](http://old.protein.bio.unipd.it/pasta2/) | 🟢 up | 93.41% | 96.26% | 98.94% | 99.32% | 99.32% | 100.00% | ≤10000 ms |
| [PED](https://proteinensemble.org/) | 🟢 up | 100.00% | 99.82% | 99.22% | 99.45% | 99.45% | 100.00% | ≤2000 ms |
| [PED API](https://deposition.proteinensemble.org/api/entries/PED00001) | 🟢 up | 100.00% | 99.64% | 98.69% | 99.03% | 99.03% | 100.00% | ≤5000 ms |
| [PhytotypeDB](http://phytotypedb.bio.unipd.it/) | 🟢 up | 100.00% | 100.00% | 99.47% | 99.66% | 99.66% | 100.00% | ≤2000 ms |
| [RAPHAEL](http://old.protein.bio.unipd.it/raphael/) | 🟢 up | 100.00% | 100.00% | 99.92% | 99.95% | 99.95% | 100.00% | ≤2000 ms |
| [RepeatsDB](https://repeatsdb.org/) | 🟢 up | 100.00% | 99.82% | 99.26% | 98.85% | 98.85% | 100.00% | ≤2000 ms |
| [RepeatsDB API](https://repeatsdb.org/api/production/annotations?skip=0&limit=1) | 🟢 up | 100.00% | 99.82% | 99.26% | 98.85% | 98.85% | 100.00% | ≤5000 ms |
| [RepeatsDB-lite](http://old.protein.bio.unipd.it/repeatsdb-lite/) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.97% | 99.97% | 100.00% | ≤2000 ms |
| [RING](https://ring.biocomputingup.it/) | 🟢 up | 100.00% | 99.82% | 99.26% | 99.48% | 99.48% | 100.00% | ≤2000 ms |
| [RUBI](http://old.protein.bio.unipd.it/rubi/) | 🟢 up | 100.00% | 100.00% | 99.92% | 99.95% | 99.95% | 100.00% | ≤5000 ms |
| [SODA](http://old.protein.bio.unipd.it/soda/) | 🟢 up | 100.00% | 100.00% | 99.96% | 99.97% | 99.97% | 100.00% | ≤2000 ms |
| [VHLdb](https://vhldb.org/) | 🟢 up | 100.00% | 99.47% | 99.22% | 99.45% | 99.45% | 100.00% | ≤2000 ms |

---

## Recent state changes

The newest entries from `events.jsonl`, the full audit trail of every state change.

| When (UTC) | Resource | Change | Detail |
|---|---|---|---|
| 2026-12-17T23:15:24Z | PASTA 2.0 | 🔴 down → 🟢 up | `ok` |
| 2026-12-17T23:15:24Z | BLUUES | 🔴 down → 🟢 up | `ok` |
| 2026-12-17T23:15:24Z | BioComputing UP website | 🔴 down → 🟢 up | `ok` |
| 2026-12-17T22:55:55Z | PASTA 2.0 | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-17T22:55:55Z | BLUUES | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-17T22:55:55Z | BioComputing UP website | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-17T20:35:20Z | PASTA 2.0 | 🔴 down → 🟢 up | `ok` |
| 2026-12-17T20:35:20Z | BLUUES | 🔴 down → 🟢 up | `ok` |
| 2026-12-17T20:35:20Z | BioComputing UP website | 🔴 down → 🟢 up | `ok` |
| 2026-12-17T20:15:46Z | PASTA 2.0 | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-17T20:15:46Z | BLUUES | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-17T20:15:46Z | BioComputing UP website | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-17T13:15:31Z | PASTA 2.0 | 🔴 down → 🟢 up | `ok` |
| 2026-12-17T13:15:31Z | BLUUES | 🔴 down → 🟢 up | `ok` |
| 2026-12-17T13:15:31Z | BioComputing UP website | 🔴 down → 🟢 up | `ok` |
| 2026-12-17T12:55:30Z | PASTA 2.0 | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-17T12:55:30Z | BLUUES | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-17T12:55:30Z | BioComputing UP website | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-17T07:15:23Z | PASTA 2.0 | 🔴 down → 🟢 up | `ok` |
| 2026-12-17T07:15:23Z | BLUUES | 🔴 down → 🟢 up | `ok` |
| 2026-12-17T07:15:23Z | BioComputing UP website | 🔴 down → 🟢 up | `ok` |
| 2026-12-17T06:55:29Z | PASTA 2.0 | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-17T06:55:29Z | BLUUES | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-17T06:55:29Z | BioComputing UP website | 🟢 up → 🔴 down | `connect_timeout` |
| 2026-12-17T05:55:20Z | PASTA 2.0 | 🔴 down → 🟢 up | `ok` |

---

Generated by [monitor/scripts/summarize.py](https://github.com/BioComputingUP/BioComp_resource_monitor/blob/main/monitor/scripts/summarize.py) at **2026-12-17T23:59:13Z**, and rewritten after every check. Machine-readable: [summary.json](https://github.com/BioComputingUP/BioComp_resource_monitor/blob/monitor-data/summary.json).
