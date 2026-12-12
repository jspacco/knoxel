# ADR-0005: PocketBase as the only backend process

- **Status:** Accepted (recorded retroactively, December 2026)
- **Date:** Retroactive Backfill

## Context

Faculty need to run the backend themselves with no installs, no database server, and no cloud account. The backend needs REST, realtime updates for shared worlds, auth, and an admin UI.

## Decision

Use PocketBase (a single Go binary with embedded SQLite). It provides the REST API, realtime subscriptions, auth, migrations, and the admin UI, and it also serves the built client, so a deployment is one process on one port. Server logic lives in `server/pb_hooks/`; schema and API rules in `server/pb_migrations/`. `scripts/knoxel-server.js` wraps it for faculty and is compiled into a binary.

## Alternatives considered

- **Supabase / Firebase:** hosted dependencies, accounts, and cost. NEEDS JAIME.
- **Custom Node + Postgres/SQLite stack:** more code to write and secure. NEEDS JAIME.
- **Websocket server + files:** no auth or admin story. NEEDS JAIME.

## Consequences

- SQLite means one writer; a stray second PocketBase process causes `SQLITE_BUSY`. Agents must kill processes they start.
- Scale is limited to a class or a few. Horizontal scaling is out of scope.
- Schema and security rules live in migrations and must be tested against a real running instance, because rule mistakes (migration 005) are silent.
- Tied to PocketBase's release and API changes.
