---
date created: Friday, January 9th 2026, 10:52:32 am
date modified: Monday, December 21st 2026, 8:48:56 am
tags:
  - llm
  - ai
---

# AGENTS.md

- [agents.md](https://agents.md/) and [how Codex finds the files](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- [Claude Code](https://code.claude.com/docs/en/memory#agents-md) reads `AGENTS.md` as well

## what goes where?

- global instructions, e.g. `~/.codex/AGENTS.md` or `~/.claude/CLAUDE.md`
- `AGENTS.md` in the repo – how to build and test *this* project
- [skills](/ai/creating-agent-skills/) – how to do a specific task you keep repeating

e.g. for a repo with a API client:

```markdown
# development

- run [SETUP_COMMAND] once from the repo root.
- start the app with [START_COMMAND]. use [TEST_COMMAND] to run a single test.
- edit [API_SPEC] and run [GENERATE_COMMAND]. changes in [CLIENT_DIR] get
  overwritten.
- keep the old settings key. existing installs still read it.
```

## audit AGENTS.md

in Claude Code there's [a command for that](https://code.claude.com/docs/en/memory#audit-your-instruction-files). give it a path to limit the scope.

```
/doctor prompt-audit AGENTS.md
/doctor prompt-audit
/doctor
```

or just ask:

```
check AGENTS.md against the repo. which commands no longer work?
what's duplicated, contradictory or obvious from the code?
show me what you'd cut or change and why. don't edit anything.
```

the longer version:

```
read the code, configs, CI and recent git history.
check each path, command and claim in the repo's instruction files.

- flag outdated rules and duplicates, including anything already covered by the
  global instructions you can see.
- check git blame before dropping an odd rule. it might be there for a reason.
- keep the distinction between must, should and may.
- only suggest a new rule if you found a mistake an agent is likely to repeat.

show the proposed diff and a one-line reason for each removal or change in meaning.
leave uncertain rules alone and list your questions at the end.
don't edit yet.
```

if the diff looks good:

```
apply the agreed changes.
leave unrelated edits alone.
show the size before and after.
don't commit.
```

## run checks before Claude Code stops

the important bit in a [Stop hook](https://code.claude.com/docs/en/hooks#stop) is `exit 2`. Claude gets the error from stderr and keeps working. just passing along `exit 1` from your test runner won't do that.

```
add a Stop hook to .claude/settings.json. keep the existing hooks.

run the repo's fast tests, type checks and lint in under a minute.
skip them if no code changed.
on failure, print the failing command and error to stderr and exit 2.

after three consecutive failures in this session, stop retrying and tell me what's
still failing.
reset the count on success.

try it in a disposable copy.
make a test fail, show me that the hook sends you back to fix it, restore the test
and show me the passing run.
```

check `/hooks` to see if it's loaded. keep the checks in CI, too. hitting the retry limit still leaves you with a broken build.

via [Addy Osmani](https://x.com/addyosmani/status/2134453729986560380)
