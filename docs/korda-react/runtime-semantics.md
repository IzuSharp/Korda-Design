# Managed semantics on a JavaScript host

Status: proposed design, round-two candidate version 0.2.0; contract JS-C05. This is the runtime and
semantic-lowering contract consumed by JS-C03. It is not a claim of completed
production implementation. Source evidence DS-01 through DS-38 is defined in
[dotnet-sources.md](dotnet-sources.md); actual bounded results are in
[semantic-validation.md](semantic-validation.md) and the separately attributed
[round-two language ledger](language-validation-round2.md) and
[round-three continuation](language-validation-round3.md).

## Representation principles

The compiler retains C# types and value categories until semantic lowering proves
an optimization legal. Number, BigInt, object, function, Promise and Array are
host mechanisms; none automatically supplies the complete semantics of the
corresponding .NET abstraction. Helpers are emitted as independently reachable
modules, with no mandatory monolithic managed runtime. Native interop types use
their explicit ABI and remain distinguishable from ordinary managed types.

The complete runtime declarations in [public-contracts-core.md](public-contracts-core.md)
share the pure Korda.JavaScript.Contracts assembly, under its Runtime declarations; JavaScript implementations
live under `packages/javascript/runtime/`. Semantic passes use helper IDs rather
than hardcoded import paths or source strings. The linker can remove unused
families and specialize common operations without changing the public C# API.

## Managed string identity and native string boundaries

Ordinary C# string is a reference type with value equality. Its correct baseline
representation is `ManagedString(text, identity)` with a managed String descriptor;
the object's own reference can supply identity. Literal strings use the runtime
realm's intern pool. A nonempty `new string(char[])` creates a fresh identity;
String.Empty and empty construction use the profile's shared empty value.
String.Intern returns the canonical interned reference, and IsInterned returns
that reference or null. If the pool has no entry for the text, Intern inserts and
returns the input managed string itself; it must not allocate a replacement
identity. A later equal but separately allocated value returns that first entry.
The intern pool deliberately retains interned values for
the runtime realm's lifetime; it is not a weak cache whose eviction changes
identity. Separate assembly/module implementations in one runtime realm consume
the same declared pool.

String equality and ordinal operations use text; ReferenceEquals, object casts,
GetType and weak-reference observations use managed identity. A string stored in
object is already a reference and is not re-boxed into a new identity. API ports
preserve documented/profile-tested identity optimizations, including Concat with
an empty string returning the nonempty operand. StringBuilder snapshots and
substring/concat cases follow their selected .NET source behavior rather than
arbitrary interning of every result.

JS-TEXT owns this representation. JS-C06 converts to native JS string by unwrapping
text and imports a native string as a fresh managed value, except the canonical
empty string or an explicitly documented identity/interning adapter. Native
JavaScript primitive strings do not expose managed allocation identity. A compiler
may use raw primitives for a flow only after proving that identity/metadata cannot
be observed and that any escape reconstructs the required managed value. React
text/Props paths can benefit from this proof; it is not a global change to C#
string semantics. SV-09 validates ten identity/intern/empty-concat observations
against .NET with a manual ManagedString model.

## Numeric values and conversions

| C# kind | Canonical representation | Required lowering |
| --- | --- | --- |
| bool | JS boolean | Logical/conditional operators preserve short circuit; no JS truthiness conversion for managed bool |
| byte/sbyte/short/ushort/char | Number, exact integral domain | Apply C# numeric promotions before operation; narrow at the actual conversion/store boundary with checked range or unchecked wrapping |
| int/uint | Number in signed/unsigned 32-bit domain | Add/subtract with normalization, `Math.imul` for low 32-bit multiplication, checked helpers where bounds matter, masked shifts and integral division |
| long/ulong/nint/nuint | BigInt in fixed 64-bit domain | `BigInt.asIntN/asUintN(64, ...)` after unchecked arithmetic; checked range validation before narrowing; mask shift counts to 63 |
| Int128/UInt128 | BigInt in fixed 128-bit domain | Same width-aware rules; API and formatting are separate library members |
| BigInteger | Unbounded BigInt plus .NET API facade | Preserve signed division/remainder/conversion and byte-layout API behavior |
| float | Number rounded to binary32 when raw bits are unobservable; otherwise a width/bit carrier or typed storage | `Math.fround`; preserve exact bits required by BitConverter/MemoryMarshal rather than assuming one generic NaN pattern |
| double | Number for ordinary arithmetic; width/bit carrier where raw representation is observable | IEEE arithmetic, signed zero, infinities and NaN; .NET equality/comparer/format/bit APIs remain separate |
| Half | Number with explicit binary16 conversion; width/bit carrier where raw representation is observable | Correct round-to-even, subnormals and overflow behavior; no assumption that fround is sufficient |
| decimal | 96-bit nonnegative coefficient + sign + scale 0..28 | BigInt arithmetic with .NET Decimal algorithms and observable representation where GetBits requires it |

The fixed-width functions accept already typed operands. Checked mode is part of
each operation, not a global emitter switch. Integral division truncates toward
zero, checks zero divisors, and uses the profile's documented signed-minimum
overflow choice. The local .NET 11 x64 oracle throws OverflowException for both
`MinValue / -1` and `MinValue % -1`; the naive JS remainder result of zero failed
two differential cases before the helper was corrected. The C# standard permits
implementation-defined behavior for overflowing signed division in unchecked
contexts and ties remainder to that division behavior; the profile freezes the
observed .NET choice. See DN-S `standard/expressions.md`, arithmetic operators.

NaN needs an explicit representation decision. SV-09 observes .NET's constant
double.NaN bits `fff8000000000000` and Single NaN bits `ffc00000`, whereas a plain
native JS NaN in the tested Node host has the positive-sign patterns. Printing
every exact IR NaN as the identifier `NaN` therefore loses observable bits.
Bit-sensitive flows use `RawFloat(width, bits)`/typed-buffer values, preserving
the source bits and applying the profile's tested arithmetic/conversion policy.
Ordinary arithmetic can erase this carrier only when bit observation is absent.
Current DataView payload round trips are useful host evidence but are not a
portable proof that every ECMAScript engine preserves every NaN payload through
arbitrary operations. JS numeric import/export is value-level unless the boundary
explicitly carries raw bits. The initial 6,225-case probe normalized all NaNs and
does not establish this bit-level capability.

R2-L17 makes the selected raw representation concrete for Single: retain immutable
UInt32 payloads through locals, fields, arrays, generic copy and typed boxes;
value-unbox copies the payload, while ref-unbox addresses its box slot. Negation
flips only the sign bit and must not quiet a signaling NaN. Floating negation is
therefore not subtraction from zero, as the pinned JIT sign-mask implementation
also shows (DS-38). For the tested Linux/.NET 11 five binary operators, a NaN operand
retains sign/payload with its quiet bit set; when both are NaN the tested oracle
selects the left operand. Invalid non-NaN operations use the profile's selected
NaN result. Keep this policy attached to exact operations and profile content;
do not extrapolate it to conversions, all widths or other runtime profiles.

