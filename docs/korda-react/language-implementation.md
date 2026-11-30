# Language implementation: source binding and static IL import

Status: round-two research increment, proposed JS-C02/03/05 revision. Product
implementation remains unauthorized. This document describes an executable Linux
research route and its exact remaining boundaries; it is not a declaration that
all language features or the canonical compiler are implemented.

## 1. Selected hybrid route and its experimental evidence

The first-round public-operation prototype generated twenty numerical methods.
Its result did not validate declaration synthesis, closures or state machines.
The expanded experiment reuses **actual Roslyn synthesis and lowering** through
`CSharpCompilation.Emit`, then imports those real method bodies statically:

1. Parse and bind the original C# 15 sources with Roslyn 5.12.0. Preserve compiler
   diagnostics, exact selected symbols, public operation trees and CFG facts.
2. Emit a real .NET 11 PE and portable PDB. Execute this assembly independently
   to obtain the reference observations.
3. Decode the PE's actual method bodies, signatures, type/method instantiations,
   fields, interfaces, virtual slots, exception clauses and sequence points.
4. Verify instruction boundaries and control-flow stack states, then import to
   owned typed value/location/control nodes. Raw IL is only a decoder transport.
5. Lower stack values to method-local storage and explicit basic blocks. Emit
   ordinary JavaScript functions with direct operations and resolved calls.
6. Build a JavaScript AST and print it with the pinned Babel generator. Execute
   conservative and optimized output and compare typed observations with .NET.

There is **no runtime opcode interpreter for these static methods**. The current
backend keeps a conservative local basic-block dispatcher and additionally emits
structured acyclic regions and single-entry loops where analysis and a code-size
gate prove that rewrite legal. EH and irreducible regions retain the executable
fallback. These are bounded optimization results, not final performance acceptance.

The selected round-two main route combines public source binding and source-only
semantic plans with official Emit and verified static IL import. It does not claim
that an independent IOperation-based implementation of all C# synthesis exists.
Roslyn's generated record, closure, iterator and async bodies are real inputs,
not manually authored substitutes. Public operations remain the binding/analysis
and targeted direct-import boundary; they are not a second mandatory complete
lowerer. Evidence from the original direct-operation prototype remains separate.

## 2. Provider boundary and canonical IR mapping

[compiler-ir.md](compiler-ir.md) remains the authoritative canonical model.
The temporary JSON transport is not a second product IR schema. The freeze step
maps its handles as follows:

| Decoded fact | Canonical representation and invariant |
| --- | --- |
| Full assembly identity, module and load scope | `ModuleIdentity`; file/body hashes remain separate revisions |
| Definition signature plus containing/type/method substitutions | `SymbolReference`, `MethodReference`, interned nonzero `TypeId`/`MethodId` |
| IL offset and portable-PDB sequence point | `SourceOrigin` with `BinaryOrigin`; synthesized methods retain parent/source relationships |
| Local/argument load, field/array address, indirect access | `LocalExpression`/`ParameterExpression`, explicit location, `LoadExpression`/`StoreExpression` and `RefKind` |
| IL arithmetic, checked/unsigned variants and conversions | Exact primitive `TypeId`, `CheckedMode`, signedness and arithmetic/conversion node |
| `call`, `callvirt`, `constrained.` | Exact call target, dispatch kind and constrained receiver type; no repeated overload resolution |
| `box`, `unbox`, `unbox.any` | Typed box/location/value-copy operations; Nullable boxing uses its underlying type |
| Branch/switch/leave/return | Region control plan and explicit exit path; no late printer invention of cleanup |
| Catch/filter/finally/fault clauses | Owned exception regions and ordered handlers, with dynamic invocation identity |
| Synthesized closure/state-machine field and body | Ordinary type, field and method definitions with compiler-generated provenance |

The broad experimental compiler retains typed stack inputs and per-node before/after
types. R2-L16 separately executes a real transport-to-canonical adapter, the actual
compiled C03 declaration assembly, an independent verifier and a C03-only consumer
for the named loop/ref/filter/finally/async corpus. Section 13 fixes that algorithm
and its limits. It is not full coverage of every record in this table. The
declaration assembly in [public-contracts.md](public-contracts.md) is the product
boundary; broad typed-CFG success is never substituted for canonical verification.

### Decoder and verifier contract

`IStaticIlVerifier.Verify(DecodedIlMethod, ISymbolResolver, CancellationToken)`
consumes decoder output, not an already trusted `BoundModule`. The input includes
code size, max stack, exact signature, locals, init-locals flag, decoded
instructions with offset/next offset, typed/token operands, raw EH intervals and
binary origin. Checks precede semantic import:

- Every instruction and operand fits the body; every branch enters an instruction
  boundary; prefixes remain attached to their consuming instruction.
- Every worklist edge has a compatible stack height and verification category.
  Managed references retain element type and lifetime; value and reference joins
  are explicit. Numeric CLI stack categories do not erase managed widths.
- Calls consume the selected parameter/ref signature and optional receiver;
  returns satisfy the declared return/ref shape. EH entries have the prescribed
  exception stack or empty cleanup stack.
- Protected-region entry, `leave`, filter return and cleanup exit are validated
  separately from ordinary branch reachability.

The current experiment validates a bounded subset of these rules. Full malformed
PE, modifier, prefix and region validation remains an explicit research obligation;
valid Roslyn output is not evidence that malformed inputs are rejected correctly.

## 3. Values, locations and exact call boundaries

A generated function has a receiver, formal argument storage, constructed type
arguments and method arguments. Loads/stores and returns use the **declared managed
type**, because CLI stack `int32` can carry Boolean, Char, signed or unsigned values.
For example, `ldc.i4.m1; ret` from a UInt32 method must return 4294967295, not -1.
This normalization is separate from checked arithmetic, which must throw before a
store can wrap a value.

