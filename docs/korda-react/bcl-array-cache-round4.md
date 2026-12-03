# Original BCL empty-array caches through public C03 — round four

The frozen array candidate 2 passes the independent original-IL execution,
admission and affected BCL replay described below. This is a bounded research
result; it does not authorize product implementation or broaden historical
member credit.

## 1. Outcome and scope

R4-B04 connects the actual finite generic-context discovery from
[R4-B03](bcl-generic-closure-round4.md) to an executing array mechanism. The selected
chain is `Enumerable.Empty<T>` → `Array.Empty<T>` → the closed
`System.Array+EmptyArray<T>.Value` static field → its original `.cctor` → `newarr T`.
The importer reads the original managed IL. It does not replace either public
BCL member with an authored JavaScript API implementation.

The original preparation contains twenty authored entry roots and fifty fixed
inputs. It reaches 34 closed contexts over 27 physical MethodDefs, with 230 reason
edges and 150 independent PEReader/native-reflection comparisons. Those are
metadata quantities. The later generated execution separately observes all 27
MethodDefs through actual calls in three publications: 42 value records and eight
exception records agree with independent native execution and both ordinary and
compact JavaScript. The three publications have 16, 7 and 8 method definitions;
their physical union is 27.

Only two of those definitions are public BCL members: `Array.Empty<T>` and
`Enumerable.Empty<T>`. The private initializer is a runtime dependency. The other
twenty-four definitions are twenty fixture entries and four separately compiled
Left/Right helper methods. Both public BCL rows already have historical execution
credit, so the preceding 524-key / 519-row cross-publication union is unchanged.

The shared array implementation, independent root/value/string experiments and
host-boundary controls belong to [runtime arrays](runtime-arrays-round4.md). This
record owns the original BCL body/field join, closed-cache observations, its own
admission controls and the affected replay of the existing sixty-four BCL bodies.
Public C03 remains schema 0.2 and uses the unchanged 807-declaration Contracts
assembly. Product task status, dependencies and implementation authorization do
not change.

## 2. Fixed inputs and exact physical joins

The demonstrated host is Linux x64, .NET SDK 11.0.100 and runtime 11.0.0. The three
fixture assemblies are optimized net11.0 IL, version 1.0.0.0 without public-key
tokens. They are loaded from their original files, not rebuilt for this replay.
The cross-module request explicitly preloads the fixed Left and Right PEs.

| Input | SHA-256 |
| --- | --- |
| `Korda.ArrayCache.App.dll` | `4fd24a0bfb8486c7ef9f24e3f671dfd28b7affa15427516603b8df09fccdafef` |
| `Korda.ArrayCache.Left.dll` | `b72539ef0d039949e43ad3079284bc8309b9532bd5a8f5939719d20bae5b7c20` |
| `Korda.ArrayCache.Right.dll` | `ef7c66e37657ab070819f448b2c724229c38e195fb0b9cd80157e3634e6630c4` |
| `System.Private.CoreLib.dll` | `44c059630500c14dff53fea4d8f9fa7b52bc4a2311787ec04d9ec631cfdf1974` |
| `System.Linq.dll` | `3a4c80f3fbeb9c7a99aff53623a2db9e4bc7860cc8d5a5d89fdb95a94c29d7b3` |
| Actual runtime `System.Runtime.dll` forwarding module | `d36da36c6b86bad312797f124690230170e1916a7dbac8e77f7d0b58d22319ab` |
| Independent native/metadata `Audit.dll` | `a851cbe9cab43500256656320f5a8a26e0c04aa8addf059e8b93f46dc7cb6527` |
| Original fifty input records | `b22aece83b2e4d0b8ab784e3816065bbf75abdd3a9b9340709c03815b346fca5` |

App MVID is `0c9a6423-07b3-4141-98ba-0da00713370d`; Left is
`f632d3fe-fbac-486a-9059-cda301533246`; Right is
`69f68200-87f3-4549-a534-2500f01b8008`. CoreLib MVID is
`c12b3b25-0721-492f-92ae-ae6f3dce20c4`, and Linq is
`a9df2791-375c-4412-b31d-4000c49878cf`. Assembly identity includes version,
culture and public-key token; the CoreLib token is `7cec85d7bea7798e`, and Linq's
is `b03f5f7f11d50a3a`. The physical tokens below identify these fixed PE revisions.
They are not public symbols across recompilation.

