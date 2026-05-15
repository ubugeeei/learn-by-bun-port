# Risks And Governance

Bun's rewrite is impressive, but the wrong lesson would be "AI can rewrite huge codebases, so rewrites are easy now." The more useful lesson is that the rewrite combined maintainer context, a large test suite, phase gates, cleanup PRs, unsafe audits, scope control, and public communication.

This chapter separates technical risk from governance risk.

## Rewrites Are Dangerous By Default

Full rewrites carry familiar risks:

- losing product knowledge encoded in the old code
- dropping compatibility details
- breaking bug-for-bug behavior
- changing performance profiles
- invalidating contributor knowledge
- freezing releases for too long
- maintaining old and new implementations at once

Classic references:

- Joel Spolsky: [Things You Should Never Do, Part I](https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/)
- Martin Fowler: [Strangler Fig Application](https://martinfowler.com/bliki/StranglerFigApplication.html)

Bun is close to a full rewrite, but that does not make full rewrites generally safe. In many systems, a strangler-style migration, module-by-module migration, or compatibility-layer approach is safer.

## What Makes Bun Unusual

When generalizing from Bun, keep these special conditions in mind:

- the project lead had deep runtime context
- the existing test suite was large
- performance and binary size were treated as core metrics
- the PRs and follow-up work are public
- the Claude workflows were phase-based and review-oriented
- the Rust rationale was tied to memory safety, tooling, and ecosystem leverage
- Zig references were not erased immediately; porting references and cleanup phases existed

Related:

- [#30412: Rewrite Bun in Rust](https://github.com/oven-sh/bun/pull/30412)
- [`23427dbc`: merge commit](https://github.com/oven-sh/bun/commit/23427dbc12fdcff30c23a96a3d6a66d62fdc091d)
- [`19d8ade`: Delete stray files](https://github.com/oven-sh/bun/commit/19d8ade2c6c1f0eeae50bd9d7f2a4bf4a2551557)
- [#30683: Remove `.zig` source files](https://github.com/oven-sh/bun/pull/30683)
- [#30747: Rename Zig-prefixed identifiers](https://github.com/oven-sh/bun/pull/30747)

## AI-Generated Code Governance

AI-assisted rewrites add issues beyond technical correctness:

- provenance of generated code
- license and copyright review
- compatibility with upstream AI-contribution policies
- reviewer capacity for very large diffs
- where independent security review happens
- whether AI workflow files and scratch artifacts stay in the repository
- how much of the process is explained publicly

The Bun and Zig context also surfaced ecosystem-level tension around AI-generated contributions.

- [The Register: Anthropic's Bun team trials port from Zig to Rust](https://www.theregister.com/software/2026/05/05/anthrophics-bun-team-trials-port-from-zig-to-rust/5222094)
- [The Register: Bun Rust rewrite merged at speed of AI](https://www.theregister.com/devops/2026/05/14/anthropics-bun-rust-rewrite-merged-at-speed-of-ai/5240381)
- [Publickey: Bun and Claude Code coverage](https://www.publickey1.jp/blog/26/javascriptbunclaudezigrust.html)

## Rust Does Not Automatically Mean Safe

Rust is a strong memory-safety language, but a rewrite can preserve old risks through `unsafe`, FFI, manual ownership, generated code, and old ABIs.

Safety governance needs:

- unsafe inventory
- unsafe wrapper policy
- FFI ABI checklist
- nullability and lifetime ledger
- sanitizer, fuzzing, and property-test plans
- independent security review phase
- post-merge hardening PRs

Related:

- [`phase-d-unsafe-audit.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-d-unsafe-audit.workflow.js)
- [`phase-h-unsafe-wrap.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-h-unsafe-wrap.workflow.js)
- [#30722: Harden 36 reachable security findings](https://github.com/oven-sh/bun/pull/30722)
- [Rust Unsafe Code Guidelines](https://rust-lang.github.io/unsafe-code-guidelines/)
- [Rustonomicon: FFI](https://doc.rust-lang.org/nomicon/ffi.html)
- [CISA: Secure by Design - Choosing Memory Safe Programming Languages](https://www.cisa.gov/resources-tools/resources/secure-by-design-choosing-memory-safe-programming-languages)
- [ONCD: Back to the Building Blocks](https://www.whitehouse.gov/wp-content/uploads/2024/02/Final-ONCD-Technical-Report.pdf)

## Scope Governance

Bun's follow-up PRs are strong examples of scope control.

Good scope examples:

- change only the format workflow: [#30682](https://github.com/oven-sh/bun/pull/30682)
- remove old `.zig` files and `$zig` names: [#30683](https://github.com/oven-sh/bun/pull/30683)
- mechanically rename Zig-prefixed identifiers: [#30747](https://github.com/oven-sh/bun/pull/30747)
- harden security findings separately: [#30722](https://github.com/oven-sh/bun/pull/30722)

Scope-protecting review comments:

- [#30747: Python style pass is out of scope](https://github.com/oven-sh/bun/pull/30747#discussion_r3245492164)
- [#30747: FFI design refactor is out of scope](https://github.com/oven-sh/bun/pull/30747#discussion_r3245492407)
- [#30747: VSCode/Claude hooks are out of scope](https://github.com/oven-sh/bun/pull/30747#discussion_r3245493781)

## Release Governance

"Merged" and "released" are separate states.

Milestones:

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

As of 2026-05-15 JST, the main merge and follow-up PRs were visible. The latest visible GitHub release was [Bun v1.3.14](https://github.com/oven-sh/bun/releases/tag/bun-v1.3.14), while [#30412](https://github.com/oven-sh/bun/pull/30412) described the Rust rewrite in the context of canary use, cleanup, and optimization.

## Decision Framework

Before deciding to rewrite, answer these questions.

| Question | If yes | If no |
| --- | --- | --- |
| Do you have an old behavior baseline? | Differential tests are possible | Compatibility becomes guesswork |
| Can you explain the target ownership model? | You can build a ledger | `unsafe` will spread |
| Is the module graph visible? | You can define frontiers | Everything depends on everything |
| Can CI failures become tasks? | Agents can work in parallel | Humans read logs manually |
| Can mechanical changes be isolated? | Review is tractable | Semantic drift hides in rename PRs |
| Can security review be a separate phase? | Safety debt becomes visible | The team may overtrust Rust |
| Is there a rollback path? | Canary release is realistic | Release risk is high |

## Related Migration Literature

- [C2Rust](https://github.com/immunant/c2rust) - C-to-Rust translation tooling
- [DARPA TRACTOR](https://www.darpa.mil/research/programs/translating-all-c-to-rust) - program around translating C to Rust
- [Go 1.5 release notes](https://go.dev/doc/go1.5) - useful historical reference for toolchain implementation migration
- [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/)
- [Cargo Book](https://doc.rust-lang.org/cargo/)
- [rustfmt](https://github.com/rust-lang/rustfmt)
- [Clippy](https://github.com/rust-lang/rust-clippy)
- [Coccinelle](https://coccinelle.gitlabpages.inria.fr/website/) - useful background for semantic patching

## Governance Checklist

```md
# Rewrite governance checklist

## Policy
- [ ] AI-generated code policy
- [ ] license/provenance policy
- [ ] contribution disclosure policy
- [ ] security review owner

## Scope
- [ ] rewrite PR
- [ ] format PR
- [ ] mechanical rename PR
- [ ] generated code PR
- [ ] security hardening PR

## Verification
- [ ] old/new baseline
- [ ] test pass threshold
- [ ] benchmark threshold
- [ ] unsafe audit
- [ ] release rollback

## Communication
- [ ] why rewrite
- [ ] what changed
- [ ] what did not change
- [ ] canary instructions
- [ ] known gaps
```

