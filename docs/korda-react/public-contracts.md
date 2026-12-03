# Compiled public contracts and implementation boundaries

Direction: **Korda-React-01**, round-three declaration candidate **0.4.0**, Linux only.
This document makes the previously incomplete cross-module declarations concrete.
It does not accept the experimental compiler as a complete implementation of them.
These complete candidate declarations supersede the first-round proposed 0.1.0
snippets. Domain algorithms and the final Plan consume this single assembly layout.
The service activation extension in section 7 introduced C10 wire 0.3. The
clean-environment continuation adds the evidence-driven C07 generic-alias binder
in section 8 and C07 wire 0.3. The bounded readonly RVA amendment in section 10 adds
FieldOperand and requires C03 wire 0.3; runtime, build and package protocol
versions retain their independent values. Historical compilation and
execution observations below retain their original declaration and wire versions.

## 1. Complete declaration units

| Declaration document | Contracts covered | Contents |
| --- | --- | --- |
| [Core declarations](public-contracts-core.md) | JS-C01, JS-C02, JS-C03, JS-C05 | Resolved target profiles, stable and local IDs, types, constants, expression/region trees, pattern decisions, analyses, pass and source/IL frontends, runtime helper/type/EH/suspension contracts |
| [Backend declarations](public-contracts-backend.md) | JS-C04, JS-C12 | Closed JS/declaration AST, scoped emission units, immutable artifacts, link roots, cache fingerprints/invalidation, build/watch/development/debug protocols |
| [Ecosystem declarations](public-contracts-ecosystem.md) | JS-C06–JS-C11, JS-C13–JS-C15 | Checker graph, imports/exports, React lowering metadata, Linux hosts, wire and construction model, cursor/transport, source exposure, fixture/report and package/reuse contracts |

These are whole compilation units. There are no ellipses, unresolved placeholder
record names, provider AST instances or substitute TypeId definitions. Public
React authoring facades belong to their separate package and compilation oracle;
only immutable ElementPlan metadata is in the shared contract assembly.

## 2. Resolve the assembly cycle explicitly

The first-round boundary descriptions made BoundModule contain PublicAbiModel and
external bindings, while the interop records themselves referenced core TypeId,
NodeId and MethodReference. Putting these records in mutually referencing IR and
interop projects would create a project cycle.

The selected arrangement is one **pure semantic-contract assembly**:

`src/JavaScript/Korda.JavaScript.Contracts/` contains the declaration units listed
above. Separate namespaces and file ownership retain semantic authority. Frontend,
runtime implementation, linker, emitter, Checker adapter, binding projection,
React adapter, codec builder and build service reference this assembly. It has no
dependency on their implementations or on Roslyn, Babel, TypeScript, React or
ASP.NET packages. A namespace grouping is not an instruction to put a provider in
the contract assembly.

Domain algorithms stay in their own projects. Foundation materializes the already
specified declarations and project references; it does not invent the missing
interfaces. After its file handoff, each declaration file has one owner. Changes to
shared records require producer/consumer review, schema/ABI decisions and affected
fixture reconstruction. JS-INTEGRATION owns solution and dependency registration.

## 3. Non-negotiable representation invariants

1. TypeId, MethodId, FieldId, NodeId, OriginId and related integer IDs are nonzero
   **module-local** references. SymbolReference combines logical module identity
   and a canonical symbol key. A body/content/profile hash never changes logical
   identity. Resolver services use one explicit owning module; external headers
   are interned into that module before returning local IDs. An external body is
   loaded with its defining module, not interpreted with the caller's ID table.
2. EmissionUnit contains its own ModuleIdentity, OriginTable and source inputs.
   Two modules may both have OriginId(1). Combining their maps without retaining
   that scope is invalid. Re-exports carry remote string names separately from
   local JsNameId bindings. AMD remains a declared module format alongside the
   first-round ES/CommonJS/UMD/plain routes.
3. Exact integer, IEEE, decimal and UTF-16 payloads use tagged strings/words.
   No JSON Number conversion may round 64/128-bit integers, lose negative zero,
   canonicalize an observed NaN payload or replace unpaired UTF-16 code units.
   A fresh managed string and an interned literal keep different creation facts.
4. RegionBody is the authoritative body. ControlFlowAnalysis and other analysis
   records carry the body hash and are derived values. Rewriting a body invalidates
   the relevant analyses and any VerifiedModule proof. It does not create a second
   independently mutable CFG. The experimental static-IL transport is not this
   canonical representation merely because it contains typed nodes.
5. NativeEvaluation preserves source order; NativeArgument separately maps native
   positions, omission and spread. Optional read type, writable type and property
   presence remain distinct in BindingProperty. Explicit TS any/unknown/object
   nodes retain their native meaning; they are not fallback types for a failed
   projection. Binding IDs are semantic identities, not local C03 indexes.
   NativeUtf16Text transports arbitrary native keys, literals, template segments,
   module specifiers and import/export names as immutable UInt16 units. The same
   payload reaches the JS/declaration AST. Local identifier-only names remain
   separately validated strings; UTF-8 or CLR attribute SerString cannot serve as
   a lossless transport for arbitrary JavaScript text.
6. ConstructionPlan records exact creator/accessor/callback identities, effective
   defaults, creation-initializer order, duplicate/required checks, replay versus
   converted-value caching and serializer EH. Wire values never substitute for
   internal managed representation or JS native ABI values.
   SerializationPlan independently records getter/field reads, predicates, order,
   nullability/reference policies and buffered versus continuation mode. Serializer
   exception conditions/actions distinguish missing paths, framework markers and
   NotSupportedException wrapping; a generic wrap-as-JSON action is insufficient.
7. ImmutableArray artifact bytes and their declared length/hash are verified again
   before publication. ReadOnlyMemory input/service buffers have explicit borrowed
   lifetimes and cannot be retained after their producer reuses a lease. A protocol
   serialization copies the declared bytes; it never serializes a mutable provider
   object or treats a process memory address as stable identity.
8. CacheFingerprint separately includes roots, origins, profile, references,
   binding/public ABI, pass identities, provider identities and observed semantic
   dependencies. A source-map-only change can invalidate emission without changing
   logical symbols. Inline-body changes propagate through recorded body edges.
9. The exact imported metadata includes full type/method/field accessibility, immutable RVA bytes, method code/implementation flags, ordered custom modifiers at their complete signature positions, vararg sentinel position, MethodImpl declaration/body associations, InlineArray length, fault and finally bodies, and property/event/accessor/attribute metadata. A later backend does not recover missing semantics by reaching back into Roslyn.
10. Cross-module origins are qualified by ModuleIdentity. Exception activation
    definitions, original throws and ordered rethrow histories retain that owner;
    two modules' OriginId(1) values cannot alias in a runtime exception trace.
    Diagnostic provenance does not determine execution scope. Activation
    definitions and pending transfers separately carry PlanOwner; local region,
    handler, type and target-block references resolve against its exact module,
    method, body hash and schema. Closed MethodReference type arguments use that
    execution module's intern table. A pending transfer's target is not inferred
    from its possibly empty cleanup list. Each cleanup activation has its own
    execution owner, and stale owners are rejected before resumption.
    Plans cached outside a body carry PlanOwner (module, method, body hash and
    schema); embedded plans inherit the containing body scope. A detached
    suspension activation retains its logical exception phase independently of
    its attachment state. Detach/attach tracks the same runtime activation ID;
    neither the diagnostic origin nor the shared plan owner identifies an instance.
    Pre-Emit source plans use stable source type/method references and explicit
    source module/origin ownership. Import records exact carrier consumption and
    a source-type-to-local-ID remap; neither PDB proximity nor accidental numeric
    ID equality identifies a call across the Emit boundary. Omitted source
    arguments have no source evaluation ordinal.
11. Reader checkpoints carry reader identity and input revision. Restore rejects a different reader or any intervening Supply; incomplete TrySkipValue rolls back. Final-only SkipValue remains a separate operation. Value copies have independent cursors/reader identities and retain immutable input leases; Supply does not overwrite a live copy. Buffered replay holds the relevant input lease, while converted streaming values do not retain stale cursors.
12. FilterPlan has a typed BooleanResult belonging to its own body; its normal exits yield that result and cannot return from the containing method. CLI endfilter converts its Int32 truth value explicitly.
13. ArtifactManifest includes resolved profile content as well as its logical ID. Compatibility must reject a same-ID/different-policy artifact. Package ranges preserve ecosystem, complete expression, parser identity and prerelease policy; an npm disjunction is not one numeric interval.
14. Debug variables have explicit parameter/local identities, typed field/index storage paths, source scopes and generated live ranges. Unavailable/optimized-out storage is explicit. Compiler-generated control has its own source provenance; it never inherits an unrelated user span.
15. Schema validators reject unknown variants, invalid discriminants, missing
   references, inconsistent field combinations and unsupported versions before
   printing or publication. C# record construction alone is not semantic validation.
16. A declared generic alias and its target type have separate identities.
   GenericAliasType preserves the declaration owner, lexical scope, ordered
   parameters and target even when the Checker interns its body with a nongeneric
   primitive. An unused parameter, default or constraint is not erased from the
   callable projection contract. Inferred and mapped binders retain their own
   lexical visibility; a valid reference is not necessarily visible everywhere.

The authoritative algorithms and diagnostics remain in JS-C02–JS-C15. These
declarations fix their data boundaries; a type count is not a feature pass count.

## 4. Actual local compilation and contract observations

The Linux experiment compiled the complete units with SDK 11.0.100, C# 15,
nullable enabled, deterministic output and warnings as errors. It then built a
separate fixture producer and consumer referencing the same Contracts assembly.
The three-project build completed with **zero warnings and zero errors**. The
contract assembly references only System.Runtime, System.Collections.Immutable
and System.Collections; the React authoring class is absent from it.

The round-two sixteen-unit Contracts assembly exposed 802 public types. The
consumer executed **86 explicit structural/protocol checks**: the twenty core
checks below, fifty wire-contract checks, two binding-index checks and fourteen runtime
origin/owner checks. The earlier 72-check observation preceded the runtime-origin
amendment; its result does not substitute for rebuilding the amended assembly. These
counts describe bounded schema/protocol observations, not compiler feature passes.

