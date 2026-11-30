# Architecture and decisions

Status: **proposed, version 0.4.0**. The fourth round retains mature runtime reuse
and full jOOQ coverage while making optimization transparent and adding complete
Batch/multiple-result and natural Raw execution boundaries.
The earlier own Binder/Projector default remains superseded. This is a
reviewable implementation specification, not an installed product or permission
to implement, release, migrate, retire or merge. The Plan graph pins this Design
revision; every product task remains `planned_candidate`.

## Selected architecture

Use a source-translated jOOQ SQL language in modern C#, the unmodified Dapper.AOT
1.1.0 runtime for command/reader execution, generated derived RowFactory<T>
implementations, a small typed-layout CommandFactory adapter and mature .NET
drivers. Ordinary fixed Fluent source is analyzed by a separate Roslyn build host,
lowered through the same SQL semantics/renderers, and replaced in intermediate
C# copies with SQL, typed capture and generated execution wiring before final
compilation. [The compiler contract](compile-time-design.md) fixes the exact
stages, evaluation rules, diagnostics and local NuGet build protocol;
[coverage](precompile-coverage.md) defines the full required jOOQ inventory.
The original Dapper.AOT interceptor plus controlled explicit
DynamicParameters route also works; it remains a compatibility/reference route.
It is no longer used as an untested reason to build a replacement executor.

[The mature execution investigation](mature-execution.md) records actual source
paths, successful original-library and runtime-factory native executions, the
four-database matrix and measured allocation/runtime tradeoffs. [Generation
integration](generation-integration.md) proves a normal incremental generator can
emit the required factories and preserve a generic Fluent facade. [Java execution
options](java-execution-options.md) records the successful C# Native AOT to Graal
native JDBC path and source-level jOOQ mapping inheritance. Those results support
research stop condition A: this combination merits formal implementation. They do
not establish complete product correctness or production performance parity.
[Third-round validation](compile-time-validation.md) adds an actual complete Fluent
to native database path, evaluation/fault fixtures and separate costs. Its bounded
examples do not establish that every catalog operation is already implemented.

## Product and dependency boundary

Korda.Orm expresses SQL, including runtime optional predicates and dynamic list
cardinality, without driver I/O or runtime code generation. SQL type/field/parameter
identities remain known. Rendering exports SQL, ordered typed occurrences and a
logical/physical result shape atomically. The executor consumes that boundary; it
never visits an AST or reparses SQL to discover parameter names. Uncompiled dynamic
terminals call that renderer before execution. Accepted compiled sites remove the
entire original construction, retain only source-ordered value/guard events and
call generated closed factories with fixed SQL/layout/result metadata.

```mermaid
flowchart TD
    Source["Ordinary C# Fluent"] --> Host["Roslyn build host"]
    Host --> Shared["Shared SQL semantics and renderer"]
    Shared --> Code["SQL and typed generated code"]
    Code --> Native["C# compiler and Native AOT"]
    Native --> Fixed["Compiled invocation"]
    Native --> Dynamic["AOT runtime Fluent path"]
    Dynamic --> Same["Same SQL semantics and renderer"]
    Same --> Execute["Shared execution contract"]
    Fixed --> Execute
    Execute --> Runtime["Dapper.AOT Runtime and driver"]
```

The exact assembly/file map is fixed in [implementation-spec](implementation-spec.md).
Contracts owns immutable nodes and handle data. Language implements composition and
validation. Dialect projects consume Contracts/Types/Language and pure nested lowering.
Profile.Create attaches its static rules implementation through a Contracts interface;
Rendering consumes that interface without referencing a concrete dialect. Nested lowering consumes pure shared descriptors,
not a RenderContext or executor. Execution references the pure products for its
facade and metadata contracts but introduces Dapper/ADO.NET only on its own side.
The standalone execution API also accepts explicitly declared SQL/templates and
static factories; it does not require a Fluent query or Source Generator.

The compiler references the same pure semantic implementation assemblies, without
loading business assemblies or requiring source-defined CLR types to exist in its
process. SqlTypeDescriptor carries a portable ClrIdentity plus an optional runtime
Type payload. Runtime wrappers and the compiler use one non-generic
SqlSemanticBuilder and the same renderer. The netstandard analyzer does not load
net11 runtime DLLs; the isolated net11 host owns that work.

