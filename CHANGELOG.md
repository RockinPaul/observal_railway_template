# Changelog

## 2026-12-02 — Observal 1.17.1

- `web`, `api` and `worker` run Observal 1.17.1 (were 1.15.1). **The images moved registry namespace:** upstream moved its repository to `AgenticResourceRegistry/AgenticResourceRegistry` and since 1.16.0 publishes `ghcr.io/agenticresourceregistry/observal-api` and `observal-web`. The old `ghcr.io/observal/*` names stop at 1.15.1, which is why 1.16.0 looked like a release without images. Links to upstream's docs and installer now use the new repository; the old URLs redirect.
- Ten Alembic migrations, `046_insight_llm_model_used_text` to `055_discovery_optimization`, run on the `api`'s first start, through upstream's reworked init script (`services.schema_bootstrap`). The template's own start-up steps (privilege drop, usage-reporting default, worker schema wait) work unchanged against it. `049_component_privacy` deletes older component insight analysis, because it could quote other users' prompts; new reports are generated as before.
- Usage reporting stays off: the template keeps storing "off" when no choice is stored, as since 1.15.1.
- `GIT_CLONE_TOKEN` is now sent only to hosts listed in the new `GIT_CLONE_TOKEN_HOSTS` (comma-separated HTTPS host names). The template sets neither.
- Upstream's own nginx config gained a 6 GiB upload route for the Admin Data Migration import. This template still does not support that screen (it needs a volume shared by `api` and `worker`), so `web` keeps its 10 MB body limit.
- Unchanged: the `api` image now sets `MIGRATION_ARTIFACT_ROOT=/data/migration_artifacts`, which lands on the `api` volume here. Anonymous registry browsing and the Leaderboard remain off by default.

### Upgrading an existing deployment

1. Back up Postgres, ClickHouse and the `api` volume.
2. Redeploy `web`, `api` and `worker` from this repository's `main`. `api` applies migrations 046 to 055 on its first start; `worker` waits for them.
3. If you set `GIT_CLONE_TOKEN` on `api` for private repositories, also set `GIT_CLONE_TOKEN_HOSTS` (for example `github.com`), or clones stop authenticating.
4. Upgrade the `observal` CLI on developer machines if it reports a version mismatch.

Rehearsed on Railway on 2026-12-02: a one-click deploy of the 1.15.1 template, an admin user created through the API, then `web`, `api` and `worker` moved to this release on the same volumes. The `api` ran migrations 045 → 055 and passed `/readyz`, `web` passed `/`, the worker started; the seeded super admin and the new admin both logged in (a wrong password got 401, no token 401), `/api/v1/config/version` reported 1.17.1 for server and frontend, `/.well-known/ard.json` still answered through `web`, and usage reporting was still stored as off.

## 2026-10-16 — Observal 1.15.1

- `web`, `api` and `worker` run `ghcr.io/observal/observal-web` and `-api` `:1.15.1` (were 1.13.1).
- Security fixes since 1.13.1 include blocking private hosts when fetching a SKILL.md (SSRF), user-wide token revocation that sticks, and patched JavaScript and Python dependencies.
- **`web/entrypoint.sh` no longer refuses to start when the old websocket line is missing.** 1.15 builds its GraphQL subscription URL from the page origin, so the line the template used to rewrite is gone. Without this change the 1.15.1 UI would not start at all (verified: the previous entrypoint exits with "websocket patch target not found"). The rewrite still runs on an older bundle.
- `web/default.conf` routes `/.well-known/ard.json` and `/.well-known/ai-catalog.json` to the API (new in 1.14, the agent resource discovery manifest); before, the UI's fallback would have answered them with the web page.
- `ClickHouse` gets upstream's new `telemetry.xml`: no crash reports to ClickHouse's developers, and table functions such as `url()` may not reach remote hosts.
- **Usage reporting stays off.** 1.15.1 turns on aggregate usage reporting to `usage.observal.io` every six hours (counts of users, teams, agents, components and sessions, which features are enabled, the public hostname), and its migration erases any choice already stored. The `api` entrypoint now stores "off" when no choice is stored (`USAGE_PING_DEFAULT=off`, baked into the image). Turn it on in Admin > Settings > Usage Reporting and the choice is kept across redeploys; set `USAGE_PING_DEFAULT=on` on `api` to use upstream's default instead.
- Also in 1.14 and 1.15: the Leaderboard is deprecated and off by default (super admins can turn it back on under Settings > Interface), PR-style reviews, agent component pins and share manifests.

