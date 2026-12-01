# Skill usage map

Which skill to run, by intent. Pick the box that matches what you are doing, then start the skill.

<p align="center">
<a href="https://arielnishri-svg.github.io/claude-skills/"><img src="./routing-map.svg" alt="Skill usage map: 35 skills grouped by intent. Click for the interactive version" width="760"></a><br><sub>Click the map to open the interactive version with skill cards.</sub>
</p>

For the interactive version, open the [live map](https://arielnishri-svg.github.io/claude-skills/) or read the one-page [skill guide](https://arielnishri-svg.github.io/claude-skills/which-skill.html). Boxes start closed: click one to open its skills (press `E` to open or close all), then click a skill for its passport card (how to start it, when to use it, what it does and what it pairs with). Hover a skill to draw lines to the skills it pairs with. Drag to pan, pinch or Ctrl+scroll to zoom, export PNG or SVG, switch light and dark theme or take the guided tour. Keys: `/` filter, `+` `-` zoom, `0` fit, `T` theme, `Esc` close.

## How to use

Find what you are doing, then run the skill with the command in the tables below. Where a box names an order or a chain, follow it. Run `request-validator` before work and `sparring-partner` after. Alternatively, use `style-enforcer-pipeline` to run the writing checks in one pass. Not sure which box you are in? Run `/dispatch` and it routes you.

Skills marked "external" are on the map because they fit the flow while they live in other repos. Install them with [find-skills](./find-skills/SKILL.md) or `npx skills add`.

## By intent

### Deciding or exploring (no draft yet)

| Skill | Invoke | When |
|-------|--------|------|
| [clarifying-questions](./clarifying-questions/SKILL.md) | `/clarifying-questions` | The ask is vague, lock scope to 95% before work |
| [llm-council](./llm-council/SKILL.md) | `council this` | High-stakes call: 5 advisors, peer review and a chairman verdict |
| [office-hours](./office-hours/SKILL.md) | `office hours` | New product or feature idea, interrogate it before any plan or code |
| [plan-ceo-review](./plan-ceo-review/SKILL.md) | `ceo review` | A plan exists, decide whether to expand, hold or cut its scope |

Typical flow: clarifying-questions first, then llm-council when the cost of a wrong call is high. For a new product idea, run office-hours and then plan-ceo-review on the resulting plan.

### Reviewing or auditing (a draft or output exists)

| Skill | Invoke | When |
|-------|--------|------|
| [request-validator](./request-validator/SKILL.md) | `/validate` | Before work, check the planned output matches the request |
| [blind-spot-audit](./blind-spot-audit/SKILL.md) | `/blind-spot` | After a multi-item edit, find the checks nobody assigned |
| [task-audit](./task-audit/SKILL.md) | `/task-audit` | After a task, prove every item was done |
| [sparring-partner](./sparring-partner/SKILL.md) | `/sparring-partner` | Attack the argument (`/stress-test` for a two-pass version) |
| [qa-expert](./qa-expert/SKILL.md) | ask in words | Test strategy, coverage plans and quality gates |
| [handover-review](./handover-review/SKILL.md) | `/handover-review` | Last adversarial self-review before anything ships |
| [investigate](./investigate/SKILL.md) | `investigate` | Something is broken and the cause is unknown |

Order: request-validator before work, blind-spot-audit (cheap, structural) then sparring-partner (deep, semantic) after. task-audit answers "did I finish" while blind-spot-audit answers "what was never in scope". investigate is for failures, not drafts.

### Writing and prompts

| Skill | Invoke | When |
|-------|--------|------|
| [style-enforcer-pipeline](./style-enforcer-pipeline/SKILL.md) | `/style-enforcer-pipeline` | Style, humanising and fact-checking in one pass before publishing |
| [humanizer](./humanizer/SKILL.md) | `/humanizer` | Strip AI writing patterns |
| [fact-checker](./fact-checker/SKILL.md) | `/fact-checker` | Verify claims and flag misinformation |
| [summarize-doc](./summarize-doc/SKILL.md) | `/summarize-doc` | Compress a long document to 20 to 30% |
| [prompt-master](./prompt-master/SKILL.md) | `/prompt-master` | Build a paste-ready prompt for any AI tool |

### Design, build and media

| Skill | Invoke | When |
|-------|--------|------|
| [website-creative-direction](./website-creative-direction/SKILL.md) | ask in words | A whole website, staged from creative direction to launch audit |
| [frontend-slides](./frontend-slides/SKILL.md) | `/frontend-slides` | HTML presentations or PPTX conversion |
| [graphify](./graphify/SKILL.md) | ask in words | Any input to an interactive knowledge graph |
| impeccable (external) | ask in words | Design, critique or polish any interface |
| ui-ux-pro-max (external) | ask in words | UI patterns, palettes, font pairings and stacks |
| design (external) | ask in words | Brand, logo, banners, icons and social images |
| emil-design-eng (external) | ask in words | Interaction polish and animation details |
| seo-audit (external) | ask in words | A page will not rank or traffic dropped |
| ffmpeg-skill (external) | ask in words | Edit video and audio locally |
| archify (external) | `/archify` | Architecture, flow and data diagrams as HTML |

### Context and setup

| Skill | Invoke | When |
|-------|--------|------|
| [handoff](./handoff/SKILL.md) | `/handoff` | Resume work in a fresh chat with no context lost |
| [context-audit](./context-audit/SKILL.md) | `/context-audit` | Token waste and bloat in your Claude Code setup |
| [usage-local-api](./usage-local-api/SKILL.md) | ask in words | Check current session, weekly and Opus quota |
| [caveman-cowork](./caveman-cowork/SKILL.md) | `/caveman-cowork` | Compressed output to save tokens |
| [detox](./detox/SKILL.md) | `/detox` | Audit and clean up the whole setup from one checklist |

### Shipping

| Skill | Invoke | When |
|-------|--------|------|
| [product-launch](./product-launch/SKILL.md) | `/product-launch` | Full go-to-market plan |
| [retro](./retro/SKILL.md) | `retro` | End of a week or sprint, review what shipped and what to change |

### Not sure

| Skill | Invoke | When |
|-------|--------|------|
| [dispatcher](./dispatcher/SKILL.md) | `/dispatch` | Detects the mode and routes you to the right skill chain |
| [find-skills](./find-skills/SKILL.md) | `/find-skills` | Find and install a skill you do not have yet |

---

28 skills in this repo, 35 on the map.
