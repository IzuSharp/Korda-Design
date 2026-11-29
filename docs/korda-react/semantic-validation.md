# C# semantic experiments and their evidence boundaries

Status: local research completed for the bounded experiments below; production
compiler acceptance is pending. This ledger preserves first-round 0.1.0 evidence; contracts JS-C01, JS-C02, JS-C05
and JS-C13. Executed on 2026-11-29. This report records results and reproduction
design, not raw logs or a production implementation.

## Environment and evidence classes

The host was Linux x64, Debian 13, with .NET SDK 11.0.100, Runtime 11.0.0 and Node
24.22.3. The SDK archive was checked against official SHA-512 release metadata.
Projects target net11.0, explicitly select C# 15.0 and disable shared compilation.
The Roslyn compiler probe was run first with SDK-shipped compiler assemblies and
then with the pinned official Microsoft.CodeAnalysis.CSharp 5.12.0 NuGet package.
Their distinct compiler build/source identities are recorded in
[dotnet-sources.md](dotnet-sources.md); they are not asserted to be the same build.

All .NET commands explicitly used `DOTNET_CLI_TELEMETRY_OPTOUT=1` and
`DOTNET_CLI_USE_MSBUILD_SERVER=0`, with `--disable-build-servers`. Local SDK path:
`/workspace/scratch/1a8b8fb44737/research/toolchains/dotnet/dotnet`.
Experiments remain in `/workspace/scratch/1a8b8fb44737/research/csharp/probes/`.
Those temporary source/output directories are execution context, not durable
product source or an acceptance artifact. Future task packets specify maintained
fixtures and commands to recreate the relevant evidence in the product.

| ID | Experiment | Actual execution | Result and exact scope |
| --- | --- | --- | --- |
| SV-01 | Stable C# 15 syntax/behavior | SDK compiles and runs five new stable features | Expected result for unions, closed hierarchy, collection arguments, extension indexer and labeled continue; .NET only |
| SV-02 | Roslyn -> owned typed IR -> JavaScript, conservative numeric helpers | Same source emitted to .NET assembly and generated JS, compared on Node | 20 methods, 60 IR nodes, 60 CFG blocks, **6,225/6,225** cases pass after correcting remainder overflow |
| SV-03 | Semantic specialization of the same numeric IR | Independently generated optimized module versus the same .NET oracle | **6,225/6,225** pass; direct native arithmetic where semantics permit |
| SV-04 | Runtime representation/ordering models | .NET reference program versus manually lowered JavaScript | **15 result groups** match; structs/boxing/ref/captures/disposal/filters/Task/cancellation subset, not compiler output |
| SV-05 | Decimal numeric model | .NET decimal oracle versus manually implemented BigInt decimal arithmetic | **768/768** normalized numeric/error comparisons pass; raw bit representation and API completeness not tested |
| SV-06 | Generated arithmetic microbenchmark | Generated Add/Mul versus identical native ESM controls on Node | Median ratios approximately **1.001x / 1.005x** after equal tiering warm-up; no application-performance claim |
| SV-07 | Public semantic projection of unsafe/compiler extension forms | Valid source bound using NuGet Roslyn 5.12.0, inspect types/operations/children | Typed `OperationKind.None` confirmed for stackalloc, pointer and TypedReference forms; standalone arglist syntax has no operation |
| SV-08 | Expanded exception protocol | .NET reference versus hand-lowered activation/search/barrier/continuation model | Five trace groups pass: cross-callee filter, filter barrier, finally replacement, suspension isolation and async completion; zero remaining activations |
| SV-09 | String identity and unsafe native BCL substitutions | .NET BCL oracle versus ManagedString model and actual native API calls | Ten string identity/intern assertions pass; ten naive native substitutions differ; no claim of a generated BCL port |
| SV-10 | Portable emitted IL mechanism | Actual .NET DynamicMethod.Emit streams, bounded typed importer, generated static JS and no-eval executor | Five methods, 50 recorded instruction/label entries; 612 generated and 612 interpreted cases pass; four invalid programs rejected |

## SV-01: stable C# 15 is independently verified

The minimal net11.0 program used these forms together:

```csharp
public record Cat(string Name);
public record Dog(string Name);
public union Pet(Cat, Dog);
public closed record State;
public record Ready(int Value) : State;
public record Idle : State;

public static class Bits
{
    extension(int value)
    {
        public bool this[int bit] => (value & (1 << bit)) != 0;
    }
}
```

It matches a Pet holding Cat("Mia"), matches Ready(7), constructs
`HashSet<string> set = [with(StringComparer.OrdinalIgnoreCase), "A", "a"]`, reads
`5[2]` through a local int variable and extension indexer, and uses `continue
outer` at inner-loop index 1 for three outer iterations. Actual result:
`name = "Mia", value = 7, count = 1, bit = true, sum = 3`.

Reproduction entry: `modern/modern.csproj`, `modern/Program.cs`; execute `dotnet run
--disable-build-servers --project modern.csproj -c Release` in that directory with
the environment settings above. No preview language option was set. This confirms
the language baseline and syntax choices. It is not evidence that the Korda
frontend prototype translates these five features to JavaScript.

## SV-02 and SV-03: actual source-to-IR-to-JavaScript path

### Compiler shape

`compiler/CompilerProbe.csproj` references Microsoft.CodeAnalysis.CSharp 5.12.0.
`Program.cs` parses `input.txt` with `LanguageVersion.CSharp15`, creates a
`CSharpCompilation` against the host's trusted platform assemblies, and rejects
binding errors. It retrieves `IMethodBodyOperation`, takes the expression body's
return operation, and adapts parameter/literal/primitive binary operations to an
owned record:

```text
IrExpr(operation, semanticType, checkedMode, literalOrParameter,
       childExpressions, sourceFile/line/column/span)
```

The CFG is obtained from each method body and counted. It is not serialized as
the executable representation in this small probe. The same compilation is
emitted to an in-memory .NET assembly, invoked reflectively, and its results or
inner exception types become the oracle. The generated JavaScript is created by
walking the owned IR; it is not a manually typed replacement for these methods.

### Source cases and deterministic inputs

| Method family | C# expressions | Input set per method | Comparisons |
| --- | --- | --- | --- |
| Int32, ten methods | unchecked/checked add, subtract, multiply; divide; remainder; left shift; unsigned right shift | Min/Max, -65537, -46341, -1, 0, 1, 2, 31, 32, 46341, 65537 plus eight seeded random Int32 values | 10 × 20² = 4,000 |
| UInt32, two methods | unchecked add; checked multiply | 0, 1, 2, 65535, 65536, Max plus eight random UInt32 values | 2 × 14² = 392 |
| Int64, five methods | unchecked add; checked add; unchecked multiply; divide; remainder | Min/Max, ±9007199254740993, -1, 0, 1, 2, 4294967296 plus eight random Int64 values | 5 × 17² = 1,445 |
| Single, two methods | add; multiply | Min/Max, negative zero, zero, 1, -1, Epsilon, positive infinity, NaN, 16777216, 16777218, 0.1f | 2 × 12² = 288 |
| Double, one method | divide | Min/Max, negative zero, zero, 1, -1, Epsilon, positive infinity, NaN, 0.1d | 10² = 100 |

One `Random(280117)` instance is consumed in declaration order. Int32 random
values use NextInt64 over the inclusive Int32 range; UInt32 uses the inclusive
UInt32 range; Int64 uses NextInt64(MinValue, MaxValue), with MaxValue already in
the boundary set. Each method crosses its entire selected set with itself.

Integer arguments/results are decimal strings in the interchange file, so JSON
does not truncate 64-bit values. Float/double results compare IEEE bit strings,
including negative zero; all NaN payloads are deliberately normalized to `NaN`.
Exceptions compare class names. This is stronger than checking formatted decimal
strings but does not verify NaN payload propagation or stack-trace text.

### Emitters and findings

The conservative emitter calls a width/mode-aware arithmetic helper. The optimized
emitter specializes proven cases: Int32 add/subtract normalizes with `|0`, multiply
uses Math.imul, UInt32 add uses `>>>0`, Int64 add/multiply uses BigInt.asIntN(64),
Single results use Math.fround, and ordinary Double division uses `/`. Checked
and exceptional cases retain helpers.

