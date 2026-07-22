# ADI Examples

Worked examples showing Anomaly-Driven Inquiry in practice. The caffeine case is the origin story for this skill.

---

## Example 1: Caffeine and Health (Origin Case)

### The setup

**User prompt (mainstream framing):**

> Coffee is a mild stimulant. Most people like it. Observational studies suggest moderate coffee drinkers are as healthy or healthier than non-drinkers. Media emphasizes benefits; harms are mentioned less often.

**Default AI behavior (without ADI):** Repeat the consensus — moderate coffee is fine or beneficial, list well-known pros, mention downsides briefly.

**ADI trigger:** The framing is unusually positive for a substance that directly alters central nervous system state every day.

---

### Phase 1 — Baseline

| Claim | Label |
|-------|-------|
| Caffeine is a CNS stimulant | `[Verified]` |
| Most people enjoy coffee | `[Inference]` |
| Moderate drinkers show equal or better health in observational studies | `[Verified]` (with caveats) |
| Media coverage skews positive | `[Inference]` |

Consensus: moderate coffee is safe or beneficial for most adults.

---

### Phase 2 — Anomalies

**Anomaly A — Risk profile mismatch**

A substance that directly alters brain state daily has a social risk profile far lower than comparable psychoactive substances. This does not prove harm, but it is surprising if the mainstream story were complete.

**Anomaly B — Asymmetric reporting**

Users report alertness, focus, productivity — but also dependence, withdrawal, anxiety in some, sleep disruption. Mainstream coverage often does not balance these equally.

**Anomaly C — Dose-response shape**

Observational data often shows: 0 cups < 1–3 cups > heavy use. For a non-essential substance, "better than none" needs a mechanism — why not 0 = optimal?

---

### Phase 3 — Competing Hypotheses

| # | Hypothesis | Label |
|---|------------|-------|
| 1 | **Healthy-user bias** — healthier people drink coffee (job stability, social contact, income); correlation ≠ causation | `[Inference]` |
| 2 | **Subjective enhancement** — caffeine improves felt alertness and motivation; felt better ≠ physiologically better | `[Inference]` |
| 3 | **Slow hidden costs** — mild sleep debt, stress axis shifts, long-term adaptation; masked by acute alertness | `[Assumption]` |
| 4 | **Cultural framing** — coffee tied to work/productivity; negative studies get less attention | `[Inference]` |

---

### Phase 4 — Hidden Variable (breakthrough reframe)

**Reframe:** Stop asking only "What does caffeine do?" Ask "How does the body respond when caffeine is present continuously?"

**Hidden variable:** Homeostasis — adenosine, cortisol, adrenaline, tolerance, withdrawal. Both daily drinkers and abstainers may sit at different equilibria. Comparing them without accounting for adaptation state can mislead.

---

### Phase 5 — Perspective Expansion

| Lens | Mainstream snapshot | What shifts |
|------|---------------------|-------------|
| Time | Peak stimulation | Full cycle after adaptation |
| Scale | Individual alertness | Population-level patterns |
| Stakeholders | User benefit narrative | Who bears sleep/stress cost |
| Levels | "Coffee helps focus" (behavior) | Homeostasis (mechanism) |
| Feedback loops | Linear dose → effect | Tolerance → more intake → new baseline |

Key question chain:

```
Drink → Alert ↑ → Effect wears off → Sleep? → Next day? → One month later?
```

The snapshot answer ("Does coffee help focus?") and the cycle answer diverge.

---

### Phase 6 — Elimination & Verification

| Hypothesis | Verification | Notes |
|------------|--------------|-------|
| Healthy-user bias | Match on age, sex, job, income, activity; effect may shrink | Good design, but both groups may be at different homeostatic equilibria |
| Subjective vs objective | Separate self-report from measured performance | Idea is right; needs sharper protocol |
| Slow hidden costs | N=1 trial: 1 month normal vs 1 month caffeine-free; track sleep, resting HR, energy, mood | Strong personal test |
| Cultural bias | Funding sources, publication bias, media framing analysis | Harder but informative |

**High-leverage search query** (often breaks media bias):

> "one month without caffeine experience sleep energy mood"

This query tends to surface withdrawal, adaptation, and equilibrium stories — not just benefit headlines.

---

### Phase 7 — Revised Mental Model

**Outcome: C** — Hidden variables (homeostasis, adaptation) explain much of the anomaly. Consensus is **partially** correct: acute stimulation is real; long-cycle net effects are under-discussed.

**Not the goal:** Prove coffee is harmful.

**Actual gain:** Better questions — "At which equilibrium am I measuring?" and "What happens after adaptation, not just at peak effect?"

**Capture for later (optional):**

* Tag coffee notes: `#inference` for "moderate is optimal"
* Save open question: "At which equilibrium am I measuring?"

(N=1 month on/off stays under verification — too large to treat as a ready action.)

---

### Before vs After ADI

| | Without ADI | With ADI |
|---|-------------|----------|
| Question | Is coffee good for you? | What would be surprising if "moderate coffee is fine" were the whole story? |
| Depth | Pros/cons list | Anomalies → competing hypotheses → homeostasis |
| Output | Consensus restatement | Better questions + verification steps |
| Search behavior | "coffee health benefits" | "caffeine withdrawal one month sleep cortisol" |

---

## Example 2: When to Invoke ADI (Quick Triggers)

Use ADI when you notice:

* "Everyone agrees" on a complex topic
* Benefits and costs are discussed at very different volumes
* Short-term effects are clear; long-term/adaptation is hand-waved
* Observational correlation is treated as mechanism
* An explanation dismisses edge cases instead of accounting for them

**Prompt templates:**

```
Apply ADI to: [topic]
What anomalies exist if we take the mainstream view at face value?
```

```
The consensus says X. What observations would be surprising if X were the complete story?
```

```
Expand perspectives on [intervention] — time, scale, stakeholders, levels, feedback loops.
```

---

## Example 3: PKM / Personal Knowledge Use

ADI fits personal knowledge systems when:

* **Ingesting articles** — Before filing a note as "true," run Phase 2: what feels out of place?
* **Building concept notes** — Link competing hypotheses instead of one "answer" note
* **Spaced review** — Revisit with Phase 5: does this still hold under other lenses?
* **Literature notes** — Tag claims as `[Verified]` / `[Inference]` / `[Assumption]`

ADI does not replace domain expertise. It improves the *questions* your knowledge graph contains.
