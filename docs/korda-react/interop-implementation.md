# Implementation rules for native types and generated bindings

Revision 0.3, including the open-alias binder increment. Connected execution is in progress.
This article deepens JS-C06/C07/C08/C09; it does not accept product implementation.
The current host scope is Linux. BrowserMain, DedicatedWorker, ServiceWorker and
Node remain separate capability profiles within that host scope.

## Representation boundaries

The binding service consumes the public TypeScript 6.0.3 Program/Checker API.
Its output contains owned immutable data, not TypeScript object identities.
`BindingTypeId`, `BindingSymbolId`, `BindingModuleId`, `BindingScopeId` and
`BindingSignatureId` are distinct types. None is a C03 `TypeId`, `NodeId` or
module-local method index. C03 and C06 refer to each other through a pure semantic
contract assembly; compiler algorithms, native providers and React implementations
remain separate consumers of that assembly. This avoids a project-reference cycle
without requiring a second copy of a binding graph.

The canonical C06 declaration name is `ExternalBinding`. It replaces the older
`ExternalSymbolContract` spelling; it is not an additional wrapper. It contains
the exact managed symbol, native module/import path, native operation kind,
receiver policy, native signature IDs, required conversions/capabilities and origin.

`NativeCallPlan` separates source-order evaluations from native argument positions.
The complete `NativeEvaluation`, `NativeArgument`, `NativeCallPlan` and
`ScopedNativeCallPlan` declarations in
[the ecosystem contracts](public-contracts-ecosystem.md) are authoritative.
An omitted slot has a nullable EvaluationIndex equal to null; evaluated values
carry a valid index. A detached plan carries PlanOwner with the owning module,
method, body hash and schema, so its local NodeIds cannot be interpreted against
another body.

Evaluation indexes refer to the captured list, not to source expressions that may
be executed again. Receiver capture is part of that list. Presence is one of
Present, ExplicitUndefined, Omitted or RuntimeOptional. Array/iterable/managed
enumerable expansion is separately recorded. A managed argument is never assumed
to be a JavaScript iterable merely because it implements IEnumerable.

Conversions are typed records: identity, managed-string boundary, numeric range
and representation, Optional, array ownership/element conversion, delegate,
validated structural view and Promise. Each references both a managed C03 type
and a native C07 type. Required runtime helpers are exact MethodReferences.
Foreign calls use the shared exception runtime; managed codec/BCL implementations
do not acquire an accidental foreign barrier.

## Complete type records and extraction

The independently compiled C07 declaration set includes primitive/literal/symbol,
union/intersection, object, array, tuple, generic parameter, named instantiation,
conditional, mapped, indexed access, keyof, typeof, template-literal, intrinsic
string-mapping and substitution nodes. Primitives distinguish native `object`,
`unknown`, explicit upstream `any`, `never`, `void`, null and undefined.
Native `object` is a known nonprimitive constraint; it must not become the fallback
for an unsupported relation. A `void` function return and a value-position `void`
also require different C# spellings: `void` cannot be a C# generic argument or
parameter type.

The normalized graph has independent tables for types, symbols, signatures,
modules, input identities and diagnostics. A property carries its native key,
CanOmit, ReadType, optional WriteType, readonly flag and origins. A unique-symbol
key retains the owning symbol identity; the Checker's diagnostic display name
such as `__@name@123` is never a JavaScript string key.

`BindingResolutionConfig` is part of both the extraction request and graph. It
fixes the module kind, resolution algorithm, ECMAScript target, JSX mode/import
source, project-relative configuration identity, exact configuration and library
input hashes, types/typeRoots/baseUrl/paths/rootDirs, conditions and effective
strict/optional/indexed-access/module flags. Config extends/references and their
transitive inputs are recorded, not read from an untracked working directory.
The complete normalized options hash includes effective defaults for the pinned
provider version. NodeNext/Bundler or paths changes invalidate the graph even if
the declaration text is unchanged.

