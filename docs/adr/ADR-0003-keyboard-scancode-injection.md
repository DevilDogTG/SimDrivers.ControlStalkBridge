# ADR-0003: Drive the game with keyboard scancode injection

**Date:** 2026-08-26
**Status:** accepted
**Deciders:** Supawat Tanmanee (project owner)

## Context

SCS telemetry is read-only, so the bridge cannot write game state directly — it must
synthesise input. [ADR-0002](ADR-0002-bridge-is-sole-stalk-input-source.md) makes the bridge
the sole input source for ~28 stalk buttons, so whatever mechanism is chosen has to carry all
of them, not just the five reconciled controls.

Requirements:

- At least ~28 distinct, independently bindable actions.
- Low latency — momentary controls such as high-beam flash must feel instant.
- Must not require an install-time prerequisite if avoidable (see ADR-0002's reasoning).
- Should have a plausible Linux equivalent, since cross-platform is a deferred but real goal.

## Options Considered

### Option A: Keyboard scancode injection (`SendInput`)

Synthesise key events that the game has bound to its actions.

- **Pros:** No driver, no elevation, no prerequisite. Far more distinct keys than the 28
  needed. Direct Linux equivalent later via `uinput`. The author's JoystickGremlinSharp
  already has a proven implementation (`SendInputKeyboardSimulator`) including a complete
  OEM key table.
- **Cons:** Injected keys go to whatever window has focus. Alt-tab out mid-drive and the
  bridge types into a browser. Requires a hard foreground-window gate.

### Option B: Virtual gamepad via vJoy

Present a virtual joystick device the game binds natively.

- **Pros:** Up to 128 buttons. Input is delivered to the device, not the focused window, so
  there is no focus-leak class of bug at all. Feels native in a sim.
- **Cons:** A third-party signed driver becomes a hard install dependency — the exact cost
  ADR-0002 rejected. Windows-only. vJoy is aging and unmaintained relative to alternatives.

### Option C: Virtual gamepad via ViGEm (X360 / DS4 emulation)

Modern, better-maintained equivalent of Option B.

- **Pros:** Same focus independence as vJoy, actively maintained.
- **Cons:** An emulated X360 pad exposes ~11 buttons and a DS4 ~14 — **not enough for a
  28-button full takeover.** Would have to be combined with keyboard injection anyway, giving
  two backends and the driver dependency. Rejected on button count.

### Option D: Hybrid — gamepad for stateful controls, keyboard for the rest

- **Pros:** Best mechanism per control class.
- **Cons:** Two injection backends to build, test and support from day one, plus the driver
  dependency, for no benefit v1 can articulate. Rejected as premature.

## Decision

**Keyboard scancode injection via `SendInput`, hard-gated on the game being the foreground
window (Option A)**, because it is the only option that covers 28 actions with no driver
dependency and has a clean Linux path.

The focus gate is not optional and not advisory. The injector refuses to emit unless the
game's window is foreground. Losing focus suspends injection; regaining focus triggers a full
re-sync of every stateful control against current hardware position, per ADR-0001.

## Consequences

**Easier:**

- Zero install prerequisites; the app is copy-and-run, matching the v1 "works on my rig" bar.
- Deferred Linux support has a real path (`uinput`) rather than a rewrite.
- Not written from scratch: `SendInputKeyboardSimulator` is extracted into the shared
  `DevDogs.InputKit.Windows` package per [ADR-0005](ADR-0005-shared-input-library-as-nuget-package.md).

**Harder:**

- **Focus leak is the headline risk of this decision.** A bug in the gate types stalk input
  into whatever else is on screen. The gate needs test coverage and a fail-closed default:
  when foreground state is unknown, do not inject.
- Injection is suspended whenever the game is not focused, so hardware changes made while
  alt-tabbed are not applied live — they are absorbed by the re-sync on focus return. This is
  correct behaviour but must be visible in the UI so it does not read as a bug.
- The bridge and the game must agree on a key map. Those keys are effectively reserved and
  must not collide with the user's other bindings, so the profile has to declare them
  explicitly rather than assume defaults.
- Keyboard input is global; another application that also injects or grabs keys can interfere.

**Follow-up:**

- Define the reserved key block in the binding profile schema and document the collision risk.
- Foreground detection needs an explicit fail-closed unit test. Note that JoystickGremlinSharp
  has **no** foreground gate — it injects unconditionally — so this is new code in InputKit,
  not something the extraction brings along (ADR-0005).
