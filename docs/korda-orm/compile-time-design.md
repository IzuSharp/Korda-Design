# Fluent SQL precompilation: compiler and execution contract

Status: **proposed version 0.3.0; third-round compiler route and contracts fixed**. This
specification extends the retained mature-runtime decision. It does not authorize
product implementation. The actual Linux experiment and its limits belong to
[compile-time validation](compile-time-validation.md); source inheritance belongs
to [compiler sources](compile-time-sources.md), and the required SQL surface belongs
to [precompile coverage](precompile-coverage.md). Neither a successful small probe
nor this proposed contract establishes product-wide acceptance.

## 1. Selected route and the meaning of precompiled

Use a normal NuGet build integration with an out-of-process .NET 11 compiler host.
It uses the real Roslyn compilation and symbols to recognize ordinary Fluent SQL,
constructs the existing shared SQL semantic model at build time, invokes the same
renderer/dialect implementation as runtime queries, emits typed execution code,
and replaces only proved query expressions in **intermediate copies** of C# source.
The final ordinary C# compiler consumes those copies. Application source is never
overwritten. `dotnet build` and `dotnet publish` execute the same preparation on a
developer machine; GitHub Actions is not a compilation dependency.

This route removes a whole accepted query expression, including nested field,
predicate, projection, ordering and subquery operations. Intercepting a terminal
alone cannot remove receiver/argument evaluation. Multi-operation interceptors
remain a measured alternative, with their original signatures and carrier costs;
they are not a hidden second product compiler. Experimental Roslyn pre-compilation
generators are not required. EF contributes inspected analysis/build mechanisms,
not an EF Runtime, LINQ expression interpreter, IQueryable or EF parameter dictionary.

For a site classified `Compiled`, the following are fixed before application run:

- SQL for each declared profile and admitted structural variant.
- Logical captured slots and every physical textual parameter occurrence.
- SQL types, nullability, facets, conversions and result shape.
- Closed parameter writers, query-specific argument carrier and mapping wiring.
- The generated execution endpoint and normal session/lifetime rules.

Each invocation still evaluates its original runtime data expressions, snapshots
values at the original capture points, performs required value/provider checks,
allocates provider resources/results, and calls **unmodified Dapper.AOT 1.1.0
Runtime**. No claim of zero driver allocation, zero DTO allocation or zero GC is
made. There is no per-call query AST, renderer traversal, SQL string synthesis,
parameter-name discovery, object-template bag, expression compilation or reflection
materialization. A precompiled site cannot quietly call the runtime DSL after a
generated-path failure.

The unit of SQL coverage is an operation or grammar family, not its rarity.
Essentially the complete pinned jOOQ surface is the implementation target. A new
scalar function or join does not require inventing another compiler. Conversely,
full SQL coverage does not imply executing arbitrary C# at build time. A supported
SQL operation may appear inside a genuinely dynamic C# program, which retains the
explicitly reported AOT-safe runtime path.

## 2. Product and project boundaries

The seven existing public products remain; add the eighth, `Korda.Orm.Precompile`,
for optional build assets. Referencing it enables automatic analysis/precompilation
with `Auto` policy. The runtime still works without it. This package has no `lib/`
asset, EF Runtime, driver or application Roslyn dependency. Its private tool closure
contains the exact matching pure Korda assemblies and compiler dependencies. The
consumer already references the Core/Execution/provider packages needed by its
source; the build package must not silently introduce all drivers.

| Project/file owner | Target and fixed responsibility | Dependency direction |
| --- | --- | --- |
| `src/Orm/Compiler/Korda.Orm.Compiler.csproj` | net11.0 executable; `Program.cs`, `Model/`, `Analysis/`, `Lowering/`, `Metadata/`, `Emission/`, `Rewrite/`, `Hosting/`, `Inputs/`, `IO/` | References exact pure semantic/render/schema modules and private Roslyn; never application assemblies through reflection or an execution provider |
| `src/Orm/Precompile.Build/Korda.Orm.Precompile.Build.csproj` | net11.0 lightweight MSBuild task assembly; manifest creation, subprocess invocation, result verification and item replacement | MSBuild interfaces and a source-linked JSON protocol only; never loads Roslyn or SQL renderers into MSBuild |
| `src/Orm/Precompile.Build/buildTransitive/` | `Korda.Orm.Precompile.props` and `.targets` | Calls the task before ordinary CoreCompile; does not replace the SDK compiler target |
| `src/Orm/Contracts/Compilation/` | Portable CLR identity, frozen typed capture and shared semantic descriptors | No Roslyn, driver, Dapper or MSBuild dependency |
| `src/Orm/Language/Semantics/` | Non-generic semantic construction/validation called by both runtime wrappers and compiler lowering | Contracts/Types and declared pure advanced/nested modules; no compiler dependency |
| `src/Orm/Execution/Compiled/` | Closed generated-argument factories and typed execution entrypoints | Existing Execution/Contracts/provider services and unmodified Dapper Runtime |

Foundation owns shared declarations, project/friend-assembly entries and initial
module registration. Frontend owns `Analysis/`, `Lowering/`, `Metadata/`; Emit owns
`Emission/` and `Rewrite/`; Build owns host/input/output/task files. The compiler is
one SQL-specific tool, not a new general-purpose compiler framework. Reusable
symbol/location/evaluation/build mechanisms have internal seams; no React/QML
product or common cross-product AST is created.

## 3. One SQL model without loading application types

### 3.1 Portable CLR identity is a necessary common contract

The earlier runtime-only descriptor used `System.Type`. A source-defined enum,
domain carrier or DTO has no runtime Type in a host that does not load the
application. Do not substitute `object`, instantiate `Field<unknown T>` with
reflection, execute an application initializer, or introduce another SQL renderer.

Extend the same `SqlTypeDescriptor` with `ClrTypeIdentity ClrIdentity`. Its optional
runtime Type is a **non-semantic payload**, used by runtime-facing checks only.
The existing public constructor taking a nonnull Type remains. An internal
metadata constructor takes the portable identity and leaves runtime Type absent.
Compiler friendship permits that constructor; user source cannot construct a
metadata-only runtime descriptor.

```csharp
namespace Korda.Orm;

public sealed record ClrTypeIdentity
{
    public string CanonicalName { get; }
    internal ClrTypeIdentity(string canonicalName);
    public static ClrTypeIdentity FromRuntime(Type type);
}

public sealed record SqlTypeDescriptor
{
    public SqlTypeId Id { get; init; }
    public SqlNullability Nullability { get; init; }
    public TypeFacets Facets { get; init; }
    public ClrTypeIdentity ClrIdentity { get; }
    public Type ClrType { get; } // Throws only for an internal metadata-only descriptor.
    internal Type? RuntimeClrType { get; }
    public SqlTypeDescriptor(SqlTypeId id, Type clrType,
        SqlNullability nullability, TypeFacets facets);
    internal static SqlTypeDescriptor FromMetadata(
        SqlTypeId id, ClrTypeIdentity clrIdentity,
        SqlNullability nullability, TypeFacets facets);
    public bool Equals(SqlTypeDescriptor? other);
    public override int GetHashCode();
    public override string ToString();
}
```

The existing `TypeFacets(int? Length, int? Precision, int? Scale,
SqlTypeId? ElementType, string? Domain)` remains the one facet payload, with its
existing null defaults; `SqlNullability` retains NonNull, Nullable and Unknown.
No compiler-private duplicate is permitted. Descriptor equality, hashing,
canonical template fingerprints and
shared semantic validation include ClrIdentity and all SQL facets, but **exclude**
RuntimeClrType. Explicit record equality implementations are required: the default
record equality would incorrectly compare its private runtime Type field.
`GetHashCode` is only an in-process collection hash; the persistent SQL fingerprint
uses the versioned canonical serialization and SHA-256, never a CLR/string hash.
The explicit `ToString` prints Id, Nullability, Facets and ClrIdentity only. The
synthesized record printer would read the public ClrType getter and throw for a
metadata-only descriptor. Equality, hashing, printing and `with` copying must work
without reading that getter. Its absent-payload exception is
`InvalidOperationException`, with a deterministic message identifying a
metadata-only descriptor and no source or runtime value payload.

`FromMetadata` accepts the exact existing `SqlNullability` and `TypeFacets` values;
it does not infer them from a Roslyn nullable annotation, discard Domain/ElementType,
or replace missing values with a compiler-specific payload. Reject null identity
or facets arguments and undefined nullability values. Apply the same pure SQL ID,
nullability and facet validation used by the public runtime construction path.
CLR-carrier compatibility uses the canonical identity; runtime `SqlTypes.Define<T>`
additionally checks the real Type against `typeof(T)`. Snapshot/converter policies
are not descriptor fields and cannot be synthesized by either constructor. The
metadata factory remains internal to the declared friend assemblies.

Runtime `SqlType<T>` construction still requires a real Type exactly equal to
`typeof(T)`. Generated runtime declarations use that public constructor with
`typeof(T)`; they never ship a metadata-only descriptor. Type/nullability lifting
constructs the new exact descriptor instead of mutating a Type property with
`with`. Shared semantic/dialect code must use ClrIdentity/SQL ID and must not call
the ClrType getter. A fixture whose getter throws verifies that boundary.

The canonical identity is a length-prefixed UTF-8 representation of:

1. Named type: assembly identity (name, version, culture, public-key token), full
   metadata name including nesting and arity, then ordered closed type arguments.
   Build the metadata name from the outermost namespace and each type's
   `MetadataName`, separating nested types with `+`. Flatten type arguments from
   the outermost containing type to the innermost type, preserving each level's
   declaration order. Roslyn's `TypeArguments` is per level, whereas runtime
   `Type.GetGenericArguments()` includes the containing type arguments. For
   `Outer<int>.Inner<string>` the arguments are Int32, String; for
   `Outer<int>.InnerWithoutOwnParameters` they are still Int32. Do not parse the
   display name or use the constructed runtime Type.FullName as the metadata name.
2. Array: SZ-array versus multidimensional tag, rank, then element identity.
3. Nullable value type: the same closed named-type encoding as Nullable<T>.
   Nullable reference annotations are recorded in C# analysis and SQL nullability,
   not as another CLR type.
4. Platform facade types: normalize the registered reference/runtime public type
   identities to the same target-framework platform identity, following the exact
   catalog algorithm below. Neither a `System.*` namespace nor membership in a
   platform assembly alone authorizes normalization.

Roslyn tuple syntax uses `TupleUnderlyingType`; tuple element names are not CLR
identity. Native integer aliases use IntPtr/UIntPtr. A dynamic type annotation
uses Object identity, although an actual dynamic invocation remains outside the
supported binding subset. Custom enums and domain carriers retain their nominal
type identity; their underlying SQL/store carrier is separate descriptor/conversion
metadata. Resolve type forwarding to the actual defining type before encoding a
custom assembly identity. Do not erase a user type to its base class or enum
underlying type.

The textual framing is fixed: version prefix `clr1;`, followed by `N` for named,
`S` for SZ-array or `A` for multidimensional array. A string is its strict UTF-8
byte length in invariant ASCII decimal, colon, then its text; integers have no
leading zero unless they are zero. A named entry writes exactly four framed
assembly strings, one framed metadata name, invariant decimal argument count
followed by `;`, then each argument entry without another version prefix. An array
writes invariant rank followed by `;` and its nested element entry; SZ rank is
always 1, while a non-SZ rank-one array uses A. There is no assembly field for an
array wrapper.

