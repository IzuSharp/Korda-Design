# Upstream provenance and reuse policy

Status: proposed engineering policy for `Korda-Orm-01`. This records the reviewed
public source baseline and the conditions for later implementation. No commercial
jOOQ source was acquired or used, and no upstream source archive is stored in this
documentation repository.

## Reviewed jOOQ baseline

| Item | Pinned reference |
| --- | --- |
| Release | [3.21.10](https://github.com/jOOQ/jOOQ/releases/tag/version-3.21.10), published 2026-11-17; observed latest stable release on 2026-11-28 |
| Tag and source commit | `version-3.21.10` → [`3c58109e7ab69772de75e640852935ee7e284177`](https://github.com/jOOQ/jOOQ/tree/3c58109e7ab69772de75e640852935ee7e284177) |
| Root license | [LICENSE](https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/LICENSE) identifies Apache-2.0 and separately offered commercial licenses |
| Runtime license and attribution | [jOOQ/LICENSE.txt](https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/LICENSE.txt), [jOOQ/NOTICE.txt](https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/NOTICE.txt) |
| Metadata/codegen attribution | [jOOQ-meta/NOTICE.txt](https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ-meta/NOTICE.txt), [jOOQ-codegen/NOTICE.txt](https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ-codegen/NOTICE.txt) |
| Reviewed semantic mapping | [Language model](language-model.md); [dialects and generation](dialects-and-generation.md) |
| Other dependency baselines | [Execution and AOT](execution-aot.md), including Dapper.AOT, Dapper and the selected .NET drivers |
| Compiler baselines | [Compile-time sources](compile-time-sources.md), including exact EF Core 11, SDK/Roslyn, ASP.NET Core, ComputeSharp and MSBuild source/license pins |
| SQL coverage denominator | [Precompile coverage](precompile-coverage.md), with complete DSL names, QOM/public API/renderer inventories, source gaps and operation-family ownership |

The official [download archive](https://www.jooq.org/download/versions) confirms
the release series. A later patch or a mutable website is not an implicit source
upgrade: each implementation task uses the fixed commit in its input contract.

## Open-source and commercial boundaries

The root and reviewed runtime file headers allow the Apache-2.0 route for those
public files. This does not turn every feature mentioned in the manual, a Java
API comment, generated settings or a commercial distribution into available
Apache-licensed implementation material. The official
[edition comparison](https://www.jooq.org/download/) and
[licensing page](https://www.jooq.org/legal/licensing) distinguish open-source
and commercial offerings, including database/version support and third-party
components.

The distinction is visible in source. For example,
[Transformations](https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/Transformations.java)
contains commercial-gated paths, while many public node `accept` implementations
contain usable dialect-specific lowerings. Documentation of a transformation or
an empty generated branch is not its implementation. Such a capability must be
explicitly deferred, or implemented independently from SQL/database specifications
with its own evidence and tests. Record that distinction in its provenance entry.

An unavailable body does not automatically remove an otherwise required SQL
operation from scope. The full coverage catalogue identifies permitted independent
implementations, such as QUALIFY, and distinguishes profile limitations from
commercial-source availability. Every selected replacement needs its named SQL
semantics, checked preconditions and oracle tests before acceptance.

Do not fetch commercial/trial source to fill public-source gaps. A future proposal
to use separately licensed material requires a distinct rights decision before
acquisition or incorporation. Do not claim this study inherits the complete
upstream regression suite: only test files actually present in an authorized
source can be reused. New conformance tests should specify SQL behavior and
identify the implementation or database reference used as their oracle.

## Obligations for translated or adapted code

Under [Apache-2.0 sections 2, 4 and 6](https://www.apache.org/licenses/LICENSE-2.0),
the engineering distribution rules are:

- Include the license with distributed copies or derivatives.
- Clearly identify modified/adapted source files and preserve relevant source
  copyright, patent, trademark and attribution notices.
- Preserve applicable NOTICE attribution in the distribution; omit only notices
  unrelated to incorporated material.
- Track third-party material separately. The reviewed jOOQ NOTICE files include
  Apache Commons Lang attribution; determine applicability from the actual files
  reused, not from the product name alone.
- Do not imply endorsement or acquire trademark rights through the source license.

A Java-to-C# translation is not a reason to erase provenance or attribution.
The product repository must maintain the actual license texts, applicable notices
and modified-source annotations when code is introduced. The present prose-only
study links those requirements; it does not distribute a translated runtime.

## Maintainable provenance records

Every substantive port or independently implemented replacement records these
fields alongside its maintained product/design entry:

| Field | Required content |
| --- | --- |
| Semantic operation | Stable operation or feature identifier and applicable SQL contexts |
| Origin | Repository, release, fixed commit, file and symbol; applicable file license |
| Reuse kind | Direct port, adapted implementation, specification-based implementation, or API inspiration only |
| Deliberate differences | C# idiom, dependency split, ownership change, explicit rejection of an upstream fallback, or supported version boundary |
| Tests | Maintained positive/negative semantic cases, differential reference and database profiles |
| Attribution | Applicable license/NOTICE source and product distribution location |
| Maintenance owner | Product module responsible for reviewing upstream fixes and regressions |

Keep one maintained record per meaningful operation family, not a raw output file
per experiment or agent. A short table in the module's specification is sufficient
until a structured catalogue has a real machine-validation consumer. Do not add
whole repositories, source dumps, generated hashes or intermediate research logs.

## Upgrade procedure

An upstream upgrade is an explicit bounded task. Resolve its tag to a commit,
review changes in the adopted operation families and inspect both implementation
and release-note bug fixes. Update semantic cases before changing the C# lowering.
Evaluate fixes involving NULL, alias scope, parameter ordering, nested rows and
query copying even when the public signature is unchanged. Do not assume a patch
release is behaviorally irrelevant.

Rerun affected pure semantic tests, the necessary real-database cases and native
consumers; select consumers through the product module dependency registry.
License/NOTICE changes and newly introduced third-party components are part of
the same review. Unrelated upstream changes do not force a full product rewrite.
Record retained deviations with reasons and keep the previous baseline visible
in ordinary Git history.

## Implementation acceptance boundary

An implementation slice is not accepted until its origin, rights, SQL behavior,
deliberate differences and applicable tests are reviewable. Documentation CI can
validate the maintained records; it cannot establish licensing rights for unseen
material, SQL correctness or product readiness. Source gaps and unexecuted tests
remain explicit limitations in the implementation plan.

## Selected runtime and adaptation manifest

The reopened choice reuses the unmodified Dapper.AOT1.1.0 Runtime as a package,
not an untracked copy or new executor. The actual derived CommandFactory adapter
and generated RowFactory algorithms remain attributed adaptations. The maintained
product manifest must start with these operation families:

| Family | Fixed upstream implementation | Required local difference and owner |
| --- | --- | --- |
| Command lifecycle | Dapper.AOT CommandT.cs, CommandT.Query.cs, CommandFactory.cs at0e071bf05e54caecfa98c885b075fa3e247f3ecc | Runtime package unchanged; typed occurrence binding and local early-failure cleanup in Execution |
| Row generation | DapperInterceptorGenerator.WriteTokenizeMethod/WriteArgs and RowPlan at the same commit | Normal Korda SG input, strict template-bound shape, closed typed delegates and explicit registration roots |
| Bind/read conversion | jOOQ DefaultBindContext.bindValue0, Binding, DefaultBinding, Converter at3c58109e7ab69772de75e640852935ee7e284177 | Closed provider codec and descriptor protocols; no JDBC classes in pure C# |
| Constructors/presence | jOOQ Records.mapping, Functions.nullOnAllNull/nullOnAnyNull, DefaultRecordMapper branches | Move known selection to SG; explicit nested discriminator and direct constructor/init calls |
| Nested transport | jOOQ Multiset, JSONArray/JSONArrayAgg and ListAgg | Preserve positional rows/duplicates/NULL; use independently verified single-statement MySQL window/Maria guard instead of hidden session SET |
| Original compatibility control | Dapper DynamicParameters and Dapper.AOT IsDynamicBag | Controlled explicit Add/custom parameters only; object-template path retained as negative evidence |

The portable analyzer additionally uses the pinned Roslyn4.14/Immutable9 and
System.Text.Json11 private closure enumerated in generation-integration/ORM-PACKAGE.
Inspect licenses for exactly the shipped closure. Graal/JDBC artifacts were used
only for the disposable comparison and are not included in the selected NuGet
products; their source/version/license inputs remain in java-execution-options.
LinqToDB was an investigated alternative, not incorporated product source.

On Runtime upgrades audit both factory-call signatures and the code before/after
factory ownership transfer, including timeout defaults, empty-result Tokenize,
initialization cleanup and iterator disposal. On original-interceptor upgrades
re-audit every DoNotGenerate path and diagnostic severity; an Info diagnostic can
escape TreatWarningsAsErrors. Keep the actual negative native tests and generated
coverage checks. Do not silently substitute source inspiration for a promised
runtime dependency, or promise upstream semantics that a strict local wrapper
intentionally changes.

## Compiler adaptation and coverage updates

The compiler is a separate build-time product. Its precise source manifest is
maintained in compile-time-sources; the following adaptations must remain distinct
in the product provenance records:

| Mechanism | Reused source responsibility | Korda-specific responsibility |
| --- | --- | --- |
| EF query location and precompilation | Exact-symbol candidate discovery, staged diagnostics and build-time query pipeline reasoning | Registered Fluent operation catalogue and complete SQL lowering; no EF model/tracking/provider dependency, runtime expression compilation or nullable-parameter cap |
| Roslyn semantic analysis and rewriting | Actual IOperation, conversion/data-flow, source locations and compilation APIs | Evaluation groups, immutable query-region proof, portable CLR identity and preservation checks for transformed business C# |
| Request-delegate generation and ComputeSharp | Small semantic models, generated plan/emission boundaries and validated source translation mechanisms | No claim that either source already supplies the selected whole-Fluent source transformation |
| MSBuild/SDK integration | Reference inputs, compiler-input cache, editorconfig ordering, Build-lifetime task registry and FileWrites cleanup behavior | Versioned request/result protocol, verified output-root lease, atomic immutable generations and the Off/On compilation-state stamp |
| Shared SQL semantics | Reviewed jOOQ operation families and available dialect implementations | One pure C# semantic builder/renderer for both runtime construction and compiler lowering; independent replacements explicitly identified |

Inspect the exact licenses of compiler-host runtime dependencies and build assets
as well as analyzer dependencies. Keep compiler Roslyn 5.12 assets private to its
tool directory and the normal analyzer's 4.14 baseline independent; neither is an
application runtime dependency. Source adaptations preserve their actual MIT or
Apache attribution according to the pinned file, not an umbrella product label.
Database grammar inspection is evidence for capability decisions and does not
license copying server implementation code into this product.

For every jOOQ upgrade, regenerate the catalogue against the complete public
declarations, QOM and additional renderers before accepting the new pin. A newly
discovered required operation must receive a binding, shared semantic recipe,
profile disposition and owned tests. A removed/renamed source member needs an
explicit reviewed reconciliation. No coverage percentage may silently shrink its
denominator to the operations already implemented by the compiler.


## Fourth-round batch, grid and Raw adaptation records

Extend the same provenance manifest; do not copy an upstream repository into the
product tree. Each adapted file records original path, full source commit, license,
local algorithm changes and the tests that protect them.

| Mechanism | Exact source | Required local changes / ownership |
| --- | --- | --- |
| Native versus sequential batch | Dapper.AOT 1.1.0 CommandT.Batch.cs at 0e071bf05e54caecfa98c885b075fa3e247f3ecc | Source-inspected dispatch boundaries; original compatible sequential route, explicit provider DbBatch adapter for transaction/timeout/heterogeneous commands; ORM-BATCH |
| Typed grid rows | Dapper.AOT.Analyzers/AotGridReader.cs at the same pin | Retain typed Tokenize/Read loops and buffer protocol; explicit async navigation, strict mapping and independent resource lease; ORM-MULTIRESULT |
| Grid ordering and disposal | Dapper/SqlMapper.GridReader.cs and .Async.cs at 188094784256da61d7a37c43ea54c64213c2ce7c | Retain consumed-result/index ordering at source level; preserve primary exception and avoid inherited reflection mapping; ORM-MULTIRESULT |
| Anonymous parameter inference | Dapper.AOT ParamPlan.AppendShapeLambda, CommandFactory.Cast and interceptor parameter emission at the fixed pin | Ordinary SG closed capture functions, never-invoked type witnesses, explicit registrar roots and frozen typed cells; ORM-GENERATOR / ORM-RAWSQL |
| Raw column mapping | Dapper.AOT RowPlan and token/read emission at the fixed pin | Actual-column OrdinalIgnoreCase matching through the existing mapping plan; reject ambiguity and use fixed provider codecs; ORM-GENERATOR / ORM-EXECUTION |
| Provider parameter/batch/text parsing | Npgsql 4d174200ed48e3e3ab16419dbf84dd655da59de6, MySqlConnector 95875a195369f0dd804f63ded2f95da3fed59ec2, Microsoft.Data.Sqlite 9e685c7a52d1a344d133a3d370e458db97417b3f | Reuse driver packages/public APIs; source inspection supports capability and failure tests, not a copied parser/protocol implementation |

Dapper and Dapper.AOT adaptations retain Apache-2.0 notices. The rejected public
WrappedDbDataReader .NET 11 path and its IL2093 failure remain in the upgrade
checklist; do not suppress the annotation conflict or silently change the pinned
runtime. Verify any later upstream fix through both strict native publication and
execution, output/lifetime failure cases and exact package inspection. Batch API
stability (especially MySqlConnector's experimental surface) and driver-specific
unread-statement disposal are separate upgrade risks, covered by provider fixtures.
