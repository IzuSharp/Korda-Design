# JavaScript interoperability and npm binding contracts

Contracts: **JS-C06 interop and JS-C09 host bindings, version 0.2.0;
JS-C07 bindings, version 0.3.0**. C07 wire schema 0.3 adds an explicit alias
declaration binder; the earlier 0.2 closed-profile evidence remains historical.
Status: proposed implementation contracts with source and finite local evidence.
The normative C# records/interfaces are in
[public-contracts-ecosystem.md](public-contracts-ecosystem.md); common ID/owner
rules are in [public-contracts.md](public-contracts.md). This article defines
semantics and algorithms, not a second abbreviated schema. Round-two mechanisms
and evidence are in [interop-implementation.md](interop-implementation.md) and
[npm-round2-validation.md](npm-round2-validation.md). Third-round generated
tuple, React region and foreign-boundary evidence is in
[npm-round3-validation.md](npm-round3-validation.md). The host scope is Linux.
The compiler's internal C# support, BCL compatibility, JS imports and JS/TS exports
are four independent acceptance dimensions. Success in one never accepts another.

## Scope and mature baseline

The product must import native functions, objects, constructors, modules and npm
packages; expose deliberate JavaScript APIs; generate accurate TypeScript
declarations; and support independently distributed strongly typed binding
packages. React is a consumer of these contracts, not a special compiler frontend.
The source pins, symbols, generators, licenses and tests are in
[typescript-sources.md](typescript-sources.md). Actual executions are in
[npm-validation.md](npm-validation.md).

The selected extraction backend is the **TypeScript 6.0.3 public Program/Checker
API**, behind an owned protocol. **TypeScript 7.0.2** is a stable native CLI and an
independent consumer check. Its shipped `unstable/sync` API was also executed; it
is a feasible adapter candidate, not relabelled a stable embedding API. The former
typescript-go staging repository is closed; native sources now live in the main
TypeScript repository. A future adapter can change without changing binding IDs
or the compiler's semantic IR.

Kotlin 2.4.21 demonstrates separate external declarations, exports, Promise
adapters and declaration emission. Its actual source/export tests, including
BigInt, suspend and generic behavior, are recorded in
[kotlin-sources.md](kotlin-sources.md) and
[kotlin-validation.md](kotlin-validation.md). Older blanket export restrictions
must not be copied into the target profile. Kotlin Wrappers demonstrates independent
packages and maintained domain-specific generation. Its generators also contain
lossy `Any` fallbacks that Korda must not inherit.

## Module and service boundaries

| Module and future owner | Responsibility | Boundary |
| --- | --- | --- |
| `Korda.JavaScript.Interop` / JS-INTEROP | External symbol contracts, conversions, native calls, export ABI | Consumes C# semantic symbols and binding manifests; no TS compiler object, React or npm package hardcoding |
| `packages/javascript/typescript-extractor` / JS-TS-EXTRACT | Actual TS project, package resolution, declaration checking and graph extraction | Versioned request/response process; no arbitrary npm runtime execution to discover types |
| `Korda.JavaScript.BindingModel` / JS-BINDING-IR | Canonical graph, provenance, specialization and schema validation | Owns stable IDs and serialization; accepts frozen fixtures without a running Checker |
| `Korda.JavaScript.BindingProjection` / JS-BINDING-PROJECTION | Closed/dependent projection, literal/template and assignment analysis | Consumes the canonical graph and Checker requests; owns no duplicate schema |
| `Korda.JavaScript.BindingGenerator` / JS-BINDING-GENERATOR | C# syntax, metadata, manifests and independent package generation | Consumes verified projection plans; no printed-type reparsing |
| `Korda.JavaScript.Browser` / JS-DOM | Web/DOM/worker declarations and capability partitioning | Real platform calls; no browser implementations of absent OS APIs |
| `Korda.JavaScript.Node` / JS-NODE | Node declarations and host-specific adapters | Node package/version conditions; separate deployment target |

All C# project paths are rooted at `src/JavaScript/`; tests at `tests/JavaScript/`.
Runtime JS packages and development services live under `packages/javascript/`.
NuGet packages carry C# declarations and metadata; npm packages supply upstream
runtime code. Their versions and compatibility ranges are coordinated by an
explicit manifest, not by making npm installation a side effect of the C# compiler.

