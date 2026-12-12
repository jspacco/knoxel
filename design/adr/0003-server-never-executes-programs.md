# ADR-0003: The server never executes programs

- **Status:** Accepted (recorded retroactively, December 2026)
- **Date:** Retroactive Backfill

## Context

Students write Java turtle programs against the KnoxCraftMod API. Knoxel must visualize them without a Minecraft license or a modded server. Running arbitrary student code on a server is a security and operations burden.

## Decision

The Java client library records instructions and serializes them to a JSON program (see `design.md`, Program format). The server only stores programs and blocks and broadcasts changes. The browser interprets the JSON and animates it with a TypeScript interpreter.

## Alternatives considered

- **Run student Java on the server.** Needs a sandbox, a JVM, resource limits, and has real security risk. NEEDS JAIME: confirm this was the main alternative.
- **Run Java in the browser** (a JVM in WASM, or an interpreter for a Java subset). Not chosen for the core. Revisit via the in-browser interpreter spec, which would get its own ADR and would still emit the same JSON.

## Consequences

- The JSON format is the contract between every component and is versioned.
- The server stays simple and safe; no student code ever runs on it.
- The interpreter must be correct and match the Java client. Golden tests over `client/public/samples/*.json` protect this.
- Students still need Java and an IDE locally.
