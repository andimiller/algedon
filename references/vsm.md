# Viable System Model — S1–S5 + fix classes

Map the system to 5 subsystems. The failing layer tells you the *class* of
fix. The point: stop reaching for a code fix on an S5 problem.

## The five subsystems

- **S1 Operations** — the units that actually do the work.
- **S2 Coordination** — anti-oscillation between S1 units; schedules,
  locks, protocols, contracts, queues that prevent them fighting.
- **S3 Control** — resource bargaining + internal audit; who gets what,
  and the loop that checks S1 is doing what S3 agreed.
- **S4 Intelligence** — scanning the environment; planning; the future;
  what's changing outside that S1–S3 can't see.
- **S5 Policy** — identity; the goal itself; what "the system" is for.

## Failure at each layer → fix class

| Layer | Failure looks like | Fix class |
|---|---|---|
| S1 | a unit does the wrong thing or crashes | **code fix** — the unit's logic |
| S2 | two units race, deadlock, oscillate, disagree on the contract | **integration fix** — the coordination protocol/contract between them |
| S3 | a unit starved, throttled, or invisible to audit; resource mis-allocated | **resource/visibility fix** — add resources or add the audit loop |
| S4 | an assumption about the world went stale; external change ignored | **assumption fix** — update the model of the environment |
| S5 | no code bug; the system is doing the wrong purpose *correctly* | **goal fix** — change what the system is for |

## How to map

For each component/team/service on the failing path, ask: is this doing the
work (S1), coordinating with a peer (S2), allocating/auditing resources (S3),
sensing the outside (S4), or setting the goal (S5)? Most components are S1;
the question is where the *breakdown* sits, which is often one layer up from
where the symptom appears.

Symptoms usually surface at S1 but the cause is one layer up. An S1 unit
"crashing" may be S2 (a peer starves it) or S3 (no resources allocated) or
S4 (input changed shape) or S5 (it was never meant to handle this case).

## Software examples

- **S1**: a worker crashes on a bad record → fix the worker's parsing.
- **S2**: two services both write the same row → fix the locking/contract.
- **S3**: a service OOMs because it got 1/10th the memory budget → fix the
  allocation, and add the audit that should have flagged it.
- **S4**: a parser breaks because the upstream API changed its format → fix
  the assumption (version pin, contract test, schema check).
- **S5**: the alerting system "works" but pages on the wrong things and
  misses the right ones → the paging *policy* is wrong; fix the goal.

## Org examples

- **S1**: a team ships defects → (maybe) fix the team's practice. But
  usually not — see below.
- **S2**: two teams keep colliding on the same codebase → fix the ownership
  boundary / coordination protocol between them.
- **S3**: a team is underwater because headcount wasn't bargained for the
  new scope → fix the resourcing, and the audit loop that missed it.
- **S4**: a team's product stopped fitting the market because nobody scans
  → fix the environmental sensing (roadmap input, customer signal).
- **S5**: "we ship features but the product isn't getting better" → the
  goal ("ship features") is wrong; the goal is what users can now do.

## Perrow gate (run after mapping)

See `references/coupling.md`. If the failing path is tightly coupled and
interactively complex, local fixes won't hold regardless of layer — loosen
coupling first.
