# Original C10 disposal across mixed values, retained state and typed awaiters

> Twenty-third clean-environment research increment. The same original PE passes
> the new CLR reference, actual Producer/Verifier admission, static publication,
> and ordinary/compact generated execution. Independent raw-result reviews are
> complete. Two genuine normal-input Verifier failures and all source corrections
> remain in the history. This is finite research evidence, not product acceptance.
>
> Related records: [ordinary value-copy boundaries](value-copy-boundaries-round4.md),
> [retained original reads](full-stack-retained-http-read-round4.md),
> [pending cleanup](full-stack-pending-cleanup-round4.md), and
> [review scope](review-round3.md).

## 1. Actual same-PE outcome and the evidence boundary

Five new controlled-source inputs execute the existing
`RetainedReadNext01.NativeC10BodyStream` constructor and `DisposeAsync` on the
unchanged original PE. One separately compiled ordinary CLR harness performs
five constructions, fifteen top-level disposal calls and thirty-five original
`CanRead` getter calls. Seven snapshots per input read four private fields,
giving 140 field reads. All 902 recursively defined comparisons pass, including
the complete event sequence, pending status, exception identity and all field
observations.

This is a component-sized continuation of the retained C10 work. It selects
three exact original entry points and the two original compiler-generated
state-machine bodies required by their real metadata: five bodies containing
310 IL bytes. It does not recompile the original fixture, rewrite its async
method, run the full `ReadAsync` closure, or replay HTTP and serializer inputs.
The earlier ordinary value-copy increment remains a separate six-input result;
its totals are not re-counted here.

| Evidence already recorded | Actual count or result |
| --- | ---: |
| New controlled disposal definitions | 5 |
| Original fixture compilations or changes | 0 |
| New observation-harness compilations / CLR processes | 1 / 1 |
| Original constructors / top-level DisposeAsync / original CanRead calls | 5 / 15 / 35 |
| Snapshots / private field reads / explicit current-value seeds | 35 / 140 / 5 |
| Complete-row comparisons / failed comparisons | 902 / 0 |
| Original ReadAsync calls in this reference stage | 0 |
| Native execution input pins / changed pins | 522 / 0 |
| Native result review checks / pinned review assets | 6,386 / 537 |
| Compiler, CLR or generated workload reruns by that independent review | 0 |

The native stage itself invokes no Producer, Verifier, static Consumer or
generated target. Its physical five-body inventory is a passive metadata fact;
the native harness does not instrument dynamic `MoveNext` or `SetStateMachine`
entries. Native source calls, original entry calls, generated runtime counters
and passive review checks are distinct observation domains.

The ninth private research core admits this original component after two
retained Verifier failures and narrowly reviewed corrections. One static
Consumer and the first ordinary and compact target processes then pass. Each
format makes 902 definition comparisons, 902 same-PE CLR comparisons and 60
runtime invariant checks; all pass. The actual admission review records 13,155
passive checks over 1,322 assets; the complete generated review records 65,039
checks over 1,385 unique assets. Sections 5 and 6 bind those separate evidence
levels to their actual files and authorship boundaries.

All 37 frozen eighth-core source files remain unchanged. The new private core
does not change public Contracts, the 529-key/524-row BCL-credit union, the 75
planned-candidate tasks, their implementation_authorized=false values, or the
74-start/438-acceptance/506-distinct-edge/20-node-path graph. Full async/BCL and
product acceptance remain outside this component.

## 2. The original method and the five complete definitions

The relevant original source is small:

```csharp
private readonly IAsyncEnumerator<ReadOnlyMemory<byte>> _source;
private ReadOnlyMemory<byte> _current;
private bool _ended, _closed;

internal NativeC10BodyStream(
    IAsyncEnumerable<ReadOnlyMemory<byte>> source,
    CancellationToken cancellation) =>
    _source = source.GetAsyncEnumerator(cancellation);

public override async ValueTask DisposeAsync()
{
    if (_closed) return;
    _closed = true;
    _current = default;
    await _source.DisposeAsync().ConfigureAwait(false);
    GC.SuppressFinalize(this);
}

public override bool CanRead => !_closed;
```

This excerpt only changes formatting for readability. Appendix A preserves the
complete retained source bytes, including the surrounding original `ReadAsync`
implementation that is outside this component. Original PE metadata, rather
than recompilation of this excerpt, identifies all selected bodies.

Each definition creates a fresh controlled source and calls the original
internal constructor with `CancellationToken.None`. The source implements both
the exact closed `IAsyncEnumerable<ReadOnlyMemory<byte>>` and
`IAsyncEnumerator<ReadOnlyMemory<byte>>` interfaces; `GetAsyncEnumerator`
returns that same object. Its `MoveNextAsync` and `Current` are not used by any
definition. The source records one disposal entry and returns one of five
source-defined results:

| Id | Mode | Source disposal behavior | First returned task status | First completion | Comparisons |
| --- | --- | --- | --- | --- | ---: |
| C10-DISPOSE-01 | sync-success | Already successful ValueTask | Succeeded | Success | 180 |
| C10-DISPOSE-02 | pending-success | TaskCompletionSource task; explicit later success | Pending | Success | 181 |
| C10-DISPOSE-03 | sync-fault | ValueTask containing the sentinel fault | Faulted | Fault | 180 |
| C10-DISPOSE-04 | pending-fault | TaskCompletionSource task; explicit later sentinel fault | Pending | Fault | 181 |
| C10-DISPOSE-05 | direct-throw | Throw the sentinel before returning a ValueTask to the original method | Faulted | Fault | 180 |

The last row's “Faulted” describes the ValueTask returned by the original async
`DisposeAsync` root. The source throws synchronously inside the original
`MoveNext` protected region, and the original catch records that exception
through its builder. In all five rows the root returns a ValueTask without a
synchronous exception escaping to the caller. The fault is observed when the
returned operation is awaited.

The sentinel is one `System.InvalidOperationException` object per case, with
message `C10 disposal sentinel / ` followed by its mode. All three fault cases
preserve the same sentinel object through the original method, not merely its
type or message. No case exercises cancellation or a source-backed
`IValueTaskSource` token. `CancellationTokenMatched=true` concerns the explicitly
passed default token; it is not a cancellation-delivery result.

### 2.1 Ordered calls and observations

After construction, the harness records a `Constructed` snapshot. It then makes
one explicit reflective setup write: `_current` receives a two-byte slice
`[32,48]` of the array `[16,32,48,64]`, and `Initial` is recorded. This seed is a
test precondition. It is neither an execution of `ReadAsync` nor an
implementation of disposal. The original method is solely responsible for
clearing the field.

The first original disposal is invoked and its returned ValueTask is inspected
for completion, success, fault and cancellation. It is converted to a Task
exactly once; later status and await observations use that Task. Inside the
source's first disposal entry, an observation callback records
`SourceDisposeEntry`. After the root returns, the harness records `AfterFirst`.

The harness next invokes the second original disposal before releasing a
pending first operation, awaits the second result, records `AfterSecond`, and
records the first task's status. Only then does a pending definition release
its TaskCompletionSource. It awaits the first result and records
`AfterCompletion`, invokes and awaits a third original disposal, and records
`AfterThird`. There are no sleeps, elapsed-time thresholds or polling-based
ordering decisions. The pending source uses
`TaskCreationOptions.RunContinuationsAsynchronously`.

The second disposal succeeds while the first is still pending in both pending
definitions. It does not dispose the source a second time. The third disposal
also succeeds in every definition, including after an earlier fault. These
results follow the original `_closed` fast path and expose a meaningful
ordering: the stream marks itself closed before awaiting the source's result.

### 2.2 Complete snapshot semantics

Every snapshot records the same thirteen properties:
`Closed`, `Ended`, `CurrentLength`, `CurrentBytes`, `CurrentIsDefault`,
`CanRead`, `SourceIdentity`, `SourceGetEnumeratorCalls`, `SourceMoveNextCalls`,
`SourceCurrentGets`, `SourceDisposeCalls`, `GateReleaseCalls`, and
`CancellationTokenMatched`. Four raw reflection reads obtain `_closed`,
`_ended`, `_current` and `_source`; `CanRead` is a separate invocation of the
original getter. `CurrentIsDefault` uses the actual CLR
`ReadOnlyMemory<byte>.Equals(default(ReadOnlyMemory<byte>))` observation.

| Snapshot | Closed / CanRead | Current | Source disposal count | Gate release count |
| --- | --- | --- | ---: | ---: |
| Constructed | false / true | Default, length 0, empty bytes | 0 | 0 |
| Initial | false / true | Nondefault slice, length 2, bytes `[32,48]` | 0 | 0 |
| SourceDisposeEntry | true / false | Default, length 0, empty bytes | 1 | 0 |
| AfterFirst | true / false | Default, length 0, empty bytes | 1 | 0 |
| AfterSecond | true / false | Default, length 0, empty bytes | 1 | 0 |
| AfterCompletion | true / false | Default, length 0, empty bytes | 1 | 1 in pending modes, otherwise 0 |
| AfterThird | true / false | Default, length 0, empty bytes | 1 | 1 in pending modes, otherwise 0 |

In all thirty-five snapshots, `Ended=false`, `SourceIdentity=true`,
`SourceGetEnumeratorCalls=1`, `SourceMoveNextCalls=0`, `SourceCurrentGets=0`,
and `CancellationTokenMatched=true`. The source-entry observation already sees
the cleared current value, closed flag and false original getter. No post-return
host write is responsible for those values. The final backing bytes remain
`[16,32,48,64]` in all five rows.

All fifteen original root calls have `RootSynchronousEscape=false`,
`RootExceptionType=null`, `RootExceptionMessage=null`,
`RootExceptionSameSentinel=false`, and `ReturnedValueTask=true`. Every second
and third call is completed successfully, is neither faulted nor canceled,
converts to a succeeded task, and completes successfully when awaited. The
first call is completed successfully only in sync-success; pending modes are
initially incomplete with no fault/cancellation flag; the remaining first
calls are completed and faulted. No call is canceled.

All completions have `WasAwaited=true`. Successful completions have null
exception type/message and false sentinel comparison. Faulted first
completions have the exact sentinel type/message and
`ExceptionSameSentinel=true`. `FirstTaskStatusAfterSecond` remains Pending for
the two pending modes, Succeeded for sync-success and Faulted for both
already-faulted modes. `OriginalDisposeCalls=3` and `CurrentSeedWrites=1` are
actual per-case counter differences.

