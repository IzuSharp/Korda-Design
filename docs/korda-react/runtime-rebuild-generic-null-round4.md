# Rebuilt public-C03 compiler and generic null receivers

Status: ninth reviewed clean-environment research increment, 2026-11-30.
This is a newly written, finite research compiler. The previous workspace reset
removed the earlier compiler and temporary execution artifacts. The historical
[generic-owner repair and 611-record replay](runtime-generic-owners-round4.md)
remain results of their own implementation; they are not acceptance of this one.
Product implementation remains unauthorized.

The current compiler independently executes **33 fixed-PE input records in each
of native .NET, ordinary static JavaScript and compact static JavaScript**. All
ordered values, exception records and traces agree. The Producer author separately
executes the same nine generic-owner input definitions through actual Roslyn
source emission. A later recipe correction repeats the affected inputs with new
output identities, adding no distinct input or BCL-member credit.

## 1. Restored declarations and new implementation identities

Sixteen complete C# declaration units were extracted unchanged from the three
published contract documents and compiled again. A separate byte review joins
each unit to exactly one original fenced declaration. Reflection finds **807
exported public types**, with only System.Collections, System.Collections.Immutable
and System.Runtime assembly references. The three formal declaration documents
are unchanged between Design `fa5cce8d2715d1ef1be3e6cdc93af939a34a3331` and
`c2ac675137d7fbb6fbcad6c4c932a5313627d0ff`.

The aggregate remains candidate 0.4.0, C03 wire 0.2 and C07/C10 wire 0.3.
The rebuilt Contracts DLL has a new identity and MVID
`a984618f-fd0d-4a9e-9a47-2ed5990d9fda`. No declaration change is hidden in the
rebuild, and no old Contracts binary identity is claimed.

| Current component | SHA-256 |
| --- | --- |
| Contracts DLL | `7d0009720220cb14860aa0a53a1a05526918bbe2c54676f18d4f6f9602be64bc` |
| Producer DLL | `7722b547fcbc0aa90229fe8561377d23b03b177705542ffa55f58f9ab5a9235f` |
| Shared Protocol DLL | `ef5287917bf4f8cc550ac81608628ffd260f01bfb16b3fb3c9825a7b5e851744` |
| Independent Verifier DLL | `b1912b4783f09a52bece1753d0e5e515506dcbd086892aeecd04e11d2f4ec0bc` |
| Recipe-2 consumer source | `48696b13e15b89f449e8f016dc6f303e79796e7a5accc79069cea4e0f04a1de1` |
| Unchanged runtime template source | `9bee0de0967b276c384681df2d5479ca11b96ba45e3ee5bb86e7e4314cb641db` |
| Shared JavaScript identity source | `3ca0308f3ebce2b999129d1f2911e9bfc0f5f6461096ba5a78ac14c8a2bfbe04` |
| Actual recipe-2 generated runtime | `ab5a30cd6fa56b522a2c563e6225eef8449e35f0dbc248974375782cfe18ed20` |

The Producer, independent Verifier and static consumer/runtime have different
authors. The coordinator owns the independent fixed-PE driver, CLR oracle,
generated-code runner, loader observation and eight new admission controls.
The consumer author's later read-only review adds an independent examination of
those results, not another target execution or another compiler implementation.

### Toolchain and environment classification

Execution uses Linux x64, .NET SDK 11.0.100/runtime 11.0.0, C# 15, Babel parser
8.1.3 and generator 8.1.4. The recovered official SDK archive was checked against
its release SHA-512. Its current provider pins match the previously recorded ones:

| Provider | SHA-256 |
| --- | --- |
| System.Private.CoreLib.dll | `44c059630500c14dff53fea4d8f9fa7b52bc4a2311787ec04d9ec631cfdf1974` |
| System.Reflection.Metadata.dll | `358e08961622fa5673c8b312871499f224d3ae0bc592569e11ade78257514a2b` |
| libcoreclr.so | `f1c71f4752aed4f8bd3e712e356260f4a4d4cbb977fc46c0e2a3207ee3ae4bf1` |

