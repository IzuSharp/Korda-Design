# Compiler semantic IR and pass contract

**JS-C03, version 0.2.0 candidate.** This document specifies semantic invariants and algorithms between the frontend, lowerings, runtime, linker and backend. The complete declaration units in [public-contracts-core.md](public-contracts-core.md) are the sole C# boundary shapes; [public-contracts.md](public-contracts.md) records their compilation and ownership. All shared declarations live in the provider-free `Korda.JavaScript.Contracts` assembly. This is a product specification, not a claim that the research compiler already implements every canonical invariant.

The selected source pipeline is public Roslyn binding and source-plan capture → official `Roslyn.Emit` synthesis → verified static IL import → independent typed **region** IR → target semantic lowering → JavaScript AST → native JavaScript and declarations. The targeted source-operation route is retained for analysis and deliberately selected cases. Both must produce the same canonical `BoundModule`; a temporary stack/CFG experiment is not the canonical region contract.
The core is implemented in C# and contains no Roslyn, Kotlin, React, TypeScript
Checker or Babel object types. Those providers have isolated adapters. The
reason is semantic ownership: Roslyn binds C#, Kotlin supplies useful compiler
architecture, and the JS printer handles syntax after C# meaning has been fixed.

## 1. Source basis and non-interchangeable semantics

[Kotlin sources KS-01–KS-06](kotlin-sources.md) establish typed expressions,
symbol-owned declarations, separate source/KLIB and link/emit stages, explicit
phase ordering, and validation boundaries. KS-07–KS-10 establish graph-based
reachability and dependency-aware incremental work. These are architectural
references, not a replacement C# specification.

Roslyn's official `CSharpCompilation`, `SemanticModel`, `IOperation` and `ControlFlowGraph` capture JS-C02's bound source facts before emission. Stable source plans preserve native presence, external binding, Props writes and source intent that IL alone cannot reconstruct. Official emission supplies closure, record, pattern and state-machine synthesis. `JS-STATIC-IL-IMPORT` then verifies metadata, stack joins, exception regions and exact source-plan correlation while building the canonical IR; it is a compile-time importer, not an ordinary-code interpreter. [compiler-frontend.md](compiler-frontend.md) owns that route and its gates. The pinned source and local
semantic experiments are recorded in [dotnet-sources.md](dotnet-sources.md).
The adapter starts at operation bodies and initializers, not at an assumption
that each syntax node has a one-to-one operation. For example, a checked syntax
wrapper can have no direct operation even when the body expression carries the
correct `IsChecked` flag.

The public projection also has legitimate `OperationKind.None` cases. JS-C02's
versioned `SpecialOperationAdapter` handles a closed, source-verified syntax-kind
set using the containing body, typed child operations and public semantic queries.
It produces typed stack-allocation/arena locations, pointer operations,
`TypedReference(location, type)` and typed managed vararg packs. Bare `__arglist`
syntax returning no operation does not justify dropping the containing call.
Unknown projection shapes fail with an origin-bearing diagnostic; no private
Roslyn `BoundNode` enters this contract.

The IR must retain facts that a JavaScript AST alone cannot express:

- Exact overload and virtual/interface slot identity, including generic
  substitutions and constrained calls.
- Value versus location versus managed-reference results; C# struct copying and
  boxing; generic static state per constructed type.
- Checked arithmetic and the exact source numeric type, including `decimal`.
- Ordered evaluation, initializer execution and effects which may throw.
- First-pass exception-filter search before second-pass finally unwinding.
- Task/ValueTask and custom awaiter behavior, including synchronous completion.
- Source origins, external ABI decisions, portable API dependencies and retained
  metadata needed for reflection or generated serialization.

The Kotlin baseline and the independent full C# feature inventory are separate
inputs to scope. A Kotlin export restriction cannot remove an internal C#
feature from the target profile.

## 2. Ownership and public seams

Future product ownership is deliberately narrow:

| Owner | Future files | Responsibility |
|---|---|---|
| `JS-IR` | `src/JavaScript/Korda.JavaScript.Contracts/IR/Identity.cs`, `IR/IrModel.cs`; `src/JavaScript/Korda.JavaScript.IR/` | Sole owner of immutable shared IR declarations after Foundation handoff; schema, visitors, verifier and serialization implementation |
| `JS-LOWERING` | `src/JavaScript/Korda.JavaScript.Lowering/Pipeline/` | Pass registry, scheduling, capability transitions and diagnostics; not every semantic pass |
| JS-C02 frontend tasks | `src/JavaScript/Korda.JavaScript.Frontend.Roslyn/`; the static-import task's dedicated directory | Public binding/source plans, official synthesis, verified metadata/IL and region conversion; see the frontend ownership table |
| C# semantic tasks | Dedicated `Lowering/Numerics`, `Values`, `Generics`, `Exceptions`, `Async`, `Iterators` subdirectories | Implement their own lowering families without changing another family's files |
| `JS-JS-AST` / `JS-EMITTER` | `src/JavaScript/Korda.JavaScript.Backend/`, `packages/javascript/emitter/` | Final IR to provider-independent AST and isolated printer protocol |
| `JS-MODULE-LINK` / `JS-DCE` / `JS-INCREMENTAL` | `src/JavaScript/Korda.JavaScript.Linker/`, `Optimizer/`, `Incremental/` | Symbol resolution, reachability, dependency summaries and cache decisions |