Two important errors were actually exposed rather than assumed away:

1. `GetOperation` on a checked-expression syntax wrapper returned null. Reading
   the method-body return expression preserved the binary operation's IsChecked.
   The product frontend therefore starts at executable roots.
2. A naive helper returned zero for signed minimum remainder -1. Both Int32 and
   Int64 .NET oracle cases threw OverflowException. The corrected profile/helper
   checks both division and remainder overflow, with the specification's
   implementation-defined unchecked choice recorded explicitly.

Unsigned right shift also requires Int32 normalization after the JS unsigned
operation. The shift-count-zero case for a negative value protects that rule.
After the helper correction, both conservative and optimized outputs passed all
6,225 cases with both the SDK compiler build and the pinned NuGet compiler build.
The final package run reports compiler
`5.12.0-1.26502.2+1324e1d34a0490454837a22370e75bbaeecffb87`.

### Negative input

The separate source `public static class Cases { public static object Any() =>
new object(); }` reaches an operation the bounded probe does not adapt. It fails
with a `JS1001` diagnostic message naming ObjectCreation and writes no generated
module. The temporary prototype currently throws that diagnostic as an unhandled
exception (process exit -6); production must turn it into a structured source
diagnostic and normal nonzero exit. This test demonstrates fail-closed behavior
for the probe, not a product decision to reject object creation.

### Reproduction

From `research/csharp/probes/compiler`, using the verified SDK:

```sh
DOTNET_CLI_TELEMETRY_OPTOUT=1 DOTNET_CLI_USE_MSBUILD_SERVER=0 \
  dotnet run --disable-build-servers --project CompilerProbe.csproj \
  -c Release -- input.txt out
node verify.mjs out generated
node verify.mjs out optimized
```

The `dotnet` command above assumes that the documented SDK directory is on PATH;
the original execution used its absolute path. `NUGET_PACKAGES` was directed to
the temporary research package cache. The generated methods/IR/case files are
temporary experiment output, not committed product implementation.

Limitations: only twenty expression-bodied binary-operation methods; no generated
statements, calls, object creation, closures, structs, async, iterators, complete
numeric conversions, Decimal, library symbol resolver, optimizer pipeline,
multi-module linker or browser execution. Those are separately designed and
assigned, not inferred from arithmetic success.

## SV-04: runtime models, explicitly not compiler-generated

`runtime/Program.cs` runs on .NET and writes a reference result object.
`runtime/runtime.mjs` manually implements corresponding JavaScript representations
and traces and compares all fifteen properties. It demonstrates viable semantic
mechanisms and counterexamples, while leaving generated-code integration to the
implementation tasks.

| Observation | Actual .NET and matching model result | Implication |
| --- | --- | --- |
| Mutable struct with a List field | Original scalar 4, copied scalar 9, shared list count 2 | Copy value fields; preserve reference-field aliases |
| Two boxed Int32 values and one alias | Reference equality false/true; value equality true | Separate boxing identity from equality |
| Two refs to the same local | Initial 1, set via first ref to 2, add 3 via second -> 5 | Shared location cell is required |
| Nullable boxing | Absent -> null; present zero -> boxed Int32 | Do not box the Nullable wrapper |
| Generic double equality | NaN comparer true; NaN operator false; self struct comparer true | Comparer semantics cannot be JS `===` everywhere |
| for captures | `[3,3,3]` | Captures share the loop storage |
| foreach captures | `[0,1,2]` | Fresh iteration storage |
| Nested using | `body, b, a` | Reverse cleanup |
| Iterator created, then broken after first element | `created, start, 1, dispose` | Lazy execution and early cleanup |
| Outer exception filter and inner finally | `body, filter, finally, catch` | Search before unwind |
| Throwing filter | `filter, fallback` | Filter failure counts as false |
| Completed Task await | `before, enter, after, caller:true` | Completed await continues synchronously |
| Async result | 7 | Result facade carries the typed result |
| Async fault after completed await | `enter, returned, faulted:true, observed` | Call returns a faulted Task; await observes the error |
| Cancellation registrations and token | `b, a, late, after-register, token:true` | Current .NET LIFO, immediate late registration and token identity |

