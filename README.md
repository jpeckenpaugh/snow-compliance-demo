<p align="center">
  <a href="https://www.livive.net/">
    <img src="docs/assets/livive-banner.png" alt="Livive — interactive portfolio of games, AI/ML, vision, language, and dev tools" width="100%">
  </a>
</p>

# snow-compliance-demo

A board-review site and working proof of concept for **Snowflake governance in a
law firm**: real public contract data, synthetic matters, matter-level row
access, role-based masking, and provable audit.

[![CI](https://github.com/jpeckenpaugh/snow-compliance-demo/actions/workflows/ci.yml/badge.svg)](https://github.com/jpeckenpaugh/snow-compliance-demo/actions/workflows/ci.yml)

**▶ [Open the live review site](https://compliance.livive.net/)** — architecture,
risk model, audit trail, Snowflake options, and an interactive access-control demo.

<p align="center">
  <a href="https://compliance.livive.net/">
    <img src="docs/assets/demo.png" alt="Snow Compliance Demo review site: overview page with architecture, confidentiality, risk, and audit navigation" width="100%">
  </a>
</p>
<p align="center"><sub>Board-review site · <a href="https://compliance.livive.net/">Open live</a> · <a href="https://www.livive.net/p/snow-compliance-demo/">Livive project page</a></sub></p>

## What it is

- **Real data, fictional firm.** 510 CUAD contracts (CC BY 4.0, 20,910 clause
  annotations) form the factual spine; clients, matters, staff, and approvals are
  deterministic synthetic records with no real personal data.
- **Matter-level confidentiality.** Every table carrying `matter_id` gets a row
  access policy; PII and confidential metadata are masked per role, with tags and
  a `SECURITY` schema owned by compliance.
- **A POC you can poke.** A standard-library Python server plus SQLite enforces
  document access for five demo users, denies cross-matter reads, and writes an
  allow/deny audit log the admin can inspect.
- **Transparent risk scoring.** A rule-based rubric joins clause evidence to risk
  drivers and bands — clearly labeled as simulated, not legal advice.
- **Inspectable plan.** The static site walks the data foundation, target
  Snowflake architecture, identity verification, bounded support agent,
  full-dataset migration, and audit queries.

## Quick start

Install dependencies and run the test suite:

```sh
uv sync
uv run pytest -v
```

Run the local proof of concept at <http://localhost:8000> (users `alice`, `bob`,
`carol`, `admin`, `auditor`; password `demo`):

```sh
uv run python poc/extract_cuad.py --limit 20
uv run python poc/seed.py
uv run python poc/server.py
```

Or with Docker:

```sh
docker compose -f docker/compose.yaml up --build
```

Rebuild the static review site after editing `build_site.py`:

```sh
uv run python build_site.py
```

## Documentation

| Doc | Contents |
| --- | --- |
| [Plan](docs/PLAN.md) | canonical architecture, data model, and compliance plan |
| [Full dataset roadmap](docs/FULL_DATASET_ROADMAP.md) | scaling to all 510 CUAD contracts / 20,910 clauses |
| [Snowflake walkthrough](docs/SNOWFLAKE_WALKTHROUGH.md) | manual Snowsight runbook, no Snowflake API required |
| [Offline SQL](docs/OFFLINE_SQL.md) | SQLite portability harness for the Snowflake DDL |
| [Webcam login & RBAC](docs/WEBCAM_LOGIN_RBAC.md) | face-verification design and audit chain |
| [Support agent](docs/SUPPORT_AGENT_INTEGRATION.md) | bounded support-agent policy and guardrails |

## Project layout

```
build_site.py   generates the static review site (root *.html)
index.html ...  generated review pages: overview, security, risk, audit, demo
demo/           static interactive access-control demo and dataset
poc/            Python POC server, SQLite seed, risk scoring, verification
sql/            Snowflake DDL: roles, model, row access, masks, audit, support
ingest/         CUAD loaders and synthetic law-firm data generator
scripts/        offline SQL runner
config/         runtime configuration (server, database, extract limits)
docker/         POC image and compose file
docs/           design documents and site assets
assets/         shared site stylesheet
```

## License

This repository declares no open-source license. The CUAD sample data it uses
remains **CC BY 4.0** and requires attribution.

## Scope & disclaimers

All clients, matters, staff, and approvals are **synthetic**; the contract-risk
rubric is **simulated** and is not legal advice. The Snowflake layer is simulated
offline for now — no real privilege or client confidentiality is implied.

-----

[![Mapped by AI-Atlas](https://getaiatlas.com/api/badge/jpeckenpaugh/snow-compliance-demo)](https://getaiatlas.com/projects/jpeckenpaugh/snow-compliance-demo)
