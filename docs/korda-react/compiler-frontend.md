# Roslyn frontend and semantic adaptation

Status: proposed design, round-two candidate version 0.2.0; contract JS-C02. The canonical IR schema,
pass constraints and persistence rules are owned by
[compiler-ir.md](compiler-ir.md), contract JS-C03. This document defines how
correctly bound C# reaches that schema. Source identifiers DS-01 through DS-14,
DS-19 through DS-25 refer to [dotnet-sources.md](dotnet-sources.md).

## Decision

Use a hybrid source pipeline as the selected round-two main route. Public Roslyn
5.12.0 APIs bind source, run diagnostics and capture source-only semantic plans.
Official `CSharpCompilation.Emit` supplies executable synthesis for constructors,
records, unions, closures, iterators and async bodies. JS-STATIC-IL-IMPORT decodes
and verifies those real bodies before converting them to the canonical owned
region IR. The ordinary backend emits JavaScript; no runtime IL interpreter or
CLR is introduced into ordinary output.

Source plans must survive Emit when IL alone would erase an observable target
contract: native argument presence, native property/React plans, attributes and
custom modifiers, source-generator provenance and original debug origins. Public
IOperation remains the authority for those facts and for targeted direct imports
or analyses. It is not a second mandatory reimplementation of every C# synthesis
algorithm. Binary-only managed packages reuse the static importer after exact
symbol/library/host closure admission.

The original twenty-method public-operation prototype and its 6,225 numerical
cases remain separately attributed SV-02/03 evidence. The broader generated
records, generic dispatch, closure, ref, iterator and async evidence follows the
hybrid Emit/static-import route recorded in
[language-implementation.md](language-implementation.md) and
[language-validation-round2.md](language-validation-round2.md). R2-L16 now independently materializes, verifies and executes the public canonical
region IR for its stated loop/ref/filter/finally/async corpus. Complete IL/canonical
verification and the remaining dynamic behavior remain acceptance gates; the
broader typed experimental CFG is not automatically canonical evidence.

## Candidate comparison

| Candidate | What it contributes | Cost or fidelity risk | Decision and acceptance trigger |
| --- | --- | --- | --- |
| Public Roslyn semantic API + owned IR | Stable binding surface, source diagnostics, exact chosen symbols, analyzer/generator ecosystem, source origins | The operation projection is not the complete executable compiler; independent full pattern/collection/async synthesis would duplicate Roslyn and needs explicit justification | Selected binding/source-plan boundary and targeted direct-import route; preserve pre-Emit facts and fail when a required plan cannot be retained |
| Roslyn internal BoundTree + new backend inside a source fork | Rich decision DAG, existing lowering inputs and compiler internals | Private APIs, pervasive CLR assumptions, coordinated upstream merges and larger dependency surface | Source reference and narrowly isolated port source; not the default dependency. Escalate a concrete public-API gap with a minimal reproducer before expanding the source fork boundary |
| Lower Roslyn all the way to IL, then translate IL | Normalized executable instructions and binary-only package support | Loses convenient source-level Props/interop shape, introduces CLR metadata/verification/stack analysis and reflection/exception model work; does not remove runtime fidelity work | Selected executable-body route after Roslyn source binding/Emit, owned by JS-STATIC-IL-IMPORT; also shared by binary admission and JS-PORTABLE-IL. Same canonical BoundModule, exact closure, source sidecars and loader scope; round-two PE evidence remains bounded |
| Expression trees as the whole compiler frontend | Familiar typed expressions and mature visitor patterns | C# expression trees are an explicitly restricted language projection; arbitrary method bodies, ref/async/iterator/unsafe/statement constructs are not represented by lambda conversion | Use as a supported library representation/provider API, not as the language frontend |
| Syntax-only transpilation | Small parser-to-output prototype | Cannot reliably redo overload resolution, implicit conversions, checked operators, extension selection or escape rules | Rejected as a product architecture. Syntax is supplementary provenance and annotation input after semantic binding |
| EF Core / Razor / Native AOT as a ready-made JS compiler | Mature staging, diagnostics, source mapping, reachability and metadata techniques | Their targets and runtime contracts are SQL, generated C#, or native machine code | Reuse the specific algorithms in DS-19 through DS-25; no claim that one of these is already a C# JavaScript backend |