Struct copies recursively copy value fields and retain reference fields. A boxed
struct has its own identity and mutable payload; an interface call on the box
receives a location into that payload. `unbox` returns that location, while
`unbox.any` returns a value copy. Readonly receivers use Roslyn's emitted defensive
copy, which is then preserved by the location importer.

A managed location has typed get/set operations. Array locations capture their
array and index once; they must not close over reused emitter scratch variables.
Static storage and cctor state belong to the **constructed** descriptor, so
`Counter<int>.N` and `Counter<string>.N` remain independent.

External value types register an exact type policy. An enumerator policy copies
its position/version/current state while retaining its collection reference.
Returning the same opaque object is not an acceptable substitute for mutable
struct copying. Registered virtual/interface slots map to exact member identities;
this also handles a constrained call to an external value type's `ToString`.

## 4. Managed helpers, native boundaries and metadata

A helper binding is keyed by the exact open member definition; generic arguments
remain explicit. Its call contract is conceptually:

```csharp
RuntimeMemberImplementation Resolve(
    SymbolReference member,
    ImmutableArray<TypeId> typeArguments,
    ImmutableArray<TypeId> methodArguments);
```

This is algorithm notation, not another public declaration; RuntimeContracts.cs
in the complete core contract is authoritative. The invocation receives receiver,
already ordered arguments, generic context and
call-site origin. A managed helper participates in managed exception search.
A foreign call/entry uses JS-C06's barrier and value conversions. Explicit bindings
can replace a generated facade's .NET reference body; provenance names every
replacement. This permission cannot replace arbitrary user code or oracle results.

Source metadata is read from the emitted assembly: types, methods, properties,
accessor identities, fields and recursively decoded custom-attribute values.
Array-valued attributes must not leak reflection provider objects into the model.
Binding generation uses these facts rather than guessing names from source text.

## 5. Two-pass exceptions in generated control flow

Every active generated invocation records its current protected location. Before
unwinding a generated finally, the shared search examines the innermost eligible
handlers, then callers. Filters execute before pending cleanup. A token records
original exception and selected **dynamic** invocation/handler; propagating it
must not re-run filters.

The emitted dispatcher catches a transfer, determines the cleanup exit path and
runs each cleanup once. `endfinally` continues that transfer; a new exception
replaces it and begins a new search. A filter executes under a search barrier:
its nested calls can use inner handlers and cleanup, but a filter failure cannot
reach the original exception's outer handlers.

Managed helper algorithms that own a catch must register an equivalent managed
activation. A native JavaScript `catch` around a comparer cannot replace this:
by then an outer C# filter might already have run. The collection BinarySearch
experiment exercises this helper/caller join through the same runtime protocol.

The static IL route imports Roslyn's **already transformed** async exception
regions. In particular, Roslyn may capture a pending exception, await cleanup and
then use ExceptionDispatchInfo to rethrow. Import, region conversion and runtime
completion must preserve those observations; they cannot infer timing from the
source's lexical nesting alone or resynthesize a different state machine. Generated async bodies contain the synthetic completion catch,
which faults the builder before a caller's filter can observe an un-awaited Task.

## 6. Task, awaiter and iterator protocol

The experiment's Task facade has pending/succeeded/faulted/canceled state, typed result,
original exception and registered continuations. `GetResult` starts a managed
throw only when the caller actually observes a fault. A completed await performs
no unconditional Promise suspension. An incomplete await registers the generated
state machine's next MoveNext turn; only that turn's activation segment is active.

ValueTask and custom awaiter paths remain separate contracts. The generated
custom-await probe exercises its actual constructor, GetAwaiter, IsCompleted and
GetResult methods. TaskCompletionSource completion resumes an actual generated
consumer. The additional async-iterator increment uses actual generated IValueTaskSource
implementations and ManualResetValueTaskSourceCore calls, with cancellation and
async disposal. Full context scheduling, async-void host delivery and custom-builder
coverage remain independent obligations; they cannot inherit these results.

Synchronous iterators use Roslyn's actual generated class, state field,
GetEnumerator, MoveNext, Current and Dispose. The public IEnumerable interface
calls resolve through the same slot system as normal classes. Creating the
iterator does not execute its body; breaking a generated foreach invokes its
actual generated Dispose path.

## 7. UnsafeAccessor synthesis

Runtime pin `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`,
[UnsafeAccessors.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/tools/Common/TypeSystem/IL/UnsafeAccessors.cs),
`TryGetIL`, `DoesMethodMatchUnsafeAccessorDeclaration`, `TrySetTargetMethod` and
`GenerateAccessor`, supplies the static adapter algorithm. The source is MIT.

Resolve attribute kind/name, target type and exact signature first. Constructor
access becomes `newobj`; an instance method uses `callvirt`; static method uses
`call` and omits the first target-type placeholder argument; fields use `ldflda`
or `ldsflda`. The resulting nodes enter the ordinary importer/backend. The five
kinds have a real .NET-versus-generated-JS probe, including an init setter.

The experiment currently resolves source targets and the exercised signatures.
UnsafeAccessorTypeAttribute replacement, all custom-modifier ambiguities and
complete generic-constraint diagnostics are not yet accepted. An init setter's
execution order is owned by the generated caller; synthesis must not move it into
construction or bypass the setter body.

## 8. Span, InlineArray, managed references and arrays

A managed location carries referent type, get/set operations and storage identity:
owner plus a stable field/index path. Repeated references to the same local,
argument, object field or array element compare equal; different locations do not
become equal because both lack an array marker. Null references carry a distinct
null-location fact and throw when dereferenced. Offset operations are legal only
for declared contiguous storage. An unsupported layout is diagnosed instead of
inventing a numeric address for an arbitrary JS object.

InlineArray metadata retains its actual element count, including external
`System.Runtime.CompilerServices.InlineArrayN<T>` types emitted by Roslyn. The
backing slots use element-wise value copies. Span/ReadOnlySpan is a value descriptor
containing base location, element type and length; copies share the same referenced
storage. Slice checks start/length before constructing another descriptor. A
single-byref ReadOnlySpan constructor has length one. CollectionBuilder receives
the generated descriptor through the same ordinary static-call mechanism.

