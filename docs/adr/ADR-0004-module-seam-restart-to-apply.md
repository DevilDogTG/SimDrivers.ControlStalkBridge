# ADR-0004: Game modules are a static plugin seam; install applies on restart

**Date:** 2026-08-26
**Status:** accepted
**Deciders:** Supawat Tanmanee (project owner)

## Context

The concept calls for per-game modules that a user installs and uninstalls from within the
app, with ETS2 first and ATS / BeamNG.drive / Assetto Corsa as later candidates. The original
concept also attached per-module licensing with expiry dates.

Two questions had to be settled before any code: how much module machinery belongs in v1, and
whether a module can be loaded without restarting the application.

Constraint worth naming: v1 will have exactly **one** module (ETS2). Designing a plugin API
against a single consumer is how plugin APIs get designed wrong.

## Options Considered

### Option A: No module seam in v1 — hardcode ETS2

Build the loop directly, extract a seam later when a second game proves what varies.

- **Pros:** Fastest path to a working bridge. The eventual seam is shaped by two real
  consumers instead of one imagined one.
- **Cons:** Retrofitting a boundary through working code is real rework, and the owner wants
  the module story to be real rather than aspirational. Rejected by the project owner.

### Option B: Module seam in v1, licensing deferred

Ship a genuine plugin boundary — manifest, discovery, isolated module assemblies, in-app
install/uninstall — with no DRM behind it.

- **Pros:** The paid-module path stays open without building any of its infrastructure.
  Forces the ETS2 module to be written against an interface rather than into the core, which
  keeps game-specific assumptions from leaking.
- **Cons:** Some interface design is speculative until a second game exists.

### Option C: Module seam and licensing together in v1

- **Pros:** Commercially complete from day one.
- **Cons:** Requires a licence server, key issuance, offline grace periods, clock-rollback
  handling and tamper resistance — realistically larger than the stalk-sync feature itself,
  for a product with no users yet. Rejected.

On load semantics:

### Option D: True hot load/unload via collectible `AssemblyLoadContext`

- **Pros:** Install a module and use it immediately.
- **Cons:** Failed unloads leak assemblies and are notoriously hard to diagnose, for a feature
  a user exercises perhaps twice in the product's life. Rejected as a poor cost/benefit trade.

### Option E: Install/uninstall in-app, apply on restart

- **Pros:** Simple and robust. Module loading is a startup-time concern with no unload path to
  get wrong.
- **Cons:** A restart prompt after installing a module.

## Decision

**Ship a real module seam in v1 with licensing deferred (Option B), loaded at startup and
applied on restart (Option E)** — because the seam is what keeps game-specific logic out of
the core, while hot-unload complexity buys nothing for an action performed twice a year.

A game module owns: telemetry acquisition for its game, the mapping from logical controls to
that game's actions, its reconciliation rules, game installation detection, and any game-side
setup (telemetry plugin installation, configuration verification such as ADR-0001's
auto-cancel check). The core owns: hardware input, binding profiles, the reconciler engine,
input injection, and the shell.

## Consequences

**Easier:**

- Game-specific assumptions cannot leak into the core, because the core cannot see them.
- Adding a second game is an additive change with a known shape.
- Module loading has no unload path, so no leaked-assembly failure mode exists.
- Licensing can be added later at the module boundary without disturbing the core.

**Harder:**

- The v1 interface is designed against one consumer and will very likely need revision when a
  second game arrives. This is accepted; the seam's near-term value is enforced separation,
  not a frozen contract.
- Install and uninstall require an application restart, which must be communicated clearly.
- Modules install to a folder and are discovered by manifest, so a malformed or partial module
  must fail visibly at startup rather than silently disabling itself.

**Follow-up:**

- Treat the v1 module interface as unstable and version the manifest from the start.
- Revisit when a second game module is planned; expect to amend or supersede this ADR.
- Licensing, when it returns, attaches at this boundary — no core changes should be needed.