An unresolved public operation is investigated with the bound source and upstream
tests. The fallback sequence is: recover the necessary public symbol/semantic
information; add a documented syntax-plus-semantic adapter; port the narrow
algorithm into an isolated frontend component; only then consider a versioned
internal bridge. This is a maintenance rule, not an excuse to abandon a stable
language feature. C# 15 union synthesis demonstrates why the official Emit route is valuable: the
public projection can be incomplete while the same compiler emits the real body.
A targeted direct-import recipe requires its own parity evidence and is optional
when the selected Emit/static-import route preserves the required semantics.

## Build input and phases

The build integration supplies the same resolved compilation inputs used by the
managed project: source texts/checksums, exact reference assemblies, parse options,
compilation options, conditional symbols, generated source files, additional files,
analyzer configuration and generator outputs. Source generators execute once in
the ordinary managed build/generator host. Generated C# then enters the same
semantic pipeline; the JS compiler cannot skip generators or run an untracked
second copy with different options.

| Phase | Input and output | Required invariant |
| --- | --- | --- |
| Resolve | Project/build evaluation -> `FrontendRequest` | Paths are canonical, reference identities/hashes and generator inputs are recorded; no ambient framework probing after the build snapshot |
| Bind | `CSharpCompilation` with C# 15 -> diagnostics + semantic models | Any Roslyn error stops emission; warning policy follows the project. Nullable/escape diagnostics retain original code and source span |
| Declare | Bound namespaces/types/members -> symbol index, type/member recipes | Include implicit constructors, accessors, record/union members, delegate members and extension containers; no assumption that every symbol has syntax |
| Preserve and import | Bound source plans + emitted PE/PDB -> decoded verified IL -> canonical `BoundModule` | Native presence and original origins remain sidecars; exact calls, substitutions, locations, arithmetic and EH survive import |
| Validate | `BoundModule` + profile/library manifest -> validated module | Every reachable member resolves; every operation and synthesized recipe is handled; open gaps produce deterministic diagnostics |
| Lower | Validated semantic module -> normalized `BoundModule` with lowered capability set | JS-C03 owns the single IR schema and pass order; residual high-level constructs cannot reach JS AST emission |
| Persist | Public shape + semantic body hashes + dependencies -> semantic module/cache entry | The format is versioned and independent of Roslyn object layout |

Dependency gathering includes resolved method/type references, conversion
operators, pattern protocol members, selected collection builders, generic
constraints, synthesized members, static-initialization triggers, reflection
requirements and source-generator outputs. A text-only file hash is insufficient
for invalidating overload-dependent clients.

## API seam and ownership

The complete frontend/IL service declarations in
[public-contracts-core.md](public-contracts-core.md) are authoritative. They use
FrontendRequest, CompilationSettings, SourceInput, ReferenceInput, FrontendResult,
StaticIlRequest and IStaticIlVerifier; this document does not maintain a second
partial interface snippet. The pure assembly is Korda.JavaScript.Contracts,
with domain namespaces and one owner for each declaration file.

`FrontendRequest` carries source/reference/build snapshots, not a Roslyn
`Compilation`. `BoundModule` carries `ModuleIdentity`, type and method definitions,
origin table and semantic dependencies. `TypeId` and `MethodId` are interned IDs
inside a module; a cross-module reference combines assembly identity with the
canonical symbol key. Nullable annotations and tuple names remain available for
public declaration generation even where they do not change the execution type.
Every expression retains type, value category, checked/unchecked arithmetic,
effects and source origin as required by JS-C03.

Canonical symbol keys must include containing type/namespace, metadata name,
generic arity, parameter and return types where necessary, ref kinds, calling
convention/function-pointer signature, explicit interface implementation identity
and type-parameter owner/ordinal. A display string alone is not an identity.
Stable managed symbol identity uses the full assembly identity, declared module/
load scope and canonical signature. Referenced content hashes are separate
artifact-revision and validation facts; a private implementation edit must not
rename all types or methods. If two conflicting binaries claim the same full
identity in one scope, resolution must choose the declared reference or diagnose
the conflict, not silently invent a new managed type identity from their hashes.

