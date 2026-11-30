# Korda JavaScript and React direction

**Korda-React-01** defines a modern C# native JavaScript compiler and ecosystem.
Kotlin/JS plus Kotlin Wrappers is the minimum product capability reference;
C# language scope is independently inventoried. React has one strongly typed,
declarative Props authoring model.

Status: round-three research active; complete research acceptance remains open.
The complete compiled declarations are candidate 0.3.0 in
[public-contracts.md](public-contracts.md), with implementation owners and acceptance
gates in the matching Plan. The first-round review is retained as historical evidence.
The product is not implemented or accepted by these documents, and product execution
is not authorized. Historical database/ORM contracts and acceptance remain intact.

The current operating-system scope is **Linux only**. Local .NET/Native AOT,
Node and browser validation runs on Linux, with Linux x64 as the available test
baseline. Other operating-system ports are outside this work and are not deferred
acceptance gates. Browser/Node capability differences remain explicit.

Round two expands actual generated C# coverage, exact BCL members and overloads,
real npm/Props consumers, compiled shared contracts and implementation packets.
An inventory entry, a proposed acceptance case and an input-permutation assertion
are never counted as separate implemented features. Source compilation, algorithm
ports, manual models and unverified rows keep distinct evidence states.

## Round-three active increments

| Area | New actual evidence and decisions |
| --- | --- |
| Language and runtime | [Generated raw-NaN repair, nested cleanup, TypedReference, array/constrained calls, pinned clearing, field handles, expression constant timing and public C03 generic/constraint admission](language-validation-round3.md); the composed typed pipeline passes 5,679 requests per output. The 181 generated-associated history rows and 23 supplement associations remain distinct from full-feature acceptance |
| BCL algorithms | [Decimal/BigInteger, portable collation, public CompareInfo, UTF-8/ASCII Encoder/Decoder span profiles, Regex matching/capture/split/replacement, List bulk/range/predicate algorithms and original TimeSpan arithmetic](bcl-validation-round3.md); 349 exact called keys join 345 selected declaration rows, with [per-signature algorithms and body/data/admission boundaries](bcl-implementation-round3.md) |
| TypeScript and React | [Public C07 production/independent consumption, independently installed native binding packages, closed native factories, callable intersections, exact optional writes, safe React Compiler regions and real streaming/hydration/lifecycle controls](npm-round3-validation.md) |
| Stateful JSON | [E03: 152 comparisons over four actual PEs; E04: 281 full-record inputs plus separate capacity, rebuilt on the composed core; E05: real public C10 records bind compiled value/factory targets](full-stack-validation-round3.md), with mutable metadata, exact service/PE identity, live carrier fields, complete implementation closure and Node/Chromium execution |
| Local toolchain | [Real MSBuild stages, local NuGet/npm installed consumers, original C# breakpoints, package-qualified Vite maps, caching and atomic publication/recovery](toolchain-validation-round3.md), retaining the unassisted warm-attach failure and tested reload route; [pinned debugger sources](toolchain-debug-sources.md) support a separately reviewed recovery without reload |
| Independent review | [Maintained checkpoint reviews](review-round3.md) and the [sixty-row Kotlin evidence join](kotlin-parity.md); both retain unresolved research and actual comparison domains |

The original round-two failures and bounds remain in their historical ledgers.
Their repaired branches are recorded in the new ledgers with exact execution
routes. Remaining language, canonical-IR, BCL, host, module and tooling work stays
open; a new test count cannot close an entire inventory by association.

## Round-two implementation-level increments

| Area | Concrete design and actual evidence |
| --- | --- |
| Shared public declarations | [Compiled contract index](public-contracts.md), [core](public-contracts-core.md), [backend](public-contracts-backend.md), [ecosystem](public-contracts-ecosystem.md) |
| Actual C# compilation | [Implementation](language-implementation.md), [attributable language/diagnostic corpus](language-validation-round2.md) |
| Compatible standard library | [Exact member index](bcl-members.md), [source algorithms and representations](bcl-implementation.md), [bounded generated/model evidence](bcl-validation.md) |
| TS/npm/Props and exports | [Implementation](interop-implementation.md), [independent import/export/runtime evidence](npm-round2-validation.md) |
| Code First and JSON | [Materialization/reader/async implementation](full-stack-implementation.md), [generated and algorithm evidence](full-stack-validation-round2.md) |
| Original-source debugging | [Actual C# maps and Node Inspector](toolchain-validation-round2.md) |

These records specify the selected mechanisms and their actual finite evidence.
Unimplemented product branches retain explicit owners, source algorithms and
acceptance tests. A bounded source port or semantic model does not mark an entire
capability family implemented. [Round-two review](review-round2.md) records the
independent corrections and the research/product boundary.

## Start with the target and architecture

| Document | What it decides |
| --- | --- |
| [Architecture](architecture.md) | Complete pipeline, module boundaries, selected routes and alternatives |
| [Contract index](contracts.md) | JS-C01–JS-C15 ownership, shared types, diagnostics and version linkage |
| [C# JavaScript Target Profile](csharp-target-profile.md) | Language/runtime/host baseline, BCL inventory and separate coverage axes |
| [Independent C# feature inventory](language-coverage.md) | Stable language history plus base-spec/current-runtime supplements and implementation/acceptance mapping |
| [Kotlin/JS parity matrix](kotlin-parity.md) | Real released language/stdlib/interop/ecosystem support, limits and corresponding C# route |

A row's source link, local evidence and proposed implementation are different
claims. Kotlin's internal/export restrictions never become an unexamined upper
limit on C# support. Features are not rejected because implementation is difficult.

## Implementation contracts

| Area | Detailed contract |
| --- | --- |
| Roslyn frontend and synthesis | [compiler-frontend.md](compiler-frontend.md) |
| Typed IR, regions, identities and passes | [compiler-ir.md](compiler-ir.md) |
| JS/declaration AST, modules, linker, DCE and cache | [compiler-backend.md](compiler-backend.md) |
| Runtime, values/refs, numeric, async, EH, reflection and BCL | [runtime-semantics.md](runtime-semantics.md) |
| Native JS, TypeScript bindings, exports and host profiles | [interop-bindings.md](interop-bindings.md) |
| Single React Props API | [react-props.md](react-props.md) |
| Code First and source-shared business logic | [full-stack.md](full-stack.md) |
| MSBuild, local development, Vite, maps and debugging | [toolchain.md](toolchain.md) |
| Differential/integration/performance gates | [validation-strategy.md](validation-strategy.md) |
| Independent packages, compatibility and source reuse | [packages-compatibility.md](packages-compatibility.md) |

The canonical component call is:

```csharp
var view = React.Element(Card, new()
{
    Title = "Summary",
    Disabled = false,
    OnChange = new(value => Save(value)),
    Children = ["Total", 42.0]
});
```

Card is a predeclared `Component<CardProps>`; CardProps supplies required/init and
exact optional-write metadata. The complete declarations, generic example,
Children, key/ref, composition, callback and representation rules are exclusively
in JS-C08. These inference/callback shapes were actually compiled; a raw method
group plus new() and a Lambda assigned directly through JsOptional failed and
were not retained as competing API examples.

## Mature source maps and actual experiments

| Domain | Immutable source investigation | Bounded local results |
| --- | --- | --- |
| C#/.NET, Roslyn, Runtime/AOT/ILLink, EF Core, Razor and portable algorithms | [dotnet-sources.md](dotnet-sources.md) | [semantic-validation.md](semantic-validation.md) |
| Kotlin compiler/stdlib/KLIB/cache/exports and JS printer | [kotlin-sources.md](kotlin-sources.md) | [kotlin-validation.md](kotlin-validation.md) |
| TypeScript, Kotlin Wrappers/Karakum, React and real npm | [typescript-sources.md](typescript-sources.md) | [npm-validation.md](npm-validation.md) |
| Serializer, ASP.NET, Native AOT, client generators and Vite | [full-stack-sources.md](full-stack-sources.md) | [full-stack-validation.md](full-stack-validation.md) |

Pins were independently checked against actual release/package metadata and source.
The records retain source/binary provenance discrepancies, experimental feature
markers and moving-documentation contradictions. They do not claim full upstream
test-suite execution. Raw clones, prototypes, generated bindings, binaries and logs
are deliberately excluded from this repository.

## Review, Plan and authority

[review-round3.md](review-round3.md) records current independent review scope,
concrete findings and fixes, evidence limits and delivery gates;
[review-round2.md](review-round2.md) and [review.md](review.md) preserve earlier reviews. The corresponding independent Plan
lives under [IzuSharp/Plan/docs/korda-react](https://github.com/IzuSharp/Plan/tree/task/Korda-React-01/docs/korda-react).
Its graph and packets pin one exact reviewed Design commit and distinguish
start dependencies from real acceptance dependencies.

All implementation tasks remain planned candidates without execution authority.
Document CI validates document/graph integrity only; ordinary Design Markdown
selects zero checks under the existing router. No product implementation,
historical acceptance replay or artifact upload is part of this direction.
