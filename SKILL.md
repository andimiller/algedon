---
name: algedon
description: "Debug a failing system using systems-thinking techniques — POSIWID, Ashby's requisite variety, Beer's Viable System Model, STAMP/STPA, systems archetypes, and Meadows' leverage points. Use when a bug resists normal symptom-fixing, when fixes don't stick, when the system 'works' but produces wrong outcomes, when a proposed fix might backfire, or when recurring incidents suggest a structural rather than local defect. Two entrypoints: software systems (code/services/infra) and org systems (teams/processes)."
---

# algedon

Debug the system, not the symptom. Cybernetics and systems engineering give
questions that locate the *layer* of a defect before you reach for a fix — so
you stop patching S5 (goal) problems with S1 (code) fixes.

## When to use

Reach for algedon when:
- a bug resists normal symptom-fixing, or the fix didn't stick
- the system "works" but produces wrong outcomes
- incidents recur in the same area
- a proposed fix might backfire (you want to check before applying)
- the failure feels structural, not local

## When NOT to use

Trivial one-line bugs with an obvious cause. A typo doesn't need POSIWID.

## Step 0: pick an entrypoint

The 8-step protocol is shared. What differs is the *objects* each step
operates on. Pick one:

- **software** — the system is code, services, data, infra. POSIWID reads
  logs/behavior; variety counts input vs handler states; VSM maps
  services/modules to S1–S5; the algedonic channel is exceptions/metrics/
  alerts → on-call/pager. Template: `templates/diagnosis-software.md`.
- **org** — the system is a team, process, or organization. POSIWID reads
  outcomes vs stated mission; variety counts demand-types vs process/handoff
  states; VSM maps teams/functions to S1–S5; the algedonic channel is incident
  reports/retros/skip-levels → leadership. Template:
  `templates/diagnosis-org.md`.

If unsure, start with software; most debugging is. Switch entrypoints if
step 1 keeps pointing at people/process rather than code.

## The protocol

Run in order. Stop early when the root layer is found — don't run later steps
to completion if step 3 already names an S5 goal problem.

### Diagnose

1. **POSIWID pass** — write the *claimed* purpose (from docs/ticket/author)
   and the *observed* purpose (from logs/behavior/users). The delta is the
   real defect surface. Ask: what is this behavior optimizing? What feedback
   shaped it? If the purpose itself is contested, run **CATWOE** (see
   `references/posiwid.md`) to fix the worldview before continuing.

2. **Variety audit** — for the failing path, list disturbance-variety (kinds
   of inputs/failures) vs control-variety (handling/monitoring/test states).
   Where control < disturbance, bugs escape. Two fixes: add variety to the
   controller, or constrain the disturbance. Conant–Ashby: confirm the
   fixer models the failure. Then **STAMP/STPA**: name the Unsafe Control
   Action — what control was issued, it was unsafe, and why (see
   `references/variety.md`).

3. **VSM mapping** — assign components to S1–S5, identify the failing layer.
   Each layer maps to a remediation class (see `references/vsm.md`):
   S1 code fix · S2 integration fix · S3 resource fix · S4 assumption fix ·
   S5 goal fix. Then **Perrow gate** (`references/coupling.md`): is the
   failing path tightly coupled + interactively complex? If yes, local fixes
   won't hold — loosen coupling before patching.

4. **Algedonic channel check** — trace where distress signals originate and
   whether they reach an acting layer (exceptions → on-call; incident
   reports → leadership). Find suppression, normalization, wrong routing,
   silent failure. A healthy-looking failing system = swallowed algedonic
   signals. Restore or bypass the channel. STAMP again: is the missing
   signal an absent control action, or a wrong one?

### Verify the fix before applying

5. **Archetype gate** — does the proposed fix match "fixes that fail"
   (short-term relief creates long-term failure) or "shifting the burden"
   (treat symptom, grow dependency, starve root)? If yes, redesign the fix
   (see `references/archetypes.md`).

6. **Leverage check** — rank the proposed intervention on Meadows' ladder
   (parameters → loops → goals). A parameter tweak at a structural
   (loop/goal) problem is low-leverage; prefer the higher point that still
   resolves the root layer from step 3 (see `references/archetypes.md`).

### Conclude

7. **Synthesis** — one paragraph: actual purpose · variety gap (with UCA) ·
   VSM layer (with Perrow verdict) · algedonic routing. State the minimal fix
   at the root layer, not the symptom.

8. **Guardrails** (cheap, skippable) — name the observer's blind spot
   (second-order cybernetics: your model shapes what you see) and the
   system boundary you drew (Churchman: what's outside it, if included,
   would change the verdict?). Skip if the case is unambiguous.

## Output format

End with:
- the **synthesis paragraph** (step 7)
- the **layer verdict**: which VSM layer, which fix class, Perrow pass/fail
- the **fix verdict**: archetype (pass/redesign) + leverage rank

## References (load on demand)

- `references/posiwid.md` — POSIWID framing + CATWOE for contested purpose
- `references/variety.md` — Ashby + Conant-Ashby + STAMP/STPA UCA method
- `references/vsm.md` — S1–S5 detail + fix classes (software + org examples)
- `references/archetypes.md` — fixes-that-fail, shifting-the-burden, Meadows leverage ladder
- `references/coupling.md` — Perrow normal-accidents gate + when to loosen coupling