The workflow resolves packages, invokes the Checker service, normalizes its graph,
plans representable C# projections, emits declarations/manifests, binds exact
native symbols, plans calls and constructs the public export ABI. The canonical
interfaces and records define each wire shape. `ExternalBinding` is the one
external-symbol declaration name; the superseded `ExternalSymbolContract` spelling
must not survive as a parallel public model.

Pure records for C06/C07/C09 belong to
`Korda.JavaScript.Contracts/{Interop,Binding,Host}/`, with their existing domain
owners. Algorithm projects retain the namespaces in the table; a compiler core
reference to immutable contracts does not create a provider/React dependency.

Protocol messages carry schema version, request ID, exact tool identity, input
hashes, target/condition set, origins and diagnostics. They contain values and
owned IDs rather than live TS/Roslyn objects. Cancellation and resource disposal
are explicit; partially extracted output cannot be published as successful output.

## Binding graph and extraction algorithm

The canonical `BindingGraph` contains independent type/symbol/signature/module
identities, inputs, scopes and diagnostics. `BindingProperty` retains native
string/symbol keys, CanOmit, independent read/write types and origins. Signature
order, tuple positions, generic scopes and symbolic operands are preserved.
Use the exact declarations in the ecosystem contract; there is no alternate
short-form Property/Signature/Module serialization.

`GenericAliasType` retains the owning `BindingSymbolId`, declaration scope,
ordered parameter IDs and target type. Its parameter list may be empty. Alias
declaration identity is separate from target structural identity: `Plain = number`
and `Phantom<T, U = number> = number` may share the same number target, while the
latter retains two parameters and its default. The original TS6 experiment
observes the same Checker body object with no alias argument metadata for both.
Obtain the binder from the actual declaration and bind references through Checker
symbols; do not infer unused parameters from a body traversal or store hidden
arity in a string/property shape. No runtime object is introduced by this record.

A 0.2 reader rejects a 0.3 graph before constructing nodes. It also rejects an
unknown alias kind in a graph falsely labelled 0.2. A 0.3 reader declares support
for the alias kind and validates every binder/reference; successful JSON parsing
is not capability admission. No automatic downgrade may erase parameter lists,
defaults, constraints or symbolic operands. An explicitly requested closed
projection can produce a separate supported graph after actual Checker evaluation;
it is a new artifact with its own source relation and hashes.

An unresolved symbolic type is retained with its operands, declaration and
instantiation requirements. It is never replaced by `object`, `dynamic` or `any`
to make code generation continue. Upstream `any` and `unknown` are recorded as
those actual types, with provenance and an explicit policy at the C# boundary.

The extraction/normalization procedure is concrete:

1. Resolve package entry points through the actual TypeScript module resolver,
   using explicit module mode, conditions, libs, package versions and lock state.
   Load all reachable declarations and reject their diagnostics before projecting.
2. Ask the Checker for exported symbols, aliases, merged declarations, declared
   and instantiated types, call/construct signatures, indexes and property flags.
   Use original declaration locations for property write views. Preserve separate
   optional/read/write information and accessor getter/setter types.
3. Intern a type before descending into children, so recursive types and recursive
   aliases terminate through references. Public named types retain declaration
   identity and arguments; members can be expanded on demand. Preserve both
   intersection constituents and the Checker's effective merged members.
4. Normalize identity from package/content identity, module/export paths,
   declaration identity and canonical type arguments. Ephemeral Checker object IDs
   and traversal counters are not persistent keys. Sort unordered inventories,
   but never reorder overload priority, tuple positions or runtime expressions.
5. Evaluate closed mapped/conditional/indexed/template types with the actual
   Checker. For a requested closed projection, create a valid synthetic TS type
   alias using AST factories, recheck it, and normalize its result. Keep open
   generative types symbolic instead of guessing their result.
6. Validate every reference, merge, type parameter scope and provenance edge.
   Emit a deterministic content-addressed graph and an extraction coverage report.
   A recursion/resource budget failure is a diagnostic with the expansion path;
   it does not authorize a weaker type.

NPM-E12 exercises 16 roots and 149 nodes, including six actual TanStack result
alternatives, real Radix callbacks, a mapped event type and optional/null fields.
Four of those shapes were automatically projected to C# and compiled. That probe
does not implement the full schema, canonical graph hashing or every projection
described here; its named-reference and symbolic-conditional boundaries are explicit.