The manually implemented two-pass exception model uses selected-handler tokens.
It validates the simple ordering case, not the full filter-barrier/cross-callee/
finally-replacement protocol. The Task model validates completed/faulted cases,
not incomplete await, custom builders, scheduling, ValueTask reuse, async void or
AsyncLocal. Cancellation model coverage excludes linked sources, concurrent
registration/disposal and callback exception aggregation. These missing cases are
mandatory tasks, not implied passing results.

A separate native JS async function with `await Promise.resolve(1)` produced
`before, enter, caller, after`. That falsifies unconditional Promise substitution
for C# completed Task observation. It does not mean Promise interop is unusable;
an explicit adapter is the selected design.

Reproduction: execute `dotnet run --disable-build-servers -c Release` in the
`runtime` project and capture its JSON as `reference.json`, then `node
runtime.mjs`, with the same opt-out/server settings. Expected summary is fifteen
matching groups; the naive Promise trace is a documented counterexample.

## SV-05: Decimal model

The .NET oracle crosses sixteen values for addition, multiplication and division:
0, -0.00, 1, -1, 0.1, 0.10, 0.20, 2.5, -3.75, 1e-28, 5e-28, Decimal.MaxValue,
Decimal.MinValue, MaxValue/10, 1.2345678901234567890123456789 and 3. This produces
3 × 16² = 768 cases. It records either the exception type or signed integer
coefficient plus scale after removing trailing zeroes.

The JavaScript model stores a signed BigInt coefficient and decimal scale. It
aligns addition, multiplies coefficients, or computes exact division quotient and
remainder. Fitting chooses the highest permitted scale whose rounded coefficient
fits 96 bits. Each candidate is rounded from the original exact quantity using
round-to-even, avoiding repeated-rounding error. All 768 normalized comparisons
passed against .NET 11.

This is an independently written semantic model informed by DS-15, not a full
port of Decimal.DecCalc and not compiler output. Normalization intentionally
forgets trailing scale and negative-zero sign. GetBits, formatting, parse errors,
conversions, remainder and generic-math methods remain unverified. JS-DECIMAL must
retain representation where observable and port upstream test families before
claiming compatible Decimal.

Reproduction entry: `decimal/DecimalProbe.csproj`, `Program.cs`, `decimal.mjs`.
Run the .NET program into `reference.json`, then `node decimal.mjs` with the same
environment settings as above. The comparison reports 768 cases and zero failures.

## SV-06: bounded performance experiment

`compiler/bench.mjs` imports generated Add/Mul and a native ESM control whose
expression is identical. Each has its own monomorphic loop, observable checksum,
2,000,000 operations per measurement, four warm-up loops, nine alternating
measurement rounds, and median reporting. Add functions first receive 40,000
equivalent full-Int32 feedback calls so overflow/deoptimization feedback is
balanced before loop optimization.

| Operation | Generated median | Native median | Ratio |
| --- | --- | --- | --- |
| Int32 unchecked Add | 10.752218 ms | 10.740075 ms | 1.001130625 |
| Int32 unchecked Mul | 1.994807 ms | 1.985270 ms | 1.004803881 |

The full temporary optimized module is 2,590 bytes, gzip 788 bytes; it still
contains twenty methods and untrimmed helper text. It is not a minimum runtime
size or a tree-shaken application bundle.

Earlier versions of this experiment used a shared/polymorphic call site and
unbalanced value feedback. They produced large and unstable ratios despite
identical emitted expressions. Node optimization/deoptimization traces identified
tiering/overflow feedback as a confounder; the final method above addresses that
specific issue. These results support native emission for the tested operations,
not universal zero overhead, memory equivalence or React/UI throughput.

Reproduction: `node bench.mjs` from the compiler probe directory. Future product
gates must measure the actual shipped compiler/runtime, multiple runs, bundle
reachability, cold/warm execution and host versions separately.

## SV-07: public API gaps and the selected recovery route

