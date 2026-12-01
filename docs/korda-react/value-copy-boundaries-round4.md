# Ordinary value copies across arguments, returns and detached locals

## 1. Actual outcome and finite credit

Six new ordinary C# input definitions pass the unchanged eighth shared research
core: one fixed PE, one CLR reference, one public-C03 import and independent
Verifier admission, one static Babel consumer, and two fresh Node processes for
ordinary and compact JavaScript. A two-Int32 mutable Struct is passed and returned
by value. The caller mutates a local copy of the returned value and then reads
the original, returned and detached values independently. All eight observed
fields and the return agree in every native and generated row.

This twenty-second increment supplies actual by-value execution on the current
`switch-state-flow-01-values` profile. It composes the existing copy, typed
location and physical-projection mechanisms with a new legal input. The
[previous increment](switch-state-flow-round4.md) executed mutable receiver
locations and four copy-required loads/stores but no CopyExpression or ordinary
Struct argument/return. The broader historic
[generated value implementation](runtime-generated-values-round4.md) retains its
own earlier core and evidence. Neither history is counted again here.

| Actual work or observation | Count or result |
| --- | ---: |
| New source input definitions | 6 |
| Fixture / ordinary reference-harness compilations | 1 / 1 |
| Existing passive metadata-reader executions / new reader builds | 1 / 0 |
| CLR processes / roots / own-field reads / comparisons | 1 / 6 / 48 / 60 |
| Producer / Verifier / static consumer calls | 1 / 1 / 1 |
| Generated processes | 2 |
| Roots / managed-body entries / typed own-field reads, per format | 6 / 12 / 48 |
| Successful owner comparisons / EH events, per format | 102 / 0 |
| Registered Runtime-member / native / callback entries, per format | 0 / 0 / 0 |
| Core source changes / core compilations / previous-suite reruns | 0 / 0 / 0 |
| Fixture recompilations / CLR-reference replays | 0 / 0 |
| New BCL-member credit / malformed candidate executions | 0 / 0 |

The two formats therefore add twelve generated root executions of six
definitions, with 24 managed-body entries, 96 typed field reads and 204 owner
comparisons. The CLR reference has its own six roots and 60 checks. It does not
instrument managed-body entry: its `PassCalls` value is an explicit fixture
field. These counts describe different observation domains and are not summed
into new language features or new definitions.

Independent native, actual-admission and generated-result reviews pass. The
original physical-qualification stop and all source-review corrections remain
part of the record. No product implementation or full research acceptance is
established by this finite input.

## 2. Source semantics and complete reference rows

Appendices A–C contain the exact fixture, ordinary CLR harness, casebook and
import request. The casebook was frozen before the fixture was compiled.
`Pair` has exactly two mutable Int32 fields, A and B, and no declared method.
`Run(original, replacement)` initializes `first` to `(original, 7)`, calls
`Pass(first, replacement)`, copies the returned Pair into `detached`, and writes
`detached.A = original ^ replacement` and `detached.B = 9`.

`Pass` increments PassCalls, records the second trace step, copies its ordinary
by-value parameter into a local, changes that local to
`(replacement, replacement ^ 0x55aa55aa)`, and returns it by value. Mutations
are through local addresses; the fixture needs no parameter address, arbitrary
byref parameter, boxing, constructor, generic argument, interface or async body.
The copy into a local is intentional source shaping within the current finite
profile, not a host implementation of the method.

Every row records OriginalA/B, ResultA/B, DetachedA/B, PassCalls and Trace after
the managed root returns. PassCalls is 1 and Trace is 1234 for all six rows;
OriginalB is 7 and DetachedB is 9. The remaining complete scalar columns are:

| Id | Original | Replacement | OriginalA | ResultA | ResultB | DetachedA | Return |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| VC00 | 0 | 5 | 0 | 5 | 1437226415 | 5 | 1437226401 |
| VC01 | -7 | 12 | -7 | 12 | 1437226406 | -11 | 1437226408 |
| VC02 | 2147483647 | -2147483648 | 2147483647 | -2147483648 | -710257238 | -1 | -710257244 |
| VC03 | 42 | 42 | 42 | 42 | 1437226368 | 0 | 1437226382 |
| VC04 | 1 | -1 | 1 | -1 | -1437226411 | -2 | -1437226405 |
| VC05 | -2147483648 | 2147483647 | -2147483648 | 2147483647 | 710257237 | -1 | 710257243 |

All roots complete without an escaping exception and all have eight host field
reads. Together with the fixed four columns above, this table specifies every
field in each row; the complete JSON in Appendix C also preserves them directly.
The input set includes zero, negative inputs, equal inputs and both Int32
extremes. It is a finite six-row set, not an exhaustive Int32 proof.

The final XOR alone is weak evidence. Algebraically it simplifies to
`replacement ^ 0x55aa55a4`, independent of original. Complete field comparison
is therefore required: changing the detached local must leave OriginalA/B and
ResultA/B unchanged. The native harness checks the expected return, no escaped
root exception and all eight fields, giving ten checks per root. The generated
runner compares complete rows with both the frozen casebook and the same-PE
reference, then checks the defined execution projection separately.

## 3. The actual PE and the preserved two-local stop

The 3,584-byte fixture PE is SHA-256
`aba41bb9252e4470d553d85bb7693bcd4b05aae5d6714cefee07334f1ff19afb`,
MVID `3e9d5083-9a5b-44d0-b539-76b03e6dc204`. Its only two method bodies are:

| Method | MethodDef | Signature | IL bytes / instructions | MaxStack | Physical locals |
| --- | --- | --- | ---: | ---: | --- |
| Pass | `0x06000001` | `Pair (Pair, Int32)`, static, nongeneric | 53 / 22 | 3 | one Pair |
| Run | `0x06000002` | `Int32 (Int32, Int32)`, static, nongeneric | 237 / 80 | 4 | two Pair locals |

Pass IL SHA-256 is
`298fefcc3d712b3e26886cf94876892763f6fb346b7b66a2c2dfaad2782feff6`;
Run IL SHA-256 is
`56654496c7eddd808310cef3c8a28617f80fe8fd10d46a7d67b8c5eb26eced33`.
Both have InitLocals and empty exception-region tables. There are no branches,
switches, calls inside Pass, parameter-address instructions or boxing. Run has
exactly one normal call to Pass.

The Pair TypeDef is public, sealed, Sequential, nongeneric and nonnested, with
ValueType as its base, no interfaces and no declared methods. Physical packing
and declared size are zero/absent; public C03 retains Packing=0,
DeclaredSize=null and null explicit field offsets. Null metadata offsets do
not assert measured CLR field offsets. The current Runtime independently
derives its two four-byte Int32 slots from the verified field order.

The original driver expected three caller locals and an ordinary local-to-local
assignment for the source variable `result`. Fixture compilation and the passive
metadata-reader process both exited zero. The driver's physical gate then
stopped before harness compilation or CLR execution because the optimized PE
has two caller locals. Its failed execution receipt, old gate, source,
casebook and PE remain unchanged. This is an over-specific fixture qualification
expectation, not a Producer, Verifier or target failure.

Independent source/raw-PE review qualified the actual shape. Roslyn retains
the returned Pair on the evaluation stack; `dup` and `stloc.1` copy it into
the detached local. A separate continuation performed the first harness
compilation and the first CLR reference on that original PE. It did not
recompile the fixture, rerun the metadata executable or alter any expected row.

