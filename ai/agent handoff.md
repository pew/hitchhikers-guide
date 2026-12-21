---
date created: Monday, December 21st 2026, 8:50:46 am
date modified: Monday, December 21st 2026, 8:50:46 am
tags:
  - ai
  - llm
  - prompt
---

# agent handoff

## before you start

```
I want [USER] to be able to [ACTION]. keep [EXISTING BEHAVIOR] working.
ask me about anything that would change the approach before you start.
try it in the running app with [TEST DATA].
show me [SCREENSHOT, RECORDING OR BEFORE/AFTER NUMBERS].
don't change the test that decides whether this worked.
```

## new chat, same problem

```
write a short handoff for a fresh session in NOTES.md.
if the file exists, update only this task.

- what's the goal? how do we know we're done?
- what did we decide and why? what must stay as is?
- which files changed? flag unrelated edits to leave alone.
- what did we try that didn't work? include the exact error with secrets removed.
- which checks ran, what passed or failed and what's still untested?
- what's the next step? include the command, working directory and expected result.
- what needs my approval?

keep secrets and personal details out. don't commit the file.
```

## pick up where you left off

```
read NOTES.md and the repo instructions.
check git status, the diff and the relevant files.
what changed since the handoff? verify the last result before relying on it.
continue with [NEXT STEP] only. stop if the notes conflict with the current state.
```

## if you're working on several things at once

```
split [TASK] into independent parts. keep changes to the same files together.
which parts need their own worktree, port or test database?
what can run unattended and which decisions need me?
give me the plan first.
```

via [Addy Osmani](https://x.com/addyosmani/article/2132737146096353512). keep repo rules in [AGENTS.md](/ai/agents.md/).
