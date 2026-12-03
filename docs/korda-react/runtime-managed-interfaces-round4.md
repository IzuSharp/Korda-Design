# Round-four generated managed interface dispatch

Status: bounded research on the fixed Linux x64 runtime and Node. Product
implementation remains unauthorized. This increment extends
[managed objects and construction](runtime-managed-objects-round4.md) through
the existing public C03 interface declarations, effective implementation maps
and actual receiver dispatch. Contracts remain aggregate candidate 0.4.0,
C03 wire 0.2 and 807 public types. No parallel interface IR or runtime registry
is introduced.

The initial frozen candidate-1 route executes **217 input records**: four reused
original ITuple inputs and 213 reviewer-authored legal C# inputs. It also executes
**three owner-authored shared-body records**. All use
actual fixed managed PEs, public RegionBody, a separate C03 verifier and static
ordinary/compact JavaScript. The independent reviewer subsequently repeated all
217 records with its own CLR oracle and JavaScript runner, and separately
repeated the owner three records and the preceding Tuple eight-record positive
publication. These last eleven records do not become independently authored
interface inputs. Exact definitions and input order are retained in Appendix A.

A subsequent independent C03 mutation exposed an actual closed explicit-slot
admission defect despite those positive results. Candidate 2 changes only the
verifier source and executable to compare the full constructed interface in the
implementation body's owner context. Its author replay passes the original
217+3 and a new reviewer-authored 27-record owner-substitution corpus. The final
independent review actually executes **244 records per lane: 240 reviewer-authored
legal C# inputs plus four reused original ITuple inputs**. The owner three remain
separate. Independent candidate-2 receipts are identified in section 6.

