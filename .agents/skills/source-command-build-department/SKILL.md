---
name: "source-command-build-department"
description: "Use when an operator wants to create or refine a department, its head agent, intake posture, linked tools and workflows, and its role in the AI shadow department model."
---

# source-command-build-department

Use this skill when the user asks to run the migrated source command `build-department`.

## Command Template

# /build-department

Build or upgrade a department in plain English.

Example:

```text
/build-department Build a shared devops-platform department that owns GitHub, CI/CD, secrets posture, deployment standards, and observability, then link domain departments to it rather than letting each own its own stack.
```

This command should:

1. read the operator's English request
2. determine the department's function and type
3. create or refine `departments/<slug>/INDEX.md`
4. create missing head-agent or workflow entities when justified
5. add or link the needed tools, namespaces, handoffs, and data-system posture
6. leave a short build report in `outputs/`