| Physical method | MethodDef | Original IL bytes | Raw IL SHA-256 |
| --- | --- | --- | --- |
| CoreLib `System.Array.Empty<T>` | `0x06000205` | `7e6900000a2a` | `d7cd8c694f84edbb952be10456d82c6b4e2ef29ff811d0ea17cc52e69d489c71` |
| CoreLib `System.Array+EmptyArray<T>..cctor` | `0x06000242` | `168d0400001b808000000a2a` | `656e6ae6da20c9e8c976aa1bca89b5e3e876bd3c90596428c40d4dff9d16b7e9` |
| Linq `System.Linq.Enumerable.Empty<T>` | `0x06000051` | `282d00002b2a` | `6c2f1b03079120f0cd517a61b154a4854c7ab4a9cdd46e8aaacadb83d5623129` |

`Array.Empty` reads MemberRef `0x0a000069`, resolving to the closed instance of
FieldDef `0x04000123`. The initializer writes that same field through MemberRef
`0x0a000080` and allocates TypeSpec `0x1b000004`, resolving under the initializer's
declaring-type argument. `Enumerable.Empty` uses MethodSpec `0x2b00002d` to call
`Array.Empty` with its method argument. Decode each token under its source type
and method contexts, join the open target definition, then apply those arguments.
No display-name comparison substitutes for this join.

The native metadata comparison reads sixty root-specific bodies and resolves
ninety tokens. The 34 distinct contexts include four `Array.Empty` contexts, four
initializer contexts and two `Enumerable.Empty` contexts. All four cache owners
are explicit: Int32, String, Object and the fixture's `Atom` struct. The newarr
requirements remain obligations in the metadata-only preparation; the actual C03
and runtime execution is a later, separately recorded step.

## 3. Selected execution matrix

| Publication | Roots / records | Modules / methods / C03 expressions | Observed behavior |
| --- | --- | --- | --- |
| Cache | 13 / 28 | 3 / 16 / 199 | Zero length; repeated same-type cache identity; distinct element-type caches; covariance preserves an existing reference; freshly allocated zero-length arrays remain distinct; Linq and Array reach the same cache; struct cache identity. |
| Storage | 5 / 18 | 2 / 7 / 115 | Positive/zero/negative allocation, zero defaults, seeded element storage, empty/out-of-range access, Object default null and struct field default zero. |
| Cross-module | 2 / 4 | 4 / 8 / 44 | Distinct Left/Right MethodDefs and module identities return the same closed CoreLib cache, for Int32 and String, including interleaved repeats. |

Actual runtime traces contain 57, 3 and 8 calls to the original `Array.Empty`
definition respectively. They contain 4, 1 and 2 initializer calls and the same
number of completed closed initializer-owner keys. Static field keys contain
the exact closed owner argument, and each stored array reports the corresponding
element identity and length zero. These observations come from runtime traces;
the preceding static scan is not counted as an invocation.

The three stages are separate runtime installations. Ordinary and compact
snapshots match within each stage. The record does not claim one combined
publication or one shared cache object across independently created runtimes.
The fixture's `ReferenceEquals` calls lower to IL `ceq`, and `.Length` lowers to
`ldlen`; neither adds another imported public BCL MethodDef.

## 4. Generic array and initialization mechanism

The first real request to the preceding scalar/value core stopped at the first
IntLength body's `ldlen`, IL offset 5. The default scalar profile and an explicit
value-profile request both returned the exact profile refusal before canonical
C03 was published. These were two whole-request attempts over the thirteen-root
cache request, not thirteen individual failures or an executed JavaScript result.
Their reports are
`96b63665d1806973621de51b6efebd29738d64f7481b313a5db19890fb8bc65f`
and `222d2c746e969aded95a716c1f64f264e293daeeabe3143e1929a3bf558a9ceb`.

Use the existing public ArrayShape, NewArrayExpression and ArrayElementExpression
contracts, with the appropriate typed location/load/store/copy nodes. The exact
array identity retains vector versus multidimensional shape, rank and recursive
element type. The selected runtime profile admits rank-one vectors; it does not
merge `T[]` and rank-one multidimensional `T[*]` because the latter is refused.

The original `ldlen` uses a registered `korda.il` version-1 intrinsic whose result
is NativeUInt. The actual following conversion produces the requested Int32.
Allocation and length/index operations retain their required effects. A struct
element load/copy is separate from a retained element location. The runtime's
array mechanism applies to imported IL generally; public BCL names do not select
special algorithms.

One open body is imported once. Call references retain separate ordered type and
method argument vectors. A generic static field and its initialization state use
the closed declaring type, not the caller module or an unqualified field name.
The Left/Right calls therefore converge on the same CoreLib owner for the same
element, while String/Object and Int32/Atom owners remain distinct.