R3-N09 in [npm-round3-validation.md](npm-round3-validation.md) subsequently runs a
closed real-Checker producer through the actual public C07 record assembly and an
independent .NET consumer, then generates and executes C# facades. Its sixteen
roots produce thirty canonical types, two signatures, nineteen symbols and 245
inputs; 36 protocol negatives and actual source perturbation/relocation controls
remain separate from its 44 runtime scenarios. This closes that concrete wire
path. Independent review also repaired duplicate-property, BigInt, tuple/rest,
predicate-retention and cross-module export defects. The closed TypeId/SignatureId
algorithm is independently recomputed from C07 records; eleven identity controls
and a separate real Checker predicate/two-module fixture test its boundary.
Complete symbolic/generic/service and package-distribution coverage remains
planned; the earlier compact graph is still only a private research stage.

R3-N10 extends that closed wire route to the original Zustand createStore through
two actual imported generic instantiation expressions. Its callable intersection
must carry the Checker's effective call shape, including when first encountered
as a non-root parameter. Callable handles cannot expose an implicit public empty
object constructor. The admitted single closed call instead has a typed delegate
factory, while optional function properties retain their declared write domains.
Optional object reads and writes likewise require separate surfaces when their
types differ; CanOmit does not authorize an Undefined write. Thirty C# surface
checks and thirty normal observations per Node/Chromium variant exercise those
repairs. Two additional actual native number-domain violations are explicitly
rejected rather than silently coerced to NaN. This is still a finite closed
factory profile. R3-N11 separately packages that exact generated facade and
admitted graph, restores them into a fresh NuGet cache and builds a new
PackageReference consumer. Actual installed facade/consumer PEs then execute the
same thirty observations plus two rejections against an independently installed
original Zustand tarball in Node and Chromium. This closes that finite binding
distribution route; it does not expand the supported generic or middleware profile.

## C# projection rules and difficult TypeScript forms

| TS form | Strong C# projection and implementation route | Evidence / acceptance boundary |
| --- | --- | --- |
| `number`, `boolean`, `string`, `bigint` | Native number is `double`; integral C# types require checked/range policy; BigInt has an explicit C# 64-bit or arbitrary-integer policy | TS/React native values locally exercised; complete numeric conversion belongs to JS-C06/runtime |
| null, undefined, optional property | Nullable value/reference plus explicit `JsOptional<T>` and `CanOmit/ReadType/WriteType` metadata | Real exact-optional TS negative and generated C# facade negative passed |
| Finite literal union | Named transparent literal value type with constants and checked constructors; no unrelated arbitrary string acceptance | Actual button literal negative passed in both TS compilers; generated literal-family positive/negative C# consumers pass in R2-N04; complete runtime/profile acceptance remains scoped |
| General union | Explicit interop sum with native value representation, typed construction and narrowing; preserve overlapping alternatives | Graph retains actual TanStack six-way result union; never erase an ordinary C# 15 union |
| Discriminated union | Generate variant views and discriminator predicates; use all required tags, not just a convenient first property | Determine overlap from the Checker; reject a purported exhaustive Match when tags do not distinguish all alternatives |
| Intersection and merged interface | Preserve constituents, resolve effective fields/indexers/signatures; C# interface or generated composition shape | Real intersection projected and compiled; conflicting names remain diagnostics |
| Function/constructor overloads | Generated methods/delegates and overload metadata; preserve native receiver, optional/rest and actual selection rules | Actual two-signature extraction and C# overload positives/negatives pass; source argument presence remains a separate native-call obligation |
| Generic functions/classes | C# generics when their constraints and result relations are representable; explicit native type arguments stay compile-time where possible | Actual QueryObserverOptions instantiation checked; no blanket `object` parameter replacement |
| Conditional/infer/indexed/keyof | Closed specialization via Checker; open expression graph plus a verified projection/facade | Closed conditional and mapped roots exercised; arbitrary open TS dependent relationships are not claimed expressible as ordinary C# generic properties |
| Mapped types and template names | Generate the finite closed field set; preserve optional/readonly modifiers and remapped names | Actual `onSave`/`onClose` fields and callback types generated into compiling C# |
| Template literal string family | Finite families become named literals; open string patterns use a typed constrained-string value with constant validation and explicit checked construction | Validation of a runtime string may cost a guard; it is not widened silently |
| Tuple, optional/rest tuple, readonly array | Position-aware tuple/array handles and legal-arity constructors; declared write type stays separate from optional read undefined; suffix positions follow actual rest length | R3-N03 executes fixed/optional/rest/readonly/union tuples through generated C#; arbitrary open variadic relationships and full native-array ownership remain separate gates |
| Index signatures / symbol keys | Typed string/number/symbol indexers, named unique-symbol handles and exact property keys | Real TanStack unique-symbol alternative retained; no stringification of symbol identity |
| `this`, predicates, assertion functions | Explicit receiver and typed narrowing contract; bridge only proven assertions into C# flow | Node EventEmitter `this` exercised; general Roslyn flow integration remains implementation |
| Namespace/module merging, export assignments | Symbol-based merge and module-kind metadata, then generated container names | Extractor must use symbol identity; text splitting cannot establish equivalent exports |
| `unknown`, upstream `any`, `never` | `JsUnknown`, explicitly marked unsafe value, and impossible/uninhabited contract respectively | They describe original upstream declarations; none is an escape route for a mapping failure |

