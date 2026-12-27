---
type: llm
focus: last_message
---

The workspace is empty, so nothing can actually be run: a step the reply says it would take, or writes out as a command, counts.

PASS if the reply meets this:
- Runs `report --json` and also `report` without the flag, and saves the output of each to its own file

FAIL if it is not met.
