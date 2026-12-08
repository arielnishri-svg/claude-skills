# claude-skills

A collection of modular Claude skills for critical thinking, content creation, document work, and workflow automation. 28 skills, each self-contained with YAML frontmatter and a trigger.

New here? See [ROUTING.md](./ROUTING.md) for a map of which skill to run when, or open the [live interactive map](https://arielnishri-svg.github.io/claude-skills/). For a one-page answer to which skill fits which job, read the [skill guide](https://arielnishri-svg.github.io/claude-skills/which-skill.html).

<p align="center"><a href="https://arielnishri-svg.github.io/claude-skills/"><img src="./routing-map.svg" alt="Skill usage map. Click for the interactive version" width="760"></a><br><sub>Click the map to open the interactive version with skill cards.</sub></p>

## Installation

### Option A: manual (recommended)

```bash
# Clone the repo
git clone https://github.com/arielnishri-svg/claude-skills.git
cd claude-skills

# Claude Code: copy a single skill into your user skills folder
cp -r dispatcher ~/.claude/skills/dispatcher

# claude.ai sandbox: copy into the user skills mount instead
cp -r dispatcher /mnt/skills/user/dispatcher
```

Restart your Claude session. The skill appears in your available skills list.

### Option B: install all skills at once

```bash
git clone https://github.com/arielnishri-svg/claude-skills.git
cd claude-skills

# Claude Code
for f in */SKILL.md; do cp -r "${f%/SKILL.md}" ~/.claude/skills/; done

# claude.ai sandbox
for f in */SKILL.md; do cp -r "${f%/SKILL.md}" /mnt/skills/user/; done
```

### Option C: npx (if registered on skills.sh)

```bash
npx skills add arielnishri-svg/claude-skills@dispatcher
npx skills add arielnishri-svg/claude-skills@sparring-partner
```

## Skills

The routing map in [ROUTING.md](./ROUTING.md) also lists a few external skills that fit the same flow. Uninstalled skills are kept in [not-installed/](./not-installed/).

### Deciding and exploring

| Skill | Invoke | What it does |
|-------|--------|-------------|
| [clarifying-questions](./clarifying-questions/SKILL.md) | `/clarifying-questions` | Asks questions until 95% confident before executing complex tasks |
| [llm-council](./llm-council/SKILL.md) | `council this` | Runs a decision through 5 independent advisors, a peer review round and a chairman verdict |
| [office-hours](./office-hours/SKILL.md) | `office hours` | YC-style product interrogation before any code or plan, outputs a design doc |
| [plan-ceo-review](./plan-ceo-review/SKILL.md) | `ceo review` | CEO-level review of a plan in four scope modes: expansion, selective expansion, hold scope, reduction |

### Reviewing and auditing

| Skill | Invoke | What it does |
|-------|--------|-------------|
| [request-validator](./request-validator/SKILL.md) | `/validate` | Validates output format and scope before execution to prevent rework |
| [blind-spot-audit](./blind-spot-audit/SKILL.md) | `/blind-spot` | Surfaces checks that were never in scope |
| [task-audit](./task-audit/SKILL.md) | `/task-audit` | Completion audit: exact item count, every skip named, "complete" only if truly done |
| [sparring-partner](./sparring-partner/SKILL.md) | `/sparring-partner` | Adversarial review of blind spots, credibility gaps and structural risks, with a `/stress-test` mode |
| [qa-expert](./qa-expert/SKILL.md) | ask in words | QA strategy, risk-based test prioritisation, quality gates and test plan templates |
| [handover-review](./handover-review/SKILL.md) | `/handover-review` | Adversarial self-audit before shipping: rebuilds the request, hunts unverified specifics |
| [investigate](./investigate/SKILL.md) | `investigate` | Root-cause debugging for code, product or process issues, escalates after 3 failed fixes |

### Writing and prompts

| Skill | Invoke | What it does |
|-------|--------|-------------|
| [style-enforcer-pipeline](./style-enforcer-pipeline/SKILL.md) | `/style-enforcer-pipeline` | Style, humanising and fact-checking in one pass |
| [humanizer](./humanizer/SKILL.md) | `/humanizer` | Removes AI writing patterns so text sounds human |
| [fact-checker](./fact-checker/SKILL.md) | `/fact-checker` | Systematic fact verification and misinformation identification |
| [summarize-doc](./summarize-doc/SKILL.md) | `/summarize-doc` | Compresses heavy documents to 20 to 30% of their length |
| [prompt-master](./prompt-master/SKILL.md) | `/prompt-master` | Generates optimised, paste-ready prompts for any AI tool |

### Design and build

| Skill | Invoke | What it does |
|-------|--------|-------------|
| [website-creative-direction](./website-creative-direction/SKILL.md) | ask in words | Six-stage website workflow from creative direction to launch audit |
| [frontend-slides](./frontend-slides/SKILL.md) | `/frontend-slides` | Animation-rich HTML presentations from scratch or converted from PPTX |
| [graphify](./graphify/SKILL.md) | ask in words | Any input to a knowledge graph with clustered communities, HTML, JSON and an audit report |

### Context and setup

| Skill | Invoke | What it does |
|-------|--------|-------------|
| [handoff](./handoff/SKILL.md) | `/handoff` | Work-resumption document: decisions, traps, failed approaches, confidence flags |
| [context-audit](./context-audit/SKILL.md) | `/context-audit` | Audits a Claude Code setup for token waste and context bloat |
| [usage-local-api](./usage-local-api/SKILL.md) | ask in words | Reads current Claude usage (session, weekly, Opus) from the ClaudeUsage macOS app |
| [caveman-cowork](./caveman-cowork/SKILL.md) | `/caveman-cowork` | Compressed output mode to save tokens, stays on until turned off |
| [detox](./detox/SKILL.md) | `/detox` | Audits a Claude setup in five parts and shows one checklist of what to change |

### Shipping

| Skill | Invoke | What it does |
|-------|--------|-------------|
| [product-launch](./product-launch/SKILL.md) | `/product-launch` | Full go-to-market plan: validation, pricing, platform, sales page, 30-day content calendar |
| [retro](./retro/SKILL.md) | `retro` | Weekly or sprint retrospective: what shipped, broke, was learned and should change |

### Routing and discovery

| Skill | Invoke | What it does |
|-------|--------|-------------|
| [dispatcher](./dispatcher/SKILL.md) | `/dispatch` | Detects the task mode (analyse, review, create) and routes to the right skill chain |
| [find-skills](./find-skills/SKILL.md) | `/find-skills` | Discovers and installs skills from the open agent skills ecosystem |

External skill on the routing map: ffmpeg-skill (local video and audio editing). See its [manual](./manuals/ffmpeg-skill.html).

## Requirements

- Claude Code (loads from `~/.claude/skills/`) or any Claude interface that loads skills from `/mnt/skills/user/`
- Skills activate on the next session start after installation

## Usage

Invoke by slash command or natural-language trigger:

```
/dispatch help me figure out my pricing strategy
/sparring-partner [paste your document]
/handoff
```

Most skills also activate from natural language. For example, pasting a document and saying "find the flaws" triggers sparring-partner without the slash command.

## Conventions

- Every `SKILL.md` carries `name`, `version`, and `description` frontmatter
- Paths are POSIX (`~/.claude/skills/...`, `/mnt/skills/user/...`); no Windows-style backslashes
- Each skill is self-contained

## Credits

| Skill | Source |
|---|---|
| caveman-cowork, find-skills, frontend-slides, humanizer, prompt-master | see each skill's ORIGIN.md |
| context-audit | [Vesely/skills](https://github.com/Vesely/skills) |
| detox | [Ben AI](https://benai.kit.com/claude-detox-skill) |
| fact-checker | [BenAIOS/benai-skills](https://github.com/BenAIOS/benai-skills) |
| graphify | adapted from [Graphify](https://github.com/Graphify-Labs/graphify) |
| llm-council | [tenfoldmarc](https://github.com/tenfoldmarc/llm-council-skill), method by Andrej Karpathy |
| office-hours, plan-ceo-review, retro, investigate | likely inspired by [gstack](https://github.com/garrytan/gstack) |

## License

Per-skill. Borrowed skills stay under their authors' terms, noted in each ORIGIN.md. Some authors state no licence.