The ordered event arrays are part of the definition. They start with source
enumerator acquisition, construction and seed; surround each original call and
await; distinguish source completion, pending, faulted and direct-throw entry;
and place explicit pending release after successful second completion and
before awaiting first completion. Appendix B retains all five exact arrays and
all nested properties without abbreviation.

### 2.3 What the 902 comparisons count

The recursive comparator first requires matching JSON kinds. For an object it
records one exact property-set comparison and recurses through the ordered
property names. For an array it records one array-length comparison and then
compares every element in order. Scalars use exact string, numeric-text,
Boolean or null comparison. The total includes object shape and array-length
checks as well as scalar values and event entries. It is not 902 distinct input
definitions or 902 independent scalar fields.

The casebook is source-defined and sealed before harness compilation. The
reference observations were not copied back into the expectations. The full
902-entry raw comparison ledger is retained alongside the complete five rows.
The independent native reviewer reconstructs the expected behavior from source
and checks the raw comparison labels and outcomes against the sealed casebook.

## 3. Exact original PE, five bodies and the actual exception region

The retained fixture is the 66,560-byte `NativeReference.dll`, SHA-256
`c55e88525dc6cdcc106fa05f28cafbaf72e4e43bec8aafe90effcfa7ac2ad43e`,
MVID `2cb24410-f19a-4757-96e4-2ba8601bb8d3`. Its source input is the retained
3,491-byte `C10ClientInput.cs`, SHA-256
`eec8423f30dbda85389206c6748393fc7cfb0fc35b1df48f8e450d3610fd6f99`.
The new harness loads this existing PE. It does not build another version of
the fixture from source.

| Original body | MethodDef | Raw signature | IL bytes |
| --- | --- | --- | ---: |
| NativeC10BodyStream constructor | `0x060000c1` | `20020115128149011511814501051180dd` | 20 |
| DisposeAsync kickoff | `0x060000c3` | `2000118101` | 55 |
| get_CanRead | `0x060000c5` | `200002` | 10 |
| `<DisposeAsync>d__6.MoveNext` | `0x060000f8` | `200001` | 212 |
| `<DisposeAsync>d__6.SetStateMachine` | `0x060000f9` | `2001011280e1` | 13 |
| Total | 3 explicit roots, 2 metadata-required bodies | | 310 |

The IL SHA-256 values in the same order are:

```text
1669d00f4a17ced3bef5e94d0b7d44743b42d6d9ceb8b5540b5ee977e3dfe374
4bcbafcc4cd52770727e30e3207fa739a55c5383708972549dad9b1bd659a868
df0256e52a789b51521728d30859e7ed3fdfdf71bee79cbf9adfe4e659257545
fb820c4280473a6312531852d4625908cef734f28b360ba3d7e7cdf2a7b0e300
927593a49ce21917125b88a0e40355a289351f02e7a6f6dcdda5944ab7111325
```

The stream owner is original TypeDef `0x02000014`; the nested state machine is
TypeDef `0x02000020`. The state machine is a sealed Auto-layout value with four
physical fields, in metadata order: `<>1__state` Int32, `<>t__builder`
AsyncValueTaskMethodBuilder, `<>4__this` NativeC10BodyStream reference, and
`<>u__1` ConfiguredValueTaskAwaiter. Its actual MethodImpl rows
`0x1900000c` and `0x1900000d` link the original bodies to the exact
`IAsyncStateMachine.MoveNext` and `SetStateMachine` declarations.

`MoveNext` has MaxStack 3, InitLocals, seven local slots, and one typed
`System.Exception` catch. The local types are Int32, the stream reference,
`ReadOnlyMemory<byte>`, configured ValueTask awaiter, ValueTask, configured
ValueTask awaitable, and Exception. The physical try range is `[14,167)` and
the catch handler is `[167,192)`. There is no filter, finally, switch or
backward branch in this body.

| IL offset or range | Original operation and consequence |
| --- | --- |
| 1 and 8 | Load the state and original stream receiver into locals. |
| 14–25 | Enter the try; inspect `_closed`; an already-closed invocation leaves to success completion at 192. |
| 32, 40, 47 | Set `_closed=true`, initialize a default ROM local, and store it into `_current`. |
| 53–85 | Load `_source`, invoke its exact disposal interface member at 58, ConfigureAwait(false) at 68, GetAwaiter at 77, and IsCompleted at 85. |
| 90–122 | Branch to result if complete; otherwise store state 0 and the awaiter, take exact builder/awaiter/state locations, register AwaitUnsafeOnCompleted at 117, and leave to return. |
| 124–147 | Resume path reloads the saved awaiter, clears its state field, and sets state -1. |
| 154, 160 | GetResult may throw inside the real try; successful completion then calls GC.SuppressFinalize on the original receiver. |
| 167–190 | Original catch stores state -2, invokes builder.SetException at 185, and leaves to return. |
| 192–211 | Success epilogue stores state -2, invokes SetResult at 206, and returns. |

The builder's `SetResult` and `SetException` calls occur outside the protected
try. A generated lowering must preserve that placement. It must not introduce
another catch around all async completion or use a host state machine that
changes which faults the original region catches.

The first passive selection contained four bodies and 300 IL bytes. The actual
reference observes the original `CanRead` getter at every snapshot. Selecting
that getter as the third explicit generated root therefore adds its ten real IL
bytes and avoids implementing `!_closed` as a replacement host calculation.
This extension does not bring `ReadAsync` into the selected closure.

## 4. Seven runtime value families and fifteen exact substitutions

The physically inspected CoreLib is
`System.Private.CoreLib, Version=11.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e`,
module `System.Private.CoreLib.dll`, SHA-256
`44c059630500c14dff53fea4d8f9fa7b52bc4a2311787ec04d9ec631cfdf1974`,
MVID `c12b3b25-0721-492f-92ae-ae6f3dce20c4`. Its exact physical headers and
field signatures supply the admitted mixed-value schema. The original state
machine is an additional value declaration, separate from the seven runtime
families below.

| Runtime value declaration | TypeDef | Physical layout / readonly | Complete instance fields in metadata order |
| --- | --- | --- | --- |
| `ReadOnlyMemory<T>` | `0x0200018c` | Sequential, Pack0, no declared size; readonly | `_object: Object`, `_index: Int32`, `_length: Int32`; all readonly |
| CancellationToken | `0x0200033c` | Sequential, Pack0, no declared size; readonly | `_source: CancellationTokenSource`; readonly |
| VoidTaskResult | `0x0200041f` | Sequential, Pack0, **declared Size1**; readonly | Empty physical field set |
| ValueTask | `0x0200044b` | Auto, Pack0, no declared size; readonly | `_obj: Object`, `_token: Int16`, `_continueOnCapturedContext: Boolean`; all readonly |
| AsyncValueTaskMethodBuilder | `0x0200070e` | Auto, Pack0, no declared size; mutable | `m_task: Task<VoidTaskResult>` |
| ConfiguredValueTaskAwaitable | `0x02000737` | Auto, Pack0, no declared size; readonly | `_value: ValueTask`; readonly |
| ConfiguredValueTaskAwaitable+ConfiguredValueTaskAwaiter | `0x02000738` | Auto, Pack0, no declared size; readonly | `_value: ValueTask`; readonly |

Static sentinel fields, literal masks and other static implementation fields do
not become instance-layout entries. Complete instance-field order, actual
readonly markers, direct interface identities and exact generic argument
contexts remain present. The declared DirectInterfaces are metadata facts;
they do not imply that every possible interface member is executable in this
finite profile.

Values use the existing public `CopiedStruct` / `FieldwiseValueCopy` contract.
Their explicit default/copier/equality/hash/constructor helper slots remain
null. Nested values copy recursively; reference fields preserve identity.
Runtime-owned reference declarations such as Task, `Task<T>`,
CancellationTokenSource, Stream and reached framework interfaces use exact
nominal headers and identity policy. Their finite header tables do not claim
complete object layouts or a compiled CoreLib implementation.

### 4.1 The Size1 correction is part of the evidence history

During static article preparation, inspection of the retained physical header
identified a pre-admission source bug: the initial new-core value gate required
every DeclaredSize to be absent, which would reject the actual empty
VoidTaskResult. The first source review was reopened before any original-PE
Producer invocation. The independent compiler reviewer then parsed the raw
ClassLayout row `0x0f000035`, bytes `0000010000001f04`, independently confirming
Pack0, Size1 and the exact TypeDef parent.

The correction is deliberately exact. Only the pinned CoreLib VoidTaskResult
can have DeclaredSize1; it must be readonly, Sequential, nongeneric, Pack0 and
have no physical fields. All other admitted values still require no declared
size. Producer preserves the actual declaration; Verifier independently checks
it; Consumer retains it in the descriptor; Runtime recognizes the exact pinned
module and full type symbol. Empty logical field slots may represent this
value. Size1 is not a measured CLR allocation size, a JavaScript buffer length
or a general host byte-layout claim.

All prior source candidates, compiler receipts and source-review reports remain
preserved. Protocol and Producer each required a fourth source build for this
correction. These builds and their source review are preparation evidence, not
successful original-input execution.

### 4.2 Exact physical members mapped to general runtime roles

The following fifteen members are the selected physical CoreLib substitution
set. All token numbers refer to the pinned CoreLib above, not the fixture's
MemberRef table. Closed type and method arguments are retained separately from
the open physical method header.

