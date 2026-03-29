# Swarmy Skill

Self-improvement loop for Claude Code. Dispatches explore-implement-test cycles to converge on measurable improvements.

## Install

```bash
npx skills add bassimeledath/dispatch -g   # dependency
npx skills add bassimeledath/swarmy -g
```

## Trigger

Invoked by `/swarmy` or when the user asks to improve, optimize, iterate on, or experiment with something.

## How it works

1. Establishes goal, target, metric, boundaries, iteration count
2. Branches to `swarmy/<run-tag>`
3. Baselines current state
4. Runs explore -> implement -> test -> decide loops via `/dispatch`
5. Reports improvement and offers to merge
