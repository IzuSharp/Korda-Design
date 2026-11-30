# Original BCL reference construction through public C03 — round four

The frozen managed-object candidate independently executes the original Tuple
constructor and getters, including their real Object constructor dependency.
Two fixed fixture roots and eight inputs agree in native .NET and both generated
JavaScript formats. Four previously uncredited selected members now have exact
physical-body, public-symbol and actual-call joins. Independent malformed-input
admission review remains open; positive execution does not establish that gate.

## 1. Outcome and ownership

R4-B05 continues the original-IL route after
[the array-cache record](bcl-array-cache-round4.md). The compiler imports the
actual CoreLib bodies for `Tuple<Int32,Int32>` and `Tuple<Int32[],Int32>` instead
of selecting authored JavaScript implementations by BCL method name. One open
constructor and two open getter bodies serve both closed declaring owners.
The same route imports `Object..ctor`, whose original body is a single `ret`.

The fresh publication contains two modules, six physical MethodDefs, two fields
and 135 public C03 expressions. All six definitions have positive calls in each
generated format. Two are authored fixture roots; the remaining four are original
CoreLib members. All eight native, ordinary-JavaScript and compact-JavaScript
results equal the independently calculated Int32 expectations in Appendix A.

The selected-member accounting is precise: one B01 row for Object construction
and three B08 rows for Tuple construction, Item1 and Item2. None belongs to the
previous 524-key / 519-row union. This record adds four exact keys and four rows,
giving a **528-key / 523-row cross-publication union**. It does not claim that all
528 members ran on this candidate. Historical family-file markers and earlier
publication totals remain unchanged.

The shared allocation, construction, receiver, field and generic-copy mechanisms
belong to [managed objects](runtime-managed-objects-round4.md). This document owns
the original BCL closure, exact member join, its independent positive replay and
the affected replay of the existing sixty-four BCL bodies. The unchanged public
Contracts assembly has 807 public types, aggregate candidate version 0.4.0 and
C03 wire version 0.2. Research does not change product task states, dependencies
or implementation authorization.

## 2. Fixed provider and fixture identities

The demonstrated host is Linux x64, .NET SDK 11.0.100 and runtime 11.0.0. The
fixture was compiled as optimized net11.0 IL with C# 15. The replay uses its
original PE with `Builds=[]`; it does not rebuild that fixture.

| Fixed input | SHA-256 |
| --- | --- |
| `Korda.ManagedReference.NativeProbe.dll` | `6e5c919ee9d0018519ae8ebc485d307d8eeb575b3766b5a5f5cf2a9e76c511a3` |
| Fixture `Roots.cs` | `75135498615ef8e0a4d9b07cb12632820317818f8846410bf5e6d825d2f0a86e` |
| Native/metadata `Audit.cs` | `78abb9b0f43ea246e4f1d48ad219d46d76e48f9085ae11faff4667576ea94a06` |
| Linked independent metadata reader | `64dc266d424259cf926b124a8a16d29543a3ec94ca66b700fd213f81bc1cbeee` |
| Two-root request before selecting the new profile | `ac4958320bd928f8d0701e8b1f0fefd669e301c7e7bf0f6e70fe1c72e2d129d8` |
| Eight fixed input records | `9c051582d7dbece1e94715ff1d4f74c8e7fe117976bb30ef44135254a64788b8` |
| Reference `System.Runtime.dll` | `4d0bd7f69338e987d460b97733327af1de61f8402c81a447d01cbdbaaa7bc8fc` |
| Implementation `System.Private.CoreLib.dll` | `44c059630500c14dff53fea4d8f9fa7b52bc4a2311787ec04d9ec631cfdf1974` |

The fixture assembly is `Korda.ManagedReference.NativeProbe, Version=1.0.0.0,
Culture=neutral, PublicKeyToken=null`, with MVID
`936b53a7-00c1-4339-b428-ac84f9574d93`. The reference assembly is
`System.Runtime, Version=11.0.0.0, Culture=neutral,
PublicKeyToken=b03f5f7f11d50a3a`, MVID
`69f7b988-7abd-4b24-980d-159457fb1bdb`, from the SDK's
`Microsoft.NETCore.App.Ref/11.0.0/ref/net11.0` directory. The implementing assembly
is `System.Private.CoreLib, Version=11.0.0.0, Culture=neutral,
PublicKeyToken=7cec85d7bea7798e`, MVID
`c12b3b25-0721-492f-92ae-ae6f3dce20c4`, from the actual runtime directory.
The facade and implementation are different assembly identities.

