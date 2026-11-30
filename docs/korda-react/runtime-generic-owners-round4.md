# Round-four exact generic declaring-owner normalization

Status: bounded research on the fixed Linux x64 runtime. Product implementation
remains unauthorized. This increment repairs declaration lookup in the producer
used by [managed objects](runtime-managed-objects-round4.md) and
[managed interfaces](runtime-managed-interfaces-round4.md). Contracts remain
aggregate candidate 0.4.0, C03 wire 0.2 and 807 public types. The verifier,
consumer, runtime, public symbol format and emitter recipe are unchanged.

Three legal C# roots define nine input records. Before the repair, the base-member
root passed its three records; the other two roots stopped during import because
an inherited member from another module shared the same numeric metadata token.
After the repair, the owner and an independent reviewer each executed all nine
through the same fixed PEs, public C03, separate verification and static ordinary
and compact JavaScript. These are repeated executions of nine inputs, not eighteen
distinct cases. An additional 611 existing records were independently replayed.

## 1. Fixed source and physical identities

The native fixture uses SDK 11.0.100, runtime 11.0.0, C# 15 and `net11.0` class
libraries. All three projects enable nullable analysis, optimization and
deterministic compilation; each explicitly includes its one source file.
`CrossGenericDerived` references `CrossGenericBase`; `CrossGenericOwnerProbe`
references `CrossGenericDerived` and receives the base dependency transitively.
All fixture assemblies have version `1.0.0.0`, empty culture and public-key token,
and a module named after the assembly plus `.dll`. Public import scope is `r4`.

| Assembly | MVID | PE SHA-256 |
| --- | --- | --- |
| CrossGenericBase | `74d11b87-eefb-4e0f-98dd-30bdc6826cb7` | `25b952ae190de96ac7f56c94304efc4904969f9cb696330c12799aeb6e6292ca` |
| CrossGenericDerived | `3860e775-82fb-47b7-9af3-850a9d1214c5` | `cdacb4d2d130a4d2e8742a850d70a68fe17e8860aa0ba4e1161c6a720822d675` |
| CrossGenericOwnerProbe | `460a7345-3054-49b9-8890-f309a63c14dd` | `e3abb7d9959666dcf3db19421f1ce30c2ca45e440ae54cee4e7ced6f186a142a` |

The original source SHA-256 values are respectively
`42eb65df986b9de57187558a5a5a296ed8e4a585f6fb47a268c4fc92ca7b3d44`,
`fefe9adcfd9f3cc0007c24b0ca7fc17261da18e0c36258db8ecfc70461cf4fdd`
and `d3dd6bcc7baf1507a65ce0296e2136a33e282807b1504df920ce2f3f1a18a1f4`.
The prepared fixture seal is
`6c129b8088dd134d0b5f542efd990de4f3cc6e86902fa6ac1fce3a8d9c1ec83f`.
CoreLib is the existing fixed revision
`44c059630500c14dff53fea4d8f9fa7b52bc4a2311787ec04d9ec631cfdf1974`,
MVID `c12b3b25-0721-492f-92ae-ae6f3dce20c4`; its real constructor body remains
part of the imported closure. This increment adds no BCL member credit.

## 2. Complete fixture definitions and ordered inputs

`Base.cs`, compiled as `CrossGenericBase`:

```csharp
namespace IndependentGenericOwner;
public class MethodBase<T>
{
    public int BaseRead() => 11;
}
public class FieldBase<T>
{
    public int BaseValue;
}
```

`Derived.cs`, compiled as `CrossGenericDerived`:

```csharp
namespace IndependentGenericOwner;
public sealed class MethodDerived<T> : MethodBase<T>
{
    public int OwnRead() => 22;
}
public sealed class FieldDerived<T> : FieldBase<T>
{
    public int OwnValue;
}
```

`Host.cs`, compiled as `CrossGenericOwnerProbe`:

```csharp
namespace IndependentGenericOwner;
public static class Entry
{
    public static int BaseMember(int value)
    {
        var receiver = new MethodDerived<int>();
        return unchecked(receiver.BaseRead() + value);
    }
    public static int OwnMember(int value)
    {
        var receiver = new MethodDerived<int>();
        return unchecked(receiver.OwnRead() + value);
    }
    public static int OwnField(int value)
    {
        var receiver = new FieldDerived<int>();
        receiver.OwnValue = value;
        return (receiver.OwnValue == value ? 1 : 0) + (receiver.BaseValue == 0 ? 2 : 0);
    }
}
```

Every root is public static `Int32 (Int32)` on `IndependentGenericOwner.Entry`.
The implicit public parameterless constructors and actual base-constructor chains
are retained. Each invocation allocates its own object; no fixture static state
or reset operation exists. The generic parameter belongs to the declaring class;
none of these methods is itself generic.

Execute roots in the order `BaseMember`, `OwnMember`, `OwnField`, each with inputs
`[-1, 0, 2147483647]` in that order. Record identifiers are `RootName:0`,
`RootName:1`, `RootName:2`. Let `w` mean unchecked signed Int32 wraparound.

| Root | Formula / observation | -1 | 0 | 2147483647 |
| --- | --- | ---: | ---: | ---: |
| `BaseMember` | `w(value + 11)` through the inherited base declaration | 10 | 11 | -2147483638 |
| `OwnMember` | `w(value + 22)` through the derived declaration | 21 | 22 | -2147483627 |
| `OwnField` | Own field stores/reads the input; inherited field remains zero | 3 | 3 | 3 |

The last result combines bit 1 for the successful own-field comparison and bit 2
for the default base-field comparison. The nonzero inputs distinguish the two
physical fields even though their numeric FieldDef tokens coincide.

## 3. Actual failure and its declaration boundary

The initial independent run used the frozen managed-interface candidate-2 core.
Its report identity is
`a3f10cb71ef7f54ce1ba0d50577b373d3892006374afbfa956392c491e374451`.

| Request | Actual initial outcome |
| --- | --- |
| `BaseMember` | Import, verification, native execution and both JS formats passed all three inputs |
| `OwnMember` | Import exited 2 in `Importer.Open`; `Single` found multiple token matches |
| `OwnField` | Import exited 2 in `Mod.FieldRef`; `Single` found multiple token matches |

Both failing imports raised `System.InvalidOperationException` with message
`Sequence contains more than one matching element`. Neither produced canonical
C03 or reached the verifier or JavaScript. These are producer lookup failures
on legal input, not a malformed-CLI refusal or a verifier false admission.
`FieldKey` contained the same lookup pattern and was changed to the common helper;
it is not a third independently observed failure.

The prior read-only reflection inventory establishes the colliding physical rows:

| Member | Declaration module | Token | Actual declaring type |
| --- | --- | --- | --- |
| `BaseRead` | CrossGenericBase | `06000001` | `MethodBase<T>` |
| `OwnRead` | CrossGenericDerived | `06000001` | `MethodDerived<T>` |
| `BaseValue` | CrossGenericBase | `04000001` | `FieldBase<T>` |
| `OwnValue` | CrossGenericDerived | `04000001` | `FieldDerived<T>` |

An inherited member enumerated through a derived type keeps its base declaring
type and module, while its `ReflectedType` can be the derived type. The original
search included inherited members and matched only `MetadataToken`, allowing
those distinct rows into one `Single` query. The inventory itself executed no
fixture target or shared compiler; its SHA is
`b0e334f06e8e2ecfb967b73fcb748e70a43e3712d6f6d9d4bd9754def8179b8c`.

## 4. Exact normalization algorithm