### Upgrading an existing deployment

Back up Postgres, ClickHouse and the `api` volume first. `api` applies the Alembic migrations from `026_usage_ping_state` to `045_usage_ping_default_on` and two ClickHouse migrations on its first start, then backfills pending reviews; `worker` waits for the migrated schema. Nothing to change by hand. If you had turned Usage Reporting **on**, the upgrade resets it and the template stores off: turn it on again in the admin panel. If the `observal` CLI on a developer machine reports a version mismatch after the update, upgrade the CLI.

Verified locally on images rebuilt from upstream's Dockerfiles at both tags (ghcr.io layers are blocked in this sandbox; the test builds skipped the apt step that adds the `git` and `xmlsec1` command-line tools): a 1.13.1 database with the seeded super admin, a second admin and the JWT signing key upgraded in place, both accounts logged in, the key file stayed owned by `appuser` (uid 1001), and the worker started. Through the updated `web`, the 1.15.1 UI loads, logins work, `/.well-known/ard.json` returns the manifest and a GraphQL websocket gets `connection_ack`. A fresh 1.15.1 deploy creates the schema, seeds the demo super admin and stores usage reporting as off; an admin's "on" survives a redeploy.

## 2026-09 — initial release, Observal 1.13.1

- Six services: `web` (`Dockerfile.web` over `ghcr.io/observal/observal-web:1.13.1`), `api` and `worker` (`Dockerfile.api` over `ghcr.io/observal/observal-api:1.13.1`, role switch in `api-entrypoint.sh`), `Postgres` (Railway `postgres-ssl:18`), `ClickHouse` (`Dockerfile.clickhouse` over `clickhouse/clickhouse-server:26.6` with upstream's tuning), `Redis` (Railway `redis:8.2`).
- `web/default.conf` replaces upstream's nginx config: variable upstream with Railway's DNS resolver, IPv4 and IPv6 listeners, websocket upgrade on `/api/`, security headers on assets, 10 MB body limit matching the API default, `X-Forwarded-For` trimmed of Railway's edge hop so the API sees the real client, gzip for text assets, and a trailing slash in `API_UPSTREAM` tolerated. `web/entrypoint.sh` also rewrites the UI bundle's GraphQL websocket origin from `<host>:8000` to the page origin and refuses to start if that line disappears upstream.
- `api` starts as root only to hand the volume to upstream's `appuser`, then drops privileges; uvicorn listens on IPv4 and IPv6.
- Demo accounts are seeded on first start with generated passwords; the super admin is the first login.
- Not supported: the Admin Data Migration screen (export and import artifacts need a volume shared by `api` and `worker`); use upstream's `observal server migrate` CLI or database backups.
- Volumes: `Postgres`, `ClickHouse`, `Redis`, and `api` (`/data`, holding the JWT signing keys under `/data/keys`). Healthchecks: `api` `/readyz`, `web` `/`.

### Upgrading an existing deployment

Back up Postgres and the `api` volume before applying an update, as upstream recommends. The update redeploys `web`, `api`, and `worker`; `api` applies Alembic and ClickHouse migrations on its first start and only passes `/readyz` once Postgres answers. `worker` waits for the migrated schema. Databases and their volumes are never touched. Upstream does not support upgrading from pre-1.0 servers.
