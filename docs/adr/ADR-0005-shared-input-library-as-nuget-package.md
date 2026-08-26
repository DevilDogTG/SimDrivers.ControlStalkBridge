# ADR-0005: Share input infrastructure via a separate NuGet-published library

**Date:** 2026-08-26
**Status:** accepted
**Deciders:** Supawat Tanmanee (project owner)

## Context

Open question Q6 in `docs/conceptual/concept-v2.md`: the owner's existing
`DevilDogTG/JoystickGremlinSharp` (JGS, v12.1.0, shipping) already implements most of this
project's non-novel surface — HID/DirectInput device reading, `SendInput` keyboard injection,
JSON settings persistence, running-process detection, Windows startup registration and a
GitHub update checker. ControlStalkBridge's genuinely new work is the SCS telemetry adapter,
the reconciler and the stalk semantics (ADR-0001).

Building ControlStalkBridge standalone means reimplementing a tested codebase the same author
maintains. Building it *inside* JGS couples a sim-specific feature to a general-purpose
remapper's release cadence and grows an already-large application.

## Options Considered

### Option A: Standalone duplicate

Reimplement device reading, injection, settings and process detection in ControlStalkBridge.

- **Pros:** Total independence; no cross-repo coordination; no licence entanglement to resolve.
- **Cons:** Duplicates ~2,000 lines of working, tested code. Two implementations of the same
  Win32 surface drift apart and get fixed twice. Rejected.

### Option B: Extract shared code into its own repository, consumed as NuGet packages

Both JGS and ControlStalkBridge depend on published packages.

- **Pros:** One implementation, one set of tests, one bug fix per bug. A versioned contract
  makes the boundary explicit instead of implicit. Each consumer keeps its own release cadence
  and licence. Additional consumers are free.
- **Cons:** A third repository to maintain, version and release. Cross-repo changes need two
  PRs. Inner-loop development across a package boundary is slower than a project reference
  without deliberate tooling. Forces the licensing question to be answered now.

### Option C: ControlStalkBridge as a feature inside JoystickGremlinSharp

- **Pros:** Least new code by a wide margin; no packaging work at all.
- **Cons:** Couples a sim-specific feature to a general remapper's releases; grows an already
  large app; and — decisively — inherits JGS's GPL-3.0 licence wholesale, foreclosing the
  deferred paid-module plan entirely. Rejected.

## Decision

**Extract the shared input infrastructure into its own repository, published as NuGet packages
consumed by both JGS and ControlStalkBridge (Option B)**, because it removes the duplication
without coupling the two products' licences or release cadences.

Repository: **`DevilDogTG/DMNSN.InputKit`** (created 2026-08-26), cloned locally to
`~/Repositories/Dimension/InputKit`. `DMNSN.*` is the owner's namespace for shared,
cross-cutting infrastructure — `DevDogs` names a *product*, not a namespace, so a library
several unrelated products consume belongs under `DMNSN.*`. This follows the existing
`DevilDogTG/DMNSN.IaC.Core` → `~/Repositories/Dimension/Infrastructure/Core` pattern.

It publishes two packages:

| Package | TFM | Contents |
| --------- | ----- | ---------- |
| `DMNSN.InputKit.Abstractions` | `net10.0` | Device, input-event, keyboard-simulator, process-monitor, settings and startup contracts. No Windows dependency, so consumer test projects reference it without a Windows TFM, and the deferred Linux goal stays reachable. |
| `DMNSN.InputKit.Windows` | `net10.0-windows` | `SendInput` keyboard simulator and scan-code catalog, DirectInput 8 device manager, Windows process enumerator/monitor, Windows startup service, JSON settings service, DI extensions. |

The full extraction manifest and the setup/sync procedure live in the plan asset
`plan/v1-ets2-stalk-bridge/assets/shared-library-extraction-guide.md` in the brains repo.

## Licensing

`DMNSN.InputKit` is licensed **MIT**.

