# Systems Archetypes + Meadows Leverage Points

Two checks on the *proposed fix*, not the bug. Run before applying.

## Systems archetypes (Senge)

Named anti-patterns in causal loops. Two are *literally* debugging
anti-patterns. If your proposed fix matches either, redesign it.

### Fixes that fail

A short-term fix relieves the symptom now but creates a long-term failure
later (often via a delayed reinforcing loop).

```
fix ──► symptom relieved ──► ... delay ... ──► unintended consequence ──► symptom returns (worse)
```

**Signs you're in it:** the fix worked last time, and the time before, and
the time before that, and each time it works for a shorter window.

**Debugging shape:**
- add a retry → masks the upstream error → upstream error grows → more
  retries → more load → more upstream errors.
- add a cache → stale data serves a path → staleness grows → correctness
  drifts → "bug" reported that's really the cache.
- add a manual workaround → the team stops feeling the pain → the root
  never gets fixed → workaround becomes permanent load.

**Redesign:** make the fix also fix the *loop*, not just the symptom. Add
the counter-measure to the unintended consequence (e.g. retry budget + an
alarm that fires when retries grow, forcing the upstream fix).

### Shifting the burden

A symptomatic fix relieves pressure, a dependency on it grows, and the
fundamental fix is starved.

```
symptom ──► symptomatic fix ──► relief ──► less pressure to do fundamental fix
                      └──► (dependency grows) ───┘
fundamental fix atrophies; symptom returns; you need more of the symptomatic fix
```

**Signs you're in it:** the fix is "just restart it" / "just re-run the
job" / "just add another person to the queue" / "just add a manual check."
It works, so nobody invests in the root.

**Debugging shape:**
- restart-on-crash → masks the memory leak → leak never diagnosed → crashes
  get more frequent → restarts get more frequent.
- add a person to clear the backlog → backlog clears a bit → no pressure to
  fix the broken intake process → intake keeps generating backlog.
- add a manual review step → catches the defect → no pressure to fix the
  upstream that produces defects → defects keep coming, review grows.

**Redesign:** time-box the symptomatic fix (it expires), and dedicate
capacity to the fundamental fix *now*, while the symptom is suppressed. If
you can't name who fixes the root and by when, you're shifting the burden.

### Other archetypes (name, don't build in)

- **Drifting goals** — goal erodes to match performance. Watch for in S5.
- **Escalation** — two loops each reacting to the other. Watch for in S2.
- **Success to the successful** — resource flows to the winner, starving
  the alternative. Watch for in S3.
- **Tragedy of the commons** — shared resource overused. Watch for in S3.
- **Growth and underinvestment** — growth outpaces capacity because
  investment lags. Watch for in S3/S4.

## Meadows' leverage points (rank your fix)

12 intervention points, from **lowest** to **highest** leverage. A
low-leverage fix on a high-leverage problem is effort that won't hold.

12 (low) → 1 (high): parameters · buffers · stock-and-flow structures ·
delays · balancing loops · reinforcing loops · information flows · rules ·
self-organization · goals · paradigms · transcending paradigms.

You don't need the full list memorized. You need the *direction*:

- **Parameters (12–10)** — numbers, thresholds, limits. Tuning a timeout,
  raising a limit, changing a quota. Easiest, weakest.
- **Structure (9–7)** — loops, delays, information flows. Adding a feedback
  loop, changing who sees what, fixing a delay. Medium.
- **Rules & self-organization (6–5)** — who can do what, what can emerge.
  Changing ownership, decision rights, who can spin up a team. High.
- **Goals (4–3)** — what the system optimizes. Changing the objective.
  Highest *practical* leverage.
- **Paradigm (2–1)** — what the system *is*, in the minds of its designers.
  Transcendent; rare in debugging.

### Run the leverage check

After VSM names the layer (step 3), rank the proposed fix on this ladder.
If the failing layer is S5 (goal) and the fix is a parameter tweak (12),
the fix is low-leverage on a high-leverage problem — it won't hold. Prefer
the highest point that still resolves the root layer.

Rule of thumb: **the fix should sit at least as high as the failing layer.**
S1 failure → parameters/structure is fine. S5 failure → goal-level fix,
not a parameter.