The selected BCL member join is recorded separately in
[the original managed-reference review](bcl-managed-reference-round4.md#8-phase-two-original-ituple-dispatch-and-member-accounting).
Abstract interface declarations, repeated calls and generic instances are not
additional executable member keys. New malformed-input checks remain author
evidence unless an independent execution is explicitly identified below.
The exact original-body join adds one private B08 key/row to the preceding union:
529 keys/524 rows across publications. Candidate-2 repeats add zero further
members; this union does not claim that every historical row ran on this core.

## 1. Fixed inputs, executable identities and scope

The target remains SDK 11.0.100, runtime 11.0.0, C# 15 and Linux x64. The optional
profile is `r4-managed-interfaces-c03`. Requests for previously compiled fixtures
use `Builds=[]`; the cross-module request also explicitly preloads the two fixed
interface-provider PEs. Rebuilding another PE is not used as a substitute for
comparison with the actual input. The shared-body positive was first emitted by
the shared Roslyn path, then independently reimported from that exact output PE.

| Physical input | SHA-256 |
| --- | --- |
| CoreLib implementation PE | `44c059630500c14dff53fea4d8f9fa7b52bc4a2311787ec04d9ec631cfdf1974` |
| Original NativeProbe PE | `6e5c919ee9d0018519ae8ebc485d307d8eeb575b3766b5a5f5cf2a9e76c511a3` |
| Original `ReferenceProbe` fixture source | `75135498615ef8e0a4d9b07cb12632820317818f8846410bf5e6d825d2f0a86e` |
| IndependentInterfaceReview PE | `7a43cfb3ae2fb9ff9ed8abdc5e25f78b7f77c5504e752e26865fd2c3e314d64e` |
| Its interface fixture source | `20e3ebc1e7992cd537e5b2891f9feb25f523a654be32f956c4809455146e3f86` |
| IndependentCrossSlotReview host PE | `4b42b67022a885ccb35690c557010980687afaa86e131d4193a9b0219d57a9ca` |
| CrossSlotLeft provider PE | `71c1e4f8acc6027cd608c24093d0b063be964840a342a9e60261f8797d9d3f29` |
| CrossSlotRight provider PE | `82dc34cfccbf31b68543be38d018ac357a3ed04d9134ae4e7f9133e5e24b1f71` |
| Cross-module host source | `109683f31f162f7b5b37ea0b066b4f3f5fec554ae13ae6994fbffd10e663e176` |
| Common interface source, compiled separately into each provider | `dde0c923380d46f749073cb2d07fbfd1df4e1297c01a370320e0f487dce6b95f` |
| ManagedInterfaceSharedBody PE | `1ea7b263d800d91845749be1bcf28e4a79b144a7192ea97b90404da053820000` |
| Its owner-authored source | `c034d8480871622fb20c5b509134d5d0e79128dfc3be9565c397ec2c72565af0` |
| Independent explicit-owner positive PE | `e6808fef595fcfe6bcbc218a9c1af8e22fd241816140ef78415e458477e45f39` |
| Its fixture source | `55dc1720a3923be59b8bf7fbbf4c0b9ebfa883050dec2a4df1832397a9cfaa76` |

The candidate-1 seal is
`e346f94644c947486a9da652ba5cb9f8e5b685071ba09c6eecda346aa92a082c`.
It binds eleven production assets and six Rehash/helper assets. Reflection-based
metadata resolution also pins System.Reflection.Metadata.dll
`358e08961622fa5673c8b312871499f224d3ae0bc592569e11ade78257514a2b`
and libcoreclr.so
`f1c71f4752aed4f8bd3e712e356260f4a4d4cbb977fc46c0e2a3207ee3ae4bf1`,
alongside CoreLib. No SDK files or dependency packages were changed.

| Candidate-1 component | SHA-256 |
| --- | --- |
| Contracts DLL | `4ce13a70956f425e6f1a837f7a27c11c2354d647bd594f95b1a663b956ba10c3` |
| Producer DLL | `b150bf108f19d481e7d966d1062a9c7643201447a159623f77bc3c952a5b5f78` |
| Separate verifier DLL | `a6959acab747e4f58cce31e3817c612b612cbb57a9c6d8b651ad6ebc9c27af0b` |
| C03-only consumer source | `5069e762073ee63580ea6c896872da49bf9e4426194f70d01bad3ee0371379b0` |
| Runtime source | `c21eca9638c3147f9a47ea6f3c4b9cc1c8bab97419e004ccb50d30bd29a84311` |
| Emitted Runtime | `22136eb599883fb71ebb42322769e5625d2b3d1500185d35b275951677d1e74b` |
| Wire/protocol source | `ed91f8460ca725595a042746a72d73e47fa03f2fad513481096bd714c7a56a2e` |
| Explicit mutation rehasher DLL | `d9595e2350094d615f2a9e3ba98c7e2fe16c7edafe583cb145417a552136048f` |

The emitter recipe is `r4-c03-emitter/6-managed-interfaces`. Its ordinary,
compact and Runtime fingerprints are respectively
`da3cecb2c75ba4f21fa073e10f95c55919326411273cc4f20e58facd1a715119`,
`315b2abfb4d4577a007c6e216bbbf7d06cd4c6fa60079050e62025758a9b3c43`
and `1e99f8facfb16bfb174e3e58485e826192356efa150178646f2812c25b8de30f`.
The recipe continues to bind consumer source, Runtime source, Contracts,
verifier executable, Babel parser 8.1.3, generator 8.1.4 and format. It does not
embed a whole-program hash into every independently emitted module.

Candidate 2 is a separate immutable seal,
`3dbdad52bec1c2dca25b20372ed49317328827ee63802216efd047edd662e417`.
Only verifier source `7f950e4f97ea539430d9006f05fe351a01ada4b647f792294c86a00f34282913`
and verifier DLL `4de256c64e9ceb67897ce888a88c8ab670096b7c3f7f8a1e7fa6dcf522629c8a`
change among the seventeen assets. The other fifteen, including producer,
consumer, Runtime source, protocol, Rehash and Contracts, remain byte-identical.
The recipe version and dependency domain names stay unchanged; their verifier
binding gives new ordinary, compact and Runtime fingerprints
`e40e8b19cf6b334e18ef0bcc59390a73e888de0b2f27ec55f13a900a95f94130`,
`17e83748a7543cf95b1b0626927e46b4b5c427a5510623ad07305662789a4824`
and `57959c8d1f564d376553808d0cf23b9cb57afae7f6ef9cf38fb09e619ff22955`.
Its emitted Runtime SHA is
`e0cd21ef6cdec1b816a35e5f18bd569b3689d632e34a5092a31169756abeabdd`;
that byte change is the embedded recipe identity, not a second runtime repair.
All seven preceding canonical publications remain byte-identical.

## 2. Raw metadata, demanded declarations and effective mappings

The first actual attempt with the preceding objects core stopped with
`PROFILE virtual/interface/value instance call` and published no canonical C03.
This is one observed first blocker in a three-root request. It is not three
separately completed import investigations.

The read-only preparation decoded eight types, eight abstract interface methods
and six exact declaration/body metadata joins. Those joins included the Item
indexer and a second closed Tuple context; preparation did not execute them.
The selected Length roots demand eight physical executable MethodDefs plus one
abstract declaration. The final original publication has two modules, nine
method definitions, eight RegionBodies and 70 expression nodes.

| Fixed physical fact | Exact identity or body |
| --- | --- |
| ITuple type | CoreLib TypeDef `0200076e` |
| ITuple.get_Length declaration | CoreLib MethodDef `060081d0`, signature `200008`, RVA 0, no IL body |
| `Tuple<T1,T2> type` | CoreLib TypeDef `020001ca`, base Object `0200006d` |
| Tuple explicit Length implementation | CoreLib MethodDef `060027ba`, signature `200008`, IL `182a` |
| Its raw MethodImpl | `190007a9`, declaration `060081d0` → body `060027ba` |
| AlternateTuple type | NativeProbe TypeDef `02000047`, base Object, InterfaceImpl `09000013` |
| Alternate explicit Length implementation | NativeProbe MethodDef `060002b2`, signature `200008`, IL `1f1f2a` |
| Its raw MethodImpl | `19000020`, MemberRef `0a000039` → MethodDef `060002b2` |
| Three original root MethodDefs | TupleLength `060002af`, AlternateLength `060002b0`, NullLength `060002b1` |

The two implementation-body IL hashes are
`7f83f7bda2d63959d34767689f06d47576683d378d9eb8d09386c9a020395c53`
and `6ebd947e79dc1e78f0e27d85258423fbd499ea684990e438246577fb9c1efe12`.
The root-body hashes, in the table's root order, are
`0577fb7902987174a581ab08c57c3ba490ae45fa1075b1476cbf3cf54b5a5682`,
`b40c0bdfb5e7a1dd1985f1e669f903c3d89de9cf40c9f5ce66ed52e495e439d2`
and `83694ee7c602c656bfc4b3761aca4f764bf081327bb2ed459e51a0e524c7e8bb`.
Raw IL hashes and revision-local tokens are physical evidence, not semantic
body hashes or public logical member identities.

`TypeDefinition.Interfaces` preserves the **declared InterfaceImpl rows**, in
their PE order, resolved through TypeDef/TypeRef/TypeSpec and exact owner arguments.
Tuple's rows `090002b9`–`090002bd` declare IStructuralEquatable,
IStructuralComparable, IComparable, ITupleInternal and ITuple. ITupleInternal
also declares ITuple through `090002b3`. The interface/base closure is computed
from those declarations; the stored list is not replaced by an undocumented
transitive enumeration. The NativeProbe facade reference to System.Runtime
resolves to the fixed CoreLib declaration without losing provider identity.

`TypeDefinition.MethodImplementations` has a different role in this bounded
import profile: it carries the **effective demanded slot-to-body bindings**.
For each demanded interface declaration and materialized nonabstract reference
class, the producer obtains the fixed CLR's `GetInterfaceMap`, matches the exact
declaration, retains its constructed interface, and imports its actual target
body. Implicit implementations, inherited mappings, reimplementation and virtual
overrides behind an interface therefore all contribute effective bindings.
They are not all raw MethodImpl rows. The original raw rows remain a separate
physical identity source and audit record.

Drain the ordinary body worklist, expand effective bindings and their required
bodies, and repeat until no new binding is added. Materialized concrete base
classes participate even when no direct newobj names them. Abstract classes do
not acquire invented executable implementations. A body declared on a generic
class uses that body's own declaring-type arguments; it does not receive the
interface arguments merely because the argument counts happen to agree.

The metadata interpretation follows
[ECMA-335, sixth edition](https://ecma-international.org/wp-content/uploads/ECMA-335_6th_edition_june_2012.pdf),
II.22.23, II.22.27 and II.15.1.4. The fixed algorithm source reference is
[CoreCLR methodtablebuilder.cpp at deae2e32](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/vm/methodtablebuilder.cpp),
including interface-map loading, dispatch-map type IDs and MethodImpl placement.
Its source SHA is `30d572d5ffdd47e64a0404ed33537e7f9feaa13bc5ab1a24e30e7a2d04749287`.
This experiment consumes the pinned runtime's reflection result; it does not
claim a complete independent port of CoreCLR's map-building algorithm or that
the installed runtime was rebuilt from that local source copy.

## 3. Public representation and exact member identity

The existing [C03 contracts](public-contracts-core.md) are sufficient:

| Public declaration | Use in this profile |
| --- | --- |
| TypeDefinition.Interfaces | Declared, substituted interface views |
| MethodDefinition with Body=null | A real abstract interface declaration; never a generated executable body |
| DispatchSlot | Exact declaration SymbolReference, exact interface SymbolReference, owner InterfaceArguments and method arity |
| MethodImplementation | Effective Declaration MethodReference and executable Body MethodReference |
| MethodReference.Dispatch=Interface | An interface call retaining the actual declaration and closed arguments |
| MethodReference.Dispatch=DirectInstance | The selected implementation body with its own receiver context |
| CallExpression and versioned IntrinsicExpression | Ordered captured operands, explicit receiver check and call effects |

The current interface-method subset has method generic arity zero. Generic
interface and class *types* are supported. Abstract, Virtual, Final, NewSlot,
HideBySignature and SpecialName facts used by the profile are preserved. A real
abstract declaration has a slot and no RegionBody; a normal implementation has
a RegionBody and does not masquerade as the declaration slot. Interface-only
provider modules still have real identities and declarations even when they
contain zero executable bodies.

### Retained cross-module failure

The two CrossSlot providers each define `Twin.IProbe` at TypeDef `02000002` and
`Apply(Int32)` at MethodDef `06000001`, with signature `20010808` and no body.
Their distinct ModuleIdentity values distinguish the declarations. In the host,
however, First has two explicit implementation MethodDefs `06000001`/`06000002`
with the same metadata name `Twin.IProbe.Apply`, owner, arity and signature.
Second has the same situation at `06000004`/`06000005`. Only the MethodImpl
declarations, referencing provider AssemblyRefs `23000002` and `23000003`,
distinguish each pair's intended explicit identities.

The initial producer's instance key encoded name/signature/HasThis but omitted
that explicit-interface discriminator. It merged each pair before producing
C03. The resulting publication had 19 definitions and 287 expressions; both
JavaScript formats had **12 differences among 30 records: six behavior values
and six trace values**. One result was 352 instead of 370, and its trace was 33
instead of 34. The independent reviewer reran the preserved old generated
modules and reproduced all twelve differences per format, with identical output
bytes. It did not rerun the mutable producer or silently substitute repaired JS.

Before canonical SHA:
`4c61248213ee0e5f476055b157f3bca6f48c3f1764e4a778fa7f222f10f1170e`.
Owner before report:
`9ab9813faa914b4b9ebb88fdc1b40417a290b1bbbba2ca57b484b4cd45e0fab8`.
Independent old-JS report:
`983a2d31b7903f0b8b646fb7086180ebf79a2ed7148b6e78b34d32a54bbefa50`.

This is a translation-fidelity failure. Its internally coherent C03 map can
describe a different legal program; it is not characterized as a verifier false
admission solely because it differs from the source PE.

### Framed explicit declaration identity

The [IR identity requirement](compiler-ir.md) already includes explicit-interface
identity. The repair retains length-prefixed framing: `Frame(s)` is the decimal
UTF-16 length, a colon, then `s`; `Tuple(tag,parts)` is the tag, decimal part count,
a colon and each framed part. Module identity still includes scope, assembly
name/version/culture/public-key token and module name.

For an open physical body, collect **all** raw MethodImpl rows whose resolved
body has the same module and token. Resolve every declaration in the body's
generic owner context. Form each discriminator as
`I[qualified declaration SymbolReference, constructed declaring-interface Sig]`,
deduplicate by ordinal string equality and sort deterministically. A nonempty
set becomes an `E[...]` component before HasThis. The method signature tuple
therefore has six components, conventionally called **F6**, instead of the
existing five-component **F5** instance form. F6 is not a new public schema
version. Static F4 and ordinary instance/constructor F5 keys remain unchanged.

The full declaring-interface signature includes its module-qualified definition
and all arguments. No token, MVID or PE content hash is inserted into this
logical key. Physical `(Module, MethodDef token)` is used only to find and cache
the metadata rows. A second physical MethodDef reaching an already-used semantic
key is explicitly diagnosed instead of being silently discarded.

The fixed cross-module publication retains 21 definitions and 317 expressions,
including the previously lost bodies `06000002` and `06000005`. All thirty
records match. Its canonical SHA is
`39e5b656bed32599948b4e7b151b3ece557e5569ac28641a97608302f74981b3`.
The independent physical/public join verified all four explicit bodies and
their provider-qualified keys; fourteen other host method keys were unchanged.
That read-only join has SHA
`8833d5efff3abebeb0f41120aef651d75340114c50f8fe852fd034c24e979c19`.

Multiple declarations may legitimately use one physical implementation body.
The separate SharedBody fixture preserves one ordinary F5 Apply body for two
distinct interface declarations and exercises shared receiver state through both.
It prevents an overcorrection that forbids all many-to-one mappings. A further
explicit multi-declaration MethodImpl body is not claimed as a new executed case.

## 4. Dependency domains and separate C03 verification

The private publication content profile becomes
`r4-c03-dependencies/3-interfaces`; public C03 wire 0.2 is unchanged. Build every
body and effective binding before filling dependency contents, then compute the
module hashes. This avoids making a dispatch-content hash depend on a module
hash that contains the same dependency edge.

Each semantic content hash is SHA-256 of the UTF-8 domain string, one LF and
the compact canonical Wire serialization. These are distinct domains:

| Dependency use | Domain and exact payload |
| --- | --- |
| Executable MethodBody | Existing `c03-region-body/0.2`, public RegionBody |
| Field TypeShape | Existing `c03-field-definition/0.2`, public FieldDefinition |
| Abstract interface Signature | `c03-method-declaration/0.2`, ordered properties Key, Signature, GenericContext, Slot, Attributes, Accessibility, Execution |
| Effective class DispatchSlot | `c03-interface-bindings/0.2`, ordered properties Shape, BaseType, Interfaces, Parameters, MethodImplementations |
| Nominal TypeShape | Existing conservative exact provider PE revision pin |

The new payloads omit the independent Origin table, machine-specific input paths,
the surrounding dependency table and module revision hash. Existing local IDs
inside their public records remain part of the serialized payload; no claim of
ID-renaming-invariant hashing is made. Raw IL SHA and semantic content SHA never
substitute for one another.

An interface call requires the exact declaration Signature and the relevant
materialized class DispatchSlot dependencies. In this finite publication, the
producer conservatively includes each materialized concrete class implementing
that demanded declaration's interface definition; it does not claim minimal
flow-sensitive receiver analysis. A binding's class consumer requires
the declaration and executable body dependencies. Recursively retain base,
declared interface, signature and closed argument type uses. The verifier
reconstructs these obligations from public C03 and checks consumer/provider,
kind, origin and content. It does not reopen the PE or certify that an arbitrary
different, well-typed map faithfully represents its original source.

Rehash defaults to module hashes only. Explicit `--refresh-body-pins` updates
existing resolvable MethodBody pins; explicit `--refresh-content-pins` additionally
updates interface declaration, dispatch and field content pins. Neither repairs
missing edges. Wrong-content and missing-edge controls therefore retain their
intended fault instead of being repaired by the test serializer.

Candidate-1 verification checks abstract declarations, exact slot owners and
argument counts, effective body receiver assignment, substituted parameter and
return types, duplicate bindings, required binding completeness and declaration
membership of F6 bodies. Its 26 author controls cover the concrete mutations in
section 6. The subsequent independent failure demonstrates why those checks and
positive generic executions did not establish full closed explicit membership.

### Actual closed explicit-slot admission failure and repair

The independent reviewer changed only the two MethodImplementation.Body values
on GenericSplit, exchanging its `IKind<Int32>` and `IKind<Boolean>` implementations.
Declaration.TypeArguments, exact body keys, PE revisions and dependency edges
were retained; actual Wire `--refresh-content-pins` recomputed the affected
content. The resulting canonical SHA is
`109999fda258f57494543c7cd049df7a2632676b2eb053a75c2ccb33383416b3`.
Candidate 1 admitted it. Each generated format then had ten differences among
the thirty closed-generic records: five behavior values and five traces.
For seed zero, 114/78 became -114/87. The failure report SHA is
`28aa759a2db1d4a9924fd324f043d0731da53002993a1d552b6fa1cbd92b272d`.
This control performed no new producer or native execution; it compared against
the independently executed same-PE native baseline.

Unlike cross-v1, the graph here contradicts its own F6 explicit declaration
identity. Candidate 1 compared only the discriminator's declaration Symbol,
which is shared by `IKind<Int32>` and `IKind<Boolean>`. Both methods also have the
same Int32 parameter and return type, so ordinary signature compatibility does
not detect the exchanged implementation.

Candidate 2 requires an `I` pair whose declaration Symbol **and fully substituted
constructed interface** match the binding. Decode the second component
recursively: module-qualified nominal definitions and arguments, canonical
CoreLib primitive names and SZ-array element signatures. Resolve each raw `!n`
from the selected body's TypeArguments in its declaring-owner context, then
compare that exact type with the binding's declaration interface. Unknown
definitions, wrong arity and out-of-context ordinals fail closed. Method-parameter
signatures, member names or generic arity do not replace this comparison.

The same byte-identical mutant now fails with
`C03_REJECT: explicit body declaration identity`; the owner's targeted after
receipt is `6d7efd86735e299ab32afea0a5f5f16bd18a3fe2a20783c0b03312a153959306`.
The new lawful fixture protects three relevant positive paths: `Direct<T>`'s
`IApply<T>`; inherited `Base<TActual>` under `Permutation<TUnused,TActual>`, where raw
body `!0` must receive the receiver's argument 1; and nested `IApply<Box<T>>`.
Its 27 actual owner records pass in all three lanes. The unrelated earlier
cross-module generic-base token-collision preparation is not this fixture and
remains outside this publication.

The independent read-only metadata review
`b625cce5387685502f320b61b4c06192903408097e429bbf75bd6af3e5735d8f`
pins fixture MVID `bf2fb7c8-5a1f-4942-8e92-e6a7b76607f1` and
records Direct/Base MethodImpl rows `19000001`/`19000002`, bodies
`06000003`/`06000005`, and declaration TypeSpec blob `151208011300`
(`IApply<!0>`). Nested's row `19000003` maps body `06000009` through blob
`15120801151218011300` (`IApply<Box<!0>>`). Permutation's base blob is
`151210011301` (`Base<!1>`), with no new MethodImpl row. A second independent
read-only source/metadata/formula review has SHA
`9b1d4c69bbea589f2171f6e1a94f87ad2d52dcb61f9a33d4bb4e71c65c4832be`.
These two metadata reviews performed zero target executions.

## 5. One runtime registry and registration boundary

The existing runtime type registry stores declared interface views and effective
binding descriptors alongside class bases, fields, value layouts and static
initialization. An interface call retains its declaration key and closed interface
arguments. After the caller has evaluated and captured the receiver and arguments,
the runtime checks null, obtains the actual branded receiver's closed class type,
selects the exact effective binding, substitutes the target body's class context
and invokes that real static-generated body with the original receiver.

The callable instance ABI remains `(typeArgs, methodArgs, self, ...args)`.
Abstract declarations emit metadata with `fn:null`; they do not emit a function
that returns a guessed value. Provider modules with only abstract declarations
must still be installed. The actual receiver is examined on every interface call;
the alternating-receiver and mutable-array fixtures would expose a slot cache
that incorrectly retained the first encountered target.

Runtime reference assignment follows the exact substituted interface/base
closure, preserving the existing object identity and array/value storage rules.
Selection is not based on an unqualified method name. Nonvirtual callvirt retains
the preceding objects profile's ordered explicit receiver check. Interface
dispatch itself also rejects null, so a redundant explicit check can be replaced
by a same-type reference view in an otherwise valid C03 program. Full removal of
an IL-required check is a translation-fidelity question, not automatically an
ill-formed public graph.

Registration continues to stage a whole module group before commit. New method
descriptors distinguish abstract declarations from executable methods, and type
descriptors expose interface and implementation functions. Before installation,
the runtime checks declaration slot ownership, descriptor functions and arity,
exact target/body compatibility, declared receiver membership, duplicate mappings
and completeness for demanded declarations on concrete classes. These checks use
the provisional combined type registry so that module installation order does
not require executing a partially registered generation.

The initial private descriptor controls exposed three commit-boundary failures:
removing Tuple's binding, supplying the wrong target type-argument count, and
dropping AlternateTuple's declared interface all committed before failing at the
first call. Their late errors were respectively an exact-lookup error, a raw
undefined-length error and a nominal-reference error. Both formats reproduced
each case. These are private Runtime registration failures, distinct from public
C03 admission and the source-to-C03 body-identity collision.

The repaired runtime rejects those registrations before commit. The final
14-definition control set has 28 passing observations across both formats:
one legal installation, ten descriptor mutations requiring commit refusal,
direct abstract invocation refusal, unbranded receiver refusal and a managed
null-interface exception. Existing group rollback, generation invalidation and
no-execution-during-staging checks also passed their affected replay.

### Nonpublic interface metadata

The last producer-only correction concerns CoreLib ITupleInternal, TypeDef
`020001c7`. Its physical VisibilityMask is NotPublic, not Public. Appearing in
public Tuple's interface closure does not make that interface public. Both C03
views now carry `ManagedAccessibility.Assembly`; the original incorrect Public
views and physical metadata receipt remain retained separately.

The correction maps all TypeAttributes visibility alternatives for DefinedShape
types **only in the new interface profile**: NotPublic/NestedAssembly→Assembly,
Public/NestedPublic→Public, NestedPrivate→Private, NestedFamily→Family,
NestedFamANDAssem→FamilyAndAssembly and NestedFamORAssem→FamilyOrAssembly.
Other profiles and synthetic shapes retain their previous policy. This does not
claim general access-control enforcement or repair every earlier visibility
projection. All 217+3 author records were reimported and rerun after the change.
The original ITuple canonical then became
`124a4b3d6dee8c9f4be7da0ae635448406fb0f974bf8d85dcbac2c843ae4a400`;
the five independent C# suite canonicals were unchanged.

## 6. Actual review and control boundaries

| Publication | Records per lane | Definitions / executable bodies / expression nodes |
| --- | ---: | ---: |
| Original Tuple / Alternate / null | 4 | 9 / 8 / 70 |
| Basic independent polymorphism | 69 | 22 / 20 / 523 |
| Closed generic interfaces/classes | 30 | 14 / 13 / 231 |
| Inheritance and reimplementation | 63 | 31 / 29 / 375 |
| Ordered arguments and body failures | 21 | 16 / 15 / 224 |
| Cross-module duplicate names/signatures | 30 | 21 / 19 / 317 |
| Owner shared implicit body | 3 | 6 / 4 / 86 |
| New exact explicit-owner substitution | 27 | 15 / 14 / 225 |

The first six rows total 217 records, not 217 independent algorithm branches:
four reused original inputs and 213 reviewer-authored inputs. The last row adds
27 reviewer-authored records, giving 240 such inputs and 244 independently
executed records with the original four. The owner shared-body row is separate.
Definition/expression counts are per publication and must not be summed into a
unique member count. The independent reviewer freshly imported all six and ran
its own native oracle and both JavaScript formats. Its candidate-1 final report SHA is
`3590703d333af1484c903c28a02747a0c4236e135fba0de6f51308937423629f`.
The separate independent SharedBody-three plus prior-Tuple-eight report is
`0804777dbb3c20e2e1c924c2e48d04842e5b7e35aa36585a2ade6dc6fc242011`.
All seventeen core/helper assets, three runtime metadata pins and the applicable
fixed fixture/provider files remained unchanged during these executions.

The **26 author public-C03 definitions** contain two legal controls: exact Wire
roundtrip and replacing a redundant explicit null check with a same-type view.
The twenty-four negative definitions are grouped below; each refers to a real
public object and uses actual Wire serialization with the documented pin policy.

| Negative group | Definitions | Intended check |
| --- | ---: | --- |
| Abstract declaration | 7 | Removed Abstract/Slot; wrong slot arity/interface/declaration; invented body; static declaration |
| Effective binding shape | 7 | Wrong declaration/body dispatch; nonempty method arguments; extra declaring arguments; duplicate/missing binding; unrelated body owner |
| Interface call target | 1 | DirectInstance invocation of the abstract declaration |
| Dependencies | 5 | Missing Signature/body/DispatchSlot edges; wrong Signature/DispatchSlot content |
| Interface cycle | 1 | Self-containing interface closure |
| Generic contexts | 2 | Missing interface slot arguments; wrong closed generic body owner |
| Explicit body relation | 1 | Swapping bodies of two different nongeneric declarations |

All twenty-four were rejected by the intended semantic rules; the two legal
controls passed. Three early assertions expected a later diagnostic but instead
received an earlier correct rejection. Those were diagnostic-order assertions,
not false admissions. The candidate-1 final controls used that candidate's exact
final verifier, Contracts, protocol and Rehash; they preceded only the last
candidate-1 producer visibility edit. The candidate-1 seal explicitly
distinguishes those two changed producer assets.
The independently prepared, interrupted 21-case materials from the preceding
object increment remain unexecuted and provide no additional negative credit.

The candidate-1 owner affected replay used only preceding definitions: ten
generic/collision source records per native/ordinary/compact lane; 26 existing
C03/publication rejections; six malformed PEs; one valid EH body refused by the
profile; and eight registration/rollback controls. Every check passed, with no
canonical publication for the seven rejected PE requests. Its report SHA is
`ad800fb619155b981fe20c683830ad3ab7a5a9b1f06abfb00fb898cd691a9fe7`.
Seventeen core assets and nine distinct runtime/provider paths matched their
frozen pins before and after. No historical large language/BCL corpus was rerun
or credited anew by this owner replay.

On candidate 2, the 26 existing author C03 controls were actually rerun and passed
against all seventeen current assets, report
`04933948a34420333a7fe3622937b4c23638624c344eb0c6185934342e4601e2`.
The same independent closed-slot mutation is one additional definition, not an
invented expansion of that original 26-control set. The final generated Runtime
again passed its 28 observations, report
`238dad49ee75aea8c6567705524754be91cb41ed53d799cf5da3d6f45486e38e`.
Runtime source did not change in the candidate-2 repair.

The independent reviewer freshly repeated all **244 candidate-2 records** with
its own CLR oracle and JavaScript runner, with no differences in either format.
Its report SHA is
`893a212d104d7a0a3c867f61f2e25591344132b2644617f7e6c8e2a1144d8c73`.
The same canonical `109999...` mutant was independently rejected with exit 3 and
the exact explicit-body diagnostic; report
`8850a02f3eee5b5c25e463648c9ff632bfe0394b59bd8cab68d5f7d74433c143`.
That rejection performs zero new native or JavaScript execution. The separately
rerun owner-three and prior-Tuple-eight positives have report
`0ce202593cea0dca90878d7420890fb6275b8809454a6b70b752f6f9f591fd46`.

The owner repeated the same narrow affected scope against candidate 2: ten
source records in three lanes, 26 C03/publication rejections, six malformed-PE
rejections, the valid EH profile refusal and eight registration/rollback controls.
All passed; report
`0a75df447024e8442e5f1634b2e15764c917b892f132457996e5a0333334453a`.
Seventeen core assets and ten distinct runtime/provider paths were unchanged.
The previous candidate-1 affected receipt is retained and is not relabeled as
candidate-2 execution.

Independent coordinated candidate-2 affected execution also passed the existing
179 class records, 99 array records, 50 original BCL-array records, 130
value/default/closure records, and 138 numeric records with sixteen effect
controls. Its aggregate receipt is
`61f674f7e4a88423b0a9fd011d0ecdae6d96809b12a6071a8b3ad37c12d6272d`.
The separate BCL reviewer repeated the original four positive inputs and exact
per-record body join, receipt
`bbb826b35c993ac35d187b609c96c055f7a0a1e7423bcc96f8f7a09fbc3e5992`,
and the existing 64 members/3,210 inputs, receipt
`9b4421ece25ca24491893dc5043f156e37febe6454ba4f710f080110c0c7417d`.
The latter's 229 used assets and all seventeen core/three runtime metadata pins
were unchanged; it adds zero members. Toolchain publication and generation
controls remain identified in [the toolchain record](toolchain-validation-round4.md).
Positive execution and these finite controls are not a claim of complete hostile
C03 admission or arbitrary CLI verification.

## 7. Replay recipe and remaining boundaries

Reconstruction uses the fixed source/metadata definitions above and Appendix A,
the common 807-type Contracts, and these sequential stages:

1. Pin each physical fixture/provider PE, full assembly identity and readonly SDK.
   Use the independent providers through explicit assembly preload, preserving
   their distinct module identities.
2. Decode original IL and raw metadata, close ordinary dependencies and demanded
   effective receiver bindings, retain abstract declarations without bodies, and
   construct public BoundModules and their documented dependency contents.
3. Run the separate public-C03 verifier. Its proof binds canonical bytes,
   Contracts, executable verifier and the dependency content profile.
4. Emit static ordinary and compact functions through the same consumer and
   recipe. Install all required executable and declaration-only modules in the
   existing registration transaction; commit before invoking managed entries.
5. Run every ordered input on the same PE in .NET and on both generated formats.
   Compare value or complete managed exception and the separately observed trace.
   Bind actual calls through public Origin PE/token evidence where member credit
   is claimed.
6. Run the defined public-C03 and private registration controls without repairing
   the defect each control intentionally introduces. Preserve before outputs,
   and rerun only genuinely affected current obligations after a repair.

If the original fixture PE is no longer retained, compile the complete formal
operations as a new optimized net11.0 fixture and pin its own PE/MVID/IL before
comparison. A reconstructed source fixture does not inherit the old physical
hashes or MethodDef numbers by assertion. The independent native oracle must
execute that newly pinned PE, just as it executed the original fixed PE here.

This profile admits class receivers and exact invariant interface views, including
closed generic owners and ordinary virtual override selection *behind* an
interface. It does not implement general class-virtual call dispatch, interface
generic methods, default interface bodies, static abstract interface members,
variance, boxed/constrained value receivers, runtime-generated implementations,
unbounded generic closure or full generic constraint checking. The existing
managed-reference CFG/call/return ABI, broader constructor flow, EH, async and
Span/MemoryMarshal gaps remain separate gates. Generic null-this semantics from
the preceding direct-call research have no new conclusion here.

The readonly preparation of cross-module generic-base owner/token collisions is
outside this publication: no shared-core or JavaScript execution of that new
fixture is claimed. Positive fixed-PE results do not establish compatibility
with every legal CLI metadata arrangement, and reflection map extraction from
the pinned runtime is not a portable independent map-building proof.

## Appendix A. Reconstructible operations, inputs and expectations

All arithmetic below is unchecked Int32 unless division is stated. Write `w(x)`
for reduction modulo 2^32 followed by signed Int32 interpretation; apply it at
each C# integer operation. `MIN=-2147483648`, `MAX=2147483647`.
All behavior roots return Int32. For the independent suites, each behavior row
expands, in order, to `Entry.Reset()`→0, the behavior invocation, then
`Entry.Trace()`→the stated trace. Even an exception is followed by Trace.
These are separate host calls; no imported exception handler is required.
Within each independent C# suite, number behaviors from one in the specified
order. For behavior `j` with root `M`, the three record IDs are `j:M:reset`,
`j:M:behavior` and `j:M:trace`; their entry names are Reset, M and Trace, with
empty setup/trace argument vectors. The original four use the IDs retained in
the BCL review's section 8.2, and the SharedBody three use `shared-0`, `shared-7`
and `shared-2147483647`.

`Entry` owns one private static Int32 trace. `Mark(Int32 digit)` sets
`trace=w(10*trace+digit)` and returns Int32 zero. `Argument(digit,value)` calls
Mark and returns the supplied Int32 value. Every suite uses a fresh runtime/native
load context and follows the listed order. Exceptions compare type, message and
null inner exception: NRE means System.NullReferenceException with message
"Object reference not set to an instance of an object."; DBZ means
System.DivideByZeroException with message "Attempted to divide by zero.".

### A.1 Original ITuple roots: four records

These parameterless public static methods are in `ReferenceProbe.Roots`.
TupleLength constructs `Tuple<Int32,Int32>(11,29)`, assigns it to ITuple, and reads
Length. AlternateLength constructs the sealed AlternateTuple and reads the same
interface slot. AlternateTuple explicitly implements `Int32 ITuple.Length` as 31
and `Object? ITuple.this[Int32]` as null; the latter body is not demanded here.
NullLength stores null in an ITuple local and reads Length.

Execute TupleLength, TupleLength again, AlternateLength, NullLength. Expected
outcomes are 2, 2, 31 and NRE. There are no Reset/Trace calls in these four records.
The null receiver cannot reach either implementation body, even though both
Length bodies themselves return constants without using this.

### A.2 Independent class and interface declarations

All following types and behavior roots are in namespace
`IndependentInterfaceReview`; every behavior root is a public static method of
`Entry`. `ILeft`, `IRight` and `IKind<T>` each declare `Int32 Apply(Int32 value)`.
`IExtended : ILeft` adds no member; `IHidden : ILeft` declares a new Apply with the
same signature. The table specifies method bodies and required class relations.
Seed fields are private readonly Int32, initialized by the one-Int32 constructor;
Counter's private state is mutable. Other classes use their ordinary parameterless
constructors and actual base-constructor chains.

| Class / interface relation | Apply implementation: Mark digit; returned value |
| --- | --- |
| sealed Split : ILeft, IRight | Explicit ILeft: 3; w(seed+value). Explicit IRight: 4; w(seed-value). Unrelated public Apply: 9; w(-999+value) |
| sealed Scaled : ILeft | Public: 5; w(3*seed+value) |
| sealed Counter : ILeft | Public: 6; set state=w(state+value), return state |
| `sealed GenericSplit : IKind<Int32>, IKind<Boolean>` | Explicit Int32 owner: 7; w(seed+value). Explicit Boolean owner: 8; w(seed-value) |
| `sealed GenericClass<T> : IKind<T>` | Public: 9; w(seed+value) |
| BaseMapped : ILeft | Public nonvirtual: 3; w(100+value) |
| sealed DerivedHidden : BaseMapped | New public method: 4; w(200+value); does not redeclare ILeft |
| sealed DerivedReimplemented : BaseMapped, ILeft | New public method: 5; w(300+value) |
| sealed DerivedExplicit : BaseMapped, ILeft | Explicit ILeft: 6; w(400+value) |
| BaseVirtual : ILeft | Public virtual: 7; w(500+value) |
| sealed DerivedOverride : BaseVirtual | Public override: 8; w(600+value) |
| sealed Extended : IExtended | Public: 9; w(700+value) |
| sealed HiddenSlots : IHidden | Explicit ILeft: 3; w(800+value). Explicit IHidden: 4; w(900+value) |
| sealed Divider : ILeft | Public: 7; signed Int32 100/value |

Entry has private static `ThroughLeft(ILeft,Int32)`, `ThroughRight(IRight,Int32)`,
`ThroughKindInt(IKind<Int32>,Int32)`, `ThroughKindBool(IKind<Boolean>,Int32)` and
`ThroughExtended(IExtended,Int32)` helpers, each invoking its receiver's Apply.
`Choose(Int32 kind,Int32 seed)` first marks 1, then returns a new Split(seed) for
kind 0, new Scaled(seed) for kind 1, and null otherwise, typed as ILeft?.

### A.3 Basic suite: 23 behaviors, 69 records

| Root signature | Exact operations | Expected value; trace |
| --- | --- | --- |
| `SameNamesDifferentSlots(Int32 s)` | One Split(s); ThroughLeft with Argument(1,7), then ThroughRight with Argument(2,5); combine left*31+right | w(32*s+212); 1324 |
| `DynamicReceiver(Int32 kind,Int32 s,Int32 v)` | ThroughLeft(Choose(kind,s), Argument(2,v)) | kind 0: w(s+v), 123; kind 1: w(3*s+v), 125; other: NRE, 12 |
| `AlternatingReceivers(Int32 s,Int32 v)` | ILeft first=Split(s), second=Scaled(s); call first(v), second(v), first(w(v+1)); combine a*10000+b*100+c | w(10000*w(s+v)+100*w(3*s+v)+w(s+v+1)); 353 |
| `SharedReceiverState(Int32 s,Int32 v)` | Two ILeft locals alias one Counter(s); call first(v), alias(w(v+1)); combine a*31+b | w(32*s+33*v+1); 66 |
| `MutableInterfaceArray(Int32 v)` | Create Split(11), Scaled(13), ILeft[1]; store/read/call first, replace the same element with second, read/call again; combine a*31+b | w(380+32*v); 35 |

Input order is: SameNamesDifferentSlots for `[0,7,-1,MAX,MIN]`; then kind outer
`[0,1,2]` with `(s,v)` inner `[(0,7),(-5,17),(MAX,1)]` for DynamicReceiver;
then for each `(s,v)` in `[(-3,7),(0,0),(MAX,1)]`, AlternatingReceivers followed by
SharedReceiverState; finally MutableInterfaceArray for `[-7,0,MAX]`. This yields
5+9+6+3 behavior rows before Reset/Trace expansion.

### A.4 Closed generic suite: ten behaviors, thirty records

For each seed in `[0,7,-1,MAX,MIN]`, invoke the following two roots in table order.

| Root signature | Exact operations | Expected value; trace |
| --- | --- | --- |
| `ClosedInterfaceSlots(Int32 s)` | One GenericSplit(s); ThroughKindInt(receiver,7), then ThroughKindBool(receiver,5); combine a*17+b | w(18*s+114); 78 |
| `ClosedGenericReceivers(Int32 s)` | `GenericClass<Int32>(s)` and `GenericClass<Boolean>(w(s+1))`; invoke the corresponding exact interface with 7 and 5; combine a*17+b | w(18*s+125); 99 |

The first root uses two constructed views of one generic interface definition
with equal method parameter/return signatures. The second uses two constructed
class receivers and the same open implementation body; no Object erasure is used.

### A.5 Inheritance suite: 21 behaviors, 63 records

For each `v` in `[-3,0,MAX]`, invoke the first five rows in table order, then
OverrideBehindInterface(0,v) and OverrideBehindInterface(1,v).

| Root signature | Exact operations | Expected value; trace |
| --- | --- | --- |
| `InheritedMappingVersusHiddenMethod(Int32 v)` | One DerivedHidden; ThroughLeft(receiver,v), then receiver.Apply(v) through its concrete type; combine a*1000+b | w(100200+1001*v); 34 |
| `ReimplementedMapping(Int32 v)` | ThroughLeft(new DerivedReimplemented(),v) | w(300+v); 5 |
| `ExplicitDerivedMapping(Int32 v)` | ThroughLeft(new DerivedExplicit(),v) | w(400+v); 6 |
| `InheritedInterface(Int32 v)` | ThroughExtended(new Extended(),v) | w(700+v); 9 |
| `HiddenInterfaceSlots(Int32 v)` | IHidden child=new HiddenSlots(); ILeft parent=child; parent.Apply(v), then child.Apply(v); combine a*1000+b | w(800900+1001*v); 34 |
| `OverrideBehindInterface(Int32 kind,Int32 v)` | ILeft receiver is BaseVirtual for kind 0, DerivedOverride otherwise; ThroughLeft(receiver,v) | kind 0: w(500+v), 7; otherwise: w(600+v), 8 |

### A.6 Ordering suite: seven behaviors, 21 records

ArgumentFailureBeforeNull(Int32 kind,Int32 divisor) invokes
`ThroughLeft(Choose(kind,11), Argument(2,100/divisor))`. Execute kind outer `[0,2]`,
divisor inner `[0,4]`. Expected `(result,trace)` values in that order are
`(DBZ,1)`, `(36,123)`, `(DBZ,1)`, `(NRE,12)`. Division failure occurs before
Argument can mark 2 and before the null interface invocation is reached.

BodyFailure(Int32 divisor) invokes ThroughLeft on a new Divider with
Argument(2,divisor). Execute divisors `[0,4,-4]`, giving `(DBZ,27)`, `(25,27)` and
`(-25,27)`. These distinguish argument evaluation failure, receiver-null failure
and failure inside an actually selected implementation body.

### A.7 Cross-module suite: ten behaviors, thirty records

Compile the same public `Twin.IProbe { Int32 Apply(Int32 value); }` declaration
separately into assemblies CrossSlotLeft and CrossSlotRight. Compile the host
with two extern aliases, binding ILeft to the left declaration and IRight to the
right. All host types are in `IndependentCrossSlotReview`. Sealed First explicitly
implements ILeft with Mark(3), w(11+value), and IRight with Mark(4), w(29-value).
Sealed Second explicitly implements ILeft with Mark(5), w(101-value), and IRight
with Mark(6), w(303+value). Both have ordinary parameterless constructors.

Entry has the same trace helpers as A.2. ThroughLeft and ThroughRight invoke their
exact provider's interface. LeftReceiver(kind) and RightReceiver(kind) mark 1,
then return First for 0, Second for 1 and null otherwise, through the corresponding
interface view. Behavior roots are public static methods of this Entry:

| Root | Ordered operation |
| --- | --- |
| `SameNamesDifferentModules(Int32 v)` | One First; ThroughLeft(v), then ThroughRight(v); return w(a*31+b) |
| `ReverseSlotOrder(Int32 v)` | One First; b=ThroughRight(Argument(2,v)), then a=ThroughLeft(Argument(1,v)); return w(b*31+a) |
| `DynamicLeft(Int32 kind,Int32 v)` | ThroughLeft(LeftReceiver(kind),Argument(2,v)) |
| `DynamicRight(Int32 kind,Int32 v)` | ThroughRight(RightReceiver(kind),Argument(2,v)) |

| Ordered behavior inputs | Expected result | Trace |
| --- | ---: | ---: |
| `SameNamesDifferentModules(0)` | 370 | 34 |
| `SameNamesDifferentModules(7)` | 580 | 34 |
| `SameNamesDifferentModules(MAX)` | 340 | 34 |
| `ReverseSlotOrder(-3)` | 1000 | 2413 |
| `DynamicLeft(0,-5)` | 6 | 123 |
| `DynamicRight(0,-5)` | 34 | 124 |
| `DynamicLeft(1,-5)` | 106 | 125 |
| `DynamicRight(1,-5)` | 298 | 126 |
| `DynamicLeft(2,-5)` | NRE | 12 |
| `DynamicRight(2,-5)` | NRE | 12 |

Each behavior expands to Reset/behavior/Trace as above. Both provider assemblies
have declarations but zero executable bodies. Interface provider identity must
survive both definition lookup and target body identity; preserving only the
runtime slot string would not recover a body already lost by the producer.

### A.8 Owner shared-body positive: three records

In `ManagedInterfaceSharedBody`, IFirst and ISecond each declare
`Int32 Apply(Int32)`. Sealed Shared implements both with one public method and one
private Int32 state, default zero. Apply sets state=w(state+value) and returns it.
Public static `Entry.Run(Int32 n)` allocates one Shared, aliases it as IFirst and
ISecond, calls the first with n and the second with w(n+1), then returns w(a*31+b).

Run inputs `[0,7,MAX]` in order, with fresh objects per invocation and no trace
helpers. The result formula is `w(33*n+1)`, giving `[1,232,2147483616]`.
Both exact declarations map to the same F5 body and share the one object's state.
These are owner-authored inputs subsequently independently rerun; they do not
increase the reviewer-authored 240, the original four, or the BCL member union.

### A.9 Exact explicit-owner substitution: nine behaviors, 27 records

All types are in `IndependentExplicitOwnerReview`. Public `IApply<T>` declares
`Int32 Step(Int32 value)`. The generic argument identifies the slot even though
it does not occur in that method's parameter or return type. The following class
definitions use a private readonly Int32 seed initialized by their one-Int32
constructor; Permutation passes its seed to the actual base constructor.

| Type | Exact relation and method body |
| --- | --- |
| `sealed Direct<T>` | Implements `IApply<T>` explicitly; Mark(4), return w(seed+value) |
| `Base<T>` | Implements `IApply<T>` explicitly; Mark(6), return w(seed-value) |
| `sealed Permutation<TUnused,TActual>` | Inherits `Base<TActual>`; declares no new interface member or MethodImpl |
| `sealed Box<T>` | Empty reference class, used only as an interface argument in this corpus |
| `sealed Nested<T>` | Implements `IApply<Box<T>>` explicitly; Mark(8), return w(3*seed+value) |

Public static Entry.Reset/Trace use the earlier trace convention. Here
`Entry.Mark(Int32)` returns **Void**, unlike A.2's Int32-returning helper.
All three behavior roots below are public static Int32 methods of Entry.
For each seed in `[-1,0,MAX]`, invoke them in table order, expanding each behavior
to Reset/behavior/Trace. This produces exactly nine behaviors and 27 records.

| Root | Exact operation | Expected result; trace |
| --- | --- | --- |
| `ClosedExplicitOwners(Int32 s)` | `IApply<Int32>` first=new `Direct<Int32>(s)`; `IApply<Boolean>` second=new `Direct<Boolean>(w(s+1))`; call Step(7), Step(5); return w(a*17+b) | w(18*s+125); 44 |
| `InheritedPermutation(Int32 s)` | `IApply<Int32>` value=new `Permutation<Boolean,Int32>(s)`; return value.Step(7) | w(s-7); 6 |
| `NestedOwner(Int32 s)` | `IApply<Box<Int32>>` value=new `Nested<Int32>(s)`; return value.Step(7) | w(3*s+7); 8 |

The expected value triples are `[107,-8,4]`, `[125,-7,7]` and
`[107,2147483640,-2147483644]`. The emitted canonical SHA is
`898da7650f9918647d2488891050ad29228f3e028618eebafc6af307c0640c38`.
This positive source/PE is independently authored. Its author-run evidence and
subsequent independent replay remain separately identified in section 6.
