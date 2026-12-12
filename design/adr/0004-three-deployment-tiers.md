# ADR-0004: Three deployment tiers from one client codebase

- **Status:** Accepted (recorded retroactively, December 2026)
- **Date:** Retroactive Backfill

## Context

Users range from one person trying a sample to a faculty member running a class on a laptop to an institution hosting a shared world. Faculty at small colleges generally cannot install or administer servers.

## Decision

One React client, three tiers, chosen at build time (`VITE_POCKETBASE_URL`):

1. **Static:** GitHub Pages plus a Cloudflare Worker that holds an ephemeral mailbox (24-hour KV) so the Java client can hand a program to the browser. Solo, no login, no PocketBase calls.
2. **Local:** the PocketBase binary on a faculty laptop, one port, same network.
3. **Cloud:** the same binary on a server.

Tiers 2 and 3 are the same artifact.

## Alternatives considered

- **Multiplayer only.** Simpler, but then trying Knoxel requires running a server. NEEDS JAIME.
- **Static tier with no Worker** (user uploads a file or pastes JSON). NEEDS JAIME: confirm why the Worker mailbox was chosen over this.
- **Separate codebases per tier.** Rejected as a maintenance burden. NEEDS JAIME.

## Consequences

- The client must work with no backend. Nothing in the static path may assume PocketBase.
- The Worker is a separate deployable (`worker/`) with a small API contract (`docs/api.md`).
- A new feature must say which tiers it applies to.