| Runtime role | Exact physical member | MethodDef |
| --- | --- | --- |
| stream.ctor | System.IO.Stream::.ctor() | `0x060090be` |
| async-enumerable.get-enumerator | `IAsyncEnumerable<T>.GetAsyncEnumerator(CancellationToken)` | `0x0600a411` |
| async-disposable.dispose | IAsyncDisposable.DisposeAsync() | `0x060014d3` |
| asyncvt.create | AsyncValueTaskMethodBuilder.Create() | `0x060080c5` |
| asyncvt.start | `AsyncValueTaskMethodBuilder.Start<TStateMachine>(ref TStateMachine)` | `0x060080c6` |
| asyncvt.task | AsyncValueTaskMethodBuilder.get_Task() | `0x060080ca` |
| asyncvt.await-unsafe | `AsyncValueTaskMethodBuilder.AwaitUnsafeOnCompleted<TAwaiter,TStateMachine>(ref TAwaiter, ref TStateMachine)` | `0x060080cc` |
| asyncvt.set-result | AsyncValueTaskMethodBuilder.SetResult() | `0x060080c8` |
| asyncvt.set-exception | AsyncValueTaskMethodBuilder.SetException(Exception) | `0x060080c9` |
| asyncvt.set-state-machine | AsyncValueTaskMethodBuilder.SetStateMachine(IAsyncStateMachine) | `0x060080c7` |
| valuetask.configure-await | ValueTask.ConfigureAwait(Boolean) | `0x06004314` |
| configured-vt.get-awaiter | ConfiguredValueTaskAwaitable.GetAwaiter() | `0x06008164` |
| configured-vt-awaiter.is-completed | ConfiguredValueTaskAwaiter.get_IsCompleted() | `0x06008166` |
| configured-vt-awaiter.get-result | ConfiguredValueTaskAwaiter.GetResult() | `0x06008167` |
| gc.suppress-finalize | System.GC.SuppressFinalize(Object) | `0x06000553` |

Helper authority is `korda.async`, version 1, with ABI 0.3 and Managed boundary.
SourceAuthority is `korda.async`; SourceSymbol is the common typed dispatcher
`asyncMember`. The implementation hash binds the complete candidate
`runtime-template.mjs`; each mapping includes its real source path, exact open
signature, actual closed invocation context and explicit effect declaration.
These are source-informed runtime substitutions. They are not claims that the
physical CoreLib member bodies or their transitive dependency closure were
compiled to JavaScript.

The real `IAsyncStateMachine` declarations remain header-only slots, and the
original MethodImpl rows select the managed bodies. No invented IL body is
assigned to an abstract declaration. Original fixture MethodSpecs
`0x2b000015` and `0x2b000028` supply the actual Start and AwaitUnsafe arguments;
the latter's generic constraints identify exact `ICriticalNotifyCompletion`
and `IAsyncStateMachine` owners. The current Runtime accepts only admitted
closed contexts and the state-machine interface owner supplied by those
constraints. A method name such as “MoveNext” alone does not authorize dispatch.

The optional CancellationToken metadata on GetAsyncEnumerator remains physical
optional/default metadata even though the constructor explicitly supplies the
argument. Header-only members retain true physical flags and no fake
BinaryOrigin. Real managed IL members retain exact binary provenance even when
their execution is replaced by an explicitly registered runtime member.

### 4.3 Source algorithms reused and host obligations retained

