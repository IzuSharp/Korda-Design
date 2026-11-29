# Compile-time Fluent validation and measured boundaries

Status: completed bounded Linux research; product implementation and release are
not authorized. This evidence supports the mechanism selected in
[compile-time-design](compile-time-design.md). It does not certify the full public
language, every provider, all client platforms or the production performance budget.

This document preserves the third-round evidence. The fourth-round Auto → Off →
Auto, automatic provider/generator packaging, unannotated/external DTOs, profile
misses, missing-binding/invalid-output controls and new pure-token native checks
are recorded in [fourth-round validation](fourth-round-validation.md) and
[compiler sources](compile-time-sources.md). Their smaller new site counts are
not added to or substituted for the historical 26-site corpus below. The complete
0.4 public surface and full SQL catalogue remain implementation acceptance gates.

## 1. Established result

A normal C# Fluent query was located through Roslyn syntax and bound method symbols,
translated into a shared SQL model, rendered during the build, and replaced with a
generated typed execution call. The resulting Linux x64 Native AOT executable used
the **unmodified Dapper.AOT Runtime** and the real SQLite driver to return concrete
DTOs. Fixed sites executed with query-node construction, DSL-carrier construction,
rendering, tree traversal and parameter-layout discovery forbidden. They passed.

The completed prototype contains 26 compiled terminal sites, two explicitly
identified dynamic fallbacks, 17 explicitly runtime control sites and 210
assertions. The SQL cases below demonstrate
recursive extensibility beyond a simple SELECT. They are evidence for the
mechanism; the release scope remains the complete operation-family contract in
[precompile-coverage](precompile-coverage.md). An unimplemented catalog family
cannot be relabeled as unsupported merely because it was absent from this probe.

| Component | Actual research input |
| --- | --- |
| Platform | Debian 13, Linux x64; shared execution host |
| Toolchain | .NET SDK 11.0.100, .NET 11.0.0 targeting/runtime packs, C# 15, SDK Roslyn 5.12 |
| Build host | Separate net11.0 process using Roslyn public syntax/semantic APIs |
| Shared model | One pure net11.0 semantic/renderer assembly loaded by host and runtime frontend |
| Executor | Dapper.AOT 1.1.0; direct CommandFactory and RowFactory runtime APIs |
| Driver | Microsoft.Data.Sqlite 11.0.0; SELECT sqlite_version() returned 3.53.4 |
| Publish | Release, linux-x64, PublishAot, IsAotCompatible, GCC linker, warnings treated as errors |
| Result | Concrete UserDto with Int64 Id and String Name; generated typed getters and construction |

The dependency versions, upstream commits, licenses and reuse classifications are
maintained in [compile-time-sources](compile-time-sources.md),
[mature-execution](mature-execution.md) and [upstream-policy](upstream-policy.md).
The compiler did not load or execute the application assembly, expression lambdas,
business parameter methods, custom user snapshots or database queries at build time.

A separate signature-only compilation checked the then-proposed private-value
capture token, PreparedParameterWriter, sealed CompiledArgumentFactory overrides,
CompiledQuery/CompiledCommand and a consumer-derived typed factory against the
original Dapper.AOT assembly. Both compilations succeeded. Direct csc reported
only the stated net10-to-net11 CS1701 reference-unification warnings (two for the
contract assembly and one for the consumer), left visible rather than suppressed.
This is API signature evidence, not native behavior or performance evidence for
the full proposed session adapter.
That check predates the final explicit-value/list-shape protocol and required
CompiledArgumentValidator constructor argument in compile-time-design section5.
Those later declarations and ordering rules received cross-contract review and
named implementation fixtures; they were not rerun through the signature harness
or the 210-assertion Native AOT prototype in this research delivery.

## 2. Actual construction and execution boundaries

