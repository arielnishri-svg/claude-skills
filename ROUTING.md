# Skill usage map

Which skill to run, by intent. Start at "what are you doing", follow your branch.

The diagram below is interactive inside Claude (tap any skill for its description). On GitHub it renders static — use the table underneath as the reference.

<p align="center">
<img src="./routing-map.svg" alt="Skill usage map: routing all 32 skills by intent" width="680">
</p>

## How to use

Find what you're doing in the map, then run that skill's slash command (listed in the tables below). Where a panel names an order or a chain, follow it — e.g. run `request-validator` before work and `sparring-partner` after, or use `style-enforcer-pipeline` to run the three writing skills in one pass. Not sure which branch you're in? Run `/dispatch` and it routes you.

## By intent

### Deciding / exploring — no draft yet

| Skill | Invoke | When |
|-------|--------|------|
| clarifying-questions | `/clarifying-questions` | Request is ambiguous, lock scope to 95% before work |
| decision-toolkit | `/decision-toolkit` | Weighing options, need a tradeoff framework |
| llm-council | `council this` | High-stakes decision — 5 advisors + peer review + chairman synthesis |
| anti-sycophancy | `/anti-syc` | Rewrite a validation-seeking question before answering |
| office-hours | `office hours` | New product or feature idea, interrogate it before any plan or code |
| plan-ceo-review | `ceo review` | A plan exists, decide whether to expand, hold or cut its scope |

Typical flow: clarifying-questions → decision-toolkit or llm-council (use the council when the cost of a wrong call is high), with anti-sycophancy upstream on the question itself. For a new product idea, office-hours first then plan-ceo-review on the resulting plan.

### Reviewing / auditing — have a draft or output

| Skill | Invoke | When |
|-------|--------|------|
| request-validator | `/validate` | Before work — does planned output match the request |
| blind-spot-audit | `/blind-spot` | After a multi-item edit — checks that were never in scope |
| task-audit | `/task-audit` | After a task — did I finish every assigned item |
| sparring-partner | `/sparring-partner` | Attack the argument; `/stress-test` mode for two-pass adversarial |
| qa-expert | natural language | QA strategy, test coverage plans, quality gates, bug templates |
| handover-review | `/handover-review` | Before shipping, adversarial self-audit of your own latest work |
| investigate | `investigate` | Something is broken and you don't know why, root cause before any fix |

Order: request-validator before work, blind-spot-audit (cheap, structural) then sparring-partner (deep, semantic) after. task-audit answers "did I finish"; blind-spot-audit answers "what was never in scope". qa-expert is for when the output is code or a testable system. handover-review is the last pass before anything ships. investigate is for failures, not drafts.

### Creating / writing — producing new output

| Skill | Invoke | When |
|-------|--------|------|
| style-enforcer-pipeline | `/style-enforcer-pipeline` | All three below in one pass — run before publishing |
| humanizer | `/humanizer` | Strip AI writing patterns |
| fact-checker | `/fact-checker` | Verify claims, flag misinformation |
| summarize-doc | `/summarize-doc` | Compress a heavy document to 20-30% |
| earnings-analysis | `/earnings-analysis` | Equity research earnings update report |

style-enforcer-pipeline = humanizer + fact-checker chained with style enforcement.

### Prompting

| Skill | Invoke | When |
|-------|--------|------|
| prompt-master | `/prompt-master` | Build a production prompt |
| prompt-principles | `/prompt-principles` | Learn why a prompt underperforms (teach, not build) |

### Frontend / design

| Skill | Invoke | When |
|-------|--------|------|
| frontend-design | natural language | UI, components, pages |
| frontend-slides | `/frontend-slides` | HTML presentations / PPTX conversion |
| graphify | natural language | Any input → interactive knowledge graph → HTML + JSON |
| website-creative-direction | natural language | Whole website from creative direction to launch audit, staged with go-aheads |

### Workflow / continuity / discovery

| Skill | Invoke | When |
|-------|--------|------|
| product-launch | `/product-launch` | Full go-to-market plan |
| handoff | `/handoff` | Resume work in a fresh chat with no context loss |
| context-audit | `/context-audit` | Token waste and bloat in your Claude Code setup |
| usage-local-api | natural language | Check current Claude session / weekly / Opus quota |
| retro | `retro` | End of week or sprint, review what shipped and what to change |
| caveman-cowork | `/caveman-cowork` | Switch to compressed output to save tokens |
| find-skills | `/find-skills` | Discover and install skills you don't have yet |
| dispatcher | `/dispatch` | Routes any request above when you're not sure which to run |

---

32 skills. Private skills excluded.