Automatic approval review rejected the initial MSBuild attempt, stating that it
made an unexpected HTTP request to a cloud instance-metadata endpoint. The author
had not requested that endpoint and did not retry the rejected operation.
Successful replacement builds invoke the local SDK's csc.dll directly with
explicit local references; they use no MSBuild, restore, NuGet or build server.
This is an environment approval event, not a target-language or compiler result.
The initial direct build also exposed CS1701 for Roslyn's System.Runtime 10
references against target 11. The final invocation leaves that warning visible,
keeps other warnings as errors, and succeeds. These facts do not grant coverage
of the historical MSBuild, packaging or debugging workflows.

## 2. Actual public IR, identity and compilation algorithm

The private transport is `korda.research.c03-bundle/1`; its finite profile is
`rebuild-01-managed-i32`. It carries actual public `BoundModule` values containing
actual `RegionBody` records, plus entry selectors and physical input revisions.
There is no second semantic IR or raw-opcode payload for the runtime to interpret.
The current entry envelope admits static nongeneric roots. Closed class-owner
arguments inside those roots remain explicit and module-qualified.

One Wire implementation serializes record properties in ordinal order, named
enums and actual public `$kind` discriminators. Strict reading rejects duplicate
or unknown properties, missing required values and unknown discriminators.
Schema validity and byte hashes do not replace semantic verification.

Internal lookup framing starts with `F1:`, the decimal field count and a colon.
Each field then has its decimal UTF-16 code-unit length, a colon and exactly four
lowercase hexadecimal digits per code unit. Module identity frames scope, assembly
name, version, culture, public-key token and module name. Symbols retain their
module, declaration owner and complete admitted signature. This is a new lookup
encoding identity, not recovered old key bytes. Physical tokens, MVIDs and PE
hashes stay outside the public logical symbol key.

Body, field and type dependency hashes use SHA-256 of UTF-8
`korda.c03.rebuild/v1/<Body|Field|Type>\n` plus the corresponding canonical public
record bytes. MethodBody, field Signature and TypeShape edges retain their distinct
domains. Pins are computed after closure; physical PE evidence stays separate.
The current sequential import does not establish the full planned deterministic
parallel discovery/freezing protocol in [compiler-ir.md](compiler-ir.md).

The Producer resolves each original token in its actual module and generic
context. It normalizes a constructed method to its generic method definition
first, then selects the actual declaring generic type definition's declared-only
member by declaration type, module and token. It does not use ReflectedType or
the receiver's derived view as the declaration owner. Field keys and references
share the selector while retaining raw closed owner arguments. This reconstructs
the reviewed algorithm from the eighth increment; the earlier exceptions are
historical and were not reproduced by this rebuilt selector.

A compile-time fixed-point worklist propagates stack shapes across actual IL
edges. Pushed values are captured into typed public locals; successor stacks use
explicit spill stores. Public labels, gotos and If regions carry the transfers.
Locations and values remain distinct; comparisons produce Boolean and explicit
conversion supplies CLI Int32 stack values where required. The finite Default
TypeOperation retains its matching OperandType and result type.

The static consumer resolves every TypeId, MethodId and FieldId in its owning
module. Open parameters substitute by exact owner plus ordinal. It emits real
JavaScript functions and fixed control-flow blocks containing the actual lowered
operations. A generated switch selects those static blocks; no IL/C03 expression
interpreter is installed in the runtime. Babel parses and prints both ordinary
and compact output, and both outputs are parsed again before publication.

The runtime stores exact nominal allocation types, substituted base views,
per-instance field slots and closed-owner static storage. Allocation initializes
the field slots and invokes original emitted constructor bodies. The actual
CoreLib Object constructor, MethodDef `06000634`, has IL `2a`, SHA-256
`684888c0ebb17f374298b65ee2807526c066094c701bcc7ebbe1c1095f494fc1`,
and is imported and called. No constructor-name shortcut substitutes its body.
Registration checks descriptors and dependencies before readiness; importing or
installing a module does not itself execute a managed entry. Those implementation
checks do not establish a complete hostile-input or runtime-registration suite.

### A new Producer defect, independently rejected after repair

