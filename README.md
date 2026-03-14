# Claude Code in Action - Summary
https://anthropic.skilljar.com/claude-code-in-action

---

## Context & Memory

**CLAUDE.md files** come in 3 scopes:
- **Project** (`CLAUDE.md`) - committed with the repo, shared with all developers
- **Local** (`CLAUDE.local.md`) - personal, gitignored
- **Global** (`~/.claude/CLAUDE.md`) - applies across all projects

Run `/init` to let Claude analyze your project and auto-generate the project-level `CLAUDE.md`.

Use `#` (memory mode) to write instructions that get saved directly into `CLAUDE.md` mid-conversation.

Use `@` to reference specific files as context in a prompt, or inside `CLAUDE.md` to always include certain files.

---

## Modes

**Plan Mode** (`Shift+Tab` twice) - Claude outlines its approach before touching any code. Best for multi-file changes, large refactors, or anything requiring architectural thinking.

**Extended Thinking** - Trigger by including phrases like `think`, `think harder`, or `ultrathink` in your prompt. Allocates more reasoning tokens before Claude responds. Useful for debugging, complex logic, and algorithm design. More intense keywords = more tokens allocated.

Both modes can be combined: plan with extended thinking for complex tasks.

---

## Tools

Claude Code has access to built-in tools it uses autonomously to complete tasks:
- **Bash** - runs shell commands
- **Read/Write/Edit** - reads and modifies files
- **Glob/Grep** - searches files and content
- **WebFetch / WebSearch** - fetches URLs or searches the web
- **TodoWrite** - tracks multi-step task progress internally

You don't call tools manually - Claude decides which to use based on the task.

---

## Custom Commands

Create reusable slash commands by adding `.md` files to `.claude/commands/`. For example, `.claude/commands/review.md` becomes `/review`. Commands support `$ARGUMENTS` as a placeholder for dynamic input.

---

## Hooks

Hooks are shell commands that run automatically before or after Claude invokes a specific tool. Configured in `settings.json` under `hooks`. Use cases include: auto-formatting after file edits, logging tool calls, or blocking Claude from accessing certain paths.

---

## Settings Files

**settings.json** comes in 3 levels, mirroring the CLAUDE.md scopes:
- **Project** (`.claude/settings.json`) - committed with the repo, shared with all developers
- **Local** (`.claude/settings.local.json`) - personal overrides, gitignored
- **Global** (`~/.claude/settings.json`) - applies across all projects

Settings control Claude's behavior and permissions: which tools it can use, environment variables, hooks configuration, and access rules (e.g. blocking bash commands or restricting file paths).

The hierarchy is: global < project < local, with more specific settings overriding broader ones.
