---
name: anomaly-driven-inquiry
description: >-
  Investigates explanations when consensus feels too strong or observations remain
  unexplained. Use when a conclusion feels obvious, reporting is asymmetric,
  adaptation or selection bias may be present, or the user wants deeper
  understanding beyond the mainstream answer. Runs a 7-phase workflow: baseline,
  anomalies, competing hypotheses, hidden variables, perspective expansion,
  elimination, revision. For a worked example, see examples.md in this skill folder.
license: MIT
---

# Anomaly-Driven Inquiry (ADI)

## Purpose

Use this skill when:

* A conclusion feels too obvious.
* A consensus appears unusually strong.
* A system behaves differently than expected.
* An explanation leaves important observations unexplained.
* A user asks for deeper understanding rather than the mainstream answer.
* You suspect hidden variables, selection bias, adaptation effects, or framing effects.

The goal is NOT to prove the current explanation wrong.

The goal is to discover whether important explanations are missing.

For a full walkthrough, see [examples.md](examples.md). Extended case study: [EXAMPLES.md](../../EXAMPLES.md) in the repo root.

---

## Core Principle

Do not ask:

"What is the accepted answer?"

Ask:

"What observations would be surprising if the accepted answer were the whole story?"

---

## Output Format

Use this structure unless the user requests another format. Label claims when possible:

* `[Verified]` — supported by cited evidence
* `[Inference]` — reasonable but not confirmed
* `[Assumption]` — plausible, needs testing

```markdown
# ADI: [Topic]

## Phase 1 — Baseline
- Consensus:
- Common explanation:
- Supporting evidence:

## Phase 2 — Anomalies
| ID | Observation | Why it feels out of place |
|----|-------------|---------------------------|
| A  | ...         | ...                       |

## Phase 3 — Competing Hypotheses
### Anomaly A
1. Mainstream: ...
2. Alternative: ...
3. System-level: ...

## Phase 4 — Hidden Variables
- Candidate variables not yet discussed:
- What they would explain:

## Phase 5 — Perspective Expansion
| Lens            | Default framing | What shifts when you zoom out |
|-----------------|-----------------|-------------------------------|
| Time            | ...             | ...                           |
| Scale           | ...             | ...                           |
| Stakeholders    | ...             | ...                           |
| Levels          | ...             | ...                           |
| Feedback loops  | ...             | ...                           |

## Phase 6 — Elimination
| Hypothesis | Attack | Survives? |
|------------|--------|-----------|
| ...        | ...    | Yes/No    |

## Phase 7 — Revised Mental Model
- Outcome: A / B / C / D (see below)
- Better questions to pursue:
- Suggested verification steps (searches, experiments, comparisons):
- Capture for later (optional): note / tag / link / open question — only if worth storing; not a solution
```

---

## ADI Workflow

### Phase 1: Establish Baseline Reality

Summarize:

* Current consensus
* Common explanation
* Main supporting evidence

Do this fairly. Do not attack the consensus. Do not assume it is wrong.

---

### Phase 2: Detect Anomalies

Search for observations that appear inconsistent with expectations.

Look for:

* Missing explanations
* Asymmetric reporting
* Adaptation effects
* Long-term vs short-term differences
* Survivor bias
* Selection bias
* Hidden feedback loops
* Contradictory observations
* Unexplained edge cases

Ask: "What feels slightly out of place?"

Generate a list of anomalies.

---

### Phase 3: Generate Competing Hypotheses

For each anomaly, create multiple explanations. Never stop at the first explanation.

Minimum per anomaly:

* Mainstream explanation
* Alternative explanation
* System-level explanation

Prefer 3–5 competing hypotheses. Avoid emotional attachment to any hypothesis.

---

### Phase 4: Search for Hidden Variables

Ask: "What variable could explain both observations?"

Examples: adaptation, incentives, measurement methods, cultural effects, economic effects, biological regulation, information filtering, time delays.

Look for variables that are not being discussed. Reframe the question when a hidden variable appears — e.g. from "What does X do?" to "How does the system respond when X is present continuously?" (homeostasis, feedback loops).

---

### Phase 5: Perspective Expansion

Zoom out beyond the default framing. Examine the topic through multiple lenses:

* **Time** — immediate through long-term; what happens after adaptation or equilibrium? (One lens, not the only one.)
* **Scale** — individual, group, population, system; does the explanation hold at each scale?
* **Stakeholders** — who benefits, who bears cost, whose perspective is missing from the consensus?
* **Levels** — mechanism, behavior, institution, culture; is the explanation mixing levels?
* **Feedback loops** — reinforcing or balancing dynamics; second-order effects

Ask what the picture looks like when you shift each lens — not only "what happens later?"

Example (time lens only): Drink → alert → wear off → sleep → next day. Other lenses may matter more for a given topic.

---

### Phase 6: Hypothesis Elimination

Attempt to destroy each hypothesis. Do not search only for confirming evidence.

Actively seek: contradictory evidence, counterexamples, failed predictions, missing mechanisms.

Propose concrete verification steps:

* Comparative designs (matched groups, controls)
* Subjective vs objective measures separated
* Personal experiments (N=1) when appropriate
* Targeted searches for disconfirming evidence

A hypothesis that survives attacks becomes stronger.

When comparing groups that may both be in adapted equilibrium, ask whether the comparison is fair at the same regulatory state.

---

### Phase 7: Mental Model Revision

Update the mental model. Possible outcomes:

A. Consensus remains strongest.
B. Consensus is partially correct.
C. Hidden variables explain most observations.
D. A new explanation becomes more plausible.

All outcomes are acceptable.

End on **better questions** and **verification steps** — do not rush into solutions.

**Capture for later (optional):** If the inquiry produced a reframed question, tagged claim, anomaly, or open hypothesis worth keeping in a note system, list 1–2 capture items under Phase 7 (reframe note title, tag `[Verified]` / `[Inference]` / `[Assumption]`, link related notes, flag an assumption). This is storage, not a fix. Omit when there is nothing worth capturing. Large next steps (multi-week study, redesign, costly trial) belong only under verification or open questions — never framed as ready-to-apply solutions.

---

## Warning Signs

Be cautious when:

* Everyone agrees.
* Nobody asks follow-up questions.
* Benefits are discussed far more than costs (or vice versa).
* Explanations rely on authority instead of mechanisms.
* Important observations are dismissed rather than explained.

These are signals to investigate, not proof of error.

---

## Success Criteria

A successful inquiry does NOT prove a theory.

A successful inquiry produces:

* Better questions
* Better mental models
* Better predictions
* Better understanding of uncertainty

The output should make reality more explainable than before.

---

## Guiding Question

"What observation would make me suspect that my current mental model is incomplete?"
