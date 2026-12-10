# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- GitHub Actions use `actions/checkout@v7` and `actions/setup-python@v7`. The Python CI job runs for Dependabot pull requests. Compose, Helm, and HelixTest jobs still skip that actor.
- CLI floors are `jinja2>=3.1.6` and `pydantic>=2.4`. A fresh install already resolved above the vulnerable ranges. The old floors still allowed them.
- Caddy is `caddy:2.11.9-alpine`. oauth2-proxy is `v7.15.6`.
- HelixTest workflows check out tag `v0.1.7` and Rust `1.91.1`. The weekly schedule stays paused.
- Beacon stays `v2.1.2` and Sapporo stays `2.2.6`. The compose comments and limitation 6 say why.
- Dependabot version updates are on again. The schedule is monthly and grouped: GitHub Actions, and the version bounds in `cli/pyproject.toml`. The 15 July 2026 change ignored every update type and then deleted `.github/dependabot.yml`.
- HELIOS references now name git tag `v0.1.3` and PyPI `helios-audit` 0.1.3, checked 2026-12-10.
- Compose/Helm WES, TES, and oauth2-proxy images are version-pinned (Sapporo 2.2.6, Funnel 0.10.1). `:latest` is not a pin. oauth2-proxy moved to v7.15.6 in the entry above.

### Added

- `lab-stack grade-helixtest`: grade a HelixTest OverallReport JSON. Skip is not a pass; `all_passed` is true only when at least one non-skipped test ran and none failed.

### Changed

- Weekly HelixTest Phase 1 / Phase 2 (WES) schedules paused. `workflow_dispatch` remains.

### Fixed

- HelixTest Phase 1/2 no longer `exit 0` after a real Fail. The job now uses `lab-stack grade-helixtest`. Skip-only JSON is `verdict=not_evaluated` / `all_passed=false`.
- HelixTest wait steps fail the job if Beacon or Sapporo never become ready, instead of skipping HelixTest and staying green.

### Security
