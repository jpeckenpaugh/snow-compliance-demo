[![Livive](docs/assets/livive-banner.png)](https://www.livive.net/)

# snow-compliance-demo

Board-review staging for a **Snowflake legal-compliance demonstration** built on the public [CUAD](https://github.com/The-Atticus-Project/cuad) dataset plus synthetic law-firm records.

**Live site:** https://jpeckenpaugh.github.io/snow-compliance-demo/

## Quickstart

```bash
uv sync
uv run pytest -v
```

Run the local proof of concept (`http://localhost:8000`, demo users `alice`, `bob`, `carol`, `admin`, `auditor` / password `demo`):

```bash
uv run python poc/extract_cuad.py --limit 20
uv run python poc/seed.py
uv run python poc/server.py
```

Or with Docker:

```bash
docker compose -f docker/compose.yaml up --build
```

## Documentation

- [Plan](docs/PLAN.md) — canonical architecture & compliance plan
- [Full Dataset Roadmap](docs/FULL_DATASET_ROADMAP.md) — scaling to all 510 CUAD contracts / 20,910 clauses
- [Snowflake Walkthrough](docs/SNOWFLAKE_WALKTHROUGH.md) — manual Snowsight runbook
- [Offline SQL](docs/OFFLINE_SQL.md) — local SQLite simulation notes
- [Webcam Login & RBAC](docs/WEBCAM_LOGIN_RBAC.md) — proposed face-verification design & audit chain
- [Support Agent Integration](docs/SUPPORT_AGENT_INTEGRATION.md) — bounded support-agent policy & guardrails

## Disclaimers

- CUAD is released under **CC BY 4.0**.
- All clients, matters, staff, and approvals are **synthetic**; the contract-risk rubric is **simulated** and is not legal advice.

-----

[![Mapped by AI-Atlas](https://getaiatlas.com/api/badge/jpeckenpaugh/snow-compliance-demo)](https://getaiatlas.com/projects/jpeckenpaugh/snow-compliance-demo)
