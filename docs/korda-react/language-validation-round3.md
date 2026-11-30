# Round-three language validation and implementation evidence

Status: active Linux research. These are executed, bounded experiments and
implementation decisions, not product acceptance. The
[round-two ledger](language-validation-round2.md) retains the original failing
results and isolated models. This ledger records subsequent repairs on the restored experimental compiler,
identifies shared and private checkpoints, and separates source scenarios, input cases,
upstream extraction, compile-time evidence and canonical-contract evidence.

## 1. Starting audit and execution route

The 193 historical feature rows at Design
`95ce19726f6d9f36a420a1d7cafdf4983ef64456` contained 110 rows without local evidence,
70 with an associated generated execution result, ten with compile/.NET-only
evidence, one with manual-model-only evidence and two non-executable catalogue
entries. Association with one generated result does not establish every branch
of that feature. The 24 CB supplements remain separately accountable; neither
their obligations nor their shared tests add historical feature rows.

The compiler is restored from the round-two experiment, rather than replaced by
another architecture. Actual C# is bound and emitted by SDK 11.0.100 / Roslyn
5.12.0; PE methods and portable-PDB origins feed the owned typed CFG, semantic
lowering and printed static JavaScript. Each executable case is independently
invoked in .NET 11.0.0 and in Node 24.22.3 with ordinary and optimized output.
Typed observations include exact IEEE bit strings, exceptions, captured Console
text and remaining exception-handler frames. The two JS variants share semantic
helpers and are not independent language implementations.

The shared route remains the typed-CFG research implementation described in
[language-implementation.md](language-implementation.md). It does not acquire
public C03 conformance merely because more source programs execute. The independent
C03 producer/verifier/consumer experiment retains its separately attributed
scope. Generated source supplied to the compiler is also distinct from execution
of the generator driver itself.

All source, decoded bodies, output, observations and provenance are temporary
local research material. A publication includes source, host binary, importer,
lowerer, transitive runtime and binding hashes. Editing a dependency invalidates
its previous admission; historical passing results below are not represented as
one frozen final-core regression until that regression is performed. .NET child
processes now run through a fail-closed Linux no-network launcher; the compiler
and oracle do not require metadata-service or package-network access.

## 2. Executed increments

| Evidence ID | Source scenarios / inputs per variant | Metadata definitions / imported nodes | Actual observation |
| --- | --- | --- | --- |
| R3-L01a | Same round-two negation and roundtrip inputs: 48 + 8 | 6 / 90 and 1 / 4 | Original 46/48 and 6/8 failures reproduced before the repair; unchanged inputs now pass 48/48 and 8/8 in both variants |
| R3-L01b | Same 550 inputs as the earlier isolated RawSingle model | 13 / 170 | The actual C# bodies now traverse Emit, import, static generation and execution; 550/550 per variant, including field/array/generic/box/ref and arithmetic paths |
| R3-L01c | 15 / 2,947 | 20 / 331 | Double and Half carriers, storage/boxing/ref paths, Single raw memory and comparisons, all pairwise width conversions, and Double/Half binary arithmetic; 2,947/2,947 per variant |
| R3-L02 | 44 / 44 | 104 / 1,002 | Modern and previously unassociated source features listed below; 44/44 per variant |
| R3-L03 | 24 upstream executable source samples / 24 | Per-source methods, retained in local provenance | Unchanged pinned Roslyn executable source bodies, original Main invoked; all 24 pass per variant. Two additional candidates failed source extraction and are not executed tests |
| R3-L04 | 10 / 10 | 53 / 1,399 | Source-defined generic custom builder, completed/pending/faulted paths, cleanup/filter, AsyncLocal isolation, capture/run/suppression, cancellation registration contexts and Delay(0); 10/10 per variant |
| R3-L05 | 30 / 30 | 106 / 1,003 | Additional source forms, covariant-return MethodImpl, fixed buffers, single-agent Lock scopes, Span comparison/copy and expression-tree defaults; 30/30 per variant |
| R3-L06 | 14 entry shapes plus two raw-bit selectors / 927 | 20 / 243 | CLI i4-to-i8 signedness, checked/unchecked floating-to-integral conversions and raw NaN/infinity/boundary inputs; 927/927 per variant |
| R3-L07 | 25 entry methods / 28 inputs | 66 / 600 | Nested stackalloc, movable fixed buffers, three-level covariant return, overlapping Span operations, copied Lock scopes, binding-dependent branches and declarations; 28/28 per variant |
| R3-L08 | 2 / 2 | 6 / 92 | Verbatim keyword identifiers and the source async Main body execute; 2/2 per variant. The synthesized host entry wrapper is inspected separately, not claimed as an executed synchronous JS startup |
| R3-L09 | 7 operation shapes / 22 inputs | 3 linked assemblies, 13 types, 31 methods / 190 nodes | Actual PIA /link embedding into two consumers; selected Linux identity, Type.IsEquivalentTo, names, same/cross-assembly casts and tests match .NET; 22/22 per variant. Enabled portable equivalence positive cases remain open |
| R3-C01 | 18 scenarios / 65 inputs, including the unchanged R2-L16 18; three additional ref scenarios / nine inputs; eight operator entry methods / 224 inputs | Main suite: 29 source methods / 453 imported nodes; 44 canonical types / 593 expressions / 76 regions. Ref supplement: five methods / 59 imported nodes. Operator supplement: eight methods / 340 imported nodes / 459 canonical expressions | Public C03 producer, actual declaration materialization, independent compiled verifier and C03-only static consumer: 65/65, 9/9 and 224/224 in each formatting variant and both typed baselines. 112 boundary negatives, three publication/admission controls and six separate build-input controls are rejected; the five original review false acceptances and producer repairs are retained in §§15.1–15.2 |
| R3-L10 | Twelve nested-cleanup inputs, ten separately controlled builder inputs, eight independent review inputs | 14 / 241; 53 / 1,414; 8 / 190 | Both typed variants pass; original scheduler-race observations and exception-message exclusions remain explicit in §18 |
| R3-L11 | Six Span/ReadOnlySpan Empty inputs | 2 / 130 | Declared closed generic empty descriptors, null reference, zero slice, ToArray and failing index match .NET; §17.1 separates these controls from the real Encoder dependency failures |
| R3-L12 | Nine original array/List controls plus 28 × 46 shape/target pairs; 61 existing span inputs | 7 / 463; 5 / 133 | 1,297 + 61 inputs pass both variants with full raw equality; independent source/diff/replay review; one-dimensional non-SZ metadata and interface method bodies remain separate gates (§20) |
| R3-L13 | Ten TypedReference source/PE groups / 116 inputs; eight PE and nine C# negative controls | Original 16 / 702; extension 34 / 1,035; unchanged Runtime test file 22 / 430; per-group provenance retained | Actual mkrefany/refanyval/refanytype, alias/copy/boxing/metadata paths pass both variants with full raw equality; five unchanged Roslyn programs and seven unchanged Runtime methods execute. Independent review and the Read+Throw repair are recorded in §21; public C03 and varargs remain separate |
| R3-L14 | 1,537 equality inputs; 12 independent null controls and 12 common-call controls; 16 further independent review controls | Main 27 / 602; null 5 / 65; common-call 4 / 59 | Exact boxed primitive identity, constrained value receiver, field virtual equality/copy/side effects and reference receiver null checks match .NET. The unchanged four official List controls recover (§22) |
| R3-L15 | 57 positive inputs in thirteen isolated publications; seven actual-PE proof refusals; three independent capability controls | Original source plus preserved emitted-PE mutations; per-publication definitions and node counts retained | Reviewed isolated pinned-reference clearing, null truth/equality and unsigned zero ordering match .NET in both generated variants. The seven stricter-profile refusals are not CLR-invalidity claims; the original isolated review is in §24 and the completed shared combination is in §25 |
| R3-L16 | Fifteen source groups / 2,543 requests, 2,522 distinct method/argument inputs | Per-publication method/node inventories retained; thirteen pinned Runtime source authorities identify the selected rules | Opcode-selected integral comparison, lifted nullable expression comparisons, field policy reads, TypeHandle/FieldInfo context and expression constant timing pass both typed variants. Independent review retained and repaired the v2/v6/v7 counterexamples. The shared combination executes 5,679 requests per output, with exact original negative controls (§25) |
| R3-L17 | Five invocation/dependency groups / 157 inputs | Per-publication source/method inventories; nine reused Runtime test methods / eleven assertion calls | Reviewed private managed invocation, generic bounds, nullable boxing, signed-target selection, authoritative Type.Name facts and exact Int32 comparison dependency; unchanged failure controls and independent full reexecution in §26 |
| R3-L18 | Nineteen same-PE publications / 359 inputs | Original 124 String/Marvin inputs, 88 memory controls, sixteen independent controls and 131 prior regressions | Reviewed private live primitive byte views, access width, aliases and exact byref ReadUnaligned; owner full reexecution and distinct independent replay/record-review scope in §27 |
| R3-L19 | 253 existing primitive/value/dispatch controls; eighteen retained layout/cache controls and 39 further controls; 1,080 mixer inputs through two distinct routes | Twelve layout/cache entry methods; nine extracted HashCode method bodies; six actual assemblies in the scoped producer composition | Private v2c matches ordinary/optimized .NET observations; eighteen controls include twelve result records and six expected exceptions. Changed scoped producer executes five initializer/name inputs and eighteen cross-module value inputs; actual old-discovery failures and table admission controls are separate (§28) |
| R3-H01 | 44 observation controls; no language feature increment | 14 / 159 | Nullable boxing, boxed runtime type and public inherited field observations match the .NET harness. This repairs the observer, not JSON or language execution (§23) |
| R3-C02 | Nine generic entry shapes / 36 inputs; 13 constraint/owner inputs; five independent unused-argument controls | Generic source: 25 metadata definitions / 381 nodes; 24 canonical bodies / 60 types / 498 expressions / 41 regions. Constraint source: 18 / 94; independent probe: 10 / 30 | All 54 inputs pass both typed variants and both C03 formatting variants. Original 65 + nine + 224 inputs are recompiled and rerun under the same producer/verifier. Thirty-seven generic controls and 22 constraint/profile controls reject; five independent and three additional frozen false acceptances reject separately (§19) |

Every passing entry above reports zero remaining active EH frames. These counts
do not count language features, source branches or BCL families. R3-L01b upgrades
the execution route of 550 existing inputs; it does not add 550 new features or
550 new inputs to the earlier raw-float corpus. R3-L03 uses the actual source
strings from Roslyn tests, not the full xUnit harness, historical compilation
options or all upstream assertions.

## 3. Raw IEEE values: repair and retained boundaries

### Representation and operation algorithm

The reproduced loss happened before unary negation: materializing a signaling
Single NaN as a host Number could quiet its payload. The repair keeps an immutable
width-and-integer-bit carrier for NaNs in binary16, binary32 and binary64. Finite
values continue to use Number, with binary32/binary16 rounding at typed
boundaries. Copy, load, store, argument, return, generic field, box and value-unbox
preserve the carrier. Ref-unbox addresses the original box slot. Arena reads and
writes and same-width Unsafe.As reinterpretation use integer bits instead of
passing a NaN through DataView's floating setters.

Single and Double unary negation flips the sign bit, including signaling NaNs.
Arithmetic applies the selected Linux/.NET operation policy: quiet the selected
NaN operand while retaining its sign and payload, select the left NaN when both
operands are NaNs, and use the measured invalid-operation result when neither
input is a NaN. Numeric comparison crosses an explicit value boundary; ordered
comparisons with NaN are false, whereas the typed Equals behavior treats NaNs as
equal. Conversion between widths maps payload/sign and applies the conversion's
quieting rule. Binary16 finite conversion derives the exact significand/exponent
and performs round-to-nearest-even once, including subnormal and overflow cases.

Half negation deliberately follows its selected library implementation:
`Half -> Single -> negation -> Half`. Applying the Single/Double raw sign-flip
rule directly to Half produced four real failures; the source-defined Half
operator quiets signaling NaNs through conversion. This behavior is supported by
the pinned [Half.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Half.cs).

These policies are attached to exact managed operations and the selected runtime
profile. Native JS numeric import/export is value-level unless its contract
explicitly transports bits. The interop adapter must explicitly unwrap a managed
carrier and reapply the managed target-width conversion on entry; it cannot claim
that an arbitrary host library preserves NaN payloads. Full math-library accuracy
and hardware-dependent reduction policies remain separate BCL obligations.

### Reconstructible observations

R3-L01b reuses the original RawSingle source and the same 550 request values.
It observes exact UInt32 bits after local, field, array and generic copies,
value boxing/unboxing, writable boxed refs, unary negation and 420 arithmetic
inputs. The 48-input and eight-input regression suites remain independent
controls; their expected values were not replaced after the carrier repair.

R3-L01c constructs Double from two UInt32 halves and Half from UInt16. The Double
storage path is value -> class field -> array -> generic struct field -> box ->
Unsafe.Unbox ref -> negation -> bit read. Half follows the same path. Single raw
memory paths reinterpret a local as UInt32 by ref and copy a value through a
two-element stackalloc arena. Tests observe all six directed conversions among
Half, Single and Double and five binary operators, including signed zeros,
subnormals, finite rounding boundaries, infinities and signed quiet/signaling NaNs.

## 4. Static IL mechanisms and modern source scenarios

The importer now decodes calli's actual StandaloneSignature with
System.Reflection.Metadata, retaining parameter and return types, calling
convention and modifiers. Generated JS calls a typed function-pointer helper;
it does not interpret runtime IL. The helper verifies a known managed target and
signature, reference parameter contravariance, return covariance and permitted
pointer compatibility. Byref identity remains exact. The executed boundary is
managed default-convention pointers, including ref returns, in/ref/out arguments,
assignment and null observation; unmanaged calling conventions still require the
declared host adapter and cannot fall through to arbitrary JS calls.

Function pointers survive dup/copy as callable identities. Conversion-operator
member keys include their return type because one parameter signature can have
several legal conversion results. This was exposed by actual Half conversions
and a source type with explicit Int32 and Int64 operators. The PE's real
`<Module>..cctor` is imported and executed once before ordinary methods; it is not
inferred from attribute names. Top-level source uses an executable compilation
and its actual entry point.

The 44 R3-L02 source scenarios are module initialization; managed function pointer,
ref pointer and null pointer; partial constructor/event; null-conditional
assignment; Span inference; ref lambda; natural method group; optional, discard
and static lambda; ref readonly; ref fields; auto-default struct; parameterless
struct constructor; nameof; raw escapes; constant and runtime interpolation;
extended property pattern; mixed deconstruction; tuple equality; list pattern;
anonymous with; null coalescing; readonly member; ref reassignment; static local
function; params array; string foreach; throw expression; out-var/discard;
native integer; multiple conversion operators; query expression; extension
enumerator; checked operator; shift operator; using statement;
attribute/Conditional invocation; unmanaged generic; partial method; and
index/range. These are named behavioral subsets, not exhaustive acceptance of
the corresponding rows.

Actual execution exposed missing Index/Range operations, incorrect array AsSpan
construction and ValueTuple value copying. Index/range now uses length-relative
offsets with bounds checks; array spans preserve array storage and count rather
than stringify the receiver; tuple copying applies each closed generic element's
copy policy, including Rest. The repaired methods were rerun against .NET.

## 5. Upstream corpus and observer corrections

All sources in R3-L03 use Roslyn commit
`1324e1d34a0490454837a22370e75bbaeecffb87`, under its MIT license. Exact source
hashes and original file/test identities accompany local publications.