The four assembly fields are name, four-component invariant version, culture
(empty for neutral), and lowercase public-key token (empty when unsigned). Obtain
them from the resolved definition's AssemblyIdentity/AssemblyName rather than
parsing a display string. Preserve the definition's name/culture spelling; do not
apply a namespace or case heuristic. A registered platform type uses the same four
fields with name `@platform/net11.0` and the other three fields empty. This sentinel
is selected solely by a successful catalog lookup; an application assembly whose
name happens to resemble it still uses its full four-field identity.

The initial byte-for-byte vectors are:

| CLR type | CanonicalName |
| --- | --- |
| Int32 | `clr1;N17:@platform/net11.00:0:0:12:System.Int320;` |
| byte[] | `clr1;S1;N17:@platform/net11.00:0:0:11:System.Byte0;` |

The zero immediately after `net11.0` starts the next empty framed field; no
separator is omitted. The UTF-8 bytes of CanonicalName are the persisted identity.

`PlatformAssemblyIdentityCatalog` is a frozen map keyed by **exact assembly
identity plus full metadata type name**, not just an assembly-name set. Its
Foundation-owned pack-generation algorithm is:

1. Read PE metadata from the pinned .NET 11 reference pack and its matching runtime
   pack, without loading them for execution. Start from public reference
   TypeDefinitions and public nested definitions whose declaring chain is public.
   Resolve ExportedType/AssemblyReference forwarding chains with cycle and missing
   target checks before matching definitions. Preserve the exact pack versions and
   file hashes as catalog inputs.
2. For each reference-visible metadata name, require one defining public runtime
   type and matching nesting/arity. Check separately that no two distinct public
   definitions in either pack collapse to that name. A forwarder and its resolved
   definition are one definition. Do not count internal implementation helpers as
   alias candidates.
3. Register the reference defining identity, resolved runtime defining identity and
   the verified forwarding identities for that metadata name. Each maps to the
   platform sentinel above. Emit the map deterministically and hash its bytes.
   Runtime-only types absent from the reference-visible set, platform internal
   types, and custom assemblies retain their full assembly identity.
4. Both adapters consume this same reviewed map. Runtime lookup uses closed Type
   metadata and does not scan an assembly; compiler lookup uses the resolved
   symbol. A changed target framework or pack input requires regenerated golden
   vectors and review. Never opportunistically extend aliases from the process's
   currently loaded assemblies.

The .NET 11.0.0 pack inspection found 176 reference assemblies and 181 runtime
assemblies, with zero duplicate publicly visible TypeDefinition names in either
pack and no reference-visible definition missing from runtime by metadata name.
The runtime pack had 236 duplicate names when internal definitions were included,
and 87 runtime-only publicly visible definitions. These measured distinctions
justify the type-keyed public-reference scope; they are not a replacement for the
forwarder-resolution and per-pack compatibility fixtures.

The table and algorithm are owned by Foundation/Types, with golden vectors for
Int32, String, Guid, DateOnly, byte[], nullable Int32, a rectangular array, nested
generic types, a source-defined enum, two equal full names in different assemblies
and a forwarded reference type. Add nested types with no own generic parameters,
tuple names, native integer aliases, a platform internal helper, a runtime-only
public helper and an unregistered assembly with a platform-looking name. Both
Roslyn-symbol and runtime-Type adapters must
produce identical bytes. Reading closed Type metadata for this adapter is not DTO
member discovery; no MakeGenericType, assembly scan or runtime code generation is
used. An unbound/open type, pointer, function pointer or unsupported ref-like carrier
is diagnosed at its source; it cannot receive an invented identity.

### 3.2 Shared non-generic construction

`SqlSemanticBuilder` is an internal pure language service over existing immutable
nodes and descriptors. Each runtime Fluent wrapper converts its typed handles to
those nodes, calls the shared operation, and wraps the result while merging its
captured sidecars. The compiler calls the same service using descriptors produced
from symbols and schema metadata. It does not call generic user-facing Fluent
methods or instantiate user CLR types.

The builder's operation table covers exact `OperationId`, child roles, descriptor
rule and resulting node kind. Existing scope, SQL three-valued logic, grouping,
degree/cardinality, conversion provenance and volatility validation stay shared.
The compiler may reject unknown C# structure, but it cannot implement alternative
SQL precedence, NULL, dialect, quoting or emulation rules. Rendering accepts the
same nodes and `SqlProfile`; only runtime values are absent during compilation.

Template fingerprint format becomes `korda-sql-shape-v2`, using the portable type
identity instead of CLR process identity. Compile/runtime parity compares canonical
SQL/layout/list-shape/occurrence-constraint/result bytes; incidental runtime RelationId/SlotId allocation numbers
are alpha-renamed in deterministic preorder before hashing. Within an invocation,
logical identity and repeated-slot relationships remain exact; a matching hash
still does not authorize binding another invocation's unrelated slots.
ListParameterShape entries whose occurrences disappear during lowering still
participate. Assign any as-yet unseen list slot after the node traversal, in that
array's original semantic order, then use one identity map for every output.

## 4. ORM-C07: exact compiler models and stages

### 4.1 Binding table

All relevant public Fluent overloads have one `MethodBinding`. Bind by the
resolved `IMethodSymbol`, reduced extension definition, OriginalDefinition,
containing assembly and exact signature. Names alone are only a cheap candidate
filter. Reject ambiguous/error symbols and user methods that happen to be named
Select, Where or ToList.

| Model field | Required meaning |
| --- | --- |
| `OperationId` | Stable SQL operation identity from the reviewed coverage catalog |
| `DocumentationId` | Exact method documentation ID, generic arity and declaring assembly identity |
| `ReceiverRole` | Registered receiver kind from the full coverage catalogue: none, query, mutation, DDL command/builder, field, row, table, projection, window, aggregate, SQL-lambda handle or pure descriptor; no query-only hardcoded cutoff |
| `ParameterRoles` | Ordered by parameter ordinal using the complete ArgumentRole table in precompile-coverage section 3, including SqlLambda and SqlChildList; value/structural/descriptor/execution roles remain distinct |
| `SemanticRecipeId` | Shared builder entry and explicit child/option mapping; never a raw SQL fragment |
| `ResultRuleId` | Shared exact SQL/CLR/nullability/degree/conversion rule |
| `EvaluationRecipeId` | Original capture/guard/barrier locations and permitted removals |
| `AvailabilityId` | Reviewed profiles, renderer/lowering, source and case ownership |

Catalog selection uses exact signatures; source argument order is kept separately.
Every matched Korda method must resolve to one binding. A missing binding for a
declared supported Korda operation is a build error, even under Auto. It is not
classified as intentional dynamic C#.

### 4.2 Compiler-only data

All records below belong to `Compiler/Model/`. They contain symbols/operations
only during one analysis pass; persisted manifests contain stable identities,
hashes and spans, never Roslyn objects or runtime request data.

| Record | Fixed fields |
| --- | --- |
| `QuerySite` | SiteId, source logical path/checksum, UTF-16 TextSpan, terminal symbol ID, result symbol, policy, original IOperation root |
| `BoundOperation` | binding ID, receiver, arguments in evaluation order, parameter-ordinal map, C# conversions, result type, original span |
| `CaptureSlot` | zero-based ordinal, exact closed C# type, SqlTypeDescriptor, source expression, originating operation/argument, snapshot symbol, capture guard, evaluation-step index |
| `ExplicitParameterInput` | zero-based InputId, BindingBoundaryId, SourceKind (`Scalar`, `ListShape`, `ListElement`), compiler-local LogicalSlot, exact closed ValueType and Descriptor, original HandleOperation/HandleSourceSpan/HandleStepOrdinal, original ValuesOperation/ValuesSourceSpan/ValuesStepOrdinal, ElementIndex (`-1` for scalar/list shape), ExpectedCount (null for scalar, exact nonnegative count for a list), ResultTokenOrdinal (null only for ListShape) |
| `BindingBoundaryPlan` | zero-based BoundaryId, Kind (`ExplicitBind`, `ExplicitRenderAndBind`, `TerminalInternalBind`), original BoundOperation and SourceSpan, ordered InputStepOrdinals, BindingStartStepOrdinal, optional ProfileInputStepOrdinal, ValuesInputStepOrdinal, ordered ExplicitInputIds, per-variant/profile ListShapeInputIds and OccurrenceTokenMap, original InvocationOriginId, RegionSpan, TerminalSiteId, OwnershipProof (`SingleUseRegion`) and RequiresValidationMarker |
| `OccurrenceTokenBinding` | physical OccurrenceOrdinal, compiler-local LogicalSlot, ElementIndex, SourceKind (`CaptureSlot`, `ExplicitParameterInput`), SourceId and ResultTokenOrdinal |
| `EvaluationStep` | ordinal, kind (`SchemaBarrier`, `Value`, `Capture`, `Binding`, `Guard`, `Selector`, `TerminalArgument`), source span, preceding dependencies and typed result |
| `EvaluationGroupInput` | zero-based InputIndex, EvaluationStepOrdinal, Kind (`RawValue`, `NestedResult`, `ExistingCapture`, `Barrier`), exact emitted parameter type, original source expression/span, original C# conversion, destination ParameterOrdinal (`-1` for receiver/barrier), optional ExpandedElementIndex, optional NestedGroupId or existing CaptureOrdinal |
| `EvaluationGroup` | zero-based GroupId, originating BoundOperation, original invocation SourceSpan, optional ParentGroupId, Inputs in original evaluation order, EvaluationRecipeId, ordered PostInputStepOrdinals, GroupResult |
| `GroupResultSlot` | zero-based ResultOrdinal, original CaptureOrdinal, exact closed value type T and SqlTypeDescriptor; the emitted field type is CapturedParameter<T> |
| `GroupResult` | owning GroupId, stable GeneratedTypeName, ordered immutable Slots; no runtime AST/query value or request-value object bag |
| `VariantPlan` | selector decision path, dense variant index, immutable shared SQL root, used capture ordinals, profile-to-rendered-template map |
| `CompiledSitePlan` | QuerySite, ordered evaluation steps, evaluation groups and their result mappings, explicit parameter inputs, binding boundaries, variants, generated argument type, result shape/mapping identity, required runtime validation and generated entrypoint |

`EvaluationStep` describes execution that must remain. It is not serialized into
a runtime interpreter. Emission writes direct typed C# expressions/statements.
SQL operation nodes exist only in the build host for a compiled site.

`CaptureSlot` identifies a new source capture. `ExplicitParameterInput` instead
identifies an already frozen value supplied through the original ParameterValues;
it has no snapshot expression or new capture event. Its two source origins are
separate: HandleOperation is the original Param<T>/ListParam<T> identity, and
ValuesOperation is the original immutable values argument. Their evaluation-step
references point to retained typed temporaries. Reusing such a temporary requires
the same ordinary definition/use proof as other source expressions; never re-run
a property getter or invent a value expression for a Param. Source logical slots
are mapped as follows:

`LogicalSlot -> retained original Param/ListParam handle -> GetCaptured token -> ResultTokenOrdinal -> fixed physical OccurrenceOrdinal`.

