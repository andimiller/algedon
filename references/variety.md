# Requisite Variety + STAMP/STPA

## Ashby's Law of Requisite Variety

*Only variety can destroy variety.* A controller must have at least as many
states as the disturbances it faces. Where control-variety < disturbance-
variety, bugs escape detection and fixes don't hold.

### Run the variety audit

For the failing path, list two columns:

| Disturbance-variety (what the world throws) | Control-variety (what the system can do) |
|---|---|
| input types, failure modes, edge cases, load patterns, user intents | handlers, validators, monitors, tests, retries, fallbacks, alarms |

Count (roughly — order of magnitude, not exact). Where the left column has
kinds the right column has no answer, that's where bugs escape.

### Two fixes (pick the cheaper)

1. **Add variety to the controller** — more handlers, more test cases, more
   monitored states, a fallback path.
2. **Constrain the disturbance** — narrow the input contract, reject
   early, shed load, rate-limit, reduce the surface.

### Conant–Ashby (the corollary)

*Every good regulator of a system must be a model of that system.* The
fixer must model the failure. If your mental model of the failing path
doesn't include the disturbance that broke it, your fix is a guess. Before
proposing a fix, state the model: "the system does X, the disturbance was Y,
the path under Y is Z." If you can't state Z, you don't have the model yet —
go read until you can.

## STAMP / STPA (Leveson)

Treats incidents as **control failures**, not event chains. Extends
"not enough variety" into "this specific control action failed for this
reason."

### Unsafe Control Action (UCA)

A control action is unsafe when (all four hold):

1. **given** the controller issues control (or withholds it),
2. **that control** is *provided* or *not provided*,
3. **for a particular** process state / condition,
4. **and it is unsafe** — leads to a hazardous state.

Form: *"Controller [did/did not] provide [control] when [condition], and
that was unsafe because [reason]."* The *reason* is the root.

### Run it after the variety audit

The variety audit tells you *where* variety is missing. STPA tells you
*which* control action, *when*, and *why*. Turn the variety gap into a UCA:

- Variety gap: "no handler for input type X." → UCA: "the validator did not
  reject X when X arrived, and that was unsafe because downstream assumes X
  is sanitized."
- Variety gap: "no alarm for latency > 5s." → UCA: "the monitor did not
  raise when latency exceeded 5s, and that was unsafe because on-call never
  learned the SLO breach."

### Why it pairs with the algedonic check (step 4)

A missing signal is a control action that was *not provided*. The algedonic
channel check asks "did the signal reach an acting layer?" STPA asks "was
there a control action to *raise* at all, and was it the right one?"