The source contains the ordinary Project/Select/From/Where/Ge/Eq/And/Asc/OrderBy
chain and ToList or ToListAsync. The host walks the complete nested invocation
graph, including predicate/projection arguments. It emits constant SQL, a readonly
typed argument struct, direct physical parameter writes, a static RowFactory and a
typed entry method. The original source files remain unchanged; intermediate
copies become the SDK's Compile inputs before its compile-dependency cache is
calculated, followed by ordinary CoreCompile.

The runtime and compiler frontends construct the same node classes and call the
same renderer assembly. The compiler's nodes contain capture identities and type
metadata, not request values. Physical SQL occurrences map back to those identities;
the ordering of SQL placeholders need not equal C# capture order.

At runtime, the rewritten expression evaluates the retained values, snapshot and
range guards, generated-schema initialization barriers, session and cancellation
token. It then calls the generated entrypoint. There is no query-specific AST,
parameter collection, SQL renderer or SQL-layout walker on that fixed route.
ADO.NET parameters, the driver, the mature executor and returned DTOs still allocate.

This bounded model deliberately uses Int64/String captures and a two-member DTO.
Its mapper is emitted by the build host to prove automatic static wiring. It does
not replace the independently proven ordinary Incremental Generator, cross-assembly
registration and final-consumer roots from [generation-integration](generation-integration.md).
Those remain mandatory production dependencies. The miniature renderer is not a
claim that the complete jOOQ-derived implementation already exists.

## 3. Database and SQL checks

The fixture creates four users: Ada/35/active, Bob/17/active, Cid/45/inactive and
Dee/26/active, IDs 1 through 4, assigned to Engineering and Research departments.
Every fixed SELECT returns the exact values below through generated DTO mapping.
Twelve structural cases also compare byte-identical SQL and full DTO contents
against the runtime frontend using the shared renderer.

| Family/case | Exact observed result |
| --- | --- |
| Basic projection, AND, comparisons, ordering | age >= 20 and active = 1 returns IDs 1, 4; sync and async agree |
| INNER JOIN | age >= 20 returns 1:Engineering, 3:Research, 4:Research |
| LEFT JOIN | Four users with their department names |
| GROUP BY / MAX / COUNT / HAVING | Two groups; 1:Bob and 2:Dee for count >= 2 |
| IN subquery | age >= 30 returns IDs 1, 3 |
| Correlated EXISTS | All four users have a matching department |
| Correlated scalar subquery | Four users mapped with the matching department name |
| CTE | Eligible users aged at least 30 return IDs 1, 3 |
| Window function | ROW_NUMBER partitioned by active gives 1:Ada, 2:Bob, 1:Cid, 3:Dee |
| UNION ALL | age < 20 or age >= 40 in two branches returns 2:Bob, 3:Cid |
| INTERSECT | age >= 20 intersect active = 1 returns IDs 1, 4 |
| EXCEPT | age >= 20 except active = 1 returns ID 3 |
| Nested OR/AND/NOT, DESC, LIMIT/OFFSET | Returns 3:Cid, 1:Ada |
| INSERT / async UPDATE / DELETE | Insert ID 5, rename Eve to Eva, observe the DTO, delete it; each affected count is 1 |
| Explicit finite C# branch | Two independently compiled templates return IDs 1,4 or 1,3,4; only the selected branch runs |
| CTE capture/layout permutation | C# captures outer threshold 2 before inner age 20; SQL binds inner placeholder first; result is IDs 3,4 |

The experiment did not exercise every SQL type, function, dialect lowering,
nested MULTISET decoder, DDL/administrative statement or stored routine. Their
compiler routes are specified by the shared catalog and separate implementation
tasks. The previous four-profile execution evidence remains valid for the mature
execution layer; it is not four-profile evidence for this new compiler frontend.

### 3.1. Window offsets and the selected MySQL/MariaDB transport