The generated template's normalized SlotId belongs only to that template. It is
never used to look up an original ParameterValues cell. The original handle's Id
performs that lookup, after which the generated typed token mapping supplies every
physical occurrence. Repeated physical occurrences can share that one token;
distinct source Param identities must not merge because their names or values match.
Every explicit expanded list also has one ListShape input, including an empty
list with no ListElement input. A native SQL array/JSON value is a scalar input,
not an expanded list. ListShapeInputIds follow the selected template's explicit
ListParameters array, which retains required lists eliminated by SQL lowering.
Validate those shapes before visiting physical occurrences. ResultTokenOrdinal
is dense among the boundary's scalar/element results and absent on shape-only inputs.

Each BindingBoundaryPlan denotes one original method-body entry after all of that
invocation's receiver/arguments have been evaluated and converted. Its input-step
order comes from the original IOperation, not parameter ordinals. ExplicitBind
covers the existing template.Bind(values) contracts; ExplicitRenderAndBind covers
the query/mutation/DDL overloads with explicitValues. TerminalInternalBind denotes
only binding already performed inside an existing terminal, never a new public
terminal overload. The per-variant/profile map is keyed by the existing variant
index and configured profile name, and lists OccurrenceTokenBinding in ascending
physical occurrence order. It preserves the shared Bind validation order and each
occurrence's constraint; token extraction does not run a provider codec.
RequiresValidationMarker is true when an explicit binding boundary produces no
tokens. Its successful helper sets the private generated
BindingValidated_<BoundaryId> flag; default/unvalidated Args fail BIND-001 in the
generated factory. An ordinary zero-parameter query with no explicit binding has
no such flag requirement.

InvocationOriginId identifies the source Bind invocation/SSA definition, not a
fresh execution call. OwnershipProof is present only when the complete region is
proved not to expose, inspect, alias to an escaping location or consume its
BoundCommand/BoundMutation more than once. A reusable immutable template may have
several independent Bind invocations; each has its own origin and proof. An escaped
or possibly multiply consumed bound invocation retains its original runtime
ownership and receives the existing unproved-region diagnostic. Generating a
fresh compiled invocation for each use would violate its single-use contract.

An EvaluationGroup is the original method-entry boundary. Its inputs contain the
retained receiver/argument evaluations, including a completed nested group's
typed result at the position where that inner invocation originally occurred.
Original parameter ordinals and expanded element indices are destination maps,
not a sort order. ParentGroupId records nesting only; it does not authorize
duplicating an inner group's execution. ExistingCapture explicitly reuses an
already frozen slot, without another snapshot. Each PostInputStepOrdinal names
an EvaluationStep whose dependencies include all of this group's input steps;
the ordered list is exactly the registered method's capture/guard recipe.
These steps may contain an original policy-provider read before its capture, but
may not hoist that read into static initialization or ahead of the call inputs.

Emission generates a private direct typed helper for a multi-input group. Its
formal parameters impose each original argument's final C# target conversion at
the call site. After every input has been evaluated and converted, the helper
performs PostInputStepOrdinals in order and returns a readonly GroupTokens struct
with the GroupResult slots. Forward an incoming already captured token by value;
do not recapture it. An empty result still preserves the required checks/effects
and may use an empty readonly struct. A single-capture group can use the existing
capture helper only if that expression has the identical argument/capture
boundary. There is no closure, delegate invocation, object array, runtime
EvaluationGroup interpreter or surviving SQL builder in this mechanism.

For example, Between(ReadLower(), ReadUpper()) evaluates and converts both values
before its method's first snapshot. Expanded In(ReadA(), ReadB()) has the same
boundary even though its arguments were originally packaged in one params array.
The generated call has the form Group(ReadA(), ReadB()); its body calls Capture
in the registered sequence and returns both tokens. Entry(Capture(ReadA()),
Capture(ReadB())) is invalid when it moves the first snapshot before ReadB. If
ReadB contains an inner DSL call, that inner group's own capture still runs while
evaluating ReadB, before the outer helper body starts. These multi-capture group
cases are required future implementation fixtures; they are not claimed to have
passed the existing bounded Native AOT prototype.

### 4.3 Ordered algorithm

1. Construct the analysis Compilation from the actual compiler inputs and exact
   references/options. Add physically emitted Korda schema declarations before
   binding. Preserve the original SemanticModel for all later rewrite decisions.
2. Locate exact terminal symbols and explicit Render, Bind and RenderAndBind calls. Build the complete
   invocation dependency graph, including nested predicates, sort terms, CTEs,
   derived queries, projections, functions and correlated subqueries.
3. Resolve metadata/structural inputs without executing user code. Resolve source
   locals only when their definition/use and mutation/escape analysis meet the
   admitted subset. Reject cycles, unproved reassignment outside the finite
   source-local regions in section 6, ambiguous aliasing or escaped
   builders rather than speculatively evaluating them.
4. Bind every SQL operation through MethodBinding; use shared semantic recipes to
   create the one immutable SQL model. Check type, scope, degree and conversion
   lineage using the portable identity.
5. Extract runtime values and required barriers/guards in original C# evaluation
   order. Build typed capture slots and any bounded structural decision tree.
   Partition method-entry boundaries into EvaluationGroups: inputs in original
   evaluation order, then that binding's exact capture/guard recipe, then typed
   GroupResult mappings. Check that every capture runs once and every nested group
   occurs at its original argument position. Do not flatten a multi-input method
   into independent eagerly captured arguments.
   Represent values read from ParameterValues as ExplicitParameterInput rather
   than CaptureSlot. Retain the original parameter handle and values input in
   their original evaluation positions, and create a BindingBoundaryPlan at the
   original Bind/RenderAndBind entry. Missing/type/arity/occurrence checks remain
   there; later terminal session/token expressions cannot move before them.
   Require the complete single-use region proof before removing a bound invocation.
6. For every admitted variant/profile, run the ordinary shared validate/lower/
   render/fingerprint pipeline. A profile semantic rejection remains a precise
   compile-time diagnostic, not a less faithful SQL substitute.
7. Bind physical occurrences to capture ordinals or explicit-input token ordinals
   and typed writers. For an explicit values source, use its original Param Id
   only in the frozen-token API; normalized template SlotIds never index that
   source. Emit binding validation in the selected layout's original order,
   before later source expressions, and reuse each successfully extracted token.
   Do not classify fixed-shape Param SQL as dynamic merely because its value is
   supplied through ParameterValues. Derive the
   result mapping from the declared DTO/row and common result metadata, preserving
   the existing normal mapping generator and final-consumer roots.
8. Emit generated static plan, typed argument carrier and execution wiring.
   Rewrite only sites whose entire proof succeeded. Preserve original source maps
   and compiler-bound caller information. Rebind the changed compilation and reject
   introduced diagnostics or changed enclosing overload/conversion binding.
9. Produce the manifest and diagnostics. Atomically publish the complete output
   set; partial output cannot become the next compiler input.

### 4.4 C# evaluation and exception semantics

Use `IInvocationOperation.Arguments` in its documented evaluation order, mapping
each to `IArgumentOperation.Parameter` separately. Named arguments must not be
sorted into parameter order. C# conversion authority is Argument.Value's
IConversionOperation, its operator method/checked context and SemanticModel
conversion. InConversion/OutConversion are not substitutes for that C# analysis.
Recover the full original ArgumentSyntax.Expression containing the operation's
source span. Copying only IArgumentOperation.Syntax can lose an outer checked
expression; the Native probe caught that error. `IsImplicit` on an argument is
not proof that its explicit source can be omitted: user conversions can set it.
Only ArgumentKind.DefaultValue and the source binding establish a defaulted input.

Expanded params uses an explicit aggregate branch: ParamArray is one synthesized
array argument with initializer ElementValues, while ParamCollection is one
collection-expression argument with Elements and any ConstructArguments. The
aggregate's syntax may cover the whole invocation. Match each element to its
original ArgumentSyntax.Expression, preserving its conversion, checked wrapper,
source order and common destination parameter ordinal. Zero elements form an
empty aggregate, not a defaulted input. Only a catalog-approved compiler-expanded
T[] container with proven semantics may be removed in this version. Preserve
ParamCollection constructor/builder/spread effects and explicit array/collection
expressions as whole expressions; unknown construction or arity follows the
declared Dynamic policy. They are not automatically expanded into independent
scalar captures. All arguments
and expanded elements are evaluated before a guard or snapshot that originally
runs inside the receiving method. Thus Values(MarkA(), MarkB()) must run both
marks before Values' first internal snapshot; an inner DSL operation inside an
argument still retains its own earlier capture boundary.

Every original runtime data expression is evaluated once in its original branch
and relative position. Preserve receiver-before-arguments behavior, user-defined
conversions, checked operations, short-circuit decisions, await boundaries and
terminal session/token arguments. Do not hoist an effect out of a conditional or
across another expression. Do not convert a synchronous throw into a faulted Task,
or the reverse. Do not evaluate an unused structural branch's values.

Capture includes original null/facet checks, one snapshot invocation and validation
of its returned value. It occurs **where the original Fluent operation captured
the value**, not after all arguments have been collected. For example, if the
snapshot used by `Age.Ge(GetAge())` throws before a later `.Limit(GetLimit())`,
GetLimit must never run in the compiled path. Guarded helper expressions are
permitted; a delegate-based interpreter or closure per query is not the default.

Generated schema access has explicit initialization barriers at the original
access points. Only trusted generated accessors with verified bodies may be
removed. User property getters, static constructors, custom SQL type/snapshot
providers and arbitrary helper methods are not assumed pure. Shared static schema
initialization is accounted separately from per-invocation query AST work. Its
exceptions/initialization order cannot disappear merely to make an AST counter zero.
The barrier is a direct touch of the same generated static descriptor/field, with
its ordinary CLR initialization semantics. Do not use RuntimeHelpers.RunClassConstructor
per call: the native experiment found a repeat allocation in that alternative.
The compiler cannot replace a user accessor with this trusted-generated rule.

Preserve compiler-bound implicit caller arguments (CallerArgumentExpression,
CallerLineNumber, CallerFilePath, CallerMemberName) from the original IOperation.
Rewrite must not alter an ancestor call's captured expression text or source line.
Quoted expression trees, dynamic dispatch, ref/out aliasing, function pointers,
unsafe/ref-like values, unsupported local-function/generic context and unproved
ancestor rewrites receive exact diagnostics. Support is expanded only with a
specific semantics proof and fixtures; these are C# boundaries, not missing SQL
families.

### 4.5 Schema facts from source and referenced models

Same-project schema inputs use the validated SchemaSnapshot and the same
SchemaIdentifierMap/SchemaSourceEmitter before binding. A referenced models
assembly needs the same facts even when its original AdditionalFile is absent
from the consuming project. Add this declaration to Contracts, namespace
`Korda.Orm`:

```csharp
[AttributeUsage(AttributeTargets.Assembly, AllowMultiple = true, Inherited = false)]
public sealed class CompiledSchemaAttribute : Attribute
{
    public string SchemaId { get; }
    public string CanonicalHash { get; }
    public int ChunkIndex { get; }
    public int ChunkCount { get; }
    public string CanonicalJsonChunk { get; }
    public CompiledSchemaAttribute(string schemaId, string canonicalHash,
        int chunkIndex, int chunkCount, string canonicalJsonChunk);
}
```

This is the version-1 generated-schema metadata contract. The shared emitter
used by the normal generator, explicit CLI and physical build stage emits one
separate assembly-attribute source document per owned snapshot. It is emitted
with the schema declarations, irrespective of GenerateRows/GenerateMappings;
None disables that input's whole ordinary generation as before. A final build
must not emit the same schema attributes from both physical and ordinary stages.

