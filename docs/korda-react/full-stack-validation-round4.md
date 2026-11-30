# Stateful streaming serialization and deserialization: round four

Status: native Linux x64 research. This continues the retained-converter work in
[full-stack-validation-round3.md](full-stack-validation-round3.md) and the actual
input-block work in [full-stack-validation-round2.md](full-stack-validation-round2.md).
It combines previously separate state, continuation and cancellation questions.
It does not rerun those generated-JavaScript experiments or accept a generated
streaming serializer. E01's then-frozen shared C03 producer actually refuses its
two native entrypoints. E02 adds output continuation and a concrete native
predicate failure, with three refusals under a separately identified later
producer. E03 executes two explicit metadata policies and fixes their operation
admission, while preserving the unmodified provider failures and one actual
refusal of the adapter by the frozen Array-candidate-2 producer. These limitations
remain part of the results.

## 1. FS-R4-E01: exact provider and new question

The original System.Text.Json 11.0.0 executes source-generated Metadata contracts
under .NET SDK 11.0.100/runtime 11.0.0 and C# 15. Its loaded assembly is
`System.Text.Json, Version=11.0.0.0, Culture=neutral, PublicKeyToken=cc7b13ffcd2ddd51`,
MVID `c7e2326a-cfd9-404d-ab67-c8aa74c1ef23`, SHA-256
`404cb833bd044d4a41f067692ade2807470a27eb461f6efbc7f7e53413c340e6`.
All builds/runs disable telemetry; the build has zero warnings and errors.