Byte arenas use explicit bounds, little-endian typed reads/writes and declared
primitive widths. Same-width primitive Unsafe.As reinterprets bits through typed
storage; it does not numerically convert the value. Full unmanaged layouts,
unaligned operations, stack lifetime diagnostics and host shared-memory layouts
remain separate verifier/runtime work. The current bounded arena allocation cap
is a research host policy, not a claim about CLR physical stack allocation.

Arrays retain actual element type and rank. Covariant vector stores validate
against that actual type. A writable element reference requires the exact element
type; a readonly IL prefix remains attached to its ldelema operation. Constructing
a writable Span over a covariant array likewise checks the actual element type.
Rectangular arrays use lengths/row-major strides and one typed element store;
Get/Set/Address and dimension bounds remain distinct from jagged vector access.
Field-RVA initialization reads elements at their actual width, including UTF-16
char units, instead of treating every initializer as bytes or Int32.

## 9. Async state storage, value-task sources and cancellation

The builder's first incomplete await creates stable state-machine storage. For a
class state machine the cell retains its instance; for a struct it contains the
value copy and shared builder task required by the generated protocol. Later
MoveNext turns reuse that cell. Retaining a transient local's getter is incorrect:
Roslyn can reuse that local after registration. A class receiver is dereferenced
before its method body; a value receiver remains a managed location.

The Runtime algorithms are pinned to
[`ManualResetValueTaskSourceCore<TResult>`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Threading/Tasks/Sources/ManualResetValueTaskSourceCore.cs),
[`AsyncIteratorMethodBuilder`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Runtime/CompilerServices/AsyncIteratorMethodBuilder.cs),
and [`AsyncTaskMethodBuilder<TResult>.SetException`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Runtime/CompilerServices/AsyncTaskMethodBuilderT.cs).
The MIT source is an algorithm authority, not a claim that all its threading and
context machinery has already been ported.

Manual-reset sources keep short version, result, captured exception, completion
state, continuation/state and asynchronous-continuation policy. Reset increments
the version with Int16 wrapping and clears the previous operation. GetStatus
validates the token. GetResult follows the source's failure ordering; a captured
error is rethrown through the shared exception protocol. OnCompleted rejects a
second pending continuation. Registration after completion queues its continuation
to avoid a synchronous recursive stack dive. ValueTask retains source+token,
Task or direct result as distinct representations and invokes the actual generated
IValueTaskSource interface slots.

CancellationToken copies retain source identity. Token registrations are removed
and release callback/state roots on disposal. Cancel marks the source canceled
before callbacks, runs live registrations in LIFO order, and records callback
errors under a real managed catch when aggregation is requested. Register on an
already canceled token invokes immediately. Async builder SetException classifies
OperationCanceledException into canceled Task state while preserving its original
exception/token. The reference algorithms are
[`CancellationToken`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Threading/CancellationToken.cs)
and [`CancellationTokenSource.Register/ExecuteCallbackHandlers`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Threading/CancellationTokenSource.cs).

A native pending operation returns the same Task facade. Its Promise callbacks
enter through the foreign boundary and complete that Task once. A token-to-Abort
adapter registers a callback, invokes the host abort under a foreign-call barrier,
then unregisters on completion/disposal. Canceling the wait must preserve the
managed token and canceled status; matching a native error message alone is not a
cancellation contract. Root-owned HTTP/codec experiments exercise this join.

## 10. Structured emission, body roots and artifact validity

The experiment builds successor edges from owned typed blocks. Tarjan components
identify cycles. Acyclic methods can emit nested branches. A single loop is
eligible only if it has one external entry and one exit and removing its header
leaves an acyclic component; internal backedges become labeled continue and the
exit becomes break. EH is not reconstructed by this pass. The source-size estimate
rejects cloning over 105% of the equivalent dispatcher estimate, with a separate
bound of eight emitted occurrences per source block. The fallback remains explicit
and its count is reported.

An optional root set selects static executable bodies. Direct calls, delegate
function targets, triggered cctors, virtual/interface slots and all callback slots
of allocated types enter a fixed-point worklist. Explicit reflection type roots
retain their members. An unresolved reflection lookup without retention policy is
a deterministic link diagnostic; an open-world request conservatively retains all
source methods. Type/method headers remain metadata even when a body is pruned.
This bounded policy is not complete production reflection/DCE analysis.

The runtime manifest contains only operational type/method/EH metadata. Full
operation trees, stack states and origins remain sidecars. Each compilation writes
to its own staging directory; publication is marked complete only after all
artifacts and provenance are present. A failed attempt marks the output invalid
and retains its stage for diagnosis; an older generated file cannot establish
success. The runner now verifies the publication/provenance/run ID and every
claimed artifact plus transitive runtime/provider hash before starting either
oracle or JS execution. Incomplete, altered or stale runs fail with the explicit
KJSVALIDATION0001–0004 boundary errors. Provenance hashes source, compiler implementation, binding manifests and
the statically discoverable local module import/require closure. Provider AST
BigInt payloads are tagged and source maps are separate from syntax dumps.

Actual member-invocation traces record exact final target, closed generic context,
implementation kind and count. This proves an invocation attempt occurred. It is
neither success evidence nor branch/assertion coverage, and calls internal to a
ported JS helper are not fabricated as public C# member invocations.

## 11. Native argument presence before Emit

Pure IL can erase the distinction between an omitted optional argument and an
explicit default value. The selected method and emitted constant can be identical,
while native JavaScript arguments.length remains observable. PDB spans do not
supply a reliable one-to-one mapping when several calls share a source statement.
The source boundary therefore captures IArgumentOperation.ArgumentKind, original
parameter ordinal, source evaluation ordinal and presence before Emit.

