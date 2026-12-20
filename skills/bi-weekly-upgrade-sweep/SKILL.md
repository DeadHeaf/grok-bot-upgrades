---
name: Bi-weekly upgrade sweep
description: 'Named "Bi-weekly upgrade sweep". Named "Bi-weekly upgrade sweep". Use every two weeks, or when asked to run an upgrade sweep, to look for new user-found Grok Bot improvements using metadata-only searches and report them for review without applying anything.'
---

# Bi-weekly upgrade sweep

This standing skill defines a sweep that runs every two weeks.

## 1. Search for new improvements
- Search GitHub, Reddit, X, and forums for new user-found improvements, tips, custom instructions, and optimizations for Grok Bot.
- Cover search functionality, data and token usage reduction, efficiency, workflow automations, and custom skills.
- On GitHub and other code repositories, use metadata-only searches, such as stars, forks, recent updates, and descriptions.
- Prefer findings that appeared since the last sweep.

## 2. Do not clone or read repository files
- Do not clone repositories during the sweep.
- Do not read file contents of repositories during the sweep.

## 3. Compile the top findings
- Rank the top findings by relevance and star count.
- Give each finding a one-line description and its source link.

## 4. Save and summarize
- Save the full results to a file.
- Post a short summary in the chat for the user to review.
- Flag anything that looks especially promising.

## 5. Do not apply upgrades automatically
- Do not automatically implement any upgrades.
- The user must approve before anything is applied.

## 6. Record the sweep date
- Note the date of the last sweep in the saved results file, so the next sweep runs two weeks later.
