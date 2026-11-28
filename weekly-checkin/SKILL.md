---
name: weekly-checkin
description: Five-minute weekly interview that keeps goals and focus set by Ariel, not guessed. Use when Ariel says "weekly check-in", "check in", "plan my week" or picks up the Sunday Weekly note.
---
# Weekly check-in

Read hot.md, Areas/Goals and focus.md and the newest Weekly/ note. Then ask these one at a time, waiting for each answer:
1. What moved this week that the notes missed?
2. What stalled, and why (blocked, lost interest, wrong priority)?
3. Of the 3 suggested focuses in the Weekly note, which one (or something else)?
4. Is anything in Goals and focus out of date?
5. Anything to pause, drop or start?

Push back once if an answer contradicts the goals or the week's evidence, then accept Ariel's call.

Then write back: for each stall or surprise, a line under "## Lessons" in the project note ("- date: what happened. Next time: ..."), project Logs and Next steps for anything that moved or changed, status/Stage for paused or dropped projects, Goals and focus.md only with Ariel's own words, hot.md "## Focus" set to the chosen focus, tick it in the Weekly note, add "## Check-in" to the Weekly note with one line per answer. Add a log.md line. Run `python3 ~/.claude/hooks/hot-build.py` and `~/.claude/hooks/vault-git.sh snapshot "Weekly check-in"`. New projects go through the new-project skill.
