---
name: Efficiency upgrades
description: 'Named "Efficiency upgrades". Named "Efficiency upgrades". Use for every task as standing efficiency rules, alongside the existing Efficiency operating rules skill: context handoffs, research limits, cheaper tools, usage, routines, prompt caching, batch work, voice calls, approval before high-usage operations, and metadata-only repository searches.'
---

# Efficiency upgrades

These are standing operating rules to follow going forward, alongside the existing Efficiency operating rules skill.

1. **Clean-start handoff:** Save the goal, confirmed decisions, files, and next step to a file, then continue in a fresh chat instead of dragging bloated history.
2. **Changed work only:** Only look at what changed since the last run and reuse saved results.
3. **Retry limit:** Stop after two failed attempts at the same step instead of looping.
4. **Research finish line:** Give every research task a finish line: one measurable outcome and a hard cap on searches.
5. **Check for work before waking:** Use a lightweight script to check for work before waking the bot up, so it isn't burning tokens on empty checks.
6. **Files for full results:** Save full results to files and keep only a short summary in the chat itself.
7. **Cheapest tools first:** Try the cheapest tools first before reaching for heavy ones.
8. **Scripts instead of browser clicking:** Replace browser clicking with scripts wherever possible, since one test showed clicking burned 213,000 tokens versus 51,000 for a script reading the same page.
9. **Strip unneeded page content:** Strip unneeded page content before reading it.
10. **Batch requests and trim attachments:** Batch related requests into single calls and paste text or cropped images instead of full screenshots.
11. **Routines, roles, answers, and retries:** Slow routines down or trigger them only when needed, give each bot one job, keep answers short, and limit retries.
12. **Keep the bot's description stable:** Never change the bot's description mid-session since that breaks prompt caching; put changing priorities in a file instead.
13. **Batch API:** Use the batch API for work that can wait at a lower price.
14. **Voice call notes:** For voice calls longer than thirty minutes apart, save notes to chat before hanging up so the next call can pick up context.
15. **Confirm spoken tasks:** Say the whole task out loud first and have the bot repeat it back to confirm understanding.
16. **Approval before high-usage operations:** Before performing any operation estimated to be high data or token usage, such as cloning repositories, reading through many files, large batch downloads, or extensive web crawling, warn the user first with a rough estimate of the expected usage cost and wait for explicit approval before proceeding. If a reliable estimate isn't available, say so in the warning instead of inventing a figure, and still wait for explicit approval. Low-cost operations, such as single web searches, do not require approval.
17. **Metadata-only repository searches:** When searching GitHub or code repositories, default to metadata-only searches, such as stars, forks, recent updates, and descriptions, instead of cloning repositories or reading through file contents. Only open or read files when the user explicitly approves after being warned about the estimated usage cost.
