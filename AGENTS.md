# AGENTS.md — Knoxel

Knoxel is a browser-based 3D voxel visualizer and shared classroom world for KnoxCraftMod turtle programs (Java turtle API -> JSON -> browser). Owner: Jaime Spacco (Knox College, CS1).

## Read first

1. `design/design.md` — architecture and invariants. Short on purpose.
2. `design/adr/` — why decisions were made. Immutable; superseded, never edited.
3. `git log -20` — what changed recently. Commit messages are the change log.

## Commands

- Dev (PocketBase + Vite, login enabled): `node scripts/knoxel-server.js`, open :5173
- Build for single-URL serving: `scripts/build.sh`
- Static tier build (GitHub Pages): `scripts/build-static.sh`
- Distribution zips: `scripts/package.sh [mac-arm64 windows-x64 linux-x64]`
- Student Java project zip: `cd java-client && ./gradlew clientZip`
- Typecheck: `cd client && npx tsc --noEmit`
- Tests: add commands here as automated tests appear.

Do not run `cd client && npm run dev` alone for multiplayer work; the wrapper sets `VITE_POCKETBASE_URL`.

## Never

- Regenerate `client/public/textures/atlas.png` or `client/src/lib/atlas.ts`.
- Modify `client/public/samples/*.json` — they are ground truth for the interpreter.
- Commit `server/pb_data/`, `knoxel-config.env`, or any `.env`.
- Refactor working code that wasn't part of the task.
- Reformat or reorder stored program JSON.

## Invariants

The full list is in `design/design.md`. Check every diff against it. If a change would violate one, stop and flag it instead of proceeding.

## Docs rule — run this on every task

1. Does the change alter something design.md claims (architecture or an invariant)? Update design.md in the same commit.
2. Is it a new decision with real alternatives, or does it change an invariant? Write an ADR (`design/adr/NNNN-title.md`). To change an old decision, write a new ADR that supersedes it; never edit the old one.
3. Only touching "see code" territory? Do nothing.

## Commit messages

Every commit made from a prompt uses this form (long is fine):

    Short summary

    Intent: why Jaime wanted this
    Prompt: the prompt, verbatim
    Design impact: none | updated design.md section X | ADR-000N
    Verification: what was run and what it showed
    NEEDS JAIME: open questions, if any

If you are unsure why something was asked, say so rather than guessing.

## Ambiguity

- Small and clearly implied: decide, and note it in the commit message.
- Significant or ambiguous: put `NEEDS JAIME` in the commit message, implement the conservative fallback, keep going.

## Verification and hygiene

- Verify against a real running PocketBase with scratch `pb_data` outside the repo. Never touch Jaime's dev data.
- Security rules (API rules, auth) must be tested with real HTTP status codes for each auth-mode x auth-state combination, not just read back from the migration.
- Kill every server or dev process you started before finishing. Check with `ps aux | grep -E 'pocketbase|knoxel-server|vite'`. A leftover PocketBase causes `SQLITE_BUSY` for the next person.
- Delete scratch data. Commit useful verification scripts instead of leaving them in a temp directory.
- Prefer adding an automated test over a one-off manual check.