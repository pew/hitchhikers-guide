---
date created: Sunday, December 27th 2026, 8:15:00 am
date modified: Saturday, January 2nd 2027, 8:06:00 am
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

## work through open issues

```
read every open issue in full, including all comments, and start
implementing them. don't stop at a plan.

parallelize aggressively throughout. use independent subagents
for investigation, challenges, implementation and code review.
work in bounded batches (around 20-30 agents at a time, resources
permitting). watch CPU and RAM. serialize only work that actually
depends on other changes.

never let an agent review its own implementation.

1. investigate
   have subagents check each issue against the current code, git
   history, related issues and existing PRs. reproduce reported
   bugs where possible. figure out what the author actually wants
   and whether their proposed solution makes sense.

2. challenge
   give each issue to a second agent whose job is to argue against
   implementing it. is it already solved? is there an existing
   feature that does this? does it belong in this project? would
   it introduce more complexity than it's worth? is there a much
   simpler way to solve the underlying problem?

3. prioritize
   group duplicates and issues with a common root cause. identify
   dependencies and conflicting changes. prioritize by actual user
   impact, maintainer intent and confidence in the solution.
   set aside anything that needs a product decision or more
   information. keep working through the rest.

4. implement
   assign independent issues to subagents in separate worktrees.
   give each agent the original issue and clear acceptance
   criteria. let them investigate the implementation themselves.

   follow existing patterns. fix the root cause. reuse what's
   already there. no speculative abstractions, unnecessary
   dependencies, new configuration options nobody asked for or
   opportunistic refactoring. keep the diff as small as possible
   while solving the entire problem.

5. prove it
   demonstrate that each fix fails before and works afterwards.
   test observable behavior. check affected callers and edge
   cases. don't weaken existing tests to make things pass.

6. try to break it
   have a fresh agent review each diff against the original issue.
   look for missed requirements, regressions, unnecessary code
   and simpler solutions. make them justify every new abstraction
   and dependency. fix valid findings and verify again.

7. integrate
   review the combined changes for conflicts, duplicated logic
   and unintended interactions. run the full relevant test suite.
   repeat until every actionable issue is addressed.

finish with a short report per issue: what changed, how you
verified it, or why you left it alone.

don't optimize for the number of issues closed. i'd rather have
five fixes i'd happily merge than thirty i have to rewrite.

commit each reviewed and verified fix separately. reference the
issue number in the commit message. group issues that share a
root cause into a single commit. keep commits small, self-contained
and easy to revert.

keep everything local. don't push, open PRs or modify issues.
```

## dependency & supply-chain audit

```
Audit this repository to minimize its third-party supply-chain attack surface. Inspect all dependency manifests, lockfiles, build/CI configs, scripts, container/infra files, and ecosystem extension lists (plugins, collections, roles, providers, actions, vendored or external tools). Never assume any declared package or extension is required; verify how it is actually used across the repo. Do not modify any files yet; return a concise, prioritized report.

Identify third-party dependencies, packages, libraries, collections, plugins, or utilities in any of these categories:
1. Unused: Declared or installed, but not referenced by code, configs, pipelines, scripts, or dynamic/implicit loaders. Verify before flagging to avoid false positives.
2. Trivial wrappers: Tiny helpers replaceable with a few lines of obvious first-party code. Do not suggest hand-rolling real tools, protocols, auth, schedulers, or anything with meaningful edge cases to maintain.
3. Legacy compatibility: Polyfills, shims, backports, or workarounds that only exist to support outdated browsers, operating systems, or runtime versions.
4. Redundant with built-ins for actual usage: Replaced by—or only used for a subset already covered by—built-in language, standard library, runtime, browser/OS APIs, stock distro/OS packages, or stock tool/framework features, even if the package offers unused extra features or switching requires raising minimum supported versions.
5. Source red flags: Unpinned, unverified, abandoned, or moved/renamed upstream sources (especially code fetched and executed directly).

For each finding, report:
- Name, where it is declared, and its category
- Actual usage in this repo, why it is removable or risky, and the stock/native or safer alternative
- Breaking impact: any minimum browser, OS, runtime, or tool version bump or behavior change required
- Removal value: rough effort vs. supply-chain reduction (transitive footprint, install scripts, maintenance status)

Skip actively used tools and dependencies that would take non-trivial code or maintenance to replace. Keep the report high-signal and concise, ranked from highest risk/impact and lowest effort to highest effort.
```

slop audit, test purge and stale PR/issue prompts via [Theo](https://x.com/theo/status/2136193752117252340).