Reflection reports informational version
`11.0.0+297acf930fb0f5c07fd4e51d78e521b4ad2e5d1f`. This is an official dotnet/dotnet
VMR revision, not a dotnet/runtime commit. Its fixed
[source manifest](https://github.com/dotnet/dotnet/blob/297acf930fb0f5c07fd4e51d78e521b4ad2e5d1f/src/source-manifest.json),
Git blob `6c61b44d91d02f07410027759489e2a0c6418020`, maps runtime to the declared
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce` baseline. Independently fetched copies of
the four relevant VMR src/runtime files have the same Git blobs and exact content
as those baseline files. Both revision identities are retained; this is not a
claim that a local rebuild reproduced the complete installed runtime.
An independent reviewer retrieves the fixed VMR manifest separately and confirms
the runtime repository/revision mapping. That check does not stand in for an
independent execution of the native corpus or a whole-runtime byte comparison.

Earlier E01 establishes retained converter/service state on its synchronous lane;
E13 establishes actual stream blocks and classifier read-ahead. This experiment
asks what remains observable when a configured converter has already executed
and a later stream read is cancelled or fails, followed by another read with the
same retained converter and options. It also separates completed object callbacks
from end-of-stream validation and task completion.

Two actual managed models have the same Value/Tail/Id input. Early has a parameterless
constructor; Buffered has a selected parameterized Id constructor. Both have
effectful Value/Tail setters and before/after-deserialization callbacks. A retained
Atom converter increments its own counter, records the actual options receiver
and reader state, and produces raw value plus 100 times its call count. The first
read of raw 3 therefore produces 103; another call on that converter produces 203.
Every scenario starts with a new scope, providing independent fresh-state controls.
Application instrumentation explicitly retains constructed instances and traces;
their continued observability is not evidence of an unintended serializer leak.

The provider is an instrumented managed Stream with actual pending ReadAsync
operations and explicit completion gates. It yields at most one, three or sixteen
bytes per read. DefaultBufferSize 16 selects the ordinary fill-to-capacity stream
path. The first gate is after exactly sixteen bytes, which include the complete
Value token and its delimiter. The experiment waits for the subsequent actual
read request before choosing cancellation, failure or release. It does not use
sleep to guess when the converter has executed. A separate gate follows the
complete root and padding while withholding EOF. This is a controlled native
stream, not a new HTTP, Fetch, PipeReader or browser execution claim.

The exact UTF-8 input pieces are reproducible without a captured output file:
Prefix is `{"Value":3,     `, exactly sixteen bytes with five ASCII spaces after
the comma. The valid Suffix is `"Id":7,"Tail":5}`; the malformed Suffix is
`"Id":7,"Tail":]}`. The ordinary body is Prefix + Suffix. The after-object body
uses the valid complete text, right-padded with ASCII spaces to exactly 48 bytes,
then withholds the next read that would return zero. No BOM or newline is added.
Transport maximum chunk size is independently one, three or sixteen bytes.

| Scenario identifier | Exact action and gate |
| --- | --- |
| `mid-cancel` | Supply the sixteen-byte Prefix, wait for the next actual ReadAsync, then cancel the supplied token |
| `mid-io-error` | Use the same middle-object gate, then release it to throw the controlled IOException before any Suffix bytes are delivered |
| `mid-release` | Use the same gate, then release the valid Suffix and ordinary EOF |
| `after-cancel` | Supply all 48 padded valid bytes, wait for the subsequent read, then cancel instead of delivering EOF |
| `after-eof` | Use that same 48-byte gate, then let the next read return zero |
| `converter-throw` | Increment the retained converter counter while reading Value, then throw its captured ApplicationException; this fails during the first supplied block and never reaches the next-read gate |
| `malformed-tail` | Use the middle-object gate, then release the malformed Suffix and ordinary EOF |

Each retry uses the unpadded valid body on a new stream, the same transport chunk
limit and retained type-info/options/converter scope, with an uncancelled default
token. The span/Stream schedule controls use that same valid body; the converter-
initiated cancellation controls use it with three-byte transport reads and the
separately stated requested capacities.

The matrix has 42 combinations in the gate fixture: seven actions, two construction
strategies and three transport chunk sizes. Six span/synchronous-Stream/async-
Stream controls and four converter-initiated cancellation controls bring the total
to 52 inputs. The 42 combinations in the gate fixture each include a same-scope
retry, giving 94 actual Deserialize calls overall. The counts describe combinations and invocations;
they are not 52 serializer features. All selected control assertions pass.

## 2. Cancellation and failure do not roll back converter effects

Every case reaching the middle-object gate has exactly one converter call. Early has
already constructed an instance, run OnDeserializing and assigned Value=103.
Buffered has converted and cached that value but has not run its constructor or
callbacks. The later action produces these results under all three chunk sizes:

| Scenario | Observed outcome and surviving effects |
| --- | --- |
| Cancel the supplied token | The Task is Canceled; the original read exception and cancellation token survive; no result is returned |
| Fail the blocked read | The Task is Faulted with the exact supplied IOException object; no converter rollback occurs |
| Release valid remaining bytes | The first operation completes with Value=103, Tail=5 and one converter invocation |
| Supply malformed Tail data | JsonException reports `$.Tail`; the earlier converter effect survives; Buffered still has no constructed instance |
| Converter throw before the next-read gate | The original ApplicationException object survives; the counter increment remains, while Value assignment has not happened |

The converter-throw case completes as a faulted task without reaching the later
read gate; it is not counted as a pending-read cancellation. Across every case,
the subsequent operation uses a fresh stream and an uncancelled default token,
but the same cached JsonTypeInfo, frozen options object and configured converter.
It successfully produces Value=203/Tail=5. The prior
attempt's converter state is therefore observable during retry, including after
cancellation, malformed input and a user converter failure. Retrying a request is
not an implicit transaction or converter reset.

The copied observations include all ordered constructor/callback/converter/setter
events, exact failure category/path/identity, real read sizes and current reader
IsFinalBlock/offsets. Managed outcomes and traces agree across one-, three- and
sixteen-byte transport chunks. Transport chunks are not relabelled as serializer
input blocks.

## 3. Object completion, EOF and cancellation checkpoints

At the after-object gate both construction strategies have completed their
constructor, assignments and OnDeserialized callback. Their result object exists
in the application's explicit observation list. The public DeserializeAsync Task
is nevertheless pending because the stream has not returned EOF.

Releasing EOF completes with that object. Cancelling the pending read instead
produces a Canceled Task and no returned object, while every already executed
callback and converter side effect remains visible. Thus OnDeserialized marks an
object phase; it cannot be treated as commitment of the complete stream operation.
An application side effect performed there may precede a later failure or
cancellation. Neither this result nor explicit instance capture proves retention
of serializer-owned internal buffers after failure.

The source-grounded capacity control requests cancellation from inside the
converter itself, with otherwise identical valid input:

| Requested capacity | Converter input | Actual result |
| --- | --- | --- |
| 16 bytes | Non-final block, more input reads required | The next read observes the cancelled token; Task is Canceled with the original token |
| 16,384 bytes | Final block, because EOF was already observed | The converter cancels the same token, but materialization completes successfully without another read |

Both rows occur for Early and Buffered. The second row is not a swallowed read
exception: no read is attempted after cancellation. Matching this native profile
requires its actual cancellation checkpoints. Adding an unconditional late token
check would change the observed result; removing the next-read check would also
change it. Applications needing a stronger commit/cancellation policy must define
that layer separately from serializer parity.

The source schedule controls also confirm that synchronous Deserialize(Stream)
uses continuation construction ordering. For Buffered, both Stream modes invoke
the stateful Value converter before construction. Fully buffered span input invokes
the constructor and OnDeserializing first, then converts the deferred Value.
They produce the same successful value but different observable effect order.

System.Text.Json does not invoke Dispose or DisposeAsync on the supplied Stream
in these successes or failures. The fixture owner subsequently invokes cleanup
once per stream; both API invocation counters are retained. These are disposal-
call observations on the instrumented stream, not OS resource or pool-leak metrics.

## 4. Source explanation and exact reconstruction

All four source files are read at Runtime revision
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, under MIT, and their raw bytes are
checked against their Git blobs:

| Original source | Git blob | Relevant algorithm |
| --- | --- | --- |
| [JsonTypeInfoOfT.ReadHelper.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Serialization/Metadata/JsonTypeInfoOfT.ReadHelper.cs) | `68e82560e0860020151e5cb5cb69a46ceca196c3` | Both Stream routes initialize continuation state; the async loop passes the token to buffer reads, then materializes; finally disposes buffer state |
| [StreamReadBufferState.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Serialization/StreamReadBufferState.cs) | `65573c58bf7f0446148a01252342d428ace4e37e` | Ordinary reads fill the buffer or observe EOF, pass the token to Stream.ReadAsync and retain the actual final flag |
| [ObjectWithParameterizedConstructorConverter.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Serialization/Converters/Object/ObjectWithParameterizedConstructorConverter.cs) | `fd53f8fcacc421f172f901bc12a478e6ee76e893` | The continuation path converts deferred properties before construction and later applies cached values |
| [JsonConverterOfT.ReadCore.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Serialization/JsonConverterOfT.ReadCore.cs) | `7240239b8647ba574aed524f1b57ff1bef9e18c7` | A completed value can remain in read state while trailing input/EOF is pending; selected JSON failures gain path information while unrelated user errors retain identity |

The native fixture and local output live in `interop/stream-stateful`. Rebuild the
net11.0/C#15 project without shared compilation or telemetry; invoke Oracle.dll
with a new output directory, then run validate.py on its observations.json.
The driver refuses to overwrite an existing output directory. Source, binary,
original provider, source snippets, observations and refusal records stay local.

| Frozen artifact | SHA-256 |
| --- | --- |
| Native fixture source | `230206928ff43e7bf15ba6f91809e1681917a811c5f19d34b19356f124ff2de5` |
| Native fixture assembly | `c2590edfeaff8b4687fc5ec8a08f59e7733f19baf1cc0368f982502e3f12db69` |
| 52-input native observation report | `a0d5cf537e96aea05e5a4b111709479d4388b2318702ee86697875284f498494` |
| Local control validator | `ace0c11148cc438171e6002af617f6da9b250eaaf9db64d7405391f883b892bc` |
| Local four-source inventory, distinct from the official VMR manifest | `c174204adf62508dc0d5a1dfae7ad68acd036da74dd058e0fec9eb90cb41db22` |
| Actual shared-C03 refusal record | `bf1f5b61a7fbd9cb6e34792463b621a8100802fb65420403d3d2fe49449a66d0` |
| Actual loaded-provider reflection inspection | `223f465f48626c4dcacdaf10fc993e5ec3c7dab4e9bab0e366778bea2a985d27` |
| VMR manifest and four-file source join | `23b8fb406401102d7e2a6005b9b844b2289b52d27f74510faadd5b58c8c73238` |

## 5. Independent execution and additional controls

Independent review reads the frozen source and gate implementation, then reruns
all 52 inputs/94 API calls in a new output directory. The complete observations
are byte-identical to the author's sealed report. The reviewer also checks exact
event order, read positions/chunk bounds, retained receiver state, construction
phases and failure identities independently of the author's validator. Repeating
the corpus is verification, not new behavior coverage.

A separately written source-generated fixture adds six scenarios/eighteen native
calls, with different model/converter bodies and a two-byte stream:

| Independent control | Observed distinction |
| --- | --- |
| Reuse the cancelled token | The next operation is cancelled without another converter invocation |
| Copy options and bind fresh generated metadata | The options and JsonTypeInfo objects are distinct, but the converter receiver is shared; its converted values progress from 107 to 207, then to 307 when the original options are used again |
| Use a fresh converter scope | The same raw 7 again becomes 107; copying options alone did not reset the prior converter |
| Release EOF after the complete root/callbacks | The waiting operation returns its already completed object |
| Release an extra JSON value after that same complete root | JsonException reports path `$`; earlier OnDeserialized and instance effects remain, and same-scope retry observes the next converter count |

The copied-options control clears the copied resolver and binds new source-
generated metadata to that options object, while deliberately retaining its copied
converter reference. It does not confuse an options identity error with the
state-sharing question. Both construction strategies execute the controls; their
values, exact instance counts and event sequences are retained separately.
The initial 107 is the converter's observed value in the cancelled attempt, which
returns no object; it is not reported as a successful first request.

The reviewer independently fetches the VMR source manifest and all four source
files from the primary repository. The source files match their exact raw bytes
and Git blobs. It also records an archival difference: the author's local
VMR manifest copy has one added terminal LF, so the official 7,880-byte manifest's
Git blob is not the blob hash of that 7,881-byte local copy. The parsed manifest
mapping is identical. The frozen copy is retained without silently changing its
identity. This distinction does not affect the four exact source-file matches.

The independent review SHA-256 is
`9be07e8deb2a63d65f6bd2bd8f741ee5f1b2d41819ef1fc762f93f6c887e6885`.
Its additional fixture source is
`2a75efd09fb45619401b577f1ed2af26bb813ce8bc70bf5e23649857f2102312`,
and its six-scenario observations are
`eeef2c8fddad4885c116b6296a7e66dbb08846847f8ca761f035c8aa04f3150a`.
The current-profile C03 refusal records were read and hash-checked in that review,
not independently rerun there.

## 6. Actual shared-C03 refusal and remaining obligation

The two closed static entrypoints used by the native driver,
NativeEntrypoints.EarlyStream and BufferedStream, are also submitted from that
same compiled assembly to the frozen shared producer under
`r4-static-values-c03`. Both actual invocations exit with code 2 and
`PROFILE instance call`, before any canonical.json publication. The producer
SHA-256 is `f0e5c486547b7d34b75a55b977406829e82e0cdf6e768a4f35a3da16b1077f99`.
The message is the experimental profile refusal, not a newly assigned product
diagnostic or a native serializer defect.

The tested profile lacks the Task/async/EH and instance-dispatch surface needed
for this work. No handwritten JavaScript bridge or DTO interpreter bypasses that
refusal. `generatedCSharpJavaScriptExecution=false` and `sharedC03Accepted=false`
remain explicit. Existing earlier generated serializer results keep their own
artifact and compiler identities; they are not retroactively relabelled as this
new public-profile implementation.

A future generated implementation must preserve converter receiver identity and
state across awaits/retries, the two construction schedules, pending converted
values, failure identity/path, source-defined cancellation checkpoints and caller
stream ownership. It must execute these inputs through the admitted generated
path before claiming this combination. PipeReader, adaptive async-enumerable
buffering, custom converter re-entry/concurrency, arbitrary collection converters,
network ownership and browser behavior remain separate research obligations.

## 7. FS-R4-E02: stateful output, real pending operations and retry

The second experiment executes the same unmodified installed System.Text.Json
provider as E01. It selects source-generated Metadata SerializeAsync(Stream)
contracts, actual IAsyncEnumerable values and an instrumented destination Stream.
It neither repeats the earlier synchronous generated writer acceptance nor
accepts a generated continuation writer. Public C03 refusal is recorded below
under its own later producer identity.

There are 21 inputs and 33 SerializeAsync calls: twelve object inputs each include
a same-scope retry, six inputs exercise pending enumeration/cleanup, and three
test getter/predicate re-entry. Each object has ordered Head raw 3, Payload of
4,096 ASCII `x` characters, and Tail raw 4. A retained converter writes raw plus
100 times its call count. The same model, frozen options, JsonTypeInfo and converter
are reused on a fresh retry stream with an uncancelled default token.

The object matrix combines requested DefaultBufferSize 16 or 16,384 with release,
cancel, a captured IOException, a converter throw, an OnSerialized throw, or
converter-initiated cancellation. The first actual destination WriteAsync is held
before committing bytes. Converter/after-callback failures can occur before this
gate; they are not relabelled as transport cancellation. The offered memory is
observed unchanged until each successful write completes.

| Observation | Requested size 16 | Requested size 16,384 |
| --- | --- | --- |
| Before first held write | Head converter has run once and Payload getter has run; Tail and OnSerialized have not run | Both converters and OnSerialized have run, although no destination bytes are committed |
| First offered block | 4,120 bytes through the Payload value | Complete 4,132-byte object |
| Cancel or fail that write | No committed bytes; retry writes Head=203/Tail=304 | No committed bytes; retry writes Head=303/Tail=404 |
| Throw from OnSerialized | The earlier 4,120-byte prefix remains committed | No output write has occurred |
| Cancel inside the converter | The next output write observes cancellation after one conversion | The final output write observes cancellation after two conversions and the after callback |

Requested buffer capacity is not a maximum transport write size. The retained
effects and exact committed bytes are recorded independently. Successful first
serialization produces Head=103/Tail=204; its retry produces 303/404. A converter
throw retains the first increment and exact exception object, then retry produces
203/304. An after-callback failure retains both increments and its exact exception,
then retry produces 303/404. These observations do not supply transactional output
or rollback of application effects.

The original serializer invokes destination FlushAsync after successful writes,
including a selected zero-byte write while awaiting cleanup. It does not dispose
the supplied Stream; the owner does so separately. These are actual method and
byte observations on an instrumented Stream, not network delivery, OS durability,
buffer-pool or leak measurements.

## 8. Pending enumeration, cleanup and effect order

The enumerable returns an actual pending first or second MoveNextAsync, optionally
followed by an actual pending DisposeAsync. The first item has raw value 1 and is
written as 101. The source stores the selected enumerator before invoking MoveNext;
later getter results do not replace this retained iterator.

| Selected branch | Native observation |
| --- | --- |
| First MoveNext is pending; caller cancels | No initial transport flush occurs. The deliberately token-insensitive application operation must still settle before serializer cleanup/completion; the next destination write observes the original token |
| A write fails while a later MoveNext is pending | The SerializeAsync Task stays pending until that operation settles. Its distinct MoveNext failure does not replace the already selected IOException |
| Cleanup then fails | The exact DisposeAsync failure replaces the in-flight IOException |
| MoveNext itself fails after a successful prefix write | The exact MoveNext failure survives one cleanup, with the partial destination bytes retained |
| Normal enumeration ends with pending cleanup | The serializer awaits one DisposeAsync; after its completion the complete JSON is `{"Items":[101]}` |
| That pending cleanup fails | The exact cleanup failure survives; OnSerialized does not run and the committed prefix remains |

The given cancellation token is passed unchanged to GetAsyncEnumerator. This does
not imply that an arbitrary application-owned MoveNext implementation obeys it.
The test does not manufacture cancellation of a promise which the application
deliberately leaves pending.

Independent review found an oracle race in the first version: a signal at entry
to DisposeAsync did not prove that the native converter had observed its returned
ValueTask as Pending. The owner could settle it before that test, selecting the
synchronous-completion branch. The original author/independent reports, source,
assembly and eleven-field difference are retained. The old validator actually
fails on the independent two-getter result instead of silently accepting it.

The final fixture returns a controlled IValueTaskSource. Its GetStatus captures
Pending, signals an acknowledgement and returns the captured status unchanged;
only after that acknowledgement may the owner release cleanup. The owner never
queries the serializer's ValueTask to manufacture the observation. The successful
selected continuation now has three getter evaluations: initial, after MoveNext, and
after pending disposal. Unheld intermediate snapshots remain scheduling-sensitive
and are preserved. This corrects the test's branch selection; it changes no
System.Text.Json code.

## 9. A started property cannot safely become omitted on resume

The public source-generated Metadata resolver is modified with WithAddedModifier
before freezing the options. Predicates record the exact parent object and value
received. An initial attempt to mutate already locked JsonPropertyInfo correctly
failed; its separate harness failure is retained and is not a provider defect.

The successful getter-switch control returns the primary sequence initially and
a different sequence on the two resumed getter calls. The predicate sees those
actual values and the same parent receiver. Only the primary sequence is ever
enumerated or disposed; the replacement sequence has zero operations. A resumed
getter throw instead waits for the original iterator's pending cleanup and
preserves the exact getter exception. The earlier synchronous Metadata read-once
conclusion remains valid within its stated synchronous scope. It cannot be
generalized to this continuation path.

With a constant getter and a predicate which initially includes the property but
returns false on resume, the original provider exhibits a stronger failure:

| Observable | Actual result |
| --- | --- |
| SerializeAsync Task | RanToCompletion, no API error |
| OnSerialized callback | Executed |
| Committed output | Exact UTF-8 `{"Items":[101}`; JsonDocument rejects it at byte position 13, and a separate Python JSON parser also rejects it |
| Original iterator cleanup | Native DisposeCalls is zero; subsequent explicit owner cleanup is separately counted |

All four observations are retained. A successful Task or callback is insufficient
to claim valid JSON or a completed iterator lifetime. The validator passes because
it detects this expected counterexample; `allRequestedCapabilitiesPassed=false`.
This is a failure of this fixed native provider and admitted input, not evidence
that Korda generated code has executed it successfully.

The source cause is concrete. ObjectDefaultConverter re-enters
GetMemberAndWriteJson for an unfinished property. That helper executes the getter
and ignore/ShouldSerialize test before consulting the saved property-name state.
A false predicate returns property success before resuming its value converter.
The enclosing object then advances past the property and closes the object while
the array/iterator continuation has not completed. The held enumerator is cleaned
up on exception paths, but this path reports success. Retaining the property index
alone is therefore insufficient for a correct generated continuation algorithm.

A supported capability needs an explicit decision about the selected value,
predicate and started converter across suspension. It must preserve source-defined
native effects where parity is claimed, or name and validate a different snapshot
or conservative rejection policy. It must not silently cache every getter while
claiming native parity, nor return success with malformed output or an orphaned
enumerator. Pending work on such a policy is separate from this native failure
record and does not change the original provider's result.

## 10. E02 source provenance and independent review

The loaded provider has the same assembly/MVID/SHA-256 and VMR-to-runtime mapping
as E01. Seven source files are independently fetched at both fixed repositories;
each local raw file has the same exact bytes and Git blob in the VMR and runtime
revisions. The local inventory is distinct from the official VMR source manifest.

| Original source at the pinned Runtime revision | Git blob | Relevant branch |
| --- | --- | --- |
| [JsonTypeInfoOfT.WriteHelpers.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Serialization/Metadata/JsonTypeInfoOfT.WriteHelpers.cs) | `d1eaa1f8509d9c8c00798ca3cba0650eaa9d0840` | Async loop, pending-task suppression and cleanup replacement |
| [JsonConverterOfT.WriteCore.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Serialization/JsonConverterOfT.WriteCore.cs) | `1a7636bdc5252905cc8f4f18b6899621f0291f1a` | Managed writer exception boundary |
| [ObjectDefaultConverter.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Serialization/Converters/Object/ObjectDefaultConverter.cs) | `939918ac59ff7a86a83456d5d64c2e2728bfa58c` | Resumed property dispatch and OnSerialized timing |
| [JsonPropertyInfoOfT.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Serialization/Metadata/JsonPropertyInfoOfT.cs) | `a9bc21f9c1338f45c14963b25c388198e22233ab` | Getter and predicate precede saved property-name guard |
| [IAsyncEnumerableOfTConverter.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Serialization/Converters/Collection/IAsyncEnumerableOfTConverter.cs) | `2329dc8ffa35fdf951f6e73ec9d18885abf7241a` | Retained iterator, first-pending flush suppression and PendingDisposal state |
| [WriteStack.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Serialization/WriteStack.cs) | `2f42db9f95b02f93171def5c34f8b5be6507f88e` | Orphaned async-disposable walk after exceptions |
| [PooledByteBufferWriter.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/Common/src/System/Text/Json/PooledByteBufferWriter.cs) | `3b3ad2cce57fb8085da95d52fc9661e9518a3e9a` | WriteAsync, clear, then destination FlushAsync |

The [property API](https://learn.microsoft.com/dotnet/api/system.text.json.serialization.metadata.jsonpropertyinfo.shouldserialize)
documents a parent/value predicate. Bounded read-only searches
of the official runtime issue and PR tracker did not identify a matching fix in
those results. This does not establish novelty or the absence of another report;
no issue or upstream change was submitted.

Independent review reruns all 21 inputs/33 calls in a fresh output directory and
executes the 701-assertion validator. All 21 final result/effect/byte/error/ownership
records agree. Its raw observation report is not byte-identical: five retained
intermediate differences concern an unheld disposal's Task status and the
relative observation of destination write/flush progress. They do not change the
selected PendingDisposal branch or final getter count. Neither those fields nor
the earlier eleven-field failure are removed to manufacture equality.

The reviewer separately writes and executes ten scenarios/ten calls, with 267
independent checks. Seven cover resumed getter/predicate exceptions, successful
and failing pending cleanup, a third getter which throws after disposal, and a
synchronous-disposal control. Exact user failure identity survives successful
cleanup; an independent cleanup failure replaces it. Actual pending disposal
gives three getter/predicate calls, whereas the synchronous-disposal control gives
two, both with only one original enumerator.

Two further controls make the first or second MoveNext genuinely pending before
the predicate becomes false. They independently reproduce successful Tasks and
OnSerialized with raw `{"Items":[}` or `{"Items":[37}`, rejected at byte offsets
10 or 12, and native DisposeCalls zero. A third counterexample keeps the getter's
sequence identity constant and changes only the predicate, excluding a changed
enumerable as the necessary cause. All three distinguish native non-disposal from
the caller's later explicit cleanup. The additional calls are separate evidence,
not added to the author's 21-input count.

The independent reviewer also retrieves the fixed VMR manifest and seven source
files, verifies their exact raw/Git-blob identities and reads the corresponding
algorithms. The later C03 refusal receives a read-only physical identity/request/
log audit; it is not independently executed in that review.

The independent combined review SHA-256 is
`55673cd9029898f7200d4f32e46c5a7f8a9cd36ad6b19a76e900d0c9b7155349`;
its 21-input observation report is
`b6d0c4ae251bfeb14bd592863329705ee7f1bbf80a471f473964bc9889ff8e15`.
The separately authored ten-control report is
`cc05a29fed9fca673e1a7d07a694fe900fe69255801175329f3daeb917bc3697`.

## 11. E02 reconstruction, actual refusal and remaining capability

The local `interop/stream-stateful-write` project contains the source-generated
native fixture. Build net11.0/C#15 without telemetry or shared compilation, run
Oracle.dll with a fresh output directory, then invoke validate.py on the resulting
observations.json. The final driver records 21 inputs/33 calls and 701 assertions,
with the failed native capability explicit. Raw code, provider copies, logs and
outputs remain outside the documentation repositories.

| Frozen E02 artifact | SHA-256 |
| --- | --- |
| Native source | `9a42ea3488b6cd3420e5a2523db7b11c85c5721e337ae0cb3daef0dbc2c4dca8` |
| Native assembly | `086802ddc471c9890b6c7292b7a898d5b4646476dfa1ef98241cc2ea62024c48` |
| Author observations after the pending-status correction | `8ffc2d41dbc760324c923c17a8d2961cc20b6691cb0549bb6100e7707d35a929` |
| Local validator | `d8678911ce500726a2b68e99e9b75ad0aa97750b802c826ece5d84f797e4b4fc` |
| Local seven-source inventory | `d0209dfc95ecddf77acec2251940245ea0324c554127906ede2a8b9b3cac68fd` |
| Actual final-PE C03 refusal record | `1077bd10c3cb489008ed5e9bae1710bd053440c07cfe7fdb980a76c1441b88cb` |

The same final native assembly's ObjectWrite(Int32,String), SequenceWrite(String)
and PropertyResume(String) entrypoints are actually submitted to producer
`a532f706b7f53aac41c44cdd49ea6d7e10e7bcdbe1d99cb607a921c9a44b7857` under
`r4-static-arrays-c03`. Each exits 2 with `PROFILE instance call`, before any
canonical.json. Producer source/binary, Contracts and fixture hashes match before
and after these invocations. This is the then-current Array-candidate importer;
it is not a combined final Array/compiler acceptance. No changing verifier or
consumer is invoked. E01's earlier f0e5c486 producer refusal retains its own
identity and profile.

Task/async, ordinary instance and virtual/interface calls, exception cleanup and
continuation code still require a supported public compiler/runtime path for this
combination. The selected native counterexample also needs an explicit provider
capability policy before a generated writer can admit it. Existing synchronous
and previously generated writer evidence remains intact. Neither an adapter nor
a future source fix may be counted as an unmodified-provider pass or as generated
C03 execution without its own exact artifact and end-to-end validation.

## 12. FS-R4-E03: two explicit policies for an already started property

E03 tests a concrete response to E02's native failure using public JsonTypeInfo
modifiers. The installed System.Text.Json provider remains unchanged. A separate
managed assembly references E02's exact `086802dd` fixture assembly, executing its
actual getter, callback, converter, Stream and iterator bodies. This is a local
adapter experiment, not an upstream runtime fix or generated C03 serializer.

The admitted shape is deliberately narrow: the direct `SequenceEnvelope` root,
its one `IAsyncEnumerable<Atom>` property, an explicit predicate and a new operation
scope for each call. It does not admit arbitrary nested graphs, repeated aliases,
custom collection converters or callback code which changes execution-context
flow. These two policies make different promises:

| Policy | User effects and selected value | Behavior when a continuation differs |
| --- | --- | --- |
| RejectDrift | Executes the original getter and predicate on each selected native continuation; compares enumerable reference and inclusion result | A changed reference or decision produces this operation's explicit policy exception, then native exception cleanup runs |
| Snapshot | Reads the actual property once at its first getter phase, then evaluates its predicate once; wrapper re-entry returns that selection | The originally selected value converter continues; later user getter/predicate evaluations are intentionally absent |

RejectDrift is a conservative rejection policy. It preserves the selected repeated
effects up to the new failure, but is not native parity for rejected inputs. Its
reference comparison can reject a newly created equivalent enumerable. Snapshot
is an explicit semantics change: later getter/predicate exceptions are suppressed
because those calls do not occur. It caches the selected enumerable reference,
not a deep copy of the object, stream elements or converter state. Neither policy
may silently replace the native mode or the earlier synchronous writer contract.

The main matrix executes thirteen inputs under Native, RejectDrift and Snapshot:
39 actual SerializeAsync calls. Inputs cover first/second pending MoveNext,
genuinely pending disposal, initial omission, changed getter values, second/third
getter or predicate exceptions, and a predicate becoming false after MoveNext or
only after PendingDisposal. A further control combines that third false predicate
with an actual disposal failure. Every disposal suspension uses the reviewed
captured-Pending acknowledgement from E02.

DefaultBufferSize is 16,384. The first-pending iterator returns false when its
first MoveNext is released, so its stable result is an empty array. The other
iterator yields raw Atom value 1, converted to 101, then suspends its second
MoveNext before returning false. Whenever native execution reaches disposal, the
controller releases it only after the provider has actually observed Pending.
A false predicate is selected on the second or third
actual user invocation, as named below; the third-false/failing-disposal case
releases the same pending disposal with its captured DisposeError.

Each scenario/mode cell starts with a fresh state, converter, root, options,
metadata, sequence and operation scope; converter counts do not carry between
table rows. For M2, hold the first WriteAsync, observe the pending move and actual
write entry, release that write and await its AfterFirstWrite completion
acknowledgement before completing MoveNext(false). M1 has no first-pending flush
and releases its pending move directly. These gates make P1 an actually committed
prefix, rather than an assumed
buffer state.

The complete input definition is below. `M1` means the first-pending schedule
above; `M2` means the one-element/second-pending schedule. `DS` releases the actual
pending disposal successfully; `DF` releases it with the captured disposal error.
The schedule applies when that path is reached: initial omission acquires no
enumerator, and a false resumed native predicate can skip disposal altogether.
Every unmodified getter returns the same original enumerable A; every unmodified
predicate returns true. Invocation numbers count actual user calls, excluding
adapter cache hits. Getter-switch returns one fixed alternative B on every call
after the first; B would yield raw 999 if enumerated, but no tested mode enumerates B.

`S(x)` means both native and wrapper Tasks are RanToCompletion with byte sequence
x. `F(e,x)` means both are Faulted with the exact captured exception object e and
byte sequence x. G is the original getter exception, P the original predicate
exception, D the original disposal exception, and R this operation's drift
exception. These are object-identity checks, not message/type matching.

| Byte label | Exact UTF-8 output, with no BOM or trailing newline |
| --- | --- |
| Z | Empty byte sequence |
| O | `{}` |
| E | `{"Items":[]}` |
| V | `{"Items":[101]}` |
| B0 | `{"Items":[}` — malformed successful result |
| B1 | `{"Items":[101}` — malformed successful result |
| P1 | `{"Items":[101` — committed prefix on failure |

| Exact input | User getter/predicate change and move/disposal schedule | Native | RejectDrift | Snapshot |
| --- | --- | --- | --- | --- |
| stable-first | No change; M1, DS | S(E) | S(E) | S(E) |
| stable-second | No change; M2, DS | S(V) | S(V) | S(V) |
| initial-omit | Predicate false on every call; no move/disposal reached | S(O) | S(O) | S(O) |
| getter-switch | Getter A on call 1, fixed B on every call greater than 1; M2, DS | S(V) | F(R,P1) | S(V) |
| getter-second-throws | Getter throws G only on call 2; M2, DS | F(G,P1) | F(G,P1) | S(V) |
| getter-third-throws | Getter throws G only on call 3; M2, DS | F(G,P1) | F(G,P1) | S(V) |
| predicate-second-throws | Predicate throws P only on call 2; M2, DS | F(P,P1) | F(P,P1) | S(V) |
| predicate-third-throws | Predicate throws P only on call 3; M2, DS | F(P,P1) | F(P,P1) | S(V) |
| predicate-first-false | Predicate false only on call 2; M1, DS if cleanup is reached | S(B0) | F(R,Z) | S(E) |
| predicate-second-false | Predicate false only on call 2; M2, DS if cleanup is reached | S(B1) | F(R,P1) | S(V) |
| predicate-third-false | Predicate false only on call 3; M2, DS | S(B1) | F(R,P1) | S(V) |
| predicate-third-false-dispose-fails | Predicate false only on call 3; M2, DF | S(B1) | F(R,P1) | F(D,P1) |
| dispose-fails | Getter/predicate unchanged; M2, DF | F(D,P1) | F(D,P1) | F(D,P1) |

| Selected false-predicate phase | Original provider | RejectDrift | Snapshot |
| --- | --- | --- | --- |
| Resume after first or second MoveNext | Task succeeds with malformed JSON; original iterator has no native Dispose call | Explicit policy failure; original iterator is disposed once | Complete valid JSON from the original selection; iterator is disposed once |
| Third property entry after pending disposal succeeds | Task succeeds with malformed JSON although Dispose has already run once | Explicit policy failure; no duplicate disposal | Complete valid JSON; no duplicate disposal |
| Third entry after that disposal actually fails | Task still reports malformed success without returning the disposal error as its API failure | The new policy failure occurs before re-observing the failed converter task | The exact original DisposeError is returned |

The last row fixes the exception-priority boundary precisely; the two adapters do
not have identical failure semantics. Stable user getter/predicate failures and
the stable-predicate disposal failure retain their selected original identities
under RejectDrift. Snapshot intentionally eliminates failures which exist only
in the suppressed later getter/predicate calls. The initial-false control remains
a valid `{}` with no iterator acquisition.

The Native column retains four malformed successes, two with an acquired iterator
left undisposed. Each adapter has zero malformed successes and zero such abandoned
iterators in its thirteen selected inputs. A failed adapter call can retain an
already committed prefix; neither policy provides transactional output. Original
native Task status, wrapper Task status, raw bytes, parser result, callback events
and native versus caller cleanup are recorded separately.

## 13. Operation isolation and admission fixes

Nine additional calls reuse the same object, options, metadata and converter:
for each mode, an actual disposal failure is followed by initial omission and
then a successful fresh-sequence retry. The omission writes `{}`; the successful
retry writes 201, retaining the converter's prior increment. Policy values,
decisions and receiver references are cleared in finally, and the caller's
AsyncLocal value is restored. This is per-operation selection, not converter reset.

Two overlapping Snapshot calls share the same root/options/metadata. The first
selects sequence A; the second selects B before A resumes. B finishes while A
still has its pending move and open scope. B writes 201 and A writes 101, with one
acquisition/disposal per original iterator. This proves the
selected controlled asynchronous overlap, not arbitrary user-code thread safety.
The complete matrix therefore has 50 native calls, with 1,021 control assertions.

Independent entry tests then exposed gaps outside the initial correct-call matrix:
suppressed execution-context flow lost the policy's ambient scope after suspension;
unmodified metadata paired with a policy scope bypassed the policy; wrong roots,
installed modes and closed scopes rejected only after native effects. Sharing one
active Snapshot scope was worse: a second operation reused the first false
decision without evaluating its own getter/predicate, returned `{}` and cleared
the first scope while its output write was still pending. The original failures,
assembly identities and independently compiled consumers are retained.

The corrected entry now validates before any native SerializeAsync invocation:

1. The mode must be supported. RejectDrift and Snapshot require ordinary
   ExecutionContext flow at entry; the Native positive control under SuppressFlow
   remains allowed. The caller's suppression intent is not overridden.
2. A policy requires the exact installed JsonTypeInfo/mode pair, frozen options
   and metadata, the original installed property object, and unchanged property
   name/type and getter/predicate delegate references. A mode label alone cannot
   establish that the wrappers are present. Installation rejects duplicates.
3. The root receiver must match exactly, and an atomic compare/exchange must claim
   a previously unused operation scope. A failed second claim cannot clear an
   active first operation. Only a successfully admitted call owns final cleanup.

The fixed Runtime
[ExecutionContext source](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Threading/ExecutionContext.cs),
Git blob `706e368d49c60e59e12cc5d9cb97d62c18d15a79`, confirms that suspension capture
respects flow suppression. The experiment suppresses only around entry and
restores flow before awaiting. The DTO and iterator capture their own state, so
the Native positive control is not confused with a missing ambient fixture value.
The entry check is not a proof that arbitrary later user callbacks preserve this
precondition; such callbacks remain outside the accepted adapter profile.

Four additional author controls reject a changed property name, a replacement
property with equal name/type and the very same getter/predicate delegates, mutable
installed metadata, and missing installation. All four initial rejections have
zero native calls, callbacks, property evaluations, iterator operations and writes.
After the missing-installation refusal, the same still-unused scope can be paired
with correctly installed metadata and succeed with 101 and one disposal. That
group has five entry attempts but only one native call; 58 assertions pass.

## 14. Independent policy execution and reconstruction

Independent execution reruns the original and corrected fifty-call assemblies,
and the 1,021-assertion validator. All 39 final matrix records and four scope-control
records agree with the corresponding author runs, and the corrected final records
also agree with the original correct-call matrix. Small raw intermediate byte-
progress snapshots differ and remain retained; the reports are not called
byte-identical. Repetition verifies the same inputs and adds no new behavior count.

The independently written twelve-case entry fixture uses fourteen entry attempts
per revision and unchanged source. Originally it made fourteen native API calls;
after the fix it makes six, with eight invalid attempts rejected before all native effects.
Its 57 checks retain the valid Native suppressed-flow result and verify that a
rejected active-scope reuse leaves the first call open to finish normally.

A separate, unchanged seven-case metadata fixture records seven original native
calls and only one after the fix. Two refusals occur during Install and four at
Serialize entry; one positive initial-omission call still executes. Its 29 checks
cover equivalent-behavior getter/predicate substitutions, duplicate installation,
unsupported install/operation modes and a Native scope paired with installed
Snapshot metadata. This checks actual wrapper identities, not a self-reported tag.

The reviewer caught an unrelated build-harness identity error while preparing
this comparison: custom output directories entered SDK CandidateAssemblyFiles,
causing an old same-name PolicyOracle assembly to win resolution before the new
HintPath, even during Rebuild. Loaded-assembly hashes exposed the mistake. The
review project now disables default items and explicitly includes its intended
source; the same seven-case source is rerun against verified old and new dependencies.
The rejected stale-reference run is retained and receives no fixed-assembly credit.
The four author controls receive a separate eleven-check read-only artifact/result
audit, not an independent replay. The measured reference-resolution cause and
primary SDK sources are recorded in
[Toolchain section 13](toolchain-validation-round4.md#13-actual-reference-resolution-can-precede-the-requested-hint-path).

| Frozen policy artifact | SHA-256 |
| --- | --- |
| Original fifty-call PolicyOracle.dll, preserved before admission fixes | `2d1b46a6b0753ac07ccbc659bd1b3ba9a69f34c3654692d12cb3c0ee329d67db` |
| Corrected adapter/driver source | `900245f05f9ed30aba86638e5718dbd96aefd82679345f856e9c53839ee81c80` |
| Corrected PolicyOracle.dll | `20d5a1aa9bf62c50e54b2e93adef2708207df534659704e854fca028a1893b38` |
| Corrected artifact seal | `267fe80af11df14d81e6fa0a0bf7c17a1a58a8769ffc5312e8a6d27bcdd364d5` |
| Corrected author fifty-call observations | `f8726a2f226d0f022ae19c225b7b057722c5b7b52808e135a3158af4aa21ae35` |
| Independent corrected fifty-call observations | `40e7945dae8e2432ff4433c2fcbc48e4a3d5a5b4ceaab67d5f8f3c183fe589ea` |
| Unchanged main validator | `423f809215c977c411720e6e0cbdeddbc5cdcee9c5442a49e58648dd4992ce66` |
| Independent corrected entry review | `c7b5975184f62db9fb85fac64f5013aa22382619d4d6ed42f1aaa1acbfdf0c3b` |
| Independent metadata review | `096dbf346f894e1188305a4c6db30f5cd4aea36ad363302e12b881ad03e9cf7a` |
| Four additional author-control observations | `33baa11c39084a7fe4d641a9dc5224c2d3a3bfaa9a03616847acda7d4782dbb9` |
| Read-only review of those four controls | `56a1b596c1938557384df994ea20be86ab45f0bd26bc7308e895fc4ee24e356d` |
| Combined independent policy review | `280c721a2a0d19ed81715a6b7a0452035f9a20a589f464697f8ebc8541710670` |

Local reconstruction uses `interop/stream-stateful-write-policy`: build its
net11.0/C#15 project without telemetry/shared compilation, run PolicyOracle.dll
with a fresh output directory, then validate.py on observations.json. The original
source/assembly, failed comparisons and current seal remain separately identified
in local history. Raw code, binaries, reports and copied framework source are not
committed to the design repositories.

## 15. E03 actual current-profile refusal and bounded decision

One actual producer invocation submits the corrected adapter's
`PropertyPolicy.Serialize` entry, preloading its exact policy and original fixture
assemblies, under `r4-static-arrays-c03`. The frozen Array-candidate-2 producer is
`ac241e33ee127df4a9d7971ffd6428bd23aeb1f90b23f4907f749f6b6a9f7355`;
its source is `326546d19d69baed4af60badf8861b4853e326fd3efa2e6da1b01b31087f7a21`.
The actual result is exit 2, `PROFILE instance call`, with no canonical.json and
no consumer execution. The candidate seal, producer, Contracts and both input
assembly hashes are unchanged before and after the invocation. The refusal record
SHA-256 is `6b46e13f96836618124db9cfa8e699c115e8ef8db67baea1e9ef4449d907038d`.
Independent review checks the frozen request, physical identities, actual error
and absent canonical output; it does not rerun that producer invocation.
This is distinct from E01's f0e5c486 and E02's a532f706 producer identities; it is
not a combined final Array/compiler acceptance.

The bounded design result is an executable conservative rejection option and an
explicit first-selection snapshot option, with tested ownership and admission.
The original provider's four failures remain, and
`allRequestedNativeCapabilitiesPassed=false`. Neither adapter is silently selected
as a product default or labelled universal native parity. General property/alias
occurrence state, callbacks which change flow, wider graphs and generated
Task/async/EH execution retain separate admission and execution obligations.