The initial owner-v1 output sometimes declared only a Store's own Write effect,
omitting Read, Throw or TypeInitialization effects of a captured call below it.
The repair unions each operation's own effects with every operand's effects and
updates both IntrinsicExpression.Info and IntrinsicCall.Info. It changes the
public metadata without changing the represented operations.

The final independently authored Verifier actually rejects the preserved old
BaseMember canonical `4ac7073fddcdae107c266434c339b9872cf691158227c20ff1aa53a7cc5cc8ef`:
exit 4, SEMANTIC_REJECTION, CHILD_EFFECTS at NodeId 8, no canonical output and no
proof. This is a real Producer metadata defect. No earlier successful independent
admission of that candidate was established.

Separate early Verifier restrictions rejected otherwise legal current output:
Standard combined with HasThis, type/field dependency consumers, the finite
Default operation, and spill-store evaluations before a nested transfer. Each
was corrected in the Verifier; the final candidate admits all five publications.
These development gaps remain distinct from the Producer effect defect and from
CLR behavior. The Verifier validates the selected public graph, references,
owners, generic contexts, effects and dependency pins; it does not prove arbitrary
PE-to-C03 semantic equivalence.

## 3. Reconstructed generic-owner fixtures

The exact three source files and their complete definitions remain in
[the original generic-owner article](runtime-generic-owners-round4.md). Their
source hashes are unchanged: Base
`42eb65df986b9de57187558a5a5a296ed8e4a585f6fb47a268c4fc92ca7b3d44`,
Derived `fefe9adcfd9f3cc0007c24b0ca7fc17261da18e0c36258db8ecfc70461cf4fdd`,
and Host `d3dd6bcc7baf1507a65ce0296e2136a33e282807b1504df920ce2f3f1a18a1f4`.
The newly built fixed PEs have assembly version 1.0.0.0:

| Assembly | PE SHA-256 | MVID |
| --- | --- | --- |
| CrossGenericBase | `87a11d4343cc86ab4b2279060a08c9fcdf6cc9ad9a1e2742c0255227088da532` | `96c46399-2742-4525-9ad0-f41a23a818b8` |
| CrossGenericDerived | `57a3aa22f91201ef35de1be3cc02981fecaaf9484796f47c34eda42a314a6258` | `b0eedfaa-61ed-4fc3-9a21-0832c09de676` |
| CrossGenericOwnerProbe | `55f0238a4c62f670989e381959b26afa39366a151138635c175963edc371311f` | `74080686-7298-4288-b667-e4bd41c31f76` |

Run roots BaseMember, OwnMember and OwnField in that order, each with input vector
`[-1,0,2147483647]`. Each call allocates its own derived Int32 receiver. BaseMember
returns unchecked `11+n`; OwnMember returns unchecked `22+n`. OwnField writes
the derived field, checks that value and the still-zero base field, returning 3.
The expected vectors are `[10,11,-2147483638]`, `[21,22,-2147483627]` and `[3,3,3]`.
All nine return normally; no trace host field is used.

The same-number `06000001` methods and `04000001` fields remain declarations in
different modules. Public method Origins join the physical method rows; public
field Origin.Binary is null, so separate metadata supplies the field tokens.
These new PEs do not inherit the old compiler's nine/611/152-artifact results.

## 4. Exact generic null-receiver fixture and PE mutation

The complete source below has SHA-256
`b0c36d3fe2a06e92b183c53e590d3fdd579e6197612df87b1529d69fec2870a0`
when represented as shown with LF line endings and a final newline:

```csharp
using System.Runtime.CompilerServices;

namespace IndependentGenericNullThis;

public static class TraceLog
{
    public static int Value;
    [MethodImpl(MethodImplOptions.NoInlining)]
    public static void Mark(int digit) => Value = unchecked(Value * 10 + digit);
}

public sealed class Probe<T>
{
    [MethodImpl(MethodImplOptions.NoInlining)]
    public int Constant()
    {
        TraceLog.Mark(7);
        return 61;
    }
}

public static class Entry
{
    [MethodImpl(MethodImplOptions.NoInlining)]
    private static Probe<int>? MakeInt(int flag)
    {
        TraceLog.Mark(1);
        return flag == 0 ? null : new Probe<int>();
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    private static Probe<object>? MakeObject(int flag)
    {
        TraceLog.Mark(1);
        return flag == 0 ? null : new Probe<object>();
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    private static int ConsumeInt(Probe<int>? receiver)
    {
        TraceLog.Mark(2);
        return receiver!.Constant();
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    private static int ConsumeObject(Probe<object>? receiver)
    {
        TraceLog.Mark(2);
        return receiver!.Constant();
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int ParameterInt(int flag) => ConsumeInt(MakeInt(flag));

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int ParameterObject(int flag) => ConsumeObject(MakeObject(flag));

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int ResultInt(int flag) => MakeInt(flag)!.Constant();

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int ResultObject(int flag) => MakeObject(flag)!.Constant();

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int LocalInt(int flag)
    {
        Probe<int>? receiver = MakeInt(flag);
        TraceLog.Mark(3);
        if (receiver is null) TraceLog.Mark(4);
        return receiver!.Constant();
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int LocalObject(int flag)
    {
        Probe<object>? receiver = MakeObject(flag);
        TraceLog.Mark(3);
        if (receiver is null) TraceLog.Mark(4);
        return receiver!.Constant();
    }
}
```

The original assembly is IndependentGenericNullThis 0.0.0.0, MVID
`d049297c-a229-4d91-a9ca-ff6a222bb931`, PE SHA-256
`0267a7455e397c0f56ee63c7eec5f12cd39471f2b60d306aa68aad129395218d`.
The direct-call variant has SHA-256
`3b85a20a361e5fad8371358fc373f4410dc1bf338e728d7abc33582535dd4334`.
It changes exactly these six opcode bytes from `6f` (callvirt) to `28` (call),
preserving every four-byte operand and all other PE bytes, including the MVID:

| MethodDef | Method | IL offset | PE file offset | Preserved MemberRef |
| --- | --- | ---: | ---: | --- |
| `06000006` | ConsumeInt | 7 | 671 | `0a00000b` |
| `06000007` | ConsumeObject | 7 | 685 | `0a00000c` |
| `0600000a` | ResultInt | 6 | 724 | `0a00000b` |
| `0600000b` | ResultObject | 6 | 737 | `0a00000c` |
| `0600000c` | LocalInt | 21 | 765 | `0a00000b` |
| `0600000d` | LocalObject | 21 | 793 | `0a00000c` |

Constant is MethodDef `06000002`, instance signature blob `200008`, IL
`1d28010000061f3d2a`. The two closed owners share that open body, not one closed
type identity. These offsets describe this fixed PE, not a general Roslyn layout.

For each PE, run ParameterInt, ParameterObject, ResultInt, ResultObject, LocalInt
and LocalObject in that order; each root receives flags `[0,1]`, giving twelve
ordered records. Before each record write TraceLog.Value = 0; after return or
exception read the same field. The CLR oracle uses exact public static Int32
field reflection. The JS runner uses the corresponding typed public-symbol host
bridge. These precondition/observation operations are counted separately from
managed body calls; Mark remains a real imported body.

| Root family, for each of Int32 and Object | Flag | Original callvirt outcome | Trace | Direct-call outcome | Trace |
| --- | ---: | --- | ---: | --- | ---: |
| Parameter | 0 | NullReferenceException | 12 | 61 | 127 |
| Parameter | 1 | 61 | 127 | 61 | 127 |
| Result | 0 | NullReferenceException | 1 | 61 | 17 |
| Result | 1 | 61 | 17 | 61 | 17 |
| Source local | 0 | NullReferenceException | 134 | 61 | 1347 |
| Source local | 1 | 61 | 137 | 61 | 137 |

Each exception has type System.NullReferenceException, message
`Object reference not set to an instance of an object.`, HResult -2147467261,
null inner exception and no returned value. Successful records have null error.
Comparison covers those fields recursively and the complete trace, not CLR/JS
stack text. These are observations for the fixed runtime and selected bodies.

