# algedon diagnosis — software entrypoint

Run the protocol from `SKILL.md`. Fill this in. Stop early if a later step
is clearly unnecessary.

## 0. Entrypoint

software (code / services / data / infra)

## 1. POSIWID pass

- **Claimed purpose** (from docs / ticket / author):

- **Observed purpose** (from logs / behavior / users — what it actually
  optimizes):

- **Delta** (the real defect surface):

- (if purpose contested) **CATWOE**: C / A / T / W / O / E —

## 2. Variety audit

| Disturbance-variety (inputs / failures / load / edge cases) | Control-variety (handlers / validators / monitors / tests / fallbacks) |
|---|---|

- **Where control < disturbance** (where bugs escape):

- (Conant–Ashby) **Model of the failure**: "system does X, disturbance was
  Y, path under Y is Z." Can you state Z? If not, go read.

- **STAMP/STPA — Unsafe Control Action**: "Controller [did/did not] provide
  [control] when [condition], and that was unsafe because [reason]."

## 3. VSM mapping

- **Failing layer**: S1 / S2 / S3 / S4 / S5
- **Fix class**: code / integration / resource / assumption / goal

- **Perrow gate** — interactive complexity? tight coupling?
  - both high → architectural fix (loosen coupling), then revisit
  - else → proceed with the layer fix

## 4. Algedonic channel check

- **Where do distress signals originate** (exceptions / metrics / alerts)?

- **Do they reach an acting layer** (on-call / pager / owner)?

- **Suppression / normalization / wrong routing / silent failure found**:

- (STAMP) is the missing signal an **absent** control action or a **wrong** one?

## 5. Archetype gate (on the proposed fix)

- "fixes that fail"? (short-term relief → long-term failure) —
- "shifting the burden"? (symptom fix, dependency grows, root starved) —

If yes to either, redesign the fix.

## 6. Leverage check (on the proposed fix)

- **Rank on Meadows' ladder**: parameter / structure / rules / goal / paradigm
- **Rule of thumb**: fix should sit at least as high as the failing layer.

## 7. Synthesis

One paragraph: actual purpose · variety gap (with UCA) · VSM layer (with
Perrow verdict) · algedonic routing. The minimal fix at the root layer, not
the symptom.

## 8. Guardrails (skippable)

- **Observer's blind spot** (what does my model make me not see?):
- **Boundary drawn** — what's outside it that, if included, changes the verdict?