| Check group | Actual observation |
| --- | --- |
| Provider separation | No Roslyn/Babel/TypeScript/React/ASP.NET assembly reference; React authoring facade remains separate |
| Complete model roundtrip | A typed module with a real constant/return region, origins and a PublicAbiModel/BindingGraph roundtrips through a closed discriminated JSON projection |
| Reference failures | Duplicate type ID, a return referring to a missing expression and an origin extending beyond its source are rejected by the bounded contract fixture validator |
| Exact payloads | Double negative zero, a NaN payload, unsigned 64-bit maximum, signed/scaled decimal words and raw UTF-16 units survive transport |
| Native evaluation | Valid source-order evaluation/native-position mapping is accepted; an out-of-range evaluation reference is rejected; omission has no evaluation index and an omitted slot claiming an evaluated expression is rejected |
| Scope and cache | Two emission units safely reuse local origin ID 1; a diagnostic for B resolves B.cs instead of A.cs; changing origin or root fingerprints changes cache identity; same profile ID with different resolved content remains distinct |
| Native UTF-16 protocol | Native property keys and string literals preserve isolated surrogate units, line separators and a valid supplementary pair through typed JSON transport; a unit outside UInt16 range is rejected |
| Wire names and policies | Exact UTF-16 names, distinct numeric/string/tagless discriminators, independent read/write fallback/null rules, active metadata and four reference modes survive typed transport |
| Executable wire plans | Closed declaring/method generic contexts, constructor versus factory, current-DTO versus retained-service receiver, exact argument roles, ordered delegates and populated-member reads retain their distinct identities |
| Delegate controls | Actual .NET closed-static delegates, including a null bound target, establish that a retained service can occupy parameter zero without an instance receiver; contradictory receiver/argument plans are rejected |
| Reader and stream ownership | Independent copies, input leases, TrySkip versus final-only Skip, real final-block flags and explicit buffer-capacity/provider policy remain separate protocol fields |
| Binding indexes | Read and write domains remain independent, and a readonly index has no write domain |
| Runtime exception origins | Two activation definitions reuse local region/origin ID 1 while resolving different module documents; original throw and ordered rethrow owners survive roundtrip; unknown owner and missing local origin fail resolution |
| Runtime execution owners | A shared diagnostic origin does not alias two execution owners; method/type and target block resolve by PlanOwner; unknown module/method, stale body and missing block fail resolution, including an empty cleanup list |

The fixture validator checks those named structural cases only. It is not the
complete future IR verifier. The producer is explicitly a contract fixture, not
a compiler success stub; these checks do not increment C# generated-code coverage.
The separate actual compiler experiments are recorded in
[language-validation-round2.md](language-validation-round2.md).

## 5. Reconstructible build and fixture recipe

Create an ordinary Linux .NET SDK project with TargetFramework net11.0,
LangVersion 15, Nullable enable, ImplicitUsings enable,
TreatWarningsAsErrors true and Deterministic true. Copy each complete code fence
from the three declaration documents into the indicated relative file. Use one
Contracts project; do not add external package references. Create separate Producer
and Consumer projects, with Producer -> Contracts and Consumer -> Producer,
Contracts project references.

The initial fixture has one module named A, TypeId(1)=Int32 and TypeId(2)=A,
MethodId(1)=A::Value(), RegionId(1), a NodeId(1) IntegerConstant(32,true,0000002a),
and a NodeId(2) return of node 1. Its single origin spans its actual source length.
The PublicAbiModel contains an empty, valid native graph because this fixture
exports no native symbol. For the second module, use B with the same local IDs.
Expected emitted semantic value is the integer bit pattern 0000002a; this
contract fixture does not claim actual JS emission.

For roundtrip reconstruction, assign an explicit stable discriminator to each
closed record variant, order fields canonically, preserve array order and sort
semantic maps by ordinal key. Reject unknown discriminators. Run the negative
mutations and exact payloads listed above rather than merely building an empty
project. Build all three projects and inspect Contracts assembly references.
The local experiment used disabled build servers and one MSBuild node to keep
independent temporary builds deterministic in the execution environment.

Extend that initial twenty-check fixture with the fifty C10 observations above:
use inherited generic accessors whose declaring arguments differ from the DTO,
a configured instance service, ordered callbacks, a closed static delegate with
both non-null and null bound parameter zero, constructor/factory/populate variants,
reference/polymorphism policies, arbitrary wire-name code units and reader leases.
Roundtrip their closed variants and reject the stated invalid receiver, argument,
metadata-order and lifetime combinations. Add two C07 index cases with an optional
read and narrower write, and a readonly index. For the fourteen C05 additions, construct
RuntimeA and RuntimeB with equal local region/origin ID 1, serialize activation
definitions and a dispatch containing an A throw followed by B/A rethrow origins,
and resolve every qualified origin against its own module table. Reject an unknown
load scope and origin 999 within an otherwise valid module. Then give two execution
plans the same diagnostic origin, resolve each method/local type and block 1 by its
explicit PlanOwner, and reject unknown module/method, stale body and block 999.
Pending transfers must retain their owner even with no cleanup activations. These comprise the
round-two 86-check protocol corpus; the additions test origin/execution ownership and do not
claim a complete EH activation or dispatch implementation. Later domain verifiers
extend the corpus without recounting it as generated user-code execution.

## 6. Implementation handoff and acceptance

The final owner packets and write scopes use this assembly layout. Keep complete
declarations reviewed across domain boundaries and compiled units synchronized
with the published code fences through every subsequent amendment. A changed
record invalidates the previous compilation observation until the affected
producer/consumer build is rerun. Foundation acceptance must instantiate these
units and the same fixtures, then add the full domain verifier implementations
under their separate ownership. Temporary compilation projects, binaries and
raw reports remain outside both documentation repositories.

## 7. Round-three service activation amendment

FS-R3-E02 in [full-stack-validation-round3.md](full-stack-validation-round3.md)
executes the missing lazy-factory, cached-failure and reentrant-publication
semantics against the real serializer. WireServiceReference identifies a service
and its lifetime/fingerprints; it cannot specify when its instance is selected.
WireDelegatePlan specifies invocation, while FactoryWireCreationTarget creates a
DTO. Neither is an activation/cache contract. The additive WireServiceBindingPlan
and required WireContractBundle.Services table express that missing boundary.
WireServiceReference and existing receiver/call argument declarations are preserved.

The following combinations are the entire admitted matrix. Every other
combination, unknown enum value, unresolved reference or missing/default/null table is rejected
before codec generation.

| Activation | Reference lifetime | MetadataType | Factory | Failure | Publication |
| --- | --- | --- | --- | --- | --- |
| RetainedConfiguration | SerializerOptions | null | null; explicitly registered live instance | DoNotCache | ExclusiveRegistration |
| EffectiveTypeContract | SerializerOptions | exact closed managed metadata type | nonempty exact callable list | CaptureAndReplay | FirstPublishedEntry |
| RootOperation | RootOperation | null | nonempty exact callable list | DoNotCache | ExclusiveRegistration |

Retained configuration registration selects an existing typed object, including
an explicitly admitted null bound target. It never reconstructs the value from a
hash. Duplicate registration is an error. An effective-contract entry is keyed
by the actual owning options/cache scope, the exact closed metadata key and the
qualified registration identity. Equal configuration hashes do not merge two
live options instances or captured cells. A registration ID is stable within its
owning ContractId; linking retains that owner instead of flattening IDs from
separate bundles. Every service reference resolves to exactly one binding with
matching service type, lifetime and configuration/implementation fingerprints.

A root operation activates each declared service once and retains its successful
result for that operation. It does not call the factory on each lookup or promise
that two factory calls return distinct user objects. A factory failure aborts that
operation; DoNotCache means no failure entry is reused by later root operations.
Root activation dependencies must be acyclic. Resource disposal remains with the
declared reader/writer/transport owner; a service binding alone does not invent
Dispose calls on arbitrary user services.

FirstPublishedEntry selects the first completed success or captured exception
dispatch entry. Run the actual compiled factory before attempting publication;
do not preinstall a recursion sentinel, single-flight task or Lazy object. A
reentrant factory can execute twice. After either success or failure, consult the
published winner before returning or throwing. Thus an inner success survives a
later outer failure, and an inner failure survives a later outer recovery.
CaptureAndReplay retains the original exception and dispatch state. Recreating an
exception from its type/message or replacing it with an initialization wrapper is
incorrect. The runtime's independent EH/origin contract owns dispatch history.

Validate the factory against its exact closed signature and result assignability
to ServiceType. It is not a constructor call with a fabricated receiver. At
activation, permitted receiver/argument inputs are retained services and explicit
SerializerOptions, plus DeclaredValueType for EffectiveTypeContract. A factory
cannot implicitly consume CurrentObject, MemberValue, JsonReader, JsonWriter,
constructor argument or reference-traversal slots that do not yet exist. All
retained dependencies resolve under their declared lifetime. Options-owned
services cannot capture operation-owned service instances. Factory bodies and
their dependency closure, all service plans and their fingerprints participate
in the bundle content hash and reachability roots.

Wire schema 0.3 requires Services, including an explicit empty table when no
service is used. A 0.2 reader must reject 0.3; a 0.3 reader must reject a missing
Services table instead of guessing activation from a lifetime. There is no
automatic 0.2-to-0.3 migration for bundles with service references. Bundles without
services can be regenerated with an empty table and recomputed content hash.
The complete sixteen declaration units were rebuilt with SDK 11.0.100, C# 15,
nullable enabled, deterministic output and warnings as errors. The independent
Producer and Consumer assemblies were then rebuilt and executed against them:
**806 public types, 116 protocol checks, zero warnings and zero errors**. The
Contracts reference set remains only System.Runtime, System.Collections.Immutable
and System.Collections. The 86 historical checks pass again, together with 30
new service checks. This is one amended corpus, not 86+116 independent checks.

Reconstruct the service extension with one retained Services object, one lazy
CallbackSelection for Sample and one per-operation RootState. Give the lazy
factory an exact retained receiver plus options/type arguments, and the root
factory explicit retained-provider/options arguments. Transport the bundle between
the independent producer and consumer and validate the matrix above. Reject
missing/default/null tables, duplicate or unresolved registrations, mismatched
fingerprints, old schema, unknown policy discriminants, open metadata keys,
empty factories, premature DTO arguments/receivers, a nonassignable intermediate
multicast result and options-to-operation captures. Changing body/configuration
fingerprints or publication policy changes the canonical hash. This synthetic
protocol fixture does not recompute an actual executable body closure. An explicit empty table is
valid only when there are no unresolved service references. Several callbacks
selected by one resolver retain one aggregate activation object; they do not
independently rerun its factory. These checks verify a bounded wire protocol,
not execution of all service factories or complete semantic validation.

