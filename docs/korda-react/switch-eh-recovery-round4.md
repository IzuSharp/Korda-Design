# Physical switch recovery through public C03 and managed EH

## 1. Actual outcome and finite credit

Eight new pure-managed inputs now pass the current research path from a fixed
C# PE through public C03, independent admission, static Babel emission and
ordinary/compact JavaScript. The input combines a selector with observable side
effects, duplicate physical table destinations, default branches, returns,
arithmetic faults, a filter and two finally regions. It restores this finite
physical-switch path in the shared research implementation.

The first Verifier actually accepted two malformed definitions. Their original
inputs and wrong proofs were retained. A source repair then readmitted the
unchanged legal canonical and rejected both exact malformed byte streams.
Six separately sealed later controls also received real semantic refusals.
Only the legal final canonical was emitted or executed.

| Actual work or observation | Count |
| --- | ---: |
| New C# input rows | 8 |
| Fixture compilations / ordinary CLR harness compilations | 1 / 1 |
| Reused passive metadata-reader executions / new reader builds | 1 / 0 |
| CLR reference processes / sequential root calls / field reads | 1 / 8 / 104 |
| CLR reference owner checks | 144 |
| Research Protocol / Producer / Verifier compilations | 1 / 1 / 2 |
| Producer invocations on the fixed PE | 1 |
| Verifier invocations, cumulative | 12 |
| Legitimate positive admissions | 2 |
| Initial false admissions | 2 |
| Final semantic refusals | 8 |
| Distinct malformed inputs / malformed-input Verifier calls | 8 / 10 |
| Consumer invocations / generated processes | 1 / 2 |
| Generated roots and records, across both formats | 16 |
| Generated managed-body entries / typed own-field reads / EH events | 46 / 208 / 196 |
| Generated owner checks, across both formats | 368 |
| Generated runtime-helper / native / callback entries | 0 / 0 / 0 |
| Input recompilations / native reference replays / target retries | 0 / 0 / 0 |
| New BCL-member credit | 0 |

The twelve Verifier calls comprise two legal admissions, the original two
false admissions, two same-byte rejections after repair, and six later
rejections. Only SW-N05 and SW-N06 have before/after repair evidence. The other
six were not tried against the first Verifier. Each generated format uses one
fresh Node process with eight ordered calls in one runtime; there are two
processes, not sixteen.

This is the twentieth Design increment. It does not replay the historical
193-row campaign, accept all switch forms, complete async/C10 execution or
resume the separately paused generic-constructor work. Public Contracts, the
529-key/524-row BCL union, all 75 planned-candidate task states, dependency
topology and product authority remain unchanged. The new control inputs are
admission definitions, not additional C# language rows or BCL members.

## 2. Source input and independent reference

Appendix A contains the complete actual `SwitchEhFixture.cs`; Appendix B
contains the complete ordinary CLR reference harness. Appendix C preserves the
original case file and import request. The fixture has four real managed
methods and thirteen public static fields. The harness is a separate assembly;
its reflection, JSON reporting and hashing methods are outside the imported
fixture closure.

`Run` resets every observed field before each call. `Select` increments its
counter, retains the actual selector and appends trace digit 1. Cases 1 and 2
share the same body, while case 3 retains a pending addition operand across
the call to Divide. The default computes `400 + selector`. The filtered
arithmetic handler records its exception, returns `-1000 - Route`, and the
outer finally still runs. Both finally counters must be one after every root.

| Row | Selector | Divisor | Return | Route | Trace | Divide calls | Filter/catch calls |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| S00 | 0 | 0 | 100 | 10 | 1279 | 0 | 0 |
| S01 | 1 | 3 | 40 | 20 | 13579 | 1 | 0 |
| S02 | 2 | 4 | 30 | 20 | 13579 | 1 | 0 |
| S03 | 3 | 5 | 305 | 30 | 14579 | 1 | 0 |
| S04 | -1 | 0 | 399 | 40 | 1579 | 0 | 0 |
| S05 | 4 | 0 | 404 | 40 | 1579 | 0 | 0 |
| S06 | 1 | 0 | -1020 | 20 | 1356789 | 1 | 1 |
| S07 | 3 | 0 | -1030 | 30 | 1456789 | 1 | 1 |

Every row has `SelectorEvaluations=1` and `LastSelector` equal to its input.
Normal rows retain null Filtered/Caught references and -1 for both
filter-observed finally counters. In S06/S07, `Accept` observes
`InnerFinally=0` and `OuterFinally=0`; after return both are one. Filtered and
Caught are non-null, of exact runtime type System.DivideByZeroException, and
are the same object within the process.

The CLR harness loads the sealed PE with Assembly.LoadFrom, checks the actual
assembly path, invokes the exact static `Int32 Run(Int32, Int32)` MethodInfo,
and then reads the exact thirteen declared fields. It uses explicit non-null
checks before ReferenceEquals. A normal row receives no same-object credit
from comparing two null values. It records loaded PE SHA, MVID, root token
and actual root IL SHA, not only a source filename.

The retained native reference has 144 checks, eight roots and 104 reads. It
does not instrument internal method-entry or EH-event counts. Those counts in
the generated observations are compared with source-derived expectations;
they are not relabeled as native measurements. Native observations establish
exception type and reference identity, not message/HRESULT parity.

## 3. The actual PE and public representation

The 4608-byte fixture has SHA-256
`9ac265c51db7f08189ea87993ad75ab8147db16dfe255ccd831c2b28c3a6c3ad`
and MVID `33da6820-e773-4693-b100-2e4af0f503de`. A reused passive reader
observed its actual metadata and raw IL. The later raw-result reviewer reopened
the physical PE independently in Python and read the actual tables, method
signatures, bodies, switch operands and EH sections without loading the PE.

| MethodDef | Method | IL bytes | IL SHA-256 |
| --- | --- | ---: | --- |
| `0x06000001` | Run | 383 | `8a89a596a6384ca3810b4dcd6f905160447b8c22679286f5dda9ca65b7bdd27c` |
| `0x06000002` | Select | 35 | `bdf63a17246fc608b144b92c315464c804b86974628ecd5124d84022d7cbe080` |
| `0x06000003` | Divide | 31 | `be5086130171543e2e210cce8a3410826e4e40771174dc59edb4d9a4ceafc133` |
| `0x06000004` | Accept | 58 | `3c7c7be19502301b208d381f8d913a98262c9b704f20ec8ac33dded02b8c2d86` |

The root's three actual local slots are Int32, Int32 and
System.ArithmeticException. Its maximum stack is three. The selector block is:

| IL offset | Actual instruction | Role |
| --- | --- | --- |
| 78 | `ldarg.0` | Load the root's Int32 selector argument |
| 79 | `call 0x06000002` | Call the actual `Select(Int32) -> Int32` MethodDef |
| 84 | `stloc.0` | Store the selector result in physical local 0 |
| 85 | `ldloc.0` | Reload that actual captured value |
| 86 | `switch [109, 139, 139, 175]` | Preserve four ordered ordinals, including the repeated destination |
| 107 | `br.s 217` | Immediate switch default successor, followed by its real branch |

The table's raw bytes are
`450400000002000000200000002000000044000000`.
IL offsets 134, 170, 212, 247 and 350 are real leave instructions targeting
381. The public label convention is `BlockId = IL offset + 1`; it is a
private import convention, not a new public identity scheme.

| Actual EH clause | Protected range | Handler/filter |
| --- | --- | --- |
| Inner finally | [78, 252) | Finally [252, 280) |
| Filtered catch | [78, 280) | Filter starts 280; catch [304, 352) |
| Outer finally | [78, 352) | Finally [352, 381) |