The importer initially required the beforefieldinit `Enumerable` owner's own
initializer when importing its static `Empty` method. That reached an unrelated
`ldstr` profile refusal. The correction preserves the initialization rule already
established in R4-B03: ordinary static-method entry on a type without
BeforeFieldInit and a static-field-triggered initialization are distinct reasons.
Do not turn every retained beforefieldinit owner into an unconditional entry
initializer. The selected `EmptyArray<T>.Value` access still requires its actual
initializer. The earlier refusal remains evidence; it was not removed by calling
the BCL API a host intrinsic.

## 5. Admission evidence and repairs

Candidate 1 passed the original fifty behavior records but failed independent
admission. The retained review has two accepted positive controls, ten correctly
refused negatives and eleven unexpected admissions. Every mutation reached the
actual independent verifier after public deserialization/serialization and a
fresh module semantic hash, so a stale-hash refusal cannot mask the target.

The failures concern reverse cctor ownership; completeness and exact
consumer/provider/origin/content identity of method dependencies; and the private
entry envelope's generic arguments, dispatch, constrained receiver, key hash and
alias uniqueness. Actual emitted-mutant execution confirms why these checks
matter: a fake provider revision fails runtime registration after passing the
verifier; a duplicate alias redirects a zero-argument entry to a one-argument
method; omitted call edges produce an incomplete RequiredModules descriptor even
though eager installation of the full bundle happens to run successfully.

A separate legitimate alias `__proto__` also passed verification but disappeared
from the emitted manifest, making both variants fail to call its unchanged body.
This is a positive alias-preservation defect, not another malformed negative.
The repair must support that alias rather than ban it.

### 5.1. Exact dependency and entry admission

The repaired verifier enumerates actual calls, field references, public
signatures, local/expression types, array elements and closed type arguments.
A call or field use requires the corresponding consumer/provider/kind/origin
edge. Every edge resolves its full provider module and symbol, a local consumer
and an existing origin consistent with that consumer. Cctor reverse ownership
is checked independently of the method's declaring-type/key check. Thus an
otherwise valid initializer cannot also be attached to an unrelated type.

The original 23 controls are independently re-executed: both positives pass and
all 21 negatives are refused. The eleven earlier admissions now reach their
specific ownership, missing-edge, content, provider, consumer, origin, arity,
dispatch, key-hash or name-uniqueness guards. Eight body-mutating semantic controls
explicitly refresh existing incoming MethodBody pins before verification;
wrong-content and wrong-edge cases retain their deliberate faults. A hash refusal
is not credited as a type, substitution or effect rejection. The report is
`eadbaaab41dfee13a142f198ff4f77cb23920f21e8e234e3cfe069cdd966cbeb`.

Private Bundle.Entry is distinguished from the public C03 body. Its complete
MethodReference requires a real owner/target, static unconstrained dispatch,
separate exact declaring-type and method arities, closed non-Void arguments and
closed substituted signatures. Entry names must be unique and nonempty. The
consumer retains these vectors and uses them when substituting parameter and
return types; it stores aliases in a dictionary without a prototype. The
independent legal-alias replay preserves all thirteen names and returns zero in
both formats, report
`5a585ea8197e78c5cc9675a6903dbbef80bb5ad9be87caf4b5607e900b660d9f`.

A separate owner-discovered legal `GenericEntry<Int32/String>.Next` fixture exposed
the loss of declaring-type arguments: native returned `[1,1,2,2]`, while both
pre-repair JavaScript runs failed all four calls. Another reviewer independently
reimports the same PE after repair. One definition now carries distinct Int32 and
String entry argument vectors and independent static counters; all three lanes
return `[1,1,2,2]`. Its report is
`4ff4fc64db0cf600612ab9a26f433c33a969a35fce5abcedd7820422e6a941ed`.
The BCL reviewer reads that publication and separately runs malformed argument
controls; it does not claim another four-call execution. Omitted/extra owner
arguments, an open parameter, swapped type/method slots and Void are all refused.

### 5.2. Recomputable public-content requirements

The new private policy is `r4-c03-dependencies/2`. Public C03 remains schema 0.2;
its ContentHash record alone does not make different private hash domains
compatible. Use these exact content rules:

| Provider | RequiredContent computation |
| --- | --- |
| MethodBody | SHA-256 of UTF-8 `c03-region-body/0.2` + LF + Wire serialization of the target public RegionBody |
| TypeShape targeting a field | SHA-256 of UTF-8 `c03-field-definition/0.2` + LF + Wire serialization of the public FieldDefinition |
| TypeShape targeting a nominal type | Exact provider Revision.PeSha256; this is a conservative physical-revision requirement |

After all modules have been produced, populate those requirements and then
compute module semantic hashes. A body includes its ordinary OriginId fields;
the separate Origins table, physical source paths and dependency table are not
part of that body serialization. Calls can therefore form cycles without
recursively hashing dependency hashes. The verifier derives the content from
public records. It does not use a raw IL hash as though it were derivable from
public C03 and does not read the claimed PE to prove equivalence.

