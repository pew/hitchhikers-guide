---
date created: Sunday, December 27th 2026, 8:15:00 am
date modified: Sunday, December 27th 2026, 8:15:00 am
tags:
  - ai
  - llm
  - prompt
---

# codebase cleanup

## slop audit

```
run a deep slop audit with subagents. leave no stone unturned.

1. build a catalog of junk LLMs commonly add: tests that can't fail, no-op
   wrappers, comments that repeat the code, unneeded legacy support, handling for
   impossible cases and the same logic written multiple times.
2. read every source and test file in full against that catalog. no sampling.
3. give every finding to a second agent whose job is to prove the code is needed.
   imports aren't the only callers. check config, entry points, build scripts,
   dynamic loading and external callers or forks.
4. merge duplicates so each line is only counted once.

don't change any code yet. report the categories of slop, where they are, how
many lines can go, the risk per group and any real bugs found along the way.
```

## purge useless tests

```
the tests are slow, flaky and full of junk. I want a purge.

get a baseline first: total test time, CI wall time and how often CI fails for
no good reason. run the full suite 10 times to catch flakes.

next, check CI failures in real PRs and local runs over the last 30 days. find
tests that actually caught mistakes or prevented regressions and flag them as
"good tests".

use subagents to mark the remaining tests as keep, trim or delete. delete tests
that can't fail, repeat what the type system already proves, test the framework
instead of our code or check that a removed feature is still gone.

open one PR with before-and-after numbers. if CI wall time didn't drop, find
what's still holding it up and fix that too.
```

## clean up stale PRs and issues

```
this repo has too many open PRs and issues. help me close the ones that no
longer matter without losing anything important.

review every open issue and PR in the repo. work in bounded parallel batches
(around 20-30 agents at a time) and watch CPU and RAM.

read each item in full against the current code, recent commits and past closed
items. flag it if it's fixed, a duplicate, stale, out of scope or too small to
matter. leave alone anything touched by a maintainer in the last 7 days.

before closing anything, show me the totals, 20 examples including the ones
you're least sure about and 3 sample comments.

once I approve, recheck each item for new activity right before closing it.
leave a short reason, note that it was an automated pass and can be reopened,
and stay within GitHub API rate limits. finish with the open items I should look
at first.
```

via [Theo](https://x.com/theo/status/2136193752117252340)