The lowering captures receiver and arguments in IL order. For nonvirtual
callvirt, it then emits `IntrinsicId("korda.il", "receiver.nonnull", 1)` with
EmptyIntrinsicMetadata and Throw effect, before DirectInstance invocation. A
direct call receives no invented blanket callvirt check; actual dereferences
remain at their body positions. Here Constant does not read this, a field or T.
Its successful direct-null results establish no universal generic null-this rule.

The two source-local roots actually have **zero IL local slots and no ldloc** in
the optimized PE; they use dup and branches. Public spill locals introduced by
the compiler do not turn them into evidence of surviving typed IL-local storage.

## 5. Actual current fixed-PE execution and body attribution

For every publication, the independent reviewer runs six actual stages: Producer
import, independent Verifier, static emission, same-PE CLR, ordinary JS and compact
JS. There are thirty successful stage processes. Candidate 1 first passes all 33
records per lane; after the recipe-only correction in section 6, candidate 2
repeats all thirty stages and again passes the same records. The two runs are
separate executions of **33 distinct input definitions**, not 66 distinct cases.

| Publication | Inputs | Modules / bodies / expressions | Body calls per JS format | Canonical SHA-256, identical in both candidates |
| --- | ---: | --- | ---: | --- |
| BaseMember | 3 | 4 / 5 / 45 | 15 | `e20e89f17ffdee6cd9c3b814be75abcaaaa2463356d2da81cc6da86a64874651` |
| OwnMember | 3 | 4 / 5 / 44 | 15 | `60dc64d40c7325fd6c21155079a55e405e72a0f9d4951a75c71800fe021f5967` |
| OwnField | 3 | 4 / 4 / 110 | 12 | `c6682ba0002d5f84d58a0c6f1030a21d82349b1974445d1a51631944ab7a2120` |
| Generic-null callvirt | 12 | 2 / 14 / 294 | 74 | `c69e072879aab71bc15a81108fa9ecea7ae2cc569e2a04d439fa415575f9073f` |
| Generic-null direct call | 12 | 2 / 14 / 264 | 86 | `986c8ad91196f0d8d18403426be5521b9f63ca8df415e50b57fcc14b66a9f186` |

Every lane has 27 returned values and six exceptions. Each JS format observes
**202 actual managed-body calls**. Method/context counter deltas join real public
bodies, original physical ledger rows and exact closed owner arguments; these
counts are not distinct methods, features or BCL declaration credit.

For either selected T, callvirt Parameter flags [0,1] call [5,9] bodies, Result
[3,7] and Local [5,8]. Direct-call counts are [7,9], [5,7] and [7,8]. Constant
runs six times in callvirt and twelve in direct-call; each additional Constant
entry also calls Mark. Object's original constructor runs six times in each null
publication and nine times across the three owner publications: 21 per format.
The two null publications together perform 24 host writes and 24 host reads per
format; none is included in the 202 managed-body calls.

All **260** frozen core, fixture and provider files match before and after each
run. The actual Node load observer calls nextLoad and returns its result without
rewriting it. Its 127 observations cover 56 distinct paths: 122 include returned
source bytes matching disk bytes; five CommonJS observations expose disk hashes
only. The read-only reviewer checks records, exact body/context maps and physical
joins; that review executes zero new targets.

## 6. Recipe correction binds actual installed Babel content

Source review found that candidate 1's recipe fixed Babel versions and its lock
file but did not include installed dependency contents. This was a recipe-identity
completeness gap, not an observed target-behavior failure. The original consumer
source and receipt remain separately identified.

Recipe `core-rebuild-01/static-js/2-package-content` resolves the actual parser
and generator entry points and their declared dependency packages. It inventories
11 packages and 165 files, recording real paths, content hashes, sizes, package
versions and dependency edges. Files include declarations, maps and licenses;
165 inventoried files is not 165 executed JavaScript files.

The aggregate is SHA-256 of UTF-8 bytes of the domain
`core-rebuild-01/babel-package-files/1\n` followed by JSON.stringify of the ordered
`[[realPath,fileSha256], ...]` list sorted by real path. Its value is
`d0c57d7b55d56e4d60e49590420ba8a334cd8c5270538b348968c0869a075169`.
Absolute resolved paths are part of this local physical recipe identity; this is
not a location-independent package hash. The consumer checks the inventory before
and after emission. Node, CLR and operating-system identity remain separate host
evidence; this aggregate does not cover the entire operating system.

