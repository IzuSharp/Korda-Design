# React Props contract and lowering

Contract: **JS-C08, version 0.2.0**.
The immutable ElementPlan/PropsOperation/ScopedElementPlan records are defined
only in [public-contracts-ecosystem.md](public-contracts-ecosystem.md); the authoring
facade below remains a separate assembly. See
[interop-implementation.md](interop-implementation.md) for round-two algorithms and
[npm-round2-validation.md](npm-round2-validation.md) for connected Linux evidence.
Third-round region proofs, current Hook scenarios and actual native reentry are
recorded in [npm-round3-validation.md](npm-round3-validation.md).
Status: proposed product design backed by the
bounded experiments in [npm-validation.md](npm-validation.md). The actual npm
React runtime owns rendering, scheduling and Hooks. A source-level Props probe
does not establish production compiler acceptance.

## One authoring model

The public component call is:

```csharp
ReactNode React.Element<P>(Component<P> component, P props) where P : Props;
```

`Component<P>` is a `readonly struct` with an opaque, strongly typed interop
representation. `ReactNode` and `JsOptional<T>` are also explicit readonly interop
value structs. A component handle can represent an
intrinsic tag, a function, an imported component or a React exotic component.
It has no public `Invoke` member. A function component is declared once through
a constructor whose parameter has type `Func<P, ReactNode>`:

```csharp
public static readonly Component<CardProps> Card = new(static props =>
    React.Element(Html.Section, new()
    {
        Children =
        [
            React.Element(Html.H1, new() { Children = props.Title }),
            props.Children
        ]
    }));

[JsObject]
public sealed partial class CardProps : Props
{
    public required string Title { get; init; }
    public ReactNode Children { get; init; }
    public JsOptional<bool> Disabled { get; init; }
    public JsOptional<Action<bool>> OnChange { get; init; }
}

var view = React.Element(Card, new()
{
    Title = "Summary",
    Disabled = false,
    OnChange = new(value => Save(value)),
    Children = ["Total", 42.0]
});
```

The examples describe the proposed library surface; `Html` declarations and the
full renderer binding are future product work. The important generic inference,
initializer, collection-builder and optional-callback shapes were compiled with
C# 15. A typed handle supplies `P`, so `new()` has a target type. A raw method
group did not supply that inference (CS0411). A Lambda does not implicitly convert
through `JsOptional<Action<T>>` (CS1660); `new(value => ...)` supplies the delegate
target type through the Optional constructor and compiles. Documentation and
binding generation must preserve this real spelling.

The handle's representation is a known interop value, not an ordinary arbitrary
C# delegate or class that the optimizer may erase at will. Its transparent value
representation can carry the upstream function, string or exotic object without
an extra browser wrapper. Boxing, identity and reflection requests still follow
the target profile's explicit interop-value rules: boxing creates a typed C# box
retaining the closed type and value/presence state. Unboxed native representation
does not make a raw JS string a boxed ReactNode or a raw function a boxed Component.
An ordinary delegate remains
subject to the normal C# runtime contract.

There is no Fluent UI builder, alternate component-call DSL, or second Props
construction API. Hooks, component declarations and renderer methods are distinct
React operations, not competing ways to author the same UI. Compiler output may
use `jsx`, `jsxs` and development-runtime entry points; these are implementation
targets rather than parallel user-facing authoring styles.

## Generic components and stable identity

A generic component uses a typed handle per closed C# instantiation:

```csharp
[JsObject]
public sealed partial class GridProps<T> : Props
{
    public required IReadOnlyList<T> Items { get; init; }
    public required Func<T, ReactNode> Render { get; init; }
}

// Grid<T>.View is a static Component<GridProps<T>> declared by the component.
var grid = React.Element(Grid<int>.View, new()
{
    Items = [1, 2, 3],
    Render = item => $"Item {item}"
});
```

The generic handle closes `T` before Props inference. The compiler must not invent
inference from the untyped members of `new()` that Roslyn does not perform.
Imported generic components use a generated generic handle provider with the same
element call. Static closed-type initialization gives stable identity across
renders. A factory that constructs a new component function on every render is
not an acceptable lowering. Sharing code bodies across instantiations must retain
observable component and C# static identity.

