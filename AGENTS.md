# AGENTS.md

Downstream fork of [saleor/saleor-platform](https://github.com/saleor/saleor-platform).

Stack-wide rules and the Git workflow live in [../AGENTS.md](../AGENTS.md); read it first.

- Leave upstream files untouched; changes go in fork-owned files.
- Fork-owned files: `docker-compose.override.yml`, `docker-compose.prod.yml`, `saleor-settings/`, `dummy-payment-app/`,
  `graphql/`, `docs/`, `.agents/`, `.claude/`.
- Upstream files the fork has to change: `docker-compose.yml` and `backend.env`, to run on the shared services; keep those
  edits small.
- Before writing docs, read [how they are written](docs/conventions.md).
