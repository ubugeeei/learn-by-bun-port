# Rewrite Playbook

You should not copy Bun's rewrite blindly. Bun had unusual conditions: deep maintainer context, a large existing test suite, project-lead judgment, and dense Claude Code orchestration.

Still, the case gives us a useful playbook for large codebase rewrites.

## 0. Document Why The Rewrite Exists

Rewrites are risky. Before writing code, document the reason.

In [#30412](https://github.com/oven-sh/bun/pull/30412), the stated rationale includes memory bugs, flaky tests, compiler-assisted tooling, binary size, performance, and Rust ecosystem leverage. The important part is that the rewrite is tied to concrete project pain, not language preference alone.

For your own project, fill in this table first.

| Item | What to write |
| --- | --- |
| Current pain | crashes, security issues, tooling limits, hiring, build complexity, platform support |
| Expected gains | safety, maintainability, ecosystem, performance, binary size |
| Expected losses | maturity, known behavior, debugging knowledge, contributor familiarity |
| Non-goals | areas that must not be redesigned during the rewrite |
| Success metrics | test pass rate, benchmarks, issue count, binary size, CI time |

The classic warning is Joel Spolsky's [Things You Should Never Do, Part I](https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/). A full rewrite can throw away hard-earned product knowledge. Bun's case does not invalidate that warning. It is better read as an example of trying to control that risk with tests, phase gates, and scoped follow-ups.

## 1. Fix The Source Of Truth

During a migration, the old implementation, new implementation, generated code, tests, and documentation can all drift. Freeze the source of truth early.

Bun's porting guide treats the Zig source as the behavior reference and asks for a structure-preserving Rust draft first. That reduces the room for agents to silently redesign the system.

You need:

- old implementation commit hash
- porting guide
- module map
- type map
- ownership ledger
- public API compatibility list
- test baseline
- benchmark baseline
- generated-code policy
- FFI ABI policy

Related:

- [`docs/PORTING.md`](https://github.com/oven-sh/bun/blob/46d3bc29f270fa881dd5730ef1549e88407701a5/docs/PORTING.md)
- [`phase-a-port.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-a-port.workflow.js)
- [`lifetime-classify.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Flifetime-classify.workflow.js)

## 2. Separate Drafting From Compiling

If the first task is "make the whole new codebase compile", agents tend to patch around uncertainty. Bun separates Phase A drafts from Phase B compile work.

Benefits:

- migration gaps become visible
- old/new correspondence is preserved
- the amount of unresolved work can be measured
- compile errors become a later queue
- reviewers can spot semantic drift more easily

Practical sequence:

1. Place target-language drafts at the same granularity as the old source.
2. Enforce the module map and type map.
3. Record uncertainty with markers and ledgers.
4. Fix compile errors later by crate/module frontier.
5. Keep draft output easy to review against the original.

## 3. Build A Dependency Graph

Without a crate/package/module DAG, agents cannot know where to start. Bun's [`scripts/crate-dag.ts`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/scripts%2Fcrate-dag.ts) and Phase B workflows point in this direction.

Tasks:

- generate the dependency graph
- classify cycles
- compile from leaves upward
- treat real cycles as design work
- separate type-only dependencies from runtime dependencies

Related workflows:

- [`phase-b0-cyclebreak.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-b0-cyclebreak.workflow.js)
- [`phase-b1-tier.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-b1-tier.workflow.js)
- [`phase-b2-cycle.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-b2-cycle.workflow.js)

## 4. Turn Compile Errors Into A Queue

In a large rewrite, build failure is not just a failure. It is a work queue.

Practice:

- parse build logs into structured data
- group errors by file, module, and category
- limit the file set each task may edit
- turn repeated error classes into strategies
- rerun the frontier after each round

Related:

- [`phase-d-build-queue.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-d-build-queue.workflow.js)
- [`scripts/ci-errors-to-tasks.ts`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/scripts%2Fci-errors-to-tasks.ts)
- [`scripts/ci-log-to-results-json.ts`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/scripts%2Fci-log-to-results-json.ts)

## 5. Add Baseline Differential Tests

Testing only the new implementation is not enough. Run the same inputs against the old and new systems and compare the difference.

Bun's [`phase-g-test-swarm-v3.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-g-test-swarm-v3.workflow.js) includes the idea of comparing against a system Bun baseline.

For your own project:

- fix old and new binaries/libraries
- run both in the same environment
- compare stdout, stderr, exit code, files, and side effects
- normalize nondeterminism
- maintain a known-divergence list
- pass per-test diagnostics to agents

## 6. Put Unsafe And FFI On A Separate Track

The most dangerous conclusion is "it is Rust now, so it is safe." FFI, raw pointers, uninitialized memory, transmute, and manual lifetime tricks can preserve old risks inside new code.

Bun separates unsafe work into its own phases:

- [`phase-d-unsafe-audit.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-d-unsafe-audit.workflow.js)
- [`phase-f-accessor-sweep.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-f-accessor-sweep.workflow.js)
- [`phase-h-unsafe-wrap.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-h-unsafe-wrap.workflow.js)
- [Rustonomicon: FFI](https://doc.rust-lang.org/nomicon/ffi.html)
- [Rust Unsafe Code Guidelines](https://rust-lang.github.io/unsafe-code-guidelines/)

Safety tasks should not be mixed with ordinary compile fixes. Using `unsafe` to make code compile and reviewing `unsafe` for soundness are different jobs.

## 7. Separate Mechanical Change From Semantic Change

Bun's follow-up PRs are good examples of scope control.

- [#30682](https://github.com/oven-sh/bun/pull/30682): switch the format workflow to `cargo fmt --all`
- [#30683](https://github.com/oven-sh/bun/pull/30683): remove remaining `.zig` files and rename `$zig` / `JS2Zig__` names
- [#30747](https://github.com/oven-sh/bun/pull/30747): mechanically rename Zig-prefixed identifiers
- [#30722](https://github.com/oven-sh/bun/pull/30722): harden reachable security findings

The interesting part is what does not get mixed in: FFI redesign, Python style cleanup, and unrelated hooks are kept out of mechanical rename PRs.

Reference comments:

- [#30683 comment: `.rs` siblings are not codegen inputs](https://github.com/oven-sh/bun/pull/30683#discussion_r3244299963)
- [#30683 comment: leftover generators need more than path swap](https://github.com/oven-sh/bun/pull/30683#discussion_r3244300199)
- [#30683 comment: dead `.zig` codegen outputs dropped](https://github.com/oven-sh/bun/pull/30683#discussion_r3244660815)
- [#30747 comment: PR description residual, no code issue](https://github.com/oven-sh/bun/pull/30747#discussion_r3245491003)
- [#30747 comment: Python style pass out of scope](https://github.com/oven-sh/bun/pull/30747#discussion_r3245492164)
- [#30747 comment: FFI design refactor out of scope](https://github.com/oven-sh/bun/pull/30747#discussion_r3245492407)
- [#30747 comment: docs update scope](https://github.com/oven-sh/bun/pull/30747#discussion_r3245492553)
- [#30747 comment: VSCode/Claude hooks out of scope](https://github.com/oven-sh/bun/pull/30747#discussion_r3245493781)

## 8. Separate Main Merge From Release

As of 2026-05-15 JST, the Rust rewrite had been merged into `main`, but the latest visible GitHub release was [Bun v1.3.14](https://github.com/oven-sh/bun/releases/tag/bun-v1.3.14). [#30412](https://github.com/oven-sh/bun/pull/30412) describes trying the rewrite through canary builds while cleanup and optimization continue.

These are different milestones:

- experiment
- draft port
- compile green
- test pass threshold
- canary
- main merge
- cleanup PR
- security hardening
- stable release
- old implementation removal

## 9. Common Failure Modes

- redesigning architecture during the port
- mixing mechanical rename with semantic refactor
- adding `unsafe` to satisfy the compiler and forgetting to audit it
- fixing tests for the new implementation without comparing against the old implementation
- leaving generated-code source of truth ambiguous
- deleting the old implementation too early
- letting agents edit unbounded file sets
- using review votes without specifying what reviewers must falsify
- postponing benchmarks and binary-size checks
- leaving docs and error messages with old language names

## 10. Minimum Viable Rewrite Plan

For a smaller project, start here:

1. Write `docs/PORTING.md`.
2. Create an old-to-new module map.
3. Create a pointer and ownership ledger.
4. Produce a Phase A draft for one module.
5. Make one package or crate compile.
6. Add ten old/new differential tests.
7. Create an unsafe audit checklist.
8. Isolate rename and cleanup into separate PRs.
9. Put security review on a separate track.
10. Write a release plan separately from the main merge plan.

Even without Bun's scale, the method transfers. The first goal is not "move everything"; it is "prove that the migration process is controllable."

