# Round-four managed-reference layout and value storage

Status: bounded, independently reviewed component research on Linux x64 and
Node. Product implementation remains
unauthorized. This study extends the questions left by
[round-three layout validation §30](language-validation-round3.md#30-physical-size-finite-discovery-and-on-demand-closed-layouts).
The earlier accepted factory remains limited to owned, reference-free,
non-byref-like Sequential generic values. None of its 242 native / 484 generated
behavior requests is rerun or credited to this increment.

The new result is **actual compiled PE metadata → published TypeLayout records →
a separately authored layout/storage component**, checked against actual .NET
execution. The JavaScript scenarios are authored component clients. They are
not translated C# method bodies, complete public BoundModules or proof that the
current static-IL compiler accepts reference/struct operations. The
[round-four scalar IL compiler](il-closure-validation-round4.md) remains frozen
and its explicit profile refusals remain in force.

## Source and execution identity

The official Runtime algorithm is read at fixed MIT-licensed revision
[`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`](https://github.com/dotnet/runtime/tree/deae2e32bf0e018e09d64597b7c59b62b73bb3ce).
The fetched files match their exact Git blob identities; no old experimental
implementation is reused.

| Source | Required algorithm or limit | Exact Git blob |
|---|---|---|
| [methodtablebuilder.cpp](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/vm/methodtablebuilder.cpp) | PlaceInstanceFields selects managed Auto for Sequential types with GC fields; HandleAutoLayout partitions and places fields; ValidateExplicitLayout and CheckValueClassLayout validate aligned OREF overlap; final GC-containing value size is pointer-aligned | `f8e9ef66c54c10795d43c13d04ce9e150585b370` |
| [classlayoutinfo.cpp](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/vm/classlayoutinfo.cpp) | Child physical size/alignment, nested GC facts, Sequential/Explicit placement and declared-size handling | `10c037e9ddf3671d74c12e77370da3cc3ffdf2fb` |
| [MetadataFieldLayoutAlgorithm.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/tools/Common/TypeSystem/Common/MetadataFieldLayoutAlgorithm.cs) | Readable TypeSystem counterpart for field categories, Auto placement, explicit alignment and generic-layout refusal; this source inspection is not a Native AOT execution | `5a85030e78ee8b644527f74344293bd0a8a365be` |
| [field.h](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/vm/field.h) | FieldDesc real-offset limit excludes the seven reserved values below FIELD_OFFSET_MAX | `96f372b10b8ceef4944a3157dc4662d5e0d9637d` |

The executed SDK is 11.0.100, runtime 11.0.0, explicit C# 15 and Linux x64.
`dotnet --info` reports SDK/host commit `297acf930f`; the source authority above
is recorded separately and is not relabeled as that host's byte identity. The
shared 807-type Contracts binary is
`4ce13a70956f425e6f1a837f7a27c11c2354d647bd594f95b1a663b956ba10c3`.
The public declaration candidate remains 0.4.0; C03 remains wire 0.2.

The final source fixture PE is
`02b235f7cefaf08a4852ba2f587e93815c467f9570e26b7e9a9cdc7e08e22375`;
its portable PDB is
`ef7a54677f6de64a96832857e1490f934782a3acc71d47b7296ed5243be87cd6`.
The metadata reader/probe assembly is
`c6a943a9503f854d194061ec77bb1255b1d7e2f26a80e7bbbed984785dd255ef`.
The candidate after its admission repair is
`f13f9550badfd33921318b7b104a6c8ead221d3e307430bb89158364e58cfec3`;
the later Boolean typed-load/store repair is
`2a76e7e685f13e55ada2a21b1d3ef523fabdf50c27feea13ea4fcea43df9bdb3`.
The earlier candidates and their actual failures retain separate identities.

## Real metadata and two native offset procedures

Compile the fixture with the SDK's real C# compiler to a deterministic PE/PDB.
Read TypeDef layout attributes, ClassLayout size/packing, FieldDef tokens,
signatures and explicit offsets from that actual PE. Reflection supplies closed
generic substitutions for loadable instances; the invalid explicit declarations
are decoded directly with PEReader/MetadataReader, so their CLR load failures do
not prevent inspection of their declaration facts.

The metadata transport includes exact scoped module/type/field identities and
actual instances of the published `TypeLayout`/`FieldLayout` records. Its extra
closed-type directory is a private component envelope, not a new C03 schema.
It contains no measured size, managed offset, alignment or GC-slot answer. The
component derives those values from declaration facts and the pinned rules.
The producer is trusted to extract those facts from the named PE correctly.
The model does not reopen the PE or independently authenticate the supplied
peSha256, MVID or Contracts identity. Its structural controls therefore do not
establish complete untrusted-metadata admission or production C03 integration.

The native oracle measures `Unsafe.SizeOf<T>()`, the `Unsafe.ByteOffset` stride
between two elements of a real `T[]`, and every instance field's managed offset.
The general field probe emits a small DynamicMethod that computes the difference
between a boxed value's unboxed base and its `ldflda` field address, without an
intervening call. A separate compiled C# procedure uses typed byrefs and
`Unsafe.ByteOffset` directly for 33 fields across eight of the values. Both offset
procedures agree. `Marshal.OffsetOf` is not used as a substitute for managed
Auto layout.

There are 22 positive closed value instances, 74 field size/offset observations,
22 native array strides and one additional `Unsafe.SizeOf<Cell>()` reference-slot
observation. The latter is eight bytes, not the heap allocation size of a Cell
object. Native `IsReferenceOrContainsReferences<T>()` checks whether each value
contains managed references. Derived GC-slot locations follow the actual typed
field graph; this experiment does not read the runtime's private GCDesc bytes or
claim a GC write-barrier stress test.

## Reconstructible fixture shapes and observed geometry

Use a reference class `Cell` with one mutable Int32 Value. The following field
lists are declaration order; generic substitutions are resolved before choosing
the managed placement algorithm.

| Definition | Declared fields and metadata |
|---|---|
| SeqRefs | Sequential: Byte A, Cell R, Int32 N, Object S, Int16 Z |
| PackedRefs | Same fields; Sequential, Pack=1, Size=80 |
| AutoRefs | Same fields; Auto |
| AutoScalars | Auto: Byte A, Int64 L, Int16 Z, Int32 N |
| ScalarPacked | Sequential, Pack=1: Byte A, Int64 L |
| NestedRefs | Sequential: Byte A, SeqRefs Inner, Int32 N, Object R, ScalarPacked Tail |
| RefOnly / Empty | Sequential with one Object R / no fields |
| Pair<T> | Sequential: Byte Head, T First, T Second, Int16 Tail |
| PackedGeneric<T> | Sequential, Pack=1, Size=77: Byte Head, T Value, Int16 Tail |
| ExplicitRefs | Explicit, Size=17: Object R at 0, Int64 N at 8, Byte Tail at 16 |
| ExplicitAlias | Explicit, Pack=1, Size=9: Object First and Object Second both at 0, Byte Tag at 8 |
| ExplicitNested | Explicit, Size=40: SeqRefs Inner at 0, Object Overlay at 0, Int32 N at 32 |
| ScalarUnion | Explicit, Size=8: Int64 Bits at 0, Int32 Low at 0, Int32 High at 4 |

Close both generic definitions over Object, String, Int32, SeqRefs and
ScalarPacked. These ten values plus the twelve nongeneric values form the
22-value positive set. The complete native and component geometries agree.

| Value | Size and array stride | Actual offsets in declaration order | Derived GC slots |
|---|---:|---|---|
| SeqRefs, PackedRefs, AutoRefs | 24 | 22, 0, 16, 8, 20 | 0, 8 |
| AutoScalars | 16 | 14, 0, 12, 8 | none |
| ScalarPacked | 9 | 0, 1 | none |
| NestedRefs | 56 | 12, 16, 8, 0, 40 | 0, 16, 24 |
| RefOnly / Empty | 8 / 1 | 0 / none | 0 / none |
| ExplicitRefs | 24 | 0, 8, 16 | 0 |
| ExplicitAlias | 16 | 0, 0, 8 | 0 |
| ExplicitNested | 40 | 0, 0, 32 | 0, 8 |
| ScalarUnion | 8 | 0, 0, 4 | none |
| Pair<Object> and Pair<String> | 24 | 18, 0, 8, 16 | 0, 8 |
| Pair<Int32> | 16 | 0, 4, 8, 12 | none |
| Pair<SeqRefs> | 56 | 2, 8, 32, 0 | 8, 16, 32, 40 |
| Pair<ScalarPacked> | 22 | 0, 1, 10, 20 | none |
| PackedGeneric<Object> and PackedGeneric<String> | 16 | 10, 0, 8 | 0 |
| PackedGeneric<Int32> and PackedGeneric<ScalarPacked> | 77 | 0, 1, 5 / 0, 1, 10 | none |
| PackedGeneric<SeqRefs> | 32 | 2, 8, 0 | 8, 16 |

The important distinction is observed directly: PackedGeneric<Int32> respects
Size=77, while the same definition closed over Object has size 16. Metadata
Sequential/Pack/Size alone cannot select the managed layout for a closed generic
value. Sequential values containing GC references switch to managed Auto;
the original Sequential declaration remains unchanged in public TypeLayout.

## Derived placement and GC-slot rules

For the bounded value-type profile, resolve each closed field type first. A
reference field occupies one eight-byte OREF slot; a nested value contributes its
complete physical extent and all of its translated GC slots. Keep canonical
type identity independent of an equal physical geometry. Cache only a completely
validated result and return copied diagnostic snapshots.

For managed Auto, partition fields into direct references, non-reference
primitive fields by size, and nonprimitive nested values. Place descending-size
scalar groups; in the pointer-width group, place direct references first.
Preserve metadata order within each category. Place nested value fields last,
using the child's actual alignment, with pointer alignment for GC-containing
children. This value-type profile has no inherited class prefix; the upstream
algorithm's parent-hole optimization is not claimed by this component.

Round a small Auto value to the next power of two. Above pointer size, a
GC-containing value rounds to pointer alignment; other Auto values use the
source-defined aggregate alignment. Ignore Sequential Pack/Size when GC fields
select Auto. Do not confuse a child's extent with its alignment: the packed
nine-byte child remains alignment one, while the nested GC child requires eight.

For Explicit, retain every actual metadata offset and validate the complete byte
classification. OREF starts must be pointer-aligned; a GC-containing nested value
must also begin on a pointer-aligned boundary. An OREF region may overlap only
another OREF region. A nested value contributes non-reference classifications
for its other bytes, including padding. Repeated OREF fields at one offset use
one physical slot. Numeric overlays may share ordinary bytes. Apply declared
Size and field extents, then round every GC-containing value's final extent to
pointer size, including when declared Size is nonzero.

The actual CLR rejects four separate original declarations with
TypeLoadException: Object at offset zero overlaid by Int64; Object at offset one;
SeqRefs at offset one; and an Explicit generic definition. The component decodes
the same raw declarations and rejects all four at the corresponding alignment,
overlap or generic-profile rule, leaving no accepted parent layout cache row.
The legal Object/Object overlay demonstrates that rejecting every overlap would
also be wrong. Its CoreCLR acceptance does not assert verifiable IL or permission
to reinterpret managed references as physical pointer bytes.

A deliberately naive extension treats Sequential metadata literally and omits
Explicit's final GC stride rounding. It produces twelve incorrect sizes/offsets
or overlap refusals on these legal values. This is a rejected proposed extension,
not a defect attributed to the earlier accepted reference-free factory, which
correctly excluded these inputs.

## Value copying, aliasing and raw-byte boundaries

The component stores non-reference bytes separately from a map of strong
reference slots indexed by the derived physical offsets. It never serializes
an object reference into numeric bytes. Copying a value duplicates its byte
storage and slot map, while each reference slot retains the original referent.
Nested value loads/stores copy the nested extent; field locations and unboxed
payload locations retain shared storage. Two independent boxing operations create
distinct boxes, and unboxing checks exact closed type identity.

Eight actual C# methods in the same PE supply complete native result records.
Separately authored component clients perform the corresponding storage actions:

| Behavior | Complete result or discriminating observation |
|---|---|
| Direct value copy | Original/copy Int32 values 7/20; shared Cell mutation becomes 13; replacing the copy's R does not replace original R; S still shares its referent |
| Nested value copy | Inner Int32 values 3/30 and packed Int64 values 123/321 are independent; Cell mutation becomes 8 and reference identity is retained |
| Array value load, element location and boxing | Scalar records 4, 12, 9, 24, 4; two boxes differ; the boxed reference still equals the original referent; shared Cell becomes 5 |
| Explicit direct reference alias | First and Second remain equal within each copy; writing copy.Second changes copy.First; the original retains its earlier object and both tags remain 7 |
| Explicit nested reference alias | Writing Overlay changes Inner.R in the same value; copying then changing Inner.N gives 7/9 while Inner.S retains reference identity |
| Numeric union copy | Original Bits=1234605616436508552; copy Bits=1234605617868164317 after Low changes; High remains 287454020 |
| Raw byte view over SeqRefs | Native MemoryMarshal.AsBytes and the component both refuse with ArgumentException and the complete reference-containing-type message |
| Equal layout, distinct generic identities | Pair<Object> and Pair<String> each occupy 24 bytes but their Type identities differ; unboxing the latter as the former throws InvalidCastException |

These are component comparisons, not eight generated C# executions. Bytewise
cloning alone would lose references; deep-cloning reference objects would break
identity; reusing one mutable aggregate would break value copies; independent
named JS properties would break the tested Explicit aliases. The derived slot
representation handles these observations without granting unrestricted raw
access to a GC-containing aggregate.

## Admission failures, repair and remaining integration

The first component candidate really accepts five invalid transports: wrong
profile, a dictionary key inconsistent with its type record, module scope
inconsistent with that framed key, duplicate numeric type IDs, and a damaged
field key. Its preserved source hash is
`3babe26513459667a880dd6086f9e3a96a6932be351cadaa3a9f65c076b2bddd`.
The repair validates the full framed module/type/argument/field joins and global
type-ID uniqueness before resolving layouts. The shared UTF-16 framing protocol
is retained; delimiters inside components do not become separators.

All fifteen unchanged malformed-transport controls now reject. The other ten
cover unknown/missing child types, mismatched child type IDs, nil and 2^32-wrapped
FieldDef tokens, mismatched public FieldId rows, invalid Pack, negative Size,
byref-like profile refusal and reordered fields. A positive snapshot-mutation
control confirms that a returned diagnostic row cannot mutate the cached row.
These controls remain distinct from the four real CLR TypeLoad failures.

The retained metadata bytes hash to
`47d220951fb5b810900d512470ceee90bc5bf95ea04cc281f4ba9aba73536dc6`;
complete native observations to
`0e7fab964415728da6ae1542b3388b6727ed15f1d6490c099ab2614070aa278e`.
The shared scalar compiler, Contracts, verifier, consumer and Runtime hashes
remain unchanged throughout.

### Independent extension and the Boolean failure

The independent reviewer runs a fresh native probe and repeats the original
23 observation rows, 74 field geometries, 33 compiled field-offset comparisons,
eight behavior methods and fifteen repaired refusals. Seven additional malformed
inputs also refuse: a missing child with an internally consistent field key,
zero type ID, a noncanonical framed-key length, duplicate own FieldDef token,
unknown layout kind, oversized declared Size and a negative Explicit offset.

The reviewer then actually compiles six additional C# shapes and an independent
typed-byref offset procedure for their 22 fields. The resulting new PE has 28
positive value instances plus one reference-slot row, 96 field geometries and
55 directly compiled offset comparisons. All geometries agree with the component.
The 29/96/55 totals include the original 23/74/33; those two totals must not be
added. The semantic increment is six shapes, 22 fields and one Boolean behavior.

| Added definition | Actual fields/metadata | Native size; offsets |
|---|---|---|
| BoolRefs | Sequential Boolean Flag, Object Ref | 16; 8, 0 |
| AutoInt3 | Auto with three Int32 fields | 16; 0, 4, 8 |
| AutoBytes9 | Auto with nine Byte fields | 16; 0 through 8 |
| AutoNested | Auto with two ScalarPacked fields | 18; 0, 9 |
| PackedRefs2 | Sequential Pack=2, Size=33; Byte A, Object R, Int16 Z | 16; 10, 0, 8 |
| ExplicitPadRefs | Explicit Pack=1, Size=33; Object R at 8, Byte A at 0, Int16 N at 24 | 40; 8, 0, 24 |

Its new BoolFlow method exposes a genuine semantic failure after geometry has
passed: .NET returns `[true, false, true, true]`, while the candidate returns
`[1, 0, true, true]`. The reference identities are correct, but a UInt8 storage
codec is not a Boolean typed load. The preserved independent failure report
belongs to the `f13f9550…` candidate above.

The repair accepts only Boolean values at that typed store, writes canonical
zero/one bytes and returns false/true at the typed load. A nonzero/non-one raw
storage byte is explicitly refused as outside this profile; no general
noncanonical Boolean-memory behavior is claimed. The owner's unchanged original
geometry/eight-behavior cases pass again, and BoolFlow now matches its complete
native record. Additional controls check default false, numeric-value rejection
at a Boolean store and refusal of a raw byte value two. Independent replay of
the unchanged additional PE/native records passes with the final candidate:
29 geometry rows, 96 field observations, 55 compiled offsets, the complete new
Boolean record and all seven added structural refusals. The original eight
behavior methods were independently compared in the baseline publication; the
additional comparison is the ninth distinct behavior, not another eight counted
as new features.

The independent additional PE is
`ab6b3eece5f175da76fd81d1f177630927956d4b2a53a92467fb4a31565104ea`.
The preserved failing review is
`460d732e81854fd3a9cbef6e7739a02f541299baf79e203d2d507c5f8a300eb3`;
the passing review after the Boolean correction is
`a9cd27a11a7b319078514b0a32a509fd506c5fe10b77862e5f8a64ebee62a664`.
This is acceptance of the stated component and structural-control boundary,
with a trusted PE extractor; it is not full compiler or metadata-verifier acceptance.

Integration must preserve the public metadata/derived-runtime distinction.
`TypeDefinition.Layout` contains the original declared kind, Pack, Size and field
offsets; a runtime closed-layout descriptor contains derived physical placement
and GC slots. `LoadExpression.CopyRequired`, `StoreExpression.CopyRequired`,
`CopyExpression` and the Runtime CopyPolicy select the shared value-copy mechanism.
A separate layout-specific duplicate type registry is not the product design.

Use FieldDefinition.Origin and its exact scoped SymbolReference for metadata
diagnostics. BinaryOrigin.MethodToken remains a method token; a FieldDef token
must not be written into it. When an imported field load/store/copy is eventually
generated, retain that actual method's IL origin through the generated operation.
This component supplies no source-map, debugger or breakpoint evidence.

The new static-IL importer still needs actual struct/reference loads and stores,
by-value boundaries, boxing/unboxing, arrays and their lifetime/type checks before
these scenarios can claim C# → IL → public C03 → JS execution. General class
inheritance, universal runtime-created generic layouts, external opaque child
layouts, byref-like/pointer/function-pointer fields, InlineArray in the new GC
profile, enum/custom-layout combinations, noncanonical Boolean storage and all
other hosts remain separate obligations. No Browser, Native AOT, BCL-member,
whole-language or product acceptance is inferred.
