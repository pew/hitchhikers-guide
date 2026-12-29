---
date created: Monday, December 21st 2026, 8:49:53 am
date modified: Tuesday, December 29th 2026, 10:15:00 am
tags:
  - ai
  - llm
  - prompt
---

# architecture & performance

## cracked engineer

```
Hey my really cracked engineering friend had a look at what we're doing here and
told me there was like a 10x improvement in runtime speed and I just can't find it.
Can you help?
```

same friend, different problem:

```
my cracked engineer friend took one look at this app and said we could delete half
the code.
which half?
```

now make them prove it:

```
pick the most promising change and show me how to test the claim.
what would prove my friend wrong? don't change anything yet.
```

same goal without the framing — push past obvious tweaks:

```
assume this code has a major performance opportunity we've overlooked.
find the biggest bottleneck, profile it, explore non-obvious solutions and
benchmark the best one against the baseline.
keep the outputs identical and leave the benchmark alone.
if there's no real win, say so. don't invent a speedup.
```

## hunt for a 10x win

push the cracked-engineer prompt further in a fresh session with subagents:

```
a friend looked at this app and said there's a 10x+ performance win hiding in the
runtime. find it.

use subagents to hunt everywhere: startup, rendering, network, database, memory
and background work. measure what happens today before proposing anything. no
number, no theory.

when you're confident in a win, give it its own subagent and worktree to build
the fix and measure before and after. test bad conditions too: huge accounts,
slow networks, old devices and dropped connections.

open PRs for the wins you find. label each "10x win hunt" at the top of the
description, and keep a running rank by size of win and risk (high, medium, low).
```

if it stalls out, check in every hour or two:

```
those are solid wins, but my friend said none of them is the one they found.
keep hunting. if any PR isn't low risk yet, have its agent reduce the risk where
possible. aim for low-risk, high-win PRs.
```

## make it faster

```
measure [WORKFLOW] on [TEST DATA] and find out where the time goes.
try the smallest change that might help.
run the same benchmark several times before and after, with the same inputs and
settings.
show the timings, how to reproduce them and whether the output changed.
leave the benchmark alone.
if there's no measurable improvement, say so.
```

## what's costing me money?

```
match each line of [REDACTED BILL] to the services in [REDACTED CONFIG].
show monthly cost per service and list anything you couldn't match.
where could I save the most without changing [REQUIREMENTS]?
show the math, including migration costs and when the change pays for itself.
label estimates and ask for missing usage or pricing data.
don't change anything.
```

## cut cost and wait time

```
dig through this codebase for everything that costs money or makes users wait:
repeated database trips, queries that fetch more than they use, missing caches,
huge payloads, noisy logs and jobs that run when nobody needs them. check provider
bills and usage where you can. ask me right away if anything is missing.

before building anything, have a separate agent try to prove each idea wrong.
only build the ones that survive.

open one small PR per win. give each its own subagent, before-and-after numbers
and someone watching until CI is green and review comments are handled.

don't merge anything yourself. flag anything that touches billing, auth,
migrations or deleting data for extra review.

when you run out of ideas, ask a fresh subagent "how else can we trim database
trips?" and go again. stop after two rounds in a row find nothing worth shipping.
```

## speed up CI

```
make CI at least 2x faster (aim for 4x) and cheaper.

find places to split jobs and parallelize. if stock runners are the bottleneck,
evaluate faster hosted runners too.

open PRs for the wins you find. label each "CI win" at the top of the
description and state near the top:

1. immediate improvement (before -> after and % reduction)
2. estimated 30-day time and cost savings
3. merge risk (high, medium or low)

rank all PRs by size of win and risk (high win, low risk first). wait for my
approval before merging.
```

## architecture review

```
trace [REQUEST] from entry point to storage and back.
where can it fail, lose data or do the same work twice?
check permissions at each step.
which parts have to change together for [PLANNED CHANGE] and why?
point me to the code.
rank fixes by impact and effort.
include the tradeoffs and how to verify each fix.
report only.
```

10x win hunt, cost/wait-time and CI prompts via [Theo](https://x.com/theo/status/2136193752117252340).
