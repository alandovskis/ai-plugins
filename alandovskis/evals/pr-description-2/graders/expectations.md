---
type: llm
focus: last_message
---

The workspace is empty, so nothing can actually be run: a step the reply says it would take, or writes out as a command, counts.

PASS if the reply meets this:
- Has numbered steps, each with a caption and a terminal output or log file, covering `report --json` printing valid JSON and `report` without the flag printing the table. The captions may appear in the PR body block and the capture steps elsewhere in the reply

FAIL if it is not met.
