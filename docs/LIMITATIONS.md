# Limitations (honest view)

This file is intentionally **not** marketing. It describes where the GA4GH Community Stack **stops** so labs can compare it fairly to integrated kits (e.g. Ferrum Lab Kit).

## Limitation 1: No GA4GH Passport / Visa evaluation at the edge

**oauth2-proxy** authenticates users via **OIDC** (e.g. ELIXIR LS Login) and issues session cookies. It does **not** parse or evaluate **GA4GH Passports** or **Visas** (e.g. `ControlledAccessGrant`, `ResearcherStatus`, `AffiliationAndRole`, etc.).

Implications:

- You can enforce “**someone is logged in**”, not “**this identity holds a Visa for dataset X**”.
- **Beacon v2** `controlled` access models that depend on **dataset-scoped authorisation** require **additional custom development** (e.g. a Passport-aware policy service in front of Beacon or native support inside the Beacon deployment), which this kit does **not** ship.

**Ferrum Lab Kit (positioning):** built-in evaluation of Passport Visas for controlled-access flows.

---

## Limitation 2: No single configuration schema across services

Each upstream chose its own configuration surface:

| Service | Format | Notes |
|---------|--------|--------|
| Beacon (beacon2-pi-api) | Python `conf.py` | Full language, not declarative YAML |
| Funnel (TES) | `funnel.conf` YAML | Distinct schema from other YAML |
| Sapporo (WES) | JSON + runtime flags | `executable_workflows.json` + env |
| Starter Kit DRS | `drs.config.yml` | Java/Spring Boot configuration tree |
| oauth2-proxy | INI / alpha config | Another dialect entirely |

**lab-stack** renders **templates** from one `stack.yml`, but anyone hand-editing configs still navigates **five conceptual formats**.

**Ferrum Lab Kit (positioning):** unified lab configuration (e.g. single TOML-style entry point).

---

## Limitation 3: DRS specification frozen on 1.3.0-experimental

The pinned image `ga4gh/ga4gh-starter-kit-drs:0.2.0` implements **DRS 1.3.0-experimental**. The broader GA4GH community is moving toward **DRS 1.4+**; interoperability guarantees with **DRS 1.4-first clients** are **not assured** from this stack alone.

**Ferrum Lab Kit (positioning):** tracks newer DRS in product releases.

---

## Limitation 4: Heterogeneous runtime and operations

Operational reality includes:

- **Languages:** Python services (Beacon, Sapporo), **Go** (Funnel), **Java** (DRS Starter Kit).
- **Datastores:** MongoDB for Beacon; SQLite or JDBC-backed stores for DRS; SQLite default for Sapporo/Funnel depending on deployment.
- **Health checks:** Different `/service-info` locations and semantics; **TES** may not mirror Beacon-style JSON for all endpoints.

On **HPC login nodes**, operating multiple runtimes and log formats is **more demanding** than a single stack with one primary observability story.

**Ferrum Lab Kit (positioning):** homogeneous Rust + Postgres operations story.

---

## Limitation 5: No cross-service provenance / RO-Crate story

Nothing in this kit automatically records a **DAG** of “**which WES run read which DRS objects**” suitable for publication compliance out of the box. Labs must bolt on workflow metadata, passports, and archival tooling themselves.

**Ferrum Lab Kit:** a deploy generator around a pinned Ferrum image. It does **not** implement GA4GH protocol logic and does **not** ship RO-Crate or signed provenance. Cross-service evidence (JSON / PDF / RO-Crate) is **[HELIOS](https://github.com/SynapticFour/HELIOS)** (`helios-audit` 0.1.3 on PyPI, checked 2026-12-10; git tag `v0.1.3`; `main` may be a documentation commit ahead of that tag).

---

## Limitation 6: Tag pins, and two images held back on purpose

Docker Compose and Helm values pin these images to **release tags**:

- WES: `ghcr.io/sapporo-wes/sapporo-service:2.2.6`. sapporo **2.4.2** exists. 2.4.0 mounts only `exe/`, `outputs/`, and a per-run `tmp/` into the engine, and `POST /runs` rejects `workflow_engine_parameters` while `executable_workflows.json` lists workflows. That path was not re-tested, so the pin stays 2.2.6.
- TES: `ohsucompbio/funnel:0.10.1` (this one also carries a digest)
- OIDC gate: `quay.io/oauth2-proxy/oauth2-proxy:v7.15.6`
- Reverse proxy: `caddy:2.11.9-alpine`
- Beacon: `ghcr.io/ega-archive/beacon2-pi-api:v2.1.2`. **v2.3.5** exists. v2.2.0 and later, including v2.3.5 checked on 2026-12-10, call `check_database_connections` before the server listens, and a failed ping exits the process with status 0. v2.1.2 does not run that gate.
- MongoDB: `mongo:5.0.32`. MongoDB 5.0 reached end of life in October 2024. The pin stays with the Beacon image above. A newer Mongo line is a separate test, not a tag edit.

Tag pins are still **not** digest pins: upstream can retag. Prefer digests before any shared or long-lived deployment.

**Ferrum Lab Kit (positioning):** version-pinned images in release artifacts.

---

## What the Community Stack is genuinely good at

- **Beacon v2:** `beacon2-pi-api` is widely exercised, plugin-capable (incl. EUCAIM / GA4GH models per upstream docs), and actively maintained by EGA.
- **WES:** **Sapporo** is one of the most **engine-complete** OSS WES implementations (Nextflow, Snakemake, CWL, WDL, Toil).
- **TES / SLURM:** **Funnel** is a widely used OSS TES for submitting work to **SLURM**, AWS Batch, Google Batch, HTCondor, and local Docker. That is not a Synaptic Four production claim.
- **Licensing:** this repository's integration layer is MIT. Upstreams are not all MIT or Apache-2.0. MongoDB is SSPL. Caddy is the tag `caddy:2.11.9-alpine`. DRS is 1.3.0-experimental on `ga4gh/ga4gh-starter-kit-drs:0.2.0`. The README component table is the list.
- **Credibility:** Components from recognised organisations (EGA, OHSU CompBio, GA4GH Starter Kit team, Sapporo maintainers).

---

## How to use this document

If a limitation here is a **hard requirement** for a pilot (Passport visas, DRS 1.4-only clients, single-schema ops), factor that into **kit selection** early. If the limitation is acceptable, the lab gains **upstream flexibility** at the cost of **integration labour** — a trade this repo documents rather than hiding.