Pre-Emit source plans cannot borrow these module-local imported IDs. C02 uses
SourceTypeReference/SourceMethodReference with full stable symbolic ownership;
SourceSemanticPlans owns ModuleIdentity, source files and its origin table. The
importer records an explicit SourceTypeImport mapping and SourcePlanConsumption
against a real PlanOwner/node. Omitted default arguments have a null source ordinal;
expanded params items may share a parameter ordinal. Durable attributed carriers
bind exact call occurrences to emitted uses. PDB positions supply debug origins,
not heuristic matching for erased argument-presence semantics.

Only `Frontend.Roslyn` stores `ISymbol`, `IOperation` or `SemanticModel`. Compiler
core, runtime contracts, linker and emitter cannot reference CodeAnalysis. Public
contracts do not expose an internal Roslyn BoundNode. Ports may refer to the
upstream algorithm in comments/provenance records but operate on owned data.

## Body entry points and semantic recovery

Request operations at supported executable roots: method body, constructor body,
field/property initializer and relevant synthesized initialization context.
Inspect `IMethodBodyOperation`/`IConstructorBodyOperation` and their bodies before
creating CFG. Do not enumerate arbitrary syntax nodes and assume each maps to a
distinct operation. In the actual probe, `GetOperation` on a checked-expression
syntax node returned null; its returned value under the method body correctly
carried `IsChecked`. Losing the body context would silently erase overflow
semantics.

The structured region tree is authoritative for executable control flow. CFG is
derived analysis for data flow, definite assignments after binding, liveness,
spilling and validation; a separately mutated CFG and tree must not diverge.
Unstructured branches lower to explicit region exits or a localized dispatch
state machine where required, while ordinary loops remain ordinary JS control
flow. Async/iterator suspension is a node with explicit continuation and live
state, not an instruction to emit JS `await` blindly.

Use the exact selected methods and conversions from public operations and public
semantic information. Examples include `GetForEachStatementInfo`,
`GetAwaitExpressionInfo` and `GetDeconstructionInfo` (DS-02). Named-argument source
order is preserved separately from parameter positions. Default argument values,
caller information, interpolated-string handler selection, extension receiver
conversions, collection-expression construction arguments and spread enumerator
protocols are recorded after binding. The emitter never chooses an overload.

Dynamic operations retain C# binder payloads: operation kind, context type,
member name, argument names/ref kinds, compile-time type flags, checked mode and
generic arguments. They do not become raw `receiver[name](...args)` unless the
source explicitly selected native JavaScript interop.

### Public projection gaps have an explicit adapter

The pinned `CSharpOperationFactory` projects several valid unsafe and compiler
extension constructs as `OperationKind.None`: stack allocation, pointer indexing
and indirection, TypedReference operations, and related internal forms. SV-07
actually compiled such input with public Roslyn 5.12.0 and observed typed child
operations beneath None; requesting the standalone `__arglist` syntax operation
returned null. These are real API projection limits, not proof that those C#
constructs are unsupported on JavaScript.

`SpecialOperationAdapter` has a closed, versioned syntax-kind whitelist and runs
only after Roslyn binding has succeeded. It combines the containing executable
operation, typed child operations, `SemanticModel.GetTypeInfo/GetSymbolInfo`,
converted type and the validated syntax form. It emits explicit stack-allocation,
pointer-location, TypedReference(location, type) and typed vararg-pack nodes. For
an arglist invocation it starts from the containing invocation and argument list,
not the standalone keyword. Escape/lifetime, checked mode, side effects and
source origin are carried just as for ordinary operations.

Each whitelist case has a source pin and a public-API projection fixture. An
unknown None node produces the usual structured semantic-shape diagnostic;
the adapter never treats all None nodes as harmless syntax or emits their text.
This supplements the public frontend without importing Roslyn private BoundNode
types into the compiler core. A new projection change invalidates the adapter
version and its tests during package upgrades.

## Official synthesis and import obligations