| Method / IL offsets | Actual instructions and lineage |
| --- | --- |
| Pass 27–28 | `ldarg.0; stloc.0`: copy the Pair parameter into the helper's local |
| Pass 29, 32 / 37, 46 | local-0 addresses followed by exact A/B FieldDef stores |
| Pass 51–52 | `ldloc.0; ret`: return the mutated local by value |
| Run 48, 50 | `ldloca.s 0; initobj Pair`: explicit initialization of first |
| Run 56, 59 / 64, 67 | local-0 addresses and A/B writes initialize `(original, 7)` |
| Run 78–80 | `ldloc.0; ldarg.1; call 0x06000001`: ordinary Pair argument and Pair return |
| Run 85–95 | trace update while the returned Pair remains on the physical stack |
| Run 100–101 | `dup; stloc.1`: retain the returned Pair and store the detached copy |
| Run 102, 107 / 112, 116 | local-1 addresses and A/B writes mutate detached storage |
| Run 136–153 | local-0 loads and A/B reads populate OriginalA/B |
| Run 158–174 | `dup; ldfld A; stsfld ResultA; ldfld B; stsfld ResultB` reads the retained result |
| Run 179–196 | local-1 loads and A/B reads populate DetachedA/B |
| Run 201–236 | six scalar fields are XORed and the Int32 result is returned |

The address/value distinction is material. The two detached field writes are
rooted in physical local 1, while the later result reads use the earlier
returned-value capture. Source-variable names are not a valid substitute for
the physical local signature or evaluation-stack lineage.

## 4. Unchanged C03, Producer and independent admission

