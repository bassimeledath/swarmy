# Swarmy - Development Guide

Swarmy is a skill (`/swarmy`) for Claude Code that runs self-improvement loops by dispatching explore-implement-test cycles to background workers via `/dispatch`.

## Quick Reference

| Topic | Doc |
|-------|-----|
| How the loop works, role decoupling, git state machine | [docs/architecture.md](docs/architecture.md) |
| Local dev setup, symlink structure | [docs/development.md](docs/development.md) |

## Conventions

- **Run tags**: Short, descriptive, kebab-case (`optimize-auth`, `improve-prompt`, `fix-latency`).
- **Commit format**: `[swarmy] i=<N> c=<candidate> score=<score> status=<keep|discard|crash|merged> | <description>`
- **Branch format**: `swarmy/<run-tag>` branched from current HEAD.
- **`.swarmy/` directory**: Ephemeral working files (memos, logs, results). Cleaned up on completion.
- **Skill source**: `skills/swarmy/SKILL.md` is the canonical skill definition.
- **Dependency**: Requires `/dispatch` to be installed. Swarmy never executes work directly -- all implementation, exploration, and testing is dispatched.

## Local Development

The symlink `.claude/skills/swarmy` -> `../../.agents/skills/swarmy` makes the skill available as `/swarmy` when developing in this repo. The development source is `skills/swarmy/`; the `.agents/skills/swarmy/` copy is the installed version (from `npx skills add`).

## Repo

GitHub: `bassimeledath/swarmy`