Some correctly bound members have no ordinary source body. The main source route
uses official Roslyn Emit to obtain their actual executable bodies and metadata;
JS-STATIC-IL-IMPORT verifies and freezes those bodies into the same canonical IR.
The table records semantic obligations to preserve, not a requirement to reproduce
all those synthesis algorithms in a second frontend. JS-DECLARATIONS joins emitted
implicit members to stable source/metadata identities. JS-CLOSURES-DELEGATES,
JS-ASYNC and JS-ITERATORS consume actual synthesized state and implement the owned
runtime/lowering contracts. Any targeted SourceOperations recipe is versioned and
must separately pass the same oracle corpus; it never replaces an unknown body
with opaque JS text.

| Imported synthesized family | Required behavior and source | Acceptance examples |
| --- | --- | --- |
| Constructors and initializers | Base/this chain, instance/static field order, primary-constructor captures; DS-07 | Named arguments with side effects; field initializer calls and base construction; static initialization failure |
| Auto/field-backed properties and events | Correct backing field, accessors, init/required binding, multicast add/remove; language feature specs + Roslyn symbols | Setter ordering, field-target attributes, explicit event accessors, partial definitions |
| Record class/struct members | Equality contract, inherited fields, copy constructor, clone/with, PrintMembers/ToString, deconstruction and hash; DS-13 | Derived/base record equality, reference field shallow copy, mutable record struct copy |
| Anonymous types and tuples | Stable property order and identity family, generated equality/hash, value copying where required | Equivalent anonymous shapes, tuple-name erasure at runtime but preserved public annotations |
| C# 15 unions | Generated underlying Value storage, typed constructors/conversions, boxing and metadata; DS-14 | Value-type case boxing, default union state, null behavior, pattern extraction; no automatic native-union erasure |
| Closed hierarchies | Bound derivation restrictions and complete type-set metadata, versioned dependency on assembly shape | New case invalidates exhaustive consumers; imported assembly metadata round trip |
| Delegate and extension declarations | Invoke shape, method/target identity, static dispatch after bound receiver; extension blocks/indexers/operators | Closed-over value/reference receiver, optional arguments and compound operator location semantics |
| Top-level/entry methods | Bound entry symbol, asynchronous entry result propagation and host startup wrapper | Async failure becomes host entry failure without blocking a browser event loop |

The currently inspected public symbol interface does not justify inventing
`INamedTypeSymbol.IsUnion` or `IsClosed`. Recover these features through their
actual declaration syntax, bound members and emitted metadata markers, tested
against the pinned compiler. A future Roslyn API addition can simplify the adapter
after its compatibility tests pass.

## Specialized native objects and Props

Generic object construction is always represented first with C# argument,
constructor, initializer and side-effect order. A later interop specialization
recognizes approved native object/Props types and proves which managed behaviors
are intentionally absent under that type's contract. It can then emit a native
object literal or ordered temporary assignments.

The optimization must not allocate a normal managed instance and then copy all
its default-valued properties into JS. That would lose the distinction between an
omitted optional property and an explicitly initialized `undefined`. It also must
not reorder `key`, spread composition, children or callback expressions. The
specialized boundary schema and one public React authoring model belong to JS-C06
through JS-C08, not a second frontend mini-language.

## Diagnostics and fail-closed behavior

Use structured diagnostics with code, severity, primary origin, related origins,
exact symbol, profile and capability/task identifier. Required categories are
binding failure, unknown semantic shape, unimplemented reachable library member,
host capability mismatch, invalid import/export representation, metadata retention
ambiguity and incompatible module ABI. A frontend exception is a compiler bug;
it is never the intended user-facing response to an unsupported operation.

The bounded prototype's unknown ObjectCreation test currently throws `JS1001` and
does not write a generated module. That proves absence of silent fallback in that
probe; production acceptance additionally requires a normal nonzero CLI exit,
stable diagnostic, complete source span and no partial artifacts.

Compilation checks all bodies unless explicit project policy defines a separate
unreachable-code compilation boundary. Link-time dead-code removal is not an
excuse to accept malformed source or hide unexplained feature gaps. Host-only
modules can be excluded through declared target conditions at build evaluation;
the choice becomes part of the input snapshot.

