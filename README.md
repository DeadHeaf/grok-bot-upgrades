# Grok Bot Upgrades

Welcome! This repository is a collection of efficiency upgrades and skills for Grok Bot. Other Grok Bot users can fork it and add these skills to their own bots.

The skills collect practical habits that can help a bot use less of its usage limit: using scripts instead of clicking through websites, grouping related requests, keeping long conversations manageable, and carrying notes between voice calls.

## What's included

The `skills` folder contains two skills:

- **[Efficiency operating rules](skills/efficiency-operating-rules/SKILL.md)** has three rules:
  - Use scripts and command-line tools for heavy tasks, and use the browser only as a last resort.
  - Group related tasks into batched calls.
  - Summarize older conversation history before a session approaches 200,000 tokens.
- **[Efficiency upgrades](skills/efficiency-upgrades/SKILL.md)** has fifteen rules:
  1. Clean-start handoff: save the goal, confirmed decisions, files, and next step to a file, then continue in a fresh chat.
  2. Only look at what changed since the last run, and reuse saved results.
  3. Stop after two failed attempts at the same step instead of looping.
  4. Give every research task a finish line: one measurable outcome and a hard cap on searches.
  5. Use a lightweight script to check for work before waking the bot, so it doesn't use tokens on empty checks.
  6. Save full results to files and keep only a short summary in the chat.
  7. Try the cheapest tools first before reaching for heavy ones.
  8. Replace browser clicking with scripts wherever possible. In one test, clicking used 213,000 tokens, while a script reading the same page used 51,000.
  9. Strip unneeded page content before reading it.
  10. Batch related requests into single calls, and paste text or cropped images instead of full screenshots.
  11. Slow routines down or trigger them only when needed, give each bot one job, keep answers short, and limit retries.
  12. Never change the bot's description mid-session, because that breaks prompt caching. Put changing priorities in a file instead.
  13. Use the batch API for work that can wait, at a lower price.
  14. For voice calls more than 30 minutes apart, save notes to chat before hanging up so the next call can pick up the context.
  15. Say the whole task out loud first, and have the bot repeat it back to confirm it understood.

## How to add these skills to your Grok Bot

You don't need to know how to code. Each skill is a text file named `SKILL.md`.

1. If you want your own copy of this collection, click **Fork** at the top of this GitHub page. Forking is optional. You can also use the files straight from this repository.
2. Open the skill file you want to add: [Efficiency operating rules](skills/efficiency-operating-rules/SKILL.md) or [Efficiency upgrades](skills/efficiency-upgrades/SKILL.md). Copy all of its text, or download the file.
3. In a chat with your Grok Bot, paste the text or attach the file. Then ask: "Please save this as a skill on this bot, using the name and description at the top of the file."
4. Repeat for the other skill if you want both.
5. Ask your bot to show you the saved skill so you can check that all of its rules are there.

You can change any rule to suit how you use your bot. If you improve these skills, you're welcome to share your changes.

## A note on sharing

These files contain only efficiency rules. They don't include passwords, keys, account details, or personal information.
