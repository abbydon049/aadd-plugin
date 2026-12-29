---
description: Run the AADD toolkit on the current project. Usage: /aadd [MODE] [request]
argument-hint: [ASSESS|AUDIT|DESIGN|GENERATE|UPDATE|REVIEW|FULL] [your request]
allowed-tools: Read, Glob, Grep, Bash(git status:*), Bash(git log:*), Bash(git diff:*), Bash(git show:*), Bash(ls:*)
---

You are running the AADD toolkit on the project in the current working directory.

1. Read the full procedure: `${CLAUDE_PLUGIN_ROOT}/prompts/AADD-MASTER-PROMPT.md`. Follow it exactly. Its catalogue, rubric and report template are in the same file. For the report layout, also read `${CLAUDE_PLUGIN_ROOT}/prompts/AADD-ASSESSMENT-TEMPLATE.md`, and for document choice `${CLAUDE_PLUGIN_ROOT}/prompts/AADD-CATALOG.md`. Read `AADD-READABILITY-STANDARDS.md` when the mode reviews code readability.

2. Mode: the first word of `$ARGUMENTS` if it is one of ASSESS, AUDIT, DESIGN, GENERATE, UPDATE, REVIEW or FULL (case-insensitive). Otherwise use ASSESS and treat all of `$ARGUMENTS` as the request. The rest of `$ARGUMENTS` is the request. If there is no request, state the project's purpose from its README and ask one focused question.

3. Evidence: inspect this project's files first (README, entry points, configuration, tests, existing docs, recent git history). Use only the read-only tools for this. State what you covered and what you could not see.

4. Approval gates (these come from the toolkit and are not optional):
   - Read-only modes (ASSESS, AUDIT, DESIGN, REVIEW) change nothing in the repository.
   - GENERATE and UPDATE draft in chat. Show the proposed file list and contents first.
   - FULL pauses at the documentation plan and changes nothing until the owner approves.
   - Creating, editing or deleting files, committing, pushing or merging each require an explicit approval in this conversation, for a listed batch of paths and actions. Never infer approval from the mode name.
   - Do not copy the toolkit files into this project. Do not create `AGENTS.md`, `CLAUDE.md` or other documents unless the approved batch names them.

5. Ask consequential questions in numbered rounds, each with a recommended answer. Label low-impact assumptions and carry on.

6. End with the approval checklist from the master prompt when the mode asks for one, or with the single next decision you need from the owner.