Ten official .NET runtime source files were retained from commit
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`. `upstream/sources.json` records each
original URL, Git blob identity, byte length and SHA-256. This is an exact
algorithm-reference revision. It is not asserted to be the build provenance
of the installed CoreLib binary; the installed binary has its own independent
PE/MVID/header pins.

The source algorithm explains why builder copying matters. Start calls the
state machine synchronously. A synchronously successful builder can retain a
success sentinel and return the default successful ValueTask. On first
suspension, the Task reference must be written into the builder before copying
the state machine into its retained box, so that the copied builder and the
kickoff result share one completion identity. A continuation must resume the
box's state location, and completion must release that retained state. The
candidate Runtime follows that ordering using typed storage and the exact
original MethodImpl body.

ValueTask, configured awaitable and configured awaiter source show the nested
value copies and the separate status, continuation-registration and result
operations. The current candidate covers inline success and Task-backed
ValueTask with token zero. It retains `_continueOnCapturedContext` as data and
handles the original ConfigureAwait(false) path. It rejects source-backed
IValueTaskSource carriers and unimplemented token paths. Its private context
storage is not evidence of general ExecutionContext or scheduler equivalence.

Official source can directly describe the managed value transformations and
ordering, but it also uses Task internals, state-machine boxes, context capture,
debugger/instrumentation hooks, Unsafe and host scheduling behavior. This
component does not compile that complete closure. A JavaScript host must supply
the typed Task and continuation substrate and the controlled external source;
those substitutions remain explicit RuntimeCatalog entries. The business
state machine, field updates, branch decisions, await sites and catch remain
the original imported IL. No helper is allowed to implement a special C10
disposal result from its mode.

Exact InvalidOperationException identity is included as an observation input for
the controlled sentinel. No exception constructor or body is imported for that
purpose. The presence of original GC.SuppressFinalize IL and a runtime role
does not measure finalizer behavior or establish a JavaScript GC contract.

## 5. Public IR, actual admission and generated execution

The private bundle/proof identity is version 9, profile `c10-dispose-01`.
Existing public Contracts and C03 remain unchanged. The prepared entry request
uses PE SHA-256, MVID, MethodDef token and raw signature together, permitting
the actual internal constructor and instance methods to be selected without
weakening unpinned legacy static-root rules. EntryPoint retains its existing
name/module/method form.

Nested type keys include the exact declaring type key and metadata name.
Byref signatures retain a framed element signature, and public parameters carry
their element TypeId with RefKind.Ref. Existing Location nodes represent
struct `this`, local addresses and struct-owned field addresses; ordinary
value operations retain explicit copy requirements. Actual closed generic
builder arguments and original MethodImpl links supply closure discovery.
There is no new handwritten state-machine IR.

The mixed-value candidate preserves the existing all-Int32 buffer path for
compatible values, while runtime BCL/state-machine values use typed fieldwise
slots. Nested fields copy recursively; references keep exact identity.
Struct-field addresses resolve against the current parent location. This
profile does not expose raw offsets, Unsafe pointers, class-owned field
addresses or escaping byrefs.

The generated runner calls the same three original roots and
observes the same seven snapshots per case. Its source adapter is one private
carrier implementing both exact interface brands, and `_source` is compared to
that original enumerable carrier. Its final seed observation reads actual
private memory backing, rather than only the caller array that was initially
copied into the runtime. The runner's mode controls the external source only;
it does not implement the original method or populate observations from the
native expected rows.

| Evidence level | Actual status | Independent review status |
| --- | --- | --- |
| Original-PE Producer import | One successful first import | Passed with actual admission review |
| Verifier admission | Third normal attempt accepted; first two failures retained | 13,155 passive checks / 1,322 assets passed |
| Static Consumer publication | First process passed; two modules / four generated module files | Included in the complete 65,039-check generated review |
| Ordinary generated process | First process passed all five complete rows | Same complete generated review; exact ordinary loaded bytes |
| Compact generated process | Separate first process passed all five complete rows | Same complete generated review; separate compact loaded bytes |

### 5.1 First actual import and retained internal Verifier failure

After the static/CLR draft was prepared and its earlier text preserved,
`producer-attempt-01` executed once and finished with exit code 0. The actual
execution receipt records 1,236 unchanged input pins, no fixture compilation,
no native reference replay, and no target execution. It produced the original
three-entry, five-body public-C03 bundle:

| Imported public-C03 inventory | Actual first Producer output |
| --- | ---: |
| Modules | 2 |
| TypeIds, including imported type uses | 73 (24 fixture / 49 CoreLib) |
| Fields | 18 (8 fixture / 10 CoreLib) |
| Method headers | 22 (5 fixture / 17 CoreLib) |
| Managed bodies | 5, all in the original fixture module |
| Expressions | 351 |
| Runtime catalogs / mapped member contexts | 1 / 15 |
| Canonical JSON bytes | 48,302,603 |

Canonical SHA-256 is
`59ee52cd41a6efd8f27e2b621ad9173affef0b02f6a13021f57536848455e6f5`.
The large JSON byte count is a serialization observation. It is not a JavaScript
output size, a runtime memory measurement or a performance result. Producer
receipt SHA bindings identify its DLL
`d7fc60ee659587c0cde696b0ca48bc6a9e68ee2dae3d9632568efb346c84f6bb`
and Protocol DLL
`46d056ef85c679c5e321a5eba604f228857dfa338fab972d7f35148a2cef7677`.

The first Verifier invocation then used that same canonical and exited 5.
Its retained `rejection.json` reports `Category=INTERNAL_EXCEPTION`,
`Rule=System.ArgumentException`: `AsyncVerifier.Initialize` attempted to
resolve TypeDef `0x02000001`, the physical special module type, through
`RuntimeModule.ResolveType`. Both `CanonicalWritten` and `ProofWritten` are
false. All 1,243 stage input pins remained unchanged.

This is an actual Verifier implementation failure. It is neither a semantic
rejection of the original input nor an accepted proof. The independent
Verifier owner subsequently corrected the physical reader; a separate reviewer
checked that correction before the next invocation. The successful first
Producer output remains the fixed input. At that historical checkpoint the
Consumer and targets had not run; their later first executions are recorded in
section 5.4. No Producer rerun hides the failed downstream attempt.

The execution receipt hashes are
`8db8439803b521e73d7e84fb4b9aeb992f0a58594ad97fb5b9669f3d47102acf`
for Producer and
`0ceb2c6866d25cc17119b59de5e0ef4c0fdb2fc3ac07336037d4cd9d24686e8f`
for the first Verifier attempt. Their exact paths and raw failure artifact are
included in the retained evidence table below. The subsequent successful attempt
appends this history instead of replacing it.

### 5.2 Subsequent verifier attempts and actual accepted output

The first emitted canonical remains byte-for-byte unchanged across all three
normal Verifier attempts. The first Verifier stopped with INTERNAL_EXCEPTION
while reflecting the special `<Module>` TypeDef `0x02000001`. The correction
validates that row's physical pseudo-type shape and omits it from the nominal
type dictionary. The second attempt reached a separate old fallback that
accepted Class/Struct records but did not route current Interface records to
their exact physical/runtime-policy validator; it stopped with
PROFILE_UNSUPPORTED / UNDECLARED_NOMINAL_DELEGATE. The narrow correction
requires the real pinned CoreLib interface, registered runtime declaration,
and previously validated policy before reusing full physical type validation.
Neither correction disables ordinary type checks or changes the original PE.

The third actual Verifier invocation accepts the original canonical. Its input
and accepted output have SHA-256
`59ee52cd41a6efd8f27e2b621ad9173affef0b02f6a13021f57536848455e6f5`
and size 48,302,603 bytes. Proof SHA-256 is
`70bbfe694c1d0235619f20d6fe763c559c7d06e4be587303f889f90b0cc13f5d`
(7,622 bytes). The accepted counts are two modules, three entry roots, 73 type
records, 18 fields, 22 method headers, five original bodies, 351 expressions
and 115 recursive statements. The 17 CoreLib method headers have no imported
body: fifteen are selected exact runtime-member substitutions and two are
original IAsyncStateMachine declaration slots. Static headers and substitutions
are not dynamic method-entry or complete BCL-semantic coverage counts.

| Actual stage | Result | Inputs sealed for that execution |
| --- | --- | ---: |
| Producer 1 | Emits the unchanged original input | 1,236 |
| Verifier 1 | Internal `<Module>` reflection failure; no proof | 1,243 |
| Verifier 2 | Unsupported old Interface fallback; no proof | 1,274 |
| Verifier 3 | Accepted; identical canonical output | 1,307 |

Every stage records unchanged before/after input bytes during that execution.
Older Verifier source and binary pins are joined to the retained historical
builds after each necessary correction. One Producer is reused; no original
fixture compilation or CLR reference is repeated. The Verifier owner built
versions 7 and 8 only after retaining the prior source, DLL, receipt and actual
failure. Separate delta source reviews close each correction before the next
normal attempt. These normal-input failures are not malformed-input controls.

Independent actual-admission review now passes 13,155 checks over 1,322 assets,
report SHA-256
`8735b42d69f9b7d362e4031fd02697cdf2e965895dfd52dd15d774abb3fd43d5`.
The reviewer did not author Producer, Protocol or Verifier. All 619 dependency
contents, module semantic hashes, catalog hashes and four actual execution
seals are independently joined. Complete physical body readback confirms 12
copy-required loads, 23 copy-required stores and two explicit CopyExpressions,
three ref arguments and the actual catch/leave/MethodImpl relations. This
review inherits the separate native review because its author wrote the native
harness; it does not self-certify that reference. The exact canonical, proof
and current Verifier DLL are direct four-field assets consumed by later gates.

### 5.3 Expectations sealed before generated execution

The following counts were derived from source and sealed before either target
process. They are expected values; section 5.4 records the actual observations
and the independent raw review. Expectations were not copied from target output:

| Planned projection | Expected count |
| --- | ---: |
| Original constructor / DisposeAsync / CanRead entries | 5 / 15 / 35 |
| Original MoveNext / SetStateMachine entries | 17 / 0 |
| Total original managed-body entries | 72 |
| External original entry calls | 55 |
| Runtime member entries, in mode order | 20 / 21 / 19 / 20 / 15 |
| Total Runtime member entries | 95 |
| Sealed-definition / same-PE CLR comparisons | 902 / 902 |
| Additional runtime invariants in the prepared runner | 60 |

Each disposal kickoff calls Create, Start and get_Task. Each case constructs
once and acquires the enumerator once. The first disposal invokes the source
once; completed or suspended task paths invoke ConfigureAwait, GetAwaiter,
IsCompleted and GetResult, whereas direct-throw leaves before those four
operations. Pending cases register one continuation and therefore have one
additional MoveNext and one AwaitUnsafe entry. Successful first completion
reaches SuppressFinalize and SetResult; each failing first completion reaches
SetException. Every second and third invocation follows the already-closed
success path. These source facts derive the expected totals without using
generated results to redefine success.

Actual stages must be retained separately. A Producer success must not be
rerun merely because a later Verifier source correction is needed. Each
attempt's argv, executable, dependencies, inputs, stdout, stderr and output
receipts must remain pinned. The prepared driver also binds native independent
review, prior Producer execution and actual admission evidence at their
respective stage boundaries. The actual stage receipts and subsequent passive
reviews establish that those boundaries were applied in this increment.

### 5.4 First actual static publication and both target processes

One Consumer process uses the independently reviewed accepted canonical/proof.
It emits two ordinary and two compact static module files, a runtime module,
the shared identity implementation and a hash manifest. It opens no target PE
and executes no managed input body. Each of the two subsequent fresh Node
processes creates one runtime and executes the five definitions in order.
Ordinary and compact each pass on their first attempt.

| Actual per-format observation | Count |
| --- | ---: |
| Complete original definitions | 5 |
| Definition comparisons / CLR comparisons / runtime invariants | 902 / 902 / 60 |
| External entry calls | 55 |
| Original constructor / DisposeAsync / CanRead entries | 5 / 15 / 35 |
| Original MoveNext / SetStateMachine entries | 17 / 0 |
| Managed body entries | 72 |
| Runtime-helper entries, five modes in order | 20 / 21 / 19 / 20 / 15 |
| Total runtime-helper entries | 95 |
| Typed field reads / explicit current seeds | 140 / 5 |
| Original getter calls | 35 |
| Failed comparisons | 0 |
| Unchanged sealed target inputs | 1,337 |

The static five-body inventory contains four distinct bodies that are actually
entered in these definitions. SetStateMachine is imported and emitted but has
zero dynamic entries. Likewise fifteen runtime-member mappings do not imply
fifteen distinct exercised roles: the SetStateMachine role is not entered.
Task-backed/token-zero completion, actual original caught exceptions and the
two pending continuations remain this component's bounded subject.

The Consumer stage has 1,324 unchanged inputs; each target has 1,337. Consumer
execution receipt SHA-256 is
`32d3a5d100e43061a0c323c26eb5eedbe1b0117fba0cbc2325f310b087eeb0ec`;
ordinary and compact receipts are respectively
`9b4a436d6a7fc31532759c6d628bfef746dc7f5397b006efe353d69880b27a6a`
and `87671568bc622056a262e6f5bf11db016a5e61f395886ad62f740ffbf0640d10`.
Manifest SHA-256 is
`9b7ccbf12da2ff89ef3237def70f0bff0f560535d4f3a278e05abd9297deb095`;
recipe fingerprint is
`c65af4da3afaa9dda76a8c4ac281f861a1394a08ccb547ad4edc428f4f4c0ec2`.

Each complete output and streamed row is retained with cumulative runtime
snapshots and actual loader results. The independent generated review passes
65,039 passive checks over 1,385 unique assets, SHA-256
`3d8d71c0508dc957833d0bd44f585488c53014f1c6f955d697ed6d38922c9d64`.
The 43 top-level result properties have identical sets in both formats; all
42 values other than Format are byte-identical. Complete rows, incremental rows
and streamed comparison evidence agree. The original source, PE, definitions,
accepted canonical, proof, core sources and published files remain unchanged.
No CLR reference, old suite or malformed candidate is replayed.

Each format has 39 async events and 51 EH events. The 72 managed entries and
95 helper entries create 167 instrumented frames; the 55 external calls are
already included in the managed count. Each pending case captures, resumes and
releases one state-machine box. The captured builder already contains the shared
Task reference; token is zero, continueOnCapturedContext is false, and no old
managed frame or EH activation is present before resumption. All three fault
dispatches join the original catch and the same source sentinel object. At each case's final recorded snapshot, there are zero active async boxes and
no retained managed/EH frames, pending transfer or native subscription. During
the pending modes, completion of the second Dispose does not remove the first
operation's still-active box. These are typed instrumented
state observations, not heap, allocation, GC or scheduler measurements.

Each target actually loads five ESM files, six builtins and twelve resolve
edges. Every target ESM file has exact disk and evaluated-source hashes. The
Consumer loads thirteen files, five builtins and 24 resolve edges: twelve ESM
files have both hashes, while the CommonJS jsesc.js loader record has source=null
and establishes disk identity only. The independent eleven-package/165-file
Babel content inventory is a separate closure. It is not the number of loaded
files. Ordinary/compact token fidelity and all seven publication files are
passively checked; no parser or target is executed by this review.

| Actual publication byte size | Bytes |
| --- | ---: |
| Fixture ordinary / compact module | 15,981,873 / 15,962,070 |
| CoreLib header ordinary / compact module | 11,558,448 / 11,548,874 |
| Runtime / identity module | 91,115 / 784 |
| Manifest | 17,589,405 |

Those are artifact sizes. Large raw observation/evidence files repeat complete
identity-bearing snapshots; their size is not measured runtime heap usage or
an allocation/GC result. The separate byte analysis in section 8 identifies
why this private identity encoding makes the current prototype expensive.

## 6. Independent review, preserved source corrections and reproducibility

The native source review reports 629 passive checks over 518 assets, SHA-256
`53545405b19bbedae4f8923930f4a1160393e131ea250dc1a1778c8c1b776663`.
The complete native raw-result review reports 6,386 checks over 537 assets,
SHA-256
`cf9f22eb10da1bf20c81f4e7ef4a046da58eed1a970d6ca2a07d70c68ed4c43e`,
with no open findings. Its reviewer did not author the harness, casebook,
driver, source gate or native execution. The reviewer authored the later new
Verifier, which this native stage neither imports nor runs.

The review checks original PE signatures, physical method bodies and the catch
table, source-derived complete rows, every recursive comparison record, the
sealed inputs, all actual native compiler/runtime arguments, and retained raw
process receipts. It invokes no compiler, CLR, metadata executable, Producer,
Verifier, Consumer or generated target. This independent replay is an analysis
of retained evidence, not another execution result.

Source reviews of the new core preserve their findings. The
runtime/driver review corrected separate enumerable/enumerator carriers,
missing closed-context enforcement, insufficient state-machine slot-owner
identity, a seed observation that would have examined only the caller copy,
and incomplete command-file pin closure. The F06 Size1 correction then
reopened the source gate before original-PE admission. The old candidates and
reports remain available, and later reports supersede their current pins
without deleting the history. F01–F06 remain preparation/source-review findings. F07 and F08 were discovered
by actual normal-input Verifier invocations and are recorded separately below.

| Finding | Actual boundary and correction |
| --- | --- |
| F01 | Source review found that `Task<VoidTaskResult>` reaches an empty physical value absent from the finite runtime-value set. The exact type was added; the later Size1 issue remains separately recorded as F06. |
| F02 | Source review aligned physical struct-owned field-address lineage and readonly constructor rules. Ordinary class field stores remain supported; class-owned addresses remain outside this profile. |
| F03 | Source review removed inherited filter/native/delegate/provider/switch claims from the new protocol/proof. Its twenty capabilities describe this bounded physical projection only. |
| F04 | Bodyless abstract headers require an exact real MethodDef, raw RVA zero and no C03 body. The correction creates no fake IL BinaryOrigin. |
| F05 | Exact opaque exception symbols retain their independently checked nominal/base/empty-surface policy. Other declarations retain physical direct-interface validation. |
| F06 | Another reviewer found the real VoidTaskResult Size1 after the first source pass. The gate reopened before Producer execution; all four layers now preserve the exact readonly/Sequential/Pack0/empty physical case. |
| F07 | Verifier 1 actually failed while reflecting the special `<Module>` TypeDef. The correction validates its physical special-row shape before excluding it from nominal types. |
| F08 | Verifier 2 actually reached the old unsupported Interface fallback. The correction admits only the exact physical interface with an already validated runtime declaration/policy, then performs full physical type validation. |

The source-review history retains the Verifier's first failed compilation
(CS0170 and CS0136), subsequent builds, unchanged old binary snapshots and
the third successful actual admission. A compiler build is distinct from an
admission process. Protocol and Producer each have four source builds; the
Verifier has eight. No first Producer, accepted CLR reference or completed
target was repeated after a downstream source or passive-reader correction.

The generated behavioral reviewer did not author Runtime, Consumer, the runner
or the native harness. That reviewer authored Verifier, so admission authority
is inherited exclusively from the separate actual-admission review. The
publication reviewer did not author Runtime or Consumer but did author the
runner; that subreview covers publication and loader provenance, not its own
runner semantics. Root separately reviewed the runner source, and the behavior
review independently reconstructs complete expected rows and event identity.

Two generated-behavior reader preparation errors concerned inherited-report
schema and field-declaration order versus host-read order. Their original
scripts, traces and corrections remain. The publication review likewise keeps
its passive-reader history. None is counted as a failed product experiment,
and none caused target reruns. The normal-input Verifier failures do not become
malformed-input coverage.

### 6.1 Exact native command boundary

The one harness compilation and one reference process are recorded as:

```text
/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet
  /workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll
  -noconfig
  @/workspace/scratch/fb50e887a06b/research/c10-dispose-reference-next-01/attempt-01/compile.rsp