The round-two isolated RawSingle model matched 550 .NET observations, while its
separate generated controls failed two signaling-NaN inputs in each of the
48-input negation and eight-input direct-roundtrip suites. R3-L01 reproduces those
failures, then repairs the shared compiler's representation. Its immutable NaN
carrier preserves width and integer bits across typed copy/store/call/box/ref
paths; arena and same-width reinterpretation use integer reads and writes. The
unchanged controls now pass 48/48 and 8/8, and all 550 existing RawSingle inputs
now pass through actual C# Emit, static generation and execution. This upgrades
the former model's execution route without relabeling the historical result.

R3-L01c adds 2,947 generated inputs for Double/Half storage and arithmetic, Single
raw memory/comparisons and all six directed conversions among the three widths.
Half negation follows the pinned library's Single conversion, negation and
narrowing sequence, which quiets signaling NaNs; blindly applying the
Single/Double sign-XOR rule to Half was a measured failure. Both JS variants pass
the bounded corpus against .NET. Plain Number erasure still requires proof that
raw representation is unobservable; native JS numeric interop is value-level
unless its contract explicitly carries bits. Full arithmetic/API matrices remain
JS-NUMERICS obligations, not excluded capabilities or inferred full acceptance.

For `int >>> count`, JavaScript's unsigned result must be normalized back to
signed Int32; shifting a negative int by zero is a revealing case. Overloaded
operators invoke the selected bound method and conversion sequence; emitting a
native symbol merely because the source spells `+` is invalid. C# 14 instance
compound operators have distinct receiver mutation behavior (DS-06).

Conversions are their own matrix: integral-to-integral checked/unchecked;
integral/float; float-to-integral including NaN/infinity/out-of-range; decimal;
native integers; enum; nullable lifting; user-defined checked conversions. Some
floating-to-integer edge behavior is runtime/profile dependent, so tests record
the chosen .NET oracle instead of guessing from a JavaScript cast. JS BigInt to
Number is only implicit inside a proven lossless conversion; public boundaries
must declare possible precision loss or reject it.

### Mathematical implementation profiles

Explicit Math/MathF FusedMultiplyAdd has one final rounding. An exact software
kernel decomposes IEEE significands/exponents, forms the exact BigInt product and
aligned sum, then applies the required single rounding and special-value policy.
An estimate operation such as Single/Vector128.MultiplyAddEstimate has a separately
selected fused or unfused implementation. The named Linux reference profile can
select the fused helper; an unfused profile rounds the Single product and then
rounds the sum. LibraryManifest and SemanticContent include that exact helper's
identity/content. Ambient JS CPU detection cannot silently change the choice.
Reduction order, lane width and explicit FMA remain separate policy dimensions.

