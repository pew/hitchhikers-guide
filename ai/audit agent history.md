---
date created: Sunday, December 27th 2026, 8:15:00 am
date modified: Sunday, December 27th 2026, 8:15:00 am
tags:
  - ai
  - llm
  - prompt
---

# audit agent history

## keep agent history

do this first so you have data for the prompts below:

```
check the config for every coding agent I use (Claude Code, Codex, etc.).
make sure they all preserve session history for at least 6 months.
```

## find compute bottlenecks

helps your agents do more in parallel:

```
audit my agent session history in this repo to find places where work was
bottlenecked by CPU, RAM or compute availability.

how can we optimize the codebase and workflows to use less compute?
open PRs for the wins you find, and rank them by size of win and risk (high,
medium and low). label each "COMPUTE WINS" at the top of the description.
```

## speed up slow tool calls

```
audit my agent session history in this repo to find where tool calls were slow.

how much time is spent waiting, and what can we speed up by 10x?
open PRs for the wins you find, and rank them by size of win and risk (high,
medium and low). label each "TOOL CALL WINS" at the top of the description.
```

## turn recurring failures into evals

```
go through my agent session history, pull out recurring failure cases and turn
them into an eval for this project's tooling.

recreate the real failure setup — skills, tools, system prompt and AGENTS.md /
CLAUDE.md — in a simple, editable test environment.

confirm each case still fails the way it did in real usage. then iterate on the
system prompts, skills and tools using my coding agent to push the eval score
as high as possible.
```

via [Theo](https://x.com/theo/status/2136193752117252340). see also [AGENTS.md](/ai/agents.md/) and [creating agent skills](/ai/creating-agent-skills/).
