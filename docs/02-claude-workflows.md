# Claude Workflows

[`19d8ade`](https://github.com/oven-sh/bun/commit/19d8ade2c6c1f0eeae50bd9d7f2a4bf4a2551557) deletes `.claude/workflows` and several helper scripts. Reading the parent commit [`23427dbc`](https://github.com/oven-sh/bun/commit/23427dbc12fdcff30c23a96a3d6a66d62fdc091d) shows that Bun's rewrite was not a single giant prompt. It was organized as a set of workflows around survey, sharding, fixing, review, compile gates, test gates, and unsafe audits.

## Deleted Workflow Tree

- Tree: [`.claude/workflows` at `23427dbc`](https://github.com/oven-sh/bun/tree/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows)
- Deletion commit: [`19d8ade`](https://github.com/oven-sh/bun/commit/19d8ade2c6c1f0eeae50bd9d7f2a4bf4a2551557)
- Related scripts: [`scripts` at `23427dbc`](https://github.com/oven-sh/bun/tree/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/scripts)

## Phase Map

| Phase | Workflow | Goal | Link |
| --- | --- | --- | --- |
| Lifetime | `lifetime-classify` | Classify Zig pointer fields into Rust ownership and lifetime categories | [`lifetime-classify.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Flifetime-classify.workflow.js) |
| A | `phase-a-port` | Create structure-preserving `.rs` drafts for `.zig` files | [`phase-a-port.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-a-port.workflow.js) |
| B0 | `phase-b0-cyclebreak` | Classify and break back-edges in the crate DAG | [`phase-b0-cyclebreak.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-b0-cyclebreak.workflow.js) |
| B1 | `phase-b1-tier` | Make `cargo check` pass tier by tier | [`phase-b1-tier.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-b1-tier.workflow.js) |
| B2 | `phase-b2-cycle` | Ungate crate tiers and run verify/fix loops | [`phase-b2-cycle.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-b2-cycle.workflow.js) |
| B2 | `phase-b2-keystone` | Implement important modules from spec and verify adversarially | [`phase-b2-keystone.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-b2-keystone.workflow.js) |
| C | `phase-c-panic-swarm` | Run commands in parallel, deduplicate panics, and fix root causes | [`phase-c-panic-swarm.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-c-panic-swarm.workflow.js) |
| D | `phase-d-build-queue` | Treat build errors as the queue | [`phase-d-build-queue.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-d-build-queue.workflow.js) |
| D | `phase-d-unsafe-audit` | Audit unsafe pointer dereferences and casts | [`phase-d-unsafe-audit.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-d-unsafe-audit.workflow.js) |
| E | `phase-e-body-port` | Replace stubs and `todo` bodies with real implementations | [`phase-e-body-port.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-e-body-port.workflow.js) |
| E | `phase-e-mass-ungate` | Remove `#[cfg(any())]` gates and check the workspace | [`phase-e-mass-ungate.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-e-mass-ungate.workflow.js) |
| E | `phase-e-proper-port` | Replace slop, compile fixes, and layering workarounds with proper ports | [`phase-e-proper-port.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-e-proper-port.workflow.js) |
| E | `phase-e-scopeguard-sweep` | Replace defer-style transliterations with proper RAII | [`phase-e-scopeguard-sweep.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-e-scopeguard-sweep.workflow.js) |
| E | `phase-e-test-bringup` | Bring up `bun test` in staged ladders | [`phase-e-test-bringup.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-e-test-bringup.workflow.js) |
| F | `phase-f-accessor-sweep` | Move unsafe dereferences behind safe accessors | [`phase-f-accessor-sweep.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-f-accessor-sweep.workflow.js) |
| F | `phase-f-reviewed-refactor` | Refactor, build, run two-vote review, fix, and repeat | [`phase-f-reviewed-refactor.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-f-reviewed-refactor.workflow.js) |
| F | `phase-f-test-swarm` | Use isolated worktrees, one test area per agent | [`phase-f-test-swarm.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-f-test-swarm.workflow.js) |
| G | `phase-g-test-swarm-v3` | Build once per round, run tests in parallel, compare against baseline | [`phase-g-test-swarm-v3.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-g-test-swarm-v3.workflow.js) |
| G | `phase-g-mega-swarm` | Run many tests in parallel and produce per-file diagnostics | [`phase-g-mega-swarm.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-g-mega-swarm.workflow.js) |
| H | `phase-h-ci-tasks` | Turn CI logs into one-agent-per-task fixes | [`phase-h-ci-tasks.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-h-ci-tasks.workflow.js) |
| H | `phase-h-unsafe-wrap` | Reduce unsafe by pattern, shard the audit, and verify | [`phase-h-unsafe-wrap.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-h-unsafe-wrap.workflow.js) |
| H | `porting-md-zigleakage` | Survey porting-guide residue and remaining Zig leakage | [`porting-md-zigleakage.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fporting-md-zigleakage.workflow.js) |

## Full Workflow Index

The workflow tree contained at least 53 workflow files immediately before the cleanup commit.

- [`lifetime-classify.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/lifetime-classify.workflow.js)
- [`phase-a-port.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-a-port.workflow.js)
- [`phase-b0-cyclebreak.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-b0-cyclebreak.workflow.js)
- [`phase-b0-movein.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-b0-movein.workflow.js)
- [`phase-b0-moveout.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-b0-moveout.workflow.js)
- [`phase-b0-verify.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-b0-verify.workflow.js)
- [`phase-b1-tier.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-b1-tier.workflow.js)
- [`phase-b2-cycle.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-b2-cycle.workflow.js)
- [`phase-b2-fill-blocked.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-b2-fill-blocked.workflow.js)
- [`phase-b2-fill.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-b2-fill.workflow.js)
- [`phase-b2-fix-bugs.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-b2-fix-bugs.workflow.js)
- [`phase-b2-keystone.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-b2-keystone.workflow.js)
- [`phase-b2-ungate-tier.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-b2-ungate-tier.workflow.js)
- [`phase-b2-verify.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-b2-verify.workflow.js)
- [`phase-c-panic-swarm.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-c-panic-swarm.workflow.js)
- [`phase-d-blocked-on-resolve.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-d-blocked-on-resolve.workflow.js)
- [`phase-d-build-queue.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-d-build-queue.workflow.js)
- [`phase-d-bundler-perfile.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-d-bundler-perfile.workflow.js)
- [`phase-d-bundler-shard.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-d-bundler-shard.workflow.js)
- [`phase-d-crate-shard.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-d-crate-shard.workflow.js)
- [`phase-d-recursive-ungate.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-d-recursive-ungate.workflow.js)
- [`phase-d-subtree-batch.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-d-subtree-batch.workflow.js)
- [`phase-d-todo-sweep.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-d-todo-sweep.workflow.js)
- [`phase-d-unsafe-audit.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-d-unsafe-audit.workflow.js)
- [`phase-e-body-port.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-e-body-port.workflow.js)
- [`phase-e-mass-ungate.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-e-mass-ungate.workflow.js)
- [`phase-e-proper-port.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-e-proper-port.workflow.js)
- [`phase-e-scopeguard-sweep.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-e-scopeguard-sweep.workflow.js)
- [`phase-e-test-bringup.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-e-test-bringup.workflow.js)
- [`phase-f-accessor-sweep.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-f-accessor-sweep.workflow.js)
- [`phase-f-probe-swarm.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-f-probe-swarm.workflow.js)
- [`phase-f-reviewed-refactor.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-f-reviewed-refactor.workflow.js)
- [`phase-f-test-swarm.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-f-test-swarm.workflow.js)
- [`phase-g-mega-swarm.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-g-mega-swarm.workflow.js)
- [`phase-g-test-swarm-isolated.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-g-test-swarm-isolated.workflow.js)
- [`phase-g-test-swarm-v3.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-g-test-swarm-v3.workflow.js)
- [`phase-g-test-swarm.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-g-test-swarm.workflow.js)
- [`phase-h-ci-tasks.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-h-ci-tasks.workflow.js)
- [`phase-h-classify-issues.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-h-classify-issues.workflow.js)
- [`phase-h-dedup.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-h-dedup.workflow.js)
- [`phase-h-deep-dive.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-h-deep-dive.workflow.js)
- [`phase-h-diff-review.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-h-diff-review.workflow.js)
- [`phase-h-idioms-audit.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-h-idioms-audit.workflow.js)
- [`phase-h-libuv-audit.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-h-libuv-audit.workflow.js)
- [`phase-h-main-parity.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-h-main-parity.workflow.js)
- [`phase-h-portnotes-survey.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-h-portnotes-survey.workflow.js)
- [`phase-h-unsafe-wrap.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-h-unsafe-wrap.workflow.js)
- [`phase-h-windows-bughunt-wt.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-h-windows-bughunt-wt.workflow.js)
- [`phase-h-windows-bughunt.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-h-windows-bughunt.workflow.js)
- [`phase-h-windows-errors.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-h-windows-errors.workflow.js)
- [`phase-h-windows-singlefix.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-h-windows-singlefix.workflow.js)
- [`phase-h-windows-testfix.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-h-windows-testfix.workflow.js)
- [`porting-md-zigleakage.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/porting-md-zigleakage.workflow.js)

## What The Workflows Reveal

The deleted workflows use AI agents in multiple roles: implementer, surveyor, adversarial reviewer, queue consumer, unsafe auditor, and CI failure triager.

The repeating shape is roughly:

1. Survey source trees, build logs, test logs, DAGs, and unsafe patterns.
2. Shard work by file, crate, test area, unsafe pattern, or CI failure.
3. Let a scoped agent edit a bounded set of files.
4. Have a separate reviewer agent falsify the result against the Zig spec, test diagnostics, or safety invariants.
5. Gate progress through `cargo check`, build, tests, baseline comparisons, and CI.
6. Move mechanical cleanup, format migration, and old-language residue removal into separate follow-up work.

The important lesson is that the workflows do not simply trust AI output. They repeatedly use two-vote or three-vote adversarial review, baseline comparison, and compile/test gates.

## Helper Scripts

Several deleted scripts are best understood as tools for turning failures into structured agent input.

- [`scripts/port-batch.ts`](https://github.com/oven-sh/bun/raw/46d3bc29f270fa881dd5730ef1549e88407701a5/scripts%2Fport-batch.ts) - Phase A batch port helper
- [`scripts/categorize-ci-failures.ts`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/scripts%2Fcategorize-ci-failures.ts) - CI failure classification
- [`scripts/ci-errors-to-tasks.ts`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/scripts%2Fci-errors-to-tasks.ts) - CI errors to agent tasks
- [`scripts/ci-log-to-results-json.ts`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/scripts%2Fci-log-to-results-json.ts) - CI logs to structured results
- [`scripts/crate-dag.ts`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/scripts%2Fcrate-dag.ts) - crate dependency graph
- [`scripts/test-scoreboard.sh`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/scripts%2Ftest-scoreboard.sh) - test status scoreboard

In a large rewrite, scripts that turn messy failure output into JSON, scoreboards, DAGs, and per-file diagnostics may matter more than clever prompts.

## Design Decisions Worth Copying

### Use The Build As A Queue

[`phase-d-build-queue.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-d-build-queue.workflow.js) treats build errors as a frontier. The compiler becomes the most honest task generator.

### Avoid Rebuilding For Every Test Fix

[`phase-g-test-swarm-v3.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-g-test-swarm-v3.workflow.js) uses a one-build-per-round model, then parallelizes diagnostics. That reduces waste in large repos.

### Split Fixers From Reviewers

Several workflows separate the agent that edits code from the agent that verifies it. This matters because AI agents are good at producing plausible patches, but plausibility is not equivalence.

### Reduce Unsafe By Pattern

[`phase-h-unsafe-wrap.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-h-unsafe-wrap.workflow.js) breaks unsafe into patterns: FFI calls, raw slices, uninitialized memory, transmute, lifetime detachment, raw boxes, C strings, atomic pointers, and manual `Send` / `Sync`.

Rust rewrite work is not done until the unsafe islands are cataloged, wrapped, reviewed, and reduced.

## Minimal Workflow Skeleton For Your Project

```text
docs/PORTING.md
docs/LIFETIMES.tsv
scripts/build-log-to-tasks.ts
scripts/test-log-to-diagnostics.ts
scripts/dependency-dag.ts
workflows/phase-a-draft.md
workflows/phase-b-compile.md
workflows/phase-c-test-swarm.md
workflows/phase-d-unsafe-audit.md
workflows/phase-e-cleanup.md
```

Every workflow should specify:

- inputs: which source, logs, and specs to read
- scope: which files can be edited
- forbidden moves: shortcuts that are not allowed
- output: patch, diagnostic, review vote, or task JSON
- gate: command or check that proves the work is done
- reviewer role: what the reviewer must try to falsify

The central lesson is simple: before scaling agents, design the task shape.