The current additional experiment creates an exact attributed trampoline for an
ordinary static native import. The invocation retains its original argument list;
Roslyn binds that call again, preserving named-argument evaluation. Metadata stores
a stable call-site ID, original symbol, native import payload, per-parameter
presence and original source span. The .NET trampoline calls the original facade;
the JS intrinsic importer consumes its metadata and removes the wrapper at the
native boundary. Generic/ref/conditional-access/params shapes require separately
implemented adapters and deterministic diagnostics until tested. The interop ledger
owns the actual positive and negative results; merely implementing the rewriter
is not an accepted C06 semantic result.

The complete C02 carrier contract uses SourceTypeReference and
SourceMethodReference with stable SymbolReference ownership, not pre-Emit local
TypeIds. SourceSemanticPlans owns its ModuleIdentity, source files and origin table;
SourcePlanConsumption records the imported PlanOwner/node plus explicit source-type
to imported-TypeId mappings. A defaulted argument has SourceOrdinal=null, because
it has no source evaluation. Expanded items can share a ParameterOrdinal. Carrier
identity, payload/source hashes and every consumed use are checked without PDB
position matching. R2-N10 in the interop ledger has 11 generated presence scenarios
and 13 original-versus-rewritten .NET oracle requests; these are separate from
this language ledger's scenario total.

## 12. Exact dispatch and managed dynamic libraries

Closed interface matching compares the interface definition plus all constructed
arguments before selecting its MethodImplementation. Selecting a generic override
also supplies that declaring type's substituted context; method arguments remain
separate. `ldvirtftn` resolves the target when the delegate is created. Delegate
identity contains nominal delegate type, target identity, actual method and both
closed contexts. Combine requires matching nominal types; Remove searches for the
last equal invocation subsequence and returns the original object if none matches.
The mature source is [Delegate.CoreCLR.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/System.Private.CoreLib/src/System/Delegate.CoreCLR.cs),
Equals/CombineImpl/RemoveImpl, DS-36. Actual generated field-event accessors retain
their CompareExchange<T> loop; the tested helper supplies single-agent reference
comparison, not a claim about shared worker objects.

Reflection lookup uses retained managed metadata and BindingFlags/signature rules.
An invocation allocates typed argument storage, converts/unboxes arguments,
provides managed locations for ref/out and calls the exact generated target. Its
own managed exception scope catches target failures and produces
TargetInvocationException; the wrapper's caller filter must not run prematurely.
Copy-back occurs on the successful invocation path, following
[MethodBaseInvoker.CheckArguments/CopyBack](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Reflection/MethodBaseInvoker.cs),
DS-35. That algorithm is a C05 library adapter; it does not require CLR handles.

Expression factories produce typed nodes with parameter identity, variable cells,
operator/conversion kinds and exact MethodReferences. The tested interpreter uses
these typed nodes, managed arithmetic/locations and the same call/exception ABI,
without eval or Function. The source model is Runtime
[LightCompiler](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Linq.Expressions/src/System/Linq/Expressions/Interpreter/LightCompiler.cs),
DS-33. General capture/loop/try/ref families remain task work; the bounded library
interpreter is not the ordinary language backend.

Actual Roslyn dynamic call sites retain Binder operation/context/name, argument
flags, named positions and expected return type. The rule builder chooses among
managed metadata candidates using compile-time argument type when its flag requires
it, otherwise the runtime managed type. Guards distinguish closed managed types;
checked arithmetic and explicit conversion use the semantic helpers. Named operand
effects occur in the generated caller before formal reordering. DS-21's
[RuntimeBinder](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/Microsoft.CSharp/src/Microsoft/CSharp/RuntimeBinder/RuntimeBinder.cs)
and CSharpArgumentInfo supply the rules. The current research Map has no eviction
bound and implements only the recorded shapes. JS-DYNAMIC-BINDER must finish
bounded rule caches, inference/ref-out/custom operators and the complete binder
surface; unknown shapes never become unchecked JS member access.

## 13. Executed canonical freeze algorithm and resolver closure

R2-L16 uses the existing compiled C03 types, without adding an alternate IR model.
The provider materializes actual BoundModule records. A separately compiled .NET
verifier reads them; an independent static JS emitter consumes their verified
region tree. The original IL opcodes and typed CFG bodies are absent from that
consumer's input. This establishes the tested canonical seam and requires no C03
declaration change.

The reproducible import algorithm is:

1. Read actual PE/reference ownership for types and members. Intern semantic types
   with primitive widths, defined symbol/module ownership, generic arguments and
   reference shapes. Preserve exact closed method references. Source and binary
   origins stay associated with each emitted operation. An unresolved type-parameter
   owner is rejected rather than invented from a bare !0 spelling.
2. Give every CFG leader a canonical BlockId. Allocate a typed merge local for each
   incoming stack position and place ordered Store operations on each predecessor
   edge. Handler/filter entry exception locals are explicit. Argument and local
   addresses become locations; indirect accesses become Load/Store. No stack opcode
   reaches the consumer.
3. Build nested EH intervals. Group ordered clauses sharing one protected range;
   determine nesting inside protected, filter, catch and cleanup arms. Materialize
   TryStatement/ExceptionRegion and separate catch/filter/finally/fault bodies.
   A filter's endfilter integer truth is normalized to a Boolean expression and
   named by FilterPlan.BooleanResult. It never becomes method Return.
4. Recover the tested natural pre-tested loop only when the backedge/entry/exit and
   empty merge stacks are proven and no EH boundary is crossed. Create LoopStatement
   with separate condition/body/increment regions. Other legal control remains
   labels/gotos in the affected region. The full dominator/SCC algorithm is owned by
   JS-JS-AST and consumes the same canonical structure.
5. Compute each outward Goto's inner-to-outer ExitRegions. The verifier additionally
   records the active arm identity—protected, filter, each catch, finally or fault.
   A branch into another arm is illegal even if its ExceptionRegionId is identical.
   Source and target paths must satisfy both checks before emission.