The protocol fields and producer algorithm are fixed:

1. `schemaId` is the ordinal string `korda-schema-v1:` followed by the validated
   Generation.Namespace. It is local to its defining assembly. The existing
   generator ownership rule rejects two snapshots claiming that same generated
   namespace/Types/Tables/TableRefs output scope in one assembly; it does not
   invent path-based suffixes or permit two owners because their bytes match.
2. Obtain canonical bytes from `SchemaSnapshotCodec.Write(snapshot)` and the
   64-character lowercase SHA-256 from its existing Fingerprint algorithm. The
   payload is exactly that schema-v1 JSON, including FormatVersion, Profile,
   Generation options and Overrides; there is no second envelope serializer.
   Existing UTF-8-without-BOM, fixed property ordering, LF and trailing-LF rules
   remain unchanged. Neither paths nor a hash field enter the hashed payload.
3. Decode the valid UTF-8 bytes to a string. Split it into consecutive chunks of
   at most 16,384 UTF-16 code units without splitting a surrogate pair. ChunkIndex
   is zero-based; ChunkCount is positive and identical on every chunk. Every
   chunk repeats the exact SchemaId and CanonicalHash. Use normal C# string-literal
   escaping when emitting; the recovered attribute string is the original chunk.
   Do not compress or base64-encode this version's JSON.

The host reads `IAssemblySymbol.GetAttributes()` from the exact resolved compiler
reference. It never uses Assembly.Load, GetCustomAttributes at runtime, or a
referenced assembly's ModuleInitializer to obtain facts. Match the exact
CompiledSchemaAttribute symbol and constructor from the selected Contracts
assembly; a same-named user attribute is unrelated. For each defining assembly
and SchemaId group, require all five typed constants, one count/hash, precisely
one chunk for every index in 0..count-1, valid lengths/Unicode, and no duplicate
index even if its text matches. Concatenate in index order with checked length
arithmetic, verify the SHA-256, parse through the same strict schema reader, and
require re-encoding to reproduce the exact canonical bytes. Verify FormatVersion
and SchemaId against Generation.Namespace. Invalid or stale present metadata is
ORMPC007; duplicate schema output ownership is ORMPC024. A required schema
contract missing from a referenced generated model is ORMPC016 under the defined
Auto/Require policy.

Recreate the emitted member map using the same SchemaIdentifierMap and effective
binding resolver, with the recorded namespace and name/type overrides. Resolve
each expected Tables property, sealed TableRefs wrapper, Table/column property,
As method and closed SQL type against its defining IAssemblySymbol; verify exact
accessibility, static/instance shape, generic closure and expected signature.
Keep different assemblies' maps distinct even when SQL names or namespaces match.
Never identify a member merely from its display name or Field<T>/Table return
type. A schema hash plus this member map is part of the compiler input identity.

The attribute is an explicit generated-code contract for the matching shared
emitter's member semantics, not a claim that Roslyn can inspect method bodies in
a reference assembly. Only its exact mapped generated accessors receive the
trusted-generated treatment; their original runtime initialization barriers and
custom snapshot/type-provider accesses remain. User getters and arbitrary helper
methods outside that map remain ordinary C# operations. A producer changing a
mapped generated member's semantics must regenerate the matching contract or
remove the metadata; it cannot retain an inaccurate declarative schema. The
generated initialization validates custom binding descriptors against the declared
schema semantics before any query can use them. A source-only third-party
generator without this protocol is not guessed or run by the host.

Reference-assembly emission must retain the assembly attributes. This makes normal
ProjectReference and packaged-model consumers automatic without distributing
original schema files or adding a second discovery mechanism. The original input
hash already includes the complete reference-DLL bytes. The result manifest adds
an analyzed-schema inventory with defining assembly identity, reference hash,
SchemaId, canonical schema hash and reconstructed member-map hash; these are
deterministic derived facts, not a circular prerequisite for starting the host.
JSON is build metadata only: generated runtime schema classes
continue to use immutable constructor data and never parse it at application
startup. Metadata-size acceptance records reference/package/native size separately
from generated SQL-plan size; chunks do not duplicate payload per query.

## 5. Frozen typed capture and generated runtime wiring

### 5.1 Shared capture representation

Add the following infrastructure to Contracts. It exposes no raw captured value
getter. The runtime ParameterValues implementation and compiled route use the
same capture helper; no second snapshot algorithm is permitted.

```csharp
namespace Korda.Orm;

public readonly struct CapturedParameter<T>
{
    internal SqlType<T> Type { get; }
    internal T Value { get; }
    internal bool IsInitialized { get; }
    internal CapturedParameter(SqlType<T> type, T value);
}

public static class ParameterCapture
{
    public static CapturedParameter<T> Capture<T>(SqlType<T> type, T value);
    public static CapturedParameter<int> NonNegativeInt32(
        SqlType<int> type, int value, string parameterName);
    public static void Validate<T>(in CapturedParameter<T> value,
        ParameterOccurrence occurrence);
}

// Add these members to the existing ParameterValues class; retain its other APIs.
public sealed class ParameterValues
{
    public CapturedParameter<T> GetCaptured<T>(Param<T> slot);
    public CapturedParameter<T> GetCapturedElement<T>(ListParam<T> slot,
        int expectedCount, int elementIndex);
    public void ValidateCapturedList<T>(ListParam<T> slot, int expectedCount);
    public void ValidateCapturedList<T>(ListParam<T> slot,
        ListParameterShape shape);
}
```

Capture validates input NULL/facets, invokes the declared snapshot once for a
nonnull input, validates the result, and returns the initialized token. Accepted
NULL bypasses the snapshot. Missing/throwing snapshot remains BIND-005, required
NULL BIND-004. NonNegativeInt32 performs the original Limit/Offset range check at
the original operation point and then the same capture. Default tokens fail
BIND-001 before a command is created. Freeze/merge/bind/execute never recapture.

GetCaptured is a frozen-cell read, not Capture. Validate the nonnull handle, look
up its actual Id in this immutable ParameterValues, and require the scalar cell's
exact closed T and descriptor to agree with slot.Type. Missing slot is BIND-001;
a scalar/list-kind, closed-type or descriptor conflict is BIND-002. Return its
already stored initialized token, or construct the opaque token from that cell's
already private type/value through the internal constructor. Neither form calls
Snapshot, clones the value, invokes a conversion or exposes T. Use an invariant
closed typed-cell cast; no reflection, dynamic binding or MakeGenericType.

GetCapturedElement uses the same rule for a frozen list and slot.ElementType.
Validate expectedCount >= 0 and 0 <= elementIndex < expectedCount as public
argument invariants. Check the actual frozen count against expectedCount before
reading an element; a mismatch is BIND-003. Return the existing element token
without re-enumeration or snapshot. Repeated reads of the same frozen cell are
side-effect-free. These APIs do not apply an occurrence-specific constraint by
themselves: a Param can be valid in one SQL use and constrained in another.
The original Bind boundary applies the selected occurrence metadata as specified
in section 5.4. Source ParameterValues dictionary lookup is allowed only for this
explicit-values route, not inserted into direct source captures.

ValidateCapturedList checks the nonnull ListParam handle, nonnegative expectedCount,
presence, exact list-kind/closed T/element descriptor, and frozen count, returning
void. Missing/type/count errors are BIND-001/002/003 respectively. It reads no
element and invokes no callback. For expectedCount=0 the caller must supply the
frozen empty list; an absent slot is not an empty list. The generated binding
helper calls this once for every retained list shape before any scalar/element
occurrence validation. GetCapturedElement still validates defensively when called
as public infrastructure. There is no sentinel elementIndex returning a default
token as a substitute for list-shape validation.

The ListParameterShape overload is the generated binding entry. It additionally
compares shape.ElementType with both the original handle's element descriptor and
the frozen cell's descriptor, including exact closed T, and validates shape.Count.
Its lookup key is still slot.Id: shape.Slot belongs to the generated template and
must never be used to index the original values. The int overload uses the
handle's own descriptor as the expected descriptor. Both overloads share one
internal implementation and apply descriptor/count validation even when Count=0.

ParameterCapture.Validate checks token initialization and exact descriptor
compatibility, then calls the one internal
ParameterConstraintValidator.Validate<T>(SqlType<T>, T, ParameterOccurrence).
It is a pure token/occurrence check with no snapshot, provider codec, conversion or
raw-value return. The helper permits generated code to enforce the exact
Constraint metadata at the original Bind boundary before a session/provider is
available. It neither calls Capture nor repeats its copy policy. The internal
validator is also used by the ordinary typed Bind visitor and execution preflight.

For a DSL method with several raw value arguments, these helpers execute only
after that method's complete raw argument list has been evaluated, in the
method's original capture/guard order. The compiler's EvaluationGroup emits a
typed CaptureGroup helper and one readonly GroupResult containing its tokens;
it is evaluated once. An inline Capture per raw argument would incorrectly move
the first snapshot ahead of later arguments. Nested DSL calls retain their own
inner capture boundaries. This rule applies to Between, VALUES, row construction
and other multi-value operations as well as expanded params.

The generated readonly `Args_<site>` struct has one CapturedParameter<T> field per
logical captured or explicitly extracted value and typed fields for the terminal's
own arguments where needed. Repeated SQL occurrences read the same token; separate
source captures remain separate even when their source text looks equal. Direct
source captures require no object[] or runtime SlotId dictionary. Explicit-values
inputs use the frozen-cell API at their original binding boundary, then the same
direct token fields; template-local SlotIds never replace the caller's Param Ids.

### 5.2 Execution-owned generated-code interface

The following declarations live in namespace `Korda.Orm.Execution`. Imports are
System, System.Collections.Generic, System.Data, System.Data.Common,
System.Threading, System.Threading.Tasks and Korda.Orm. All TArgs are readonly
generated structs; the runtime generic constraints require `struct`.

```csharp
public delegate void CompiledArgumentValidator<TArgs>(in TArgs args)
    where TArgs : struct;

public sealed class PreparedParameterWriter<T>
{
    internal PreparedParameterWriter(SqlType<T> type, IProviderWriteCodec<T> codec);
    public void Validate(in CapturedParameter<T> value,
        ParameterOccurrence occurrence);
    public void Add(DbCommand command, in CapturedParameter<T> value,
        ParameterOccurrence occurrence);
}

// Add this method to the existing ProviderServices contract.
// public abstract PreparedParameterWriter<T> PrepareWriter<T>(SqlType<T> type);

public abstract class CompiledArgumentFactory<TArgs> : Dapper.CommandFactory<TArgs>
    where TArgs : struct
{
    public abstract void Validate(in TArgs args);
    protected abstract void Add(DbCommand command, in TArgs args);
    public sealed override DbCommand GetCommand(DbConnection connection,
        string sql, CommandType commandType, TArgs args);
    public sealed override void AddParameters(in Dapper.UnifiedCommand command,
        TArgs args);
    public sealed override void UpdateParameters(in Dapper.UnifiedCommand command,
        TArgs args);
    public sealed override bool CanPrepare { get; }
    public sealed override bool TryRecycle(DbCommand command);
}

public sealed class CompiledQuery<TArgs, TResult> where TArgs : struct
{
    public CompiledQuery(RenderedTemplate<TResult> template,
        CompiledArgumentValidator<TArgs> validateArguments,
        Func<ProviderServices, CompiledArgumentFactory<TArgs>> createFactory,
        CompiledMapping<TResult>? mapping = null);
    public List<TResult> ToList(OrmSession session, in TArgs args);
    public Task<List<TResult>> ToListAsync(OrmSession session, TArgs args,
        CancellationToken cancellationToken = default);
    public IAsyncEnumerable<TResult> StreamAsync(OrmSession session, TArgs args,
        CancellationToken cancellationToken = default);
}

public sealed class CompiledCommand<TArgs> where TArgs : struct
{
    public CompiledCommand(RenderedMutationTemplate template,
        CompiledArgumentValidator<TArgs> validateArguments,
        Func<ProviderServices, CompiledArgumentFactory<TArgs>> createFactory);
    public int Execute(OrmSession session, in TArgs args);
    public Task<int> ExecuteAsync(OrmSession session, TArgs args,
        CancellationToken cancellationToken = default);
}
```