## 8. Clean-environment generic-alias amendment

The actual TypeScript 6.0.3 Checker gives `type Plain = number` and
`type Phantom<T, U = number> = number` the same body type object, with no body
alias metadata retaining Phantom's two parameters. Traversing only that object
cannot recover the declaration's arity or default. GenericAliasType therefore
adds an explicit declaration-owned binder to the existing closed BindingType
union. Its complete declaration is in
[BindingContracts.cs](public-contracts-ecosystem.md#bindingbindingcontractscs).
The extraction, scope/identity rules, independent-consumer failures and strong
closed projection are specified in
[the implementation](interop-implementation.md) and
[the new validation record](npm-round4-validation.md).

The amended sixteen units compile as one provider-free assembly with **807 public
types**, zero warnings and zero errors under the same SDK 11.0.100 / C# 15 baseline.
The actual assembly SHA-256 is
`4ce13a70956f425e6f1a837f7a27c11c2354d647bd594f95b1a663b956ba10c3`.
The final C07 consumer references this assembly directly; the earlier local
candidate subtype was removed from its compilation. The affected new public-C03
producer/verifier/static consumer and module-loading experiments also rebuild
against this assembly. This is new bounded integration evidence, not a replay of
the historical 116-check service corpus or all earlier compiler experiments.

C07 wire 0.3 is required for GenericAliasType. A legacy 0.2 reader rejects 0.3
before consuming graph nodes; disguising the new node as a 0.2 graph also fails
the closed variant check. Preserve an explicit legacy reader where old closed
artifacts are supported. Regenerate the graph and its canonical fingerprints for
0.3; do not guess unused binders from the target, printed type text or a provider
object ID. C03 wire 0.2 and C10 wire 0.3 are not renumbered by this amendment.

## 9. Managed-reference slot and borrow binding amendment

This defines the component research profile's admission contract. Bounded v17
Span integration is recorded in [the integration evidence](platform-bcl-integration-round4.md#13-actual-managed-borrows-and-original-span-bodies);
that gate does not accept every borrowing operation. It reuses C03 0.2 records
and the already validated ref-slot convention in
[language validation section 15.1](language-validation-round3.md#151-independent-type-consistency-counterexamples-and-repaired-producer).
There is no second semantic IR, fabricated helper MethodDef or new expression
variant. A reader must require the profile/proof version carrying these rules;
an older profile does not gain managed-reference permission merely because its
record union can deserialize the nodes.

### Storage, reference values and target access

An ordinary location identifies a storage cell. A reference slot is a cell whose
type is `ReferenceShape(T, Kind, Lifetime)`. Loading that slot returns a managed
reference to T; it does not read or copy T. The result uses the referent TypeId
and `ValueCategory.ManagedRef`, preserving the prior C03 convention.

| Operation | Operand categories/types | Result and copy rule |
| --- | --- | --- |
| Reference-slot address | Local/field location of ReferenceShape(T) | Location of the slot; not a transferable T&& |
| Load reference slot | Location of ReferenceShape(T) | ManagedRef of T; CopyRequired=false |
| Rebind reference slot | Slot location, ManagedRef of T | ManagedRef of T; CopyRequired=false |
| Read referent | ManagedRef of T | Value of T; apply T's actual value-copy requirement |
| Write referent | ManagedRef of T, Value of T | Value of T; apply T's actual value-copy requirement |
| ref/ref-readonly return | ReturnType=T plus exact ReturnRefKind | ManagedRef of T; never copy the referent as a return value |

Physical `stloc`, `starg` and reference-field `stfld` must remain distinguishable
from `stind`/`stobj` writes. Rebinding a ref formal through `starg` changes the
callee's argument slot, not the caller's ref variable. Ordinary ref parameters
may retain the existing typed-location view where no rebinding is required;
that view and ManagedRef still need the same owner, rights and lifetime checks.
Return/parameter modifiers, RefKind and Scoped facts must come from exact
physical metadata. Unknown custom modifiers remain a rejection.

### DeclarationBorrow is not a lifetime proof

For this profile, `LifetimeScopeId(0)` is explicitly named **DeclarationBorrow**
and is reserved for an uninstantiated ReferenceShape in a declaration. It is not
a body region, heap lifetime, active frame or permission to outlive anything.
The slot's own `LocalDefinition.Lifetime` remains a real positive lifetime owned
by its method/body. A reference stored inside the slot has independently derived
ownership; copying or rebinding it never changes its backing owner's lifetime.

The independent verifier reconstructs origins from complete original IL and
checks the corresponding C03 CFG. Its finite origin sets distinguish typed null,
heap/static storage, caller ref/receiver or embedded-borrow paths, current-frame
locals, byvalue-argument cells and temporaries, and unknown origins. Field/element
projection retains the actual backing root and path. CFG merges union possible
origins and intersect rights. Backedges require a fixed point; test traces and
Producer summaries are not evidence of safety.

Interprocedural summaries include return values and embedded-reference writes
through ref/out/receiver arguments, including writes visible on exceptional
exit. Substitute actual caller origins into callee summaries and solve the
reachable call/dispatch graph to a fixed point. A value parameter may carry an
existing caller/heap reference without allowing the address of the callee's own
parameter cell to escape. Returning, storing or forwarding a current-frame or
unknown address to longer-lived storage rejects. Scoped restrictions also apply
when a backing owner would otherwise live long enough. Unmodeled platform or
Unsafe borrowing contracts reject rather than supplying an unknown-safe origin.
An EscapeAnalysis entry alone is not an authority for these conclusions.

At runtime, a typed reference retains backing identity/path, access rights and
any owning activation. Calls borrow existing owners; returning from a callee
invalidates its own frame only. Every dereference checks that frame-owned storage
remains live. Runtime checks supplement independent admission and do not replace
the static refusal of forbidden local escapes, heap captures, boxing, array or
static storage, or suspension of ref/ref-like values.

### Readonly, inline arrays and borrowed views

Slot mutability and referent writability are separate permissions. A readonly
field may prohibit rebinding while storing a writable reference (`readonly ref
T`); a readonly reference restricts target writes (`ref readonly T`). Ordinary
field addresses inherit holder readonly. Loading an embedded ref field obtains
the stored handle's rights instead: an `in Span<T>` descriptor is readonly while
its elements may remain writable. Calls, merges and copies must preserve this
distinction without upgrading permissions.

Copying a Span or another ref-containing value copies its handles and scalar
fields while sharing backing storage. Copying an InlineArray copies all N
elements by their actual value/reference semantics. The original single FieldDef,
InlineArray attribute and `TypeLayout.InlineArrayLength` remain the layout
authority; do not invent N metadata fields or infer native byte offsets from the
logical element count. A field/element borrow must still address the current
parent cell after an entire struct value is replaced.

Borrow creation and dereference are distinct. Explicitly contracted array or
InlineArray operations may form typed null or one-past references for empty
windows without reading an element. Actual loads/stores then enforce bounds,
liveness, element type and rights. Original IL `ldelema` keeps its own immediate
checks. Writable span covariance checks, readonly views, overlap-safe copying,
uninitialized reference slots and null references remain distinct conditions.

The acceptance gate must exercise actual ordinary assemblies, original Span
bodies and generic backing operations, plus malformed IL and rehashed C03
controls for rebind-versus-store confusion, local/byvalue-cell escape, readonly
upgrades, invalid DeclarationBorrow authorization, forbidden capture/boxing and
wrong InlineArray length/copy. CLR positive fixtures are only the oracle until
the same retained compiler independently admits, emits and runs them.

### Exact reference adaptation

Component transport/proof 18 adds a finite adaptation contract, now exercised by
the actual InlineArray and full LINQ gates in the integration record. Ref ABI binding
and actual pointee writability are independent capabilities. The exact physical
CoreLib AsRef<T>(scoped ref readonly T) role may grant binding to Ref parameters
or a Ref return while preserving actual rights. It may undo only its own In
parameter adaptation. An input already readonly remains readonly. A subsequent
ordinary In/ref-readonly/readonly-field boundary restricts access and clears the
old binding grant; another exact intrinsic is required to grant it again.

Every possible origin retains its own access and scoped transform. Joins retain
all edges; a writable edge or one intrinsic call cannot upgrade another source.
Transforms are composed through actual-argument substitution in callee summaries,
not represented by clearing a global Scoped flag. A scoped intrinsic transform
never changes local, byvalue-argument-cell, temporary or unknown ownership into
caller/heap ownership. Those origins still cannot escape.

Independent fixed-point summaries must include all actual pointee-write
requirements, including scalar indirect stores, initobj, field writes, memmove
destinations and mutable receivers, across exceptional exits and every possible
concrete virtual target. A readonly reference with Ref binding may travel through
a verified nonwriting callee; it must fail when substituted into a genuine write
requirement. Unknown platform or delegate behavior receives no exemption. Runtime
store operations still enforce actual writability and owner liveness.

The exact byref As<TFrom,TTo> role allows identical types or a physical InlineArray
whose unique declared field type is exactly TTo. Open generic bodies retain their
original generic parameters and one C03 body; the runtime checks the relation
when closed. No arbitrary reinterpretation, invented byte layout or per-helper
specialization is permitted. The distinct object-reference As<T>(object) role
preserves null/reference identity only when actual reference assignment to T is
valid. Invalid reinterpretation is an explicit unsupported profile domain, not a
claim that the CLR intrinsic ordinarily performs a checked cast.

The public intrinsic `korda.il/borrow-read-probe/1` has a ManagedRef ValueOperand
and its exact referent TypeOperand, empty metadata, Void/Value result and Read|Throw
effects. It may represent only the original adjacent ldind.u1;pop pair in one EH
arm, without an instruction prefix or an entry into the removed pop. Entry into
the original ldind remains legal and enters the resulting probe. The captured
reference is checked for a legal read without copying T or producing a fake byte
value. Producer and Verifier each confirm the original IL pair and required
exception dependencies. An observable byte read remains a separate unsupported
operation. This reuses the public IntrinsicExpression union and creates no
synthetic physical MethodDef.

### Constrained instances and exact allocation primitives

Component transport/proof 19 retains public C03 0.2. An original constrained
instance call uses the existing Constrained dispatch and ConstrainedReceiverType,
with a ManagedRef receiver of that exact type. Producer and Verifier separately
check the pinned adjacent prefix/callvirt, typed stack, EH arm, branch entries,
physical slot and all concrete MethodImpl alternatives. A closed value receiver
uses the original cell; a closed reference receiver reads its reference cell;
an interface holding a boxed value retains that box. Defensive copies require
the actual original IL copy. All concrete callee write/borrow/exception summaries
remain mandatory. Static-abstract calls, primitive/ref-like constrained receivers,
borrowed returns and unproved Object/default-interface fallback are outside this
bounded acceptance; this contract does not grant them implicit support.

The exact pinned GC.AllocateUninitializedArray<T>(int,bool) platform role uses
the existing typed array allocator for admitted heap element types and
pinned=false. Skipping zero initialization is optional in the upstream contract;
tests initialize primitive slots before reading them. Reference-containing values
retain managed defaults and ordinary value/reference copy rules. Pinned allocation
is an explicit unsupported domain, not silently ignored. Negative lengths use
the existing newarr OverflowException contract. TypeShape and RuntimeAbi
dependencies remain required; GC.SuppressFinalize's existing mapping is separate.

Exact Unsafe.NullRef<T>() creates a typed null managed location without a frame
owner. Unsafe.IsNullRef<T>(ref readonly T) observes whether it is null without
dereferencing or upgrading rights. Their full physical generic signatures and
modifiers remain authoritative. Zero-offset typed addition may retain null;
nonzero raw-address arithmetic and invalid dereferences receive no new domain.

### Primitive ownership, platform pools and fixed-width native integers

Profiles 20–22 retain public C03 0.2. A scalar keeps one PrimitiveShape value
identity. Original static managed members use its actual Method collection and
physical CoreLib owner; they do not create a parallel DefinedShape. A TypeShape
dependency on a scalar owner resolves to the unique pinned CoreLib TypeDef-owned
PrimitiveShape, never an arbitrary caller-local scalar use. Metadata-only sizeof
does not execute a physical cctor; executable primitive members retain the
separate initialization restrictions. Primitive instance fields and static
interface dispatch are not implied by this ownership contract.

ArrayPool's finite platform roles are the exact Shared getter and actual
SharedArrayPool Rent/Return overrides. The nominal created Shared<T> type joins
the same demand closure with exact TypeShape/RuntimeAbi and error dependencies.
Ordinary subclasses and their original overrides remain managed; an abstract
base slot is not a global interception point. Finite write/borrow summaries are
required for every concrete target. Pools retain exact closed-T identity, typed
defaults/copies, distinct simultaneous nonempty leases and optional clearing
before retention. Foreign/wrong-T/known duplicate nonempty returns are excluded;
all stale aliases after rerental cannot be detected. Empty buffers have an
explicit reusable-empty rule. Exact nonempty reuse/capacity, host threads,
trimming and large-allocation/OOM behavior are not guaranteed.

NativeInt and NativeUInt have fixed 64-bit BigInt carriers and remain nominally
distinct from Int64/UInt64. UIntPtr storage identity is preserved while CLI native
stack values normalize to IntPtr. The independent projection checks original
conversion width, signedness, checked mode, Throw effects and overflow contracts.
For mixed I4/native operands, unsigned checked arithmetic and unsigned branches
zero-extend I4; unsigned division/remainder and cgt.un/clt.un sign-extend I4 before
unsigned reinterpretation, as calibrated against the pinned CLR. Array and
borrowed coordinates keep their full width through bounds checking before the
host index conversion. Narrowing them to Int32 before the check is invalid.

Existing TypeOperation.SizeOf returns Int32 for admitted scalar primitive types,
including eight-byte native integers, with the exact scalar-owner dependency.
Arbitrary struct/enum/open-generic byte layout and raw pointers remain excluded.
The integrated execution, rehashed semantic controls and affected regression
scope are recorded in [the integration evidence](platform-bcl-integration-round4.md);
these contracts do not turn unexecuted type families into measured capabilities.

A declared delegate type consumes its unique physical Runtime Invoke signature
when its descriptor is emitted, including when no DelegateExpression or Invoke
call appears in the selected method bodies. That actual TypeDef must have exact
Signature and RuntimeAbi dependencies on the actual Invoke MethodDef, with its
type MetadataImport origin. The independent Verifier reconstructs the pinned
delegate metadata and requires both edges. Existing call-site edges do not
replace this descriptor obligation, and unreferenced helpers remain rejected.

### Static interface slots and exact generic metadata

Component transport/proof 23 retains public C03 0.2. A real adjacent
constrained-prefix/static-call pair uses Constrained dispatch, its exact
ConstrainedReceiverType and the original static interface MethodDef. Receiver
is null; only explicit arguments are evaluated. Producer and independent
Verifier check original prefix/call entry and EH boundaries, full physical
signature and exact generic contexts. An implementation relationship uses the
actual MethodImpl row, with Static declaration/body references and no receiver.
Matching an operator name is insufficient.

All compatible declared type views, including actual primitive interface
metadata, participate in the existing demanded-target fixed point. Required
original bodies, constructor/initializer dependencies and all borrow/write
summaries remain complete. The Runtime selects the proven physical row through
verified interface/base graphs and binds method arguments to the target's own
MVAR owner. Primitive values retain their one PrimitiveShape identity; querying
their metadata does not permit raw scalar values to act as interface objects.

The initial profile requires the selected implementation's complete owner view
to equal the actual constrained type. Selected inherited implementations,
missing/ambiguous rows, default-interface fallback, unsupported ref-like/ref
returns and an empty compatible closed domain are explicit refusals. A default
declaration body independently requested elsewhere does not become a fallback.
Open generic body acceptance is bounded to the verified linked type domain;
new runtime types require relinking/reverification, not guessed targets.

Generic parameter projection retains real raw flags, constraints and metadata
attributes. Unmanaged additionally requires the exact pinned CoreLib
IsUnmanagedAttribute identity in both Producer and Verifier. ValueType plus
DefaultConstructor flags alone do not imply Unmanaged; the real Nullable<T>
metadata is a counterexample. Recording this fact grants no generic byte-layout
or native-memory permission. The actual ordinary/source execution and twelve
rehashed semantic controls are recorded in the integration evidence.


### Typed Boolean indirect reads

Original ldind.u1 on an exact Boolean or Byte referent uses the existing typed
C03 Load. Boolean retains its logical type, Read|Throw, original borrow origin,
write/read permissions, liveness and exception dependencies, then normalizes to
the CLI Int32 stack through the existing conversion. Producer and independent
Verifier must agree with the original physical opcode and pointee identity.
This does not authorize byte reinterpretation of other referents, noncanonical
Boolean storage or native layout. The strictly adjacent discarded-byte-read
probe remains a separate unchanged contract.


### Static constraint domains and empty logical values

Static constrained candidates retain the original physical call site, full slot
view and generic formal owner/ordinal. Independently substitute the candidate
into all known bounds, recursively check other bound formals, and distinguish
call-site/receiver/slot instantiation namespaces. Remove only candidates proved
incompatible; unknown open relations stay conservative or explicitly unsupported.
Required implementation rows form the union across sites, while target bodies,
borrow requirements and initializer dependencies retain each site's domain.
Initializer origins include the exact caller and IL offset. Another call site's
edge to the same initializer does not discharge the current site's obligation.
This is static closed-bundle analysis, not arbitrary dynamic generic construction.

An ordinary component struct may retain original Sequential/Pack0/Size1 metadata
when it has zero actual instance fields and is neither runtime-owned, byref-like
nor InlineArray. Use the existing nominal zero-field value representation and
closed-generic identity. Type.Fields owns every imported real instance/static
field; TypeLayout.Fields independently describes the complete original ordered
instance layout. Static fields never become copied instance storage. The exact
VoidTaskResult policy remains separate. Other declared sizes, packing, Explicit
layout, native byte views and general struct sizeof remain outside this extension.


### Same-width unordered floating comparisons

Original cgt.un/clt.un on two Single or two Double operands may project through
the existing Boolean complement of the corresponding ordered inclusive C03
comparison. Match physical opcode, width and original captured operand identity
and order independently; do not re-evaluate either operand. Preserve the existing
Boolean-to-CLI-Int32 normalization and no-effect comparison/negation nodes.
This uses public C03 0.2 without a private executable floating opcode. Mixed raw
widths and unrelated checked conversion rules remain separate capabilities.

Original ldc.r4/ldc.r8 constants retain exact width and hexadecimal IL bits in
public FloatingConstant. Diagnostic ledger records use the same lossless bit
representation for every floating operand, including finite values, signed zeros,
NaN and infinities. Strict JSON is unchanged. A diagnostic ledger never replaces
independent decoding of the pinned original PE as verification authority.

### Primitive instance receivers and exact Object hash slots

Profile27 retains public C03 0.2. An actual CoreLib scalar primitive instance
receives This as ManagedRef of its single PrimitiveShape identity. Its original
MethodDef, indirect operations, readonly rights and physical initialization
obligations remain authoritative. This receiver classification does not change
value-copy/layout rules or authorize raw primitive fields. Original top-level
generic receiver arguments, concrete constrained operands and box tokens require
actual scalar owner metadata; ordinary scalar values alone do not. Complete
direct interfaces, exact demanded slot rows and owner dependencies are checked
independently from original metadata.

The exact Object.GetHashCode slot may select a real value/scalar override, which
keeps the original managed location, or a reference target, which receives the
loaded original object. Existing boxes supply their payload location only to a
value-owned target; a reference-owned target receives the box carrier. Preserve
original defensive copies and all target borrow/write/exception summaries. A
same-name hidden method is not an override. New implicit value-to-base boxing,
default ValueType/Enum/String hashing and Nullable/ref-like receiver domains need
their own proved contracts and remain outside this gate.

Keep Object.GetHashCode's original managed body. The exact static
RuntimeHelpers.GetHashCode(Object) MethodDef uses the existing Runtime catalog
mechanism with role `korda.platform.bcl/runtime.identity-hash/1`, ABI 0.3, full
physical signature, source pin, effects and RuntimeAbi dependency. Its stable
per-Runtime branded-carrier identity hash returns zero for null and invokes no
virtual override. It promises neither cross-process numeric equality nor unique
hashes. Array interface routing applies only to an actual interface owner and
must not intercept this Object-owned managed fallback. The actual scalar hash
bodies remain original IL; identity lookup does not replace their algorithms.

### Owned scalar initialization and actual invocation triggers

Profile28 retains public C03 0.2 and one PrimitiveShape identity. A physical scalar
owner may declare its actual static fields and original managed static constructor.
Independently verify every FieldDef's owner, token order, complete signature,
modifiers, flags and provenance, the exact initializer link, and field/caller
TypeShape dependencies. This grants no primitive instance-field or byte-layout
access. Original Boolean readonly stores remain ordinary managed IL.

For a strict owner, static calls, actual instance constructors and value-instance
methods require its initializer before the selected body. Derive actual value
dispatch targets from the physical slot rows; the declaration's owner is not a
substitute for the selected target owner. Preserve each original caller/IL-offset
initializer edge and the existing exception dependencies. BFI initialization stays
lazy at an actual ordinary static field access. Forming a static field address is
itself such an access, including a ref passed to a callee that never dereferences
it. Public effects retain TypeInitialization and Throw at that original site.
No automatic base/interface traversal or default-value construction trigger is
introduced. Direct base constructor calls carry their own owner obligation.

Runtime state is keyed by the exact closed owner and reuses the running/ready/failed
state machine, readonly initializer writes and exception-search boundary. Same-owner
reentry observes current storage. A managed failure completes initializer cleanup,
then caches the TypeInitializationException with its original inner exception;
later accesses reuse that failed state. The gate is single-Runtime synchronous
execution and does not establish concurrent or cross-Worker initialization.

Three exact existing Runtime catalog mappings support the observations:
`exception.inner-exception`, `exception.message` and `string.equals-ordinal`, each
under `korda.platform.bcl`, role version 1 and ABI 0.3. The first two map only the
physical base Exception getters. Message returns the actual supplied nonnull
managed String carrier or an explicitly constructed Runtime message. Unknown
default/null messages fail `EXCEPTION_MESSAGE_DEFAULT_PROFILE`; the prior empty
diagnostic placeholder is not a managed default. True derived overrides retain
their actual slots. The ordinal role maps only static String.Equals(String,String)
to null-aware UTF16 content equality; original String.op_Equality stays managed IL.
StringComparison, culture, normalization, other overloads and raw String fields
are not implied. These bounded mappings retain full independent MethodDef,
signature, effects, source-pin and RuntimeAbi checks.

### Software Vector size and capability queries

Profile29 declares a pure-JS Vector query policy: 16-byte width, hardware
acceleration false and 64-bit NativeInt/NativeUInt. The policy participates in the
compiler/profile and Runtime implementation hashes. It never derives its width
from the host CPU. Exact `vector.count` and `vector.hardware-accelerated` catalog
roles use `korda.platform.bcl`, version 1, ABI 0.3 and the existing conservative
platform effects. Their original physical signatures, flags, tokens, IL provenance
and actual owner generic binder are independently checked. The pinned Vector<T>
formal is unconstrained; do not invent a struct restriction or reject legal
reference arguments before execution.

Count divides the declared width by the existing scalar size for precisely Byte,
SByte, Int16, UInt16, Int32, UInt32, Int64, UInt64, NativeInt, NativeUInt, Single
and Double. Other legal admitted T throws managed NotSupportedException. Each
original Count call retains the exception's TypeShape and RuntimeAbi edges at
that exact caller/IL offset; a header-origin edge does not satisfy the obligation.
The exact physical Count declaration also triggers independent verification of
the pinned CoreLib resource table used for its invariant unsupported-type message,
even when the SR lookup body is absent. This adds no SR initialization or body.

Count/HW declarations have null public bodies and generate Runtime wrappers. Their
original PE ManagedIl code-kind and IL bytes are provenance, not generated managed
body credit. Vector<T>.IsSupported and Scalar<T>.IsSupported remain original IL.
Public C03 0.2 and the general sizeof rule are unchanged. Vector value storage,
lane/byte views, bitcasts, arithmetic and arbitrary open-generic/struct sizes require
their own contracts and acceptance.

### Exact SkipInit no-write contract

Profile30 maps only the pinned CoreLib `Unsafe.SkipInit<T>(out T)` declaration to
`borrow.skip-init`, under the existing platform authority, version 1 and ABI 0.3.
Retain its exact method-owned generic formal, flags32 allowing ref-like types,
empty constraints, Out referent, modifiers, physical metadata and IL provenance.
The original throwing placeholder is not an executable portable implementation.
Fixed official JIT source supplies the no-write intrinsic behavior; the public
body is null and its wrapper has Runtime execution identity.

Evaluate the original address expression once, preserving its side effects,
exception order and initialization obligations. Normal call validation retains
exact referent identity, writable permission and owner-frame liveness. The leaf
then returns void without reading, writing, defaulting, copying, escaping or
retaining the referent. Legal typed-null and one-past handles are not dereferenced.
Producer and independent Verifier preserve callable writable-address requirements
without inventing a memory-state delta or dropping embedded ref-like borrows.
The readonly AsRef bridge does not upgrade access to writable Out. RequiredWrites
is a permission precondition, not evidence that a write actually happened.

Keep Signature/RuntimeAbi dependencies and the existing conservative platform
effects. Omit only this exact leaf's blanket null/bounds exception dependencies;
address-producing operations retain their own original obligations. This contract
does not permit uninitialized CLR observations, general Unsafe operations, native
addresses, Vector storage or arbitrary byte reinterpretation. Public C03 0.2 and
all other borrow, escape, readonly and lifetime rules remain unchanged.


### Live owned byte views and raw floating storage

Profile31 uses the existing public C03 TypeIds, managed references, calls, loads,
stores and runtime catalogs. Exact pinned As, byref ReadUnaligned/WriteUnaligned
and Vector.SetElementUnsafe definitions retain their full physical signatures,
generic metadata, original IL and readonly/scoped facts. Catalog authority,
version1, ABI0.3, null public bodies and Runtime invocation census remain distinct
from generated original managed bodies. Pointer overloads are not admitted.

As preserves identity and the actual InlineArray element projection. Additional
raw codecs are the thirteen admitted scalar descriptors excluding Boolean, and
the exact sixteen-byte software Vector<T> over its twelve supported scalar
arguments. Actual generic formals use the same closed Runtime guard; arbitrary
open aggregates and GC-bearing values are not byte layouts. The original Vector
readonly UInt64 field order, no ClassLayout row and null physical offsets remain
metadata facts. Software offsets0/8 and little-endian extent16 are target policy.
Known Vector storage uses require TypeShape and both field Signature dependencies
at the actual original IL operation, not merely somewhere in the method.

Views retain original storage ownership, live accessors, cell width, exact byte
coordinates, extent, readonly rights and lifetime. Formation performs no load;
actual access checks full extent. Add scales by access width, array origins by
original element width. Partial stores prepare all cells before mutation and
preserve untouched bytes; full-cell replacement does not observe old bits.
The exact setter separately checks its sixteen-byte window and actual writable
capability before original In adaptation. Readonly AsRef grants ABI binding only;
real write requirements propagate through ordinary wrappers. Readable readonly
field addresses do not grant writes. Constructor permissions require exact owner
and matching static/instance identity.

Raw Single/Double width/bits carriers preserve original bit patterns through
managed transfers and unary sign-bit negation. Numeric operations decode
explicitly; newly computed numeric NaN has no raw-payload authority. A later raw
observation rejects FLOAT_NUMERIC_NAN_BITS_PROFILE, including a partial write
that needs unknown previous bits, before any mutation. Full replacement is
permitted without reading old bits. No general NaN-arithmetic payload parity,
arbitrary struct layout, generic sizeof or native address contract follows.
Original Vector constructors, GetElement, indices, CopyTo and scalar loops remain
managed IL. The bounded evidence and actual next generic-size frontier are in
[the profile31 integration](platform-bcl-integration-round4.md#27-live-owned-byte-views-software-vector-storage-and-raw-floating-values).

### Closed generic size queries and original managed SizeOf

Profile32 retains public C03 0.2 and the existing SizeOf type operation, with an
Int32 result, unchecked numeric mode and no effects. Its operand is the exact
original physical type or actual owner-qualified generic formal. Producer and
independent Verifier retain the original instruction, generic owner/ordinal,
flags and constraints; an equal ordinal on another owner is not interchangeable.
Closed Runtime substitution determines the actual descriptor before measuring it.

The admitted size domain is fourteen scalars, eight enum underlying types,
eight-byte managed reference slots, and the exact sixteen-byte software Vector
layout over its twelve supported elements. Boolean size1 and Char size2 do not
grant Boolean byte access or Vector<Char> storage. Reference-slot size is not
object size and grants no raw reference codec. A size query neither constructs a
value nor triggers its type initializer. A legal closed generic actual outside
the implemented domain refuses SIZEOF_CLOSED_LAYOUT_PROFILE at the operation;
arbitrary structs, Nullable, ref-like values and InlineArray physical sizes remain
unimplemented rather than being inferred from an open formal.

Known enum operands retain TypeShape and the actual value__ field Signature;
known Vector operands retain TypeShape and both original field Signatures. These
are dependencies at the real sizeof or generic-call IL site. Independent
verification resolves every original generic call/newobj argument and checks the
same existing declaration/layout closure. Header-origin edges cannot replace
required original-site edges. Physical field offsets remain unchanged.

Exact pinned Unsafe.SizeOf<T>06008265 retains its original seven-byte
`sizeof !!0; ret` body. Independent matching checks the CoreLib identity, owner,
complete signature, flags, original IL, actual method-owned flags32 formal and
physical attribute constructor identities. In Profile32, only this proven portable
definition passes the former unmapped-Unsafe guard. It uses ordinary body import,
generated managed execution and MethodBody dependencies; there is no SizeOf platform leaf.
Other Unsafe definitions retain their own boundaries. The Profile32 rules do not
accept BitCast, arbitrary byte layout or the full combined source closure. See the
[profile32 evidence](platform-bcl-integration-round4.md#28-closed-generic-size-queries-and-original-managed-sizeof).

### Portable managed intrinsic bodies and value bit transfers

An Intrinsic annotation does not by itself classify a method as a platform leaf.
Profile33 uses a shared physical classification mechanism, independently
implemented by Producer and Verifier, with original SizeOf and BitCast as two
evidence entries. Normalize a constructed MethodSpec to its real MethodDef for
recognition while preserving all actual caller type arguments. Match the pinned
module/owner, complete raw signature, method flags, original IL/body header,
generic owners/ordinals/flags/constraints, parameters, return and exact annotation
constructors/values. Keep ordinary physical-header, instruction, dependency and
borrow verification after this classification. Other unmodeled Unsafe entries
retain their explicit boundaries; neither a method name nor an annotation
grants portable-body or raw-storage permission.

Original BitCast0600826e remains managed IL with a real body. Its two sizeof
operations use its own different formals in the original order. After both original
size queries succeed, unequal sizes or reference arguments follow its original
NotSupportedException path before byte access. The private by-value source cell is
then addressed and passed to existing exact As and ReadUnaligned leaves. The returned value owns its copy;
no caller location or callee-frame address escapes. Readonly caller storage
can be loaded by value without granting write permission to that location.

The existing owned-byte domain and raw floating-bit authority remain in force.
Known Boolean or enum size does not grant a codec, and an identity BitCast does
not bypass the original read path or the numeric-NaN boundary. Exact software
Vector value copies retain independent storage. Count/support/lane policy,
general aggregate layout and fixed-width intrinsic-vector layouts remain
separate contracts. Default exception Message behavior is not accepted by a
typed catch. Physical GetTypeFromHandle call sites retain their existing TypeOf
projection identity rather than acquiring fictitious callee-body execution.

There is no BitCast Runtime catalog entry, special algorithm lowering or public
C03 schema change. Generated/invoked BitCast bodies, closed type pairs and
Runtime storage-leaf invocations are counted separately. See the
[profile33 evidence](platform-bcl-integration-round4.md#29-portable-managed-intrinsic-bodies-and-value-bit-transfers).

### Certified fixed and software Vector layouts

Profile34 uses one exact physical layout certificate for Vector64<T>,
Vector128<T>, Vector256<T>, Vector512<T> and Numerics.Vector<T>. Producer and
independent Verifier match the original module, TypeDefs, unconstrained actual
generic formals, flags, attributes, ClassLayout and recursive field signatures.
Consumer validates the same complete identity before Runtime use. Public C03
remains 0.2; its existing declarations, calls, references and dependency records
carry this policy without new public record shapes.

Fixed vectors retain original declared sizes 8/16/32/64. Numerics.Vector has
no original ClassLayout row and keeps the explicit software-target size16.
Recursive fields flatten to actual UInt64 leaves; derived little-endian byte
offsets do not replace the original null physical FieldLayout offsets. Runtime
caches the complete closed nominal certificate, including T and module scope.
Equal byte sizes never make different closed descriptors interchangeable.

The certificate grants storage and sizeof independently of Count, IsSupported
or lane algorithms. Legal admitted Boolean, Char, enum, reference and reference-
containing value arguments can remain phantom parameters of these fixed UInt64
payloads. This does not grant raw codecs for those scalar/aggregate arguments,
relax generic admissibility or implement arbitrary struct/InlineArray layouts.
Lane support retains the twelve original numeric types and excludes Char.

Original consuming IL sites retain TypeShape and exact FieldSignature edges
recursively through every child vector, alongside ordinary actual-argument
dependencies. Header-origin or unrelated same-method edges cannot satisfy a
required consuming-site obligation. Ordinary value plans still own copies,
fields and storage. Live byte views follow whole-cell replacement and retain
ownership, extent, exact coordinates, readonly rights and lifetime; partial
writes prepare all affected cells before mutation. No detached byte buffer or
logical-field-index-to-byte-offset shortcut is authoritative.

The exact vector.set-element-unsafe role extends to all five families. Exact
vector.set-lower-unsafe and vector.set-upper-unsafe roles cover the six original
fixed-vector part setters and derive their child descriptor from the actual
parameter and certificate. Actual caller writability is checked before adapting
to the original In ABI, and required-write permission propagates through ordinary
wrappers. Original readonly field and initializer rules remain unchanged.

Fixed Vector128/256/512 hardware getters reuse vector.hardware-accelerated.
The exact original Avx.IsSupported getter uses hardware.is-supported. Both are
false in this software policy. The original Vector64 hardware getter, fixed
Count/IsSupported, constructors and element/half algorithms remain managed IL,
including unexecuted hardware branches. Catalog authority, version1, ABI0.3,
source matching and conservative effects are unchanged. Original explicit
unsupported-type message paths do not grant unknown default Exception.Message.

The Profile34 evidence establishes these certified layouts and exact contracts;
it does not accept address-order/byte-offset operations or the combined source
closure. Its then-remaining AddByteOffset frontier, versioned support-domain
transition and separate generated/invoked/context counts are retained in
[the profile34 integration](platform-bcl-integration-round4.md#30-certified-fixed-and-software-vector-layouts).

### Owned byte-address formation and nominal enum indirect access

Profile35 maps the exact CoreLib `AddByteOffset<T>(Ref T, IntPtr)` and
`AddByteOffset<T>(Ref T, UIntPtr)` definitions to the shared
`borrow.add-byte-offset` role, version 1 and ABI 0.3. Both actual CORECLR bodies are
JIT placeholders. Original wrappers and Span.Fill algorithms retain their
managed bodies and complete branch structure. Public C03 remains 0.2.

Producer and independent Verifier separately check complete physical ownership,
the distinct native signatures, original IL/headers, flags, Param identities,
method-owned T with allows-ref-like flag 32 and exact source attributes. A call
has one actual method argument, source Ref T, a by-value native displacement,
two preserved evaluation-order entries and ManagedRef T result. Runtime catalog
entries retain null public bodies and are counted separately from managed code.

The new operation validates the branded typed reference, lifetime and original
native ABI before exact BigInt arithmetic. Zero returns the same reference
handle before any codec, layout, dereference or copy. Admitted Boolean, enum,
reference, ordinary value, ref-like and typed-null locations keep zero identity
without gaining byte-storage authority. Nonzero typed-null arithmetic refuses.

For other nonzero values, derive the existing owned region and relative byte
coordinate. Compute `unsigned64(origin+unsigned64(offset))`, then require the
result within [0,ownedLength]. The unit is one byte, independent of T's size;
UIntPtr.MaxValue and IntPtr −1 therefore express the same displacement bits
while keeping distinct physical signatures. Formation admits one-past and an
in-region retreat. Actual access separately requires the complete width. An
intermediate out-of-region address is refused at formation.

The result preserves root, path, original region, live accessors, owner frame,
writability, readonly restriction and the exact AsRef ABI witness. Source
provenance transfers without a memory-state write or new callee lifetime.
RequiredWrites and current-frame escape checks still propagate through ordinary
cross-DLL wrappers. Ref ABI bindability does not authorize a store. Source and
displacement expressions retain original side effects, initialization and
exception order. Pure formation adds no blanket referent-access exceptions.

Every original call retains Signature/RuntimeAbi and actual generic-argument
dependencies, including the complete recursive certified-layout TypeShape and
field Signature closure at its own consuming IL site. A method-header or
unrelated same-method edge is insufficient. Arrays use their original cell
width; a field owns only its own extent. Existing complete-width checks, live
replacement and atomic partial-write preflight remain authoritative.

Scalar enum indirect/array opcodes use the independently validated `value__`
integral type for opcode width and signedness while retaining the nominal enum
location and typed value. Token-bearing operations still require exact nominal
identity. Ordinary enum access does not grant a raw enum codec or nonzero enum
byte movement. The byte-backed ordinary fixture does not establish execution
coverage for all eight enum underlying types.

Nonzero Boolean/reference/unsupported aggregate byte storage, temporary
outside-region addresses, native pointers, address-to-integer conversion,
SubtractByteOffset and ByteOffset remain separate domains. The complete original
Fill hardware branches retain four byte-offset sites but do not dynamically
invoke them under the software hardware=false profile. Direct ordinary callers
provide the offset-execution evidence. The bounded evidence and next source
frontier belong to
[the Profile35 integration](platform-bcl-integration-round4.md#31-owned-byte-address-formation-and-nominal-enum-indirect-access).

## 10. Readonly RVA data and field identity amendment

Profile36 has bounded research acceptance through actual independent admission
and both JavaScript formats; its evidence and original Sqrt frontier are in
[the Profile36 record](platform-bcl-integration-round4.md#32-readonly-rva-data-and-original-prime-table-execution).
Its contract is not complete BCL or product acceptance. Profile35's original
observations retain C03 0.2; its affected regression in this increment explicitly
uses the frozen C03 0.3 source, tools and unchanged original inputs.

Add `FieldOperand(FieldReference Field)` to the public IntrinsicOperand union.
It identifies a field without evaluating its value, forming an ordinary static
field location or running its owner's initializer. C03 0.3 is mandatory for
the changed union. A 0.2 reader rejects 0.3; disguising the operand as a 0.2
module is invalid. The current profile requires every component module to
declare 0.3, including modules without RVA data. There is no inferred migration
or permissive fallback. C07, C10 and Runtime ABI versions are independent.

The initial intrinsic is `korda.il/rva-data-reference/1`. Its operands are exactly
FieldOperand followed by TypeOperand T, with EmptyIntrinsicMetadata and matching
expression/call information `(T, ManagedRef, Unchecked, None)`. Its only admitted
source is the adjacent original `ldtoken FieldDef; call CreateSpan<T>` pattern
in one EH arm, with no control-flow entry into the eliminated call. The field
belongs to the same original PE as the caller. The intrinsic origin is the
original token instruction. Its typed readonly reference and independently
derived `floor(byteCount / elementWidth)` Int32 constant feed the original
managed `ReadOnlySpan<T>(ref T, int)` constructor at the original call origin.
Argument zero retains Ref binding, argument one is by value, and their source
and evaluation orders are preserved. The constructor's complete original body
and effects remain ordinary managed code.

Producer and Verifier separately pin the actual CoreLib helper and constructor
definitions, signatures, generic/parameter flags and complete IL. They rebuild
the exact provider SHA256, MVID, load scope, MethodSpec, field identity and source
sequence from original PE bytes. They also retain all required field Signature,
type/element TypeShape and constructor ManagedBody dependencies at the consuming
site. A Producer ledger is evidence to compare, never admission authority.

FieldDefinition.InitialData contains every original byte and its content hash.
The storage field must be static, initonly and a real FieldRVA, with exact flags,
modifiers and ownership. Its physical type is a fixed-width primitive or an
empty, sealed, nongeneric explicit-layout blob deriving from ValueType, with
a positive declared size of at most 16 MiB. A blob
retains its real accessibility, nesting, legal packing and declared size; it has
no fields, methods, MethodImpls, interfaces, initializer or ref-like/InlineArray
marker. This is a metadata declaration. It grants no ordinary blob parameter,
local, field-value access, new/default/copy, runtime descriptor or receiver slot.

Every FieldRVA in the provider must have an independently known finite extent,
including unreferenced rows. Reject shared or overlapping storage, unknown
extents and incomplete PE sections. The selected data must lie completely in
one readable, nonwritable section, within both virtual and raw extents and the
actual image. Prove natural alignment from the actual RVA and element width;
packing is not a substitute. The profile fixes little-endian, native64 storage.
Trailing bytes are retained while the span count uses floor division. A field
smaller than T still supplies a non-null reference and a zero-length span;
dereference requires a separate full-width check.

Runtime data belongs to the exact scoped module/field identity and module
lifetime. Equal bytes or hashes never merge fields or modules. Private backing
bytes are immutable and are not an ordinary managed array. References retain
Writable=false and the readonly restriction. The exact projection carries a
Ref ABI binding witness solely to satisfy the original constructor; it grants
no write capability. RequiredWrites, store, readonly adaptation, lifetime and
full-window checks remain authoritative across wrappers, copies and slices.

The separate readonly codec covers the existing fourteen scalar domains and
the eight integral enum representations while preserving nominal enum identity.
Boolean bytes must be 0 or 1; native integers use exact 64-bit values; floating
loads preserve the established RawFloat bit representation. This does not widen
the ordinary Boolean/enum byte codec. General aggregates, pointers, reference
elements, open T, Half, Decimal and Int128 remain outside this profile.
Address identity/distance and cross-field movement receive no new contract.

The projection replaces only static-data materialization. Original GetPrime,
IsPrime, HashSet and LINQ algorithms and their complete branches remain managed
source. Projected CreateSpan/GetSpanDataFrom receive no managed execution credit.
RVA materializations, generated managed bodies, dynamically invoked MethodDefs,
closed contexts and Runtime method calls have separate counts. Rejected source
domains are explicit admission/profile refusals, not invented CLR exceptions.

## 11. Exact binary64 square-root platform member

The retained platform catalog admits exactly the pinned CoreLib
`System.Math.Sqrt(Double) -> Double` as
`korda.platform.bcl/scalar.sqrt-f64/1`, ABI 0.3, Managed boundary. This adds no
public IR node or schema change: C03 stays **0.3**, with the same sixteen shared
declaration files. [Profile37 evidence](platform-bcl-integration-round4.md#33-exact-scalar-square-root-and-original-prime-algorithms)
defines the measured scope.

Producer and Verifier independently prove the original PE SHA256, MVID,
System.Math owner, MethodDef 06000596, signature `00010d0d`, Public/Static/
HideBySig flags, InternalCall implementation flag, zero RVA, exact parameter
and sole IntrinsicAttribute. They prove the absence of generics, interfaces,
owner initialization, return parameter metadata and extra attributes. A facade
MemberRef must resolve to that physical definition. A matching source name or
signature grants no platform identity; MathF and other Math members are separate.

Public execution metadata remains **ManagedIl, InternalCall, IsUnmanaged=false**,
with no unknown bits and a null body. InternalCall does not change the code-kind
mask. Consumer's private Runtime dispatch descriptor does not replace that
public physical metadata, and the leaf receives zero managed-body credit.
The catalog retains its exact Runtime source path/hash, `platformMember` symbol,
no helper dependencies and the existing conservative Read|Write|Allocate|Throw|
TypeInitialization effects. Consuming sites retain their ordinary signature,
RuntimeAbi, argument order, call and initialization obligations.

Runtime checks the common exact helper identity, zero type/method arguments,
static/null receiver, one by-value Double argument and a by-value Double result.
It validates that argument, decodes a RawFloat carrier once and evaluates
`Math.sqrt` once. No Single widening, BigInt conversion, unbranded object
coercion or alternative arithmetic path is admitted.

[ECMAScript 2026 Math.sqrt](https://tc39.es/ecma262/2026/multipage/numbers-and-dates.html#sec-math.sqrt)
returns the Number value of the real square root; the
[Number conversion rule](https://tc39.es/ecma262/2026/multipage/ecmascript-data-types-and-values.html#sec-ecmascript-language-types-number-type)
is binary64 nearest rounding with even-significand ties. The stable 2025
edition already specifies this finite behavior. Positive and negative zero
and positive infinity retain their numeric values. Other negative inputs and
NaNs produce numeric NaN without a managed arithmetic exception.

The result is an ordinary Number. Arithmetic does not preserve an input
RawFloat NaN carrier or confer authority over result NaN sign, payload or
quiet/signalling bits. A later raw observation of numeric NaN retains
`FLOAT_NUMERIC_NAN_BITS_PROFILE`. Original raw input bits and unrelated raw
values remain intact; the refusal leaves the common managed-frame/EH machinery
usable. This is a target profile limit, not an invented CLR error oracle.

Original IsPrime, GetPrime, HashSet and LINQ bodies, exceptional branches,
conversions and dependencies remain managed algorithms. This one scalar leaf
does not authorize a high-level prime, collection or cloning replacement.
Finite numeric differential cases, explicit NaN-bit refusals and exact physical
identity controls are distinct acceptance gates; passing them does not certify
every engine, CLR build, operating system or floating environment.

## 12. Exact managed heap shallow-copy platform member

The exact original CoreLib `Object.MemberwiseClone() -> Object` uses
`korda.platform.bcl/object.memberwise-clone/1`, ABI 0.3, Managed boundary.
Public C03 remains **0.3** with the same sixteen declaration files.
[Profile38 evidence](platform-bcl-integration-round4.md#34-general-typed-shallow-copy-and-nominal-array-upcasts)
defines the executed scope. This is a common typed heap service; original
Array.Clone, Delegate.Clone, HashSet and LINQ algorithms retain their bodies.

Producer and independent Verifier prove the fixed CoreLib PE hash/MVID,
Object TypeDef 0200006d, MethodDef 06000633, signature `20001c`, original
68-byte body hash, locals and attributes. The physical header remains
**FamilyOrAssembly, HideBySignature, ManagedIl, Flags None, IsUnmanaged=false**,
with no unknown bits. The original has neither an InternalCall flag nor a
Runtime code kind. Its public Body is null only through the exact proof-bound
platform catalog; Consumer's private dispatch classification does not alter
that physical header. A same-name source method gains no platform identity.

The pinned [CoreCLR implementation](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/System.Private.CoreLib/src/System/Object.CoreCLR.cs)
allocates uninitialized storage and copies instance data through native layout
and GC services. Its [array allocation path](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/vm/gchelpers.cpp)
preserves the actual type, dimensions and bounds. The selected platform-BCL
architecture supplies those observable typed-copy semantics without importing
native object pointers, MethodTables, allocation headers or a CLR collector.

The service accepts only registered private Runtime storage with complete
closed descriptors and validated storage plans:

| Receiver | Copy contract |
| --- | --- |
| Ordinary class | Fresh carrier and field Map; exact actual closed type; complete inherited and declared instance fields copied by their typed copy rules |
| Exact primitive Object record | Fresh empty ordinary carrier with the same descriptor and no hidden state |
| Array | Fresh carrier, metadata and element storage; same actual element/type identity, rank, vector/general-array shape, lengths, lower bounds and logical order |
| Supported value/scalar/enum box | Fresh box and ownerless typed cell; exact nominal type; value copy without cell or enum-view-cache aliasing |

Existing physical complete-field verification and Runtime class/base plans
establish instance storage. Missing, extra, duplicate or inconsistent slots
refuse. Nested value fields and value-array elements copy recursively through
the existing copy operation; reference fields and elements retain their
referents. Repeated aliases, references back to the source, jagged subarrays
and references to opaque objects remain unchanged. Zero-length arrays still
receive distinct carriers. Covariant arrays keep their actual element type
and the existing incompatible-store exception. RawFloat copies retain their
immutable width/bits authority; numeric NaN gains no raw-payload authority.

The operation runs no constructor, field initializer, cctor, property getter,
virtual hook or user callback. Static fields are excluded. Private initialization
of fresh storage grants no new writable access to readonly fields. Identity
hashes, monitor state, native wrappers and unrelated caches are not copied.
There is no new finalization, resurrection, native-header, GC-pressure or OOM
parity claim, and no claim that every finalizer-bearing class is statically
excluded by this profile.

Opaque/sidecar brands are checked before ordinary object storage. Strings,
delegates, native views, adapters, runtime type objects, managed exceptions,
host byte arrays, enumerators, pools, tasks and cancellation state remain
outside this receiver domain. Unboxed values, locations and foreign objects
are not implicitly boxed or reconstructed from JavaScript properties.
`OBJECT_CLONE_UNSUPPORTED_CARRIER` and `OBJECT_CLONE_STORAGE_PROFILE` are
plain profile refusals, not managed exceptions. They publish no partial clone;
the common frame/EH machinery must remain usable by subsequent ordinary calls.

Calls retain one receiver evaluation, zero explicit parameters and generic
arguments, ordinary instance/result typing, RuntimeAbi and the existing
conservative Read|Write|Allocate|Throw|TypeInitialization effects. Those effects
do not claim a cctor invocation. The helper explicitly checks null before any
storage access. Producer and Verifier require the caller's exact original
NullReferenceException TypeShape and RuntimeAbi dependencies. Ordinary null
callvirt and a direct call through original Array.Clone are separate paths.
The authored direct-null gate is target-only; its explicit managed guard is
not a claim about unestablished native direct-null behavior.

The accompanying nominal Array upcast rule admits only the fixed original
System.Array to its original nongeneric IEnumerable, ICollection and IList
interfaces. Source and target are nongeneric rank-zero reference definitions
in the same exact logical module; actual InterfaceImpl rows establish the
relation. Implicit upcasts keep Read and no Throw. Existing vector/general-array
rules and unrelated reference-conversion checks remain unchanged.

Generated bodies, invoked MethodDefs, closed contexts and platform calls are
reported separately. Bare Object and scalar/enum box branches lack direct
finite differential coverage; the tested box uses a natural temporary boxed
struct receiver. Multidimensional cases establish default contents and shape,
not nonzero multidimensional element mutation. These limits do not authorize
substituting host algorithms for later managed collection behavior.

## 13. Concrete value overrides of the Object string slot

Profile39 retains public C03 **0.3**, all sixteen declaration sources, and the
existing Runtime. An original adjacent `constrained. T; callvirt Object.ToString`
can use T's original managed location when independent physical resolution proves
that T owns the selected implementation. This is a compiler and verifier rule;
it adds no string-conversion helper or ValueStringBuilder-specific algorithm.

The declared slot is the exact pinned CoreLib Object TypeDef 0200006d and
ToString MethodDef 06000636, signature `20000e`, Public/Virtual/HideBySig/NewSlot,
managed IL with implementation flags zero. A source lookalike has no such
identity. The initial receiver domain is a concrete, fully closed, nonprimitive,
nonenum, nonnullable value type with an admitted complete representation. Ordinary
structs and concrete ref structs share the rule. Opaque Runtime-owned values,
data-only RVA types, open parameters and `allows ref struct` domains receive no
new permission.

Producer and independent Verifier each resolve the physical class slot through
GetBaseDefinition and actual MethodImpl rows. They search the receiver's base
chain in order, deduplicate physical MethodDefs and require one unambiguous,
nonabstract, instance, virtual, nongeneric managed body whose exact owner is T,
result is String and explicit parameter list is empty. Inherited Object/ValueType
bodies, native/runtime implementations and nonvirtual or unrelated new-slot
shadows do not satisfy this proof. The ordinary compiler's actual prefix,
method/type operands, single-entry adjacency, EH region, stack lineage and
evaluation order remain
independently checked. Signature or method-name equality cannot replace ancestry.

The public call remains `DispatchKind.Constrained`, with the exact
ConstrainedReceiverType and ManagedRef<T> receiver. It depends on the declaration's
Signature, even if another actual use requires that declaration's original body.
The proven own implementation remains an original body demand with its real
dispatch row, owner TypeShape, field layout, signature, dependencies and complete
borrow summary. A slot-only declaration may have Body null; it is neither a
platform mapping nor a generated or invoked method body. A root, direct call or
independently executable reference use must still retain or upgrade the original
base body and its MethodBody dependencies. Later slot uses cannot downgrade an
already registered executable demand.

Admission distinguishes that transported body state from physical metadata. The
original Object method still has real IL and an unchanged managed execution
header. A diagnostic ledger's original-body-present field does not establish
import or generation; public C03 Body, the published body set and invocation
counters provide those separate observations.

Existing global receiver/slot closure remains conservative. Every nonidentity
physical implementation row required by that closure is retained, including
unrelated bodies that may reveal a later unsupported dependency. The concrete
call's borrow substitution excludes impossible base/reference targets and must
select precisely its physically proved own implementation. Neither execution
traces nor the fixture's allocations prune the component's body closure.

Receiver binding uses the selected physical method and owner's readonly metadata.
All actual summary writes and Ref/RefReadOnly capabilities remain mandatory.
The Runtime receives the original location; it creates no defensive copy and no
box. Original IL supplies any defensive copy. Copying a ref struct isolates its
ordinary value fields while preserving a ref field's referent identity and
permissions. Readonly this does not itself make a writable referent readonly.
The selected body cannot escape a frame-local receiver or an embedded borrow
through a return, heap/static store, callback or unproved external target.

Strict value-owner initialization remains attached to the actual target and the
original caller/IL offset. Calls keep conservative effects and once-only receiver
evaluation. Mutations completed before an exception remain observable, and the
common frame/EH cleanup must permit subsequent roots to execute normally.

The finite ordinary and ref-struct differential gate and independently rehashed
semantic controls are recorded in the
[integration evidence](platform-bcl-integration-round4.md#35-concrete-ordinary-and-borrowed-object-slot-overrides).
Closed generic owners are part of the bounded admission predicate but are not a
new directly executed generic corpus. This rule does not implement inherited
boxing fallback, all Object slots, all ref-like dispatch, localloc, arbitrary
native layout, complete formatting, or the complete LINQ/HashSet closure.

## 14. Fixed frame-owned scalar storage

Accepted bounded Profile40 adds a finite physical projection for original
`localloc` consumed directly by the exact CoreLib Span or ReadOnlySpan pointer
constructor. Public **C03 0.3** and all sixteen declaration sources remain
unchanged. This contract uses the existing IntrinsicExpression, managed-reference
representation, original managed Span bodies and common Runtime. Its finite
positive and initialization-boundary results are recorded in
[the integration evidence](platform-bcl-integration-round4.md#36-fixed-frame-owned-scalar-storage-and-original-span-bodies).
Its immutable acceptance index and accepted40 snapshot bind the tested finite
domain. The failed complete-root retry and unexecuted extensions retain their
separate evidence states.

The admitted original slice has exactly five consecutive instructions:
`ldc.i4 byteCount; conv.u; localloc; ldc.i4 elementCount; newobj`. Both literals
are positive Int32 values; byteCount is at most 16 MiB and equals elementCount
times the exact element width without overflow. The constructor must be the
physically pinned `Span<T>(void*, int)` or `ReadOnlySpan<T>(void*, int)`, with a
closed supported scalar T. Supported primitives are SByte, Byte, Int16, UInt16,
Char, Int32, UInt32, Single, Int64, UInt64, NativeInt, NativeUInt and Double in
the retained little-endian native64 profile. Boolean, enums, arbitrary structs,
vector elements, open parameters, references, pointers and function pointers
receive no new storage permission.

Both admission sides reconstruct the complete original method, constructor
identity, signature, flags and body. The original allocation stack contains only
its byte size. Its pointer has one proved constructor consumer, with no pointer
local, duplicate, arithmetic, conversion, call, store or escape. The slice has
one entry and one EH region; branches and EH entries cannot enter its interior.
Allocation in filter, catch, finally or fault handlers is refused. Branches
outside the complete slice remain ordinary control flow. A method name, observed
input or successful target trace cannot substitute for this physical proof.

The C03 intrinsic is `korda.il/frame-storage-reference/1`, with
EmptyIntrinsicMetadata and exactly these operands in order:

| Operand | Required value |
| --- | --- |
| ValueOperand | The actual captured NativeUInt size SSA value from the original allocation |
| TypeOperand | The exact closed scalar element type T |
| ConstantOperand | BooleanConstant equal to the allocating method's physical InitLocals bit |

The result is a writable ManagedRef<T> in the existing C03 type/value-category
convention. Allocation's own effects are Allocate and Throw. Reading the captured
size contributes Read, so the actual transitive ExpressionInfo is exactly **Read,
Allocate, Throw**. Ordinary SSA, once-only operand evaluation, origin, child
effects and dependency checks remain mandatory. Consumer accepts that exact
shape and emits one common Runtime allocation operation.

At the original constructor offset the projection calls the real retained
`Span<T>(ref T, int)` or `ReadOnlySpan<T>(ref T, int)` managed constructor with
the produced location and original count. Its physical body, dependencies,
borrow summary and execution still need ordinary admission. The closed scalar
and positive count proof rules out the original pointer constructor's reference
element and negative-length branches. The exact byte/count proof establishes
the extent that the pointer constructor itself does not check. Neither a
replacement Span algorithm nor an executable native-pointer carrier is added.
The projected pointer constructor receives zero original managed-body execution
credit; the retained ref constructor receives credit only when actually called.

Storage belongs to the invocation executing localloc. Each dynamic allocation
creates a fresh region and root, including repeated execution of the same IL
site. Span copies, slices and embedded ref-struct fields retain region identity,
offset, owner and permissions. A child may borrow live caller storage and return
a view of that caller storage; it cannot extend its own region's lifetime.
Current-frame regions enter the existing forbidden-escape domain for returns,
heap/static stores and suspended or unproved external uses. Readonly views use
the existing ABI and borrow restrictions. They do not remove permission from a
separately valid mutable alias. An InitOnly reference field governs rebinding,
not the referent's mutability.

The Runtime reuses its existing byte-view source, scalar codecs and RawFloat
storage. A private byte buffer and initialization mask provide frame-owned
storage on the host heap. This is neither a native stack allocation nor a
managed T[] representation. It exposes no numeric address or general pointer
capability, and claims no native stack footprint, address or resource parity.
Typed offsets, extents and codecs provide the supported scalar access rules;
native alignment is not represented by an invented host address.

The allocating method's actual InitLocals bit is authoritative. True produces
initialized zero bytes. False produces Unknown bytes, even when the host buffer
is physically zero-filled. A write initializes exactly the bytes it replaces.
A read requires every covered byte initialized; writing one byte of an Int32
does not initialize its remaining bytes. This state is separate from whether a
managed reference is itself initialized or valid. Span formation, copying and
slicing do not read the payload. Raw NaN payloads and signed zero use the existing
byte codecs unchanged.

An attempted Unknown-byte read raises the explicit Runtime profile diagnostic
`FRAME_STORAGE_UNINITIALIZED_READ` before exposing a value. It is not a managed
CLR exception or a zero-valued oracle. Static admission proves the reference,
physical projection and masked-access contract; it does not assert a complete
static definite-write proof for every arbitrary Span algorithm. The successful
execution domain requires every actual read's bytes to have been initialized.

The owner remains active through its original exception cleanup. Its common
method-exit finally releases all owned regions on normal or exceptional return,
including a Runtime profile refusal. Child returns release only child storage.
Dead aliases remain subject to the existing dead-frame guard. Release removes
active tracking and payload/mask references, while the ordinary frame restore
and pop remain protected by their own finally.

The explicit resource domain is at most 16 MiB per region, 64 MiB of live payload
across active Runtime frames, and 65,536 active regions. Checks precede allocation.
These limits bound payload and tiny-region bookkeeping without promising native
StackOverflowException or OOM behavior. Snapshot counters distinguish allocations,
releases, current and peak live storage, zero/Unknown initialization, exact byte
writes and Unknown-read refusals. They expose no payload. A per-case delta of a
peak counter is the increase of the Runtime-wide high-water mark, not that
case's independent peak.

Actual zero-byte localloc, dynamic extents, pointer locals or arithmetic, multiple
pointer consumers, arbitrary native addresses and interop remain unsupported.
A zero-length source stackalloc lowered to ordinary default Span needs no new
allocation rule. Any later dynamic rule must preserve original count evaluation,
checked arithmetic, zero and negative branches, extent equality and owner
lifetime from actual IL. The current rule does not imply original FormatHelper,
complete formatting, growth/rental paths or complete LINQ execution.
