---
date created: Monday, December 21st 2026, 8:50:46 am
date modified: Monday, December 21st 2026, 8:50:46 am
tags:
  - ai
  - llm
  - prompt
---

# research & fact-checking

## look it up

```
find out [QUESTION] as of [DATE]. I need this to decide [DECISION].

read the original sources in full.
check when they were published, when the change took effect and who it applies to.
link each claim to the exact section that supports it.
if sources disagree, explain why.
flag anything you couldn't verify, including pages you couldn't open.

give me the answer first, then the evidence and what would change your
recommendation.
```

## does the source actually say that?

```
check the claims in [TEXT] against the cited sources. read the passages in context.
for each claim, show me the source, what it actually says and whether it supports,
contradicts or doesn't address the claim.
check numbers, units, dates and quotes. mark inaccessible sources as unchecked.
suggest the smallest correction for each unsupported claim.
```

## does this work with the version I'm running?

```
check [COMMAND OR CONFIG] against the installed version.
start with the lockfile and the tool's own help.
check the matching docs, release notes or source if needed.
when did the behavior change?
show a small read-only check I can run and what to expect.
```

see also [devil's advocate](/ai/devils-advocate/)
