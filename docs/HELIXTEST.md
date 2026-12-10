# HelixTest integration (Beacon + optional WES)

This repository runs **[HelixTest](https://github.com/SynapticFour/HelixTest)** in CI as a **technical conformance signal** for **Beacon v2** (Phase 1) and, separately, **WES** against **Sapporo** (Phase 2). It is **not** official GA4GH certification; see HelixTest’s own disclaimer.

For a **full** GA4GH matrix (WES, TES, DRS, Beacon, htsget, auth, Crypt4GH, etc.) against an integrated stack, see **[Ferrum](https://github.com/SynapticFour/Ferrum)** and its conformance docs (e.g. `docs/HELIXTEST-INTEGRATION.md` there).

---

## What runs in GitHub Actions

### Phase 1 — Beacon

Workflow: **[`.github/workflows/helixtest-phase1.yml`](../.github/workflows/helixtest-phase1.yml)**
Job: `beacon-safe-subset` (**workflow_dispatch** only; weekly cron is paused).

Rough sequence:

1. Checkout this repo, install the **`lab-stack`** CLI (`pip install -e "./cli"`).
2. **Generate** Compose into a temp dir (same as CI):
   - `lab-stack generate compose --config config/profiles/beacon-only.env --output /tmp/ga4gh-cs`
3. **Start** only `beacon` and `mongodb`:
   - `docker compose -f …/docker-compose.generated.yml --project-directory /tmp/ga4gh-cs up -d beacon mongodb`
4. **Wait** until Beacon answers:
   - `GET http://localhost:5050/ga4gh/beacon/v2/service-info` → HTTP 200
   - If Beacon never becomes ready, the **job fails** (HelixTest did not run; that is not a pass).
5. **Seed** MongoDB with demo JSON (same collections as `lab-stack demo seed`):
   - `datasets`, `cohorts`, `individuals`, `genomicVariations` from `/demo/*.json` inside the Mongo container.
6. Checkout **HelixTest** (`SynapticFour/HelixTest`). The workflow does not set a tag or a commit, so the job follows the default branch. Then run:
   - `cargo run --bin helixtest -- --all --mode ferrum --only beacon --verbose --report json --fail-level 0`
7. **Grade** the JSON with **`lab-stack grade-helixtest`**, then upload **`helix-report-phase1`** (`/tmp/helix-report-phase1.json`).
8. **Tear down** Compose (`down -v`).

The HelixTest step captures the child exit with **`ec=0; wait "$pid" || ec=$?`** (required because GHA’s default shell is **`bash -e`**: a plain **`wait`** on a failing process would **terminate the script** before any **`ec=$?`** line runs). **Cargo** build failures (typically exit **101**) fail the step. A missing JSON report also fails the step.

The report is then graded with **`lab-stack grade-helixtest`**. HelixTest exits **`1`** when any case fails (**`--fail-level 0`** only relaxes the *overall level* gate). A real **Fail** in the JSON fails the GitHub job (exit **1**). **Skip is not a pass:** skip-only or empty JSON is **`verdict=not_evaluated`** with **`all_passed=false`** (job exit **0**). **`all_passed=true`** only when at least one non-skipped test ran and none failed. Green CI is a technical signal, not GA4GH certification. The YAML does **not** use **`continue-on-error`**.

### Phase 2 — WES (Sapporo)

Workflow: **[`.github/workflows/helixtest-phase2-wes.yml`](../.github/workflows/helixtest-phase2-wes.yml)**
Job: `sapporo-wes-subset` (same triggers as Phase 1).

Rough sequence:

1. Checkout, install **`lab-stack`**, **generate** Compose with **`config/profiles/beacon-wes.env`** → `/tmp/ga4gh-cs-wes` (merged **base + beacon + WES** fragments).
2. **`docker compose … config`** to validate the generated file.
3. Start only **`sapporo`** (HelixTest talks to WES on the published host port; Beacon/Caddy are not required for this job).
4. Wait until **`GET http://localhost:1122/service-info`** returns HTTP 200 (Sapporo default; see [Sapporo docs](https://sapporo-wes.github.io/sapporo/GettingStarted.html)). If Sapporo never becomes ready, the **job fails**.
5. Checkout **HelixTest**. Same as Phase 1: no tag and no commit, so the job follows the default branch. Then run:
   - `cargo run --bin helixtest -- --all --mode generic --only wes --verbose --report json --fail-level 0`
6. **Grade** with **`lab-stack grade-helixtest`**, then upload artifact **`helix-report-phase2-wes`** (`/tmp/helix-report-phase2-wes.json`).
7. Tear down (`down -v`).

**`WES_URL`** for this stack is **`http://localhost:1122`** (no `/ga4gh/wes/v1` prefix): HelixTest calls `{WES_URL}/service-info`, `{WES_URL}/runs`, etc.

**Expectations:** HelixTest’s WES suite submits **`trs://…`** workflow references and assumes a **TRS-aligned** tool registry. **Vanilla Sapporo** will often **fail** lifecycle / error-state cases even when **`service-info`** is healthy. Those **Fails** fail the GitHub job (same grader as Phase 1). Skip-only remains **`not_evaluated`**, not **`all_passed`**. The JSON artifact is the inspectable record; a red job is not GA4GH certification.

**Why `--mode generic`:** With **`WES_URL`** set, generic mode’s initial **`/service-info`** probe hits Sapporo quickly. If the response does not identify itself as Ferrum, checks stay on the **generic** path (appropriate for Sapporo).

---

## Beacon URL schema (Community Stack)

Generated **`config/beacon/conf.py`** sets **`uri_subpath = "/ga4gh/beacon/v2"`** so [beacon2-pi-api](https://github.com/EGA-archive/beacon2-pi-api) exposes routes under the GA4GH v2 prefix (not only under `/api/...`).

| Concept | Value |
|--------|--------|
| **Host (Compose default)** | `localhost` |
| **Beacon container port** | `5050` → mapped to host `5050` |
| **Base URL for HelixTest** | `http://localhost:5050/ga4gh/beacon/v2` |
| **Service info** | `GET http://localhost:5050/ga4gh/beacon/v2/service-info` |
| **Example query** | `POST http://localhost:5050/ga4gh/beacon/v2/query` (Beacon v2 JSON body) |

Behind **Caddy** (full `beacon-only` profile with base), the same paths are usually reached via the site host, e.g. `http://<HOST>/ga4gh/beacon/v2/...` — see [`config/caddy/Caddyfile.template`](../config/caddy/Caddyfile.template).

---

## Environment variables (HelixTest)

HelixTest reads service bases from **[`TestConfig`](https://github.com/SynapticFour/HelixTest)** (`helixtest/crates/common/src/config.rs`):

| Variable | Used in Phase 1 workflow | Used in Phase 2 (WES) workflow |
|----------|---------------------------|--------------------------------|
| **`BEACON_URL`** | `http://localhost:5050/ga4gh/beacon/v2` | *(unset; not needed for `--only wes`)* |
| **`WES_URL`** | *(unset)* | `http://localhost:1122` |

Other URLs (`TES_URL`, `DRS_URL`, …) are **not** set in these workflows.

---

## Why `--mode ferrum` (not `generic`)

In **`generic`** mode, HelixTest’s runner first probes **WES** at `{wes_url}/service-info` to auto-detect a Ferrum-style deployment. The default `wes_url` is `http://localhost:8080`, which **nothing listens on** in the Beacon-only Compose profile — so the run appears to “hang” on retries.

**`--mode ferrum`** skips that probe and goes straight to the Beacon checks, which matches the CI stack.

Naming is historical (“Ferrum mode” in HelixTest); here it only means **skip WES auto-detect**, not “this IS Ferrum”.

---

## Reproduce locally (minimal)

Prerequisites: **Docker**, **Rust** (stable), **Python 3.11+**, repo clone.

```bash
# 1) CLI
pip install -e "./cli"

# 2) Generate (pick a project dir; CI uses /tmp/ga4gh-cs)
OUT="$PWD/_helixtest-repro"
lab-stack generate compose --config config/profiles/beacon-only.env --output "$OUT"

# 3) Start Beacon + Mongo
docker compose -f "$OUT/docker-compose.generated.yml" --project-directory "$OUT" up -d beacon mongodb

# 4) Wait for service-info
until curl -fsS http://localhost:5050/ga4gh/beacon/v2/service-info >/dev/null; do sleep 2; done

# 5) Seed Mongo (same as lab-stack demo seed)
lab-stack demo seed   # finds compose under cwd or uses bundled assets; or run mongoimport like CI

# 6) HelixTest
git clone --depth 1 https://github.com/SynapticFour/HelixTest.git /tmp/HelixTest
cd /tmp/HelixTest/helixtest
export BEACON_URL=http://localhost:5050/ga4gh/beacon/v2
cargo run --bin helixtest -- --all --mode ferrum --only beacon --verbose --report json --fail-level 0

# 7) Cleanup
cd -
docker compose -f "$OUT/docker-compose.generated.yml" --project-directory "$OUT" down -v
```

If `lab-stack demo seed` does not find your generated project, run **`mongoimport`** from the workflow (step “Seed Beacon demo data”) with `--project-directory "$OUT"` and password from `"$OUT/.env"` (`MONGO_PASSWORD=`).

### Phase 2 (WES / Sapporo)

```bash
pip install -e "./cli"
OUT="$PWD/_helixtest-repro-wes"
lab-stack generate compose --config config/profiles/beacon-wes.env --output "$OUT"

docker compose -f "$OUT/docker-compose.generated.yml" --project-directory "$OUT" up -d sapporo
until curl -fsS http://localhost:1122/service-info >/dev/null; do sleep 2; done

git clone --depth 1 https://github.com/SynapticFour/HelixTest.git /tmp/HelixTest
cd /tmp/HelixTest/helixtest
export WES_URL=http://localhost:1122
cargo run --bin helixtest -- --all --mode generic --only wes --verbose --report json --fail-level 0

cd -
docker compose -f "$OUT/docker-compose.generated.yml" --project-directory "$OUT" down -v
```

---

## Related workflows

| Workflow | Role |
|----------|------|
| [`compose-smoke.yml`](../.github/workflows/compose-smoke.yml) | Validates generated Compose and waits for Beacon `service-info` (no HelixTest). |
| [`helixtest-phase1.yml`](../.github/workflows/helixtest-phase1.yml) | Beacon + seed + HelixTest + artifact. |
| [`helixtest-phase2-wes.yml`](../.github/workflows/helixtest-phase2-wes.yml) | Beacon+WES profile generate + Sapporo + HelixTest WES-only + grade + artifact. |

---

## Future extensions (not implemented here)

- HelixTest against **TES / DRS** (and deeper **WES** alignment, e.g. TRS or workflow fixtures) when profiles and seed data exist.
- Optional **`HELIXTEST_PROFILE`** / **`HELIXTEST_CONFIG`** for HelixTest (see upstream) if checked-in TOML profiles are added for this stack.
