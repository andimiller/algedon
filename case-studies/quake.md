# Quake cheats: an algedon analysis

Analysis of [The Quake Cheats](http://www.catb.org/~esr/writings/quake-cheats.html) by Eric S. Raymond (1999).

Ran the protocol on the essay. Two systems are in the text, so both get the pass: Quake's trust architecture (primary, software entrypoint) and the essay itself (second-order, and the juicier finding).

## Diagnose

**1. POSIWID.** *Claimed purpose:* "server and client together present a fair, consistent world to human players." *Observed purpose:* the protocol optimizes exactly one quantity — update rate. The anticipatory cache exists "in order to hold down the number of updates of the Quake world." Fairness is not a constraint anywhere in the design; it's an unstated assumption that holds only while nobody misbehaves. The delta: no control action was ever built to enforce honesty, because honesty was never a goal. Cheating is this system succeeding at its real purpose, not failing.

*Second order, on the essay:* claimed purpose is "the lessons of the Quake case for e-commerce." Observed purpose is "closed source is not a security strategy." ESR is honest about the shift in the post-postscript ("it's not really about Quake at all") — which is fine, but it demotes the case from derivation to illustration, and lesson (d) is derived as if it were the former.

*Purpose is contested → CATWOE.* W1: the client program is ours, so security means controlling what runs on it (Carmack's verifier). W2: the client machine belongs to the adversary, so security means not depending on it (the cryptographers). The owner — the server operator — **cannot hold W1**, because W1's actuator is in someone else's house. That dissolves the open-vs-closed dispute without a moral claim: it's a fact about who controls the execution path.

**2. Variety audit.** Trust path:

| Disturbance | Control |
|---|---|
| patched client binary | server owns ammo/health (works) |
| proxy/scanner between client & server | checksum launcher at startup |
| driver/GPU hacks (transparent walls, gamma) | re-checksum at random intervals |
| aim bots (ms-level timing) | crypto channel (transit only) |
| simulated "correct" responses | — |
| ptrace, debugger, disassembler | — |
| play statistically indistinguishable from skill | — |

Control is near zero on two axes: *information disclosure* (server hands the client truth it asks to be hidden) and *action authority* (server takes ms-timed commands as human). The one real S1 control — the server owning health and ammo — is the only place variety was added, and it holds. Conant–Ashby: ESR's model of the failure includes the adversary with source and the hostile execution path; Carmack's verifier model does not, so the verifier is a regulator that doesn't model the system it regulates.

**STAMP/STPA — unsafe control actions:**
- **UCA-1:** The server *provided* anticipatory world state *when* line-of-sight had not been earned, and that was unsafe because the "hide it" command is issued to the attacker's own machine — a control action with no actuator authority.
- **UCA-2:** The launcher *provided* an "approved binary" assertion *when* it had only checked at startup, unsafe because its scope in time is narrower than the hazard's window (ptrace, patched verifier — ESR's own postscript).
- **UCA-3:** The server *did not provide* any check on command timing, unsafe because human-vs-bot is distinguishable only by statistics it never computes.
- **UCA-4 (essay):** The essay *did not provide* the caveat that closed-source aim-bots already existed, unsafe for its own argument — a one-day refutation, repaired in the postscript.

**3. VSM.**
S1 game simulation — correct, and ESR notes it. S2 the client/server protocol contract — *failing*: the two S1s must agree about what each may compute, and the contract has no verification, only an agreement. S3 the verifier — exists on paper, but audits a process it has no authority over. S4 closed source as an assumption that the world is closed — already false in 1999 (proxies predated the source release); no sensing caught it. **S5 fairness was never a policy.** That's the root: there is no lever for it because it was never a goal.

**Perrow gate — fails.** Interactive complexity: bandwidth × latency × update rate × visibility interact; the cheat *is* the interaction, nobody owning any single part would foresee transparent-wall drivers compounding anticipatory caching. Tight coupling: information is write-once with no recall — the most coupled possible case, no buffer, no time to intervene. So local fixes cannot hold, and ESR shows that himself: encrypt the anticipatory data and release the key later, and "later" is not un-sending, because the key lands on the same hostile machine. That's the gate explaining *why* the camouflage fails, one step past the usual "assume the player knows."

**4. Algedonic channel.** In-game, distress is generated (a player is shot through a wall) and goes nowhere: the server never measures "was that shot humanly possible," so the signal never reaches an acting layer. Silent failure, normalized as "there are cheaters, whatever." The channel that *did* work is social: .plan file → Slashdot → essay → postscript, one day, and the design changed. The game has no algedonic channel; the community does. That is the strongest and least-claimed argument in the piece — open source is an algedonic channel installed in the development loop, which routes attacker-generated distress signals (published exploits) to designers *before* shipping. Sharper than "keeps designers honest," and testable.

## Verify the fix

**5. Archetype gate.** Carmack's launcher is **fixes-that-fail** *and* **shifting-the-burden**: cost raised, loop untouched, symptom returns (postscript proves it), dependency on the verifier grows, minimum-disclosure fix stays starved. Redesign: pair any attestation with removing the disclosure it protects. ESR's own remedy — open source from day one, so the design never depends on millisecond timing — matches neither archetype and is structural. His threat-monitoring proposal is an **escalation** loop, which he names himself ("skilled human players eventually getting identified as subtle bots") and correctly demotes.

**6. Leverage.** (a) never trust a client → rule, ~6. (b) no security-for-performance trades → goal, 4. (c) minimum disclosure → information flow, 8, with monitoring as a balancing loop, 5. (d) "only open source forces provably secure methods" → paradigm, 2. The essay climbs to rung 2 and hangs its policy recommendation there, while its actual demonstrated mechanism sits at rung 8. (d) is also unfalsifiable as written ("provably secure against all possible attacks"), so the highest-leverage claim is the least checkable one.

## Synthesis

Fairness was never a goal (S5), so the protocol was free to optimize packet rate, which coupled an unrecoverable secret to every client (Perrow fail, both axes). Cheating is that design working; the correct S1 — server-owned health and ammo — proves the difference between a control that has authority and one that doesn't. Every client-side remedy (checksum, re-checksum, crypto channel) is a speed bump on a loop it cannot close, which is why the postscript refuted three of the essay's four fixes within a day. The lesson that survives is at S2/S5, not S1: don't ship a secret you can't un-ship, and treat client honesty as unavailable rather than assumed. The essay's own algedonic channel — Slashdot to postscript — is the strongest evidence in it, and it argues for open source as *sensing*, not as shipped-security quality.

**Layer verdict:** root at S5 (fairness unspecified as policy) expressed through S2 (unverifiable contract), with S4 evidence (stale closed-world assumption). Fix class: goal + integration fix — specify "no client holds unearned truth" as a design constraint. Perrow: **fail**, so no local fix holds; architectural (minimum disclosure) before anything else.

**Fix verdict:** Carmack's launcher = fixes-that-fail + shifting-the-burden → redesign. ESR's minimal-disclosure/open-design remedy → pass, rung ~8 (structure), correctly placed. Lesson (d) as stated → paradigm rung 2, unfalsifiable, and not derived from the case.

**Guardrails.** Blind spot: a cybernetics toolkit selects for trust-boundary-and-feedback stories and reads a 1999 essay from 2026. Boundary: excluded, and it would change the verdict — (i) the *player's* purpose, since cheating has its own demand curve; (ii) the industry's actual answer: kernel-level attestation (Vanguard, EAC, BattlEye), i.e. Carmack's launcher pushed into ring 0. It works against most cheaters by taking the execution path rather than conceding it, at a growing privacy and stability price. So "there's no getting around the fact that the execution path is the user's" got *fought*, not accepted — which is the archetype gate being paid for, repeatedly, rather than escaped.

Skipped: no fact-checking of ESR's claims against the 1999 Slashdot threads; the anti-cheat update rests on general knowledge, not sources. Risk: the 2026 paragraph is the one place I'm asserting outside the text.
