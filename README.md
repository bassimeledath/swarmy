# /swarmy

**A self-improvement loop for Claude Code.** Swarmy iteratively improves code, prompts, or any artifact by running explore-implement-test cycles through [Dispatch](https://github.com/bassimeledath/dispatch) workers.

> **Without swarmy:** You manually try approaches, eyeball results, lose track of what you tried, and your context fills up with implementation noise.
>
> **With swarmy:** You describe what to improve and how to measure it. Swarmy branches, baselines, dispatches parallel experiments, tracks scores in git commits, and converges -- all while keeping your main session lean enough to run for dozens of iterations.

```
/swarmy improve the system prompt for better code review accuracy
```

---

## How it works

You are the **principal investigator**. Swarmy makes you the decision-maker while dispatching all execution to background workers:

1. **Setup** -- Define the goal, target files, success metric, and iteration count
2. **Baseline** -- Measure current state (iteration zero)
3. **Iterate** -- Each round dispatches three decoupled roles:
   - **Explorer** -- Reads code/docs/prior results, writes a strategy memo
   - **Implementer** -- Executes the strategy, never judges its own output
   - **Tester** -- Evaluates against the metric, blind to strategy
4. **Decide** -- You read scores, keep/discard/merge, steer direction
5. **Complete** -- Report improvement over baseline, offer to merge

### Git is the state machine

No ledger files. Every experiment is a commit:

```
[swarmy] i=0 c=baseline score=34/100 status=keep | baseline measurement
[swarmy] i=1 c=c1 score=61/100 status=keep | column-counting fix
[swarmy] i=1 c=c2 score=42/100 status=discard | unicode box-drawing
[swarmy] i=2 c=c1 score=72/100 status=keep | grapheme clusters
[swarmy] i=3 c=merged score=78/100 status=merged | combined best elements
```

Reconstruct any run:
```bash
git log --oneline --grep='\[swarmy\]'
```

## Install

Requires [Dispatch](https://github.com/bassimeledath/dispatch).

```bash
npx skills add bassimeledath/dispatch -g     # install dispatch first
npx skills add bassimeledath/swarmy -g       # then swarmy
```

## Usage

```
/swarmy                                      # describe what to improve
/swarmy optimize the auth middleware latency
/swarmy make the landing page match this mockup
/swarmy improve test coverage for the payment module
```

Swarmy will ask for anything it needs (metric, boundaries, iteration count) and present a plan before starting.

## Score formats

Flexible -- just consistent within a run:

- Numeric: `score=72/100`, `score=F1:0.91`
- Ranked: `score=best_of_3`
- Binary: `score=pass`, `score=fail`
- Multi-dimensional: `score=tone:good,coverage:partial`
- Human judgment: `score=user_preferred`

## Principles

- **You are the PI.** Read memos, interpret results, set direction. Never execute.
- **Git is memory.** Commits are the ledger, diffs are the docs, the branch is the state.
- **Protect your context.** Output goes to files, metrics go to you.
- **Simpler is better.** When scores tie, prefer the simpler change.
- **The eval is sacred.** Never modify it mid-run unless the human recalibrates.

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (host session)
- [Dispatch](https://github.com/bassimeledath/dispatch) skill (worker orchestration)

## License

MIT
