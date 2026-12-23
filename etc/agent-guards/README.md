# Tool-neutral agent policy

`AGENTS.md` is O2's cluster policy for AI coding agents other than Claude
Code. HMS RC staff deploy it to `/etc/agent-guards/AGENTS.md` (mode `0644`,
owner `root`) on every node, next to `/etc/claude-code/`.

## How it relates to the Claude Code file
`AGENTS.md` carries the same rules as `etc/claude-code/CLAUDE.md`, with two
differences:
- The Claude-specific "Permissions" section (which describes
  `managed-settings.json`) becomes "Restricted actions": the same denials,
  stated as instructions, since other tools have no managed settings to
  enforce them.
- Wording that names Claude Code files or features is made generic.

**Change one, change the other.** Any rule added, removed or reworded in
`etc/claude-code/CLAUDE.md` gets the same change here, in the same commit.

Don't point Claude Code at this file: it already gets the rules from
`/etc/claude-code/CLAUDE.md`, and loading both doubles the context cost.

## How other tools pick it up
Unlike Claude Code, these tools have no system-wide location they read on
their own: each user (or a login script) has to point their tool at this
file. The paths below come from third-party guides and need checking
against each tool's own docs before they're published to users.

| Tool | Global instruction file | Hookup |
|---|---|---|
| Codex CLI | `~/.codex/AGENTS.md` (or `$CODEX_HOME/AGENTS.md`) | `ln -s /etc/agent-guards/AGENTS.md ~/.codex/AGENTS.md` |
| Gemini CLI | `~/.gemini/GEMINI.md` by default | Symlink it as `~/.gemini/GEMINI.md`, or add `AGENTS.md` to `context.fileName` in `~/.gemini/settings.json` |
| Cursor, Copilot | Project-level `AGENTS.md` only | Users add a pointer to `/etc/agent-guards/AGENTS.md` in their project's `AGENTS.md` |

A symlink keeps every user on the deployed version; a copy goes stale.
Nothing here is enforced: like `CLAUDE.md`, this file steers the agent but
can't stop it.
