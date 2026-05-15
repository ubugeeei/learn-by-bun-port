# Learn by Bun Port

This repository is a reference guide for studying Bun's large Zig-to-Rust rewrite as a case study in AI-assisted codebase migration.

The intended reader is an engineer who wants to learn how to move a large system across languages: what to freeze, what to automate, what to review manually, and how to keep the rewrite verifiable. The material is split into GitHub-friendly Markdown chapters.

## Author Note

These are personal notes for studying large-scale code rewrites. The text in this repository was written entirely by GPT-5.5 for that personal reference purpose.

## Reading Order

1. [Source Map](docs/00-source-map.md) - key commits, PRs, Jarred's public statements, and the timeline
2. [Porting Guide](docs/01-porting-guide.md) - the structure of Bun's migration guide and the deleted surrounding artifacts
3. [Claude Workflows](docs/02-claude-workflows.md) - what the deleted `.claude/workflows` and helper scripts reveal about AI orchestration
4. [Rewrite Playbook](docs/03-rewrite-playbook.md) - a generalized playbook for large rewrites, extracted from the Bun case
5. [Verification](docs/04-verification.md) - tests, CI, unsafe audits, differential checks, and review gates
6. [Risks And Governance](docs/05-risks-and-governance.md) - technical risk, organizational risk, and AI-generated code governance
7. [Link Catalog](docs/06-link-catalog.md) - GitHub, X/Twitter, articles, docs, and related reading

## Primary Sources To Start With

- Main Rust rewrite PR: [oven-sh/bun#30412: Rewrite Bun in Rust](https://github.com/oven-sh/bun/pull/30412)
- Merge commit on `main`: [`23427dbc`: Rewrite Bun in Rust (#30412)](https://github.com/oven-sh/bun/commit/23427dbc12fdcff30c23a96a3d6a66d62fdc091d)
- The deletion commit referenced by the prompt: [`19d8ade`: Delete stray files](https://github.com/oven-sh/bun/commit/19d8ade2c6c1f0eeae50bd9d7f2a4bf4a2551557)
- Porting guide commit: [`46d3bc2`: docs: add Phase-A porting guide](https://github.com/oven-sh/bun/commit/46d3bc29f270fa881dd5730ef1549e88407701a5)
- Deleted workflow tree before cleanup: [`.claude/workflows` at `23427dbc`](https://github.com/oven-sh/bun/tree/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude/workflows)
- Follow-up that removes remaining `.zig` source files: [oven-sh/bun#30683](https://github.com/oven-sh/bun/pull/30683)
- Follow-up mechanical rename of Zig-prefixed identifiers: [oven-sh/bun#30747](https://github.com/oven-sh/bun/pull/30747)
- Format workflow migration from Zig to Rust: [oven-sh/bun#30682](https://github.com/oven-sh/bun/pull/30682)
- Post-rewrite security hardening: [oven-sh/bun#30722](https://github.com/oven-sh/bun/pull/30722)

## Scope And Interpretation

This reference is based on public information available on 2026-05-15 JST. At that point, the Rust rewrite had been merged into Bun's `main` branch. The latest GitHub release visible at the time was [Bun v1.3.14](https://github.com/oven-sh/bun/releases/tag/bun-v1.3.14), and the rewrite PR described the Rust version as something to try through canary builds while follow-up cleanup and optimization continued.

One important correction: [`19d8ade`](https://github.com/oven-sh/bun/commit/19d8ade2c6c1f0eeae50bd9d7f2a4bf4a2551557) is best read as the cleanup commit that removed Claude workflows, helper scripts, and stray Rust files that surrounded the migration. The porting guide itself is preserved in [`46d3bc2`](https://github.com/oven-sh/bun/commit/46d3bc29f270fa881dd5730ef1549e88407701a5), especially [`docs/PORTING.md`](https://github.com/oven-sh/bun/blob/46d3bc29f270fa881dd5730ef1549e88407701a5/docs/PORTING.md).