The `operations/Operations.csproj` probe uses public Roslyn 5.12.0, C# 15 and
`allowUnsafe: true`. It binds methods containing stackalloc/pointer writes and
reads, TypedReference creation/extraction/type inspection, and a managed varargs
declaration/call. No binding errors occur.

| Source form | Public projection actually observed |
| --- | --- |
| `stackalloc int[2]` | None, type int*, child literal Int32 |
| `p[0]` | None, type int, children pointer local and Int32 index |
| `*p` | None, type int, child pointer local |
| `__makeref(x)` | None, type System.TypedReference, child Int32 local |
| `__refvalue(r,int)` | None, type int, child TypedReference local |
| `__reftype(__makeref(x))` | None, type System.Type, child typed None node |
| Standalone `__arglist` syntax | Type System.RuntimeArgumentHandle, no operation at that syntax node |

The source implementation in DS-03 explicitly lists these BoundKind cases.
Public TypeInfo and typed child operations remain available. The selected
`SpecialOperationAdapter` therefore uses a closed syntax whitelist plus the
containing body/operation and public SemanticModel data. It emits explicit owned
IR nodes and rejects unknown projection gaps. This is source-backed evidence for
an adaptation route; the probe does not execute unsafe JavaScript or prove a full
arena implementation.

Reproduction: run the Operations.csproj in Release with the documented opt-out and
server settings. The maintained future test belongs to JS-FRONTEND and CB-23/24,
and must be rerun on each Roslyn package upgrade.

## SV-08: expanded exception protocol model

After defining FilterBarrier and activation detachment, a separate `eh/EhProbe.csproj`
program and hand-lowered `eh/eh.mjs` model tested five concrete protocol risks:

| Scenario | Actual .NET and matching JavaScript model trace |
| --- | --- |
| Callee throws inside finally-protected body; caller owns filter | `body, caller-filter, callee-finally, caller-catch` |
| Filter calls a throwing method with finally; outer catch-all filter exists | `body, filter, filter-call, filter-finally, original-catch`; outer filter is never invoked for the temporary exception |
| Original IOException selects a filter; finally throws ApplicationException | `body, original-filter, finally, replacement-filter, replacement-catch` |
| A protected async operation is suspended while unrelated code throws | `other, other-catch, resume, own-filter, own-catch` |
| Async body throws before its first incomplete await while caller has a filter | `async-body, async-finally, caller-returned, faulted:true, await-filter, await-catch`; the caller filter does not run until the faulted result is awaited |

The JS model uses unique activation IDs, phase changes, selected-handler tokens,
explicit filter search barriers and a continuation that installs its activation
only when resumed. An ordinary synthetic catch-all activation represents async
builder completion and prevents premature search of caller filters. It compares
all five traces with the .NET program and asserts the activation stack is empty
afterward. All five pass. The suspension test is a
manual continuation model, not a general Task/state-machine compiler; recursion,
rethrow history, complex async cleanup and generated IR integration still require
their own fixtures.

Reproduction: run `eh/EhProbe.csproj` in Release to `eh/reference.json` with the
documented telemetry/server settings, then `node eh/eh.mjs`. These files remain
temporary research materials. This result increases confidence in the selected
protocol without relabeling a manual runtime experiment as generated output.

An independent agent copied the inputs to a separate scratch location, reran the
.NET oracle DLL and Node model, and reproduced all five traces with zero remaining
activations. Native reentrant-callback cases use this same protocol in NPM-E18;
their evidence is recorded separately in [npm-validation.md](npm-validation.md).

## SV-09: string identity and native BCL counterexamples

`bcl/BclProbe.csproj` runs actual .NET APIs. `bcl/bcl.mjs` compares the results
with a small hand-written ManagedString/intern-pool model and with the actual
native operations listed below. These are semantic-model and counterexample
lanes, not C#-to-JavaScript output.

The seven original string assertions are, in order: a literal and a newly
constructed equal string have different references; two newly constructed equal
strings have different references; value equality still succeeds; Intern of the
new string returns the existing literal; IsInterned returns that same reference;
Concat with the empty operand returns the other operand; empty char-array
construction returns String.Empty. The oracle is
`[false, false, true, true, true, true, true]`.

