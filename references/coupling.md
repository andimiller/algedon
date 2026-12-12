# Perrow Normal-Accidents Gate

Run after VSM mapping (step 3). Asks: *can a local fix even hold here, or is
the path structurally accident-prone?*

## Charles Perrow — Normal Accidents

Some systems fail *normally* — not from a single bug, but from the
interaction of two properties:

- **Interactive complexity** — failures interact in unexpected ways; not
  linear, not foreseeable by component-level inspection.
- **Tight coupling** — no slack; a failure in one part rapidly affects
  others; no time to recover; processes can't be deferred.

When both are high, accidents are *normal* — expected, not aberrations.
Local fixes (patch this component, add this check) don't hold because the
next accident comes from a *different* unexpected interaction. You end up
patching forever.

## The gate

After step 3 names the failing layer, ask:

1. Is the failing path **interactively complex**? (Failures combine in ways
   no single component owner foresaw? The incident involved ≥2 things
   interacting that "shouldn't" have?)
2. Is it **tightly coupled**? (No slack — a failure propagates fast, no
   buffer, no time to intervene, no ability to defer?)

- **Both high → normal-accident territory.** A local fix won't hold. The
  fix is *architectural*: loosen coupling, add slack/buffer, reduce
  interactive complexity (decouple modules, add isolation, simplify the
  interaction surface). Then revisit the VSM layer fix.
- **One high → borderline.** Address that axis (decouple, or simplify) if
  cheap; local fix may hold if the other axis is low.
- **Both low → local fix is fine.** Proceed with the VSM-layer fix from
  step 3.

## How to loosen (when the gate fails)

- **Reduce tight coupling:** add buffers/queues, add retries with backoff,
  isolate failures (bulkheads, circuit breakers), make processes
  deferable/idempotent, remove time pressure.
- **Reduce interactive complexity:** decouple modules, shrink the
  interaction surface, make interactions explicit and linear where
  possible, isolate failure domains so one failure can't combine with
  another.
- **Add slack:** capacity, time, or redundancy that absorbs a failure
  before it propagates. Slack is not waste; it's the coupling antidote.

## Software example

A microservice mesh where a downstream slowness cascades into a
whole-region outage via timeout-then-retry storms.

- Interactive complexity? Yes — timeout × retry × load balancer ×
  dependency graph interact unexpectedly.
- Tight coupling? Yes — no slack; slowness propagates fast; no
  deferral.
- Gate fails → local fix ("increase the timeout") won't hold.
- Architectural: circuit breakers + bulkheads + retry budgets + shed
  load. *Then* revisit the VSM layer (S2 coordination fix).

## Org example

A team where every release requires sign-off from three other teams, each
of which can block, and a delay in one cascades into everyone missing their
date.

- Interactive complexity? Yes — three sign-offs interact; nobody sees the
  whole chain.
- Tight coupling? Yes — no slack; one block stalls all; no deferral.
- Gate fails → "add a faster sign-off tool" won't hold.
- Architectural: decouple (asynchronous sign-off, default-approve after
  N days), add slack (buffer time in the schedule), shrink the interaction
  surface (fewer required sign-offs).

## When NOT to apply the gate

If the failing path is a single component failing in a foreseeable,
linear way (S1 code bug, no interaction), skip the gate — both axes are
low, a local fix holds.