| Component | Fixed responsibility | Mature implementation retained |
| --- | --- | --- |
| Contracts/types | SQL identity/facets/nullability, logical slots, immutable values, scopes, result shape | jOOQ DataType/Param/Field/Record semantic distinctions |
| Language | Typed operators, query/DML/CTE/set/window composition, contextual validation | Pinned concrete jOOQ node algorithms and documented C# changes |
| Rendering/dialects | Checked lowerings, SQL plus exact occurrence/result emission | jOOQ accept/traversal/quoting/version-specific rules where OSS bodies exist |
| Command adapter | Visit typed cells, create provider parameters once, defensive early cleanup | Dapper CommandFactory/UnifiedCommand protocol and mature command runner |
| Mapping generator | Compile-time constructor/init/member selection, strict shape wrapper, closed read delegates | Dapper Tokenize/Read split plus jOOQ Records.mapping/Converter/presence semantics |
| Execution | Admission/ownership facade and direct calls to runtime sync/async/buffer/stream endpoints | Dapper reader loops, token storage, command/reader cleanup |
| Providers | Closed parameter/read codecs and explicit server/metadata validation | Npgsql, Microsoft.Data.Sqlite, MySqlConnector transport/pooling/cancellation |
| Schema/generation | Deterministic offline metadata, normal Roslyn host integration | jOOQ metadata semantics adapted to the selected provider catalogs |
| Precompilation | Exact symbol binding, ordered typed capture, whole-expression replacement and local build integration | Inspected EF/Roslyn analysis/build mechanisms, RDG symbol/model discipline and ComputeSharp operation adapters; SQL-specific adaptation explicitly owned by Korda |

No Korda connection pool, scheduler, worker thread, automatic retry, protocol,
dynamic IL mapper or Java runtime is part of the selected product. Single-result
iteration remains in Dapper.AOT. The narrowly scoped typed grid reader/navigation
adapter is a source-attributed exception, specified in execution-batch-results;
it does not replace that mature single-command path.
SQLite's driver-owned native library and Native AOT's ordinary linker are distinct
from introducing another query execution engine.

## Architecture decisions

### ORM-ADR-01: perform a traceable semantic source translation

Retain jOOQ's concrete SQL algorithms and tests that are actually available in its
OSS tree. Record source commit/path/symbol, changed mechanism, reason and local
semantic case per operation. Java mutable builder state becomes immutable C#
records and frozen arrays; JDBC/attached execution leaves the language model;
reflection-based constructor discovery moves to compilation. QOM's experimental
surface is evidence for decomposition, not a new public dependency.

The previous open choices are now fixed: record node layout, explicit NodeKind
visitor, typed cells, occurrence policy, project ownership and public operations.
No task chooses an alternative AST, binder architecture, template identity or
visitor during implementation. [Language research](language-model.md) remains
valid; the initial surface is in implementation-spec/language-surface, and the
mandatory expansion, node/catalog recipes and profile cases are in
precompile-coverage and ORM-LANGUAGE-EXPANSION. The initial subset is not a scope
ceiling. Scalar/aggregate/table functions, advanced relational SQL and DDL are
covered through the shared catalog/model rather than compiler-specific SQL text.

### ORM-ADR-02: export a value-free template and explicit invocation

RenderedTemplate<T>/RenderedMutationTemplate contain immutable SQL, profile,
physical occurrences and result metadata. BoundCommand<T>/BoundMutation add one
frozen ParameterValues snapshot and one atomic consumed flag. Every textual
parameter occurrence gets a physical parameter; labels never identify slots.
Expanded-list arity is structural input, and Bind rejects a changed length.
Ordinary Eq(value) captures a typed slot; only explicit Literal enters SQL text.

Templates can be held and reused explicitly. There is no initial global shape
cache, pooled invocation buffer, speculative prepare or command recycling.
TemplateId is a canonical SHA-256 shape fingerprint, not CLR GetHashCode and not
permission to bind another query instance's slot identities. Mutable input arrays
are snapshotted; no borrow-across-await convention is hidden in the ordinary API.