The selected [B01](bcl-members/B01.md) and [B08](bcl-members/B08.md) source candidates
remain pinned to Runtime `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, including
`System/Object.cs` and `System/Tuple.cs`. Those existing source links are not a
new downloaded-source byte comparison or a proof that this PE was rebuilt from
those files. This increment establishes the reference-signature-to-implementation
join and reads the actual PE bodies. It does not claim an additional official
source-byte join or execution of the upstream test suite.

### 2.1. Four exact selected declarations

All four signatures below include an instance calling convention. The two getter
documentation identities are joined to their containing property rows once;
the property identity is not counted as another executed method.

| Exact declaration identity | Selected row | Reference MethodDef | CoreLib MethodDef | Reference and implementation signature blob |
| --- | --- | --- | --- | --- |
| `M:System.Object.#ctor` | B01, line 104 | `0x06000e63` | `0x06000634` | `200001` |
| ``M:System.Tuple`2.#ctor(`0,`1)`` | B08, line 55 | `0x060012ec` | `0x060027ac` | `20020113001301` |
| ``M:System.Tuple`2.get_Item1`` | B08, line 63 | `0x060012ed` | `0x060027aa` | `20001300` |
| ``M:System.Tuple`2.get_Item2`` | B08, line 64 | `0x060012ee` | `0x060027ab` | `20001301` |

The implementation returns Void from both constructors, declaring-type parameter
0 from Item1 and declaring-type parameter 1 from Item2. The constructor parameters
are the ordered open type parameters, not parameters substituted from a convenient
closed call. A join retains the complete recursive signature, generic binder,
calling convention and both full assembly identities. A documentation name alone
cannot establish it.

| CoreLib physical body | Original IL bytes | Raw IL SHA-256 |
| --- | --- | --- |
| Object constructor | `2a` | `684888c0ebb17f374298b65ee2807526c066094c701bcc7ebbe1c1095f494fc1` |
| Tuple constructor | `02283406000602037df60a000a02047df70a000a2a` | `17642c6fdbddeee5e133269e6f4cc68b0d10299e1b84d1edd781b2937b9ec1f1` |
| Tuple Item1 getter | `027bf60a000a2a` | `0189bff1805761315c48ecae0860b5fa11a7875bfc08ac151389fd997b309feb` |
| Tuple Item2 getter | `027bf70a000a2a` | `213f9ded3a63988ae43a58cc204efce28bcfb9118b23cab2f6ea299c4f45f53d` |

These tokens and hashes select the fixed physical revision. They are not stable
public keys across rebuilding or reordering metadata. The raw IL digests also
remain separate from the recomputable public RegionBody content requirements.

## 3. Closed dependency graph and fields

The phase-one metadata slice has **nine closed method contexts, six physical
MethodDefs and eighteen token edges**. The contexts are two fixture roots, the
three Tuple methods under each of two closed owners, and Object's constructor.
The edge occurrences are two `newobj`, five nonvirtual `callvirt`, one `newarr`,
two direct Object-constructor calls, four field stores and four field loads.
Counting the same open body under two owners does not create another BCL member.

The inherited comparison slice comprises nine body-byte comparisons and eighteen
token-resolution comparisons. A separate field audit compares eight metadata
facts using PEReader and native reflection without invoking the selected methods.
The fresh positive native audit reruns its complete metadata reader: sixteen
contexts and forty comparisons across the original five-root metadata inventory.
Only the two phase-one roots receive the eight invocation records. The extra
interface-root metadata does not become generated interface-dispatch evidence.

Tuple's TypeDef is `0x020001ca`, with generic arity two and class base Object,
TypeDef `0x0200006d`. Its metadata includes BeforeFieldInit. The selected instance
construction path does not acquire an unrelated static initializer merely because
the owner is retained.

| Field | FieldDef | Attributes | Open signature | IL MemberRef |
| --- | --- | --- | --- | --- |
| `m_Item1` | `0x04000669` | Private, InitOnly | `061300` | `0x0a000af6` |
| `m_Item2` | `0x0400066a` | Private, InitOnly | `061301` | `0x0a000af7` |

Both MemberRefs name parent TypeSpec `0x1b000357`, bytes
`151287280213001301`. Decode that TypeSpec under the source declaring-type
context. For `Tuple<Int32,Int32>`, both fields have Int32 values. For
`Tuple<Int32[],Int32>`, Item1 has the exact Int32 vector reference and Item2 still
has Int32. The four closed field contexts resolve to the two physical FieldDefs.
The getter return type alone cannot distinguish the two Item2 receiver owners.

In the constructor, the direct `call` at IL offset 1 resolves to Object's
constructor. Stores at offsets 8 and 15 resolve to the exact closed Item1 and
Item2 fields. Each getter loads its matching field at offset 1. A reason chain
therefore retains fixture root → closed Tuple constructor → Object constructor,
and fixture root → closed getter → closed field. The two roots' complete
operations are specified in Appendix A; no interface slot is traversed by them.

## 4. Original IL through the shared public route

The preceding frozen array producer was tried once with the two-root request.
It exited with the first `PROFILE opcode newobj in Int32 PairSum(Int32, Int32)`
refusal and created no canonical C03. That preserved owner observation is one
whole-request refusal, not two individually tested roots. It was not rerun for
the present positive review.

The new profile is `r4-managed-objects-c03`. Existing
[public C03 records](public-contracts-core.md) carry the receiver, constructor,
fields, type arguments and locations. No public contract declaration is added.
The profile's implementation and broader construction boundaries are specified
in [managed objects](runtime-managed-objects-round4.md).

For this actual closure, `newobj` becomes a NewObjectExpression naming the exact
nonstatic constructor and closed allocation owner. Instance IL argument zero
becomes ThisExpression; declared parameters keep their own zero-based ordinals.
The original constructor calls Object on that same allocated receiver and
initializes its own readonly fields. Each `ldfld` remains a field location plus
typed load. The array-valued Item1 retains the existing array carrier, so a store
through the extracted alias is observed by the next getter call.

The five original nonvirtual `callvirt` sites preserve receiver checking before
the direct instance invocation, after the ordered receiver and argument captures.
All eight positive records use constructed nonnull receivers. They therefore
exercise the valid path, not null-receiver exception ordering. Removing an entire
check could describe a different well-typed direct-call C03 program; a public
verifier alone does not prove that such a program translates the original IL.
The separate runtime record owns the actual null/order comparisons.

### 4.1. Public identity and actual calls

The current canonical method key uses the existing UTF-16 length-framed protocol.
For instance methods it adds `HasThis` to the framed signature tuple; static
method spelling is unchanged. An instance key is:

`"M" + Frame(ownerFullName) + Tuple("F", [name, genericArity, Tuple("P", parameterSignatures), returnSignature, "HasThis"])`.

The ordered type and method argument vectors remain on MethodReference and field
references. The open key is not duplicated for the two Tuple instantiations.
The module identity is load scope `r4`, the full CoreLib assembly identity above
and module name `System.Private.CoreLib.dll`; MVID and PE hash are revision data.
The independent join selects the exact Origin MethodToken under that PE, checks
structured owner/signature fields, and then joins the current symbol to actual
calls. It does not reuse the pre-HasThis development key by display name.

| Actual provider symbol | Current canonical-key SHA-256 | Ordinary calls | Compact calls |
| --- | --- | --- | --- |
| Object constructor | `1b11358cb9c13a30227b9dd4ae971f67379e01e105007062a7913c1b37e2ff0e` | 8 | 8 |
| Tuple constructor | `db0f858e13317cf4e5b2c8fe9d39e111b13e6b688f202557d863d355fe695c6e` | 8 | 8 |
| Tuple Item1 getter | `3611a4ce2430ff934a3bed002fbb7addc5fb616b5417978a474fc8e738d3dba1` | 11 | 11 |
| Tuple Item2 getter | `b84dffb682dba8151ef7c5399223303a9d640a35d163862f5db2603be992006e` | 8 | 8 |

PairSum has five calls and PairArrayAlias three in each generated format.
Item1's eleven calls are five from PairSum plus two per PairArrayAlias call.
Each of the eight newly constructed tuples invokes the original Tuple and Object
constructor bodies once. These are generated execution traces, not static call
sites or an assertion that the native JIT retained eight separately observable
Object-constructor invocations.

## 5. Independent positive review and accounting

The reviewer freshly invokes the fixed PE using its independent native audit,
imports the original two-root request, runs the separate public-C03 verifier,
emits both JavaScript formats and executes the unchanged eight inputs. It checks
the emitted recipes, module hashes, verifier proof, copied Contracts identity,
raw PE/body joins and actual call maps. The new canonical bytes equal the owner's
publication, but execution output is regenerated in a separate directory.

All seventeen frozen primary/auxiliary assets match the announced seal before
and after. The broader positive driver checks 212 used asset identities before
and after, with 76 recorded assertions. This is independent execution of the
positive fixture using the same frozen implementation, not a second compiler
implementation or a hostile-input audit.

The separate member join rereads all 34 formal packets and 11,076 declaration
rows. It reconstructs the historical 460 method/accessor keys over 455 rows and
joins the previously executed sixty-four disjoint keys/rows. Forty pinned inputs
to the earlier accounting preparation remain unchanged. The four actually called
provider bodies match the exact reference/implementation signatures, current
public keys, fixed PE/MethodDefs/MVIDs and original IL digests.

Object's existing B01 row has target, source and earlier observation markers, but
no historical R3 execution marker. The three selected B08 rows have target-only
markers. All four belong to the 206-type / 11,076-declaration selection, and none
is in the preceding 524-key union. The two fixture entries, private fields, closed
instantiations and containing property identities add no further keys or rows.
The resulting 528 / 523 total is a union of separately identified publications;
the old 34 member files and earlier ledger sections are not rewritten.

### Independent admission remains open

The independently prepared malformed-input material and its helper were not
executed in this increment. No prepared case, built helper, valid-input proof
or owner control is relabeled as a completed independent negative review. In
particular, independent rejection coverage for wrong closed class owners,
readonly stores, receivers and constructor dependencies remains open. The
positive native/C03/JavaScript result and four-member join are complete within
their stated scope. They do not establish general constructor, interface,
virtual-call, exception, generic-copy or whole-family admission.

## 6. Affected replay of the existing sixty-four bodies

The same frozen candidate receives a separate fresh replay of the unchanged
BitOperations and scalar requests from
[the original closure publication](bcl-closure-round4.md#reproduction-and-continuation).
The original member list and complete input-set formulas there remain the test
definition; this increment generates no new cases.

| Existing group | Original bodies / fixed inputs | Public C03 expressions | Native / ordinary / compact / independent expectation |
| --- | --- | --- | --- |
| BitOperations leaves | 12 / 702 | 426 | All 702 equal |
| Scalar methods | 52 / 2,508 | 880 | All 2,508 equal |

The driver freshly imports, verifies and emits both groups. It compares the
outputs with the separate fixed-width rotation, popcount, parity, extrema,
arithmetic and representation expectations. All sixty-four exact called keys,
call counts and physical member joins match the prior ledger. It checks 229
assets before/after, and an explicit freeze join rechecks all seventeen sealed
core/helper assets. New member credit for this affected replay is zero.

The two new canonical hashes are
`500cb74ca810573ebea886509a0d906179a234bfcacaa6b070561bc462c130f7`
and `59c3afd83d37a2ef1d4ebe895e62896a47c49b0eee80e307037d027e21716dd0`.
Each receives a new proof and emission recipe. The first-807, value and array
publications remain distinct. This replay does not repeat the historical
collection campaigns or the earlier sixteen-site / thirty-two-outcome branch
instrumenter. It cannot establish the remaining unexecuted BCL surface.

## 7. Frozen publication and review identities

The emission recipe is `r4-c03-emitter/5-managed-objects`. The existing private
dependency policy remains `r4-c03-dependencies/2`: MethodBody content derives
from the exact public Wire RegionBody under `c03-region-body/0.2`, field content
from FieldDefinition under `c03-field-definition/0.2`, and nominal type shape
retains the provider PE pin. Those semantic domains are separate from raw IL.

| Artifact or executed report | SHA-256 |
| --- | --- |
| Candidate-1 seal, eleven primary and six auxiliary assets | `38a5cafb0d416bcd3ed649bbed878b8bcca1a87ea73f3726e18c6bbce03f905b` |
| Contracts DLL | `4ce13a70956f425e6f1a837f7a27c11c2354d647bd594f95b1a663b956ba10c3` |
| Producer DLL | `14a50e3957a20e3ba6533e9529b45c5017a55adda8c7b94a051e6e425c25bbb7` |
| Separate verifier DLL | `c2158560567377cc2eb5f91eb8d66cda4c776122d274c96007876b7904b55d49` |
| C03 consumer source | `710d52591dbb24e41417d51cb9a59f4222b81c0e1f18f6f2a468565c4de8ef71` |
| Runtime source | `4aad86abc78f4b39d9444bb438dc93e59ce794a064179f411d57488b6bffa716` |
| Emitted runtime | `17c09d41c7695d84dca617fed0daa60645c10b36d6d9abc88246a43e1993d51f` |
| Fresh original-Tuple canonical C03 | `2140005346f2d4e688a3f5e1f7aee198465529d4b0b0e9dc1acf77f21df7fd10` |
| Its independent verifier proof | `e9594f01047d40c964cef075c82ebb5e3805460a339205fac08f509024148ffd` |
| Fresh eight-record positive review | `c2d8e717f2b3008cce5359be5a61eb8dcb920cbf5b410a8653779a1589f0ed12` |
| Positive actual-call / member-ledger join | `b9b406d935058e6f91e9371e7581d20d5294011a450e0f4c87688876c925b1f8` |
| Earlier field metadata audit, no selected-method invocation | `34c38a0ea3c781af7c08b6e99986dada8cebbaf2ab0528955590a7eaf0d00862` |
| Existing 64-body / 3,210-input affected review | `047c9a751208a86311b669bcb25d7c5b14ddd429ee3a531be392454ad7a00dc8` |
| Its seventeen-asset freeze join | `2e06581ca94036ba21113d43bbff008f1e420fef2a05393a402bedf4f0723617` |

Ordinary, compact and runtime recipe fingerprints respectively are
`327444ce44685cc26221396350bac6d521353798c2d57734529e0458894f231b`,
`a53c3531f01c73bb2cf936011895f9e248f9f69400549a614f34055ae3ecffe3`
and `33436288c7be71add9d2bd6799df9db6151585f8c2957d00a2a24ae9aab068e7`.
Babel parser/generator versions are 8.1.3 and 8.1.4. The positive driver and
member-join reports retain the concrete commands and machine paths temporarily;
the semantic test definition below does not require those temporary files.

## Appendix A. Complete positive-fixture reproduction

### A.1. Root definitions and state

Create an optimized net11.0 C# 15 fixture with public static class
`ReferenceProbe.Roots`. Both public methods return System.Int32, have no generic
method arguments and use unchecked Int32 addition. They must reference the actual
SDK Tuple type; an authored replacement Tuple class would change the experiment.

| Root and ordered parameters | Complete operation |
| --- | --- |
| `PairSum(Int32 first, Int32 second)` | Construct a fresh `System.Tuple<Int32,Int32>(first, second)`. Read Item1 once, then Item2 once, add the two results with unchecked Int32 arithmetic and return that value. |
| `PairArrayAlias(Int32 seed)` | Allocate a fresh Int32 vector of length one. Construct a fresh `System.Tuple<Int32[],Int32>(thatArray, 7)`. Read Item1 into a local array alias. Store seed at index zero through that alias. Read Item1 again, load its element zero, then read Item2; return their unchecked Int32 sum. |

Each root allocates its own tuple on every invocation. PairArrayAlias also
allocates its own vector on every invocation. There are no fixture statics,
counters or cross-record mutable objects. Preserve the repeated Item1 read; replacing
it with the first local alias would change the expected getter-call count. For
an integer sum `s`, the independent expectation is
`wrap32(s) = ((s + 2^31) mod 2^32) - 2^31`, with nonnegative modulus.
PairSum therefore expects `wrap32(first + second)` and PairArrayAlias expects
`wrap32(seed + 7)`.

The fixed root MethodDefs are `0x060002ad` and `0x060002ae` respectively. Their
original IL byte strings are
`0203736303000a0a066f6403000a066f6503000a582a` and
`178d820000011d736603000a0a066f6703000a16029e066f6703000a1694066f6803000a582a`.
Their raw IL SHA-256 values, in the same order, are
`0e9d281465e4350b3c9fe128176436284cac61293709bf58962a995ef803af98`
and `f383aebdb1b332e83a289084fcd297cf94bbb5ee0804c7ec59fe7f4f4d17a182`.
Recompilation can change PE hashes, MVIDs and tokens. Reconstructing this semantic
fixture after deleting the temporary experiment creates a new pinned publication;
it does not reproduce the old PE bytes merely by repeating these method names.

### A.2. All eight inputs, in execution order

All arguments and results are signed Int32 JSON numbers. Every row is a successful
value; there is no expected exception in this matrix. Use the same ordering in
one native request stream and in each separately installed JavaScript variant.

| Order | Input identity | Root | Ordered arguments | Expected value |
| --- | --- | --- | --- | --- |
| 1 | `pair-zero` | PairSum | `[0, 0]` | `0` |
| 2 | `pair-mixed` | PairSum | `[-5, 17]` | `12` |
| 3 | `pair-max-wrap` | PairSum | `[2147483647, 1]` | `-2147483648` |
| 4 | `pair-min-wrap` | PairSum | `[-2147483648, -1]` | `2147483647` |
| 5 | `pair-cancel` | PairSum | `[123, -123]` | `0` |
| 6 | `array-alias-negative` | PairArrayAlias | `[-7]` | `0` |
| 7 | `array-alias-zero` | PairArrayAlias | `[0]` | `7` |
| 8 | `array-alias-wrap` | PairArrayAlias | `[2147483647]` | `-2147483642` |

These are exactly the first eight byte-preserved records selected from the
earlier twelve-record native preparation. The other four preparation records
involve interface dispatch and do not participate in this generated publication.
There is no hidden warm-up, repeat loop or extra cross-record setup invocation.

### A.3. Replay and identity checks

Use the fixed .NET provider above and set `DOTNET_CLI_TELEMETRY_OPTOUT=1` and
`DOTNET_SKIP_FIRST_TIME_EXPERIENCE=1` on every .NET invocation. Build only a new
scratch fixture if the old one has been deleted; retain its own actual source,
assembly identity, PE SHA-256, MVID and raw bodies. Do not restore or attribute an
unavailable compiler binary using a historical hash alone.

The root request contains `Builds=[]`, those two fully qualified method signatures
and return types, the actual fixture PE path and profile
`r4-managed-objects-c03`. No method or declaring-type argument is needed at these
static roots. Their bodies themselves supply the closed Tuple arguments. The
input protocol is one `{id, entry, args, expected}` JSON object per table row.

Invoke the fixed PE natively with the eight Int32 argument arrays. Independently
read PE bodies and resolve MemberRef/TypeSpec operands under both ordered generic
contexts, comparing the resolved assembly, owner, definition token, substituted
signature and raw body with native metadata reflection. Do not invoke the other
roots merely because the metadata reader inventories them.

Then import the same PE and two roots into public C03, run the independent
verifier, emit ordinary and compact modules, and install each variant into its
own fresh runtime. Run all eight records once in each variant and compare every
result with native and `wrap32`. Require two modules, six open methods and two
original fields for this unchanged fixture/profile. Join the generated trace to
the full module/symbol identity and its Origin's fixed physical MethodDef;
require the six per-method call counts specified in §4.1. Observe references and
field aliases through the actual imported code, not a host Tuple substitute.

Finally, recheck the frozen implementation/helper identities, current proof and
recipe hashes and the selected-reference/member join. Reuse the full input
definitions in the earlier closure record for the affected sixty-four-body
replay. Keep static metadata discovery, valid-input execution, any future
negative admission review and member credit as separate report fields.

## 8. Phase-two original ITuple dispatch and member accounting

Phase two independently executes the four previously prepared interface records
through profile `r4-managed-interfaces-c03`. The original NativeProbe PE and
provider revisions in §2 are unchanged. Three static roots execute four records
in native .NET and in each generated format: values 2, 2 and 31, followed by the
complete expected NullReferenceException. The publication contains two modules,
nine physical method definitions, eight executable bodies and seventy public
C03 expressions. One imported definition is the abstract ITuple Length slot;
it has no body and receives no actual body call.

This candidate-1 positive result adds **one exact original BCL key and one
already-selected private property row**. The maintained cross-publication union
becomes **529 keys / 524 rows**. The preceding phase-one 528 / 523 result remains
its own historical publication. Repeating the same body on a subsequent repaired
candidate cannot earn another key or row. The shared dispatch mechanism and its
separate admission evidence belong to
[managed interfaces](runtime-managed-interfaces-round4.md).

### 8.1. Reference declaration, concrete body and abstract slot

The selected row is B08 line 66, whose existing declaration is
`private int System.Tuple<T1, T2>.System.Runtime.CompilerServices.ITuple.Length { get; }`.
Its property identity is
``P:System.Tuple`2.System#Runtime#CompilerServices#ITuple#Length`` and its accessor
identity is
``M:System.Tuple`2.System#Runtime#CompilerServices#ITuple#get_Length``.
These two documentation identities describe one selected row, not two new
executed members. The row's historical target-only marker remains unchanged.

| Identity role | Exact fixed identity | Executable body and credit |
| --- | --- | --- |
| Selected reference accessor | System.Runtime 11.0.0.0, MethodDef `0x060012f0`, declaring generic definition ``System.Tuple`2`` | Reference declaration used for the exact signature join; no execution credit by itself |
| Actual explicit implementation | System.Private.CoreLib 11.0.0.0, MethodDef `0x060027ba`, declaring generic definition ``System.Tuple`2`` | Private managed body, IL `182a`; two actual calls per generated format; one new selected key and row |
| Public interface declaration | System.Private.CoreLib 11.0.0.0, `System.Runtime.CompilerServices.ITuple.get_Length`, MethodDef `0x060081d0` | Public abstract declaration, RVA zero, absent IL and public C03 Body; zero body calls and zero new credit |
| Physical binding | CoreLib MethodImpl row `0x190007a9` | Binds declaration `0x060081d0` to body `0x060027ba`; the row is not itself an executed member |

The first three method signatures are exactly `200008`: instance, nongeneric,
no declared parameters and Int32 return. The join retains the two full assembly
identities and MVIDs in §2, the exact owner, calling convention, recursive
signature and original PE revision. Public ITuple is not one of the 206 selected
types, and its abstract property is not a separate row in the 11,076-declaration
selection. Public accessibility is therefore neither the selected-row test nor
evidence that a body executed.

The concrete original IL digest is
`7f83f7bda2d63959d34767689f06d47576683d378d9eb8d09386c9a020395c53`.
The current concrete public key has SHA-256
`9aa92e30dfdda27a45e556173dbba2de9fd6e6c1cc8574f2e5e6d2c137c4f8a1`;
the abstract declaration key has SHA-256
`a34a40fcbfcfe541310ad2556473b191f6749a473bc473d719f4d379374105f8`.
Both are joined through complete module-qualified symbols and physical Origins.
The raw IL digest is not a public RegionBody content hash.

The interface profile extends the instance key for an explicit implementation
with its complete module-qualified explicit-declaration associations, including
the constructed interface type. HasThis remains explicit. A declaration's
display name, MethodDef number or substituted return type cannot identify that
association. The generic Tuple definition still owns one open Length body;
the actual receiver here is `Tuple<Int32,Int32>`.

The earlier selected-source candidate for System/Tuple.cs remains the fixed
Runtime commit recorded in §2. This increment reads actual reference and
implementation PE metadata and IL. It does not add a downloaded-source byte
comparison, rebuild the provider, or execute an upstream test suite.

### 8.2. Complete four-record test definition

Reconstruct three public static, parameterless, nongeneric Int32-returning methods
on `ReferenceProbe.Roots`. Use the SDK's actual Tuple and ITuple definitions.
Use an authored sealed class `ReferenceProbe.AlternateTuple : ITuple` only for
the distinct concrete receiver control; its explicit Length getter returns 31,
its explicit Object-valued indexer returns null for any Int32 index, and its
public parameterless constructor calls Object's constructor. The indexer is
required by the C# interface implementation but is never invoked by these tests.

| Root | Complete operation | Original fixture MethodDef and IL |
| --- | --- | --- |
| `TupleLength()` | Construct a fresh `Tuple<Int32,Int32>(11, 29)`, store it in a local statically typed ITuple, and return that local's Length property through the interface. | `0x060002af`; `1f0b1f1d736303000a6f3900000a2a` |
| `AlternateLength()` | Construct a fresh AlternateTuple, store it in an ITuple local, and return Length through the same interface declaration. | `0x060002b0`; `73b40200066f3900000a2a` |
| `NullLength()` | Set an ITuple local to null and return its Length property through the interface. Do not replace the call with an authored throw. | `0x060002b1`; `146f3900000a2a` |

There are no fixture statics, retained receiver objects, setup calls or warm-up
iterations. Each first-root invocation constructs a new tuple. Execute the rows
below in order in one native request stream, and repeat the same stream in each
separately installed fresh JavaScript runtime. Every argument vector is empty.

| Order | Record identity | Root | Arguments | Complete expected observation |
| --- | --- | --- | --- | --- |
| 1 | `tuple-slot-first` | TupleLength | `[]` | Int32 value `2` |
| 2 | `tuple-slot-repeat` | TupleLength | `[]` | Int32 value `2` |
| 3 | `same-slot-other-class` | AlternateLength | `[]` | Int32 value `31` |
| 4 | `null-slot-no-body-use` | NullLength | `[]` | Error type `System.NullReferenceException`, message `Object reference not set to an instance of an object.`, and `inner: null` |

For each successful row the observation is `{id, value}`. The failing row is
`{id, error: {type, message, inner}}` with the exact strings and null above.
The native reflection harness unwraps the invocation wrapper before serializing
the target exception. All three lanes equal these complete records; comparing
only an exception type would be a narrower result.

The two Tuple invocations are distinct records, not an aggregate repeat count.
The third row distinguishes two concrete targets for one declaration. The fourth
requires null checking before any target body is entered even though the original
Tuple Length body itself only returns a constant. These bounded observations do
not establish all interface inheritance, generic variance or default-interface
method behavior.

### 8.3. Actual body attribution and exact member credit

Each JavaScript run snapshots the runtime call map before and after every root
invocation. The difference must equal the complete role map below, not merely
contain the desired Length symbol.

| Record | Required actual-call delta in each generated format |
| --- | --- |
| `tuple-slot-first` | TupleLength root once; original Tuple constructor once; original Object constructor once; original private Tuple Length body once |
| `tuple-slot-repeat` | The same four bodies, once each |
| `same-slot-other-class` | AlternateLength root once; authored AlternateTuple constructor once; original Object constructor once; authored private AlternateTuple Length body once |
| `null-slot-no-body-use` | NullLength root once; no constructor, concrete interface body or abstract-slot body call |

| Body or declaration | Physical provider / MethodDef | Calls per generated format |
| --- | --- | --- |
| TupleLength root | Original fixture / `0x060002af` | 2 |
| AlternateLength root | Original fixture / `0x060002b0` | 1 |
| NullLength root | Original fixture / `0x060002b1` | 1 |
| AlternateTuple constructor | Original fixture / `0x060002b4` | 1 |
| AlternateTuple private Length | Original fixture / `0x060002b2` | 1 |
| Tuple constructor | CoreLib / `0x060027ac` | 2 |
| Tuple private Length | CoreLib / `0x060027ba` | 2 |
| Object constructor | CoreLib / `0x06000634` | 3 |
| Abstract ITuple Length declaration | CoreLib / `0x060081d0` | 0; no body |

Thus each generated format executes eight distinct bodies and thirteen calls.
The fixture supplies five bodies; CoreLib supplies three. Tuple construction and
Object construction already received credit in phase one. Only private Tuple
Length is new. Neither Item1 nor Item2 is called in these four records. Native
value/exception equality is reported separately; these call counts do not claim
that the native JIT preserves separately observable constructor calls.

The ledger reader reuses the exact formal-row and reference/implementation joins
and recomputes membership in the disjoint historical sets: 460 keys / 455 rows,
the existing 64 keys / 64 rows, and phase one's 4 keys / 4 rows. The new concrete
getter is absent from all three sets. Joining its current actual call to the
selected accessor produces 529 / 524. The abstract declaration, authored
fixture methods, MethodImpl row, property alias and closed receiver instances
add zero further credit. This is a cross-publication union, not an assertion
that 529 methods were executed by this interface publication.

### 8.4. Independent execution, reader correction and remaining gates

The reviewer freshly executes native .NET, imports the unchanged original PE,
runs the separate public verifier, emits both formats and executes all four
records. It checks complete outputs, physical Origins and original IL, current
public symbols, proof/recipe/output hashes, aggregate calls and the per-record
differences above. All seventeen sealed core/auxiliary assets and the three
readonly runtime metadata providers match before and after; the positive driver
records 267 unchanged used asset identities.

The first analysis reader then failed after all six target stages had succeeded.
It had incorrectly required closed Int32/Int32 arguments directly on Tuple's
open MethodImplementation. Valid public C03 keeps the declaring-owner parameters
there; the actual NewObjectExpression and constructor reference carry the closed
receiver arguments. A separate readonly finalizer binds each parameter by its
complete `Parameter.Owner` and `Ordinal`, substitutes from that actual receiver,
and compares the complete declaration/body references. It does not substitute by
name or assume that every parameter belongs to Tuple. The original failure,
driver, outputs and canonical C03 remain preserved. This reviewer assumption
correction changes no producer/runtime bytes and performs zero additional target
executions.

The separately prepared twenty-one independent admission controls in §5 remain
unexecuted. This four-record positive review does not supply that missing gate.
After candidate 1 was sealed, a separate root-owned review observed a different
closed-interface association admission defect and the owner began a verifier
repair. That result does not invalidate the successful original-PE observations
or duplicate their member credit. Candidate 1 is retained as this historical
positive publication; a repaired candidate requires its own final positive and
affected-replay receipts before release. No candidate-2 success is inferred here.

### 8.5. Candidate-1 identities and reproduction procedure

| Phase-two artifact or observation | SHA-256 |
| --- | --- |
| Interface candidate-1 seal | `e346f94644c947486a9da652ba5cb9f8e5b685071ba09c6eecda346aa92a082c` |
| Frozen positive-review preparation | `ce6c240275f833d995c2253ab093103c6f5c2b4df5a98ce5e30af61bb52dd577` |
| Fresh canonical C03 | `124a4b3d6dee8c9f4be7da0ae635448406fb0f974bf8d85dcbac2c843ae4a400` |
| Separate verifier proof | `c7eb01b7d686032e8738b49025f00fa4bd4aaec2110f94362079f34c5fd04760` |
| Emission manifest | `a049b6273dfa5d34620b1ad3d7b21a3fd785b90d7d25eab8d84cd7aeff593951` |
| Each complete four-record native / ordinary / compact output | `63c198a0774c6c18e18da7bff33dc9085e916d2c2db45566b8ce5923e959caae` |
| Independent positive review after readonly finalization | `d7a97176973c63a6b3b2426c91c0a58fa497bc3680a1c16c3c119cfeb41d4a59` |
| Actual-body / selected-member join | `02f3cb94e54d0607321795fa0efc12226588e2aebdea18c015f2ebfeb51de51d` |
| Exact owner/ordinal substitution analysis | `28f0055776fae61e716e5f552514464c13d4e8cb76af837f67bbbf4865111990` |
| Preserved first reviewer-reader failure | `3d3d6028e303c3b82fb2cc6f1ccb5bf546515f315fef0179519834907a728d1e` |

The emission recipe is `r4-c03-emitter/6-managed-interfaces`. Its candidate-1
ordinary, compact and runtime fingerprints respectively are
`da3cecb2c75ba4f21fa073e10f95c55919326411273cc4f20e58facd1a715119`,
`315b2abfb4d4577a007c6e216bbbf7d06cd4c6fa60079050e62025758a9b3c43`
and `1e99f8facfb16bfb174e3e58485e826192356efa150178646f2812c25b8de30f`.
The unchanged Contracts identity remains the 807-public-type binary in §7.

For reconstruction, use the original fixed provider and fixture if retained;
otherwise compile exactly the three operations and AlternateTuple declaration
in §8.2 as a new optimized net11.0 C# fixture and pin its own PE/MVID/raw IL.
Rebuilding creates new physical identities, not the old hashes by assertion.
Create a root request with `Builds=[]`, the exact fixture path, the three full
static method signatures, empty parameter/type/method argument vectors and
profile `r4-managed-interfaces-c03`. Supply precisely the four ordered records
above. Set both .NET telemetry/first-run environment variables specified in
Appendix A on every .NET invocation.

First invoke that PE through an independent native reflection harness and compare
the complete values/errors. Then import the same request into public C03, verify,
emit both formats and run each in a fresh runtime. Resolve the actual call map's
complete module/symbol keys through BinaryOrigin's provider revision and MethodDef.
Read and compare the exact original private body, abstract declaration and
MethodImpl relationship; instantiate open-owner arguments from the actual
allocation as in §8.4. Require precisely the per-record and aggregate call maps
in §8.3, including no target call for null. Finally, recheck all sealed assets,
provider pins, proof, emission recipes and historical ledger intersections.
Keep native execution, generated body calls, static metadata, admission controls
and selected-member credit as separate fields. The transient review scripts are
convenient implementations of this procedure, not the only test definition.

### 8.6. Final candidate-2 positive replay

Candidate 2 changes only the verifier source and DLL among the seventeen sealed
core/auxiliary assets. The separate root-owned review had shown that matching an
explicit body's interface declaration symbol alone could admit a different
constructed interface argument binding. The repaired verifier checks the complete
constructed-interface membership. The new generic-interface control and its
repair evidence belong to the managed-interface record; this original ITuple
fixture uses a nongeneric interface and does not independently establish that
negative guard.

After the new freeze, the reviewer freshly executes the same four original
records again through native, import, verification, emission and both JavaScript
formats. The corrected owner/ordinal reader is now part of a separately pinned
positive driver. It constructs no new test cases. The new execution confirms the
same canonical bytes, complete values/errors, exact implementation mappings and
all per-record actual call differences in §8.3. It revalidates the already-credited
private Tuple body and adds **zero** further keys or rows. Candidate 1's first
execution, reader failure, readonly finalization and member join remain intact.

All seventeen final core/auxiliary assets, the three readonly provider pins and
272 used positive-review asset identities are unchanged before/after. The final
public Contracts binary still has 807 public types. The new verifier changes
the proof and the bound emission recipes even though this canonical is byte-for-
byte unchanged. Runtime source is unchanged; the emitted runtime includes the
new recipe identity and therefore has a different artifact hash.

| Final phase-two artifact | SHA-256 |
| --- | --- |
| Interface candidate-2 seal | `3dbdad52bec1c2dca25b20372ed49317328827ee63802216efd047edd662e417` |
| Corrected positive-driver preparation | `52eef6461ddf51e1a11ed296cd2fa1794a370d102711ca6757ef2b36ffa7a1ee` |
| Final verifier DLL | `4de256c64e9ceb67897ce888a88c8ab670096b7c3f7f8a1e7fa6dcf522629c8a` |
| Fresh final verifier proof | `1acbe4b8d5a9a17c393590f757fd7d94fc26cb8c0c5174cfa92714ff413e71da` |
| Final emission manifest | `c5b718a9a19f9214e9335d35d567dbede99a288869041d35e55549b59579d232` |
| Final emitted runtime | `e0cd21ef6cdec1b816a35e5f18bd569b3689d632e34a5092a31169756abeabdd` |
| Fresh four-record positive review | `bbb826b35c993ac35d187b609c96c055f7a0a1e7423bcc96f8f7a09fbc3e5992` |
| Fresh actual-body/member rejoin | `75471c02475161882efe9a227a7961a239d892f26ed8da6a203cfbadac370a6b` |
| Final positive and affected-evidence index | `6564fe03d387de1671f4c1f742fa81a52f4ca2121f8cf374e26db950bf05521a` |

The final ordinary, compact and runtime recipe fingerprints respectively are
`e40e8b19cf6b334e18ef0bcc59390a73e888de0b2f27ec55f13a900a95f94130`,
`17e83748a7543cf95b1b0626927e46b4b5c427a5510623ad07305662789a4824`
and `57959c8d1f564d376553808d0cf23b9cb57afae7f6ef9cf38fb09e619ff22955`.
The profile's private dependency policy is
`r4-c03-dependencies/3-interfaces`; the managed-interface record defines the
additional interface-declaration and dispatch-binding content requirements.
Physical IL, public semantic content, proof and recipe identity remain separate.

### 8.7. Final affected replay of the existing sixty-four bodies

Only after candidate 2 freezes does the reviewer rerun the unchanged sixty-four
original BCL bodies and 3,210 records defined in §6 and the linked closure
reproduction section. The existing positive driver, request files, input order,
expected values and physical member ledger are unchanged. This is fresh native,
public-C03 import/verification, emission and ordinary/compact execution, with the
same independent mathematical expectations. There are no newly generated inputs.

| Existing group | Actually replayed bodies / records per lane | Public expressions | Result |
| --- | --- | --- | --- |
| BitOperations leaves | 12 / 702 | 426 | Native, both generated formats and independent expectations all equal |
| Scalar methods | 52 / 2,508 | 880 | Native, both generated formats and independent expectations all equal |

All sixty-four called keys, exact call counts, original CoreLib MethodDefs,
MVIDs, PE/body joins and the old member ledger remain unchanged. The two public
canonical hashes remain `500cb74ca810573ebea886509a0d906179a234bfcacaa6b070561bc462c130f7`
and `59c3afd83d37a2ef1d4ebe895e62896a47c49b0eee80e307037d027e21716dd0`.
Their final proof hashes respectively are
`5747c3c71f13801a22853dfe4238d08b3bacccb5aac8c4db662fce1b035e7286`
and `cc60bf20cca8587dcf0d270b448f55522b46b315221fcf756047586927bcbded`.
New proofs and recipes bind the current verifier; unchanged canonical bytes do
not allow reusing an old proof as the final execution evidence.

The affected report is
`9b4421ece25ca24491893dc5043f156e37febe6454ba4f710f080110c0c7417d`;
its seventeen-core-plus-three-provider freeze join is
`7871a7813730f795fff74f7f0e07086acd28fbd271283fbecb0f0b8b4c45e7b1`.
The driver checks 229 assets before/after; the explicit join also verifies seven
input/driver/historical-ledger pins, including the unchanged earlier joint seal
`2e06581ca94036ba21113d43bbff008f1e420fef2a05393a402bedf4f0723617`.
All pass. This affected run adds zero keys and rows. It does not rerun historical
collections, the older branch instrumenter, the interrupted twenty-one admission
preparations, or another agent's interface matrix. The final maintained union
remains 529 / 524 across the separately pinned publications.
