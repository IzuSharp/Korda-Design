# Korda.Orm: source-translated C# SQL framework

Status: proposed architecture for `Korda-Orm-01`, pending user review. Product
implementation is not authorized by this study. The existing Korda product and
its historical acceptance records remain separate.

**A Native AOT-first, type-safe SQL framework for C#.** The core asset is a native
C# expression of jOOQ's mature SQL language and semantics. A driver-free query
model and renderer export SQL, typed binding layout and result metadata to an
independent execution layer that reuses Dapper.AOT Runtime and mature .NET drivers.
The 0.2 selection superseded the earlier own Binder/Projector default. Revision
0.3 adds build-time compilation of ordinary strongly typed Fluent SQL through the
same semantic model and renderer. Generated typed captures, static SQL/layouts
and factories remove query construction/rendering from accepted runtime sites.
Revision 0.4 makes Auto and static mapping automatic through the provider product,
adds natural Raw SQL and mature provider batch/typed multiple-result extensions,
and keeps dynamic construction on a reported AOT-safe runtime path. A missed
optimization never becomes permission to hide an invalid generated program or
retry a failed database operation.

| Document | Authority and purpose |
| --- | --- |
| [Architecture](architecture.md) | Module dependencies, package proposal, decisions and migration boundary |
| [Shared contracts](contracts.md) | Versioned semantic interfaces for parallel implementation |
| [Implementation specification](implementation-spec.md) | Fixed declarations, algorithms, lifecycle, diagnostics and shared fixtures |
| [Fixed language surface](language-surface.md) | Exact foundational Fluent overloads, relational/mutation policies, node payloads and conversion lineage; extended by the full coverage catalogue |
| [Compile-time design](compile-time-design.md) | Selected source transformation, shared SQL/type model, exact capture/evaluation protocol, generated execution, profiles and local build contract |
| [Compiler source research](compile-time-sources.md) | Pinned EF Core, Roslyn, request-delegate generation, ComputeSharp and MSBuild mechanisms, adaptations and limits |
| [Full precompilation coverage](precompile-coverage.md) | jOOQ DSL/public API/QOM/renderer union, 62 families, exact source inventories, profile lowerings and completeness gates |
| [Compile-time validation](compile-time-validation.md) | Actual full-chain Native AOT proof, C# semantics, build invalidation, driver transport and comparable measured costs |
| [Fourth-round validation](fourth-round-validation.md) | Newly executed transparent Auto/Off, frozen values, Raw and four-provider grid/batch evidence; measured limits and exact reproduction inputs |
| [Batch and multiple results](execution-batch-results.md) | Shared single-use command entries, provider batch transport, typed grid adaptation, transactions, output and full terminals |
| [Natural Raw SQL](raw-sql.md) | Automatic known-shape parameter binding, unannotated/external DTOs, actual-column mapping and provider-owned placeholder semantics |
| [Mature execution reuse](mature-execution.md) | Original/runtime AOT paths, four databases, faults and performance evidence |
| [Generator integration](generation-integration.md) | Normal SG, portable host, static registration and build alternatives |
| [Java/jOOQ execution options](java-execution-options.md) | Execution-source translation, actual Graal/JDBC native route and tradeoffs |
| [Language model](language-model.md) | Pinned jOOQ core/type/NULL/ownership source mapping and inherited semantic rules |
| [Dialects and generation](dialects-and-generation.md) | Rendering, SQL families, capabilities, schema/codegen, parser and source gaps |
| [Execution and AOT](execution-aot.md) | Dapper.AOT/driver sources, binding, mapping, lifecycle and toolchain decisions |
| [Upstream policy](upstream-policy.md) | OSS/commercial boundaries, attribution and sustainable source updates |
| [Validation](validation.md) | Actual bounded experiments, limitations and future acceptance method |

The [Plan task branch](https://github.com/IzuSharp/Plan/tree/task/Korda-Orm-01-linux)
owns the independent implementation graph, task packets, progress and the single
[Linux handoff](https://github.com/IzuSharp/Plan/blob/task/Korda-Orm-01-linux/ledger/evidence/batches/Korda-Orm-01/handoff-linux.md).
Its graph pins an immutable Design revision before implementation starts; links
to a moving branch here are navigation, not acceptance pins.

The required SQL scope is the reviewed jOOQ surface, with an explicit disposition
for every public declaration and relevant implementation family. A missing
compiler binding for an available required SQL operation is an internal coverage
defect. Ordinary Auto may retain that whole source site and report the miss, but
the missing binding still blocks catalogue/product acceptance. Profile limitations and unavailable commercial source are
classified separately. The native prototype proves an extensible route; it does
not claim that the complete catalogue or final public product is implemented.

No existing R/D/A/B task, native ABI, C++ execution path or historical Rust mandate
is an implementation prerequisite. Existing engineering conventions for naming,
API compatibility, package consumption and diff-based CI remain useful where
they fit this managed architecture. The task-specific contracts below take
precedence over incompatible historical architecture requirements.