| Pinned upstream file | Executed test source identities |
| --- | --- |
| [CodeGenFunctionPointersTests.cs](https://github.com/dotnet/roslyn/blob/1324e1d34a0490454837a22370e75bbaeecffb87/src/Compilers/CSharp/Test/Emit/CodeGen/CodeGenFunctionPointersTests.cs) | AddressOf_Initializer_VoidReturnNoParams; AddressOf_Initializer_VoidReturnValueParams; AddressOf_Initializer_VoidReturnRefParameters; AddressOf_Initializer_ReturnStruct; AddressOf_Initializer_ReturnClass; AddressOf_Initializer_ContravariantParameters; AddressOf_Initializer_CovariantReturns; AddressOf_Assignment; AddressOf_MethodParameter; UnreducedExtensionMethod; ReturnByRefFromRefReturningMethod; OutDiscard; InAndRefParameter |
| [NullConditionalAssignmentTests.cs](https://github.com/dotnet/roslyn/blob/1324e1d34a0490454837a22370e75bbaeecffb87/src/Compilers/CSharp/Test/Semantic/Semantics/NullConditionalAssignmentTests.cs) | FieldAccessAssignment_01; PropertyAccessAssignment_01; EventAssignment_01; CompoundAssignment_01; CompoundAssignment_02; FieldAccessAssignment_Nested_01; SideEffects_01; SideEffects_02; Await_01; NullCoalescingAssignment_01 |
| [IndexAndRangeTests.cs](https://github.com/dotnet/roslyn/blob/1324e1d34a0490454837a22370e75bbaeecffb87/src/Compilers/CSharp/Test/Emit/CodeGen/IndexAndRangeTests.cs) | PatternIndexSetter |

Console observations now unbox typed primitive payloads before formatting and
dispatch source object ToString overrides. This repairs the observer's accidental
`[object Object]` output without editing the upstream expected behavior.
The .NET observer for a declared Task result no longer exposes the runtime's
internal VoidTaskResult merely because the implementation object is a private
Task<T> subtype: declared Task/ValueTask complete with no result, while declared
Task<T>/ValueTask<T> retain the actual typed result. The original Main bodies and
their console text remain unchanged. PatternIndexerRefReturn and
PatternIndexAndRangeSpanInt are the two extraction failures excluded from counts.

## 6. Custom builders and logical execution context

R3-L04 defines a real generic ProbeTask<T>/ProbeBuilder<T>, selected through a
method-level AsyncMethodBuilder attribute, forwarding to AsyncTaskMethodBuilder<T>.
Its source methods record Create=1, Task getter=2, Start=3, SetResult=4,
SetException=5, AwaitOnCompleted=6 and AwaitUnsafeOnCompleted=7. Completed execution
observed result 9 with trace 1342 in the recorded run; the pending Task.Yield,
pending-fault and filter/awaited-finally paths then observed 9/13724, 1/13725 and
1372589. These are actual emitted builder and state-machine methods, but those
Task.Yield traces are single-run observations, not a promised fixed total order.
Fifty later .NET runs of the unchanged BuilderPending PE observed 13724 in 27
runs and 13742 in 23, all with result 9. Task.Yield and the static trace have no
completion synchronization, so that fixture cannot establish a
deterministic ordering oracle. Its original source and differing observations
are retained; a controlled completion gate is required for the deterministic
supplement. This finding does not relax the logical-context assertions below.

The logical ExecutionContext implementation uses immutable captured maps and
copy-on-write AsyncLocal updates. Builder.Start runs the initial MoveNext with
restoration of the caller context; continuation registration captures the
logical context and reinstates it around the next MoveNext. Capture/Run restores
the caller even when the callback changes values; suppression affects capture,
not the current local values. CancellationToken.Register captures logical
context; UnsafeRegister executes without capture. The algorithm follows the
separation in pinned
[AsyncMethodBuilderCore.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Runtime/CompilerServices/AsyncMethodBuilderCore.cs),
[ExecutionContext.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Threading/ExecutionContext.cs)
and [AsyncLocal.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Threading/AsyncLocal.cs).
This is a source-informed one-agent adaptation, not a wholesale port of those
classes or proof of every scheduler branch.

| Source operation | Independent .NET and generated observation |
| --- | --- |
| Parent local=1, child changes to 2 and suspends; parent changes to 3 | Parent before resume 1; child result 2; parent after resume 3 |
| Child awaits ConfigureAwait(false) after capturing local=7; parent changes to 9 | Child 7, parent 9; ConfigureAwait(false) does not suppress ExecutionContext |
| Capture local=3, change to 8, Run changes captured local to 5 | Callback first sees 3; caller remains 8 |
| Suppress flow while local=5, then dispose suppression scope | Suppressed=true, Capture=null, restored=false, current local=5 |
| Register safe and unsafe callbacks at local=4, cancel at local=9 | Safe callback 4, unsafe callback 9, caller 9 |
| Await Task.Delay(0) | Initial body finishes synchronously; trace 2, result 3, IsCompleted=true |

Full SynchronizationContext/TaskScheduler selection, all notification/failure
branches, cross-agent scheduling and remaining custom awaiter combinations still
need their own observations. They remain implementation obligations, not excluded
capabilities. The feature inventory records only the branches actually exercised.

## 7. Resource and exact-binding corrections

A valid interop source with nested Props, closures and collections exceeded the
operation-facts transport's incidental JSON depth 64. The research host now uses
an explicit JSON depth budget 1,024 and a separately named operation traversal
budget 256; excess traversal produces KJSR0001 rather than silently truncating
semantic facts. A production flat indexed fact representation remains preferable
to exposing host serializer defaults as a C# language limit.

An unrelated stateful full-stack fixture revealed that the generic String.Equals
fallback ignored StringComparison. Core fallback now rejects that overload unless
an exact binding exists; the BCL owner supplies and validates the actual ordinal
comparison implementation. This prevents an unsupported API branch from quietly
producing a plausible wrong answer. Those full-stack results remain in their
owner's evidence ledger and are not added to language scenario totals.


## 8. Further source forms and actual boundary failures

R3-L05's 30 named scenarios are extension operators; collection expression with
constructor arguments; overload priority; constant string matching on a char
Span; ref-like values before and after suspension; optional/in-position named
arguments in expression trees; nested Lock scope; implicit indexer initializer;
lifted user conversion; multiline and verbatim interpolation; sealed record
ToString; generic null test; anonymous method capture; non-trailing named
argument evaluation; target-typed conditional; auto/getter initializers;
alias/static import/binary literals and separators; private-protected access;
covariant return; collection spread; caller expression; caller member;
enum widths; ref-readonly parameter; custom fixed; SkipLocalsInit; fixed buffer;
ordinary indexer; and default expression. Existing BCL interpolation handlers are
explicit bindings. Purely compile-time metadata claims such as the absence of
InitLocals are not inferred from a passing method result.

The first run exposed seven failures. Span.SequenceEqual now follows element
IEquatable equality, and CopyTo/TryCopyTo preserve overlapping storage using a
snapshot before writing. Lock scope models same-agent recursion and one exit per
scope disposal; worker memory-order/blocking behavior is still separate.
FixedBufferAttribute supplies actual element/count metadata for contiguous
fixed storage and value copying, rather than guessing layout from a field name.
Covariant return overrides require the PE MethodImpl table: reflection's
GetBaseDefinition alone returned the covariant body as its own slot and incorrectly
called the base implementation. The importer now retains explicit declaration-to-
body mappings, which the dispatcher checks before ordinary inherited slots.

A BCL Decimal caller independently exposed same-width signedness at call
boundaries. CLI evaluation stacks use a common i8 category for UInt64 and Int64,
so Roslyn can omit a conversion opcode when reinterpreting the bits. All calls
now normalize/copy arguments using the resolved declared parameter type before
entering generated bodies, builtins or exact bindings. This also exposed missing
value-copy policies for RuntimeTypeHandle, RuntimeMethodHandle and
RuntimeFieldHandle; these opaque metadata identities now preserve their token
payload. No Decimal-specific call-site exception implements the signedness fix.
The 30 unchanged source scenarios pass after these repairs. Further variance,
layout and overlapping-span branches remain explicit acceptance cases.


## 9. Integral conversion categories and floating bounds

R3-L06 preserves the earlier integer-call repair and observes conversion opcodes
with their actual source evaluation-stack category. The ICU port exposed
`((long)c << 32) | (ce32 & 0xffffffffL)`: Roslyn emits `ldc.i4.m1; conv.u8`,
which must zero-extend the 32-bit bits. Treating that source as a signed 64-bit
value erased the high half of the result. The lowerer now supplies the source
stack type to conversion; i4, i8 and native-width inputs are normalized before
the target conversion. Checked `.un` interprets the source as unsigned
independently of the target's signedness.

Independent .NET execution also rejected the earlier wraparound model for
unchecked floating-to-integral conversion. The selected .NET 11 Linux profile
truncates finite values toward zero, maps NaN to zero, and saturates out-of-range
values at the destination endpoints. Checked conversions reject nonfinite and
out-of-range values. The experiment covers signed/unsigned 8-, 16-, 32-, 64-bit
and selected native-width destinations, both source widths, infinities, signed
NaNs, zero and adjacent boundary inputs. This policy is attached to the selected
runtime profile; it is not asserted as a universal ECMA-335 guarantee. The pinned
[JIT conversion helpers](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/vm/jithelpers.cpp)
provide the implementation reference alongside the actual executable oracle.
The BCL lane independently reran the original collation counterexamples through
these same helpers; its larger corpus remains separately counted.

## 10. Additional lifetime, layout and dispatch combinations

R3-L07 contains file-local and file-scoped declarations, global using and aliases,
instance-member nameof, both null-conditional definite-assignment forms, out-vars
in field/property initializers and queries, collection overload selection,
constraint-pruned overloads, inferred tuple names, generic type patterns,
dictionary indexer initialization, private accessors, partial properties,
ref-struct interface dispatch and a static interface helper. Runtime observations
complement the corresponding Roslyn facts in R3-CT01 below; they do not substitute
for diagnostic assertions.

The same program executes a stackalloc initializer nested in an argument,
a movable fixed buffer stored in a class field, a copied buffer, both overlap
directions of Span.CopyTo, failed TryCopyTo/throwing CopyTo without destination
mutation, source IEquatable element dispatch, copied Lock scopes and cleanup
when the lock body throws. The stackalloc initializer exposed `cpblk`; the
importer now emits an explicit byte-block operation over the research memory
arena with length/bounds validation. Arbitrary physical addresses still require
a host capability. A three-level Base -> Middle -> Leaf covariant-return call
initially returned 23 rather than .NET's 33. Dispatch now propagates the real
MethodImpl slot aliases from base to derived types, preserving the final body
through both base and intermediate references. All 28 inputs pass after the
mechanism repairs, with no residual EH frame.

## 11. Compile-time facts and negative diagnostics

R3-CT01 is a separate 50-case Roslyn driver, not 50 generated executions. It
records actual parsed/bound symbols and constants, diagnostic IDs and phase,
then invokes Emit for each bind-positive input. All 50 asserted observations
pass: 32 produce PE metadata, 17 fail binding, and one fails only during Emit.
The driver uses the same SDK/Roslyn version as the runtime lane and retains
source hashes and emitted PE hashes locally.

| Group | Actual asserted boundary |
| --- | --- |
| File directives and namespaces | FileBasedProgram parsing accepts ignored directives; ordinary project, misplaced and conditional directives produce CS9298/CS9297/CS9299. Global using spans two sources; mixed file/block namespaces fail CS8955. Disabled source is excluded, defines are honored and #error produces CS1029 |
| Binding and constants | Instance-member nameof produces Length; attribute nameof binds the parameter; constraint/receiver pruning selects the real overload symbol; collection conversion selects ReadOnlySpan<string>, while an ambiguous empty collection reports CS0121; tuple element symbols preserve inferred names |
| Definite assignment and escape safety | Both accepted conditional-out forms bind; unassigned use reports CS0165. Ref-readonly capture reports CS1628, scoped ref escape CS9075, readonly mutation CS1604. A Span used across await passes binding but Emit reports CS4007; this case is explicitly not counted as a successful emitted program |
| Attributes and accessibility | Generic attribute type/arguments, local-function attribute and real backing-field metadata are observed. Obsolete getter reports CS0618; private getter/setter report CS0271/CS0272, private-protected misuse CS0122, public exposure of a file-local type CS0050/CS9051 |
| Emit-specific metadata | Enhanced #line maps to the intended view.cshtml span. SkipLocalsInit suppresses the actual PE flag against an initialized control. Reference-only Emit retains ReferenceAssemblyAttribute, removes the private method and emits the observed minimal ldnull/throw stubs; it is not an executable assembly |
| Other selected rules | Enum/Delegate/unmanaged constraints, ref-struct interface constraints, async Main entry metadata, static interface helper and partial-property metadata are emitted. Missing partial constructor reports CS9275; optional/in-position named expression-tree arguments emit, whereas the tested out-of-order form reports CS9307; checked constant overflow reports CS0220 |

These facts establish the tested compiler/metadata contract. Attribute materialization
through reflection, executable async Main behavior, full generator-driver
lifecycle and broader diagnostic/version combinations require their own runtime
or toolchain evidence; a successful Emit does not grant those claims.


## 12. Entry-point metadata and descriptor identity regression

R3-L08 executes keyword identifiers @class/@namespace and the user-written
async Task<int> Main through actual generated state-machine code. The selected
PE also contains the compiler's synthesized <Main> entry, with an exact call to
AsyncHelpers.HandleAsyncEntryPoint(Task<int>), as specified by the C# 14
[async Main codegen update](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-14.0/async-main-update.md).
That wrapper is a metadata/codegen observation. Invoking the user method and
awaiting its Task does not prove that a synchronous host entry can block the
JavaScript event loop; host startup adaptation remains separate.

Rebuilding the original 27 publications against the new importer and shared
runtime initially exposed four result differences in three suites. Typed call
argument copying had shallow-cloned the opaque RuntimeTypeHandle's descriptor,
breaking Type identity in records, union discrimination, array GetType and generic
methods. Descriptor copy now preserves the interned identity. The unchanged
27 publications and 123 inputs per variant then all passed; every actual emitted
body passed the new structural/typed import gate. This regression is attributed
to its own compiler/runtime hashes rather than retroactively relabeling all
historical publications as a final frozen run.


## 13. Actual embedded interop types and the Linux oracle boundary

R3-L09 builds one real PIA with ImportedFromTypeLib/Guid metadata, then compiles
two independent consumers with Roslyn `/link`. Each resulting PE contains the
actual embedded interface, struct, enum and delegate with TypeIdentifier metadata;
a third independent assembly invokes both consumers. The scoped multi-module
import and ordinary/optimized static JS execute 22 inputs: cross-assembly
IsEquivalentTo and identity, matching display names, reflexive controls,
cross-assembly cast/is operations and same-assembly interface/value unboxing.
Both generated variants match the independent Linux .NET oracle with zero EH
frames. A direct C# reference to manually TypeIdentifier-decorated imported types
was also tried and produced CS0234; that rejected experiment is not counted as
successful embedding.

The observed cross-assembly equivalence result is false on this .NET 11 Linux
build. This follows the actual pinned source:
[clrfeatures.cmake](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/clrfeatures.cmake)
enables FEATURE_TYPEEQUIVALENCE only for WIN32, and
[RuntimeType.CoreCLR.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/System.Private.CoreLib/src/System/RuntimeType.CoreCLR.cs)
conditionally supplies the enabled-equivalence override. The inherited Type
implementation compares identity. The research adapter selects that behavior
only for its named Linux oracle profile; it does not implement the required
portable equivalence relation by conflating IsEquivalentTo and Equals.

The intended portable feature remains open. Its separate relation must implement
TypeIdentifier scope/name, eligibility, nesting, structure/enum layout, delegate
signature and permitted generic-interface equivalence, following
[siginfo.cpp](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/vm/siginfo.cpp).
Canonical managed identity must remain distinct. These Linux negative and
reflexive controls cannot supply the still-missing positive oracle for an enabled
equivalence profile, and no native COM service execution is claimed.

## 14. Actual PE mutation admission and independent ILVerify

R3-IL01 first compiles a ten-method C# safety assembly, then patches copies of its
actual PE method bytes/headers and exception table. The shared `--import-pe`
route decodes these binaries without recompiling their source. Its publication
records binary hashes and the PE route; it does not claim fresh Roslyn synthesis.
The unchanged control is accepted. All 19 mutated binaries are rejected before
JS publication: 17 by the structural/typed importer and two by checked PE operand
and reserved-opcode decoding. None of the malformed bodies is executed.

| Mutated property | Shared admission result |
| --- | --- |
| Stack underflow, incompatible return/local type, incompatible merge type/height | KJSIL0001/0003/0004 |
| Branch into an operand or outside the body | KJSIL0002 |
| Invalid EH interval; branch/leave into a handler; cleanup outside EH | KJSIL0011/0013 |
| Invalid readonly/constrained consumer, orphan prefix, branch into prefix tail | KJSIL0012 |
| Fallthrough past method end; declared maxstack too small | KJSIL0014/0015 |
| Truncated operand; reserved opcode | KJSIL0010 at PE decode |

The separate verifier is built from the pinned Runtime's unmodified
[ILVerification sources](https://github.com/dotnet/runtime/tree/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/tools/ILVerification),
with a small file resolver/runner. Each PE has an independent resolver so the
common research assembly name cannot accidentally reuse another PE. The control
has no ILVerify error. Of the 19 negatives, 16 produce verification diagnostics,
two trigger uncaught verifier exceptions (out-of-range branch and cleanup outside
EH), and one backedge with a growing stack produces no error. The shared importer
still rejects that last binary. These tool limitations are recorded rather than
turned into a successful official-verification claim.

A separate run over 31 actual language/upstream PEs finds 15 with no error and
29 reports across the remaining 16. Fourteen reports are the verifier's explicit
ImportCalli-not-implemented result; the remainder include unmanaged-pointer,
byref, pointer-return, numeric-stack and type-specification restrictions.
Unsafe or unsupported verification is not silently accepted as fully verified
IL, nor is it a C# source compilation failure. The shared gate remains bounded:
nominal reference ancestry, complete managed-pointer lifetimes, all metadata
constraints and opcode typing still require broader validation. Valid static
interface constrained.call and generic-element arrays exposed two overly narrow
new gate rules; the actual source programs were retained while the gate was fixed.
Public C03 verification remains a separate boundary described in the next
canonical increment, not a renamed result of this typed-CFG gate.

## 15. Integrated public C03 generation and independent consumption

R3-C01 extends the unchanged R2-L16 corpus with 14 source scenarios and 47 inputs.
The complete 65-input suite is actual C# compiled by Roslyn.Emit: 29 methods and
453 imported instruction nodes become the existing public C03 records, with
44 types, 593 semantic expressions and 76 region bodies after the producer repairs
in §§15.1–15.2. The C# producer actually
deserializes and reserializes Contracts.BoundModule. A separate compiled C#
consumer verifies that module and its exact-member catalog before a JS consumer
emits static code from C03 alone. The latter never reads the original IL body or
typed-CFG transport. No public node or private transport payload was added.

The producer and verifier were rebuilt against the current 16-unit declaration
assembly, SHA-256 `03d2d53efc06cdb06dda25ce66b4d60abf18632e36132132cfb638c1f2ff3e5f`.
C03 retains schema 0.2; the separate C10 additions do not silently rename that
schema. The catalog records the actual loaded declaration assembly hash, and the
verifier checks that identity against its own loaded declaration assembly.

| Added source boundary | Actual observation |
| --- | --- |
| Array allocation, element locations and ref aliases | Mutation reaches the original element; array length has an explicitly registered typed intrinsic; invalid covariant reference storage throws |
| Struct arrays and boxing | Array loads and unboxing copy value storage; changing the copy leaves the stored/boxed value unchanged |
| Literal identity and exact values | Interned literal identity, a lone UTF-16 surrogate, negative-zero bits and Single signaling-NaN negation match .NET |
| Numeric representation and conversions | Unsigned i4-to-i8 zero extension and checked Byte conversion preserve source category and overflow behavior |
| Static and virtual control | Dense switch labels/default, virtual dispatch and the real static constructor execute; checked arithmetic and nullable selection preserve their branches |
| Existing EH and suspension controls | Loop/ref/filter/finally inputs remain unchanged; three controlled async snapshots still match .NET and leave zero EH frames |

The shared research compile command now accepts an explicit additional C03 route.
Its staging transaction publishes the canonical candidate/materialization,
verified bytes/proof, exact catalog and two generated C03 outputs together with
the existing typed-CFG baseline. A C03 failure marks the whole requested
publication failed; the command does not publish its earlier intermediate JS as
a successful fallback. Runtime execution first checks the artifact, source,
compiler, C03 producer/verifier/contract and transitive runtime hashes.

All 65 inputs pass in typed ordinary and optimized output, and in C03 printed
and compact output. The two C03 outputs are **formatting variants of one semantic
program**, not two optimization implementations. The controlled suspension test
is also rerun independently of those result comparisons. These observations do
not transfer the typed optimizer's proof obligations to C03.

The independent boundary controls increase from 15 to 28. Thirteen new mutations
exercise array element/index/vector-rank consistency, numeric conversion type
and value category, box/unbox category, unknown intrinsic and wrong operand kind,
switch target/duplicate labels, static-initializer ownership and floating-constant
width. All are rejected. The retained controls include canonical records, catalog
identity and a typed-input operation that cannot yet be represented; they are not
28 malformed PEs. Three additional integrated controls verify that a real emitted
generic source fails with CANON0002 before publication, altered canonical bytes
fail the publication hash gate, and a stale semantic proof fails the C03 emitter.
The generic input is a preserved capability gap, not successful generic execution.

### 15.1. Independent type-consistency counterexamples and repaired producer

Independent review changed only Info.Type to Boolean on an existing local, call
result and field expression. The previous verifier accepted all three and issued
proofs despite their declaration/result types being different. Those are real
false acceptances. A matching semantic hash establishes byte identity; it cannot
establish semantic type correctness. The unchanged original three inputs now
reject with CANONV043, CANONV051 and CANONV049 respectively.

The repaired verifier checks declaration type and value category for locals,
parameters and this; load/store/copy relationships; field context and receiver;
call result, receiver, ref-return and argument contracts; method return and exact
source signature; and conditional branch/result agreement. Twenty-six additional
mutations exercise these relationships, including wrong ref argument/category,
missing return values, static/instance receiver misuse and an altered source
signature. All reject with their asserted diagnostics. These extend the previous
28 boundary controls to 54; the reviewer's three original files are rerun
separately but are not counted a second time as new mutation classes.

The stronger store check also rejected a valid source program's produced C03:
the adapter had spilled a Boolean comparison result directly into an Int32 local.
The producer now emits an explicit public ConditionalExpression yielding integer
1 or 0, rather than relabeling the Boolean. This adds four semantic expressions
and two region bodies to the unchanged 65-input corpus. All 65 inputs and the
three controlled suspension snapshots pass again. A separate real source
supplement tests a ref-return write, branch-selected local ref reassignment and
ref parameter reassignment: nine inputs pass both typed variants and both C03
formatting variants, with no residual EH frame. Ref slots retain ReferenceShape
storage, while the resulting managed reference carries the referent type and
ManagedRef category. This does not establish every readonly-ref or lifetime rule.

A failed verifier rebuild during the repair also exposed a research workflow
hazard: a subsequently invoked command could execute the previous DLL. That
provisional run is explicitly excluded from repaired-verifier evidence. Successful
rebuilds now publish a local manifest of source inventory, project/reference
inputs and actual DLL/dependency outputs. The integrated path checks those hashes
before invoking either tool, rejects an unbuilt source or binary with CANON0008,
and binds the proof to the actual verifier DLL hash. Six independent copied-input
controls cover changed producer/verifier source, an added source file, changed
DLL, failed-build status and missing manifest. They all reject through the same
gate; they are build controls, not additional language inputs or malformed PEs.
This is trusted local build lineage, not a cryptographic proof of compiler
correctness. The final 65- and nine-input publications were rebuilt and executed
after that gate was installed.

### 15.2. Constant payloads, operation matrices and missing loads

A second independent review supplied two further actual false acceptances: an
Int32 ConstantExpression whose payload was StringConstant, and an Add whose
operand was a local/parameter Location without a Load. The unchanged original
files now reject with CANONV059 and CANONV060. Both failures showed why checking
that an operand exists, or hashing its serialized record, is insufficient.

The admitted constant profile checks payload family against semantic type,
Value category, integer width/signedness/exact hexadecimal length, floating
width/bits, Boolean type, null reference type and string creation policy. Fresh
string creation requires allocation effects, and EmptyCanonical requires empty
content. The current consumer explicitly rejects CharacterConstant,
DecimalConstant, EnumConstant, TypeConstant and ArrayConstant instead of issuing
a proof for payloads it cannot lower. The existing constructor/conversion paths
are separate from these unimplemented constant record families.

Binary arithmetic, bitwise operations, shifts, equality and ordered comparisons
have distinct operand/result matrices. Operands and results must be values;
shift counts are Int32; comparisons return Boolean; reference operands admit only
the selected identity equality operations. Unary negation, complement and logical
negation likewise check operand/result type and category. Checked flags require
an admitted overflowing operation and Throw effects. User-defined/lifted nodes,
short-circuit/coalesce records and other unsupported forms reject explicitly in
this bounded consumer. If/filter/loop/conditional controls require Boolean values,
not Boolean locations. Adjacent conversion, type-operation and array rules also
check their operand/result categories and reject unimplemented forms.

The producer now makes IL stack conventions explicit: Boolean comparisons against
integer zero use a Boolean constant, and Char comparison operands are promoted to
Int32 with a conversion. Those changes add three constants and one conversion to
the previous 589-expression main corpus. Bitwise complement uses the declared
integer width, including UInt32 and UInt64. A new actual source supplement runs
224 inputs across arithmetic, division/remainder, signed/unsigned shifts and
complements, Boolean operations, Char comparison, floating operations, division
by zero and checked overflow. Its eight methods/340 imported nodes become 459
canonical expressions. All inputs match .NET in both typed variants and both
C03 formatting variants; the original 65 and nine inputs also pass again.

Fifty-eight additional mutation controls exercise these payload/operator/category
relations and explicit profile rejections. All reject, bringing the boundary
corpus to 112 (28 + 26 + 58). The original array-index type mutation now fails
earlier because its IntegerConstant payload is inconsistent with Boolean; its
bytes are not made valid merely to retain the older diagnostic. A separate valid
Location operand isolates the array index category check. The five independent
review files remain unchanged and are rerun separately, without counting their
rechecks as additional mutation classes. The three publication controls and six
build-lineage controls remain separately counted.

This checkpoint established a broader integrated seam, not complete C03 acceptance.
Source-owned generic identities/contexts remained unimplemented here; §19 records
the later bounded extension and its independent failures. Complete lifetime and
alias proofs, pointer/typed-reference families, broader unsigned/unordered
comparisons, all canonical node families, cross-module canonical linking and
optimizer legality remain open. The earlier scoped multi-assembly result is still
typed-CFG evidence; it is not relabeled as cross-module C03 execution.

## 16. Base-language lexical/name boundaries and old target references

R3-CB01 has two distinct evidence strata. The source runtime lane compiles four
files with 10 methods/117 instruction nodes and executes 24 inputs in both
ordinary and optimized JS. The compiler lane has 23 asserted Roslyn cases:
ten Emit successfully and thirteen reject during binding. Eleven literal-type
facts and two explicit extern-alias assembly identities are asserted inside
those cases, not counted as additional runtime inputs.

| Supplement | New actual boundary |
| --- | --- |
| CB-01 | Escaped identifiers bind to the same identifier; Unicode formatting characters are ignored within identifiers; precomposed and combining spellings remain distinct. Source files use LF, CRLF and CR, comments separate tokens and disabled sections contain deliberately invalid source. Literal execution preserves UTF-16 NUL/lone-surrogate/supplementary units and verbatim/raw spelling; compile-time facts separately check integer suffix/range and floating/decimal/char/string types. Invalid tokens produce CS1056/CS1519 and #error produces CS1029 |
| CB-02 | Namespace/using-static and named-tuple aliases execute. New compiler negatives distinguish ambiguous names CS0104, absent names CS0103, inaccessible members CS0122, missing extern alias CS0430, duplicate full-name types CS0433 and missing aliased type CS0234. Two bound invocation symbols retain the actual Multi.TwinA versus Multi.TwinB assembly identities. TG-R3-05 separately supplies the already-executed independent-assembly identity/cast/static-state cases; those inputs are not counted again here |
| CB-22 | The actual SDK-supplied netstandard, Version=2.0.0.0 reference assembly advertises neither default-interface nor virtual-static-interface runtime capability. The same ordinary static-interface source fails with three CS9327 diagnostics in C# 14 and emits in C# 15. Current references accept it under C# 14. The old reference still rejects instance default bodies (CS8701), abstract/virtual static members (CS8919) and protected static access (CS8707) |

Four C# 15 libraries emitted against those actual old references exercise ordinary
static methods/fields/properties, a private helper, a static constructor and a
closed generic interface helper. Their original emitted PEs enter the shared
binary importer without source recompilation. Ten inputs pass ordinary and
optimized JS against those same PEs running on the current .NET 11 oracle, with
zero residual EH frames. This combines the real old-target compilation gate with
actual generated execution; it does not claim that an old CLR was installed or
executed. The source authority for the distinction is the pinned Roslyn
[SourceMemberMethodSymbol.CheckFeatureAvailabilityAndRuntimeSupport](https://github.com/dotnet/roslyn/blob/1324e1d34a0490454837a22370e75bbaeecffb87/src/Compilers/CSharp/Portable/Symbols/Source/SourceMemberMethodSymbol.cs)
and its separate static-member, default-interface and protected-access checks.

The matrix now associates CS-001/024/026/040/098 with the precise runtime branches
already recorded in R3-L02/L05/L07, and CS-031 with this actual tuple-alias source.
This is an evidence-join correction, not six new feature implementations. The
193 mutually exclusive row strata become 181 generated-associated, ten
compiler/.NET-only and two non-executable, with no model-only or blank row.
The 24 supplements have 22 generated-subset associations and two projection-only
entries. CB-23 typed-reference/managed-vararg execution and CB-24 source-operation
adaptation remain distinct pending work; all rows still retain their untested
semantic branches and combination requirements.

## 17. Shared string/array Span boundary regression

The real Regex lane exposed two unchanged failing inputs in the shared
MemoryExtensions.AsSpan(String, Int32, Int32) boundary: the exception type was
correct but ParamName was lost. The repair follows the pinned
[MemoryExtensions numeric overloads](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/MemoryExtensions.cs).
String range failures retain ParamName=start; a null string accepts only the
zero range. The separate array overload retains its unnamed range exception and
rejects a covariant array whose actual element type differs from the writable
span element type. Index/Range overloads are not treated as numeric arguments.

A separate real five-method/133-instruction source executes 61 inputs in ordinary
and optimized JS: null/non-null strings and arrays, negative/start/end/length
combinations, large combined ranges and the covariant-array case. All match .NET,
including the observed parameter names, with zero EH frames. These are additional
shared-boundary inputs; the Regex lane retains and reruns its own original failure
inputs. This does not establish every MemoryExtensions overload or storage rule.


### 17.1. Empty Span descriptors from an actual Encoder dependency

R3-L11 repairs the exact static Span<T>.Empty and ReadOnlySpan<T>.Empty accessors.
The real Encoder source had reached 48 failures at the latter member. Both
accessors now return the default descriptor of their declared closed generic
span type. A separate two-method/130-instruction source executes six inputs for
Int32, String and a source value type, for both span families. Length/IsEmpty,
MemoryMarshal.GetReference null identity, the zero slice, ToArray and the index
failure match .NET in both typed variants, with zero EH frames. The BCL owner
retains the original failures and separately reports its 1,124-input Encoder
rerun; other repaired Rune/string bindings in that lane are not attributed to
this accessor change. Empty descriptors do not establish arbitrary span escape,
layout or lifetime safety.


## 18. Nested cleanup transfers and a controlled builder regression

R3-L10 retains the legal Roslyn output that first failed structural admission in
the real Regex replacement source. An outer finally contains a foreach loop,
whose generated disposal try/finally uses leave to remain inside the outer
finally. Admission must compare the source and target arm paths: leaving the
nested protected body is permitted, while entering another arm or leaving the
containing cleanup remains invalid. Three decoded-arm mutations still reject;
these are not additional malformed-PE-byte experiments.

After admission was corrected, three of the first six independent generated
inputs failed because an inner leave replaced the outer pending transfer. The
runtime now retains a parent pending transfer only while the destination remains
inside its active cleanup. Finishing the nested cleanup restores that parent;
an exception escaping the cleanup abandons it and follows the replacement search.
Active catches retain their own handler intervals, so leaving a nested catch
restores the enclosing exception used by rethrow. Managed helper catches use the
same representation. Two additional real controls caught and repaired the helper
entry's stale assignment: failed static initialization must preserve its wrapper,
inner exception and cached identity, and a throwing cancellation callback must
reach AggregateException.

The final separate source has five types, fourteen methods and 241 imported
instruction nodes. All twelve inputs pass ordinary and optimized JS against .NET,
with zero residual frames. They include normal/original-exception/early-break
cleanup, body/MoveNext/Dispose failures, a locally caught cleanup exception,
nested-catch rethrow identity and the two helper boundaries. The unchanged
65-input EH/async source also passes both typed variants under the existing
exception-message exclusion: five OverflowException observations per variant have
different message text, while all other compared fields agree. This rerun is not
counted as a new C03 consumer result. The BCL owner independently recompiled the unchanged
replacement Evaluate method in the full 44-file source closure (84 types,
611 methods and 22,011 typed nodes): its original 63 controls pass both variants
with zero residual frames. The expanded replacement corpus is separately owned
and is not included in those 63 controls.

The earlier R3-L04 Task.Yield trace is a historical observation, not a deterministic
ordering oracle. Keeping its source and PE unchanged, fifty .NET invocations of
BuilderPending yielded 27 traces of 13724 and 23 of 13742; every result was 9.
The shared static trace has no synchronization ordering the Task getter against
another thread's continuation. The original failing differential run is retained.
An additional fixture explicitly waits on a TaskCompletionSource and completes it
after obtaining the custom task. It retains the real custom-builder protocol,
pending success/failure and caller filter/awaited cleanup. Its ten existing
scenario requests pass .NET and both generated variants (53 methods, 1,414 nodes),
with zero frames. This new controlled fixture does not change the old input or
replace its expected value. Scheduler concurrency, arbitrary filter-local cleanup
and all possible EH graphs remain separate boundaries.


An independent reviewer verified the three publications' input, output and module
hashes and compared their raw observations. All fields agree for the twelve-case
and ten-case controlled groups; the five message differences above are retained
for the 65-input group. The reviewer then supplied a separate real eight-method,
190-instruction source covering pending return, three nested finally bodies,
Dispose-exception replacement, rejected/throwing filters and outer-exception
identity. All eight requests pass both variants, with zero residual frames.
These eight independent inputs extend this checkpoint; they do not establish
exhaustive cleanup or scheduler semantics.


## 19. Owned generic identities and exact constraint admission through C03

R3-C02 extends the actual public C03 route beyond the earlier source-generic
rejection. It retains that original failure as historical evidence. The host
now records each generic parameter's actual type or method owner, owner type,
ordinal, variance, flags and nominal constraints. The typed importer and C03
producer preserve those identities; unrelated !0/!!0 parameters do not collapse
into one TypeId. Open declarations and constructed owners retain separate
contexts. Each method's GenericContextShape contains ordered TypeDescriptor
slots for its declaring-type and method parameters.

The independent consumer checks lexical owner scope throughout signatures,
locals, expressions, fields, calls and generic catch types. It substitutes field,
receiver, parameter and return types from the exact declaring-type and MethodSpec
arguments. A closed source signature is checked against its open source
declaration, so altering the matching closed catalog entry alone cannot change
the method's declaration. Constrained dispatch keeps the actual managed-reference
receiver type. MethodImpl pairs retain exact module-qualified declaration, body
and interface-owner joins; the consumer and emitter do not infer their owners by
parsing member-name text. The static C03 emitter reads these verified public
records and descriptor contexts, without returning to decoded IL.

| Actual source group | Input count per output | Exercised boundary |
| --- | --- | --- |
| Generic source | 36 | Generic identity and forwarding, two unrelated generic type owners, mutable value copies, ref swapping, generic array aliasing, closed-type static state, generic method/type substitution, constrained interface mutation, generic catch and generic async suspension |
| Constraint supplement | 13 | class/struct/new() type owners, method constraints and constructor-constraint forwarding; allows-ref-struct descriptor admission and forwarding. These anti-constraint cases do not prove ref-like value lifetime/escape rules |
| Independent unused-argument probe | 5 | A MethodSpec whose type parameter is unused in its return/body, struct/new() positives, and retained nullable/abstract type metadata. The source and requests originate from the independent reviewer |

The generic source has 25 metadata method definitions and 381 imported
instruction nodes; the abstract interface declaration has no executable body.
The resulting public C03 module contains 24 method bodies, 60 types, 13 fields,
498 expressions and 41 regions. The constraint supplement has 18 methods,
94 imported nodes, 33 canonical types, 102 expressions and 28 regions. The
independent probe has ten methods and 30 imported nodes. All 54 inputs pass the
ordinary and optimized typed outputs and the printed and compact C03 outputs.
The C03 pair remains formatting evidence, not canonical optimizer acceptance.

### 19.1. Independent counterexamples changed the verifier

The first generic extension passed 37 owner/context/substitution negatives, but
independent review still found five accepted invalid MethodSpecs. Void, a managed
byref and a correctly shaped pointer were accepted when the generic parameter
was unused. Nullable<Int32> passed a struct constraint, and an abstract class
passed new(). The public type record had also lost the actual Abstract flag.
The independent .NET 11 MakeGenericMethod oracle rejects all five with
ArgumentException and accepts its three valid controls. The relevant upstream
rules are in pinned [RuntimeType generic argument sanity checks](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/RuntimeType.cs)
and [TypeVarTypeDesc constraint satisfaction](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/vm/typedesc.cpp).

Every DefinedShape instantiation and catalog MethodSpec is now checked, including
entries not used by an executed expression. Void, byref and pointer kinds reject
before signature substitution; function-pointer-shaped arguments use the same
kind gate. Struct excludes Nullable<T>. New() requires a value type, a sufficient
parameter constraint, or an actual nonabstract type with a public parameterless
constructor. The producer obtains Abstract/Sealed/ByRefLike/Readonly and the
other admitted type flags from the emitted assembly, together with the public
parameterless-constructor fact. Private catalog version 2 retains these facts;
the consumer checks public type attributes against them and rejects missing
constructor evidence. This is a research catalog revision, not a change to public
C03 schema 0.2.

All five original invalid input/catalog pairs are preserved byte for byte.
Void/byref/pointer now reject with CANONV066 and nullable/struct with CANONV069.
The old abstract input rejects with CANONV073 because its catalog lacks the
needed authoritative attributes; it is not relabeled as a new input containing
the repaired flag. A separate newly emitted catalog retains the actual Abstract
flag and rejects the abstract-new substitution specifically with CANONV069.
Private/no-zero-argument constructors, interfaces, reference/value constraint
mismatches and unallowed byref-like arguments have their own controls.

A further actual probe found three accepted unused-argument records: the currently
unimplemented TypedReference and ManagedVarArgPack primitive families, and an
invalid numeric PrimitiveKind enum. Those accepted proofs are retained. The same
three inputs now reject with CANONV071 under the explicit admitted profile; this
is not a claim that the TypedReference/vararg execution work is complete.

### 19.2. Final bounded regression and remaining obligations

The final producer/verifier pair recompiles all six groups: 36 + 13 + five new
inputs and the unchanged 65 + nine + 224 earlier inputs. All 352 inputs pass each
of the four outputs with zero residual EH frames. Full raw observations agree
for the generic, constraint, independent-probe and ref groups. The ordinary
runner excludes exception message text: five OverflowException observations in
the 65-input group and eight observations in the operator group differ only in
that text, in each output. Other observed fields agree. The main module now has
53 canonical types because actual generic owner/parameter metadata is retained;
its 593 expressions and 76 regions are unchanged. This metadata growth is not
nine new source features or nine new runtime inputs.

The 37 generic negative classes are repeated against the final metadata-complete
baseline, all with their expected diagnostics. Twenty-two additional
constraint/type-metadata controls reject. Five unchanged independent counterexamples
and three unchanged additional profile counterexamples are rerun separately,
without counting replays as new semantic classes. The prior 112 boundary controls
(28 + 26 + 58) and six separate build-lineage controls also pass their rejection
gates. The current cross-scope same-name control supplies the added type's actual
catalog facts before reaching the emitter's existing unsupported-ABI diagnostic;
it does not claim cross-module C03 execution. Successful-build manifests, exact
source/DLL hashes and proof/catalog joins remain required throughout.

These results close a concrete source-generic subset of the former admission
gap. They do not establish all generic constraint/variance combinations, all
canonical node families, complete lifetime/alias proofs, portable TypedReference
or managed varargs, broader unsigned/unordered comparisons, canonical optimizer
legality, or multi-assembly canonical linking. The separate typed-CFG
multi-assembly results remain separately classified. Neither the 193 historical
row strata nor the 24 supplemental row strata are promoted by these additional
C03 input counts.


## 20. Array interface assignment and the collection fast-path boundary

`R3-L12` starts from an actual source-backed List integration failure. The original
nine-input source tested `is` against generic and nongeneric collection interfaces.
Six array shapes were incorrectly rejected; the List and null controls already
passed with the declared BCL provider. The nine source inputs were preserved.
This is an assignment/runtime-descriptor defect, not a reason to rewrite the BCL
`source is ICollection<T>` branch.

The shared runtime now uses one array-assignment relation for `isinst`, casts and
`Type.IsAssignableFrom`. The algorithm follows pinned Runtime `deae2e32`:
`MethodTable::ArraySupportsBizarreInterface`, `ArrayIsInstanceOf`,
`TypeDesc::CanCastParam`, and `IsImplicitInterfaceOfSZArray`. A vector exposes the
five exact generic interfaces `IEnumerable<T>`, `ICollection<T>`, `IList<T>`,
`IReadOnlyCollection<T>` and `IReadOnlyList<T>`. Multidimensional arrays retain the
nongeneric interfaces inherited from `System.Array`; rank-two arrays do not gain
those vector-only generic interfaces. Reference elements use actual assignment
and variance. The primitive array relation normalizes signed/unsigned integral
pairs and enum underlying types, while Boolean/byte and Char/UInt16 stay distinct.
Boxing to Object is not element covariance.

The original nine inputs plus **28 shapes × 46 target types = 1,288 additional
pairs** ran as actual C# → Roslyn Emit → typed IL importer → ordinary/optimized JS.
All **1,297 inputs per variant** match the Linux .NET oracle in every recorded
field, with zero residual EH frames. The cases include null, vectors, rank-two
arrays, jagged arrays, reference inheritance/interfaces, value types, nullable
values, enum/integral aliases, floating element types and delegate variance. The
shared implementation publication is
`892d09e039d2b01391e5721cb06ff4f7e1ac78dbdf45dc89017901ae6d732323`.
An independent owner checked the unchanged original source/request bytes, the
complete runtime diff, the pinned algorithm and the uniqueness of the 1,288
pairs, then freshly executed .NET and both JS variants with the same outcome.

The existing 61-input string/array span-boundary suite, including its covariant
array rejection, was recompiled against the same shared runtime and declared BCL
bindings. Both variants pass; publication
`f936defd489b4572423b6332a4d6c62859fdd9ac44c0e7c95d8c001f0acf412d`.
An initial local replay omitted those bindings and reported the missing exact
`ArgumentException.ParamName` member; that configuration error remains recorded
and is not a semantic regression or a successful test.

This batch proves the assignment relation for the admitted shapes. It does not
prove the bodies of all array interface methods. A one-dimensional non-SZ array
also needs a distinct metadata shape; the current source importer’s rank-one
vector representation does not establish that boundary. That work remains open.
These are semantic matrix observations, not 1,297 new language features, and the
193/24 feature counts do not change for this batch. TypedReference/vararg work was
separately isolated at this checkpoint. The subsequent reviewed combination with
TypedReference is recorded in §§21–23; managed varargs are not included.


## 21. TypedReference execution, metadata and exact PE boundaries

`R3-L13` adds actual execution of `__makeref`, `__reftype` and `__refvalue`
through emitted `mkrefany`, `refanytype` and `refanyval`. The runtime carrier holds
an exact managed type descriptor and a managed location. Copying that carrier
preserves the alias. Reading with a different exact type throws InvalidCastException;
matching field, array, generic and ref locations continue to refer to their original
storage. `TypedReference.ToObject` boxes a snapshot of the referent, with ordinary
Nullable boxing and raw Single/Double/Half payload preservation.

The source-backed library subset covers MakeTypedReference's actual FieldInfo
path, boxed and inherited fields, value-type intermediates, readonly-field behavior,
null/empty/mismatched field checks, GetTargetType, TargetTypeToken and the observed
hash relationships. SetTypedReference and Equals retain their actual unsupported
operation exceptions. Default carriers retain their observed distinct null-target,
token, ToObject and refanyval behavior. Numeric pointer values can be boxed as the
observed UIntPtr value; a managed arena location is not converted into an invented
physical process address. Managed function-pointer aliasing and exact convention
type mismatches have execution controls, without claiming native ABI calls.
The references are pinned Runtime
[TypedReference.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/TypedReference.cs)
and [TypedReference.CoreCLR.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/System.Private.CoreLib/src/System/TypedReference.CoreCLR.cs).

The ten positive groups contain **44 original + 53 extended + seven Runtime +
five Roslyn + six PE-source controls + one nested-reference PE = 116 inputs**.
All execute in .NET and both generated variants with identical complete observed
records and zero remaining EH frames. The entire upstream
[TypedReferenceTests.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Runtime/tests/System.Runtime.Tests/System/TypedReferenceTests.cs)
file is copied without changes; a separate adapter executes its seven methods.
The original file has 24 direct assertion call sites. Adapter expansion executes
26 assertions, with method counts 6/2/3/3/1/8/3. These are not 26 original literal
assertion sites. The five original source strings from pinned Roslyn
[ArglistTests.cs](https://github.com/dotnet/roslyn/blob/1324e1d34a0490454837a22370e75bbaeecffb87/src/Compilers/CSharp/Test/Semantic/Semantics/ArglistTests.cs)
are MakeRefTest01, RefTypeTest01, RefValueTest01, RefValueTest01a and
RefValueTest04_optimizer. Their actual Main bodies and expected Console strings
are retained. These TypedReference programs do not exercise managed vararg calls.

### 21.1. The importer distinguishes source, typed-profile and CLR restrictions

Actual emitted type metadata now retains IsByRefLike in source and external type
headers. The importer rejects boxing a byref-like value and creating arrays of
byref-like or managed-reference elements; the runtime enforces the same boundary.
Function-pointer headers are not fabricated into ordinary class headers. These
facts repaired two previously accepted malformed PE controls and an actual
function-pointer source mismatch.

Nine unchanged PE mutations are decoded from the original assembly. Eight reject
with their original structured diagnostics: exact-reference/type mismatches for
mkrefany, wrong handle operands for refanytype/refanyval, the separate max-stack
failure, TypedReference boxing/array construction, and the typed-profile initobj
location mismatch. The nested-TypedReference PE is accepted and executes the same
result in .NET and both JS variants, although C# source cannot express that nested
construction. The .NET oracle rejects the boxing and array controls with
InvalidProgramException and TypeLoadException. It executes the mismatched initobj
control; that rejection is therefore explicitly a stricter owned typed-profile
rule, not a claim that every rejected PE is rejected by the CLR JIT.

Nine separate C# negative source sets preserve exact diagnostics. Five are
unchanged Roslyn source strings; four add byref-like make-reference, TypedReference
array and generic-argument controls. The original ArglistWithVoidMethod comment's
CS8361 was not used as the oracle: the pinned compiler and ErrorCode enum yield
CS8362, and the old expectation discrepancy is retained. Official ILVerify emits
four capability diagnostics with Code=None stating that TypedReference is not
supported in its .NET Core verifier path. A process exit of zero in that probe
is not a successful ILVerify proof; actual .NET execution remains a separate lane.

### 21.2. Independent review found and closed an effect annotation omission

Independent review freshly executed all 116 inputs in both outputs, the four CLR
controls, all eight PE rejections and all nine source diagnostic sets. It also
parsed eleven actual DLLs with a separate PEReader, reconstructed all nine mutant
byte sequences from actual IL offsets, reversed the implementation patch to its
recorded baseline and checked the pinned source bodies. The private generated
maps refer to owned-ir.js. Separate PDB origin checks covered 130 node occurrences across publications,
including repeated source bodies; this is not 130 unique nodes or C# browser
source-map/breakpoint evidence.

That review found that a mismatching refanyval throws at runtime while its private
TypedReferenceLocation node declared only Read. The node now declares **Read and
Throw**. The original MismatchAndDefault input continues to return 101 after its
InvalidCastException path. Across the ten groups, 51 such nodes gained the effect;
all twenty generated JS artifacts remain byte-identical across this annotation
repair. An explicit projection check fails on the old record, passes the repaired
record and fails again after removing Throw. Independent review verified this
delta and replayed the wrong-type runtime case. This is a precise node invariant,
not a complete effect/lifetime verifier or permission for arbitrary code motion.

The reviewed change is now in the shared ordinary typed-CFG compiler. The public
C03 admitted profile still rejects its unimplemented TypedReference and
ManagedVarArgPack families. Managed varargs, native varargs, a general lifetime
proof and physical address interop remain separate obligations. CB-23 now has a
bounded generated TypedReference association; it is not fully completed.

## 22. Constrained equality and the null receiver boundary

`R3-L14` began with the unchanged Runtime List VerifyList body. Its generic
constrained Object.Equals call used an unboxed Int32 receiver and a boxed Int32
argument. The old fallback compared those representations directly, so four
nonempty Int32 controls failed while the String controls already passed.

The common call path now passes the actual constrained descriptor into the
fallback. Exact primitive Equals(Object) requires a box of the same primitive
type; Int32 and Int64 values do not become equal through representation erasure.
The Object/ValueType fallback boxes an unboxed constrained value receiver while
retaining Nullable's boxing behavior. Already resolved source overrides remain
selected first. Default struct equality follows the reflective field path in
pinned [ValueType.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/System.Private.CoreLib/src/System/ValueType.cs):
box each field value and invoke its virtual Equals. This preserves a reference
field's non-reflexive override, nested value overrides, mutations confined to a
boxed value copy, short-circuit order, side effects and exceptions. This batch
makes no memcmp, GetHashCode or complete external virtual-dispatch claim.

The original **1,488 inputs** had 188 failures per output. The first repair left
four nested-field cases failing. Those observations remain available. The final
1,488 plus 49 type-identity/field-order/copy inputs pass in both outputs, with full
raw .NET equality and zero frames. The unchanged four official List controls also
pass under the independently compiled private candidate.

Independent review then added twelve null controls and found six failures per
output: a constrained reference receiver was a nonnull location containing null,
so the old check missed the required NullReferenceException. The common call
boundary now checks the dereferenced receiver for constrained reference, class,
interface, array and delegate types. Static calls are excluded; Nullable<T>'s
absent representation remains a value-type case. This is not an Equals-only
special case. The twelve unchanged controls and twelve further ToString/GetType
controls pass. Independent review reran all 1,537 + twelve inputs and added sixteen
interface/array/delegate/string null-call and static-abstract controls, all passing.
The old accepted candidate, its twelve-input failure publication and exact source
bytes remain separate from the repaired candidate.

The final shared combination was also used by the source-backed List integration:
**1,275 inputs per output**, including the four unchanged official failures, pass.
Its 164 upstream test assertions and fourteen separately expected results remain
BCL evidence, not additional language features. The List publication is
`b455a101b12075db95cac5c904ba4d984a549f3279247ab350ac07105ee69793`.

## 23. Observation parity and the reviewed shared combination

`R3-H01` repairs the differential harness. The .NET observer receives boxed
runtime values from reflection: a present Int32? field is observed as Int32, and
an absent one as null. The JS observer previously retained the declared nullable
tag. An actual full-stack batch exposed 36 matching-value records with this tag
difference. Those inputs and observations were preserved; fourteen separate JSON
strategy/error-path failures were not relabeled as observation defects.

The observer now unwraps typed boxes, applies Nullable boxing, uses the value's
actual runtime descriptor and visits public instance fields, including inherited
ones, matching the CompilerHost reflection rule. Forty-four controls cover nullable
primitive/user values, floating bit observations, object boxes, arrays, actual
covariant array types and public base fields. All match .NET completely in both
outputs. An independent owner verified that this candidate changed only the
observe function and freshly reran the 44 controls. This repairs measurement; it
adds no JSON algorithm or language feature count.

The final shared runtime combines the independently reviewed Array relation,
TypedReference implementation/effects, constrained-call/equality repair and this
observer. The Array underlying-type fact and TypedReference byref-like fact are
both retained. Managed-vararg and pinned-clear experimental changes are excluded.
The shared host is rebuilt from the reviewed source through the no-network,
no-restore route; its DLL is separately fingerprinted for this build location.

At the recorded checkpoint, the actual common-version regression contains
**116 TypedReference + 1,537 equality + twelve null + twelve common-call +
44 observer + 1,297 array + 61 span = 3,079 inputs per output** in sixteen
publications. Every raw record matches .NET, every output has zero residual
frames, and all sixteen publications pass their fresh dependency check after the
runs. Eight PE and nine C# negative controls retain the same diagnostic and
produce no generated artifact. The 51 refanyval effect projections remain valid.
This is a named combination regression, not a relabeling of all older experiments
as executions against the latest runtime.

The shared runtime SHA-256 is
`500064e2d57b1671274f68ccef30f15101d41a1739ca95f64110aa733475bc83`;
its lowerer is
`36b4cb383f738cb90f54293781da4b450d4059f21441078427464a36db00f7a1`.
The host source is
`c030ed8814ec264b709997f88dbc4b6f772a32a8bc0dafd30b86966caa76943d`
and its rebuilt DLL is
`b5c4f82dedf22e0acbe9d82b83dd9a5452b4cf0e8aa7f4568d23186ea6930ffc`.
The combined original TypedReference publication is
`269901c08682f5f125f18bad7d5a4c56ffdb4efa26447de9b8093995b3f0f7f8`;
the equality publication is
`c57a2e0508e9ea936401b42359c74ed6701fdea961633a0a534051d48f16b28d`.
Complete per-group manifests, original failures, independent reviews and
losslessly archived historical intermediates remain local research material.


## 24. Pinned-reference clearing and null address comparisons

**Original status: independently reviewed isolated candidate.** The isolated
observations below retain their original hashes. The subsequent shared combination
with the comparison/metadata/expression repair is complete in §25; §23 retains
the earlier `500064e2` checkpoint.
The candidate changes only the typed importer/emitter, ordinary runtime, memory
export and control-flow structurer. Managed-vararg and TimeSpan changes are not
part of this patch.

Real Roslyn emission of the original fixed Span/array source exposed a typed
import failure: `ldc.i4.0; conv.u; stloc` clears a pinned managed-reference local,
but the importer treated this solely as an incompatible UIntPtr-to-Int32& store.
The same cleanup shape also appeared in an unchanged Runtime ArgIterator test's
fixed-string body. The latter source association is not evidence that vararg
execution has been implemented in the shared compiler.

The repair tracks a private zero-value fact separately from type identity. A
literal zero and its admitted native-integer conversion retain that fact; an
unsupported arithmetic or unary operation loses it. A control-flow merge keeps
the fact only when every incoming path proves zero, and losing proof causes the
worklist to revisit successors. Only a proven native zero assigned to a pinned
managed-reference local selects the explicit pinned-clear operation. The emitter
then creates the existing typed null-location carrier. Unknown or nonzero native
integers do not become arbitrary managed references through a relaxed assignment
rule. The arithmetic-zero control also remains a deliberate proof-profile
refusal; this implementation does not claim a general constant solver.

An initial null-location repair was insufficient. Independent review retained
four actual PE counterexamples: a branch on the cleared reference, a converted
native-zero comparison, equality of two separately created cleared references,
and a native-integer branch. All twelve input observations per output returned
one on CLR but zero in the generated code. The carrier was a truthy JS object,
and equality could incorrectly compare carrier identity. Both ordinary emission
and structured emission now use the same null-aware truth operation; fixing only
the ordinary emitter had left the optimized path wrong. Reads and writes through
the carrier retain NullReferenceException behavior.

A subsequent candidate passed the first 48 inputs but still failed independent
actual C# conversion controls. After `conv.u8; conv.i`, the null marker had become
numeric zero; comparing it with an opaque nonzero managed location attempted to
convert that location object to BigInt. The three original inputs and the
SyntaxError observations are retained. The final comparison boundary recognizes
both a null carrier and numeric zero when the other operand is an opaque managed
address. Equality and unsigned ordering relative to zero are then defined
without inventing a physical address. Signed ordering against an opaque nonzero
location raises `KJS.ManagedReferenceOrder`; the independent reviewer executed
three additional C# controls that reach this precise capability rejection.
Those three are not counted as positive CLR equivalence.

The completed positive set consists of six original source inputs, six inputs
for the two proven-zero join/conversion PE variants, nine null-test/read/write
PE observations, twelve inputs for the four original independent PE failures,
fifteen actual C# null-pointer/empty-span controls, six independent unsigned-zero
controls and the final three conversion controls: **57 inputs per output** in
thirteen publications. Every full raw observation matches a fresh execution of
the actual .NET PE. The independent replay verifies each publication before
execution and checks zero active EH frames after every invocation.

Seven unchanged actual PE variants test nonzero, unknown, mixed-join and
unproven-arithmetic values. The owned typed profile rejects all seven with the
expected KJSIL0001 diagnostic and no generated artifact. The original CLR runs
execute those PE bytes, so these results establish a stricter proof boundary,
not CLR-invalid IL. The original inputs are preserved. A disk-full interruption
while writing one decode artifact is retained separately as an I/O failure; it
was not counted as a semantic rejection. The remaining checks resumed in new
output directories.

The reviewed isolated file hashes are:

- runtime: `e28015b53f8f4d0175ec067a5e7c9fa2d29764818ce3e85f93360db564be4125`;
- importer/emitter: `bc97af5ac90aa1b4a29949b3cf10fb953b8fe602079707c2d4fdaf62aea2b58d`;
- memory: `46b02e92a62b19b96ebeae3fc23e4dc59efa2cae807d4a2d73db740f2fc71e25`;
- structurer: `0543c00bad9f6b9455a9113425cd14e014ce3d6ebee2f27da3f346611cbd71bc`.

The local checkpoint hash is
`b202bc8eba4ef929e031948ddfad2b63348437ad1fda9a9bb27ccbdb09d997a1`.
The original-source publication is
`cfb9063db38f5dbc69429c7a5b0a489f8488dc39113e1857a4f79a28bdf82e93`;
the final independent conversion publication is
`7e4e017d00b7336e1feaa23482f4c149d799053491f81bacf8116d52df647bd7`.
Independent review verifies the four-file patch exactly against its shared
baseline and preserves both rounds of failed controls.

General physical-address ordering, arbitrary native-integer/byref conversion,
GC lifetime proof, managed/native varargs and public C03 admission remain
separate obligations. The historical 193-row strata and 24 supplemental-row
strata do not change. The later shared-core combination, its actual reruns and
its remaining scope are recorded in §25.


## 25. Stack comparisons, field context and expression constant timing

**Status: independently reviewed bounded mechanisms, subsequently combined and
executed in the shared experimental compiler.** The final shared checkpoint is
`d3ac68d1` for the ordinary runtime. The 193-row and 24-row classifications do not
change: these observations strengthen existing associations. They do not count
input permutations as additional language features or make the production tasks
complete. Public C03 admission retains its own verifier and execution scope.

### 25.1. Signed stack interpretation and lifted comparisons

Actual source bodies exposed two different representation boundaries. The
original Int128 comparison loads UInt64 fields and performs a signed `clt` after
a source cast that requires no emitted `conv.i8`. CLI i4/i8 comparison interprets
the stack bits according to the selected opcode. Using the current JS signedness
of a Number or BigInt produced wrong results. The shared helper now normalizes
both integral operands to the opcode's signed or unsigned width before comparing.
Single, Double and Half comparisons retain their floating category and unordered
rules.

The original 121 requests contain 100 distinct method/argument bit patterns;
`-1` and UInt64.MaxValue become identical inputs in part of the high/low-word
encoding. They remain 121 requests with the original bytes. A separate six-input
TimeSpan control showed that `ldsflda` called the raw field getter without the
selected type policy, while `ldsfld` used that policy. Typed field-location reads
now consult the same selected policy. This is evidence for those reads, not a
complete port of every native field-storage policy.

Expression factories require an additional distinction. Their typed unsigned
comparisons select unsigned operations, while NotEqual preserves unordered NaN
behavior. The first repair passed the direct stack controls but introduced
27 new differences in an independent 66-input nullable expression control:
fractions were truncated as i4 values and UInt64 nullable comparisons used a
signed interpretation. The baseline had nine existing differences; the candidate
had 36. The corrected evaluator chooses the nullable operand's underlying type,
applies the lifted null rules and retains the IsLifted/IsLiftedToNull/result-Type
observations. An actual 1,800-input matrix covers six primitive types, six
comparison operators, two lift-to-null modes and 25 input pairs. User-defined
lifted operators and other factory families are not inferred from this matrix.
The source authority is the pinned Runtime
[LambdaCompiler.Binary.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Linq.Expressions/src/System/Linq/Expressions/Compiler/LambdaCompiler.Binary.cs).

### 25.2. Field handles carry exact or approximate owner context

The original TimeSpan test body contains captured-field Expression<Action>
construction. It exposed the exact FieldInfo.GetFieldFromHandle and
Expression.Field(Expression, FieldInfo) dependencies. A later actual generic
capture exposed a context error: an unresolved caller type parameter reached a
nongeneric reflection helper. Field `ldtoken` now records the caller's resolved
declaring type and field type. The reflection helper consumes that context.
Twenty ordinary TypeHandle controls additionally check actual declared types,
arrays, pointers, byref-like descriptors and default RuntimeTypeHandle-to-null.
Those twenty observations execute no managed-vararg calling convention.

Independent review then retained seven new field controls. Six failed in the
candidate: three default-handle contexts silently used the original closed
owner, and three boxed-struct constants read a stale snapshot. The default-owner
cases are now positive CLR comparisons, with no capability refusal substituted
for their expected result.

Runtime uses an approximate shared owner for an instance field. For example,
FieldInfo.GetFieldFromHandle(handle, default) can return a field declared on
Box<System.__Canon>, and the substituted T field has type System.__Canon.
Generic value-type arguments retain their definitions and recursively canonicalize
their own arguments. A non-generic Int32 field on the same owner remains Int32.
Static fields retain their exact constructed owner. Explicit owner handles can
rebind compatible shared instance fields; incompatible owners and static-owner
changes retain ArgumentException. GetValue checks the returned declaring type:
a concrete Box<string> is not an instance of Box<System.__Canon>. A null instance
target retains TargetException, and a mismatched nonnull target retains
ArgumentException. Expression.Field construction checks its receiver type as well.
These rules use nominal descriptors without inventing a physical handle value.
Here System.__Canon describes CLR generic sharing; public C03 artifacts retain
their separate meaning and admission rules.

A 72-input actual source matrix checks six argument shapes, three field shapes
and four handle contexts, including GetValue and expression execution after
resolution. The pinned authorities are
[field.h](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/vm/field.h),
[generics.cpp](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/vm/generics.cpp),
[RuntimeType.GetFieldInfo](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/System.Private.CoreLib/src/System/RuntimeType.CoreCLR.cs)
and [FieldAccessor.VerifyTarget](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Reflection/FieldAccessor.cs).
This does not establish every native-handle API, arbitrary metadata-token
interchange or every reflection access/attribute/invocation branch.

### 25.3. Constant construction, compilation and invocation are distinct

Expression.Constant retains the original Value object. Immediately unboxing at
construction loses subsequent changes to that box. Independent actual Int32 and
Double controls demonstrate the default Compile timing: mutate the box before
Compile, compile one delegate, mutate again, compile the same expression again,
then mutate once more. Each compiled primitive delegate retains the value read
for its own compilation. An explicitly object-typed constant preserves the box's
identity.

Custom struct constants use bound objects. For ordinary uncached reads, unboxing
observes the current box when the expression executes. Preserving that identity
repairs the original three Point controls, where an interface method modifies
the box after the getter has been compiled. The implementation also preserves
nested-lambda compilation timing and the selected Compile(true) constant behavior.
A 44-input source set exercises primitive, object, nullable, enum and nested
lambda observations in both modes. The embedding decision follows
[ILGen.TryEmitConstant](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Linq.Expressions/src/System/Linq/Expressions/Compiler/ILGen.cs);
the interpreter observations follow
[InstructionList.EmitLoad](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Linq.Expressions/src/System/Linq/Expressions/Interpreter/InstructionList.cs).

A further independent twelve-input source set found four differences after those
repairs. Runtime BoundConstants counts references by original object identity
and declared type. More than two uses cause an unbox snapshot at each lambda's
invocation entry. Reusing a node still contributes multiple access edges; distinct
nodes referencing the same box/type share the count. The corrected plan therefore
counts edges within each compiled lambda, then caches eligible values at invocation
entry. A nested lambda has its own cache. A directly invoked literal lambda is
inlined into the caller's constant scope. Twenty-four additional inputs place a
box mutation in the invocation argument, distinguishing the outer entry from the
inner entry and checking both compilation modes. All original twelve controls
remain unchanged. The authoritative mechanisms are
[BoundConstants](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Linq.Expressions/src/System/Linq/Expressions/Compiler/BoundConstants.cs)
and [VariableBinder](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Linq.Expressions/src/System/Linq/Expressions/Compiler/VariableBinder.cs).

This remains a bounded library evaluator for admitted expression data. Ordinary
C# method bodies are emitted as static JS. Factory validation, other node families,
loops/EH/provider translation, full exception-message coverage and general
reflection identity retain their own obligations.

### 25.4. Exact evidence and shared composition

The final isolated candidate has fifteen publications:

| Control group | Requests per output | Observation |
| --- | --- | --- |
| Original CLI comparisons and field-location reads | 121 + 6 | Opcode width/signedness and selected static-field policy |
| Unsigned/floating/enum/reference guards | 186 + 144 | Original arithmetic categories and unordered comparisons |
| Independent and Cartesian lifted comparisons | 66 + 1,800 | Underlying type, null rules and factory metadata |
| TypeHandle, field metadata and captured fields | 20 + 29 + 6 | Exact token context, field factory behavior and live capture |
| Original independent field and primitive-timing controls | 7 + 6 | All retained v6 failures repaired |
| Approximate/exact owner matrix | 72 | Instance/static distinction, rebinding and target validation |
| Constant modes | 44 | Box identity and construction/compilation/invocation timing |
| Independent bound-cache and lambda-scope controls | 12 + 24 | Retained v7 failures, edge counting and entry cache scopes |
| **Total** | **2,543** | **2,522 distinct method/argument inputs; two emitted variants** |

The independent reviewer reran actual .NET PEs and both generated variants,
checked every raw observation and zero EH frames after every invocation, verified
fifteen fresh publications and inspected the four-file patch plus nineteen
unchanged core/host files. The isolated checkpoint hash is
`c1578a8e282602191b6aecc6b47a3b5f147c2c45574efeea7f4cb7dce297c9b3`.
The BCL owner's actual 1,729-input TimeSpan source experiment subsequently passed
on that isolated candidate; its own ledger owns the exact source/member/assertion
counts. A first attempt omitted a pre-existing binding file and retained two
unsupported-member failures. Restoring the original binding configuration repaired
that runner error without changing source or expected results. The isolated
TimeSpan publication is not relabeled as a later shared publication. The BCL owner
then performed a separate 1,729-input shared-runtime rerun with full raw equality
and zero frames per invocation, under publication
`c43441bebdbcfc3375a5b47aa8bc95b7bb0b67903d2cd129f27a840d56c35bd0`.
That BCL rerun is outside the 5,679-input combination count below.

The final six-file shared combination preserves the pinned-zero analysis,
null-aware truth/conversion/comparison operations, opcode-width normalization,
field context and expression plan rules. The two overlapping runtime changes
were combined explicitly: the opaque-address/zero branch runs before the integral
comparison body, and both the fieldHandle and null-reference/truth exports remain
present. The importer combines the reviewed field-token context with pinned-clear
facts. Memory and structuring retain the reviewed pinning versions. All other
core and host bytes match the 55-file pre-merge archive.

The new shared run recompiles **3,079 existing baseline requests + 57 pinned
requests + 2,543 comparison/metadata/expression requests = 5,679 requests per
output** in forty-four positive publications. Both emitted variants match the
actual .NET raw observations, including the fields recorded by each fixture and
exception messages when exposed to the harness. Every invocation leaves zero EH
frames. The eight original TypedReference PE controls, seven pinning proof-profile
PE controls and nine C# source negatives retain their exact diagnostics and
produce no JS artifact. The three original signed-address controls separately
return one on CLR and raise KJS.ManagedReferenceOrder on both generated variants;
they are preserved capability refusals and are not positive-equivalence inputs.
All forty-five executable publications pass the final freshness check. The 51
refanyval location occurrences still declare Read and Throw.

Preserved input hashes refer to unchanged C# sources and the pre-existing PE
fixtures imported with --import-pe. Source fixtures are emitted afresh for each
publication; cross-build equality of emitted DLL bytes is not asserted. Within
each publication, the .NET execution and JS generation consume the same emitted
or imported PE. The source/oracle/IR identity gate therefore remains local to
that publication.

The shared file hashes are:

- runtime: `d3ac68d1bfbf374d8a312bb5bac83232969f6798eed04dfaf47b87355e0a3e1f`;
- importer/emitter: `1bbaf5132e22984f1fc1070d369a2e9c41cc612efc9284eb5f103ddd2aaf880a`;
- memory: `46b02e92a62b19b96ebeae3fc23e4dc59efa2cae807d4a2d73db740f2fc71e25`;
- structuring: `0543c00bad9f6b9455a9113425cd14e014ce3d6ebee2f27da3f346611cbd71bc`;
- metadata: `ef21ba430ebb68a43cca43bec6c98a48864dc0a54fe525dcad96d819281e932d`;
- expressions: `60ed40e289a176b6fceb44e884d53687765fc7a7cfd6dec9283f1a2004a55811`.

The shared checkpoint hash is
`d602c55a114b66bbc570ade0e82cfc61829216218ef66e883e390ed8bc9bf189`.
The pre-merge archive manifest is
`ff45d0cfc0a17004e2d2a2960612629d5c0cf6e70affe852b52d818291d8d20e`.
The runner paused once before a new compile at its free-space threshold; no
compile or semantic failure was counted. Lossless archival of untracked historical
AST intermediates released space, and only the two unstarted groups resumed.
Original sources, PEs, observed results and retained review failures were preserved.
These counts are regression requests, not feature counts or independent algorithm
implementations. Managed varargs, full lifetime proof, physical address semantics
and broader C03/expression/reflection admission remain separately tracked.

## 26. Dynamic invocation, inference and authoritative names

R3-L17 is an independently reviewed private increment. Its first 47-input source
set retained 40 differences on the frozen shared runtime. The first repair passed
those inputs, and a further 38-input set found thirteen differences. After those
repairs, the original 47, extended 38 and nine prior dynamic regressions all passed.
The reviewer then introduced 36 independent inputs and retained eighteen new
differences. Every original source, request and failure remains attributable to
its actual candidate; later successes do not make an older publication fresh.

### 26.1. Arguments, inference and member selection

The invocation plan preserves the call-site delegate's parameter types and each
argument's compile-time/runtime-type choice, constant value, name and ref/out
mode. Named arguments are reordered after their source evaluation, and a ref/out
argument retains its actual location and exact element type. Delegate invocation
uses the declared parameter names, including the tested Action/Func signatures.
The selected method's return type and the call-site delegate's result type both
participate in return conversion. C# dynamic method invocation continues through
managed metadata and managed conversion rules.

Generic inference collects exact, lower and upper bounds from the admitted
argument shapes, including arrays and inherited generic interfaces. Variance
controls the direction of those bounds. Applicability, better-member selection
and selected-method constraint validation are distinct stages. A selected generic
overload that fails its constraint must not silently fall back to a less specific
candidate. These stages follow the pinned
[MethodTypeInferrer](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/Microsoft.CSharp/src/Microsoft/CSharp/RuntimeBinder/Semantics/MethodTypeInferrer.cs)
and RuntimeBinder member/conversion mechanisms, with the actually executed
subset identified by the local source and call-site joins.

The independent eighteen failures exposed two specific conversion rules. A
nullable source has the underlying value type's boxing conversions to Object,
ValueType and implemented interfaces; an absent value becomes null. The rule also
applies when a nullable method result returns through an object-valued call site.
The signed-integral preference table runs after identity and one-way implicit
conversion tests, so Byte-to-Int16 versus UInt16 and UInt32-to-Int64 versus UInt64
retain Runtime's selected target. The repaired branches are joined to
[ImplicitConversion](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/Microsoft.CSharp/src/Microsoft/CSharp/RuntimeBinder/Semantics/ImplicitConversion.cs)
and [Better](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/Microsoft.CSharp/src/Microsoft/CSharp/RuntimeBinder/Semantics/Binding/Better.cs).

The binder-only repair then exposed two missing Int32 IComparable calls. A
separate exact dependency supplies Int32.CompareTo(Object), Int32.CompareTo(Int32)
and the corresponding IComparable/IComparable<Int32> slots. It preserves null,
wrong boxed types, signed extrema and source-defined override dispatch. Twenty-seven
additional inputs validate those paths against the actual
[Int32 source rules](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Int32.cs).
The repair does not imply that every primitive comparison interface is complete.

### 26.2. Metadata producer obligations

Type.Name consumes authoritative simpleName metadata. Array, pointer and byref
suffixes derive from their element descriptor; a scoped internal key is not a
reflection display name. The private host emits simpleName on both owned type
records and external headers, alongside abstractness and public parameterless
constructor facts. Every independent metadata producer must supply the same
facts before using this candidate. Merely producing those facts does not complete
new() or unmanaged constraint validation. Independent multi-assembly producers
remain a separately verified adoption step.

The actual upstream test reuse comprises nine Runtime test methods with eleven
executed assertion calls: six methods from the unchanged DelegateInDynamicTests
file, one predefined-name method and two inherited-interface methods. This is a
selected source subset, not execution of the whole Runtime test project or every
original test configuration.

### 26.3. Final private execution and review

| Group | Requests per output | Final route |
| --- | --- | --- |
| Original invocation controls | 47 | Import the exact original emitted PE |
| Extended alias, generic, delegate and cache controls | 38 | Import the exact original emitted PE |
| Prior dynamic regressions | 9 | Import the exact original emitted PE |
| Independent nullable and signed-target controls | 36 | Import the reviewer's unchanged PE and requests |
| Exact Int32 comparison dependency | 27 | Actual new source Emit, then the same PE for CLR and JS |
| **Total** | **157** | **Five publications; ordinary and optimized static output** |

Both variants match the complete recorded .NET observations, with zero EH frames
after every invocation. The reviewer independently reran all 157 requests and
both outputs, checked all five fresh publications, and inspected 48 source/build
files, three pinned Git source files and five selected source bodies/table spans
for the final delta. The prior review separately recorded the 94 passing inputs
and eighteen independent failures. The final candidate checkpoint is
`f9371bad40fbaca0038d24d4f80ecf941caec6612b5886670096af12e0b92b5f`;
the final independent audit is
`008a8f43f2774e8ff5656f1afce326f56f44354bb04d304f71832e8ad05c2d07`.
A failed extended import caused by ENOSPC produced no semantic result; its partial
files were byte-verified in a lossless archive and a new output directory was used
for the successful retry.

This private publication retains its original identity. Its ten-rule cache is a
bounded research implementation. Optional/params expansion, complete accessibility
and hiding rules, remaining dynamic operations including SetIndex, broader
constraints, user-defined/Decimal operators, full DLR cache layers and public C03
dynamic admission remain open. The counts are requests, not new language-feature
rows. Runtime d3ac68d1 identifies the earlier shared checkpoint. The subsequent
composition and fresh affected execution are separately recorded in
[§29](#29-affected-regression-on-the-resumed-combined-core).

## 27. Live primitive byte views and access width

R3-L18 is the root-owned, independently reviewed private memory increment. Actual
String/Marvin source bodies first exposed 102 differences among 124 fixed-seed
inputs: twenty-four wider pointer reads over Char storage used the wrong width,
forty-four inputs lacked the exact byref ReadUnaligned dependency, and thirty-four
Char-to-Byte views were refused. Eighty of 88 additional live-memory inputs also
differed on the shared baseline. Those original sources and requests were retained.

### 27.1. Storage identity, width and aliasing

The repair distinguishes the source storage width from the requested access
width. A Char-array location supplies its original element index and two-byte
physical cells; a UInt32 indirect read consumes four consecutive bytes. A Byte
view over an Int32 scalar retains the scalar location's getter/setter and
owner/path. Each load reads the current affected cells. A partial store rebuilds
only those cells and preserves their other bytes, including raw floating payloads.
Later ordinary array or scalar writes are immediately visible through an existing
view. The view is not a persistent detached copy of the backing storage.

Reference formation does not read storage. The first repair incorrectly loaded a
value while forming an Unsafe.As alias, which rejected valid null and one-past
references. Sixteen independent real C# controls exposed that behavior and a
missing numeric-plus-pointer operand order. The second repair defers access and
handles both legal addition orders. Within one storage owner, address equality,
ordering and subtraction use byte offsets; source pointer subtraction applies
its element-size division afterward. This preserves the existing zero-address
and pinned-clear rules without inventing arbitrary host addresses.

The exact admitted intrinsic is
System.Runtime.CompilerServices.Unsafe.ReadUnaligned<T>(Byte&). Its adapter
performs the typed unaligned load required by the pinned
[Unsafe declaration](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Runtime/CompilerServices/Unsafe.cs).
The source/body join and actual calls are retained: eighteen UInt16 and 596 UInt32
calls per variant in the original 124-input set. This is an intrinsic boundary;
the placeholder C# declaration is not claimed as the executed algorithm, and the
void-pointer overload is not admitted by that one-key binding.

### 27.2. Evidence, independent review and limits

| Group | Requests per output | Preserved observation |
| --- | --- | --- |
| Original fixed-seed String/Marvin source callers | 124 | Original 102 differences repaired |
| Additional live alias, width, unaligned and floating-bit controls | 88 | Original eighty differences repaired |
| Independent null/one-past/right-add controls | 16 | All sixteen first-candidate differences retained and repaired |
| Existing memory, span and pinning regressions | 131 | Exact original PEs imported |
| **Total** | **359** | **Nineteen publications; two static outputs** |

The owner reran all 359 requests on actual .NET and both outputs with full raw
record equality and zero frames after every invocation. The reviewer independently
executed the first candidate's 124 + 88 inputs and both versions of the sixteen
new controls. For the final candidate, that reviewer checked all 359 raw result
and frame records per output, all nineteen live publication gates, the exact
two-file patch, sixteen unchanged core files and the unchanged host. That record
review is kept distinct from reexecution of the whole final batch.

The isolated checkpoint hash is
`0b43aef84f1eb66bfc926dadc7cf09e96df90116589f178a89e6bc6023c037b2`;
the independent audit is
`68618496f9576ba72c79bfcf3a64d44a4c7a864c95ff8d91cd5abc645f1b2918`.
All final publications import the exact preceding emitted PE; nineteen publications
are not described as nineteen new Roslyn compilations. The scope is Linux x64
little-endian owned primitive storage. General aggregate/reference-containing
layouts, explicit unions, noncanonical Boolean storage bytes, arbitrary physical
addresses and production allocation/performance costs remain separate obligations.
Default structure hashing, dynamic invocation and floating comparer repairs retain
their own candidates. No shared runtime or provider is changed by this private
review; composition requires fresh evidence for the resulting dependencies.

## 28. Primitive and default value hashing, layout discovery and scoped composition

R3-L19 resumes the existing private hash candidates. The retained v2b candidate
already passed its original primitive, value-copy, slot and mixer controls. New
layout/cache observations then exposed eighteen differences; the interrupted v2c
repair had already brought those eighteen complete records into agreement. The
resume executes the 39 additional prepared controls and the affected regressions.
It preserves each original PE and request set. No test body or expected result is
replaced to obtain a pass.

### 28.1. Exact hash and slot rules

The authority is Runtime `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`:
[ValueType.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/System.Private.CoreLib/src/System/ValueType.cs),
[comutilnative.cpp](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/vm/comutilnative.cpp),
[methodtablebuilder.cpp](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/vm/methodtablebuilder.cpp)
and [HashCode.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/HashCode.cs).
The source audit binds complete source bytes and selected bodies for
CanCompareBitsOrUseFastGetHashCode, GetHashCodeStrategy, the QCall entry, the
field-layout builder and the HashCode mixer. Primitive GetHashCode bodies supply
their own exact rules, including Char's repeated word, signed small integers,
64-bit word folding and floating zero/NaN normalization without changing storage.

Resolve a real generated override before the builtin fallback. Both Equals and
GetHashCode override facts identify the virtual Object base slot and exact
signature. A same-named `new` method, a generic method or another overload does
not override that slot. The eight hiding inputs retain their original v2 failure
and repaired observations. Nullable absent values hash to zero; a present value's
direct/constrained call preserves its underlying field location, including a
mutating user override. Boxing for a nested value-field strategy instead creates
a copy, while a reference field retains the referenced object's identity.

The closed layout row carries size, actual field offsets and sizes, ordered field
identities, field categories, reference containment, overlap, InlineArray,
Equals/GetHashCode virtual-override facts and the selected hash method identity.
It also separates `declaredFieldSize` from `declaredStorageSize`. In the pinned
MethodTableBuilder, an ordinary nested value field contributes **one** to the
hash-related declared-field sum (`dwLog2FieldSize = 0`), even when its actual
storage is larger. Primitive/enum/pointer/reference fields contribute their
selected scalar or pointer width. Thus an outer layout may be physically packed
but still fail this runtime's tight-packing test. Replacing the declared sum with
`sum(sizeof(field))` caused the retained nested-layout differences. This is a
named Linux x64 runtime-profile fact, not a universal native ABI formula.

Fast hashing requires no references, no packing/overlap rejection, no actual
InlineArray and no real Equals/GetHashCode override; nested fields must also be
fast and Single/Double fields disqualify that path. Otherwise inspect instance
fields in the native metadata order. Skip null reference fields. Select the first
nonnull reference, Single/Double hash, scalar bytes, fast nested bytes or boxed
nested override. Recursing into a nonfast nested value commits to that field:
a nested `None` result does not resume at a later outer field.

HashCode starts with the nominal type token and follows the pinned accumulator:
four UInt32 lanes, queued words, 16-byte rounds, remaining 4-byte words, then
individual remaining bytes added as integers. Rotations, multiplication and sums
wrap at 32 bits. Runtime entropy and canonical type tokens replace process-native
addresses; they are not fabricated pointers. Independent CLR/JS raw default hash
numbers are not compared. Tests compare hash relationships, exact call effects
and copy behavior; the explicit-seed mixer controls compare exact Int32 results.

### 28.2. InlineArray cache and equality timing

The public comparison/hash gate first observes the cached checked flag. On a cold
actual InlineArray it throws NotSupportedException before populating that cache.
The internal recursive fast-path probe can instead cache `false` for the same
type without throwing. A later public request then observes the cached result.
Keep these two entries distinct; neither unconditional rejection nor unconditional
acceptance reproduces the pinned behavior.

Default ValueType.Equals goes through the same public gate before fieldwise
virtual comparisons. Field values are read through the ordinary storage helpers
and value fields are boxed as copies. A direct instance Equals on a shared boxed
InlineArray must reach that body; static Object.Equals may return immediately
when its two object arguments are identical. The retained controls exercise cold
failure, nested Equals failure, hash warming, later Equals, deep wrappers and
same-box static versus instance calls. Failed cold calls do not install a fake
successful cache result.

Reproduce the supplement in the recorded request order within one fresh runtime
per emitted variant. Use `n = -1, 0, 7`, in that order. Direct and generic wrapper
tests use size selectors 1, 2, 4, 8, each with those three n values. Their nested
fields are respectively Byte, Int16, Int32 and Int64; a Pack=1 outer has that
value field followed by a Byte tail. Copy the outer, change tail 3 to 4 and return
`[Hash(a)==Hash(b), Hash(a)==((object)a).GetHashCode()]` as 0/1. The recorded pair
is `[0,1]` for size one and `[1,1]` for sizes two/four/eight. The reference variant
uses null/present Counter selectors 0/1 and the same n sequence; Counter increments
Calls and returns its Code. Compare the call count as well as hash relationships.

The following source shape fixes the same-box cache control without a handwritten
runtime model. Give the other cold/warm controls separate InlineArray definitions
so one control's cache does not initialize another's type accidentally:

```csharp
[InlineArray(2)] public struct Self { private int First; }
public struct SelfOuter { public Self First; public int Tail; }
static int Status<T>(T value)
{
    try { value!.GetHashCode(); return 0; }
    catch (NotSupportedException) { return 1; }
}
static int SelfEqual(object value)
{
    try { return value.Equals(value) ? 2 : 0; }
    catch (NotSupportedException) { return -1; }
}
public static int[] SelfInstanceAndStatic(int n)
{
    Self x = default; x[0] = n; x[1] = n + 1;
    object box = x;
    int shared = object.Equals(box, box) ? 1 : 0;
    int before = SelfEqual(box);
    int warm = Status(new SelfOuter { First = x, Tail = n });
    return [shared, before, warm, SelfEqual(box)];
}
```

For the first request the recorded array is `[1,-1,0,2]`; later requests in the
same runtime observe `[1,2,0,2]`. Reordering requests or recreating the runtime
changes the cold/warm premise and requires its own native control. The supplement's
caught deep-Equals failure returns `[1,-1,1]`, while hashing a wrapper before
comparing unequal first inline elements returns `[0,0,0]`. The first eighteen
controls deliberately retain two uncaught Equals-failure methods; all three n
values of each produce the six expected exception records in the table below.

### 28.3. Actual private execution and independent review

| Corpus | Inputs per emitted variant | Observed result |
| --- | ---: | --- |
| Original primitives | 129 | Complete .NET records agree |
| Guard, Nullable and copy controls | 63 | Complete records agree |
| Default value fields and layout | 49 | Complete records agree |
| Hidden versus virtual hash methods | 8 | Complete records agree |
| Hash overload controls | 4 | Complete records agree |
| First layout/cache supplement, six entry methods | 18 | Twelve result records and six expected NotSupportedException records agree |
| Further layout/cache supplement, six entry methods | 39 | All 39 result records agree; the unchanged v2b route differs on 34 |
| Nine extracted HashCode bodies compiled to static JS | 1,080 | Exact seeded mixer outputs agree |
| Same mixer PE with only its test seam bound to the port | 1,080 | Exact seeded mixer outputs agree; this route does not execute the source mixer body |

Every invocation leaves zero active EH frames. The two mixer routes use the same
1,080 inputs and are not 2,160 independent algorithms. The 253 original controls
are necessary regression inputs, not new feature rows. The first supplement's
six exceptions are expected records, not successful returned values.

Independent review reexecuted eighteen plus 39 controls, 49 default-value inputs
and eight hiding inputs: 114 requests per variant, comprising 108 result records
and six expected exception records. It also reproduced the old eighteen and
34-of-39 differences, freshly reimported both supplement PEs, compared their
layout/discovery/type/method records with the retained publications, and checked
seven pinned source files and thirteen selected source spans. The independent
review identity is
`301853a33324f24648fc7bc6a6e92ef3a20de46434e7b9291d81467ca4f211b6`.
The v2c private runtime, value-hash helper and ordinary host source hashes are
`2d216c54b679badfe5d4723e37ef4492931dfa4ead3dc82c2657b41af3c2eedf`,
`dcda97684ffb409727fab074913addd82375a648bc040bc4b425f6ad66ef7422`
and `f3a434d206f41504d1977ad16a339980894d9f9f8bc777b6489c514efcdef7f2`.
This private delta keeps its original identity; the subsequent reviewed shared
combination and affected regression are in
[§29](#29-affected-regression-on-the-resumed-combined-core).

### 28.4. Closed MethodSpec discovery across selected assemblies

The metadata producer reads method bodies, local signatures, member/type operands
and generic substitutions without invoking user methods, constructors or hash
implementations. A closed layout can appear only inside an instantiated generic
method body: scanning definitions, public signatures or explicit typeof operands
alone misses it. Seed a work queue with referenced closed owned MethodBase
contexts; resolve each body's metadata under its declaring-type and method
arguments, collect the resulting types and enqueue newly discovered contexts.
Keep executable method bodies as the existing generic IR; this pass specializes
metadata discovery, not executable methods.

The ordinary host processes its own assembly. A scoped host must use the complete
explicitly selected owned-assembly set for both queue seeding and successor
admission. Leaving either check restricted to the currently decoded assembly
misses App -> B.Relations<A.Value> -> B.Envelope<A.Value>. A new actual three-PE
control preserves that old producer: fifteen of eighteen requests raise
KJS.ValueHashLayout. The corrected producer discovers the four closed Envelope
layouts and all eighteen requests match .NET in both emitted variants. The
three entry methods cover 1/4/8-byte nested values, reference-field hash effects,
boxed versus unboxed relations and same-named value types from two assemblies.
Both relevant module initializers execute through their scoped dependencies.

The scoped controls run `n = 0, -1, 37` for each selector. StructRelations uses
size selectors 1/4/8 and returns `[hashEqual, boxedHashEqual, valueEqual, B.Init]`:
the recorded arrays are `[0,1,0,53]` for size one and `[1,1,0,53]` for sizes
four/eight. ReferenceRelations uses null/present selectors 0/1 and appends the
Counter call count and A.Init: `[1,1,0,53,0,41]` or `[1,1,0,53,4,41]`.
SameName compares an Int32-field struct from A with an Int64-field struct of the
same namespace/name from B; `[crossEquals, ABoxHashEqual, BBoxHashEqual, sameType]`
is `[0,1,1,0]`. These observations establish the stated equality/side-effect
relations; they do not assert cross-process raw hash values.

At this checkpoint, repeated identical closed contexts terminate through a visited set. A recursively
expanding context, such as a repeat of the same method definition with a strictly
containing type argument, is recorded as deferred instead of allowing unbounded
metadata expansion. This is an unfinished runtime generic-layout dictionary
requirement, not a CLR-invalidity or JavaScript-platform prohibition. The bounded
success above does not erase that remaining case. Section 30 records the later
counterexamples to this containment heuristic, the repaired finite discovery and
the independently tested runtime factory for a stated Sequential profile.

### 28.5. Producer composition and table admission

Compose the v2c ordinary producer with the authoritative simpleName, abstractness
and public parameterless-constructor facts in both owned and external-header
records. The existing scoped adapter then has eleven exact source splice points,
each required to match once. Correct its stale type-record anchor so that every
owned definition retains its scoped moduleInitializer association. The separate
two discovery checks described above extend only to selected owned assemblies.
Type.Name uses the previously reviewed metadata consumer, not string parsing of
an assembly-prefixed key.

The changed host reimports the three unchanged Facts PEs. Five original
initializer/Type.Name inputs match .NET in both variants, including the two
initialization values. Independent raw-PE enumeration and reflection compare all
nineteen owned definitions and 546 header occurrences (197 unique headers).
The three new Layout PEs independently compare twelve owned definitions and
538 header occurrences (180 unique headers). Each group rejects seven deleted
or changed fact/type controls. These are metadata-fact observations, not complete
new() constraint validation; external-header unique counts across groups overlap.

Union every supplied module's valueLayouts by scoped closed type identity. An
identical duplicate row is admitted once; conflicting size, reference containment,
Equals override or hash override rejects. Missing required tables and duplicate
assembly identities also reject. Across all six real decoded modules, 36 layout
occurrences produce nineteen distinct rows; six explicit mutations/rejections
validate admission. Actual generated code execution is the separate five-input
Facts and eighteen-input Layout experiment, not the synthetic mutation controls.

The scoped producer source hash is
`5fc5bcddb0077f71b822d9cb9832f6aaa332d55d798d1a642efa5b1150d4070f`.
Its repeatable build is: compile the corrected host from the exact ordinary source
and recorded splice rules; import each selected PE with the same complete assembly
selection; union definitions, methods, headers and required layouts; import the
union into typed IR; emit ordinary and linked optimized JS; execute the declared
entry methods in that JS and in the same native PE graph. All dependency hashes
are checked before and after execution. Independent scoped review rebuilt both
hosts and all three new Layout PEs, performed nine imports, reran the native and
both JS routes, reproduced the fifteen old failures, reran all metadata and union
controls, and verified all 147 sealed files unchanged. It reconstructed the two
fact additions, eleven scoped splices and two owned-discovery substitutions to
the exact candidate bytes. Its identity is
`35847fee225c45bc40e0ea29fa54adae120b3a5f996cf426dafda8310e6b6860`.
This is distinct from ordinary v2c review and does not refresh a shared runtime.

Public C03 schema admission, unbounded runtime generic layout construction,
physical address hashing and arbitrary external hash providers remain separate.
No product code, temporary source, emitted JavaScript or raw observations are
part of the documentation delivery.
## 29. Affected regression on the resumed combined core

The separately reviewed dynamic, live-memory and primitive-hash deltas now form
one explicit experimental compiler candidate. This is a fresh composition from
the checkpoint-seven baseline, preserving the old baseline and all private
publications. The ordinary producer also includes the independently reviewed
simple-name, abstract/public-constructor facts and v2c closed-layout discovery.
The selected-owned scoped producer remains a distinct host for actual multi-PE
inputs; a single-PE import does not gain artificial scoped identities.

Composition preserves both additions at the shared builtin-call dispatch point:
the exact Int32.CompareTo branch closes before the primitive GetHashCode branch.
Neither branch falls through into the other or discards the existing fallback.
Lowering transports the produced value-layout table into the runtime manifest;
the runtime's memory-view API and dynamic metadata/inference API retain their
reviewed signatures. Provider composition separately carries the two typed NaN
comparer changes and the exact HashSet comparer-constructor registration. That
constructor belongs to the linear-set provider, not the general BCL dispatcher.

The frozen runtime SHA is
`807bf36232d0f55131340a227221565d50ac5bf62c174f6f94f6269802421201`.
The ordinary producer source is
`91e41dcee0bfe077980988fff3b4be45e16e282c921507e23e58c11cfd26d3c6`,
and the actually executed host DLL is
`30349cbb97111baadd56d42a694ae016504764dd3a3a6b713587b02042b4fd42`.
These are local research identities, not a new public ABI or product release.

| Fresh publication group | Publications | Requests executed per JS variant | Comparison and scope |
|---|---:|---:|---|
| Previous composed language baseline | 44 | 5,679 | Same original PEs; complete .NET records, including messages, console output and controlled async completion; zero per-case frame residues |
| Primitive hash and dynamic affected sets | 14 | 2,627 | Hash 253 + 18 + 39; the same 1,080 mixer inputs through original generated bodies and the helper seam separately; dynamic 157 |
| Missing live-memory regression sets | 5 | 241 | Live views 88, String/Marvin 124, original memory 9, original memory edges 4 and independent controls 16; every top-level record is a result |
| Total request executions | **63** | **8,547** | Zero complete-record differences in both outputs; request executions are not feature counts or distinct semantic combinations |

The 61 Span and 57 pinning requests already occur in the 44-publication group;
they are not counted again in the 241-request supplement. The 1,080 mixer inputs
intentionally execute twice and retain separate generated/binding traces. The
eighteen layout/cache requests contain twelve result records and six expected
NotSupportedException records; agreement on those expected exceptions is not
described as eighteen successful return values.

All 63 publication gates were actually executed against the current compiler,
source/PE, binding, provider and output hashes. The initial baseline-array attempt
lacked a required BCL dependency path and was not admitted. An initial narrow
runner also omitted MakeRefTest01 console capture; the existing strict
console/async-aware runner was restored and the unchanged inputs were rerun.
Neither setup correction changed an oracle or constituted a compiler repair.

The original negative corpus is also re-executed: eight TypedReference PE
admission controls, seven pinning proof-profile PE controls and nine C# source
controls retain their original exit categories and exact diagnostic expectations.
None produces generated JS. The seven pinning controls are valid under the
original CLR but outside the declared finite proof profile; their rejection does
not establish invalid CLI or a universal platform restriction. Three previously
recorded signed-address capability controls remain outside positive equivalence.

The integration-owner record/current-gate audit for the 44-group corpus is
`943f8f0731d2e64fc427477c54d4ee7c40031af30f1d2a2643c79a1ffdd46ccf`;
the hash/dynamic checkpoint is
`d2e7f1b229035b343ef8935caf19f089509614c2a3672b94a24e990d7c9a467b`;
the memory/admission checkpoint is
`33b0a1eea231f3794501473e332e505864c55ecf624d9ae40f5309eb1b0f2608`.
The first is a verification of the owner's real executions and current seals,
not an independently executed second copy of all 5,679 requests. The private
semantic reviews in §§26–28 keep their separate review identities.

Independent composition review
`81bdbbbeb0f4a518fd550a7c4868bc8e2bbeb1d378f1bbd0334c9acc722313a5`
reconstructs the runtime merge exactly from the three reviewed deltas, confirms
the five other changed core files and thirteen unchanged baseline files, and
rebuilds the ordinary host to the same DLL bytes. It independently checks all
44 baseline record sets and actually runs their current full publication gates.
Separately, four fresh imports exercise 47 original inputs through native .NET
and both generated variants, including Int32.CompareTo, primitive hashes, console
capture and field metadata. Invocation traces confirm both formerly conflicting
builtin branches. The reviewer also verifies the two NaN provider files and the
exact HashSet constructor binding. This bounded review does not claim a second
semantic execution of all 8,547 requests.

Reproduction imports the exact retained PE into an empty destination, preserves
the original request sequence and relocates binding manifests plus their actual
transitive provider imports to the frozen combination. Reusing a manifest while
silently loading the old runtime is insufficient. Execute the native oracle and
ordinary/optimized outputs, compare every recorded field and per-request frame
count, then recheck complete publication identity. Downstream BCL and Full Stack
publications have their own fresh integration gates. This finite combination
does not close all C03 families, general dynamic semantics, recursive expanding
generic layouts or the complete language/BCL research register.

## 30. Physical size, finite discovery and on-demand closed layouts

R3-L20 continues the exact input and source boundaries of §28–29. It found three
distinct issues: physical size was approximated by a field sum; the discovery
guard confused finite substitutions with growth and recorded deferred contexts as
visited; genuinely new runtime instantiations had no layout construction path.
Independent review then exposed inherited JavaScript property lookups and invalid
FieldDef token acceptance. Each earlier candidate, original PE, complete result
and observed failure remains retained. The final mechanism is specified in
[implementation §20](language-implementation.md#20-physical-size-and-on-demand-closed-generic-layouts).

### 30.1. Actual physical storage and the prototype-name counterexample

The sixteen original C# entries exercise fifteen scalar widths; nested generic
values; Pack=1/2 versus default packing; explicit offset/Size; empty/static-only
and mixed-static values; InlineArray; Nullable; enums; reference slots; a value
containing a reference; a generic sizeof call; pointer stride; hash-before-size;
size-before-hash; cold InlineArray behavior; and a type-initializer sentinel.
They return 59 scalar components, not 59 requests. Native and both generated
variants agree after the physical-size repair; the former field-sum runtime
differs on fifteen of the sixteen requests.

Representative physical sizes are Wrap<Int32>=8, Wrap<Wrap<Int32>>=12 and
Pack=1 Pair<Int32,Wrap<Int32>>=13. Their hash declared sums are respectively
5, 2 and 6. The explicit overlay with Size=24 occupies 24 bytes although its
declared field widths sum to thirteen. The tested unannotated empty value occupies one byte. The
InlineArray with three Wrap<Int32> elements occupies 24 bytes. These facts do not
authorize substituting physical size for the hash-specific contribution sum.

Independent review of the first repair found that a normal JavaScript object
lookup could return an inherited property for a legitimate managed type name.
The added real C# fixture defines three global structs:

| Global type | Instance fields in order | Native size | Pack=1 byte/T/byte wrapper size | Two-element pointer stride | Array element observed through AddByteOffset |
| --- | --- | ---: | ---: | ---: | ---: |
| toString | Byte Head, Int32 Value | 8 | 10 | 16 | 73 |
| constructor | Int64 Value, Byte Tail | 16 | 18 | 32 | 7919 |
| __proto__ | Int16 Value, Byte Tail | 4 | 6 | 8 | 311 |

Each row supplies four entries: Unsafe.SizeOf<T>, sizeof(wrapper), a structured
array byte-offset access and pointer addition followed by byte subtraction.
The same twelve-request PE produces nine differences with the first candidate.
Changing only the sizeof lookup to Map leaves three array failures: memory.spec
also reads inherited properties and selects the primitive DataView path for a
struct. Changing both exact-key tables gives twelve matching records. Table
contents are unchanged: fifteen size entries and fourteen memory specifications.
The 9 → 3 → 0 sequence is independently executed in both JS variants.

The accepted physical-v2 checkpoint is
`71d8a4303f0c4cd8a6b29380d40be19ff99fccae1c95cc8fc7266f394ecc889f`;
its independent review is
`64ea6eb26af4303e156a0288fe341c909396bce488bcfde0791c628f9fcbddab`.
That reviewer actually repeats the new twelve, the original sixteen and six
transport negatives in both variants, imports both small PEs afresh and rebuilds
the four positive/twelve negative outputs byte-for-byte. Its audit of the 359
older memory inputs is a record/identity audit, not another execution. The first
candidate's must-fix review
`c9f5477fb38f6aa1a9d3d126bc1776627994b37a904143c982cd98afb31e586f`
remains unchanged. Physical-v2 alone accepts neither runtime generic construction
nor a new full compiler publication gate.

### 30.2. Reconstructing the preserved generic inputs

Use Sequential Wrap<T> with fields T Value and Byte Tag, and a Pack=1
Pair<T,U,TTag> with T First, U Second and Byte Tail. TTag distinguishes nominal
type/cache contexts without an instance field. Observe two default Pair values
whose tails are n and n+1, returning hash equality, value equality, unboxed/boxed
hash agreement and sizeof(Pair). Compare complete arrays; raw process-specific
hash values are not normalized or compared across processes.

| Original entry family | Type transformation on recursion |
| --- | --- |
| Repeat | Same T,U context |
| Swap | T,U → U,T |
| Constant | T → Wrap<Int32> |
| Rotate | T,U,V → U,V,T |
| Reset | ResetA<T> → ResetB<Wrap<T>> → ResetA<Wrap<Int32>> |
| Holder | Holder<T>.Swap<U> → Holder<U>.Swap<T> |
| Grow | T → Wrap<T> |
| GrowMutual | Alternating GrowA/GrowB with another Wrap<T> |

Execute each family at depths 0/1/2/3 with n=7: 32 requests. Compile one PE and
an equivalent Types/Methods/App three-PE closure. Keep both forms throughout.
The 23-request supplement executes Shift, Mixed, NoLayout, RefSwap and Anchored
at those same four depths, followed by AnchorOne/Two/Six at depth zero. Shift
substitutes (Wrap<U>,Int32); Mixed alternates (Wrap<U>,Int32) and (Int32,T), so
the composed path matters. NoLayout grows a generic family but returns n+37
without demanding a value layout. RefSwap alternates the two reference/value
arguments of RefPair; Anchored grows Wrap<T>, while the three explicit anchors
make one, two and six closed Wrap levels visible in metadata.

Four additional requests are ARecursive at depths 0/1/2 and ZFinite at zero,
again n=7. The latter reaches the same closed context along an independent finite
call chain after a growing path deferred it. This exposed the premature visited
entry. The successful-context-only processed set repairs that actual failure.

The formal-variable representation follows the direct/nested dependency and
expanding-cycle distinction in pinned
[RecursionGraph](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/vm/generics.cpp).
Its native parent/interface rejection policy is not transplanted onto legal
method recursion. No arbitrary unrolling depth is used, and the producer does
not claim a maximal finite prefix of every mixed expanding graph.

| Group, per PE shape and JS variant | Inputs | Preserved old host/runtime | Finite-v2 host plus physical size | Final on-demand path |
| --- | ---: | --- | --- | --- |
| Original recursion | 32 | 11 missing layouts, 17 returned size differences | 27 matching, 5 missing layouts | 32 matching |
| Supplement | 23 | 8 missing layouts, 7 returned size differences | 20 matching, 3 missing layouts | 23 matching |
| Alternative finite path | 4 | 3 missing layouts | 3 matching, 1 missing layout | 4 matching |

The nine remaining requests before the factory are Grow-1/2/3,
GrowMutual-2/3, Mixed-2/3, Anchored-3 and ARecursive-2. All succeed natively.
Finite-v2 changes only layout/discovery fields in the twelve imported modules;
261 existing layout occurrences remain unchanged. The checkpoint is
`d54c82611eec4bb7c0ac19f0eed2c70b055864c4484fe161c44d359b00974a6c`;
independent review is
`965341d92228982a92cf47d291b03b6b7fc803921dcf1e7fe421d27d51cf63c5`.
That reviewer independently rebuilds both hosts with identical DLL bytes and
imports all twelve modules with identical decoded JSON. Its actual forty selected
native/eighty JS executions use the old runtime and deliberately reproduce its
size/missing-layout residuals. The full 59 and prior 129 are separately complete
record audits in that review; they are not relabeled as forty passing cases.

### 30.3. Templates, independently measured alignment and runtime controls

The producer preserves all exact native layout rows and adds open owned templates
and separate closed alignment facts. Its Pack=64 byte-prefix/T probe never calls
a user constructor or hash. Twenty-four fixture types have a second native C#
sizeof/address-difference oracle in both PE forms, giving 48 observations.

| Fixture type | Native size | Native field alignment | Native probe wrapper size |
| --- | ---: | ---: | ---: |
| Boolean | 1 | 1 | 2 |
| Empty struct | 1 | 1 | 2 |
| Pack=1 Byte/Int64 | 9 | 1 | 10 |
| Explicit Size=13 with Int64 at zero and Byte at eight | 13 | 8 | 24 |
| Sequential Size=5 with Int32/Byte | 5 | 4 | 12 |
| Sequential Size=7 with Int32 | 7 | 4 | 12 |
| Three-element Int32 InlineArray | 12 | 4 | 16 |
| Outer<Byte>.Inner<Int64> | 16 | 8 | 24 |

The remaining probe indices cover Byte, Char, Int32, Int64, native Int, Double,
byte/long enums, explicit Pack=1 Size=3, ordinary/packed wrappers, generic Size=5/7,
generic InlineArray, phantom generic and a true override. The scoped proof joins
twelve templates and 59 exact layout/alignment keys from 75 alignment occurrences.

The 42 runtime requests execute fourteen families at depths 0/1/2 with n=7:
Size5, Size7, Pack1, Bool, Enum, Inline, Empty, Nested, GenericSize5, GenericSize7,
GenericInline, Override, Hidden and PackedOuter. Recursion wraps T in Envelope<T>
(T Value followed by Byte Tail), except PackedOuter's Pack=1 wrapper. GenericSize5
uses Size=5 with T plus Byte; GenericSize7 uses Size=7 with one T field. Compare
two tail values using the same four-field observation as above. GenericSize7 and
true override compare the same default value to itself. The true override returns
113 and type-tests Equals; Hidden declares new methods returning 223 and false.
Its typed versus boxed calls expose the actual Object slot separately.

GenericInline calls hash twice and Equals twice, recording each expected
NotSupportedException before returning physical size. At depth two its array is
[1,1,1,1,36]. Hidden at depth two returns [223,0,1,1,12]. The ordinary Inline
family also exercises nesting an existing InlineArray in another value, retaining
the public/internal hash-cache distinction. The producer-only baseline has
fourteen matching depth-zero requests, 26 KJS.ValueHashLayout and two
KJS.PhysicalLayout records per PE shape/output. The latter are Override-1/2:
their actual override body ran before sizeof demanded the missing layout.
The final factory matches all 42 complete native records in both shapes/outputs.

The deeper supplement reuses the original PEs. Grow, GrowMutual, Mixed, Anchored
and ARecursive each run (depth,n)=(4,7),(9,7),(17,7),(4,-19), twenty requests
per PE shape. The last call reuses a previously constructed type with different
data. All records agree; no fixed list of seventeen specializations is installed.

The producer checkpoint is
`499e24c32a90070411d716d471c93211e2a63b4d72b4e67a9ce980d30699c805`.
Independent review found that its original join accepted nil RID and 2^32-wrapped
FieldDef tokens. The accepted join is the separate v2 checkpoint
`4e86c299ea750da283f53be57904255172ae601a04593664b34d65e70aff8036`,
helper `b1c9cb5cad5a0e1e69bcae4f6256dc393d51974a66547cb40572e2bbb7136ad7`.
The combined producer review is
`cb2ee04691224eb6b6aaf8266a8350ecb0f7a6e318bfb8cef23af5b6b14bee33`:
two independent identical host builds, eight fresh PE imports, 130 native behavior
and 48 native alignment requests, two extra native Auto-layout observations,
actual 42-request before-factory execution in both shapes/outputs, nineteen
refusals, eight positive merge groups and sixteen byte-identical re-emissions.
The original join's two failures remain failures. The extra Auto observations do
not establish an Auto template factory.

### 30.4. Independent factory geometry and rejection boundaries

An independently written and compiled native probe resolves the actual derived
closed keys within each exact PE closure. It measures sizeof, every instance
field's offset/size and Pack=64 field alignment, and independently reconstructs
the hash flags/contribution sum. Across eight PE closures it checks 184 distinct
(PE closure, closed key) rows and 398 field observations, corresponding to 186 ordinary-output occurrences
across fourteen groups; optimized rows are equal by key. There are zero physical
or flag differences. The native verification results are never inserted into the
JS layout table.

The first factory still accepted token 0x04000000 for the first field. Both JS
variants actually ran the affected Grow request twice and cached the derived row.
The original factory checkpoint
`480bb7c1bec5e40ce38dd74ca00579e9998c2f74821fbb5bd25fc02e8b8f3705`
is retained with this must-fix; valid-input observations are not erased. The final
factory requires a safe integer in 0x04000001..0x04ffffff plus strict order.
Its placement and hash algorithms are otherwise unchanged.

The final transport matrix contains 23 refusal controls and three positive
controls per PE shape/JS variant, each invoked twice. Refusals cover absent
templates/alignment, invalid alignment/Pack/Size, missing/reordered/mismatched
fields and types, invalid/nil/wrapped tokens, virtual-slot and arity/InlineArray
inconsistency, unsupported Auto/Explicit/byref-like templates, physical overflow
and invalid exact size. Positive controls establish exact-row precedence over an
unusable template, derivation of a removed known closed row and equivalent
duplicate-template admission. These are transport mutations, not 26 C# features.

The invalid exact-size control evaluates hash before sizeof in its unchanged C#
caller. The fast-byte reader therefore first rejects KJS.ValueHashLayout; a
separate direct sizeof check rejects KJS.PhysicalLayout. An initial harness that
expected the latter first was corrected with both observations retained. No
native expectation or caller was changed to hide a semantic difference.

The independent reviewer also runs eight isolated cache/token programs, twenty
calls across both JS variants. Invalid/nil tokens repeatedly reject; a completed
child remains usable after its parent's failure; repairing that parent's metadata
allows a later retry; mutating a returned snapshot cannot change cached rows;
and an exact row wins over a damaged template. Four additional closed empty
Phantom types, two in each PE shape, have native size/alignment one and no fields.
Eight direct sizeof observations in ordinary JS match. Their C#-emitted metadata
ClassSize is one: these are separate controls, not four more rows in the 184
geometry count or an artificial ClassSize=0 IL experiment.

### 30.5. Final composition and limits

The final private composition reruns the 59 preserved, twenty deeper and 42 new
requests in both PE shapes and both JS variants. It also freshly imports and
executes the 28 physical/name controls and the 129 prior hash/cache/scoped
requests. The latter contain 123 results and six expected exceptions. All full
records agree, with zero per-call remaining EH frames.

The 359 older memory requests run again against fresh same-PE native controls and
their retained static JS with exactly one runtime import rebound in memory.
Original/executed source hashes and the inverse single replacement are recorded.
This is actual execution, but not a new PE import, emission or publication gate.
A separate full compile of the three new layout source files produces a new PE,
typed IR, AST, maps and ordinary/optimized JS; its 42 requests pass strict complete-
record and before/after publication checks. The repeated 42 and the repeated PE
shapes are execution routes, not additional semantic features.

The final owner checkpoint is
`b2400d15b3f927a2e5c9d2da2de5fac423afa222e154db43005416748f720aa4`;
the full-source publication provenance is
`33e56ce825d62b88473e789b4dc3a3dc12bf8b315641c70ef098df375135e8ca`.
Independent review
`5583dd777c68248bf59c210a9dabf7e254c57141d334c88cdf7766d01c8bfa98`
accepts that stated profile. It actually reruns all 242 native and 484 JS behavior
requests from the 59/20/42 groups, executes the independent native geometry and
cache/empty controls, and verifies 818 owner files, seventeen symlinks and 339
referenced-file identities (167 external and 172 candidate-local files). Its
checks of the owner's 28/129/359 regressions, 26-control
matrix and full-source 42-input publication are record/identity audits, not a
second execution or full compilation. The publication identity gate itself is
independently rerun. Prior physical/producer reviews retain their separate scopes.

The original audit field named externalFilesVerified counted all 339 absolute
referenced paths. Read-only count clarification
`bc94bc3782fe32c510fab4658a687046582e6402ff20158cadb5cc999aa73c79`
rechecks each hash and partitions them into the 167 external and 172 candidate-
local identities above. It changes no sealed bytes or execution count.

The candidate's only top-level module change from the rejected first factory is
the FieldDef predicate in value-layout.mjs, final SHA-256
`0177c032faa1acc150a7e3c644fcccaf7e5fdce0367704360fa9dc4d7047ff69`.
Physical placement and hashing on valid PEs are unchanged. Incomplete disk-full
and obsolete-input-path setup attempts are preserved separately from their
complete retries; they are not reported as semantic successes or failures.

Scope remains Linux x64 native and Node. The new factory handles only the stated
owned, reference-free Sequential generic profile; exact known native layouts do
not imply arbitrary open Auto/Explicit, GC-containing, byref-like or external-type
construction. No Browser, public C03 schema, unrestricted raw aggregate storage,
whole-language, BCL-member or product acceptance is inferred. Checkpoint-eight
publications retain their original core and scopes; this increment does not
relabel all 8,547 historical executions or Full Stack/browser publications as
fresh executions on the later core.
