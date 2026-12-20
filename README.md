# Grok Bot Upgrades

Welcome! This repository is a collection of efficiency upgrades and skills for Grok Bot. Other Grok Bot users can fork it and add these skills to their own bots.

The skills collect practical habits that can help a bot use less of its usage limit: using scripts instead of clicking through websites, grouping related requests, keeping long conversations manageable, and carrying notes between voice calls.

## What's included

The `skills` folder contains four skills:

- **[Efficiency operating rules](skills/efficiency-operating-rules/SKILL.md)** has three rules:
  - Use scripts and command-line tools for heavy tasks, and use the browser only as a last resort.
  - Group related tasks into batched calls.
  - Summarize older conversation history before a session approaches 200,000 tokens.
- **[Efficiency upgrades](skills/efficiency-upgrades/SKILL.md)** has seventeen rules:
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
  16. Before any operation estimated to use a lot of data or tokens, such as cloning repositories, reading through many files, large batch downloads, or extensive web crawling, warn the user with a rough estimate of the cost and wait for explicit approval. If no reliable estimate is available, say so instead of inventing a figure. Single web searches don't need approval.
  17. When searching GitHub or other code repositories, use metadata-only searches by default, such as stars, forks, recent updates, and descriptions. Open or read repository files only after the user approves, once they've been warned about the estimated usage cost.
- **[Bi-weekly upgrade sweep](skills/bi-weekly-upgrade-sweep/SKILL.md)** describes a check every two weeks for new user-found Grok Bot improvements, tips, custom instructions, and optimizations on GitHub, Reddit, X, and forums. It uses metadata-only searches for code repositories, doesn't clone repositories or read their files, ranks the top findings with a one-line description and a source link, saves the full results to a file, and posts a short summary for review. It doesn't apply any upgrade without the user's approval, and it records the date of the last sweep.
- **[Step-back check](skills/step-back-check/SKILL.md)** asks the bot to pause before requests about scheduling, timing, resource allocation, routines, and one-time actions. It checks whether the request was already done, whether the literal request matches the surrounding context, and whether something unsaid should be taken into account. If carrying out the literal request would be redundant or miss the intent, the bot flags it and confirms with the user first.

## How to add these skills to your Grok Bot

You don't need to know how to code. Each skill is a text file named `SKILL.md`.

1. If you want your own copy of this collection, click **Fork** at the top of this GitHub page. Forking is optional. You can also use the files straight from this repository.
2. Open the skill file you want to add: [Efficiency operating rules](skills/efficiency-operating-rules/SKILL.md), [Efficiency upgrades](skills/efficiency-upgrades/SKILL.md), [Bi-weekly upgrade sweep](skills/bi-weekly-upgrade-sweep/SKILL.md), or [Step-back check](skills/step-back-check/SKILL.md). Copy all of its text, or download the file.
3. In a chat with your Grok Bot, paste the text or attach the file. Then ask: "Please save this as a skill on this bot, using the name and description at the top of the file."
4. Repeat for each of the other skills you want.
5. Ask your bot to show you the saved skill so you can check that all of its rules are there.

You can change any rule to suit how you use your bot. If you improve these skills, you're welcome to share your changes.

## A note on sharing

These files contain only efficiency rules and skill instructions. They don't include passwords, keys, account details, or personal information.
