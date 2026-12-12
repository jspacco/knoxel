# ADR-0002: Two auth modes per world, `open` and `accounts`

- **Status:** Accepted (recorded retroactively, December 2026)
- **Date:** Retroactive Backfill

## Context

Different uses need different amounts of identity. A demo, workshop or the first day of class needs students in the world within seconds. A semester-long course wants to know who uploaded what, and to stop one student impersonating another.

## Decision

Each world has an `auth_mode`:

- `open`: a student enters a display name and email, with no password. The players collection is publicly writable. Fast to start; identity is honor-system.
- `accounts`: players are a PocketBase auth collection with bcrypt passwords. Writes to a player or a program require authenticating as that player. Faculty provision accounts in bulk.

The email is the identity key in both modes. The display name is cosmetic.

## Alternatives considered

- **Accounts only.** Safer, but adds setup friction for demos and one-off sessions. NEEDS JAIME.
- **Open only.** Simplest, but no protection against impersonation and weaker research data. NEEDS JAIME.
- **External sign-in (Google, institutional SSO).** NEEDS JAIME: confirm whether considered; likely rejected for setup cost and the no-installs goal.

## Consequences

- Two code paths and two security models to test. Access rules must be verified across auth-mode x auth-state combinations (this is where migration 005 regressed).
- In `open` mode, public writes are accepted by design. Do not "fix" them.
- Research analysis must treat `open`-mode identity as unverified.