A separate managed driver check used MySqlConnector 3.0.0, .NET 11 and the actual
MySQL 8.4.11/MariaDB 11.8.10 scratch servers. It was compiled directly with the
existing local reference assemblies, without MSBuild or restore; compilation
succeeded with warnings treated as errors and no warnings. The check reused one
command and one Int64 parameter per connection, changing only the parameter value
from 1L to 2L. CommandText remained byte-identical:

```sql
SELECT id,
       COUNT(*) OVER (
         ORDER BY id ROWS BETWEEN @p0 PRECEDING AND CURRENT ROW
       ) AS n
FROM (SELECT 1 AS id UNION ALL SELECT 2 UNION ALL SELECT 3) AS t
ORDER BY id
```

| Server and execution path | Offset 1L | Offset 2L |
| --- | --- | --- |
| MySQL 8.4.11, ordinary execution without Prepare | Counts 1,2,2 | Counts 1,2,3 |
| MySQL 8.4.11, explicit Prepare followed by execution | Counts 1,2,2 | Counts 1,2,3 |
| MariaDB 11.8.10, ordinary execution without Prepare | Counts 1,2,2 | Counts 1,2,3 |
| MariaDB 11.8.10, explicit Prepare | Prepare rejected with error 1064, SQLSTATE 42000 | No prepared execution |

IgnorePrepare was explicitly false. The successful ordinary path is the driver
transport selected by the proposed CanPrepare=false factory. Its bound-value
serialization does not require Korda to change its fixed SQL template, render a
query at execution time or include request values in the template cache key.
MariaDB's rejection of a server-prepared frame marker therefore cannot justify
rejecting the same fixed Fluent operation on the demonstrated ordinary transport.
The capability and its acceptance tests must retain this transport condition; a
future prepared-execution policy must account for the server restriction.

This check proves managed driver SQL behavior only. It adds no compiled Fluent
site, Native AOT assertion, full-session result or performance claim to the 26-site,
210-assertion prototype. The fixture processes exited normally and their listeners
were confirmed closed.

## 4. C# semantics and failures that changed the implementation

| Case | Required and observed behavior |
| --- | --- |
| Nested value method | One evaluation at its original occurrence |
| User receiver in a captured value | Receiver runs once before its value method and before terminal session evaluation |
| User-defined conversion | Value producer and implicit conversion each run once, in order |
| Named terminal arguments | Written token-before-session order is preserved despite reversed parameter ordinals |
| Capture snapshot failure | Trace ends at age,snapshot; subsequent limit, token and session do not execute |
| Limit validation failure | Trace ends at age,snapshot,limit; terminal arguments do not execute |
| Business exception | Original exception type/message propagates before later values/session |
| Pre-canceled token | Values, snapshot, limit, token and session are evaluated in C# order; cancellation occurs before database execution |
| checked arithmetic | OverflowException occurs before session evaluation |
| await in a value expression | Awaited value completes before the terminal session expression |
| Finite conditional | Only the selected fixed query branch evaluates its captures |
| Local mutable query | Explicit fallback classification; original AST/render execution succeeds in Native AOT |
| Unknown structural helper | Explicit fallback classification; the compiler does not execute the helper to discover its field |

Two failures were found by actual native negative cases and corrected:

1. **Copying IArgumentOperation.Syntax is insufficient.** For checked(expr), that
   Syntax can identify the inner binary expression. The first rewrite dropped the
   checked wrapper and the overflow assertion failed. Recover the complete lexical
   ArgumentSyntax.Expression from the original invocation, using span containment;
   preserve the operation's conversion/checked facts and rebind the replacement.
2. **IsImplicit does not mean an omitted source argument.** An explicit argument
   with an implicit user conversion can have that flag. Skipping it lost a capture.
   Distinguish ArgumentKind.DefaultValue from explicit source occurrences. Keep
   IInvocationOperation.Arguments in evaluation order and use Parameter separately
   for the semantic role; never sort source captures by parameter ordinal.

