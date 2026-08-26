# ADR-0002: The bridge is the sole input source for the stalks

**Date:** 2026-08-26
**Status:** accepted
**Deciders:** Supawat Tanmanee (project owner)

## Context

[ADR-0001](ADR-0001-hardware-position-is-authoritative.md) makes hardware position
authoritative and corrects divergence continuously. That rule is only stable if the bridge is
the **only** writer of the affected game state. If the stalk is also bound natively in ETS2,
every physical movement produces two effects — the game's own reaction plus the bridge's
correction — and the two can race, double-fire, or cancel each other.

So the raw stalk input must not reach the game independently. There are three ways to
guarantee that, and they differ enormously in cost.

## Options Considered

### Option A: Leave the stalks bound in-game; the bridge only corrects drift

The game reacts to the stalk directly; the bridge observes the result and fixes it afterwards.

- **Pros:** Nothing to reconfigure in the game. Stalks still work if the bridge is not running.
- **Cons:** The bridge cannot *prevent* a wrong event, only undo it after the fact — the user
  sees the wrong state flash on screen. Two writers means genuine races against ADR-0001's
  continuous re-assertion. Rejected.

### Option B: Intercept and hide the physical device at driver level

A filter driver (HidHide / Interception style) blocks the stalk's raw input from reaching the
game; the bridge re-emits corrected input.

- **Pros:** Total control. Works without touching the game's binding configuration at all, and
  is robust against the user rebinding things by accident.
- **Cons:** Requires a signed third-party driver as a hard dependency, plus elevation. Adds an
  install-time failure mode that has nothing to do with the actual feature. Forecloses the
  (deferred) Linux goal for this path. Disproportionate for v1. Rejected — and note that
  Q6 resolving to a shared library ([ADR-0005](ADR-0005-shared-input-library-as-nuget-package.md))
  rather than building inside JoystickGremlinSharp means this project does **not** inherit that
  app's existing HidHide integration for free; the cost stands in full.

### Option C: Unbind the stalks in-game; the bridge is the only input source

The stalk controls are removed from ETS2's binding configuration entirely. The game only ever
sees synthetic input from the bridge.

- **Pros:** No driver, no elevation, no third-party dependency. Exactly one writer, so
  ADR-0001 is stable by construction. Simplest thing that fully solves the problem.
- **Cons:** The stalks do nothing at all when the bridge is not running. Requires a one-time
  game configuration change. And — the significant cost — the bridge becomes responsible for
  *every* button on the stalk, not just the broken ones.

## Decision

**Unbind the stalks in-game and make the bridge their sole input source (Option C)**, because
it is the only option that removes the second writer without taking on a driver dependency.

The project owner further chose **full takeover** over partial: all ~28 buttons on the MOZA
multi-function stalk are unbound in-game and routed by the bridge, not merely the five that
are broken today. The rationale is a single coherent place where the whole stalk is defined,
rather than a map split between two systems that must be kept mentally in sync.

Consequently the bridge is an input mapper as well as a state reconciler. Working controls are
routed as momentary pass-through (ADR-0001, control class 2) and do not touch telemetry.

## Consequences

**Easier:**

- ADR-0001 is safe: one writer, no input races, no double-fire.
- One place defines the entire stalk. Adding or changing any binding is a profile edit, not a
  split-brain investigation across two systems.
- No driver, no elevation, no third-party install prerequisite.

**Harder:**

- v1 must route ~28 buttons, not 5 — including buttons that work perfectly well today. Most of
  that is mechanical pass-through, but it is real surface: every one needs a binding entry,
  an injected key, and a smoke test.
- **The stalks are dead when the bridge is not running.** This is a genuine usability
  regression on any day the user just wants to drive. The app must therefore be reliable to
  start, obvious when it is not running, and fast to recover.
- The user must apply a one-time ETS2 configuration change. This should be automated with
  consent and verified at module startup, not left as a manual README step.
- Ownership of ~28 bindings makes a rebinding UI more valuable than it would otherwise be —
  reinforcing that v1's hand-edited JSON profile is a deliberate deferral with a known cost.

**Follow-up:**

- The binding profile is schema-driven JSON so that a v2 rebinding UI is additive.
- The game module must detect and warn when stalk controls are still bound in-game, since a
  leftover binding silently reintroduces the second writer this ADR exists to remove.
- Option B stays rejected: ADR-0005's shared-library shape deliberately excludes JGS's HidHide
  integration, so reintroducing it would be new cost rather than reuse.
