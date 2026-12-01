# Original buffered ReadAsync: physical control flow, typed results and shared byte windows

The original Memory ReadAsync component has passed its independent CLR reference, physical admission, ordinary and compact generated execution, and the necessary affected Dispose regression. This article records the complete finite contracts, real failure and correction history, original inputs, actual commands and independent evidence boundaries.

## 1. Component and evidence boundary

This component retains the exact original `NativeC10BodyStream` PE and adds its `ReadAsync(Memory<byte>, CancellationToken)` entry to the previously admitted constructor, DisposeAsync and CanRead roots. The original method controls guard order, chunk acquisition, its backward loop, byte-count selection, field updates, exception handling and completion. The static JavaScript backend translates those admitted bodies. Framework runtime mappings supply the exact selected member contracts; the source adapter supplies controlled chunks and Boolean task outcomes.

The finite profile is `c10-readasync-01`; the private bundle/proof version is `11-c10-readasync`. Public C03 0.2, Contracts 0.4.0 and the explicit typed-identity codec remain unchanged. The original byte-array overload, inherited Stream dispatch, source-backed ValueTask, general managed arrays/Span/MemoryManager and the complete HTTP/serializer client retain separate gates. Existing reference observations constrain this work without granting those capabilities to the current compiler.

### Fixed authority

| Input | Complete authority |
| --- | --- |
| Original business PE | SHA-256 `c55e88525dc6cdcc106fa05f28cafbaf72e4e43bec8aafe90effcfa7ac2ad43e`; MVID `2cb24410-f19a-4757-96e4-2ba8601bb8d3` |
| Original business source | SHA-256 `eec8423f30dbda85389206c6748393fc7cfb0fc35b1df48f8e450d3610fd6f99`; 3,491 bytes |
| Physical CoreLib | SHA-256 `44c059630500c14dff53fea4d8f9fa7b52bc4a2311787ec04d9ec631cfdf1974`; MVID `c12b3b25-0721-492f-92ae-ae6f3dce20c4` |
| Public Contracts DLL | SHA-256 `7d0009720220cb14860aa0a53a1a05526918bbe2c54676f18d4f6f9602be64bc` |

The four selected MethodDefs are `060000c1`, `060000c2`, `060000c3` and `060000c5`. The Read entry's raw signature is `2002151180ed0108151180fd01051180dd`. Its cancellation parameter retains its real Optional/HasDefault flags and Constant metadata; runtime default CancellationToken is a typed value, rather than an untyped null. Complete PE/MVID/token/signature identity selects each root. The request's Builds array is empty.

| Added original body | MethodDef | IL bytes | Instructions | IL SHA-256 |
| --- | --- | ---: | ---: | --- |
| Memory ReadAsync kickoff | `060000c2` | 71 | 23 | `b2a9cbdb2a2ded2a1a8a90f7e0b015fefdd7a7d407d2866d575306c458e7e0b3` |
| Read state machine MoveNext | `060000fa` | 352 | 124 | `2f705554184162251e025057ebb7a055bfbffa819678013fda314d6af193f472` |
| Read state machine SetStateMachine | `060000fb` | 13 | 5 | `47daf9270bef6f095175120959b3ca748a640d368fc782ac83056fc0cd557c7f` |

Together with the five retained constructor/Dispose/CanRead bodies, this gives eight physical bodies, 746 IL bytes and 267 instructions. The two SetStateMachine methods are preserved as original MethodImpl closure; their presence alone supplies no executed-body credit. The optional byte-array overload `060000c4` remains excluded.

## 2. Original control flow and field-location contract

The original Read MoveNext checks ObjectDisposedException.ThrowIf at IL 24, caller cancellation at IL 35 and destination emptiness at IL 46. A closed instance therefore wins over cancellation and empty destination. An open instance checks cancellation before returning zero for empty destination. These outcomes must arise from the original branches and catch, without a host-side precheck that changes exception completion.

The real backedge at IL 223 targets IL 63. Empty chunks traverse this loop until the current window becomes nonempty or the source returns false. Current is read only after true. Once ended is set, later EOF reads do not call MoveNext again. Partial reads replace the retained current header with a slice while preserving backing identity. The source adapter never chooses the read count, writes `_current` or sets `_ended`.

Class-owned `ldflda` instructions address the real `_current` field at IL 205, 240, 257 and 286. The Producer first captures the evaluated receiver reference in a fresh typed local through an immediate `korda.il / receiver.nonnull / 1` operation. The field expression retains the exact physical field and closed owner. Its later Load/Store refers to live storage on that captured object. Capturing the field's current value would produce a detached copy and is insufficient. Readonly permissions, receiver assignability and conservative Throw/Read effects remain checked independently.

The Verifier independently reconstructs physical instruction boundaries, evaluation-stack heights, typed projection and EH membership. Every ordinary block edge in this finite profile has an empty stack on both sides. This permits a real cycle while excluding a stack-carried value or Location at an ordinary join. Catch/finally entries have their physical exceptional stack shape. The graph checks every instruction's unique block ownership, terminator position, successor boundary, complete coverage and reachability. Branches retain equal EH paths; structured entry and leave use their separate physical rules. A finite work queue visits each decoded block once after the independent physical stack analysis, so the backedge is verified rather than unrolled. This profile does not establish arbitrary nonempty-stack joins or escaping managed references.

The pending await stores state and the actual configured Boolean awaiter before registration at IL 130. Resume starts at IL 140, restores and clears the saved awaiter, and reaches GetResult at IL 171. It does not re-enter the initial guards. Thus canceling the caller after suspension does not invent a resume-time cancellation check; the awaited operation's actual outcome controls that continuation. A subsequent call still runs its own original cancellation guard.

The physical try is `[14,306)` with catch `[306,331)`. Failure calls the generic builder's SetException at IL 324; success calls SetResult at IL 346. Both paths write state -2. The real MethodImpl rows `1900000e` and `1900000f` bind MoveNext and SetStateMachine to IAsyncStateMachine. The Runtime resumes the actual selected MoveNext in a fresh frame. No separate host Read state machine supplies the method's control flow or duplicates its catch/completion algorithm.

## 3. Exact value layouts and typed asynchronous results

The five additional physical value families are `Memory<T>`, `ValueTask<T>`, `AsyncValueTaskMethodBuilder<T>`, `ConfiguredValueTaskAwaitable<T>` and its nested awaiter. They join the previous seven families. Each open physical definition preserves every actual instance field, metadata order, readonly flag and layout. Closed uses carry explicit generic arguments without duplicating nominal declarations. All twelve use fieldwise value copying; reference-valued fields retain object identity.

| Added family | Complete runtime field shape |
| --- | --- |
| `Memory<T>` | Object backing, Int32 index, Int32 length |
| `ValueTask<T>` | Object source, T result, Int16 token, Boolean continue-on-captured-context |
| `AsyncValueTaskMethodBuilder<T>` | `Task<T>` task, T result |
| `ConfiguredValueTaskAwaitable<T>` | `ValueTask<T>` value |
| `ConfiguredValueTaskAwaitable<T>.ConfiguredValueTaskAwaiter` | `ValueTask<T>` value |

The finite original call sites close generic builders over Int32, awaited source values over Boolean and memory over Byte. The enumerator closes over `ReadOnlyMemory<Byte>`. Builder Start and AwaitUnsafeOnCompleted preserve their actual generic method arguments, IAsyncStateMachine/ICriticalNotifyCompletion constraints and the exact original state type. A role string or diagnostic type name cannot authorize a different physical member or generic context.

A runtime task records its nominal closed `Task<T>` type, exact result type, state, result, exception, optional cancellation token, continuations and state-machine box. Missing result is represented separately from valid `false` and `0`. Successful completion copies a result according to T. A synchronously completing generic builder stores its result separately from its closed-T success sentinel. An incomplete builder obtains and stores its task before the typed state-machine copy, ensuring the saved builder and returned ValueTask refer to the same task.

The current ValueTask route has either an inline result or a runtime-owned `Task<T>` with token zero. Configured awaitables preserve the value and capture flag. GetResult returns the actual typed result and preserves exception identity. Task-backed cancellation is classified through the admitted nominal OperationCanceledException chain and an exact branded token record. The caller's guard produces OperationCanceledException with the caller token. A canceled source `Task<bool>` produces TaskCanceledException with its distinct source token. Cancellation remains distinguishable from ordinary fault in both outer `ValueTask<int>` and its observer's Task-shaped status.

The generated runner performs one explicit host status/await conversion for each read to compare with the CLR row schema. AsTask-named observation fields do not mean that `ValueTask<T>.AsTask` was compiled. The adapter does not implement the original method, consume expected rows, schedule a replacement state machine or convert false/zero to absence. A private task inventory exposes actual status/result/error/continuation/box state without completing or mutating managed work.

## 4. Shared Byte windows and overlap

Memory and ReadOnlyMemory headers retain the physical Object/index/length fields. Logical Byte windows share an explicitly branded host Byte backing. Copies of headers copy their values while preserving backing identity. A default window has null backing with zero index and length. Length and emptiness read the typed header; Slice validates bounds and creates a new header over the same backing.

CopyTo validates the source and destination windows, snapshots the selected source bytes before writing, and therefore supports overlapping source and destination regions. The original managed code chooses the prefix and computes the remaining slice. Subsequent reads of that retained slice observe any real mutation of the shared backing. Invalid slicing and a short destination use the selected ArgumentOutOfRangeException and ArgumentException contracts; the positive component inputs do not add independent invalid-range execution credit.

The original CLR reference uses real byte[] storage. The generated adapter's branded Byte backing establishes the finite Memory helper contract, rather than general managed array IR, array covariance, Span lifetime, Unsafe, MemoryManager, native/pinned storage or string memory. The exact framework mappings are `RuntimeImplementation` routes. Retained official source informs their algorithms; the corresponding CoreLib method bodies are not thereby compiled into JavaScript.

The source carrier implements both exact enumerable and enumerator interfaces and returns itself from GetAsyncEnumerator. Controls configure inline/pending true or false, ordinary faults, a direct MoveNext throw and a canceled Boolean task. Current publishes only the selected actual chunk. Observers read the original four fields and invoke the original CanRead body; they do not supply ReadAsync results. Distinct caller/source cancellation controls retain their actual source reference in the physical token field.

## 5. Independent reference and complete input definitions

The fourteen-case definition set is fixed at SHA-256 `2993c0c2159fe70c8be2402bc59b98264c44433877e9169f5aed0bd00b1db1b3`. It contains empty destination, guard precedence, empty-chunk looping, partial reads and repeated EOF, pending true/false, fault and direct-throw retry on the same instance, cancellation before/after suspension, distinct source cancellation, and both overlap directions. The preceding thirteen-case preparation remains unexecuted; only the explicit pending-false/zero definition was added before the single native execution.

The first native harness compilation and first original-PE reference process passed. The original fixture was not recompiled. The raw report at SHA-256 `747785d1ecebc951f145f89d158f185261376b5011a9e33821adbf02e0ec8eef` records fourteen constructors, 44 Memory ReadAsync calls, one pre-read Dispose, 192 complete snapshots, 768 original-field reads, 192 CanRead observations, 1,023 window-field reads and 14,494 comparisons. Thirty source moves, fourteen Current accesses and four explicit pending releases occur. Eight localized exception messages are retained as diagnostics; exact nominal types, sentinel identities/messages, ObjectName and token relationships are comparison keys. The assembly snapshot is taken after rows and before final serialization and is not a process-lifetime native-library trace.

The independent native source review passed 39,739 checks over 584 assets. The independent raw review passed 61,206 checks over 605 assets, reconstructing complete observation order and all comparison labels without executing the workload. These review counts are not additional input definitions or CLR executions.

Each generated format compares all complete rows against the sealed definitions and the exact CLR reference; independent passive review reconstructs these comparisons from the original recorded values. The single necessary affected regression retains the five previously accepted Dispose definitions and original CLR output because the shared Task completion/status/await mechanism changed. It uses the current ordinary publication and asserts that all three added Read bodies and all 23 added helper roles remain unentered. It adds no old CLR replay or unrelated historical suite. Current ReadAsync ordinary/compact execution and complete publication equivalence provide the new format evidence.

## 6. Source and build gates already established

The compiler's independently reviewed physical closure contains the complete Protocol, Producer and Verifier sources and build scripts. Source review found one omitted explicit Compile item for the new independent CFG verifier. The author added only that project item, preserved the original preparation, and obtained independent closure before compilation.

Runner/driver source review found that independently passed reports and separately pinned current files did not explicitly prove role-specific review coverage. Both gate preparation and execution now require named compiler-source, actual-build, Runtime/Consumer-source and runner-source reports. Each report directly covers the exact current files of its role. Build coverage includes all three main DLLs and their receipts. Existing native, prior-result, actual-admission, argv, dependency and before/after checks remain required. The original candidate, source preimages, finding and narrow correction are retained. This was a source finding before any P/V or target execution, not an executed malformed-C03 control.

All three first compiler invocations passed with 1,112 reviewed source/evidence pins unchanged. Protocol produced SHA-256 `045deaa80e946e49a9639369d499dd20c3b65aa072ac8328791e4651442a639b`; Producer `11099737a660c6f301fb6921336e3040f4bdb9bee5e1ae78e835f1b905eadfc8`; Verifier `b6951ad228563c976f751d23e75da3644d2e2fdd84fba65e5c8717f7169baf83`. Two CS1701 warnings and one CS9236 informational diagnostic from Producer remain recorded. The separate actual source/reference/binary closure, admission and generated gates are bound below. The first Verifier binary is retained even though a later normal invocation exposed its profile omission.

## 7. First real admission failure and its correction boundary

The first Producer invocation succeeded with 2,123 input pins unchanged. It emitted a 5,645,217-byte original-input candidate, SHA-256 `1081b25865ae5ad68f9d7448a21cbabba2a92c24369f0ee3756cb9c42bffa911`. It contains four entries and two modules with 114 type records, 48 method headers and 35 fields. These are candidate inventory facts; successful emission alone does not establish independent admission.

The first Verifier invocation returned exit 3, category `PROFILE_UNSUPPORTED`, rule `PARAMETER_PROFILE`. All 2,130 pinned inputs stayed unchanged. No canonical acceptance artifact or proof was written. The actual refusal concerns the original ReadAsync cancellation parameter, which is by-value CancellationToken with IsOptional true and NullConstant metadata. It matches physical Param `080000bd`, flags `0x1010`, and Constant `0b000004`, element `0x12`, bytes `00000000`.

The exact physical signature checker had already compared and accepted the parameter's real optional/default metadata. A subsequent general profile condition allowed optional parameters only when the method was a mapped bodyless header. ReadAsync owns an original managed body, so that condition rejected it. The candidate's only other optional parameter is the existing bodyless GetAsyncEnumerator cancellation parameter. This is a Verifier profile integration omission, rather than a changed business fixture or malformed Producer input.