6. Calculate conservative effects from semantic operations: Load includes Read and
   Throw; Store includes Write and Throw; calls include Unknown/Throw and their
   binding-specific effects. Actual builder scheduling calls carry Suspend.
   Normalization turns CLI Int32 Boolean returns into typed Boolean operations.
   Unsigned/unordered comparisons require an explicit correct semantic operation;
   unrepresented cases are rejected instead of losing the unsigned rule.
7. Validate exact node/type/member ownership, call ref kinds and argument order,
   location categories, typed control/filter results, source spans, EH transfer
   paths and minimum effects. The tested verifier is bounded; full IL/lifetime/
   all-node validation remains JS-STATIC-IL-IMPORT and JS-IR work.
8. Bind the acceptance proof to canonical bytes, the exact-member catalog bytes
   and Contracts.dll. The consumer verifies all hashes before loading. Replacing a
   signature catalog after verification is a refusal, not a permitted resolver
   update. Call lookup compares full ModuleIdentity/SymbolKey and closed arguments.

The catalog is concrete semantic-query resolver material: source definitions and
referenced signatures originate in actual emitted metadata, and type ownership
comes from real source/runtime module identities. The accepted unit is therefore
BoundModule **plus** its verified resolver/reference closure. An external call's
signature is not invented from a JS function. The current research runtime adapter
uses flat textual member keys; it explicitly refuses two different consumed
module identities that would collide. General cross-module execution belongs to
the planned identity/linker ABI and is not accepted by this bounded consumer.

The consumer lowers these canonical statements directly to static JS operations.
It derives handler/filter/cleanup activation ranges from the region tree, emits
location helpers and exact managed calls, and uses the shared two-pass EH ABI.
It imports actual synthesized MoveNext fields/calls and completion catches; it
neither resynthesizes async nor treats each Task as a JS await. Its local dispatcher
is generated control flow, not a bytecode interpreter. Two Babel formatting modes
exercise printing; they are not two optimization algorithms.

The tested result is 9 methods, 337 expressions, 40 RegionBody records, five try
records, one natural loop, one filter and two scheduling effects. Eighteen input
observations and three controlled suspension snapshots match .NET, and fifteen
adversarial boundary inputs are rejected. The full fixtures, exact observations
and remaining boundaries are in R2-L16 of the validation ledger.

## 14. Floating negation and the raw-value boundary

The R2-L17 source-port counterexample is repaired at the typed unary operator.
Single/Double negation flips the sign, including zero and NaN. The experimental
Number route emits true unary minus, with Single rounding, instead of `0-value`;
integer checked/unchecked lowering remains separate. A raw-bit value negates by
XOR with its width's sign mask and never enters Number merely to flip that bit.
DS-38 records the same distinction in the pinned JIT implementation.