### ORM-ADR-03: reuse Dapper.AOT runtime and generate its factory subclasses

This replaces version 0.1's own Binder/Projector default. The original explicit
parameter-bag path was successfully executed as Native AOT; its object-template
branch was separately shown to fail at runtime despite a warning-free publish.
The runtime APIs support explicit factories and therefore bypass the limitation
that an open generic Dapper wrapper is not intercepted. A normal generator emits
factory subclasses and static registration directly; developers retain natural
Fluent terminals and known DTO/record/init mapping.

Execution owns ProviderCodecCatalog, ProviderCodecCatalogBuilder and closed generic
ProviderCodecs interfaces as fixed in the execution packet. A provider service
receives an immutable catalog explicitly; ordinary factories use that provider's
declared defaults. Types contains pure snapshot/conversion helpers, with snapshot
callbacks carried by Contracts.SqlType<T>, and AdvancedTypes contains neutral
factories. Neither pure module creates a competing runtime registry. Catalog
construction rejects duplicate closed entries, and result conversion provenance
survives projection and nested wrappers before a typed reader is bound.

Pin the upstream version and isolate its dependency in Execution. Upgrades rerun
factory API, lifecycle, generator, diagnostic and exact-package tests. No runtime
fork is required for the selected baseline. One small GetCommand override closes
the proven early-initialization cleanup gap; it retains the original exception if
Dispose also fails. Provider encoders replace repeated bag/name discovery because
the renderer already knows each type and occurrence. Measured allocation savings
support this adapter; no small timing result justifies replacing the mature loop.

### ORM-ADR-04: separate capability, transport and result correctness

Profiles state family, tested version range and relevant settings. An operation
is native, a checked equivalent lowering, unsupported or planned/unverified.
Only the first two execute. Never silently drop RETURNING, locks, ordering,
materialization, conflict intent or unsupported types. Native single-command
RETURNING is supported per mutation kind. Provider-specific key extraction and
follow-up-SELECT emulation require a separate future extension with exact
transaction, concurrency, failure and ownership contracts; C09 does not silently
append a key query to ordinary Execute.

All four database profiles are mandatory for the baseline acceptance matrix;
provider-specific operations retain independent supported/unsupported cells.
SQLite scalar subqueries require an at-most-one proof to preserve the common
cardinality contract. SQL integer SUM uses an explicit checked decimal carrier;
SQLite exact decimal aggregation remains unsupported. These are defined semantic
boundaries, not implementation choices to resolve later.

### ORM-ADR-05: strict static mapping with an honest empty-result boundary

CompiledMapping<T>.Bind validates logical result members and prepares immutable
closed reader delegates. Tokenize validates actual physical columns before the
first row is returned. A declared reordered projection can map to the same DTO;
actual unexpected ordering cannot silently pass merely because aliases form the
same set. Optional nested rows use an explicit discriminator; absent payload is
not read, while a present required child value still rejects DBNull.

Dapper's runtime calls Tokenize only after the first successful Read. Empty results
therefore return empty without a schema mismatch promise. A separate direct-reader
oracle tests empty schemas; no hidden query or replacement loop changes this.
[Generation integration](generation-integration.md) fixes automatic DTO discovery, optional attributes, constructor
selection, closed scalar/row registration, analyzer hosting and failure diagnostics.

### ORM-ADR-06: use ordinary C# development and preserve isolation

The product baseline is .NET 11.0.0 / SDK 11.0.100 / C#15. The mapping generator is
portable netstandard2.0 with its fixed private dependency closure. The independent
Precompile package supplies an isolated net11 compiler host before ordinary CoreCompile;
normal provider products import its build assets and the mapping analyzer automatically.
It shares Korda's schema emitter and leaves normal DTO/registrar generation intact.
Experimental Roslyn PreCompilation APIs are not required. Schema acquisition is
an explicit tool action; normal
compilation never opens a database. AOT publication executes native consumers and
forbids silent reflective/dynamic-IL fallbacks.

Implement independently under src/Orm and tests/Orm. Accept the new product, then
consider a separately authorized migration and retirement. Existing product code,
C++ execution, historical tasks and released package identities remain outside this
research change. No compatibility wrapper through the old executor is required.