The selected product algorithm retains these as regression requirements in
[compile-time-design](compile-time-design.md). The prototype rejects unknown
structural receivers, arbitrary nested user invocation contexts, quoted/lambda
contexts and caller-info-sensitive captures rather than claiming their semantics
were proven. The product protocol additionally requires preservation of original
compiler-bound caller constants, nullable/unsafe/checked options, original source
mapping and enclosing overload/conversion rebinding. Those broader obligations
are acceptance work, not passed by the bounded research cases.

## 5. Zero-query-work proof and schema initialization

Instrumentation covers both semantic nodes and frontend wrapper construction.
The latter matters because record copy constructors can bypass a base constructor
counter. For every compiled test, node/wrapper construction, rendering and layout
discovery throw immediately if called. Separate counters record tree traversal.
All five query-work counters remain zero. Positive controls run the identical
runtime query and observe node/wrapper work, one render, one layout analysis and
tree visits; deliberately enabling the fault switch on that route throws.

Shared schema metadata initialization is separate. The cold first compiled query
initializes six known column descriptors; subsequent calls reuse them. Generated
schema barriers remain at the appropriate original access points. The result is
zero **per-query construction of the fixed query**, not zero process-wide metadata
initialization or zero application allocation.

An initial barrier based on RuntimeHelpers.RunClassConstructor allocated 32 bytes
per call in the native probe, confirmed by 100,000 isolated calls. It was replaced
with a direct touch of a trusted generated static descriptor field; 100,000
isolated warm calls then measured zero allocated bytes. This retains
type initialization without a reflection-style per-call helper. Arbitrary user
getters, type initializers or custom type providers cannot be declared pure by
analogy with this controlled generated schema.

Native publication completed without trim/AOT/compiler warnings and without new
warning suppression. The executable was inspected as an ELF native image and run
directly. RuntimeFeature.IsDynamicCodeSupported alone was not used as proof:
PublishAot-related managed configuration can disable dynamic code even before
native publication. No reflection member discovery, runtime expression compiler
or IL generation is present in the fixed execution path.

A separate Roslyn GeneratorDriver staging probe confirmed that ordinary generators
can produce a valid final compilation while an observer generator cannot see a
peer generator's newly emitted schema in that run. Adding the shared emitter's
schema source before analysis made it visible; suppressing only the corresponding
schema AdditionalFile in the final generator pass retained exactly one schema
declaration and still generated the DTO registrar. Design-time analysis used an
additional in-memory tree without modifying the original tree inventory. This was
a small stage-semantics probe, not the real Korda generator. Its direct csc build
reported two CS1701 reference-unification warnings; it is not included in the
zero-warning Native AOT claim above.

## 6. Candidate comparison backed by experiments

| Candidate | Actual result and decision |
| --- | --- |
| Terminal-only interceptor | Rejected by C# lowering semantics: receiver and nested arguments have already executed; it cannot remove Select/Ge/etc. |
| Full operation-DAG interceptors | Separate Linux Native AOT mechanism probe intercepted Select, From, nested Ge, Where and terminal Run. It returned 42 with zero original DSL calls, one value evaluation and two opaque carrier objects. This is a working alternative, not a compiler impossibility. |
| Whole fixed-site physical rewrite | Complete SQLite/DTO Native AOT pipeline and the SQL/semantic checks above passed. Selected default for admitted sites because it can emit direct typed execution without per-operation carriers or changing the sealed public handles. |
| Explicit generated entrypoint | The selected rewrite's emitted typed entrypoint works directly; a user-facing explicit definition/entry API was not separately implemented. It remains a possible opt-in for contexts that cannot be safely rewritten. |

The interceptor result does not prove all carriers must allocate: it describes
this bounded sealed-handle adaptation. The default decision balances the verified
execution result against the build-input/source-mapping responsibilities of a
rewrite. It does not claim EF, RDG or ComputeSharp already implement Korda's exact
whole-C# build rewrite. Source inheritance is classified precisely in
[compile-time-sources](compile-time-sources.md).