The narrow correction uses an explicitly physically checked, by-value CancellationToken optional/default shape. It does not admit omitted arguments, IsDefaulted calls, arbitrary optional constants or unverified headers. An immutable second Verifier source/binary directory preserves the first source gate, actual binary, build and refusal. Consumer proof trust and stage drivers use new immutable paths for that selected Verifier. Original Protocol/Producer, Runtime, both business runners, the casebook and the first canonical remain unchanged. The correction passed its independent source gate and one actual Verifier rebuild with all 2,206 reviewed input pins unchanged. Its actual source/reference/binary closure passed independently. The second normal Verifier then accepted the original first Producer candidate with 2,258 input pins unchanged, exit 0 and empty stderr. Input and accepted canonical remain exactly `1081b25865ae5ad68f9d7448a21cbabba2a92c24369f0ee3756cb9c42bffa911`. The 8,404-byte proof is SHA-256 `1edbe91298670c6aafc8a9873476a17e33da59654cd859c56db4c1218527f322`, binding 27 actual artifacts: six Protocol sources, thirteen selected Verifier sources and eight fixed binary/project/build/identity roles. The admitted modules retain eight original bodies, 854 expressions and 270 statements. Independent complete admission review then passed 59,672 assertions over 2,286 unique assets: 25,925 stage/proof checks and 33,747 physical/projection checks. It joins 720 origins, 1,518 dependencies, 38 helper contexts, twelve value families, 26 reference policies, 33 CFG labels and four class-field receiver captures. There are 125 unique complete identities at 4,080 occurrences. Static logical-value projection contains 28 copy-required loads, 53 copy-required stores and four explicit copies. The previous five body graphs correspond after the explained scope/type/origin renumbering. These are static inventories, not measured allocations or dynamic copy counts.

## 8. Actual generated execution and independent evidence

The first Consumer using the accepted second Verifier proof and the first ordinary, compact and affected-Dispose targets all exit zero. Consumer's 2,288 input pins and each target's 2,301 pins remain unchanged. Each target additionally checks its own complete 210-path input inventory. There is no new fixture compilation, CLR reference, Producer or Verifier invocation inside these four stages. The retained Node experimental-loader warning is the complete recorded stderr; it is not discarded.

The two-module publication contains four entries, 114 type records, 48 method records, 35 field records, eight original managed bodies and forty bodyless method records. NativeReference owns all eight bodies; CoreLib has no managed body in this publication. The accepted proof binds 27 source/binary/project/build/identity artifacts. The manifest is 1,077,638 bytes, SHA-256 `07fc33f2cc290ffe001f3bc74d4bf37725f7f58451f7ca1cb6e2d389e7edf450`; its exact recipe fingerprint is `06cd41a7c92e1fe9ec55a40ae5c9f635737ee64ef1c74c5ea4f86196b976455a`.

### 8.1 Complete generated behavior

| Observed result | Each Read format | Affected Dispose ordinary |
| --- | ---: | ---: |
| Input definitions | 14 | 5 retained |
| Definition comparisons | 14,494 | 902 |
| Original CLR comparisons | 14,494 | 902 |
| Runtime invariants | 274 | 70 |
| External entries | 251 | 55 |
| Original managed-body entries | 300 | 72 |
| Mapped-helper entries | 772 | 95 |
| Original field reads | 768 | 140 |
| CanRead observations | 192 | 35 |
| Actual async events | 99 | 39 |
| Actual EH events | 149 | 51 |
| Terminal typed Task records | 19 | 8 |
| Failed comparisons | 0 | 0 |

Each Read format executes fourteen constructors, 44 Memory ReadAsync calls and one Dispose setup. It records 192 complete four-field snapshots and 1,023 Memory-window fields, thirty MoveNext requests, fourteen Current accesses and four explicit pending releases. Thirty of the 32 configured source steps are consumed. The three newly admitted Read bodies are preserved; the Read SetStateMachine and retained Dispose SetStateMachine are unentered. Six distinct original bodies actually execute.

The ordinary and compact Read results have forty top-level properties. The complete raw JSON values of all 39 properties other than Format are byte-identical. The independent behavior reader reconstructs every complete row, comparison label, operation, cumulative before/after snapshot, exception and token relationship, window mutation, Task identity and full async/EH event sequence. This is fourteen definitions executed in two formats, rather than 28 new definitions.

The Runtime creates one frame for each actual body/helper entry: 300 + 772 = 1,072 for Read and 72 + 95 = 167 for Dispose. All 49 actual Read EH activation frame IDs and all seventeen Dispose activation frame IDs agree with the independently derived expected call order and frame numbering. The raw results do not contain a separate enter/leave trace for every call. The model's complete call sequence is an expected sequence constrained by actual counts, snapshots and EH frame IDs; it is not a newly recorded full per-call trace. Endpoint frame stacks are recorded empty. All 99/149 Read and 39/51 Dispose async/EH events, and all nineteen/eight typed Task records, are complete actual arrays and are independently compared field-for-field in order.

Four Read pending operations each capture, resume and release one typed state-machine box. Their final states have no pending Task, active box or continuation; the independent reader checks all Task records, including success sentinels. Diagnostic task inventory intentionally retains completed records and establishes neither garbage collection nor absence of allocations. Fresh managed/EH frames at continuation entry are checked through the recorded context and activation identities.

The affected Dispose target reuses the five existing definitions and original CLR reference without rerunning CLR. Its seventy invariants comprise the previous sixty plus ten affected-scope checks. Every added Read body and all 23 added helper roles have zero entries. The shared Task mechanism changed, which is why this existing path receives one necessary ordinary regression. The current Read compact run and complete publication equivalence cover the newly emitted compact output; no unrelated older suite or old compact target is replayed.

The fourteen complete definition intents are:

| Input | Exact intended distinction |
| --- | --- |
| `C10-READ-01` | Empty destination does not acquire a chunk or consume an existing current window. |
| `C10-READ-02` | Closed wins over canceled token and empty destination; both reads retain disposed state. |
| `C10-READ-03` | An open stream checks cancellation before the empty-destination return. |
| `C10-READ-04` | Two empty chunks traverse the original loop; partial reads retain a live window, then repeated EOF stops acquisition. |
| `C10-READ-05` | Inline false sets ended without reading Current; repeated EOF returns zero. |
| `C10-READ-06` | Pending Boolean true publishes Current only after explicit release; its remainder is read without another MoveNext. |
| `C10-READ-07` | Already-faulted source preserves its sentinel and the same stream retries successfully. |
| `C10-READ-08` | A direct MoveNext throw is caught by the original async body, followed by same-instance retry and buffered remainder. |
| `C10-READ-09` | Pending source fault preserves sentinel identity and permits the same instance to retry. |
| `C10-READ-10` | Cancellation after suspension is not an invented resume guard; the next call checks it before consuming buffered bytes. |
| `C10-READ-11` | A canceled `Task<bool>` yields canceled `ValueTask<int>`/`Task<int>` with the source token; a noncanceled caller can retry. |
| `C10-READ-12` | Forward overlapping CopyTo shares the actual byte[]; the retained remainder sees the overlapping mutation. |
| `C10-READ-13` | Backward overlapping CopyTo shares the actual byte[] and preserves the unconsumed tail. |
| `C10-READ-14` | Pending Boolean false and Int32 zero are real typed results; repeated EOF never asks the source again. |

### 8.2 Complete publication and actual loading

The independent publication reader compares both entire ordinary/compact module token streams after the declared string decoding and terminal-semicolon normalization. It joins all descriptors and C03 inventories to the accepted bundle. The NativeReference module has 20,789 normalized tokens and CoreLib 12,102. This is complete lexical comparison for the bounded grammar of these emitted files; the reviewer does not run Babel or another JavaScript parser.

After the two declared recipe substitutions, Runtime template/output have 21,009/20,995 normalized tokens. The only difference is seven individually identified redundant parenthesis pairs. Six forms retain the earlier reviewed policy. The seventh is the conjunction `resultType.name!=='Void'&&type.args[0].key!==resultType.key` as an operand of `||`; its priority and short-circuit order remain unchanged. Required inner-disjunction parentheses in the host-field-write condition remain present. There is no rule that ignores parentheses generally. The separate 27,283-assertion inspection is not added again to the main publication count.

| Actual process | ESM disk and returned-source matches | CommonJS disk-only matches | Builtins | Resolution edges |
| --- | ---: | ---: | ---: | ---: |
| Consumer | 12 | 1 | 5 | 24 |
| Read ordinary | 5 | 0 | 6 | 12 |
| Read compact | 5 | 0 | 6 | 12 |
| Affected Dispose ordinary | 5 | 0 | 6 | 12 |

All eleven Babel-related packages and their 165 content files match the sealed installed closure. The Consumer's CommonJS jsesc record has null returned-source bytes, so only exact disk-hash evidence is claimed for that file. Builtin edges are observed and the Node executable is pinned; their internal source is not separately captured. The 6,036-byte typed identity module is byte-identical to the preceding component.

| Publication file role | Previous component bytes | Current component bytes |
| --- | ---: | ---: |
| manifest | 535,154 | 1,077,638 |
| runtime | 91,382 | 113,471 |
| identity | 6,036 | 6,036 |
| NativeReference/ordinary | 291,109 | 632,007 |
| NativeReference/compact | 271,306 | 584,966 |
| System.Private.CoreLib/ordinary | 270,485 | 572,326 |
| System.Private.CoreLib/compact | 260,911 | 554,175 |
| **Seven-file total** | **1,726,383** | **3,540,619** |

The canonical artifact separately grows from 2,338,627 to 5,645,217 bytes and the proof from 7,893 to 8,404. This component adds a Read root, three original bodies and 23 helper roles. The size inventory compares these different scopes and supplies no optimization, heap, allocation, GC, compression, latency or throughput conclusion.

### 8.3 Independent reviews, corrections and author boundaries

The independent generated behavior report passes 168,053 assertions over 2,345 assets. The separate publication/loader report passes 264,045 over 330. Their 432,098 assertion records are joined by 23,800 provenance/stability assertions into a 455,898-record ledger covering 2,388 unique assets, with no open finding. The root author performed the final join and authored Runtime/Consumer/runner changes; its join inherits the independent semantic reviews and does not self-certify those implementations. These counts are passive assertions, not distinct cases or target processes, and inherited source/native/admission checks are not counted again.

The behavior reviewer did not author the current Runtime, Consumer, Read runner or Read native harness. It inherits the codec and historical Dispose CLR through their separate independent authorities. The publication reviewer authored Protocol/Producer and the predecessor Dispose runner, so its independent scope is actual Consumer output, emitted Runtime fidelity, packages and captured loading; it inherits compiler/admission and runner semantics from the named independent reports. The formal article reviewer likewise inherits independent evidence for any implementation or native harness it authored. Preparation reports are not substituted for independent gates.

The first new behavior reader stopped on its handling of historical driver pins: it incorrectly compared the old gate's driver hashes against current original paths. The corrected passive reader uses the peer's exact preserved preimages for those explicitly mapped historical assets and checks every current role asset normally. Both reader versions and the failure remain retained. Earlier admission-reader corrections preserve equal-offset initialization/ldloca order and catch-seed Exception/Value representation. These are passive interpretation corrections, not target failures or malformed-control coverage; no workload is rerun for them.

Two frozen source/build reports have counters written before their last pin assertions. The second Verifier source report contains 11,504 complete passing records while its stored scalar says 11,499; the second build report contains 9,803 while its scalar says 9,801. An explicit readback explains the added five/two assertions. Neither report, the historical source gate nor its hashes were rewritten. Admission authority depends on passed records and exact asset coverage, not the stale scalar. The table below uses complete record counts where shown.

| Independent authority | Passing records / assets | SHA-256 |
| --- | ---: | --- |
| Native full source | 39,739 / 584 | `a785df5c7a6e9d5a9909f67615f25f9cb43ef9c398bfa6d2570256e07cfbf018` |
| Native complete raw | 61,206 / 605 | `554f788213ceb615583157ebe380670d92768814437851f7e4d9e5fd080f3801` |
| Compiler initial source | 3,890 / 1,112 | `ae314fe39468fe73bcba83812d31cb53967eb06d06be4d90a390aeec0309ccbb` |
| Three initial builds | 4,343 / 1,211 | `132b9b7d3bd15da08fccc3c8b139a3d88652bce965087f3e3f0990c29d415fcf` |
| Initial Runtime/Consumer source | 289 / 40 | `d9a0728f5d391c2aa4c2d1eca30c3fc439e0995e32e7d3f074f2cc7b99f7033e` |
| Role-specific gate correction | 163 new / 56 | `ed2b85beb220261d7c39dc1949661c4447535a7f9003460b1f692bd182532ded` |
| Full current runner source | 5,644 / 1,816 | `9ed3116ae47c16abdedba292be35f52e138c3ef20cbf7a6ab649d44f210bf868` |
| First normal refusal | 8,580 / 2,137 | `067e3f023f52980cd66371aadd2f19272933882c9551001e29738b7600ecde59` |
| Second Verifier source | 11,504 / 2,206 | `cb255af642bc5c75cc035844f1d1c48e41f98b2fbbf15c76955414909331eccf` |
| Second actual build | 9,803 / 2,236 | `589214abf1aec8b3c3832f9faac6dc3fab2d3d77f9603a8498a2432915194972` |
| Immutable Consumer/driver delta | 185 new / 75 | `ca3fbb478e23fbb2c536cd7aada731378e6624373f7a2351a593a3dcf0a3d74e` |
| Immutable runner gate delta | 235 new / 83 | `0e5a5de2e1e435020da29db67606bc753f65fa5d19e6e047470e3eb604d9ba33` |
| Complete physical projection | 33,747 / 2,241 | `671956230a1e93d31f7d9dc2855d85843b09d5beee64c825a21b17922cce1380` |
| Complete admission join | 59,672 / 2,286 | `d97a4a9cd5c91d4e7df35bbf5ace16eb32cc220da092125e986291ab8f36ff1b` |
| Complete generated behavior | 168,053 / 2,345 | `223840336d0dd90cc052d7d3bcc81125a4efc6f639f9f84318c4a62fa3bb70b1` |
| Publication and actual loading | 264,045 / 330 | `0d62bebb1a9b41406b665533a65711a4bd58aab1b1dfdd582500fbda7e798a31` |
| Final provenance join | 455,898 including peers / 2,388 | `d0d49a2dc3de8c439ae20bd5708c06e1b3c5a47c95fb5a35004684b795c8ee20` |

The first-refusal review passes its diagnosis while admission remains false at that historical stage. Source delta counts inherit, rather than replay or recount, the preceding full-source review. Frozen counter readback is `efce502dd1b13dfd4c712a0b0ae0da9b9cb2cb6b21a98b8668259019d3268ddd`; the frame-evidence clarification is `3280ce98b0c6e4ef277a67a8eee459e25e35899b4a6cf148dd01845ed6ccd228`. Both preserve the existing reports and workloads.

### 8.4 Exact retained artifacts

| Artifact | Bytes | SHA-256 |
| --- | ---: | --- |
| Original PE | 66,560 | `c55e88525dc6cdcc106fa05f28cafbaf72e4e43bec8aafe90effcfa7ac2ad43e` |
| Original C10 business source | 3,491 | `eec8423f30dbda85389206c6748393fc7cfb0fc35b1df48f8e450d3610fd6f99` |
| Read definitions | 499,582 | `2993c0c2159fe70c8be2402bc59b98264c44433877e9169f5aed0bd00b1db1b3` |
| Native input definition | 8,490 | `1113087d0c93104c67b4af07063b4b5a492e2d63f969d531c2108e95bcf68ad3` |
| Read CLR raw result | 1,856,288 | `747785d1ecebc951f145f89d158f185261376b5011a9e33821adbf02e0ec8eef` |
| Original-input request | 3,311 | `6d5b8701089cb8f760630c081b9796aee27646b2d27b625945eb9bdf1581c353` |
| canonical | 5,645,217 | `1081b25865ae5ad68f9d7448a21cbabba2a92c24369f0ee3756cb9c42bffa911` |
| proof | 8,404 | `1edbe91298670c6aafc8a9873476a17e33da59654cd859c56db4c1218527f322` |
| manifest | 1,077,638 | `07fc33f2cc290ffe001f3bc74d4bf37725f7f58451f7ca1cb6e2d389e7edf450` |
| runtime | 113,471 | `66783d27fac40c518b95319d467db1553e265c41913e5d2de114d631ba6b2409` |
| identity | 6,036 | `128c7e7a4bf24938f76009bb71476d0e9b921b75bf6f1994df2cadd9656b5ac7` |
| NativeReference/ordinary | 632,007 | `5d0e755378a2fa23e5c28104bfe252d9116dbbef0971b4a4c8a7a9c80ac6390d` |
| NativeReference/compact | 584,966 | `b492d62cf76c4d3b3924e3860cd1e4ae2f1f4a4d39f928f5e00f3a480b30911e` |
| System.Private.CoreLib/ordinary | 572,326 | `07babc84e64373aee5c86b03ce60dd0acc38ce60e05bdb562d8fc88b12348c7a` |
| System.Private.CoreLib/compact | 554,175 | `facc11dad062f9c8e42fe08519dea075a13274517d9749975143a6ac4abeb478` |
| Read ordinary raw | 75,037,359 | `c2e056f5966acc89dfabe3a29eaf9f74b1c697cf6c10934ae13cc72dd1904522` |
| Read compact raw | 75,037,358 | `81d1a0e9574a76ff22e85ba695db635c9cf6d95ab05c9cc93096495aaaadf676` |
| Affected Dispose ordinary raw | 4,063,943 | `acf7f771047b13601453547607668e93fd4319694e556232264fb79ec1bf9733` |

