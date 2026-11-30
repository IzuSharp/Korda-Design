# Round-four generated arrays, closed caches and reference identity

Status: bounded research on the fixed Linux x64 runtime and Node. Product
implementation remains unauthorized. This increment imports actual managed IL
into public C03 RegionBody, verifies that representation in a separate process,
and prints static ordinary/compact JavaScript. It extends the shared compiler and
Runtime from [generated values](runtime-generated-values-round4.md); the earlier
layout component and historical collection experiments retain their own scope.

The original cache/storage/cross-module preparation now executes **20 roots and
50 observations** through this public route. Independently authored fixtures add
56 array/storage observations, 21 address-timing observations and 15 String
identity observations. A String output boundary adds three observations; a
closed-generic entry repair adds four. These are **149 observations across eight
publications**, not 149 BCL members or one combined program. Native execution and
both JavaScript formats agree for each publication's actual PE.

The BCL provider join, original MethodDef bodies, closed cache traces and member
accounting are maintained in [the array-cache review](bcl-array-cache-round4.md).
Array.Empty and Enumerable.Empty already have historical B07/B11 evidence; this
public-C03 integration adds no new key to that historical union. Their private
initializer and IL instructions do not become additional public members.

## 1. Fixed execution and artifact identity

The execution target remains SDK 11.0.100, runtime 11.0.0, C# 15 and Linux x64.
The 807-type Contracts assembly remains aggregate candidate 0.4.0, C03 wire 0.2.
No public record is added or duplicated. The optional profile is
`r4-static-arrays-c03`; the preceding scalar and value profiles remain separate.
The emitter recipe is `r4-c03-emitter/4-arrays`.

| Frozen candidate-2 asset | SHA-256 |
| --- | --- |
| Contracts DLL | `4ce13a70956f425e6f1a837f7a27c11c2354d647bd594f95b1a663b956ba10c3` |
| Producer DLL | `ac241e33ee127df4a9d7971ffd6428bd23aeb1f90b23f4907f749f6b6a9f7355` |
| Independent verifier DLL | `2e8217c1e09d7e26bd146c8c2503c0218a3f865c3d1da53350aea9e123155085` |
| C03-only consumer source | `cd24351538c7b449d3150d18dba1f8b347e845b6513573b76e8a00aff55ba0d1` |
| Shared Runtime source | `33ccfe8a75f2bd666ca2c171128ba35cd82b354bd1233967cd6a60e857fbddaa` |
| Emitted Runtime | `fd7ccd5984771da79b17c985cf167276dd042847abc872d36b834fe54bd2fa39` |
| Public Wire/protocol helper source | `03b2b6455fe4447299b270fe765a26fccf41deed4bc9e354c6ce1385d543c763` |
| Explicit mutation rehasher DLL | `6f3c1663481ff6f3c725fdd9cb8a135fea4479e7606ae6d0fe7cbb42f198b37a` |
| Candidate-2 seal | `ac6f0b2adbc370bc17855fb9936a12840d05fe8be466be12df5f203cb28c5022` |

The ordinary, compact and Runtime recipe fingerprints are respectively
`c0ac68364176b73bf2dc804d4a74acbf7f44b852bca2220cec3112119045fe42`,
`22c27cd58fbaaf6c89bd47ac98f943b8b91401a1f1dbf63cd3b48bfd0a7cbda8`
and `88aad3c5b1fb08578d53749ce8c21bdea644db7d786805db20125e0d7354d80a`.
The seal binds eleven core assets plus six rehasher source/binary/configuration
assets. It also records every actual module PE, MVID, public semantic hash and
stage output. The fixed CoreLib PE remains
`44c059630500c14dff53fea4d8f9fa7b52bc4a2311787ec04d9ec631cfdf1974`.

New optional request `Assemblies` entries preload exact existing provider PEs.
An already loaded assembly must match both full identity and file content; a
conflicting same-name revision is refused. This permits App/Left/Right tests on
the original preparation PEs without rebuilding them. The additional String and
closed-entry replay requests likewise select their original fixed PEs.

## 2. Actual import path and initialization policy

The first attempted original 13-root cache request stopped in its first IntLength
method at IL offset 5, `ldlen`. Both the omitted-profile and explicit value-profile
attempts exited without canonical C03. They did not validate all thirteen roots.
This observed blocker replaces the earlier source-based guess that signature
decoding or newarr would necessarily fail first.