[ECMA-335 I.9.2 and I.9.2.1](https://ecma-international.org/wp-content/uploads/ECMA-335_6th_edition_june_2012.pdf)
describe reflection's inheritance traversal and tokens scoped to a metadata
binary. [DeclaringType](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.memberinfo.declaringtype?view=net-11.0)
identifies the declaration owner; [ReflectedType](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.memberinfo.reflectedtype?view=net-11.0)
identifies the type through which reflection obtained the member.
[DeclaredOnly](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.bindingflags?view=net-11.0)
excludes inherited members from the selected declaration-level search.

The shared producer helper is `DeclaredDefinition<TMember>`, constrained to
`MemberInfo`. Its algorithm is:

1. Read `member.DeclaringType`, without substituting the receiver or `ReflectedType`.
2. If that type is not constructed, return the member unchanged.
3. Otherwise obtain that exact type's `GetGenericTypeDefinition()`.
4. Enumerate its Public/NonPublic, Instance/Static members with `DeclaredOnly`.
5. Retain the requested member kind and require exactly one match whose
   `DeclaringType` equals the definition, `Module` equals the original declaration
   module, and `MetadataToken` equals the original member token.

`Open` first calls `GetGenericMethodDefinition()` for a constructed generic method,
then applies the helper to `MethodBase`. That preserves the earlier method-generic
normalization order and includes constructors. `FieldKey` and `FieldRef` use the
same helper for `FieldInfo`; `FieldRef` still obtains the closed type arguments
from the raw field's declaring type before the reference is published.

The module/token pair selects a physical member inside the frozen revision.
Public identity continues to use the existing module-qualified semantic key,
signature and explicit-interface discriminator. No token, MVID or PE content hash
is added to that key. The helper serves every admitted profile that needs this
normalization; it is not a fixture-name exception or a runtime dispatch change.

## 5. Frozen change and unchanged public contract

Only the Producer source and DLL changed among the twenty core/provider pins.
The Producer-only build reused the existing SDK and references, with no restore
or dependency build; it completed with zero warnings and errors.

| Asset | Before SHA-256 | After SHA-256 |
| --- | --- | --- |
| Producer source | `f2001e23ce3cf4a8d062a422454b229abbe9dc3305b1e7f61cb2d2fa30bdad02` | `c065438ccfe52cebda0e4ef21b583b28f15ef691edba0e78a691f0adec9eb9e9` |
| Producer DLL | `b150bf108f19d481e7d966d1062a9c7643201447a159623f77bc3c952a5b5f78` | `61924daec82f95951f7f0b33e983726b18efb2191ea492289789bdd51b8c24ca` |

The new seal is
`12328a5c4b87abfea12fb9949f4af8f5de25a8c154601c9a5b9793738c1a1563`.
The preceding interface candidate-2 seal and checkpoint remain historical
identities `3dbdad52bec1c2dca25b20372ed49317328827ee63802216efd047edd662e417`
and `f4a397f65663d25d355c4f287fbc5e9995db4590d74a1c5abed4c2e07551b960`.
The unchanged Contracts DLL is
`4ce13a70956f425e6f1a837f7a27c11c2354d647bd594f95b1a663b956ba10c3`.

Emitter version remains `r4-c03-emitter/6-managed-interfaces`; dependency content
profile remains `r4-c03-dependencies/3-interfaces`. Their public body, field,
declaration and dispatch content domains do not change. The ordinary, compact
and runtime recipe fingerprints remain respectively
`e40e8b19cf6b334e18ef0bcc59390a73e888de0b2f27ec55f13a900a95f94130`,
`17e83748a7543cf95b1b0626927e46b4b5c427a5510623ad07305662789a4824`
and `57959c8d1f564d376553808d0cf23b9cb57afae7f6ef9cf38fb09e619ff22955`.
The generated runtime SHA remains
`e0cd21ef6cdec1b816a35e5f18bd569b3689d632e34a5092a31169756abeabdd`.

## 6. Execution, structure and affected evidence

The owner replayed the original three requests and nine inputs, then the reviewer
freshly imported them again and used its independent CLR oracle and JS runner.
All nine values matched in all lanes. Each publication contains four modules;
the method counts are 5, 5 and 4, all with original executable bodies.

| Root | Final canonical SHA-256 |
| --- | --- |
| `BaseMember` | `631583ce283082c91e2a38f81b63ccaa2af605231eb3884d3a1618da6851880d` |
| `OwnMember` | `c09ea76a902a5a04650d2de83d39c880fb0507b2dfca4e782f4f44ae198a6e2f` |
| `OwnField` | `840a55da8dcb75b93c1db036cf2ab8e19c7c7206768c4fd4b00326c4a1165f4f` |

Owner/reviewer artifacts match byte for byte. `BaseMember` canonical, proof and
manifest also match the initial passing publication. Independent structural
inspection joins `BaseRead` and `OwnRead` through their module and method Origin
to their respective `06000001` rows. The two `OwnValue` references and one
`BaseValue` reference retain the correct owners and closed Int32 argument.
Their FieldDef tokens come from the separate reflection inventory: public field
`Origin.Binary` is null, so this record does not invent token-bearing field origins.

The owner separately replayed ten existing generic/collision source records.
Their sources were re-emitted to new PEs and each new PE was compared across CLR
and both JS formats. All values matched. Those PE revisions differ from the old
source-run revisions; canonical differences are confined to origin PE hashes and
revision MVID/path/PE/semantic hashes. Module objects excluding Origins and the
entries remain equal. This is not old-PE byte reproduction, and no cause for the
changed PE bytes is asserted. The nine new records do not test method generics;
the ten earlier source records retain their separate affected-replay attribution.

The reviewer also replayed 244 interface, 179 class, 130 value/default/closure,
50 BCL-array and eight Tuple records: **611 existing records per lane**, all using
their original fixed PEs. All passed. The values driver additionally repeated its
existing 22 semantic controls and missing-provider checks. Eighteen publications
provided 152 canonical/proof/manifest/runtime/generated-module files for read-only
comparison; all were byte-identical to the preceding interface candidate-2 outputs.

| Evidence | Report SHA-256 |
| --- | --- |
| Owner fixed-PE nine | `5ed07db4e31d1277baa365e0a702d499fb0670cd1066a25915074660cd628fa4` |
| Independent fixed-PE nine | `7534f3377422b377f13beda76ba27a972e2485536bbdb076f818864386b3434e` |
| Independent structure inspection | `2dc3a439ff03172923397da17b596c4075b79f6f947867bc44c93faf3ea35232` |
| Owner existing source ten | `0d0dd3250e3f6fb126c4c016a12a32bc231983f284b6cc7e01df6815852a87bb` |
| Independent existing fixed-PE 611 | `6b76c4445e4e0d5270cc86001be54e5527554c65a427ab94dab16ddd368c4bd3` |
| Independent 152-file comparison | `5621cb01cb5def9444086146a42f4d5e2995c5b6f00ad4373b1f3ef072de1cd5` |

The twenty core/provider pins and original 23 fixture pins stayed unchanged
during the independent nine-record replay. An independent read-only review of the
initial execution,
`317d5bc93c3ff2a1e90b01a1b0852e29e95526bebde9541814839beb114d28f8`,
checked failure classification, input identities and the successful body-call
joins without executing another target.

## 7. Reconstruction and remaining limits

To reconstruct the experiment, build the three libraries from section 2 with the
specified references/options, then record the resulting source/PE/MVID identities.
Import each root separately with `Profile=r4-managed-objects-c03`, `Builds=[]`,
explicit base/derived assembly preloads and the host PE as the root assembly.
Select `IndependentGenericOwner.Entry`, the exact method name, parameter
`System.Int32` and return `System.Int32`. Run the ordered inputs against that same
PE in the CLR and against independently verified public C03 in both static JS
formats. Compare complete records; record import failures before any later stage.

This restored formal record preserves observations made before the transient
workspace reset; the original scratch outputs are now unavailable. Their report
hashes identify those observed executions, not a rerun or a reconstructed binary.
A fresh implementation or re-Emit must receive new identities and verification.

The change does not add public types, a second runtime registry, a general IL
interpreter or new BCL member credit. It establishes the described declaring-owner
lookup on finite inputs and preserves the selected earlier fixed publications.
The interrupted 21 independent object-admission preparations remain unexecuted;
they are distinct from the existing values controls above. Generic null-this has
no new conclusion in this increment. Full generic constraints, arbitrary metadata
forms and broader method-generic or constructor coverage are not inferred from
these nine class-owner cases. Product status and authorization are unchanged.