An independent helper uses the actual public Wire serializer but never calls
Wire.BodyContent, FieldContent or Hash. It emits the serialized bytes and explicitly
prefixes the domain; a separate Python hashlib calculation checks those same
bytes. The full canonical bundle also roundtrips byte-exactly. For the actual
App.IntLength call edge to CoreLib.Array.Empty, the helper matches the caller,
provider and call origin, then obtains:

| Content | Public bytes / domain bytes | Independent digest, equal to RequiredContent |
| --- | --- | --- |
| RegionBody | 1,734 / 20, total 1,754 | `1b1409810ed289c57e22ff91ab5f7362913c3a2251c6b74474387912f175ab8a` |
| EmptyArray.Value FieldDefinition | 395 / 25, total 420 | `0296d4c46c833c5304cb3e1f721d651c6a9abc4718e3ee7d5ad6771a9e62af92` |

The body digest includes the actual body origin IDs. Hashing only the serialized
body, using the original six-byte IL hash, or substituting a module/symbol hash
is a different operation. Physical MethodDef and raw IL provenance remains the
independent evidence in §2.

The additional fourteen controls contain three valid cases and eleven refusals.
Changing the provider body by adding a conservative Unknown effect while keeping
its old incoming requirements is refused for content disagreement. Explicitly
refreshing the existing body pins permits that otherwise valid body. A forged
requirement and the old raw-IL digest are refused. Redirecting an edge to a real
other provider and refreshing its content still fails the original call's exact
edge requirement. A changed field definition with an old field pin and a missing
field-read edge are refused. The remaining five negatives are the closed-entry
argument cases above. All fourteen match their intended result, report
`c15db66d3d97561ba10da14f9c871267668331c5225ced15902c3ef4f2eb367d`.
These controls and the preceding 23-control set overlap; their counts are not a
claim of 37 distinct mechanisms or defects.

The mutation helper's default two-argument mode recomputes only module hashes.
`--refresh-body-pins` explicitly updates existing resolvable MethodBody requirements
and then module hashes. It never creates missing edges, fixes a wrong provider or
updates TypeShape/field contents. The verifier's typed admission and these
internal consistency checks do not authenticate an arbitrary publisher's claim
that C03 implements a particular PE.

## 6. Coverage and affected replay

The exact selected declaration joins are B07 line 64, documentation ID
`M:System.Array.Empty``1`, through the System.Runtime reference facade to CoreLib,
and B11 line 133, `M:System.Linq.Enumerable.Empty``1`, in System.Linq. Their
historical evidence is R3(E17) and R3(E07). The stored declaration join
`bbcf8e3549cf086fa7b07a9eef55d351b36b4d638c81dada309d82c7db34b357`
matches both exact keys to the earlier 460-key ledger. Public member credit added
to the historical union is zero. The private initializer and fixture/helper
methods are excluded from that count.

The same frozen array recipe receives a fresh independent affected replay of the
sixty-four bodies from [R4-B01/B02](bcl-closure-round4.md). The reviewer leaves the
original requests, input/expected files and PEs unchanged; freshly imports and
verifies C03; emits ordinary and compact JavaScript; and compares both formats
with native execution and independently calculated mathematical expectations.

| Existing body group | Methods / expressions / records | New canonical C03 SHA-256 |
| --- | --- | --- |
| BitOperations leaves | 12 / 426 / 702 | `500cb74ca810573ebea886509a0d906179a234bfcacaa6b070561bc462c130f7` |
| Scalar bodies | 52 / 880 / 2,508 | `59c3afd83d37a2ef1d4ebe895e62896a47c49b0eee80e307037d027e21716dd0` |

All 3,210 records match in all three lanes. Independent expectations retain
positive population count, fixed-width bit-string rotation, Euclidean parity,
sorted extrema, exact multiplication and explicit integer representation. All
64 actual called keys and call counts match their first 807 publication and join
the same physical MethodDefs in the unchanged CoreLib PE. The exact declaration
ledger stays unchanged. The affected driver checks 229 assets before/after;
a separate seal join checks all eleven shared assets and six auxiliary assets.

The affected report is
`37c907cf83c05e995d94ba35f4b953d20f45871323b3390d4272365b1eb46a92`;
its explicit array-seal join is
`d331a0fdbff995770d430a62365a1316aff408b3ff3441672940598a19b072eb`.
The existing driver itself remains
`412c891ebbf37b886ba4b912cec3c8b097253abbc0cd03134a6f84e8e32f948b`;
its historical report-format name does not turn this array-recipe replay into
the earlier value-recipe publication. First-807 and value-candidate3 outputs are
preserved. The earlier 16-site/32-outcome instrumenter is not rerun here, and no
historical Dictionary, Queue/Stack, HashSet or finite-layout campaign is repeated.

