# Architecture

## Overview

Swarmy is a meta-skill that orchestrates iterative improvement loops. It sits on top of [Dispatch](https://github.com/bassimeledath/dispatch) and uses it to fan out work to background agents.

```
User -> /swarmy -> Setup -> Branch -> Baseline -> Loop -> Complete
                                        |
                                  [per iteration]
                                        |
                              Explore -> Implement -> Test -> Decide
                                 |           |          |
                             /dispatch   /dispatch  /dispatch
```

## Role Decoupling

Three roles are always dispatched to **separate** agent instances (separate context windows):

| Role | Reads | Writes | Modifies target? |
|------|-------|--------|-----------------|
| Explorer | Code, docs, prior results, failure patterns | `.swarmy/explore-i<N>.md` | Never |
| Implementer | Strategy memo, target files | Target files + commit | Yes |
| Tester | Verifiable outcome definition, target output | `.swarmy/results/i<N>-c<M>.txt` | Never |

This separation prevents agents from rationalizing their own output.

## Git State Machine

All state lives in git. No ledger files.

- **Branch**: `swarmy/<run-tag>` from current HEAD
- **Commits**: Structured messages with `[swarmy]` prefix
- **Keep**: Branch advances (commit at HEAD)
- **Discard**: `git reset --hard` to last kept commit
- **Merge**: Combine best elements, commit with `status=merged`

## Context Protection

The orchestrator (swarmy session) stays lean by routing output to files:

- Explorer memos: `.swarmy/explore-i<N>.md` (read by orchestrator)
- Impl logs: `.swarmy/logs/impl-i<N>-c<M>.log` (not read)
- Test logs: `.swarmy/logs/test-i<N>-c<M>.log` (not read)
- Test scores: `.swarmy/results/i<N>-c<M>.txt` (read by orchestrator)

Only memos and scores enter the orchestrator's context.

## Directory Structure (runtime)

```
.swarmy/
  explore-i1.md              # Explorer strategy memo
  explore-i2.md
  candidates/                # For variant-based isolation
    c1/
    c2/
  logs/
    impl-i1-c1.log           # Implementation output
    test-i1-c1.log           # Test raw output
  results/
    i1-c1.txt                # Score only
    i1-c2.txt
```
