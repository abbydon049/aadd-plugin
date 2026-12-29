# AADD toolkit • Quick start

1. In a new chat attach AADD-MASTER-PROMPT.md and ask the assistant to follow it, or paste its contents. It includes the complete rubric, catalog and report structure.
2. Append a request like the one below. For a repository, select the intended branch and give read access or share a sanitized tree, README, entry point and relevant tests.
3. Answer the focused questions. Review evidence and proposed paths. Approve only the documents and actions you want.
4. Check the walkthrough yourself. Can you find the setting, predict what changes and locate a verification step? If the answer is unclear, ask for the first missing link.

## First request

> ASSESS my private family archive, currently at the planning stage. One developer will maintain it. People can share photos, but only authorized relatives can view certificates. What should I document before coding? Show how I could trace a certificate access decision. Keep all work in chat.

A useful answer distinguishes a person from a login account, asks who grants access, flags restoration of both records and media, and avoids rating unbuilt code. A detailed API reference can wait until a contract exists.

## Choose a file

- AADD-COMMANDS.md gives examples for all seven modes.
- AADD-PROJECT-INSTRUCTIONS.md supplies optional standing preferences in ChatGPT Projects. Attach the master separately for the full procedure.
- AADD-COMPACT-PROMPT.md works with smaller context windows. It omits detailed scoring and the full catalog. Supply the rubric separately for scoring.
- AADD-CATALOG.md helps select documents.
- AADD-READABILITY-STANDARDS.md supports manual code review.
- AADD-ASSESSMENT-TEMPLATE.md defines the output format.

## Repeat after changes

Run REVIEW on a feature diff, UPDATE when affected documents change, and FULL at a major release. Keep active project instructions and decisions in the repository. Refresh uploaded copies manually. Reuse the existing file names and avoid copying this entire toolkit into every repository.
