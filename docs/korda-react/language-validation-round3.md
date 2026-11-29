# Round-three language validation and implementation evidence

Status: active Linux research. These are executed, bounded experiments and
implementation decisions, not product acceptance. The
[round-two ledger](language-validation-round2.md) retains the original failing
results and isolated models. This ledger records subsequent repairs on the same
shared experimental compiler and separates source scenarios, input cases,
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
returns result 9 with trace 1342; a pending Task.Yield path returns 9/13724;
a pending fault reaches the caller catch with 1/13725. A filter and awaited finally
retain the selected exception path and extend the trace to 1372589. These are
actual emitted builder and state-machine methods.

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
