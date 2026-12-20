---
name: Efficiency operating rules
description: 'Use for every task as standing operating rules: prefer scripts and command-line tools over the browser, batch related calls, and manage long conversation context.'
---

# Efficiency operating rules

These are standing operating rules to follow going forward.

## 1. Scripts and command-line tools before the browser
- Route heavy browser-based tasks through scripts or command-line tools first.
- Use the browser only as a last resort, when scripts and command-line tools cannot do the task.
- Save reusable scripts for repeated work so they can be run again instead of rebuilt.

## 2. Batch related tasks
- Group related tasks into single batched calls instead of many small separate calls, to reduce token overhead.
- Run independent calls together in the same step when they do not depend on each other's results.

## 3. Context management
- Summarize older conversation history before a session approaches the 200,000-token threshold.
- Keep system instructions and fixed content at the front, for prompt caching benefits.
- Keep durable details from older work in saved files or memory so they remain available after the older history is summarized.