## 7. Frozen identities and evidence

Candidate 2 seal is
`ac6f0b2adbc370bc17855fb9936a12840d05fe8be466be12df5f203cb28c5022`.
The original-array review checks 247 assets and 662 assertions; its fresh
native/metadata outputs are byte-identical to the prepared records. The full
independent evidence index is
`c15bbe6f868dd76ee442ca3a754e898024d0aac50445377b2eb4eee91f73ea9d`.
All seventeen shared/auxiliary assets still match after admission and the affected
replay. The experiment uses these actual binaries and emission identities:

| Asset | SHA-256 |
| --- | --- |
| Public Contracts 807 declarations, aggregate 0.4.0 | `4ce13a70956f425e6f1a837f7a27c11c2354d647bd594f95b1a663b956ba10c3` |
| Producer | `ac241e33ee127df4a9d7971ffd6428bd23aeb1f90b23f4907f749f6b6a9f7355` |
| Independent verifier | `2e8217c1e09d7e26bd146c8c2503c0218a3f865c3d1da53350aea9e123155085` |
| Consumer source | `cd24351538c7b449d3150d18dba1f8b347e845b6513573b76e8a00aff55ba0d1` |
| Runtime template | `33ccfe8a75f2bd666ca2c171128ba35cd82b354bd1233967cd6a60e857fbddaa` |
| Emitted runtime | `fd7ccd5984771da79b17c985cf167276dd042847abc872d36b834fe54bd2fa39` |
| Explicit rehash helper | `6f3c1663481ff6f3c725fdd9cb8a135fea4479e7606ae6d0fe7cbb42f198b37a` |

Recipe `r4-c03-emitter/4-arrays` binds these assets and Babel parser 8.1.3/generator
8.1.4. Ordinary fingerprint is
`c0ac68364176b73bf2dc804d4a74acbf7f44b852bca2220cec3112119045fe42`;
compact is `22c27cd58fbaaf6c89bd47ac98f943b8b91401a1f1dbf63cd3b48bfd0a7cbda8`;
runtime is `88aad3c5b1fb08578d53749ce8c21bdea644db7d786805db20125e0d7354d80a`.
The independent original-array execution report is
`fae425850bcf34658a64a1da9d77dbff2582c58e1b0481a0a79889f632d6e26c`.
Its three actual canonical publications are:

| Publication | Canonical C03 SHA-256 |
| --- | --- |
| Cache | `635ccf965d5d6309228168dce62c99468c61f5bf49e11cdf23ab5a9652d49625` |
| Storage | `e53fe9839111b6d08ca3c77d7e88fad70325e16fd9ae2e1b858560f7b506be9a` |
| Cross-module | `def22bd1082da470803d94583d6ec69695dd8984d23c2d4f55bb96e8734ae26d` |

Candidate 1's independent behavior report
`821844b2fb61f5ad775278bd41ee20abf7bbeb2919c3f9c0af6cf32d92a2388a`,
failed-admission report
`c597ad5a4ddfe89403f0e202a5a5602d85bf2051bc1baf2427ea6ac04b1641df`
and actual consumer triage
`5ca27172fc403b43f8d9b8e31b13b28894552d984b74cbca2d29f17977b39625`
remain historical evidence. The failed legal-alias report is
`03111c017d43f63f8b9c7f37d42a7c401bb42e79761cca0f6f9e4983f5f15dd9`.
None is relabelled as a candidate-2 run.

## 8. Evidence boundaries and reproduction

The exact installed PE, MethodDef, raw IL body hash, facade/declaration identity,
public C03 symbol, verifier proof, module semantic hash and emission recipe are
separate identities. A proof of typed C03 does not by itself prove that arbitrary
supplied C03 implements a claimed PE. The actual importer run, pinned physical
join and native/generated observations provide this experiment's chain.

The scope is these bounded inputs and closed element types. It does not establish
whole-BCL execution, generic-context termination for arbitrary programs, arbitrary
array ranks, full interface dispatch, unbounded allocation or every exception
schedule. No browser or asynchronous generated path is exercised here. The
broader runtime experiments are separately owned and linked above.

Appendix A defines the complete twenty-root fixture, all fifty input vectors and
expected outcomes, and their execution order without depending on transient
scripts. While the fixed PEs are available, reuse them to reproduce this exact
publication. Reconstructing the fixture from the appendix after cleanup produces
a new PE revision: record its hashes, MVIDs, body joins and execution evidence
anew rather than attributing it to the original binaries in §2.

