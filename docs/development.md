# Development

## Local Setup

1. Clone the repo
2. Symlink the skill for local testing:

```bash
mkdir -p .claude/skills
ln -sf ../../skills/swarmy .claude/skills/swarmy
```

3. `/swarmy` is now available in Claude Code sessions within this repo.

## Project Structure

```
swarmy/
  README.md              # User-facing overview
  CLAUDE.md              # Developer reference
  .gitignore
  docs/
    architecture.md      # How the loop works
    development.md       # This file
  skills/swarmy/
    SKILL.md             # Canonical skill definition
    README.md            # Skill-specific user guide
    assets/              # Images and diagrams
    references/          # Supporting reference docs
```

## Testing Changes

Since swarmy is a pure markdown skill with no build step, changes to `skills/swarmy/SKILL.md` are picked up immediately by Claude Code (hot-reload from disk).

To test:
1. Edit `skills/swarmy/SKILL.md`
2. Run `/swarmy` in a Claude Code session
3. Verify behavior matches expectations

## Publishing

Push to `main` on GitHub. Users install/update via:

```bash
npx skills add bassimeledath/swarmy -g    # install
npx skills update                          # update
```
