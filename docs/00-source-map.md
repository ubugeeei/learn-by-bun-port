# Source Map

This chapter is a map for studying Bun's Zig-to-Rust rewrite. It collects public GitHub commits, pull requests, review comments, and Jarred Sumner's X/Twitter statements as of 2026-05-15 JST.

## Timeline

| Date | Event | Links | Why it matters |
| --- | --- | --- | --- |
| 2026-05-04 | The Phase-A porting guide is added | [`46d3bc2`](https://github.com/oven-sh/bun/commit/46d3bc29f270fa881dd5730ef1549e88407701a5), [`docs/PORTING.md`](https://github.com/oven-sh/bun/blob/46d3bc29f270fa881dd5730ef1549e88407701a5/docs/PORTING.md), [`scripts/port-batch.ts`](https://github.com/oven-sh/bun/blob/46d3bc29f270fa881dd5730ef1549e88407701a5/scripts/port-batch.ts) | The first step was not "make perfect Rust"; it was "make a structure-preserving draft" |
| 2026-05-05 | Jarred publicly mentions experimenting with Claude Code to port Bun from Zig to Rust | [X status](https://twitter.com/jarredsumner/status/2051595933704761618), [Publickey](https://www.publickey1.jp/blog/26/javascriptbunclaudezigrust.html), [The Register](https://www.theregister.com/software/2026/05/05/anthrophics-bun-team-trials-port-from-zig-to-rust/5222094) | The work starts publicly as an experiment |
| 2026-05-07 | Jarred says Claude Code is doing much of the rewrite work | [X status](https://twitter.com/jarredsumner/status/2052322809670664483), [Publickey](https://www.publickey1.jp/blog/26/javascriptbunclaudezigrust.html) | The interesting object is not only the Rust code, but the agent workflow around it |
| 2026-05-08 | The Rust rewrite PR is opened | [oven-sh/bun#30412](https://github.com/oven-sh/bun/pull/30412) | The PR body summarizes test status, binary size, performance, and memory-safety rationale |
| 2026-05-08 | Jarred discusses performance and binary size | [X status](https://twitter.com/jarredsumner/status/2052667530247131273), [Publickey](https://www.publickey1.jp/blog/26/javascriptbunclaudezigrust.html) | The rewrite is framed as roughly neutral-to-better on speed and smaller on binary size, not as a performance sacrifice |
| 2026-05-09 | Jarred discusses canary test pass rate | [X status](https://twitter.com/jarredsumner/status/2053047748191232310), [X status](https://twitter.com/jarredsumner/status/2053058171338682875), [Publickey](https://www.publickey1.jp/blog/26/javascriptbunclaudezigrust.html) | Test pass rate becomes a public progress metric |
| 2026-05-11 | Jarred states that the last Zig file has been ported and expresses high confidence | [X status](https://twitter.com/jarredsumner/status/2053808438644445230), [X status](https://twitter.com/jarredsumner/status/2053810726968737856), [Publickey](https://www.publickey1.jp/blog/26/javascriptbunclaudezigrust.html) | "Ported" and "fully cleaned up/released" are separate milestones |
| 2026-05-14 | The Rust rewrite PR is merged | [`23427dbc`](https://github.com/oven-sh/bun/commit/23427dbc12fdcff30c23a96a3d6a66d62fdc091d), [oven-sh/bun#30412](https://github.com/oven-sh/bun/pull/30412), [The Register](https://www.theregister.com/devops/2026/05/14/anthropics-bun-rust-rewrite-merged-at-speed-of-ai/5240381) | A million-line-scale addition lands on `main` |
| 2026-05-14 | Stray migration artifacts are deleted | [`19d8ade`](https://github.com/oven-sh/bun/commit/19d8ade2c6c1f0eeae50bd9d7f2a4bf4a2551557) | The deleted `.claude/workflows` and helper scripts reveal the orchestration strategy |
| 2026-05-14 | The format workflow switches from Zig formatting to Rust formatting | [oven-sh/bun#30682](https://github.com/oven-sh/bun/pull/30682) | `zig fmt src` is replaced with `cargo fmt --all` |
| 2026-05-14 | Remaining `.zig` source files and `$zig` macros are removed or renamed | [oven-sh/bun#30683](https://github.com/oven-sh/bun/pull/30683) | Cleanup removes Zig source files that remained as porting references |
| 2026-05-15 | Zig-prefixed identifiers are mechanically renamed | [oven-sh/bun#30747](https://github.com/oven-sh/bun/pull/30747) | The PR is scoped as mechanical renaming, not semantic redesign |
| 2026-05-15 | Post-rewrite security hardening continues | [oven-sh/bun#30722](https://github.com/oven-sh/bun/pull/30722) | The rewrite is followed by memory-safety, parser, HTTP, installer, and bounds hardening |

## Core Primary Links

- Rewrite PR: [oven-sh/bun#30412](https://github.com/oven-sh/bun/pull/30412)
- Merge commit: [`23427dbc12fdcff30c23a96a3d6a66d62fdc091d`](https://github.com/oven-sh/bun/commit/23427dbc12fdcff30c23a96a3d6a66d62fdc091d)
- Delete stray files: [`19d8ade2c6c1f0eeae50bd9d7f2a4bf4a2551557`](https://github.com/oven-sh/bun/commit/19d8ade2c6c1f0eeae50bd9d7f2a4bf4a2551557)
- Phase-A guide commit: [`46d3bc29f270fa881dd5730ef1549e88407701a5`](https://github.com/oven-sh/bun/commit/46d3bc29f270fa881dd5730ef1549e88407701a5)
- Phase-A guide raw: [`docs/PORTING.md` raw](https://github.com/oven-sh/bun/raw/46d3bc29f270fa881dd5730ef1549e88407701a5/docs%2FPORTING.md)
- Port batch script raw: [`scripts/port-batch.ts` raw](https://github.com/oven-sh/bun/raw/46d3bc29f270fa881dd5730ef1549e88407701a5/scripts%2Fport-batch.ts)
- Deleted workflows before cleanup: [`.claude/workflows` at `23427dbc`](https://github.com/oven-sh/bun/tree/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows)
- Deleted scripts before cleanup: [`scripts` at `23427dbc`](https://github.com/oven-sh/bun/tree/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/scripts)

## How To Read Jarred's Public Statements

The individual X/Twitter links are primary statements from the project lead, but they can be hard to view without login or depending on platform behavior. For reliability, read them together with articles that embedded or summarized those posts.

- 2026-05-05 experiment statement: [X status](https://twitter.com/jarredsumner/status/2051595933704761618), [Publickey](https://www.publickey1.jp/blog/26/javascriptbunclaudezigrust.html), [The Register](https://www.theregister.com/software/2026/05/05/anthrophics-bun-team-trials-port-from-zig-to-rust/5222094)
- 2026-05-07 Claude Code rewrite statement: [X status](https://twitter.com/jarredsumner/status/2052322809670664483), [Publickey](https://www.publickey1.jp/blog/26/javascriptbunclaudezigrust.html)
- 2026-05-08 performance and binary-size statement: [X status](https://twitter.com/jarredsumner/status/2052667530247131273), [Publickey](https://www.publickey1.jp/blog/26/javascriptbunclaudezigrust.html)
- 2026-05-09 canary and test pass-rate statements: [X status](https://twitter.com/jarredsumner/status/2053047748191232310), [X status](https://twitter.com/jarredsumner/status/2053058171338682875), [Publickey](https://www.publickey1.jp/blog/26/javascriptbunclaudezigrust.html)
- 2026-05-11 final Zig file and confidence statements: [X status](https://twitter.com/jarredsumner/status/2053808438644445230), [X status](https://twitter.com/jarredsumner/status/2053810726968737856), [Publickey](https://www.publickey1.jp/blog/26/javascriptbunclaudezigrust.html)

## Separate Facts From Inference

The facts GitHub can directly confirm are PR bodies, commit metadata, changed files, review comments, and CI-related descriptions. Jarred's X/Twitter posts are important primary statements, but the design and safety model should be read from the PRs and the deleted workflow files.

This reference uses the following boundary:

- From [#30412](https://github.com/oven-sh/bun/pull/30412): test-suite status, binary size claims, performance framing, compiler/tooling rationale, and continuity of architecture
- From [`19d8ade`](https://github.com/oven-sh/bun/commit/19d8ade2c6c1f0eeae50bd9d7f2a4bf4a2551557): Claude workflows and helper scripts were removed, and the parent commit lets us reconstruct their shape
- From [`46d3bc2`](https://github.com/oven-sh/bun/commit/46d3bc29f270fa881dd5730ef1549e88407701a5): a Phase-A porting guide existed before the full merge
- From X/Twitter: Jarred's public progress reports and confidence signals
- Inference: the exact human/AI work split, the full internal review process, and non-public benchmark details

## The Rewrite In Numbers

- [`23427dbc`](https://github.com/oven-sh/bun/commit/23427dbc12fdcff30c23a96a3d6a66d62fdc091d) appears through GitHub metadata as a merge commit with more than one million added lines.
- [`19d8ade`](https://github.com/oven-sh/bun/commit/19d8ade2c6c1f0eeae50bd9d7f2a4bf4a2551557) changes 80 files and is almost entirely deletion.
- [`46d3bc2`](https://github.com/oven-sh/bun/commit/46d3bc29f270fa881dd5730ef1549e88407701a5) adds `docs/PORTING.md` and `scripts/port-batch.ts`.
- [oven-sh/bun#30683](https://github.com/oven-sh/bun/pull/30683) explicitly says it brings `.zig` files to zero.
- [oven-sh/bun#30747](https://github.com/oven-sh/bun/pull/30747) is described as a mechanical rename touching roughly 1,780 files.