ProviderServices.PrepareWriter resolves exactly the existing closed
IProviderWriteCodec<T>, validates its descriptor and returns the immutable writer.
Unknown/mismatched T or missing input codec retains BIND-005. The writer rejects an
uninitialized token with BIND-001 and a different SQL descriptor with BIND-002,
enforces the occurrence's Constraint through ParameterCapture.Validate and the
shared internal ParameterConstraintValidator, then calls the codec's ValidateValue
with the fixed occurrence. This is the same direct-parameter rule used by ordinary
Bind; a provider does not reinterpret or independently implement it. Add creates and
adds exactly one parameter through that same codec; it never snapshots again.
All writer Validate calls happen before admission/CreateCommand. Provider Create
may still validate, preserving the existing codec contract and early cleanup.

Generated factories prepare one writer for each distinct closed descriptor;
Validate and Add contain direct calls in physical occurrence order. A slot used
twice has two physical calls over the same frozen token. These factory calls have
no SlotId dictionary, SQL scanner, value-dependent visitor or runtime generic
construction. An explicit-values binding boundary may already have used the
source ParameterValues lookup to obtain those tokens; direct captures bypass it.

The base GetCommand uses the same local-command cleanup algorithm as
LayoutCommandFactory, calling its protected Add(DbCommand, in args). It never
constructs UnifiedCommand, whose constructor is internal upstream. AddParameters
forwards command.Command to Add; an unavailable command/batch form fails explicitly.
UpdateParameters clears and calls Add. CanPrepare and TryRecycle both return false.
A generated subclass implements only Validate and Add, not another reader loop
or a competing lifecycle.

The generated-code roles are fixed:

- `PreparedParameterWriter<T>` is an immutable closed writer prepared from one
  ProviderServices/catalog and one declared SQL descriptor. It validates and adds
  a CapturedParameter<T> at a fixed ParameterOccurrence, using Execution friendship
  to read its private T. A generated consumer never accesses an internal value.
- `CompiledArgumentFactory<TArgs>` derives from upstream CommandFactory<TArgs>,
  shares the existing early-GetCommand cleanup, and fixes UpdateParameters,
  CanPrepare and TryRecycle to the baseline non-recycling behavior. Generated
  subclasses contain direct typed Validate/Add calls in physical occurrence order.
- `CompiledQuery<TArgs,TResult>` and `CompiledCommand<TArgs>` hold immutable SQL,
  profile/layout/result metadata and generated factory/mapping plans. They expose
  typed sync/async/stream/nonquery execution through the **same OrmSession lease,
  cancellation, ownership and invocation rules** as runtime templates.

Factory/mapping preparation binds closed codec delegates once for a live session
and compiled plan. OrmSession owns a ConditionalWeakTable keyed by the immutable
CompiledQuery/CompiledCommand instance, with a private short metadata lock to
create an entry once. An entry contains the exact provider-services/catalog
identity, profile/layout identity, factory and bound result mapper. It retains no
invocation args, connection command, reader or query tree. A plan per profile and
variant is a distinct key even if TArgs is the same. Weak keys avoid retaining
arbitrary temporary advanced-user plans for the lifetime of a session; disposal
drops the table. There is no global query cache, dictionary keyed by System.Type,
or key derived solely from TArgs. The lock protects metadata preparation only and
does not queue database operations or weaken the existing concurrent-session error.

Each plan stores one required CompiledArgumentValidator<TArgs>, supplied as a
static generated method group with no captured request state. There is no legacy
constructor that omits it. The validator performs only the already defined pure
binding/token/occurrence checks and required zero-token binding-marker checks;
it never snapshots, invokes a provider codec or creates a writer/mapper. Invocation
order is fixed: validate public arguments, disposed session and pre-cancellation;
select and validate the matching static profile/basic template metadata; call
validateArguments(in args); then prepare or retrieve the session's writer/mapping
entry; call the factory's codec-aware Validate(in args); finally acquire admission.
Thus a missing codec cannot overtake an earlier pure Bind failure. Explicit source
Bind helpers have already run their checks at the earlier source boundary; the
terminal may repeat these pure checks without callbacks or another snapshot.
Streaming runs this sequence on the first MoveNext, as specified below.

MySQL/Maria profiles carry `command_transport=mysqlconnector.text` in their full
immutable Settings. Existing profile metadata/fingerprints transmit this requirement
through every RenderedTemplate/FromCompiled call. The common preflight validates it
against the selected provider's fresh-command, CanPrepare=false policy; missing or
altered transport fails KORM-EXEC-001 before admission. There is no extra public
execution-contract-ID property, runtime driver-type discovery or SQL rerendering.

Each compiled endpoint follows that ordered pure-validation, preparation and
codec-validation sequence before acquiring the same session lease. It then calls
the ordinary Dapper runtime endpoint and releases
the lease using the shared execution helper. Buffered calls create a fresh private
invocation each time; reusing a value Args struct for another call is allowed, just
as binding the same reusable template again is allowed. StreamAsync freezes its
already captured args into the existing lazy single-use wrapper and admits only
on the first MoveNext. It preserves linked-token, overlap, early-break and disposal
rules. DDL uses CompiledCommand and returns the driver's nonquery result, including
a provider sentinel; it does not invent an affected-row count.

For normal and compiled buffered/nonquery Task-returning async facades, the outer
method is non-async and
performs synchronous argument/preflight/admission checks before returning the
Task from one shared async execution helper. The helper awaits the upstream call
and releases the lease in finally. Source data capture already occurred before
that facade call. Fix this common exception boundary in ORM-C04 and test it on
both paths; do not accidentally turn a capture/preflight throw into a faulted Task.

The generated code does not call Dapper's SqlMapper API hoping another generator
will intercept it. It directly subclasses/calls the public Dapper.AOT Runtime
factory APIs, retaining the selected mature command/reader loops. Ordinary DTO
registration, closed Row/scalar registrations and final-consumer roots remain.
The standalone declared-SQL/manual-mapping Execution API remains independently
usable without either generator or precompiler package.

### 5.3 Constructing generated static templates

Add the following Rendering infrastructure beside SqlTemplates.Declare. The
compiler supplies the semantic fingerprint already produced by the shared renderer;
startup must not reconstruct an AST to compute it again.

```csharp
public static RenderedTemplate<T> FromCompiled<T>(TemplateId id, string sql,
    SqlProfile profile, ImmutableArray<ParameterOccurrence> parameters,
    ImmutableArray<ListParameterShape> listParameters, ResultShape result,
    string semanticVersion);
public static RenderedMutationTemplate FromCompiledCommand(TemplateId id,
    string sql, SqlProfile profile,
    ImmutableArray<ParameterOccurrence> parameters,
    ImmutableArray<ListParameterShape> listParameters, string semanticVersion);
```

These are public static methods on `Korda.Orm.SqlTemplates`, implemented in
Rendering. Accept semanticVersion exactly `0.3.0`; validate ID syntax, nonempty SQL,
profile, contiguous occurrence/name/type/constraint relationships, exact logical
list-shape metadata including zero arity, result ranges and declared
limits once. They do not parse SQL or claim to authenticate a handwritten caller's
semantic correspondence, just as Declare does not. Generated code carries the
reviewed compiler-produced ID and full runtime descriptors with typeof(T), while
the compiler validation gate proves correspondence. TemplateId is not a security
capability. No request values are stored in these static plans.
Pass an initialized empty list-shape array for a query with no expanded lists.
The shared C03 validation and version-2 fingerprint rules in implementation-spec
section6 apply unchanged; the generated host never reconstructs list arity from
the final SQL occurrences.

### 5.4 Explicit values and original binding boundaries

Fixed SQL using Param<T> or a fixed/finite-arity ListParam<T> is a compiled route.
An opaque ParameterValues input does not make its SQL structure dynamic. Preserve
the original Param/ListParam handles and ParameterValues expressions as runtime
data, evaluate each original expression exactly once at its original source
position, and retain the immutable values object. In particular, preserve the
original With/Add/WithList/AddList/Build execution and its capture callbacks; the
compiler never interprets them or calls Capture again when reading their cells.

For each accepted BindingBoundaryPlan, emit a private typed binding helper and
readonly result carrying its tokens. Its inputs are the retained source handles,
values, already captured tokens and original profile input in original evaluation
order. All receiver/argument expressions and target conversions finish before
the helper body begins. Preserve the source API's null/default behavior: the
optional null explicitValues of RenderAndBind means its original empty explicit
values input; Bind(values) does not gain that optional-null behavior.

The helper executes the following fixed sequence at the source Bind boundary:

1. Perform the original public-argument/profile checks and select the already
   generated variant/profile template. No SQL is rendered at runtime.
2. In the selected template's ListParameters order, call
   values.ValidateCapturedList(originalListHandle, listShape) for each explicit
   list. This includes Count=0 and lists removed by SQL lowering. A zero-length
   shape requires a present, correctly typed frozen empty list. Already captured
   lists retain their original capture/shape validation; no second enumeration
   or copy is introduced.
3. In physical occurrence order, obtain each required explicit scalar or element
   token on its first use with GetCaptured or GetCapturedElement. Map the original
   handle's actual Id to the compiler's ResultTokenOrdinal; never use the
   template's normalized SlotId for the source lookup. Existing direct captures
   enter through their original tokens. Cache these results only in the helper's
   typed locals/readonly result, with no per-call remapping dictionary.
4. At every occurrence, immediately call ParameterCapture.Validate(in token,
   occurrence), retaining the ordinary Bind failure order. Repeated physical
   uses reuse the same token but keep their individual Constraint metadata. A
   direct window-offset Param can require NonNegativeInt64 while an ordinary
   occurrence of that same Param has None. Arithmetic offset expressions leave
   their child parameters unconstrained and their result validation to the database.
5. Return the frozen typed result only after all checks succeed. If an explicit
   boundary has no token results, set its private readonly
   BindingValidated_<BoundaryId> marker only here. The generated pure argument
   validator rejects default/unvalidated Args with BIND-001. An ordinary
   zero-parameter query without an explicit Bind needs no marker.

Token extraction is at the original binding boundary, not at query construction
or a convenient later execution point. For
RenderAndBind(query, profile, values).ToListAsync(sessionExpression, tokenExpression),
the complete binding helper runs before either later terminal expression. If
binding fails, those expressions do not run. If the bound invocation is kept in
a local before a later statement, the helper stays at that definition. Only
binding that originally occurred inside a terminal stays after its existing
session/disposed/pre-cancellation checks; the required pure validator runs before
writer/mapper preparation. Streaming retains both an earlier explicit Bind and
its separate lazy first-MoveNext admission boundary.