Memo, lazy, context Provider, Fragment, Suspense, Activity and other exotic values
remain typed handles. `React.Memo` and `React.Lazy` return handles carrying their
upstream values; they do not require those values to be callable C# delegates.
Calling a component body as a normal function would bypass React's ownership of
Hooks and is not the lowering of `Element`.

## Props representation and optional values

`[JsObject]` is a documented structural interop representation. Its generated
metadata maps exact JavaScript names, required fields, read/write types and
property presence. It is not an instruction to erase arbitrary class constructors,
virtual dispatch, record equality or user property accessors. Those remain normal
C# semantics. A nontransparent type requires a declared projection/adaptor or a
diagnostic explaining which representation rule failed. This boundary is distinct
from the compiler's general support for classes, records and constructors.

Nominal type observations are not inferred from native property shape. A
Korda-created Props instance has its actual C# descriptor; type-brand metadata
is retained when GetType/is/reflection or identity-sensitive behavior is reachable.
An imported structural JS object needing nominal C# observations uses a typed
view cached by native-object identity and facade type, with the real object retained
for native calls. Compatible base/interface views reuse that descriptor; unrelated
facades are explicit distinct projections. Such a view can require a wrapper and
is outside the transparent zero-wrapper case. The common unobserved native Props
path can erase the view. This is a declared adapter representation, not permission
to change ordinary C# class identity or to invent an `instanceof` constructor for
a structural interface. Descriptor/view behavior needs dedicated product tests.

The view cache uses weak native-object keys and weak view values, not an unbounded
strong registry. ReferenceEquals compares the selected managed view identity;
compatible views reuse it, while unrelated nominal projections can differ.
`JsObject.SameNativeObject` explicitly compares their underlying native identity.
Cross-realm constructor checks follow the declared receiver/realm contract; shape
alone does not prove a nominal host class. Invalid shapes fail the adapter check
rather than being branded as a successful C# instance.

Generated Props use `required` for fields whose presence is mandatory and `init`
for construction. A required property whose value includes undefined is still
required. Nullable reference annotations alone do not encode JavaScript omission.
The binding model therefore carries these independently:

Use the C07 BindingProperty record's native key, CanOmit, ReadType, WriteType,
readonly flag and origins; do not serialize a React-only substitute.

| JavaScript declaration | C# surface | Presence and write rule |
| --- | --- | --- |
| `name: string` | `required string Name { get; init; }` | Required and defined |
| `name?: string` | `JsOptional<string> Name { get; init; }` plus exact-write metadata | May be omitted; read can be undefined; explicit undefined is rejected |
| `name?: string \| undefined` | Same read facade with different metadata | May be omitted or explicitly undefined |
| `name: string \| undefined` | `required JsOptional<string> Name { get; init; }` | Property presence required, undefined allowed |
| `name: string \| null` | `required string? Name { get; init; }` | Null allowed, omission and undefined rejected |
| `name?: string \| null \| undefined` | `JsOptional<string?> Name { get; init; }` | Three values plus independent absence |

`JsOptional<T>` is an explicit interop value representing `T | undefined`.
`Undefined` is a value, not an omission command. The absence of an initializer
write leaves a property absent; assigning `Undefined` creates an own property.
Reading absence and reading own undefined both produce undefined. A typed
`JsObject.HasOwn(props, property-token)` operation distinguishes presence without
collapsing null, false, zero or the empty string.

Transparent Optional erasure requires that the selected representation can retain
its distinctions. If T itself admits undefined (for example nested Optional or an
unconstrained native unknown), a defined outer value must not collapse into an
undefined outer value when C# observes that distinction. Retain a tag/wrapper or
an explicit conversion at that boundary. The generator normally canonicalizes
native TS unions, but ordinary C# nesting/boxing still follows its own semantics.
The managed research stand-in uses an IsDefined bit so null/false/zero differ from
undefined; the original shape-only stand-in did not provide that runtime proof.

For `exactOptionalPropertyTypes`, Roslyn checking alone is insufficient because
one C# property cannot have different getter and init value types. A binding-aware
assignment pass checks `WriteType`. It accepts known-defined conversions and
proven narrowed values; a possibly undefined source is rejected unless the
original declaration allows it. It does not silently drop the write. The
first-round probe checked explicit Undefined only. R2-N04 additionally checks
local aliases, conditional values and opaque calls through real Roslyn operations.
Full CFG joins/loops and interprocedural summaries remain product gates.