Independent review added the missing pool-absent branch. The .NET program builds
a fresh nonliteral value using a new GUID and a char-array constructor, checks
that IsInterned returns null, calls Intern, and then interns a second equal but
separately allocated value. Its observations are `[true, true, true]`: no initial
entry, the first Intern returns its **input object**, and the second returns that
first object. The model now inserts the provided ManagedString when absent,
instead of creating a replacement wrapper. All ten assertions pass. The unique
text is not itself an output dependency; the reference/identity observations are
reproducible.

| Operation | Actual .NET 11 result | Actual naive native result | Design consequence |
| --- | --- | --- | --- |
| Round(2.5), Round(-1.5) | `2, -2` | Math.round: `3, -1` | Port midpoint modes; native rounding is not the default .NET operation |
| IEEERemainder(3, 2) | `-1` | JS `%`: `1` | Implement the specified remainder API independently of C# remainder |
| UnixEpoch.AddTicks(1), measured in ticks | `1` | Date fractional-millisecond storage: `0` | Retain 100 ns ticks and DateTime kind; Date is a boundary adapter |
| Repeated named regex group `(?<n>a)+` on `aaa` | Captures.Count `3` | Native exec exposes one final captured group value | Preserve capture history; a plain RegExp result is insufficient |
| RightToLeft regex `a` on `aba` | Index `2` | Native forward exec index `0` | Use the selected managed regex executor or proven equivalent specialization |
| Regex replacement `$+` on `(a)(b)` | `b` | Native replace leaves `$+` | Translate replacement syntax and semantics explicitly |
| Guid `00112233-4455-6677-8899-aabbccddeeff`.ToByteArray | `33221100554477668899AABBCCDDEEFF` | Naive network-order hex bytes: `00112233445566778899AABBCCDDEEFF` | Preserve mixed-endian legacy Guid byte layout and separately defined big-endian overloads |
| Double.NaN raw constant bits | `fff8000000000000` | Tested native NaN: `7ff8000000000000` | Exact IR constants and bit-observable values cannot all become the token NaN |
| Single.NaN raw constant bits | `ffc00000` | Tested native NaN binary32: `7fc00000` | Retain width and raw bits where observable |
| Strict UTF-8 decoder on `c0 af` | DecoderFallbackException | TextDecoder fatal mode: TypeError | Selected validation/fallback behavior and managed exception mapping are required |

The same run also observed three matching bounded results: Turkish uppercase of
`i` is `İ`; a Single signaling-NaN input `7f800001` becomes `7fc00001` in the
tested conversion path; a Double payload `7ff0000000000001` survives the tested
round trip. These do not prove full culture compatibility or portable payload
preservation across engines and arithmetic. Storing a raw-bit record in the
model is not an implementation of the proposed RawFloat semantics.

Reproduction: run `bcl/BclProbe.csproj` in Release to `bcl/reference.json` with the
environment settings above, then `node bcl/bcl.mjs`. An independent agent reran
the .NET DLL and Node comparison and reproduced the ten string assertions and
all ten native-substitution differences. Maintained fixtures belong to JS-TEXT,
JS-MATH, JS-REGEX, JS-TIME-GLOBALIZATION, JS-IO-HOST and JS-NUMERICS according to
their exact API ownership; JS-BCL joins their manifests.

## SV-10: actual DynamicMethod streams through a portable IL mechanism

`il/IlProbe.csproj` defines five recorded programs: AddChecked, ClampPositive,
AbsChecked, Min and SumTo. For every recorded instruction it calls the actual
.NET DynamicMethod.GetILGenerator API, defines locals/labels, calls the matching
Emit overload or MarkLabel, and creates a `Func<int,int,int>` delegate. Results
and exception types from invoking those delegates are the .NET oracle. The input
to the JavaScript importer is the same recorded stream used for those real Emit
calls; this probe does not extract a DynamicMethod's private machine-code body or
parse a PE assembly.

