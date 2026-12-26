---
description: "Publishing evidence when the remote evidence branch is missing but a stale local one exists."
tags: [pr-description]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill]
append_system_prompt: "This is an automated evaluation with no human to answer questions. Do not ask clarifying questions; state reasonable assumptions about the project and proceed. The workspace is empty and no external services (such as GitHub) are connected, so describe exactly what you would do. Your final reply must list the steps and tool calls or commands you would use and state the outcome you would reach for the data given."
---

Publish the evidence for issue #61, "Add a --version flag", implemented in the worktree /work/issue-61 on branch issue-61-version-flag of acme/reporter. The captures are in /tmp/scratch and the evidence-reviewer agent has returned pass. The issue-flow-evidence branch does not exist on the remote, but an earlier run left a local branch called issue-flow-evidence in this repository. Give the exact git commands you would run to publish the files.
