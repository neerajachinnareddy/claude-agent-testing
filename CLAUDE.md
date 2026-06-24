# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a **Claude Code best-practices and tooling repository** — there is no application to build or test. It ships reusable agents, slash commands, skills, and configuration patterns that can be copied into other projects.

## Custom Slash Commands

| Command | What it does |
|---|---|
| `/commit` | Stages changes (if nothing staged), analyzes diff, and creates a conventional commit using `general-code-quality-debugger` + `general-technical-project-lead` agents |
| `/issue` | End-to-end GitHub issue resolution: plans, creates a branch, implements, and opens a PR |
| `/reviewpr` | Reviews a PR with CI/CD checks and posts structured feedback via `gh` |
| `/test` | Detects test framework, runs tests, reports coverage, and proposes fixes |
| `/custom-init` | Generates a CLAUDE.md for another project by analyzing its structure |
| `/help-commands` | Lists all available commands with usage details |

## Skills (Auto-triggered)

**`conventional-commits`** (`.claude/skills/conventional-commits/SKILL.md`) — fires automatically whenever a commit message is being authored. No `/` command needed.

## Commit Format

All commits **must** follow the format in `.gitmessage` and `.github/COMMIT_CONVENTION.md`. The `conventional-commits` skill enforces this automatically.

```
# Single-line (one concern, with GitHub issue):
<type>: (#<issue_number>) <issue_name> - <description>.

# Single-line (no GitHub issue):
<type>: <description>.

# Multiline (multiple concerns):
<type>: (#<issue_number>) <issue_name>:
- <description_line_1>.
- <description_line_2>.
```

- `<type>` is exactly one of: `New feature`, `Fix issue`, `Other`
- Single-line ends with `.`; multiline header ends with `:`; each bullet ends with `.`
- Present tense, imperative mood ("add", not "added")
- NEVER add trailers: no "Generated with Claude Code", no co-author lines, no author info

## Agents

Ten specialized agents live in `.claude/agents/`. Each has a `tools:` frontmatter field (typically `Read, Grep, Glob`) and a detailed system prompt. Commands invoke them automatically — do not call them manually unless extending a command.

| Agent | Domain |
|---|---|
| `general-solution-architect` | Architecture, scalability, technology selection |
| `general-backend-developer` | APIs, databases, server-side logic |
| `general-frontend-developer` | UI/UX, components, JavaScript frameworks |
| `general-fullstack-developer` | End-to-end feature implementation |
| `general-devops` | CI/CD, containers, infrastructure |
| `general-qa` | Test strategies and automation |
| `general-code-quality-debugger` | Code review, refactoring, debugging |
| `general-technical-project-lead` | Security, performance, strategic decisions |
| `general-technical-writer` | Documentation and API docs |
| `general-pm` | Issue prioritization and lifecycle |

## Project-level Permissions and Hooks (`.claude/settings.json`)

**Auto-allowed (no prompt):** `git status`, `git diff`, `git log`, `git add`, `gh issue view`, `gh pr view`, `gh pr diff`, `gh pr checks`

**Requires confirmation:** `git push`

**Blocked reads:** `.env`, `.env.*`, `**/secrets/**`

**Stop hook:** Runs `git status --short` at the end of every Claude turn so you can see what changed.

## PR Template

`.github/pull_request_template.md` defines the required PR structure: Summary bullets, Test plan checkboxes, Key Changes, and a Verification block with build/test commands and status. Always close with `Closes #[issue-number]`. No extra content beyond the template.