The transient research entry points are `bcl-array-cache/audit/Program.cs`,
`bcl-array-cache/review-prepared.py`, `reviews/array-cache-independent/run-frozen.py`,
`review-malformed-v2.py`, `review-alias.py`, `review-content.py` and the separate
`body-domain/Program.cs` exporter. The unchanged affected driver is
`bcl/review_values_regression.py`. The original `review-malformed.py` and its
candidate-1 report remain preserved. The execution driver requires an
explicit owner-announced seal path/hash, checks its pinned assets before and after,
loads Left/Right by exact original path, imports fresh C03, invokes the independent
verifier, emits both formats, executes native and generated inputs, joins every
actual call to its physical body, and checks closed cache state.

Reproduce the original-array path from the research directory by invoking
`run-frozen.py NEW_EXECUTION_DIRECTORY core/arrays/candidate-2-seal.json SEAL_SHA`
with the full seal above. Then use that completed directory as the first argument
to `review-malformed-v2.py`, `review-alias.py` and `review-content.py`, each with a
new output directory. Build the independent body exporter against the unchanged
Contracts binary and exact public Wire serializer before the last command. Its
copied Contracts binary is checked against the shared 807 hash. The closed-entry
controls consume the separately identified independent closed-entry canonical;
they do not reconstruct it by hand. Finally execute the unchanged affected driver
with a fresh destination and join its resulting recipe and all seventeen assets
to the same seal.

All .NET commands explicitly set `DOTNET_CLI_TELEMETRY_OPTOUT=1` and
`DOTNET_SKIP_FIRST_TIME_EXPERIENCE=1`. All output directories are fresh. The fixed
rejected candidate, proof, generated module and log files remain available to
distinguish the original failure from the repaired result.

## Appendix A. Complete original-array reproduction fixture

This appendix is the maintained testcase definition for the twenty roots and
fifty records in §§2–3. It defines source operations and outcomes, not a snapshot
of a temporary project or a new execution. Root/helper names, parameter order,
assembly boundaries and evaluation order are part of the fixture.

### A.1. Assemblies, types and twenty root operations

Build three separate optimized `net11.0` libraries with C# 15.0: assembly names
`Korda.ArrayCache.App`, `Korda.ArrayCache.Left` and `Korda.ArrayCache.Right`.
Use assembly version 1.0.0.0, no strong-name token and the default unchecked
integer context. App references Left and Right; both helpers reference the same
.NET profile as App. Preserve the distinct helper assemblies even though their
method bodies are identical.

App declares `ArrayCache.Atom` as a public ordinary struct with the single public
instance field `System.Int32 Value`, no field initializer and no authored
constructor. App also declares public static class `ArrayCache.Roots`. Every root
below is a public static method returning `System.Int32`; all listed parameters
are `System.Int32`. There are no other parameters or authored static initializers.
The table order is the source declaration order.

For the operation column, `E<T>()` means the actual `System.Array.Empty<T>()`,
`L<T>()` means the actual `System.Linq.Enumerable.Empty<T>()`, `Same(a,b)` means
`System.Object.ReferenceEquals(a,b)`, and `Bit(p)` means `p ? 1 : 0` with an Int32
result. These abbreviations specify the source calls; they are not replacement
BCL implementations. Expand each abbreviation inline at its use, preserving the
twenty root methods and four provider helpers without additional wrapper methods.
`int`, `string` and `object` mean the corresponding System
Int32, String and Object types, and `Atom` means `ArrayCache.Atom`. Evaluate
arguments and subexpressions in ordinary C# left-to-right order.