The actual Node executable is v24.22.3, SHA-256 `acbe4b8d9153b841ed0697cbfc4f93e767386620edb745ab9358306c0a6f31aa`. Compilation uses SDK 11.0.100; the reference runs on runtime 11.0.0 with roll-forward disabled. Complete response files, source/reference assemblies, runtime configs, binary hashes and pre/post execution inventories are bound by the independent reviews. The temporary implementations, harnesses, generated modules, binaries, raw results, reader/session reports and upstream copies remain outside the formal repositories.

### 8.5 Actual executed command vectors

The following arrays are taken directly from actual receipts. They record five compilations (one new reference harness, three first core builds and one corrected Verifier), one original-PE CLR reference and seven admission/publication/target processes (Producer, failed first Verifier, accepted second Verifier, Consumer and three generated targets). They are historical executed commands, not additional planned execution credit. The reviewed drivers require immutable input seals and fresh attempt paths. A future deliberate reproduction must use a fresh output directory and newly reviewed input seals; these existing attempts must not be overwritten. None recompiles the original fixture.

**Original-PE reference: 01-compile-harness**

```json
[
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll",
  "-noconfig",
  "@/workspace/scratch/fb50e887a06b/research/c10-readasync-reference-next-02/attempt-01/compile.rsp"
]
```

**Original-PE reference: 02-same-pe-reference**

```json
[
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-reference-next-02/attempt-01/bin/NativeReadReference.dll",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-reference-next-02/input-definition.json",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-reference-next-02/attempt-01/observed.json"
]
```

**Actual compilation: protocol**

```json
[
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll",
  "/noconfig",
  "@/workspace/scratch/fb50e887a06b/research/c10-readasync-core-01/protocol/compile.rsp"
]
```

**Actual compilation: producer**

```json
[
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll",
  "/noconfig",
  "@/workspace/scratch/fb50e887a06b/research/c10-readasync-core-01/producer/compile.rsp"
]
```

**Actual compilation: verifier**

```json
[
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll",
  "/noconfig",
  "@/workspace/scratch/fb50e887a06b/research/c10-readasync-core-01/verifier/compile.rsp"
]
```

**Actual compilation: verifier-02**

```json
[
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll",
  "/noconfig",
  "@/workspace/scratch/fb50e887a06b/research/c10-readasync-core-01/verifier-02/compile.rsp"
]
```

**Actual stage: producer attempt 01**

```json
[
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-core-01/producer/bin/Release/net11.0/Producer.dll",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-generated-next-01/request.json",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-generated-next-01/producer-attempt-01/import"
]
```

**Actual stage: verifier attempt 01**

```json
[
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-core-01/verifier/bin/Release/net11.0/Verifier.dll",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-generated-next-01/producer-attempt-01/import/canonical.json",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-generated-next-01/verifier-attempt-01/verified"
]
```

**Actual stage: verifier attempt 02**

```json
[
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-core-01/verifier-02/bin/Release/net11.0/Verifier.dll",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-generated-next-01/producer-attempt-01/import/canonical.json",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-generated-next-01/verifier-attempt-02/verified"
]
```

**Actual stage: consumer attempt 01**

```json
[
  "/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node",
  "--experimental-loader",
  "/workspace/scratch/fb50e887a06b/research/native-callable-affected-01/execution/capture-loader.mjs",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-core-01/consumer-02.mjs",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-generated-next-01/verifier-attempt-02/verified/canonical.c03.json",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-generated-next-01/consumer-attempt-01/publication",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-generated-next-01/verifier-attempt-02/verified/proof.json"
]
```

**Actual stage: ordinary attempt 01**

```json
[
  "/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node",
  "--experimental-loader",
  "/workspace/scratch/fb50e887a06b/research/native-callable-affected-01/execution/capture-loader.mjs",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-generated-next-01/run-generated.mjs",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-generated-next-01/consumer-attempt-01/publication/manifest.json",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-generated-next-01/verifier-attempt-02/verified/canonical.c03.json",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-generated-next-01/verifier-attempt-02/verified/proof.json",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-reference-next-02/cases.json",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-reference-next-02/attempt-01/observed.json",
  "ordinary",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-generated-next-01/ordinary-attempt-01/observed.json"
]
```

**Actual stage: compact attempt 01**

```json
[
  "/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node",
  "--experimental-loader",
  "/workspace/scratch/fb50e887a06b/research/native-callable-affected-01/execution/capture-loader.mjs",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-generated-next-01/run-generated.mjs",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-generated-next-01/consumer-attempt-01/publication/manifest.json",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-generated-next-01/verifier-attempt-02/verified/canonical.c03.json",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-generated-next-01/verifier-attempt-02/verified/proof.json",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-reference-next-02/cases.json",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-reference-next-02/attempt-01/observed.json",
  "compact",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-generated-next-01/compact-attempt-01/observed.json"
]
```

**Actual stage: dispose-ordinary attempt 01**

```json
[
  "/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node",
  "--experimental-loader",
  "/workspace/scratch/fb50e887a06b/research/native-callable-affected-01/execution/capture-loader.mjs",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-generated-next-01/run-dispose-affected.mjs",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-generated-next-01/consumer-attempt-01/publication/manifest.json",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-generated-next-01/verifier-attempt-02/verified/canonical.c03.json",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-generated-next-01/verifier-attempt-02/verified/proof.json",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-reference-next-01/cases.json",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-reference-next-01/attempt-01/observed.json",
  "ordinary",
  "/workspace/scratch/fb50e887a06b/research/c10-readasync-generated-next-01/dispose-ordinary-attempt-01/observed.json"
]
```

For all four Node processes, `KORDA_CORE_LOAD_LOG` selects the distinct captured loader-log path bound by that process gate. Before/after pins, loader environment, working directory, timeout and complete stdout/stderr are part of the execution evidence; argv alone is not treated as full process provenance.



## 9. Exact selected framework member contract

The 23 added physical mappings below join the unchanged fifteen existing roles. Every provider MethodDef and declaring TypeDef belongs to the fixed CoreLib authority above. Closed type/method arguments at the original call site remain part of the binding. Effects abbreviations are R=Read, W=Write, A=Allocate, T=Throw, H=HostCall and S=Suspend. All mappings retain authority `korda.async`, version 1, ABI 0.3, Managed boundary, full current Runtime source hash and exact member-set hash.

| MethodDef | Owner TypeDef | Role | Raw signature | Effects |
| --- | --- | --- | --- | --- |
| `060080cf` | `0200070f` | `generic-asyncvt.create` | `000015119c3c011300` | None |
| `060080d0` | `0200070f` | `generic-asyncvt.start` | `30010101101e00` | RWATH |
| `060080d4` | `0200070f` | `generic-asyncvt.task` | `200015119138011300` | RWAT |
| `060080d2` | `0200070f` | `generic-asyncvt.set-result` | `2001011300` | RWATH |
| `060080d3` | `0200070f` | `generic-asyncvt.set-exception` | `20010112816c` | RWATH |
| `060080d1` | `0200070f` | `generic-asyncvt.set-state-machine` | `200101129d30` | RT |
| `060080d6` | `0200070f` | `generic-asyncvt.await-unsafe` | `30020201101e00101e01` | RWATHS |
| `0600432d` | `0200044e` | `generic-valuetask.configure-await` | `200115119ce401130002` | R |
| `0600816c` | `02000739` | `generic-configured-vt.get-awaiter` | `200015119ce8011300` | R |
| `0600816e` | `0200073a` | `generic-configured-vt-awaiter.is-completed` | `200002` | RTH |
| `0600816f` | `0200073a` | `generic-configured-vt-awaiter.get-result` | `20001300` | RWTH |
| `0600a412` | `02000a94` | `async-enumerator.move-next` | `2000151191380102` | RWATH |
| `0600a413` | `02000a94` | `async-enumerator.current` | `20001300` | RWTH |
| `06001cc4` | `02000176` | `object-disposed.throw-if` | `000201021c` | RAT |
| `06003ab2` | `0200033c` | `cancellation-token.throw-if-canceled` | `200001` | RAT |
| `06001aad` | `02000159` | `memory.is-empty` | `200002` | R |
| `06001aac` | `02000159` | `memory.length` | `200008` | R |
| `06001d9d` | `0200018c` | `readonly-memory.is-empty` | `200002` | R |
| `06001d9c` | `0200018c` | `readonly-memory.length` | `200008` | R |
| `06001da0` | `0200018c` | `readonly-memory.slice-range` | `2002151186300113000808` | RT |
| `06001da2` | `0200018c` | `readonly-memory.copy-to` | `20010115118564011300` | RWT |
| `06001d9f` | `0200018c` | `readonly-memory.slice-start` | `20011511863001130008` | RT |
| `060005dd` | `0200006b` | `math.min-int32` | `0002080808` | None |

The seven opaque runtime reference definitions comprise the retained Stream, MarshalByRefObject, Task, `Task<T>`, CancellationTokenSource and GC plus Math. Thirteen exact exception definitions comprise the previous eight plus ObjectDisposedException, OperationCanceledException, TaskCanceledException, ArgumentException and ArgumentOutOfRangeException. The runtime reference, value and interface declarations retain their selected physical direct InterfaceImpl metadata. Exception declarations retain exact nominal identity, base chains and Identity policies, while their fields, interfaces and layout remain opaque and empty in this profile. Only the exact mapped ObjectDisposedException.ThrowIf header may occur on its otherwise opaque exception declaration. No exception constructor, physical exception-interface capability or framework body is invented.

### Mature source references

The retained source baseline is dotnet/runtime commit `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`. Its exact source copies inform the member algorithms and remaining source-backed boundary. It is distinct from the physical .NET 11 CoreLib binary authority used for signatures, layout and IL. No reproducible rebuild equivalence is assumed.

| Source | Retained source SHA-256 | Contract use |
| --- | --- | --- |
| [ConfiguredValueTaskAwaitable.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Runtime/CompilerServices/ConfiguredValueTaskAwaitable.cs) | `619f7d411544cad14cb9c5a752ea784e652b798d65ff1faafd05966f2f1b8b0c` | Configured value/awaiter ownership and GetResult |
| [AsyncMethodBuilderCore.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Runtime/CompilerServices/AsyncMethodBuilderCore.cs) | `e0e2b707e6f7a05060f5feb9062e125cb634d4d95259cf5db0930e3de82f54f6` | Original MoveNext entry and state-machine execution context |
| [AsyncTaskMethodBuilderT.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Runtime/CompilerServices/AsyncTaskMethodBuilderT.cs) | `3e780aae5a90604d6b15585ad64857d3be51d8ee26de19aac11c91d60c7db2b5` | Task-backed state-machine box, continuation and cancellation completion |
| [ValueTask.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Threading/Tasks/ValueTask.cs) | `41fba7ab6350a0a24a5025a456d0b213a0a2be5e1035a08d9fe02132927e3fc1` | Inline result versus Task/source representation and status |
| [ReadOnlyMemory.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/ReadOnlyMemory.cs) | `c19b25038fdf0abf70658aed8979dd83e9ca11e27f5b3df68950e8ecb40d879e` | Shared header, slicing and CopyTo contract |
| [AsyncValueTaskMethodBuilderT.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Runtime/CompilerServices/AsyncValueTaskMethodBuilderT.cs) | `ed6d3cfce28a908e4704af54c42b83e78339f233df99419dd2cce16aa8c2d7a0` | Inline result, task publication and SetResult/SetException |
| [IValueTaskSource.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Threading/Tasks/Sources/IValueTaskSource.cs) | `0f8c83c4e23f3bd0579e710bb861e246b7dcdf82ac88f62de2f689116e3d14d9` | Remaining versioned source/registration boundary; not current support |
| [IAsyncEnumerator.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Collections/Generic/IAsyncEnumerator.cs) | `72eeb0c0f99cd0ec6cccf446885ba2b751042625bd1252e065f13ecadb0e8a9f` | MoveNextAsync/Current/Dispose contract |

## 10. Remaining implementation obligations

This result establishes only the selected original PE, four entry roots, eight imported bodies, 38 exact runtime mappings and fourteen controlled Read inputs with the necessary retained Dispose regression. It advances the original buffered read component through native reference, current Producer/Verifier and both generated formats. It does not establish the full inherited Stream/byte-array overload, general dispatch, managed arrays/Span/MemoryManager, source-backed IValueTaskSource, arbitrary Task schedulers or execution contexts, full HTTP/serializer/client closure, allocation/GC or performance behavior.

The selected framework methods remain exact `RuntimeImplementation` contracts in this publication. Even the eight-byte physical `Math.Min(Int32, Int32)` leaf is still a mapping here. Importing that official managed body requires a separate physical body/dependency route, full signed-Int32 branch projection and direct native/generated evidence; the previously admitted helper cannot supply that credit. Other Memory getters and generic builder leaves retain their own generic layout, context and runtime-anchor obligations. Paused generic-constructor and screened malformed-input lanes remain paused.

The formal implementation plan retains 75 `planned_candidate` tasks, `implementation_authorized=false`, 74 start edges, 438 acceptance edges, 506 distinct edges, longest path twenty and the 529-key/524-row BCL-credit union. This research adds contracts, exact inputs and reviewed conclusions. It grants no product implementation, main merge, package release or deployment authority.

## 11. Complete business source and execution definitions

The following complete fences retain the exact original business source, all fourteen positive definitions and the exact current original-input request. They contain no temporary compiler, Verifier, Runtime, harness or runner implementation. The original PE remains fixed; source inclusion does not imply recompilation in this round.

# Complete original business and finite input definitions

These are complete original business and input definitions. Historical source comments retain their original wording; later execution is established by the separately recorded actual receipts. No temporary harness, runtime, compiler or runner implementation appears here.

## Original business source

Exact source SHA-256 `eec8423f30dbda85389206c6748393fc7cfb0fc35b1df48f8e450d3610fd6f99`; 3,491 bytes.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Text.Json;
using System.Threading;
using System.Threading.Tasks;
using Korda.JavaScript.Wire;

namespace RetainedReadNext01;

