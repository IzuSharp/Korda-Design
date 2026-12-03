# Round-four generated managed values and locations

Status: bounded, independently reviewed research on Linux x64 and Node. Product
implementation remains unauthorized. This increment takes the mechanism studied
in [managed-reference layout and storage](runtime-layout-round4.md) through
**real C# Emit → actual managed IL → public C03 RegionBody → separate verifier →
static JavaScript**. The preceding layout article remains component evidence;
its authored JavaScript clients are not relabeled as generated method execution.

The new primary fixture has six entry methods, two called helpers, eleven fields
and 1,355 expressions in one public BoundModule. All **120 inputs** agree between
execution of the exact emitted PE and ordinary/compact JavaScript. Separate new
fixtures add five default/location observations and five three-module layout
closure observations. These are mechanism and source-fixture results, with no new
BCL declaration-row credit. The historical 242/484 layout requests and older
language corpus are not rerun.

## 1. Fixed source, contracts and execution identity

The environment is SDK 11.0.100, runtime 11.0.0, explicit C# 15 and Linux x64.
Roslyn reports `5.12.0-1.26529.118+297acf930fb0f5c07fd4e51d78e521b4ad2e5d1f`.
The 807-type declaration assembly remains aggregate candidate 0.4.0; C03 remains
wire 0.2 and no public record is added. Layout rules retain the fixed Runtime
source revision and exact blob authorities in the
[preceding source table](runtime-layout-round4.md#source-and-execution-identity),
including `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`. This is a source authority,
not a replacement for the executed runtime's byte identity.

| Final asset | SHA-256 |
|---|---|
| Contracts DLL | `4ce13a70956f425e6f1a837f7a27c11c2354d647bd594f95b1a663b956ba10c3` |
| Producer DLL | `f0e5c486547b7d34b75a55b977406829e82e0cdf6e768a4f35a3da16b1077f99` |
| Verifier DLL | `7609aaf721dccad29600bdd24da2a68ec45155e368a119d840bb6af37ee3253e` |
| C03-only consumer source | `40b6991dc059d7e8f871225218e2b065810ab66cf5f7b9cf143759128718e6f9` |
| Shared Runtime source | `cc6d5364cc7ebc24477e1fac625b73f8ce1ac9b8ca6caf577470ddf7531fb702` |
| Emitted Runtime | `89bed3ace4471c21892169f022201dcf33d09c486ea63d71af730d78c0441da2` |
| Primary source-fixture PE | `92e436dd9c22c55037ba8e3694c07470dfa727bc6307510ab35f317d0dbc7533` |
| Primary canonical C03 | `faf9461f353cdc0aab025068ea92ee70ee83d66010493b19d1d5088984fccea4` |
| Common 120-input native/ordinary/compact output | `801dabe80f7ee5d2b9176391d72ebb30a021916f679b4594e1dabdcf92fed7af` |

The emitter recipe is `r4-c03-emitter/3-values`; the Runtime recipe fingerprint is
`37855905369d476512e6007d8a68876d4d28d925047ca47df7e14883726b4855`.
The recipe includes the complete consumer and Runtime sources, Contracts and
verifier identities, Babel parser/generator versions and printing variant. Layout
code resides inside that Runtime source closure. It is not an unbound imported
helper. The registration descriptor and transaction API from
[static IL research](il-closure-validation-round4.md) remain in use.

Compiler revisions produced different fixture PE identities during development.
Each reported native comparison uses its actual stage PE. Earlier PE observations
are retained with their own identities; they are not substituted for the final
PE's oracle. The first scalar publication is preserved separately.

## 2. Actual entries and observations

The fixture's definitions are ordinary managed structs:

- `Holder`: Object Ref, Int32 N, Boolean Flag; raw Sequential, Pack 0.
- `Pair`: Byte Tag, Holder Left, Holder Right; raw Sequential, Pack 0.
- `Alias`: Object A and B at declared offset 0, Int32 N at offset 8; raw Explicit,
  Pack 0, declared size 16.
- `GenericHolder<T>`: T Value and Int32 N; raw Sequential, Pack 0. The executed
  local type is the exact closed `GenericHolder<Object>` instance.

Each primary entry receives `(Object first, Object second, Int32 n)` and returns
an Int32 observation of its fields and reference comparisons. Inputs use same
reference, distinct references, null first and both null, each at five Int32
boundary values. The native and JavaScript hosts each create their own objects;
`{"$ref":"a"}` denotes repeated identity within one request. There is no attempt
to compare object addresses between processes.

| Entry | Observed managed behavior | Inputs |
|---|---|---:|
| LocalCopy | Copy Holder; change the copy's N, Flag and Ref; original fields remain independent while copied reference identity is initially shared | 20 |
| NestedCopy | Copy nested Pair/Holder values; change nested N and Ref; distinguish original and copied storage and retained referents | 20 |
| AliasCopy | A and B share one GC reference slot within a value; copying the value creates independent slot storage | 20 |
| MethodCopies | Static by-value argument and return boundaries; helper changes do not mutate the caller's original value | 20 |
| LocalReference | Short-lived local/field addresses and exact Int32 indirect store; whole-value field updates remain visible through their location | 20 |
| GenericCopy | Closed generic owner and substituted Object field; copying preserves referents but separates value fields | 20 |

The first real import stopped at `ldloca.s`. After the first working stage,
MethodCopies still refused parameter addresses and LocalReference still refused
`stind.i4`; those failures were retained before adding their mechanisms. The final
six entries are not an extrapolation from the first two.

A separate two-method fixture reads previously unwritten N/Ref/Flag after default,
then retains a field location while `initobj` resets the entire containing local
and writes through that location. Its five native/ordinary/compact results are
`[2,12,2,12,2]`. Its PE is
`49d0b2313f8cffd800d81aeef000e18a74c654ca74fbb31bb9b75fe7c981abba`,
canonical C03 is
`407daa7d5d02ef181d050babbc9a84d1b0a89a2cf55c0c713190abde9a1705e3`,
and common output hash is
`a66c0cf6041de328ac528fe25fbf2c649ced82c0c75630dba57a20701629e8e8`.
Independent execution reused the frozen oracle/runner and confirmed the same PE;
it is not a claim that another oracle implementation was authored for these five
requests. They remain separate from the primary 120.

## 3. Public C03 lowering and one Runtime registry

The optional request profile is `r4-static-values-c03`. Omitting it retains the
existing scalar profile. Admission is an explicit finite subset, not a claim of
all C# value, generic or managed-reference operations.

| Actual IL / semantic boundary | Public representation and generated behavior |
|---|---|
| `ldloca`, `ldarga` | LocalExpression or ParameterExpression with Location category and the referent's exact TypeId; generated cell access retains the actual local or by-value parameter |
| `ldflda` | FieldExpression Location, with exact module-qualified field owner and closed type arguments; nested locations retain the containing cell |
| `ldfld`, local load | LoadExpression; nonprimitive value loads have CopyRequired, reference and scalar loads do not |
| `stfld`, local store | StoreExpression with exact value/location type; value stores have CopyRequired |
| `initobj` | TypeOperationExpression Default followed by Store to the same exact location |
| Value argument / return | Explicit CopyExpression at the by-value boundary; the verifier checks the required copy boundary |
| Exact Int32 `ldind.i4` / `stind.i4` | Load/Store of the existing Location chain; no alternate pointer interpreter |
| Object equality | Typed reference equality, retaining null and same-object behavior |

The primary C03 contains seven Default nodes, five CopyExpression nodes, 123
copy-required loads and fourteen copy-required stores. These flags affect the
emitted operations: copying duplicates the value's bytes and reference-slot map
while keeping the referent objects themselves shared. The consumer does not
silently replace every assignment with an unrelated universal cloning policy.

Raw TypeLayout Kind, Packing, DeclaredSize and field offset declarations are
preserved from PE metadata. In particular, Sequential with GC fields remains
Sequential in C03 even when the target derives managed Auto placement. The
Runtime's existing exact type registration entry owns the closed layout cache.
The same entry supplies field ownership, generic substitution and cctor identity;
there is no second permanent type registry for the new storage mechanism.

The derived representation uses byte storage for nonreference data and explicit
reference slots for managed referents. The target's eight-byte GC slot is an
abstract managed layout decision, not a statement about V8's physical object
representation. Nested field views refer to the containing storage. A whole-local
reset remains visible through its previously obtained field location. Boolean
stores require Boolean values and write canonical 0/1; loads return Boolean
values. Noncanonical raw Boolean bytes remain outside the profile.

The separate verifier reconstructs closed value geometry from public declarations:
primitive widths, nested alignment and extent, Sequential-with-GC selection,
Explicit slot alignment and GC/non-GC overlap. It does not call the JavaScript
layout component or consume measured native offsets as its answers. Ordinary and
compact output contain static functions and lowered block control flow; no
universal IL instruction dispatcher is introduced.

## 4. Retained admission failures and repaired invariants

Independent review of the first runnable publication found five genuine false
acceptances after recomputing module semantic hashes:

1. A readonly instance field could be written by an ordinary method.
2. The root RegionBody lifetime could disagree with its locals.
3. ReturnStatement could consume an Int32 Location without Load.
4. IfStatement could consume a Boolean Location without Load.
5. ConvertExpression could consume a same-typed Location without Load.

The return-location mutant actually passed the then-current verifier and consumer.
Its generated LocalCopy returned zero for all twenty requests while the native
results were nonzero; NestedCopy's twenty requests remained unchanged. Its
canonical bytes, old verifier/consumer and observed consequence are retained.

The repair applies Value-category requirements to all admitted value consumers,
including conversions, calls, arithmetic, copies, stores, declarations, returns,
conditions, switches and evaluation statements. Locations are admitted only at
the appropriate location operations. RegionBody and local lifetimes must agree
within the supported single-lifetime profile. Writeability is checked through
nested field locations. Instance readonly writes are rejected because instance
constructors are not admitted. A static readonly write is allowed only in its
exact owning type's verified static constructor.

Two further malformed C03 layouts, an unaligned GC field and GC/non-GC overlap,
were initially accepted by a verifier that checked only declaration structure.
Their actual successful verification was retained. The final independent geometry
check rejects both before JavaScript emission. Required effects also remain part
of C03 admission: the shared division/remainder corrections and their real
exception observations are recorded in
[numeric validation](numeric-validation-round4.md).

The independent 22-control set contains one legal case and 21 invalid cases.
It succeeds against the original first-stage canonical input and against the
final canonical input; these are the same controls replayed across versions,
not 44 distinct controls. Five new value/closure/copy controls cover the two GC
layouts, a missing layout dependency, a wrong dependency revision and omission of
the profile's explicit argument-copy boundary. Eight additional controls remove
Throw from the eight numeric operations and are rejected. Those last eight are
also accounted for by the numeric study, not new value cases.

Generic names exposed a test-writer issue: Python JSON escaping differed from the
actual System.Text.Json wire encoding. The final mutation workflow deserializes
and serializes the real public records, recomputes every changed module hash,
and then invokes the verifier. Its positive roundtrip is byte-identical to the
final canonical input. A stale or differently encoded hash is not counted as a
semantic rejection.

## 5. Layout dependency closure across modules

A new real three-assembly fixture has App call Middle.Factory, whose Outer value
contains a Leaf value from the third assembly. Five Int32 requests agree in native,
ordinary and compact execution. Its canonical hash is
`35e902ab166422a428d37a0a4fcadf16d32c5d11faa132ae98f3487dbf4771e9`;
its common output hash is
`668af2037ce48ea99968e036370709b9fe010cbdd121f10217de7862693d1fec`.

The first generated descriptor listed App → Middle but omitted Middle → Leaf.
Installing only App and Middle incorrectly committed; execution then failed when
the Runtime needed Leaf's layout. This was a real publication/registration defect,
not just a graph-diagram omission.

The repaired producer records TypeShape dependencies for value types consumed by
field declarations, signatures and body type uses, including closed type arguments.
The verifier independently traverses the public type/field graph: each referenced
foreign struct must have one matching definition/layout, correct arity, a required
TypeShape edge and a matching provider revision. For this bounded study,
RequiredContent conservatively binds the provider's exact PE hash. It does not
claim the smallest possible field-layout-only invalidation key.

The consumer derives RequiredModules from those public dependency records. Missing
Leaf now fails transaction commit. Rollback clears all staged modules and poisons
the generation, and subsequent managed calls are refused. Independent checks
confirmed this for both printing variants. The existing loader/manifest validation
continues to bind the actual emitted descriptor and source recipe.

## 6. Review, affected regression and remaining boundary

The integrated independent review is identified by
`9a4d57847809aea1ca2d38ca159af84a25563befe25ff3f58ab9eb2a75ab56fa`.
The supplemental default/location re-execution is
`b60db53263d5acac280d66d449a50f3234543e11ea92eac6130e28f250ce7cbc`.
All eleven sealed shared assets remained unchanged during independent execution.

Affected replay covers the current 64 BCL members and 3,210 requests, the two
existing source fixtures' ten requests, registration transactions, current C03/IL
controls, and the loader/generation/worker boundary. The local replay retains
the 23 existing canonical mutants, the compatible-but-wrong return case and two
proof identity controls: all 26 refuse. Six existing malformed-PE controls and
the separately classified valid EH profile gap also refuse without publication.
All eight registration-transaction controls pass. The affected source replay is
`18806c3e9a487436b16e897b165e2d340995f8ab9534253880f3c3129716e102`;
the 26-control report is
`ec49f105b010f498f09d8d2d036fece7eb604ed64e80e3318e2346988448a228`. The BCL review again compares
actual native execution, both JavaScript variants and separately computed
mathematical expectations; it adds zero members. Its report is
`f4bc9eeec79dd52330290c5a42335de21e9a8c07a38e1ff1adfd0741c19d09a8`.
[The BCL record](bcl-closure-round4.md) preserves prior and current publication
identities. [Numeric validation](numeric-validation-round4.md) owns its additional
same-PE arithmetic and evaluation-order evidence. [Toolchain execution](toolchain-validation-round4.md)
owns the affected loader/generation and Worker observations.

Three additional valid compiled programs execute successfully on .NET but remain
explicit profile refusals: a managed-reference value crossing a CFG merge, a byref
call parameter and a byref return used by its caller. Their five native results
are retained under PE
`2ab2fef3a6ea1d364be0ed3575c5dcdf3d0585f857a24569891c2be864589c06`.
They are not classified as malformed CLI. The accepted short-lived local locations
do not establish general escape analysis, ref-safe contexts or arbitrary byref ABI.

Still outside this publication are constructors/newobj, class instance fields and
virtual dispatch, boxing/unboxing, arrays, pointers, ref-like/inline-array values,
Span/MemoryMarshal, EH and async/Task execution, and general open generic value
operations. The layout profile admits Object/String reference-slot kinds; these generated
fixtures observe Object slots. Closed GenericHolder<Object> does not establish
every possible T, a generated String corpus or every generic constraint. The verifier checks semantic consistency of the supplied C03 and its
revision claims; it does not independently reopen each PE to authenticate every
extracted metadata fact. Product implementation remains planned-candidate work.