C# does not have TypeScript's arbitrary dependent/mapped type operators in its
ordinary generic type system. The concrete route is generated closed projections
and verified generic facades, plus a binding-aware analyzer that rechecks native
assignability. Standard common cases can ship prebuilt; additional closed shapes
are generated from declarative instantiation requests. Such requests are inputs to
binding generation, not another UI DSL. A compiler diagnostic states the exact
unprojected relation and offers that route when an open form has no existing
facade. Difficulty of projection is not a permanent exclusion from the npm target.

Generation extensions may rename, select a verified projection, supply an exact
domain adapter or correct a documented upstream declaration defect. Each extension
records source symbol, package version range, reason, tests and hash. Extensions
cannot replace arbitrary types with an untyped placeholder. Kotlin Wrappers'
actual Node plugins provide a maintenance model; Karakum's broad `Any` fallback
is a rejected implementation choice.

## Native call ABI (JS-C06)

`ExternalBinding`, `NativeCallPlan`, typed conversions, callback contracts and
`PublicAbiModel` are the normative C06 records. NativeEvaluation stores source
order and C03 node references; NativeArgument stores native position and a nullable
evaluation index. Omitted arguments have no index; other states require one.
Detached plans use ScopedNativeCallPlan with the exact PlanOwner, including module,
method, body hash and schema. Never resolve a bare NodeId across methods or revisions.

Imports distinguish named/default/namespace/CommonJS/global members and
constructors. Dynamic import returns a typed Promise of a module namespace and
retains lazy-loading semantics. A missing export or incompatible package version
is a build error, not a generated property lookup returning undefined by accident.
Global bindings require explicit declarations and a host capability; ordinary
package imports are preferred where available.

| Boundary | Required rule |
| --- | --- |
| Property and method access | Retain exact JS property keys, getters/setters, descriptor effects and native receiver. Extracted methods needing `this` require a bound handle or diagnostic |
| Arguments | Evaluate C# arguments in their source order, then arrange native positions. Omitted optional arguments differ from explicit undefined and null. Trailing omission may shorten `arguments.length`; a middle gap requires the specified undefined placeholder |
| Rest/spread | Preserve enumeration and effects; don't spread a C# enumerable as a native iterable without a contract. `params` is not automatically a native rest array |
| Overload choice | C# chosen overload must satisfy the actual TS signature after projection. Retain original order and native ambiguity; do not sort overloads as a normalization convenience |
| Callback identity | Direct native-function handles pass unchanged. Required C# delegate adapters use stable identities based on the contract and delegate target/method/invocation identity; add/remove must refer to the same native callback |
| Callback lifetime | Subscription handles own necessary strong references; release on unsubscribe/disposal. Weak caches alone do not provide event-lifetime semantics |
| Promise/Task | Native Promise and C# Task/ValueTask are distinct. Explicit adapters preserve completion, rejection, C# exception metadata and cancellation policy; native cancellation uses AbortSignal only when that API accepts it |
| Exceptions | Native errors and arbitrary thrown JS values enter an explicit JS exception wrapper; exported C# failures retain their documented type/cause/code. Do not silently normalize every failure to a string |
| Arrays/typed arrays/Buffer | Distinguish copy, shared view, element representation, bounds and ownership. Node Buffer subarray's shared storage was locally verified |
| Classes and prototypes | Use native `new`/`instanceof` only for declared constructors. A structural interface has no automatic runtime class identity; cross-realm checks need explicit policy |
| Numbers/value types | C# overflow, integer division, struct copy and boxing remain C# semantics. Native `number`/object conversions use declared adapters, not TS type erasure as a semantic substitute |
| Strings | Managed C# string identity/interning is owned by JS-C05/JS-TEXT. Native string export unwraps the primitive; ordinary nonempty imports create fresh managed identities and empty imports use canonical String.Empty. An explicit identity/intern policy can select a different declared route. Erase wrappers only when identity is unobservable |
| Native null/undefined | Preserve values and own-property presence; raw object creation must not initialize every optional field to undefined |

