---
name: new-project
description: Set up a new project in one go by interviewing Ariel, then creating the vault note, folder, CLAUDE.md, notebook, index line and Project hub entry. Use when Ariel says "new project", "start a project", "set up a project for X" or describes something new to track.
---
# New project

Ask in 3 short rounds, one round per message, and wait for each answer:
1. Name, one line on what it is, and what "shipped" looks like.
2. Folder: existing path, new folder under ~/Documents/<Name>, or none (artifact only). Category (Personal, Business, Creative, Tool).
3. First next step and any due date. Anyone else involved.

Then, before writing, show the plan in 5 lines max and wait for "go". On "go":
1. Vault note ~/Documents/Second Brain/Projects/<Name>.md, copying the layout of an existing project note: frontmatter (type: project, status: active, updated: today, tags, category, stage: Active, folder), "# <Name>", "## What it is", "## Status" (- Stage: Active, - Next step: ...), "## Where it lives", "## Notes", "## Open items", "## Log" with "- YYYY-MM-DD: Project created."
2. Create the folder if new. Run `python3 ~/.claude/hooks/project-claude-md.py "<Name>"` to write its CLAUDE.md.
3. Notebook: NOTEBOOK.md in the folder from ~/Documents/Perplexity/notebook-template.md (no folder: ~/Documents/Perplexity/notebooks/<Name>.md). Fill Objective from round 1.
4. Add the project to index.md under projects. Add "- YYYY-MM-DD | [[<Name>]] | Project created" to log.md.
5. Dated task, if any, to Tasks.md as "- [ ] text [[<Name>]] 📅 date".
6. Add an entry to ~/Documents/Project Hub/project-hub/hub-config.json matching existing entries, then run `cd ~/Documents/Project\ Hub/project-hub && python3 scan.py`.
7. Run `python3 ~/.claude/hooks/hot-build.py` and `~/.claude/hooks/vault-git.sh snapshot "New project <Name>"`.
End with the list of files created.
