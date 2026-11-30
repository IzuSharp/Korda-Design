# Generator execution, incremental inputs and assembly linking: round three

Status: active Linux x64 research. This extends the original-source debugging
evidence in [toolchain-validation-round2.md](toolchain-validation-round2.md).
It is evidence for real generator execution and its integration seam, not
acceptance of the complete SDK, semantic cache or IDE. Temporary driver code,
generated files, assemblies and observations remain outside the repositories.

## 1. Actual execution routes

The experiment uses the installed .NET SDK 11.0.100, Roslyn 5.12.0 and .NET
11.0.0. A real `CSharpGeneratorDriver` runs an `IIncrementalGenerator` and a
classic `ISourceGenerator`, then `RunGeneratorsAndUpdateCompilation` returns
the updated compilation. That compilation is actually emitted and invoked in
.NET. No expected result is used to generate the source.

For the downstream compiler check, retain every syntax tree's exact text,
original path and SHA-256, then supply the complete tree set to the existing
Roslyn -> static IL -> owned typed CFG -> ordinary/optimized JS pipeline.
This reconstructs a second compilation under the experiment's explicit assembly
relocation. It proves that the real generated source enters the executable
pipeline; it does **not** prove that the research host passes the identical
`Compilation` object directly between its generator and Emit stages. The product
algorithm retains that same final compilation as specified in
[compiler-frontend.md](compiler-frontend.md).

The .NET child processes use a fail-closed Linux no-network launcher and local
reference/analyzer assemblies. Direct compiler invocation avoids package restore.
Two CS1701 warnings arise when compiling the driver against the installed Roslyn
assemblies' System.Runtime 10 references and the .NET 11 reference set; the driver
then executes successfully on .NET 11. Do not report this driver build as warning
free. These warnings are separate from diagnostics emitted for the fixture inputs.

## 2. TG-R3-01: tracked inputs and actual generated behavior

`RuleGenerator` reads an AdditionalText named `rule.rule` containing a factor and
offset, ignoring a trailing `#` comment. Its parsed value is an equatable record.
A second incremental provider reads `build_property.RuleDelta` through
AnalyzerConfigOptions. Named tracked steps are Rules, Config and Combined. The
output is a checked `GeneratedRule.Apply` method. A classic generator contributes
a constant of seven. The ordinary source returns Apply(20) plus that constant.

Reuse the actual returned driver between these six stages:

| Stage | Input change | Actual .NET result and both emitted JS results | Relevant tracked observation |
| --- | --- | --- | --- |
| Initial | factor=2, offset=1, delta=0 | 48 | Rules/Config/Combined are New |
| No change | Identical input instances and options | 48 | Incremental SourceOutput is Cached |
| Semantic no change | AdditionalText comment only | 48 | AdditionalTexts Modified; Rules Unchanged; downstream Combined and SourceOutput Cached |
| Additional value change | offset becomes 3 | 50 | Rules and Combined Modified; generated body changes |
| Configuration change | delta becomes 5 | 55 | Config and Combined Modified; generated body changes |
| Origin change | Insert two blank lines in the ordinary source | 55 | Generated rule contents and emitted behavior unchanged |

Each source set passes the independent reconstructed .NET invocation and one
input in each JS variant, with zero retained EH frames. The driver's own original
Emit result is compared separately with the reconstructed .NET result. Six stages
are six input generations, not six independent language features or six full
incremental compiler implementations.

Tracked steps are qualified by generator identity. The classic generator's
SourceOutput can be Modified after a semantically irrelevant AdditionalText edit
while the incremental generator's SourceOutput is Cached. Flattening both into
one unqualified "SourceOutput" observation would give a misleading cache claim.
Origin-only equivalence does not establish that source maps were regenerated;
the debug lane has its own map assertions.

## 3. TG-R3-02: explicit generation stages

A DTO generator emits a type whose presence another generator checks through
the input compilation's semantic model. In one ordinary driver run, the consumer
generator cannot see its sibling's newly produced type; the emitted executable
returns 23. Run the DTO generator first, feed its updated compilation to a second
explicit driver, then emit the final compilation: the executable returns 123.
Both cases independently pass .NET and ordinary/optimized JS execution.

This establishes the build ordering already selected for binding and Code First
pre-generation. It does not justify repeatedly running arbitrary generators until
a fixed point. The build graph must declare the stages and reject cycles. A user
generator remains build-time .NET code and is not shipped as browser runtime code.

Two negative controls execute the driver without claiming JS execution:
malformed rule input produces the generator's KJSG001 diagnostic; a generator
which throws produces Roslyn CS8785. Downstream publication must fail on the
declared error policy and must not reuse an old success manifest as new output.

The combined executable total for TG-R3-01/02 is eight generated source sets and
eight inputs per JS variant. The two diagnostics are separate compile-time checks.

## 4. TG-R3-03: adapted official driver assertions

