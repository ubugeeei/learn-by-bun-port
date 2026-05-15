# Link Catalog

This chapter is a dense link catalog for studying Bun's rewrite. Some links intentionally repeat sources from earlier chapters so that this page can work as a standalone index.

## Bun Primary Links

- [oven-sh/bun repository](https://github.com/oven-sh/bun)
- [oven-sh/bun commits](https://github.com/oven-sh/bun/commits/main)
- [oven-sh/bun pull requests](https://github.com/oven-sh/bun/pulls)
- [Bun releases](https://github.com/oven-sh/bun/releases)
- [Bun v1.3.14 release](https://github.com/oven-sh/bun/releases/tag/bun-v1.3.14)
- [Bun documentation](https://bun.sh/docs)
- [Bun blog](https://bun.sh/blog)

## Rewrite Commits And PRs

- [#30412: Rewrite Bun in Rust](https://github.com/oven-sh/bun/pull/30412)
- [`23427dbc`: Rewrite Bun in Rust (#30412)](https://github.com/oven-sh/bun/commit/23427dbc12fdcff30c23a96a3d6a66d62fdc091d)
- [`19d8ade`: Delete stray files](https://github.com/oven-sh/bun/commit/19d8ade2c6c1f0eeae50bd9d7f2a4bf4a2551557)
- [`46d3bc2`: docs: add Phase-A porting guide](https://github.com/oven-sh/bun/commit/46d3bc29f270fa881dd5730ef1549e88407701a5)
- [`docs/PORTING.md` at `46d3bc2`](https://github.com/oven-sh/bun/blob/46d3bc29f270fa881dd5730ef1549e88407701a5/docs/PORTING.md)
- [`docs/PORTING.md` raw](https://github.com/oven-sh/bun/raw/46d3bc29f270fa881dd5730ef1549e88407701a5/docs%2FPORTING.md)
- [`scripts/port-batch.ts` at `46d3bc2`](https://github.com/oven-sh/bun/blob/46d3bc29f270fa881dd5730ef1549e88407701a5/scripts/port-batch.ts)
- [`scripts/port-batch.ts` raw](https://github.com/oven-sh/bun/raw/46d3bc29f270fa881dd5730ef1549e88407701a5/scripts%2Fport-batch.ts)

## Follow-Up PRs

- [#30682: ci: replace zig fmt with cargo fmt --all in the format workflow](https://github.com/oven-sh/bun/pull/30682)
- [#30682 comment: rustfmt.toml ignores vendor](https://github.com/oven-sh/bun/pull/30682#issuecomment-4449728452)
- [#30683: Remove `.zig` source files; rename `$zig` macros to `$rust`](https://github.com/oven-sh/bun/pull/30683)
- [#30683 comment: `.rs` siblings are not codegen inputs](https://github.com/oven-sh/bun/pull/30683#discussion_r3244299963)
- [#30683 comment: leftover generators need more than path swap](https://github.com/oven-sh/bun/pull/30683#discussion_r3244300199)
- [#30683 comment: dead `.zig` codegen outputs dropped](https://github.com/oven-sh/bun/pull/30683#discussion_r3244660815)
- [#30747: Rename Zig-prefixed identifiers to Bun/Rust equivalents](https://github.com/oven-sh/bun/pull/30747)
- [#30747 comment: PR description residual](https://github.com/oven-sh/bun/pull/30747#discussion_r3245491003)
- [#30747 comment: Python style pass out of scope](https://github.com/oven-sh/bun/pull/30747#discussion_r3245492164)
- [#30747 comment: FFI design refactor out of scope](https://github.com/oven-sh/bun/pull/30747#discussion_r3245492407)
- [#30747 comment: docs update scope](https://github.com/oven-sh/bun/pull/30747#discussion_r3245492553)
- [#30747 comment: VSCode/Claude hooks out of scope](https://github.com/oven-sh/bun/pull/30747#discussion_r3245493781)
- [#30722: Harden 36 reachable security findings across runtime, install, parsers, http](https://github.com/oven-sh/bun/pull/30722)

## Deleted Claude Workflows

- [Workflow tree at `23427dbc`](https://github.com/oven-sh/bun/tree/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows)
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

## Deleted Helper Scripts

- [`scripts` tree at `23427dbc`](https://github.com/oven-sh/bun/tree/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/scripts)
- [`categorize-ci-failures.ts`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/scripts%2Fcategorize-ci-failures.ts)
- [`ci-errors-to-tasks.ts`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/scripts%2Fci-errors-to-tasks.ts)
- [`ci-log-to-results-json.ts`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/scripts%2Fci-log-to-results-json.ts)
- [`crate-dag.ts`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/scripts%2Fcrate-dag.ts)
- [`test-scoreboard.sh`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/scripts%2Ftest-scoreboard.sh)

## Jarred Sumner X/Twitter Links

- [2026-05-05: Claude Code and Bun Zig-to-Rust experiment](https://twitter.com/jarredsumner/status/2051595933704761618)
- [2026-05-07: Claude Code rewriting Bun from Zig to Rust](https://twitter.com/jarredsumner/status/2052322809670664483)
- [2026-05-08: performance, binary size, canary timing](https://twitter.com/jarredsumner/status/2052667530247131273)
- [2026-05-09: canary test pass rate](https://twitter.com/jarredsumner/status/2053047748191232310)
- [2026-05-09: why Rust and metrics](https://twitter.com/jarredsumner/status/2053058171338682875)
- [2026-05-11: last Zig file ported](https://twitter.com/jarredsumner/status/2053808438644445230)
- [2026-05-11: confidence after files/tests](https://twitter.com/jarredsumner/status/2053810726968737856)

## Articles And Discussion

- [Publickey: Japanese coverage of Bun, Claude Code, Zig, and Rust](https://www.publickey1.jp/blog/26/javascriptbunclaudezigrust.html)
- [The Register: Anthropic's Bun team trials port from Zig to Rust](https://www.theregister.com/software/2026/05/05/anthrophics-bun-team-trials-port-from-zig-to-rust/5222094)
- [The Register: Bun Rust rewrite merged at speed of AI](https://www.theregister.com/devops/2026/05/14/anthropics-bun-rust-rewrite-merged-at-speed-of-ai/5240381)
- [Hacker News discussion](https://news.ycombinator.com/item?id=48073680)

## Anthropic And Claude Code

- [Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code)
- [Anthropic documentation](https://docs.anthropic.com/)
- [Claude Code overview](https://docs.anthropic.com/en/docs/claude-code/overview)
- [Claude Code common workflows](https://docs.anthropic.com/en/docs/claude-code/common-workflows)

## Rust References

- [Rust language](https://www.rust-lang.org/)
- [The Rust Book](https://doc.rust-lang.org/book/)
- [The Rust Reference](https://doc.rust-lang.org/reference/)
- [Rustonomicon](https://doc.rust-lang.org/nomicon/)
- [Rustonomicon: FFI](https://doc.rust-lang.org/nomicon/ffi.html)
- [Rust Unsafe Code Guidelines](https://rust-lang.github.io/unsafe-code-guidelines/)
- [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/)
- [Cargo Book](https://doc.rust-lang.org/cargo/)
- [cargo check](https://doc.rust-lang.org/cargo/commands/cargo-check.html)
- [cargo fmt](https://doc.rust-lang.org/cargo/commands/cargo-fmt.html)
- [rustfmt](https://github.com/rust-lang/rustfmt)
- [Clippy](https://github.com/rust-lang/rust-clippy)
- [Miri](https://github.com/rust-lang/miri)
- [Rust FFI Omnibus](https://jakegoulding.com/rust-ffi-omnibus/)

## Zig References

- [Zig language](https://ziglang.org/)
- [Zig documentation](https://ziglang.org/documentation/master/)
- [Zig GitHub repository](https://github.com/ziglang/zig)
- [Zig build system](https://ziglang.org/learn/build-system/)

## Rewrite And Migration Literature

- [Joel Spolsky: Things You Should Never Do, Part I](https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/)
- [Martin Fowler: Strangler Fig Application](https://martinfowler.com/bliki/StranglerFigApplication.html)
- [C2Rust](https://github.com/immunant/c2rust)
- [C2Rust manual](https://c2rust.com/manual/)
- [DARPA TRACTOR](https://www.darpa.mil/research/programs/translating-all-c-to-rust)
- [Go 1.5 release notes](https://go.dev/doc/go1.5)
- [Coccinelle](https://coccinelle.gitlabpages.inria.fr/website/)
- [CISA: Secure by Design - Choosing Memory Safe Programming Languages](https://www.cisa.gov/resources-tools/resources/secure-by-design-choosing-memory-safe-programming-languages)
- [ONCD: Back to the Building Blocks](https://www.whitehouse.gov/wp-content/uploads/2024/02/Final-ONCD-Technical-Report.pdf)

## GitHub And CI References

- [GitHub Actions documentation](https://docs.github.com/en/actions)
- [GitHub Pull requests documentation](https://docs.github.com/en/pull-requests)
- [GitHub code review documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests)
- [git worktree documentation](https://git-scm.com/docs/git-worktree)
- [git bisect documentation](https://git-scm.com/docs/git-bisect)

## Search Queries Worth Re-Running

These are useful when refreshing this reference after 2026-05-15.

```text
site:github.com/oven-sh/bun "Rewrite Bun in Rust"
site:github.com/oven-sh/bun "Delete stray files" "19d8ade"
site:github.com/oven-sh/bun ".claude/workflows" "phase-g-test-swarm-v3"
site:github.com/oven-sh/bun "docs/PORTING.md" "Zig" "Rust"
site:twitter.com/jarredsumner "Bun" "Rust" "Zig" "Claude Code"
site:x.com/jarredsumner "Bun" "Rust" "Zig" "Claude Code"
site:github.com/oven-sh/bun "JS2Zig" "JS2Rust"
site:github.com/oven-sh/bun "cargo fmt --all" "zig fmt"
```