Additional options use the closed boolean/integer/string/string-array value
variants. Their names must be recognized by the pinned adapter, must not duplicate
an explicitly modelled field and must have defined projection/cache semantics.
Unknown projection-relevant options are diagnostics. Normalize map keys by ordinal
order while retaining ordered path targets/conditions where resolution uses their
order. Conditions are membership tests; conditional-export object key order
retains its resolver priority. Verify the complete options hash on deserialization. Provider AST objects,
absolute checkout locations and arbitrary opaque compiler-options objects never
cross the contract.

Signatures retain their declaration order, generic scope, explicit this type,
parameter order, optional/rest markers, return type and type predicate/assertion.
Tuple elements retain label, Required/Optional/Rest/Variadic kind and readonly
state. Generic parameters retain scope, ordinal, constraint and default.

The extraction algorithm is:

1. Build a Program with the exact lock, options, input modules, libs and import or
   require conditions. Run semantic diagnostics with exact optional properties.
   Record dependency declaration failures separately from consumer failures.
2. Resolve exports and aliases by Symbol identity. Collect all merged declarations
   and origins. Install graph references before recursive member traversal.
3. Read ordinary property types at their actual declaration. For accessors, use
   the getter signature's return and the setter parameter's type independently.
   The public API queries reproduce the separation implemented by
   `getTypeOfAccessors` and `getWriteTypeOfAccessors`; do not call private Checker
   functions or delete `undefined` text from a printed type.
4. Read call/construct signatures, predicates, indexes and type arguments through
   the public Checker. Preserve overload order. Expand a named type only when its
   members are requested; an unexpanded external handle has no invented members.
5. Preserve open conditional/mapped/infer/keyof/index/template operands and their
   scopes as structured expressions. For closed requests, create a synthetic type
   alias with TypeScript AST factories and ask the same Checker to instantiate it.
   Printed type text is for diagnostics, not input to another parser.
6. When projection requires an effective intersection or named member view,
   request that view from the existing semantic snapshot. The request identifies
   the input graph/snapshot and type; stale requests fail. Reuse the same recursion
   cache so recursive shapes become references, not endlessly expanded classes.
7. Normalize deterministically and validate all references/scopes before producing
   a successful graph. Resource limits produce a diagnostic plus the expansion
   path, never an untyped success artifact.

