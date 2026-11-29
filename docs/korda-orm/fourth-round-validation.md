# Fourth-round validation: transparent AOT and execution extensions

Status: research evidence for proposed contracts **0.4.0**, not product acceptance.
The existing product repository remains read-only. Previous evidence in
[compile-time validation](compile-time-validation.md) and [mature execution](mature-execution.md)
retains its original date, environment and scope; it is not counted as a rerun.
This round rebuilt disposable experiments after recovering the current PR branches.
Only this concise report, source indexes, designs and implementation packets are
retained in Git. Prototype source, scripts, packages, databases, binaries and raw
measurement output remain temporary and are not part of either repository.

## 1. Questions, results and limits

| Question | Newly executed evidence | What it establishes / does not establish |
| --- | --- | --- |
| Can ordinary provider usage activate compilation and mapping automatically? | A locally packaged SQLite product imported buildTransitive assets; the unannotated consumer needed no direct Precompile reference, profile JSON, mode property or Interceptor setting | A bounded packaging/host/generator/native route works. The complete eight-package transitive/multiple-provider closure remains a product gate. |
| Is Auto independent from Native AOT eligibility? | Auto → Off → Auto in the same obj/bin directories, each published native executable passed 24 functional assertions; final source had 12 functional compiled sites, one additional cost site and three original-source paths | Fixed/finite hits avoid AST/render work; dynamic/missing-binding sites retain a legal static runtime route. These are repeated campaigns over the same assertions, not 72 distinct tests or full catalogue coverage. |
| Does profile fallback preserve evaluation? | Native profile-miss fixture replayed captured values, preserved side effects and exception order, and built the runtime AST exactly once | Supports the bounded replay mechanism; the separate five-bridge probe below checks public accessibility and frozen reuse, while complete catalogue replay remains a product gate. |
| Are invalid outputs hidden by Auto? | A deliberately missing binding let Auto run while the internal coverage checker failed; Require failed. Deliberately invalid generated C# failed Auto; fixing it restored the native pass | Optimization misses and invalid/inconsistent output have distinct policies. Build success does not close a required missing binding. |
| Are all five newly specified replay bridges callable by an unrelated consumer? | A separate pure library/native consumer passed 21 assertions; an independent negative consumer failed with two CS0122 diagnostics for internal AST/builder access | Exact five public signatures and bounded frozen scalar/list/Limit/Offset behavior; no consumer friendship or second snapshot. This small model is not full C07 replay. |
| Can the last frozen-value/pure-validator additions execute natively? | A separate split-assembly contract executable passed 36 assertions, with dynamic code false, one snapshot and zero codec preparations | Representative real scalar/list/value/validation behavior; not the complete portable identity/renderer/compiler declarations or product implementation. |
| Can natural Raw SQL use ordinary known parameter/DTO types? | Ordinary incremental generation and original Dapper.AOT runtime passed 44 SQLite plus 14 PostgreSQL native assertions, with expected negative generator builds; exact cases in [Raw evidence](raw-sql.md#9-actual-fourth-round-evidence-and-remaining-gates) | Static anonymous/named argument binding and actual-column mapping work without a runtime compiler. Unknown object shapes, arbitrary SQL rewriting and the final complete public facade remain separate boundaries. |
| Can the selected multiple-result adapter run on the real providers? | The final source-adapted typed grid, not only the earlier inheritance candidate, passed one 125-assertion native run: native guard1, SQLite20, shared grid/fault40, PostgreSQL20, MariaDB22, MySQL22; exact cases in [execution evidence](execution-batch-results.md) | Typed rows, provider batch routes and lifetime/error boundaries have live evidence. Full public BatchPlan/Raw/generator composition and all provider policies remain product gates. |
| Do the final new public declarations compose across assemblies? | An independent public consumer compiled the final 15 declaration inputs with zero warnings/errors; seven separately built access/constraint negatives failed with their expected diagnostics | Checks combined signatures, accessibility, constraints, nullable annotations and real upstream types. Throwing reference bodies and explicit old-type placeholders do not establish implementation or native behavior. |
| Do fixed compiled performance gates pass? | Two short matched native SQLite campaigns measured equal 1,528 B/op for compiled/control, but elapsed ratios were 1.569 and 0.984 | The bounded sample had +0 B allocation. Timing is unstable and does not pass or weaken the retained 1.15×/+256 B full-public-path gates. |

The exact source mechanisms and reproduction details for A/B/C are respectively
in [compiler sources](compile-time-sources.md),
[batch/multiple results](execution-batch-results.md), and [Raw SQL](raw-sql.md).
Those reports distinguish experiments from specified future behavior. Batch mixed-entry
experiments used frozen template-shaped and Raw commands, not an implemented full
Fluent compiler/BatchPlan product. The Raw probe likewise validates selected mechanisms
without claiming that every final public facade signature already exists. No sum of
small probe assertion counts is a measure of SQL language completeness.

## 2. Recovered and verified execution inputs

| Input | Exact fourth-round value |
| --- | --- |
| Platform | Linux x64, Debian 13; no Windows/macOS/mobile execution claim |
| SDK | .NET SDK 11.0.100, SDK commit 297acf930f; runtime 11.0.0; C# 15 |
| SDK source | Official builds.dotnet.microsoft.com SDK archive; SHA-512 `1bec9cca2ec689b1e80245b84f2b53c9441d1aa6daccf2ceb27490768bffa95954fa585bd275def31069d874d543d9ba9e6591fe9ade2dbd9f34ec5c0fd0050c` |
| Native linker | GCC 14 through `CppCompilerAndLinker=gcc`; actual produced ELF executed |
| Mature runtime | Dapper.AOT 1.1.0, source 0e071bf05e54caecfa98c885b075fa3e247f3ecc |
| Dapper source control | 2.1.100, source 188094784256da61d7a37c43ea54c64213c2ce7c |
| PostgreSQL driver/server | Npgsql 11.0.0 at 4d174200ed48e3e3ab16419dbf84dd655da59de6; temporary PostgreSQL 18.7 |
| SQLite driver | Microsoft.Data.Sqlite 11.0.0 at EF Core source 9e685c7a52d1a344d133a3d370e458db97417b3f; driver-owned native SQLite asset |
| MySQL/MariaDB driver | MySqlConnector 3.0.0 at 95875a195369f0dd804f63ded2f95da3fed59ec2 |
| MySQL server | Official minimal binary distribution 8.4.11; SHA-256 `383f54e124d5f325d67f0c6912a8f96814eedc761a17ea30112e52fa4cc6b143` |
| MariaDB server | Official archived Debian packages 11.8.10; package SHA-256 checked against the repository index |
| Portable mapping generator | netstandard2.0, Roslyn 4.14; compiler host Roslyn remains a separate build-only closure |

Official sources: [.NET SDK archive](https://builds.dotnet.microsoft.com/dotnet/Sdk/11.0.100/dotnet-sdk-11.0.100-linux-x64.tar.gz),
[PostgreSQL Debian repository](https://apt.postgresql.org/pub/repos/apt/),
[MariaDB 11.8.10 archive](https://archive.mariadb.org/mariadb-11.8.10/repo/debian/),
and [MySQL 8.4.11 binary](https://cdn.mysql.com/Downloads/MySQL-8.4/mysql-8.4.11-linux-glibc2.28-x86_64-minimal.tar.xz).
Servers were initialized in separate temporary data directories and used only for
their local fixtures. In this workspace, process/network isolation required
server start, native consumer execution and server stop within the same command.
No pre-existing external database was modified. MariaDB fell back from unavailable
io_uring to its ordinary asynchronous-I/O implementation; no elevated privilege
or host security change was required.

## 3. Frozen values and pure occurrence validation

Construct an ordinary Contracts library and an independent public consumer. The
library contains only the bounded reviewed typed-cell/value/token/list-shape and
pure validation mechanisms. Use the final ParameterOccurrence order:
`(SlotId Slot, int ElementIndex, int Ordinal, string Name, SqlTypeDescriptor Type)`.
No Dapper/provider/Roslyn package is involved in this probe. The contract surface
does not admit a consumer-created unchecked cell or a token's raw typed value.

The 36 assertions cover:

- Mutable scalar capture snapshots once; repeated token retrieval preserves the
  same frozen value. Caller mutation, missing slot, wrong closed generic carrier,
  wrong descriptor and a default token produce the specified outcomes.
- List capture enumerates once, preserves element identity and checks arity. A
  real empty list remains a valid bound logical shape and differs from no list.
  Generated normalized occurrence IDs are not substituted for original lookup
  handles; scalar/list kind mismatches fail before provider work.
- Nonnegative occurrence constraints affect only their declared occurrence. A
  negative value fails the pure validator before codec preparation and before a
  later session-expression sentinel; zero is legal. Unknown constraints, bad
  element indices and carrier/metadata mismatches fail deterministically.
- Nullable input bypasses a nonnull snapshot callback; required NULL is rejected.
  Missing policy and a throwing snapshot preserve the declared diagnostic and
  original cause. Merely compiling a throw-only declaration cannot pass these
  behavioral checks.

The run printed `dynamic-code=False snapshots=1 codec-preparations=0` and
`36 assertions PASS`. The produced file was an x64 ELF, published with no warning.
This closes a representative behavioral gap from the previous round; it does not
assert that all final declarations compile together or that the whole renderer,
portable CLR identity algorithm, binding catalogue or provider code exists.

Reproduce in scratch from the fixed Design declarations, with nullable/C#15 and
strict trim/AOT diagnostics, a net11.0 console consumer referencing the library:

```sh
DOTNET_CLI_TELEMETRY_OPTOUT=1 DOTNET_SKIP_FIRST_TIME_EXPERIENCE=1 \
MSBUILDDISABLENODEREUSE=1 dotnet publish Consumer/ContractProbe.csproj \
  -c Release -r linux-x64 -p:PublishAot=true -p:CppCompilerAndLinker=gcc \
  -p:UseSharedCompilation=false --disable-build-servers -m:1
./Consumer/bin/Release/net11.0/linux-x64/publish/ContractProbe
```

Use the ordinary native compiler for another environment and record the actual
toolchain. The environment variables only disable telemetry/first-run work and
build-server reuse; they do not suppress diagnostics. Official-only NuGet sources,
exact package versions and an isolated temporary restore/output root make the
run reproducible without machine credentials or a warmed package cache.

### Public frozen replay bridge experiment

The independent Language-shaped pure library exposed exactly
CompiledSqlValues.FromCaptured/In/NotIn and CompiledSqlReplay.Limit/Offset in
Korda.Orm.Compilation. A separate native consumer with no InternalsVisibleTo
passed **21 assertions**, including scalar/list/Limit/Offset snapshot-once reuse,
reused Field slot identity versus a fresh Field identity, valid empty In/NotIn
versus missing/default arrays, default tokens, negative limit/offset/null query
checks, and an original guard preventing a later action. An independent negative
consumer naming internal SqlNode/SqlSemanticBuilder failed with two CS0122 errors.
The library/consumer build used the same strict SDK/native settings above. The
probe verifies the five exact public bridge signatures and bounded behavior in a
small pure model, not complete SQL replay or the full product surface.

## 4. Final combined declaration check

After the last Raw scalar/DynamicRecord and provider-seam review, a separate
PureReference library, ExecutionSurface library and unrelated Consumer compiled
the final declarations using C#15 and strict warnings. There is no consumer
InternalsVisibleTo. Real Dapper.AOT1.1.0, Microsoft.Data.Sqlite11.0.0, Npgsql11.0.0
and MySqlConnector3.0.0 packages supply upstream public types; only pre-existing
Korda types absent from this research are explicit reference-only placeholders.
Method bodies become throwing reference stubs. This is a declaration check, not
an implemented product or a new Native AOT behavioral experiment.

The 15 inputs are the final Core infrastructure, command/ParameterTarget,
internal-codec, output-codec, argument/output, reader-lease and result-carrier
declarations; C07/C09 compiled entries; all 32 Fluent cardinality overloads;
the complete Raw public inventory; five public replay bridges; Batch nonquery
and MultipleResults partials/extensions; and CompiledRow registration metadata.
Normative blocks are merged or split as required by their declared assembly/file
ownership, and the explicitly specified typed-tuple arities are expanded.
Repeated declarations are first checked for equality. The consumer exercises
named arguments for value/elements/query/count as well as cross-assembly factory
subclassing, Raw overload selection, command conversion and result ownership APIs.
The final BindRawDynamicReader declaration is included.

The positive Release build completed with **zero warnings and zero errors**.
Seven independent negative consumers reuse those exact built reference assemblies:

| Forbidden operation | Observed expected diagnostic |
| --- | --- |
| Construct internal ExecutionCommand | CS1729 |
| Construct internal PreparedParameterWriter | CS1729 |
| Construct internal ProviderCodecCatalog | CS1729 |
| Name internal IExecutionArguments | CS0122 |
| Supply a class for compiled TArgs constrained to struct | CS0453 |
| Call internal BindTarget from the unrelated consumer | CS1061 |
| Override sealed AddParameters | CS0239 |

All seven failed as expected. The final 15 declaration input hashes were checked
against the compiled inputs after refreshing the source documents. Their sorted
full-hash manifest has aggregate SHA-256
`af8888d30982ad58e58a1df2ee3b5a52b696dca0e2599696c7653556529d8a19`.
The manifest, transformer, reference sources and build logs remain temporary;
none is a repository deliverable. Recreate the three assemblies from these pinned
normative sections and run the ordinary strict build, with the same exact package
references and isolated restore root:

```sh
DOTNET_CLI_TELEMETRY_OPTOUT=1 DOTNET_SKIP_FIRST_TIME_EXPERIENCE=1 \
MSBUILDDISABLENODEREUSE=1 dotnet build Consumer/Consumer.csproj \
  -c Release --no-restore --disable-build-servers -m:1 \
  -p:UseSharedCompilation=false
```

For each negative case, compile a separate consumer that performs only the named
forbidden operation against the just-built libraries. Do not treat the reference
bodies as executable validation. Foundation must still compile the complete
implemented shared surface, and each module must execute its actual acceptance
fixtures; the bounded native probes above cover selected mechanisms separately.

## 5. Performance interpretation

The automatic-precompile probe ran two independent native processes with CPU
affinity, 2,000 warmup operations and seven rounds of 10,000 queries per campaign.
Both sides used the same SQL, value capture/validation, RowFactory and unchanged
Dapper adapter. Campaign 1 measured 11.142 μs compiled versus 7.103 μs control;
campaign 2 measured 7.270 versus 7.391 μs. Individual rounds ranged roughly from
6.5 to 31.9 μs. Both paths allocated 1,528 B/op in both campaigns.

These noisy elapsed results do not establish a stable ranking or a passed timing
gate. No campaign was repeated until it happened to pass. The full public session,
package and contract implementation is also absent from this bounded probe.
Keep P7/P8/P9 and the existing <=1.15× and <=256 B/op limits unchanged. The Raw probe separately ran two native campaigns with CPU affinity, 1,000 warmup
operations and seven rounds of 4,000 calls. Both sides used the same session,
profile, mapping registry, strict factory and lifetime, while one generated
anonymous capture and the other supplied the equivalent hand-captured typed bag.
Allocation was 1,848 versus 1,824 B/op (+24 B for the ordinary anonymous object).
Elapsed medians were 10.473 versus 8.503 μs, then 7.622 versus 7.876 μs. These also
reverse ranking and do not establish stable time parity. They isolate parameter
capture rather than compare a complete final Raw product against handwritten
Dapper. Batch/grid timing was not measured in this research. Their prescribed
future comparisons match parameter validation, transaction/transport, mapping,
completion and ownership, as fixed in the Performance packet.

## 6. Required final product gates

Foundation must compile the complete implemented 0.4 shared surface in the fixed
assembly direction, including public generated replay bridges, static mapping
identities, raw binding registrar markers, ParameterTarget, immutable command
entries and pending output completion. Neither the reference-only combined
declaration check nor the 36-assertion behavioral subset is a substitute.

Module acceptance then requires the complete source-derived SQL catalogue and
all final Fluent compiler cases; ordinary/transitive provider-only consumption;
unannotated/external/record/struct/closed-generic DTOs; original runtime paths in
Auto misses and Off; no runtime Roslyn/EF or reflection mapper; actual native
Batch/Grid/Raw/provider lanes; simultaneous mapping/navigation/disposal failures;
output and transaction ownership; exact-arity multiple results; and all frozen
performance budgets. The graph keeps start dependencies separate from real-peer
acceptance dependencies so the work remains independently startable.

Cross-platform/RID/IDE coverage, full combined API behavior, source-catalogue
implementation and final product cost remain unproved by this research. They
have explicit implementation owners and tests. They are not new architecture
choices, silently omitted scope or permission to publish, merge or modify Korda.
