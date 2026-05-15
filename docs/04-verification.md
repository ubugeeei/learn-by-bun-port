# Verification

The success of a large rewrite depends less on the volume of ported code and more on the verification design. Bun's case shows compile gates, test swarms, baseline comparisons, unsafe audits, CI task extraction, and mechanical cleanup as separate layers.

## Verification Layers

| Layer | Goal | Bun reference |
| --- | --- | --- |
| Compile | Confirm the Rust code can be checked and built | [`phase-b1-tier`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-b1-tier.workflow.js), [`phase-d-build-queue`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-d-build-queue.workflow.js) |
| Behavior | Confirm old and new behavior match | [`phase-g-test-swarm-v3`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-g-test-swarm-v3.workflow.js) |
| Panic | Find and deduplicate runtime panics | [`phase-c-panic-swarm`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-c-panic-swarm.workflow.js) |
| Unsafe | Localize and audit memory-safety risk | [`phase-d-unsafe-audit`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-d-unsafe-audit.workflow.js), [`phase-h-unsafe-wrap`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-h-unsafe-wrap.workflow.js) |
| CI | Convert external failures into tasks | [`categorize-ci-failures.ts`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/scripts%2Fcategorize-ci-failures.ts), [`ci-errors-to-tasks.ts`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/scripts%2Fci-errors-to-tasks.ts) |
| Cleanup | Remove old-language residue and generated leftovers | [#30682](https://github.com/oven-sh/bun/pull/30682), [#30683](https://github.com/oven-sh/bun/pull/30683), [#30747](https://github.com/oven-sh/bun/pull/30747) |
| Security | Harden reachable issues after the rewrite | [#30722](https://github.com/oven-sh/bun/pull/30722) |

## Compile Gate

A compile gate should advance one dependency frontier at a time, not merely demand that the entire new workspace be green on day one.

Check:

- package or crate-level `check`
- full workspace `check`
- target-triple-specific checks
- generated-code builds
- optional feature combinations
- warning policy

Relevant Bun PRs:

- [#30412](https://github.com/oven-sh/bun/pull/30412) is the rewrite itself
- [#30682](https://github.com/oven-sh/bun/pull/30682) moves the format workflow to Rust
- [#30683](https://github.com/oven-sh/bun/pull/30683) verifies build, codegen, Ninja, and Cargo after removing `.zig` residue
- [#30747](https://github.com/oven-sh/bun/pull/30747) lists checks around `cargo check`, platform targets, build, and ban-word searches

## Test Swarm

Bun's workflows shard tests, produce per-file diagnostics, and compare against a baseline. That is a better model than asking one agent to debug an enormous red test suite.

For your own test swarm:

1. Fix the old binary or library version.
2. Build the new artifact once per round.
3. Shard tests by file, suite, or feature area.
4. Normalize stdout, stderr, exit code, snapshots, and side effects.
5. Store per-file diagnostics.
6. Give fix agents diagnostics, source, and spec, not an unlimited mandate.
7. Have verify agents compare old/new behavior against the spec.

Related:

- [`phase-e-test-bringup.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-e-test-bringup.workflow.js)
- [`phase-f-test-swarm.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows/phase-f-test-swarm.workflow.js)
- [`phase-g-test-swarm-v3.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-g-test-swarm-v3.workflow.js)
- [`scripts/test-scoreboard.sh`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/scripts%2Ftest-scoreboard.sh)

## Panic Swarm

Runtime panics should be a separate queue from ordinary test failures. Panics often share root causes, and deduplication can reveal the real repair units.

Workflow:

- [`phase-c-panic-swarm.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-c-panic-swarm.workflow.js)

Practice:

- build a command corpus
- normalize panic messages and backtraces
- deduplicate by panic site, top frame, and input class
- create tasks by root cause
- keep panic fixes separate from behavior fixes

## Unsafe Audit

Rust `unsafe` is where migration debt becomes densest. Bun's workflow treats unsafe reduction as a pattern-based audit rather than a single giant task.

Audit categories:

- FFI calls
- raw pointer dereferences
- raw slice creation
- uninitialized memory
- `transmute`
- detached lifetimes
- `Box::from_raw` / `into_raw`
- container-of patterns
- C strings
- atomic pointers
- manual `Send` / `Sync`
- aliasing across the JS engine and Rust

References:

- [`phase-d-unsafe-audit.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-d-unsafe-audit.workflow.js)
- [`phase-h-unsafe-wrap.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-h-unsafe-wrap.workflow.js)
- [Rustonomicon](https://doc.rust-lang.org/nomicon/)
- [Rustonomicon: FFI](https://doc.rust-lang.org/nomicon/ffi.html)
- [Rust Unsafe Code Guidelines](https://rust-lang.github.io/unsafe-code-guidelines/)
- [Rust Reference: Behavior considered undefined](https://doc.rust-lang.org/reference/behavior-considered-undefined.html)

## Review Checklist

For a large rewrite, "read the whole diff" is not a workable review strategy. Review by falsification target.

Porting parity:

- Does the Rust code preserve the original control flow?
- Did error handling change?
- Did allocator ownership change?
- Were platform conditionals dropped?
- Is generated-code source of truth still clear?

Rust safety:

- Does each `unsafe` block have a stated invariant?
- Is nullability represented correctly?
- Is `&mut` being used where aliases may exist?
- Does the FFI ABI match?
- Can a panic cross an FFI boundary?

Testing:

- Is there an old/new baseline?
- Is known divergence tracked separately from failure?
- Are flaky tests separated from regressions?
- Are benchmark conditions comparable?
- Are platform-specific tests still covered?

Scope:

- Did a mechanical rename include semantic change?
- Did a cleanup PR smuggle in design refactoring?
- Did style cleanup mix with behavior fixes?
- Did documentation and error messages follow the rename?

## Follow-Up PRs As Verification Examples

[#30683](https://github.com/oven-sh/bun/pull/30683) removes remaining `.zig` files and Zig-oriented macro/symbol names. The PR body separates deletion, renaming, codegen updates, and verification.

Related comments:

- [`.rs` siblings are not codegen inputs](https://github.com/oven-sh/bun/pull/30683#discussion_r3244299963)
- [leftover generators need more than path swap](https://github.com/oven-sh/bun/pull/30683#discussion_r3244300199)
- [dead `.zig` codegen outputs dropped](https://github.com/oven-sh/bun/pull/30683#discussion_r3244660815)

[#30747](https://github.com/oven-sh/bun/pull/30747) is a mechanical rename of Zig-prefixed identifiers. Its review comments are valuable because they say what belongs outside the PR.

Related comments:

- [PR description residual](https://github.com/oven-sh/bun/pull/30747#discussion_r3245491003)
- [Python style pass out of scope](https://github.com/oven-sh/bun/pull/30747#discussion_r3245492164)
- [FFI design refactor out of scope](https://github.com/oven-sh/bun/pull/30747#discussion_r3245492407)
- [docs update scope](https://github.com/oven-sh/bun/pull/30747#discussion_r3245492553)
- [VSCode/Claude hooks out of scope](https://github.com/oven-sh/bun/pull/30747#discussion_r3245493781)

[#30722](https://github.com/oven-sh/bun/pull/30722) is useful as a post-rewrite security-hardening example. It groups reachable findings across memory safety and lifetimes, input bounds, resource caps, parser correctness, auth, and traversal.

## Verification Plan Template

```md
# Verification plan

## Compile
- [ ] leaf package check
- [ ] workspace check
- [ ] generated code build
- [ ] platform target check

## Behavior
- [ ] old/new binary fixed
- [ ] differential runner
- [ ] known divergence list
- [ ] per-test diagnostics

## Runtime
- [ ] panic corpus
- [ ] crash deduplication
- [ ] resource leak checks
- [ ] timeout policy

## Safety
- [ ] unsafe inventory
- [ ] FFI ABI checklist
- [ ] ownership ledger review
- [ ] safe wrapper plan

## Cleanup
- [ ] old-language file search
- [ ] old-language identifier search
- [ ] formatter migration
- [ ] docs rename

## Release
- [ ] canary
- [ ] rollback path
- [ ] performance baseline
- [ ] user-visible migration notes
```