| Current recipe variant | SHA-256 fingerprint |
| --- | --- |
| Ordinary | `3173e582d6e21c86bb4c0e3a0489b16b1867e3dc099f673f2f598783c83d4cce` |
| Compact | `cb585a7c9d46969a39c5fd12174453ef98d2a23d33bb6847d65f976c8c4fbcf1` |
| Shared runtime | `ad3f707e683b2811d3b509b28c5dc6a868fbbf955f597e61330825cbaa3ce2c2` |

The independent byte review recomputes all 165 hashes/sizes, the aggregate and
all three recipe fingerprints. Of the 127 load observations, 55 join inventoried
package paths: 50 returned-source checks and five CommonJS disk-only checks,
covering eleven distinct loaded files. It verifies that **only consumer source**
changed among the previous 260 pins. Producer, Verifier, Contracts, Protocol,
runtime semantics and third-party files remain unchanged. All five canonical
and five proof artifacts are byte-identical across candidates. Generated code,
runtime and manifests carry the new recipe identity.

An initial read-only reader incorrectly required non-null returned-source hashes
for CommonJS and stopped without a report. Correcting that reader changes no
compiler artifact and reruns no target; the completed review preserves the
returned-source versus disk-only distinction. It is not a target execution failure.

## 7. Eight new independent admission controls

The reviewer derives these mutations from actual accepted owner-v2 bundles.
An independent Python canonical reconstruction matches the positive bytes and
recomputes 29 positive Body/Field/Type dependency hashes. Semantic mutations
refresh affected content pins, so their rejection is not credited to stale hashes.

| Mutation | Actual category / exit | Actual rule |
| --- | --- | --- |
| Duplicate root Profile property | SCHEMA_MALFORMED / 2 | JSON_SCHEMA |
| Unknown expression discriminator | SCHEMA_MALFORMED / 2 | JSON_SCHEMA |
| Missing required Entries | SCHEMA_MALFORMED / 2 | JSON_SCHEMA |
| Entry names absent method | SEMANTIC_REJECTION / 4 | ENTRY_METHOD |
| Constructor reference lacks closed owner argument | SEMANTIC_REJECTION / 4 | METHOD_ARITY |
| `MethodDerived<Object>` constructor versus `MethodDerived<Int32>` allocation | SEMANTIC_REJECTION / 4 | NEWOBJECT_TYPE |
| Demanded derived-constructor MethodBody dependency removed | SEMANTIC_REJECTION / 4 | MISSING_DEPENDENCY |
| Goto references undefined label | SEMANTIC_REJECTION / 4 | BRANCH_TARGET |

All eight actual Verifier requests return the expected category/rule and produce
no canonical or proof. They execute zero targets. Twelve Verifier/Protocol proof
artifact pins remain equal before and after. Recipe 2 changes no Verifier input
or implementation, so it does not require a new execution of these same requests.
The Verifier separately distinguishes profile refusal (exit 3) and internal
exception (exit 5); neither is used to relabel these schema/semantic results.

These are newly authored controls. The earlier **twenty-one independent
managed-object controls remain unexecuted**. Positive programs, the old effect
candidate's separate rejection and these eight requests do not replace that gate
or prove a complete arbitrary hostile-C03 admission boundary.

## 8. Separate actual Roslyn source route

The Producer author submits the exact three owner source files from section 3,
builds Base, then Derived referencing Base, then Host referencing both, using
real CSharpCompilation.Emit. The source ledger records actual source, reference
and Roslyn assembly hashes. It does not rename fixed PEs or substitute answers.

These emitted assemblies use version 0.0.0.0 and scope `rebuild-01-source-emit`,
distinct from the fixed-PE scope/version. Their public logical modules therefore
are not claimed to be identical to the fixed-PE publications:

| Assembly | Emitted PE SHA-256 | MVID |
| --- | --- | --- |
| CrossGenericBase | `a154c41cbbe6dcc813dc5d66c71d9ab11267f848a1ac56d21c9cc13644f3728f` | `0a0ff074-3b90-46a3-8b10-bd4fccc3e751` |
| CrossGenericDerived | `8a2838f0d0d27898591c9311933c3cd4da2204f1ea9162f40afe33472a2ea51e` | `7d53386b-dda1-43e9-a967-cf1c8b224c29` |
| CrossGenericOwnerProbe | `daf9f746e6f4d79733066ca0247df6af9773f27077455bdcc36ec078163b3f82` | `1244c86a-ef8b-40a8-8404-49c1b19376c5` |

One combined publication has four modules, ten original bodies and 185 public
expressions. Canonical SHA-256 is
`6bbddada3e3c8fc97e1a6caaea18a603070235379bcf29adf8cc2a950fd2dae5`;
the independent Verifier accepts it, with proof
`99e6af70903f8ab41f525e494c516b4b6da3dc19a342a4a87c642d50e9a93c46`.
The author runs the coordinator's same-PE CLR oracle and the consumer author's
JS harness. All nine records per lane match the formulas in section 3, with exact
PE/MVID joins. This is author execution through independently authored components,
separate from the coordinator's 33 fixed-PE records and adding no new definitions.

After the recipe correction, the author re-emits this already verified publication
and executes the same nine ordinary and compact JS records, 42 body calls in each
format, matching the preserved same-PE native output. Producer, Roslyn Emit and
native execution are **not repeated in this affected source-route check**. The
original source/PE/native and Producer pins remain unchanged. Its new manifest is
`2c25cb58d8feadecb3021b18715171b4fd6b76c2c864a5508b1ca57e189ee119`.

## 9. Adjacent observations with explicit unsupported boundaries

### Native generic-context read and two actual import refusals

A separate derivative changes only Constant's source body to:

```csharp
TraceLog.Mark(7);
int result = typeof(T) == typeof(int) ? 61 : 62;
TraceLog.Mark(8);
return result;
```

It retains NoInlining, the same six roots, [0,1] input order and six callvirt-to-call
opcode changes. The actual body contains two ldtoken instructions, calls to
GetTypeFromHandle and type equality, and both markers. Its callvirt PE is
`1f1ae7128cc3c3453eacad6d7f2cc4a8fdceac1b284b52deaa6717ba2b0a7a63`;
direct-call PE is `096c38e169523bb60d674e5f2a59b1e22e4fa1fa00cbe71022b45f27960c897f`.

There are 24 actual CLR invocations. Eighteen predeclared control outcomes match;
the six previously open null direct-call inputs also return the correct closed
result, 61 for Int32 and 62 for Object. Parameter traces end in 1278, Result in
178, Local-null in 13478 and Local-nonnull in 1378. The six null callvirt inputs
still throw before marker 7 with the earlier 12/1/134 traces. No context-induced
failure is observed on these PEs/runtime; no universal rule or unobserved JIT
mechanism is inferred.

The native helper's older `reachedBodyTrace` diagnostic assumed a final digit 7
and is not used for this body ending in 78. The complete trace, physical IL and
actual values establish the two markers. This reader limitation changes neither
the original helper nor the 33-record generated corpus.

Both derivative PEs are then actually submitted to the current Producer, each
with all six roots. Both stop at metadata-il-import, exit 2, category
`profile-refused`, for `opcode ldtoken at 6 in Int32 Constant()`. Neither produces
C03 or reaches the Verifier/emitter/JS. The two import requests execute no target.
This is an observed finite-profile boundary, not an internal compiler exception
or generated compatibility result.

### Native package baseline before typed foreign integration

An isolated restored Zustand 5.1.0 baseline actually executes its original
createStore and subscribeWithSelector implementations. The provider exports the
original store.subscribe function reference, without a callback wrapper. The
five-step schedule is subscribe; set a fresh state with count 1; set another fresh
state with count 1; unsubscribe; set count 2 and label two. The ordinary listener
runs twice, trace 12, and does not run after unsubscribe. Both original package
ESM files are observed with returned-source bytes equal to their disk hashes.