The BCL [E17 source-port experiment](bcl-validation.md#bcl-r2-e17-compiled-complex-hypot-matrix-and-exact-fma)
tests Complex/Hypot/matrix bodies and software FMA. Disabling the .NET oracle's
hardware intrinsics or AVX changes 996 of 1,601 matrix-multiply inputs, while all
10,592 explicit FMA observations remain unchanged. A separately selected unfused
helper matches its no-hardware oracle. These observations prohibit treating
`a*b+c` or Float32Array storage as a complete fusion/reduction policy. Hardware
acceleration reports actual available execution capability; matching an emulated
reference precision does not make it hardware accelerated. Platform libm-backed
transcendentals retain per-function accuracy envelopes and tested special values;
there is no blanket cross-platform bit-identity promise.

### Decimal implementation

Port the arithmetic policy from `Decimal.DecCalc.cs` (DS-15), with BigInt replacing
multiword integer primitives. A value contains coefficient, scale and sign; zero
can retain scale and sign when observable through GetBits. Addition aligns scales,
multiplication combines coefficients/scales, and division computes quotient and
remainder with controlled precision. Scale reduction performs a single final
round-to-even using all discarded digits and sticky remainder, then checks the
96-bit coefficient and scale limits. Repeated rounding at each scale decrement
can give the wrong answer and is prohibited.

The 768-case local model verifies normalized numeric values and exception classes
for addition/multiplication/division. It deliberately does not verify GetBits,
negative-zero representation, parsing, formatting, conversions or remainder.
Production acceptance ports those upstream DecimalTests groups and validates
raw bits where required. A generic npm decimal package is not accepted merely
because it prints `0.3` for `0.1 + 0.2`; its rounding, range and scale contract must
match the profile.

## Types, generics, equality and initialization

Each managed type has a lazily linked descriptor with canonical identity, kind,
base/interfaces, generic definition/arguments, default/copy/box functions,
equality/hash behavior, method slots, constructors, static fields and retained
metadata. Descriptors are interned by semantic type identity, including assembly
identity and type arguments. JS constructor identity alone cannot represent
every closed generic type.

Embedded interop/NoPIA type equivalence is a separate descriptor relation, not
canonical identity merging and not arbitrary structural JS typing. DS-34 supplies
the mature algorithm: explicit TypeIdentifier scope/name or the eligible GUID
route; category, visibility, non-generic definition and nesting eligibility;
delegate signature and struct/enum layout/field equivalence. Recursion uses visited
type pairs. Constructed generic interface equivalence requires the same generic
definition and equivalent arguments; ordinary constructed classes/structs do not
gain that rule. Preserve the selected loadability checks independently of a
signature-equivalence comparison. JS-DECLARATIONS owns this relation and
JS-DYNAMIC exposes IsEquivalentTo; native COM invocation still needs an explicit
host adapter. This source-backed design has no local NoPIA runtime probe yet.

Generic code uses a shared body plus explicit type dictionaries where its
operations require runtime facts. A dictionary can provide `default(T)`, copy,
boxing/unboxing, equality, ordering, new-T construction, interface/static-abstract
dispatch and type tests. The linker specializes or erases unused dictionary
components after analyzing the body and its instantiations. This supports
`typeof(T)`, generic static storage, constraints, variance and generic math without
reimplementing Roslyn's inference or allocating metadata for every trivial call.

Class virtual dispatch uses stable semantic slots; interface dispatch includes
constructed-interface identity, default interface implementations and explicit
implementations. Static abstract/virtual interface members resolve through the
bound constrained type/dictionary. Overloads have stable internal identities;
JS/TS export overload policy is independent and cannot collapse distinct methods
internally. Covariant returns and interface variance require assignability tests
against managed type descriptors.

Equality has separate operators: primitive C# `==`, user-defined operators,
reference identity, Object.Equals, typed IEquatable equality, generic comparer
equality, and structural record/tuple equality. For example, NaN is unequal under
double `==` but equal under EqualityComparer<double>.Default in the local oracle.
Dictionary/HashSet use the chosen comparer and matching hash, not JS SameValueZero
by default. Hash stability is required within the execution where used; .NET's
process-randomized hash values are not a cross-process serialization contract.

Class and generic static initialization has `uninitialized`, `initializing`,
`initialized` and `failed` states per constructed type. Explicit static
constructors trigger at the required semantic accesses; the chosen policy for
beforefieldinit types is deterministic and within the permitted timing range.
Initialization recursion observes the allowed partially initialized state;
failure caches a TypeInitializationException with the original cause for later
accesses. Module initializers run once in declared module startup dependency order.
Static constructors and module import evaluation must not be conflated.

## Structs, boxing, nullable values and locations

`CopyValue(TypeId, value)` recursively copies value fields and preserves object
references in reference fields. The compiler inserts copies at semantic value
boundaries: assignment, by-value arguments/returns, array/field loads where a
value is consumed, boxing and defensive copies for readonly receivers. An
identity-safe optimization may eliminate copies after escape/alias analysis.
Blanket deep cloning changes reference semantics; blanket shallow object reuse
changes mutable struct semantics. The local struct probe verifies the distinction
but not all combinations of nested/generic/ref-like fields.

Boxing creates a managed object with type identity and a copied value. Distinct
boxing operations have distinct reference identity even for equal primitive
values. Unboxing checks the requested boxed value type under exact managed type
or explicitly admitted NoPIA-equivalence rules and returns the appropriate
value/location form required by the operation. Nullable with no value boxes to
null; nullable with a value boxes the underlying T. Nullable nested in a generic
representation cannot be reduced to a null sentinel if T itself permits that
sentinel; use an explicit presence bit or a proven non-colliding representation.

The semantic IR distinguishes `Value`, `Location` and `ManagedRef`. Locations
describe local/capture cells, fields, array elements, span elements and explicit
arena slots. A location has owner, index/offset, type, mutability, lifetime and
optional volatile/atomic policy. Receiver and index expressions are evaluated
once and in source order; the resulting location is reused for read/write or
ref passing. Two refs to the same source storage must alias. `out` initialization,
`in`/readonly permissions, ref returns/reassignment, conditional refs, scoped refs
and ref fields are all handled by this model after Roslyn validates escape rules.

Property/indexer accesses are not automatically locations: use their selected
accessor protocol unless a ref return supplies a location. A compound assignment
can need receiver/index temporaries, getter, conversion, operator, final
conversion and setter; an instance compound operator can have a different path.
Each effect appears once in the IR. `a[i++] += F()` is a mandatory order fixture.

Closures capture locations, not snapshots of arbitrary local values. A `for`
variable shared by closures stays shared; modern `foreach` gets a fresh iteration
variable. Captured `this`, struct receivers, recursive local functions, delegate
identity and static lambdas require separate cases. The local output
`[3,3,3]` versus `[0,1,2]` is a minimal example, not full closure acceptance.

### Spans, unsafe storage and function pointers

Represent Span/ReadOnlySpan as nonescaping typed slices over a backing store:
owner, element type, offset and length, with appropriate readonly policy. A
managed array-backed span preserves element aliasing; byte arenas use explicit
layout and endian-aware accessors. Inline arrays use the same storage model with
compile-time length. Roslyn's ref-safety rules remain enforced; a backend cannot
make a forbidden escape valid merely because JS garbage collection would keep an
object alive.

For stable unsafe code, provide an explicit unmanaged arena with allocation
identity, byte offset, declared layout/alignment and lifetime. Pointer arithmetic,
casts, fixed buffers, stackalloc and pinned slices operate on this storage. A
lexical stackalloc arena is released on method completion, with debug lifetime
checks and optimized proven-safe paths. Managed object physical addresses and
arbitrary process memory are not exposed by ordinary JS; applications needing
those specific contracts select a host/native adapter. Function pointers within
managed translated code use typed function-table entries and signature checks;
unmanaged calling conventions require a declared host ABI. These are distinct
cases, not a blanket rejection of pointer syntax.

SkipLocalsInit is a request to omit initialization where the source/runtime
contract permits uninitialized contents, not a requirement to disclose arbitrary
host memory. The profile must document layout-dependent behavior, range checks
and the defined subset of MemoryMarshal/Unsafe members in its symbol manifest.

The round-three shared boundary regression in
[R3 language evidence §17](language-validation-round3.md#17-shared-stringarray-span-boundary-regression)
executes 61 additional inputs after real Regex callers exposed lost exception
parameter names. Numeric string AsSpan ranges retain ParamName=start, including
invalid null-string ranges; array ranges retain their distinct exception contract
and writable spans reject covariant element storage. These checks belong at the
shared typed boundary. The result does not admit unrelated Index/Range overloads
through an integer-argument fallback.

### Live typed byte views

Primitive managed storage has one owner and a byte-addressable view. The source
element type determines its physical width; the indirect instruction or selected
intrinsic determines the access width. Reinterpreting a Char array as UInt32
therefore combines adjacent UTF-16 units, and a Byte view of an Int32 location
updates the original scalar. A numeric conversion or a detached copied buffer
cannot implement this relationship. Keep byte offset, declared access type and
storage identity separate in location lowering.

For an array, derive the byte origin from the original element index and physical
element width. For a scalar, retain the original location getter/setter and its
owner/path identity. A load reads the current affected cells, preserves raw
Single/Double bits, and decodes the requested width using the target byte order.
A partial store updates only affected cells and preserves the remaining bytes.
Subsequent ordinary array/scalar writes must be immediately visible through every
existing view. Bounds, readonly rights and lifetime belong to the storage owner;
forming a reference must not perform a load. In particular, `Unsafe.As` can form
a null or one-past reference without dereferencing it.

Pointer addition accepts both legal operand orders. Equality, ordering and
subtraction within one contiguous storage object use its byte offsets; subtract
addresses before applying the source element-size division. This does not assign
physical host addresses or define cross-allocation order. Preserve the existing
separate address-zero comparison and pinned-clear rules.

R3-L18's private candidate retains 102 original String/Marvin differences among
124 inputs and 80 differences among 88 new memory inputs. Its first repair passed
those inputs but failed sixteen independent null/one-past/right-add controls.
The second repair passes all 359 inputs per output, including 131 original
span/pinning/memory regressions, in nineteen fresh same-PE publications. The
reviewer independently executed the 212-input first repair and both versions of
the sixteen controls, then checked every final raw result/frame record and gate.
The exact byref `Unsafe.ReadUnaligned<T>(Byte&)` admission delegates to this typed
load; its pinned [Unsafe source](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Runtime/CompilerServices/Unsafe.cs)
prescribes an unaligned typed load. It is an intrinsic adapter, not execution of
that declaration's placeholder C# body.

This evidence covers Linux x64 little-endian primitive storage. General aggregate
layout, noncanonical managed Boolean bytes, arbitrary physical addresses and
production allocation costs remain distinct obligations. The reviewed private
candidate does not make older shared publications fresh; composition requires
new publications against the resulting runtime and memory dependencies.

## Exception search, filters and unwind

C# handler search and unwind are two stages. An outer filter can observe state
before an inner finally runs. Native JS catch/finally nesting alone executes the
inner finally before the outer catch can test a filter. The actual local trace
is `body, filter, finally, catch`; naive direct lowering is wrong. The base
standard's search/unwind rule and modern filter behavior are the semantic source,
supplemented by Roslyn async-EH rewriting/tests (DS-10).

Use a synchronous execution-context stack of `EHActivation` records, each with a
unique activation ID, region ID, phase (`try`, `handler`, `unwind-finally`), parent,
ordered typed handlers, filter callbacks and continuation information. These are
dynamic activations, not just lexical region numbers; recursion must not confuse
two invocations of the same region. JS-C03 owns the structural RegionTree and
explicit Leave/cleanup edges.

`SearchExceptionHandler(exception, activeContext)` examines eligible handlers
from inner to outer without performing finally cleanup. Type tests use managed
exception identity. Each filter runs once under a `FilterBarrier`. The result is
an internal dispatch token containing the original exception, selected activation
and handler, and trace information. The token is not observable as a managed
exception or exported native Error.

The lowering algorithm is:

1. Activate each protected C# region before executing its body. Every potentially
   throwing protected body has an inner catch that normalizes a raw host/managed
   exception and performs first-pass search before its own finally can execute.
   A managed throw helper may search directly; an existing dispatch token is
   propagated without repeating filters.
2. Throw/propagate the dispatch token through native JS unwinding. Generated
   finally blocks execute in the original order. A catch accepts a token only
   when its dynamic activation and handler ID match the selected destination.
3. Before entering a handler or finally, update/deactivate the relevant activation
   so a new exception cannot select an ineligible handler in the same region.
   A finally that throws starts a new search with the exiting region removed.
   The new exception replaces the pending transfer as C# requires.
4. A filter's new exception searches only activations created inside that filter,
   stopping at its FilterBarrier. Inner cleanup still runs. If no internal
   handler completes the filter normally, the barrier converts its failure to
   `false`, resumes search for the original exception, and never exposes that
   temporary exception to handlers outside the filter.
5. A selected handler executes with the original managed exception. `throw;`
   rethrows that exception with the required dispatch history; `throw e;` is a
   distinct throw operation. ExceptionDispatchInfo captures/restores logical
   dispatch information without exposing an internal token.
6. Detach only the suspending continuation/MoveNext's owned activation segment;
   an initial call must leave its still-running caller's regions active. Restore
   the continuation's own regions only while its next turn runs, under that
   turn's current entry context, never an expired synchronous caller's handlers.
   The snapshot preserves logical activation IDs, phases, selected dispatch token
   and pending Leave/cleanup state. Resume reconnects the parent chain without
   changing an already selected target or rerunning its filter. A genuinely new
   protected-region invocation receives a new ID.
   A global stack left active while an unrelated Promise runs would incorrectly
   let one task's filter catch another task's exception.

Filter evaluation may itself invoke generated methods, so a plain `try { filter()
} catch { false }` is insufficient if those methods perform their own search.
The barrier is a runtime search boundary, not merely a lexical JS catch. Finally
replacement, recursive activations, filters that call throwing functions, nested
filters and async suspension are mandatory integration cases beyond the current
simple manual model.

Native JavaScript code may execute its own finally before returning an error to
Korda; Korda does not reorder that external code. The interop boundary defines
host errors as entering managed search when they cross into generated execution.
Calls into generated code from JS unwrap exported errors at the outer boundary.
Uncaught host errors retain native cause/source-map information through the
managed facade. The profile never claims a CLR stack trace exists inside a JS
library.

Synchronous reentrant callbacks additionally require a `ForeignCallBarrier`.
When managed code calls native JS, the barrier prevents a callback's first-pass
search from jumping across the foreign frame into the managed caller's handlers.
The callback searches its own managed activations; if unhandled, its boundary
unwraps the dispatch token to a native Error/thrown value while retaining a weak
association to the original managed exception. Native code may catch it without
ever running the outer managed filter. Only if native code propagates it back
through the call boundary is the barrier removed and a new search started in the
outer managed context. Thus foreign finally precedes an outer managed filter,
while pure generated-to-generated calls retain filters before managed finally.
No control token leaks to native code, and a rethrow is not searched twice.
Promise rejection and later callbacks enter their current logical context rather
than restoring an expired synchronous caller stack. JS-C06 owns the exact wrapper
and native identity mapping; NPM-E18 in [npm-validation.md](npm-validation.md)
contains the independently executed foreign-boundary model cases.

## Async methods, tasks, cancellation and cleanup

An async method starts running immediately through its first incomplete await.
For an already completed awaiter it calls GetResult and continues synchronously.
Only an incomplete awaiter registers a continuation and suspends. The local
oracle has `before, enter, after, caller:true`; naive JS `await Promise.resolve()`
has `before, enter, caller, after`. Therefore C# Task cannot simply be a native
async function's Promise when these observations are available.

Lower each async body to a state machine with state, live locals/locations,
pending exception/cleanup transfer, builder and logical execution context. Use
the bound await protocol: GetAwaiter, IsCompleted, OnCompleted or
UnsafeOnCompleted, GetResult and the selected method builder. Awaiter and builder
members are ordinary exact MethodRefs; custom task-like types are not excluded.
Spill only values live across suspension, preserving evaluation order and
defensive copies. Do not persist a stack-only ref across a point Roslyn rejects.

Every async MoveNext turn, including the initial synchronous invocation, installs
an `AsyncCompletion` handler: a synthetic catch-all activation outside the async
body's own regions and inside its caller's context. Unhandled body exceptions
select that activation, execute inner cleanup, and invoke the selected builder's
SetException/cancellation behavior. They do not run a caller's filter before
faulting the Task. Only a later await/GetResult throw enters the caller's handler
search. The activation is detached on suspension, reattached with the same logical
ID on resume and finally removed on completion. This is an ordinary selected EH
handler, not a terminating FilterBarrier
or ForeignCallBarrier and not a new exception-token type. A failure thrown by
the builder itself is a distinct failure after the completion activation has
been removed and must follow the selected builder's actual protocol. Synchronous
iterator MoveNext does not receive a Task completion handler.
SV-08 includes a real .NET-versus-model trace with no premature caller filter.

The Task facade records pending/succeeded/faulted/canceled state, result,
exception(s), cancellation token, continuation registrations and scheduling
policy. Completed fast paths do not allocate a Promise unnecessarily. A throw
inside an async method faults its result rather than escaping directly from the
call. Async-void failure is delivered to the configured synchronization/host
exception path, and has its own tests. Task.WhenAll, WhenAny, continuations,
AggregateException observation, cancellation and await unwrapping are library
semantics with individual fixtures.

ValueTask supports inline success and task/source-backed representations,
including source version tokens and the contract of a potentially single-use
IValueTaskSource. It is not automatically made safely reusable by converting every
instance to Promise. A Promise adapter caches/creates the appropriate task at a
declared boundary and maps cancellation only under an explicit contract.

ExecutionContext/AsyncLocal and SynchronizationContext require an owned logical
context carried by continuations. Browser and Node schedulers use host queues,
with the selected context determining where a continuation runs. Cross-thread
identity and blocking APIs are capability-specific as described in the target
profile. Task status, synchronous completed awaits and context flow are supported
independently of whether a host allows blocking waits.

CancellationTokenSource owns registrations and token identity. Cancellation sets
state once, invokes registrations with the intended ordering/exception policy,
supports immediate registration after cancellation, and handles removal/disposal
and linked sources. Current .NET implementation invokes ordinary registrations in
LIFO order; the local model verifies that observation. Token equality is source
identity, not merely a canceled boolean. OperationCanceledException carries the
token. AbortSignal adapters establish ownership and do not pretend an abort
reason is automatically a managed cancellation token.

`using` disposes resources in reverse order, after the body, including return,
break and exception transfers. Null resources are skipped; dynamic conversion
occurs at the specified acquisition point; pattern Dispose uses the bound member.
`await using` can suspend during cleanup and preserve/replace a pending exception
under the same rules. Cleanup code uses the exception-search design above.

## Iteration and collections

An iterator method creates an enumerable without executing the body. Each
enumeration has the correct independent state, Current validity and disposal.
Yield suspension preserves live locals and cleanup regions; early termination
runs pending finally blocks exactly once. Async iterators add MoveNextAsync and
DisposeAsync state, cancellation-token combination and the ValueTask source
protocol. JS generators may implement a proven subset, but `.return()` behavior,
reuse, exception filters, managed Current and async-disposal contracts must be
validated before using them as the general representation.

List and array operations preserve element type/copy rules, bounds, versioned
enumerator invalidation and covariance checks where applicable. Dictionary and
HashSet use comparer-selected hash/equality and the target's observable ordering
contract. LINQ implementations are lazy where .NET is lazy, dispose upstream
enumerators, preserve stable ordering for ordered queries, and report exceptions
at the correct construction/enumeration point. `Select` is not unconditionally
JS `Array.map`, and `Sum(int)` needs its specified overflow behavior.

Port selected portable Runtime algorithms and tests through the per-member
manifest. JS native collections can be specialized for a concrete type/comparer
only when the difference is unobservable. The same policy applies to arrays,
spans, text, dates and regular expressions: no blanket native replacement.

## Reflection, dynamic binding and expression trees

Metadata is emitted on demand from linker roots plus preservation annotations.
Type.GetType, member enumeration, attributes, Activator and generic construction
resolve against generated descriptors. Static string names and analyzable
reflection produce precise dependency edges; unknown names either retain the
declared metadata scope or produce a build diagnostic requiring an explicit
root. DS-19/20 provide the mature dependency and annotation patterns. Silent
trimming followed by runtime member absence is not an acceptable success path.

C# dynamic uses a descriptor-based binder port guided by Microsoft.CSharp
RuntimeBinder (DS-21): accessibility/context, compile-time argument facts,
overloads, conversions, operators, named/ref arguments and checked mode. Cache
rules include argument runtime type/shape and invalidation policy. Native JS
dynamic access is a separately declared interop operation with JS semantics.
The two APIs can coexist but must not be conflated.

The reviewed R3-L17 invocation candidate makes the argument and selection stages
explicit. Preserve the call-site delegate's parameter types, compile-time versus
runtime type flag, constant value, argument name, ref/out flag and static-type
receiver. Reorder already evaluated named arguments into parameter slots without
changing source evaluation order. A ref/out argument carries its actual location
and exact element type; no temporary value conversion can replace it. Generated
delegate Invoke metadata supplies parameter names, including framework Action
and Func signatures.

Infer method arguments using exact, lower and upper bounds across arrays and
actual inherited generic interfaces, respecting declared variance. Determine
applicability before choosing a unique better member, then validate the selected
method's constraints. A selected constrained overload cannot silently fall back
to a less specific overload after constraint failure. Runtime's
[MethodTypeInferrer](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/Microsoft.CSharp/src/Microsoft/CSharp/RuntimeBinder/Semantics/MethodTypeInferrer.cs),
[nullable conversion](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/Microsoft.CSharp/src/Microsoft/CSharp/RuntimeBinder/Semantics/ImplicitConversion.cs)
and [better-conversion rules](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/Microsoft.CSharp/src/Microsoft/CSharp/RuntimeBinder/Semantics/Binding/Better.cs)
are the source authorities. Nullable boxing targets the underlying type's object,
ValueType and implemented-interface conversions, with absent values becoming null.
The predefined signed-integral target tie-break applies after identity and
one-way implicit conversions. Return conversion uses the selected method's real
return type and the actual call-site delegate result type.

Type.Name uses the producer's authoritative simple name, with array/pointer/ref
suffixes composed from the element descriptor. Do not derive public reflection
names from scoped runtime keys. Every metadata producer, including independent
assembly hosts, must emit that fact and the constructor/abstractness facts needed
by later constraint work. Emitting these facts does not itself implement new()
or unmanaged constraints.

The final private candidate passes 157 inputs in both outputs with full recorded
.NET equality and zero EH frames. Original 40/47, extended 13/38 and independent
18/36 failures are preserved. The nullable repair exposed two further Int32
IComparable dependency failures; exact Int32 CompareTo and its two interface slots
then passed 27 dedicated controls, including wrong boxed types and custom source
dispatch. Its ten-rule cache remains a bounded research mechanism. Optional/params
expansion, full accessibility/hiding, remaining dynamic operations, broader
constraints/operators, full DLR caching and public C03 admission remain required
work, separate from this reviewed invocation subset.

Expression trees preserve the allowed C# node graph and bound members. DS-33
shows the mature LambdaExpression/LightCompiler/Interpreter route, including
explicit byref updates and filter state. An
interpreter supports execution without eval; a compiler can translate validated
trees to semantic IR when the host permits an appropriate precompiled/runtime
module route. IQueryable providers consume the tree through a typed provider
contract. The EF Core visitor/type-mapping/NotTranslated pattern is a useful
reference; EF Core's restricted expression projection is not the frontend for
arbitrary C# bodies. Unsupported provider translation is an explicit error, not
automatic client evaluation.

### Reflection.Emit and portable dynamic code

DynamicMethod, ILGenerator, AssemblyBuilder and TypeBuilder use a selected portable
IL route, owned by JS-PORTABLE-IL; this is no longer an unspecified research
alternative. The builder APIs record opcode/operand streams, labels, locals,
typed metadata tokens, member/type definitions and EH regions. CreateDelegate or
CreateType freezes the body/type, resolves signatures, validates instruction
boundaries/branches/stack merges/accessibility/region exits, and imports it into
the same typed BoundModule contract. Unsupported native dependencies are reported
at that exact token/member, not as a blanket prohibition of dynamic code.

At build time, a constant emitted body can use the normal IR -> JS pipeline.
For genuinely runtime-created bodies, an independently linked interpreter executes
the verified portable instructions using the same numeric, value/location, call,
exception and type helpers. CreateDelegate returns a typed managed delegate over
that program; dynamic type constructors/slots/fields use the existing descriptor
and dispatch model. This route needs no eval, Function constructor, Roslyn process
or CLR in the browser. Ordinary statically compiled application code has no
interpreter dependency unless its reachability graph includes dynamic-code APIs.
RuntimeFeature.IsDynamicCodeSupported/IsDynamicCodeCompiled report this selected
interpreted capability honestly; they do not claim a native JIT exists.

The portable opcode target includes control flow, locals/arguments, numeric and
conversion operations, object/array/field/call/dispatch, boxing/type/typed-reference,
managed refs, admitted arena operations and EH/filter/leave protocols. Tail/jmp/
calli and prefixes retain their actual lifetime/calling-convention rules; native
calling conventions still require a host adapter. IL verification is a target
semantic check, not a claim that all legal unsafe CIL is categorically forbidden.
Unknown tokens, invalid stack merges, inaccessible members, invalid EH transfers,
ABI mismatch and absent host adapters have deterministic loader diagnostics.

Assembly.Load for byte arrays/portable assemblies uses PE/ECMA-335 metadata and
method-body parsing, then the same member-closure/IL import process under an
explicit load scope. It does not load native mixed-mode images or arbitrary
machine-code addresses into JS. Content hashes validate revisions; they do not
redefine stable managed assembly/type identity. Loader capability, module origins
and policy are explicit, with no automatic network fetch or arbitrary eval.
Assembly.Load(byte[]), CreateType and CreateDelegate remain synchronous. Their
dependencies must already be available in the load scope's synchronous module/
helper registry; these methods cannot hide an ESM dynamic import or return a
Promise. A separate explicit asynchronous prepare operation may fetch and verify
an allowed module closure before the managed synchronous operation begins.

Dynamic loads/builders declare retention scopes and extensible dispatch roots to
JS-C04. A type open to runtime-derived classes cannot be devirtualized solely
from the build's currently constructed types. Method/field/metadata tokens resolve
either against an explicitly retained existing scope or a compatible newly loaded
module carrying its complete dependency closure. A required member trimmed from
an existing scope is a deterministic missing-retention diagnostic, not silent
member absence or an implicit change to managed type identity. Module revisions
invalidate affected binding/dispatch caches while preserving the declared stable
assembly/type identities and load-context distinctions.

Source compilation remains the primary frontend; a reusable static portable-IL
input lane shares this importer for binary-only packages whose dependency closure
can be implemented on the target.

DS-31/32 identify mature Runtime ILImporter, ILReader, MethodBodyBlock,
ILGenerator and DynamicMethod source. SV-10 executes five actual .NET DynamicMethod
Emit streams, imports their recorded instructions to a bounded typed IL model,
and matches 612 cases through generated static JS and another 612 through a
no-eval interpreter, with four negative verifier cases. This proves a small
mechanism, not a complete PE loader, TypeBuilder or full IL instruction set.

## Optimization and resource gates

Safe cases should emit the same native operation as a hand-written JS control:
unchecked Int32 addition/multiplication, scalar property reads, ordinary direct
calls and approved Props literals. Copies, metadata, dictionaries, task wrappers
and EH activations are removed only under semantic proofs. A managed feature
whose contract requires an object or helper is not measured against an
incompatible plain-JS operation and labeled free.

The local optimized arithmetic benchmark was approximately 1.001x and 1.005x of
identically warmed native controls for Add and Mul. This is bounded evidence for
those generated operations on Node 24.22.3. Earlier unbalanced tiering produced
misleading ratios and is documented in SV-06. It does not establish a product
bundle, allocation, startup or UI performance claim.

Production gates record helper reachability, emitted bytes/gzip, allocation count
where measurable, warmed execution distributions and host versions. Plain
arithmetic cannot pull in Decimal, Task, reflection or collections. Exception
instrumentation cost is measured on both throwing and nonthrowing paths; methods
that cannot participate in filtered search can use a proven simpler lowering.
Every optimization reruns differential behavior, including checked overflow,
exception order and observable identity.

## Implementation and acceptance ownership

JS-NUMERICS and JS-DECIMAL implement numeric domains. JS-DECLARATIONS owns managed
type descriptors/synthesis/dispatch. JS-LOCATIONS owns copy/box/ref/span/arena
semantics. JS-PATTERNS owns bound decision tests. JS-EXCEPTIONS owns two-stage
search/unwind and barriers. JS-ASYNC and JS-ITERATORS own suspension and cleanup.
JS-COLLECTIONS owns collection/LINQ algorithms. JS-TEXT, JS-MATH, JS-REGEX,
JS-TIME-GLOBALIZATION and JS-IO-HOST own the remaining named library shards;
JS-BCL owns symbol inventory, compatibility manifests, resolution and the complete
library-closure gate. JS-PORTABLE-IL owns emitted/loaded portable code and its
verifier/interpreter. JS-DYNAMIC owns metadata/binder/expression trees and consumes
that dynamic-code contract. JS-LANGUAGE-COVERAGE verifies the
stable feature inventory across all of them.

Completion requires generated-program differential tests for these domains,
separate library/import/export tests, negative diagnostics and resource gates.
The current hand-lowered runtime models are architecture experiments. Their
success is a reason to implement the selected design, not permission to claim
that the production compiler already supports these features.

## Round-two executable refinements

[Language implementation](language-implementation.md) and
[the round-two ledger](language-validation-round2.md) record actual emitted-body
experiments for Span/InlineArray/arenas, location identity, array covariance and
rectangular storage, async iterators/value-task sources/cancellation, structured
control flow and root-based body selection. These results add named evidence;
they do not change untested rows to product-verified.

EH attachment is separate from EH phase. A detached activation keeps its logical
ID, ProtectedBody/Filter/Catch/Finally/Fault phase and pending transfer. Reconnection
uses the current caller chain rather than reviving expired caller activations.
The complete C05 declarations retain this distinction and use C03's exact
MethodImplementation pairs for external value-type dispatch policies.
Activation definitions and pending transfers also retain their exact execution
PlanOwner. Local region/handler/type IDs, closed method arguments and transfer
blocks resolve against that module/method/body hash/schema. Diagnostic
QualifiedOrigin may point into another source module after inlining and cannot
replace the execution owner. Throw/rethrow histories retain qualified diagnostic
origins; cleanup IDs identify live runtime activations, each with its own owner.
Detach/attach preserves the activation instance ID, and resumption rejects stale
body owners. The separate fourteen ownership protocol checks do not prove a full
EH runtime implementation.

The BCL reduction schedule is separately observable from C# checked operators.
For the pinned Linux .NET 11 oracle, Int32 Enumerable.Sum over a sufficiently long
array uses logical vector lanes; a filtered enumerable can take a scalar route.
Cancellation within partial lane sums can therefore produce different overflow
behavior even for the same mathematical sum. The exact BCL member manifest records
this reduction shape and the tested lane count. A blanket scalar reduce rewrite
is invalid; no change to ordinary checked-add semantics follows from this fact.

### Additional generated semantic evidence

R2-L12 now exercises exact closed interface slots, override declaring-type context,
virtual and generic delegate identity, actual generated field events, single-agent
Monitor reentrancy and boxed value equality. Descriptor base/interface information
comes from actual metadata, not exception-name suffix heuristics. A selected
interface/override supplies the declaring type's context separately from method
arguments; two closed interface instances cannot be collapsed by definition name.

R2-L13's reflection invocation owns a managed catch boundary before calling a real
generated target. Target cleanup completes before wrapping in
TargetInvocationException and searching wrapper callers. Argument conversion,
ref/out storage and successful copy-back follow DS-35. The typed Expression
interpreter uses the same calls/locations/exceptions and is confined to the library
API. R2-L14 exercises a bounded managed dynamic binder with source argument flags;
remaining rule families and bounded cache eviction remain planned work.

R2-L15 refines String.Concat by exact overload: scalar empty concatenation and a
one-element array can return the existing string, while a two-element array may
allocate even when one member is empty. These observations are not permission to
intern every library result or infer every Concat overload from one native join.

R2-L16 independently consumes the canonical region records. Its verifier requires
Read/Throw for unproven loads and Write/Throw for stores, carries the builder's
Suspend effect, checks typed Boolean filter results, and rejects goto across
protected/filter/catch/cleanup arms. The same EH ABI executes the generated
canonical loop, ref, filter/finally and actual synthesized async bodies. Full
lifetime verification, arbitrary EH graphs and cross-module runtime identity still
have their own gates. The proof binds the exact-member resolver catalog as well as
the canonical module; changing either invalidates consumer admission.


R3-L10 refines nested cleanup activation state. A leave from a nested protected
body can remain within an enclosing finally; the active outer transfer is then
preserved while the nested cleanup runs. Completion restores that transfer, while
an exception escaping the cleanup abandons it. Catch exception values are selected
by active handler scope, including restoration after an inner catch; managed
helper catches participate in the same representation. Twelve actual generated
controls and the unchanged 65-input typed EH/async regression pass both variants.
The independently compiled replacement source also passes its original 63
controls. These observations are bounded by
[the recorded nested-cleanup and scheduler cases](language-validation-round3.md#18-nested-cleanup-transfers-and-a-controlled-builder-regression).


R3-L12 unifies array assignment for `isinst`, casts and Type.IsAssignableFrom.
The five SZArray collection interfaces are admitted by their exact BCL identity;
multidimensional arrays retain the nongeneric Array interfaces. Element assignment
preserves reference covariance and the CLR primitive/enum array alias relation,
including the explicit Boolean/byte and Char/UInt16 exclusions. This is distinct
from boxing and from the implementation of interface methods. The original nine
List-integration controls and 1,288 shape/type pairs match real .NET execution in
both generated variants; the existing 61 span-boundary inputs also pass. The
one-dimensional non-SZ metadata distinction remains an explicit additional gate.
See [the array evidence](language-validation-round3.md#20-array-interface-assignment-and-the-collection-fast-path-boundary).


R3-L13 represents a TypedReference as an exact descriptor plus managed location.
Carrier copies alias that location; ToObject boxes a value snapshot. A mismatching
refanyval throws InvalidCastException and its node declares Read and Throw.
Actual IsByRefLike metadata rejects forbidden boxing and array elements. The
116-input ordinary typed-CFG subset, exact source/PE negatives, official test
adaptation and independent effect review are in
[the TypedReference ledger](language-validation-round3.md#21-typedreference-execution-metadata-and-exact-pe-boundaries).
Public C03, managed varargs and full lifetime proofs retain separate gates.

R3-L14 preserves exact boxed primitive identity and boxes a constrained value
receiver only at its selected fallback. Default struct field equality invokes
virtual Equals on boxed field copies, preserving nested overrides and side
effects. A constrained reference location containing null throws before instance
call dispatch; static calls and absent Nullable values remain distinct. The
independently discovered null controls and unchanged official List source are in
[the constrained-call ledger](language-validation-round3.md#22-constrained-equality-and-the-null-receiver-boundary).
R3-H01 changes the observation harness to follow actual boxed runtime type and
public inherited fields; it is not an additional execution capability.


R3-L15 adds a reviewed isolated rule for clearing pinned managed references with
proven native zero. The zero fact is separate from type identity and is lost at
unproven control-flow merges. Null locations share a truth predicate across both
emission forms; null carriers and converted numeric zero have consistent equality
and unsigned ordering against opaque managed locations. Signed physical-address
ordering remains an explicit capability rejection. The 57 positive inputs,
seven stricter-profile PE refusals, preserved independent failures and exact
candidate hashes are in [the pinned-reference ledger](language-validation-round3.md#24-pinned-reference-clearing-and-null-address-comparisons).
The isolated hashes are retained as historical evidence; the completed shared
combination and its original negative controls are recorded in §25 of that ledger.


R3-L16 interprets integral comparison stack bits according to the selected CLI
opcode. Expression comparisons additionally use the declared operand category:
Nullable<T> selects T for nonnull comparisons and retains the lifted null/result
rules. A typed field-location read consults the selected type policy. Field tokens
retain their caller generic context, while FieldInfo resolves the Runtime's shared
instance owner or exact static owner and validates concrete read targets.

Expression.Constant retains its original Value identity. Default Compile captures
embeddable primitive constants for that compilation; bound struct values follow
Runtime's access counting and invocation-entry cache rules. Counts are by object
identity and type across access edges, with separate nested-lambda scopes and the
literal Invoke inline rule. The selected interpretation-mode constants remain a
separate source-defined branch. These library semantics do not change the static
emission of ordinary source method bodies. The independent failures, 2,543-input
candidate, exact source authorities and 5,679-input shared composition are in
[the comparison/metadata/expression ledger](language-validation-round3.md#25-stack-comparisons-field-context-and-expression-constant-timing).
Runtime `d3ac68d1` identifies that historical checkpoint-seven composition. The
subsequent reviewed runtime `807bf362` and its 63-publication affected regression
are in [ledger §29](language-validation-round3.md#29-affected-regression-on-the-resumed-combined-core).
Broader factory, metadata, C03, lifetime and native-address behavior requires its
own evidence.

## Primitive hash and default value profile

R3-L19 supplies a reviewed private value-hash increment and a separately executed
scoped producer composition. [The evidence ledger](language-validation-round3.md#28-primitive-and-default-value-hashing-layout-discovery-and-scoped-composition)
records original failures, exact source authorities, output counts and remaining
bounds; [the producer algorithm](language-implementation.md#19-hash-layout-production-and-scoped-metadata-closure)
defines required layout facts and module admission. Earlier shared checkpoint
hashes retain their historical identities; the separate explicit combination is
now validated within the affected corpus recorded in ledger §29.

### Exact arithmetic and dispatch

| Admitted primitive category | Hash operation |
| --- | --- |
| Boolean | False/true map to 0/1 |
| Byte/SByte, UInt16/Int16 | Preserve the selected unsigned or sign-extended width |
| Char | `v | (v << 16)` for the UInt16 code unit |
| Int32/UInt32 | Preserve the signed Int32 interpretation of the same 32 bits |
| Int64/UInt64 and Linux x64 native integers | XOR low and high UInt32 words, then interpret as Int32 |
| Half/Single/Double | Read exact bits; normalize zero and NaN for hashing only; fold Double's two words |
| Enum | Delegate to its declared underlying integral category |
| Nullable | Absent gives zero; present invokes the underlying value's actual hash behavior |

Floating hash normalization cannot alter a stored raw NaN or signed-zero carrier.
Hash lookup follows exact virtual slots before the builtin fallback. Same-named
hidden methods and overloads do not become Object.GetHashCode overrides. For a
constrained present Nullable, the underlying mutable value location is preserved.
For a nested value selected by the default ValueType strategy, boxing creates the
copy on which an override can mutate. A selected reference field retains the
original referenced object and observable callback effects.

### Layout, field selection and mixing

For the pinned Linux x64 profile, use managed size/offsets and the separate
hash-specific declared-field sum. An ordinary nested value contributes one to that
sum even when its storage is larger. The tight-packing predicate tests total size
against this declared sum and rejects overlays. It also rejects references,
actual InlineArray, true Equals/GetHashCode overrides and recursively unsuitable
fields; Single and Double fields require their numeric hash treatment.

When fast bytes are unavailable, inspect instance fields in metadata order. A null
reference advances to the next field. A nonnull reference, floating field or
scalar selects its own strategy. A nested value selects bytes if fast, boxes and
invokes its true override if present, or recurses. Once that recursion is selected,
a nested empty strategy does not continue to a later field of the outer value.
No arbitrary JavaScript object enumeration supplies field order or type identity.

The pinned UInt32 accumulator uses primes 2654435761, 2246822519, 3266489917,
668265263 and 374761393, four rotating lanes and queued words. The initial input
is the nominal type token hash; selected bytes then follow HashCode.AddBytes's
16-byte rounds, remaining words and individual byte additions. Use wrapping
multiplication and rotations at each specified step. Exact fixed-seed values are
validated separately from default hashes, whose entropy and nominal identities
are runtime-local. Arbitrary native addresses are not observable inputs in this
profile. An opaque managed reference that would need raw pointer bytes requires
an explicit capability decision instead of a fabricated integer.

### Cache and exception ordering

The fast-comparison cache has an unchecked state and a checked Boolean result.
The public ValueType gate returns a checked result before testing InlineArray.
On a cold InlineArray it throws NotSupportedException without filling the cache.
The recursive native fast-path probe can mark that type checked-false without
throwing; later public requests observe that cached false. Equals and GetHashCode
share this cache and its timing. This deliberately models the pinned runtime's
observable sequence, not a general promise that InlineArray hashing is supported.

Default field equality enters the same public gate and uses ordinary field reads,
value boxing copies and virtual Equals. Instance equality on the same box must
still reach the value-type body. Static Object.Equals can return true before
entering that body when both references are identical. Tests include both forms,
cold failures, warm nested probes, exceptions and subsequent requests. Eighteen
retained controls consist of twelve returned-result records and six expected
exception records; all agree with native observations. The further 39 controls
return results and agree in both generated variants.

### Scope and producer obligations

A closed descriptor and its layout row retain the same defining assembly/load
scope. Identical simple names in two assemblies never share the hash type token,
field storage identity or equality type check. Layout discovery follows closed
MethodSpec contexts inside all selected owned modules, including wrappers that
appear only in a referenced generic body. It does not execute that body to learn
its layout and does not specialize its emitted executable implementation.

Module admission unions every required table and rejects a conflicting duplicate,
missing table or duplicate assembly identity. The tested six-module graph has
36 layout occurrences and nineteen distinct rows. Real generated consumers
separately execute initialization, Type.Name, nested hashes, reference callback
effects and scoped same-name equality. Their metadata producer also carries
simple names, abstract flags and public parameterless-constructor facts from the
actual defining PE. Those facts do not by themselves implement all constructor
constraints. This checkpoint-eight producer is extended by the separately
reviewed physical-size and layout-factory increment below. Public C03 admission
and layout categories outside that profile remain independent requirements.

### Physical size and runtime-created closed layouts

[Language implementation §20](language-implementation.md#20-physical-size-and-on-demand-closed-generic-layouts)
defines one closed-layout resolver for physical sizeof and default-value hashing.
An exact native row takes precedence over a cached derivation and an owned open
template. Physical size includes padding, metadata Size, overlays and InlineArray
extent; it is never the hash contribution sum. Primitive and memory-specification
tables use exact Map keys so toString, constructor and __proto__ remain ordinary
managed type names.

Finite metadata discovery tracks formal parameter positions and direct/wrapped
dependencies; constants cut dependencies. Only a constructor-bearing cycle
defers expansion. A deferred context is not marked successfully processed, so an
independent finite path can still scan it. These rules do not impose a semantic
depth limit or execute a user body to infer layout.

The runtime factory currently constructs owned, reference-free, non-byref-like
Sequential generic values from validated field templates and independent native
child alignments. It caps each field alignment by Pack, uses actual child sizes,
preserves nonzero metadata Size without an extra alignment round, floors completed
size at one and extends the complete instance size for InlineArray. Exact Object
slots and the separate nested-value hash contribution of one remain authoritative.
Safe one-based FieldDef tokens, matching fields/types/arity and complete-success
caching are required. A failed parent publishes no partial row; a completed child
may remain cached independently. Layout caching and hash-eligibility caching have
separate state.

[Validation §30](language-validation-round3.md#30-physical-size-finite-discovery-and-on-demand-closed-layouts)
records preserved failed candidates, same-PE native/generated observations,
independent physical probes and transport refusals. Known exact Auto/Explicit or
reference-containing layouts do not establish an open factory for those types.
The new Node composition is not a rerun of every earlier Browser, C03, BCL or
Full Stack publication. Their affected closures still require separate admission.