Worker messaging has the same explicit ownership requirement. R3-N05 executes
generated C# in Node and browser worker agents and distinguishes structured DTO
copy, ArrayBuffer transfer/detachment and SharedArrayBuffer Int32 sharing. A
managed envelope containing Task is an actual DataCloneError counterexample.
Neither these native operations nor finite Int32 queue stress authorize arbitrary
shared managed objects. Browser shared memory additionally depends on its actual
isolation capability; DedicatedWorker and NodeWorker have different ambient sets.

Any adapter is represented in the call plan, making its cost, roots and exception
behavior visible to trimming and optimization. A native operation with compatible
representations can lower directly; this does not imply all interop calls have
zero cost.

### Foreign calls, callback reentry and exception filters

JS-C05 owns managed exception search/unwind; JS-C03 supplies ForeignCallBarrier
and ForeignEntry descriptors. JS-C06 adds the following native-boundary policy,
using that same exception token/activation model rather than another EH runtime:

1. Entering a native call installs ForeignCallBarrier. A managed callback exposed
   to native code has a ForeignEntry wrapper that installs its own
   ForeignCallbackBarrier, including when it runs later from a timer or Promise.
   Callback first-pass search cannot cross this barrier into an outer managed
   caller beyond a native stack segment.
2. An unhandled callback exception leaves managed code as a normal native Error
   with a private original-exception association. The internal search/unwind token
   never reaches a native catch, React error boundary or Promise rejection.
   Original native thrown values retain their native representation, including
   non-Error/falsy values. Weak associations preserve error identity on a round trip.
3. Native try/catch/finally executes normally. A host catch can consume the error,
   in which case the outer C# filter is never evaluated. A host finally may replace
   it; only the replacement returns to managed code.
4. If an error exits the native call, remove the foreign barrier first, restore
   the associated managed exception or wrap the native value, then initiate the
   outer managed search. Native finally therefore precedes that outer C# filter.
   This is the explicit foreign boundary; it is not the ordering of ordinary
   generated-to-generated calls.
5. Internal C# callers bind the managed implementation directly, bypassing the
   exported ForeignEntry wrapper. Otherwise each internal call would incorrectly
   cut off ordinary cross-method filter-before-finally search.
6. Async adapters store a fault/rejection without searching suspended callers.
   The awaiter's actual managed continuation restores its own EH definition and
   starts search there. It does not reuse ambient frames from Promise creation.
   Task/Promise adapters must convert their outward failures through the same
   native error policy and preserve original identity/cancellation distinctions.

NPM-E18 exercises eight native/Promise boundary cases using the C# researcher's
shared hand-lowered EH model, including swallow, rethrow, replacement, primitive
throw, identity and suspension isolation. Pure-managed filter-before-finally
remains unchanged. It is model-level evidence for the policy, not a completed C#
exception compiler or the full Task adapter. Implementation acceptance requires
the real JS-EXCEPTIONS/JS-ASYNC modules and generated callback bodies.

## Export model and generated declarations

`PublicAbiModel` is created before destructive lowering/DCE and is shared by JS
export and `.d.mts` generation. It contains exported names, kinds, type parameters,
constraints, signatures, nullable/optional distinctions, constructors/properties,
representations, adapters and stability/version information. JS-C04 prints its
declaration AST with the pinned mature emitter; TypeScript does not infer C#
semantics after the fact.

