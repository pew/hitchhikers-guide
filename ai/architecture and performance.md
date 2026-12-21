---
date created: Monday, December 21st 2026, 8:49:53 am
date modified: Monday, December 21st 2026, 8:49:53 am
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
