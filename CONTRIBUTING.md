# Contributing to ledgerflow-api

Thank you for your interest in contributing! This project is **open to collaborators and contributors** — whether you want to fix a bug, add a benchmark or algorithm, sharpen documentation, or improve the interactive visualizer.

## How to Join

1. Browse open issues or pick an idea from the list below.
2. Comment on an issue (or open a new one with the **Feature or Research Idea** template) so we can coordinate and avoid duplicate work.
3. Fork the repository, create a focused branch (`feat/short-name` or `fix/short-name`), and open a Pull Request.

## Local Setup

```bash
python3 -m pip install -r requirements.txt
cp .env.example .env
```

## Verify Before Opening a PR

```bash
pytest -v
```

## Open Ideas & Good First Issues

- Build a lightweight web UI (React or static HTML) for posting balanced entries and viewing `/trial-balance`.
- Add CSV/JSON ledger statement export with date-range filtering.
- Add concurrent double-spend integration tests verifying atomic `BEGIN IMMEDIATE` serialization.
- Add pagination (`limit`/`offset`) on ledger listing endpoints and document them in OpenAPI.
- Add optional PostgreSQL support via `DATABASE_URL` while keeping SQLite as the zero-config default.

## PR Guidelines

- Keep changes focused and small; one feature or fix per PR.
- Include deterministic tests and verify CI passes.
- Never fabricate metrics or benchmark results — include the exact command and environment used for any reported numbers.
- Do not commit secrets, API keys, `.env` files, or build artifacts.
- By contributing, you agree that your contributions will be licensed under the repository's MIT License.
