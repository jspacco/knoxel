# ADR-0000: Documentation conventions

- **Status:** Accepted
- **Date:** 2026-12-11

## Context

Knoxel is built largely with AI agents (Claude Code, Antigravity) prompted by one person. Earlier, change history lived in a long `changes.md` and a 1,450-line `design.md` that mixed architecture, history, UI details and rationale. That format drifted from the code, was expensive for agents to read, and let decisions be silently reversed because the reasons were not recorded anywhere findable.

## Decision

Information lives in exactly one place, chosen by what kind of information it is.

| Kind of information | Home |
|---|---|
| What the system is made of, and what must always be true | `design/design.md` |
| Why a significant decision was made, and what else was considered | `design/adr/` |
| What changed, when, and what prompt and intent caused it | git commit messages |
| What changed for people using Knoxel, per release | `CHANGELOG.md` |
| How it behaves right now (key bindings, UI, field lists, commands) | the code |
| How agents should work in this repo | `AGENTS.md` (`CLAUDE.md` imports it) |
| Planned work and ideas | `design/todo.md` |

### design.md: architecture and invariants

- Contains components, how they relate, the data model's meaning, the program-format contract, and numbered invariants. Nothing that changes often.
- Points at code with a file or directory path ("see `server/pb_migrations/`"). Never line numbers or function names, which rot. A CI check may verify paths exist.
- Describes the current state only. History belongs in git.
- If a change makes a statement false, update it in the same commit.

### ADRs: why

- One file per decision, `design/adr/NNNN-short-title.md`, numbered in order and never renumbered.
- Sections: Status, Context, Decision, Alternatives considered, Consequences. Half a page; if longer, it is probably two decisions.
- Write one when a decision has real alternatives, or changes an invariant, or when a future reader would be tempted to "fix" it.
- Do **not** write one for things obvious from the code, or for choices with no realistic alternative.
- ADRs are immutable once accepted. To change a decision, write a new ADR that supersedes it, and change the old one's Status line only (to "Superseded by ADR-NNNN"). Do not edit its reasoning.
- Alternatives must be real ones Jaime considered or that are genuinely plausible. Agents must not invent rejected options; mark anything inferred `NEEDS JAIME`.
- ADRs written after the fact say so in their Status line.

### git: what changed and why

- Commit messages replace `changes.md`. Every commit made from a prompt includes Intent, the verbatim Prompt, Design impact, Verification, and NEEDS JAIME (template in `AGENTS.md`).
- Agents read history selectively: `git log --oneline -20`, then `git log -5 -- <file>` before changing a file.
- Releases are tagged on `main` when done. `design.md` describes `main`; older versions are retrievable with `git show <tag>:design/design.md`.

### CHANGELOG.md: for users

- Audience is faculty and students, not developers. Added / Changed / Fixed per release, with an `Unreleased` section agents append to only for user-visible changes.
- Excludes refactors, docs, tooling, and cosmetic detail.

### Code: current behavior

- Behavior that is easy to read from the code and likely to change is documented by the code only. Design.md says "see code."

## Alternatives considered

- **Keep `changes.md`.** Rejected: duplicates git history and grows without bound.
- **One large design.md with history inline.** Rejected: it was the existing approach and drifted.
- **Heavy process (RFCs, required reviews).** NEEDS JAIME: confirm whether this was ever considered; it is out of proportion for a one-maintainer project.

## Consequences

- Agents have one short orientation document plus targeted lookups.
- Decisions become findable and harder to reverse by accident.
- Cost: agents and Jaime must follow the docs rule on each task, and commit messages become long.