The context that made this a decision rather than a default: JoystickGremlinSharp, the source
of the extracted code, is **GPL-3.0-only**. Every file carries
`// SPDX-License-Identifier: GPL-3.0-only`, and `licenses/joystick-gremlin.txt` states the C#
rewrite "is also distributed under GPL-3.0 in accordance with the licence terms of the original
work" — the original being WhiteMagic's Python JoystickGremlin. Had the extracted subset stayed
GPL-3.0, it would have propagated across linking and made ControlStalkBridge GPL-3.0 too,
rendering the deferred per-module paid licences unenforceable in practice.

**The project owner, as rights holder, has determined that the extracted C# is his own
independent rewrite rather than a derivative of the Python original, and licenses it MIT**
(2026-08-26). That determination is his to make and is recorded here as the basis for the
licence; this ADR does not attempt to reach it independently.

Consequences of MIT:

- ControlStalkBridge is free to be closed-source and commercial later; the deferred
  monetisation path in `concept-v1.md` stays open.
- MIT is GPL-compatible, so JoystickGremlinSharp can consume InputKit while remaining GPL-3.0.
  Relicensing the extracted subset does **not** change JGS's own licence, and is not intended
  to — the two coexist.
- The library is genuinely reusable by third parties, which makes public nuget.org publication
  the natural feed choice.

Constraints that survive the MIT decision, because they are not about the owner's own code:

1. **`dill.dll` is WhiteMagic's work**, bundled and attributed GPL-3.0. It is Tier 3 —
   excluded — and must stay excluded. ControlStalkBridge does not need it; plain DirectInput 8
   (`dinput8.dll`, a Microsoft system component) covers stalk reads.
2. **FluentAssertions is under the Xceed Community License — non-commercial use only.** It must
   not be carried into InputKit's test suite. Substitutes: Shouldly, AwesomeAssertions, or
   plain xunit asserts.
3. **JGS's own attribution text now understates the owner's position.**
   `licenses/joystick-gremlin.txt` asserts the C# rewrite *is* derivative and GPL-licensed
   accordingly. A third party reads that as the authoritative statement. It should be reworded
   in that repository to distinguish *attribution and inspiration* from *derivative-work
   status* — otherwise the public record contradicts the basis for this MIT relicence. Tracked
   as a follow-up in the JoystickGremlinSharp project, not here.

## Consequences

**Easier:**

- One implementation of `SendInput` injection, device enumeration, process detection and
  settings persistence — fixed once, tested once.
- The boundary becomes an explicit versioned contract rather than an implicit one.
- Each product keeps its own licence, release cadence and installer story.
- ControlStalkBridge Phases 1–3 shrink to integration plus the polled-state gap below.

**Harder:**

- A third repository to version, release and keep the two consumers aligned against.
- Cross-cutting changes need coordinated PRs in two or three repos.
- **The entire library is public surface.** The csharp-developer profile's breaking-change
  declaration rule applies to essentially every change made in it.
- Inner-loop development across a package boundary needs deliberate tooling (local feed plus a
  project-reference escape hatch) or it will be slower than a monolith.
- JGS must migrate onto the packages, which is a real change to a shipping application — best
  done as its own plan in that project, not as a side effect of this one.

**Gap identified during extraction analysis:** JGS's `IDeviceManager` is **event-only** — it
raises `InputReceived` but exposes no way to read the current state of a button or axis.
ADR-0001 requires polling absolute positions, and full re-sync on focus gain (ADR-0003) needs
a state snapshot on demand. InputKit must add a polled/snapshot capability alongside the
existing event stream; this is additive and does not break JGS.

**Follow-up:**

- ~~Settle the licence question before copying any file.~~ Done 2026-08-26 — MIT.
- Use a non-FluentAssertions assertion library in InputKit's test suite.
- Reword `licenses/joystick-gremlin.txt` in JoystickGremlinSharp so the public record matches
  the owner's position on derivative status.
- ControlStalkBridge does **not** need DILL — plain DirectInput 8 (`dinput8.dll`, a Microsoft
  system component) covers stalk button and axis reads. Avoiding DILL removes the single most
  encumbered dependency; do not reintroduce it.
- Plan JGS's migration onto InputKit separately, in the JoystickGremlinSharp project.
