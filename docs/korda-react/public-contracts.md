# Compiled public contracts and implementation boundaries

Direction: **Korda-React-01**, round-two candidate **0.2.0**, Linux only.
This document makes the previously incomplete cross-module declarations concrete.
It does not accept the experimental compiler as a complete implementation of them.
These complete candidate declarations supersede the first-round proposed 0.1.0
snippets. Domain algorithms and the final Plan consume this single assembly layout.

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

The authoritative algorithms and diagnostics remain in JS-C02–JS-C15. These
declarations fix their data boundaries; a type count is not a feature pass count.

## 4. Actual local compilation and contract observations

The Linux experiment compiled the complete units with SDK 11.0.100, C# 15,
nullable enabled, deterministic output and warnings as errors. It then built a
separate fixture producer and consumer referencing the same Contracts assembly.
The three-project build completed with **zero warnings and zero errors**. The
contract assembly references only System.Runtime, System.Collections.Immutable
and System.Collections; the React authoring class is absent from it.

The complete sixteen-unit Contracts assembly exposes 802 public types. The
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
current 86-check protocol corpus; the additions test origin/execution ownership and do not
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