The compiler can remove a BoundCommand/BoundMutation object only within a complete
proved single-use region. InvocationOriginId denotes the original Bind result;
all aliases and terminal uses must belong to that proof. Escape, external
inspection, possible multiple consumption, an unknown alias or an unproved region
is ORMPC003: Auto keeps the original runtime path and ownership, while Require
reports the defined error. It is forbidden to replace repeated uses of one bound
invocation with fresh CompiledQuery/CompiledCommand calls. Independent Bind calls
on one reusable immutable template remain independent invocations. The private
typed result and marker are compiler infrastructure, not a publicly copyable
replacement for the source single-use command.

Source dictionary lookup is confined to reading explicit ParameterValues through
the fixed public token APIs. After that boundary, generated Args and factories
use direct typed fields. There is no alternate runtime binder/remapping protocol,
AST, renderer, parameter-name discovery, layout reconstruction or value getter.
These added protocol cases are required implementation fixtures; the earlier
bounded Native AOT prototype does not establish that they have already passed.

## 6. Profiles, variants, dynamic queries and diagnostics

Build configuration declares each profile with exact family, min/max version,
placeholder policy and settings, using the existing profile validation. A compiled
site contains a finite table of those rendered profiles. Runtime session profile
matching is mandatory before admission. An absent/mismatched profile fails; it
cannot silently rerender the SQL. Query semantics and physical layouts are checked
independently for PostgreSQL, SQLite, MySQL and MariaDB.

| Classification | Required behavior |
| --- | --- |
| Fixed structure, runtime scalar/JSON/array data | Compile once per declared profile; preserve typed per-call capture |
| Explicit bounded structural selection | Generate a finite decision tree and templates; evaluate selector once, then only the selected branch's values |
| Variable collection bound as one SQL array/JSON parameter | Fixed structure if the operation/profile supports that declared parameter semantics |
| Expanded IN/VALUES list with unbounded runtime arity | RuntimeDynamic unless caller supplies an explicit finite arity set; no unbounded template cache or automatic conversion to a semantically different array operation |
| Escaped/mutable query or runtime table/column/name selection | RuntimeDynamic with precise reason; never pretend it was compiled |
| Known SQL operation without a registered compiler binding | Error; coverage defect, not dynamic fallback |
| Known fixed operation rejected by a declared profile | Error with exact profile/capability reason; moving the same invalid structure to runtime is not a successful fallback |
| Explicit runtime opt-out | RuntimeExplicit with source reason in the manifest |

Variant limits are structural safety policies, not measured performance thresholds.
`KordaOrmMaxVariants` defaults to 32 per site (allowed integer range 1..1024).
`KordaOrmMaxSqlBytes` defaults to 4,194,304 UTF-8 bytes per site across all declared
profiles/variants (allowed range 1..67,108,864). Deduplicate identical alternatives
of an individual selector first, then compute a checked product upper bound before
materializing combinations. A bound over the limit is diagnosed without building
the Cartesian product. Enumerated reachable variants are additionally deduplicated
only when semantic root, capture/phi mapping, result/profile and control
obligations agree. SQL text/templates may be shared separately: ReadA and ReadB
branches with the same SQL retain different evaluations unless explicit typed phi
assignments preserve them. The
diagnostic identifies responsible selectors and the configured limit. Raising a
limit is an explicit consumer configuration, never automatic. Parameter NULL does
not automatically create another SQL variant; ordinary
SQL NULL semantics and explicit null-safe operations are preserved. There is no
inheritance of EF's three-nullable-parameter pre-generation cap.

The finite C# subset is fixed:

1. An outer query-valued conditional or switch expression has closed static query
   branches. Evaluate the selector once, preserve selected-branch captures, and
   dispatch to that branch's generated endpoint. Original terminal arguments run
   after the selected query's capture/guard steps.
2. A source-local build region has one entry and one terminal, a query local's
   initial definition and only registered immutable Fluent rebindings, with finite
   if/switch branches. Roslyn control/data-flow analysis proves that the local does
   not escape and has no ref alias. Loops, goto, exception regions, arbitrary
   query-returning callbacks and unknown mutations are outside this initial region.
3. Convert the accepted region to static single-assignment definitions and bounded
   merge alternatives. Runtime emission keeps value/capture/guard statements and
   selectors at their original positions, replacing only query construction with
   typed local capture tokens. Unselected branches evaluate no values. A final
   branch dispatch uses tokens that are definitely initialized on that path.
4. Repeated Where/OrderBy/Limit replacement follows the shared SQL semantics, but
   values captured by an overwritten clause still execute in source order. Their
   SQL may be unused; their observable exceptions/snapshot actions cannot disappear.
5. Runtime-valued scalar conditionals remain ordinary C# value expressions and do
   not create structural variants. Unknown structural loops/lists retain the
   explicit runtime route; no arbitrary partial evaluator is added.

`KordaOrmPrecompileMode` accepts exactly `Auto`, `Require` or `Off` (default Auto).
Require rejects every uncompiled candidate unless a source opt-out with a reason
is present. Auto records every candidate and distinguishes deliberate dynamic
structure from unsupported compiler constructs. Off leaves sources unchanged and
does not claim compilation. Internal compiler failures, stale outputs, signature
mismatch, shared-semantics version mismatch and missing supported-operation
bindings fail the build in every enabled mode.

Source policy uses these Contracts declarations:

```csharp
public enum SqlPrecompilePolicy { Auto, Require, Off }

[AttributeUsage(AttributeTargets.Assembly | AttributeTargets.Class |
    AttributeTargets.Struct | AttributeTargets.Method,
    AllowMultiple = false, Inherited = false)]
public sealed class SqlPrecompileAttribute : Attribute
{
    public SqlPrecompileAttribute(SqlPrecompilePolicy policy);
    public SqlPrecompilePolicy Policy { get; }
    public string? Reason { get; init; }
    public string[]? ProfileNames { get; init; }
}
```

Build Off disables rewriting regardless of attributes. Build Require remains
Require except for an explicit nearest-scope Off with a nonempty reason. Build
Auto uses the nearest method/type/assembly policy, then Auto. An Off attribute
without a reason is invalid. The manifest preserves that reason and source span;
it cannot count as a precompiled site.

### Exact consumer profile configuration

`KordaOrmProfilesFile` names a project-relative UTF-8 JSON file. If omitted, the
host uses `korda-orm.profiles.json` when present. Otherwise it may infer the single
content-equal profile declared by verified schema snapshots, naming it `schema`.
If active query sites have no unambiguous profile, report ORMPC006 with the file
format below; do not infer a database family from variable names or installed
drivers. A project with no enabled candidate sites needs no profile configuration.

Schema inference is a fixed conversion, not an interval guessed by the frontend.
Require all participating verified SchemaProfile records to agree by content
(Id, Family, ServerVersion and complete Settings, with settings compared by
Ordinal key/value content). For the sole profile, parse ServerVersion's leading
invariant numeric token as major.minor or major.minor.patch, normalizing an omitted
patch to zero. Only a suffix separated from that token by `-` or an ASCII space
is permitted; an arbitrary leading product name or other spelling fails ORMPC006
and asks for an explicit profiles file. Components must fit nonnegative Int32.
Require that concrete server version to lie inside the family's canonical interval:

| Family | Inferred MinimumVersion | Inferred MaximumExclusive | Placeholders |
| --- | --- | --- | --- |
| PostgreSql | 18.0.0 | 19.0.0 | Numbered |
| Sqlite | 3.45.0 | 4.0.0 | Named |
| MySql | 8.4.0 | 8.5.0 | Named |
| MariaDb | 11.8.0 | 11.9.0 | Named |

Use that whole canonical interval so inference has the same identity as the
ordinary default runtime profile factory. Do not narrow it to one observed patch
or extend it to an unreviewed server series. Copy the complete schema Settings
map unchanged and validate it with the same pure rules, including
rules_version=0.3.0. Missing or incompatible settings fail ORMPC006; no business
profile factory is executed and no settings are guessed from a loaded provider.

```json
{
  "formatVersion": 1,
  "defaultProfiles": ["sqlite-main"],
  "profiles": [
    {
      "name": "sqlite-main",
      "family": "Sqlite",
      "minimumVersion": "3.45.0",
      "maximumExclusive": "4.0.0",
      "placeholders": "Named",
      "settings": {
        "rules_version": "0.3.0",
        "max_parameters": "32766",
        "json": "required",
        "returning": "required",
        "double_quoted_string_literals": "disallowed"
      }
    }
  ]
}
```

Only these fields are allowed. Names are nonempty and unique by Ordinal; each
default name must exist and occur once. Family is one of the four declared
DatabaseFamily spellings; placeholders are Numbered for PostgreSql and Named for
the other profiles. Version strings have three invariant nonnegative components,
with a nonempty interval inside that family's declared supported interval. Settings
are the complete immutable string/string map required by that profile, validated
by the **same** concrete pure rules; no connection string or executable expression
is accepted. Unknown/duplicate fields, invalid settings or names are ORMPC006.

The host constructs the metadata SqlProfile and attaches the matching static
rules by an explicit family switch in its own ProfileResolver. Compiler may
reference the four pure dialects; Rendering still references no concrete dialect.
No reflection-based profile loader or consumer business factory is invoked.

ProfileNames on the nearest enclosing method/type/assembly attribute selects an
explicit nonempty subset of configured names. If null, inherit the nearest
non-null selection, then defaultProfiles. Policy and profile selection are resolved
independently; Build Require still cannot be weakened by Auto. Empty/unknown/
duplicate selections fail ORMPC006. This lets one application have PostgreSQL-only
queries and SQLite-only queries without compiling each against every installed
provider. The selected profile identities are part of each SiteId manifest and
InputHash, and runtime session matching remains mandatory.

`defaultProfiles: []` is allowed only when every enabled active site has an
explicit inherited nonempty ProfileNames selection. A site that needs the empty
default fails ORMPC006; do not select the first profile or all installed profiles.
An explicit ProfileNames=[] remains invalid even if a nonempty default exists.

The ordinary project setup is a PackageReference to Korda.Orm.Precompile with the
accepted cohort version and PrivateAssets=all, optionally the ProfilesFile property
and Mode=Require. No custom command or CI step is needed. Include the configuration
file as an explicit compiler input and package sample asset; changing only it must
invalidate Csc and Native AOT through the compilation-state stamp.

### Diagnostic contract

Each diagnostic has the original logical file/span, site/operation where known,
actionable reason and no runtime value text. `Dynamic` severity means Info under
Auto with a RuntimeDynamic record, Error under Require. `Error` always fails an
enabled build. Explicit Off sites receive only their manifest entry.

