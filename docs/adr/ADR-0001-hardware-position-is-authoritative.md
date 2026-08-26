# ADR-0001: Hardware position is authoritative for stateful controls

**Date:** 2026-08-26
**Status:** accepted
**Deciders:** Supawat Tanmanee (project owner)

## Context

MOZA multi-function stalks expose physical controls that hold a position: the turn-signal
lever latches left or right, the light and wiper rotaries sit in a detent. ETS2 models the
same controls as edge-triggered toggles and cycles. The two models disagree, and nothing
reconciles them, producing the project's core pain (see `docs/conceptual/concept-v2.md`,
P1–P5): blinkers that latch on forever, and light/wiper switches that lose steps when rotated
quickly.

Something has to be the source of truth. The alternative to picking one is what exists today:
two independent state machines that drift apart with no correction path.

Constraints:

- SCS telemetry is read-only. Game state can be observed but not written directly; the only
  way to change it is to synthesise input.
- Not every control is stateful. High-beam flash, horn, washer and similar are momentary by
  nature and have no position to be authoritative about.
- ETS2 can cancel the turn signal on its own after a completed turn.

## Options Considered

### Option A: Game state is authoritative; hardware is a set of buttons

Keep today's behaviour and simply remap buttons more carefully.

- **Pros:** Nothing to build beyond a binding table; no telemetry dependency at all.
- **Cons:** Does not solve any of P1–P4. The lever can still say "left" while the game says
  "off" with no mechanism to notice or correct it. Rejected — it is the status quo.

### Option B: Hardware position is authoritative, corrected on stalk movement only (edge-triggered)

The bridge drives the game to match the lever whenever the lever *changes*, and otherwise
leaves game state alone.

- **Pros:** Never fights the game. Cannot oscillate. Desync self-heals on the next stalk move.
- **Cons:** Between moves, the physical lever and the game can disagree with no correction —
  precisely the failure mode P1 describes. Realism is partial. Rejected by the project owner.

### Option C: Hardware position is authoritative, re-asserted continuously

Any divergence between physical position and telemetry-reported game state is corrected
immediately, for as long as it persists.

- **Pros:** Matches a real vehicle exactly — if the lever is left, the blinker is on, full
  stop. Self-healing after game restart, alt-tab, or any missed event. This is the behaviour
  the project exists to deliver.
- **Cons:** Any other actor that mutates the same state will be fought. Specifically, ETS2's
  own blinker auto-cancel will be reverted the instant it fires, producing an infinite
  cancel/re-assert flicker. Requires an exclusivity guarantee to be safe.

## Decision

**Hardware position is authoritative for stateful controls, re-asserted continuously
(Option C)**, because continuous re-assertion is the only rule that actually delivers the
realism the product exists for; the alternatives leave the lever and the game legitimately
disagreeing.

Three constraints make it safe:

1. **Two control classes.** Controls are typed. *Stateful* controls (turn indicators, light
   mode, wipers, cruise control) participate in the reconciliation loop. *Momentary* controls
   (high-beam flash, horn, hazard, washer, retarder, …) are stateless pass-through and never
   touch telemetry. This ADR governs stateful controls only.

2. **Exclusivity, not arbitration.** Rather than teaching the reconciler to arbitrate against
   the game, the game module removes the competing actor: ETS2's blinker auto-cancel is
   disabled and verified at module startup. With the bridge as the only writer, continuous
   re-assertion cannot oscillate. Any write to game configuration requires explicit user
   consent — never a silent edit.

3. **Momentary intent is not a position.** The soft-tap lane-change position springs back to
   centre, so under a naive reading of this ADR it would mean "off" and cancel itself
   instantly. It is therefore modelled as a momentary *command*, not a state: a soft tap fires
   a bridge-owned N-flash sequence (default 3, configurable), phase-locked by counting real
   blinker edges observed in telemetry rather than by an open-loop timer, and cancelled by any
   new stalk movement. ETS2 has no native lane-change action, so this behaviour must be
   synthesised by the bridge.

## Consequences

**Easier:**

- P1 and P4 are solved by construction rather than by special-case handling.
- Recovery is free: on game start, alt-tab return, or bridge restart, re-running the
  comparison re-synchronises everything with no state history required.
- The reconciler is a pure function of (hardware position, telemetry state) — highly testable
  without hardware.

**Harder:**

- The bridge must be the only writer of stateful control state. Any game feature, mod, or
  second input device that mutates the same state will be fought. Each such actor must be
  found and neutralised, as auto-cancel is here.
- Any control the bridge cannot *observe* cannot be reconciled. If SCS telemetry does not
  expose wiper position (open question Q2), wipers cannot honour this ADR and degrade to
  open-loop increments — a weaker guarantee that must be documented as such rather than
  quietly implied.
- If the stalks turn out to report only transition pulses rather than absolute held positions
  (open question Q1), the premise of this ADR is undermined and it must be revisited.

**Follow-up:**

- Spike must answer Q1 (absolute vs pulse reporting), Q2 (wiper observability) and Q3
  (auto-cancel toggleability) before the reconciler is built. Q1 or Q3 answering unfavourably
  requires amending or superseding this ADR.
- Depends on [ADR-0002](ADR-0002-bridge-is-sole-stalk-input-source.md) for the input side of
  the same exclusivity argument.