## Caching and upgrade discipline

Cache keys include compiler/profile/schema versions, source and generated-source
checksums, parse/compilation options, reference/public-shape hashes, selected
library manifests, generator outputs and relevant interop declarations. Public
shape fingerprints include overload sets, constraints, extension members,
constant/default values, attributes affecting compilation, closed hierarchy cases
and union cases. A new overload can invalidate a call site without changing its
source text.

Every Roslyn upgrade regenerates the operation/symbol/syntax coverage inventories,
reruns every stable C# fixture, and reviews changes in selectively ported source.
The verified 5.12.0 package source pin is
`1324e1d34a0490454837a22370e75bbaeecffb87`; the SDK compiler build has separate
provenance. Ports carry license notices and source-file/symbol/SHA records.

## Implementation boundaries and completion

JS-FRONTEND owns input adaptation, symbol identity, executable-root handling,
diagnostics and operation inventory. JS-DECLARATIONS owns synthesis/dispatch/type
metadata. Domain lowering tasks own numerics, locations, patterns, exceptions,
async and iterators under the JS-C03 seam. JS-LANGUAGE-COVERAGE owns inventory
closure and independent differential gates. These tasks can start with mock
contract modules after JS-FOUNDATION; they do not wait for an entire compiler.

Frontend acceptance requires: all stable language inventory entries mapped; every
operation kind either adapted with tests or explained as non-executable metadata;
synthetic members expanded; nullability/ref/checked/generic/source information
retained; deterministic diagnostics for negative inputs; source-generator output
included; and differential integration through the real backend. Arithmetic-only
success is useful entry evidence and is explicitly insufficient for acceptance.

## Canonical boundary evidence and acceptance ordering

R2-L16's independent compiled verifier checks actual C03 nodes and consumes a
content-bound exact-member catalog. The proof includes canonical bytes, catalog
bytes and the contract assembly. Source/reference metadata determines every
symbol owner. The downstream consumer compares the full ModuleIdentity/SymbolKey
plus closed type/method arguments and rejects the experiment's flat-key runtime
collisions. It does not reread the original IL body. Its 18 source inputs, controlled
suspension observations and 15 boundary negatives are recorded in
[the round-two ledger](language-validation-round2.md#12-r2-l16-executable-canonical-region-boundary).
This accepts the bounded seam without accepting arbitrary binary packages.

Task acceptance follows IR → DECLARATIONS → STATIC-IL-IMPORT → FRONTEND.
Declarations directly consumes real pinned Roslyn compilation/PE fixtures and
normalizes their source/emitted metadata independently of frontend orchestration.
The static importer consumes that actual symbol service. Frontend acceptance then
requires the real importer to consume its source carriers and emitted synthesis;
this avoids both a dependency cycle and postponing marker consumption to an
unrelated integration gate. Runtime/type, closure, memory, task, reflection,
expression and dynamic-binder tasks own separate algorithms and write scopes.

## Round-three source-to-canonical publication

[R3-C01](language-validation-round3.md#15-integrated-public-c03-generation-and-independent-consumption)
adds a requested C03 path to the same staged source/Emit publication. The producer
uses actual PE owners and the current compiled public declarations; the independent
verifier precedes static C03 consumption. Source inventory, project/reference
inputs and actual tool DLLs must match successful build manifests before tool
invocation; an edited source with an old DLL fails CANON0008. The actual verifier
hash is retained in its proof. Sixty-five source inputs and nine separate
ref-return/reassignment inputs pass alongside
the ordinary/optimized typed baseline. A real unrepresented generic source causes
CANON0002 and a failed publication with no published JS in that historical
checkpoint. R3-C02 subsequently retains actual method/type generic parameter
owners and constraints from emitted metadata, materializes their public identities
and executes a bounded 36-input generic extension plus thirteen constraint and
five independent probe inputs. Actual PE type attributes and public default-
constructor facts are required for the independent verifier's constraint proof;
missing evidence rejects rather than inventing a concrete type. The original
rejection and five independent invalid MethodSpec controls remain preserved.
This remains a bounded research route; all-operation frontend acceptance above
is unchanged.