| Code | Fixed meaning | Severity |
| --- | --- | --- |
| ORMPC001 | Missing/incompatible compiler, shared semantic assembly, catalog or protocol version | Error |
| ORMPC002 | Registered Korda API lacks exactly one matching MethodBinding | Error |
| ORMPC003 | Query escapes, aliases mutably, loops or has an unproved definition/use region | Dynamic |
| ORMPC004 | Structural identifier/type/profile input is not a compiler constant or verified metadata | Dynamic |
| ORMPC005 | Unsupported C# context/conversion/ref-like value or enclosing rewrite cannot preserve binding | Dynamic |
| ORMPC006 | Invalid policy/opt-out reason/limit/profile build configuration | Error |
| ORMPC007 | Missing, stale, ambiguous or contradictory generated schema/member metadata | Error |
| ORMPC008 | SQL semantic/type/scope/cardinality validation rejects the fixed query | Error |
| ORMPC009 | Declared profile lacks native or proved equivalent lowering | Error |
| ORMPC010 | Variant product or generated SQL byte policy exceeded | Dynamic |
| ORMPC011 | Runtime expanded-list/VALUES arity has no declared finite set | Dynamic |
| ORMPC012 | Runtime capture/snapshot/guard/initialization evaluation point cannot be preserved | Dynamic |
| ORMPC013 | Caller-information, quoted-expression or original source mapping cannot be preserved | Dynamic |
| ORMPC014 | Closed result mapping/registrar or generated writer contract is invalid | Error |
| ORMPC015 | Portable CLR identity is open, unsupported or inconsistent with its runtime counterpart | Error |
| ORMPC016 | Analysis requires unavailable third-party generated source or a cross-assembly fragment contract | Dynamic |
| ORMPC017 | Rewritten source introduces an error or changes an enclosing bound symbol/conversion | Error |
| ORMPC018 | Input/output path, checksum, ownership or stale-output validation fails | Error |
| ORMPC019 | Compiler process failed, emitted malformed results or was canceled | Error |
| ORMPC020 | Overlapping rewrite sites cannot form one verified complete region | Dynamic |
| ORMPC021 | Compile/runtime SQL/layout/result parity or catalog completeness defect | Error |
| ORMPC022 | Generated plan requests an undeclared profile or mismatched profile/layout identity | Error |
| ORMPC023 | Unsupported/generated-source provenance or source-map identity collision | Error |
| ORMPC024 | Duplicate schema ownership or physical/incremental output would coexist | Error |
| ORMPC025 | Internal compiler invariant failed; no valid plan was committed | Error |

Runtime invocation failures continue to use the existing KORM-BIND/TYPE/MAP/EXEC/
DIALECT vocabulary; a build diagnostic is not substituted for a driver exception.
Factory/profile mismatch before dispatch is KORM-EXEC-001. No diagnostic may label
an uncompiled site as Compiled. Production acceptance checks the manifest and the
exact configured opt-outs as well as diagnostics.

## 7. ORM-C08: build protocol and output ownership

### 7.1 Ordered local pipeline

The build package adds preparation targets; it does not replace `CoreCompile`,
run another C# compiler instead of the SDK compiler or change application files.
A full first application build is unnecessary: schema declarations are produced
before analysis without loading the application.
Every non-design-time inner build, including Off and Clean, first acquires the
build-lifetime root lease in section 7.4. A generation-commit lock alone cannot
protect the later Csc/native consumers of those files.

1. Import the package props/targets. Retain normal SDK reference resolution,
   generated global usings/assembly attributes and normal source generators.
   Use the selected SDK's `dotnet` host for the independent framework-dependent
   `net11.0` compiler process; no application executable ProjectReference is
   required by the installed package.
2. `KordaOrmPrepareSchemaInputs` runs **before
   `GenerateMSBuildEditorConfigFileShouldRun`**, with a defensive dependency from
   the main preparation target. It identifies enabled Korda schema AdditionalFiles
   and saves their original generation metadata. In a non-design-time enabled
   build, mark only the schema inputs assigned to physical generation with
   `KordaOrmGeneration=None`. Register the exact
   `CompilerVisibleItemMetadata` entry for that key. Do not suppress unrelated
   AdditionalFiles, attributed DTO generation or registrar rooting.
   For this enabled non-design-time build, set GeneratedMSBuildEditorConfigFile
   to `$(IntermediateOutputPath)KordaOrm/Korda.Orm.Precompile.GeneratedMSBuildEditorConfig.editorconfig`
   before the SDK ShouldRun target chooses/collects it. Preserve its original
   path as bookkeeping only. DesignTimeBuild and Off use the ordinary SDK path,
   preventing an IDE analysis with original schema options from overwriting the
   real build's staged None metadata. Preserve other analyzer-config inputs and
   fail ORMPC006 if the final effective schema metadata cannot be established.
3. `KordaOrmPrepareCompilation` has
   `BeforeTargets="_GenerateCompileDependencyCache;CoreCompile"` and explicit
   `DependsOnTargets` containing `KordaOrmPrepareSchemaInputs`,
   `FindReferenceAssembliesForReferences`, `GenerateGlobalUsings`,
   `GenerateAssemblyInfo` and `GenerateMSBuildEditorConfigFile`. The reference
   target itself depends on `ResolveReferences`. This obtains the exact
   `ReferencePathWithRefAssemblies` items that the final Csc consumes. Several
   `AfterTargets` entries do not ensure all prerequisites completed. The target
   executes once per build, before the SDK records compiler-input identities;
   the CoreCompile entry also covers invocations that omit the normal Compile
   chain. Its Off branch still updates the compilation-state stamp below.
4. Snapshot original Compile items, original schema-generation metadata, the
   actual references/options and analyzer configuration. The lightweight task
   writes the versioned request and starts the compiler host with
   `ProcessStartInfo.ArgumentList`, without a shell or arbitrary environment
   forwarding. MSBuild never loads Roslyn or the semantic assemblies itself.
5. The host validates schema snapshots and calls the existing neutral
   `SchemaSourceEmitter.Generate` against its one real `net11.0` SchemaModel.
   It uses the saved original generation options, not the staged `None` value.
   Add the resulting physical declarations to its analysis compilation before
   locating queries. This is the same emitter source used by normal generation;
   do not reference the analyzer's private linked model assembly.
6. Analyze/lower/render/emit/rewrite and rebind the resulting compilation. Verify
   the entire output manifest, checksums and source mappings. Only a successful
   complete result permits replacement of the approved Compile items with their
   intermediate copies and addition of schema/plan sources. All untouched Compile
   items and unrelated metadata remain intact. The final analyzer configuration
   must contain `KordaOrmGeneration=None` for exactly the physical schema inputs,
   preventing ORMGEN009 duplicates.
7. Before `_GenerateCompileDependencyCache` snapshots `@(Compile)`, apply the
   verified item map and write `$(IntermediateOutputPath)KordaOrmCompileState.cache`
   using write-only-when-different semantics. Its canonical contents are mode,
   successful InputHash (the literal `none` for Off), ordered final Compile-item
   identity/metadata hash, and schema-ownership mode (`physical` or `generator`).
   Add the stamp to `CustomAdditionalCompileInputs` and FileWrites. Off performs
   this lightweight state update with original sources and no host execution.
   Never touch unchanged generated sources solely to force compilation.
8. Ordinary Csc and the normal generators compile that input set. User DTO mapping
   and final-consumer registration run normally. The host does not run all
   third-party generators and then ask Csc to run them again. Query/type inputs
   available only from an unknown third-party generator receive an explicit
   missing-input diagnostic. Native AOT publishing subsequently follows the SDK's
   normal pipeline.
9. Register owned outputs in FileWrites, including retained previous generations
   as specified in section 7.4. Commit the complete generation as specified below;
   explicit Clean is the deletion boundary. Any host,
   analysis, emission or validation failure stops before CoreCompile can use a
   stale or partially generated result.

The early metadata step is required. The SDK's
`GenerateMSBuildEditorConfigFile` first runs its `ShouldRun` and `Core` dependency
targets, and the `Core` target snapshots item metadata. Attaching only a
`BeforeTargets="GenerateMSBuildEditorConfigFile"` action can already be too late.
Changing AdditionalFiles metadata just before Csc does not retroactively change
its generated analyzer-config file. If required compiler-visible metadata cannot
be supplied, fail the enabled build with the protocol diagnostic; do not proceed
with duplicate schema generation.

The compiler-input cache boundary is also mandatory. In the pinned SDK the
Compile chain runs `_GenerateCompileInputs`, BeforeCompile and then
`_GenerateCompileDependencyCache` before CoreCompile. The cache hashes the Compile
item identities and writes `CoreCompileInputs.cache`; CoreCompile consumes that
file and `CustomAdditionalCompileInputs` in its incremental Inputs. Replacing
Compile only immediately before CoreCompile can leave that earlier cache describing
the original files. A cached generated file can then be older than the last
ordinary output, so a successful host cache hit may incorrectly skip both Csc and
Native AOT. Same-directory Auto-to-Off-to-Auto and Require-to-Off-to-Require builds
must run the correct code without Clean, including when the restored generated
files retain their original write times. Verify actual behavior and Csc inputs,
not just a successful publish command or host invocation.

For `DesignTimeBuild=true`, keep the IDE's Compile items and AdditionalFiles
metadata unchanged. The host may run analysis using **in-memory** schema trees
from the same emitter; it neither writes replacement files nor disables normal
schema generation. It does not require native publishing or recursively open the
same project through MSBuildWorkspace. `Off` performs no rewriting and makes no
precompilation claim. Neither host nor generator opens a database.
Design-time host request/diagnostic files use an invocation-specific temporary
directory and cannot update the normal current-generation manifest, state stamp,
owned inventory or staged analyzer-config file.

### 7.2 Input manifest

ContractVersion and every ORM-C01–C08 compatibility value are exactly `0.3.0`;
protocol format version remains the separate integer 1. Do not accept an abbreviated
`0.3` string or infer compatibility from a prefix.

`schemaVersion=1` fixes the following input groups. The request, result and
diagnostic transport records and their serializer live in
`src/Orm/Precompile.Build/Protocol/`. Foundation scaffolds their declarations;
Build implements serialization and validation, and the Compiler project
source-links that exact directory. These records use only the BCL and JSON
primitives, with no Roslyn, SQL model or renderer dependency. The Roslyn-bearing
ORM-C07 models remain in `src/Orm/Compiler/Model/` and are never source-linked into
the task; the task has no project/assembly reference to Compiler. Do not create
independently maintained JSON readers or divergent defaults.

| Group | Required fields/facts |
| --- | --- |
| Project and tool | Project logical identity and local directory, configuration, TFM, RID, output kind, assembly name, selected SDK/compiler/tool versions and hashes, protocol/catalog versions, mode and variant/byte limits |
| C# binding | Language version, ordered defines, nullable/unsafe/checked/optimization options, global namespace/usings inputs, path map and SourceLink/source-document mapping inputs |
| Original sources | Ordered Compile item full/logical paths, encoding, content checksum and relevant metadata; generated Korda replacement files are excluded from this original set |
| Compiler references | Exact `ReferencePathWithRefAssemblies` paths, assembly identities, aliases, EmbedInteropTypes and content hashes; retain the implementation-path mapping where available |
| Executed semantic implementations | The private pure Korda implementation DLL paths, assembly/contract identities and content hashes; compare against the application's selected matching runtime implementations, not its reference-DLL bytes |
| Generators and schema | Analyzer configuration, AdditionalFiles paths/hashes, original and staged schema metadata, validated schema fingerprints, and source-emitter version; normal mapper/registrar generation remains a final-Csc stage |
| SQL profiles | Explicit family/version/settings and placeholder policies for every requested profile, plus the shared semantic/render/adapter versions |
| Output ownership | Fully normalized intermediate root, private per-project InvocationId, request-specific result-manifest path, expected input hash and the previous owned-output inventory |

Compiler reference assemblies and executable semantic implementations are
separate identities in this protocol. A `.ref.dll` is metadata input, not a file
the host may execute, and its hash/MVID need not equal the implementation DLL's.
Use resolved runtime/copy-local assets or the reviewed project-reference mapping
to locate the application implementation. Compare that file with the host's
matching pure implementation; fail a mixed-version or unknown-mapping input.
Preserve the reference hash independently so compiler binding matches final Csc.