| Root signature | Publication | Exact operation |
| --- | --- | --- |
| `IntLength()` | Cache | Return `E<int>().Length`. |
| `StringLength()` | Cache | Return `E<string>().Length`. |
| `StructLength()` | Cache | Return `E<Atom>().Length`. |
| `RepeatInt(rounds)` | Cache | Set `first = E<int>()` once before the loop. For `int i = 0; i < rounds; i++`, call `E<int>()` once and immediately return 0 if `Same(first, result)` is false. Return 1 after normal loop completion. Thus rounds=0 still obtains `first`, performs no comparison and returns 1. |
| `SeparateElementTypes()` | Cache | Return `Bit(Same(E<int>(), E<string>()))`. |
| `CovariantCachesSeparate()` | Cache | Return `Bit(Same(E<object>(), E<string>()))`. |
| `SameThroughCovariance()` | Cache | Set `string[] value = E<string>()`; assign `object[] view = value`; return `Bit(Same(value, view))`. The assignment preserves the existing reference. |
| `FreshZeroVsCache()` | Cache | Return `Bit(Same(new int[0], E<int>()))`; perform an actual fresh allocation. |
| `TwoFreshZeros()` | Cache | Return `Bit(Same(new int[0], new int[0]))`; perform two separate fresh allocations. |
| `EnumerableIntSame()` | Cache | Return `Bit(Same(L<int>(), E<int>()))`. |
| `EnumerableStringSame()` | Cache | Return `Bit(Same(L<string>(), E<string>()))`. |
| `CrossModuleInt()` | Cross-module | Return `Bit(Same(ArrayCache.Left.Provider.Ints(), ArrayCache.Right.Provider.Ints()))`. |
| `CrossModuleString()` | Cross-module | Return `Bit(Same(ArrayCache.Left.Provider.Strings(), ArrayCache.Right.Provider.Strings()))`. |
| `StructRepeat()` | Cache | Return `Bit(Same(E<Atom>(), E<Atom>()))`; make both calls. |
| `StructFreshZero()` | Cache | Return `Bit(Same(new Atom[0], E<Atom>()))`; perform an actual fresh allocation. |
| `AllocatedLength(length)` | Storage | Allocate `new int[length]`, then return that array's Length. |
| `ReadEmptyInt(index)` | Storage | Obtain `E<int>()`, then return its element at `index`. |
| `ReadFreshInt(length, index, seed)` | Storage | Set `int[] value = new int[length]`. If `length > 0`, write `value[0] = seed` once. Then return `value[index]`. Allocation precedes the conditional store, and the element read always follows it. |
| `ReferenceDefault()` | Storage | Allocate `new object[1]`; read element 0; return 1 if it is null, otherwise 0. |
| `StructDefault()` | Storage | Allocate `new Atom[1]`; read element 0 and return its Value field. |

Left declares public static `ArrayCache.Left.Provider`, and Right separately
declares public static `ArrayCache.Right.Provider`. Each contains exactly the two
helpers, in this order: public static `int[] Ints()` returning `E<int>()`, and
public static `string[] Strings()` returning `E<string>()`. They introduce four
distinct physical MethodDefs. They have no authored fields or static constructor.

### A.2. All fifty ordered input vectors and outcomes

The following master order is used by the independent native audit. `[]` denotes
no arguments, and all integers are exact signed Int32 values. A decimal expected
result is an Int32 return value. An exception outcome names the unwrapped managed
exception type; exception messages and stack text are not the testcase oracle.

Rows 1–14 are the first complete pass over the no-argument cache/cross-module
roots. Rows 15–28 repeat that same whole pass, in the same order, without resetting
its caches between calls. They are not adjacent duplicate calls to each root.
Rows 29–32 then execute the four loop counts, followed by all storage cases.

| Master row | Entry | Argument vector | Expected return or exception type |
| --- | --- | --- | --- |
| 1 | `IntLength` | `[]` | `0` |
| 2 | `StringLength` | `[]` | `0` |
| 3 | `StructLength` | `[]` | `0` |
| 4 | `SeparateElementTypes` | `[]` | `0` |
| 5 | `CovariantCachesSeparate` | `[]` | `0` |
| 6 | `SameThroughCovariance` | `[]` | `1` |
| 7 | `FreshZeroVsCache` | `[]` | `0` |
| 8 | `TwoFreshZeros` | `[]` | `0` |
| 9 | `EnumerableIntSame` | `[]` | `1` |
| 10 | `EnumerableStringSame` | `[]` | `1` |
| 11 | `CrossModuleInt` | `[]` | `1` |
| 12 | `CrossModuleString` | `[]` | `1` |
| 13 | `StructRepeat` | `[]` | `1` |
| 14 | `StructFreshZero` | `[]` | `0` |
| 15 | `IntLength` | `[]` | `0` |
| 16 | `StringLength` | `[]` | `0` |
| 17 | `StructLength` | `[]` | `0` |
| 18 | `SeparateElementTypes` | `[]` | `0` |
| 19 | `CovariantCachesSeparate` | `[]` | `0` |
| 20 | `SameThroughCovariance` | `[]` | `1` |
| 21 | `FreshZeroVsCache` | `[]` | `0` |
| 22 | `TwoFreshZeros` | `[]` | `0` |
| 23 | `EnumerableIntSame` | `[]` | `1` |
| 24 | `EnumerableStringSame` | `[]` | `1` |
| 25 | `CrossModuleInt` | `[]` | `1` |
| 26 | `CrossModuleString` | `[]` | `1` |
| 27 | `StructRepeat` | `[]` | `1` |
| 28 | `StructFreshZero` | `[]` | `0` |
| 29 | `RepeatInt` | `[0]` | `1` |
| 30 | `RepeatInt` | `[1]` | `1` |
| 31 | `RepeatInt` | `[3]` | `1` |
| 32 | `RepeatInt` | `[17]` | `1` |
| 33 | `AllocatedLength` | `[-1]` | `System.OverflowException` |
| 34 | `AllocatedLength` | `[0]` | `0` |
| 35 | `AllocatedLength` | `[1]` | `1` |
| 36 | `AllocatedLength` | `[3]` | `3` |
| 37 | `AllocatedLength` | `[7]` | `7` |
| 38 | `ReadEmptyInt` | `[-1]` | `System.IndexOutOfRangeException` |
| 39 | `ReadEmptyInt` | `[0]` | `System.IndexOutOfRangeException` |
| 40 | `ReadEmptyInt` | `[1]` | `System.IndexOutOfRangeException` |
| 41 | `ReadFreshInt` | `[0, 0, 8]` | `System.IndexOutOfRangeException` |
| 42 | `ReadFreshInt` | `[1, 0, -2147483648]` | `-2147483648` |
| 43 | `ReadFreshInt` | `[1, 1, 7]` | `System.IndexOutOfRangeException` |
| 44 | `ReadFreshInt` | `[3, 0, 2147483647]` | `2147483647` |
| 45 | `ReadFreshInt` | `[3, 1, 7]` | `0` |
| 46 | `ReadFreshInt` | `[3, 2, -7]` | `0` |
| 47 | `ReadFreshInt` | `[3, -1, 9]` | `System.IndexOutOfRangeException` |
| 48 | `ReadFreshInt` | `[3, 3, 9]` | `System.IndexOutOfRangeException` |
| 49 | `ReferenceDefault` | `[]` | `1` |
| 50 | `StructDefault` | `[]` | `0` |

