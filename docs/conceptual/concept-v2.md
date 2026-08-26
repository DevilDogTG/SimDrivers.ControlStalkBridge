# Application Concept: SimDrivers.ControlStalkBridge

Version: 2.2
Supersedes: [concept-v1.md](concept-v1.md)
Date: 2026-08-26

Make the sim driving experience realistic by making the **physical position of a hardware
control the single source of truth** for the corresponding in-game state — turn indicators,
light mode, wipers and cruise control included.

## Problem & Pain

Origin: MOZA Pit-House + MOZA Multi-function stalks on Euro Truck Simulator 2 (ETS2). The
game's input model and the hardware's physical model do not agree, producing four concrete
failures:

| # | Symptom | Root cause |
| --- | --------- | ------------ |
| P1 | Turn indicator latches ON forever and cannot be cancelled from the stalk | Game treats the blinker as an edge-triggered **toggle**; the stalk reports a **position**. A soft lane-change tap toggles it on, and returning to centre sends nothing to turn it off. |
| P2 | Rotating the headlight switch two detents at once only advances one light mode | Game action is "cycle to next light mode". Two physical transitions inside one game input tick collapse into one cycle. |
| P3 | Same as P2 for the wiper switch | Same cause. |
| P4 | Cruise control resume position can only resume, never cancel | Game exposes resume and cancel as separate actions; the hardware has one position that must mean both depending on current cruise state. |
| P5 | High-beam flash behaves inconsistently | Momentary control mapped as if it were a state. |

The common shape: **the game models these controls as relative/edge events, the hardware
models them as absolute positions.** Nothing reconciles the two.

## Solution Shape

A Windows desktop application that runs alongside the game and closes the loop:

```text
MOZA stalks ──HID──> Input Source ──> Binding Profile ──> Reconciler ──> Keyboard Injector ──> ETS2
                                                              ^                                  |
                                                              └────── SCS Telemetry (shared mem) ─┘
```

1. Read the **absolute physical position** of every stalk control over HID/DirectInput.
2. Read the **actual in-game state** from SCS telemetry shared memory.
3. For stateful controls, compare desired (hardware) against actual (game) and inject
   whatever input sequence closes the gap.
4. For momentary controls, pass the input straight through — no telemetry involved.

The stalks are **fully unbound inside the game**; the bridge is the sole input source for
them.

## Confirmed Decisions

| # | Decision | ADR |
| --- | ---------- | ----- |
| D1 | **Hardware is authoritative.** For stateful controls, divergence between physical position and game state is corrected immediately, continuously. | [ADR-0001](../adr/ADR-0001-hardware-position-is-authoritative.md) |
| D2 | **Sole input source.** All stalk buttons are unbound in the game; the bridge owns and routes every one of them (~28 on the MOZA multi-function stalk). | [ADR-0002](../adr/ADR-0002-bridge-is-sole-stalk-input-source.md) |
| D3 | **Two control classes.** *Stateful* (indicators, light mode, wipers, cruise) run the reconciliation loop. *Momentary* (high-beam flash, horn, hazard, washer, retarder, …) are stateless pass-through. D1 applies only to stateful controls. | ADR-0001 |
| D4 | **Anti-oscillation by exclusivity.** The game module disables and verifies ETS2's own blinker auto-cancel so that nothing but the bridge ever mutates blinker state. Any game-config write requires explicit user consent. | ADR-0001 |
| D5 | **Lane change is bridge-owned.** ETS2 has no native lane-change action. A soft tap fires a bridge-driven N-flash sequence, phase-locked by counting real blinker edges observed in telemetry rather than by open-loop timer. Default 3 flashes, configurable, cancelled by any new stalk movement. | ADR-0001 |
| D6 | **Cruise resume/cancel is one position.** Cruise active → cancel. Cruise off with a stored speed → resume. Cruise off with no stored speed → no-op. | — |
| D7 | **Output is keyboard scancode injection**, hard-gated on the game being the foreground window. Full re-sync of every stateful control on focus gain and on game start. | [ADR-0003](../adr/ADR-0003-keyboard-scancode-injection.md) |
| D8 | **Telemetry via an existing open-source SCS SDK plugin.** Its licence must be verified as compatible before any paid module ships. Installing the plugin into the game folder always asks first; never a silent write. | — |
| D9 | **Stack: .NET 10 + Avalonia UI**, tray-resident. | — |
| D10 | **Bindings ship as a schema-driven JSON profile** for the MOZA stalk, hand-editable in v1. No in-app rebinding UI yet; the schema exists so v2's UI is additive rather than a rewrite. | — |
| D11 | **Game modules are a real plugin seam in v1.** Install/uninstall from the app; **restart to apply**. No hot load/unload. No licensing or DRM. | [ADR-0004](../adr/ADR-0004-module-seam-restart-to-apply.md) |
| D12 | **v1 target is the author's own rig.** No installer, no code signing, no support for untested setups. Public-release engineering is a separate, later plan. | — |
| D13 | **Shared input infrastructure lives in its own repo**, `DevilDogTG/DMNSN.InputKit`, published as NuGet packages and consumed by both this project and JoystickGremlinSharp. | [ADR-0005](../adr/ADR-0005-shared-input-library-as-nuget-package.md) |