The canonical `BoundModule`, declaration, expression, region, analysis and pass types are in [IR/IrModel.cs](public-contracts-core.md#irirmodelcs); IDs, references, origins, literal payloads and signatures are in [IR/Identity.cs](public-contracts-core.md#iridentitycs). `BoundModule.Metadata` is mandatory. Type/method/field accessibility, exact `MethodExecutionInfo`, field RVA data and custom modifiers are preserved, rather than reconstructed from public-name heuristics. `JS-FOUNDATION` seeds the declaration files once, then transfers complete-file ownership to `JS-IR`; consumers do not maintain competing shape copies.

`PublicAbiModel` is defined by JS-C06. It contains data, not a TypeScript or Babel
AST. `ExternalBinding` is a validated import/call/property description from the
same contract. React and npm libraries use these ordinary extension seams.

## 3. Identity, types and canonicalization

### 3.1 Stable external identities, compact local references

`TypeId`, `MethodId`, `FieldId` and `OriginId` are module-local interned indices.
They are never meaningful without their module. A cross-module reference uses
`ModuleIdentity` plus a canonical `SymbolKey`, followed by type/method generic
arguments. Stable managed identity consists of a declared compilation/load
scope, full assembly identity and logical module identity. A simple type name
is insufficient. The target profile, schema, runtime ABI, public ABI hash and
implementation content hash are separate compatibility/revision fields; none
changes a managed type's identity merely because a private body was edited.
Two different binaries claiming the same identity in one scope must resolve to
one declared artifact or produce a conflict diagnostic. They must not become
two silently distinct types by adding their content hashes to the symbol key.

`SymbolKey` records containing namespace/type chain, declaration kind, metadata
name, generic arity, parameter types and ref kinds, return/ref-return shape where
needed, and explicit-interface identity. It is a Korda canonical representation
derived from Roslyn's bound symbol; it does not serialize a provider object or
depend on a provider's private binary format. Store the canonical string/record
alongside its full SHA-256 identity so collisions or incompatible encodings can
be diagnosed. A full assembly identity disambiguates equal metadata names.

Parallel frontend workers may allocate temporary handles, but freezing a module
sorts canonical keys and rewrites references deterministically. No shared
incrementing counter may make serialized output depend on thread scheduling.
Declaration initializer order is stored explicitly and is **not** sorted along
with lookup tables.

### 3.2 Semantic type forms

The type table is structural data with these forms:

| Form | Required payload | Important invariant |
|---|---|---|
| Primitive | CLR semantic kind and width | `Int32`, `UInt32`, `Int64`, `UInt64`, native-sized integers, `Half`, `Single`, `Double`, `Decimal`, `Char`, Boolean and String stay distinct |
| Defined class/interface/struct/enum/delegate | Definition identity, constructed type arguments, nullability annotation where relevant | A class's object identity is not confused with a struct's value semantics |
| Type parameter | Owner identity, ordinal, constraint set, variance | Substitution is explicit; erased JS syntax cannot erase required runtime information |
| Array | Element type, rank, vector/non-vector shape | Rectangular arrays and vectors differ; covariance/store checks are explicit where required |
| Nullable value | Underlying value type | This is `Nullable<T>` behavior, not an optional JS property |
| Tuple | Underlying value-tuple shape, element names as metadata | Names do not change runtime type identity |
| Managed reference | Referent type, mutability/ref kind, lifetime scope | A reference is not a copied value or a raw address |
| Typed reference / managed vararg pack | Location plus exact type; ordered typed values/ref kinds for a pack | Preserve `__makeref`/`__reftype`/`__refvalue` identity and managed vararg type information; not an untyped JS rest array |
| Pointer/function pointer | Element/signature and calling convention | Capability requirements remain visible until a supported target-specific implementation is selected |
| Function/delegate signature | Parameter/ref kinds, return/ref return, generic context | A C# delegate can require multicast/equality behavior beyond a raw JS function |
| External host type | Binding identity, native shape, null/undefined policy | Structural host types do not automatically acquire a C# runtime class identity |

Nullability annotations and runtime nullability are separate. Nullable reference
warnings are frontend facts; nullable value representation is semantic. JS
`undefined`, missing property and `null` are distinct boundary states owned by
JS-C06. No core pass may globally equate them.

### 3.3 Literals

An IR literal carries exact semantic data: signed/unsigned integer bit pattern,
IEEE float bit pattern, decimal coefficient/scale/sign, UTF-16 character or
string units, enum underlying value, null or Boolean. Decimal and 64-bit integer
constants must never pass through a JSON number. Floating negative zero, NaN and
infinities must not be lost during serialization. A C# string literal also
retains its literal-interning operation: equal UTF-16 payloads do not justify
merging separately constructed managed string objects. JS-C05 owns managed
string identity, the literal/intern pool and any proven identity-unobservable
representation elimination. Native boundary crossings use explicit unwrap/wrap
conversions; internal text operations may access the payload under JS-C05's
identity-preserving rules. The JS wire adapter described in JS-C04 is responsible
for safely constructing provider literal objects after these semantic decisions.

## 4. Values, locations, effects and evaluation order

Every expression carries the canonical `ExpressionInfo` (type, value category, checked mode, effects and origin). Canonical `ArgumentBinding` records parameter ordinal and source order; `MethodReference` carries exact definition, type/method arguments, dispatch kind and constrained receiver. Their complete declarations are in [IR/Identity.cs](public-contracts-core.md#iridentitycs). They are shared records, not provider-owned operation objects.

`CheckedMode` records the bound operation's rule, including explicit unchecked
contexts; syntax inspection is insufficient. `EffectSet` includes at least
Read, Write, Allocate, Throw, Suspend, HostCall, TypeInitialization and
Unknown. A field read is not assumed pure if it triggers type initialization.
An unknown imported call is effectful and potentially throwing unless a trusted
binding contract establishes a narrower effect. Effects are conservatively
joined and may only be narrowed by a named proof-producing pass.

Locations have separate forms for local storage, closure cell, instance field,
static field with constructed type context, array element and managed-reference
dereference. Evaluation of a receiver/index is separate from loading/storing its
location. This permits `a[Next()]++` to evaluate `Next()` once and distinguishes
`ref a[i]` from a value copy.

The primitive operations include `Load`, `Store`, `CopyValue`, `MoveValue` when
proven safe, `BoxValue`, `UnboxValue`, `LoadReference`, `StoreReference`,
`EnsureTypeInitialized`, `Call`, `VirtualCall`, `InterfaceCall`, `NewObject`,
`NewArray`, typed arithmetic/conversion and explicit boundary conversion. A
property is represented by its bound accessor call, not by a guessed JS field.

Unsafe storage adds `AllocateArena`, `ArenaLocation`, `PointerOffset`,
`ReadLayout`, `WriteLayout` and `ReleaseArena` with explicit element/layout,
alignment, allocation identity and lifetime. These may be typed intrinsic
payloads in the first schema, but may not be raw source strings. Addressable
managed storage and a host-native address remain distinct capabilities.

### Named arguments and compound operations

For `F(b: Next("b"), a: Next("a"))`, evaluate supplied arguments in source order,
store their results in temporaries, then call the bound method in formal
parameter order. The `ArgumentBinding` records both orders. Overload resolution
must never run again in the JS backend. Expanded params, collection-expression
builders, interpolated-string handlers and user-defined conversions retain
their bound operation order too.

For an object initializer, first evaluate constructor arguments, construct the
object, then execute ordered member writes/accessor calls. `required` and `init`
rules are already checked by Roslyn; ordinary C# `init` does not imply runtime
`Object.freeze`. A record `with` expression retains its bound copy constructor
or value-copy operation and subsequent ordered writes.

### Copy and alias rules

`CopyValue(T, source)` recursively copies fields whose semantic type is a value
type while preserving reference-valued fields. It does not JSON-clone the object
graph. A non-readonly struct receiver may be a writable location; a readonly
receiver can require a defensive copy. Boxing allocates a distinct box when
the language requires it. Copy elimination requires an escape/alias proof; the
baseline correct implementation may use a copy helper.

Ref-like values carry lifetime scopes. The frontend enforces language escape
rules, and later transformations may not introduce a reference that outlives its
storage or survives a forbidden suspension. An emulated addressable buffer does
not establish compatibility with an arbitrary native pointer or OS address.
Capabilities for such operations remain explicit in the target profile.

## 5. Structured control and a derived CFG

The authoritative body is a **typed region tree**, preserving source structure
and exceptional regions. A control-flow graph is a derived analysis view with
basic-block IDs, predecessors, successors, dominance and exceptional edges.
Passes either transform the tree and invalidate affected analyses, or use a
documented tree rewrite that supplies an updated analysis. The tree and CFG must
not become two independent mutable sources of truth.

The initial statement family includes sequences, expression evaluation, local
declaration, conditional, loop, switch/pattern decision, return, throw/rethrow,
label/goto, try/catch/filter/finally, using, lock, foreach, await, yield and
compiler-recognized intrinsic nodes. Each high-level node has an owning lowering
pass and a declared stage after which it is forbidden.

Normal structured code maps to normal JS blocks, branches and loops. Goto support
is not excluded: when a region cannot be emitted with structured JS labels and
loops, its control flow is lowered to a generated local state-dispatch loop.
This is generated program control, not an interpreter or a CLR runtime. The
fallback is limited to the affected region/method, rather than imposing a switch
dispatcher on every ordinary function.

The structuring algorithm is fixed:

1. Split at labels and terminators; associate every block with its lexical EH and
   lifetime region path.
2. Reuse source regions where CFG edges agree. Recover natural loops using
   dominators/backedges and use labeled break/continue for legal outward edges.
3. For remaining strongly connected or multi-entry regions, assign deterministic
   state numbers in source/preorder and emit a `while`/`switch` dispatcher.
4. An edge leaving an EH region is `Leave(target, exitRegionPath)`, not an ordinary
   jump. It executes the required finally continuations before reaching the
   target. Return is a leave with a saved result; the result is evaluated once
   before the unwind.
5. No generated transition may jump into a protected region without its entry
   protocol. Roslyn has rejected illegal source jumps, and the IR verifier
   rejects an invalid transformed edge.

The `ControlFlowPlanner` belongs to `JS-JS-AST`, but its analysis runs before
P04 exception conversion. Its immutable `ControlFlowPlan` records the body
hash, each region's structured/dispatcher mode and every leave's exit path.
`JS-EXCEPTIONS` consumes that plan to choose native-finally or explicit-unwind
operations and owns cleanup and replacement-exception behavior. P05 suspension
conversion may invalidate or explicitly update the plan. P09 consumes the
current plan and already lowered transfers; it cannot discover cross-EH jumps
late and invent a second cleanup algorithm. An unresolved or stale leave plan
is an error. Both emission modes use the same semantic EH operations.

## 6. Exception search is not ordinary outer JavaScript catch

The canonical `ExceptionRegion` retains protected body, ordered `CatchClause` entries, finally and IL fault bodies. A filter is a `FilterPlan(Body, BooleanResult)`, not only a body with an inferred last expression. Its normal exits define the designated Boolean node; imported `endfilter` Int32 truth is explicitly normalized. Throwing filter paths enter the filter barrier protocol. These complete declarations and verifier obligations are in [IR/IrModel.cs](public-contracts-core.md#irirmodelcs) and [the contract validation rules](public-contracts.md).

`throw`, `throw;`, filter evaluation, handler entry and finally execution are
different operations. A current-exception token preserves rethrow identity and
stack provenance. An unhandled foreign JS throw is normalized once at the
interop/exception seam, retaining the original host payload as appropriate.

C# filters run during handler search **before** intervening finally blocks
unwind. Therefore this apparently simple translation is incorrect:

```javascript
try { innerWithFinally(); }
catch (error) { if (filter(error)) handle(error); }
```

By the time that outer JS catch executes, the inner JS finally has already run.
The selected design is two-pass handling:

1. Register lexical handler/filter activations on the current synchronous
   execution context. Before any generated Korda finally unwinds, an inner
   catch calls `SearchExceptionHandler` over those activations.
2. Search normalizes the thrown value, tests typed catches and runs filters in
   language order. A filter exception is treated as false. Search returns a
   token with the chosen **dynamic activation identity and handler identity**,
   or an unhandled marker. Recursion can create multiple activations of the
   same lexical region; a region ID alone is insufficient.
3. Native JS unwinding or the explicit leave dispatcher executes finally bodies
   while propagating the token. Catch sites accept only their selected handler.
4. Entering a handler or finally updates/removes the exited activation first.
   A new exception from finally starts a new search; it does not reuse the
   previous selected handler.

`EHActivation` therefore records its unique activation ID, definition, mutable local environment,
parent and phase (`Protected`, `SearchingFilter`, `Unwinding`, `Handler`,
`Finally`, `Inactive`). A filter evaluation installs a barrier so an exception
raised inside a filter's own nested call/finally sequence cannot accidentally
search handlers outside the filter before it is converted to false. This must
be tested with nested calls, nested filters and filters that mutate captured
locals, not only with one inline boolean expression.

All generated Korda finally regions participate in this protocol, including
finally in a callee whose caller owns the matching filter. Synchronous native
calls introduce an explicit `ForeignCallBarrier` into the execution-context
frame chain. `ForeignEntry` identifies a generated export/callback entered
through host code and installs its own `ForeignCallbackBarrier`. This entry
barrier is required even when a timer or Promise invokes a callback after its
original native call has returned. These are generic interop control facts;
JS-C06 owns their native-call/export descriptors and error adapters.

Handler search in a reentrant managed callback may search activations created
inside the current foreign segment, but must stop at its barrier. If unhandled,
the callback unwinds its own managed finally regions and its export adapter
returns an appropriate host throw. An outer managed filter cannot run yet:
native code may catch and handle that throw. If it escapes the native call,
the import adapter resumes managed search in the caller segment after removing
the foreign barrier. Preserve the original managed exception identity through
the host association, but discard any selected activation from the exited
segment. Internal propagation tokens cannot escape to an arbitrary npm caller.

Consequently a native host's catch/finally may run before the caller's managed
filter; that is the explicit foreign boundary behavior. Uninterrupted
generated-to-generated calls retain normal C# filter-before-finally order.
Filter, foreign-call and foreign-callback barriers are distinct, correctly nested
frame kinds. Reentrancy, host-caught exceptions, rethrow/replacement and mixed nested
barriers require actual native-function tests, not only hand-built managed
activation arrays.

[NPM-E18](npm-validation.md#npm-e18-foreign-exception-boundary-details) executes
eight real native/Promise boundary cases over the shared hand-lowered EH model.
It establishes the proposed boundary policy for those cases, including delayed
callback entry and zero leaked activations. Generated exception/state-machine
integration remains a required implementation gate.

## 7. Async, iterators and closures

Where the selected source adapter retains high-level async nodes, they record the bound awaiter pattern: `GetAwaiter`,
`IsCompleted`, continuation registration and `GetResult`, plus state-machine
builder requirements. A JavaScript Promise is not a universal representation
of C# Task. A synchronously completed awaiter must continue synchronously when
C# requires it; Promise microtask scheduling cannot be substituted silently.
Task/ValueTask, custom builders, cancellation and async enumeration are runtime
and semantic-lowering responsibilities, with explicit Promise adapters at the
JS boundary.

On the main route, imported Roslyn state-machine fields, methods, builder calls and catch scopes supply the existing synthesis. Target normalization connects them to the managed scheduler/EH runtime; it must neither re-synthesize the machine nor insert a duplicate completion catcher. A source-route machine must reach the same invariant. Every async `MoveNext` execution, including the initial synchronous run, has a
synthetic catch-all activation outside its body and inside any active caller.
Its handler kind is `AsyncCompletion`: an unhandled body exception selects that
handler, unwinds the body's finally regions and reaches the bound builder's
`SetException`. It must not run a caller filter merely because the caller is
still synchronously active. Only a later caller `GetResult` observing the fault
starts search in that caller. This is an ordinary selected catch-all activation,
not a Filter/Foreign search barrier or a new propagation-token format. Remove
its activation before calling `SetException`, so a builder failure starts a new
search. A synchronous iterator's `MoveNext` has no Task completion boundary.

Each suspension has a stable state ID, live local/location set, source origin
and active EH region path. Suspension detaches only the current `MoveNext`'s
activations; still-running synchronous caller activations remain attached. The
snapshot preserves logical activation IDs, phases and any pending selected
exception token or `Leave`, including a suspension inside `finally`. A resumed
`MoveNext` reattaches those logical activations with parent links appropriate to
the current turn; it cannot restore expired caller handlers or silently replace
IDs referenced by pending propagation. The `AsyncCompletion` activation follows
the same logical-ID rule and is finally retired on completion. New protected
region invocations allocate new IDs. Returning or suspending again detaches the
current turn's owned activations. A process-global handler stack left active
across `await` would incorrectly mix unrelated tasks.

Iterator lowering similarly records current state/value and disposal state.
Early enumeration disposal must execute the correct pending finally bodies.
Async disposal awaits its bound operation, retaining exception precedence.
An `IEnumerable<T>` is not automatically a JS array; laziness and repeatability
are part of its contract.

Captured mutable locals use explicit cells; immutable captures can use values
when proven safe. A filter/closure/state machine that shares a mutable local
must refer to the same storage. Closure conversion records allocation and
identity requirements, so a later optimizer cannot independently duplicate
delegate instances that are observed by equality, event removal or reference
identity.

## 8. Generic context, dispatch and initialization

The default strategy is shared generic code with explicit runtime dictionaries
when operations require type information. A method's `GenericContextShape`
declares required type descriptors, constructors, comparer/copy functions,
interface slots or static-state access. A method that needs none of these can
erase the context after proof. Value-type specialization is an optimization
decision with recorded body dependencies; it is not necessary for baseline
correctness.

`typeof(T)`, `is T`, `new T()`, boxing/unboxing, generic virtual methods,
constraints and static members on constructed generic types remain explicit.
`Cache<int>.Value` and `Cache<string>.Value` cannot be collapsed into one JS
module variable. `EnsureTypeInitialized(ConstructedTypeKey)` expresses the
semantics of type initialization and its failure state; the implementation
must not equate it with ESM import execution order.

Virtual and interface calls use stable slots derived from the bound semantic
identity, with explicit implementations represented separately. JS property
names are implementation details. A C# overload family may have multiple
distinct JS implementation names; an exported host overload uses a deliberate
JS-C06 boundary strategy, not runtime guessing inside every call.

## 9. Intrinsics, external bindings and declarative Props

An intrinsic is recognized by a trusted assembly-qualified symbol/attribute
contract, not by a bare method name such as `Element`. The core node is generic:

`IntrinsicExpression` wraps the canonical `IntrinsicCall`; its operands are typed value, type, method or exact constant operands. `IntrinsicMetadata` is a closed record family including `NativeCallMetadata` and `RuntimeIntrinsicMetadata`, defined in [IR/IrModel.cs](public-contracts-core.md#irirmodelcs). New metadata forms require the shared schema/version and verifier to change together.

The interop provider registers lowering handlers for native imports, properties,
calls, constructors, optional slots, boundary adapters and element creation.
The core IR has no React dependency. JS-C08 defines the declarative Props
semantics; its lowering supplies an ordered operation list, ownership proof
and component/children/key values to the generic intrinsic seam.

For element creation, the metadata preserves:

- `Field`, `Spread`, `Children` and `Key` operations with source indices.
- A component expression and its evaluation position.
- `FreshUnique` or `SnapshotRequired` Props ownership.
- Each property's resolved external name, boundary conversion and origin.

The later placement of a key into the third `jsx`/`jsxs` argument does not permit
its source-side effects to move after other initializer effects. Evaluate in
source order into temporaries, then construct arguments. An inline fresh Props
literal can avoid an additional copy if its proof remains valid; an existing
Props value needs a snapshot according to JS-C08. C# ordinary class/struct
semantics are not silently changed to make the UI path cheaper.

## 10. Required pass sequence and invariants

The registry has explicit required/provided capabilities. The table describes
ordering constraints, not a requirement that every pass run on an unaffected
method. Each pass declares its implementation version and analysis invalidations.

| Stage | Input facts preserved | Transformation and output invariant | Owning family |
|---|---|---|---|
| P00 Bind, synthesize, import and freeze | Complete bound symbols/source plans; official generated members; verified IL/metadata/regions | One canonical region module, exact source correlation, no unresolved/error node; ABI/source intent captured before synthesis | JS-C02, JS-STATIC-IL-IMPORT, JS-IR |
| P01 Resolve target seams | Intrinsic identity, host types, external import/export intent | Bound external descriptors; portable API closure; no guessed member mapping | JS-C06, JS-C07, JS-C08 |
| P02 Normalize remaining constructs | Evaluation/exception order, bound operators/conversions and already synthesized method bodies | Preserve official synthesis; expand only high-level nodes still present from a selected source adapter. Never synthesize a second closure/pattern/state machine over emitted code | Semantic lowering tasks |
| P03 Make storage/context explicit | Value categories, captures, generic identity | Explicit copies/refs/boxing, shared cells, generic context and type-init operations; still typed structured regions; early ControlFlowPlan records region mode and leaves | Values/generics/closure tasks; JS-JS-AST analysis |
| P04 Prepare exceptions | Full filter/finally regions, current-exception identity, current ControlFlowPlan and foreign-boundary facts | First-pass search and second-pass leave/unwind protocol with dynamic activation/filter/foreign barriers; no early conversion of filters into ordinary outer catches | JS-EXCEPTIONS, JS-C06 boundary adapters |
| P05 Normalize suspension | Official state-machine methods or explicitly retained high-level await/yield nodes; EH paths, live locations, awaiter/builder pattern | One state representation, correct synchronous path and per-resume EH restoration. Reuse official synthesis on the main route; synthesize only remaining high-level nodes | JS-ASYNC, iterator tasks |
| P06 Select representations | Exact types and checked modes | Numeric/BCL/type operations lower to typed JS-compatible operations or versioned runtime helper calls | Numeric/runtime tasks |
| P07 Link and dispatch | Canonical symbols, virtual slots, generic context | All required definitions resolved; export ABI frozen; runtime and callback roots recorded | JS-MODULE-LINK |
| P08 Reachability and optimization | Observable effects, identities and exceptions | Conservative DCE fixed point, then optional proof-based local optimizations; public exports and effectful roots preserved | JS-DCE, optimizer tasks |
| P09 Structure and lower to JS AST | C# behavior already explicit; current control-flow plan with lowered cleanup | No high-level C# node or unresolved leave remains; names/imports allocated deterministically; maps retain origins | JS-JS-AST |
| P10 Print and publish artifacts | Frozen module/export models | Valid `.mjs`, `.d.mts`, maps and manifest emitted atomically; independent consumer checks | JS-EMITTER, JS-C12 |

Closure storage analysis starts before EH/filter conversion so they share the
correct cells; final function lifting can run later. Numeric constant evaluation
may run earlier only using the same typed semantic helpers as runtime operations.
Cross-module inlining is optional and must occur before final reachability,
recording the exact implementation-body dependencies it creates.

The pass API is the compiled `IIrPass` / `PassDescriptor` / `PassContext` / `PassResult` contract in [IR/IrModel.cs](public-contracts-core.md#irirmodelcs). `JS-IR` owns these declarations; `JS-LOWERING` implements scheduling and consumes the same types. Required/provided/removed capabilities and invalidated analyses are explicit, deterministic data.

`PassContext` supplies target/runtime ABI, immutable symbol services, a
diagnostic sink and content-addressed analysis cache. A pass cannot reach a
global Roslyn compilation, mutate npm dependencies or invoke a bundler. Local
parallelism is allowed for independent methods, with deterministic merge order.

`PassResult` contains the new `BoundModule`, diagnostics, dependency updates,
proof records and metrics as one staged result. All stages use the same module
model; there is no second `IrModule` class with a drifting schema. Where a
consumer requests `VerifiedModule`, that name denotes a wrapper containing the
same immutable `BoundModule`, verified capability set and verified semantic
hash. Mutation/rewrite creates a new module and invalidates the old proof;
deserializing a verification marker does not replace checking the artifact.

## 11. Verification and error behavior

The verifier runs at P00 and before JS emission in every build. Development and
test modes run it after each semantic stage; production may omit redundant
intermediate checks after tests establish that optimization. Verification never
silently repairs an invalid IR by dropping a node.

| Diagnostic family | Rejected condition | Required report |
|---|---|---|
| `KJSIR0001` | Unknown/dangling symbol or wrong generic arity | Source origin, symbol key, referring method and expected artifact |
| `KJSIR0002` | Expression/type/category inconsistency | Node kind, expected/actual type and value category |
| `KJSIR0003` | Lost ref lifetime, invalid writable location or missing value copy | Original operation and transformation stage |
| `KJSIR0004` | An edge enters/leaves EH or lifetime regions incorrectly | Source/target labels and required exit path |
| `KJSIR0005` | Unlowered high-level operation reaches a later stage | Owning pass, missing capability and source span |
| `KJSIR0006` | Pass schedule has unsatisfied prerequisites, cycles or conflicting providers | Pass IDs and capability chain |
| `KJSIR0007` | A cached artifact has incompatible schema/profile/runtime ABI | Exact mismatch; rebuild instruction rather than corrupted execution |
| `KJSIR0008` | Unrepresentable export/import boundary | JS-C06 diagnostic and public declaration origin; no fallback `any` |

These are proposed compiler diagnostic IDs, separate from ordinary Roslyn C#
diagnostics. Invalid user source retains the Roslyn error and prevents output;
an internal verifier failure is distinguished from unsupported target capability.

## 12. Serialization, analysis caches and source origins

The first artifact format is a versioned manifest plus deterministic UTF-8 JSON
sections, optionally packed into a compressed archive. Use source-generated
`System.Text.Json` metadata and explicit tagged unions; do not serialize runtime
provider classes. One section per source/method group permits incremental reads.
The manifest identifies schema, compiler/pass/runtime versions, target profile,
canonical declarations, public ABI hash, semantic body hashes, origin hashes and
external requirements. A future binary encoding is a compatible container
version change, not an excuse to change semantics.

Semantic body hashes exclude machine-specific absolute paths. Origin/content
hashes are separate, so a comment/line-only edit can reuse semantic work while
regenerating correct mappings. An inline dependency records the exact body hash;
a normal call generally depends on signature/slot ABI instead. A generated
serializer or retained metadata consumer records its corresponding metadata
dependency, not merely the method's spelling.

`SourceOrigin` references a module-local `SourceSpan` and optional symbol/binary origin; `SourceFile` owns the project-relative path, checksum and UTF-16 line starts. `BinaryOrigin` retains assembly content, method token and IL offset where source is unavailable. Cross-module diagnostics, roots and reachability reasons use `QualifiedOrigin(ModuleIdentity, OriginId)`, so equal local IDs in two modules cannot resolve against the wrong source table. A
synthesized origin contains parent origins plus a reason (`ArgumentTemporary`,
`Copy`, `AwaitResume`, `FilterDispatch`, etc.). It does not invent a line number.
Inlining preserves call-site and definition origins; the mapping policy chooses
the useful original span and retains the inline chain in auxiliary debug data.
JS-C12 owns debugger/editor presentation of that data.

## 13. Required test definitions

Tests are semantic, not snapshots that mirror the implementation. In addition
to round-trip/verifier tests, the cross-module acceptance corpus must include:

| Input scenario | Required observation |
|---|---|
| Named arguments, user conversion and overloaded call | Side-effect trace follows C# source order; exact overload selected by Roslyn |
| Mutable struct copied, nested reference field retained | Updating the copy's value field does not mutate original; referenced object identity is shared |
| Equal literal strings and equal separately constructed strings | Literal/intern identity follows JS-C05; construction identities remain distinct where .NET observes them |
| `ref` alias and side-effectful array index | Index evaluated once; writes visible through alias |
| Filter observes local before inner finally changes it | Filter trace precedes finally trace, including across method calls |
| Filter throws in a nested finally-bearing helper | Original exception search continues; filter failure is false and cannot escape its barrier |
| Native code invokes a managed callback and catches its throw | Callback cleanup runs, native catch sees the boundary error, outer managed filter never runs |
| Native callback throw escapes through host finally to managed caller | Callback cleanup then host finally then caller search; original exception identity preserved without a stale selected activation |
| Finally throws while unwinding | New exception search and handler selection replace prior propagation correctly |
| Completed Task/custom awaiter | Before/after trace matches .NET without an inserted Promise microtask |
| Async body throws during its initial synchronous run | Body finally completes; invocation returns a faulted Task with zero premature caller filters; caller await starts its own search |
| Two interleaved async methods with filters | No activation leaks across suspended turns |
| Generic static counters for two closed types | Independent state and correct initialization-failure caching |
| Iterator disposed after first element | Pending finally runs exactly once |
| Goto across nested legal regions | Same result/finally order as .NET; no illegal entry into protected region |
| Props initializer with key/callback/spread effects | Same evaluation trace; key extracted without reordering; existing Props snapshot preserved |
| A comment-only source edit | Same semantic hash/output behavior, updated original source locations |
| A changed inlined library body | Unchanged consumer source receives the new result after incremental link |

Negative tests directly construct invalid IR to verify the diagnostics above;
they do not rely only on Roslyn rejecting invalid C#. Every lowering family must
also run the relevant .NET differential cases and JS/TS ABI consumer tests.
Performance acceptance is defined by JS-C13 and the implementation packets;
correctness cannot be traded for an unmeasured claim of zero runtime overhead.

## 14. Round-three integrated canonical evidence

[R3-C01](language-validation-round3.md#15-integrated-public-c03-generation-and-independent-consumption)
executes 65 actual source inputs through public C03 materialization, an independent
compiled verifier and a C03-only static consumer: 29 methods, 44 types and
593 semantic expressions and 76 regions after the explicit Boolean/integer/Char
producer repairs. Nine separate ref-return/reassignment inputs and 224 operator
inputs also pass. The
shared research publication includes canonical
bytes, exact catalog, proof and producer/verifier/contract hashes; no original
IL transport is consumed downstream. Its two C03 outputs differ only in printing.
Independent review found three actual false acceptances for inconsistent local,
call-result and field types. The unchanged samples now reject after declaration,
receiver, load/store/copy, argument and return checks were added; hashes alone
were insufficient. A second review's mismatched constant payload and missing
Load also reject after complete admitted payload/operator/category matrices were
added. 112 boundary negatives, three integrated admission/hash controls and six
separate source/DLL build controls are rejected. The real
generic-source rejection is retained as a historical control. [R3-C02](language-validation-round3.md#19-owned-generic-identities-and-exact-constraint-admission-through-c03)
subsequently executes 36 owner-aware generic inputs, thirteen constraint inputs
and five independent unused-argument inputs through the same public records.
The verifier checks parameter ownership, ordered descriptor slots, closed/open
signature substitution, MethodImpl joins and all constructed argument kinds and
constraints. Actual PE type flags and constructor facts repair five independent
false acceptances; their original bytes reject separately from newly generated
metadata. Thirty-seven generic and 22 constraint/type-metadata controls supplement
the earlier boundary corpus. Full lifetime/alias proofs, other node/constraint
families and cross-module canonical work remain explicit acceptance gaps; broad
typed-CFG execution cannot fill them by association.