The current core remains `switch-state-flow-core-01`, private bundle/proof
version `8-switch-state-flow`, profile `switch-state-flow-01-values`. Public
Contracts remain candidate 0.4.0 with 807 public types and C03 wire 0.2.
The exact compiled declarations, finite layout/type gates, identity encoding,
dependency rules and physical-projection algorithm are retained in
[the previous core article](switch-state-flow-round4.md#4-public-c03-and-producer-mechanism)
and [the public IR declarations](public-contracts-core.md#irirmodelcs).
This input requires no new public record or core source change.

Producer `Body.cs` implements the relevant ordinary value path as follows:

1. Map physical local ordinal n to its own typed LocalId n+1. Record InitLocals
   defaults separately from an explicit physical `initobj`.
2. Keep a typed inference stack and distinguish Value from Location. Ordinary
   value-producing instructions are captured once into fresh root-lifetime
   synthetic locals. A capture emits Store followed by Load; both carry
   CopyRequired exactly when their referent is the admitted Struct.
3. Ordinary `ldloc` loads and `stloc` stores use those same copy rules.
   `ldloca` remains a writable Location and is not captured as an ordinary
   value. Int32 field access is scalar and does not acquire a Struct copy bit.
4. `ByValue` requires an exact compatible ordinary value, records its layout
   dependency and wraps a Struct argument or return in a public CopyExpression.
   The argument wrapper has the actual call origin; the return wrapper has the
   physical ret origin. Call target, argument ordinal and evaluation order
   remain exact public identities.
5. `dup` duplicates the existing captured stack value, preserving one evaluation
   of the helper call. The following `stloc.1` copies to its independent local
   storage. The retained stack value continues to designate the earlier capture.

The accepted C03 is byte-identical to Producer output, SHA-256
`aaf80ee822788affc91af73c8f2e5d7be27499b63d9f35806a847c81efe5d282`.
Its proof is
`c01420a24d24d555fa8f5e3134560b52fa4130dcfaccc1d78f10453f9ed53c95`.
The fixture module contributes five type records, ten fields and two bodies;
the CoreLib module contributes two metadata type records and no field or body.
The ten fields are the eight observed static fields plus Pair.A/B. No original
BCL method body or native provider/header is introduced.

| Accepted method | Expressions | Statements | Canonical locals | CopyRequired loads | CopyRequired stores | CopyExpressions |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Run, MethodId 1 | 292 | 70 | 45 | 11 | 10 | 1 |
| Pass, MethodId 2 | 89 | 22 | 15 | 3 | 4 | 1 |
| Total | 381 | 92 | 60 | 14 | 14 | 2 |

The canonical local count includes capture locals and differs from the actual
PE's two/one locals. The explicit argument CopyExpression is Run node 92,
source node 84, Pair TypeId 4, origin MethodDef `0x06000002` at IL 80.
The explicit return CopyExpression is Pass node 110, source node 108, the same
Pair TypeId, origin MethodDef `0x06000001` at IL 52. Both are Value-category,
Read-effect nodes. These are static publication counts; no dynamic private-copy
or allocation total follows from them.

The independent Verifier uses the existing value-flow path selected from
actual PE method owner, signature or local storage. It rereads physical
declarations and reconstructs complete method/field keys. It checks exact
signature, layout, type category, CopyRequired bit and by-value CopyType.
`ValueFlowVerifier.cs` then consumes each corresponding public statement in
physical instruction order, checking origin PE/token/offset, constants,
parameter/local ordinal, fresh capture, exact field owner/receiver and call
evaluation order. Physical local slots and capture locals have separate roles;
captures have one writer. Explicit boundary copies have exact occurrence
ownership. Every executable statement, expression and local in these selected
methods has an accounted role, with no remaining physical stack at return.

For this PE the join proves that Run IL 100/101 stores a copy into local 1,
the writes at 107/116 use that local's writable Location, and the reads at
159/169 consume the retained helper-result capture. It does not infer these
relations from a final checksum or merely from a fixture name. InitLocals
initialization and the explicit initobj remain separate matched operations.
The wider finite-forward-flow/finally profile and its exclusions are unchanged;
this input has no EH or branch and supplies no new evidence for those branches.

## 5. Static JavaScript and actual storage separation

The unchanged Babel consumer maps public LoadExpression and StoreExpression
to typed `r.load(location, copyRequired)` and
`r.store(location, value, copyRequired)`, and CopyExpression to
`r.copy(value, exactType)`. It emits actual managed functions from admitted C03.
The fixture module contains two explicit `r.copy` sites for the Pair call
argument and Pair return. Its generated `l10` retains the helper result;
the detached physical local is `l2`. The detached A/B write locations are
rooted in `l2`, whereas ResultA/B are read from the retained `l10` value.
These names identify the observed emitted bytes; they are not required names
for another conforming emitter.

The loaded Runtime uses the previously documented finite value layout and
typed Location registry. `newValue` creates a private opaque carrier, allocating
an ArrayBuffer for a default value or using `source.buffer.slice(0)` for a copy,
then associates a DataView and exact type with that carrier. This provides
actual byte separation, rather than relying on a frozen wrapper around shared
mutable storage.

`load` requires CopyRequired exactly for value-type storage and returns a fresh
copy when required. `store` copies before assigning to the destination. A
Struct store expression also returns an independent RValue copy rather than
the mutable destination's carrier. A value-field location formed from a local
resolves the current parent cell before DataView access. Field reads on a
copied Struct Value are allowed; writing through such a Value is outside the
writable-location rule. These are the existing general profile mechanisms,
with no Pair-specific host branch or expected-value substitution.

The emitted ordinary and compact module token streams were independently
compared after only whitespace, comments, quote spelling and semicolons
directly before closing braces were normalized. Both fixture and CoreLib
modules agree. This review used a passive Python token reader, not another
JavaScript parser or target process. Neither emitted module contains eval or a
Function constructor. The host only installs the selected static modules,
calls the exact admitted root and performs typed field observations.

The six successful rows establish the complete finite copy path. They do not
isolate the necessity of each potentially redundant copy. The Runtime-member
counter records registered members, not private `copy`, `load`, `store`,
location or storage operations. Zero registered Runtime-member entries does
not mean zero private copies or allocations. Neither their dynamic count nor
GC behavior or performance was measured.

## 6. Host algorithm, complete snapshots and actual loaded bytes

The runner takes the exact manifest, accepted canonical, proof, casebook,
retained CLR observation, selected format and fresh output path. It refuses
an existing result or row-stream path. Before installing anything it checks
the profile, canonical/proof/manifest hash join, fixed casebook hash and exact
native-reference identity. It pins proof artifacts, revision PEs, recipe
inputs, package contents, runtime/identity files and both formats' modules.
Each target's distinct input set independently reconstructs to 208 paths.

The root is joined through the complete framed SymbolRefKey, declaring type,
MethodId and Int32/Int32-to-Int32 signature. The runner reconstructs the complete
field identities from public declarations and requires exactly eight public
static own Int32 fields. Pair.A/B are not host observation fields. It requires
the two exact real bodies, Run and Pass, with their whole public method headers.
Names, suffixes or shortened hashes are not used as identity substitutes.

After `beginInstall`, both selected-format modules are installed and the Runtime
commits the installation. One Runtime executes all six casebook rows in order
within a fresh process. For every row, the host:

1. Saves the before execution snapshot and calls the real admitted Run once.
2. Captures the return or escaping exception and saves afterAction.
3. Reads the eight exact fields in ordinal-sorted name order with
   `hostReadStatic(symbol, [], Int32)` and saves afterReads. Complete typed read
   records include field identity, owner, descriptor and value.
4. Compares no root exception, return against definition and CLR, complete
   fields against definition and CLR, the complete native row, and eight reads.
5. Compares afterReads with afterAction for the declared execution projection;
   checks empty contexts at both boundaries; checks the exact Run/Pass call
   deltas, zero registered Runtime-member/native/callback deltas and empty
   interop/foreign-error/EH event deltas. These are 17 owner checks per row.
6. Streams the completed row before writing the final aggregate. After the
   sixth row it saves afterAll and rehashes the pinned input set.

The retained execution projection contains phase, method/context counters,
registered Runtime-member/native/callback counters, managed frames, EH
activations/barriers/handlers/pending transfers/events, active foreign depth,
subscriptions and interop/foreign-error events. It is recorded at beforeAll,
before/afterAction/afterReads for each of six rows, and afterAll: twenty complete
projection snapshots per format. It is not a snapshot of all runtime storage,
object graphs or collector state. Host typed reads have their separate records.

The raw review independently checks cumulative continuity: all execution
counters start empty, each row adds one Run and one Pass and each corresponding
closed context, the next before equals the preceding afterReads, and final
counts are six each. AfterReads equals afterAction exactly in the retained
projection. Thus host reads add no managed body, registered Runtime member,
EH, native or callback execution. All observed contexts are empty. Unlike the
prior input's Boolean-only after-read assertion, both complete snapshots are
available here for external comparison.

Every streamed row equals its final row. The complete ordinary and compact
rows and snapshots agree, and their stdout aggregates agree with the final
observations and stage receipts. Both fresh Node processes exit zero.

| Observed loader domain | Nonbuiltin files | Builtin loads | Resolve edges |
| --- | ---: | ---: | ---: |
| Static consumer | 13 | 5 | 24 |
| Ordinary target | 5 | 6 | 12 |
| Compact target | 5 | 6 | 12 |

Each target loads its runner, runtime, identity module and two selected-format
modules exactly once. All five returned ESM source hashes equal actual disk
bytes. The full resolve rows retain the exact `node:util/types` edge from the
Runtime. The consumer's consumer/identity ESM bytes are similarly joined;
CommonJS null-source records are not treated as returned ESM-byte evidence.
Raw loader rows and the owner's loader readbacks agree without omitted rows.

The independent package walk follows the two fixed Babel roots and declared
dependencies, finding eleven packages and 165 content files. Their actual
content inventory equals the emitted manifest and its aggregate hash. Ordinary,
compact and Runtime recipe fingerprints are independently recalculated. These
facts describe the actually observed process/dependency domain and do not imply
an inventory of every possible operating-system or native-library dependency.

## 7. Exact tools, commands and reproduction

Execution used Linux x64, .NET SDK 11.0.100 and .NET runtime 11.0.0. Both compiler
stdout records identify C# compiler
`5.12.0-1.26529.118 (297acf930fb0f5c07fd4e51d78e521b4ad2e5d1f)`.
They contain the compiler banner and no diagnostic. Node observations report
`v24.22.3`; installed Babel parser/generator roots are 8.1.3 / 8.1.4.
The shared recipe fingerprint remains
`d269287b7f34e6d8a09565ba1afd268de6011211378fe7ef7c74596922b45a8b`.
The ordinary and compact fingerprints are
`00d4e36138ccec0929955328581a88f5abbe1534eabd175fc4b54b0c311ba672`
and `dfcf6a516a1e830f2fa179d5f28c71c86ee3d94067cb8ce1f8fcf8b617c9111d`.
The Babel content aggregate is
`076ef50627d2e790c5ba000bae9dafedb21a9b6474a87d5f52c90831a3f9ca2f`.

The exact historical argv arrays for all nine completed stage commands appear
in Appendix D. Each exits zero. The first driver's qualification stop occurs
after the first two successful commands; the separate continuation owns the
next two. Stage stdout/stderr, timeout and exit records are retained separately.
The three Node processes retain the ordinary three-line experimental-loader
notice. A notice is not a target failure. None of these commands was repeated
to prepare or review this publication.

For path tables, the following aliases have exact historical values:

```text
$BASE     = /workspace/scratch/fb50e887a06b
$RESEARCH = $BASE/research
$INPUT    = $RESEARCH/value-copy-followon-01
$CORE     = $RESEARCH/switch-state-flow-core-01
$DOTNET   = /workspace/scratch/1edf5171db7e/tools/dotnet11
```

| Artifact | Exact path | Bytes | SHA-256 |
| --- | --- | ---: | --- |
| dotnet host | `$DOTNET/dotnet` | 34,184 | `bb015c1dbaec79f69addde16893609baf880ccdc5931db354d40096769010e3e` |
| C# compiler | `$DOTNET/sdk/11.0.100/Roslyn/bincore/csc.dll` | 148,264 | `4fb68e07ab5573fd18c3a167159b230c9b39a7d23411defe2fd4420ff0e31e14` |
| Roslyn C# library | `$DOTNET/sdk/11.0.100/Roslyn/bincore/Microsoft.CodeAnalysis.CSharp.dll` | 19,906,856 | `daba8c0337db5d4a6be3060af94d4b3a4ab06ad8f4bd25ef2d66a6888668ae67` |
| Roslyn common library | `$DOTNET/sdk/11.0.100/Roslyn/bincore/Microsoft.CodeAnalysis.dll` | 8,501,544 | `79f522fa16cc96f2c3b93888874c95c89b9fdc0317c4d9b423e6289a60b0d2ba` |
| Runtime CoreLib | `$DOTNET/shared/Microsoft.NETCore.App/11.0.0/System.Private.CoreLib.dll` | 17,857,832 | `44c059630500c14dff53fea4d8f9fa7b52bc4a2311787ec04d9ec631cfdf1974` |
| System.Runtime reference | `$DOTNET/packs/Microsoft.NETCore.App.Ref/11.0.0/ref/net11.0/System.Runtime.dll` | 943,912 | `4d0bd7f69338e987d460b97733327af1de61f8402c81a447d01cbdbaaa7bc8fc` |
| Existing passive metadata reader | `$RESEARCH/full-stack-retained-read-next-01/metadata-02/StaticMetadata.dll` | 38,400 | `006c4c16f5ad5a211eb6e36b861110398c0d4d173bb9ce6580034a07e093fc0b` |
| Actual native harness | `$INPUT/input-stage-01/reference/NativeReference.dll` | 24,064 | `5e5d3b0bb47ab67af0142c77aee86889a7d78e6aff2c17e1cb4c9fd61c7e23db` |
| Frozen Producer | `$CORE/producer/bin/Release/net11.0/Producer.dll` | 186,880 | `0f39ea11f4396b530d7c5e8f36ffc45c6d3bf08f8dda27abe149fd49ca7cbb55` |
| Frozen Verifier | `$CORE/verifier/bin/Release/net11.0/Verifier.dll` | 243,712 | `36be1136c741b6182e6773c93eaca7ac1f9c244833e623475dede5ca70b14ed8` |
| Frozen Protocol | `$CORE/protocol/bin/Release/net11.0/Korda.Research.CoreRebuild.Protocol.dll` | 79,872 | `0f991c303fce6a8ce954d17cb40ec4f0bb2c537d1a14d795edd9dd56abdbcda9` |
| Contracts | `$BASE/recovery/shared/contracts/bin/Release/net11.0/Korda.JavaScript.Contracts.dll` | 1,350,144 | `7d0009720220cb14860aa0a53a1a05526918bbe2c54676f18d4f6f9602be64bc` |
| Frozen consumer | `$CORE/consumer.mjs` | 75,526 | `f440602a55c29cef40935a20071e5b0e31ddbd6a7a84bfb5d523c9bd32a07504` |
| Frozen Runtime template | `$CORE/runtime-template.mjs` | 56,970 | `d91be1a98a78ad2b8fe805554efa8cfc3b2c46785b00ad07e9dc98b4ef20fa5d` |
| Frozen identity module | `$CORE/protocol/identity.mjs` | 784 | `3ca0308f3ebce2b999129d1f2911e9bfc0f5f6461096ba5a78ac14c8a2bfbe04` |
| Frozen package lock | `$CORE/package-lock.json` | 5,054 | `ce1e82bc2d4fcf70afd2dca8e3b8f7543a634222ebf66257100c35e262f2c932` |
| Node executable | `/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node` | 126,951,512 | `acbe4b8d9153b841ed0697cbfc4f93e767386620edb745ab9358306c0a6f31aa` |
| Capture loader | `$RESEARCH/native-callable-affected-01/execution/capture-loader.mjs` | 1,321 | `c9b6c75a6d669e53a30886b3f636874f6c1cd5b64d5184ceb28998bf70091d05` |


A clean reproduction must first recover the same frozen core or reconstruct
the already published core algorithm under new source/binary identities. A
reconstruction is new evidence and does not inherit these hashes or earlier
regression results. The existing build source/reference closure and finite
algorithm are in [the previous core record](switch-state-flow-round4.md#7-actual-commands-toolchain-and-publication-identity).
No core build occurs in this increment.

For this ordinary input, reproduce the following concrete sequence in fresh
output directories, preserving failures and source definitions:

1. Write the exact four input fences from Appendices A–C. Before compiling,
   freeze their hashes, compiler/host identities and sorted reference closure.
   Compile the fixture once with the exact fixture response-file recipe below.
2. Read physical metadata without loading/executing the fixture; verify the
   actual MVID, full IL, two/one local signatures, exact Pair fields and ordinary
   method signatures. Qualify the actual retained-stack result shape described
   in section 3. Keep the historical three-local assumption stop as history;
   do not change expected semantic rows to satisfy a compiler shape.
3. Compile the ordinary reflection harness once with the reference response
   recipe and net11.0 runtime configuration below, then invoke it once with
   the original fixture path, frozen casebook and fresh observation path.
   Independently compare complete raw rows and physical identities.
4. Import only the fixed PE and exact Run signature with Builds empty and the
   current profile. Independently verify Producer output, require accepted
   C03 byte equality and proof input/canonical/Verifier joins, and inspect every
   proof artifact and revision PE. Review actual physical C03 projection before
   treating admission as established.
5. Consume only those exact accepted bytes and proof. Seal all seven emitted
   publication files before target execution. Execute one ordinary and one
   compact fresh process, each preserving the six-row order and the observation
   algorithm in section 6, with raw loader source and resolve logging enabled.
6. Independently inspect complete rows, twenty snapshots per format, typed
   reads, stdout/stderr/receipts, token streams, loaded bytes, full dependency
   inventory and final pins. Keep workload counts distinct from passive-review
   checks and preserve any partial observation or preparation error.

The actual two `.rsp` files each enumerate the same 176 absolute `-r:` paths,
sorted lexically, consisting of every `*.dll` directly in
`$DOTNET/packs/Microsoft.NETCore.App.Ref/11.0.0/ref/net11.0`. Their full bytes
are pinned in section 9. Their common ordered options are:

```text
-nostdlib+
-target:library                    # fixture; replace with -target:exe for harness
-langversion:preview
-nullable:enable
-deterministic+
-optimize+
-warnaserror+
-out:<exact output DLL path>
```

The comments and placeholders above explain the recipe and are not response
file bytes. For the fixture, append the 176 `-r:` lines and the exact
ValueCopyFixture.cs path, each followed by LF. For the harness, append
`-main:ValueCopyNativeReference.NativeReference` after `-out:`, then those same
reference lines and the exact NativeReference.cs path. `-noconfig` is a separate
compiler argv entry. The ordered reference-file inventory
has 176 files and aggregate SHA-256 `0bbf6f87d13ba68cf04c3751d6597253c53ba1e0920fc1aff61a29cc70e5b32f`, using the UTF-8 domain
`value-copy-followon-01/reference-files/1\n`, then one
`<absolute-path>\t<sha256>\t<byte-count>\n` record per sorted path.
This is a passive publication digest over the actual compiler response closure;
it is not another compilation or package-install result.

The actual harness runtime configuration is:

```json
{
  "runtimeOptions": {
    "tfm": "net11.0",
    "framework": {
      "name": "Microsoft.NETCore.App",
      "version": "11.0.0"
    }
  }
}
```


The drivers set DOTNET_ROOT to the fixed SDK directory and set
DOTNET_CLI_TELEMETRY_OPTOUT=1 and DOTNET_SKIP_FIRST_TIME_EXPERIENCE=1.
For each Node stage, KORDA_CORE_LOAD_LOG is the absolute
`$INPUT/generated-stage-01/normal-execution-01/<stage>/loaded.jsonl` path,
where stage is `01-consumer`, `ordinary` or `compact`. The capture loader
appends resolve records to that path plus `.resolve.jsonl`. Node uses the
fixed capture-loader path in Appendix D. No stage accepts caller-supplied alternate
C03 or runs a malformed control. Existing evidence directories are immutable;
the scripts refuse replacing completed observations. Relocating paths or
rebuilding tools produces a new invocation/publication identity that must be
reported separately.

## 8. Independent review authority and preserved corrections

| Review domain | Passed checks / read assets | Report SHA-256 |
| --- | ---: | --- |
| Actual same-PE native result | 3,601 / 464 | `3fcb8cecea05a30ed4fab1879d4aaa53df860c02bab4b42ec505e4a58c524e1f` |
| Actual positive admission and complete physical/C03 join | 5,997 / 700 | `780f980e555c0e1337966c572d752b28c471de2f86856b905f4da0e59871a189` |
| First ordinary and compact generated results | 4,739 / 902 | `ae9162d1301a353675300c6726f570bedf04b9e95516db721b2fd197459b277a` |

The native reviewer is independent of the fixture, harness, casebook and native
driver/execution. That reviewer authored the frozen Verifier, which was not
called in the native stage and receives no independent implementation credit
from that review. The actual-admission and generated-result reviewer did not
author the fixture, core Producer/Verifier/consumer/Runtime or drivers. It
authored only those two passive reviews, with the preceding native/source
reviews reused by exact identities. All reviewer workload/parser invocations
in these new passive reviews are zero. None of the check counts is added to
executed semantic cases.

The separate generated-driver source review, final version three, is
`7a4a72c3659fbbc4ab00e0ea527c6d01f93153dff69b426d16f015a1c9e2b760`.
Its reviewer is independent of the new drivers/runner but authored core
Producer/Protocol and contributed earlier Runtime work; it certifies the
reviewed source workflow, not that reviewer's own core implementation.

The source review found one concrete version-two binding gap: the generated
driver required a passed admission review but did not require its assets to
contain the actual accepted canonical, proof and current Verifier or rehash
that entire asset closure. Version three adds those checks and seals the
native, admission and source-review reports themselves. The original file and
exact patch are retained. This correction precedes Producer, Verifier, consumer
or generated execution; no false admission was executed to demonstrate it.

The physical source review that qualified the original two-local PE is
`cd4561612b4f3b3d25fd8d26753f8be426bdfeb89029845775882df67bcd8583`.
It does not replace the later actual native/admission/generated reviews. The
owner's original RESULT.json remains a native-only historical checkpoint
whose text says raw review was pending. Current state is joined to the later
reports above; that stale wording is not a reason to replay a completed stage
or silently rewrite historical evidence.

Passive-reader preparation mistakes are preserved with their original scripts
and traces: the source-review reader initially conflated historical logical
and preserved-copy real paths; the admission reader omitted the reused PE
class's `sha` helper alias; the generated reader expected four lines for an
actual three-line Node loader notice. The owner also retained its separate
public-inventory reader correction. These are reader/preparation corrections,
not compiler, admission or target failures. None changes the fixture,
casebook, core or completed observations.

The sealed sets retain their different meanings: 430 original input pins,
448 native-continuation pins, 686 positive-import/admission pins, 869 generated
stage input pins and seven separately sealed emitted publication files.
All are unchanged across their respective actual stages. The 208 target-input
paths per format and independent-review asset totals are different closures,
not rival totals for the same inventory.

## 9. Publication identities, size and remaining work

| Artifact | Exact path | Bytes | SHA-256 |
| --- | --- | ---: | --- |
| ValueCopyFixture.cs | `$INPUT/ValueCopyFixture.cs` | 1,389 | `64cb0d5eb6d1a023ebce6a8603c57bafa111c1f83661f066176e09eb476d6c47` |
| NativeReference.cs | `$INPUT/NativeReference.cs` | 5,364 | `2a0761630165752c8a160cc6d0ef88b10993e3edd68c043b93052d6c39844cba` |
| cases.json | `$INPUT/cases.json` | 2,259 | `39f62911a1c479d91c5c1b7c08453c407dcd67192f9a46725df0d3ff438c189a` |
| execute-native.py | `$INPUT/execute-native.py` | 13,152 | `07b72fd33edef3712649e1480f33f8d25b8a5cd0cc4ed9f099916b8aea9e17e0` |
| continue-native-same-pe.py | `$INPUT/continue-native-same-pe.py` | 10,192 | `27015dfb36f472e0893b6d7b1932b1cbf7a4f8119f1b3ac121bd9063c33f3de9` |
| input-stage-01/fixture.rsp | `$INPUT/input-stage-01/fixture.rsp` | 23,453 | `c3b063ed2c926c2eec0ca46166ea05b2f5bb5468842c92a7d7a1e20f26c0c515` |
| input-stage-01/reference.rsp | `$INPUT/input-stage-01/reference.rsp` | 23,495 | `de06609c9de2aa9526fde8968103b2e92699805654823e1d8a4ef92bff1cb38e` |
| input-stage-01/fixed-pe/ValueCopyFixture.dll | `$INPUT/input-stage-01/fixed-pe/ValueCopyFixture.dll` | 3,584 | `aba41bb9252e4470d553d85bb7693bcd4b05aae5d6714cefee07334f1ff19afb` |
| input-stage-01/metadata/metadata.json | `$INPUT/input-stage-01/metadata/metadata.json` | 26,605 | `bdd0da3eacdc506cfc2daa423169e5a13149ac7c113943d1100e0fa9edc531ea` |
| input-stage-01/execution.json | `$INPUT/input-stage-01/execution.json` | 4,939 | `84103a44ffe6a0b6b8e87bdaf96bb5ab923cfd5314c061577488673aefbd8568` |
| input-stage-01/physical-gate.json | `$INPUT/input-stage-01/physical-gate.json` | 24,914 | `5e888f38bfbd9a5b88cdc957b6131a18da0d9cbc5989a15675237c9ef1811f32` |
| native-continuation-01/execution.json | `$INPUT/native-continuation-01/execution.json` | 5,409 | `9eaa10399ae855d13e8f297c67a1dfaaef11aba00ec6256a62235bda61543e23` |
| native-continuation-01/physical-gate.json | `$INPUT/native-continuation-01/physical-gate.json` | 2,987 | `21ba53409e742092252a6f369f443b3d2bbc2145c0ee97ffa7af81206e81435a` |
| input-stage-01/native/observed.json | `$INPUT/input-stage-01/native/observed.json` | 7,879 | `f65de19d4c80a35e7e5949bccbc9c55ff96b23a496a6db9131c74af07ec0923b` |
| RESULT.json | `$INPUT/RESULT.json` | 19,951 | `1a0ac0ae9d193fc50d99e0df41fc06f111fddf9b0baead774fe25a9de07b2fff` |
| generated-stage-01/request.json | `$INPUT/generated-stage-01/request.json` | 606 | `44e635e95b1514e4f8a12e9b84e8a3d8f724a399fbee094ebc1c05f99ea223d8` |
| generated-stage-01/execute-positive.py | `$INPUT/generated-stage-01/execute-positive.py` | 8,488 | `ad7d722dfab2ed332d61ed08d607b6d6aae3ba952445ea01a54720d39fcb8c5c` |
| generated-stage-01/execute-generated.py | `$INPUT/generated-stage-01/execute-generated.py` | 15,834 | `4388853423919474877143fc996c64aafa1445530e4245cc7dac52daf4a7dc9f` |
| generated-stage-01/run-generated.mjs | `$INPUT/generated-stage-01/run-generated.mjs` | 15,883 | `97175f91875cc5355c5f02ca03e4c9a78260e70389ae15ce7dd41771238f17d1` |
| generated-stage-01/positive-execution.json | `$INPUT/generated-stage-01/positive-execution.json` | 4,653 | `7a1d0a25a3ca8c1664275e332ba039d4e8a7ae118b32e52e573582db446aa54d` |
| generated-stage-01/positive-publication-inventory-01.json | `$INPUT/generated-stage-01/positive-publication-inventory-01.json` | 4,791 | `3ea12e8f877c73db6c9928fd2e3e7c0c137c7ed2d3a10e17b28386e8193d2650` |
| generated-stage-01/target-preparation.json | `$INPUT/generated-stage-01/target-preparation.json` | 270,004 | `85cdd5d2e36878ed2731ac842264761672ef0e449041ad817a2e5f04cf080432` |
| generated-stage-01/verified-01/canonical.c03.json | `$INPUT/generated-stage-01/verified-01/canonical.c03.json` | 4,351,299 | `aaf80ee822788affc91af73c8f2e5d7be27499b63d9f35806a847c81efe5d282` |
| generated-stage-01/verified-01/proof.json | `$INPUT/generated-stage-01/verified-01/proof.json` | 7,471 | `c01420a24d24d555fa8f5e3134560b52fa4130dcfaccc1d78f10453f9ed53c95` |
| generated-stage-01/normal-execution-01/execution.json | `$INPUT/generated-stage-01/normal-execution-01/execution.json` | 14,725 | `04091664a1e04f51b60f5be97b841b879de55f8fa338cac1afb948daa95744f2` |
| generated-stage-01/normal-execution-01/ordinary.json | `$INPUT/generated-stage-01/normal-execution-01/ordinary.json` | 27,632,008 | `8eb217ec37dd7fc72cdaf085e05e4a061188132409466d0922133ddd62a0904f` |
| generated-stage-01/normal-execution-01/compact.json | `$INPUT/generated-stage-01/normal-execution-01/compact.json` | 27,632,007 | `a3beea73a5ad10e1b4afe7eab267e548719e2290b2dd401e9d58832b0125d397` |
| generated-stage-01/normal-execution-01/ordinary.json.rows.jsonl | `$INPUT/generated-stage-01/normal-execution-01/ordinary.json.rows.jsonl` | 26,224,966 | `a3b6cb07b21765a4e759ba34487ab008aab084ff020498caae6cfec71b4af950` |
| generated-stage-01/normal-execution-01/compact.json.rows.jsonl | `$INPUT/generated-stage-01/normal-execution-01/compact.json.rows.jsonl` | 26,224,966 | `a3b6cb07b21765a4e759ba34487ab008aab084ff020498caae6cfec71b4af950` |
| Emitted identity.mjs | `$INPUT/generated-stage-01/normal-execution-01/javascript/identity.mjs` | 784 | `3ca0308f3ebce2b999129d1f2911e9bfc0f5f6461096ba5a78ac14c8a2bfbe04` |
| Emitted manifest.json | `$INPUT/generated-stage-01/normal-execution-01/javascript/manifest.json` | 767,864 | `2f644f882a65fd85aa0daedf197916b10400fbd3fe425fed893a8267867d5315` |
| Emitted module-000-aab6288f3e03.compact.mjs | `$INPUT/generated-stage-01/normal-execution-01/javascript/module-000-aab6288f3e03.compact.mjs` | 1,172,056 | `db2255fdd54b028ee4ab718b036fc31e68ad3fb0ffb3e4f8dd8a024755a9e07f` |
| Emitted module-000-aab6288f3e03.mjs | `$INPUT/generated-stage-01/normal-execution-01/javascript/module-000-aab6288f3e03.mjs` | 1,183,988 | `50fbc5d2ececb89beab253eec236f702f2e091bb4bafc4bc28848de5a8fecfc3` |
| Emitted module-001-af60fcc0d9b4.compact.mjs | `$INPUT/generated-stage-01/normal-execution-01/javascript/module-001-af60fcc0d9b4.compact.mjs` | 5,426 | `c9ead5808f24ce67464321c4f6fd8003310bb15749d3f917515b77c6c59bd8eb` |
| Emitted module-001-af60fcc0d9b4.mjs | `$INPUT/generated-stage-01/normal-execution-01/javascript/module-001-af60fcc0d9b4.mjs` | 5,714 | `a50cb317dbf33527a9a48b692bc436a95f668cef24d6f535e0918f0eb04f4296` |
| Emitted runtime.mjs | `$INPUT/generated-stage-01/normal-execution-01/javascript/runtime.mjs` | 63,113 | `e8ac7d7c6ece5dbe914f19f7e87a4f59c618577f59db5853d24fbbfa0051548e` |
| value-copy-native-continuation-01 review | `$RESEARCH/reviews/value-copy-native-continuation-01/review.json` | 555,183 | `cd4561612b4f3b3d25fd8d26753f8be426bdfeb89029845775882df67bcd8583` |
| value-copy-input-native-01 review | `$RESEARCH/reviews/value-copy-input-native-01/review.json` | 1,058,744 | `3fcb8cecea05a30ed4fab1879d4aaa53df860c02bab4b42ec505e4a58c524e1f` |
| value-copy-generated-driver-source-01 review | `$RESEARCH/reviews/value-copy-generated-driver-source-01/review.json` | 45,122 | `7a4a72c3659fbbc4ab00e0ea527c6d01f93153dff69b426d16f015a1c9e2b760` |
| value-copy-admission-resume-01 review | `$RESEARCH/reviews/value-copy-admission-resume-01/review.json` | 1,215,015 | `780f980e555c0e1337966c572d752b28c471de2f86856b905f4da0e59871a189` |
| value-copy-generated-resume-01 review | `$RESEARCH/reviews/value-copy-generated-resume-01/review.json` | 1,219,688 | `ae9162d1301a353675300c6726f570bedf04b9e95516db721b2fd197459b277a` |
| Frozen core source: producer/Body.cs | `$CORE/producer/Body.cs` | 40,826 | `0139e50349e773375a98c0ff4709e97080c33248d9587b2f7e8bf604f542f97f` |
| Frozen core source: producer/Importer.cs | `$CORE/producer/Importer.cs` | 26,802 | `4f0a21c172b5c866d2c44d3e1eaef2ac60ac51a2fa5c6b34565ac6f5bf16347e` |
| Frozen core source: producer/ValueTypes.cs | `$CORE/producer/ValueTypes.cs` | 4,698 | `18ce67a030d29baf7a9f2f52ec5cd91c79f5f78bb5579d71f366370b1659f718` |
| Frozen core source: verifier/ValueFlowVerifier.cs | `$CORE/verifier/ValueFlowVerifier.cs` | 38,004 | `83628419a45303712e80953352c223e2dec2828b958ea808ec14af094985e7ff` |
| Frozen core source: verifier/ValueVerifier.cs | `$CORE/verifier/ValueVerifier.cs` | 17,023 | `e185b4109a312951b66656a4cc509323f2238defb1bf7ca5de6142db1e8bee73` |
| Frozen core source: verifier/BodyVerifier.cs | `$CORE/verifier/BodyVerifier.cs` | 28,120 | `b44dfe5f719ecaac5d73c18ffb946e8f5e0f339bf1a73b4e9dfc716839cafc72` |


The accepted C03 is 4,351,299 bytes. The fixture's ordinary module is
1,183,988 bytes and its compact module is 1,172,056 bytes; CoreLib's metadata
module adds 5,714 / 5,426 bytes. Manifest size is 767,864 bytes, and the emitted
Runtime is 63,113 bytes. The approximately 4.35 MB C03 and 1.18 MB ordinary
fixture module are current serialized-publication sizes, not an optimization
or runtime performance result. Complete framed identifiers and repeated
public metadata make these research artifacts large. No allocation, peak
resident memory, startup latency or steady-state throughput was measured.

Each raw generated result is about 27.6 MB because it preserves complete
framed identities, typed records and repeated snapshots: ordinary has
27,632,008 bytes and compact has 27,632,007 bytes. Those disk sizes are not
runtime-memory measurements either. Reducing repeated serialization or
instrumenting private copy costs would be separate work with new evidence.

This increment leaves the finite profile unchanged: wider/nested/empty/readonly
Struct layouts, generics, boxing, arbitrary byrefs, async builder/awaiter
continuation and original C10 transport/read/cleanup remain separate work.
The retained native C10 evidence is not generated acceptance. The four
previously screened malformed ideas remain stopped; no candidate or control
Verifier invocation is credited here. The separately paused generic lane is
not resumed. There are no old regression reruns, new BCL entries or product
builds.

Public Contracts, the 529-key/524-row BCL union, ordinary buffered-client policy,
75 planned-candidate tasks and dependency counts 74/438/506/20 retain their
previous meanings. Research compiler code, binaries, temporary scripts and raw
logs remain outside the Design repository; the complete input fences, algorithms,
commands and evidence identities here are the formal reproducible record.

## Appendix A. Complete actual fixture source

`ValueCopyFixture.cs`, SHA-256
`64cb0d5eb6d1a023ebce6a8603c57bafa111c1f83661f066176e09eb476d6c47`:

```csharp
namespace ValueCopyFollowon01;

public struct Pair
{
    public int A;
    public int B;
}

public static class ValueCopyFixture
{
    public static int OriginalA;
    public static int OriginalB;
    public static int ResultA;
    public static int ResultB;
    public static int DetachedA;
    public static int DetachedB;
    public static int PassCalls;
    public static int Trace;

    private static Pair Pass(Pair input, int replacement)
    {
        PassCalls++;
        Trace = Trace * 10 + 2;
        Pair local = input;
        local.A = replacement;
        local.B = replacement ^ 0x55aa55aa;
        return local;
    }

    public static int Run(int original, int replacement)
    {
        OriginalA = OriginalB = ResultA = ResultB = 0;
        DetachedA = DetachedB = PassCalls = Trace = 0;
        Pair first = default;
        first.A = original;
        first.B = 7;
        Trace = 1;
        Pair result = Pass(first, replacement);
        Trace = Trace * 10 + 3;
        Pair detached = result;
        detached.A = original ^ replacement;
        detached.B = 9;
        Trace = Trace * 10 + 4;
        OriginalA = first.A;
        OriginalB = first.B;
        ResultA = result.A;
        ResultB = result.B;
        DetachedA = detached.A;
        DetachedB = detached.B;
        return OriginalA ^ OriginalB ^ ResultA ^ ResultB ^ DetachedA ^ DetachedB;
    }
}
```


## Appendix B. Complete ordinary CLR reference harness

`NativeReference.cs`, SHA-256
`2a0761630165752c8a160cc6d0ef88b10993e3edd68c043b93052d6c39844cba`:

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Reflection;
using System.Security.Cryptography;
using System.Text.Json;

namespace ValueCopyNativeReference;

// Ordinary same-PE CLR reference; it observes its own eight static scalar fields.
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
        Type type = assembly.GetType("ValueCopyFollowon01.ValueCopyFixture", true)!;
        MethodInfo run = type.GetMethod("Run", BindingFlags.Public | BindingFlags.Static, null, new[] { typeof(int), typeof(int) }, null)!;
        if (run.ReturnType != typeof(int)) throw new InvalidOperationException("Unexpected root signature");
        FieldInfo[] fields = type.GetFields(BindingFlags.Public | BindingFlags.Static | BindingFlags.DeclaredOnly).OrderBy(x => x.Name, StringComparer.Ordinal).ToArray();
        string[] names = { "OriginalA", "OriginalB", "ResultA", "ResultB", "DetachedA", "DetachedB", "PassCalls", "Trace" };
        if (fields.Length != 8 || fields.Any(f => f.FieldType != typeof(int)) || !fields.Select(x => x.Name).SequenceEqual(names.OrderBy(x => x, StringComparer.Ordinal)))
            throw new InvalidOperationException("Expected exact eight Int32 own fields");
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
            int original = entry.GetProperty("Original").GetInt32(), replacement = entry.GetProperty("Replacement").GetInt32();
            int? returned = null;
            Exception? escaped = null;
            rootCalls++;
            try { returned = (int)run.Invoke(null, new object[] { original, replacement })!; }
            catch (TargetInvocationException error) { escaped = error.InnerException ?? error; }
            var scalars = new Dictionary<string, int>(StringComparer.Ordinal);
            foreach (FieldInfo field in fields)
            {
                scalars.Add(field.Name, (int)field.GetValue(null)!);
                reads++;
            }
            Check(id + "/no escaped root exception", escaped is null);
            Check(id + "/return", returned == entry.GetProperty("Return").GetInt32());
            foreach (JsonProperty property in entry.GetProperty("Fields").EnumerateObject())
                Check(id + "/" + property.Name, scalars.TryGetValue(property.Name, out int actual) && actual == property.Value.GetInt32());
            rows.Add(new { Id = id, Original = original, Replacement = replacement, Return = returned, Fields = scalars,
                EscapedRootException = escaped is null ? null : new { Type = escaped.GetType().FullName, escaped.Message },
                OwnFieldReads = fields.Length });
        }
        var report = new
        {
            Identity = "value-copy-followon-01/same-fixed-pe-clr-reference/1",
            Passed = failed == 0, Checks = checks.Count, FailedChecks = failed, Rows = rows, CheckDetails = checks,
            ActualReferenceProcesses = 1, ActualRootCalls = rootCalls, HostOwnFieldReads = reads,
            Fixture = new { Path = pe, Sha256 = Hash(pe), Mvid = assembly.ManifestModule.ModuleVersionId.ToString(),
                RootToken = "0x" + run.MetadataToken.ToString("x8"), RootIlSha256 = Convert.ToHexString(SHA256.HashData(run.GetMethodBody()!.GetILAsByteArray()!)).ToLowerInvariant() },
            Cases = new { Path = casesPath, Sha256 = Hash(casesPath) },
            Runtime = new { Environment.Version, CoreLib = typeof(object).Assembly.Location, CoreLibSha256 = Hash(typeof(object).Assembly.Location) },
            GeneratedTargets = 0, ProducerInvocations = 0, VerifierInvocations = 0,
            Boundary = "Actual ordinary CLR roots on one fixed PE; eight own-field reads per root. Internal Pass counts are explicit fixture fields, not runtime body-entry instrumentation. No generated, async, BCL or GC acceptance."
        };
        File.WriteAllText(output, JsonSerializer.Serialize(report, new JsonSerializerOptions { WriteIndented = true }) + "\n");
        Console.WriteLine(JsonSerializer.Serialize(new { report.Passed, report.Checks, report.ActualRootCalls, report.HostOwnFieldReads, FixtureSha256 = Hash(pe) }));
        return failed == 0 ? 0 : 1;
    }
}
```


## Appendix C. Complete frozen cases and import request

The casebook's Boundary field records its precompilation state and remains
unchanged after execution. `cases.json`, SHA-256
`39f62911a1c479d91c5c1b7c08453c407dcd67192f9a46725df0d3ff438c189a`:

```json
{
  "Identity": "value-copy-followon-01/precompiled-six-definitions/1",
  "Cases": [
    {
      "Id": "VC00",
      "Original": 0,
      "Replacement": 5,
      "Return": 1437226401,
      "Fields": {
        "OriginalA": 0,
        "OriginalB": 7,
        "ResultA": 5,
        "ResultB": 1437226415,
        "DetachedA": 5,
        "DetachedB": 9,
        "PassCalls": 1,
        "Trace": 1234
      }
    },
    {
      "Id": "VC01",
      "Original": -7,
      "Replacement": 12,
      "Return": 1437226408,
      "Fields": {
        "OriginalA": -7,
        "OriginalB": 7,
        "ResultA": 12,
        "ResultB": 1437226406,
        "DetachedA": -11,
        "DetachedB": 9,
        "PassCalls": 1,
        "Trace": 1234
      }
    },
    {
      "Id": "VC02",
      "Original": 2147483647,
      "Replacement": -2147483648,
      "Return": -710257244,
      "Fields": {
        "OriginalA": 2147483647,
        "OriginalB": 7,
        "ResultA": -2147483648,
        "ResultB": -710257238,
        "DetachedA": -1,
        "DetachedB": 9,
        "PassCalls": 1,
        "Trace": 1234
      }
    },
    {
      "Id": "VC03",
      "Original": 42,
      "Replacement": 42,
      "Return": 1437226382,
      "Fields": {
        "OriginalA": 42,
        "OriginalB": 7,
        "ResultA": 42,
        "ResultB": 1437226368,
        "DetachedA": 0,
        "DetachedB": 9,
        "PassCalls": 1,
        "Trace": 1234
      }
    },
    {
      "Id": "VC04",
      "Original": 1,
      "Replacement": -1,
      "Return": -1437226405,
      "Fields": {
        "OriginalA": 1,
        "OriginalB": 7,
        "ResultA": -1,
        "ResultB": -1437226411,
        "DetachedA": -2,
        "DetachedB": 9,
        "PassCalls": 1,
        "Trace": 1234
      }
    },
    {
      "Id": "VC05",
      "Original": -2147483648,
      "Replacement": 2147483647,
      "Return": 710257243,
      "Fields": {
        "OriginalA": -2147483648,
        "OriginalB": 7,
        "ResultA": 2147483647,
        "ResultB": 710257237,
        "DetachedA": -1,
        "DetachedB": 9,
        "PassCalls": 1,
        "Trace": 1234
      }
    }
  ],
  "Boundary": "Expected ordinary C# behavior defined before compilation; no native or generated observations yet."
}
```


The actual `generated-stage-01/request.json`, SHA-256
`44e635e95b1514e4f8a12e9b84e8a3d8f724a399fbee094ebc1c05f99ea223d8`:

```json
{
  "Profile": "switch-state-flow-01-values",
  "Scope": "value-copy-followon-01",
  "Builds": [],
  "Assemblies": [
    "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/input-stage-01/fixed-pe/ValueCopyFixture.dll"
  ],
  "Roots": [
    {
      "Name": "Run",
      "Assembly": "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/input-stage-01/fixed-pe/ValueCopyFixture.dll",
      "Type": "ValueCopyFollowon01.ValueCopyFixture",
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


## Appendix D. Actual command argument vectors

These are the actual nine historical stage argv arrays, read from the retained
execution receipts. They are a record of completed invocations, not instructions
to overwrite the existing outputs or replay a completed gate. There are no core
build or affected-old-suite commands in this increment.

```json
{
  "actualStages": [
    {
      "stage": "initial-input-before-stop",
      "name": "01-compile-fixture",
      "argv": [
        "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
        "/workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll",
        "-noconfig",
        "@/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/input-stage-01/fixture.rsp"
      ],
      "exitCode": 0,
      "timedOut": false
    },
    {
      "stage": "initial-input-before-stop",
      "name": "02-read-physical-pe",
      "argv": [
        "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
        "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/metadata-02/StaticMetadata.dll",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/input-stage-01/fixed-pe/ValueCopyFixture.dll",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/input-stage-01/metadata/metadata.json"
      ],
      "exitCode": 0,
      "timedOut": false
    },
    {
      "stage": "same-pe-native-continuation",
      "name": "01-compile-reference-harness",
      "argv": [
        "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
        "/workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll",
        "-noconfig",
        "@/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/input-stage-01/reference.rsp"
      ],
      "exitCode": 0,
      "timedOut": false
    },
    {
      "stage": "same-pe-native-continuation",
      "name": "02-run-same-pe-clr",
      "argv": [
        "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/input-stage-01/reference/NativeReference.dll",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/input-stage-01/fixed-pe/ValueCopyFixture.dll",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/cases.json",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/input-stage-01/native/observed.json"
      ],
      "exitCode": 0,
      "timedOut": false
    },
    {
      "stage": "positive-import-admission",
      "name": "01-producer",
      "argv": [
        "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-core-01/producer/bin/Release/net11.0/Producer.dll",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/generated-stage-01/request.json",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/generated-stage-01/import-01"
      ],
      "exitCode": 0,
      "timedOut": false
    },
    {
      "stage": "positive-import-admission",
      "name": "02-verifier",
      "argv": [
        "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-core-01/verifier/bin/Release/net11.0/Verifier.dll",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/generated-stage-01/import-01/canonical.json",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/generated-stage-01/verified-01"
      ],
      "exitCode": 0,
      "timedOut": false
    },
    {
      "stage": "static-consumer-and-targets",
      "name": "01-consumer",
      "argv": [
        "/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node",
        "--experimental-loader",
        "/workspace/scratch/fb50e887a06b/research/native-callable-affected-01/execution/capture-loader.mjs",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-core-01/consumer.mjs",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/generated-stage-01/verified-01/canonical.c03.json",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/generated-stage-01/normal-execution-01/javascript",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/generated-stage-01/verified-01/proof.json"
      ],
      "exitCode": 0,
      "timedOut": false
    },
    {
      "stage": "static-consumer-and-targets",
      "name": "ordinary",
      "argv": [
        "/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node",
        "--experimental-loader",
        "/workspace/scratch/fb50e887a06b/research/native-callable-affected-01/execution/capture-loader.mjs",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/generated-stage-01/run-generated.mjs",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/generated-stage-01/normal-execution-01/javascript/manifest.json",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/generated-stage-01/verified-01/canonical.c03.json",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/generated-stage-01/verified-01/proof.json",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/cases.json",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/input-stage-01/native/observed.json",
        "ordinary",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/generated-stage-01/normal-execution-01/ordinary.json"
      ],
      "exitCode": 0,
      "timedOut": false
    },
    {
      "stage": "static-consumer-and-targets",
      "name": "compact",
      "argv": [
        "/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node",
        "--experimental-loader",
        "/workspace/scratch/fb50e887a06b/research/native-callable-affected-01/execution/capture-loader.mjs",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/generated-stage-01/run-generated.mjs",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/generated-stage-01/normal-execution-01/javascript/manifest.json",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/generated-stage-01/verified-01/canonical.c03.json",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/generated-stage-01/verified-01/proof.json",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/cases.json",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/input-stage-01/native/observed.json",
        "compact",
        "/workspace/scratch/fb50e887a06b/research/value-copy-followon-01/generated-stage-01/normal-execution-01/compact.json"
      ],
      "exitCode": 0,
      "timedOut": false
    }
  ],
  "actualStageCount": 9,
  "coreBuilds": 0,
  "previousSuiteReruns": 0,
  "boundary": "Historical actual stage commands; passive article assembly launches none."
}
```
