---
date created: Monday, December 21st 2026, 8:50:46 am
date modified: Monday, December 21st 2026, 8:50:46 am
tags:
  - ai
  - llm
  - prompt
---

# creating agent skills

## what do I keep doing over and over again?

```
compare these examples.
which steps do I keep repeating?
point to the examples and show me what changes each time.

if a check can catch the mistake, suggest a test or lint rule.
if the steps are always the same, suggest a script.
which tasks still need a judgment call?
don't create anything yet.

[REDACTED EXAMPLES]
```

## turn one of them into a skill

```
draft a SKILL.md for [TASK].
include the name and description in YAML front matter.
say when to use it and give an example request.

what inputs do you need?
which steps can you run yourself?
when should you stop and ask?
include the commands that worked, how to check the result and what to do if a step
fails.

use placeholders for private values.
leave out personal details, secrets and local paths.
return the file as markdown.
```

## verify a running app

a good candidate if you have to explain how to test the app every single time.

```
use the steps we just took to write a verify skill for [APP].
include how to start it locally, load repeatable test data, get to [SCREEN] and
trigger [ACTION].
show what success looks like and how to reset the test data.
try the instructions in a fresh test environment. tell me which steps still need me.
```

- [Agent Skills spec](https://agentskills.io/specification)
- [examples by Anthropic](https://github.com/anthropics/skills)
- [how Addy Osmani builds apps](https://x.com/addyosmani/article/2132737146096353512)
