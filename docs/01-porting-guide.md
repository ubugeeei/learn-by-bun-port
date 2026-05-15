# Porting Guide

The most useful document for studying Bun's rewrite is [`docs/PORTING.md`](https://github.com/oven-sh/bun/blob/46d3bc29f270fa881dd5730ef1549e88407701a5/docs/PORTING.md), added in [`46d3bc2`](https://github.com/oven-sh/bun/commit/46d3bc29f270fa881dd5730ef1549e88407701a5). The deleted `.claude/workflows` in [`19d8ade`](https://github.com/oven-sh/bun/commit/19d8ade2c6c1f0eeae50bd9d7f2a4bf4a2551557) appear to be built around this porting guide.

## Entry Links

- Guide commit: [`46d3bc2`: docs: add Phase-A porting guide](https://github.com/oven-sh/bun/commit/46d3bc29f270fa881dd5730ef1549e88407701a5)
- Guide blob: [`docs/PORTING.md`](https://github.com/oven-sh/bun/blob/46d3bc29f270fa881dd5730ef1549e88407701a5/docs/PORTING.md)
- Guide raw: [`docs/PORTING.md` raw](https://github.com/oven-sh/bun/raw/46d3bc29f270fa881dd5730ef1549e88407701a5/docs%2FPORTING.md)
- Batch script: [`scripts/port-batch.ts`](https://github.com/oven-sh/bun/blob/46d3bc29f270fa881dd5730ef1549e88407701a5/scripts/port-batch.ts)
- Batch script raw: [`scripts/port-batch.ts` raw](https://github.com/oven-sh/bun/raw/46d3bc29f270fa881dd5730ef1549e88407701a5/scripts%2Fport-batch.ts)

## Structure Of The Guide

`docs/PORTING.md` is not just a Zig-to-Rust cheat sheet. It is a migration contract for agents and humans: phases, forbidden shortcuts, output format, ownership uncertainty, and type mapping are all part of the document.

Key sections:

- [`Ground rules`](https://github.com/oven-sh/bun/blob/46d3bc29f270fa881dd5730ef1549e88407701a5/docs/PORTING.md#ground-rules)
- [`Crate map`](https://github.com/oven-sh/bun/blob/46d3bc29f270fa881dd5730ef1549e88407701a5/docs/PORTING.md#crate-map)
- [`Type map`](https://github.com/oven-sh/bun/blob/46d3bc29f270fa881dd5730ef1549e88407701a5/docs/PORTING.md#type-map)
- [`Idiom map`](https://github.com/oven-sh/bun/blob/46d3bc29f270fa881dd5730ef1549e88407701a5/docs/PORTING.md#idiom-map)
- [`Comptime reflection`](https://github.com/oven-sh/bun/blob/46d3bc29f270fa881dd5730ef1549e88407701a5/docs/PORTING.md#comptime-reflection)
- [`Strings`](https://github.com/oven-sh/bun/blob/46d3bc29f270fa881dd5730ef1549e88407701a5/docs/PORTING.md#strings)
- [`Allocators`](https://github.com/oven-sh/bun/blob/46d3bc29f270fa881dd5730ef1549e88407701a5/docs/PORTING.md#allocators)
- [`Pointers & ownership`](https://github.com/oven-sh/bun/blob/46d3bc29f270fa881dd5730ef1549e88407701a5/docs/PORTING.md#pointers--ownership)
- [`Collections`](https://github.com/oven-sh/bun/blob/46d3bc29f270fa881dd5730ef1549e88407701a5/docs/PORTING.md#collections)
- [`JSC types`](https://github.com/oven-sh/bun/blob/46d3bc29f270fa881dd5730ef1549e88407701a5/docs/PORTING.md#jsc-types)
- [`FFI`](https://github.com/oven-sh/bun/blob/46d3bc29f270fa881dd5730ef1549e88407701a5/docs/PORTING.md#ffi)
- [`Platform conditionals`](https://github.com/oven-sh/bun/blob/46d3bc29f270fa881dd5730ef1549e88407701a5/docs/PORTING.md#platform-conditionals)
- [`Don't translate`](https://github.com/oven-sh/bun/blob/46d3bc29f270fa881dd5730ef1549e88407701a5/docs/PORTING.md#dont-translate)
- [`Output format`](https://github.com/oven-sh/bun/blob/46d3bc29f270fa881dd5730ef1549e88407701a5/docs/PORTING.md#output-format)

## The Most Important Design Idea

The guide prioritizes a structure-preserving Rust draft over immediately idiomatic Rust. That is the crucial move.

That choice gives the migration several advantages:

- Reviewers can compare each Rust draft to the original Zig source.
- Agents have less room to silently redesign the architecture.
- Compile errors can become a later work queue.
- Ownership and lifetime uncertainty can be recorded as `TODO(port)` or in a ledger.
- Idiomatic cleanup can happen later as reviewable, scoped changes.

In other words, Phase A is not the finished product. It is a Rust-shaped index of the original Zig system, optimized for traceability.

## Phase A And Phase B

The guide separates migration into two broad stages.

| Phase | Goal | Output | Failure mode |
| --- | --- | --- | --- |
| Phase A | Create structure-preserving Rust drafts from Zig | `.rs` drafts next to `.zig` files | The draft does not need to compile. Uncertainty becomes `TODO(port)`. |
| Phase B | Make the Rust compile crate by crate | Green crate-level builds | Resolve dependency order, stubs, ungating, and cycles. |

This separation is especially important for AI-assisted rewriting. Instead of asking an agent to "correctly port everything", the work becomes a sequence of small, checkable tasks: preserve structure, compile the crate frontier, audit unsafe, run differential tests, then clean up.

Related workflows:

- [`.claude/workflows/phase-a-port.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-a-port.workflow.js)
- [`.claude/workflows/phase-b0-cyclebreak.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-b0-cyclebreak.workflow.js)
- [`.claude/workflows/phase-b1-tier.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-b1-tier.workflow.js)
- [`.claude/workflows/phase-b2-cycle.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Fphase-b2-cycle.workflow.js)

## Decide What Not To Translate

In a large migration, the ban list matters as much as the mapping table. Bun's guide explicitly constrained what should not be imported into the Rust version, which ecosystem abstractions should not be used, and which idioms should not be "improved" during the first pass.

A practical porting guide needs sections for:

- allowed crates
- forbidden crates
- idioms that must stay non-idiomatic until a later phase
- temporary patterns that will later be replaced by RAII or safe wrappers
- where panics are acceptable and where error returns must be preserved
- FFI ABI and symbol naming
- platform conditional mapping
- generated-code boundaries

Related follow-ups:

- [oven-sh/bun#30683](https://github.com/oven-sh/bun/pull/30683) renames `$zig` and `JS2Zig__`-style names to Rust-oriented names
- [oven-sh/bun#30747](https://github.com/oven-sh/bun/pull/30747) mechanically renames Zig-prefixed identifiers
- [Jarred review comment in #30747](https://github.com/oven-sh/bun/pull/30747#discussion_r3245492164) treats a Python style pass as out of scope
- [Jarred review comment in #30747](https://github.com/oven-sh/bun/pull/30747#discussion_r3245492407) treats an FFI design change as out of scope for a mechanical rename

## Ownership Ledger

The guide and workflows contain the idea of classifying pointer fields into Rust ownership and lifetime categories. The deleted [`lifetime-classify.workflow.js`](https://github.com/oven-sh/bun/raw/23427dbc12fdcff30c23a96a3d6a66d62fdc091d/.claude%2Fworkflows%2Flifetime-classify.workflow.js) focuses on turning Zig pointer fields such as `*T` or `?*T` into Rust ownership decisions.

The lesson is simple: type mapping is not enough. When moving from C, Zig, or C++ to Rust, every pointer-like field needs a ledger:

- who owns it
- whether null is possible
- whether aliases can exist
- whether mutation is allowed
- whether the lifetime is caller-owned, callee-owned, arena-owned, or global
- whether the Rust representation should be `&T`, `&mut T`, `NonNull<T>`, `*mut T`, `Box<T>`, or `Arc<T>`
- whether a safe wrapper can localize the `unsafe`

Related Rust docs:

- [Rustonomicon: FFI](https://doc.rust-lang.org/nomicon/ffi.html)
- [Rust Unsafe Code Guidelines](https://rust-lang.github.io/unsafe-code-guidelines/)
- [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/)
- [The Rust Reference: Type layout](https://doc.rust-lang.org/reference/type-layout.html)

## Guide Template

For your own project, a Bun-style porting guide can start with this structure:

```md
# Source -> Target porting guide

## Goal
- What is being moved
- What is not being moved
- Definition of behavior parity

## Ground rules
- Whether the first phase must compile
- Whether structure preservation is mandatory
- Which phase allows idiomatic rewrites
- TODO markers and unresolved-ledger format

## Module map
- old module -> new crate/module
- generated code policy
- FFI boundary

## Type map
- primitives
- pointers/references
- collections
- strings/bytes
- errors
- allocators

## Ownership ledger
- owner
- lifetime
- nullability
- aliasing
- thread safety

## Do not translate
- forbidden dependencies
- forbidden runtime abstractions
- forbidden shortcuts

## Verification
- compile gates
- test gates
- differential tests
- benchmarks
- unsafe audit
- security audit

## Output format
- file placement
- marker comments
- commit scope
- review checklist
```

## Core Principle

A porting guide is not only an instruction sheet for AI. It is a specification that constrains both agents and humans. Bun's guide is valuable because it gives agents enough room to make progress, while keeping their output traceable, reviewable, and phase-gated.

In a large rewrite, the first artifact to design is not the code. It is the grammar of the migration.

