# AADD plugin for Claude Code

Runs the AADD toolkit on whatever project Claude Code is open in. Type `/aadd`, optionally followed by a mode and a request.

```text
/aadd                                  ASSESS the project: which AI-assisted development documents it needs
/aadd AUDIT trace a failed export       read-only audit of gaps and stale instructions
/aadd DESIGN compare two layouts        architecture comparison with fixed criteria
/aadd GENERATE README and CONTEXT       drafts in chat only
/aadd UPDATE the auth section           scoped revision; shows the change list first
/aadd REVIEW the current diff           check a change against requirements and decisions
/aadd FULL                              assessment, then pauses for your approval before any writes
```

Modes: ASSESS, AUDIT, DESIGN, GENERATE, UPDATE, REVIEW, FULL. No mode means ASSESS.

## Rules it keeps

- Read-only modes change nothing.
- Drafts appear in chat first. Files are written, committed, pushed or merged only after you approve a listed batch in that conversation.
- The toolkit files are not copied into your project. They stay in this plugin folder.

## Contents

- `commands/aadd.md`: the `/aadd` command.
- `prompts/`: the eight toolkit files, byte-identical to `AADD-Toolkit.zip` (SHA-256 of the zip: `01B9FEC3B7C3CB5B4C1B935A3827EC24BC2092E323E142FA8AAC7662B2817E14`). Edit them here only when the toolkit itself changes.

## Install on any machine

Once the repository is public, run these in Claude Code on any device:

```text
/plugin marketplace add abbydon049/aadd-plugin
/plugin install aadd@aadd-marketplace
```

Then `/aadd` works in any project.

## Install and use

Load it for one session from a folder:

```powershell
claude --plugin-dir "C:\Users\Your Property Angel\claude\aadd-plugin"
```

Check it:

```powershell
claude plugin validate "C:\Users\Your Property Angel\claude\aadd-plugin"
```

## Licence

The plugin code (`commands/`, `.claude-plugin/`, this README) is MIT licensed; see `LICENSE`. The files in `prompts/` are the AADD toolkit as supplied, and keep whatever terms their author set.

## Limits

- The toolkit is a set of prompts, so the plugin cannot enforce its approval gates in code. It relies on the command's instructions and on Claude Code's normal permission prompts for writes.
- Only the read-only tools are pre-approved. Edit and Write are not, so each write still asks you.
