---
date created: Tuesday, September 5th 2023, 10:58:14 am
date modified: Sunday, December 27th 2026, 8:40:00 am
tags:
  - llm
  - chatgpt
  - ai
  - prompt
---

# system prompts & custom instructions

for stuff you'd otherwise paste into every new chat:

- [ChatGPT](https://help.openai.com/en/articles/8096356-chatgpt-custom-instructions) on the web → settings → personalization → custom instructions
- [Claude](https://support.claude.com/en/articles/10185728-use-claude-s-personalization-features) → settings → your Claude → instructions
- [Gemini](https://support.google.com/gemini/answer/16598625) → settings → personal intelligence → instructions for Gemini

keep project specifics in the project instructions. for coding agents see [AGENTS.md](/ai/agents.md/).

## short answers

```
answer the question first. skip the intro and the recap.
if there's a choice, recommend one option and tell me why.
ask only if the answer would change what you recommend.
if you're unsure, say what you'd check.
```

## technical questions

```
start with the command, config or code.
mention prerequisites and warn me before anything that could delete data.
check the installed version before suggesting flags.
if you can't check, say which version you're assuming.
show me how to verify the result.
distinguish what you ran from what you're suggesting I run.
```

## draft from your past chats

paste this into ChatGPT, Claude, Gemini or a similar app that remembers your past chats:

```
Help me write custom instructions for this app. They apply to all my chats, including everyday questions.

Use what you know from our past chats and your memory, plus my current instructions if I paste any below. If you can't access past chats or memory, say so, ask me up to 5 short questions instead, and don't guess.

First, list up to 5 things I repeatedly asked for, corrected, or complained about, and say what in our chats shows it. Ignore one-off requests.

Then write the complete instructions in one code block:
- At most 1,500 characters, including spaces.
- Plain, complete sentences that are clear on first read.
- Only rules that change how you answer: length, tone, format, how to handle uncertainty, when to ask questions, and my language, units, and region if they matter.
- No health details, finances, relationships, employer, address, or names of other people, unless I add them myself.

This is a draft. Ask me to approve or change it. Don't save anything to memory or settings before I approve it.

My current instructions (optional):
```

see also [copy markdown](/ai/fenced-markdown-code-block-output/)