## 7. Cost measurement contract

The finite study separates direct driver, handwritten typed Dapper.AOT Runtime,
compiled Fluent, pre-rendered template, runtime Fluent and an explicit finite
choice. All execute the same two-parameter/two-row query on one open in-memory
SQLite connection. The typed Dapper and compiled controls use equivalent
CommandFactory binding and RowFactory schema-name validation. The direct driver
uses known ordinals and omits that mapping preflight, so its absolute result is
not an assertion that the mapping work is free.

Each process uses 2,000 warmups per path, seven rotated rounds of 20,000 operations,
CPU 0 affinity, thread-local allocated-byte deltas for this synchronous loop, and
collections outside the timer. Temporary raw samples remain local. These are
bounded research fixture costs, not full public OrmSession/strict mapping/lease or
product benchmark acceptance.

| Path | Campaign 1 median microseconds (range) | Campaign 2 median microseconds (range) | Allocated bytes/query |
| --- | --- | --- | --- |
| Direct driver, known ordinals | 7.546 (7.417–7.758) | 7.490 (7.310–7.576) | 1,504 |
| Handwritten typed Dapper.AOT | 7.952 (7.738–8.290) | 7.914 (7.780–8.340) | 1,608 |
| Compile-time Fluent | 7.902 (7.786–8.773) | 7.909 (7.761–8.643) | 1,608 |
| Pre-rendered template | 7.927 (7.881–8.250) | 7.913 (7.836–8.344) | 1,776 |
| Runtime Fluent | 10.853 (10.527–11.171) | 10.731 (10.615–11.373) | 6,288 |
| Explicit finite choice | 7.862 (7.808–8.401) | 7.808 (7.750–8.066) | 1,608 |

Compile-time/handwritten-Dapper ratios paired by round have medians 1.0098 and
0.9947. A deterministic 2,000-resample bootstrap over the seven paired rounds
(seed 1729) gives empirical 95% intervals [1.0034, 1.0836] and [0.9870, 1.0096]. Seven rounds on
a shared host do not establish universal parity or a speed advantage. The result
supports removal of the measured construction overhead: the compiled and typed
Dapper paths allocate equally in this bounded fixture. Both record 105 Gen0
collections across 140,000 measured operations in each process; the runtime
Fluent lane records 420. These GC totals are environment-specific, not per-query
collection promises. Direct-driver round coefficients of variation were 1.75%
and 1.16%, below the declared 15% instability check.

The initial unmatched mapper campaign and the RunClassConstructor barrier
campaign are attribution experiments only; they are not substituted into this
matched table. The pre-rendered fixture reuses SQL/layout and creates fresh typed
slot values; it is not the full public single-consumption template wrapper.

## 8. Build integration and a detected stale-output failure

The first target used only BeforeTargets=CoreCompile. A same-directory Off publish
followed by On with a compiler-host cache hit exposed a serious defect: the SDK
skipped Csc/native recompilation and reused the Off executable. It immediately
failed the fixed-query fault switch in Project. A successful build command and a
cached generated SQL file therefore did not prove the emitted program used them.

The SDK's _GenerateCompileDependencyCache runs before CoreCompile and hashes the
Compile item inventory. The corrected target replaces inputs before that cache
is calculated, retains a CoreCompile fallback hook, and records mode/input/output
mapping state in a WriteOnlyWhenDifferent additional compile input, including Off.
The corrected Off-to-On native run passed all 210 assertions; a following no-op
reused the correct native artifact and passed again. The erroneous 1.739-second
On result and equal Off/On binary sizes from the failed attempt were discarded as
invalid build evidence. The source/target contract now includes this regression.
A final repetition of the complete dual-hook/state-stamp protocol left the old
generated files and host manifest intact across Off-to-On: the host reported a
45.5-millisecond cache hit and the rebuilt native executable passed all 210
assertions. This warm-cache transition is separate from the deliberately cold-host
cost sample below; regeneration was not used to hide the stale-input defect.