### ORM-ADR-07: compile the complete known query and preserve C# observations

Use the exact compiler contract, diagnostics and output manifest. Terminal-only
interception cannot establish AST elimination. Actual multi-operation interception
is a feasible alternative with additional opaque carrier requirements; the chosen
source replacement removes the complete accepted query while preserving original
runtime value, snapshot, guard, initialization and caller-information behavior.
Static SQL does not authorize changing exception order or evaluating another branch.

Require complete catalog binding closure for supported SQL operations. Distinguish
fixed SQL structure, bounded structural alternatives and genuinely dynamic C#.
Auto records legal optimization misses and keeps the AOT runtime route. Require
and the internal coverage/performance gates remain strict. Profile dispatch is
validated before execution; a miss uses proven frozen-capture replay or the whole
untouched original query. There is no fallback after executing SQL, unbounded variant
cache or build-time execution of user business code. Unsupported dialect semantics and
unavailable commercial implementation remain precise availability entries, not
permission to abandon whole SQL families. Parser/schema acquisition/migration
orchestration are separate services; SQL DDL itself is mandatory language scope.

### ORM-ADR-08: optimization must not make legal SQL lose Native AOT

Static, finite and arbitrary runtime SQL share the existing semantic model and
renderer. Auto optimizes only proven regions and reports why another site retains
runtime execution. No optimization binding or candidate profile is invented.
Internal release coverage still requires every admitted operation's binding; an
application's successful fallback cannot pass that gate. Invalid SQL, unsupported
actual database capabilities and compiler/build integrity failures remain errors.

Installed provider assets and generated schema/type information supply candidates.
They do not assert a server version. The actual Session selects a compatible frozen
plan before SQL is sent. Generated replay consumes already frozen tokens and
preserves source evaluation/failure order; otherwise the entire original region
remains intact. Execution errors never trigger a second attempt. Explicit templates
retain their exact profile contract. Ordinary users install a provider package,
write C# and use normal local build/publish without a compiler configuration file.

### ORM-ADR-09: reuse mature execution and isolate the real extension gaps

[Batch and multiple results](execution-batch-results.md) distinguish the existing
Runtime repeated-argument APIs from heterogeneous DbBatch and provider protocol
behavior. The original Batch overloads have materially different async/transaction/
timeout behavior; Korda's public guarantees must use their documented valid subset
or the small explicit DbBatch adapter. Counts, transaction ownership and partial
failure are reported honestly. No text concatenation or sequential loop is labeled
a native single-roundtrip batch.

The typed grid adapter inherits the AotGridReader token/read algorithms and
GridReader navigation states with a small owned acquisition/cleanup layer. It
does not expose classic Dapper's reflective Read overloads, depend on upstream
internal APIs or suppress the observed .NET 11 WrappedDbDataReader annotation
failure. Its source provenance, precise modifications and native tests are
maintained separately from the unmodified single-result Runtime.

### ORM-ADR-10: natural Raw SQL uses known C# shapes and actual reader metadata

[Raw SQL](raw-sql.md) connects unchanged SQL text directly to the same provider
codecs and Dapper factories. The ordinary generator discovers callsite parameter
and result types. It uses the upstream anonymous-shape witness/cast mechanism and
a generated closed binder table; no user Interceptor or runtime member reflection
is needed. Known accessible external DTOs can be generated by the consumer;
equivalent registrations are idempotent by complete mapping identity. Attributes
remain useful for producer roots and explicit mapping choices.

Fluent's declared projection mapping remains strict. Raw's BindRaw selects members
by the documented name policy from reader metadata, without pretending an unknown
SQL string has a compile-time ResultShape. Dynamic CLR shapes need explicit typed
bags/dynamic rows. Parameters remain parameters; arbitrary SQL is never rewritten
by a home-grown parser or list-substitution regex. One ExecutionCommand/ParameterTarget
seam joins Raw and Fluent to Batch/Grid without a second execution framework.

## Public distribution and internal components