/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet
  /workspace/scratch/fb50e887a06b/research/c10-dispose-reference-next-01/attempt-01/bin/NativeDisposeReference.dll
  /workspace/scratch/fb50e887a06b/research/c10-dispose-reference-next-01/input-definition.json
  /workspace/scratch/fb50e887a06b/research/c10-dispose-reference-next-01/attempt-01/observed.json
```

These lines show the recorded argv as separate arguments; they do not claim a
fresh rerun during article preparation. The original response file contains
the exact compiler options, all 176 reference DLL paths and the retained
harness source. The execution receipt records exit code 0 for both commands,
no timeout, all 522 before/after input pins unchanged, and all six binary/input
pins unchanged. Native execution completed at
`2026-12-01T12:05:26.141107+00:00` according to that receipt.

### 6.2 Essential retained evidence

Paths in this table are relative to the scratch `research/` directory. They
identify local review material, not files to add to a product repository.

| Evidence | Path |
| --- | --- |
| Exact original source | `full-stack-retained-read-next-01/C10ClientInput.cs` |
| Original PE | `full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll` |
| Complete original passive metadata | `full-stack-retained-read-next-01/metadata-02/metadata.json` |
| Focused fixture/CoreLib headers | `c10-dispose-recovery-01/metadata-addendum/{fixture-headers,corelib-headers}.json` |
| Official source identities | `c10-dispose-recovery-01/upstream/sources.json` |
| Native fixture/case identity definition | `c10-dispose-reference-next-01/input-definition.json` |
| Native harness and sealed cases | `c10-dispose-reference-next-01/{NativeDisposeReference.cs,cases.json}` |
| Actual native command and pin receipt | `c10-dispose-reference-next-01/attempt-01/execution.json` |
| Complete five rows and 902 comparison records | `c10-dispose-reference-next-01/attempt-01/observed.json` |
| Independent native review and reproducible passive reader | `reviews/c10-dispose-native-01/{review.json,review.py,NOTES.md}` |
| New-core cross-layer contract | `c10-dispose-core-01/INTERFACE-01.md` |
| F06 author preparation and source delta | `c10-dispose-core-01/producer-preparation-02-f06/` |
| F06 compiler source review and later F07/F08 delta reviews | `reviews/c10-dispose-compiler-source-01/{review-02,review-03,review-04}.json` |
| F06 independent Runtime/Consumer source review | `reviews/c10-dispose-runtime-source-01/review-03.json` |
| Prepared exact request, runner and stage driver | `c10-dispose-generated-next-01/{request.json,run-generated.mjs,execute-stage.py}` |
| First actual Producer output and receipt | `c10-dispose-generated-next-01/producer-attempt-01/{execution.json,import/producer-receipt.json,import/canonical.json}` |
| First actual Verifier internal failure | `c10-dispose-generated-next-01/verifier-attempt-01/{execution.json,verified/rejection.json}` |
| Second Verifier rejection and third accepted result | `c10-dispose-generated-next-01/verifier-attempt-{02,03}/{execution.json,verified/}` |
| Independent actual admission | `reviews/c10-dispose-admission-01/{review.json,raw-review-details.json,BODY-READBACK.md}` |
| Independent runner source gate | `reviews/c10-dispose-runner-source-01/review-02.json` |
| Actual Consumer publication | `c10-dispose-generated-next-01/consumer-attempt-01/{execution.json,publication/}` |
| Actual ordinary and compact results | `c10-dispose-generated-next-01/{ordinary,compact}-attempt-01/{execution.json,observed.json,rows.jsonl,evidence.jsonl}` |
| Complete generated review and behavioral subreview | `reviews/c10-dispose-generated-01/{review.json,behavior-review.json,review-details.json}` |
| Publication/loader independent subreview | `reviews/c10-dispose-generated-publication-01/review.json` |
| Passive serialization analysis | `c10-dispose-serialization-01/{analysis.json,analyze.py,NOTES.md}` |

The raw observation is 116,363 bytes, SHA-256
`4304edfba6d0cb5d224a31fe0c24debf683f015b2164c39b7e7fbf2905a4e707`.
The execution receipt is 4,017 bytes, SHA-256
`53ecba0957b6365d69dcfe4bb6d1e4fa49ca0fdf84aac895855a13937eea2f7c`.
The sealed cases are 31,548 bytes, SHA-256
`87cb506f62bcc14ffc33a87d8e2b0a21f6f0dda4c247ef5485aade4ce2f14d3a`.
The harness source is 21,818 bytes, SHA-256
`df9edd72c7fb7a1c5b25dca40c39175de82c4e97799229784ad00ac66bdb954f`.
The input definition is 3,297 bytes, SHA-256
`98175cc12d3c821b3d8de03df0478fa18d1c82f688713aef162482cfcc5bda0f`.
The stage input manifests and independent review reports record exact path,
realpath, byte length and SHA-256 for their full local closures. Those reports
and temporary executable material remain outside this documentation repository.

### 6.3 Exact independent review seals

Counts belong to their individual passive reports. Their overlapping assets
and assertions must not be summed into an input or execution count. Later
compiler delta reports inherit the earlier source review through retained
historical paths; their asset counts are not new executable coverage.

| Review | Checks / assets | SHA-256 |
| --- | ---: | --- |
| Compiler source F06 | 3,828 / 688 | `98066f622efb1e85fd9d42183a8e260f0debb1326cf4100e6f35caeaf9df8d85` |
| Compiler delta F07 | 460 / 720 | `35d14f45c61905618dcc3a75a1d72b5c6c153a00ab72cf72ab15d9ab6120b37b` |
| Compiler delta F08 | 458 / 753 | `ddceafe2f3649ee255fe2b5bed082911e1a454d4c483d626ceb500f540acaee5` |
| Runtime/Consumer source F06 | 20 / 20 | `367dbb2acc25a749d4c0d39c5b3d812b6a7a184b42506db628f7c9936b0b2bdd` |
| Runner source | 42 / 19 | `06dfeb8e4ad356e18fc1e7967979b6fa3d0dc3576235f2c8d959abb6745739df` |
| Actual admission | 13,155 / 1,322 | `8735b42d69f9b7d362e4031fd02697cdf2e965895dfd52dd15d774abb3fd43d5` |
| Generated behavior | 16,053 / 1,364 | `70e33acc42da47b12a84f46f0bb21d56e231bffb18cc6ffca67f3d8bc2a42ec7` |
| Publication and loader | 47,371 / 214 | `1a646c03d2b4e805693e5d276deafed126e8caef67b5882fdea081c20a844013` |
| Complete generated gate | 65,039 / 1,385 | `3d8d71c0508dc957833d0bd44f585488c53014f1c6f955d697ed6d38922c9d64` |

### 6.4 Actual admission, publication and target commands

The following JSON arrays preserve actual argv, including argument order.
Each array ran once. The first two Verifier arrays failed as described above;
the unchanged canonical was later accepted. These seven commands are separate
from the native harness compilation/reference pair, component source builds,
metadata preparation and passive review. Paths identify the retained local
experiment; no listed temporary program is distributed with this article.

**producer-attempt-01; exit 0.**

```json
[
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-core-01/producer/bin/Release/net11.0/Producer.dll",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-generated-next-01/request.json",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-generated-next-01/producer-attempt-01/import"
]
```

**verifier-attempt-01; exit 5.**

```json
[
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-core-01/verifier/bin/Release/net11.0/Verifier.dll",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-generated-next-01/producer-attempt-01/import/canonical.json",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-generated-next-01/verifier-attempt-01/verified"
]
```

**verifier-attempt-02; exit 3.**

```json
[
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-core-01/verifier/bin/Release/net11.0/Verifier.dll",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-generated-next-01/producer-attempt-01/import/canonical.json",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-generated-next-01/verifier-attempt-02/verified"
]
```

**verifier-attempt-03; exit 0.**

```json
[
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-core-01/verifier/bin/Release/net11.0/Verifier.dll",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-generated-next-01/producer-attempt-01/import/canonical.json",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-generated-next-01/verifier-attempt-03/verified"
]
```

**consumer-attempt-01; exit 0.**

```json
[
  "/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node",
  "--experimental-loader",
  "/workspace/scratch/fb50e887a06b/research/native-callable-affected-01/execution/capture-loader.mjs",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-core-01/consumer.mjs",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-generated-next-01/verifier-attempt-03/verified/canonical.c03.json",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-generated-next-01/consumer-attempt-01/publication",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-generated-next-01/verifier-attempt-03/verified/proof.json"
]
```

**ordinary-attempt-01; exit 0.**

```json
[
  "/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node",
  "--experimental-loader",
  "/workspace/scratch/fb50e887a06b/research/native-callable-affected-01/execution/capture-loader.mjs",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-generated-next-01/run-generated.mjs",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-generated-next-01/consumer-attempt-01/publication/manifest.json",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-generated-next-01/verifier-attempt-03/verified/canonical.c03.json",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-generated-next-01/verifier-attempt-03/verified/proof.json",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-reference-next-01/cases.json",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-reference-next-01/attempt-01/observed.json",
  "ordinary",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-generated-next-01/ordinary-attempt-01/observed.json"
]
```

**compact-attempt-01; exit 0.**

```json
[
  "/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node",
  "--experimental-loader",
  "/workspace/scratch/fb50e887a06b/research/native-callable-affected-01/execution/capture-loader.mjs",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-generated-next-01/run-generated.mjs",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-generated-next-01/consumer-attempt-01/publication/manifest.json",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-generated-next-01/verifier-attempt-03/verified/canonical.c03.json",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-generated-next-01/verifier-attempt-03/verified/proof.json",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-reference-next-01/cases.json",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-reference-next-01/attempt-01/observed.json",
  "compact",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-generated-next-01/compact-attempt-01/observed.json"
]
```


### 6.5 Current implementation and publication identities

These file identities distinguish the accepted private core and its emitted
publication from earlier preparations. They are provenance records, not
repository deliverables.

| Artifact relative to research/ | Bytes | SHA-256 |
| --- | ---: | --- |
| `c10-dispose-core-01/protocol/bin/Release/net11.0/Korda.Research.CoreRebuild.Protocol.dll` | 71,680 | `46d056ef85c679c5e321a5eba604f228857dfa338fab972d7f35148a2cef7677` |
| `c10-dispose-core-01/producer/bin/Release/net11.0/Producer.dll` | 216,576 | `d7fc60ee659587c0cde696b0ca48bc6a9e68ee2dae3d9632568efb346c84f6bb` |
| `c10-dispose-core-01/verifier/bin/Release/net11.0/Verifier.dll` | 280,064 | `a2c0c5da2a9c99940a409a7735bfcd1fafce49e96781669c731ef2febe8875cb` |
| `c10-dispose-core-01/runtime-template.mjs` | 81,658 | `7ed1bec082186e5d9020e83d8c7c904d6d240de29f90d585d841f69e3d471d03` |
| `c10-dispose-core-01/consumer.mjs` | 80,534 | `ca89d1a115a6513c428f295b7b296f72dc6b233afea88bc572197282bcebdf81` |
| `c10-dispose-generated-next-01/request.json` | 2,440 | `c143fc8819c8fcac0325b8e45620845cc1beecafeddc384b0fbe48fd00e3f73e` |
| `c10-dispose-generated-next-01/run-generated.mjs` | 24,331 | `ffa9882552d49dbfa065f26a823cf900887360d8f20eadeb295ffb4c65966b4b` |
| `c10-dispose-generated-next-01/execute-stage.py` | 8,699 | `7e7be42f798b7c2c690bb6700b0535bf488beffde67a248edde22ed5f155ef01` |
| `c10-dispose-generated-next-01/verifier-attempt-03/verified/canonical.c03.json` | 48,302,603 | `59ee52cd41a6efd8f27e2b621ad9173affef0b02f6a13021f57536848455e6f5` |
| `c10-dispose-generated-next-01/verifier-attempt-03/verified/proof.json` | 7,622 | `70bbfe694c1d0235619f20d6fe763c559c7d06e4be587303f889f90b0cc13f5d` |
| `c10-dispose-generated-next-01/consumer-attempt-01/publication/identity.mjs` | 784 | `3ca0308f3ebce2b999129d1f2911e9bfc0f5f6461096ba5a78ac14c8a2bfbe04` |
| `c10-dispose-generated-next-01/consumer-attempt-01/publication/manifest.json` | 17,589,405 | `9b7ccbf12da2ff89ef3237def70f0bff0f560535d4f3a278e05abd9297deb095` |
| `c10-dispose-generated-next-01/consumer-attempt-01/publication/module-000-4ece5429722f.compact.mjs` | 15,962,070 | `286cb5e1940919988df80f63ea5c082ee1acbb59960443902d79c60d6b3429d2` |
| `c10-dispose-generated-next-01/consumer-attempt-01/publication/module-000-4ece5429722f.mjs` | 15,981,873 | `aa56d21ca9775cb182099aa58b696d261d8828ae4ccf7b827f7350bc6b36561e` |
| `c10-dispose-generated-next-01/consumer-attempt-01/publication/module-001-466b274620c7.compact.mjs` | 11,548,874 | `0f1ea195b72694567b8fcd4a784898c49dcbe76bc909cf5d11ee26a9e055ddf4` |
| `c10-dispose-generated-next-01/consumer-attempt-01/publication/module-001-466b274620c7.mjs` | 11,558,448 | `a0a4f6ed86bbb6d02f2fee87bbe02edceaf33d6d23759535d9bd2dfcb41cbd33` |
| `c10-dispose-generated-next-01/consumer-attempt-01/publication/runtime.mjs` | 91,115 | `e7394ccd6455958626fac87f06a83b93a73a2feeebcd2f3aad6f28e36a177691` |

## 7. Remaining claims deliberately unmade

The current same-PE CLR, admission and generated results cover five Dispose
component modes. They do not cover original reading, HTTP transport, deserialization,
source-backed ValueTask tokens, cancellation, scheduler fairness, general
ExecutionContext, native layout compatibility, unsafe aliasing, allocation
counts, finalization, performance or an unrestricted async framework.

The runtime-member surface includes SetStateMachine because the real
interface body belongs to the static closure; the five actual modes record
zero calls to it. Static presence is not execution coverage. Likewise, exact
CoreLib readonly and interface metadata must be retained even when a particular
case does not invoke every related operation.

The earlier ordinary value-copy evidence remains on its unchanged eighth core;
the separately paused generic-constructor lane and screened malformed proposals
remain paused. No historical mechanism or unrelated suite is relabeled as
current ninth-core coverage. The original ReadAsync closure needs additional
loop, class-field-address, typed-result, cancellation and memory operations;
those remain subsequent research, not hidden acceptance of this Dispose result.
Plan pins the eventual actual Design commit. Document CI checks repository
integrity only and does not authorize product implementation or merge.

## 8. Actual identity-serialization cost

A separate passive raw UTF-8 byte analysis partitions the accepted canonical's
48,302,603 bytes exactly. Framed SymbolKey.Canonical string tokens account for
47,455,215 bytes (98.245668%). The 1,747 occurrences contain 70 distinct complete
byte values; occurrences after the first of each distinct value account for
45,895,273 bytes (95.016149% of the file). This is duplicate serialized content,
not a compression result, peak-memory measurement or runtime-speed claim.

The largest constructor MethodKey contains 225,602 payload bytes, or 225,604
including JSON quotes. Its 60 occurrences contribute 13,536,240 bytes. Private
Wire.Frame encodes each UTF-16 code unit as four ASCII hex digits; nested
ModuleKey, SymbolRefKey, generic signatures and MethodKey repeatedly encode
already framed text. This constructor has five frame levels, and its two
parameter identities contribute 224,356 payload bytes at the outer level.
Repeated exact identities in dependency and origin records amplify that cost.

The dependency sections span 36,072,236 bytes, and origin sections span
8,258,406 bytes. These section measurements overlap the identity classification
and must not be added to it. The byte analysis changes no C03, protocol, source,
or target and performs no benchmark, compression, re-encoding or execution.
The accepted canonical remains unchanged. A compact representation or emission
strategy still needs a separately bounded implementation and meaningful checks
of exact ordinal identity, closed generic owners, deterministic serialization,
physical provenance and affected generated behavior. Merely registering the
same symbols or obtaining another successful CI run cannot close this cost.

The passive analysis report SHA-256 is
`a2900c4f9977beb6a59d9c4bcfd13b1a889a6482e811507317da818d5b3bf0b3`.
It partitions string values including quotes (47,839,758 bytes), property names
(348,215), structure (97,811), numbers (9,839), and Boolean/null literals (6,980)
with zero whitespace. Their sum is exactly 48,302,603 bytes. No proposed compact
identity representation is substituted into this already executed publication.

## Appendix A. Exact original business input

The following is the complete retained original business input source, not a
recompiled replacement. Only the five selected bodies described above enter
this component. The ReadAsync implementation remains here for exact context
and does not gain execution credit from this article.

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

## Appendix B. Exact five-case input and observation definitions

The following sealed casebook is the exact definition used before execution.
Its Status and ExpectationBasis describe that historical preparation moment;
they are not rewritten to claim later evidence. Current execution outcomes are
reported in sections 1 and 5. The source adapter modes, observation schema,
ordered operations and equality rules in section 2 define a reproducible
harness; no temporary harness or execution-script implementation is published.

```json
{
  "Identity": "c10-dispose-reference-next-01/sealed-source-expectations/1",
  "Status": "Prepared before any new harness compilation or CLR execution",
  "ExpectationBasis": "Original fixed C10ClientInput.cs DisposeAsync and retained raw IL; ordinary async ValueTask completion rules. No new native/target output exists or was used to define these expected rows.",
  "Cases": [
    {
      "Id": "C10-DISPOSE-01",
      "Mode": "sync-success",
      "Expected": {
        "Id": "C10-DISPOSE-01",
        "Mode": "sync-success",
        "Constructed": {
          "Closed": false,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": true,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 0,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "Initial": {
          "Closed": false,
          "Ended": false,
          "CurrentLength": 2,
          "CurrentBytes": [
            32,
            48
          ],
          "CurrentIsDefault": false,
          "CanRead": true,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 0,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "SourceDisposeEntry": {
          "Closed": true,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": false,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "AfterFirst": {
          "Closed": true,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": false,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "FirstCall": {
          "RootSynchronousEscape": false,
          "RootExceptionType": null,
          "RootExceptionMessage": null,
          "RootExceptionSameSentinel": false,
          "ReturnedValueTask": true,
          "IsCompleted": true,
          "IsCompletedSuccessfully": true,
          "IsFaulted": false,
          "IsCanceled": false,
          "TaskStatusAfterConversion": "Succeeded"
        },
        "AfterSecond": {
          "Closed": true,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": false,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "SecondCall": {
          "RootSynchronousEscape": false,
          "RootExceptionType": null,
          "RootExceptionMessage": null,
          "RootExceptionSameSentinel": false,
          "ReturnedValueTask": true,
          "IsCompleted": true,
          "IsCompletedSuccessfully": true,
          "IsFaulted": false,
          "IsCanceled": false,
          "TaskStatusAfterConversion": "Succeeded"
        },
        "SecondCompletion": {
          "WasAwaited": true,
          "Outcome": "Success",
          "ExceptionType": null,
          "ExceptionMessage": null,
          "ExceptionSameSentinel": false
        },
        "FirstTaskStatusAfterSecond": "Succeeded",
        "FirstCompletion": {
          "WasAwaited": true,
          "Outcome": "Success",
          "ExceptionType": null,
          "ExceptionMessage": null,
          "ExceptionSameSentinel": false
        },
        "AfterCompletion": {
          "Closed": true,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": false,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "ThirdCall": {
          "RootSynchronousEscape": false,
          "RootExceptionType": null,
          "RootExceptionMessage": null,
          "RootExceptionSameSentinel": false,
          "ReturnedValueTask": true,
          "IsCompleted": true,
          "IsCompletedSuccessfully": true,
          "IsFaulted": false,
          "IsCanceled": false,
          "TaskStatusAfterConversion": "Succeeded"
        },
        "ThirdCompletion": {
          "WasAwaited": true,
          "Outcome": "Success",
          "ExceptionType": null,
          "ExceptionMessage": null,
          "ExceptionSameSentinel": false
        },
        "AfterThird": {
          "Closed": true,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": false,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "SeedBytesAfter": [
          16,
          32,
          48,
          64
        ],
        "Events": [
          "source:get-enumerator",
          "fixture:constructed",
          "fixture:seed-current",
          "call:first:start",
          "source:dispose:entry",
          "source:dispose:completed",
          "call:first:return",
          "call:second:start",
          "call:second:return",
          "await:second:start",
          "await:second:success",
          "await:first:start",
          "await:first:success",
          "call:third:start",
          "call:third:return",
          "await:third:start",
          "await:third:success"
        ],
        "OriginalDisposeCalls": 3,
        "CurrentSeedWrites": 1
      }
    },
    {
      "Id": "C10-DISPOSE-02",
      "Mode": "pending-success",
      "Expected": {
        "Id": "C10-DISPOSE-02",
        "Mode": "pending-success",
        "Constructed": {
          "Closed": false,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": true,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 0,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "Initial": {
          "Closed": false,
          "Ended": false,
          "CurrentLength": 2,
          "CurrentBytes": [
            32,
            48
          ],
          "CurrentIsDefault": false,
          "CanRead": true,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 0,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "SourceDisposeEntry": {
          "Closed": true,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": false,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "AfterFirst": {
          "Closed": true,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": false,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "FirstCall": {
          "RootSynchronousEscape": false,
          "RootExceptionType": null,
          "RootExceptionMessage": null,
          "RootExceptionSameSentinel": false,
          "ReturnedValueTask": true,
          "IsCompleted": false,
          "IsCompletedSuccessfully": false,
          "IsFaulted": false,
          "IsCanceled": false,
          "TaskStatusAfterConversion": "Pending"
        },
        "AfterSecond": {
          "Closed": true,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": false,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "SecondCall": {
          "RootSynchronousEscape": false,
          "RootExceptionType": null,
          "RootExceptionMessage": null,
          "RootExceptionSameSentinel": false,
          "ReturnedValueTask": true,
          "IsCompleted": true,
          "IsCompletedSuccessfully": true,
          "IsFaulted": false,
          "IsCanceled": false,
          "TaskStatusAfterConversion": "Succeeded"
        },
        "SecondCompletion": {
          "WasAwaited": true,
          "Outcome": "Success",
          "ExceptionType": null,
          "ExceptionMessage": null,
          "ExceptionSameSentinel": false
        },
        "FirstTaskStatusAfterSecond": "Pending",
        "FirstCompletion": {
          "WasAwaited": true,
          "Outcome": "Success",
          "ExceptionType": null,
          "ExceptionMessage": null,
          "ExceptionSameSentinel": false
        },
        "AfterCompletion": {
          "Closed": true,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": false,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "GateReleaseCalls": 1,
          "CancellationTokenMatched": true
        },
        "ThirdCall": {
          "RootSynchronousEscape": false,
          "RootExceptionType": null,
          "RootExceptionMessage": null,
          "RootExceptionSameSentinel": false,
          "ReturnedValueTask": true,
          "IsCompleted": true,
          "IsCompletedSuccessfully": true,
          "IsFaulted": false,
          "IsCanceled": false,
          "TaskStatusAfterConversion": "Succeeded"
        },
        "ThirdCompletion": {
          "WasAwaited": true,
          "Outcome": "Success",
          "ExceptionType": null,
          "ExceptionMessage": null,
          "ExceptionSameSentinel": false
        },
        "AfterThird": {
          "Closed": true,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": false,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "GateReleaseCalls": 1,
          "CancellationTokenMatched": true
        },
        "SeedBytesAfter": [
          16,
          32,
          48,
          64
        ],
        "Events": [
          "source:get-enumerator",
          "fixture:constructed",
          "fixture:seed-current",
          "call:first:start",
          "source:dispose:entry",
          "source:dispose:pending",
          "call:first:return",
          "call:second:start",
          "call:second:return",
          "await:second:start",
          "await:second:success",
          "source:release:success",
          "await:first:start",
          "await:first:success",
          "call:third:start",
          "call:third:return",
          "await:third:start",
          "await:third:success"
        ],
        "OriginalDisposeCalls": 3,
        "CurrentSeedWrites": 1
      }
    },
    {
      "Id": "C10-DISPOSE-03",
      "Mode": "sync-fault",
      "Expected": {
        "Id": "C10-DISPOSE-03",
        "Mode": "sync-fault",
        "Constructed": {
          "Closed": false,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": true,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 0,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "Initial": {
          "Closed": false,
          "Ended": false,
          "CurrentLength": 2,
          "CurrentBytes": [
            32,
            48
          ],
          "CurrentIsDefault": false,
          "CanRead": true,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 0,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "SourceDisposeEntry": {
          "Closed": true,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": false,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "AfterFirst": {
          "Closed": true,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": false,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "FirstCall": {
          "RootSynchronousEscape": false,
          "RootExceptionType": null,
          "RootExceptionMessage": null,
          "RootExceptionSameSentinel": false,
          "ReturnedValueTask": true,
          "IsCompleted": true,
          "IsCompletedSuccessfully": false,
          "IsFaulted": true,
          "IsCanceled": false,
          "TaskStatusAfterConversion": "Faulted"
        },
        "AfterSecond": {
          "Closed": true,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": false,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "SecondCall": {
          "RootSynchronousEscape": false,
          "RootExceptionType": null,
          "RootExceptionMessage": null,
          "RootExceptionSameSentinel": false,
          "ReturnedValueTask": true,
          "IsCompleted": true,
          "IsCompletedSuccessfully": true,
          "IsFaulted": false,
          "IsCanceled": false,
          "TaskStatusAfterConversion": "Succeeded"
        },
        "SecondCompletion": {
          "WasAwaited": true,
          "Outcome": "Success",
          "ExceptionType": null,
          "ExceptionMessage": null,
          "ExceptionSameSentinel": false
        },
        "FirstTaskStatusAfterSecond": "Faulted",
        "FirstCompletion": {
          "WasAwaited": true,
          "Outcome": "Fault",
          "ExceptionType": "System.InvalidOperationException",
          "ExceptionMessage": "C10 disposal sentinel / sync-fault",
          "ExceptionSameSentinel": true
        },
        "AfterCompletion": {
          "Closed": true,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": false,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "ThirdCall": {
          "RootSynchronousEscape": false,
          "RootExceptionType": null,
          "RootExceptionMessage": null,
          "RootExceptionSameSentinel": false,
          "ReturnedValueTask": true,
          "IsCompleted": true,
          "IsCompletedSuccessfully": true,
          "IsFaulted": false,
          "IsCanceled": false,
          "TaskStatusAfterConversion": "Succeeded"
        },
        "ThirdCompletion": {
          "WasAwaited": true,
          "Outcome": "Success",
          "ExceptionType": null,
          "ExceptionMessage": null,
          "ExceptionSameSentinel": false
        },
        "AfterThird": {
          "Closed": true,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": false,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "SeedBytesAfter": [
          16,
          32,
          48,
          64
        ],
        "Events": [
          "source:get-enumerator",
          "fixture:constructed",
          "fixture:seed-current",
          "call:first:start",
          "source:dispose:entry",
          "source:dispose:faulted",
          "call:first:return",
          "call:second:start",
          "call:second:return",
          "await:second:start",
          "await:second:success",
          "await:first:start",
          "await:first:fault",
          "call:third:start",
          "call:third:return",
          "await:third:start",
          "await:third:success"
        ],
        "OriginalDisposeCalls": 3,
        "CurrentSeedWrites": 1
      }
    },
    {
      "Id": "C10-DISPOSE-04",
      "Mode": "pending-fault",
      "Expected": {
        "Id": "C10-DISPOSE-04",
        "Mode": "pending-fault",
        "Constructed": {
          "Closed": false,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": true,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 0,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "Initial": {
          "Closed": false,
          "Ended": false,
          "CurrentLength": 2,
          "CurrentBytes": [
            32,
            48
          ],
          "CurrentIsDefault": false,
          "CanRead": true,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 0,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "SourceDisposeEntry": {
          "Closed": true,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": false,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "AfterFirst": {
          "Closed": true,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": false,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "FirstCall": {
          "RootSynchronousEscape": false,
          "RootExceptionType": null,
          "RootExceptionMessage": null,
          "RootExceptionSameSentinel": false,
          "ReturnedValueTask": true,
          "IsCompleted": false,
          "IsCompletedSuccessfully": false,
          "IsFaulted": false,
          "IsCanceled": false,
          "TaskStatusAfterConversion": "Pending"
        },
        "AfterSecond": {
          "Closed": true,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": false,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "SecondCall": {
          "RootSynchronousEscape": false,
          "RootExceptionType": null,
          "RootExceptionMessage": null,
          "RootExceptionSameSentinel": false,
          "ReturnedValueTask": true,
          "IsCompleted": true,
          "IsCompletedSuccessfully": true,
          "IsFaulted": false,
          "IsCanceled": false,
          "TaskStatusAfterConversion": "Succeeded"
        },
        "SecondCompletion": {
          "WasAwaited": true,
          "Outcome": "Success",
          "ExceptionType": null,
          "ExceptionMessage": null,
          "ExceptionSameSentinel": false
        },
        "FirstTaskStatusAfterSecond": "Pending",
        "FirstCompletion": {
          "WasAwaited": true,
          "Outcome": "Fault",
          "ExceptionType": "System.InvalidOperationException",
          "ExceptionMessage": "C10 disposal sentinel / pending-fault",
          "ExceptionSameSentinel": true
        },
        "AfterCompletion": {
          "Closed": true,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": false,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "GateReleaseCalls": 1,
          "CancellationTokenMatched": true
        },
        "ThirdCall": {
          "RootSynchronousEscape": false,
          "RootExceptionType": null,
          "RootExceptionMessage": null,
          "RootExceptionSameSentinel": false,
          "ReturnedValueTask": true,
          "IsCompleted": true,
          "IsCompletedSuccessfully": true,
          "IsFaulted": false,
          "IsCanceled": false,
          "TaskStatusAfterConversion": "Succeeded"
        },
        "ThirdCompletion": {
          "WasAwaited": true,
          "Outcome": "Success",
          "ExceptionType": null,
          "ExceptionMessage": null,
          "ExceptionSameSentinel": false
        },
        "AfterThird": {
          "Closed": true,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": false,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "GateReleaseCalls": 1,
          "CancellationTokenMatched": true
        },
        "SeedBytesAfter": [
          16,
          32,
          48,
          64
        ],
        "Events": [
          "source:get-enumerator",
          "fixture:constructed",
          "fixture:seed-current",
          "call:first:start",
          "source:dispose:entry",
          "source:dispose:pending",
          "call:first:return",
          "call:second:start",
          "call:second:return",
          "await:second:start",
          "await:second:success",
          "source:release:fault",
          "await:first:start",
          "await:first:fault",
          "call:third:start",
          "call:third:return",
          "await:third:start",
          "await:third:success"
        ],
        "OriginalDisposeCalls": 3,
        "CurrentSeedWrites": 1
      }
    },
    {
      "Id": "C10-DISPOSE-05",
      "Mode": "direct-throw",
      "Expected": {
        "Id": "C10-DISPOSE-05",
        "Mode": "direct-throw",
        "Constructed": {
          "Closed": false,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": true,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 0,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "Initial": {
          "Closed": false,
          "Ended": false,
          "CurrentLength": 2,
          "CurrentBytes": [
            32,
            48
          ],
          "CurrentIsDefault": false,
          "CanRead": true,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 0,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "SourceDisposeEntry": {
          "Closed": true,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": false,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "AfterFirst": {
          "Closed": true,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": false,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "FirstCall": {
          "RootSynchronousEscape": false,
          "RootExceptionType": null,
          "RootExceptionMessage": null,
          "RootExceptionSameSentinel": false,
          "ReturnedValueTask": true,
          "IsCompleted": true,
          "IsCompletedSuccessfully": false,
          "IsFaulted": true,
          "IsCanceled": false,
          "TaskStatusAfterConversion": "Faulted"
        },
        "AfterSecond": {
          "Closed": true,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": false,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "SecondCall": {
          "RootSynchronousEscape": false,
          "RootExceptionType": null,
          "RootExceptionMessage": null,
          "RootExceptionSameSentinel": false,
          "ReturnedValueTask": true,
          "IsCompleted": true,
          "IsCompletedSuccessfully": true,
          "IsFaulted": false,
          "IsCanceled": false,
          "TaskStatusAfterConversion": "Succeeded"
        },
        "SecondCompletion": {
          "WasAwaited": true,
          "Outcome": "Success",
          "ExceptionType": null,
          "ExceptionMessage": null,
          "ExceptionSameSentinel": false
        },
        "FirstTaskStatusAfterSecond": "Faulted",
        "FirstCompletion": {
          "WasAwaited": true,
          "Outcome": "Fault",
          "ExceptionType": "System.InvalidOperationException",
          "ExceptionMessage": "C10 disposal sentinel / direct-throw",
          "ExceptionSameSentinel": true
        },
        "AfterCompletion": {
          "Closed": true,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": false,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "ThirdCall": {
          "RootSynchronousEscape": false,
          "RootExceptionType": null,
          "RootExceptionMessage": null,
          "RootExceptionSameSentinel": false,
          "ReturnedValueTask": true,
          "IsCompleted": true,
          "IsCompletedSuccessfully": true,
          "IsFaulted": false,
          "IsCanceled": false,
          "TaskStatusAfterConversion": "Succeeded"
        },
        "ThirdCompletion": {
          "WasAwaited": true,
          "Outcome": "Success",
          "ExceptionType": null,
          "ExceptionMessage": null,
          "ExceptionSameSentinel": false
        },
        "AfterThird": {
          "Closed": true,
          "Ended": false,
          "CurrentLength": 0,
          "CurrentBytes": [],
          "CurrentIsDefault": true,
          "CanRead": false,
          "SourceIdentity": true,
          "SourceGetEnumeratorCalls": 1,
          "SourceMoveNextCalls": 0,
          "SourceCurrentGets": 0,
          "SourceDisposeCalls": 1,
          "GateReleaseCalls": 0,
          "CancellationTokenMatched": true
        },
        "SeedBytesAfter": [
          16,
          32,
          48,
          64
        ],
        "Events": [
          "source:get-enumerator",
          "fixture:constructed",
          "fixture:seed-current",
          "call:first:start",
          "source:dispose:entry",
          "source:dispose:throw",
          "call:first:return",
          "call:second:start",
          "call:second:return",
          "await:second:start",
          "await:second:success",
          "await:first:start",
          "await:first:fault",
          "call:third:start",
          "call:third:return",
          "await:third:start",
          "await:third:success"
        ],
        "OriginalDisposeCalls": 3,
        "CurrentSeedWrites": 1
      }
    }
  ]
}
```

## Appendix C. Exact physical input selection

```json
{
  "Identity": "c10-dispose-reference-next-01/fixed-original-input/1",
  "Fixture": {
    "Path": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll",
    "RealPath": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll",
    "Sha256": "c55e88525dc6cdcc106fa05f28cafbaf72e4e43bec8aafe90effcfa7ac2ad43e",
    "Bytes": 66560
  },
  "Contracts": {
    "Path": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/Korda.JavaScript.Contracts.dll",
    "RealPath": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/Korda.JavaScript.Contracts.dll",
    "Sha256": "7d0009720220cb14860aa0a53a1a05526918bbe2c54676f18d4f6f9602be64bc",
    "Bytes": 1350144
  },
  "Metadata": {
    "Path": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/metadata-02/metadata.json",
    "RealPath": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/metadata-02/metadata.json",
    "Sha256": "59722c73a8a577027f4578466bfdae0c5568387360e001c99067f1fb1871f581",
    "Bytes": 1995509
  },
  "Cases": {
    "Path": "/workspace/scratch/fb50e887a06b/research/c10-dispose-reference-next-01/cases.json",
    "RealPath": "/workspace/scratch/fb50e887a06b/research/c10-dispose-reference-next-01/cases.json",
    "Sha256": "87cb506f62bcc14ffc33a87d8e2b0a21f6f0dda4c247ef5485aade4ce2f14d3a",
    "Bytes": 31548
  },
  "FixtureMvid": "2cb24410-f19a-4757-96e4-2ba8601bb8d3",
  "Methods": {
    "Constructor": {
      "Token": "0x060000c1",
      "Signature": "Void ([System.Runtime]System.Collections.Generic.IAsyncEnumerable`1<[System.Runtime]System.ReadOnlyMemory`1<Byte>>,[System.Runtime]System.Threading.CancellationToken) [generic=0;header=32]",
      "RawSignature": "20020115128149011511814501051180dd",
      "IlBytes": 20,
      "IlSha256": "1669d00f4a17ced3bef5e94d0b7d44743b42d6d9ceb8b5540b5ee977e3dfe374"
    },
    "DisposeAsync": {
      "Token": "0x060000c3",
      "Signature": "[System.Runtime]System.Threading.Tasks.ValueTask () [generic=0;header=32]",
      "RawSignature": "2000118101",
      "IlBytes": 55,
      "IlSha256": "4bcbafcc4cd52770727e30e3207fa739a55c5383708972549dad9b1bd659a868"
    },
    "CanRead": {
      "Token": "0x060000c5",
      "Signature": "Boolean () [generic=0;header=32]",
      "RawSignature": "200002",
      "IlBytes": 10,
      "IlSha256": "df0256e52a789b51521728d30859e7ed3fdfdf71bee79cbf9adfe4e659257545"
    },
    "MoveNext": {
      "Token": "0x060000f8",
      "Signature": "Void () [generic=0;header=32]",
      "RawSignature": "200001",
      "IlBytes": 212,
      "IlSha256": "fb820c4280473a6312531852d4625908cef734f28b360ba3d7e7cdf2a7b0e300"
    }
  },
  "OriginalSource": {
    "Path": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/C10ClientInput.cs",
    "RealPath": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/C10ClientInput.cs",
    "Sha256": "eec8423f30dbda85389206c6748393fc7cfb0fc35b1df48f8e450d3610fd6f99",
    "Bytes": 3491
  },
  "Boundary": "Original input PE is never recompiled or modified. Only this separately compiled observation/control harness may run."
}
```

This is source/physical input definition data. Temporary compiler projects,
runtime implementations, complete harness/runner scripts, generated JavaScript,
raw results, logs, binaries and agent review reports remain outside the formal
repository. The article preserves algorithms, definitions, hashes, necessary
commands and conclusions for later reconstruction.

## Appendix D. Exact original-input admission request

This is the sealed three-root request used by the one Producer invocation.
Its empty Builds array does not authorize fixture recompilation. All four
physical selectors and the typed member signature participate together.
The RuntimeSource path identifies the explicit registered substitution source.
The native-only boundary text in Appendix C belongs to its earlier reference
stage; this separate request defines the later admitted component.

```json
{
  "Profile": "c10-dispose-01",
  "Scope": "c10-dispose-generated-next-01",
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
  "RuntimeSource": "/workspace/scratch/fb50e887a06b/research/c10-dispose-core-01/runtime-template.mjs"
}
```
