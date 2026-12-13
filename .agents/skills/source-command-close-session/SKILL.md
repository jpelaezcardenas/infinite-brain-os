---
name: "source-command-close-session"
description: "Close a tracked AI session: write the closeout review, extract memory and task and swarm candidates, and finalize the session record."
---

# source-command-close-session

Use this skill when the user asks to run the migrated source command `close-session`.

## Command Template

# /close-session

Force closeout for a tracked AI work session before ending it.

## Usage

```text
/close-session sessions/active/YYYY-MM-DD-topic.md
```

## What this command does

1. Reads the session record and linked transcript path.
2. Runs the session closeout review workflow.
3. Extracts memory, task, swarm, human-review, and system-improvement candidates.
4. Links the closeout review and final outputs.
5. Moves the session record into `sessions/closed/` with final status.

## Notes

This command closes the durable session trail. It should be the normal end gate for tracked
AI work sessions.