Optional callbacks use `JsOptional<Action<T>>` or the exact generated delegate.
Required callbacks can receive Lambdas directly. A callback's native function
identity is preserved through Props and shallow copies. An adapter that changes
arity, receiver, exception or async behavior is recorded in JS-C06 and retained
only when needed. TypeScript's method-bivariance conventions, found in real Radix
declarations, do not authorize weakening C# delegate variance silently.

Native string Props/children use JS-C06's managed-string unwrap/import rules;
ordinary C# string identity and interning remain JS-C05 semantics. A primitive JS
string is not automatically an interchangeable managed string reference. The
common identity-unobserved path can erase conversion wrappers.

React invokes C# components, callbacks and cleanup functions through the declared
ForeignEntry boundary. Apply JS-C06's ForeignCallbackBarrier and native error
conversion: React must never catch an internal managed EH control token. Native
React may handle a thrown error; an outer managed filter runs only if that error
actually exits the foreign call. Calls between ordinary C# helpers continue to
use managed implementations directly. Promise/suspense adaptation follows the
same exception boundary while preserving React's distinct suspension protocol.

## Children, key and ref

`ReactNode` is an explicit interop sum matching the selected React declaration
version: elements, text/numbers/bigints, empty values, portals, iterable children
and applicable async node forms. It is not `object`. A collection-builder contract
supports C# collection expressions; supported scalar conversions are explicit
intrinsics. Ordinary C# unions retain their normal representation unless they
are separately declared as interop values. In particular, C# 15 union lowering
cannot be erased merely because a TS union exists.

The Children property has one rule: preserve the supplied value's shape.
`Children = "one"` is a scalar, `Children = ["one"]` is a one-element collection,
and `Children = []` is an empty collection. The compiler must not collapse arrays
on the assumption that only rendered text matters; a component can observe the
shape and identity. A dynamic iterable is evaluated/consumed according to the
declared React and C# contracts, not eagerly enumerated twice.

The compiler selects `jsxs` for a compiler-known static child list and `jsx` for
a scalar or dynamic children value, with the appropriate development runtime.
Static-list selection must retain React's key diagnostics for dynamic lists.
Spread collection expressions preserve C# enumeration order and disposal; an
`IEnumerable<T>` is not automatically a JavaScript iterable without its adapter.

Key is a typed optional React key, including the numeric/string/bigint alternatives
in the pinned declarations. It is authored with the other Props but passed through
the JSX runtime's separate key parameter. Extracting it must not move its source
expression past subsequent child/callback expressions. In development React may
install a non-enumerable key warning getter on Props. Consequently a dev test must
not infer incorrect lowering merely from `hasOwn("key")`.

React 19 ref is a Props value. Model object refs, callback refs, null and cleanup
returns using their actual declarations; do not enforce an older separate-ref
ABI. Callback cleanup and callback identity must survive wrapping and unmount.
Fragment refs and other newly stable APIs belong to the coverage denominator.
DOM ref types retain the actual target element and nullability. A button ref must
not widen to an untyped node solely to make a component binding compile.

## Composition and ownership

Composition uses the same object initializer with a generated, typed shallow-copy
constructor:

```csharp
var emphasized = new ButtonProps(baseProps)
{
    Disabled = false,
    OnClick = new(e => HandleClick(e))
};
var element = React.Element(Html.Button, emphasized);
```

The constructor's explicit interop contract is ordered JavaScript own-enumerable
copying followed by initializer writes. It preserves symbol keys and callback
references, invokes each copied getter at the copy point, and applies overrides
in source order. It is not a deep clone. The source generator emits
`SetsRequiredMembers` only when the verified source shape supplies every required
property; it does not forge that guarantee for an arbitrary input object.

An inline fresh initializer can become the JSX argument directly. An existing
Props object or an uncertain escape path requires a shallow snapshot before React
receives it. This protects the caller from development freezing and later mutation
of the source object. A directly consumed copy-initializer is already a fresh
snapshot and does not need a second copy. Reusing nested objects still preserves
their identity: this is deliberately shallow.

The optimizer may remove a copy only with proof that the object is fresh, uniquely
owned and never subsequently mutated or observed in a way that changes semantics.
It must not apply a global "Props are immutable" assumption to incoming JS objects.

## Compiler contract and evaluation order

The React library registers an intrinsic with the general compiler extension
contract. The compiler core does not reference React packages or a DOM model.