Four named tests from pinned Roslyn
[GeneratorDriverTests.cs](https://github.com/dotnet/roslyn/blob/1324e1d34a0490454837a22370e75bbaeecffb87/src/Compilers/CSharp/Test/Semantic/SourceGeneration/GeneratorDriverTests.cs)
were reconstructed around a callback-counting classic generator and the actual
installed driver:

| Upstream identity | Executed assertion |
| --- | --- |
| Running_With_No_Changes_Is_NoOp | Running an empty driver leaves the input compilation unchanged |
| Generator_Is_Not_Initialized_If_Not_Run | Constructing the driver does not initialize the generator |
| Generator_Is_Initialized_Before_Running | Initialize occurs before Execute |
| Generator_Is_Only_Initialized_Once | Reusing the returned driver does not initialize the generator again |

All four assertions pass. These are adapted assertions from the pinned MIT
source, not execution of Roslyn's complete xUnit suite or all of its historical
reference/parse-option combinations.

## 5. TG-R3-04: the official JSON incremental generator

Load the actual `System.Text.Json.SourceGeneration.dll` from the installed .NET
11 reference pack. Run its real incremental generator over an attributed Metadata
context and a Person DTO, emit the resulting compilation and inspect both output
hashes and named tracked reasons. The following assertions adapt
[JsonSourceGeneratorIncrementalTests.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/tests/System.Text.Json.SourceGeneration.Unit.Tests/JsonSourceGeneratorIncrementalTests.cs):

| Input generation | Generated files | Actual incremental observation |
| --- | --- | --- |
| Initial | 5 | SourceGenerationSpec and SourceOutput New; compilation emits successfully |
| Same input | 5, identical content hash | SourceGenerationSpec and SourceOutput Cached |
| Equivalent whitespace edit | 5, identical content hash | Semantic extraction is revisited; SourceGenerationSpec Unchanged and SourceOutput Cached |
| Change Age from Int32 to Int64 | 5, changed content hash | SourceGenerationSpec Modified; affected SourceOutput Modified; compilation emits successfully |

The corresponding upstream names are
IncrementalGenerator_SameInput_DoesNotRegenerate,
IncrementalGenerator_EquivalentSources_DoesNotRegenerate and
IncrementalGenerator_DifferentSources_Regenerates. Four input generations exercise
those three adapted assertions. This lane validates the official generator and
resulting .NET compilation; it does not claim that all of its generated serializer
implementation was translated into JS. The Full Stack lanes instead extract its
effective metadata and compile Korda's admitted codec plans with real DTO bodies.

## 6. Implementation consequences and remaining acceptance

The final input snapshot includes generator/analyzer assembly identity and hash,
AdditionalText path and exact contents, effective analyzer configuration,
parse/compilation options, references and every emitted source tree. Cache entries
retain diagnostics and generated source provenance as well as executable bodies.
A semantically equal generator model may reuse its own output while changed
ordinary-source origins still invalidate map output. Generator execution and the
downstream semantic cache are separate layers with independently observable work.

Classical and incremental source generators use Roslyn's supported driver APIs;
Korda does not reimplement their scheduler or infer cache hits from timestamps.
Explicit pre-generation yields the initial consumer tree set, then its ordinary
generators run once on that complete compilation. Preserve original diagnostics
and distinguish a generator exception from a valid empty generation.

This settles the tested generation-order and input-equivalence questions.
Sections 8–10 extend it with actual MSBuild inputs, a two-project graph, selected
cache invalidations, concurrent publication, browser debug storage and Vite map
composition. Unexecuted invalidation categories and complete SDK/IDE acceptance
remain obligations; the ledger does not relabel the whole future task list as
executed results.

## 7. TG-R3-05: independent PE compilation and scoped static linking

Ten actual independent assemblies are compiled by the installed official C#
compiler with portable PDBs, deterministic output and version 1.0.0.0. Each PE is
decoded independently, then its types, methods, signatures and IL are joined by
resolved assembly identity before the shared typed-CFG importer and static JS
emitter. The ordinary and optimized outputs execute the same 45 requests as the
actual .NET assemblies. Both have zero differences and zero retained EH frames.
Actual Linux Chromium repeats 45 per variant with no Node Buffer or page errors.
This is static linking of separate compiled PEs into one executable JS module,
not concatenating all C# sources before Roslyn compilation.

| Assembly group | Actual contents and boundary |
| --- | --- |
| Contracts | ICodec<T>, Base<T>, Box<T>, Cell<T>, generic Counter<T>, abstract Rule and DomainFailure |
| Codecs | Stateful IntCodec, BoxCodec<T> composing an ICodec<T>, derived AddRule and shared ref/failure helpers |
| Rules | Independent generic-interface consumer/factory, capturing closure, shared generic static access, virtual dispatch and async Task method |
| TwinA / TwinB | Identical textual Duplicate.Payload types in different assembly identities, independent statics and module initializer counters |
| CycleA / CycleB | Real reciprocal IA/IB metadata references and NodeA/NodeB object links; a temporary reference shell assembly is excluded from the final input set |
| App | A separately compiled consumer referencing both twins through distinct extern aliases, the shared contracts/codecs/rules and the cycle |
| TypeEqA / TypeEqB | Additional attributed metadata declarations imported without claiming type-equivalence behavior in this lane; the separate language ledger owns that question |

The joined input contains 30 type definitions, 54 method definitions and 812
instructions. Fourteen synchronous scenarios run with values -1, 0 and 5, and
one async scenario runs with those same three values: 42+3 requests. The earlier
eight-assembly/39-input checkpoint is contained in this extension.

| Scenario | Observed requirement |
| --- | --- |
| 00 | The separately compiled configured IntCodec adds offset 3 on read; BoxCodec<Int32> dispatches through its retained interface; output and converter read/write counts agree |
| 01 | Codecs, Rules and App all increment the same Counter<Int32>, producing 1:2:3; Counter<String> separately starts at 1 |
| 02 | A boxed TwinA instance is A, is not B, and typeof(A).Equals(typeof(B)) is false |
| 03 | TwinA/TwinB static counters remain independent despite identical FullName |
| 04 | Both types display Duplicate.Payload; internal assembly identity must not leak into Type.FullName |
| 05 | An independently returned closure retains and mutates the same captured cell across two calls |
| 06 | An abstract Rule reference invokes the derived AddRule implementation across assembly boundaries |
| 07 | A returned managed ref aliases the inherited Box<Int32>.Value field; adding nine changes the original object |
| 08 | A derived exception constructed in Codecs is caught by its shared contract type, retaining message and public type name |
| 09 | Unboxing Cell<Int32> copies the value; changing the copy does not change the box |
| 10 | Copying Cell<Box<Int32>> copies the struct but retains its reference field alias |
| 11 | Two generic codec reads and writes share one configured converter and exact counters |
| 12 | Both independent module initializers ran once; all repeated inputs still observe counters 1:1 |
| 13 | The actual cyclic assembly/type references dispatch through IA/IB and return 2*value+10 |
| Async | Rules awaits Task.Yield, then calls the retained codec; App awaits that Task and observes result 7+value and one read |

### 7.1 Identity, import admission and negative controls

The temporary host qualifies owned definition keys with a stable assembly-identity
prefix. That prefix is a hash of AssemblyName.FullName, not a PE content hash.
This is a transport encoding within one explicitly selected load scope, not a
replacement for the public ModuleIdentity/LoadScopeId/AssemblyIdentity contract.
The product resolver retains its full logical module scope and separately checks
content/profile/ABI compatibility. Same identity with different implementation
cannot be silently merged; equal input identity and equal bytes can be deduplicated.

Actual negative controls remove Contracts, remove Codecs and add a second PE
named Multi.Contracts with the same AssemblyName but an altered Counter.Next
body. The linker rejects the first two unresolved type/method closures and the
third conflicting implementation before emission. A repeated identical PE input
does not add duplicate methods. The conflict control is an actual alternative
compiled implementation, not only mutation of a hash string.

All owned definitions and source method references resolve in the join. Closed
generic arguments retain their defining identity, including repeated metadata
tokens in different modules. Reflection display names remain distinct from
identity keys. Module initializers are explicit exact method roots associated
with their defining module, so neither assembly-name prefixes nor the DCE pass
can make them disappear. Cross-module async builder calls retain the closed state
machine's implicit MoveNext/SetStateMachine roots.

### 7.2 Failures found and implementation consequence

The first real join exposed four semantic defects: the internal identity prefix
leaked into Type.FullName; Type.Equals(Type) lacked its exact intrinsic; a derived
exception's base constructor did not initialize the existing receiver's message;
and optimized reachability omitted the async builder's implicit state-machine
methods. The added module-initializer scenarios then exposed a fifth requirement:
the runtime and linker must consume each definition's exact scoped initializer
key, not a hardcoded single-module name. The repaired shared mechanisms pass the
45-input Node/browser ordinary/optimized corpus. These observations do not accept
every cross-module reflection operation or every dynamic loader policy.

Each run binds selected PE and source hashes, decoded input hashes, host binary
and source hashes, research import/link scripts, exact binding tables and the
transitive runtime/provider dependency closure to the generated output hashes.
Browser packaging rechecks that closure before bundling and records the resulting
bundle, request and oracle hashes. A later core/provider edit invalidates reuse
of that publication as a current run. This is provenance admission, not an
incremental compiler cache-hit implementation.

This lane still uses the shared typed CFG. The public canonical C03 producer,
verifier and emitter remain separately measured. Multi-load-scope duplication,
netmodules, independent executable ESM chunks, incremental graph publication and
all cross-module serializer policies need their own integration evidence.
[FS-R3-E03](full-stack-validation-round3.md#7-fs-r3-e03-effective-metadata-and-codecs-across-actual-assemblies)
now adds real effective metadata and generated stateful codecs across four PEs.
The small BoxCodec here remains a bounded generic consumer, not proof that all
Code First policies link across arbitrary libraries.

## 8. TG-R3-06: actual MSBuild graph and evaluated input changes

The installed SDK 11.0.100 executes MSBuild
18.12.2-1.26529.118+297acf930 on Linux x64. Two ordinary net11.0 projects, Shared
and App, form a real ProjectReference graph of two nodes and one edge. App uses
the actual compiled incremental RuleGenerator as an Analyzer, a rule.rule
AdditionalFile, CompilerVisibleProperty RuleDelta and the SDK-generated
editorconfig. A linked file outside the project directory is a Compile item.
Conditional items select Host.Browser.cs or Host.Node.cs; ServerOnly.cs contains
an actual #error and is excluded from the client compilation.

The projects select C# 15, nullable analysis, deterministic output, portable PDB,
embedded source and no shared compilation server. NuGet sources are cleared and
the local framework pack supplies references. Every .NET process runs through
the fail-closed Linux network-denying launcher. The research generator's own
compilation reports one CS1701 compatibility warning against the installed
Roslyn assemblies. The successful project builds themselves have zero warnings
and errors; the deliberately invalid AdditionalFile is a separate failure.

Capture evaluated Compile, ReferencePath, ReferencePathWithRefAssemblies,
Analyzer, AdditionalFiles, EditorConfigFiles and relevant build properties after
an explicit Build/Rebuild target. Hash their actual content together with project
and imported configuration, SDK/compiler identities and the emitted artifacts.
The App snapshot contains six Compile items, nine analyzers, one editorconfig
and 378 recorded input entries in this fixture. Preserve item kind and metadata;
a reference assembly is not interchangeable with its implementation assembly.

Two early capture errors were detected and excluded from the result set. Adding
MSBuild -getItem without an explicit target suppresses the default build, so
old bin outputs were not fresh evidence. The evaluated item is EditorConfigFiles;
AnalyzerConfigFiles is the Csc task parameter, and querying it as an item falsely
reported no configuration. The corrected 14-stage sequence was rerun in full.

### 8.1 Reconstructible sequence and actual compiler work

Shared exposes a public constant and Apply, which calls a private multiply body.
App combines that result with the generated rule, a linked-file value and a
profile-specific host value. It also exposes an async method with a hoisted seed,
a captured incrementing lambda and a yield iterator. In every successful stage,
run Run with -1, 0, 4; Async with 0, 1, 4; Sequence with 0, 1, 5; and Closure
with 0, 2, 4. These are twelve requests, including a real managed exception.

| Stage | Actual change | Projects whose Csc task executes | Run(4) |
| --- | --- | --- | --- |
| 00 | Initial Browser build; private multiplier 3, public constant 5, generated offset 1, delta 0 | Shared, App | 45 |
| 01 | No changes | Neither | 45 |
| 02 | Private multiplier becomes 4 | Shared only | 49 |
| 03 | Public constant becomes 6 | Shared, App | 50 |
| 04 | AdditionalFile comment only | App | 50 |
| 05 | AdditionalFile offset becomes 3 | App | 52 |
| 06 | Analyzer configuration delta becomes 5 | App | 57 |
| 07 | Insert two leading blank lines in Consumer.cs | App | 57 |
| 08 | Add one unused internal source type | Shared, App | 57 |
| 09 | Delete that source type | Shared, App | 57 |
| 10 | Invalid rule text | App fails with actual KJSG001 | No new admitted output |
| 11 | Restore valid rule text | App | 57 |
| 12 | Change selected host to Node | App | 63 |
| 13 | Explicit Rebuild of the same Node inputs | Shared, App | 63 |

Each of the thirteen successful PE pairs is independently decoded, joined with
assembly-scoped identities, imported and emitted through ordinary and optimized
JS paths. The normal fixture has eight types, 22 methods and 317 or 319 IL
instructions; the added-source stage has nine types, 23 methods and 321
instructions. Actual .NET and both JS variants agree for all 156 requests per
variant, with zero retained EH frames. Stage 10 contributes one compiler
diagnostic control and no execution success.

The private-body change leaves Shared's reference assembly and App's PE unchanged,
but changes the linked JS result. A JS implementation cache keyed only by the
reference assembly would therefore be unsound. The comment-only generator edit
reruns Csc while all six PE/reference/PDB artifacts remain byte-identical.
Deleting the source restores the earlier artifacts without a ghost type.
Stage 11 equals stage 09; stage 13 equals stage 12 for all six artifacts. These
are observed content equalities, not timestamp-based assumptions.

## 9. TG-R3-07: exact PDB sources and real Node/browser debugging

Read every module's portable PDB with System.Reflection.Metadata. Match the PE
CodeView Guid and Stamp to the portable PDB BlobContentId, require CodeView Age
one, and keep the PE module MVID and assembly scope alongside method tokens.
Decode EmbeddedSource custom debug information using the pinned Roslyn format:
the first little-endian Int32 is zero for raw bytes, or the expected uncompressed
length for Deflate content. Verify that length and the document's declared source
hash before accepting text. A generated document legitimately begins with a
UTF-8 BOM; preserve its exact decoded text consistently. Do not reread today's
disk source and attach it to yesterday's PDB.

The source algorithm is pinned to Roslyn
[PortableCustomDebugInfoKinds.cs](https://github.com/dotnet/roslyn/blob/1324e1d34a0490454837a22370e75bbaeecffb87/src/Dependencies/CodeAnalysis.Debugging/PortableCustomDebugInfoKinds.cs),
[EmbeddedText.cs](https://github.com/dotnet/roslyn/blob/1324e1d34a0490454837a22370e75bbaeecffb87/src/Compilers/Core/Portable/EmbeddedText.cs)
and [SourceHashAlgorithms.cs](https://github.com/dotnet/roslyn/blob/1324e1d34a0490454837a22370e75bbaeecffb87/src/Compilers/Core/Portable/Text/SourceHashAlgorithms.cs).
The actual reader supports the declared SHA-1/256/384/512 document algorithms and
rejects an unrecognized identifier. Thirteen positive PE/PDB generations pass.
Three actual bad pairs fail before map publication: another generation's App PDB,
Shared's PDB paired with App, and a truncated PDB. The first two produce the
research PDBDOC007 mismatch diagnostic; the truncated metadata reader fails with
BadImageFormatException.

Join source origins by scoped method identity and IL offset, then attach them to
the emitted JS AST before the Babel printer. Explicit generated-control origins
identify dispatcher/invoke frames without falsely assigning them to user source.
The Vite adapter's load hook supplies both generated code and the map. Vite 8.4.0
performs a real build and composes that map; its installed package version and
package.json hash are read and recorded. All four C# source texts are preserved
exactly in the resulting map, and the excluded server file is absent.

### 9.1 Actual pause and storage observations

Use stages 06, 07 and 13, each ordinary and optimized. Node Inspector and real
Linux Chromium each execute six configurations. For each configuration, reverse
map the following C# positions, request actual possible JS breakpoints in narrow
candidate ranges, set a breakpoint, invoke the generated method, and inspect the
paused frame's actual typed storage:

| C# breakpoint | Observation in each configuration |
| --- | --- |
| Cross-module private Core body | Argument is 4; one pause |
| GeneratedRule.Apply in actual generated source | Argument is 4; one pause |
| Async resume after await | Hoisted seed is 17; one pause |
| Captured lambda body | The same captured field is 2 then 3; two pauses |
| Iterator resume at yield | Hoisted loop variable is 0, 1, 2, 3, 4; five pauses |

This is 30 breakpoint checks and 60 actual pauses per host. Chromium also repeats
the twelve runtime requests in every configuration: 72 inputs, no differences,
no page errors and no retained EH frames. The exception frame maps to Consumer
line 9 before the edit and line 11 after it. Async, lambda and iterator origins
move from lines 17/31/21 to 19/33/23. Generated and Shared origins stay fixed.
Both hosts distinguish the explicit generated-control frame.

Requesting every possible breakpoint in the module initially returned a capped
list which missed later methods. The corrected algorithm queries only the ranges
found by reverse mapping. Lambda and iterator selection also requires the source
column, because a source line can contain multiple executable positions. An
unused surrounding JS binding may be optimized away; the test reads the actual
typed argument/state-machine storage, not an invented source-local variable.
This proves the listed storage mappings, not a complete C# expression evaluator.

Every fresh debugger run checks the full stage provenance before importing the
module. Vite build admission checks the same compiler/runtime/input closure and
records output/map hashes. The final stage-06/07/13 provenance hashes are
d2f31ddcb4b5a3ed598a882e8917fc2b59175b72552c5bfe9fbc94bc6adb97f3,
d6e4cdcab8e467cc4a1eaef8b4d130c78934eeecfbd199ea13318b3bfecde6de and
68e9069dabcc6397193408a97acf6be1e049675447240c1830a8f2562be17e82.
These identify the bounded experiment; raw debugger traffic and artifacts remain
outside both repositories.

## 10. TG-R3-08: measured backend reuse and process-safe publication

### 10.1 Semantic and origin cache separation

Reimport all thirteen successful decoded PE pairs through the actual typed
importer and compare the result with the clean build. This lane measures a
backend cache; it does not claim a cached Roslyn frontend, PE decoder or public
C03 module cache. Its pure managed fixture has no source-semantic plans; the
cache explicitly asserts that fact rather than dropping unknown plans.

The semantic projection retains all types, method bodies, signatures, effects
and roots. It removes only source/origin tables, binary-input bookkeeping and
method sequence points. Hash that projection with compiler/runtime dependency
hashes, profile, IR identity, roots and optimization mode. The independent origin
key includes exact origins and verified PDB source text. The map key additionally
includes the actual installed parser/printer dependency-file closure and the
source-map adapter identity; a version label alone is insufficient. Product source-semantic plans
must participate in the semantic key whenever they exist.

Store immutable code and map entries with payload hashes. Write a temporary file,
flush it, then install by an atomic put-if-absent operation; an existing entry
must validate and contain the same deterministic value. A malformed or corrupted
entry is quarantined and recomputed. It is never converted into a C# diagnostic
or accepted merely because the filename matches the desired key.

| Measured primary work over thirteen stages and two variants | Count |
| --- | --- |
| Validated typed imports | 13 |
| Semantic cache hits / misses | 12 / 14 |
| Actual emit calls | 14 |
| Actual optimized link calls | 7 |
| Map cache hits / misses | 10 / 16 |
| Actual source-map transformations | 16 |

All 26 emitted JS files and 26 maps are byte-identical to their corresponding
clean outputs. Executing the cached results repeats 156 inputs per variant with
zero differences and frames. In the origin-only stage, both semantic entries hit,
no emit or link occurs, and exactly two maps are rebuilt. No-change, comment-only,
source-deletion return, diagnostic recovery and explicit clean-equivalent stages
reuse the expected existing entries. Two separate controls alter a stored code
payload and stored map bytes while retaining the old hash: each corruption is
detected, recomputed and again equals clean output. Their recovery traversals are
not added to the primary hit counts or language coverage totals.

### 10.2 Actual concurrent workers, cancellation and crash recovery

A Linux coordinator stores desired and current generation records under flock.
Each token binds a monotonically increasing generation, stage and immutable
snapshot hash. Workers really run the backend and execute its 24 ordinary/optimized
requests before attempting publication. A complete candidate contains exactly
both JS files, both maps and their content-verified manifest. Use an immutable
generation directory and atomically replace the current pointer only after
checking the still-desired generation and cancellation state under the lock.
Flush temporary files and their containing directories around rename boundaries.
Readers verify the pointer, manifest and artifact hashes before importing output.

| Actual control | Observed result |
| --- | --- |
| Initial generation | Publishes successfully |
| Older worker held while newer worker completes | Newer generation publishes; late older worker is rejected |
| Read current after that race | Both generated variants execute Run(4)=63 |
| Cancel a completed worker before publication | Cancelled generation is rejected; current remains valid |
| Submit the real KJSG001 stage | Upstream failure is rejected; old bin files cannot establish success |
| Remove one required map from a complete candidate | PUBLISH003; no current-pointer change |
| Change map bytes after its manifest is sealed | PUBLISH005; no current-pointer change |
| Four separate candidate identity mismatches | Wrong snapshot, source provenance, backend identity or profile produces PUBLISH004 before pointer change |
| Duplicate artifact row or unregistered extra file | PUBLISH003 before pointer change |
| Two physical processes publish the same generation | One publishes and the other observes an identical idempotent publication |
| Cold-cache then warm-cache candidates for one generation | Actual work statistics differ, deterministic manifests agree, second publication is idempotent |
| Force process exit 88 after generation-directory rename, before pointer commit | Complete candidate remains unpublished; the preceding current generation survives |
| Restart and recover that candidate | Revalidation publishes it; both generated variants execute Run(4)=57 |

Independent review found an additional real counterexample: two candidates with
the same semantic/origin identity and four identical artifact hashes were rejected
as conflicting because their cold/warm cache statistics were inside the published
manifest. Move operational statistics to the execution report; the immutable
manifest contains only deterministic identity/artifact fields. A fresh isolated
cache reproduces two semantic misses for the first candidate and two hits for the
second, while both manifest bytes agree and the second publication is idempotent.

The initial coordinator also compared desired/token snapshot hashes without
directly binding the candidate to that snapshot. The repaired manifest carries
snapshot hash, source-provenance hash, backend identity and explicit host profile,
and both publisher and reader verify them. Each altered candidate field has its
own actual rejection control. Artifact rows must be unique and exactly match
the allowed regular files. The upstream gate reads the archived build result's
exit status for the requested generation; it does not special-case a fixture
name. The parser/printer package dependency closure is hashed and checked before
and after the actual build.

An older completion can populate immutable caches, but cannot overwrite desired
or current state. Recovery must recheck snapshot identity and cancellation, not
promote every directory left behind by a crash. Same-generation idempotence
requires identical manifest content; different content is a deterministic-output
conflict. Cancellation here is publication cancellation, not a claim that every
arbitrary generator responds promptly to process cancellation.

### 10.3 Exact remaining boundary

This settles the tested two-project change sequence, backend cache key split,
artifact corruption and local-process publication rules. Separate work still
owns all source-plan and public-C03 cache categories,
independent ESM chunk invalidation, watcher event coalescing and complete IDE
expression/debug behavior. The future task status remains planned_candidate with
implementation_authorized false. No experimental source, binary, raw result or
cache is included in the formal repositories.

## 11. TG-R3-09: local NuGet and npm archives in installed consumers

This experiment continues TG06's ordinary MSBuild fixture through two real
distribution boundaries. A normal .NET consumer restores a separately packed
managed library and generator/build assets; a separate npm consumer installs the
compiled JavaScript package. Both use local archives and lockfiles. No registry
upload, release or deployment occurred. The aggregate evidence SHA-256 is
`ec3a14e2addb1d4e13c79f7abde0e54fb78690ec7d333ea8f833859b07069ffb`;
the independent package review is
`7d1eced2460d728098a499b03b0b85cc31e8cdfad856e7d85b2588cc9108f10a`.

### 11.1 Reconstructible managed package and compiler inputs

Build `Korda.Research.Shared` 1.0.0 with `Package.Shared.dll` and a symbols archive.
Its public Apply(n) returns private Core(n)+1; Core(n) is n*4 and ApiValue is 6.
Pack the actual RuleGenerator assembly separately as
`Korda.Research.BuildAssets` 1.0.0 under analyzers/dotnet/cs. Its buildTransitive
props expose RuleDelta to the compiler and its target writes an evaluated-input
marker before CoreCompile. The consumer uses only these PackageReferences, no
ProjectReference to either package project. Include the linked source whose Offset
is 7, exclude ServerOnly.cs, and select ActiveHost.Value=11 or 17 for Browser or
Node. AdditionalText factor=2/offset=3 and RuleDelta=5 generate Apply(n)=2*n+8.

The consumer Run(n) rejects negative n with InvalidOperationException and otherwise
returns Shared.Apply(n)+Generated.Apply(n)+Offset+ActiveHost.Value+ApiValue.
Async(n) awaits Task.Yield between computing Shared.Apply(n) and applying the
generated rule. Sequence(n) sums Shared.Apply(i) for 0<=i<n through an iterator.
Closure(n) invokes twice the same captured `()=>Shared.Apply(++n)` delegate.
Use Run(-1,0,4), Async(0,1,4), Sequence(0,1,5) and Closure(0,2,4): twelve requests
per host profile. Browser Run(4)=57; Node Run(4)=63; Async(4)=42,
Sequence(5)=45 and Closure(2)=30 independently establish useful literal controls.

Use a cleared NuGet source configuration with only the temporary feed, an isolated
package cache and RestorePackagesWithLockFile. Run actual `dotnet pack`, initial
restore, `dotnet restore --locked-mode` and `dotnet build --no-restore` for both
profiles. The .NET processes retain the Linux fail-closed network restriction.
Each evaluated snapshot has 371 entries, six Compile items and nine analyzers:
**one package generator and eight SDK analyzers**. The resolved package reference,
analyzer bytes, imported props/targets and generated source are checked against
the archives. The symbols archive's PDB equals the PDB actually imported.

Import the actual installed Shared PE and each actual consumer PE, preserving
module/PDB identity; do not recompile a copied source stand-in for the library.
Each profile has eight types, 22 methods and 319 IL instructions. Both generated
variants pass all twelve requests with zero retained EH frames. Browser and Node
completed compiler provenance hashes are respectively
`7e077d9f0063f84cec31432b2ada9b6e7c2a8c18c278d691d06d003393b913ba` and
`2348a1eedea944000b142488a2ed906829d814aac47dd287958ee4d26433ad87`.

Two original negative controls retain locked restore semantics: changing the
requested Shared version to 1.0.1 yields NU1004; compiling a different Core(n)=n*5
implementation under the same 1.0.0 package identity and restoring through a new
cache yields NU1403. Restore the original archive and verify the locked restore
again. The actual package hashes are
`92f6b1c365619f2493ec15401de17cbd3c49dddcef491b76f799ef8dcb5a8d7d`
(Shared) and
`587d502ca260853d85d0a61177bc2f068af5e330b69c78f42ad2baba40c2ddc8`
(BuildAssets). The pack command's missing-README advisory is not an application
compiler warning and is not concealed as a warning-free packaging claim.

### 11.2 Real installed ESM and declaration consumers

Bundle the four generated profile/variant entries, retaining their exact C# maps.
Export Run, Async, Sequence and Closure with metadata-derived number signatures;
Async returns Promise<number>. Export the profile identity as the Browser|Node
literal union. The package root selects optimized output and `./ordinary` selects
ordinary output. Each export has types/browser/node/default conditions, with
Browser as the default. Four output bundles contain zero static or dynamic import
nodes after an independent Babel AST inspection; their runtime code is contained
in those bundles and does not load files from the scratch compiler directory.
This is a four-entry research package, not a whole-library size/DCE acceptance.

Set the final version to **1.0.1 before the final pack**. The experiment initially
sealed 1.0.0, then updated package version, every package-qualified C# map URI,
manifest version and affected map hashes together. Reconstruct that explicit
sealing step; invoking the initial 1.0.0 build script alone does not recreate the
final archive. A same-name 1.0.0 archive experiment reused cached old contents and
is retained as a failed installation-identity control. The final distinct 1.0.1
archive is accepted only after installed-version, lock-integrity and payload-byte
checks. Do not infer fresh installation from npm's exit status alone.

Run `npm pack`, resolve the file dependency into a lock, then use a clean consumer
and `npm ci --ignore-scripts --offline` against the populated isolated cache.
The final archive has eleven files and SHA-256
`849fe3dd28189ae4ceb472506c5e06c4ec7eebbfdce59f28b88856efca27c5b8`;
its installed manifest hash is
`1a43c7a6d423ec903f622e0007ad201fc310987e3bae15d9c6b9e55cbaa8d460`.
All eleven installed files equal archive payloads. The lock contains the actual
pack receipt's SHA-512 integrity. A changed but structurally valid tar archive
fails EINTEGRITY with a fresh cache; the original archive restores successfully.
An unexported deep import fails ERR_PACKAGE_PATH_NOT_EXPORTED.

Node's normal conditions and its explicit browser condition each execute twelve
requests per variant against the corresponding .NET oracle. The latter is a
resolution check; actual Chromium execution is recorded below. TypeScript 6.0.3
and the actual native TypeScript 7.0.2 executable independently emit and execute a
strict consumer. A second source rejects a string/missing argument, treating a
Promise as a number, wrong result/profile types, a missing export and a forbidden
deep import. Each compiler produces **eight diagnostics across five source
lines**. These are diagnostic counts, not eight distinct rejected lines.

### 11.3 Package map admission and actual Vite composition

The default Vite package build retained only three JavaScript source entries and
zero C# entries. Fix the package seam by returning the verified installed code and
its verified input map from an owned load hook. Leave ordinary bare-package and
export-condition resolution to Vite. The actual `npm run build --offline` uses
the pinned preinstalled Vite 8.4.0 CLI; that CLI was not itself installed by the
small consumer's npm ci. The loader observes Browser ordinary and optimized
entries selected by Vite, not a forced Node/browser replacement in resolveId.

Before loading, validate package/version/profile/variant, exact installed manifest
identity, declaration hash, source provenance and four unique code/map artifact
pairs. Paths must be relative nonempty slash-separated components: reject `.`,
`..`, empty components, backslashes, absolute paths, symlinks and nonregular files.
Recheck the immutable manifest/files at build start, load and bundle generation.
The private research manifest exercises existing JS-C04 ArtifactManifest and
OutputArtifact plus JS-C14 PackageIdentity responsibilities; it is not another
proposed public wire protocol.

Two actual failures refined this algorithm. Rolldown treated the custom source
URI as relative to each input module, creating different pseudo-paths for the
same C# document. The load hook now maps accepted URIs to an absolute reserved
virtual namespace and records a bijective origin table; the output path transform
maps only those known virtual identities back to their exact original URIs and
preserves any preceding transform for other sources. The independent reviewer
also supplied a `/./` alias manifest: four declared artifacts silently collapsed
to three physical paths. Its unchanged input now fails PACKMAP005 after the
component check. The final pinned normal package still admits all four artifacts.

Nine corruption/structure controls reject missing map, changed map/code/declarations,
stale manifest, duplicate artifact, dot-segment alias, escaping path and missing
C# source identity. Hash-pinned rejection and unpinned structural rejection are
tested separately. Rebuilding after the alias fix produces byte-identical bundle
and map. The actual composed map has 29 source entries, including eight C# entries
representing **four unique exact source texts**; both variants retain their own
source indexes. Reverse queries must visit every matching index rather than only
the first identical source URI. All four C# texts equal accepted PE/PDB documents.
Bundle hash is
`9ec561342229e7b16d92903aade79c5ef4eceb16b1513d8196888b8865565a4d`;
map hash is
`10e97934deed8111dee520b2a19e7750a0199262c2ac85b365beb3a72f5b1097`.

### 11.4 Actual browser debugging and the retained late-attach failure

Linux Chromium 158.0.8127.0 executes all twelve requests for both installed
variants with zero runtime differences and zero page errors. Before warming the
runtime, set original-source breakpoints in the cross-module private Core method
and generated Apply method using actual executable CDP locations. Four checks
(two methods by two variants) produce 77 pauses; each recorded pause maps to the
correct C# document/statement and reads the real argument value 4. The package API
does not expose runtime frame counts, so no package-browser zero-frame assertion
is inferred from the earlier unbundled execution.

A separate original failure remains: run the 24 runtime observations first, then
attach the debugger and set verified positions. Run(4) returns 57 but yields zero
location-breakpoint pauses. Independent probes confirm the same script bytes and
executed Core function. Cold attachment produces fourteen pauses in the smaller
independent probe. Warm jitless and no-sparkplug controls also produce fourteen;
no-lazy, no-opt and no-maglev controls still produce zero. This associates the
failure with the tested baseline-tier configuration; it does not establish a
Chromium engine defect or a general JIT diagnosis.

The independently tested recovery uses ordinary browser flags: retain all 26
BreakpointByUrl registrations, reload the page, validate the same bundle's new
script identity, and repeat Run(4). Its result remains 57 and thirteen actual
pauses map to the original Core C# line. The developer workflow therefore offers
debugger-before-navigation and an explicit retained-breakpoint reload when late
attachment has no confirmed hits. Reload resets application state and must be
shown as a user-visible action. Disabling JIT is a diagnostic experiment, not the
selected product workaround. Unassisted late attachment remains a recorded
host/debug limitation. Section 12 separately admits a version-specific recovery
without reload; it does not rewrite this original failed observation.

The reviewer checked actual NuGet/cache bytes, symbols, installed npm payload,
native TS7 execution, zero bundle imports, composed source texts and both debug
routes. Initial restore/install reports retain their earlier executedJS=false or
actualBrowserPending=true fields; the aggregate joins the later execution and
exact-bundle browser evidence without rewriting historical observations.
Independent generated binding-package consumption is separately executed in
[N11](npm-round3-validation.md#13-r3-n11-independently-installed-binding-nuget-and-original-npm-runtime).
Complete SDK/watch behavior,
peer upgrades, arbitrary package graphs and all IDE policies keep separate gates.

## 12. TG-R3-10: versioned late-attach recovery without reload

This batch preserves TG-R3-09's installed bundle and composed map. Their hashes
remain `9ec561342229e7b16d92903aade79c5ef4eceb16b1513d8196888b8865565a4d`
and `10e97934deed8111dee520b2a19e7750a0199262c2ac85b365beb3a72f5b1097`.
No compiler, runtime, original bundle or map bytes are changed. A successful
runtime result and an accepted breakpoint still do not establish an observed
source pause.

The actual host reports Linux Chromium 158.0.8127.0, revision
`df5c5abe6527926adf7ebf8540a8e6a0f9df7945`, and V8 15.8.62. Independently retrieved
Chromium DEPS at that revision selects V8
`50e276f4a8110c6458b7a8db41bd0ab91298741d`; its version header confirms 15.8.62.0.
[toolchain-debug-sources.md](toolchain-debug-sources.md) records exact upstream
files, the implementation branches inspected and the distinction between a
mechanism hypothesis and a demonstrated engine root cause. This identifies the
reported build's upstream inputs; it is not a reproducible-build attestation.

### 12.1 Six strategies on the unchanged installed artifact

For each strategy start a fresh ordinary Chromium process, load the package,
execute the twelve requests in each variant, then enable CDP debugging. Resolve
all 26 executable locations mapping to SharedRule.cs line 6, including both
variant source indexes, and install location breakpoints. Calling ordinary
Run(4) returns 57 with no source pauses. Preserve that observation before applying
exactly one strategy and calling the same entry again.

| Strategy | Operation after the initial missed source pause | Observed source pauses afterward |
| --- | --- | --- |
| Unchanged | No intervention | 0 |
| Native function breakpoint | Obtain Math.max's remote function object, install a function-call breakpoint with condition false, then remove it without invoking Math.max | 14 |
| Precise coverage | Enable Profiler and start precise coverage with callCount and detailed enabled | 0 |
| Explicit GC | Await HeapProfiler.collectGarbage | 14 |
| Debugger re-enable | Disable/enable Debugger and reinstall the same locations | 0 |
| Ordinary entry breakpoint | Temporarily break on fixture.raw, invoke it, resume and remove that breakpoint | 0 |

The independent reviewer copies and executes the original six-strategy harness
without modifying its bytes; only its own report directory follows its new
location. The result remains 57, the script identity and bytes remain unchanged,
and a strongly held object keeps its identity and value 37. The temporary native
breakpoint establishes a useful diagnostic control; it is not selected as the
product recovery mechanism.

To challenge timing, independently randomize eighteen fresh-process trials with
a fixed seed: three repetitions each of unchanged state, a two-second delay,
four no-op CDP evaluations, eight extra Run(4) calls, explicit GC and the temporary
native breakpoint. Every initial invocation misses. All twelve delay/no-op/
extra-call/unchanged trials still miss; all six GC/native trials produce fourteen
source pauses. The independent strong object, closure function and captured
object identities remain equal. This rejects the tested waiting and extra-call
explanations; it does not claim independence from every possible scheduling or
memory-pressure condition.

Nine further single-session controls distinguish source-location lookup and tier
configuration. Using one previously observed exact location or all 26 without
getPossibleBreakpoints still misses. Narrow and broad possible-location queries
also miss, as does waiting two seconds before attachment. Disabling concurrent
Sparkplug compilation or baseline batch compilation does not restore the hits;
forcing Sparkplug also still misses. Disabling Sparkplug produces fourteen hits.
These diagnostics do not prove that a specific background-compilation race caused
the failure, and disabling the baseline tier is not the product plan.

### 12.2 Independent JavaScript extraction and closure-liveness controls

Twenty initial native-JS controls do not reproduce the failure: flat, nested,
retained-closure, captured-state and state-machine functions, each warmed 8, 32,
256 and 4,096 times, all pause normally. Five module-form controls and five
forced-Sparkplug controls also pause normally. These are unsuccessful attempts
to reproduce the host failure, not failed semantic tests or evidence that every
nested function is broken.

A smaller independent extraction does reproduce it under ordinary Chromium
flags. Copy the complete two Core registration expressions from the verified
bundle: the structured expression has body hash
`581edd3a9c7dbb06cfb050d18634114ac01c06f6573ad20bc54076ce2dd74ecf`, and the
ordinary state-machine expression has
`c1748008fb62fd9b4827f125a8e65e06d9aaa7e8ee49ef0f861c29bbd2cdf78d`.
Supply a small standalone JS runtime with a Map of registered functions,
identity copy/type operations, Int32 multiplication and enter/exit placeholders.
Its ordinary entry calls the nested run function and returns 16 for argument 4.
The original two registration expressions remain byte-identical; this replacement
runtime is explicitly a debug diagnostic, not the real managed runtime or a new
language-conformance acceptance.

Warm the ordinary entry 256 times using arguments i&7, attach, and install the
three possible locations on its first stack-push statement. In fifteen randomized
fresh-process trials, three per strategy, every initial invocation misses.
Unchanged state, a 250 ms delay and four no-op CDP evaluations still miss.
Post-installation GC or the temporary native breakpoint each restore three pauses
in all three repetitions. Results remain 16 and retained marker identities stay
equal. The extracted source hash is
`99938542e4239a77eb8098c37cfc581f80f11acb0fce074d1fd84a7e56b22cef`.
The shorter 8/32-warm ordinary cases and all three structured-variant controls
already pause; this is not a claim that every execution of that source fails.

Change only the private diagnostic enter helper to retain every received run
closure in an array. Leave the Core expressions unchanged. All six resulting
trials, two each for unchanged/GC/native strategies, pause three times before
any recovery operation. Retaining the actually executed closures is therefore a
discriminating control; it is not proposed as a product strategy that leaks every
activation.

GC order also matters in a separate diagnostic tier profile. Under
--always-sparkplug, warm the small handwritten nested and state-machine functions
32 times, collect before attachment, then bind and invoke: both now miss.
A second GC after binding or the temporary native breakpoint restores their
three or one target pauses. These six trials use an explicit engine flag. Eight
corresponding default-flag controls at 256/4,096 warms already pause and do not
reproduce that reduction. The ordinary-flag extraction and the forced-tier
handwritten cases must remain separate evidence. No claim of a globally minimal
reproducer or a proven V8 root-cause fix is made.

### 12.3 Recovery followed by four installed-source checks

The complete package experiment warms both twelve-input variants, attaches and
checks Core in the installed shared assembly and Apply in the generated source,
each in both variants. Bind exact URL/location breakpoints, record a before
invocation, await GC, then invoke through a timer and record actual CDP pauses.
The independent reviewer reruns the original extension harness byte for byte.

| Sequential check in one context | Pauses before that check's GC | Pauses after it |
| --- | --- | --- |
| Core, ordinary | 0 | 14 |
| Core, optimized | 12 | 12 |
| Generated Apply, ordinary | 26 | 26 |
| Generated Apply, optimized | 25 | 25 |

There are **77 actual post-recovery pauses across four checks**. Only the first
check independently demonstrates a missed-to-hitting transition in that context;
the later three already hit before their own GC. It would be incorrect to report
four independent GC repairs. Every pause maps to its requested C# source/line,
and each check reads the actual argument 4. Run(4) remains 57.

Before and after the debug checks, both twelve-request runtime vectors match.
This retains TG09's normalization: Run(-1)'s uncaught exception message is omitted
from the oracle/fixture comparison. It is not a full-raw .NET message-parity claim.
The package API still exposes no EH frame count.

The retained-state control keeps fixture/raw function identities, a strong Map
key/value association, the same Uint8Array bytes [1,2,255], a strongly retained
WeakMap key, a captured value 37 and an actual DOM click listener. Four clicks
advance its counter from one through four; the navigation remains navigate and
the loaded script identity and complete text do not change. These observations
do not establish unchanged weak reachability, finalizer scheduling, arbitrary
application state, allocation or latency.

The reviewer independently decodes all 59,576 mapping lines from the actual
composed map and obtains the metadata table exactly. Both selected C# documents
have two identical source-content occurrences, one per variant. The verification
does not infer original C# positions solely from a generated function name.

### 12.4 Reviewed evidence and remaining implementation work

Independent aggregate review SHA-256 is
`e920053ebf8d054e34d258dacbf8f0aa0a973f8f8e75456b24e3ddac10487282`.
The installed four-check replay and independent map audit are
`b031044c38bccd56aead1576fc5cab5a930c09535afd0babe971cf29f717e55a` and
`a6f41e7b478c7da00b9aec101b7291578108e65f137043ce92a952643d1a2ede`.
The fifteen-trial extraction replay is
`cb735d1c9cba605c7b7d40349d531b2f669e8e24bbb184617fc4523d019d8599`;
the source inventory is
`ca3f9d90a33420a288a0219eba5076d9540b06746bec99cc57ec722903b0f0fa`.
The aggregate joins every script/source/result hash, original arguments and trial
count; these local diagnostics are not added to the language parity denominator.

The evidence admits the versioned, explicit recovery order in
[toolchain.md §9.6](toolchain.md#96-versioned-late-attach-recovery).
It does not authorize an automatic GC on every attach, arbitrary application
re-execution, silent reload or permanent JIT suppression. Other browser versions,
Node Inspector, running asynchronous workloads and weak-reference-sensitive
programs require separate acceptance. Product implementation remains
planned_candidate and implementation_authorized false.
