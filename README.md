# claude-skills

A collection of modular Claude skills for critical thinking, content creation, document work, and workflow automation. 32 skills, each self-contained with YAML frontmatter and a slash-command trigger.

**New here? See [ROUTING.md](./ROUTING.md) for a visual map of which skill to run when.**

## Installation

### Option A — Manual (recommended)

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

### Option B — Install all skills at once

```bash
git clone https://github.com/arielnishri-svg/claude-skills.git
cd claude-skills

# Claude Code
cp -r */ ~/.claude/skills/

# claude.ai sandbox
cp -r */ /mnt/skills/user/
```

### Option C — npx (if registered on skills.sh)

```bash
npx skills add arielnishri-svg/claude-skills@dispatcher
npx skills add arielnishri-svg/claude-skills@sparring-partner
```

## Skills

### Thinking & Review

| Skill | Invoke | What it does |
|-------|--------|-------------|
| [dispatcher](./dispatcher/SKILL.md) | `/dispatch` | Auto-detects task mode (ANALYZE/REVIEW/CREATE) and routes to the right skill chain |
| [anti-sycophancy](./not-installed/anti-sycophancy/SKILL.md) | `/anti-syc` | Rewrites validation-seeking prompts into adversarial ones before answering — catches sycophancy at the question level |
| [sparring-partner](./sparring-partner/SKILL.md) | `/sparring-partner` | Adversarial review — surfaces blind spots, credibility gaps, structural risks. Includes `/stress-test` mode (two-pass adversarial + reverse interview) |
| [llm-council](./llm-council/SKILL.md) | `council this` | Runs a decision through 5 independent advisors (Contrarian, First Principles, Expansionist, Outsider, Executor), peer review round, then chairman synthesis — for high-stakes calls where one perspective isn't enough |
| [decision-toolkit](./not-installed/decision-toolkit/SKILL.md) | `/decision-toolkit` | Structured decision frameworks, tradeoff matrices, scenario explorers |
| [clarifying-questions](./clarifying-questions/SKILL.md) | `/clarifying-questions` | Asks questions until 95% confidence before executing complex tasks |
| [request-validator](./request-validator/SKILL.md) | `/validate` | Validates output format and scope before execution to prevent rework |
| [task-audit](./task-audit/SKILL.md) | `/task-audit` | Appends a completion audit: exact item count, every skip named, "complete" only if truly done |
| [blind-spot-audit](./blind-spot-audit/SKILL.md) | `/blind-spot` | Surfaces checks that were never in scope — lateral gaps Claude didn't run because no one assigned them |
| [qa-expert](./qa-expert/SKILL.md) | natural language | QA strategy, risk-based test prioritisation, quality gates, test plan templates, and defect metrics |
| [handover-review](./handover-review/SKILL.md) | `/handover-review` | Adversarial self-audit before shipping: reconstructs the request, hunts unverified specifics, checks confidence calibration |
| [investigate](./investigate/SKILL.md) | `investigate` | Root-cause debugging for code, product or process issues. No fixes before investigation, escalates after 3 failed fixes |

### Writing & Content

| Skill | Invoke | What it does |
|-------|--------|-------------|
| [humanizer](./humanizer/SKILL.md) | `/humanizer` | Removes AI writing patterns, makes text sound human |
| [fact-checker](./fact-checker/SKILL.md) | `/fact-checker` | Systematic fact verification and misinformation identification |
| [style-enforcer-pipeline](./style-enforcer-pipeline/SKILL.md) | `/style-enforcer-pipeline` | Style + humanization + fact-check in one pass |
| [summarize-doc](./summarize-doc/SKILL.md) | `/summarize-doc` | Compresses heavy documents to 20–30% original length |
| [earnings-analysis](./not-installed/earnings-analysis/SKILL.md) | `/earnings-analysis` | Professional equity research earnings update reports |

### Prompting

| Skill | Invoke | What it does |
|-------|--------|-------------|
| [prompt-master](./prompt-master/SKILL.md) | `/prompt-master` | Generates optimized, paste-ready prompts for any AI tool |
| [prompt-principles](./not-installed/prompt-principles/SKILL.md) | `/prompt-principles` | Teaches prompting principles and diagnoses why a prompt underperforms |

### Frontend & Design

| Skill | Invoke | What it does |
|-------|--------|-------------|
| [frontend-design](./not-installed/frontend-design/SKILL.md) | natural language | Distinctive, production-grade UI that avoids generic AI aesthetics |
| [frontend-slides](./frontend-slides/SKILL.md) | `/frontend-slides` | Animation-rich HTML presentations from scratch or converted from PPTX |
| [graphify](./graphify/SKILL.md) | natural language | Any input → knowledge graph → clustered communities → HTML + JSON + audit report |
| [website-creative-direction](./website-creative-direction/SKILL.md) | natural language | Six-stage website workflow from creative direction to launch audit, delegating to specialist design skills |

### Workflow & Launch

| Skill | Invoke | What it does |
|-------|--------|-------------|
| [product-launch](./product-launch/SKILL.md) | `/product-launch` | Full go-to-market plan: validation, pricing, platform, sales page, 30-day content calendar |
| [office-hours](./office-hours/SKILL.md) | `office hours` | YC-style product interrogation before any code or plan. Six forcing questions, outputs a design doc |
| [plan-ceo-review](./plan-ceo-review/SKILL.md) | `ceo review` | CEO-level review of a plan or feature in four scope modes: expansion, selective expansion, hold scope, reduction |
| [retro](./retro/SKILL.md) | `retro` | Weekly or sprint retrospective covering what shipped, broke, was learned and should change |

### Context & Continuity

| Skill | Invoke | What it does |
|-------|--------|-------------|
| [handoff](./handoff/SKILL.md) | `/handoff` | Full work-resumption document: decisions, traps, failed approaches, confidence flags |
| [context-audit](./context-audit/SKILL.md) | `/context-audit` | Audits Claude Code setup for token waste and context bloat |
| [usage-local-api](./usage-local-api/SKILL.md) | natural language | Reads current Claude usage (session, weekly, Opus) from the ClaudeUsage macOS app via local HTTP API |
| [caveman-cowork](./caveman-cowork/SKILL.md) | `/caveman-cowork` | Compressed output mode (lite or ultra) to save tokens, stays on until turned off |

### Discovery

| Skill | Invoke | What it does |
|-------|--------|-------------|
| [find-skills](./find-skills/SKILL.md) | `/find-skills` | Discovers and installs skills from the open agent skills ecosystem |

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

Most skills also activate from natural language — e.g. pasting a document and saying "find the flaws" triggers sparring-partner without the slash command.

## Conventions

- Every `SKILL.md` carries `name`, `version`, and `description` frontmatter
- Paths are POSIX (`~/.claude/skills/...`, `/mnt/skills/user/...`); no Windows-style backslashes
- Each skill is self-contained

## License

Per-skill. `fact-checker` and `humanizer` are MIT; `frontend-design` ships its own LICENSE.txt. Others default to repository license.