The selected target representation carries width and exact bits through copies,
fields/arrays, generic dictionaries, typed boxing and observable ref-unbox stores.
Arithmetic/conversion is an explicit boundary with its own quieting, payload,
rounding and invalid-result policy. Number erasure is permitted only after
observability analysis; producer transport must retain exact words regardless.
At the round-two checkpoint, the isolated Single carrier supplied a 550-input
model/oracle comparison while the shared prototype still failed two signaling-NaN
direct-roundtrip cases. R3-L01 subsequently repaired the shared representation and
ran those same 550 inputs through actual Emit/import/generation, alongside the
unchanged 48 + eight failure controls and separate Double/Half/conversion groups.
[The round-three ledger](language-validation-round3.md#3-raw-ieee-values-repair-and-retained-boundaries)
records the exact algorithms and remaining boundaries. Production JS-NUMERICS and
JS-LOCATIONS acceptance still requires these generated regressions, including
exact storage/box/ref bits rather than normalized NaN comparisons.

## 15. Current implementation work still open

The next increments must expand remaining compile-time/runtime rows, full layouts
and suspension safety, custom builders/context, the remaining dynamic-library
families, cross-module identity, exact floating storage and canonical/IL verifier coverage. The bounded
canonical seam has now executed; it does not accept every opcode or region shape.
Actual C# breakpoint/value/throw mapping and explicit generated-control attribution
have separately passed the root-owned toolchain experiment; its ledger owns those
results. A map of internal generated text alone is still not C# debugging evidence. The new body-root and structuring probes cover only the stated algorithms;
broader optimization and its invalidation rules require their own correctness tests.
The [round-two evidence ledger](language-validation-round2.md) retains its historical
observations. The [round-three ledger](language-validation-round3.md) records later
repairs, independently reviewed combinations and their explicit remaining limits.


## 16. Reviewed TypedReference and constrained-call increment

The ordinary static importer now decodes mkrefany/refanyval/refanytype into typed
location/descriptor operations. It retains actual byref-like metadata, checks
exact operand categories and rejects forbidden boxing/arrays. A refanyval location
has Read and Throw effects. The library carrier, MakeTypedReference field traversal
and ToObject snapshot use the same managed locations and copying rules as ordinary
fields, refs and boxes; they do not invent native addresses. The reviewed 116-input
subset and distinct source/PE/ILVerify boundaries are R3-L13, not public C03 support.

The shared call path additionally handles exact primitive Equals(Object), the
constrained value fallback and virtual field equality on boxed copies. For a
constrained reference receiver, the dereferenced value must be nonnull before
instance dispatch. The observer separately follows boxed runtime type and public
inherited fields. R3-L14/R3-H01 retain the original failures and independent
counterexamples; the 3,079-input shared combination is documented in ledger §23.


## 17. Shared stack, field and expression-boundary increment

The next reviewed shared checkpoint combines proven-zero pinned-reference clearing
with opcode-selected i4/i8 comparisons. Both static emission forms use the same
null-aware truth rule; opaque address comparisons against zero retain the reviewed
unsigned semantics and explicit signed-address capability boundary. The comparison
helper normalizes integral stack bits without truncating floating operands.
Nullable expression comparisons resolve their underlying type and lifted null
semantics before selecting that helper.

Field ldtoken materialization freezes the caller's resolved generic context.
Exact FieldInfo/GetFieldFromHandle and Expression.Field paths consume typed owner
metadata, including Runtime's System.__Canon form for shared instance fields,
exact static fields and target checks. Field-location reads use the selected
field policy. TypeHandle roundtrips and default-handle-to-null behavior are tested
independently of managed-vararg execution.

The bounded expression-library plan preserves original boxed Constant.Value,
per-Compile primitive capture and Runtime's per-invocation BoundConstants cache.
Every access edge contributes to the reference count; box identity and declared
type select a cache group. Nested lambdas own their entry caches, while a directly
invoked literal lambda contributes to its caller's scope. These rules were repaired
against retained independent counterexamples and actual source execution, including
interpretation-mode and mutable-box timing controls. They do not complete the
unimplemented expression factories, EH/loops/provider translation or every
reflection/handle branch.

R3-L15/R3-L16 now share ordinary runtime `d3ac68d1`. Forty-four positive publications
recompile 5,679 requests per output: both variants match actual .NET raw results,
with zero EH frames after each invocation. Fifteen original PE and nine C# source
negatives retain exact diagnostics; three signed-address capability observations
are kept separate from positive equivalence. All forty-five executable publications
pass freshness checks. The original 51 refanyval Read+Throw annotations remain.
[Ledger §25](language-validation-round3.md#25-stack-comparisons-field-context-and-expression-constant-timing)
records full hashes, source authorities, the independent 2,543-input candidate
review and the shared combination. No managed-vararg delta or new public C03
admission is included, and production task authorization does not change.

## 18. Reviewed private invocation and primitive-storage increments

R3-L17 preserves each dynamic call site's typed argument facts before inference,
applicability and better-member selection. Named argument mapping retains source
evaluation order, ref/out retains real locations, and return conversion uses the
selected member and delegate result types. The generic inference subset follows
array and inherited-interface bounds with declared variance. Selected constraints
are checked after overload selection. Nullable boxing and Runtime's signed-target
preference table were repaired against retained independent counterexamples.
Exact Int32 comparison slots supply the dependency actually reached by the repaired
nullable-interface calls.

Type.Name now requires the producer's simpleName fact rather than parsing an
internal key. The host also supplies abstractness and public parameterless
constructor facts without claiming completed new()/unmanaged constraints. Those
facts are obligations for every metadata producer, including scoped assembly
hosts. The 157-input private candidate is independently rerun and reviewed;
optional/params, full accessibility/hiding, remaining dynamic operators,
SetIndex, full DLR caching and public C03 admission remain separate work.
[Ledger §26](language-validation-round3.md#26-dynamic-invocation-inference-and-authoritative-names)
records the exact failure controls, source authorities and review identity.

R3-L18 gives primitive managed storage live typed byte views. Storage element
width, access width and byte offset are separate facts. Loads read current cells;
partial stores update only affected bytes through the original array or scalar
location. Raw IEEE payloads and ordinary-write alias visibility survive those
views. Reference formation performs no load, so null and one-past aliases remain
formable. Both pointer addition orders and same-owner byte differences are
implemented alongside the prior zero-address rules. The exact byref
Unsafe.ReadUnaligned intrinsic delegates to this typed load.

The root-owned memory candidate passes 359 requests in nineteen same-PE
publications. Its independent review distinguishes actual reexecution of the
212-input first repair and sixteen new controls from verification of all final
359 raw records and gates. The Linux x64 primitive-storage scope excludes a claim
of general aggregate/union/reference layouts or arbitrary physical addresses.
[Ledger §27](language-validation-round3.md#27-live-primitive-byte-views-and-access-width)
retains those limits and the one-key intrinsic boundary. Those private results
keep their identities. The separately reviewed composition now freshly executes
63 affected publications / 8,547 requests per output as specified in
[ledger §29](language-validation-round3.md#29-affected-regression-on-the-resumed-combined-core).
That finite combination does not refresh every older shared publication.

## 19. Hash layout production and scoped metadata closure

R3-L19 adds the private implementation specified by
[ledger §28](language-validation-round3.md#28-primitive-and-default-value-hashing-layout-discovery-and-scoped-composition).
Keep primitive hash arithmetic, default value strategy, layout production and
module admission as distinct responsibilities. The private layout record is an
internal input to the named Linux x64 runtime profile; it is not a silent change
to the public C03 declaration or wire version.

### 19.1. Internal layout record and producer

Produce one row per closed nominal value type. Its required content is:

| Field | Derivation / purpose |
| --- | --- |
| key, definition | Existing closed type identity and open definition, preserving assembly/load scope |
| size, declaredStorageSize | Actual managed sizeof(type) and sum of actual field storage sizes |
| declaredFieldSize | Pinned hash-profile declared-field contribution sum, independently computed |
| hasOverlaidField, notTightlyPacked | Pairwise field extent overlap; size versus declaredFieldSize or overlap |
| containsReferences, isInlineArray | Recursive managed reference containment and actual InlineArray attribute |
| overridesEquals, overridesGetHashCode | Exact virtual Object base slot and signature, excluding hiding/overloads |
| hashMethod | Selected exact method identity, retaining the declaring context |
| fields | Native metadata order; exact field identity, substituted type, offset, size, scalar/reference/Single/Double/value kind and hashSizeContribution |

For the pinned MethodTableBuilder, ordinary nested value fields contribute one
to declaredFieldSize; other selected categories contribute their scalar/pointer
width after enum-underlying normalization. Never substitute declaredStorageSize
for that sum. Keep actual size/offset data available for bytes even when the
hash-specific packing predicate is false. Validate nonnegative extents and reject
any extent outside the containing size before a byte operation. Static fields do
not participate. The Linux probe obtains sizeof and field-address differences
through isolated metadata-only DynamicMethods; it does not call a user constructor
or GetHashCode to infer these facts.

Initial declared-type enumeration is insufficient. For each actual referenced
closed MethodSpec, read IL operands and local signatures with the resolved
declaring-type arguments and method arguments. This discovers a closed wrapper
that exists only inside a generic body. The following is the checkpoint-eight
producer algorithm. Section 20 replaces its containment heuristic and premature
visited marking with parameter-position flow and successful-context tracking:

```text
queue = referenced closed method contexts within the admitted owned set
seen = empty set of resolved MethodBase contexts
while queue has a context:
    skip an identical context already in seen
    detect a repeated method definition with a strictly expanding type argument
    if expanding: record a deferred generic-layout requirement and stop this edge
    otherwise resolve only body metadata under the closed context
    collect resolved value types and recursively their instance-field value types
    enqueue newly discovered closed contexts in the same admitted owned set
emit closed layout rows without replacing the original generic executable bodies
```

The ordinary producer's owned set is its assembly. A scoped producer uses all
explicitly selected assemblies at both queue seeding and successor admission.
Calling an external selected generic method is therefore allowed to discover
another selected assembly's type argument and wrapper body. Framework assemblies
outside that set are not recursively imported as user bodies. A visited set only
solves repeating identical contexts; expanding generics require a runtime layout
dictionary and remain explicitly deferred by this bounded producer.

### 19.2. Default value helper lowering

Preserve GetHashCode's exact intrinsic/root signature after ordinary virtual
resolution. Source overrides, explicit implementation maps and true virtual slots
retain precedence. For a builtin primitive, apply its exact arithmetic; for a
present Nullable, retain the underlying location for constrained mutable calls;
for a default value type, require its closed layout row. Missing layout is an
explicit compiler/runtime dependency failure, not object-shape hashing.

The helper has separate public `canCompare` and internal recursive `canFast`
entries. Public access checks the existing per-type checked cache, then rejects a
cold actual InlineArray. Internal probing may cache a false InlineArray result.
No failed public cold check writes a cache entry. Default Equals and GetHashCode
share this state. Fieldwise Equals obtains ordinary stored values, boxes value
copies and invokes the actual virtual Equals slot; reference fields retain their
referents. Static Object.Equals's identical-reference shortcut remains outside
the instance ValueType body.

Fast hash admission requires the complete profile predicate in ledger §28.
For nonfast types, traverse native instance fields in order: skip null references,
otherwise select reference hash, floating hash, scalar bytes, nested fast bytes,
nested boxed override or a committed recursive nested strategy. A nested None
ends selection. Write integer bytes little-endian using exact storage widths;
opaque managed addresses have no invented integer representation. The source port
uses the pinned HashCode accumulator and a runtime-local nominal token before the
selected data. Seed and token are runtime leaves; raw cross-process hash equality
is not an acceptance condition.

### 19.3. Multiple producer and module composition gate

The ordinary host supplies simpleName, isAbstract and
hasPublicParameterlessConstructor on both owned definitions and external headers.
The scoped host preserves those fields and all layout rows. Its eleven adapter
splices must each match exactly once; stale source anchors reject the build. The
module-initializer splice anchors the complete owned type-record prefix, so a
newly inserted metadata field cannot silently remove initialization associations.
The two selected-owned discovery checks are counted separately from those eleven
existing adapter operations.

The module merge performs four explicit joins:

1. Owned definitions and executable methods require unique scoped identities.
2. External headers admit an identical duplicate and reject a different row;
   an owned definition cannot also survive as an external header.
3. Layout-aware input requires a valueLayouts table from every module. Union all
   closed keys; identical rows collapse once, while any structural difference
   rejects. Compare ordered fields as well as aggregate flags and sizes.
4. Preserve every owning module's initializer association and dependency edge.
   A merged module's first table or first initializer cannot stand for all inputs.

Rebuild the changed producer and run real generated consumers after merging.
R3-L19 executes the three unchanged Facts PEs and three new Layout PEs, verifies
native-owned type enumeration separately, and preserves the actual old
assembly-only discovery failure. The six-module table mutation test is an
additional admission check; it does not replace those executions. Consumers bind
source, host binary, imported PEs, module graph, helper closure and outputs before
and after execution. Section 20 extends this private route with finite-context
discovery and a selected runtime layout factory. Public-contract admission,
remaining layout categories and broad external hash providers retain separate
implementation and acceptance obligations.

## 20. Physical size and on-demand closed generic layouts

R3-L20, recorded in [validation §30](language-validation-round3.md#30-physical-size-finite-discovery-and-on-demand-closed-layouts),
separates physical storage, metadata discovery and default-value hash policy.
The source authority remains Runtime
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, MIT, on the named Linux x64 profile.
This is an internal research extension. It changes no public C03 declaration,
wire version, task authorization or product implementation status.

### 20.1. Physical size is a closed-type requirement

The previous sum of instance-field widths misses nested padding, explicit field
offsets, declared class size, empty-value storage and InlineArray repetition.
Use the actual closed layout's positive physical size. A missing or damaged size
fails explicitly; it never falls back to declaredFieldSize or to a field sum.
Hash bookkeeping remains independent: a nested value contributes one to the
pinned hash packing test even when its physical storage occupies many bytes.

Primitive widths are exact-key entries. Reference, pointer, function-pointer and
admitted managed-reference storage slots use eight bytes under this profile;
this does not describe the size of a referenced object or its host address.
Both the size lookup and primitive-array storage lookup use Map entries rather
than inherited JavaScript object properties. Legal global type names toString,
constructor and __proto__ must reach their own value layouts. A structured array
of these values must retain its element-location path, not be mistaken for a
primitive DataView because an inherited property was found.

### 20.2. Discover finite substitutions without running user code

Keep generic executable bodies shared. The producer reads metadata under a
closed declaring-type/method context; it does not invoke the body to discover
types. Track formal parameter positions across every owned method transition.
Each source-to-target parameter edge records no dependency, a direct parameter,
or a parameter under a type constructor. Constant arguments introduce no edge.
Compose those relations along the path to a repeated method definition.

A cycle that contains a constructor edge identifies an expanding requirement.
Direct permutation cycles, finite rotations and paths whose dependence is cut by
a constant must not be rejected merely because one actual argument happens to
contain another actual argument at a different position. For example, swapping
Int32 and Wrap<Int32> is a finite permutation of two parameters.

The processed set contains only contexts whose metadata was successfully read.
A deferred context is recorded separately. If a later finite path reaches it,
read that context and remove its prior deferral. Marking a context visited before
deferral incorrectly blocks this later route. There is no arbitrary nesting
depth or closed-type count used as a semantic cutoff. Execution watchdogs bound
an experiment; they do not define which otherwise valid C# programs are legal.
Conservative discovery still hands genuinely runtime-created requirements to the
factory below instead of manufacturing a CLR-invalidity diagnostic.

### 20.3. Transport templates and native alignments separately

Preserve existing exact valueLayouts rows. Add two separate internal tables:

| Table | Required facts and ownership |
| --- | --- |
| valueLayoutTemplates | Owned open generic value TypeDef key and arity; layout kind; raw Pack and declared Size; byref-like and InlineArray facts; exact Object Equals/GetHashCode override slots; ordered instance field identities, open TypeRefs, FieldDef tokens and explicit offsets |
| valueLayoutAlignments | Closed, reference-free native key and actual field alignment; no inference from total size |

The producer obtains alignment using its own Sequential Pack=64 probe with a
byte prefix and a T field. A DynamicMethod computes the field-address difference.
This measures the native field-alignment requirement without calling a user
constructor or hash method. An independent C# probe in the fixture PE uses unsafe
addresses and sizeof to check these facts. Size and alignment differ: a Size=7
Int32 struct has physical size seven and alignment four.

The scoped join requires both new tables from every participating module. Union
by full scoped key; collapse equivalent duplicates and reject conflicts. A
template must join an owned generic value definition with the same arity,
byref-like/InlineArray facts and ordered instance field keys, names and open
types. FieldDef tokens must be safe integers in 0x04000001 through 0x04ffffff,
strictly increasing. RID zero is nil; a bitwise high-byte test also incorrectly
accepts values wrapped by 2^32. Alignment rows must join an exact reference-free
layout and supply an admitted power-of-two alignment; every such exact layout
requires its alignment row in this composition. These checks supplement the
existing definition, external-header, initializer and exact-layout joins.

### 20.4. Instantiate a layout only when its closed key is requested

Use one resolver for sizeof and default-value hash lookup. An exact closed row
always has priority. Otherwise consult a fully completed cached derivation, then
the owned open template. The admitted factory profile is reference-free,
non-byref-like Sequential generic values. Template presence alone does not admit
Auto, Explicit, reference-containing or byref-like runtime construction.

Substitute the actual type arguments through every field and compare the result
with the runtime descriptor's instance fields. Require matching field order,
identity and type, valid token range/order, exact arity, InlineArray metadata and
true Object virtual-slot flags. A hiding method is not an override. Static fields
do not contribute. Primitive and enum-underlying storage uses the named scalar
width/alignment. A nested value uses its complete physical size and either an
independently measured native alignment or the alignment of a completed derived
layout. Reference fields require the separate managed Auto-layout algorithm.

Port the following rules from classlayoutinfo.cpp and MethodTableBuilder:

1. Pack=0 selects the pinned DEFAULT_PACKING_SIZE of 64. For each instance field,
   cap its actual alignment by Pack, align the current offset upward, then add
   its full physical size with checked UInt32 arithmetic. Keep the maximum
   effective field alignment, with a minimum of one.
2. With nonzero metadata Size, use max(last field end, declared Size). Do not
   subsequently round this result to the field alignment. With Size=0, round the
   last field end to that alignment. Floor the completed extent at one byte;
   preserve a larger nonzero metadata Size even when there are no instance fields.
3. InlineArray multiplies the complete one-element instance size returned by the
   preceding rules by its element count. Preserve the pinned field-descriptor
   extent checks; do not substitute the unrounded raw field width.
4. Emit actual field offsets and sizes, plus the distinct hash contribution sum.
   These Sequential rows have no overlay. Their hash packing flag compares total
   physical size with that separate contribution sum. Copy actual override and
   InlineArray flags; do not guess them from names or object storage.
5. Cache a row only after its entire construction succeeds. Remove the active
   construction marker on failure; never publish a partial row or mark a deferred
   context complete. Successfully completed child rows may remain independently
   cached. Keep this layout cache separate from Equals/hash eligibility state.

The pinned implementations are
[managed layout](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/vm/classlayoutinfo.cpp),
[method-table construction](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/vm/methodtablebuilder.cpp),
[field alignment](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/vm/methodtable.cpp),
[default packing](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/vm/fieldmarshaler.h)
and [field extent limits](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/vm/field.h).
Known exact native layouts remain usable without pretending the factory has
implemented every possible category. A known reference-free child can supply
opaque size/alignment facts; broader child combinations require actual controls.

### 20.5. Admission and remaining work

Retain the original 32 recursive requests, 23 supplements and four alternative-
path requests. Add genuinely deeper instantiations rather than enumerating a
fixed set of closed types at build time. The new layout fixtures must distinguish
Size=5/7 from alignment four, nested/packed/empty values, true versus hidden slots,
and cold/repeated InlineArray calls. Match complete results and exception records
against each unchanged native PE in ordinary and scoped compositions.

Use independent native sizeof, field offsets, field sizes and alignment probes
for the actual rows produced at runtime; never feed those verification outputs
back into the JavaScript table. Preserve malformed-table failures separately from
valid C# behavior. Replay a failed construction to detect accidental cache
acceptance, and verify that an exact row wins over an unusable template.

Every changed composition owns its actual source/helper/host/PE closure and
affected execution records. A source-compile publication, a fresh PE import and
an existing static module with one rebound runtime import are different gates.
The complete language register, public C03 transport, arbitrary managed Auto or
Explicit construction, byref-like layouts, broad external generic types and
unrestricted physical memory remain independent obligations.
