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

This settles the tested generation-order and input-equivalence questions. Actual
MSBuild evaluated-item capture, multi-project graph orchestration, all compiler
cache invalidation categories, cancellation/concurrent publication, browser debug
storage and Vite refresh still require their own recorded experiments. The future
JS-BUILD and JS-INCREMENTAL acceptance lists remain obligations; this ledger does
not relabel those lists as executed results.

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
fully generated cross-module serializer contracts need their own integration
evidence. The small BoxCodec is a real compiled generic consumer, not proof that
all Code First policies link across arbitrary libraries.