Content fingerprints include original source/reference bytes, paths and the host
and shared semantic assembly identities. Source edit/rename, damaged output and
missing output each caused regeneration, while unchanged bytes retained output
timestamps. Original application source files were preserved. These tests do not
certify every option/reference alias/SourceLink/concurrent-write scenario; BUILD
and VERIFY contain the remaining complete product obligations.

| Measured item | Result and measurement boundary |
| --- | --- |
| Generated entries | 26 typed terminal entrypoints; 20 distinct SQL strings |
| Generated SQL text | 3,956 UTF-8 bytes across constants; 3,184 distinct SQL bytes |
| Generated C# | 51,137 bytes; this probe emits per-site factories/mappers and is not a fully deduplicated production generator |
| Native Off executable | 3,331,896 bytes; same multi-family consumer compiled through original runtime Fluent |
| Native On executable | 3,409,944 bytes; +78,048 bytes / +2.34% relative to that consumer |
| Separate SQLite native asset | 1,470,824 bytes; unchanged and excluded from the executable delta |
| Corrected Off publish | 11.444 seconds, one observed run with existing local package cache |
| Corrected On publish, host cache deliberately invalidated | 16.212 seconds total; 1.059 seconds inside host analysis/generation |
| Corrected On no-op publish | 1.977 seconds total; host content/output verification cache hit in 45.3 milliseconds; native assertions still pass |
| Content-stable build cache hits | Three observed builds: 1.589–2.157 seconds total; 37.0–62.6 milliseconds inside the host |
| One query expression edit | 5.768 seconds managed build, including 1.362 seconds host regeneration |
| Source rename | 8.647 seconds managed build, including 1.581 seconds host regeneration |
| Corrupted / missing generated output | Safe regeneration before compilation, 6.903 / 7.505 seconds managed build |

The last four rows establish invalidation behavior, not optimized edit latency.
The research cache is whole-input content based; it does not claim fine-grained
per-site incremental analysis. Build samples are single bounded observations on a
shared host, with package restore excluded. Native executable delta includes the
consumer's complete fixture composition and AOT reachability, so it is not an
independent per-query size constant. The final publication directory contains the
native application/driver and symbols; Roslyn/compiler/EF host assemblies are not
application runtime dependencies. Product scale and deduplication gates are fixed
in ORM-PERFORMANCE rather than inferred from these 26 sites.

## 9. Reproduction and mandatory product acceptance

Recreate the minimal topology as separate pure semantics, runtime frontend,
compiler host and native consumer projects. Bind exact Fluent symbols, retain
original data expressions, generate direct typed factories and replace only
intermediate Compile inputs. Use the same renderer DLL in both frontends; no
second SQL lowering implementation is permitted. Repeat the table fixtures,
fault switches, schema cold/warm checks and the independent carrier experiment.

For offline repetition, use an explicit local package source/cache, disable
telemetry/build servers and shared compilation, use a single MSBuild node and
restore once. Subsequent build/publish operations use --no-restore. An initial
default build attempted unrelated cloud instance-metadata access and was rejected
by automatic approval review. It was abandoned; the explicit local-only restore
and build route succeeded without credentials or permission escalation. This
environment incident is not a limitation of Fluent compilation or Native AOT.

The implementation's reproducible commands, source fixtures, negative diagnoses,
machine-readable coverage assertions, build invalidation tests and exact gates are
owned by Plan's ORM-PRECOMPILE-VERIFY, ORM-PRECOMPILE-BUILD and ORM-PERFORMANCE.
Required acceptance includes every declared SQL family/profile, generated schema
and DTO staging, cross-assembly calls, all execution lifetimes, output ownership,
caller/debug mapping and real provider/native tests. A documentation CI pass
cannot replace any of these gates. Research source, upstream copies, logs,
binaries and raw timing samples are intentionally not part of the maintained
Design or Plan deliverable.
