# ADR-0005: Share input infrastructure via a separate NuGet-published library

**Date:** 2026-08-26
**Status:** accepted — with a blocking prerequisite (see Licensing)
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

## Licensing — blocking prerequisite

**JoystickGremlinSharp is GPL-3.0-only, and declares itself a derivative work.** Every source
file carries `// SPDX-License-Identifier: GPL-3.0-only`, and `licenses/joystick-gremlin.txt`
states the C# rewrite "is also distributed under GPL-3.0 in accordance with the licence terms
of the original work" — the original being WhiteMagic's Python JoystickGremlin.

Consequences that bear directly on this project:

1. **GPL-3.0 propagates across linking.** A GPL-3.0 shared package makes ControlStalkBridge
   GPL-3.0 too — full corresponding source must be offered to anyone who receives a binary.
2. **Per-module paid licences with expiry are not practically enforceable under GPL-3.0.**
   Selling GPL software is permitted, but recipients receive source and the right to
   redistribute, so a licence-key gate does not hold. This directly contradicts the
   (deferred, not abandoned) monetisation intent in `concept-v1.md`.
3. **`dill.dll` is WhiteMagic's work**, bundled and attributed as GPL-3.0. Anything depending
   on DILL is hard-blocked for a non-GPL product — the managed binding code is separable, the
   native library is not.
4. **The test suite uses FluentAssertions**, which is under the Xceed Community License —
   **non-commercial use only**. It must be replaced before any commercial use, in whichever
   repositories carry it forward.

Two coherent outcomes:

- **Outcome 1 — everything stays GPL-3.0.** InputKit is GPL-3.0, ControlStalkBridge becomes
  GPL-3.0. Zero legal work, maximum reuse. The paid-module plan is abandoned, not deferred.
- **Outcome 2 — the extracted subset is relicensed permissively** (MIT, or dual MIT/GPL).
  ControlStalkBridge stays free to be closed-source and commercial later. Requires
  establishing that the specific extracted files are the owner's independent work and not
  derivative of the GPL original.

**This ADR selects the structure, not the licence.** The licence choice is the owner's, is not
a question this record can answer, and — because relicensing after third-party contributions
arrive is far harder than starting clean — must be settled before the first file is copied.
If money is genuinely in scope, it warrants professional advice rather than a judgement call
here.

The extraction manifest is therefore tiered by licence exposure, and the recommended default
is to seed InputKit only from files with no GPL native dependency and no Python analogue,
keeping both outcomes open.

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

- Settle the licence question before copying any file.
- Replace FluentAssertions in any test suite intended for commercial use.
- ControlStalkBridge does **not** need DILL — plain DirectInput 8 (`dinput8.dll`, a Microsoft
  system component) covers stalk button and axis reads. Avoiding DILL removes the single most
  encumbered dependency; do not reintroduce it.
- Plan JGS's migration onto InputKit separately, in the JoystickGremlinSharp project.