The mature source basis is TypeScript 6.0.3 at
[`050880ce59e30b356b686bd3144efe24f875ebc8`](https://github.com/microsoft/TypeScript/tree/050880ce59e30b356b686bd3144efe24f875ebc8),
especially `src/compiler/checker.ts` (`getTypeOfAccessors`,
`getWriteTypeOfAccessors`, `getTypeFromConditionalTypeNode`,
`getTemplateLiteralType`, `getMappedType`,
`isValidTypeForTemplateLiteralPlaceholder`, `inferFromLiteralPartsToTemplateLiteral`)
and the public type contracts in `src/compiler/types.ts`. This is Apache-2.0 code.
Keep source/function/license and adapted-test lineage for any targeted port;
calling the public Checker does not require porting its whole type system.

## Open alias binders and lexical admission

C07 wire 0.3 introduces the canonical `GenericAliasType` declaration record.
Enumerate actual TypeAliasDeclaration parameters before examining the checked
body. Install the alias and its parameter records before walking constraints,
defaults or recursive references. The observed `Phantom<T, U = number> = number`
has the same checked target as a nongeneric number alias and no body alias
metadata. A graph that begins only at that checked target loses declaration
arity and defaults. The new record retains them without changing the target's
number representation or creating a native object.

The finite open-binder profile uses the following reproducible rules. They extend
the earlier closed profile without reclassifying its observations:

1. Keep alias symbol identity from the normalized package/module/declaration key.
   Derive its scope from the profile name, canonical key and the `alias` owner
   path. Anonymous infer, mapped and signature owners use labelled semantic paths
   from that named root, not source offsets, parameter names or Checker object
   IDs. Different owners cannot claim one scope. Parameter positions are ordered,
   contiguous and unique; every parameter has exactly one declaration binder.
2. Preserve declared constraint/default edges. A default can reference enclosing
   scopes and earlier parameters, not itself or a later parameter. Retain legal
   nominal recursive constraints; reject direct circular parameter constraints.
   The actual Checker still owns language typing. Independent transport validation
   checks represented ownership and relations, not all TypeScript assignability.
3. A conditional's inferred parameters are bound for its extends representation
   and true branch. Its false branch retains only the enclosing environment.
   Resolve shadowed names through the actual Checker symbols. Preserve repeated
   inference of one parameter as one binder. A mapped key binds its name/value
   expressions; its constraint is evaluated in the enclosing environment. A
   generic call signature binds its parameter and result types independently.
4. A named instantiation identifies its declaration and argument list. Verify
   required/defaulted arity before requesting specialization. Named recursion
   remains finite; do not expand a recursive alias until a budgeted semantic
   request requires it. Direct transport cycles that bypass declaration references
   are outside this finite profile and receive an explicit diagnostic.
5. For this profile's type/signature IDs, use schema-declared graph edges and the
   rooted partition/refinement encoding established by the closed experiment.
   Include alias definition identity, scopes, parameter positions, constraints,
   defaults and symbolic operands. Exclude origins, allocation IDs and the display
   name of a generic parameter from semantic identity. Preserve names in content
   and public API shape: alpha-renaming can keep type IDs while changing the
   generated declaration spelling and content hash.
6. Verify IDs independently after typed record admission. Keep complete-options,
   public-shape and full-content hashes distinct. A leading comment and physical
   checkout relocation do not change semantic identity; arity, default and
   constraint changes do. Check capability/schema before records, and reject a
   new kind even if an incompatible sender supplies an old schema label.

Admission checks every schema reference in every table entry, including records
not reached from exports. Signature.ThisType is a separate reference and binder
use; the receiver is not an ordinary positional parameter. Reject unknown enum
values instead of accepting an integer outside the declared enum. Re-entering the
same binder through a property's read/write paths is idempotent; a different owner
claiming the same parameter remains an error. Final graph diagnostics use the
binding range KJSB1160–1184, not the persistent-collections KJSB24xx range used by
the preliminary local probe.

The canonical JSON identity profile orders keys by ordinal UTF-16 units and
escapes each unit at or above U+007F with four lowercase hexadecimal digits.
Both producer and independent consumer implement that rule, including surrogate
pairs; native observable literals/keys retain NativeUtf16Text. Native JSON encoder
defaults are not an identity contract. Greek/non-BMP declaration names and distinct
lone-surrogate/replacement literals are actual source controls.

For a closed mapped shape, read effective readonly modifiers from the public
Checker's expanded TypeNode members. Original property declarations can be absent
or retain a modifier removed by mapping; neither is the effective closed result.
The final bounded projection experiment serializes a new closed public graph and
admits it independently before exporting C# projection facts. Its readonly optional
constructors cover a finite literal subset and retain read/write/presence metadata;
they do not establish a general creation domain from a readonly read type.

The bounded new source, protocol and specialization evidence is maintained in
[npm-round4-validation.md](npm-round4-validation.md). Closed third-round records,
complete generic assignability, merged declarations and every symbolic C07 kind
retain their separate evidence boundaries.

## Projection invariants

Closed mapped/event types produce named fields with exact callback types.
Finite string and numeric literal families produce constrained named values.
A lone `true` literal cannot widen to bool merely because C# has a bool keyword.
General unions retain explicit typed alternatives; overlapping alternatives are
not assumed to have a unique discriminator. Native object identity and ordinary
C# unions/boxing remain governed by their respective contracts.

An asymmetric native accessor can have a typed read property and a separately
named native-set operation because an ordinary C# property cannot declare two
different accessor types. Props optionality instead retains the native write
constraint in metadata and is checked by the binding assignment analysis.

Open dependent methods need a determined projection. For a finite key family,
typed property-key witnesses can preserve `T[K]` through a C# result type
parameter; fully closed Checker specializations provide the other general route.
Neither route permits replacing the result with object. Connected validation and
the precise acceptance cases are recorded as they close in
[npm-round2-validation.md](npm-round2-validation.md).

## Dependency lists and React ownership

The sole UI operation remains
`React.Element<TProps>(Component<TProps>, TProps)`. React, Props, Component and Hook
facades belong to a separate authoring assembly; only immutable ElementPlan data
belongs in the semantic contract assembly. ElementPlan refers to C03 nodes and
contains ordered Field/Spread/Children/Key operations and ownership information.

Hook dependency lists are **not ReactNode**: an effect may depend on a stable
managed model, native handle or ref that is not renderable. Use distinct typed
Dependency and DependencyList interop values. Primitive dependencies use explicit
native scalar conversion; `Dependency.From<T>` preserves the selected managed or
native identity and any semantically required box. Collection expressions build
the list. No-list, explicit undefined, explicit null and an empty array remain
separate native inputs. Hook overloads preserve their native argument count.

These declarations and conversion choices require actual generated consumers;
compiling a throwing external facade alone is not runtime evidence. Research uses
the shared compiler, with its recorded frontend route, rather than a separate
handwritten JSX replacement. React owns component/Hook invocation and all native
rendering. No native callback is allowed to expose an internal managed EH token.

## Omitted arguments and scoped plans

`NativeArgument.EvaluationIndex` is nullable. Omitted arguments have no evaluation
index; all other states reference a valid captured evaluation. Native positional
emission may trim trailing omitted positions. An omitted interior position emits
undefined and never shifts later arguments left. Optional property absence still
belongs to property construction, not positional argument trimming.

A detached or cached `NativeCallPlan` is wrapped in
`ScopedNativeCallPlan(PlanOwner, NativeCallPlan)`. React uses the analogous
`ScopedElementPlan`. PlanOwner binds module identity, MethodId, body hash and IR
schema. A plan embedded in a C03 method can inherit that exact owner. A bare
NodeId cannot be resolved against an arbitrary module, method or newer body.

## Source-derived template validation

Template types that require validation of a runtime string generate a named value
facade with an explicit Parse/TryParse boundary. Closed finite literal families use
constrained constants. The validator consumes structured template operands, not a
printed TypeScript type re-parsed by a regular expression.

For literal input strings, port the pinned TypeScript delimiter inference and
placeholder-membership rules. Prefix/suffix checks precede delimiter matching;
intermediate delimiters use the same first-match behavior, including adjacent
placeholders. Number membership uses the nonempty/finite numeric rule, not an
integer-only approximation. Bigint membership follows its token grammar, while
string mappings use the specified JavaScript casing operation. Preserve source
and license provenance of the adapted functions and their independent Checker
comparison. [R2-N05](npm-round2-validation.md#r2-n05-closed-requests-and-template-membership)
records the finite executed corpus and separates it from symbolic inference.

## Native argument presence before Emit

The source frontend records `IArgumentOperation.ArgumentKind` and selected
parameter identity before lowering. Emit can erase the difference between an
omitted C# optional argument and an explicitly supplied equal default. A PDB span
alone cannot reliably recover it when one statement has several calls or an
optimization changes instruction correspondence.

For the static-IL route, a pre-Emit transformation can make this semantic fact
explicit: create an exact-symbol trampoline per resolved native call, preserve
parameter names/defaults and the original argument list, and attach a unique
CallSiteId with parameter presence/source ordinals and original source origin.
The managed trampoline body calls the original facade for a language/oracle
comparison; the JS importer binds that exact generated symbol to the recorded
native call plan. The JS side does not execute a duplicate user body. A site with
omitted trailing arguments trims them; an omitted interior argument becomes
undefined; explicitly supplied undefined retains its position and arity.

This route requires an actual equivalence test for named argument ordering,
side effects, default values and exact native argument count. Generic, reduced
extension, byref and params forms require their corresponding proven rewrite;
a bounded implementation must diagnose unimplemented forms. It cannot guess from
IL or call every undefined value omitted. The ongoing research uses this same
shared compiler hook, not a second compiler or fixture-name replacement.

## React Compiler and export ABI boundaries

A React Compiler transformation is permitted only after the React lowering owner
proves that the generated component's Hooks and dependencies are visible in the
emitted region. An opaque managed invocation is not that proof. Preserve an
explicit opt-out otherwise; the actual stale-state counterexample and successful
controls are recorded in R2-N09.

Public JS exports select a typed ABI representation separately from internal C#
support. Native bigint preserves signed 64-bit values with range checks. Nominal
class views use a weak identity cache and validate imports; struct facades copy
value storage at each boundary. Generic entry points that observe T retain an
explicit invariant TypeToken<T>; closed generic constructor factories are cached
by their actual managed type arguments. Task and callback adapters use the shared
foreign-entry/foreign-call protocol. The same frozen PublicAbiModel drives both
facade emission and declaration ASTs. R2-N08 validates a finite connected corpus;
unknown public shapes still require an explicit adapter/diagnostic and are not
silently published as object or any.

## Native text and C# emission boundaries

Native text is a sequence of UTF-16 code units. The canonical C07
`NativeUtf16Text` record carries `ImmutableArray<ushort>` and is shared by C06
public exports and C04 native-text AST fields. Convert a C# memory string by
indexing each char and casting to ushort; reconstruct by casting each unit to
char and constructing the string. Do not enumerate Unicode scalars or transcode
through UTF-8. The tagged wire payload validates every numeric element in
0..65535 and preserves isolated surrogate units. Canonical symbol/cache keys
encode arbitrary native text as an unambiguous ASCII code-unit sequence; a lossy
diagnostic string is never the identity input.

The C# token writer is separate from metadata transport. It escapes quote,
backslash, controls, U+0085, U+2028, U+2029 and surrogate units in regular string
tokens. An attribute string still passes through the CLI SerString encoding, so
keys with unpaired surrogates use an actual ushort-array attribute carrier.
Attribute decoding reconstructs the name from validated numeric elements. Literal
families reference graph identities and exact graph payloads; they do not pack
arbitrary literals into delimiter-joined attribute strings. R2-N12 records both
the real failed string-carrier experiment and the corrected compiled roundtrip.

## Graph-driven native consumers and component imports

A generated plain-shape policy maps each exact managed backing field to its
owned native property key and independent read/write BindingTypeId. Get/set
conversion preserves native absence and explicit undefined. Callback conversion
uses the selected signature, a per-runtime identity cache and the common
foreign-entry/foreign-call protocol. A callable object retains its call signatures
and its ordinary properties; projecting it as only a delegate would lose APIs
such as action-creator matching and its literal type member.

A component import is a stable `Component<TProps>` handle. The associated Props
declaration derives from the single authoring Props base, and the native component
is invoked by `React.Element(component, new() { ... })`. A component import must
not be emitted as a directly called C# render function. Framework semantic types
such as ReactNode use explicitly registered exact-symbol mappings. Property
names alone never select that mapping. Imported component properties are handled
by the binding policy; React's separate ownership pass recognizes their Props
inheritance without installing a competing field policy.

Closed application adapters may select a schema, feature set or generic package
instantiation. Their bodies are recorded as application TypeScript; generated C#
consumer and callback bodies remain separately attributable to the compiler.
Selecting that boundary does not establish support for every open signature of
the original package. R2-N11 provides an actual connected subset; subsequent
package conformance must continue to exercise the original runtime and the
same generic graph/projection mechanism.

## Upstream declaration corrections

An explicit correction registry binds package identity, exact version, original
content hash, AST declaration/member selector and reviewed operation. The
extractor runs it through an isolated CompilerHost overlay. It must reject a
version/hash mismatch or unexpected syntax shape, preserve the original
diagnostic ledger, record original-to-corrected source spans and include the
registry/adapter/output hashes in extraction and cache identity. Installed npm
declarations are not silently modified and skipLibCheck is not the correction.

Corrections need independent positive/negative consumers and any relevant native
control. Generic aliases are transformed structurally from the pinned source
AST; adding an intersection merely to satisfy a constraint is invalid if it
changes keyof, indexed access or conditional branches. R2-N13 records the seven
actual corrected files, nineteen original failures, strict clean result and
independent controls. It remains a bounded compatibility artifact with explicit
version scope, not a per-package special case inside the language compiler.

## Indexed reads, writes and native method values

`BindingIndexSignature(Key, ReadType, WriteType?, Origins)` uses independent
value domains. With `noUncheckedIndexedAccess`, an ordinary numeric dictionary
read includes undefined while its write accepts number. A readonly index has no
WriteType. The generator exposes a typed read indexer and `SetIndex(key, value)`
when those domains differ; it cannot use one C# indexer type to describe both.
The explicit native-array view similarly returns `JsOptional<T>` for an unchecked
index and accepts T for indexed writes. A missing value's guarded Value access
raises the declared managed error; an absent numeric element must not become 0.
`required` and `init` remain the Props construction surface. General mutable native
views require their separately declared set policy and receiver semantics.

An imported method value can share its native prototype function with another
object. A BoundHandle conversion caches by original function, native receiver and
conversion contract. Re-reading one object's member returns the same view;
reading another object's member retains that object's receiver. Explicit unbound
and explicit-this operations remain separate policies. An outgoing delegate
adapter is cached by the managed delegate identity and its conversion ABI, rather
than by a Checker-local function node or parameter spelling. The converted
function used for remove/off must be the one originally used for add/on. Incoming
reverse associations are weak and include the selected contract; they cannot
silently reuse an adapter with a different argument/result conversion.

R2-N14/N15 execute these rules through the common compiler and actual libraries.
The finite research callback cache covers its closed conversion shapes. Production
cache keys also include the managed type/conversion identities, generic context,
receiver policy and exception/ownership behavior. A structural native-type hash
alone does not prove that two managed callback adapters are interchangeable.

## Stable shape fingerprints and nominal identities

Source content, source spans and snapshot-local table positions identify evidence
and invalidation. They do not determine a generated public name. Retain the
package/module and fully qualified lexical declaration owner for named symbols;
retain binder ownership/ordinal for generic parameters. Distinct unique symbols
remain distinct even when both are named `tag` in the same input file. Diagnostic
spellings such as `__@tag@123` are excluded from generated member identity.

The measured fingerprint procedure operates on the reachable owned graph:

1. Select type edges by each node, shape, signature and tuple schema. Index Key,
   read/write values, generic-parameter arrays and inferred-parameter arrays are
   genuine edges. A literal containing `t1` remains literal text.
2. Describe semantic fields and ordered edges; replace nominal-symbol references
   with their stable qualified lexical identity. Exclude source offsets, content
   hashes, local IDs and expansion-cache state from the public shape descriptor.
3. Refine partitions of equal labels by the ordered classes of their successors
   until no class splits. Traverse the rooted quotient deterministically. This
   removes graph-allocation/sharing differences while retaining recursive edges,
   overload order and distinct nominal labels.
4. Hash the canonical rooted descriptor plus the projection policy/role. Keep the
   full descriptor for collision validation. Hash source/config/correction inputs
   independently for artifact invalidation.

The scratch implementation uses bounded full-pass partition refinement. Its
successful finite comparisons are not a linear-time performance proof. Production
uses SCC/worklist processing, counts refinement work separately, obeys a declared
resource budget and diagnoses exhaustion without widening a type. This algorithm
is an owned normalization mechanism; it does not claim to decide general
TypeScript assignability or replace the Checker's conditional/generic inference.
R2-N16 includes actual insertion and nominal-identity counterexamples.

## Research snapshot, canonical protocol and execution provenance

The executable research extractor uses a compact graph with local `tN` references
inside one snapshot and preserves the actual Program/Checker facts. It is an
experimental adapter input. The complete immutable C07 declarations in
`public-contracts-ecosystem.md` define the production wire contract with separate
Binding IDs, scopes, inputs and signatures; the compact JSON is not a completed
serialization implementation of that contract. Its public C# names use the stable
fingerprint above, while its internal IDs remain scoped to the recorded snapshot.

R3-N09 adds a real producer from those Checker facts into the existing public C07
records, with package-relative identities, exact native-text/number carriers and
independent signature/module tables. An independent .NET consumer referencing the
actual shared assembly validates the closed profile, wire hashes and independently
recomputed type/signature identities before lowering to a private projector input. The projector does not reopen the Checker
in this route. Source offset and unrelated-export changes plus local relocation
exercise identity stability; compiled C# and direct npm execution test the result.
The closed identity descriptors include only schema-declared edges and collapse
equivalent reachable cycles by partition refinement. Origins/allocation IDs are
excluded; exact literal payloads, predicates, nominal symbol keys and signature
order remain. Module/export pairs survive lowering; unqualified duplicate names
are diagnosed. Predicate data is retained, while unsupported C# narrowing requests
receive an explicit projection diagnostic. The detailed counts, construction,
review counterexamples, profile limits and invalid-input diagnostics are in
[npm-round3-validation.md](npm-round3-validation.md). Full C07 generic/symbolic
variants, scope validation and service orchestration are still acceptance work.

R3-N10 makes three further rules concrete. Populate every admitted closed
intersection EffectiveShape from actual Checker expansion; an absent research
expansion cannot become an empty object shape. Assign requested root names before
recursive C# emission, and generate a non-constructible callable handle with a
typed native-function factory for the proved single-call profile. Preserve its
optional properties instead of erasing them to a plain delegate. If an optional
property's read and write domains differ, emit an optional read and a separately
typed setter; do not exempt CanOmit from the asymmetric-accessor rule.

Native execution can violate even an error-free upstream declaration. The N10
primitive-state replacement and initialization-time getter controls produce an
object and undefined where the real declaration says number. Check that boundary
before managed Double conversion and issue the explicit research domain error.
Do not coerce those values into NaN and report equality with native behavior.
These are rejection controls, distinct from the thirty normal lifecycle/property
observations in each generated variant and host. The preserved before/after
evidence and exact publication chain are recorded in the round-three validation.

R3-N11 carries those generated declarations and the admitted canonical/projector
payloads through an actual independent local NuGet package. Resolve the installed
manifest through the package's evaluated buildTransitive item, match its actual
assembly/MVID/method metadata and payload hashes, and import the installed facade
PE together with the new PackageReference consumer PE. Assembly-qualified keys
must survive the join. Derive native registrations from the binding assembly's
metadata; a consumer-owned method cannot enter that replacement set. Keep npm
installation explicit and verify the selected import condition against the new
consumer's installed package. The same thirty normal observations and two domain
rejections execute through this route in both Node and Chromium variants.

The N11 package admission retains a previously independently admitted closed C07
graph. It verifies that exact packaged payload and original source identity; it
does not call this a new generic Checker proof or complete production package
validation. Its 22 parsed-manifest/item perturbations, actual locked-restore
failure, six installed NuGet payload comparisons and 52 original npm file
comparisons remain distinct evidence lanes. The common publication pins the
metadata reader/importer and actual installed inputs as well as generated output.

The actual extraction identity now includes the pinned provider version, all
parsed option values, root/extended configuration content, Program source inputs,
package manifests, resolved import/require declarations and the correction
ledger. Public `getModeForUsageLocation` and resolved module symbols identify the
Program's selected branch. Unknown compiler options are retained as diagnostics.
This probe verifies cache invalidation after an option change. Canonical default
normalization, project-reference orchestration and failed-lookup/directory watcher
invalidation remain production implementation gates with explicit owners.

Every final executable consumer first verifies the common compiler publication,
run ID, source/IR/output hashes and transitive helper hashes. Browser bundling also
records its actual input closure and output hash; the Chromium driver checks them
before loading the page. The export declaration producer requires its ABI's bound
hash to equal the admitted compiler artifact and records that run/provenance in
its declaration manifest. These checks establish which source and generated
artifact ran; they do not turn a native control, an application TS adapter or a
research graph fixture into compiled C# evidence.

Export aliases must be resolved before selecting a Checker type-side or value-side
query. R3-N07 found that querying a type-only re-export as a value could return
Checker any without a source diagnostic. Preserve the exported alias and resolved
declaration identities and query the actual declaration kind; never relabel this
failure as an intentional upstream any. Likewise, bare native import specifiers
remain package specifiers rather than becoming compiled-directory paths. Import
and require conditions must remain distinct in both execution and provenance;
hashing a CommonJS target is insufficient evidence for its separate ESM target.

## Tuple construction, optional reads and variadic suffixes

Canonical `TupleElement.Type` is the declared element/write domain. Optional
adds undefined to its derived read domain; it does not automatically permit an
explicit undefined write. Obtain that declared type from the Checker's actual
tuple property symbol. Retain labels, element kind and readonly state separately.
The compact research graph carries a derived read edge for audit, not a second
canonical tuple schema. R3-N03 exercises the distinction with original upstream
variadic declarations and precise exact-optional controls.

Generate constructors for legal argument counts. A required element whose type
includes undefined is still required. Mutable tuple writes use an explicit typed
setter when read and write domains differ; readonly views expose no setter.
For a closed rest followed by fixed suffix elements, derive the suffix index
from the actual native length. Do not accidentally index the suffix by its
declaration ordinal. A destructured rest accessor returns a declared copy;
live-array views need a different explicit ownership contract. Neither a
readonly facade nor a successful native identity test implies runtime freezing.

Runtime union guards for admitted tuple alternatives check array kind, legal
length and each relevant element domain. Preserve overlapping alternatives rather
than inventing a unique case tag. Reject unresolved open variadic projections
with their type path; they remain work for closed specialization or a verified
generic facade. The 21 executed tuple scenarios are not a general structural
assignability implementation.

## Native errors, completion state and adapter identity

ForeignCallBarrier and ForeignCallbackBarrier separate native catch/finally from
the outer managed search. A generated callback's finally runs before native
handling. If native code swallows the error, the outer filter must not run;
rethrow starts that search only after native finally. Keep the original managed
exception identity across reentry and preserve a replacement native value in the
declared wrapper. R3-N04 executes these paths through actual generated C# bodies.

Native errors include zero, false, null, undefined, symbols and arbitrary objects.
Neither truthiness nor string conversion is an error policy. A broad runtime
catch predicate accepting Error does not make a native Error an already managed
exception: preserve identity only for the admitted managed descriptor. Wrappers
retain the original native value and the selected managed type. React suspension
is a separately declared protocol and must not be wrapped as an ordinary error.

Promise→Task rejection explicitly selects the faulted state. Task completion
distinguishes an omitted error argument from explicit undefined. Convert a result
inside its conversion-error handler, then complete outside that handler; a
continuation failure is not grounds for a second completion. Task→Promise uses
the managed task result operation so faults cannot become successful undefined.
Internal completed-await behavior remains synchronous where .NET requires it;
the explicit Promise boundary has its native microtask behavior.

Cache Task/Promise and callback adapters by their complete admitted conversion
contract, including result representation and error policy. The same Promise with
a different error policy needs a different managed view. Reverse callback identity
is valid only for the matching contract. Use weak native/managed keys, while
active subscriptions retain their explicitly owned strong roots until disposal.
The finite identity controls do not prove all cancellation, realm or generic ABI
equivalences. Raw floating values additionally unwrap through the registered
numeric adapter; a managed exact-bit carrier must not leak into a native number
parameter, and the host boundary makes no unsupported NaN-payload promise.


## Real-library optional domains and projection provenance

R4-N05 supplies original Zod 4.6.7 schema roots through the public C07 graph and
an independent typed consumer. An optional property's write domain may itself
include undefined. Preserve that entire checked union independently from CanOmit;
do not subtract undefined from a read domain to guess the write contract.
Zod ordinary optional and exactOptional both allow omission but differ on an
explicit undefined write. Defaults and transforms can also change input/output
requiredness or value type. The concrete TS, C# and original-runtime controls are
recorded in [npm-round4-validation.md](npm-round4-validation.md).

The typed projection output is a private bridge artifact. Its own success flag
and copied input hash are insufficient evidence: an altered string-to-number
fact previously generated an incorrect, compilable surface. Bind every consumed
fact to the precise independently admitted consumer output. The research bridge
pins and reexecutes that consumer, compares output bytes and refuses divergence
before producing code. This also hardens the earlier R4-N04 bridge while retaining
the original consumer/producer identities and 0.0.4 archive bytes. A production
service may provide a different authenticated transport, but cannot delegate
admission to fields supplied by the artifact being admitted.

Managed name allocation operates over each complete declaration scope: the type
namespace including runtime carriers, the facade method container, object members
and constructor parameters. Preserve ordinary unique names; escape keyword tokens,
resolve collisions injectively and retain exact external names in the mapping.
Do not fix a member collision while allowing the alias to collide with a carrier
or its enclosing facade class. The independent legal-source failures for
case-distinct properties, a keyword, carrier/container root aliases and mutable
arrays must survive actual generated C# compilation after admission. These data
carrier checks do not imply C#-generated JavaScript or native-library invocation.