JS-REACT-LOWERING analyzes the resolved Element invocation into the canonical
ElementPlan and lowers it through C03's registered intrinsic and C04's JS AST.
PropsOperation carries operation kind, SourceOrdinal, native key, NodeId,
BindingTypeId and OriginId. ElementPlan carries the component NodeId, actual Props
TypeId, ordered operations, ownership and static-children flag. Runtime mode belongs
to emission context. Detached plans require ScopedElementPlan/PlanOwner; these are
not separate competing ElementPlan layouts.

This is JS-C08's library-owned specialization of JS-C03's general `IntrinsicCall`.
Its operations are ordered, not a sorted dictionary. The lowering algorithm is:

1. Resolve the actual `Element<P>` symbol and complete Roslyn diagnostics.
   Require a valid handle and a Props binding shape; never identify a call solely
   by the text `Element`.
2. Capture arguments in C# source evaluation order, including named arguments.
   Evaluate a copy source once, then its copy getters, then initializer writes.
3. Lower children and callback expressions using their normal C# conversions.
   Erase only the specifically registered transparent interop conversions.
4. Build a fresh native Props object; omit only fields for which there was no
   source write. Capture key at its original evaluation site.
5. Choose the verified native runtime entry point and pass key separately.
   Retain source origins for the emitter's development/source-map contract.
6. Optimize temporaries and copies only after effect and escape analysis. Keep
   diagnostics and key/ref behavior consistent in development and production.

The first-round bounded prototype follows this route from real IOperation trees. It retains
temporary variables and IIFEs and uses a fresh-object key extraction/delete step;
these are correctness evidence, not the final optimized shape. A production pass
should omit key from construction when its evaluation can be captured separately,
without introducing an otherwise unnecessary Props copy.

## React ecosystem scope

| Surface | Required implementation and acceptance |
| --- | --- |
| State/reducer/context/ref/memo/callback/effect hooks | Import real functions; preserve updater-function versus value overloads, dependency identity and cleanup; differential mount/update/unmount tests |
| Transition/deferred/external-store/id/imperative/layout/insertion hooks | Preserve signatures, scheduler ownership and hydration behavior; test strict/dev behavior separately |
| `use`, optimistic/action state, effect events and current stable hooks | Versioned declaration coverage, then real native-runtime cases; distinguish `use`'s control-flow rules from ordinary Hooks |
| Fragment/Suspense/Activity/ViewTransition/Profiler/StrictMode | Typed handles and exact Props; platform capabilities such as browser View Transitions are separately tested |
| memo/lazy/ref APIs | Typed exotic handles, ref cleanup, error and suspend paths; no per-render wrapper construction |
| React DOM client | createRoot/hydrateRoot, root lifecycle, portals, DOM events, styles, ARIA/data attributes and typed refs |
| React DOM server | Node/web-stream entry points, rendering, hydration and abort/error behavior; server-only capabilities excluded from browser bundles |
| npm components | Independent generated binding packages, inherited DOM Props, polymorphic/asChild composition, callback/ref typing and exact package peer requirements |

Hooks execute only when React calls the declared function component. The analyzer
uses Roslyn control flow plus hook metadata to catch invalid conditional/loop/nested
calls where determinable; it must not misapply ordinary Hook restrictions to
React's specially documented `use` API. Async callbacks need explicit return and
exception policies. C# async-void behavior is not silently converted into a
Promise-returning handler or swallowed rejection.

RSC and framework compiler/server protocols require their own versioned adapters;
client Props parity does not imply universal compatibility with every framework's
private protocol. The APIs and target partitions must be inventoried rather than
removed from scope because integration is difficult.

## Diagnostics, costs and acceptance

| Diagnostic | Meaning and repair |
| --- | --- |
| KJSR1001 | Invalid/default component handle; declare/import a real typed component |
| KJSR1002 | A component is invoked outside the Element contract; preserve React render ownership |
| KJSR1101 | Props name or required field mismatch; Roslyn diagnostics remain attached |
| KJSI1203 | A write may contain undefined where the source property forbids it; omit the write or narrow the value |
| KJSR1201 | The selected child conversion has no declared ReactNode meaning; choose a typed node/value conversion |
| KJSR1301 | Invalid Hook control flow or ownership; point to both component and hook site |
| KJSR1401 | Callback/ref return, variance, receiver or cleanup cannot satisfy the native signature |
| KJSR1501 | Generic component instantiation has no validated binding projection; include its symbolic type path |

