# Using ADI with Cursor

This repository ships a reusable **Agent Skill** for Cursor. Unlike always-on coding rules, ADI is best invoked when you want structured inquiry — not on every keystroke.

## Recommended: Personal Skill

1. Clone or copy this repo.
2. Copy `skills/anomaly-driven-inquiry/` to your personal skills directory:

   | OS | Path |
   |----|------|
   | macOS / Linux | `~/.cursor/skills/anomaly-driven-inquiry/` |
   | Windows | `%USERPROFILE%\.cursor\skills\anomaly-driven-inquiry\` |

3. Ensure the folder contains `SKILL.md` with YAML frontmatter.
4. Start a new agent chat. Cursor discovers skills via the `description` field.

The agent applies ADI when:

* You explicitly ask ("Apply ADI to…")
* Your question matches triggers in the description (strong consensus, unexplained observations, deeper understanding)

## Project Skill (share with a team)

Copy `skills/anomaly-driven-inquiry/` into:

```
your-project/.cursor/skills/anomaly-driven-inquiry/SKILL.md
```

Anyone who opens the project gets the skill.

## Optional: User Rule (lighter touch)

If you prefer a short reminder without the full skill, add to **Cursor Settings → Rules**:

```markdown
When I ask for deeper understanding or question a strong consensus,
follow the Anomaly-Driven Inquiry workflow: baseline → anomalies →
competing hypotheses → hidden variables → perspective expansion → elimination → revision.
Do not aim to disprove consensus; aim to find missing explanations.
```

For the full output template and examples, use the skill instead.

## Pairing with Other Skills

| Skill | Role |
|-------|------|
| [karpathy-guidelines](https://github.com/multica-ai/andrej-karpathy-skills) | Surgical coding, simplicity, verifiable goals |
| **anomaly-driven-inquiry** | Critical inquiry, hidden variables, perspective expansion |
| Your PKM / note rules | Where to store ADI outputs in your knowledge base |

ADI complements coding guidelines — it does not replace them.

## PKM Integration Tips

When building a personal knowledge system:

1. **Capture anomalies** as atomic notes — "Coffee anomaly: dose-response is U-shaped"
2. **Link hypotheses** instead of collapsing to one "truth" note
3. **Tag epistemic status** — `#verified`, `#inference`, `#assumption`
4. **Schedule review** — revisit with Phase 5 (other lenses: time, scale, stakeholders) after weeks/months
5. **Store verification queries** — e.g. "one month caffeine-free sleep energy"

ADI improves the *question layer* of your graph; you still need sources and time to validate.

## Files to Keep in Sync

If you edit the workflow, update:

* `skills/anomaly-driven-inquiry/SKILL.md` — source of truth for the agent
* `EXAMPLES.md` — worked examples (especially if you add new case studies)
* `README.md` / `README.vi.md` — install and positioning

## Verify It Works

Ask in a new agent session:

```
Apply ADI to: moderate coffee consumption is healthy.
```

You should see phased output with anomalies, competing hypotheses, time-horizon expansion, and verification steps — not a standard pros/cons list.

See [EXAMPLES.md](./EXAMPLES.md) for the expected depth on the caffeine case.