## Goals

### v1 (in scope)

- ETS2 only, MOZA multi-function stalk only, Windows only.
- All five pain points resolved: P1–P5.
- Full stalk takeover (D2) with a bundled JSON binding profile.
- A real game-module boundary with in-app install/uninstall (restart to apply).
- Game detection (Steam / local install) and consented telemetry-plugin installation.

### Deferred (explicitly not v1)

- Per-module licensing with expiry, and any DRM or licence server.
- Additional game modules (ATS, BeamNG.drive, Assetto Corsa).
- Linux support.
- Non-MOZA hardware support and the in-app rebinding UI that would make it practical.
- Profile import/export/sharing.
- Installer, code signing, crash reporting, public support.

The deferred list is deliberate, not accidental. v1 exists to prove the reconciliation loop
against real hardware; everything above is only worth building once that loop is known to work.

## Open Questions

These are unresolved and are the reason the plan opens with a spike rather than with code.
Any of them can change the design above.

| # | Question | If the answer is unfavourable |
| --- | ---------- | ------------------------------- |
| Q1 | Do the MOZA stalks report **absolute held positions**, or only transition pulses? | If pulses only, D1 is not fully achievable — the bridge cannot recover truth after a missed event or a cold start, and "hardware is authoritative" degrades to "hardware is authoritative as far as we have observed it". |
| Q2 | Is **wiper position** exposed in SCS telemetry at all? | If not, wipers are open-loop only: the bridge can send paced increments but cannot verify or correct them. A materially weaker guarantee than P1/P4. |
| Q3 | Is ETS2's blinker **auto-cancel actually toggleable**? | If not, D4 falls back to injection-tracking: the bridge must distinguish state changes it caused from state changes the game caused, which is the hardest code in the project. |
| Q4 | Does ETS2 expose **absolute bindings** for light mode and wiper steps? | Favourable answer *simplifies*: those two controls skip the reconciliation loop entirely and become direct position→action maps. |
| Q5 | Which SCS SDK plugin, and **what licence**? | A copyleft licence conflicts with the (deferred) paid-module intent and forces writing our own C++ plugin. |
| Q6 | Should this be a **standalone app at all**, or a feature of the author's existing JoystickGremlinSharp? | **Resolved 2026-08-26** — shared NuGet library ([ADR-0005](../adr/ADR-0005-shared-input-library-as-nuget-package.md)). Raised Q7. |
| Q7 | What **licence** does the extracted shared code carry? | **Resolved 2026-08-26** — MIT. The owner, as rights holder, determined the extracted C# is his own independent rewrite. Keeps the commercial path open; MIT is GPL-compatible so JoystickGremlinSharp can still consume it. |

### Q6 — resolved: shared library via NuGet

`DevilDogTG/JoystickGremlinSharp` (v12.1.0, shipping) already implements, in C# on Avalonia:
HID/DirectInput device enumeration and reading, keyboard scancode injection
(`SendInputKeyboardSimulator`), a JSON profile/binding system, running-process detection for
auto-activating profiles, HidHide/vJoy integration, and a signed MSI installer — most of this
concept's non-novel surface.

The genuinely new work here is the **SCS telemetry adapter, the reconciler, and the stalk
semantics** (D1, D5, D6). Rather than duplicate the rest or absorb this project into a general
remapper, the shared infrastructure is extracted into `DevilDogTG/DMNSN.InputKit` and
consumed by both products as NuGet packages. See ADR-0005; the extraction manifest and
setup/sync procedure live in the plan's assets.

Two capabilities InputKit must add that JoystickGremlinSharp does not have: **polled/snapshot
device state** (D1 needs absolute position reads, not just an event stream) and a
**fail-closed foreground gate** (D7).

### Q7 — resolved: InputKit is MIT

JoystickGremlinSharp is **GPL-3.0-only** and declares itself a derivative of WhiteMagic's
Python JoystickGremlin, so extracting its code unchanged would have made this project GPL-3.0
too — fine for v1, fatal to the deferred per-module licensing in `concept-v1.md`.

The owner, as rights holder, determined the extracted C# is his own independent rewrite and
**licensed `DMNSN.InputKit` MIT** (2026-08-26). The commercial path stays open, and because MIT
is GPL-compatible, JoystickGremlinSharp can consume the packages while remaining GPL-3.0.

Constraints that survive the decision, being about code the owner does not hold: `dill.dll` is
WhiteMagic's GPL-3.0 work and stays excluded (plain DirectInput 8 suffices), and
FluentAssertions is non-commercial-use-only and must not be carried into InputKit.

## Document Revision

1. v1.0 — Initial requirement and concept.
2. v2.0 — Design decisions D1–D12 confirmed after requirements grilling; scope split into v1 /
   deferred; open questions Q1–Q6 recorded; licensing deferred out of v1; ADRs referenced.
3. v2.1 — Q6 resolved to a shared NuGet library (ADR-0005); Q7 added, recording the GPL-3.0
   licensing constraint that resolution surfaced.
4. v2.2 — shared library named `DMNSN.InputKit`; Q7 resolved to MIT.
