---
date created: Monday, December 21st 2026, 8:49:53 am
date modified: Monday, December 21st 2026, 8:49:53 am
tags:
  - ai
  - llm
  - prompt
---

# code review

```
look at this again with fresh eyes.
```

## second opinion

give the reviewer the task and the diff. leave out the first agent's explanation of why it works.

```
have a fresh subagent review the changes against [REQUIREMENTS].
let it read the surrounding code, callers and tests. don't show it your conclusions.
focus on regressions.
for each issue give me the file and line, impact, how to reproduce it and the
smallest fix.
sort by severity. if you found nothing, say so. don't edit anything.
```

## split up a larger review

```
ask two subagents to review this independently.
have one trace [WORKFLOW] end to end and the other check failures, retries and
recovery.
verify their findings against the code, merge duplicates and flag anything you
couldn't reproduce.
skip style nits.
report only.
```

## works fine unless you click twice

```
what should always be true after [ACTION]?
try to break that by changing the order of events.
e.g. save twice, go back while saving, retry after a timeout.
reproduce it in the running app with test data.
show me the shortest sequence that fails, what you expected and what happened.
```

via [Addy Osmani](https://x.com/addyosmani/article/2132737146096353512)
