# ADR-0001: Store provisioned student passwords in plaintext

- **Status:** Accepted (recorded retroactively, December 2026)
- **Date:** Retroactive Backfill

## Context

In `accounts` mode, faculty create student accounts in bulk. Students forget passwords, and the instructor is standing in front of them. Knoxel is a classroom tool for a CS1 course. It holds no sensitive personal data beyond a name and email, and the instructor already controls the server.

## Decision

The `provisioned_password` field on `players` stores the generated password in plaintext, readable in the faculty dashboard. The PocketBase auth password itself is still bcrypt-hashed by PocketBase. Passwords are not regenerated; faculty simply look them up.

## Alternatives considered

- **Hash only, with a reset flow.** Safer, but needs email delivery or a reset UI and adds friction when a student is stuck mid-class. NEEDS JAIME: confirm this is the alternative you weighed.
- **Show passwords once at creation.** Simpler, but a lost printout means a reset. NEEDS JAIME.

## Consequences

- Anyone with faculty access, or with read access to the database, can see student passwords. Accepted: "these are not high security systems."
- The field must never be exposed to non-faculty users. Access rules on `players` must be verified with real HTTP status codes.
- Students should not reuse real passwords; the generated ones make that easy.
- Revisit if Knoxel is ever used outside a classroom or holds anything sensitive. Supersede this ADR rather than editing it.
