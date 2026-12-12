# ADR-0006: One lockstep scheduler for all threads, fixed 20 ticks/second

- **Status:** Accepted (recorded retroactively, December 2026)
- **Date:** Retroactive Backfill

## Context

Programs may have multiple threads (several turtles building at once). Students reason about them as running simultaneously, and use `nop(n)` to coordinate. The Minecraft mod runs at 20 game ticks per second, and Knoxel should match it.

## Decision

A single scheduler drives every thread of every program: one instruction per thread per tick. A sequential program is the one-thread case. Threads of different lengths finish independently. `nop(n)` consumes n ticks. The default is 20 ticks/second and is fixed in multiplayer (the speed slider is hidden there) so all viewers see the same timing. The scheduler lives in `client/src/hooks/useTurtle.ts` and the interpreter in `client/src/lib/interpreter.ts`.

## Alternatives considered

- **A timer per thread:** drift between threads, and non-deterministic results. NEEDS JAIME: confirm this was a problem you actually observed.
- **Run each thread to completion in turn:** loses the simultaneous behavior students expect and `nop` synchronization.
- **User-adjustable speed in multiplayer:** viewers would see different timing.

## Consequences

- Determinism: the same program gives the same result, which makes golden tests over the sample programs meaningful.
- Instruction timing is part of the program semantics; changing the tick model is a breaking change and needs a new ADR.
- Very long programs take real time at 20 ticks/second; single-player may speed up.