The host reads application/reference metadata through Roslyn only; it does not
load an application assembly or a provider. Its exact pure implementation allowlist
is the fixed project dependency closure. A source-defined CLR carrier is represented
by ClrTypeIdentity, not runtime reflection or a guessed Type.

Paths for local I/O are separate from mapped logical paths used in SiteId and
emitted public names. No connection strings, request values, secrets or environment
dump belong in the manifest. Canonicalize and hash actual inputs; version text
alone is insufficient. Before applying output, check that its expected request
hash still matches the captured source/reference inputs. A concurrent source edit
must not silently apply stale rewrites.

### 7.3 Output manifest and invalidation

`schemaVersion=1` contains Outcome (`Completed`, `Rejected`, `Cancelled`, `Failed`),
InputHash, generated files (owned relative path, kind,
original logical source where applicable, checksum), original-to-replacement
Compile mappings, per-source coverage hashes, per-site classification/diagnostics/
binding IDs/profile/variant/template IDs, analyzed-schema inventory, tool versions and the obsolete owned
files superseded by the result. It contains no runtime request values. Paths must
remain within the configured intermediate root, without traversal, symlink escape,
case-normalization collisions or overwrite of user files.

Each analyzed-schema entry has defining assembly identity, reference-DLL hash
(`source` for same-project physical declarations), SchemaId, canonical schema hash,
and member-map hash. Source schemas also carry their original AdditionalFile
identity. The input already hashes source/schema/reference bytes; this inventory
records the deterministic resolved facts and cross-assembly ownership used by the
frontend, without requiring MSBuild to load Roslyn or decode assembly attributes.

Use canonical ordered data and SHA-256 over file contents/options for InputHash.
InvocationId, request/temporary result paths and cleanup-only retained inventory
are excluded from that semantic hash; they must not turn a no-op into a miss.
A source edit/rename/delete, schema/catalog/profile change, reference/alias/hash
change, option change, tool upgrade, missing output or checksum mismatch invalidates
the affected result. Preserve byte-identical outputs and write times for an
unchanged successful input. Generated site names use stable site hashes; SQL
TemplateId does not depend on source paths. Never key SQL identity by process-local
SlotId/RelationId or a random temporary directory.

Generate into a temporary sibling beneath the intermediate root. Validate all
files and the rewritten compilation, then rename the complete directory to an
immutable generation directory identified by InputHash. Atomically replace the
small current-generation manifest only after the directory is complete. The task
applies its **request-specific validated manifest**, not an arbitrary current
manifest that another invocation may have replaced. A failed generation never
makes the old successful output eligible for the current failed input.

Separate configurations/TFMs/RIDs have separate intermediate, output and publish
roots for concurrent builds. A conflicting invocation on the same intermediate
root fails closed under section 7.4; do not promise concurrent SDK writes are safe
because a generated-directory rename is atomic. Cancellation removes only the
current invocation's temporary files. Keep previous immutable generations after a
successful handoff. Explicit Clean removes only files proven owned by validated
manifests while holding the exclusive root lease. Local packaging fixtures exercise spaces and
Unicode paths, aliases, SourceLink/path maps, fresh/no-op/edited/failed builds,
concurrent outputs and repeated Native AOT publishing without manual generation.
State-stamp contents/write time stay unchanged on a true no-op build. Policy
switches update it before the SDK cache decision even if no SQL bytes change;
restoring a previously cached generation cannot leave the previous mode's binary
eligible for reuse.

### 7.4 Build-lifetime ownership and cleanup

`KordaOrmAcquireBuildLease` runs before PrepareForBuild, BeforeClean, CoreClean and
CoreCompile, and is an explicit dependency of all Korda output-mutating targets.
Skip cross-targeting outer builds and DesignTimeBuild; an inner build owns its
fully normalized IntermediateOutputPath. Create one private InvocationId for that
project build instance and reuse it across its Build/Publish/Clean stages. It is
process coordination state, not a template identity or InputHash component.

The lightweight task must run in the selected dotnet MSBuild node, not a separate
TaskHost process. It requires IBuildEngine4. Its cache key is a versioned tuple of
normalized MSBuildProjectFullPath, intermediate root and InvocationId. First
retrieve that key with RegisteredTaskObjectLifetime.Build. If absent, open
`$(IntermediateOutputPath)KordaOrm.Build.lock` with FileMode.OpenOrCreate,
FileAccess.ReadWrite and FileShare.None, wrap it in an idempotent IDisposable
lease, and register it for Build lifetime with allowEarlyCollection:false.
Immediately re-read the key: registration does not replace an existing value and
does not dispose a losing object, so dispose a newly created unretained lease.
Only the exact same invocation may reuse an already registered lease. An open
conflict, invalid root or ownership mismatch fails with
ORMPC018 before Korda modifies shared outputs; report that the competing build
needs a distinct IntermediateOutputPath/output/publish root. Do not wait, steal
an existing lease, or identify ownership solely by process ID.
An unavailable IBuildEngine4/in-process lifetime contract is ORMPC001.

Do not unregister/dispose this lease at the end of the generation task or at
AfterBuild: Publish may still consume the outputs. The pinned MSBuild API and
implementation dispose Build-lifetime objects during node cleanup after pending
build submissions complete. The same build's different projects can share an
in-process registry, and different processes do not share it, hence both the
project/invocation key and the OS file handle are required. The lease protects the
cooperating ordinary SDK build/publish stages; it does not make arbitrary external
writers, manual directory deletion or abandoned child processes transactional.
Failure/cancellation retains it until MSBuild finishes its normal cleanup.

The lock file is a persistent coordination file, excluded from FileWrites and
tool cleanup. Never unlink it while a handle can be live: on Unix that can create
a second independently lockable inode at the same path. Clean validates and deletes
only owned generation/config/stamp files, leaving this file and the intermediate
root intact. A process ending closes its OS handle; no stale-file deletion or
PID-based lock recovery is needed.

Keep `$(IntermediateOutputPath)KordaOrm/retained-generations.json` as a validated
retained-generation inventory containing each generation ID,
its manifest path/checksum and owned file list. Normal success updates that
inventory atomically and retains old generations. Add
`KordaOrmTrackRetainedOutputs` before `_CleanGetCurrentAndPriorFileWrites`; while
holding the same lease, it adds every validated retained output to current
FileWrites, including the inventory/current manifests, existing private config and
state stamp, and including in Off mode. The SDK's IncrementalClean deletes prior
FileWrites absent from the current set, so omitting this step would silently prune
the supposedly retained cache. Explicit Clean acquires the lease, validates all
inventory paths/ownership, then removes those generations. It cannot enumerate
and delete arbitrary neighboring files. A missing/corrupt immutable generation
is ineligible for compilation; regeneration may quarantine that proven-owned
directory under the exclusive lease before publishing a complete replacement,
and the quarantine is deleted only by explicit Clean.

Source inspection and a no-SDK-import/no-restore MSBuild probe verified that the
registered lease remains held in later Compile and Publish targets, can be reused
by its same invocation, and is disposed once at build completion. That probe is
not evidence that every multi-project, canceled build or custom output layout has
passed; the Build packet's concurrency/cleanup fixtures are mandatory acceptance.

### 7.5 Exact private host process protocol

The package task uses the selected SDK's absolute dotnet-host path as
ProcessStartInfo.FileName, UseShellExecute=false, and this exact ArgumentList:

```text
<absolute package path>/tools/net11.0/any/Korda.Orm.Compiler.dll
--request
<absolute invocation request JSON path>
--result
<absolute invocation result JSON path>
```

Both flags occur exactly once and are followed by one absolute path. Unknown,
duplicate or missing flags/values fail before analysis; there are no positional
query strings, inherited command fragments or alternate profile flags. The
request's declared result path must equal the normalized --result path and be
inside its validated owned intermediate root. Inputs/profiles/mode all come from
the versioned request. The adjacent runtimeconfig/deps files describe the private
net11.0 host closure; the application is not its startup assembly. Arguments use
ArgumentList entries, never shell escaping or joined command text.

| Exit code | Required process/result meaning |
| --- | --- |
| 0 | Outcome=Completed, exact request InputHash, no Error diagnostics and a fully validated eligible output set, or the declared analysis-only result for DesignTimeBuild |
| 1 | Outcome=Rejected with one or more source/configuration diagnostics of Error severity; no output is eligible for application |
| 2 | Host/protocol/I/O/internal failure; Outcome=Failed when a trusted result path and request identity are available, otherwise bounded stderr only |
| 64 | Invalid command-line shape before a valid request can be established; bounded ORMPC019 stderr, no result write |
| 130 | Cooperative cancellation; Outcome=Cancelled with ORMPC019 when the request/result ownership was established; no eligible output |

The task parses a complete trusted result even for exit 1, reports its original
diagnostic codes/spans, and fails the build without replacing Compile items.
Known schema/query/configuration rejection is not relabeled as a process crash.
For exit 2, preserve a valid specific diagnostic (including ORMPC025 for a caught
internal invariant) or report ORMPC019 when no trustworthy result exists. Unknown
exit codes, an exit/Outcome mismatch, malformed/missing output or a zero exit with
Error diagnostics are ORMPC019. A stale/mismatched InputHash is ORMPC018. Partial
JSON is never a result; the host writes its complete response atomically.

Redirect stdin/stdout/stderr. Diagnostics and generated-file inventory come from
the result manifest, not parsed log lines. Continuously drain both output streams,
retaining at most 1 MiB per stream for bounded failure context; do not stop reading
when that retention limit is reached. Normal log content has no source runtime
values, environment dump or connection information.

The task implements ICancelableTask. Its one stdin control message is the UTF-8
ASCII line `cancel\n`; the host's control reader cancels its linked token and
checks it between schema, binding, lowering, rendering, emission and I/O phases.
EOF alone does not imply cancellation. On cancellation, send the line once, allow
five seconds for cooperative exit, then terminate only the owned process tree if
it is still running. Cancellation observed by the task before applying output
always fails the invocation, even if the child races to exit 0. Remove only that
invocation's temporary files; hold the root lease until normal MSBuild teardown.
No signal, process-name search or environment-based protocol is substituted.

## 8. Acceptance and implementation ownership

The added task chain is ORM-LANGUAGE-EXPANSION, ORM-PRECOMPILE-COVERAGE,
ORM-PRECOMPILE-FRONTEND, ORM-PRECOMPILE-EMIT, ORM-PRECOMPILE-BUILD and
ORM-PRECOMPILE-VERIFY. All may start against Foundation's exact shared declarations;
their real acceptance edges are recorded separately in the Plan graph. Providers,
runtime execution and existing mapping generation retain their independently
startable tasks.

Required acceptance includes complete catalog classification, supported-operation
binding closure, compile/runtime SQL/layout/result parity across four profiles,
Native AOT real database results, source-order/exception/cancellation fixtures,
AST/render/layout fault injection, correct dynamic manifests, incremental/cache/
package behavior and controlled costs. New SQL families include source-linked
renderer extensions and positive/negative profile cases; an unsupported cell must
identify the actual source/profile/license restriction rather than be a generic
permission to defer the family.

Do not claim all C# contexts, all operating systems or complete jOOQ behavior were
executed by the bounded Linux prototype. Future product acceptance runs the full
public APIs and archived NuGet consumers. Document CI validates these specifications
and their graph; it does not run product/native/database benchmarks.
