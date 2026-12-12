# POSIWID + CATWOE

## POSIWID

*The Purpose Of a System Is What It Does* (Stafford Beer). Don't debug the
stated intent — debug the observed behavior.

The gap between what the system **claims** to do and what it **observably**
does *is* the defect surface. A "bug" is often the system correctly fulfilling
its actual (not stated) purpose. Fixing code before finding the actual
purpose = fixing the symptom.

### Run it

1. Write the **claimed purpose** — from docs, the ticket, the author, the
   mission statement. Verbatim where possible.
2. Write the **observed purpose** — from logs, behavior, user outcomes,
   measurements. What does the system actually optimize?
3. The **delta** is the real defect surface. Ask:
   - What feedback shaped this behavior?
   - What is being rewarded / selected for?
   - If this system *wanted* to produce the observed behavior, what would it
     look like? (It looks like this. So it does want to.)

### Software example

- Claimed: "rate limiter protects the API from abuse."
- Observed: "legitimate users get throttled; abusers rotate keys and sail
  through."
- Delta: the system optimizes for *count-per-key*, not *abuse*. The actual
  purpose is "cap requests per identity," and abusers have many identities.
- Root: not a tuning bug. The identity model is wrong (S5: the goal was
  mis-specified).

### Org example

- Claimed: "code review improves quality."
- Observed: "reviews approve anything within 2 hours; defects ship anyway."
- Delta: the system optimizes for *throughput of approvals*, not quality.
  The actual purpose is "signal that review happened," gated by time.
- Root: not "reviewers are lazy." The incentive/structure rewards approval
  velocity (S5 goal + S3 control), not defect detection.

## CATWOE (when the purpose is contested)

Use only when step 1's "actual purpose" is ambiguous or disputed — e.g.
different stakeholders name different purposes. From Checkland's Soft
Systems Methodology. Fixing the worldview (W) usually dissolves the dispute.

- **C**ustomers — who is affected / who benefits / who suffers?
- **A**ctors — who actually performs the work?
- **T**ransformation — what input is turned into what output?
- **W**eltanschauung — the worldview that makes this transformation
  meaningful. *This is the decisive one.* Different W ⇒ different "working."
- **O**wners — who could shut it down or change it?
- **E**nvironment — what constraints are taken as given?

Write one line per letter. If two parties disagree on "is it working," they
almost always hold different W. Name both, then pick the one the *owner*
actually holds — that's the system's real purpose.