The public tree has outer region 3, middle region 2 and inner region 1. Each
activation is dynamic at execution time. The public switch has five arms:
ordinal labels 0/1/2/3 target public labels 110/140/140/176, and the final
default arm targets 108. BreakTarget is also 108. It must preserve the physical
immediate successor; replacing it with label 218 skips a real IL edge even
though this fixture's next instruction branches there.

The accepted canonical contains two modules, four managed bodies, thirteen
fields, 778 expressions and 225 statements. The fixture module has nine type
uses/declarations; CoreLib contributes six type records and no imported managed
body. Runtime-owned exception descriptors are the existing finite exact
CoreLib identities. They do not add BCL implementation credit.

[The existing C03 declarations](public-contracts-core.md#irirmodelcs) already
contain SwitchStatement, SwitchArm, RegionBody, GotoStatement and the existing
EH records. No public contract was changed. The source-only successor copies
the previous native-callable research implementation into
`switch-eh-core-01`; it uses private bundle/proof version `7-switch-eh` and
profile `switch-eh-01-sync-i32`. The paused generic candidate is not its base.

## 4. Producer and static consumer changes

### 4.1 Actual IL import

The original decoder already materializes InlineSwitch as an ordered array of
absolute instruction targets and checks instruction boundaries. The Producer
now gives switch its own flow path instead of treating it as a scalar
conditional branch. Its changed Body.cs performs the following operations.

1. Leader discovery includes every physical table target and the actual Next
   instruction. A missing fallthrough instruction rejects.
2. Typed stack inference consumes one Int32 selector. Every ordinal, including
   duplicate targets, and the default Next participate in the existing stack
   join and ordinary EH-edge validation.
3. `Push` has already captured each observable evaluation into a fresh local.
   Switch lowering pops that captured value and uses its exact node as
   SwitchStatement.Value. It does not re-emit the original selector call.
4. Each table ordinal becomes one singleton signed 32-bit integer label. The
   final arm has no labels and IsDefault=true. BreakTarget is Next+1.
5. Each BranchRegion uses the existing Transfer operation: surviving stack
   values go to the successor's spill locals, then an ordinary Goto is emitted.
   Switch edges must stay within the same EH arm. The existing exception for
   sequential structured entry is not applied to switch targets.

The generic Transfer machinery can describe a residual stack, but the final
Verifier in this increment admits only an empty residual at a switch. The
broader source capability is not a claim of verified or executed residual
parallel-copy behavior. The zero-table form is likewise present in source
lowering but was not an executed input in this batch.

Only Body.cs receives the switch semantic change in the Producer. Its decoder
and EH-layout implementation remain byte-identical to the copied baseline.
Private path/profile wiring is separately recorded. The real fixed PE is
inspected for import; no fixture method is supplied by the host or run to
manufacture the canonical graph.

### 4.2 Static JavaScript emission

The consumer accepts the actual final proof, rehashes its complete artifact and
PE inventory, joins public identities and emits normal JavaScript syntax with
Babel. Its switch-specific checks require an Int32 value, ordered singleton
ordinals, one final default, an existing break/fallthrough label, and a terminal
same-arm Goto. The final independent Verifier additionally requires each arm
to contain only that Goto.

The emitted JavaScript `switch` evaluates its discriminant once. Its cases
update the surrounding static region's program-counter local and continue that
region's labeled dispatcher. Duplicate ordinals remain distinct cases that
select the same static destination. The emitted body consists of ordinary
static functions and expressions; it does not interpret IL or walk C03 at
runtime. Existing region completion values carry leave/return through the
managed EH implementation.

The runtime template is byte-identical to the predecessor, SHA-256
`17317607c3eda026d7dd16aa866bec19d153f34a1cec132e2f59ae4df72b3455`.
The new profile and source-bound recipes identify this publication. Some
copied envelope labels remain `native-callable-core-01/static-publication/1`
and `native-callable-core-01/module-registration/1`; the actual bundle/proof,
profile, recipe and source/binary identities are the new switch publication.
Those labels do not turn old executions into new evidence.

## 5. Real admission failures and finite repair

### 5.1 What the first Verifier missed

The first new Verifier checked the actual ordered physical table, default
successor and EH ownership. It accepted the legitimate imported canonical.
Independent source review then identified two missing value/execution joins,
and two concrete, hash-consistent inputs were actually submitted to that
Verifier. Both were accepted and produced real proofs.

| Control | Exact defect in the submitted input | First result |
| --- | --- | --- |
| SW-N05 | Replace Switch.Value's captured load Node154 with existing same-EH Int32 constant Node165 | Exit 0, accepted canonical and proof |
| SW-N06 | Add a unique EvaluateStatement to ordinal 0's transfer arm, evaluating the original Select Call140 a second time | Exit 0, accepted canonical and proof |

These are actual admission defects, not hypothetical warnings or hash-only
refusals. The first legal and malformed publications remain under their original
Verifier identity
`e670adb055a3fcaded08665afc691d54a7b57d31fc3cbfad3852b91dd3dc3160`.
The wrong proofs for SW-N05 and SW-N06 have SHA-256
`7ca3bc2330d8a64c99fe422be4680115b81414e27162f6eee37f17bbafa42b78`
and `6b8f59f15a586452899f0a88dca0f31768bf47dce16eddd59df224bf847fa384`.
Neither malformed input reached a consumer or target.

### 5.2 Independent physical selector projection

The repair adds SwitchVerifier.cs as a partial EhVerifier helper and extends
physical instruction decoding with immediate integer/variable operands. It
does not consume Producer stack maps, debug names, hard-coded fixture offsets
or predetermined synthetic NodeIds.

| Obligation | Implemented check |
| --- | --- |
| Whole-method physical flow | A worklist tracks stack heights from method/EH seeds, actual branch/switch successors, real call signatures, joins, leave clearing, max-stack bounds and terminal stack rules. |
| Finite switch stack shape | The containing physical leader has empty entry; exactly one operand reaches switch, leaving no residual stack. Unsupported shapes reject. |
| Continuous selector projection | The corresponding public container has the exact continuous label/evaluation sequence from that physical leader through the switch. Types, operand order, origins and exact parameter/method identities must agree. |
| Actual local slots | Physical slot n maps to LocalId n+1 under the current import convention. Each first local read needs a preceding matched store in that selector projection. |
| Synthetic captures | Capture locals are found structurally, have exactly one static writer, are distinct from physical and exception-entry locals, and have owned executable uses. |
| Selected value | Switch.Value must load the final expected captured value, including the actual local lineage; matching type or origin alone is insufficient. |
| Transfer arms | With empty residual stack, each arm is exactly one same-EH Goto to its ordered physical target or immediate default. |
| Executable occurrence ownership | A method-wide recursive walk counts executable occurrences, not just unique NodeIds. It rejects a duplicated RHS/call or a capture write/use outside the owned projection. |

The whole-method worklist proves stack heights. Int32 typing and actual
arguments are checked in the matched selector block. This is not whole-method
typed abstract interpretation or a proof of arbitrary C03/IL equivalence.
The occurrence audit protects this selector's evaluations and captures; it
does not establish that every unrelated statement in the method exactly
matches IL. A limit of 1,000,000 expanded occurrences per switch audit rejects
with `PROFILE_UNSUPPORTED / SWITCH_OCCURRENCE_EXPANSION_PROFILE` rather than
silently skipping work.

The implemented selector grammar includes nop, dup, pop, Int32 argument and
constant loads, same-block Int32 local loads/stores, neg, not, conv.i4,
add/sub/mul/div/rem/and/or/xor/shl/shr/shr.un, and direct static nongeneric
calls whose arguments and return are all Int32. The actual fixture exercises
only its argument/call/store/load path. Other source-reviewed grammar branches
receive no execution credit here.

Void calls, comparison/Boolean normalization in the selector projection,
field operands, instance/virtual/native/delegate calls, generic selector
owners/calls, cross-block first local reads, nonempty entry/residual stacks,
and unimplemented selector opcodes are outside this finite projection.
They are explicit profile exclusions. These restrictions concern the selector
proof, not a claim that the inherited importer has no such opcode elsewhere;
the fixture's filter, for example, uses the existing reference test and
Boolean-normalization path outside the selector block.

Root integration used the reviewed helper and exact integration patch without
changing their bytes. The second offline Verifier compilation succeeded. Its
DLL is
`ecc83cedf4ffa89d38bbc2020c028f8e1e9c3a527aa85d3052c9c3989e6f9873`.
No Protocol, Producer, runtime or input recompilation was needed for this
Verifier repair. The implementation and its source-bound proof narrow the
unpublished profile7 candidate; a profile name does not assert acceptance of
every possible switch shape.

### 5.3 Same-byte repair and later controls

Under the repaired Verifier the original legal canonical was accepted
unchanged. The exact original SW-N05 and SW-N06 bytes then received exit 4
semantic refusals at `SWITCH_SELECTOR_NODE_SHAPE` (IL_0055) and
`SWITCH_ARM_TRANSFER_SHAPE` (IL_0056). The corresponding before-execution seal
contains 502 unchanged input/tool pins.

After normal generated execution, a new sealed stage submitted six more
inputs once each. It reproduced the legal Wire bytes and both module hashes
before mutation, preserved the real PE/declarations/origins, recorded complete
structural differences and recomputed body/method/module/file hashes. The
actual inbound content-dependency set for Run was empty; no dependency or
proof was invented. Each input exited 4 with SEMANTIC_REJECTION and wrote no
accepted canonical or proof. All 527 stage pins remained unchanged.

| Control | Concrete changed obligation | Actual first rule | Credit boundary |
| --- | --- | --- | --- |
| SW-N01 | Swap ordinal 0 and 3's targets, retaining the same successor set | `EH_SWITCH_CASE_SUCCESSOR` | Ordered ordinal correspondence |
| SW-N02 | Remove ordinal 2 although ordinal 1 still reaches shared target 140 | `EH_SWITCH_ARM_COUNT` | Duplicate destinations do not remove physical slots |
| SW-N03 | Default target 108 becomes 218; BreakTarget remains 108 | `EH_SWITCH_DEFAULT_SUCCESSOR` | Immediate physical Next preservation; no distinct behavior claim for this fixture's immediate branch |
| SW-N04 | Ordinal 0 targets finally-entry label 253 | `EH_SWITCH_CASE_SUCCESSOR` | Successor check rejects first; no isolated EH-only rejection credit |
| SW-N07 | Add the original Select call after case 0's real label, outside every switch arm | `SWITCH_PROJECTION_OCCURRENCE_OWNER` | Method-wide occurrence ownership, distinct from the earlier arm-shape control |
| SW-N08 | IL85's existing local read changes from physical slot 0/LocalId1 to existing Int32 slot 1/LocalId2 | `SWITCH_SELECTOR_LOCAL_LINEAGE` | Actual physical local lineage with unchanged node/type/origin identities |

The original GENERATED-RESULT/NOTES/FINAL-SEAL remain unchanged at their
six-Verifier checkpoint. The later ADDITIONAL-CONTROLS result adds six calls
and records the cumulative twelve. Earlier statements that controls were
pending remain historical records; they were not overwritten to imply earlier
execution.

## 6. Actual generated observations and EH order

Only final legal canonical
`1c64036d3561008e5aeca80f710d702250974d6c5ed9ceb63d61419eeafbef53`
and proof
`47e9eb26826dcd9311d76d82b5bae2a5ac7d59ea7f03aeebbe1e8bd356c96bdb`
were supplied to the consumer. The host imports the actual generated identity,
runtime and two static modules, installs them, then invokes Run once per
ordered input. It supplies no replacement managed body or callback.

| Row | Actual bodies per format | Actual EH events per format | Typed reads per format |
| --- | ---: | ---: | ---: |
| S00 | 2 | 10 | 13 |
| S01 | 3 | 10 | 13 |
| S02 | 3 | 10 | 13 |
| S03 | 3 | 10 | 13 |
| S04 | 2 | 10 | 13 |
| S05 | 2 | 10 | 13 |
| S06 | 4 | 19 | 13 |
| S07 | 4 | 19 | 13 |
| Total | 23 | 98 | 104 |

Run and Select execute once in every row. Divide executes only in S01/S02/S03/
S06/S07, and Accept only in S06/S07. Bodyless/runtime helpers, host field reads
and EH bookkeeping are not counted as extra managed bodies.

The complete return, eleven scalar fields and five reference-observation
fields compare with both the sealed case definition and the retained CLR row.
The host retains Filtered and Caught and checks actual non-null `===` before
serializing them. It also assigns per-process IDs through a WeakMap while
field/local witnesses remain strongly held. IDs are meaningful within that process; equal
numeric IDs across formats do not establish cross-runtime object identity.

The existing [managed EH design](runtime-semantics.md#exception-search-filters-and-unwind)
performs search before unwind. In the six normal rows the three activations
enter outer/middle/inner, inner cleanup runs for the leave, middle exits, then
outer cleanup runs. The fault rows instead create one exact managed
DivideByZeroException, search while all three activations are live, run Accept
under one Filter barrier and select the middle handler before inner cleanup.
Inner finally then runs during exception unwind; the selected handler observes
the same error, records Caught and returns; outer finally runs during leave.

The independent raw model checks every field of all 98 events, including
frame/activation IDs, parent links, error/dispatch IDs, filter cut=3, selected
handler, cleanup transfer IDs and all cumulative prefixes. Root frame IDs
are 1/3/6/9/12/14/16/20. Each root creates three fresh activation IDs; the fault
rows use distinct error/dispatch IDs 1 and 2. All managed frames, activations,
barriers, handlers, pending transfers, foreign segments and subscriptions are
empty after every root.

Thirteen typed host reads happen after each root. Their exact full field,
owner and type keys are joined to the accepted public records. Snapshots
before and after the reads establish no added body/helper/EH execution. The
stored afterAction value is an execution projection, so this does not claim
that every raw storage or observation-bookkeeping key remains unchanged.
The complete ordinary/compact rows, including every execution projection,
EH event and host-operation record, are equal.

## 7. Toolchain, publication and actual loading

The work used Linux x64, the installed .NET SDK 11.0.100 and runtime 11.0.0.
The compiler identifies itself as
`5.12.0-1.26529.118 (297acf930fb0f5c07fd4e51d78e521b4ad2e5d1f)`.
Input compilation uses direct csc with the complete sorted 176-DLL
Microsoft.NETCore.App.Ref/11.0.0/ref/net11.0 closure. It does not use restore,
MSBuild, a build server, a new source generator or a hand-written CLR substitute.

| Compilation | Actual source closure | References beyond the 176 reference DLLs |
| --- | --- | --- |
| Fixture | SwitchEhFixture.cs | None |
| CLR harness | NativeReference.cs | None; it loads the fixed fixture at runtime |
| Protocol | Models.cs, Wire.cs, NativeEmpty.cs, InteropHeaders.cs, GlobalUsings.cs | Unchanged Contracts DLL |
| Producer | GlobalUsings.cs, Program.cs, Metadata.cs, Il.cs, Importer.cs, Body.cs, NativeContext.cs, NativeSourceAdmission.cs, EhRegions.cs, ExceptionContext.cs | Contracts, new Protocol, installed Microsoft.CodeAnalysis and Microsoft.CodeAnalysis.CSharp |
| Verifier v1 | BodyVerifier.cs, EhVerifier.cs, ExceptionVerifier.cs, NativeVerifier.cs, Program.cs, ProviderVerifier.cs, Verify.cs | Contracts and new Protocol |
| Verifier v2 | The same seven files plus SwitchVerifier.cs | The same two DLLs |

Both input compilations use `-noconfig -nostdlib+ -langversion:preview
-nullable:enable -deterministic+ -optimize+ -warnaserror+`, with library/exe
targets respectively. The harness chooses
`-main:SwitchEhNativeReference.NativeReference`. Core compilations use language
version 15; the Producer retains the inherited `warnaserror-:1701` exception
and its real diagnostic output. No new warning suppression was introduced.
The harness runtimeconfig selects net11.0/Microsoft.NETCore.App 11.0.0. Its
actual observed CoreLib bytes are pinned.

The passive metadata executable is the unchanged earlier StaticMetadata.dll,
SHA-256 `006c4c16f5ad5a211eb6e36b861110398c0d4d173bb9ce6580034a07e093fc0b`,
from MetadataReaderV2.cs, SHA-256
`54641784184638460261a80ba195908822cf01e1c6660d5384c8e176d290026e`.
It was invoked once, not rebuilt. Its older report identity label does not
change which actual PE it read.

Node is v24.22.3 Linux x64. Babel parser 8.1.3 and generator 8.1.4 are bound
through the actual 11-package/165-file transitive package inventory. The
runtime still imports `node:util/types` for its existing native-error brand
capability even though these inputs make no native call. This is a Node
research publication; no browser-runtime result follows.

The consumer seals seven publication files: identity, runtime, manifest and
two modules in both ordinary/compact formats. Every recipe binds the consumer,
runtime template, identity source, package lock, Contracts, final Verifier,
Protocol, actual Node executable, Babel inventory, native inventory, Protocol/
Verifier source aggregates and Node host descriptor. The native inventory is
empty for this pure-managed input but its domain-tagged object hash remains
part of the recipe.

The actual manifest is
`ec19bedd0d0dd97fc0b5c1ba9afdc12bf57be394631ef92f60866bb9bba3fa87`.
The runtime recipe is
`e8e24453f8f77bb6489375abfe906d557b90711eb55efcd415db4b0aea8a3991`.
The stage's 650 input pins and seven publication assets remained unchanged;
each target independently checked 206 physical input files. The final normal
seal preserves a 736-path union that includes the earlier 502 reverification
pins. The later controls have their own 527-pin seal; overlapping pins are
not counted as new tests.

| Actual process | File loads | Builtin loads | Resolve edges | Returned file-source hashes |
| --- | ---: | ---: | ---: | ---: |
| Consumer | 13 | 5 | 24 | 12 |
| Ordinary target | 5 | 6 | 12 | 5 |
| Compact target | 5 | 6 | 12 | 5 |

The one consumer CommonJS `jsesc.js` load has null returned source, as exposed
by Node's hook; its disk bytes are still hashed. Each target's five file loads
is ESM with actual returned-source bytes matching the sealed file. They are
the runner, identity, runtime and two selected-format modules. The full
resolution inventory includes the root file URL, runtime-to-identity and
runtime-to-node:util/types edges. The loader observes actual nextResolve/load
results; it does not rewrite the source or provide a host implementation.

## 8. Reproduction and exact stage attribution

The complete source/case files below are UTF-8 with LF and a final newline.
The actual input has one public root; reference-only methods and executable
entrypoints are outside the requested import closure. Preserve those source
and PE identities before issuing an import. A fresh reproduction needs new
output directories and its own before-execution seal; the retained directories
are immutable evidence and the drivers refuse to replace their publications.

The following names abbreviate the actual recorded paths, not alternative
tools or a new execution performed by this article:

```bash
switch_research=/workspace/scratch/fb50e887a06b/research
switch_input="$switch_research/switch-eh-next-01"
switch_core="$switch_research/switch-eh-core-01"
switch_stage="$switch_input/generated-stage-01"
switch_normal="$switch_stage/normal-execution-01"
switch_legal="$switch_stage/reverification-02/positive/verified"
switch_sdk=/workspace/scratch/1edf5171db7e/tools/dotnet11
switch_dotnet="$switch_sdk/dotnet"
switch_csc="$switch_sdk/sdk/11.0.100/Roslyn/bincore/csc.dll"
switch_node=/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node
switch_loader="$switch_research/native-callable-affected-01/execution/capture-loader.mjs"
```

The fixture and harness response files contain the flags/targets listed in
Section 7, one `-r:` line for each lexically sorted actual reference DLL,
their exact output path and the one complete C# source path. The harness has
its explicit Main selection. Their original response-file hashes are
`19e21bfb133f5f611e40b534c16fc455d69c6ea0af4520c5a7b100ae62f92593`
and `5e712bfb88eb8f65d8a78c07f28571eaff3150cfae8cb00bfe920a6c23f921c3`.
The actual commands, in order, were:

```bash
"$switch_dotnet" "$switch_csc" -noconfig "@$switch_input/input-stage-01/fixture.rsp"
"$switch_dotnet" "$switch_research/full-stack-retained-read-next-01/metadata-02/StaticMetadata.dll" "$switch_input/input-stage-01/fixed-pe/SwitchEhFixture.dll" "$switch_input/input-stage-01/metadata/metadata.json"
"$switch_dotnet" "$switch_csc" -noconfig "@$switch_input/input-stage-01/reference.rsp"
"$switch_dotnet" "$switch_input/input-stage-01/reference/NativeReference.dll" "$switch_input/input-stage-01/fixed-pe/SwitchEhFixture.dll" "$switch_input/cases.json" "$switch_input/input-stage-01/native/observed.json"
```

For the shared path, use the single request in Appendix C. The first legal
import is performed only once. The first Verifier call used v1; after the two
actual malformed admissions, the preserved same canonical was submitted to
v2 and the two exact candidate files were submitted again. Current commands
must not mislabel a new v2 invocation as that historical v1 experiment.

```bash
"$switch_dotnet" "$switch_core/producer/bin/Release/net11.0/Producer.dll" "$switch_stage/request.json" "$switch_stage/import-01"
"$switch_dotnet" "$switch_core/verifier/bin/Release/net11.0/Verifier.dll" "$switch_stage/import-01/canonical.json" "$switch_stage/reverification-02/positive/verified"
"$switch_dotnet" "$switch_core/verifier/bin/Release/net11.0/Verifier.dll" "$switch_stage/semantic-candidates-01/SW-N05/candidate.c03.json" "$switch_stage/reverification-02/SW-N05/verified"
"$switch_dotnet" "$switch_core/verifier/bin/Release/net11.0/Verifier.dll" "$switch_stage/semantic-candidates-01/SW-N06/candidate.c03.json" "$switch_stage/reverification-02/SW-N06/verified"
KORDA_CORE_LOAD_LOG="$switch_normal/01-consumer/loaded.jsonl" "$switch_node" --experimental-loader "$switch_loader" "$switch_core/consumer.mjs" "$switch_legal/canonical.c03.json" "$switch_normal/javascript" "$switch_legal/proof.json"
KORDA_CORE_LOAD_LOG="$switch_normal/ordinary/loaded.jsonl" "$switch_node" --experimental-loader "$switch_loader" "$switch_stage/run-generated.mjs" "$switch_normal/javascript/manifest.json" "$switch_legal/canonical.c03.json" "$switch_legal/proof.json" "$switch_input/cases.json" "$switch_input/input-stage-01/native/observed.json" ordinary "$switch_normal/ordinary.json"
KORDA_CORE_LOAD_LOG="$switch_normal/compact/loaded.jsonl" "$switch_node" --experimental-loader "$switch_loader" "$switch_stage/run-generated.mjs" "$switch_normal/javascript/manifest.json" "$switch_legal/canonical.c03.json" "$switch_legal/proof.json" "$switch_input/cases.json" "$switch_input/input-stage-01/native/observed.json" compact "$switch_normal/compact.json"
```

The actual driver creates fresh per-process directories, uses the input
directory as its working directory, and sets KORDA_CORE_LOAD_LOG as shown.
The loader also appends `.resolve.jsonl` to that exact path. The driver pins
and writes each process's loaded.jsonl and resolve records. The
typed host runner joins the complete public root, method and field records,
uses runtime.call for Run, reads thirteen fields through hostReadStatic, and
records the full after-action execution projection and actual load sources.
Its source hash is included below; a host reimplementation of Run is not an
equivalent reproduction.

Each later control uses the same frozen v2 executable with its own candidate
and fresh output directory. The six definitions and first rules are in
Section 5.3; their exact structural diffs and recomputed domains are in the
preserved transformation receipts. Their real commands follow this one
parameterized form for N01/N02/N03/N04/N07/N08, once each:

```bash
"$switch_dotnet" "$switch_core/verifier/bin/Release/net11.0/Verifier.dll" "$switch_stage/additional-controls-03/SW-N01/candidate.c03.json" "$switch_stage/additional-controls-03/SW-N01/verified"
```

The accepted module/body/method hash domains are the existing Wire domains,
`korda.c03.interop/v1/Module`, `/Body` and `/Method`, followed by LF and the
canonical sorted-property JSON bytes. Original Wire bytes and module hashes
must match before mutation. Reusing the unchanged file checksum after altering
its graph would only test an earlier gate.

The core's explicit offline build scripts record each complete source list,
compiler/reference SHA and response file. There were one Protocol build, one
Producer build and two Verifier builds; all succeeded. The v1 source/bin
snapshot remains distinct from v2. Source hardening and a second compiler
invocation are not an additional Producer import or a target retry.

## 9. Reviews, preserved mistakes and identity records

The final independent source/control review of the new helper and repaired
admissions is
`23e88ebee5a53fdc47d65f23ef3877b999a52b2550ac1f84f2ac7c240cf3147e`.
That reviewer did not author the helper. It retains the earlier revised-source
review and the actual legal/same-byte/malformed stage receipts.

The independent raw-result review is
`04cacc79203f22fc0e4e7898345c4845f1174ecaff31b9a493a4d1997ca357be`:
50,612 passive assertions over 743 unchanged read assets, with zero experiment
executions. Its author did not author the switch input/native harness,
Producer, static consumer or target driver, but did author SwitchVerifier and
participated in the inherited runtime. It is independent of the result
authors, not an independent review of those implementation contributions.
Its count includes finite lexical checks and is not a count of test cases.

The raw review independently reconstructs source expectations, reads the
actual PE tables/IL, checks complete public records and recipe inputs, models
all EH events, compares both format rows without dropping columns, and checks
all source/load/resolve records. It also records three failed reader versions:

| Preserved issue | Stage and correction |
| --- | --- |
| Missing package manifests in the source-only copy | Passive pre-emission finding; exact predecessor package.json/package-lock.json bytes were copied before any consumer call. No package restore or target failure. |
| Nonexistent direct MethodDefinition.DeclaringType assumed by an unsealed host draft | Passive preparation correction to join actual owning TypeDefinition.Methods; no compiled input or target was run. |
| Empty native-inventory aggregate modeled as `[]` by the raw reader | Reader attempt 1 failed; corrected to the actual domain plus `{headers:[],providers:[],files:[]}`. |
| Compact tokens assumed byte-identical after whitespace removal | Reader attempt 2 failed; exact differences are 328 closing-brace statement semicolons across both modules and 27 same-value unescaped ASCII quote changes. All remaining tokens compare equal. |
| Python URI escaping of `@` differed from actual Node Babel URLs | Reader attempt 3 failed; check the full decoded file path and exact URL components while preserving every raw resolve edge. |

All three failed raw-reader reports and their source versions remain. They
are not experimental failures and caused no target replay. No column was
removed from the runtime observation comparison. A later passive reader of
the six additional control records checks complete structural diffs and domain
hashes across 548 assets; it is a documentary check by the helper author, not
another independent helper-source review or another admission run.

The identity table below names the actual retained artifacts. These hashes
bind implementation and observation evidence; a short hash or diagnostic
name alone is not used for runtime identity.

| Artifact | SHA-256 |
| --- | --- |
| Fixture PE | `9ac265c51db7f08189ea87993ad75ab8147db16dfe255ccd831c2b28c3a6c3ad` |
| CLR harness PE | `4c82468792f183ff334508eb95127f06b642d1f45f45ffc0c8cf4f8984c43d3b` |
| Installed csc.dll | `4fb68e07ab5573fd18c3a167159b230c9b39a7d23411defe2fd4420ff0e31e14` |
| Observed CoreLib | `44c059630500c14dff53fea4d8f9fa7b52bc4a2311787ec04d9ec631cfdf1974` |
| Unchanged public Contracts | `7d0009720220cb14860aa0a53a1a05526918bbe2c54676f18d4f6f9602be64bc` |
| New Protocol DLL | `e0e8da3c21217847a8353718c726311482a0c7ed968961bb0ec366ef23b2d564` |
| Producer DLL | `4826f02bc744245a06b214f3347a53db3b38c00aa3dde9b7646aa21a8ccf3178` |
| Producer Body.cs | `7556d327ce83c5229d3eb3163df4161a54697c0ee9f6fa92e7125c09235330ee` |
| Final Verifier DLL | `ecc83cedf4ffa89d38bbc2020c028f8e1e9c3a527aa85d3052c9c3989e6f9873` |
| Final EhVerifier.cs | `b6b67c898f8f40477a042b80c2cee62880200b10d6e4372775aa60fae1c9816b` |
| Final SwitchVerifier.cs | `230942f8f9528c5e450170768856e907c72d38b2a476752db3ea5e892c01af12` |
| Static consumer | `f9a4d83dd30129ebb4ffc04405734dfae2f9b6f7a64167ddf2b807e4b70c0145` |
| Unchanged runtime template | `17317607c3eda026d7dd16aa866bec19d153f34a1cec132e2f59ae4df72b3455` |
| Identity implementation | `3ca0308f3ebce2b999129d1f2911e9bfc0f5f6461096ba5a78ac14c8a2bfbe04` |
| Package lock | `ce1e82bc2d4fcf70afd2dca8e3b8f7543a634222ebf66257100c35e262f2c932` |
| Actual Node executable | `acbe4b8d9153b841ed0697cbfc4f93e767386620edb745ab9358306c0a6f31aa` |
| Input-stage actual execution | `4d6f311be39da80386446132ad4793050a567fb45fc2f961ac9735c758a00106` |
| Retained same-PE CLR observations | `8f9cdfef38b5faae5fe207dcaa59d21b634c2abca12e9e69be280ff341b15872` |
| Physical metadata observations | `9fb5f801f8bb7fa6975d45d3a57843882adffadcd13f4da7af4029442a9d0a9f` |
| First positive import/admission checkpoint | `9a5240f5e9887554b08c8deaa9273289e93cabb6c53ed8f67fc517676ba14ff0` |
| Two original false-admission executions | `2b79b415eee7baba040cb88b4cba6339e11a1516fd42d76923b7fea000f2f62c` |
| Three repaired-Verifier executions | `7ae17f27f313310b3178debe67f76c3ceb45048e72ffce31051648c9ce9cb884` |
| Final legal canonical | `1c64036d3561008e5aeca80f710d702250974d6c5ed9ceb63d61419eeafbef53` |
| Final legal proof | `47e9eb26826dcd9311d76d82b5bae2a5ac7d59ea7f03aeebbe1e8bd356c96bdb` |
| Pre-execution normal target plan | `23e76acca22ce86c7b8e82b863ea5b64a763c92b652fd5c10c835dbfe1aafc5d` |
| Consumer and two-target execution | `a829b1d9945724bad00deac42e538ef241a66af95ad6828e726f43fa827ec605` |
| Ordinary observations | `3b792bd98fd27b63d51ea0b798164ed2d8b0da6f84af2098ea2b0a77d04f022a` |
| Compact observations | `67a7858078042adefc9b0383f63e6f848e5b8f1dba4e33329ccecc8d0389889e` |
| Publication manifest | `ec19bedd0d0dd97fc0b5c1ba9afdc12bf57be394631ef92f60866bb9bba3fa87` |
| Actual generated host runner | `92e03a61c0fc0aabb34599c88c00f675ce5425b84149bb75120544140646cd99` |
| Source-capture loader | `c9b6c75a6d669e53a30886b3f636874f6c1cd5b64d5184ceb28998bf70091d05` |
| Historical normal generated result | `d7b8093e7cf6eb22d4ae76613d2d7be1b91a6e1859bb8ae3520673f52bfd6831` |
| Historical normal final seal | `5600de74bc76e7b3bad707b05488893147fc645dc64aa0ed9048fe70b7cb0286` |
| Six later-control executions | `fcf154542a36358bfa6113f5c549dd95b28d5f346c6f8cc1f9dd5ad523c6191b` |
| Later cumulative result | `2343f37509e7741d3d04625b78bd1316b966c257fd7c04dcd06a78cf1f244d35` |
| Final independent source/control review | `23e88ebee5a53fdc47d65f23ef3877b999a52b2550ac1f84f2ac7c240cf3147e` |
| Independent raw result review | `04cacc79203f22fc0e4e7898345c4845f1174ecaff31b9a493a4d1997ca357be` |
| Independent raw result notes | `bf0a5a9b441d9d3a82243f2b8aa312c459c3ef810f79608bc1dfcc5fc0f80242` |
| Later passive control-record check by helper author | `60a64f60abda15d7ee0fea7e65644c3bfff91b253b53707a6301f2860f8bf468` |
| Passive C10 next-gap record | `a4d3f607700af9000d2b1a34ff5d3966714a9035e9504e19ecccbcc95f709809` |
| Passive current value/receiver bounds | `55b3f3ce00cb77af74948119d08a33736841da025d5b4663a44c663ee0dd0759` |

| Malformed input | Exact candidate SHA-256 | Final first rule |
| --- | --- | --- |
| SW-N01 | `083a2ed3374aa7ea349e6c41dae7832a4995df26ba81e7bfd120ec3e88ef0421` | `EH_SWITCH_CASE_SUCCESSOR` |
| SW-N02 | `619cd9b9c1fd1bf6f031fcff448ea45bd7d3bbfd19db5012fac0c7034d7a4cc6` | `EH_SWITCH_ARM_COUNT` |
| SW-N03 | `34e2efd9292e98f10354cec2680a0914c56c4a649ee523001e20be1b4030a4d7` | `EH_SWITCH_DEFAULT_SUCCESSOR` |
| SW-N04 | `e79cc87e2ca218ca8599a3183bdc7ea7b087662c645b1fa1fdf1561bd97dc30b` | `EH_SWITCH_CASE_SUCCESSOR` |
| SW-N05 | `f86c97c7dd41980545d0a9d7292e1d4b733814d560a52d618ee9823bccc8739c` | `SWITCH_SELECTOR_NODE_SHAPE` |
| SW-N06 | `3f4c6acbbca5deee3c9f971ec59bea064de981450b5cf5257a7cb9fbacbc1d1f` | `SWITCH_ARM_TRANSFER_SHAPE` |
| SW-N07 | `fec6ffef5b99229fae302c27c9f5f01b01250d2eb4755c58a5db266f027fd584` | `SWITCH_PROJECTION_OCCURRENCE_OWNER` |
| SW-N08 | `83c8fca4350b459822a4bb3e7e5d6ff8339d857810eb8ae19c599e5b88f70804` | `SWITCH_SELECTOR_LOCAL_LINEAGE` |

The scratch receipts, compiler products, negative inputs and full multi-megabyte
observations remain outside this specification repository. The complete new
input/reference sources and exact behavioral definitions below preserve the
reusable research content. Receipt timestamps remain their actual UTC values;
no timestamp is rewritten as a different execution date.

## 10. Remaining boundary and next physical obligation

The existing [retained HTTP client reference](full-stack-retained-http-read-round4.md)
and [pending cleanup reference](full-stack-pending-cleanup-round4.md) remain
native results. This synchronous switch prerequisite does not convert their
Task/ValueTask state machines, cleanup awaits, cancellation/token handling,
transport or JSON/BCL dependencies into a generated publication.

A separate passive read of the fixed C10 MoveNext identifies the next concrete
value-source gap. Actual MethodDef 0x060000f6 has 855 IL bytes. Before its outer
try, `ldarg.0@0` and `ldfld 0x040000d5@1` read `<>1__state`, then `stloc.0@6`
captures the value. The outer try starts at 7; `ldloc.0@7` feeds the switch at
8 with targets 116/173/173/693 and default-next 29. The current finite proof
starts at that protected basic-block entry, does not import selector field
operands, and requires a same-projection store before a first local read.

That is a source/physical-metadata inference, not an actual new profile7
admission or refusal of C10. The passive record is
`a4d3f607700af9000d2b1a34ff5d3966714a9035e9504e19ecccbcc95f709809`.
A separate next input can capture a nongeneric instance field before try,
change the field inside try, then switch on the captured local. It must prove
the actual reaching value, receiver/owner and occurrence ownership; re-reading
the changed field or selecting another same-type local is not equivalent.
No such next input or later core is credited here.

The actual C10 state-machine owner is a value type, so selector provenance is
only one missing integration. The current shared profile also rejects
nonprimitive value types and byref signature shapes, has no ldloca/initobj
import path, and uses Value-only instance receivers with scalar/reference
copy validation. Its value receivers, locations and real copy storage must
reconnect the already studied [public Location/CopyRequired mechanism](runtime-generated-values-round4.md#3-public-c03-lowering-and-one-runtime-registry):
exact referent TypeIds on local/parameter/field locations, CopyRequired for
value loads/stores, explicit copies at by-value boundaries, and initobj as
Default then Store to the same location. Merely widening the selector checker
does not import or execute C10. The five-source passive boundary record is
`55b3f3ce00cb77af74948119d08a33736841da025d5b4663a44c663ee0dd0759`;
it has zero compiler/admission/target calls and adds no new value/generic/BCL
credit.

Other unexecuted selector shapes, arbitrary residual stacks, broader EH
combinations, async suspension/restoration and product integration remain
separate work. The finite source restrictions and the real first failures
remain part of the result.

## Appendix A. Complete fixed fixture source

`SwitchEhFixture.cs`, SHA-256
`9e00757b22a8f427f19f1ec2f85b12854f25fe0a6676226060989d584d91368c`:

```csharp
using System;

namespace SwitchEhNext01;

// Pure managed Int32 control-flow input. Native observation and metadata tools
// are separate assemblies and are not part of this requested method closure.
public static class SwitchEhFixture
{
    public static int SelectorEvaluations;
    public static int LastSelector;
    public static int DivisionCalls;
    public static int Route;
    public static int Trace;
    public static int InnerFinally;
    public static int OuterFinally;
    public static int FilterCalls;
    public static int Catches;
    public static int FilterSawInner;
    public static int FilterSawOuter;
    public static ArithmeticException? Filtered;
    public static ArithmeticException? Caught;

    public static int Run(int selector, int divisor)
    {
        SelectorEvaluations = 0;
        LastSelector = 0;
        DivisionCalls = 0;
        Route = 0;
        Trace = 0;
        InnerFinally = 0;
        OuterFinally = 0;
        FilterCalls = 0;
        Catches = 0;
        FilterSawInner = -1;
        FilterSawOuter = -1;
        Filtered = null;
        Caught = null;

        try
        {
            try
            {
                try
                {
                    switch (Select(selector))
                    {
                        case 0:
                            Route = 10;
                            Trace = Trace * 10 + 2;
                            return 100;
                        case 1:
                        case 2:
                            Route = 20;
                            Trace = Trace * 10 + 3;
                            return Divide(120, divisor);
                        case 3:
                            Route = 30;
                            Trace = Trace * 10 + 4;
                            return 300 + Divide(25, divisor);
                        default:
                            Route = 40;
                            Trace = Trace * 10 + 5;
                            return 400 + selector;
                    }
                }
                finally
                {
                    InnerFinally++;
                    Trace = Trace * 10 + 7;
                }
            }
            catch (ArithmeticException error) when (Accept(error))
            {
                Caught = error;
                Catches++;
                Trace = Trace * 10 + 8;
                return -1000 - Route;
            }
        }
        finally
        {
            OuterFinally++;
            Trace = Trace * 10 + 9;
        }
    }

    private static int Select(int value)
    {
        SelectorEvaluations++;
        LastSelector = value;
        Trace = Trace * 10 + 1;
        return value;
    }

    private static int Divide(int value, int divisor)
    {
        DivisionCalls++;
        Trace = Trace * 10 + 5;
        return value / divisor;
    }

    private static bool Accept(ArithmeticException error)
    {
        FilterCalls++;
        Filtered = error;
        FilterSawInner = InnerFinally;
        FilterSawOuter = OuterFinally;
        Trace = Trace * 10 + 6;
        return error != null;
    }
}
```

## Appendix B. Complete ordinary CLR harness

`NativeReference.cs`, SHA-256
`093a9274708f8799919064e075306de245fef10514db8e670554ccc8b310f792`:

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Reflection;
using System.Security.Cryptography;
using System.Text.Json;

namespace SwitchEhNativeReference;

// Ordinary CLR reference only. Loads the exact sealed fixture PE, invokes the
// declared Int32 root, and reads its own thirteen fields after each return.
public static class NativeReference
{
    private static string Hash(string file) => Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(file))).ToLowerInvariant();

    public static int Main(string[] args)
    {
        if (args.Length != 3) throw new ArgumentException("fixed PE, cases and fresh output path required");
        string pe = Path.GetFullPath(args[0]), casesPath = Path.GetFullPath(args[1]), output = Path.GetFullPath(args[2]);
        if (File.Exists(output)) throw new IOException("Refuse to replace an observation");
        using JsonDocument cases = JsonDocument.Parse(File.ReadAllBytes(casesPath));
        Assembly assembly = Assembly.LoadFrom(pe);
        if (!StringComparer.Ordinal.Equals(Path.GetFullPath(assembly.Location), pe)) throw new InvalidOperationException("Unexpected fixture load path");
        Type type = assembly.GetType("SwitchEhNext01.SwitchEhFixture", true)!;
        MethodInfo run = type.GetMethod("Run", BindingFlags.Public | BindingFlags.Static, null, new[] { typeof(int), typeof(int) }, null)!;
        if (run.ReturnType != typeof(int)) throw new InvalidOperationException("Unexpected root signature");
        FieldInfo[] fields = type.GetFields(BindingFlags.Public | BindingFlags.Static | BindingFlags.DeclaredOnly).OrderBy(x => x.Name, StringComparer.Ordinal).ToArray();
        string[] intNames = { "SelectorEvaluations", "LastSelector", "DivisionCalls", "Route", "Trace", "InnerFinally", "OuterFinally", "FilterCalls", "Catches", "FilterSawInner", "FilterSawOuter" };
        string[] referenceNames = { "Filtered", "Caught" };
        if (fields.Length != 13 || !fields.Select(x => x.Name).OrderBy(x => x, StringComparer.Ordinal).SequenceEqual(intNames.Concat(referenceNames).OrderBy(x => x, StringComparer.Ordinal)))
            throw new InvalidOperationException("Expected exact own-field set");
        var rows = new List<object>();
        var checks = new List<object>();
        int failed = 0, rootCalls = 0, reads = 0;
        void Check(string label, bool condition)
        {
            checks.Add(new { Check = label, Passed = condition });
            if (!condition) failed++;
        }
        foreach (JsonElement entry in cases.RootElement.GetProperty("Cases").EnumerateArray())
        {
            string id = entry.GetProperty("Id").GetString()!;
            int selector = entry.GetProperty("Selector").GetInt32(), divisor = entry.GetProperty("Divisor").GetInt32();
            int? returned = null;
            Exception? escaped = null;
            rootCalls++;
            try { returned = (int)run.Invoke(null, new object[] { selector, divisor })!; }
            catch (TargetInvocationException error) { escaped = error.InnerException ?? error; }
            var scalars = new Dictionary<string, int>(StringComparer.Ordinal);
            object? filtered = null, caught = null;
            foreach (FieldInfo field in fields)
            {
                object? value = field.GetValue(null); reads++;
                if (field.FieldType == typeof(int)) scalars.Add(field.Name, (int)value!);
                else if (field.Name == "Filtered") filtered = value;
                else if (field.Name == "Caught") caught = value;
                else throw new InvalidOperationException("Unknown observation field");
            }
            var references = new
            {
                FilteredIsNull = filtered is null,
                CaughtIsNull = caught is null,
                NonNullFilteredSameCaught = filtered is not null && caught is not null && ReferenceEquals(filtered, caught),
                FilteredRuntimeType = filtered?.GetType().FullName,
                CaughtRuntimeType = caught?.GetType().FullName
            };
            Check(id + "/no escaped root exception", escaped is null);
            Check(id + "/return", returned == entry.GetProperty("Return").GetInt32());
            foreach (JsonProperty property in entry.GetProperty("Fields").EnumerateObject())
                Check(id + "/" + property.Name, scalars.TryGetValue(property.Name, out int actual) && actual == property.Value.GetInt32());
            JsonElement referenceObserved = JsonSerializer.SerializeToElement(references);
            foreach (JsonProperty property in entry.GetProperty("References").EnumerateObject())
                Check(id + "/" + property.Name, referenceObserved.GetProperty(property.Name).GetRawText() == property.Value.GetRawText());
            rows.Add(new { Id = id, Selector = selector, Divisor = divisor, Return = returned, Fields = scalars, References = references,
                EscapedRootException = escaped is null ? null : new { Type = escaped.GetType().FullName, escaped.Message },
                OwnFieldReads = fields.Length });
        }
        var report = new
        {
            Identity = "switch-eh-next-01/same-fixed-pe-clr-reference/1",
            Passed = failed == 0, Checks = checks.Count, FailedChecks = failed, Rows = rows, CheckDetails = checks,
            ActualReferenceProcesses = 1, ActualRootCalls = rootCalls, HostOwnFieldReads = reads,
            Fixture = new { Path = pe, Sha256 = Hash(pe), Mvid = assembly.ManifestModule.ModuleVersionId.ToString(),
                RootToken = "0x" + run.MetadataToken.ToString("x8"), RootIlSha256 = Convert.ToHexString(SHA256.HashData(run.GetMethodBody()!.GetILAsByteArray()!)).ToLowerInvariant() },
            Cases = new { Path = casesPath, Sha256 = Hash(casesPath) },
            Runtime = new { Environment.Version, CoreLib = typeof(object).Assembly.Location, CoreLibSha256 = Hash(typeof(object).Assembly.Location) },
            GeneratedTargets = 0, ProducerInvocations = 0, VerifierInvocations = 0,
            Boundary = "Actual ordinary CLR roots on the same fixed PE; no instrumentation of internal body-entry totals, no generated acceptance, no GC assertion. Strong error witnesses are held during each row's observation."
        };
        File.WriteAllText(output, JsonSerializer.Serialize(report, new JsonSerializerOptions { WriteIndented = true }) + "\n");
        Console.WriteLine(JsonSerializer.Serialize(new { report.Passed, report.Checks, report.ActualRootCalls, report.HostOwnFieldReads, FixtureSha256 = Hash(pe) }));
        return failed == 0 ? 0 : 1;
    }
}
```

## Appendix C. Exact cases and import request

The status string is the original pre-execution seal, not a current assertion
that these cases remain unexecuted. `cases.json` has SHA-256
`aeea009fa4632865269cdd4d57fe518a9f2c9082ca01d8d4fc865450fbf67c39`.

```json
{
  "Identity": "switch-eh-next-01/source-derived-expectations/1",
  "Status": "sealed before compilation or native execution",
  "Cases": [
    {
      "Id": "S00",
      "Selector": 0,
      "Divisor": 0,
      "Return": 100,
      "Fields": {
        "SelectorEvaluations": 1,
        "LastSelector": 0,
        "DivisionCalls": 0,
        "Route": 10,
        "Trace": 1279,
        "InnerFinally": 1,
        "OuterFinally": 1,
        "FilterCalls": 0,
        "Catches": 0,
        "FilterSawInner": -1,
        "FilterSawOuter": -1
      },
      "References": {
        "FilteredIsNull": true,
        "CaughtIsNull": true,
        "NonNullFilteredSameCaught": false,
        "FilteredRuntimeType": null,
        "CaughtRuntimeType": null
      }
    },
    {
      "Id": "S01",
      "Selector": 1,
      "Divisor": 3,
      "Return": 40,
      "Fields": {
        "SelectorEvaluations": 1,
        "LastSelector": 1,
        "DivisionCalls": 1,
        "Route": 20,
        "Trace": 13579,
        "InnerFinally": 1,
        "OuterFinally": 1,
        "FilterCalls": 0,
        "Catches": 0,
        "FilterSawInner": -1,
        "FilterSawOuter": -1
      },
      "References": {
        "FilteredIsNull": true,
        "CaughtIsNull": true,
        "NonNullFilteredSameCaught": false,
        "FilteredRuntimeType": null,
        "CaughtRuntimeType": null
      }
    },
    {
      "Id": "S02",
      "Selector": 2,
      "Divisor": 4,
      "Return": 30,
      "Fields": {
        "SelectorEvaluations": 1,
        "LastSelector": 2,
        "DivisionCalls": 1,
        "Route": 20,
        "Trace": 13579,
        "InnerFinally": 1,
        "OuterFinally": 1,
        "FilterCalls": 0,
        "Catches": 0,
        "FilterSawInner": -1,
        "FilterSawOuter": -1
      },
      "References": {
        "FilteredIsNull": true,
        "CaughtIsNull": true,
        "NonNullFilteredSameCaught": false,
        "FilteredRuntimeType": null,
        "CaughtRuntimeType": null
      }
    },
    {
      "Id": "S03",
      "Selector": 3,
      "Divisor": 5,
      "Return": 305,
      "Fields": {
        "SelectorEvaluations": 1,
        "LastSelector": 3,
        "DivisionCalls": 1,
        "Route": 30,
        "Trace": 14579,
        "InnerFinally": 1,
        "OuterFinally": 1,
        "FilterCalls": 0,
        "Catches": 0,
        "FilterSawInner": -1,
        "FilterSawOuter": -1
      },
      "References": {
        "FilteredIsNull": true,
        "CaughtIsNull": true,
        "NonNullFilteredSameCaught": false,
        "FilteredRuntimeType": null,
        "CaughtRuntimeType": null
      }
    },
    {
      "Id": "S04",
      "Selector": -1,
      "Divisor": 0,
      "Return": 399,
      "Fields": {
        "SelectorEvaluations": 1,
        "LastSelector": -1,
        "DivisionCalls": 0,
        "Route": 40,
        "Trace": 1579,
        "InnerFinally": 1,
        "OuterFinally": 1,
        "FilterCalls": 0,
        "Catches": 0,
        "FilterSawInner": -1,
        "FilterSawOuter": -1
      },
      "References": {
        "FilteredIsNull": true,
        "CaughtIsNull": true,
        "NonNullFilteredSameCaught": false,
        "FilteredRuntimeType": null,
        "CaughtRuntimeType": null
      }
    },
    {
      "Id": "S05",
      "Selector": 4,
      "Divisor": 0,
      "Return": 404,
      "Fields": {
        "SelectorEvaluations": 1,
        "LastSelector": 4,
        "DivisionCalls": 0,
        "Route": 40,
        "Trace": 1579,
        "InnerFinally": 1,
        "OuterFinally": 1,
        "FilterCalls": 0,
        "Catches": 0,
        "FilterSawInner": -1,
        "FilterSawOuter": -1
      },
      "References": {
        "FilteredIsNull": true,
        "CaughtIsNull": true,
        "NonNullFilteredSameCaught": false,
        "FilteredRuntimeType": null,
        "CaughtRuntimeType": null
      }
    },
    {
      "Id": "S06",
      "Selector": 1,
      "Divisor": 0,
      "Return": -1020,
      "Fields": {
        "SelectorEvaluations": 1,
        "LastSelector": 1,
        "DivisionCalls": 1,
        "Route": 20,
        "Trace": 1356789,
        "InnerFinally": 1,
        "OuterFinally": 1,
        "FilterCalls": 1,
        "Catches": 1,
        "FilterSawInner": 0,
        "FilterSawOuter": 0
      },
      "References": {
        "FilteredIsNull": false,
        "CaughtIsNull": false,
        "NonNullFilteredSameCaught": true,
        "FilteredRuntimeType": "System.DivideByZeroException",
        "CaughtRuntimeType": "System.DivideByZeroException"
      }
    },
    {
      "Id": "S07",
      "Selector": 3,
      "Divisor": 0,
      "Return": -1030,
      "Fields": {
        "SelectorEvaluations": 1,
        "LastSelector": 3,
        "DivisionCalls": 1,
        "Route": 30,
        "Trace": 1456789,
        "InnerFinally": 1,
        "OuterFinally": 1,
        "FilterCalls": 1,
        "Catches": 1,
        "FilterSawInner": 0,
        "FilterSawOuter": 0
      },
      "References": {
        "FilteredIsNull": false,
        "CaughtIsNull": false,
        "NonNullFilteredSameCaught": true,
        "FilteredRuntimeType": "System.DivideByZeroException",
        "CaughtRuntimeType": "System.DivideByZeroException"
      }
    }
  ],
  "Boundary": "Eight finite pure-managed input rows, zero historical-matrix reruns; generated execution is outside this input stage."
}
```

The actual request has SHA-256
`e37d8ba44249106ca7dd46e43023f5bb4bd0c295a1cf9648ecdb944fcf7929a1`.
Its empty Builds collection reuses the fixed PE; no fixture compiler is invoked
by this Producer request.

```json
{
  "Profile": "switch-eh-01-sync-i32",
  "Scope": "switch-eh-next-01",
  "Builds": [],
  "Assemblies": [
    "/workspace/scratch/fb50e887a06b/research/switch-eh-next-01/input-stage-01/fixed-pe/SwitchEhFixture.dll"
  ],
  "Roots": [
    {
      "Name": "Run",
      "Assembly": "/workspace/scratch/fb50e887a06b/research/switch-eh-next-01/input-stage-01/fixed-pe/SwitchEhFixture.dll",
      "Type": "SwitchEhNext01.SwitchEhFixture",
      "Method": "Run",
      "Parameters": [
        "System.Int32",
        "System.Int32"
      ],
      "Returns": "System.Int32"
    }
  ]
}
```
