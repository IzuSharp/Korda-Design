# C10 pending cleanup, exception replacement and retained-scope retry

## 1. Actual outcome and scope

Three new native definitions, PC01–PC03, exercise both existing cleanup await
sites in the same fixed C10 client PE. An explicitly authored C10 wrapper makes
the body-enumerator cleanup and the response cleanup each return an incomplete
ValueTask. Each actual awaiter observes Pending and registers its continuation
while the C10 root remains unfinished. The harness then releases the two layers
in order, with success or a pre-created exception selected by the sealed case.
Every case subsequently completes a successful HTTP retry under its original
retained JSON scope.

| Definition | Inner cleanup after suspension | Outer cleanup after suspension | First root | Same-scope retry |
| --- | --- | --- | --- | --- |
| PC01 | Success | Success | Canceled; exact retained underlying-read exception and original caller token | Distinct DTO, `Value=203, Id=7, Tail=5` |
| PC02 | Pre-created inner IOException | Success | Faulted; that exact inner exception replaces cancellation | Distinct DTO, `203/7/5` |
| PC03 | Pre-created inner IOException | Distinct pre-created outer IOException | Faulted; that exact outer exception replaces the inner error | Distinct DTO, `203/7/5` |

This is a native reference for composed suspended cleanup. The original
HttpClient-backed owners completed synchronously in every observation. The
incomplete ValueTasks and selected cleanup errors belong to the authored
wrappers; they are not newly discovered HttpClient disposal behavior.

| Actual stage or observation | Count |
| --- | ---: |
| Python preparation-driver invocations | 2 |
| Preparation-only failure before the input seal | 1 |
| New native harness compilations | 1 |
| Fresh native processes | 3 |
| Calls through the unchanged C10 client PE | 6 |
| Actual loopback HTTP requests | 6 |
| First-operation cleanup ValueTasks observed pending by actual callers | 6 |
| Successful same-scope retries | 3 |
| Recorded checkpoints | 15 |
| Native author checks / passive author comparisons | 114 / 1,728 |
| Fixed-client recompilations / source-generator runs | 0 / 0 |
| Metadata executable builds / invocations | 0 / 0 |
| Korda Producer / Verifier / consumer / generated targets | 0 / 0 / 0 / 0 |
| New BCL-member credit | 0 |

The three definitions add no implementation task or public contract. The old
52/41 campaign and previously accepted synchronous research targets were not
replayed. Native execution does not supply a generated C03 admission, JavaScript
async implementation, browser transport, or product acceptance.

## 2. Exact reuse from the preceding HTTP reference