// Concrete future combined input, compiled for source/metadata only in this
// reconstruction stage. It is not executed or admitted as generated code.
// The public C10 SendAsync really returns ValueTask<HttpResponse>, not Task.
public static class C10ClientInput
{
    public static async Task<Early?> ReadAsync(IHttpTransport transport, HttpRequest request,
        RetainedScope retained, CancellationToken cancellation)
    {
        HttpResponse response = await transport.SendAsync(request, cancellation).ConfigureAwait(false);
        try
        {
            await using var bytes = new NativeC10BodyStream(response.ReadBodyAsync(cancellation), cancellation);
            return await JsonSerializer.DeserializeAsync(bytes, retained.TypeInfo, cancellation).ConfigureAwait(false);
        }
        finally { await response.DisposeAsync().ConfigureAwait(false); }
    }
}

// Native-only bridge to the original STJ Stream entry. It does not implement
// a generated JSON codec, DTO body, Fetch adapter, or C10 ownership verifier.
internal sealed class NativeC10BodyStream : Stream
{
    private readonly IAsyncEnumerator<ReadOnlyMemory<byte>> _source;
    private ReadOnlyMemory<byte> _current;
    private bool _ended, _closed;
    internal NativeC10BodyStream(IAsyncEnumerable<ReadOnlyMemory<byte>> source, CancellationToken cancellation) =>
        _source = source.GetAsyncEnumerator(cancellation);
    public override async ValueTask<int> ReadAsync(Memory<byte> destination, CancellationToken cancellation = default)
    {
        ObjectDisposedException.ThrowIf(_closed, this);
        cancellation.ThrowIfCancellationRequested();
        if (destination.IsEmpty) return 0;
        while (_current.IsEmpty && !_ended)
        {
            if (!await _source.MoveNextAsync().ConfigureAwait(false)) _ended = true;
            else _current = _source.Current;
        }
        int count = Math.Min(destination.Length, _current.Length);
        _current.Slice(0, count).CopyTo(destination);
        _current = _current.Slice(count);
        return count;
    }
    public override async ValueTask DisposeAsync()
    {
        if (_closed) return;
        _closed = true; _current = default;
        await _source.DisposeAsync().ConfigureAwait(false);
        GC.SuppressFinalize(this);
    }
    public override Task<int> ReadAsync(byte[] buffer, int offset, int count, CancellationToken cancellation) =>
        ReadAsync(buffer.AsMemory(offset, count), cancellation).AsTask();
    public override bool CanRead => !_closed;
    public override bool CanSeek => false;
    public override bool CanWrite => false;
    public override long Length => throw new NotSupportedException();
    public override long Position { get => throw new NotSupportedException(); set => throw new NotSupportedException(); }
    public override void Flush() => throw new NotSupportedException();
    public override int Read(byte[] buffer, int offset, int count) => throw new NotSupportedException();
    public override long Seek(long offset, SeekOrigin origin) => throw new NotSupportedException();
    public override void SetLength(long value) => throw new NotSupportedException();
    public override void Write(byte[] buffer, int offset, int count) => throw new NotSupportedException();
}
```

## Fourteen exact ReadAsync definitions

Exact source SHA-256 `2993c0c2159fe70c8be2402bc59b98264c44433877e9169f5aed0bd00b1db1b3`; 499,582 bytes.

```json
{
  "Identity": "c10-readasync-reference-next-02/source-defined-fourteen-components/2",
  "OriginalPeSha256": "c55e88525dc6cdcc106fa05f28cafbaf72e4e43bec8aafe90effcfa7ac2ad43e",
  "ReadEntryMethodDef": "0x060000c2",
  "Definitions": 14,
  "Cases": [
    {
      "Id": "C10-READ-01",
      "Intent": "Empty destination does not acquire a chunk or consume an existing current window.",
      "CloseBeforeReads": false,
      "ReadTokenInitiallyCanceled": false,
      "SourceTokenInitiallyCanceled": false,
      "Backings": {
        "chunk": [
          199,
          11,
          12,
          13,
          198
        ],
        "destination-1": [
          201,
          202
        ],
        "destination-2": [
          201,
          204,
          202
        ],
        "destination-3": [
          201,
          202
        ],
        "destination-4": [
          201,
          204,
          204,
          204,
          204,
          202
        ],
        "destination-5": [
          201,
          204,
          204,
          202
        ]
      },
      "SourceSteps": [
        {
          "Kind": "inline-true",
          "Window": {
            "Backing": "chunk",
            "Offset": 1,
            "Length": 3
          }
        },
        {
          "Kind": "inline-false",
          "Window": null
        }
      ],
      "Reads": [
        {
          "Destination": {
            "Backing": "destination-1",
            "Offset": 1,
            "Length": 0
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-2",
            "Offset": 1,
            "Length": 1
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-3",
            "Offset": 1,
            "Length": 0
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-4",
            "Offset": 1,
            "Length": 4
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-5",
            "Offset": 1,
            "Length": 2
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        }
      ],
      "Expected": {
        "Id": "C10-READ-01",
        "Operations": [
          {
            "Ordinal": 1,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-1",
              "RawIndex": 1,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 0,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-1",
              "RawIndex": 1,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            }
          },
          {
            "Ordinal": 2,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 1,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                11
              ]
            }
          },
          {
            "Ordinal": 3,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-3",
              "RawIndex": 1,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 0,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-3",
              "RawIndex": 1,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            }
          },
          {
            "Ordinal": 4,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-4",
              "RawIndex": 1,
              "RawLength": 4,
              "Length": 4,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204,
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 2,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-4",
              "RawIndex": 1,
              "RawLength": 4,
              "Length": 4,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                12,
                13,
                204,
                204
              ]
            }
          },
          {
            "Ordinal": 5,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-5",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 0,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-5",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            }
          }
        ],
        "Snapshots": [
          {
            "Label": "Constructed",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  199,
                  11,
                  12,
                  13,
                  198
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  199,
                  11,
                  12,
                  13,
                  198
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  199,
                  11,
                  12,
                  13,
                  198
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  199,
                  11,
                  12,
                  13,
                  198
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  199,
                  11,
                  12,
                  13,
                  198
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  199,
                  11,
                  12,
                  13,
                  198
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                12,
                13
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 1,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                11,
                12,
                13
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  199,
                  11,
                  12,
                  13,
                  198
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  11,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                12,
                13
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 1,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                11,
                12,
                13
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  199,
                  11,
                  12,
                  13,
                  198
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  11,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/3",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                12,
                13
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 1,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                11,
                12,
                13
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  199,
                  11,
                  12,
                  13,
                  198
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  11,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/3",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                12,
                13
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 1,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                11,
                12,
                13
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  199,
                  11,
                  12,
                  13,
                  198
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  11,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/3",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                12,
                13
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 1,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                11,
                12,
                13
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  199,
                  11,
                  12,
                  13,
                  198
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  11,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/4",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                12,
                13
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 1,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                11,
                12,
                13
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  199,
                  11,
                  12,
                  13,
                  198
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  11,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/4",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 4,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 1,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                11,
                12,
                13
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  199,
                  11,
                  12,
                  13,
                  198
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  11,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  12,
                  13,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/4",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 4,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 1,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                11,
                12,
                13
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  199,
                  11,
                  12,
                  13,
                  198
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  11,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  12,
                  13,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/5",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 4,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 1,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                11,
                12,
                13
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  199,
                  11,
                  12,
                  13,
                  198
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  11,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  12,
                  13,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 4,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  199,
                  11,
                  12,
                  13,
                  198
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  11,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  12,
                  13,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/5",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 4,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  199,
                  11,
                  12,
                  13,
                  198
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  11,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  12,
                  13,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/5",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 4,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  199,
                  11,
                  12,
                  13,
                  198
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  11,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  12,
                  13,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "Final",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 4,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  199,
                  11,
                  12,
                  13,
                  198
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  11,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  12,
                  13,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          }
        ],
        "Events": [
          "source:get-enumerator",
          "stream:constructed",
          "read:1:call",
          "read:1:returned:Succeeded",
          "read:1:completed:Succeeded",
          "read:2:call",
          "source:move:1:inline-true",
          "source:return:true",
          "source:current:1",
          "read:2:returned:Succeeded",
          "read:2:completed:Succeeded",
          "read:3:call",
          "read:3:returned:Succeeded",
          "read:3:completed:Succeeded",
          "read:4:call",
          "read:4:returned:Succeeded",
          "read:4:completed:Succeeded",
          "read:5:call",
          "source:move:2:inline-false",
          "source:return:false",
          "read:5:returned:Succeeded",
          "read:5:completed:Succeeded"
        ],
        "Counts": {
          "Constructors": 1,
          "OriginalReadCalls": 5,
          "OriginalByteArrayReadCalls": 0,
          "OriginalDisposeSetupCalls": 0,
          "ReadAsTaskCalls": 5,
          "DisposeAsTaskCalls": 0,
          "Snapshots": 19,
          "OriginalFieldReads": 76,
          "OriginalCanReadCalls": 19,
          "WindowHeaderFieldReads": 114,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 2,
          "SourceCurrentGets": 1,
          "SourceDisposeCalls": 0,
          "SourceReleaseCalls": 0,
          "SourceStepsConfigured": 2,
          "SourceStepsConsumed": 2
        }
      },
      "ExpectedComparisonCount": 1625
    },
    {
      "Id": "C10-READ-02",
      "Intent": "Closed wins over canceled token and empty destination; both reads retain disposed state.",
      "CloseBeforeReads": true,
      "ReadTokenInitiallyCanceled": true,
      "SourceTokenInitiallyCanceled": false,
      "Backings": {
        "unused": [
          21,
          22
        ],
        "destination-1": [
          201,
          202
        ],
        "destination-2": [
          201,
          204,
          204,
          202
        ]
      },
      "SourceSteps": [
        {
          "Kind": "inline-true",
          "Window": {
            "Backing": "unused",
            "Offset": 0,
            "Length": 2
          }
        }
      ],
      "Reads": [
        {
          "Destination": {
            "Backing": "destination-1",
            "Offset": 1,
            "Length": 0
          },
          "Token": "read",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-2",
            "Offset": 1,
            "Length": 2
          },
          "Token": "read",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        }
      ],
      "Expected": {
        "Id": "C10-READ-02",
        "Operations": [
          {
            "Ordinal": 1,
            "ReadToken": "read",
            "DestinationBefore": {
              "Backing": "destination-1",
              "RawIndex": 1,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": false,
              "IsFaulted": true,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Faulted",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Faulted",
              "Result": null,
              "ExceptionType": "System.ObjectDisposedException",
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": "RetainedReadNext01.NativeC10BodyStream",
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-1",
              "RawIndex": 1,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            }
          },
          {
            "Ordinal": 2,
            "ReadToken": "read",
            "DestinationBefore": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": false,
              "IsFaulted": true,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Faulted",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Faulted",
              "Result": null,
              "ExceptionType": "System.ObjectDisposedException",
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": "RetainedReadNext01.NativeC10BodyStream",
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            }
          }
        ],
        "Snapshots": [
          {
            "Label": "Constructed",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "unused",
                "Bytes": [
                  21,
                  22
                ]
              }
            ]
          },
          {
            "Label": "AfterClose",
            "Closed": true,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": false,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 1,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "unused",
                "Bytes": [
                  21,
                  22
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/1",
            "Closed": true,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": false,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 1,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "unused",
                "Bytes": [
                  21,
                  22
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/1",
            "Closed": true,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": false,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 1,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "unused",
                "Bytes": [
                  21,
                  22
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/1",
            "Closed": true,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": false,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 1,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "unused",
                "Bytes": [
                  21,
                  22
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/2",
            "Closed": true,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": false,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 1,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "unused",
                "Bytes": [
                  21,
                  22
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/2",
            "Closed": true,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": false,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 1,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "unused",
                "Bytes": [
                  21,
                  22
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/2",
            "Closed": true,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": false,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 1,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "unused",
                "Bytes": [
                  21,
                  22
                ]
              }
            ]
          },
          {
            "Label": "Final",
            "Closed": true,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": false,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 1,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "unused",
                "Bytes": [
                  21,
                  22
                ]
              }
            ]
          }
        ],
        "Events": [
          "source:get-enumerator",
          "stream:constructed",
          "setup:dispose:call",
          "source:dispose",
          "setup:dispose:completed",
          "read:1:call",
          "read:1:returned:Faulted",
          "read:1:completed:Faulted",
          "read:2:call",
          "read:2:returned:Faulted",
          "read:2:completed:Faulted"
        ],
        "Counts": {
          "Constructors": 1,
          "OriginalReadCalls": 2,
          "OriginalByteArrayReadCalls": 0,
          "OriginalDisposeSetupCalls": 1,
          "ReadAsTaskCalls": 2,
          "DisposeAsTaskCalls": 1,
          "Snapshots": 9,
          "OriginalFieldReads": 36,
          "OriginalCanReadCalls": 9,
          "WindowHeaderFieldReads": 39,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "SourceReleaseCalls": 0,
          "SourceStepsConfigured": 1,
          "SourceStepsConsumed": 0
        }
      },
      "ExpectedComparisonCount": 509
    },
    {
      "Id": "C10-READ-03",
      "Intent": "An open stream checks cancellation before the empty-destination return.",
      "CloseBeforeReads": false,
      "ReadTokenInitiallyCanceled": true,
      "SourceTokenInitiallyCanceled": false,
      "Backings": {
        "unused": [
          31,
          32
        ],
        "destination-1": [
          201,
          202
        ]
      },
      "SourceSteps": [
        {
          "Kind": "inline-true",
          "Window": {
            "Backing": "unused",
            "Offset": 0,
            "Length": 2
          }
        }
      ],
      "Reads": [
        {
          "Destination": {
            "Backing": "destination-1",
            "Offset": 1,
            "Length": 0
          },
          "Token": "read",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        }
      ],
      "Expected": {
        "Id": "C10-READ-03",
        "Operations": [
          {
            "Ordinal": 1,
            "ReadToken": "read",
            "DestinationBefore": {
              "Backing": "destination-1",
              "RawIndex": 1,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": false,
              "IsFaulted": false,
              "IsCanceled": true,
              "TaskStatusAfterAsTask": "Canceled",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Canceled",
              "Result": null,
              "ExceptionType": "System.OperationCanceledException",
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": true,
              "ExceptionTokenMatchesReadArgument": true,
              "ExceptionTokenMatchesCaseRead": true,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": true,
              "ExceptionTokenIsCancellationRequested": true
            },
            "DestinationAfter": {
              "Backing": "destination-1",
              "RawIndex": 1,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            }
          }
        ],
        "Snapshots": [
          {
            "Label": "Constructed",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "unused",
                "Bytes": [
                  31,
                  32
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "unused",
                "Bytes": [
                  31,
                  32
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "unused",
                "Bytes": [
                  31,
                  32
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "unused",
                "Bytes": [
                  31,
                  32
                ]
              }
            ]
          },
          {
            "Label": "Final",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  202
                ]
              },
              {
                "Id": "unused",
                "Bytes": [
                  31,
                  32
                ]
              }
            ]
          }
        ],
        "Events": [
          "source:get-enumerator",
          "stream:constructed",
          "read:1:call",
          "read:1:returned:Canceled",
          "read:1:completed:Canceled"
        ],
        "Counts": {
          "Constructors": 1,
          "OriginalReadCalls": 1,
          "OriginalByteArrayReadCalls": 0,
          "OriginalDisposeSetupCalls": 0,
          "ReadAsTaskCalls": 1,
          "DisposeAsTaskCalls": 0,
          "Snapshots": 5,
          "OriginalFieldReads": 20,
          "OriginalCanReadCalls": 5,
          "WindowHeaderFieldReads": 21,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 0,
          "SourceReleaseCalls": 0,
          "SourceStepsConfigured": 1,
          "SourceStepsConsumed": 0
        }
      },
      "ExpectedComparisonCount": 250
    },
    {
      "Id": "C10-READ-04",
      "Intent": "Two empty chunks traverse the original loop; partial reads retain a live window, then repeated EOF stops acquisition.",
      "CloseBeforeReads": false,
      "ReadTokenInitiallyCanceled": false,
      "SourceTokenInitiallyCanceled": false,
      "Backings": {
        "empty": [
          91,
          92
        ],
        "chunk-a": [
          190,
          10,
          20,
          30,
          40,
          50,
          191
        ],
        "chunk-b": [
          192,
          60,
          70,
          193
        ],
        "destination-1": [
          201,
          204,
          204,
          202
        ],
        "destination-2": [
          201,
          204,
          204,
          202
        ],
        "destination-3": [
          201,
          204,
          204,
          204,
          202
        ],
        "destination-4": [
          201,
          204,
          204,
          204,
          204,
          202
        ],
        "destination-5": [
          201,
          204,
          204,
          202
        ],
        "destination-6": [
          201,
          204,
          204,
          202
        ]
      },
      "SourceSteps": [
        {
          "Kind": "inline-true",
          "Window": {
            "Backing": null,
            "Offset": 0,
            "Length": 0
          }
        },
        {
          "Kind": "inline-true",
          "Window": {
            "Backing": "empty",
            "Offset": 1,
            "Length": 0
          }
        },
        {
          "Kind": "inline-true",
          "Window": {
            "Backing": "chunk-a",
            "Offset": 1,
            "Length": 5
          }
        },
        {
          "Kind": "inline-true",
          "Window": {
            "Backing": "empty",
            "Offset": 0,
            "Length": 0
          }
        },
        {
          "Kind": "inline-true",
          "Window": {
            "Backing": "chunk-b",
            "Offset": 1,
            "Length": 2
          }
        },
        {
          "Kind": "inline-false",
          "Window": null
        }
      ],
      "Reads": [
        {
          "Destination": {
            "Backing": "destination-1",
            "Offset": 1,
            "Length": 2
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-2",
            "Offset": 1,
            "Length": 2
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-3",
            "Offset": 1,
            "Length": 3
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-4",
            "Offset": 1,
            "Length": 4
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-5",
            "Offset": 1,
            "Length": 2
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-6",
            "Offset": 1,
            "Length": 2
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        }
      ],
      "Expected": {
        "Id": "C10-READ-04",
        "Operations": [
          {
            "Ordinal": 1,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-1",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 2,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-1",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                10,
                20
              ]
            }
          },
          {
            "Ordinal": 2,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 2,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                30,
                40
              ]
            }
          },
          {
            "Ordinal": 3,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-3",
              "RawIndex": 1,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 1,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-3",
              "RawIndex": 1,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                50,
                204,
                204
              ]
            }
          },
          {
            "Ordinal": 4,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-4",
              "RawIndex": 1,
              "RawLength": 4,
              "Length": 4,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204,
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 2,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-4",
              "RawIndex": 1,
              "RawLength": 4,
              "Length": 4,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                60,
                70,
                204,
                204
              ]
            }
          },
          {
            "Ordinal": 5,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-5",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 0,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-5",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            }
          },
          {
            "Ordinal": 6,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-6",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 0,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-6",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            }
          }
        ],
        "Snapshots": [
          {
            "Label": "Constructed",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/3",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "empty",
              "RawIndex": 1,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 2,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk-a",
              "RawIndex": 3,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                30,
                40,
                50
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 3,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk-a",
              "RawIndex": 1,
              "RawLength": 5,
              "Length": 5,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                10,
                20,
                30,
                40,
                50
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  10,
                  20,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk-a",
              "RawIndex": 3,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                30,
                40,
                50
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 3,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk-a",
              "RawIndex": 1,
              "RawLength": 5,
              "Length": 5,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                10,
                20,
                30,
                40,
                50
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  10,
                  20,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk-a",
              "RawIndex": 3,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                30,
                40,
                50
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 3,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk-a",
              "RawIndex": 1,
              "RawLength": 5,
              "Length": 5,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                10,
                20,
                30,
                40,
                50
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  10,
                  20,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk-a",
              "RawIndex": 5,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                50
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 3,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk-a",
              "RawIndex": 1,
              "RawLength": 5,
              "Length": 5,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                10,
                20,
                30,
                40,
                50
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  10,
                  20,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  30,
                  40,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk-a",
              "RawIndex": 5,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                50
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 3,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk-a",
              "RawIndex": 1,
              "RawLength": 5,
              "Length": 5,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                10,
                20,
                30,
                40,
                50
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  10,
                  20,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  30,
                  40,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/3",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk-a",
              "RawIndex": 5,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                50
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 3,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk-a",
              "RawIndex": 1,
              "RawLength": 5,
              "Length": 5,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                10,
                20,
                30,
                40,
                50
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  10,
                  20,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  30,
                  40,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/3",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk-a",
              "RawIndex": 6,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 3,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk-a",
              "RawIndex": 1,
              "RawLength": 5,
              "Length": 5,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                10,
                20,
                30,
                40,
                50
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  10,
                  20,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  30,
                  40,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  50,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/3",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk-a",
              "RawIndex": 6,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 3,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk-a",
              "RawIndex": 1,
              "RawLength": 5,
              "Length": 5,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                10,
                20,
                30,
                40,
                50
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  10,
                  20,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  30,
                  40,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  50,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/4",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk-a",
              "RawIndex": 6,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 3,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk-a",
              "RawIndex": 1,
              "RawLength": 5,
              "Length": 5,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                10,
                20,
                30,
                40,
                50
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  10,
                  20,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  30,
                  40,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  50,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/4",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk-a",
              "RawIndex": 6,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 4,
            "SourceCurrentGets": 3,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  10,
                  20,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  30,
                  40,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  50,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/5",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "empty",
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 5,
            "SourceCurrentGets": 4,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  10,
                  20,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  30,
                  40,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  50,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/4",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk-b",
              "RawIndex": 3,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 5,
            "SourceCurrentGets": 5,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk-b",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                60,
                70
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  10,
                  20,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  30,
                  40,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  50,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  60,
                  70,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/4",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk-b",
              "RawIndex": 3,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 5,
            "SourceCurrentGets": 5,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk-b",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                60,
                70
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  10,
                  20,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  30,
                  40,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  50,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  60,
                  70,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/5",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk-b",
              "RawIndex": 3,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 5,
            "SourceCurrentGets": 5,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk-b",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                60,
                70
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  10,
                  20,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  30,
                  40,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  50,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  60,
                  70,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/6",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk-b",
              "RawIndex": 3,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 6,
            "SourceCurrentGets": 5,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  10,
                  20,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  30,
                  40,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  50,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  60,
                  70,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/5",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk-b",
              "RawIndex": 3,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 6,
            "SourceCurrentGets": 5,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  10,
                  20,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  30,
                  40,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  50,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  60,
                  70,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/5",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk-b",
              "RawIndex": 3,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 6,
            "SourceCurrentGets": 5,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  10,
                  20,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  30,
                  40,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  50,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  60,
                  70,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/6",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk-b",
              "RawIndex": 3,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 6,
            "SourceCurrentGets": 5,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  10,
                  20,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  30,
                  40,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  50,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  60,
                  70,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/6",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk-b",
              "RawIndex": 3,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 6,
            "SourceCurrentGets": 5,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  10,
                  20,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  30,
                  40,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  50,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  60,
                  70,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/6",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk-b",
              "RawIndex": 3,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 6,
            "SourceCurrentGets": 5,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  10,
                  20,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  30,
                  40,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  50,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  60,
                  70,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          },
          {
            "Label": "Final",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk-b",
              "RawIndex": 3,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 6,
            "SourceCurrentGets": 5,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk-a",
                "Bytes": [
                  190,
                  10,
                  20,
                  30,
                  40,
                  50,
                  191
                ]
              },
              {
                "Id": "chunk-b",
                "Bytes": [
                  192,
                  60,
                  70,
                  193
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  10,
                  20,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  30,
                  40,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  50,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  60,
                  70,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-5",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-6",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "empty",
                "Bytes": [
                  91,
                  92
                ]
              }
            ]
          }
        ],
        "Events": [
          "source:get-enumerator",
          "stream:constructed",
          "read:1:call",
          "source:move:1:inline-true",
          "source:return:true",
          "source:current:1",
          "source:move:2:inline-true",
          "source:return:true",
          "source:current:2",
          "source:move:3:inline-true",
          "source:return:true",
          "source:current:3",
          "read:1:returned:Succeeded",
          "read:1:completed:Succeeded",
          "read:2:call",
          "read:2:returned:Succeeded",
          "read:2:completed:Succeeded",
          "read:3:call",
          "read:3:returned:Succeeded",
          "read:3:completed:Succeeded",
          "read:4:call",
          "source:move:4:inline-true",
          "source:return:true",
          "source:current:4",
          "source:move:5:inline-true",
          "source:return:true",
          "source:current:5",
          "read:4:returned:Succeeded",
          "read:4:completed:Succeeded",
          "read:5:call",
          "source:move:6:inline-false",
          "source:return:false",
          "read:5:returned:Succeeded",
          "read:5:completed:Succeeded",
          "read:6:call",
          "read:6:returned:Succeeded",
          "read:6:completed:Succeeded"
        ],
        "Counts": {
          "Constructors": 1,
          "OriginalReadCalls": 6,
          "OriginalByteArrayReadCalls": 0,
          "OriginalDisposeSetupCalls": 0,
          "ReadAsTaskCalls": 6,
          "DisposeAsTaskCalls": 0,
          "Snapshots": 26,
          "OriginalFieldReads": 104,
          "OriginalCanReadCalls": 26,
          "WindowHeaderFieldReads": 150,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 6,
          "SourceCurrentGets": 5,
          "SourceDisposeCalls": 0,
          "SourceReleaseCalls": 0,
          "SourceStepsConfigured": 6,
          "SourceStepsConsumed": 6
        }
      },
      "ExpectedComparisonCount": 2907
    },
    {
      "Id": "C10-READ-05",
      "Intent": "Inline false sets ended without reading Current; repeated EOF returns zero.",
      "CloseBeforeReads": false,
      "ReadTokenInitiallyCanceled": false,
      "SourceTokenInitiallyCanceled": false,
      "Backings": {
        "destination-1": [
          201,
          204,
          204,
          204,
          204,
          202
        ],
        "destination-2": [
          201,
          204,
          204,
          202
        ]
      },
      "SourceSteps": [
        {
          "Kind": "inline-false",
          "Window": null
        }
      ],
      "Reads": [
        {
          "Destination": {
            "Backing": "destination-1",
            "Offset": 1,
            "Length": 4
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-2",
            "Offset": 1,
            "Length": 2
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        }
      ],
      "Expected": {
        "Id": "C10-READ-05",
        "Operations": [
          {
            "Ordinal": 1,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-1",
              "RawIndex": 1,
              "RawLength": 4,
              "Length": 4,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204,
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 0,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-1",
              "RawIndex": 1,
              "RawLength": 4,
              "Length": 4,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204,
                204,
                204
              ]
            }
          },
          {
            "Ordinal": 2,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 0,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            }
          }
        ],
        "Snapshots": [
          {
            "Label": "Constructed",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/1",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/1",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/2",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/2",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/2",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "Final",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          }
        ],
        "Events": [
          "source:get-enumerator",
          "stream:constructed",
          "read:1:call",
          "source:move:1:inline-false",
          "source:return:false",
          "read:1:returned:Succeeded",
          "read:1:completed:Succeeded",
          "read:2:call",
          "read:2:returned:Succeeded",
          "read:2:completed:Succeeded"
        ],
        "Counts": {
          "Constructors": 1,
          "OriginalReadCalls": 2,
          "OriginalByteArrayReadCalls": 0,
          "OriginalDisposeSetupCalls": 0,
          "ReadAsTaskCalls": 2,
          "DisposeAsTaskCalls": 0,
          "Snapshots": 9,
          "OriginalFieldReads": 36,
          "OriginalCanReadCalls": 9,
          "WindowHeaderFieldReads": 39,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 1,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 0,
          "SourceReleaseCalls": 0,
          "SourceStepsConfigured": 1,
          "SourceStepsConsumed": 1
        }
      },
      "ExpectedComparisonCount": 507
    },
    {
      "Id": "C10-READ-06",
      "Intent": "Pending Boolean true publishes Current only after explicit release; its remainder is read without another MoveNext.",
      "CloseBeforeReads": false,
      "ReadTokenInitiallyCanceled": false,
      "SourceTokenInitiallyCanceled": false,
      "Backings": {
        "chunk": [
          180,
          81,
          82,
          83,
          84,
          181
        ],
        "destination-1": [
          201,
          204,
          204,
          202
        ],
        "destination-2": [
          201,
          204,
          204,
          204,
          202
        ],
        "destination-3": [
          201,
          204,
          204,
          202
        ]
      },
      "SourceSteps": [
        {
          "Kind": "pending-true",
          "Window": {
            "Backing": "chunk",
            "Offset": 1,
            "Length": 4
          }
        },
        {
          "Kind": "inline-false",
          "Window": null
        }
      ],
      "Reads": [
        {
          "Destination": {
            "Backing": "destination-1",
            "Offset": 1,
            "Length": 2
          },
          "Token": "none",
          "ReleasePending": true,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-2",
            "Offset": 1,
            "Length": 3
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-3",
            "Offset": 1,
            "Length": 2
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        }
      ],
      "Expected": {
        "Id": "C10-READ-06",
        "Operations": [
          {
            "Ordinal": 1,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-1",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": false,
              "IsCompletedSuccessfully": false,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Pending",
              "AsTaskCalls": 1
            },
            "PendingControl": {
              "TaskStatusBeforeRelease": "Pending",
              "ReadTokenCanceledBeforeRelease": false,
              "SourceTaskStatusBeforeRelease": "Pending"
            },
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 2,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-1",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                81,
                82
              ]
            }
          },
          {
            "Ordinal": 2,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 2,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                83,
                84,
                204
              ]
            }
          },
          {
            "Ordinal": 3,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-3",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 0,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-3",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            }
          }
        ],
        "Snapshots": [
          {
            "Label": "Constructed",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  180,
                  81,
                  82,
                  83,
                  84,
                  181
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  180,
                  81,
                  82,
                  83,
                  84,
                  181
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  180,
                  81,
                  82,
                  83,
                  84,
                  181
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "Pending",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  180,
                  81,
                  82,
                  83,
                  84,
                  181
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 3,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                83,
                84
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 1,
              "RawLength": 4,
              "Length": 4,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                81,
                82,
                83,
                84
              ]
            },
            "SourceTaskStatus": "Succeeded",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  180,
                  81,
                  82,
                  83,
                  84,
                  181
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  81,
                  82,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 3,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                83,
                84
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 1,
              "RawLength": 4,
              "Length": 4,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                81,
                82,
                83,
                84
              ]
            },
            "SourceTaskStatus": "Succeeded",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  180,
                  81,
                  82,
                  83,
                  84,
                  181
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  81,
                  82,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 5,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 1,
              "RawLength": 4,
              "Length": 4,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                81,
                82,
                83,
                84
              ]
            },
            "SourceTaskStatus": "Succeeded",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  180,
                  81,
                  82,
                  83,
                  84,
                  181
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  81,
                  82,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  83,
                  84,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 5,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 1,
              "RawLength": 4,
              "Length": 4,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                81,
                82,
                83,
                84
              ]
            },
            "SourceTaskStatus": "Succeeded",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  180,
                  81,
                  82,
                  83,
                  84,
                  181
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  81,
                  82,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  83,
                  84,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/3",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 5,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 1,
              "RawLength": 4,
              "Length": 4,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                81,
                82,
                83,
                84
              ]
            },
            "SourceTaskStatus": "Succeeded",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  180,
                  81,
                  82,
                  83,
                  84,
                  181
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  81,
                  82,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  83,
                  84,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 5,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  180,
                  81,
                  82,
                  83,
                  84,
                  181
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  81,
                  82,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  83,
                  84,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/3",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 5,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  180,
                  81,
                  82,
                  83,
                  84,
                  181
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  81,
                  82,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  83,
                  84,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/3",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 5,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  180,
                  81,
                  82,
                  83,
                  84,
                  181
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  81,
                  82,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  83,
                  84,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "Final",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 5,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  180,
                  81,
                  82,
                  83,
                  84,
                  181
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  81,
                  82,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  83,
                  84,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          }
        ],
        "Events": [
          "source:get-enumerator",
          "stream:constructed",
          "read:1:call",
          "source:move:1:pending-true",
          "source:return:pending",
          "read:1:returned:Pending",
          "source:release:1:true",
          "source:current:1",
          "read:1:completed:Succeeded",
          "read:2:call",
          "read:2:returned:Succeeded",
          "read:2:completed:Succeeded",
          "read:3:call",
          "source:move:2:inline-false",
          "source:return:false",
          "read:3:returned:Succeeded",
          "read:3:completed:Succeeded"
        ],
        "Counts": {
          "Constructors": 1,
          "OriginalReadCalls": 3,
          "OriginalByteArrayReadCalls": 0,
          "OriginalDisposeSetupCalls": 0,
          "ReadAsTaskCalls": 3,
          "DisposeAsTaskCalls": 0,
          "Snapshots": 13,
          "OriginalFieldReads": 52,
          "OriginalCanReadCalls": 13,
          "WindowHeaderFieldReads": 72,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 2,
          "SourceCurrentGets": 1,
          "SourceDisposeCalls": 0,
          "SourceReleaseCalls": 1,
          "SourceStepsConfigured": 2,
          "SourceStepsConsumed": 2
        }
      },
      "ExpectedComparisonCount": 983
    },
    {
      "Id": "C10-READ-07",
      "Intent": "Already-faulted source preserves its sentinel and the same stream retries successfully.",
      "CloseBeforeReads": false,
      "ReadTokenInitiallyCanceled": false,
      "SourceTokenInitiallyCanceled": false,
      "Backings": {
        "chunk": [
          91,
          92
        ],
        "destination-1": [
          201,
          204,
          204,
          202
        ],
        "destination-2": [
          201,
          204,
          204,
          204,
          202
        ],
        "destination-3": [
          201,
          204,
          202
        ]
      },
      "SourceSteps": [
        {
          "Kind": "already-fault",
          "Window": null
        },
        {
          "Kind": "inline-true",
          "Window": {
            "Backing": "chunk",
            "Offset": 0,
            "Length": 2
          }
        },
        {
          "Kind": "inline-false",
          "Window": null
        }
      ],
      "Reads": [
        {
          "Destination": {
            "Backing": "destination-1",
            "Offset": 1,
            "Length": 2
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-2",
            "Offset": 1,
            "Length": 3
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-3",
            "Offset": 1,
            "Length": 1
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        }
      ],
      "Expected": {
        "Id": "C10-READ-07",
        "Operations": [
          {
            "Ordinal": 1,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-1",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": false,
              "IsFaulted": true,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Faulted",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Faulted",
              "Result": null,
              "ExceptionType": "System.InvalidOperationException",
              "ExceptionSameSentinel": true,
              "SentinelMessage": "C10 read sentinel / C10-READ-07",
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-1",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            }
          },
          {
            "Ordinal": 2,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 2,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                91,
                92,
                204
              ]
            }
          },
          {
            "Ordinal": 3,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-3",
              "RawIndex": 1,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 0,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-3",
              "RawIndex": 1,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204
              ]
            }
          }
        ],
        "Snapshots": [
          {
            "Label": "Constructed",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  91,
                  92
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  91,
                  92
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  91,
                  92
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "Faulted",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  91,
                  92
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "Faulted",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  91,
                  92
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "Faulted",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  91,
                  92
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  91,
                  92
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 0,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                91,
                92
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  91,
                  92
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  91,
                  92,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 0,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                91,
                92
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  91,
                  92
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  91,
                  92,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/3",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 0,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                91,
                92
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  91,
                  92
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  91,
                  92,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/3",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  91,
                  92
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  91,
                  92,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/3",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  91,
                  92
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  91,
                  92,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/3",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  91,
                  92
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  91,
                  92,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "Final",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  91,
                  92
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  91,
                  92,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          }
        ],
        "Events": [
          "source:get-enumerator",
          "stream:constructed",
          "read:1:call",
          "source:move:1:already-fault",
          "source:return:faulted",
          "read:1:returned:Faulted",
          "read:1:completed:Faulted",
          "read:2:call",
          "source:move:2:inline-true",
          "source:return:true",
          "source:current:2",
          "read:2:returned:Succeeded",
          "read:2:completed:Succeeded",
          "read:3:call",
          "source:move:3:inline-false",
          "source:return:false",
          "read:3:returned:Succeeded",
          "read:3:completed:Succeeded"
        ],
        "Counts": {
          "Constructors": 1,
          "OriginalReadCalls": 3,
          "OriginalByteArrayReadCalls": 0,
          "OriginalDisposeSetupCalls": 0,
          "ReadAsTaskCalls": 3,
          "DisposeAsTaskCalls": 0,
          "Snapshots": 14,
          "OriginalFieldReads": 56,
          "OriginalCanReadCalls": 14,
          "WindowHeaderFieldReads": 69,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 3,
          "SourceCurrentGets": 1,
          "SourceDisposeCalls": 0,
          "SourceReleaseCalls": 0,
          "SourceStepsConfigured": 3,
          "SourceStepsConsumed": 3
        }
      },
      "ExpectedComparisonCount": 934
    },
    {
      "Id": "C10-READ-08",
      "Intent": "A direct MoveNext throw is caught by the original async body, followed by same-instance retry and buffered remainder.",
      "CloseBeforeReads": false,
      "ReadTokenInitiallyCanceled": false,
      "SourceTokenInitiallyCanceled": false,
      "Backings": {
        "chunk": [
          101,
          102,
          103
        ],
        "destination-1": [
          201,
          204,
          204,
          202
        ],
        "destination-2": [
          201,
          204,
          204,
          202
        ],
        "destination-3": [
          201,
          204,
          204,
          202
        ],
        "destination-4": [
          201,
          204,
          202
        ]
      },
      "SourceSteps": [
        {
          "Kind": "direct-throw",
          "Window": null
        },
        {
          "Kind": "inline-true",
          "Window": {
            "Backing": "chunk",
            "Offset": 0,
            "Length": 3
          }
        },
        {
          "Kind": "inline-false",
          "Window": null
        }
      ],
      "Reads": [
        {
          "Destination": {
            "Backing": "destination-1",
            "Offset": 1,
            "Length": 2
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-2",
            "Offset": 1,
            "Length": 2
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-3",
            "Offset": 1,
            "Length": 2
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-4",
            "Offset": 1,
            "Length": 1
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        }
      ],
      "Expected": {
        "Id": "C10-READ-08",
        "Operations": [
          {
            "Ordinal": 1,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-1",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": false,
              "IsFaulted": true,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Faulted",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Faulted",
              "Result": null,
              "ExceptionType": "System.InvalidOperationException",
              "ExceptionSameSentinel": true,
              "SentinelMessage": "C10 read sentinel / C10-READ-08",
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-1",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            }
          },
          {
            "Ordinal": 2,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 2,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                101,
                102
              ]
            }
          },
          {
            "Ordinal": 3,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-3",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 1,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-3",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                103,
                204
              ]
            }
          },
          {
            "Ordinal": 4,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-4",
              "RawIndex": 1,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 0,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-4",
              "RawIndex": 1,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204
              ]
            }
          }
        ],
        "Snapshots": [
          {
            "Label": "Constructed",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  101,
                  102,
                  103
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  101,
                  102,
                  103
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  101,
                  102,
                  103
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  101,
                  102,
                  103
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  101,
                  102,
                  103
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  101,
                  102,
                  103
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  101,
                  102,
                  103
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                103
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 0,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                101,
                102,
                103
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  101,
                  102,
                  103
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  101,
                  102,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                103
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 0,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                101,
                102,
                103
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  101,
                  102,
                  103
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  101,
                  102,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/3",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                103
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 0,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                101,
                102,
                103
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  101,
                  102,
                  103
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  101,
                  102,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/3",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 3,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 0,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                101,
                102,
                103
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  101,
                  102,
                  103
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  101,
                  102,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  103,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/3",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 3,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 0,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                101,
                102,
                103
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  101,
                  102,
                  103
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  101,
                  102,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  103,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/4",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 3,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 0,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                101,
                102,
                103
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  101,
                  102,
                  103
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  101,
                  102,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  103,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/3",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 3,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  101,
                  102,
                  103
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  101,
                  102,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  103,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/4",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 3,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  101,
                  102,
                  103
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  101,
                  102,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  103,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/4",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 3,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  101,
                  102,
                  103
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  101,
                  102,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  103,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "Final",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 3,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  101,
                  102,
                  103
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  101,
                  102,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  103,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          }
        ],
        "Events": [
          "source:get-enumerator",
          "stream:constructed",
          "read:1:call",
          "source:move:1:direct-throw",
          "source:throw",
          "read:1:returned:Faulted",
          "read:1:completed:Faulted",
          "read:2:call",
          "source:move:2:inline-true",
          "source:return:true",
          "source:current:2",
          "read:2:returned:Succeeded",
          "read:2:completed:Succeeded",
          "read:3:call",
          "read:3:returned:Succeeded",
          "read:3:completed:Succeeded",
          "read:4:call",
          "source:move:3:inline-false",
          "source:return:false",
          "read:4:returned:Succeeded",
          "read:4:completed:Succeeded"
        ],
        "Counts": {
          "Constructors": 1,
          "OriginalReadCalls": 4,
          "OriginalByteArrayReadCalls": 0,
          "OriginalDisposeSetupCalls": 0,
          "ReadAsTaskCalls": 4,
          "DisposeAsTaskCalls": 0,
          "Snapshots": 17,
          "OriginalFieldReads": 68,
          "OriginalCanReadCalls": 17,
          "WindowHeaderFieldReads": 93,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 3,
          "SourceCurrentGets": 1,
          "SourceDisposeCalls": 0,
          "SourceReleaseCalls": 0,
          "SourceStepsConfigured": 3,
          "SourceStepsConsumed": 3
        }
      },
      "ExpectedComparisonCount": 1292
    },
    {
      "Id": "C10-READ-09",
      "Intent": "Pending source fault preserves sentinel identity and permits the same instance to retry.",
      "CloseBeforeReads": false,
      "ReadTokenInitiallyCanceled": false,
      "SourceTokenInitiallyCanceled": false,
      "Backings": {
        "chunk": [
          111,
          112
        ],
        "destination-1": [
          201,
          204,
          204,
          202
        ],
        "destination-2": [
          201,
          204,
          204,
          204,
          202
        ],
        "destination-3": [
          201,
          204,
          202
        ]
      },
      "SourceSteps": [
        {
          "Kind": "pending-fault",
          "Window": null
        },
        {
          "Kind": "inline-true",
          "Window": {
            "Backing": "chunk",
            "Offset": 0,
            "Length": 2
          }
        },
        {
          "Kind": "inline-false",
          "Window": null
        }
      ],
      "Reads": [
        {
          "Destination": {
            "Backing": "destination-1",
            "Offset": 1,
            "Length": 2
          },
          "Token": "none",
          "ReleasePending": true,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-2",
            "Offset": 1,
            "Length": 3
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-3",
            "Offset": 1,
            "Length": 1
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        }
      ],
      "Expected": {
        "Id": "C10-READ-09",
        "Operations": [
          {
            "Ordinal": 1,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-1",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": false,
              "IsCompletedSuccessfully": false,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Pending",
              "AsTaskCalls": 1
            },
            "PendingControl": {
              "TaskStatusBeforeRelease": "Pending",
              "ReadTokenCanceledBeforeRelease": false,
              "SourceTaskStatusBeforeRelease": "Pending"
            },
            "Completion": {
              "Outcome": "Faulted",
              "Result": null,
              "ExceptionType": "System.InvalidOperationException",
              "ExceptionSameSentinel": true,
              "SentinelMessage": "C10 read sentinel / C10-READ-09",
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-1",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            }
          },
          {
            "Ordinal": 2,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 2,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                111,
                112,
                204
              ]
            }
          },
          {
            "Ordinal": 3,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-3",
              "RawIndex": 1,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 0,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-3",
              "RawIndex": 1,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204
              ]
            }
          }
        ],
        "Snapshots": [
          {
            "Label": "Constructed",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  111,
                  112
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  111,
                  112
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  111,
                  112
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "Pending",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  111,
                  112
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "Faulted",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  111,
                  112
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "Faulted",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  111,
                  112
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  111,
                  112
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 0,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                111,
                112
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  111,
                  112
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  111,
                  112,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 0,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                111,
                112
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  111,
                  112
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  111,
                  112,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/3",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 0,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                111,
                112
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  111,
                  112
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  111,
                  112,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/3",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  111,
                  112
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  111,
                  112,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/3",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  111,
                  112
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  111,
                  112,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/3",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  111,
                  112
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  111,
                  112,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "Final",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  111,
                  112
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  111,
                  112,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          }
        ],
        "Events": [
          "source:get-enumerator",
          "stream:constructed",
          "read:1:call",
          "source:move:1:pending-fault",
          "source:return:pending",
          "read:1:returned:Pending",
          "source:release:1:fault",
          "read:1:completed:Faulted",
          "read:2:call",
          "source:move:2:inline-true",
          "source:return:true",
          "source:current:2",
          "read:2:returned:Succeeded",
          "read:2:completed:Succeeded",
          "read:3:call",
          "source:move:3:inline-false",
          "source:return:false",
          "read:3:returned:Succeeded",
          "read:3:completed:Succeeded"
        ],
        "Counts": {
          "Constructors": 1,
          "OriginalReadCalls": 3,
          "OriginalByteArrayReadCalls": 0,
          "OriginalDisposeSetupCalls": 0,
          "ReadAsTaskCalls": 3,
          "DisposeAsTaskCalls": 0,
          "Snapshots": 14,
          "OriginalFieldReads": 56,
          "OriginalCanReadCalls": 14,
          "WindowHeaderFieldReads": 69,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 3,
          "SourceCurrentGets": 1,
          "SourceDisposeCalls": 0,
          "SourceReleaseCalls": 1,
          "SourceStepsConfigured": 3,
          "SourceStepsConsumed": 3
        }
      },
      "ExpectedComparisonCount": 938
    },
    {
      "Id": "C10-READ-10",
      "Intent": "Cancellation after suspension is not an invented resume guard; the next call checks it before consuming buffered bytes.",
      "CloseBeforeReads": false,
      "ReadTokenInitiallyCanceled": false,
      "SourceTokenInitiallyCanceled": false,
      "Backings": {
        "chunk": [
          121,
          122,
          123
        ],
        "destination-1": [
          201,
          204,
          204,
          202
        ],
        "destination-2": [
          201,
          204,
          204,
          202
        ],
        "destination-3": [
          201,
          204,
          204,
          202
        ],
        "destination-4": [
          201,
          204,
          202
        ]
      },
      "SourceSteps": [
        {
          "Kind": "pending-true",
          "Window": {
            "Backing": "chunk",
            "Offset": 0,
            "Length": 3
          }
        },
        {
          "Kind": "inline-false",
          "Window": null
        }
      ],
      "Reads": [
        {
          "Destination": {
            "Backing": "destination-1",
            "Offset": 1,
            "Length": 2
          },
          "Token": "read",
          "ReleasePending": true,
          "CancelReadBeforeRelease": true
        },
        {
          "Destination": {
            "Backing": "destination-2",
            "Offset": 1,
            "Length": 2
          },
          "Token": "read",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-3",
            "Offset": 1,
            "Length": 2
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-4",
            "Offset": 1,
            "Length": 1
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        }
      ],
      "Expected": {
        "Id": "C10-READ-10",
        "Operations": [
          {
            "Ordinal": 1,
            "ReadToken": "read",
            "DestinationBefore": {
              "Backing": "destination-1",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": false,
              "IsCompletedSuccessfully": false,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Pending",
              "AsTaskCalls": 1
            },
            "PendingControl": {
              "TaskStatusBeforeRelease": "Pending",
              "ReadTokenCanceledBeforeRelease": true,
              "SourceTaskStatusBeforeRelease": "Pending"
            },
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 2,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-1",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                121,
                122
              ]
            }
          },
          {
            "Ordinal": 2,
            "ReadToken": "read",
            "DestinationBefore": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": false,
              "IsFaulted": false,
              "IsCanceled": true,
              "TaskStatusAfterAsTask": "Canceled",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Canceled",
              "Result": null,
              "ExceptionType": "System.OperationCanceledException",
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": true,
              "ExceptionTokenMatchesReadArgument": true,
              "ExceptionTokenMatchesCaseRead": true,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": true,
              "ExceptionTokenIsCancellationRequested": true
            },
            "DestinationAfter": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            }
          },
          {
            "Ordinal": 3,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-3",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 1,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-3",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                123,
                204
              ]
            }
          },
          {
            "Ordinal": 4,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-4",
              "RawIndex": 1,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 0,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-4",
              "RawIndex": 1,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204
              ]
            }
          }
        ],
        "Snapshots": [
          {
            "Label": "Constructed",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  121,
                  122,
                  123
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  121,
                  122,
                  123
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  121,
                  122,
                  123
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "Pending",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  121,
                  122,
                  123
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterCancel/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "Pending",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  121,
                  122,
                  123
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                123
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 0,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                121,
                122,
                123
              ]
            },
            "SourceTaskStatus": "Succeeded",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  121,
                  122,
                  123
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  121,
                  122,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                123
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 0,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                121,
                122,
                123
              ]
            },
            "SourceTaskStatus": "Succeeded",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  121,
                  122,
                  123
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  121,
                  122,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                123
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 0,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                121,
                122,
                123
              ]
            },
            "SourceTaskStatus": "Succeeded",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  121,
                  122,
                  123
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  121,
                  122,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                123
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 0,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                121,
                122,
                123
              ]
            },
            "SourceTaskStatus": "Succeeded",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  121,
                  122,
                  123
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  121,
                  122,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/3",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                123
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 0,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                121,
                122,
                123
              ]
            },
            "SourceTaskStatus": "Succeeded",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  121,
                  122,
                  123
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  121,
                  122,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/3",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 3,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 0,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                121,
                122,
                123
              ]
            },
            "SourceTaskStatus": "Succeeded",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  121,
                  122,
                  123
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  121,
                  122,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  123,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/3",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 3,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 0,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                121,
                122,
                123
              ]
            },
            "SourceTaskStatus": "Succeeded",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  121,
                  122,
                  123
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  121,
                  122,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  123,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/4",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 3,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 0,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                121,
                122,
                123
              ]
            },
            "SourceTaskStatus": "Succeeded",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  121,
                  122,
                  123
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  121,
                  122,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  123,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 3,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  121,
                  122,
                  123
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  121,
                  122,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  123,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/4",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 3,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  121,
                  122,
                  123
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  121,
                  122,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  123,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/4",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 3,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  121,
                  122,
                  123
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  121,
                  122,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  123,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "Final",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 3,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": true,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  121,
                  122,
                  123
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  121,
                  122,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  123,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-4",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          }
        ],
        "Events": [
          "source:get-enumerator",
          "stream:constructed",
          "read:1:call",
          "source:move:1:pending-true",
          "source:return:pending",
          "read:1:returned:Pending",
          "read-token:cancel:1",
          "source:release:1:true",
          "source:current:1",
          "read:1:completed:Succeeded",
          "read:2:call",
          "read:2:returned:Canceled",
          "read:2:completed:Canceled",
          "read:3:call",
          "read:3:returned:Succeeded",
          "read:3:completed:Succeeded",
          "read:4:call",
          "source:move:2:inline-false",
          "source:return:false",
          "read:4:returned:Succeeded",
          "read:4:completed:Succeeded"
        ],
        "Counts": {
          "Constructors": 1,
          "OriginalReadCalls": 4,
          "OriginalByteArrayReadCalls": 0,
          "OriginalDisposeSetupCalls": 0,
          "ReadAsTaskCalls": 4,
          "DisposeAsTaskCalls": 0,
          "Snapshots": 17,
          "OriginalFieldReads": 68,
          "OriginalCanReadCalls": 17,
          "WindowHeaderFieldReads": 99,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 2,
          "SourceCurrentGets": 1,
          "SourceDisposeCalls": 0,
          "SourceReleaseCalls": 1,
          "SourceStepsConfigured": 2,
          "SourceStepsConsumed": 2
        }
      },
      "ExpectedComparisonCount": 1317
    },
    {
      "Id": "C10-READ-11",
      "Intent": "A canceled Task<bool> yields canceled ValueTask<int>/Task<int> with the source token; a noncanceled caller can retry.",
      "CloseBeforeReads": false,
      "ReadTokenInitiallyCanceled": false,
      "SourceTokenInitiallyCanceled": true,
      "Backings": {
        "chunk": [
          131,
          132
        ],
        "destination-1": [
          201,
          204,
          204,
          204,
          202
        ],
        "destination-2": [
          201,
          204,
          204,
          204,
          202
        ],
        "destination-3": [
          201,
          204,
          202
        ]
      },
      "SourceSteps": [
        {
          "Kind": "already-canceled",
          "Window": null
        },
        {
          "Kind": "inline-true",
          "Window": {
            "Backing": "chunk",
            "Offset": 0,
            "Length": 2
          }
        },
        {
          "Kind": "inline-false",
          "Window": null
        }
      ],
      "Reads": [
        {
          "Destination": {
            "Backing": "destination-1",
            "Offset": 1,
            "Length": 3
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-2",
            "Offset": 1,
            "Length": 3
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-3",
            "Offset": 1,
            "Length": 1
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        }
      ],
      "Expected": {
        "Id": "C10-READ-11",
        "Operations": [
          {
            "Ordinal": 1,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-1",
              "RawIndex": 1,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": false,
              "IsFaulted": false,
              "IsCanceled": true,
              "TaskStatusAfterAsTask": "Canceled",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Canceled",
              "Result": null,
              "ExceptionType": "System.Threading.Tasks.TaskCanceledException",
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": true,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": true,
              "ExceptionTokenCanBeCanceled": true,
              "ExceptionTokenIsCancellationRequested": true
            },
            "DestinationAfter": {
              "Backing": "destination-1",
              "RawIndex": 1,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204,
                204
              ]
            }
          },
          {
            "Ordinal": 2,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 2,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                131,
                132,
                204
              ]
            }
          },
          {
            "Ordinal": 3,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-3",
              "RawIndex": 1,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 0,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-3",
              "RawIndex": 1,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204
              ]
            }
          }
        ],
        "Snapshots": [
          {
            "Label": "Constructed",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": true,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  131,
                  132
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": true,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  131,
                  132
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": true,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  131,
                  132
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": true,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "Canceled",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  131,
                  132
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": true,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "Canceled",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  131,
                  132
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": true,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "Canceled",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  131,
                  132
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": true,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  131,
                  132
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": true,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 0,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                131,
                132
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  131,
                  132
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  131,
                  132,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": true,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 0,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                131,
                132
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  131,
                  132
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  131,
                  132,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/3",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": true,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "chunk",
              "RawIndex": 0,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                131,
                132
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  131,
                  132
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  131,
                  132,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/3",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": true,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  131,
                  132
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  131,
                  132,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/3",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": true,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  131,
                  132
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  131,
                  132,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/3",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": true,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  131,
                  132
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  131,
                  132,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "Final",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "chunk",
              "RawIndex": 2,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 3,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": true,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "chunk",
                "Bytes": [
                  131,
                  132
                ]
              },
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  131,
                  132,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              }
            ]
          }
        ],
        "Events": [
          "source:get-enumerator",
          "stream:constructed",
          "read:1:call",
          "source:move:1:already-canceled",
          "source:return:canceled",
          "read:1:returned:Canceled",
          "read:1:completed:Canceled",
          "read:2:call",
          "source:move:2:inline-true",
          "source:return:true",
          "source:current:2",
          "read:2:returned:Succeeded",
          "read:2:completed:Succeeded",
          "read:3:call",
          "source:move:3:inline-false",
          "source:return:false",
          "read:3:returned:Succeeded",
          "read:3:completed:Succeeded"
        ],
        "Counts": {
          "Constructors": 1,
          "OriginalReadCalls": 3,
          "OriginalByteArrayReadCalls": 0,
          "OriginalDisposeSetupCalls": 0,
          "ReadAsTaskCalls": 3,
          "DisposeAsTaskCalls": 0,
          "Snapshots": 14,
          "OriginalFieldReads": 56,
          "OriginalCanReadCalls": 14,
          "WindowHeaderFieldReads": 69,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 3,
          "SourceCurrentGets": 1,
          "SourceDisposeCalls": 0,
          "SourceReleaseCalls": 0,
          "SourceStepsConfigured": 3,
          "SourceStepsConsumed": 3
        }
      },
      "ExpectedComparisonCount": 950
    },
    {
      "Id": "C10-READ-12",
      "Intent": "Forward overlapping CopyTo shares the actual byte[]; the retained remainder sees the overlapping mutation.",
      "CloseBeforeReads": false,
      "ReadTokenInitiallyCanceled": false,
      "SourceTokenInitiallyCanceled": false,
      "Backings": {
        "shared": [
          1,
          2,
          3,
          4,
          5,
          6,
          7
        ],
        "destination-2": [
          201,
          204,
          204,
          202
        ],
        "destination-3": [
          201,
          204,
          202
        ]
      },
      "SourceSteps": [
        {
          "Kind": "inline-true",
          "Window": {
            "Backing": "shared",
            "Offset": 0,
            "Length": 5
          }
        },
        {
          "Kind": "inline-false",
          "Window": null
        }
      ],
      "Reads": [
        {
          "Destination": {
            "Backing": "shared",
            "Offset": 1,
            "Length": 4
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-2",
            "Offset": 1,
            "Length": 2
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-3",
            "Offset": 1,
            "Length": 1
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        }
      ],
      "Expected": {
        "Id": "C10-READ-12",
        "Operations": [
          {
            "Ordinal": 1,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "shared",
              "RawIndex": 1,
              "RawLength": 4,
              "Length": 4,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                2,
                3,
                4,
                5
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 4,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "shared",
              "RawIndex": 1,
              "RawLength": 4,
              "Length": 4,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                1,
                2,
                3,
                4
              ]
            }
          },
          {
            "Ordinal": 2,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 1,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                4,
                204
              ]
            }
          },
          {
            "Ordinal": 3,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-3",
              "RawIndex": 1,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 0,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-3",
              "RawIndex": 1,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204
              ]
            }
          }
        ],
        "Snapshots": [
          {
            "Label": "Constructed",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  1,
                  2,
                  3,
                  4,
                  5,
                  6,
                  7
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  1,
                  2,
                  3,
                  4,
                  5,
                  6,
                  7
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  1,
                  2,
                  3,
                  4,
                  5,
                  6,
                  7
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "shared",
              "RawIndex": 4,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                4
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "shared",
              "RawIndex": 0,
              "RawLength": 5,
              "Length": 5,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                1,
                1,
                2,
                3,
                4
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  1,
                  1,
                  2,
                  3,
                  4,
                  6,
                  7
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "shared",
              "RawIndex": 4,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                4
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "shared",
              "RawIndex": 0,
              "RawLength": 5,
              "Length": 5,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                1,
                1,
                2,
                3,
                4
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  1,
                  1,
                  2,
                  3,
                  4,
                  6,
                  7
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "shared",
              "RawIndex": 4,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                4
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "shared",
              "RawIndex": 0,
              "RawLength": 5,
              "Length": 5,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                1,
                1,
                2,
                3,
                4
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  1,
                  1,
                  2,
                  3,
                  4,
                  6,
                  7
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "shared",
              "RawIndex": 5,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "shared",
              "RawIndex": 0,
              "RawLength": 5,
              "Length": 5,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                1,
                1,
                2,
                3,
                4
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  4,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  1,
                  1,
                  2,
                  3,
                  4,
                  6,
                  7
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "shared",
              "RawIndex": 5,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "shared",
              "RawIndex": 0,
              "RawLength": 5,
              "Length": 5,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                1,
                1,
                2,
                3,
                4
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  4,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  1,
                  1,
                  2,
                  3,
                  4,
                  6,
                  7
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/3",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "shared",
              "RawIndex": 5,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "shared",
              "RawIndex": 0,
              "RawLength": 5,
              "Length": 5,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                1,
                1,
                2,
                3,
                4
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  4,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  1,
                  1,
                  2,
                  3,
                  4,
                  6,
                  7
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "shared",
              "RawIndex": 5,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  4,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  1,
                  1,
                  2,
                  3,
                  4,
                  6,
                  7
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/3",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "shared",
              "RawIndex": 5,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  4,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  1,
                  1,
                  2,
                  3,
                  4,
                  6,
                  7
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/3",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "shared",
              "RawIndex": 5,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  4,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  1,
                  1,
                  2,
                  3,
                  4,
                  6,
                  7
                ]
              }
            ]
          },
          {
            "Label": "Final",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "shared",
              "RawIndex": 5,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  4,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  1,
                  1,
                  2,
                  3,
                  4,
                  6,
                  7
                ]
              }
            ]
          }
        ],
        "Events": [
          "source:get-enumerator",
          "stream:constructed",
          "read:1:call",
          "source:move:1:inline-true",
          "source:return:true",
          "source:current:1",
          "read:1:returned:Succeeded",
          "read:1:completed:Succeeded",
          "read:2:call",
          "read:2:returned:Succeeded",
          "read:2:completed:Succeeded",
          "read:3:call",
          "source:move:2:inline-false",
          "source:return:false",
          "read:3:returned:Succeeded",
          "read:3:completed:Succeeded"
        ],
        "Counts": {
          "Constructors": 1,
          "OriginalReadCalls": 3,
          "OriginalByteArrayReadCalls": 0,
          "OriginalDisposeSetupCalls": 0,
          "ReadAsTaskCalls": 3,
          "DisposeAsTaskCalls": 0,
          "Snapshots": 13,
          "OriginalFieldReads": 52,
          "OriginalCanReadCalls": 13,
          "WindowHeaderFieldReads": 75,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 2,
          "SourceCurrentGets": 1,
          "SourceDisposeCalls": 0,
          "SourceReleaseCalls": 0,
          "SourceStepsConfigured": 2,
          "SourceStepsConsumed": 2
        }
      },
      "ExpectedComparisonCount": 891
    },
    {
      "Id": "C10-READ-13",
      "Intent": "Backward overlapping CopyTo shares the actual byte[] and preserves the unconsumed tail.",
      "CloseBeforeReads": false,
      "ReadTokenInitiallyCanceled": false,
      "SourceTokenInitiallyCanceled": false,
      "Backings": {
        "shared": [
          1,
          2,
          3,
          4,
          5,
          6,
          7
        ],
        "destination-2": [
          201,
          204,
          204,
          202
        ],
        "destination-3": [
          201,
          204,
          202
        ]
      },
      "SourceSteps": [
        {
          "Kind": "inline-true",
          "Window": {
            "Backing": "shared",
            "Offset": 1,
            "Length": 5
          }
        },
        {
          "Kind": "inline-false",
          "Window": null
        }
      ],
      "Reads": [
        {
          "Destination": {
            "Backing": "shared",
            "Offset": 0,
            "Length": 4
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-2",
            "Offset": 1,
            "Length": 2
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-3",
            "Offset": 1,
            "Length": 1
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        }
      ],
      "Expected": {
        "Id": "C10-READ-13",
        "Operations": [
          {
            "Ordinal": 1,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "shared",
              "RawIndex": 0,
              "RawLength": 4,
              "Length": 4,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                1,
                2,
                3,
                4
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 4,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "shared",
              "RawIndex": 0,
              "RawLength": 4,
              "Length": 4,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                2,
                3,
                4,
                5
              ]
            }
          },
          {
            "Ordinal": 2,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 1,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                6,
                204
              ]
            }
          },
          {
            "Ordinal": 3,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-3",
              "RawIndex": 1,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 0,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-3",
              "RawIndex": 1,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204
              ]
            }
          }
        ],
        "Snapshots": [
          {
            "Label": "Constructed",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  1,
                  2,
                  3,
                  4,
                  5,
                  6,
                  7
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  1,
                  2,
                  3,
                  4,
                  5,
                  6,
                  7
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  1,
                  2,
                  3,
                  4,
                  5,
                  6,
                  7
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "shared",
              "RawIndex": 5,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                6
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "shared",
              "RawIndex": 1,
              "RawLength": 5,
              "Length": 5,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                3,
                4,
                5,
                5,
                6
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  2,
                  3,
                  4,
                  5,
                  5,
                  6,
                  7
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "shared",
              "RawIndex": 5,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                6
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "shared",
              "RawIndex": 1,
              "RawLength": 5,
              "Length": 5,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                3,
                4,
                5,
                5,
                6
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  2,
                  3,
                  4,
                  5,
                  5,
                  6,
                  7
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "shared",
              "RawIndex": 5,
              "RawLength": 1,
              "Length": 1,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                6
              ]
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "shared",
              "RawIndex": 1,
              "RawLength": 5,
              "Length": 5,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                3,
                4,
                5,
                5,
                6
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  2,
                  3,
                  4,
                  5,
                  5,
                  6,
                  7
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "shared",
              "RawIndex": 6,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "shared",
              "RawIndex": 1,
              "RawLength": 5,
              "Length": 5,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                3,
                4,
                5,
                5,
                6
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  6,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  2,
                  3,
                  4,
                  5,
                  5,
                  6,
                  7
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "shared",
              "RawIndex": 6,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "shared",
              "RawIndex": 1,
              "RawLength": 5,
              "Length": 5,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                3,
                4,
                5,
                5,
                6
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  6,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  2,
                  3,
                  4,
                  5,
                  5,
                  6,
                  7
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/3",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "shared",
              "RawIndex": 6,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": true,
            "SourceWindow": {
              "Backing": "shared",
              "RawIndex": 1,
              "RawLength": 5,
              "Length": 5,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                3,
                4,
                5,
                5,
                6
              ]
            },
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  6,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  2,
                  3,
                  4,
                  5,
                  5,
                  6,
                  7
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/2",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": "shared",
              "RawIndex": 6,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  6,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  2,
                  3,
                  4,
                  5,
                  5,
                  6,
                  7
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/3",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "shared",
              "RawIndex": 6,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  6,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  2,
                  3,
                  4,
                  5,
                  5,
                  6,
                  7
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/3",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "shared",
              "RawIndex": 6,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  6,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  2,
                  3,
                  4,
                  5,
                  5,
                  6,
                  7
                ]
              }
            ]
          },
          {
            "Label": "Final",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": "shared",
              "RawIndex": 6,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": false,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 2,
            "SourceCurrentGets": 1,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  6,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-3",
                "Bytes": [
                  201,
                  204,
                  202
                ]
              },
              {
                "Id": "shared",
                "Bytes": [
                  2,
                  3,
                  4,
                  5,
                  5,
                  6,
                  7
                ]
              }
            ]
          }
        ],
        "Events": [
          "source:get-enumerator",
          "stream:constructed",
          "read:1:call",
          "source:move:1:inline-true",
          "source:return:true",
          "source:current:1",
          "read:1:returned:Succeeded",
          "read:1:completed:Succeeded",
          "read:2:call",
          "read:2:returned:Succeeded",
          "read:2:completed:Succeeded",
          "read:3:call",
          "source:move:2:inline-false",
          "source:return:false",
          "read:3:returned:Succeeded",
          "read:3:completed:Succeeded"
        ],
        "Counts": {
          "Constructors": 1,
          "OriginalReadCalls": 3,
          "OriginalByteArrayReadCalls": 0,
          "OriginalDisposeSetupCalls": 0,
          "ReadAsTaskCalls": 3,
          "DisposeAsTaskCalls": 0,
          "Snapshots": 13,
          "OriginalFieldReads": 52,
          "OriginalCanReadCalls": 13,
          "WindowHeaderFieldReads": 75,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 2,
          "SourceCurrentGets": 1,
          "SourceDisposeCalls": 0,
          "SourceReleaseCalls": 0,
          "SourceStepsConfigured": 2,
          "SourceStepsConsumed": 2
        }
      },
      "ExpectedComparisonCount": 891
    },
    {
      "Id": "C10-READ-14",
      "Intent": "Pending Boolean false and Int32 zero are real typed results; repeated EOF never asks the source again.",
      "CloseBeforeReads": false,
      "ReadTokenInitiallyCanceled": false,
      "SourceTokenInitiallyCanceled": false,
      "Backings": {
        "destination-1": [
          201,
          204,
          204,
          204,
          202
        ],
        "destination-2": [
          201,
          204,
          204,
          202
        ]
      },
      "SourceSteps": [
        {
          "Kind": "pending-false",
          "Window": null
        }
      ],
      "Reads": [
        {
          "Destination": {
            "Backing": "destination-1",
            "Offset": 1,
            "Length": 3
          },
          "Token": "none",
          "ReleasePending": true,
          "CancelReadBeforeRelease": false
        },
        {
          "Destination": {
            "Backing": "destination-2",
            "Offset": 1,
            "Length": 2
          },
          "Token": "none",
          "ReleasePending": false,
          "CancelReadBeforeRelease": false
        }
      ],
      "Expected": {
        "Id": "C10-READ-14",
        "Operations": [
          {
            "Ordinal": 1,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-1",
              "RawIndex": 1,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": false,
              "IsCompletedSuccessfully": false,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Pending",
              "AsTaskCalls": 1
            },
            "PendingControl": {
              "TaskStatusBeforeRelease": "Pending",
              "ReadTokenCanceledBeforeRelease": false,
              "SourceTaskStatusBeforeRelease": "Pending"
            },
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 0,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-1",
              "RawIndex": 1,
              "RawLength": 3,
              "Length": 3,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204,
                204
              ]
            }
          },
          {
            "Ordinal": 2,
            "ReadToken": "none",
            "DestinationBefore": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            },
            "Invocation": {
              "RootSynchronousEscape": false,
              "ReturnedValueTask": true,
              "IsCompleted": true,
              "IsCompletedSuccessfully": true,
              "IsFaulted": false,
              "IsCanceled": false,
              "TaskStatusAfterAsTask": "Succeeded",
              "AsTaskCalls": 1
            },
            "PendingControl": null,
            "Completion": {
              "Outcome": "Succeeded",
              "Result": 0,
              "ExceptionType": null,
              "ExceptionSameSentinel": false,
              "SentinelMessage": null,
              "DisposedObjectName": null,
              "IsCancellationException": false,
              "ExceptionTokenMatchesReadArgument": false,
              "ExceptionTokenMatchesCaseRead": false,
              "ExceptionTokenMatchesSource": false,
              "ExceptionTokenCanBeCanceled": false,
              "ExceptionTokenIsCancellationRequested": false
            },
            "DestinationAfter": {
              "Backing": "destination-2",
              "RawIndex": 1,
              "RawLength": 2,
              "Length": 2,
              "IsEmpty": false,
              "IsDefault": false,
              "Bytes": [
                204,
                204
              ]
            }
          }
        ],
        "Snapshots": [
          {
            "Label": "Constructed",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 0,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "SourceMove/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "None",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/1",
            "Closed": false,
            "Ended": false,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 0,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "Pending",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/1",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "Succeeded",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "BeforeRead/2",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "Succeeded",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterReturn/2",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "Succeeded",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "AfterRead/2",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "Succeeded",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          },
          {
            "Label": "Final",
            "Closed": false,
            "Ended": true,
            "Current": {
              "Backing": null,
              "RawIndex": 0,
              "RawLength": 0,
              "Length": 0,
              "IsEmpty": true,
              "IsDefault": true,
              "Bytes": []
            },
            "CanRead": true,
            "SourceIdentity": true,
            "SourceGetEnumeratorCalls": 1,
            "SourceMoveNextCalls": 1,
            "SourceCurrentGets": 0,
            "SourceDisposeCalls": 0,
            "SourceReleaseCalls": 1,
            "ConstructorTokenMatched": true,
            "ReadTokenCanceled": false,
            "SourceTokenCanceled": false,
            "SourceHasCurrent": false,
            "SourceWindow": null,
            "SourceTaskStatus": "Succeeded",
            "Backings": [
              {
                "Id": "destination-1",
                "Bytes": [
                  201,
                  204,
                  204,
                  204,
                  202
                ]
              },
              {
                "Id": "destination-2",
                "Bytes": [
                  201,
                  204,
                  204,
                  202
                ]
              }
            ]
          }
        ],
        "Events": [
          "source:get-enumerator",
          "stream:constructed",
          "read:1:call",
          "source:move:1:pending-false",
          "source:return:pending",
          "read:1:returned:Pending",
          "source:release:1:false",
          "read:1:completed:Succeeded",
          "read:2:call",
          "read:2:returned:Succeeded",
          "read:2:completed:Succeeded"
        ],
        "Counts": {
          "Constructors": 1,
          "OriginalReadCalls": 2,
          "OriginalByteArrayReadCalls": 0,
          "OriginalDisposeSetupCalls": 0,
          "ReadAsTaskCalls": 2,
          "DisposeAsTaskCalls": 0,
          "Snapshots": 9,
          "OriginalFieldReads": 36,
          "OriginalCanReadCalls": 9,
          "WindowHeaderFieldReads": 39,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 1,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 0,
          "SourceReleaseCalls": 1,
          "SourceStepsConfigured": 1,
          "SourceStepsConsumed": 1
        }
      },
      "ExpectedComparisonCount": 500
    }
  ],
  "ExpectedComparisonCount": 14494,
  "ExpectedCounts": {
    "Constructors": 14,
    "OriginalReadCalls": 44,
    "OriginalByteArrayReadCalls": 0,
    "OriginalDisposeSetupCalls": 1,
    "ReadAsTaskCalls": 44,
    "DisposeAsTaskCalls": 1,
    "Snapshots": 192,
    "OriginalFieldReads": 768,
    "OriginalCanReadCalls": 192,
    "WindowHeaderFieldReads": 1023,
    "SourceGetEnumeratorCalls": 14,
    "SourceMoveNextCalls": 30,
    "SourceCurrentGets": 14,
    "SourceDisposeCalls": 1,
    "SourceReleaseCalls": 4,
    "SourceStepsConfigured": 32,
    "SourceStepsConsumed": 30
  },
  "PreviousCasebook": {
    "Path": "/workspace/scratch/fb50e887a06b/research/c10-readasync-reference-next-01/cases.json",
    "Sha256": "b02b24dabb6c23d908489b40893658707fd6d44d247d740c9fbdceba08e52d8b",
    "UnchangedCaseCount": 13
  },
  "Boundary": "Source-only additional version. Existing thirteen complete case objects and expected values are unchanged; only pending-false/default-result case 14 is appended. No CLR, fixture, compiler, Producer, Verifier, Consumer or generated target has been executed to prepare these definitions. Localized framework exception messages are retained separately by the future harness, without making them comparison keys."
}
```

## Original-input four-root request

Exact source SHA-256 `6d5b8701089cb8f760630c081b9796aee27646b2d27b625945eb9bdf1581c353`; 3,311 bytes.

```json
{
  "Profile": "c10-readasync-01",
  "Scope": "c10-readasync-generated-next-01",
  "Builds": [],
  "Assemblies": [
    "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll",
    "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/Korda.JavaScript.Contracts.dll"
  ],
  "Roots": [
    {
      "Name": "Create",
      "Assembly": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll",
      "Type": "RetainedReadNext01.NativeC10BodyStream",
      "Method": ".ctor",
      "Parameters": [
        "System.Collections.Generic.IAsyncEnumerable`1[[System.ReadOnlyMemory`1[[System.Byte, System.Private.CoreLib, Version=11.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e]], System.Private.CoreLib, Version=11.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e]]",
        "System.Threading.CancellationToken"
      ],
      "Returns": "System.Void",
      "PeSha256": "c55e88525dc6cdcc106fa05f28cafbaf72e4e43bec8aafe90effcfa7ac2ad43e",
      "MetadataMvid": "2cb24410-f19a-4757-96e4-2ba8601bb8d3",
      "MethodDefToken": 100663489,
      "RawSignature": "20020115128149011511814501051180dd"
    },
    {
      "Name": "Read",
      "Assembly": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll",
      "Type": "RetainedReadNext01.NativeC10BodyStream",
      "Method": "ReadAsync",
      "Parameters": [
        "System.Memory`1[[System.Byte, System.Private.CoreLib, Version=11.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e]]",
        "System.Threading.CancellationToken"
      ],
      "Returns": "System.Threading.Tasks.ValueTask`1[[System.Int32, System.Private.CoreLib, Version=11.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e]]",
      "PeSha256": "c55e88525dc6cdcc106fa05f28cafbaf72e4e43bec8aafe90effcfa7ac2ad43e",
      "MetadataMvid": "2cb24410-f19a-4757-96e4-2ba8601bb8d3",
      "MethodDefToken": 100663490,
      "RawSignature": "2002151180ed0108151180fd01051180dd"
    },
    {
      "Name": "Dispose",
      "Assembly": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll",
      "Type": "RetainedReadNext01.NativeC10BodyStream",
      "Method": "DisposeAsync",
      "Parameters": [],
      "Returns": "System.Threading.Tasks.ValueTask",
      "PeSha256": "c55e88525dc6cdcc106fa05f28cafbaf72e4e43bec8aafe90effcfa7ac2ad43e",
      "MetadataMvid": "2cb24410-f19a-4757-96e4-2ba8601bb8d3",
      "MethodDefToken": 100663491,
      "RawSignature": "2000118101"
    },
    {
      "Name": "CanRead",
      "Assembly": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll",
      "Type": "RetainedReadNext01.NativeC10BodyStream",
      "Method": "get_CanRead",
      "Parameters": [],
      "Returns": "System.Boolean",
      "PeSha256": "c55e88525dc6cdcc106fa05f28cafbaf72e4e43bec8aafe90effcfa7ac2ad43e",
      "MetadataMvid": "2cb24410-f19a-4757-96e4-2ba8601bb8d3",
      "MethodDefToken": 100663493,
      "RawSignature": "200002"
    }
  ],
  "RuntimeSource": "/workspace/scratch/fb50e887a06b/research/c10-readasync-core-01/runtime-template.mjs"
}
```