The ORM product has one public NuGet ID, `Korda.Orm`. A consumer restores that
exact candidate with an empty cache and can use the selected provider with Auto
generation and precompilation. Each provider test uses the same distribution.
The release workflow fingerprints and promotes this one ORM archive on a verified
main push. Its nuspec must resolve with only that archive and its declared
third-party dependencies available. All ORM-owned runtime and build assets
needed by the consumer are supplied within the distribution. Build hosts and
analyzers keep their private dependencies out of application runtime assets.

NuGet imports the single matching `buildTransitive/Korda.Orm.props` and
`Korda.Orm.targets` pair. These register the three provider components and their
four supported profile identities, and activate the normal generator and compiler
once. Runtime provider choice uses the existing declared session/profile rules.
The distribution also includes the framework-dependent schema CLI under
`tools/net11.0/schema/`. Run its DLL with `dotnet exec` from the restored
archive; its runtime configuration, deps file and private dependencies reside in
the same directory. An offline help/validate/generate fixture resolves the path
from the public PackageReference with `GeneratePathProperty`. Internal tool
installation remains a component fixture.

The table describes component ownership and internal verification inputs.
Private local candidates may exercise each component in isolation. Their IDs
are excluded from public publication and are never required from a consumer's
NuGet sources. The core assemblies retain their driver-free dependency boundary.
This distribution rule governs earlier multi-package examples and release
language throughout the ORM specifications. Public package CI parallelism is
counted per consumer-installable package. An ORM-only change therefore selects
at most one public package job, with the affected checks and database profiles
selected by the existing module graph.

| Component | Contents and dependency contract |
| --- | --- |
| Korda.Orm | Pure contracts/types/language/rendering/dialects/neutral schema and pure advanced/nested components; no Dapper or driver |
| Korda.Orm.Execution | One shared Execution assembly including independently owned Raw/Batch/Grid modules, original Dapper.AOT runtime and pure product dependency; explicit SQL/templates/static factories remain usable |
| Korda.Orm.PostgreSql | PostgreSQL adapter/metadata, Execution and Npgsql runtime; automatic private generator/compiler build assets |
| Korda.Orm.Sqlite | SQLite adapter/metadata, Execution and Microsoft.Data.Sqlite/native runtime closure; automatic private generator/compiler build assets |
| Korda.Orm.MySql | MySqlConnector adapter with separately validated MySQL/MariaDB profiles; automatic private generator/compiler build assets |
| Korda.Orm.Generators | Analyzer/build assets and private host dependencies; no runtime DLL injection |
| Korda.Orm.Precompile | Independent net11 compiler host, lightweight MSBuild task and buildTransitive assets; no application lib assembly, runtime Roslyn/EF or implicit driver closure |
| Korda.Orm.Schema | Explicit framework-dependent schema CLI with the declared discovery adapters |

Internal provider candidates have real, exact owned dependencies on Execution, Generators and
Precompile; Core is transitive through Execution. The build tools have no lib/ref
or application-runtime assets. Their buildTransitive files are imported once by
NuGet, rather than a second manual provider Import. Provider props register only
family/cohort/profile-catalogue identity; the common target validates and adds the
mapping analyzer once after package resolution. Keep build asset edges distinct
from runtime assembly references. Tool consumer fixtures may reach their already
staged exact target archive through a provider dependency, which is verified and
reused without recursively running another consumer fixture.

Ship the shared Execution assembly and the analyzer once in the public archive. Exact
nupkg consumers, framework/API/XML metadata, licenses and native assets are fixed
acceptance gates. Optional parser support does not block a release excluding it.

## Parallel implementation and ownership

Foundation freezes shared declarations, node fields, deterministic fakes and
project files. Language families, four dialects, types/schema, runtime adapters,
generator, three providers, oracle and CI then develop in disjoint paths against
those contracts. Start dependencies enable work; acceptance dependencies require
real composition. Integration, performance, independent acceptance, migration and
retirement are separate stages. Plan owns scheduling and progress.

The current product's module registry/Python runner remains authoritative for
future CI. Register real source/test/project/package dependencies, keep provider
services independent and let ordinary documentation select zero product checks.
No new dispatcher or benchmark-in-document-CI design is introduced. The exact
implementation packets specify commands, case IDs, expected outputs and stop
conditions, leaving coding and bug fixing rather than architecture selection.