The native report's releaseResult is the sampled callback count after off(),
not the incidental return value of off() or an executed managed Entry.Release.
This baseline has zero managed, C07, C03 or generated execution. Fresh TS6/C07
binding reconstruction continues separately; extracting or compiling a binding
will not itself establish a generated foreign call or callback.

## 10. Review identities and remaining gates

The following hashes identify completed local observations and reviews. Raw logs,
temporary compiler implementations, PEs and generated artifacts stay outside the
formal repositories. Hashes are evidence identities, not claims that future
transient environments will retain those files.

| Observation or review | SHA-256 |
| --- | --- |
| Exact public declaration byte join | `4d559d144d7857990478e6530b1f4e968ef001b3a6983c1d13e4a09259125b8f` |
| Producer component freeze | `455a2fd824c67b07e0e31e89886588f1770194afc77fc32fe7a8f246137b7078` |
| Old effect candidate's actual independent rejection | `8376edbdb3d3901e792a154bb55ab7d3bad4d1789a47927ff70ef36d97033fbc` |
| First independent fixed-PE 33 execution | `8e0759b1c4a6ef15500f58880c106a79f40c01e6f11e3752be1e048d6bb94d39` |
| Read-only review of first 33 execution | `d94f47575972e4d9c76946bc1c63e2b76e5d59005d7f4975a7f715a182095ccb` |
| Recipe correction, no target execution | `5ad7069e16d8fe26ebfacff22665a0676bc496d3745dab29ef5b9ddda0e5aacd` |
| Recipe-2 independent affected 33 execution | `f807cc7d4358890e0788438f6e16b5c017911ee1f7240a692a7d3f09b22dff64` |
| Independent read-only review of recipe-2 execution and bytes | `0843caa45a1c7464710b507a8673e1a7079bdd5c3376b8d496474ca9d9edccc3` |
| Independent recipe, load and preserved-artifact byte review | `bd97d21c50d13ed6a1b4bf05a7a9bb415026bb4cb685a7b4594c2cd5a6447e73` |
| Eight new admission controls | `f2643946429cf88451ca8ac6f89cbb7ebf421e755f1600d7d19e4708587defff` |
| Actual Roslyn source-emission ledger | `cb1297692c1925e41e4829e7c34f0cb8af0adfce79fae17c0e9e8075221af3a4` |
| Source-route author nine / affected recipe-2 nine | `8024de0e7f45223b43ad26a486784c7e905337b97f5865a3395cf5030f37782c` / `7ac0197fb440b1589d4730db288d733f58a94f230df020645b21c869e77d1370` |
| Native typeof(T) outcome review | `aa6d96d2d2aa6fb42866ed00bd31c977c2127eea882aad41b2ff3898588d3c0f` |
| Two actual ldtoken profile refusals | `74d961ff3050dd01aed139c958780eed3a5eb1ad1cd4826ed9ff484fcc61a26f` |
| Original Zustand native five-step baseline | `f2dfa6fc66f0c975d97503c6d21ba1e1a0d8b788892b5817b128481fa4e093ce` |

The rebuilt profile admits the exercised Void/Boolean/Int32/Object, Auto reference
classes, selected generic owners, fields, direct calls, constructors and simple
control flow. It does not restore the old arrays, value-layout copies, interface
dispatch, byref CFG/ABI, strings, delegates/native calls, boxing, handlers, async,
workers or browser/toolchain suites. Even combinations within the finite profile
need their own evidence; source availability or an admission branch is not a
behavioral coverage count.

No new BCL declaration credit is added. The historical cross-publication union
remains **529 keys / 524 rows**, not a whole-union replay on this core. All 75
product tasks remain planned candidates with implementation authorization false;
the 74-start/438-acceptance graph and 506 distinct combined edges are unchanged.

Continue exact generic constraints and type-context operations, reference
CFG/call-return lifetimes and constructor EH. Continue actual typed package
calls/callbacks through the existing public native-call/delegate contracts, with
TS6 extraction, C# compilation, registration and generated invocation separately
observed. Generated Full Stack async/transport and the complete remaining
language/BCL, React and Linux toolchain register stay open. Publishing this
record and passing documentation CI do not stop that connected work.