NPM-E06–E16 cover actual runtime behavior, compiled C# shapes, generated facades,
bounded lowering and a Chromium differential. The complete API inventory above
still needs implementation acceptance. Browser layout/focus tests do not replace
language, library, import or export conformance.

The performance gate is structural before it is statistical: fresh inline Props
add no builder, dictionary, per-property wrapper or extra Props copy beyond native
React requirements; an existing Props value makes at most one necessary shallow
snapshot; opaque handles and Optional values do not add browser wrapper objects
when unboxed and transparently representable. Observable nested Optional states,
nominal views and boxing retain their required tags or wrappers. Native React
elements, child arrays, captured closures, required
semantic adapters and JavaScript GC remain real costs. Record emitted helper and
allocation-site counts against equivalent direct React code, then benchmark warmed
render/update/unmount and retained memory with environment and variance stated.
Never describe the prototype or the entire application as zero allocation.

Source authority and licenses are indexed in
[typescript-sources.md](typescript-sources.md). The implementation owners are
JS-REACT, JS-REACT-LOWERING and JS-REACT-ECOSYSTEM, with JS-INTEROP, JS-BINDING-GENERATOR,
JS-ITERATORS, JS-DOM and JS-NODE as acceptance integrations. Contract mocks permit
all of them to start before a complete compiler exists; final acceptance uses
the real dependencies specified in the packets.

## Hook dependencies and compiler eligibility

DependencyList is a distinct typed interop value, not ReactNode. Dependency.From<T>
retains the chosen managed/native identity; explicit scalar conversions preserve
primitive React comparison. No dependency argument, explicit undefined, explicit
null and [] retain distinct native input/arity. UseReducer returns
ReducerState<TState,TAction>, keeping Dispatch's action type independent of state.
The concrete facade and compiled lifecycle consumers are documented in R2-N07.

The shared second-round compiler executes actual C# component/Hooks/ref/async
bodies and collection builders in Linux Chromium, with native React comparison.
Its conservative ownership proof removes redundant fresh Props snapshots and
retains reused-object copies. That finite result does not accept all React APIs or
final backend performance.

React Compiler eligibility is a semantic lowering decision. R2-N09 demonstrates
that forcing memoization around an opaque managed invocation can retain stale
state without throwing. An unproved opaque public wrapper preserves `use no memo`.
An eligible direct component region exposes its actual Hook/dependency operations
to the stable plugin and passes state/effect/ref/suspense regressions in both modes.

R3-N01 also executes a bounded intermediate representation: an always-invoked
compiler-recognizable custom Hook contains `use no memo` and calls the managed
body; the public component calls that Hook. This confines the opaque operation to
the opt-out region while permitting normal plugin inference on the outer function.
It retains managed invocation cost and is not direct optimization of hidden Hook
dependencies. A real CFG and transitive helper summary must establish legal Hook
order before this representation is admitted. Conditional/loop/EH/early-return,
hidden-helper and unknown indirect-call negatives remain mandatory; ordinary
Hook restrictions must still not be imposed on React's separate `use` protocol.
The direct Context region and two guarded wrappers pass 96 DOM comparisons over
production/development, plugin on/off and ordinary/optimized compiler output.

R3-N02 adds generated external-store, transition/deferred, effect-event,
action-state, use(Task), Activity and Fragment-ref behavior. Task→Promise identity
is stable per result/error conversion contract, so repeated render adaptation
does not create a new suspense resource. Native cleanup and fault adaptation use
the shared foreign-entry rules; suspended React control values must not be
indiscriminately converted into ordinary native exceptions. Remaining stable API,
server-stream and hydration cases keep their independent acceptance obligations.

## Connected library Props evidence

R2-N14 imports MUI Button, AntD Select<number,Choice> and typed Recharts components
as Component<TProps> handles through the same generated binding model. Their
C# consumers use the single React.Element initializer API. Real Hook state,
callbacks, options, form validation and SVG chart output execute through the
shared compiler and compare against native React in SSR and Linux Chromium.
R2-N11 independently retains Table and a closed generic C# component. These
selected views do not accept every upstream generic overload or lifecycle API.
Presence/index reading and native callback receiver policies are the C06/C07
contracts; React does not define competing Optional or binding rules.