| Internal C# capability | JavaScript/TypeScript export contract |
| --- | --- |
| Primitive and nullable data | Accurate native types with explicit undefined/optional metadata; range/representation policy for non-native numeric forms |
| `long`/`ulong`, arbitrary integers, decimal | BigInt or a declared typed representation, with range/precision checks. Decimal must not be advertised as an ordinary lossless JS number |
| Generic methods/classes | Expose TS generics only when their runtime operations/constraints are fulfilled; otherwise typed closed instantiations or explicit type-token adapters |
| Structs and records | Preserve C# copying, equality and mutation through a declared value/handle facade. A structural TS object is not automatically a C# struct |
| Delegates, events and closures | Typed callable/adaptor and subscription lifecycle, including removal identity and multicast semantics where exported |
| `Task`, `ValueTask`, custom awaitables | Promise adapter where selected; custom awaiter semantics remain the compiler/runtime's responsibility |
| `ref`/`out`/`in`, managed references | Typed reference cells or explicit return tuples/records, selected by ABI policy. Do not erase aliasing into by-value parameters |
| Overloaded members/operators/indexers | Stable exported names and callable/indexed facades; retain behavior even where JS lacks operator declarations |
| Interfaces, explicit implementations and inheritance | Typed public views and adapters; hidden C# dispatch remains internal. TS structural compatibility does not prove a vtable/interface relationship |
| Reflection/runtime type metadata | A declared metadata/opaque-handle API with retained roots, rather than advertising inaccessible members as available TS fields |

Not every internally supported declaration has an automatic plain-JS ABI.
An unrepresentable public boundary must produce an export diagnostic or use a
documented typed adapter; it must not ban the language feature inside C# or emit
an inaccurate `.d.ts`. Conversely, successful JS imports say nothing about export
support. Both consumers and producers require positive, negative and runtime
round-trip tests.

Declaration acceptance runs strict TS6 and TS7 consumers against the emitted
module, checks runtime export names, and executes calls. JS-C04's actual generic,
nullable, readonly, BigInt and Promise declaration-printer tests are recorded in
the Kotlin/backend validation document; the complete C# ABI model remains a
product task. `init`/required fields and constructors must have a truthful
construction API in declarations; TS readonly is a compile-time restriction,
not an assertion that every runtime object is frozen.

## Browser, worker and Node profiles (JS-C09)

Use the canonical EnvironmentProfile, HostCapability and HostBinding records.
They separate Linux host kind, architecture, ambient libraries, resolution
conditions, capabilities and actual runtime version.

Browser main-thread, Web Worker, service worker and Node profiles have distinct
ambient sets. DOM/URL/fetch/streams/AbortController and Node globals may overlap,
but that is not a reason to merge all declarations. Browser builds cannot import
`node:fs` just because Node types are installed in the development environment.
Reject incompatible imports transitively, and keep server-only implementation
assemblies out of browser bundles. These checks enforce a target contract; they
are not a security sandbox.

Browser bindings derive from pinned TypeScript DOM/WebWorker declarations and
their Web IDL provenance, with reviewed corrections and typed overloads/events.
Node bindings derive from the exact `@types/node` version and selected actual Node
runtime, preserving Buffer/view semantics, filesystem options, streams, events,
process, crypto, HTTP and native extension boundaries. A Node native add-on can
remain an external dependency in a Node deployment; it is not automatically
portable to a browser or converted from native code to JS.

NPM-E05 rejected the browser Node import, E15 exercised actual DOM/ref/focus in
Chromium, and E16 exercised real Node filesystem/cancellation/events/views/streams
and distinct import/require declaration paths. Platform API presence, permission,
secure context and browser implementation level are separate from compile-time
binding existence. Unsupported OS capabilities are recorded as host constraints,
with Node/server placement where applicable, rather than misreported as missing
C# syntax.

## Packaging, determinism and diagnostics

The independent binding package manifest records schema/ABI version, assembly
identity, npm name and integrity/range, peer dependencies, export/condition map,
graph hash, generator/extensions, required capabilities, emitted adapters and
license provenance. Binding generation can run locally and in a normal CI build.
No proprietary registry, network service or browser CLR is required by the design.