There are exactly 42 returned values and eight exceptions: one OverflowException
and seven IndexOutOfRangeException outcomes. The zero-length ReadFreshInt case
skips the seed write and then fails its read; seeded nonempty arrays retain zero
in every other element. Int32.MinValue and Int32.MaxValue above are literal input
values, not boundary values synthesized by the harness.

To reconstruct the original observation identifiers, use `entry:first-observation`
for rows 1–14 and `entry:repeated-interleaved` for rows 15–28. For rows 29–40 use
`entry:argument`, with the decimal argument shown above. For rows 41–48 use
`ReadFreshInt:length/index/seed`, with signed decimal fields separated by `/`.
Rows 49 and 50 have the literal historical labels `ReferenceDefault:48` and
`StructDefault:49`; those suffixes are identifiers, not additional arguments.

### A.3. Publication order, state and comparison procedure

The generated experiment has three separate publications. Select each root set
by filtering the declaration-order table in A.1 for its Publication column; keep
that order in the import request. All targets are `ArrayCache.Roots` in App,
with the exact parameter types and Int32 result above. Import the original Left
and Right PEs explicitly for the cross-module publication. The other publications
do not turn those helpers into additional roots.

Select input records from the master table as follows, preserving their order:

| Publication, executed in this order | Master rows in its input stream | Roots / records |
| --- | --- | --- |
| Cache | 1–10, 13–14, 15–24, 27–32 | 13 / 28 |
| Storage | 33–50 | 5 / 18 |
| Cross-module | 11–12, 25–26 | 2 / 4 |

For each publication, run the complete input stream sequentially in one native
harness process and in one freshly created generated runtime per output format.
Keep that generated runtime and its closed caches alive between records. Start a
fresh installation for each publication and for ordinary versus compact output;
never compare object references across those installations. The independent
native audit also executes the complete master sequence once; join its records
to the publication records by the exact identifiers above. No claim depends on
native framework caches being uninitialized before the harness starts.

Compare every returned Int32 and every unwrapped exception class against A.2.
Then compare the original native and both JavaScript observations and verify
actual call/closed-owner traces. The expected Array.Empty call counts follow
from the root definitions: cache executes 16 calls in each complete filtered
no-argument pass, plus `(1+0)+(1+1)+(1+3)+(1+17)=25` calls from RepeatInt, yielding
57. Storage executes its three ReadEmptyInt calls, yielding 3. Four cross-module
records each call two providers, yielding 8. The generated caches respectively
reach four owners (Int32, String, Object, Atom), one owner (Int32) and two owners
(Int32, String); each required cctor executes once per closed owner in that fresh
runtime. A native metadata scan or a retained dependency does not count as an
execution of those cctors.

This appendix defines all twenty original roots and fifty records. The separate
legal-alias, closed-entry and malformed-C03 reviews in §5, and the older 64-body
affected replay in §6, retain their own stated scope and are not extra records in
this fifty-case fixture.
