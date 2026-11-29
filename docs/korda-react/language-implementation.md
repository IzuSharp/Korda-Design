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

The current experimental importer has typed stack inputs and per-node before/after
types; it does not yet serialize every canonical record above. The declaration
assembly in [public-contracts.md](public-contracts.md) is the product boundary.
A conversion test must validate the transport-to-canonical freeze mapping before
this experiment can be called a full implementation of that contract.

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

The invocation receives receiver, already ordered arguments, generic context and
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
success. Provenance hashes source, compiler implementation, binding manifests and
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

## 12. Current implementation work still open

The next increments must expand remaining compile-time and runtime language rows,
full layouts and suspension safety, custom builders/context, dynamic/expressions/
reflection, cross-module identity and canonical IR freezing.
The present Babel map still needs verification against actual C# spans; a printer
map for internal generated text is not C# debugging evidence. The new body-root and structuring probes cover only the stated algorithms;
broader optimization and its invalidation rules require their own correctness tests.
The [round-two evidence ledger](language-validation-round2.md) is the authority for
what has actually executed, including boundaries and failures.
