# Anomaly-Driven Inquiry (ADI)

A Cursor Agent Skill for structured critical inquiry — detect what feels "off," generate competing hypotheses, find hidden variables, and revise mental models without defaulting to contrarianism.

English | [Tiếng Việt](./README.vi.md)

## The Problem

LLMs often:

* Restate mainstream consensus when asked casually
* Answer snapshot questions ("Does X help?") while ignoring cycles (adaptation, equilibrium, withdrawal)
* Present correlation as if it were mechanism
* Under-explore hidden variables until explicitly pushed

From a real case study ([see EXAMPLES.md](./EXAMPLES.md)): asking about coffee produced a conventional answer. The same AI model, guided to look for anomalies and homeostasis, surfaced adenosine, cortisol, tolerance, and withdrawal — a fundamentally richer mental model.

ADI codifies that shift into a repeatable 7-phase workflow.

## The Solution

| Phase | What it does |
|-------|----------------|
| 1. Baseline | State consensus fairly — don't attack it |
| 2. Anomalies | Find observations that don't fit expectations |
| 3. Competing hypotheses | 3–5 explanations per anomaly |
| 4. Hidden variables | Reframe (e.g. homeostasis, incentives, selection bias) |
| 5. Perspective expansion | Time, scale, stakeholders, levels, feedback loops |
| 6. Elimination | Try to destroy each hypothesis; propose verification |
| 7. Revision | Update mental model — consensus may still win |

**Core question:** *"What observations would be surprising if the accepted answer were the whole story?"*

**Not the goal:** Prove the consensus wrong.

**The goal:** Discover whether important explanations are missing.

## Who Is This For?

* **Research & learning** — literature review, hypothesis generation, epistemic labeling
* **Critical consumption** — news, health claims, productivity advice, policy arguments
* **Personal knowledge systems (PKM)** — better questions in your notes, not just better answers
* **AI users** — when you want depth beyond the "safe mainstream" reply

Pairs well with coding-behavior skills like [karpathy-guidelines](https://github.com/multica-ai/andrej-karpathy-skills) — one shapes *how to code*, ADI shapes *how to inquire*.

## Install

### Option A: Personal Cursor Skill (recommended)

```bash
git clone https://github.com/YOUR_USERNAME/anomaly-driven-inquiry-skill.git
cp -r anomaly-driven-inquiry-skill/skills/anomaly-driven-inquiry ~/.cursor/skills/
```

On Windows (PowerShell):

```powershell
git clone https://github.com/YOUR_USERNAME/anomaly-driven-inquiry-skill.git
Copy-Item -Recurse anomaly-driven-inquiry-skill\skills\anomaly-driven-inquiry $env:USERPROFILE\.cursor\skills\
```

Restart Cursor or start a new agent session. The skill is discovered via its `description` in frontmatter.

### Option B: Project Skill

Copy `skills/anomaly-driven-inquiry/` into your project's `.cursor/skills/` directory to share with collaborators.

### Option C: Raw file

```bash
curl -o SKILL.md https://raw.githubusercontent.com/YOUR_USERNAME/anomaly-driven-inquiry-skill/main/skills/anomaly-driven-inquiry/SKILL.md
```

Place it in your skills directory following [Cursor skill layout](https://cursor.com/docs).

See [CURSOR.md](./CURSOR.md) for more setup options.

## Usage

Invoke explicitly when you want structured inquiry:

```
Apply ADI to the claim that [X].
```

```
The consensus says [Y]. What anomalies exist if we take that at face value?
```

```
Expand perspectives on [intervention] — time, scale, stakeholders, levels, feedback loops.
```

The agent should follow the output format in the skill (baseline → anomalies → hypotheses → … → revised mental model).

## Origin

This skill emerged from a conversation comparing AI and human "intuition" — using caffeine as a test case. The user noticed that default AI answers followed the crowd, but a structured 3-step process (anomalies → hypotheses → hidden patterns) — later expanded to 7 phases — produced homeostasis, cortisol, and withdrawal as the missing frame.

Full walkthrough: [EXAMPLES.md](./EXAMPLES.md)

## Repository Layout

```
anomaly-driven-inquiry-skill/
├── README.md
├── README.vi.md
├── EXAMPLES.md
├── CURSOR.md
├── LICENSE
└── skills/
    └── anomaly-driven-inquiry/
        └── SKILL.md
```

## How to Know It's Working

* Responses include **anomalies**, not just pros/cons
* Multiple **competing hypotheses** appear before a conclusion
* **Perspective expansion** across time, scale, stakeholders, levels, and feedback loops
* Claims are labeled `[Verified]` / `[Inference]` / `[Assumption]` when possible
* Output ends with **better questions** and **verification steps**, not a single "gotcha" verdict

## License

MIT — see [LICENSE](./LICENSE).
