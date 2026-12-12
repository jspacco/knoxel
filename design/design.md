# Knoxel — Design

**Author:** Jaime Spacco **Last updated:** December 2026

This document holds **architecture and invariants** only: what the parts are, how they relate, and what must stay true. It is deliberately short.

- *Why* a decision was made lives in `design/adr/`.
- *What changed* lives in git history (commit messages carry intent and prompt).
- Anything that changes often (key bindings, field lists, UI layout, exact commands) is **not** here. This document points at a file or directory instead: "see `path/`". Never point at a line number or function name.

If a change makes a statement below false, update this file in the same commit, or write an ADR that supersedes the old decision.

---

## 1. What Knoxel is

KnoxCraftMod is a Minecraft Forge mod where CS1 students write Java turtle programs. The Java turtle API records instructions and serializes them to JSON. Knoxel is a browser-based visualizer and shared world that accepts that same JSON, so students need no Minecraft license and faculty need no modded server.

Knoxel is **not** a Minecraft replacement. Students still write Java in their own editor against the same API. The mod remains supported; Knoxel is an additional path.

Goals: accessibility (any browser), multiplayer (classmates' work visible), faculty-deployable (unzip and double-click, no installs), research-instrumented (every upload kept with timestamp and identity), mod-compatible (JSON unchanged).

## 2. Architecture

**The server never executes programs.** The Java client emits JSON. The browser interprets it and animates it. The server stores programs, stores blocks, and broadcasts changes.

```
Java client (student IDE)
   |  JSON (see section 4)
   v
Worker (Tier 1)  or  PocketBase /upload (Tiers 2/3)
   |
   v
Browser client: interpreter -> Three.js scene
   ^
   |  PocketBase realtime subscriptions (Tiers 2/3 only)
   v
PocketBase: SQLite, REST, realtime, serves the built client
```

### Deployment tiers

One React client codebase serves all three. The tier is chosen at build time.

| Tier | Backend | Multiplayer | Identity |
|---|---|---|---|
| 1. Static | GitHub Pages + Cloudflare Worker (24h ephemeral mailbox) | no | none |
| 2. Local | PocketBase on a faculty laptop, one port | yes (same network) | open or accounts |
| 3. Cloud | same PocketBase binary on a server | yes | open or accounts |

- `VITE_POCKETBASE_URL` unset -> solo/static mode. Set -> multiplayer.
- See `scripts/build.sh`, `scripts/build-static.sh`, `scripts/package.sh`, `worker/`, `.github/workflows/` (release, signing, notarization).
- PocketBase is the only backend process. In production it also serves the built client, so there is one process and one port.
- Faculty distribution contains compiled binaries and needs no Node.js or JVM. See `scripts/dist-template/`.

### Client structure

- `client/src/lib/interpreter.ts` — pure TypeScript turtle state machine, no React.
- `client/src/hooks/useWorld.ts` — the Three.js scene (`WorldScene`).
- `client/src/hooks/useTurtle.ts` — run loop, tick scheduling, manual turtle control.
- `client/src/hooks/usePocketbase.ts`, `useMultiplayerSync.ts` — auth and sync.
- `client/src/components/` — panel UI, loaders, login, faculty views.

### Server structure

- `server/pb_migrations/` — schema and API rules, versioned.
- `server/pb_hooks/` — server-side logic (upload route, instruction counting).
- `scripts/knoxel-server.js` — the entry point faculty run. Starts PocketBase, provisions the admin account, selects the active world, serves everything.

### Other components

- `java-client/` — student-facing Java library and the student VS Code project build.
- `worker/` — the Cloudflare Worker. Contract in `docs/api.md`.
- `client/public/samples/` — ground-truth sample programs.

## 3. Data model

Four PocketBase collections: `worlds`, `players`, `programs`, `blocks`. Exact fields: see `server/pb_migrations/`. The meaning that matters:

- **world** — one per course instance. Has `auth_mode` (`open` or `accounts`) and `is_active` (exactly one active at a time, set by `knoxel-server.js`).
- **player** — a PocketBase auth collection. `email` is the identity key. `display_name` is cosmetic. Holds last turtle and camera position.
- **program** — one uploaded submission (a JSON payload plus counts).
- **block** — one placed block, keyed by `(world, x, y, z)`.

## 4. Program format (the contract)

The JSON emitted by the Java client is the contract between every component. Authoritative examples: `client/public/samples/*.json`. Authoritative generator: `java-client/`. Authoritative consumer: `client/src/lib/interpreter.ts`.

Shape: `{ version: 2, email, program, description, threads: [ [instr, ...], ... ] }`. `threads` is an array of bare instruction arrays. A sequential program is one thread.

Command semantics that must hold (full command table: see `TerpCommand.java`):

- `left`/`right` **strafe**; `turnLeft`/`turnRight` **rotate** and never take `n`.
- `n` is never pre-expanded in the JSON. The interpreter expands it at run time.
- `setBlock*` is place-then-move: `setBlockForward(n)` is n placements and n-1 moves, ending on the last block. `setBlockForward(1)` equals `setBlock`.
- `nop(n)` consumes n ticks and is how threads synchronize.
- Directions are relative to the turtle's facing, never absolute.
- Block ids are `minecraft:` names, 6-digit hex, or 8-digit hex with alpha.

## 5. Invariants

Grouped by area. A diff that violates one is a bug even if it compiles.

**Program semantics**
1. The JSON format in section 4 is stable. Changes need an ADR and a version bump.
2. Sequential programs are the one-thread case of the same lockstep interpreter.
3. Threads may have different lengths; finished threads stop, others continue.
4. Nothing is ever placed below y=1, and `down` is blocked at y=1.
5. Only one program is active for running at a time. Loading a new program replaces the current one.

**Interpreter and rendering**
6. One scheduler drives all threads, one instruction per thread per tick. Separate per-thread timers are not allowed; they drift.
7. Default tick rate is 20 ticks/second. In multiplayer it is fixed there.
8. Three.js state lives only behind `WorldScene`. React renders the canvas once and never re-renders the scene.
9. Unknown block ids never crash the renderer; they get a deterministic hash color.
10. `NearestFilter` is set on the atlas source before any tile clone is made, and the atlas V-axis flip is applied. Skipping either breaks every texture.
11. The camera and the turtle are separate objects. The camera is always free, and the student can always reach the Stop button (Escape exits pointer lock).
12. The camera never passes below the ground. Ground rendering reads as endless.
13. The ground and grid are the only collision. Blocks never collide with the camera.

**Data and identity**
14. `(world, x, y, z)` is unique for blocks, and the last write wins.
15. Uploads are never overwritten or deleted. Iteration count is research data.
16. `email` is the identity key; `display_name` is cosmetic.
17. Exactly one world is active at a time.
18. Instruction and thread counts are computed server-side on upload.

**Security and privacy**
19. In an `open` world, writes are public. In an `accounts` world, writes to a player or a program require authentication as that player. Verified with real HTTP status codes across both modes and all auth states.
20. `server/pb_data/`, `knoxel-config.env`, and any `.env` are never committed.
21. The faculty panel requires a PocketBase superuser session.
22. The faculty admin login is auto-provisioned on first run and stored in `knoxel-config.env`. It is reused thereafter, never silently regenerated.
23. `provisioned_password` is stored in plaintext on purpose so faculty can look it up again. This is a deliberate classroom-scale tradeoff (see ADR).

**Tiers**
24. The static tier makes no PocketBase calls and needs no login.
25. A faculty member runs the distribution with no installs.

**Generated artifacts**
26. `atlas.png` and `atlas.ts` are generated by `scripts/build-atlas.js` and are committed. Agents do not regenerate them.
27. `client/public/samples/*.json` are ground truth. Agents do not modify them.

## 6. Out of scope

World generation, breakable blocks, mobs, liquids, inventory, a day/night cycle, horizontal scaling, Minecraft protocol compatibility, and a general-purpose Java compiler or transpiler.

*Under consideration (not committed):* an in-browser editor that interprets a small Java subset to produce the same JSON. If pursued, it gets its own ADR.

## 7. Open questions

- Remote players' **turtles** are not rendered; only their camera avatars are.
- Animated block textures use only the first frame.
- Whether `type: "sequential"` is ever emitted by v1 programs.