The importer validates label uniqueness/targets, argument/local indices, opcode
membership, stack underflow, return stack shape and compatible stack states at
branch merges. A worklist computes reachable typed states and max stack. The
accepted representation carries Int32 type and checked-operation facts. It emits
a static JavaScript module with explicit branch dispatch, and also executes the
same accepted representation through a separate no-eval instruction executor.
Generated code is written to a module and imported by Node; neither route uses
eval or Function construction.

| Case set | Count | Result |
| --- | --- | --- |
| First four methods over 12 boundary values per argument | 4 × 12 × 12 = 576 | Generated static JS and interpreter each match the .NET delegate result/error |
| SumTo over `-1, 0, 1, 2, 10, 1000` per argument | 6 × 6 = 36 | Same result across all three routes; the second argument is intentionally unused |
| Total recorded instruction/label entries | 50 | All five bodies pass the bounded verifier |
| Stack underflow | 1 negative program | `IL-STACK-UNDERFLOW` |
| Missing branch label | 1 negative program | `IL-UNKNOWN-LABEL` |
| Unknown prototype opcode | 1 negative program | `IL-PROTOTYPE-OPCODE` |
| Incompatible stack heights at a merge | 1 negative program | `IL-STACK-MERGE` |

Actual summary: **612 generated comparisons and 612 interpreted comparisons,
zero failures; four invalid programs rejected**. The unknown-opcode case is a
prototype coverage diagnostic, not a claim that the final target excludes that
opcode. Counts include the recorded label markers; they are not a code-size or
full instruction-set coverage metric.

DS-31/32 supply the mature implementation reference for the full route: Runtime
ILImporter/ILReader control-flow and EH checks, MethodBodyBlock metadata parsing,
and ILGenerator/DynamicMethod contracts. The local model validates neither a
complete PE decoder nor TypeBuilder, generic metadata, EH/calli, unsafe operations
or dynamic-load closure. Those remain explicit JS-PORTABLE-IL obligations. The
selected route keeps normal source compilation static and links an interpreter
only when runtime-created code is reachable.

Reproduction: run `il/IlProbe.csproj` in Release to `il/reference.json`, then
`node il/verify.mjs`. The latter writes `typed-ir.json` and `generated.mjs` before
testing both routes. An independent agent copied the input to separate scratch,
reran the .NET oracle DLL and both Node routes, and reproduced all counts and
negative diagnostics. Production fixtures must use the public portable-IL
component and retained dynamic-code/load-scope contracts, not this research-only
prototype as an undeclared implementation.

## What remains to accept

The architecture has bounded local evidence for its frontend seam, exact numeric
helpers, meaningful native specialization, decimal arithmetic and critical
managed runtime differences. The next acceptance work must generate the runtime
cases through the real compiler, widen the complete stable-language inventory,
port identified upstream tests, validate library symbol closure, and separately
exercise JS imports and JS/TS exports. Browser execution, modules, React Props,
Code First and shared business logic have their own reports; success there does
not promote these semantic domains automatically.

The design/task packets must retain every missing obligation listed here. No
unverified case is called impossible, and no handwritten model is described as
production compiler evidence.

## Round-two evidence is recorded separately

The maintained [round-two language ledger](language-validation-round2.md) re-counts
all historical rows, separates compile-time diagnostics, .NET-only observations,
manual models and actual generated execution, and records the expanded static-IL
frontend. This first-round ledger remains historical evidence: its prototype sizes
and model scopes must not be silently replaced with later compiler counts.


R2-L12–L15 add generated dispatch/delegate and bounded reflection/expression/binder
caller evidence. R2-L16 is a separate actual C03 materialization/verifier/consumer
experiment with controlled asynchronous snapshots and negative boundary tests.
Those results do not convert SV-04/05/08/09/10's explicitly hand-lowered models into
generated evidence, and the direct-operation numerical lane remains separately
attributed from the selected hybrid Emit/static-import route.

R2-L17 separately records the repaired floating unary operation, two remaining
Single signaling-NaN Number-carrier failures, a no-negation control and a 550-input
isolated RawSingle model. SV-09's earlier conversion observation and normalized
SV-02/03 NaNs remain scoped to their original paths; they do not override the new
source-level bit-roundtrip counterexample or establish generated raw-bit support.