[The eighteenth increment](https://github.com/IzuSharp/Korda-Design/blob/cdb49b7b4f3d64d1865b65079ca787b9f7ec814b/docs/korda-react/full-stack-retained-http-read-round4.md)
preserves the DTO, retained converter, actual C10 caller, byte-window bridge and
original HTTP adapter. Its article SHA-256 is
`e9e278df5a511e6234ee9d5d457c1b8ec0e8b050d5ff7105f781ca8659dc0b5f`.
The four complete source fences at that immutable commit are reused as follows.

| Prior complete source | SHA-256 | Role in this stage |
| --- | --- | --- |
| [A.1 ReferenceInput.cs](https://github.com/IzuSharp/Korda-Design/blob/cdb49b7b4f3d64d1865b65079ca787b9f7ec814b/docs/korda-react/full-stack-retained-http-read-round4.md#a1-dto-converter-retained-scope-and-controlled-stream) | `1ab5a31149d29d089de50629de378de50bd987991d8f67cc2e70c6cce7737acc` | DTO, converter and retained scope already compiled into the fixed PE; source not recompiled |
| [A.2 C10ClientInput.cs](https://github.com/IzuSharp/Korda-Design/blob/cdb49b7b4f3d64d1865b65079ca787b9f7ec814b/docs/korda-react/full-stack-retained-http-read-round4.md#a2-real-c10-caller-and-native-byte-window-bridge) | `eec8423f30dbda85389206c6748393fc7cfb0fc35b1df48f8e450d3610fd6f99` | Actual C10 caller and bridge reused from that same PE |
| [A.3 NativeRunner.cs](https://github.com/IzuSharp/Korda-Design/blob/cdb49b7b4f3d64d1865b65079ca787b9f7ec814b/docs/korda-react/full-stack-retained-http-read-round4.md#a3-controlled-native-schedule-and-observations) | `d11ca4ecbbcf4f6228f1b27e5b5b426c4c4c2c3b7891b542e6f3b36470f8144b` | Historical entrypoint remains in the fixed PE; its old controlled experiment is not invoked |
| [A.4 NativeHttpReference.cs](https://github.com/IzuSharp/Korda-Design/blob/cdb49b7b4f3d64d1865b65079ca787b9f7ec814b/docs/korda-react/full-stack-retained-http-read-round4.md#a4-native-transport-loopback-service-and-http-observations) | `efcc80ee6cd433b66f7fd2ab2841d9790074e3a6e3c9ce72c32a46fdf35e174a` | Whole 23,733-byte source compiled unchanged beside the new source |

The new source is the complete `PendingCleanupReference.cs` in Appendix A,
SHA-256 `eb26bf6926f81b7829f0281d150b7af87edec512c954d8c324e8d178d2a7b5bb`.
Its selected entrypoint is
`C10PendingCleanupNext01.PendingCleanupRunner.Main`. The old HTTP Main is still
present because its whole source is reused, but it is neither selected nor
called. The previous HTTP executable is absent from the actual assembly-load
inventories.

The new wrapper forwards SendAsync, body enumeration, Current and MoveNext to
the original adapter. On the first response only, its enumerator and response
DisposeAsync return separate authored gates. On the second response they invoke
their original owners immediately. No replacement JSON reader, converter,
HttpClient implementation or hand-written C10 client body supplies the result.

The preceding HTTP pair observed both cleanup operations completing
synchronously. This stage reaches those same physical await sites with actual
incomplete cleanup values, then composes exception replacement and retry.
Earlier E06/E07 supply separate HTTP/cancellation and disposal-failure evidence;
E02 supplies single pending enumerable disposal on the serializer write path.
Those experiments are not rerun or added to this stage's counts.

## 3. Pending proof and cleanup ownership

`CleanupGate` implements the actual `IValueTaskSource` interface using one
`ManualResetValueTaskSourceCore<bool>` with asynchronous continuations. Publish
returns `new ValueTask(this, version)` once. It does not convert that value to a
Task or ask a harness awaiter to manufacture a pending observation.

Three separately observed conditions establish each suspended cleanup:

1. The actual caller invokes GetStatus. The method captures the source status,
   records it and returns the same captured Pending value.
2. The actual caller invokes OnCompleted. The underlying source's registration
   call completes before the instrumentation acknowledges registration.
3. At that acknowledgement the harness independently verifies that the actual
   C10 root has not completed. Release is forbidden until registration is
   acknowledged and Pending has been captured.

The acknowledgement does not claim that the instrumentation's enclosing
OnCompleted method has already returned. The fixed bridge awaits the inner
custom ValueTask inside `NativeC10BodyStream.DisposeAsync`; the C10 root awaits
that bridge operation. The root awaits the outer response's custom ValueTask
directly. They are two distinct awaited cleanup layers, with different direct
callers.

`Task.WhenAny` watches the registration signal, root and service completion.
The twelve-second watchdogs only fail missing progress. Neither a delay nor a
server-write event selects the success gate. All six actual gates recorded one
GetStatus returning Pending, one continuation registration with flags None,
one release, one GetResult and one GetResult exit. A single status query is the
observed count, not a general ValueTask requirement; the sealed condition
requires an actual Pending capture and registration.

GetResult first invokes the original owner, then consumes the gate's selected
success or exception. Original-owner status is recorded independently as
IsCompleted, IsCompletedSuccessfully, IsCanceled and IsFaulted. Every original
operation returned completed and successful, neither canceled nor faulted;
its GetResult and completion each occurred once. An unexpectedly pending owner
would record that status and fail without blocking. That branch was not taken.
Consequently the selected IOException is thrown after successful original
cleanup; it is not an exception from an original HttpClient owner.

| Owner/layer | Actual responsibility and ordering |
| --- | --- |
| Authored inner wrapper | Publishes one pending cleanup for response 1; after release invokes the original body enumerator once |
| Original enumerator | Closes its cursor/current window; it does not independently dispose the response's raw stream |
| Fixed byte bridge | Awaits the inner wrapper's cleanup before its own disposal completes |
| Authored outer wrapper | Starts only after the inner layer exits; after release invokes the original response once |
| Original response | Observes the enumerator already closed, then disposes response message and request message once |
| Retry wrappers | Invoke both original owners once without publishing or awaiting a cleanup gate |
| Harness | Disposes its HttpClient, handler and server once after the two requests |

The two unused retry gate objects retain their private initial Pending state.
Their Publish, caller GetStatus, registration and GetResult counts are all zero;
they are not suspended retry operations. The report's explicit owner counters
do not establish garbage collection or framework-internal registration, pool
or operating-system resource freedom.

## 4. Five complete checkpoints per definition

All three processes use the same five named checkpoints. The full records
retain task state, DTO fields, converter receivers, byte windows, token values,
original and wrapper ownership, gate state and complete event prefixes.

| Checkpoint | Read/move/root | DTO and converter | Inner cleanup | Outer cleanup |
| --- | --- | --- | --- | --- |
| BeforeCancel | Actual underlying read, MoveNext and C10 root unfinished; 16 bytes and no EOF | Instance 1 is `103/0/0`; converter, before callback and Value setter each 1 | Not entered or published; no owner disposal | Not entered or published; no owner disposal |
| InnerPending | Read/move have completed by cancellation; root unfinished | Same partial instance; no Id/Tail/after effects | Actual Pending and continuation registration; release/GetResult/original-owner counts 0 | Untouched |
| OuterPending | Root still unfinished; same retained underlying read error | Partial fields and converter count unchanged | Released, consumed and exited once; original owner completed once; normal or exact inner error selected | Actual Pending and registration; release/GetResult/response/message/request cleanup counts 0 |
| AfterFirst | Root canceled for PC01 or faulted for PC02/PC03 | No DTO returned; retained partial instance unchanged | Release/GetResult/exit and original-owner completion each 1 | Same counts 1; message/request disposed after enumerator closed |
| AfterRetry | Successful new root; actual EOF after 32 bytes | Distinct instance 2 is `203/7/5`; same scope receivers, converter count 2 | Retry original owner once; no gate publication | Retry original owner once; no gate publication |

The native transport is the unchanged real HttpClient adapter using
ResponseHeadersRead and the actual
`System.Net.Http.HttpConnection+ContentLengthReadStream`. It disables proxy and
redirect use and uses an infinite client timeout. The cancellation token is
therefore the explicitly canceled caller token, observed equal at SendAsync,
ReadBodyAsync, GetAsyncEnumerator and underlying ReadAsync.

The first response declares 32 bytes, delivers the 16-byte prefix and keeps its
connection open until after both client cleanups. Retry sends the complete
32-byte payload. Observed underlying capacities are `[16,16]` for the first
operation and `[16,16,16]` for retry; actual returned sizes are `[16]` and
`[16,16,0]`. Each published chunk has its own array. These are observations of
the unchanged reader and service composition, not a promise about arbitrary
HTTP fragmentation. The two actual requests are bodyless `GET /first` and
`GET /retry` on an OS-selected loopback port.

## 5. Exception identity, model effects and complete order

Both cleanup IOExceptions are created before the first request and retained
even in PC01, where neither is selected. Each process observes three non-null,
distinct exception objects: prepared inner ID 1, prepared outer ID 2 and the
captured underlying-read ID 3. The IDs come from a reference-equality dictionary
and have meaning only within that process. Direct ReferenceEquals observations
also prove the selected root object, avoiding any inference from equal text.

| Definition | Root is underlying read object | Root is inner prepared object | Root is outer prepared object | Original read object unchanged through retry |
| --- | --- | --- | --- | --- |
| PC01 | true | false | false | true |
| PC02 | false | true | false | true |
| PC03 | false | false | true | true |

The underlying object is an observed TaskCanceledException, message
`The operation was canceled.`, HResult `-2146233029`. Its CancellationToken
equals the original caller token in every case. PC01 propagates that same
object and preserves cancellation state. PC02 and PC03 produce faulted roots
with the selected IOException; those IOExceptions do not carry a cancellation
token. The original canceled-read object and its token remain separately
observable. Token comparisons use CancellationToken value equality, not boxed
reference identity.

The prepared IOException messages are
`authored C10 enumerator cleanup failure` and
`authored C10 response cleanup failure`, both with HResult `-2146232800`.
The exact messages are authored inputs; the selected reference is the semantic
witness. PC03's outer exception replaces the inner exception after inner cleanup
has already finished. It does not erase the retained inner or original-read
observations.

The retained scope still owns one converter, options object and cached
JsonTypeInfo. Their actual receiver references remain equal across both calls.
The partial DTO retains `Value=103, Id=0, Tail=0` throughout both waits. Retry
constructs a different DTO and completes the original eleven model events:

```text
ctor:1
before:1
convert:1:3:103
value:1:103
ctor:2
before:2
convert:2:3:203
value:2:203
id:2:7
tail:2:5
after:2
```

Both actual converter records read raw 3 as a Number at depth 1, with
BytesConsumed 10, TokenStartIndex 9 and IsFinalBlock false. Results are 103 then
203, using the same retained options receiver. These are original-reader
observations, not a substitute parser's predictions.

Every process has 33 authored events. Event 1 cancels the original token.
The inner layer contributes events 2–12 and the outer layer 13–23, each in
this order:

```text
dispose-enter
publish-pending
first-pending-captured
continuation-registered
harness:<layer>-pending-checkpoint
release-success | release-error
get-result-enter
owner-dispose-start
owner-dispose-completed
get-result-success | get-result-error
get-result-exit
```

Events 24–33 record first-root completion, first-service release, retry start,
the three immediate inner-owner events, the three immediate outer-owner events,
and retry completion. The complete combined original trace has 62 entries
including these same 33 entries with an `authored:` prefix. The counts are not
disjoint: 33 + 62 is not the event total. All fifteen checkpoint prefixes and
all complete event arrays were reviewed. Original service scheduling in the
recorded trace is an observed interleaving, not a universal ordering claim.

## 6. Physical PE, tools and loaded providers

The new harness was compiled with the existing Linux .NET SDK 11.0.100 and
Microsoft.NETCore.App 11.0.0. The actual compiler identifies itself as
`5.12.0-1.26529.118 (297acf930fb0f5c07fd4e51d78e521b4ad2e5d1f)`.
No package restore or external service is involved.

| Physical artifact | SHA-256 | Observed MVID |
| --- | --- | --- |
| New PendingCleanupReference.dll | `cee964b2c50ce1b09a1086fdae0bd87fc3127707870857012fcb5eda713f6ce0` | `e5fa76b6-533e-47b9-8a67-36273c65b5e2` |
| Unchanged NativeReference.dll containing C10/bridge/DTO/scope | `c55e88525dc6cdcc106fa05f28cafbaf72e4e43bec8aafe90effcfa7ac2ad43e` | `2cb24410-f19a-4757-96e4-2ba8601bb8d3` |
| Korda.JavaScript.Contracts.dll | `7d0009720220cb14860aa0a53a1a05526918bbe2c54676f18d4f6f9602be64bc` | `a984618f-fd0d-4a9e-9a47-2ed5990d9fda` |
| Original System.Text.Json.dll | `404cb833bd044d4a41f067692ade2807470a27eb461f6efbc7f7e53413c340e6` | `c7e2326a-cfd9-404d-ab67-c8aa74c1ef23` |
| Original System.Net.Http.dll | `5e0627cfb54d4deb881629d881f258aa0b03a2bf402f75c9b94cd1523777137a` | `cbb584db-70b8-4df4-be8c-6fabf8c961b8` |

The dotnet executable is SHA-256
`bb015c1dbaec79f69addde16893609baf880ccdc5931db354d40096769010e3e`;
the actual csc.dll is
`4fb68e07ab5573fd18c3a167159b230c9b39a7d23411defe2fd4420ff0e31e14`.
The input seal covers 438 canonical files and 416 complete inherited
logical-to-real-path joins. Four output/load files are sealed before the native
processes. All hashes, sizes, logical path existence, symlink flags, literal
link targets and resolved paths remain unchanged.

Each process reports 32 actually loaded static assemblies. The three inventories
have identical file identities, totaling 96 load observations. The independent
review rereads their physical MVIDs and joins every path/hash to the seals.
The new harness, fixed client, Contracts and both original framework providers
have actual loaded records, not merely declaration or input-list entries.

The new harness has 45 TypeDefs and 374 MethodDefs, including instrumentation
and the unchanged old HTTP Main. These are physical metadata totals, not
generated demanded-body credit. Its CLI entrypoint is MethodDef `0x06000135`,
the compiler wrapper for the new Main. The selected Main's MoveNext,
`0x06000160`, has 6,882 IL bytes and seven EH regions. Its two actual call
instructions at IL 767 and 3927 reference the same fixed C10 ReadAsync through
MemberRef `0x0a00024c`. This count is confined to the selected new Main state
machine; the whole assembly also contains the historical Main's calls.

CleanupGate TypeDef `0x02000012` implements the physical IValueTaskSource.
GetResult MethodDef `0x06000120` calls OwnerDisposal at IL 104 before the selected
ManualResetValueTaskSourceCore<Boolean>.GetResult at IL 116. The unchanged C10
MoveNext `0x060000f6` still has 855 IL bytes and three physical catch regions.
Its cleanup calls occur at IL 413 through Stream.DisposeAsync and IL 622
through the public Contracts response DisposeAsync. The bridge's disposal
MoveNext `0x060000f8` calls IAsyncDisposable.DisposeAsync at IL 58.

The C10 regions remain try `[234,387)` / handler `[387,399)`, try `[174,604)` /
handler `[604,616)`, and try `[7,809)` / handler `[809,834)`. Source-level
await-using/finally behavior is lowered into catch-object preservation and
builder/EDI machinery; the regions are not mislabeled as physical finally
clauses. The independent Python read determines actual metadata and
opcode/operand boundaries; it does not interpret or execute IL and launches no
metadata executable.

## 7. Preserved preparation failure and independent review

The first preparation driver stopped before writing its completed input seal,
before compilation and before any native process. It compared a current pin's
resolved path with an inherited logical Roslyn symlink path using whole-object
equality. Three paths differed in representation while their exact SHA-256 and
byte sizes were unchanged. The failure was
`AssertionError: inherited or current source pin changed`. Its nine created
source/configuration/dependency files, original driver and failure receipt
remain intact.

| Historical logical SDK suffix | Literal link target | Unchanged SHA-256 / bytes |
| --- | --- | --- |
| `Roslyn/bincore/Microsoft.CodeAnalysis.VisualBasic.dll` | `../../DotnetTools/dotnet-format/Microsoft.CodeAnalysis.VisualBasic.dll` | `cb7aaa50e214013eb31e6d16d23acc7c3a28b8e2c9f64711cdb2310b6322a7df` / 4,862,248 |
| `Roslyn/bincore/Microsoft.CodeAnalysis.CSharp.dll` | `../../Microsoft.CodeAnalysis.CSharp.dll` | `daba8c0337db5d4a6be3060af94d4b3a4ab06ad8f4bd25ef2d66a6888668ae67` / 19,906,856 |
| `Roslyn/bincore/Microsoft.CodeAnalysis.dll` | `../../Microsoft.CodeAnalysis.dll` | `79f522fa16cc96f2c3b93888874c95c89b9fdc0317c4d9b423e6289a60b0d2ba` / 8,501,544 |

A separate v2 driver and fresh attempt-02 verify all historical logical hashes
and sizes, record every exact link/resolution join, then seal canonical files.
Both the real bytes and the logical relationships are rechecked afterward.
The correction does not normalize by basename, drop a column, change the SDK,
edit cases, alter C# source, rebuild the fixed client or rewrite the old seal.
The first failure contributes zero compiler/native/HTTP work; the second
preparation invocation performs the one actual compile and three processes.

Independent passive review passes 24,718 assertions over 483 distinct assets.
It reads the complete source/expected definitions, all fifteen checkpoints,
error identity relations, full event arrays, commands, seals, loaded providers
and actual PE metadata/IL. Report SHA-256 is
`19a437973ea6270b1539cf673722b876fe63a252ca2e27955c1361aa630e3d73`;
review notes SHA-256 is
`1e198b90c3e510b6807edaea9c2f7954387f4ba4236891b9c6a2ff649189b2fa`.
Those checks are separate from the author's 38 native checks and 576 passive
comparisons per case.

The independent reader also preserves its first failure, after 5,715 checks:
an overly broad `/attempt-01/` replacement used for response-file comparison
accidentally changed the inherited fixed-PE paths. The corrected reader limits
that comparison to this study's exact two attempt roots; the two inherited PE
paths remain literal and equal. The first source, stdout/stderr and failed
receipt remain retained, and the second passive invocation passes. No input,
expectation, compilation or workload changes or reruns result from this reader
repair. The reviewer extracted reusable PE-reader classes through Python AST;
it did not execute the older review's top-level routine.

## 8. Receipts and exact reproduction inputs

All local paths below are relative to
`/workspace/scratch/fb50e887a06b/research/` unless stated otherwise. Raw evidence
remains outside the Design repository. The complete stage ledger is
`full-stack-c10-cleanup-next-01/RESULT.json`; timestamps in its child receipts
remain their actual UTC values.

| Evidence | Local relative path | SHA-256 |
| --- | --- | --- |
| New source | `full-stack-c10-cleanup-next-01/PendingCleanupReference.cs` | `eb26bf6926f81b7829f0281d150b7af87edec512c954d8c324e8d178d2a7b5bb` |
| Sealed cases | `full-stack-c10-cleanup-next-01/cases.json` | `af6d8d5a03192ae5ef9890bd5f41f49f0445b01a8609bfa3f24bfd9e1d4a843e` |
| Source preparation | `full-stack-c10-cleanup-next-01/PREPARATION.md` | `45c6b00302b4133e28b9d31c6b63e7d38d597e00c91363f27460a6de4168aa5d` |
| Original preparation driver | `full-stack-c10-cleanup-next-01/run-native.py` | `77e890594e35487dc05fd0b96442c023e871e21c8be40fe795f2d59d7294826d` |
| First preparation failure | `full-stack-c10-cleanup-next-01/attempt-01/failure-observed.json` | `3d5f82ae2b8a0b74f65a1effc83a42d57cbb22cb134a9c66c5bc8d2ea02bb4bd` |
| Preparation correction | `full-stack-c10-cleanup-next-01/PRESEAL-CORRECTION.md` | `e06af74dccc4325b7eeec97315255aaadb594c7600510be4d9902e0217057753` |
| Successful driver | `full-stack-c10-cleanup-next-01/run-native-v2.py` | `17a78144924f2f46cc7ce2d86eeb4b9a0b0aaabaf9a6ac8cbbcf03baca52a655` |
| Precompile input seal | `full-stack-c10-cleanup-next-01/attempt-02/inputs-before-execution.json` | `3905192980e859eed8f712c72ce5f9cba4fea08e37f6e9a98a2e5d1d653a5b33` |
| Pre-native binary seal | `full-stack-c10-cleanup-next-01/attempt-02/binary-before-native.json` | `70828b5e61a46d22118da21ad22c8fcf5b2e57c82f9de895edf0e885d73eef5d` |
| Compiler response | `full-stack-c10-cleanup-next-01/attempt-02/compile.rsp` | `e09182013e95afada7226d46391715806a0e502c020161049565bffa6e0a7d30` |
| Four-command execution | `full-stack-c10-cleanup-next-01/attempt-02/execution.json` | `de63c46682c3a067666c8c100ce2a7f92a33e4bccc7c57e9adbcb6d6181d210d` |
| Successful summary | `full-stack-c10-cleanup-next-01/attempt-02/summary.json` | `2ae388b4a988bc999ff4792b04a651d3df871372b2a7cdaee119682ab4ad1a74` |
| Complete stage ledger | `full-stack-c10-cleanup-next-01/RESULT.json` | `fcbf82aba8da62e99776ab64cb3266875457dafc4ebd5ae6a0bc008077cc8910` |
| Actual notes | `full-stack-c10-cleanup-next-01/ACTUAL-NOTES.md` | `d7b6efb07a74946bfed8ddf047a04836b8547c843bc3b990383ad3e999de1d2a` |
| PC01 observations | `full-stack-c10-cleanup-next-01/attempt-02/native/PC01/observed.json` | `c97830cd3352e4cdc9138fc6082f33ecd485ddb1ef2d10b2ec3e58646d145296` |
| PC02 observations | `full-stack-c10-cleanup-next-01/attempt-02/native/PC02/observed.json` | `0b20430a2fc09dd43e9bf443a2b61f991c03a926583b643dd8dc2fb9ef929901` |
| PC03 observations | `full-stack-c10-cleanup-next-01/attempt-02/native/PC03/observed.json` | `f8e502de5e8f417c9f9391941c8843093d7dbe4a335eb55284a7cdd49fa7325e` |
| PC01 actual loads; PC02/PC03 inventories have same SHA | `full-stack-c10-cleanup-next-01/attempt-02/native/PC01/loaded-assemblies.json` | `2e0fdb0ac118be4ff17aec737dd804684ac2d5287e495db0ade12dd4720eaece` |
| Independent review | `reviews/full-stack-c10-cleanup-local-inventory/review.json` | `19a437973ea6270b1539cf673722b876fe63a252ca2e27955c1361aa630e3d73` |
| Independent review notes | `reviews/full-stack-c10-cleanup-local-inventory/NOTES.md` | `1e198b90c3e510b6807edaea9c2f7954387f4ba4236891b9c6a2ff649189b2fa` |
| Independent first reader failure | `reviews/full-stack-c10-cleanup-local-inventory/reader-failure-01.json` | `044a0694d459a2690c1d57a34118a96d011b6299b2ed60306c4e3baac65c8ce7` |
| Independent reader correction | `reviews/full-stack-c10-cleanup-local-inventory/reader-correction-01.json` | `6e612e581fe85ab62947166d7323c014570913af1d16a765eb57cbe9b372aaa0` |

The original fixed C10 and Contracts PE references are under
`full-stack-retained-read-next-01/attempt-01/bin/`. A byte-identical copy of each
is placed beside the new executable. The new compilation has exactly two C#
inputs: attempt-02/source/NativeHttpReference.cs and
attempt-02/source/PendingCleanupReference.cs. The first is the published A.4
source; the second is Appendix A below. The retained source-generated JSON
context is already in the fixed PE, so this build invokes no generator.

The full response file contains these options, followed by exactly 178
references and the two source paths:

```text
-nostdlib+
-target:exe
-main:C10PendingCleanupNext01.PendingCleanupRunner
-langversion:preview
-nullable:enable
-deterministic+
-optimize+
-warnaserror+
-out:/workspace/scratch/fb50e887a06b/research/full-stack-c10-cleanup-next-01/attempt-02/bin/PendingCleanupReference.dll
```

The references are the 176 DLLs sorted by path from
`/workspace/scratch/1edf5171db7e/tools/dotnet11/packs/Microsoft.NETCore.App.Ref/11.0.0/ref/net11.0/`,
then the exact old NativeReference.dll and Korda.JavaScript.Contracts.dll.
The immutable `compile.rsp` is SHA-256
`e09182013e95afada7226d46391715806a0e502c020161049565bffa6e0a7d30`.
The auxiliary reproduction inventory retains all 178 paths/hashes and the full
189-line response text, rather than substituting a current SDK reference list.

The process environment fixes DOTNET_ROOT to the SDK above,
DOTNET_MULTILEVEL_LOOKUP=0, DOTNET_EnableDiagnostics=0 and DOTNET_NOLOGO=1.
The runtimeconfig targets net11.0 / Microsoft.NETCore.App 11.0.0 and enables
reflection-based JSON for the harness's report serialization. The client
continues to pass its explicit retained JsonTypeInfo to original STJ.

The four actual commands below all exited zero. Compiler/native stderr is
empty; the compiler stdout retains its version banner. These are the frozen
historical commands, not a request to overwrite their existing output paths.
The source runner and preparation driver reject existing report/attempt
directories. An independent rerun would need fresh output paths and a new seal.

### compile-native-harness

UTC `2026-12-01T07:22:00.013833+00:00` to `2026-12-01T07:22:01.006757+00:00`.

```text
/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet /workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll -noconfig @/workspace/scratch/fb50e887a06b/research/full-stack-c10-cleanup-next-01/attempt-02/compile.rsp
```

### native-PC01

UTC `2026-12-01T07:22:01.256430+00:00` to `2026-12-01T07:22:01.523122+00:00`.

```text
/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet /workspace/scratch/fb50e887a06b/research/full-stack-c10-cleanup-next-01/attempt-02/bin/PendingCleanupReference.dll PC01 /workspace/scratch/fb50e887a06b/research/full-stack-c10-cleanup-next-01/attempt-02/native/PC01
```

### native-PC02

UTC `2026-12-01T07:22:02.063484+00:00` to `2026-12-01T07:22:02.389168+00:00`.

```text
/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet /workspace/scratch/fb50e887a06b/research/full-stack-c10-cleanup-next-01/attempt-02/bin/PendingCleanupReference.dll PC02 /workspace/scratch/fb50e887a06b/research/full-stack-c10-cleanup-next-01/attempt-02/native/PC02
```

### native-PC03

UTC `2026-12-01T07:22:02.930265+00:00` to `2026-12-01T07:22:03.177365+00:00`.

```text
/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet /workspace/scratch/fb50e887a06b/research/full-stack-c10-cleanup-next-01/attempt-02/bin/PendingCleanupReference.dll PC03 /workspace/scratch/fb50e887a06b/research/full-stack-c10-cleanup-next-01/attempt-02/native/PC03
```

The successful preparation invocation was:

```text
python /workspace/scratch/fb50e887a06b/research/full-stack-c10-cleanup-next-01/run-native-v2.py
```

Its source is SHA-256
`17a78144924f2f46cc7ce2d86eeb4b9a0b0aaabaf9a6ac8cbbcf03baca52a655`.
The cases file retains the complete three mode definitions, 33-event arrays,
eleven model events, converter rows and expected counts. The source embeds the
same outcome selection and native checks. Reconstruction must retain both
those requirements and the source hashes; changing paths does not authorize
adjusting expected results.

## 9. Remaining generated mechanisms

The native evidence now covers pending inner and outer cleanup, retention of a
canceled read, inner-error replacement, outer-error replacement and successful
same-scope retry at these fixed sites. The generated requirements remain open.

| Required mechanism | Evidence now available | Remaining work |
| --- | --- | --- |
| General Task/ValueTask continuation | Actual Pending capture, registration, resumption and GetResult at both cleanup layers | Import/admit real async state-machine bodies and emit shared static continuation/builder behavior |
| Pending completion across cleanup | Root stays unfinished through both cleanup waits; selected exception reference and fault/cancel state are exact | Preserve pending result/cancellation/exception and replacement through the admitted C03/EH model, including EDI and by-reference state |
| C10 and ownership | Existing public transport/body/dispose signatures, stable response/stream/window ownership and explicit owner order | Admit and execute the selected generated transport binding and cleanup owners |
| Retained codec/reader state | Same converter/options/type-info receivers, partial DTO effects and successful retry | Close actual framework/helper/body dependencies, incremental memory/reader state and materialization on the generated path |
| End-to-end source identity | Fixed PE, source fences, exact loaded framework files and native controls | Independent accepted C03/proof, emitted-source loading and native-versus-generated comparison for this composed input |

The existing JS-ASYNC, JS-TASKS-CANCELLATION, JS-ITERATORS, JS-EXCEPTIONS,
JS-MEMORY-SPANS, JS-IO-HOST, JS-CLIENT, JS-JSON-READER, JS-WIRE-CODECS,
JS-WIRE-MATERIALIZATION, JS-MODULE-LINK, JS-VALIDATION and JS-INTEGRATION packets
keep their existing ownership. This native reference does not change the
JS-CLIENT default of bounded buffering followed by synchronous materialization;
it evaluates the explicitly selected DeserializeAsync schedule. Any separately
prepared switch or other generated prerequisite remains subject to its own
actual admission and execution. It is not counted as completed here.

## Appendix A. Complete new compiled C# input

The following fence is the entire 490-line, 35,900-byte
`PendingCleanupReference.cs` used by the actual successful compiler invocation.
SHA-256 is
`eb26bf6926f81b7829f0281d150b7af87edec512c954d8c324e8d178d2a7b5bb`.
Its old-source dependencies are the immutable fences and fixed PE identified
above; those four old sources are not duplicated or modified here.

```csharp
using System;
using System.Collections.Generic;
using System.Collections.Immutable;
using System.IO;
using System.Linq;
using System.Net.Http;
using System.Reflection;
using System.Security.Cryptography;
using System.Text.Json;
using System.Threading;
using System.Threading.Tasks;
using System.Threading.Tasks.Sources;
using Korda.JavaScript.Wire;
using RetainedReadNext01;
using NativeHttpBaseline = NativeHttpRetainedRead01;

namespace C10PendingCleanupNext01;

// Authored native instrumentation only. The original C10 client/bridge/DTO/
// converter are loaded from the fixed retained PE. The original HTTP adapter
// source is compiled unchanged beside this file; its old Main is never called.
internal sealed class AuthoredTrace
{
    private readonly object _sync = new();
    private readonly List<string> _events = new();
    private readonly Dictionary<Exception, int> _errors = new(ReferenceEqualityComparer.Instance);
    internal readonly NativeHttpBaseline.Trace Original;
    internal AuthoredTrace(NativeHttpBaseline.Trace original) => Original = original;
    internal void Event(string value)
    {
        lock (_sync) _events.Add(value);
        Original.Event("authored:" + value);
    }
    internal string[] Events() { lock (_sync) return _events.ToArray(); }
    internal int? ErrorId(Exception? error)
    {
        if (error is null) return null;
        lock (_sync)
        {
            if (!_errors.TryGetValue(error, out int id)) _errors.Add(error, id = _errors.Count + 1);
            return id;
        }
    }
}

internal sealed class OwnerDisposal
{
    private readonly string _name;
    private readonly Func<ValueTask> _dispose;
    private readonly AuthoredTrace _trace;
    internal int Calls, GetResultCalls, Completions;
    internal bool? ReturnedIsCompleted, ReturnedIsCompletedSuccessfully, ReturnedIsCanceled, ReturnedIsFaulted;
    internal Exception? Error;
    internal OwnerDisposal(string name, Func<ValueTask> dispose, AuthoredTrace trace)
    { _name = name; _dispose = dispose; _trace = trace; }
    internal void InvokeOnceWithoutBlocking()
    {
        if (++Calls != 1) throw new InvalidOperationException("Original owner invoked twice: " + _name);
        _trace.Event(_name + ":owner-dispose-start");
        try
        {
            ValueTask result = _dispose();
            ReturnedIsCompleted = result.IsCompleted;
            ReturnedIsCompletedSuccessfully = result.IsCompletedSuccessfully;
            ReturnedIsCanceled = result.IsCanceled;
            ReturnedIsFaulted = result.IsFaulted;
            // Preserve an unexpected actual pending owner operation. Never block
            // or turn it into an assumed synchronous success for this fixture.
            if (!result.IsCompleted)
                throw new InvalidOperationException("UNEXPECTED_PENDING_ORIGINAL_OWNER:" + _name);
            GetResultCalls++;
            result.GetAwaiter().GetResult();
            Completions++;
            _trace.Event(_name + ":owner-dispose-completed");
        }
        catch (Exception error)
        { Error = error; _trace.Event(_name + ":owner-dispose-error"); throw; }
    }
    internal object Snapshot() => new
    {
        Calls, GetResultCalls, Completions, ReturnedIsCompleted,
        ReturnedIsCompletedSuccessfully, ReturnedIsCanceled, ReturnedIsFaulted,
        ErrorId = _trace.ErrorId(Error), ErrorType = Error?.GetType().FullName
    };
}

// One actual ValueTask source returned directly to the fixed C10 awaiter.
// No harness call to ValueTask.IsCompleted or AsTask manufactures Pending.
internal sealed class CleanupGate : IValueTaskSource
{
    private ManualResetValueTaskSourceCore<bool> _source = new() { RunContinuationsAsynchronously = true };
    private readonly object _sync = new();
    private readonly AuthoredTrace _trace;
    internal readonly string Name;
    internal readonly OwnerDisposal Owner;
    internal readonly TaskCompletionSource<bool> AwaitRegistered = new(TaskCreationOptions.RunContinuationsAsynchronously);
    internal int PublishCalls, StatusCalls, PendingCaptures, ContinuationRegistrations, ReleaseCalls, GetResultCalls, GetResultExits;
    internal Exception? SelectedError, ThrownError;
    internal bool ReturnedNormally;
    private readonly List<string> _statuses = new();
    private readonly List<string> _flags = new();
    internal CleanupGate(string name, OwnerDisposal owner, AuthoredTrace trace)
    { Name = name; Owner = owner; _trace = trace; }
    internal ValueTask Publish()
    {
        lock (_sync)
        {
            if (++PublishCalls != 1) throw new InvalidOperationException("Gate published twice: " + Name);
            if (_source.GetStatus(_source.Version) != ValueTaskSourceStatus.Pending)
                throw new InvalidOperationException("Gate completed before publication: " + Name);
        }
        _trace.Event(Name + ":publish-pending");
        return new ValueTask(this, _source.Version);
    }
    public ValueTaskSourceStatus GetStatus(short token)
    {
        // Capture the real source state, and return that exact captured state.
        // The release gate also waits for the subsequent actual registration.
        ValueTaskSourceStatus captured = _source.GetStatus(token);
        bool firstPending = false;
        lock (_sync)
        {
            StatusCalls++; _statuses.Add(captured.ToString());
            if (captured == ValueTaskSourceStatus.Pending) firstPending = ++PendingCaptures == 1;
        }
        if (firstPending) _trace.Event(Name + ":first-pending-captured");
        return captured;
    }
    public void OnCompleted(Action<object?> continuation, object? state, short token, ValueTaskSourceOnCompletedFlags flags)
    {
        lock (_sync)
        {
            if (++ContinuationRegistrations != 1 || PendingCaptures < 1)
                throw new InvalidOperationException("Await registration without observed Pending: " + Name);
            _flags.Add(flags.ToString());
        }
        _source.OnCompleted(continuation, state, token, flags);
        _trace.Event(Name + ":continuation-registered");
        AwaitRegistered.TrySetResult(true);
    }
    internal void Release(Exception? error)
    {
        lock (_sync)
        {
            if (++ReleaseCalls != 1) throw new InvalidOperationException("Gate released twice: " + Name);
            if (!AwaitRegistered.Task.IsCompletedSuccessfully || PendingCaptures < 1)
                throw new InvalidOperationException("Release precedes actual pending await: " + Name);
            SelectedError = error;
        }
        _trace.Event(Name + (error is null ? ":release-success" : ":release-error"));
        if (error is null) _source.SetResult(true); else _source.SetException(error);
    }
    internal void EmergencyUnblock(Exception error)
    {
        lock (_sync)
        {
            if (ReleaseCalls != 0) return;
            ReleaseCalls++; SelectedError = error;
        }
        _trace.Event(Name + ":EMERGENCY-unblock");
        _source.SetException(error);
    }
    public void GetResult(short token)
    {
        lock (_sync)
            if (++GetResultCalls != 1) throw new InvalidOperationException("Gate consumed twice: " + Name);
        _trace.Event(Name + ":get-result-enter");
        try
        {
            // The authored adapter owns this call. Its original HTTP/iterator
            // operation is observed separately, and is never falsely called
            // an original HttpClient pending-disposal implementation.
            Owner.InvokeOnceWithoutBlocking();
            _source.GetResult(token);
            ReturnedNormally = true;
            _trace.Event(Name + ":get-result-success");
        }
        catch (Exception error)
        {
            ThrownError = error;
            _trace.Event(Name + ":get-result-error");
            throw;
        }
        finally
        {
            lock (_sync) GetResultExits++;
            _trace.Event(Name + ":get-result-exit");
        }
    }
    internal object Snapshot()
    {
        lock (_sync) return new
        {
            Name, PublishCalls, StatusCalls, PendingCaptures, ContinuationRegistrations,
            RegistrationAcknowledged = AwaitRegistered.Task.IsCompletedSuccessfully,
            CurrentSourceStatus = _source.GetStatus(_source.Version).ToString(),
            StatusObservations = _statuses.ToArray(), RegistrationFlags = _flags.ToArray(),
            ReleaseCalls, GetResultCalls, GetResultExits, ReturnedNormally,
            SelectedErrorId = _trace.ErrorId(SelectedError), ThrownErrorId = _trace.ErrorId(ThrownError),
            SameThrownAndSelected = ThrownError is null || SelectedError is null ? (bool?)null : ReferenceEquals(ThrownError, SelectedError),
            OriginalOwner = Owner.Snapshot()
        };
    }
}

internal sealed class CleanupTransport : IHttpTransport
{
    private readonly NativeHttpBaseline.NativeTransport _original;
    private readonly AuthoredTrace _trace;
    internal readonly List<CleanupResponse> Responses = new();
    internal int SendCalls;
    internal CleanupTransport(NativeHttpBaseline.NativeTransport original, AuthoredTrace trace) { _original = original; _trace = trace; }
    public async ValueTask<HttpResponse> SendAsync(HttpRequest request, CancellationToken cancellation)
    {
        SendCalls++;
        HttpResponse response = await _original.SendAsync(request, cancellation).ConfigureAwait(false);
        var result = new CleanupResponse((NativeHttpBaseline.TrackedResponse)response, _trace);
        Responses.Add(result); return result;
    }
}

internal sealed class CleanupResponse : HttpResponse
{
    internal readonly NativeHttpBaseline.TrackedResponse Original;
    internal readonly AuthoredTrace Trace;
    internal readonly OwnerDisposal Owner;
    internal readonly CleanupGate Outer;
    internal CleanupEnumerator? Body;
    internal int ReadBodyCalls, GetEnumeratorCalls, DisposeCalls;
    internal CleanupResponse(NativeHttpBaseline.TrackedResponse original, AuthoredTrace trace)
    {
        Original = original; Trace = trace;
        Owner = new OwnerDisposal(original.Ordinal == 1 ? "outer" : "retry-outer", original.DisposeAsync, trace);
        Outer = new CleanupGate("outer", Owner, trace);
    }
    public override int StatusCode => Original.StatusCode;
    public override ImmutableArray<HttpHeader> Headers => Original.Headers;
    public override IAsyncEnumerable<ReadOnlyMemory<byte>> ReadBodyAsync(CancellationToken cancellation)
    {
        if (++ReadBodyCalls != 1) throw new InvalidOperationException("Wrapper body read twice.");
        return new Bodies(this, Original.ReadBodyAsync(cancellation));
    }
    public override ValueTask DisposeAsync()
    {
        if (++DisposeCalls != 1) throw new InvalidOperationException("Wrapper response disposed twice.");
        Trace.Event(Original.Ordinal == 1 ? "outer:dispose-enter" : "retry-outer:dispose-enter");
        if (Original.Ordinal == 1) return Outer.Publish();
        Owner.InvokeOnceWithoutBlocking(); return ValueTask.CompletedTask;
    }
    private sealed class Bodies : IAsyncEnumerable<ReadOnlyMemory<byte>>
    {
        private readonly CleanupResponse _response;
        private readonly IAsyncEnumerable<ReadOnlyMemory<byte>> _original;
        internal Bodies(CleanupResponse response, IAsyncEnumerable<ReadOnlyMemory<byte>> original)
        { _response = response; _original = original; }
        public IAsyncEnumerator<ReadOnlyMemory<byte>> GetAsyncEnumerator(CancellationToken cancellation = default)
        {
            if (++_response.GetEnumeratorCalls != 1) throw new InvalidOperationException("Wrapper enumerator acquired twice.");
            return _response.Body = new CleanupEnumerator(_response, _original.GetAsyncEnumerator(cancellation));
        }
    }
}

internal sealed class CleanupEnumerator : IAsyncEnumerator<ReadOnlyMemory<byte>>
{
    internal readonly CleanupResponse Response;
    internal readonly IAsyncEnumerator<ReadOnlyMemory<byte>> Original;
    internal readonly OwnerDisposal Owner;
    internal readonly CleanupGate Inner;
    internal int DisposeCalls;
    internal CleanupEnumerator(CleanupResponse response, IAsyncEnumerator<ReadOnlyMemory<byte>> original)
    {
        Response = response; Original = original;
        Owner = new OwnerDisposal(response.Original.Ordinal == 1 ? "inner" : "retry-inner", original.DisposeAsync, response.Trace);
        Inner = new CleanupGate("inner", Owner, response.Trace);
    }
    public ReadOnlyMemory<byte> Current => Original.Current;
    public ValueTask<bool> MoveNextAsync() => Original.MoveNextAsync();
    public ValueTask DisposeAsync()
    {
        if (++DisposeCalls != 1) throw new InvalidOperationException("Wrapper enumerator disposed twice.");
        Response.Trace.Event(Response.Original.Ordinal == 1 ? "inner:dispose-enter" : "retry-inner:dispose-enter");
        if (Response.Original.Ordinal == 1) return Inner.Publish();
        Owner.InvokeOnceWithoutBlocking(); return ValueTask.CompletedTask;
    }
}

public static class PendingCleanupRunner
{
    private static readonly List<object> Checks = new();
    private static readonly List<string> Failures = new();
    private static void Check(string name, bool passed) { Checks.Add(new { Name = name, Passed = passed }); if (!passed) Failures.Add(name); }
    private static object AssemblyPin(Assembly assembly) => new
    {
        Path = assembly.Location, Identity = assembly.FullName, Mvid = assembly.ManifestModule.ModuleVersionId,
        Sha256 = Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(assembly.Location))).ToLowerInvariant()
    };
    private static object? Describe(Exception? error, CancellationToken token, AuthoredTrace trace) => error is null ? null : new
    {
        Id = trace.ErrorId(error), Type = error.GetType().FullName, error.Message, error.HResult,
        IsCancellation = error is OperationCanceledException,
        OriginalCallerToken = error is OperationCanceledException canceled && canceled.CancellationToken == token
    };
    private static object Snapshot(Task root, CleanupResponse wrapped, RetainedScope scope, AuthoredTrace trace)
    {
        NativeHttpBaseline.TrackedResponse response = wrapped.Original;
        NativeHttpBaseline.TrackedEnumerator body = response.Body!;
        return new
        {
            RootPending = !root.IsCompleted, RootCanceled = root.IsCanceled, RootFaulted = root.IsFaulted,
            RootStatus = root.Status.ToString(), UnderlyingReadPending = body.LastReadTask is { IsCompleted: false },
            MoveNextPending = body.LastMoveTask is { IsCompleted: false },
            ConverterCalls = scope.Converter.Calls, Constructed = Observation.Instances.Count,
            Observation.BeforeCalls, Observation.AfterCalls, Observation.ValueSets, Observation.IdSets, Observation.TailSets,
            Instances = Observation.Instances.Select(x => new { x.InstanceNumber, Value = x.Value.Number, x.Id, x.Tail }).ToArray(),
            scope.Options.IsReadOnly, SameTypeInfoOptions = ReferenceEquals(scope.TypeInfo.Options, scope.Options),
            SameConfiguredConverter = ReferenceEquals(scope.Options.GetConverter(typeof(Atom)), scope.Converter),
            response.Ordinal, response.StatusCode, response.ReadBodyCalls, response.GetEnumeratorCalls,
            WrapperBodyReadCalls = wrapped.ReadBodyCalls, WrapperGetEnumeratorCalls = wrapped.GetEnumeratorCalls,
            WrapperEnumeratorDisposeCalls = wrapped.Body!.DisposeCalls, WrapperResponseDisposeCalls = wrapped.DisposeCalls,
            OriginalEnumeratorDisposeCalls = body.DisposeCalls, OriginalResponseDisposeCalls = response.DisposeCalls,
            response.MessageDisposeCalls, response.RequestDisposeCalls, response.EnumeratorClosedBeforeResponseDispose,
            body.ActiveMoves, body.MoveCalls, body.ReadCalls, body.BytesDelivered, body.EofReturns, body.CurrentGets,
            EnumeratorClosed = body.Closed, ResponseClosed = response.Closed, ReaderType = body.Reader.GetType().FullName,
            SameReaderAsResponse = ReferenceEquals(body.Reader, response.RawStream),
            SameSendBodyToken = response.SendToken == response.ReadBodyToken,
            SameBodyEnumeratorToken = response.ReadBodyToken == body.EnumeratorToken,
            SameEnumeratorReadToken = body.EnumeratorToken == body.LastReadToken,
            RequestedSizes = body.RequestedSizes.ToArray(), ReturnedSizes = body.ReturnedSizes.ToArray(),
            PublishedChunkCount = body.OwnedChunks.Count,
            DistinctOwnedChunkArrays = body.OwnedChunks.Distinct(ReferenceEqualityComparer.Instance).Count(),
            ReadErrorId = trace.ErrorId(body.ReadError),
            Inner = wrapped.Body.Inner.Snapshot(), Outer = wrapped.Outer.Snapshot(),
            AuthoredEvents = trace.Events(), OriginalEvents = trace.Original.Events()
        };
    }
    private static async Task AwaitAcknowledged(Task signal, Task root, Task server, string label)
    {
        Task winner = await Task.WhenAny(signal, root, server).WaitAsync(TimeSpan.FromSeconds(12));
        if (!ReferenceEquals(winner, signal) || !signal.IsCompletedSuccessfully || root.IsCompleted)
            throw new InvalidOperationException("Missing actual pending acknowledgement: " + label);
    }
    private static string[] ExpectedAuthoredEvents(bool innerFault, bool outerFault)
    {
        var rows = new List<string> { "harness:cancel-original-token" };
        foreach (var pair in new[] { (Name: "inner", Fault: innerFault), (Name: "outer", Fault: outerFault) })
        {
            rows.AddRange(new[] { pair.Name + ":dispose-enter", pair.Name + ":publish-pending", pair.Name + ":first-pending-captured",
                pair.Name + ":continuation-registered", "harness:" + pair.Name + "-pending-checkpoint",
                pair.Name + (pair.Fault ? ":release-error" : ":release-success"), pair.Name + ":get-result-enter",
                pair.Name + ":owner-dispose-start", pair.Name + ":owner-dispose-completed",
                pair.Name + (pair.Fault ? ":get-result-error" : ":get-result-success"), pair.Name + ":get-result-exit" });
        }
        rows.AddRange(new[] { "harness:first-root-completed", "harness:release-first-server", "harness:retry-start",
            "retry-inner:dispose-enter", "retry-inner:owner-dispose-start", "retry-inner:owner-dispose-completed",
            "retry-outer:dispose-enter", "retry-outer:owner-dispose-start", "retry-outer:owner-dispose-completed", "harness:retry-completed" });
        return rows.ToArray();
    }
    public static async Task<int> Main(string[] args)
    {
        if (args.Length != 2 || Directory.Exists(args[1])) throw new ArgumentException("Case and fresh report directory required.");
        string id = args[0];
        (bool innerFault, bool outerFault) = id switch { "PC01" => (false, false), "PC02" => (true, false), "PC03" => (true, true), _ => throw new ArgumentException("Unknown case.") };
        Directory.CreateDirectory(args[1]);
        var originalTrace = new NativeHttpBaseline.Trace(); var trace = new AuthoredTrace(originalTrace);
        var server = new NativeHttpBaseline.LoopbackServer(originalTrace);
        var handler = new SocketsHttpHandler { UseProxy = false, AllowAutoRedirect = false, MaxConnectionsPerServer = 1 };
        var client = new HttpClient(handler, disposeHandler: false) { Timeout = Timeout.InfiniteTimeSpan };
        var transport = new CleanupTransport(new NativeHttpBaseline.NativeTransport(client, originalTrace), trace);
        var scope = new RetainedScope(); Observation.Scope = scope;
        using var cancellation = new CancellationTokenSource();
        var innerError = new IOException("authored C10 enumerator cleanup failure");
        var outerError = new IOException("authored C10 response cleanup failure");
        int? innerPreparedId = trace.ErrorId(innerError), outerPreparedId = trace.ErrorId(outerError);
        Task<Early?>? first = null, retry = null; Early? firstResult = null, retryResult = null;
        CleanupResponse? firstResponse = null; Exception? caught = null, fatal = null, retainedReadError = null;
        object? beforeCancel = null, innerPending = null, outerPending = null, afterFirst = null, afterRetry = null;
        int calls = 0; bool emergency = false;
        try
        {
            server.Start();
            calls++; first = C10ClientInput.ReadAsync(transport,
                new HttpRequest("GET", new Uri(server.BaseUri, "first"), ImmutableArray<HttpHeader>.Empty, null, null), scope, cancellation.Token);
            await AwaitAcknowledged(originalTrace.EligiblePendingRead.Task, first, server.Completion, "underlying HTTP read");
            firstResponse = transport.Responses.Single(); NativeHttpBaseline.TrackedEnumerator rawBody = firstResponse.Original.Body!;
            CleanupGate inner = firstResponse.Body!.Inner, outer = firstResponse.Outer;
            beforeCancel = Snapshot(first, firstResponse, scope, trace);
            Check("actual read MoveNext and C10 root all pending", !first.IsCompleted && rawBody.LastReadTask is { IsCompleted: false } && rawBody.LastMoveTask is { IsCompleted: false });
            Check("partial DTO and converter effects precede cancellation", scope.Converter.Calls == 1 && Observation.Instances.Count == 1 && Observation.Instances[0].Value.Number == 103 && Observation.ValueSets == 1 && Observation.BeforeCalls == 1 && Observation.AfterCalls == 0 && Observation.IdSets == 0 && Observation.TailSets == 0);
            Check("16 actual bytes without EOF", rawBody.BytesDelivered == 16 && rawBody.EofReturns == 0);
            Check("same caller token at every actual native boundary", firstResponse.Original.SendToken == cancellation.Token && firstResponse.Original.ReadBodyToken == cancellation.Token && rawBody.EnumeratorToken == cancellation.Token && rawBody.LastReadToken == cancellation.Token);
            Check("no owner cleanup before cancellation", rawBody.DisposeCalls == 0 && firstResponse.Original.DisposeCalls == 0 && inner.PublishCalls == 0 && outer.PublishCalls == 0);
            trace.Event("harness:cancel-original-token"); cancellation.Cancel();
            await AwaitAcknowledged(inner.AwaitRegistered.Task, first, server.Completion, "inner cleanup");
            retainedReadError = rawBody.ReadError;
            trace.Event("harness:inner-pending-checkpoint"); innerPending = Snapshot(first, firstResponse, scope, trace);
            Check("inner actual caller captured Pending", inner.PendingCaptures >= 1 && inner.StatusCalls >= 1);
            Check("inner actual continuation registered once", inner.ContinuationRegistrations == 1 && inner.AwaitRegistered.Task.IsCompletedSuccessfully);
            Check("root remains unfinished at inner checkpoint", !first.IsCompleted);
            Check("inner cleanup not released or consumed", inner.PublishCalls == 1 && inner.ReleaseCalls == 0 && inner.GetResultCalls == 0 && inner.Owner.Calls == 0 && rawBody.DisposeCalls == 0);
            Check("outer cleanup not entered while inner pending", outer.PublishCalls == 0 && firstResponse.DisposeCalls == 0 && firstResponse.Original.DisposeCalls == 0);
            Check("original read error and original token retained before replacement", retainedReadError is OperationCanceledException e && e.CancellationToken == cancellation.Token && rawBody.ActiveMoves == 0 && rawBody.LastReadTask is { IsCompleted: true } && rawBody.LastMoveTask is { IsCompleted: true });
            Check("no further DTO effects during inner wait", scope.Converter.Calls == 1 && Observation.Instances.Count == 1 && Observation.AfterCalls == 0 && Observation.IdSets == 0 && Observation.TailSets == 0);
            inner.Release(innerFault ? innerError : null);
            await AwaitAcknowledged(outer.AwaitRegistered.Task, first, server.Completion, "outer cleanup");
            trace.Event("harness:outer-pending-checkpoint"); outerPending = Snapshot(first, firstResponse, scope, trace);
            Check("outer actual caller captured Pending", outer.PendingCaptures >= 1 && outer.StatusCalls >= 1);
            Check("outer actual continuation registered once", outer.ContinuationRegistrations == 1 && outer.AwaitRegistered.Task.IsCompletedSuccessfully);
            Check("root remains unfinished at outer checkpoint", !first.IsCompleted);
            Check("inner GetResult and original owner completed exactly once", inner.GetResultCalls == 1 && inner.GetResultExits == 1 && inner.Owner.Calls == 1 && inner.Owner.GetResultCalls == 1 && inner.Owner.Completions == 1 && rawBody.DisposeCalls == 1 && rawBody.Closed);
            Check("inner exact prepared failure or normal completion", innerFault ? ReferenceEquals(inner.ThrownError, innerError) && !inner.ReturnedNormally : inner.ThrownError is null && inner.ReturnedNormally);
            Check("outer cleanup still pending before original response owner", outer.PublishCalls == 1 && outer.ReleaseCalls == 0 && outer.GetResultCalls == 0 && outer.Owner.Calls == 0 && firstResponse.Original.DisposeCalls == 0 && firstResponse.Original.MessageDisposeCalls == 0 && firstResponse.Original.RequestDisposeCalls == 0);
            Check("partial DTO and underlying read reference survive both waits", scope.Converter.Calls == 1 && Observation.Instances[0].Value.Number == 103 && ReferenceEquals(retainedReadError, rawBody.ReadError));
            outer.Release(outerFault ? outerError : null);
            try { firstResult = await first.WaitAsync(TimeSpan.FromSeconds(12)); } catch (Exception error) { caught = error; }
            trace.Event("harness:first-root-completed"); afterFirst = Snapshot(first, firstResponse, scope, trace);
            Check("first call returns no DTO", firstResult is null && caught is not null && first.IsCompleted);
            Check("two precreated cleanup errors are distinct from each other and the read error", !ReferenceEquals(innerError, outerError) && !ReferenceEquals(innerError, retainedReadError) && !ReferenceEquals(outerError, retainedReadError));
            Exception? expectedError = outerFault ? outerError : innerFault ? innerError : retainedReadError;
            Check("root propagates exact selected error reference", caught is not null && expectedError is not null && ReferenceEquals(caught, expectedError));
            Check("root state preserves cancellation or becomes cleanup fault", innerFault ? first.IsFaulted && !first.IsCanceled && caught is IOException : first.IsCanceled && !first.IsFaulted && caught is OperationCanceledException cancel && cancel.CancellationToken == cancellation.Token);
            Check("outer exact prepared failure or normal completion", outerFault ? ReferenceEquals(outer.ThrownError, outerError) && !outer.ReturnedNormally : outer.ThrownError is null && outer.ReturnedNormally);
            Check("each cleanup source consumed once", inner.GetResultCalls == 1 && inner.GetResultExits == 1 && outer.GetResultCalls == 1 && outer.GetResultExits == 1 && inner.ReleaseCalls == 1 && outer.ReleaseCalls == 1);
            Check("each original owner has actual completed disposal once", new[] { inner.Owner, outer.Owner }.All(owner => owner.Calls == 1 && owner.GetResultCalls == 1 && owner.Completions == 1 && owner.ReturnedIsCompleted == true && owner.ReturnedIsCompletedSuccessfully == true && owner.Error is null));
            Check("raw response owns one message and request after enumerator", firstResponse.Original.DisposeCalls == 1 && firstResponse.Original.MessageDisposeCalls == 1 && firstResponse.Original.RequestDisposeCalls == 1 && firstResponse.Original.EnumeratorClosedBeforeResponseDispose && rawBody.ActiveMoves == 0);
            trace.Event("harness:release-first-server"); server.ReleaseFirst.TrySetResult(true);
            trace.Event("harness:retry-start");
            calls++; retry = C10ClientInput.ReadAsync(transport,
                new HttpRequest("GET", new Uri(server.BaseUri, "retry"), ImmutableArray<HttpHeader>.Empty, null, null), scope, CancellationToken.None);
            retryResult = await retry.WaitAsync(TimeSpan.FromSeconds(12));
            await server.Completion.WaitAsync(TimeSpan.FromSeconds(12));
            CleanupResponse secondResponse = transport.Responses[1]; NativeHttpBaseline.TrackedEnumerator secondBody = secondResponse.Original.Body!;
            trace.Event("harness:retry-completed"); afterRetry = Snapshot(retry, secondResponse, scope, trace);
            Check("same scope retry succeeds with 203 and complete DTO", retry.IsCompletedSuccessfully && retryResult is not null && retryResult.Value.Number == 203 && retryResult.Id == 7 && retryResult.Tail == 5 && scope.Converter.Calls == 2);
            Check("retained partial and successful DTO are distinct actual references", Observation.Instances.Count == 2 && ReferenceEquals(retryResult, Observation.Instances[1]) && !ReferenceEquals(retryResult, Observation.Instances[0]) && Observation.Instances[0].Value.Number == 103);
            Check("same actual converter options and typeinfo receivers", ReferenceEquals(scope.TypeInfo.Options, scope.Options) && scope.Options.IsReadOnly && ReferenceEquals(scope.Options.GetConverter(typeof(Atom)), scope.Converter) && scope.Converter.ActualOptions.Count == 2 && scope.Converter.ActualOptions.All(x => ReferenceEquals(x, scope.Options)));
            Check("retry owns fresh response reader and actual EOF", !ReferenceEquals(firstResponse, secondResponse) && !ReferenceEquals(rawBody.Reader, secondBody.Reader) && secondBody.BytesDelivered == 32 && secondBody.EofReturns == 1);
            Check("retry original owners each complete once without authored pending gate", secondResponse.Body!.DisposeCalls == 1 && secondResponse.DisposeCalls == 1 && secondBody.DisposeCalls == 1 && secondResponse.Original.DisposeCalls == 1 && secondResponse.Original.MessageDisposeCalls == 1 && secondResponse.Original.RequestDisposeCalls == 1 && secondResponse.Original.EnumeratorClosedBeforeResponseDispose && secondBody.ActiveMoves == 0 && secondResponse.Body.Inner.PublishCalls == 0 && secondResponse.Outer.PublishCalls == 0);
            Check("each wrapper and original has one enumeration per response", transport.Responses.All(x => x.ReadBodyCalls == 1 && x.GetEnumeratorCalls == 1 && x.Original.ReadBodyCalls == 1 && x.Original.GetEnumeratorCalls == 1));
            Check("exactly two native C10 calls and real HTTP requests", calls == 2 && transport.SendCalls == 2 && originalTrace.SendCalls == 2 && server.Requests == 2 && server.ConnectionsClosed == 2 && transport.Responses.Count == 2);
            string[] model = { "ctor:1", "before:1", "convert:1:3:103", "value:1:103", "ctor:2", "before:2", "convert:2:3:203", "value:2:203", "id:2:7", "tail:2:5", "after:2" };
            Check("retained converter model effects exactly match unchanged source", Observation.ModelEvents.SequenceEqual(model));
            Check("complete authored cleanup order matches sealed source sequence", trace.Events().SequenceEqual(ExpectedAuthoredEvents(innerFault, outerFault)));
        }
        catch (Exception error) { fatal = error; Failures.Add("Unexpected pending-cleanup reference failure: " + error); }
        finally
        {
            if (first is { IsCompleted: false })
            {
                emergency = true; cancellation.Cancel();
                var forced = new IOException("Emergency harness unblock after a retained failed observation");
                firstResponse?.Body?.Inner.EmergencyUnblock(forced); firstResponse?.Outer.EmergencyUnblock(forced);
                try { await first.WaitAsync(TimeSpan.FromSeconds(5)); } catch { }
            }
            client.Dispose(); originalTrace.HttpClientDisposeCalls++; handler.Dispose(); originalTrace.HandlerDisposeCalls++;
            try { await server.DisposeAsync(); } catch (Exception error) { Failures.Add("Server owner cleanup failure: " + error); }
        }
        Check("one client handler and server owner cleanup", originalTrace.HttpClientDisposeCalls == 1 && originalTrace.HandlerDisposeCalls == 1 && server.DisposeCalls == 1);
        Check("no emergency instrumentation path used", !emergency);
        object report = new
        {
            Identity = "FS-C10-PENDING-CLEANUP-01/native-authored-two-level-cleanup/1", Id = id,
            Passed = Failures.Count == 0, Failures, Checks, InnerFault = innerFault, OuterFault = outerFault,
            PreparedCleanupErrors = new { InnerId = innerPreparedId, OuterId = outerPreparedId, Distinct = !ReferenceEquals(innerError, outerError) },
            ActualNativeProcesses = 1, ActualC10ClientCalls = calls, ActualHttpRequests = server.Requests,
            ActualGeneratedTargets = 0, NewBclMemberCredit = 0, FixedC10PeRecompiled = false,
            BeforeCancel = beforeCancel, InnerPending = innerPending, OuterPending = outerPending, AfterFirst = afterFirst, AfterRetry = afterRetry,
            Errors = new { UnderlyingRead = Describe(retainedReadError, cancellation.Token, trace), InnerPrepared = Describe(innerError, cancellation.Token, trace),
                OuterPrepared = Describe(outerError, cancellation.Token, trace), RootCaught = Describe(caught, cancellation.Token, trace),
                SameRootAndUnderlying = caught is null || retainedReadError is null ? (bool?)null : ReferenceEquals(caught, retainedReadError),
                SameRootAndInner = caught is null ? (bool?)null : ReferenceEquals(caught, innerError),
                SameRootAndOuter = caught is null ? (bool?)null : ReferenceEquals(caught, outerError),
                SameUnderlyingBeforeAfterRetry = retainedReadError is null || firstResponse?.Original.Body?.ReadError is null ? (bool?)null : ReferenceEquals(retainedReadError, firstResponse.Original.Body.ReadError) },
            Fatal = fatal?.ToString(), EmergencyUnblockUsed = emergency,
            ModelEvents = Observation.ModelEvents.ToArray(), ConverterReads = scope.Converter.ReaderObservations,
            AuthoredEvents = trace.Events(), OriginalEvents = originalTrace.Events(),
            Server = new { BaseUri = server.BaseUri?.ToString(), server.Requests, server.RequestLines, server.ConnectionsClosed, server.DisposeCalls },
            originalTrace.HttpClientDisposeCalls, originalTrace.HandlerDisposeCalls,
            NativeRunnerAssembly = AssemblyPin(Assembly.GetExecutingAssembly()), FixedC10InputAssembly = AssemblyPin(typeof(C10ClientInput).Assembly),
            OriginalJsonProvider = AssemblyPin(typeof(JsonSerializer).Assembly), OriginalHttpProvider = AssemblyPin(typeof(HttpClient).Assembly),
            PublicContracts = AssemblyPin(typeof(IHttpTransport).Assembly),
            Boundary = "Native-only authored C10 wrappers over unchanged original HttpClient adapter source and unchanged fixed C10 PE. Each first-operation cleanup ValueTask is observed Pending by its actual caller and registers a continuation while the root remains incomplete. Original underlying owner status and GetResult are separately observed without blocking an unexpected pending owner. Same-scope retry; no original HttpClient asynchronous-disposal claim, generated execution, new BCL credit, GC/framework registration/pool/OS leak claim."
        };
        string text = JsonSerializer.Serialize(report, new JsonSerializerOptions { WriteIndented = true }) + "\n";
        File.WriteAllText(Path.Combine(args[1], "observed.json"), text);
        var loaded = AppDomain.CurrentDomain.GetAssemblies().Where(x => !x.IsDynamic && !string.IsNullOrEmpty(x.Location)).OrderBy(x => x.Location).Select(AssemblyPin).ToArray();
        File.WriteAllText(Path.Combine(args[1], "loaded-assemblies.json"), JsonSerializer.Serialize(loaded, new JsonSerializerOptions { WriteIndented = true }) + "\n");
        return Failures.Count == 0 ? 0 : 1;
    }
}
```