After array instructions were admitted, a conservative static-call closure
pulled Enumerable's BeforeFieldInit initializer and reached its unsupported
`ldstr`. That failure is retained. The selected target policy now initializes a
BeforeFieldInit type on static-field access; an ordinary static method call does
not by itself force that initializer. For a type without BeforeFieldInit, static
method entry still requires initialization. The earlier conservative schedule
was permitted by the CLI; it was not malformed IL. The distinction is also
explained by the [generic-closure study](bcl-generic-closure-round4.md#4-actual-bcl-field-and-initializer-closure).

Array.Empty imports its original `ldsfld; ret` body. Its exact closed
EmptyArray<T> owner imports the original initializer containing `newarr` and
`stsfld`. Enumerable.Empty imports its original call to Array.Empty. Runtime
operations provide general allocation, storage, type checks and initialization;
they do not recognize these BCL names and substitute authored implementations.
The separate App/Left/Right MethodSpecs resolve to the same CoreLib closed cache
when their element arguments agree. Int32, String, Object and the authored Atom
value have distinct closed cache owners. Actual cache initializer counts are
four, one and two in the three original publications; static discovery is not
counted as execution.

## 3. Public C03 lowering and shared storage

Array identity encodes vector versus multidimensional form, rank and recursive
element identity with the existing length-framed tuple protocol. The accepted
shape is an SZ vector of rank one. A multidimensional rank-one shape is not
silently merged with that vector. An array type declaration has no fabricated
fields, methods, generic binder, value layout or static initializer.

| Actual IL operation | Public representation and required semantics |
| --- | --- |
| newarr | NewArrayExpression with exact element/result ArrayShape, one integer length, no authored initializer list; Allocate and Throw |
| ldlen | IntrinsicExpression with `IntrinsicId("korda.il", "ldlen", 1)`, one value operand, NativeUInt result, Read and Throw |
| ldelem/stelem in the admitted typed subset | ArrayElementExpression Location plus typed Load/Store; exact receiver element, one index and bounds/null checks |
| ldelema for admitted value elements | ArrayElementExpression plus an ordered `korda.il/ldelema.check/1` intrinsic at the address-producing instruction |
| Value element load/store/copy | Existing CopyRequired, CopyExpression and value storage rules; no reference alias used in place of a value copy |
| Reference conversion | Explicit admitted reference conversion: exact type, Object, SZ reference covariance, or the exact CoreLib IEnumerable<T> array interface case |

The versioned intrinsics use the existing public operand/metadata model. The
verifier checks authority, name, version, operand count, operand categories,
result type, effects and equality of outer/inner ExpressionInfo. A helper name
alone does not admit an operation. [ldlen's documented result](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.emit.opcodes.ldlen?view=net-10.0)
is native unsigned; any subsequent CLI conversion remains an explicit node.

Each managed array is a branded reference with a fixed element identity and
length, byte storage and explicit GC reference slots. Element geometry comes
from the same registered type/layout mechanism as ordinary values. Numeric
storage is zeroed; reference slots start null. Copying a struct element duplicates
bytes and slot storage while preserving referent identities. An element location
retains the actual array and index, so a previously obtained nested field location
observes a later whole-element reset. It does not retain a stale copied value.
Canonical Boolean fields use typed true/false loads and 0/1 storage.

Reference-array writes validate against the array's actual runtime element,
including writes through a covariant static view. Null is legal. A non-null
incompatible reference at a valid index throws ArrayTypeMismatchException;
out-of-range access fails before this type check. Native comparisons fix the
exception type, message and order for this target. Negative allocation lengths
throw OverflowException. The bounded allocator also imposes an explicit extent
limit; this is not a general out-of-memory parity result.

## 4. Evaluation order and the address-producing instruction

The importer materializes actual IL stack values in temporaries. For stelem,
array, index and right-hand value have already been evaluated when the store
checks its destination. In the independent side-effect fixture, a null array or
bad index therefore retains both Index and RHS effects: trace **12**. A negative
allocation length fails before either helper: trace **0**.

The [ldelema instruction](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.emit.opcodes.ldelema?view=net-11.0)
checks its address while producing it. For `Cell[].N = TouchInt(...)`, a null or
bad element index throws after Index but before the RHS: trace **1**. Successful
execution gives **12**. The explicit check intrinsic fixes this earlier point;
the later location consumer may repeat the check on the same captured array and
index. Generated operations do not change that array's length or element type.
This distinction is exercised by seven new behavior observations and fourteen
Reset/Trace observations, not inferred from stelem's results.

The 56-observation fixture also observes reference-containing Cell values,
independent default elements, whole-value copies, covariant Object/String stores
and a retained element-field location after whole-element default. Its 32
behavior observations and 24 Reset/Trace observations are reported together;
they are not 56 independently different algorithms.

## 5. String reference identity and explicit host boundaries

The initial generated String representation used JavaScript primitive strings.
Actual SameString and SameArrayString calls with separately materialized,
equal-text nonempty parameters produced **two wrong results**: JavaScript
reference comparison returned true where the fixed native JSON host supplied
two distinct managed String objects. Reusing one parameter and the native empty
String case were separate positive controls. The first failing generated output
is retained with SHA-256
`4ee109fdbe80473b3219078c0e7995ccd34d1250adc5009d3f73c568c1e07a94`.

The shared Runtime now exposes explicit `hostString(textOrNull)` and
`stringText(carrierOrNull)` boundaries. A private brand maps immutable carriers to
their text. Each nonempty host import creates a distinct managed reference; empty
imports use the Runtime's canonical empty carrier; null stays null. Reloading an
argument or storing/loading it through an array preserves the same carrier.
Only a declared String return boundary unwraps text. Object results are not
implicitly changed into primitive strings.

Method registration includes a parameter-type function. Runtime calls validate
its result, arity, method function arity and each supplied argument before
initializer/body execution, including unused parameters. Raw JavaScript strings,
forged carriers, another Runtime's String carrier and nonstring hostString inputs
are refused at this boundary. This closes the old-module bypass through missing
parameter metadata; the changed recipe distinguishes old cached module code.
Independent host review uses ten definitions in both formats, twenty observations.
The owner's twelve-control set overlaps it and is not added as twenty-four new
independent definitions.

The native reflection harness had a separate real defect: String JSON null was
converted into String.Empty. Three native-only CompareOrdinal controls originally
gave `[0,0,0]`, whereas direct native calls gave `[-1,1,0]`. The repaired harness
preserves null and reproduces the latter results. These are harness controls,
not generated String.CompareOrdinal coverage. The independent array oracle
handled String null correctly from its first fixture revision.

This host policy is specific to the tested JSON bridge. String literals,
interning, arbitrary JavaScript interop identity policy and the general String
BCL remain separate work.

## 6. Dependency content and entry admission repairs

The first array candidate passed its original execution inputs but independent
review found **eleven false admissions** among 23 controls. They involved a
foreign cctor alias, absent call dependency, wrong dependency content, forged
provider/consumer identities, dangling dependency origin, and five malformed
private entry forms. The old report is retained with SHA-256
`c597ad5a4ddfe89403f0e202a5a5602d85bf2051bc1baf2427ea6ac04b1641df`.
Actual consumer triage showed a missing Left dependency in emitted descriptors,
failed registration of a forged provider, entry-name redirection and silently
discarded generic arguments. Passing complete-bundle execution did not prove
correct partial-load metadata.

The repaired verifier independently enumerates actual public calls, field
references and type uses. Every call and field access needs an exact consumer,
provider, dependency kind and matching origin. Type dependencies include fields,
signatures, local/expression types and recursive array elements/closed arguments.
All edge consumers/providers must exist under their full module identities;
origins must exist and agree with the consumer when they carry a symbol. A type's
StaticInitializer must be its own method, and that method must independently
identify the same declaring type. Revision rows form a complete unique module set.

Candidate 2 uses private content policy `r4-c03-dependencies/2`:

| Dependency provider | RequiredContent domain |
| --- | --- |
| MethodBody | SHA-256 of UTF-8 `c03-region-body/0.2` + LF + canonical Wire serialization of the target public RegionBody |
| TypeShape targeting a field | SHA-256 of UTF-8 `c03-field-definition/0.2` + LF + canonical Wire serialization of its public FieldDefinition |
| TypeShape targeting a nominal type | Exact provider PE SHA-256 from its revision row, a conservative physical-revision binding |

The producer finishes all modules, fills these dependency contents, then computes
module semantic hashes. A body hash includes its ordinary OriginId fields but
does not include the independent origin table, dependencies or machine paths.
Recursive calls therefore introduce no recursive hash definition. The separate
verifier recomputes the same content from public records; it does not read the PE.
Raw IL hashes remain physical MethodDef evidence and are not interchangeable
with public body hashes. Candidate 1's raw-IL dependency domain requires rebuilding
under this policy. The unchanged public ContentHash record does not imply that
old private hash domains are compatible.

Ordinary-call body dependencies remain deliberately conservative. This result
does not claim the minimal signature/slot invalidation policy discussed in
[compiler IR](compiler-ir.md). The mutation tool's default operation recomputes
only module semantic hashes. Its explicit `--refresh-body-pins` mode updates
existing resolvable MethodBody edges before that step; it never creates missing
edges or repairs TypeShape contents. Wrong-content controls use the default mode.
Body-mutating semantic controls explicitly refresh valid incoming pins so that a
stale content hash does not conceal the intended semantic rejection.

Private entries now require unique nonempty names, exact keys/owners, static
unconstrained dispatch, correct closed type/method arity and closed substituted
signatures. The consumer preserves these arguments and resolves signature types
in the target module. A real `GenericEntry<Int32/String>.Next` fixture initially
failed all four JavaScript calls because entry arguments were discarded. The
same PE now gives `[1,1,2,2]` in native and both generated formats, with separate
closed static counters.

A separate **legal** alias, `__proto__`, previously disappeared from the ordinary
JavaScript object used as an export dictionary: thirteen entries became twelve,
and both formats failed the call. A dictionary without a prototype preserves the
alias and all thirteen entries; the same target returns zero. This is a positive
compatibility repair, not a malformed-input refusal.

## 7. Independent execution and admission evidence

| Publication | Roots | Observations | Values / exceptions | Canonical C03 SHA-256 |
| --- | ---: | ---: | ---: | --- |
| Original cache | 13 | 28 | 28 / 0 | `635ccf965d5d6309228168dce62c99468c61f5bf49e11cdf23ab5a9652d49625` |
| Original storage | 5 | 18 | 10 / 8 | `e53fe9839111b6d08ca3c77d7e88fad70325e16fd9ae2e1b858560f7b506be9a` |
| Original cross-module cache | 2 | 4 | 4 / 0 | `def22bd1082da470803d94583d6ec69695dd8984d23c2d4f55bb96e8734ae26d` |
| Independent array/storage | 8 | 56 | 41 / 15 | `6af2449960c9d9e1a60b070016e6fd3b9e3d4739e93d96aa510d1995153cee57` |
| Independent address timing | 4 | 21 | 15 / 6 | `d15cb657f0d79f9f2565bab88a36c7bd8ee581801f6f8ef92b3707644b0a877a` |
| Independent String identity | 3 | 15 | 15 / 0 | `36ac0eb84727a2c8161c7591295368d6d17c3bf75cf406976a8197ef3e5b0135` |
| Explicit String result | 1 | 3 | 3 / 0 | `fb46887850d2a327dde95615e31a0f0121d67b50bc07ac8fe39ab3cadb74e589` |
| Closed generic entry | 2 | 4 | 4 / 0 | `9522fda446bd5139d2ffe50cdf2c29c48bd85e28679dd18cc90c6cbc592f0b51` |

Independent review reimports the original twenty roots, verifies/prints them
again and executes the two JavaScript formats alongside both the shared native
harness and a separate native/PEReader audit. All fifty observations and 662
checks pass; all 27 selected physical MethodDefs are actually called. Its report
is `fae425850bcf34658a64a1da9d77dbff2582c58e1b0481a0a79889f632d6e26c`.

A second reviewer independently reimports the 56/21/15/3 groups, reruns each
original PE and compares complete observations in both formats: 95 per lane,
zero differences. Its report is
`6d059f0054eafa9993dcf591f5e0ea2252063685e52e90676e7b2b2aa64d4002`;
the independent twenty-observation host report is
`02410c6aa9a8f6e45762c82529cb4b702d910c0eab56aa474075515200b5953e`.

The original independently authored 23-control set now has both legal controls
accepted and all 21 negatives rejected. Eight body-changing controls explicitly
refresh their incoming body pins; none is credited for a stale-hash refusal.
The report is
`eadbaaab41dfee13a142f198ff4f77cb23920f21e8e234e3cfe069cdd966cbeb`.
The legal-alias independent repair report is
`5a585ea8197e78c5cc9675a6903dbbef80bb5ad9be87caf4b5607e900b660d9f`.
The owner's distinct 27-control array set also passes, including its earlier
missing-TypeInitialization and malformed-definition-binder false acceptances.
These two sets overlap and are not asserted to be fifty unique controls.

An additional independent fourteen-control set has three legal controls and
eleven refusals. It exports actual public Wire bytes, constructs literal domain
prefixes and independently hashes them in C# and Python without invoking the
producer/verifier's content-hash helpers. The selected body has 1,734 serialized
bytes; its twenty-byte domain prefix produces the exact required hash
`1b1409810ed289c57e22ff91ab5f7362913c3a2251c6b74474387912f175ab8a`.
Field content is independently reconstructed too. A changed provider body with
an old pin is refused, the explicitly refreshed valid program is accepted, and a
wrong provider with a correct pin still fails exact call-edge completeness.
Raw IL substituted for the public-body domain, field-content drift, omitted field
edges and malformed closed entry arguments are refused. The report is
`c15db66d3d97561ba10da14f9c871267668331c5225ced15902c3ef4f2eb367d`.
Separate independent execution confirms the four closed-entry results under the
same original PE; its report is
`4ff4fc64db0cf600612ab9a26f433c33a969a35fce5abcedd7820422e6a941ed`.

## 8. Affected current-publication replay

The changed parameter metadata, verifier, dependency domains and emitter recipe
require fresh publication of the current scalar/value/toolchain fixtures. These
replays use the frozen candidate-2 core and preserve their previous observations:

| Affected scope | Actual result | Report SHA-256 |
| --- | --- | --- |
| Existing 64 BCL members | 3,210 inputs; independent mathematics, native and both JS formats agree; exact called keys unchanged | `37c907cf83c05e995d94ba35f4b953d20f45871323b3390d4272365b1eb46a92` |
| Generated values and layout closure | 120 primary + 5 defaults + 5 three-module closure observations agree; original 22 admission controls and two missing-provider rollback routes pass | `952a4e8f2b14d15fb4ab2d54864e63a130df7d0b711fc3295e7e88b1e786cd1a` |
| Integral arithmetic | 138 observations: 100 values/38 exceptions per lane; sixteen removed-Throw controls reach and fail the semantic guard | `bda0d17e771f2fb88ef9b50802ae373ba11d8ac6dfc83e8a848e4fd4232f49fb` |
| ESM/toolchain | Fresh generation/cycle/worker publications and existing refusal/independent-control sets pass | `35ab10f7f0d736edff5a2730dd29199790994faa5010ccb79d6f1989cec03480` |

The compiler owner also republishes the original ten source-fixture inputs,
rechecks 26 IR/receipt refusals, eight registration controls, five
geometry/dependency/copy refusals and six malformed-PE refusals. The unchanged
valid EH method remains a profile refusal. No refused PE produces canonical C03.
Where a method body is mutated, valid incoming pins are explicitly refreshed;
the semantic controls are not credited for a content mismatch. All seventeen
sealed core/helper assets remain unchanged. These are affected replays of current
evidence, with zero additional member credit. The owner aggregate report is
`f3297432a8740a30a9b3d565bd88f5a5c415e0cd1ee02c65290abe7ba3d3c957`.
Exact numeric and toolchain limits
remain in [numeric validation](numeric-validation-round4.md) and
[toolchain validation](toolchain-validation-round4.md).

## 9. Remaining boundary

The admitted allocation/storage subset uses SZ vectors and the demonstrated
scalar, reference and closed-value elements. This is not multidimensional-array,
general jagged-array-corpus, array-cloning or arbitrary host-allocation parity.
Reference-element ldelema/readonly-prefix behavior, pointer views, Span/Memory,
managed-reference CFG merges and byref call/return ABI remain outside this profile.
Instance constructors, class allocation, virtual/interface method dispatch,
boxing, EH and async are not established by the array interface conversion.

Exact declarations originate in the trusted PE extractor. C03 verification checks
their internal identity, type, effect, layout, dependency and content consistency;
it does not independently authenticate arbitrary metadata claims against a PE or
prove that any supplied body implements that PE. Actual native/generated
comparisons and the independent physical ledger provide the stated execution
evidence. Provenance carries actual binary origin/offset information; production
source-map emission is still separate work.

Only affected current-publication fixtures are replayed for the changed method
parameter metadata, Runtime and emitter recipe. Historical language/collection
corpora and old layout counts are not rerun or recounted. The corresponding
current BCL and toolchain replay records are maintained in
[the BCL array review](bcl-array-cache-round4.md) and
[toolchain validation](toolchain-validation-round4.md).

## Appendix A. Reconstructible source-fixture definitions

These are maintained test definitions for the additional 56/21/15/3/4 groups,
not copies of temporary projects or result logs. Reconstruct ordinary C# methods
with the signatures and ordered operations below, compile on the target in §1,
and compare that same PE with its imported public-C03 publication. All listed
entries are public static. The original BCL twenty-root/fifty-input definitions
are maintained separately in [the BCL array review](bcl-array-cache-round4.md).

| Assembly | Entry type | Additional declared value type |
| --- | --- | --- |
| ReviewArray | IndependentArrayReview.Entry | Cell: public fields Object? Ref, Int32 N, Boolean Flag, in that order; ordinary struct without explicit layout attributes |
| ReviewArrayAddress | IndependentArrayAddressReview.Entry | Cell: one public Int32 N field; ordinary struct |
| ReviewArrayStringIdentity | IndependentArrayStringIdentity.Entry | None |
| Korda.ArrayStringBridge | Research.ArrayStringBridge.Entry | None |
| Korda.ClosedArrayEntry | Research.ArrayEntry.GenericEntry<T> | Generic static class, described in A.5 |

Each Cell belongs to its entry type's namespace. Use a fresh native load context
per publication and a fresh generated Runtime for each printing variant,
retaining state within each ordered call sequence.
`a` and `b` denote two distinct opaque Object instances. Repeated labels within
one behavior call denote the same object; different behavior calls may allocate
fresh objects. Their JSON representation is `{"$ref":"a"}` or `{"$ref":"b"}`;
null remains null. String parameters use the distinct boundary in A.4.

`I(condition)` is 1 for true and 0 for false; `same(x,y)` is managed reference
identity, including `same(null,null)`. Arithmetic in the formulas below is C#
unchecked Int32 arithmetic. Exception observations compare the following exact
type/message pairs on the fixed target, with a null inner exception. The native
harness removes the reflection invocation wrapper before comparing these fields.

| Abbreviation | Exception type | Message |
| --- | --- | --- |
| Bounds | System.IndexOutOfRangeException | Index was outside the bounds of the array. |
| NegativeLength | System.OverflowException | Arithmetic operation resulted in an overflow. |
| NullArray | System.NullReferenceException | Object reference not set to an instance of an object. |
| ElementType | System.ArrayTypeMismatchException | Attempted to access an element as a type incompatible with the array. |

### A.1. Array/storage entry operations

IndependentArrayReview.Entry owns a private static Int32 `trace`, initially zero. Its private
helpers are `Index(Int32 x)`, which performs `trace = trace * 10 + 1` and returns
x, and `Touch(Object? x)`, which performs `trace = trace * 10 + 2` and returns x.
Every method in this table returns Int32.

| Entry signature | Ordered definition |
| --- | --- |
| Reset() | Assign trace = 0 and return 0. |
| Trace() | Return trace without modifying it. |
| StoreAt(Int32 length, Int32 index, Object? value) | Allocate a new Object?[length]; execute `array[Index(index)] = Touch(value)`; return array.Length if `same(array[index], value)`, otherwise −99. The final read uses index directly and does not call Index again. |
| NullStore(Object? value) | Set a local Object?[] to null; execute `array[Index(0)] = Touch(value)`; an unreachable ordinary return would return 99. |
| CovariantObject(Object? value, Int32 index) | Store a newly allocated String?[1] in an Object?[] local; assign `array[index] = value`; return array.Length. No trace helper is called. |
| CovariantString(String? value, Int32 index) | Perform exactly the preceding operations with a declared String parameter; the local array is still Object?[] backed by String?[1]. |
| StructCopy(Object? first, Object? second, Int32 n) | Perform the value-copy sequence below. |
| StructReset(Object? first, Int32 n) | Perform the retained-location sequence below. |

For StructCopy, preserve this order: allocate Cell[2]; assign `array[0].Ref = first`,
then `array[0].N = n`, then `array[0].Flag = true` through three field locations;
before writing element 1, compute
`D = 1_000_000 * I(array[1].N == 0 && array[1].Ref is null && !array[1].Flag)`.
Copy element 0 into a **Cell value local** `copy`; change that local's Ref to
second, N to `n + 1` and Flag to false; store the local by value into element 1;
then assign `copy.N = 7`. Return:

```text
D + copy.N * 10000 + array[0].N * 100 + array[1].N * 10
  + I(same(array[0].Ref, first)) + 2 * I(same(array[1].Ref, second))
  + 4 * I(array[0].Flag) + 8 * I(array[1].Flag)
```

Thus successful copy semantics give `1_070_017 + 110*n` for the selected n values.
This checks the independent default second element, local/array value copies,
unchanged original fields, shared referents and Boolean storage. Merely returning
the expected formula instead of executing those operations is not this fixture.

For StructReset, allocate Cell[1]; assign `array[0].Ref = first`, then
`array[0].N = n`, then `array[0].Flag = true` through three field locations;
retain `ref Int32 location = ref array[0].N`;
assign `array[0] = default(Cell)`; then assign `location = n + 1`. Return
`array[0].N * 10 + 2 * I(array[0].Ref is null) + I(array[0].Flag)`.
The expected value is `10*(n + 1) + 2`, reached through the retained address after
the whole-element replacement.

### A.2. Exact 56-observation schedule

Execute table rows in order, expanding each listed set in its written order.
For each of the first twelve behavior calls, issue **Reset, behavior, Trace**,
even when the behavior throws. Reset always returns 0. The other twenty behavior
calls are issued once each without extra Reset/Trace observations.

| Behavior calls | Exact ordered inputs | Expected behavior result | Following Trace |
| --- | --- | --- | --- |
| StoreAt, 2 calls | (length,index) = (1,0); value in [null,a] | 1 for both | 12 |
| StoreAt, 6 calls | (length,index) in [(1,1),(0,0),(1,−1)], each with value in [null,a] | Bounds for every call | 12 |
| StoreAt, 2 calls | (length,index) = (−1,0); value in [null,a] | NegativeLength for both | 0 |
| NullStore, 2 calls | value in [null,a] | NullArray for both | 12 |
| CovariantObject, 4 calls | (value,index) = (null,0), (null,1), (a,0), (a,1) | [1, Bounds, ElementType, Bounds] | Not sampled |
| CovariantString, 4 calls | (value,index) = (null,0), (null,1), ("hello",0), ("hello",1) | [1, Bounds, 1, Bounds] | Not sampled |
| StructCopy, 8 calls | (first,second) in [(a,a),(a,b),(null,a),(null,null)], each with n in [−1,7] | [1,069,907, 1,070,787] for each reference pair | Not sampled |
| StructReset, 4 calls | first in [null,a], each with n in [−1,7] | [2,82] for each first value | Not sampled |

This defines 32 behavior records plus twelve Reset and twelve Trace records:
56 total, with 41 values and 15 exceptions. The `(a,a)` case deliberately shares
identity, `(a,b)` distinguishes two referents, and both nullable combinations are
retained even though the successful arithmetic result is unchanged.

### A.3. Exact 21-observation address-timing fixture

IndependentArrayAddressReview.Entry owns its own private static Int32 trace. Reset, Trace
and Index have the same definitions as A.1; its private
`TouchInt(Int32 x)` appends digit 2 to trace and returns x. The remaining two
Int32-returning roots are:

- `StoreField(Int32 length, Int32 index, Int32 value)`: allocate this fixture's
  Cell[length], execute `array[Index(index)].N = TouchInt(value)`, then return
  `array[index].N` with no second Index call.
- `NullField(Int32 index, Int32 value)`: use a null Cell[] local and the same
  field assignment; an unreachable ordinary return would return 99.

Run each following row as Reset, behavior, Trace in the shown order. The value
argument is always 17; every Reset returns 0.

| Behavior | Arguments | Expected behavior | Trace |
| --- | --- | --- | ---: |
| StoreField | (1,0,17) | 17 | 12 |
| StoreField | (1,1,17) | Bounds | 1 |
| StoreField | (0,0,17) | Bounds | 1 |
| StoreField | (1,−1,17) | Bounds | 1 |
| StoreField | (−1,0,17) | NegativeLength | 0 |
| NullField | (0,17) | NullArray | 1 |
| NullField | (1,17) | NullArray | 1 |

Seven behavior calls plus fourteen Reset/Trace calls give 21 records: fifteen
values and six exceptions. The containing Cell type here has no reference field;
it is intentionally distinct from A.1's reference-containing Cell.

### A.4. String identity and explicit result boundary

Each String argument is independently materialized from its JSON value. Native
nonempty arguments use separately produced String objects, even for equal text;
empty values use the canonical empty reference. Generated input uses one
`hostString` call per argument. No host dictionary deduplicates equal nonempty
String values. This rule is essential to the expected reference comparisons.

| Int32-returning root | Definition |
| --- | --- |
| SameString(String? left, String? right) | Return `I(same(left,right))`. |
| SameArrayString(String? left, String? right) | Allocate String?[2]; assign left to element 0 and right to element 1; return `I(same(array[0],array[1]))`. |
| SameArgument(String? value) | Return `I(same(value,value))`. |

For SameString and then SameArrayString, use the ordered argument pairs
`[(null,null),(null,"hello"),("hello",null),("hello","hello"),
("hello","world"),("","")]`. Each root returns `[1,0,0,0,0,1]`.
Then call SameArgument with `[null,"hello",""]`, returning `[1,1,1]`.
These are exactly fifteen value records. The two initial wrong results were the
fourth pair of each of the first two roots, not the empty-string pair.

The separate bridge assembly contains only
`String? Echo(String? value)`, whose body returns value unchanged. Its ordered
inputs are `[null,"hello",""]`, with the same three text/null outputs. On the
generated side, import the argument through hostString, call the actual generated
entry, and unwrap only its declared String result through stringText. A.6 also
checks that the returned managed reference itself is unchanged.

### A.5. Four closed generic entry observations

GenericEntry<T> is a public generic static class containing a private static
Int32 count with default zero and `public static Int32 Next() => ++count`.
There is no explicit initializer or special method body for any T. Export alias
`Int` selects Next on GenericEntry<System.Int32>; alias `Text` selects Next on
GenericEntry<System.String>. Both select the same open MethodDef, with one
declaring-type argument and zero method arguments. In one fresh installation,
invoke `[Int(), Text(), Int(), Text()]` in that order, with no arguments or
intervening reset. Require `[1,1,2,2]`, retaining both closed static counters.
This does not test a generic method entry with independent method parameters.

### A.6. Ten independent host definitions around generated Echo

Run these definitions once for ordinary output and once for compact output.
For each format, create two independent Runtime instances `r` and `other`, install
the actual Echo publication into each through a committed registration group,
and use the manifest's exact entry symbol and argument vectors for every call.
Host operations below are boundary controls, not additional managed BCL members.

| Definition | Operation and required observation |
| --- | --- |
| H1 — null import | `r.hostString(null)` is null. |
| H2 — distinct equal text | Two separate `r.hostString("hello")` calls produce different references; their two stringText results equal each other. H5 separately checks the exact output text. |
| H3 — canonical empty | Two `r.hostString("")` calls produce the same reference. |
| H4 — null Echo | Import null, call generated Echo, require the returned reference equals the input and stringText returns null. |
| H5 — nonempty Echo | Perform H4 with "hello"; the returned carrier must be the same object and its explicit text output must be "hello". |
| H6 — empty Echo | Perform H4 with ""; preserve the same empty carrier and empty text output. |
| H7 — raw String rejection | Pass the raw JS primitive "hello" directly to generated Echo; require an error containing `managed String carrier required`. |
| H8 — forged carrier rejection | Pass `Object.freeze({})` directly to generated Echo; require the same error. |
| H9 — foreign carrier rejection | Pass `other.hostString("hello")` to r's generated Echo; require the same error. |
| H10 — invalid host input | `r.hostString(12)` must throw an error containing `host String input must be string or null`. |

After H4–H6, the actual Echo body call count must be three. Check after each of
H7–H9 that it is still three: argument rejection must occur before entering that
body. These ten definitions yield twenty observations across the two formats;
they are the independent set referenced in §5 and §7, not an additional set to
add to those counts.