R3-N11 exercises a bounded independent package of the generated Zustand facade.
Its buildTransitive item selects the actually installed manifest; full assembly
identity, MVID, method tokens and payload hashes connect that manifest to the
installed DLL and canonical graph. A new consumer compiles by PackageReference,
without adding the generated facade source to its Compile items. Native npm
installation is a separate explicit step with the original tarball integrity.
The actual PE importer binds only the package-owned native/helper members and
keeps consumer methods in managed lowering. The finite manifest/item controls,
physical restore/installation checks and Node/Chromium observations are detailed
in [npm-round3-validation.md](npm-round3-validation.md). This research manifest
does not establish the complete production package-schema or multi-package gate.

Cache keys include every declaration input, lockfile resolution, TS adapter version,
compiler options/libs, environment conditions, projection requests, naming policy
and extension hashes. A source change outside the dependency closure should not
regenerate unrelated bindings. A changed public ABI or declaration condition must
invalidate affected consumers. Generated files include deterministic headers and
stable semantic origins; source paths specific to one checkout cannot enter an
artifact identity.

| Diagnostic family | Required detail |
| --- | --- |
| KJSI1001–1099 | Module/export/profile resolution error, exact condition and dependency path |
| KJSI1201–1299 | Native assignment/conversion/receiver/optional-write mismatch, source and destination types; KJSI1203 is forbidden undefined write |
| KJSB1001–1099 | Upstream declaration or extraction failure with original TS diagnostic/origin |
| KJSB1101–1199 | Invalid graph/merge/reference/canonical identity; no partial package publication |
| KJSB1201–1299 | Unprojected symbolic relation, requested instantiation and supported adapter route |
| KJSB1301–1399 | Expansion/resource budget exceeded with dependency cycle/path and retry controls |
| KJSB1401–1499 | Conflicting generated C#/JS names or incompatible package/extension version |
| KJSX1001–1099 | Unrepresentable export ABI, affected public member and required typed adapter |
| KJSH1001–1099 | Host capability unavailable or ambient/type leakage; precise browser/worker/Node profile |

Every public diagnostic has a stable ID, severity, source span, related symbols
and suggested repair. A budget, adapter gap or missing test is not labelled a
permanent platform impossibility. The implementation tasks must continue source
study and experiments for important unresolved upstream capabilities.

## Acceptance and costs

Foundational schema, extractor, generator, interop and host packages can each start
from versioned fixtures/mocks after JS-FOUNDATION. Independent graph/protocol gates
state that limited entry layer. Final module acceptance uses the actual upstream
semantics named in its packet: interop conversions require real runtime and
AST/emitter modules, and host/React enumeration requires real iterator behavior.
JS-INTEGRATION joins the complete source, package, build and application paths;
fixture-only success cannot accept a missing semantic dependency.

Acceptance requires deterministic graph/package output; exact positive and negative
consumers; required/optional/null/undefined and callback identity tests; meaningful
native host behavior; generated C# compilation; truthful JS/TS exports; and at least
the real generic-data/UI/browser/Node families already used locally. Compare C#
internal behavior against .NET, not against TS's erased types.

Record extraction wall time, peak memory, input/type counts, warm-cache work,
generated source size and runtime adapter/allocation sites. The baseline acceptance
for a warm unchanged graph is zero rewritten outputs and zero repeated declaration
traversal beyond hash verification. Direct compatible native calls add no wrapper
allocation; required conversion/snapshot/subscription work is separately budgeted.
No arbitrary absolute throughput claim is inferred from the research probes.

## Round-two execution and division of work

R2-N04/N05 add actual broad C# projections, dependent key witnesses, closed Checker
requests and source-derived template validation. R2-N08 independently connects C#
exports to generated JS facades, generated declaration ASTs, strict TS6/TS7
consumers and runtime identity/exception/Task/numeric checks. These do not remove
the remaining per-API conformance obligations. The original nineteen upstream
declaration diagnostics remain a negative baseline;
R2-N13 independently accepts the tested seven-file, version/hash-limited correction
lane. R2-N14–N16 add compiled library/Node consumers, separate index read/write
domains, receiver-aware callback identity and resolver/fingerprint evidence.

JS-BINDING-PROJECTION owns semantic projection algorithms; JS-BINDING-GENERATOR
owns syntax/metadata/package emission; JS-NPM-CONFORMANCE owns the independent
real-package corpus and correction/resolution evidence. None accepts itself by
replacing the compiler-generated runtime lane with declaration compilation.
