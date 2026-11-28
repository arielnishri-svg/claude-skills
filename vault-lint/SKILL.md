---
name: vault-lint
description: Health check of the Obsidian second brain. Use when Ariel says "lint the vault", or offer it when Areas/Lint report.md is over 7 days old.
---
# Lint the vault
Start by running `python3 ~/.claude/hooks/vault-validate.py` (read-only: broken links, duplicate names, labels, Stage mismatch, index gaps, old Inbox files, empty sections, stale projects, hot.md drift) and include its output. Then add the checks only reading can do: contradictions between notes, next steps older than 30 days, Project Hub stages that disagree with notes. Duplicates: a due-dated task lives in Tasks.md only. If a project or area note repeats it as an open item, propose removing that copy and wait for approval.
Write the findings to Areas/Lint report.md with a date, then ask before fixing anything.
