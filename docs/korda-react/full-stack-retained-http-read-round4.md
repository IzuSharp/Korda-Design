# Native retained-reader cancellation and retry through C10 and HTTP

## 1. Actual outcome and research scope

This study completes a concrete native reference for a retained JSON read across
the existing C10 interfaces and actual HTTP. One operation is canceled after a
converter and property setter have already affected a partial object; a second
operation uses the same live converter/options/type-info scope and succeeds.
The HTTP process invokes the same fixed C10 client PE that was compiled during
the preceding controlled-stream reconstruction.

This explicit `DeserializeAsync` input selects the serializer continuation
schedule. It does not change the existing client default: ordinary JSON is
size-bounded and buffered before synchronous full-input materialization, as
specified by [JS-CLIENT](https://github.com/IzuSharp/Plan/blob/616e4d5157cdb8064547c2c9e458f1caeb7231f1/docs/korda-react/tasks/JS-CLIENT.md).
Asynchronous network I/O alone does not select a different construction,
converter or callback schedule.

| Stage | Actual work | Result and credit |
| --- | --- | --- |
| Reconstruct one known E01 input | One native input compilation and one process with two `DeserializeAsync` calls | One existing `FS-R4-E01 Early/mid-cancel/chunk16` definition reconstructed; 26 checks pass; zero new converter/cancellation/BCL credit |
| Add native C10 and real HTTP | One additional native harness compilation, one process, two calls into the unchanged C10 PE and two loopback requests | One new native composition definition; 18 checks pass |
| Inspect actual emitted metadata | Two passive-reader builds and three reads | First read fails; corrected reader reads the common PE and then the HTTP PE |
| Independent passive review | Original sources, observations, process receipts, input pins and physical PE tables/IL/EH | 32,173 assertions and 479 unique files pass; no experimental process is rerun |
| Generated compiler/host path | Zero Producer, Verifier, consumer and generated-target invocations | General async, generated C10/codec/reader/Fetch and suspended cleanup remain open |

The old 52-row controlled-stream and 41-row HTTP campaigns are not rerun. Their
historical algorithms and evidence keep their original credit. The exact old
fixture was not recovered locally, so the reconstructed common input has its
own source, build and PE identities. The new native HTTP composition supplies
an executable reference for future generated work; it does not accept a
generated Full Stack implementation.

The generic Verifier lane remains paused. This work neither resumes that lane
nor describes the separate missing async/transport implementation as a platform
screening failure. Additional pending-cleanup definitions are being prepared
separately and have no completed-result credit in this article.

## 2. Physical inputs, original providers and source map

The common compilation uses the exact `ReferenceInput.cs`, `NativeRunner.cs`
and `C10ClientInput.cs` shown in Appendix A. Original STJ's metadata source
generator emits six C# files during that compilation. Those are native CLR
metadata-context sources; they are not Korda-generated JavaScript.

The HTTP compilation uses only `NativeHttpReference.cs` as its new C# source and
references the already-produced common PE and existing Contracts PE. Its local
copy of the common assembly is byte-for-byte identical. It does not rebuild the
DTO, converter, C10 client, byte bridge or controlled reference runner.

| Physical artifact | SHA-256 | MVID |
| --- | --- | --- |
| Common `NativeReference.dll` | `c55e88525dc6cdcc106fa05f28cafbaf72e4e43bec8aafe90effcfa7ac2ad43e` | `2cb24410-f19a-4757-96e4-2ba8601bb8d3` |
| HTTP `NativeHttpReference.dll` | `6d317c169acde3f3a284de4af7716b4bd2341d1e1c0bfd5ea08706afb3c277b3` | `e47d3e70-e36f-46a3-afdd-42827cd4ebb2` |
| Original `System.Text.Json.dll` | `404cb833bd044d4a41f067692ade2807470a27eb461f6efbc7f7e53413c340e6` | `c7e2326a-cfd9-404d-ab67-c8aa74c1ef23` |
| Original `System.Net.Http.dll` | `5e0627cfb54d4deb881629d881f258aa0b03a2bf402f75c9b94cd1523777137a` | `cbb584db-70b8-4df4-be8c-6fabf8c961b8` |
| Existing `Korda.JavaScript.Contracts.dll` | `7d0009720220cb14860aa0a53a1a05526918bbe2c54676f18d4f6f9602be64bc` | `a984618f-fd0d-4a9e-9a47-2ed5990d9fda` |

The actual native host is the retained .NET SDK 11.0.100/runtime 11.0.0. Compiler
stdout identifies Roslyn `5.12.0-1.26529.118` with build commit
`297acf930fb0f5c07fd4e51d78e521b4ad2e5d1f`. STJ reports informational version
`11.0.0+297acf930fb0f5c07fd4e51d78e521b4ad2e5d1f`. Its source-generator DLL is
separately pinned as
`ff3092e885446dbe6ff92872d60451c06be312a5588cf42186d3a661cb7f1de9`.
All compiler, reference-pack, runtime-provider and public-contract bytes are
sealed before the relevant compilation.

The maintained [Full Stack source map](full-stack-sources.md) and
[round-four validation record](full-stack-validation-round4.md) preserve the
original Runtime baseline `deae2e32bf0e018e09d64597b7c59b62b73bb3ce` and these
four read-path Git blobs:

| Original source | Historical Git blob | Retained algorithm responsibility |
| --- | --- | --- |
| `JsonTypeInfoOfT.ReadHelper.cs` | `68e82560e0860020151e5cb5cb69a46ceca196c3` | Continuation initialization, buffer read/materialization loop and final buffer-state disposal |
| `StreamReadBufferState.cs` | `65573c58bf7f0446148a01252342d428ace4e37e` | Fill-capacity-or-EOF policy, original read token and actual final-input flag |
| `ObjectWithParameterizedConstructorConverter.cs` | `fd53f8fcacc421f172f901bc12a478e6ee76e893` | The existing deferred-construction continuation family; no new such case is executed here |
| `JsonConverterOfT.ReadCore.cs` | `7240239b8647ba574aed524f1b57ff1bef9e18c7` | Retained completed value while trailing input/EOF remains, and selected exception/path handling |

These are inherited source-map identities. The four raw upstream source copies
were not recovered in this environment. This stage does not claim a fresh
upstream fetch or a source-to-entire-runtime reproducible build. The actual
executed providers are pinned and observed independently of that historical
source map. No package restore or external network service is used.

## 3. Input semantics and retained scope

The payload is exactly 32 UTF-8 bytes:

```json
{"Value":3,     "Id":7,"Tail":5}
```

Its first 16-byte prefix is `{"Value":3,     `; the remaining 16 bytes are
`"Id":7,"Tail":5}`. The Early DTO observes construction,
`IJsonOnDeserializing`, each setter, and `IJsonOnDeserialized`. Its scalar
converter reads the original `Utf8JsonReader`, increments its own call count,
and returns `raw + 100 * callCount`. It records the actual options receiver and
reader state without implementing a substitute JSON reader.

One `RetainedScope` owns one converter, one `JsonSerializerOptions` object with
`DefaultBufferSize=16`, one source-generated context and its cached
`JsonTypeInfo<Early>`. Each native process has its own live scope, reused across
that process's two operations. No reference identity is asserted between the
two different processes.

| Phase | Converter calls | Partial/returned object | Construction and callbacks |
| --- | ---: | --- | --- |
| First operation, actual next read pending | 1 | Instance 1 retained with `Value=103, Id=0, Tail=0`; root has not returned a DTO | One constructor, one before callback and one Value setter; zero Id/Tail setters and zero after callbacks |
| First operation canceled | 1 | Instance 1 remains partial; caller receives cancellation and no DTO | No rollback of the converter or setter effects |
| Retry under same scope | 2 | A distinct instance 2 is the successful result, with `Value=203, Id=7, Tail=5` | Two constructors/before callbacks total, two Value setters, one Id setter, one Tail setter and one after callback |

Both native lanes record the same eleven model events, in this order:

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

Both converter observations have raw 3, results 103 then 203, a Number token at
depth 1, `BytesConsumed=10`, `TokenStartIndex=9`, and non-final input. Both actual
converter calls use the retained options receiver. Those reader values are
recorded native observations; service writes are not promoted into parser input
blocks by assumption.

## 4. Reconstructing the controlled-stream row

The first controlled stream delivers exactly the prefix, then returns an
incomplete task from its next actual `ReadAsync`. That task owns a registration
on the original caller token. The harness awaits a gate raised by the actual
pending-read path, then verifies that both this read and the root task are
incomplete, 16 bytes have been delivered without EOF, and the first converter
and Value setter have already run. A ten-second watchdog detects failure to
reach this state; it does not choose the cancellation point.

Canceling the original token cancels the pending read and the root. The read's
finally disposes its explicit registration and decrements the active counters.
The caller's outer finally records serializer-exit disposal counters before it
performs its own single `Stream.DisposeAsync`. Those exit counters are both
zero: original STJ does not take ownership of the supplied stream.

The retry gets the complete payload and a real EOF under the same retained
scope. It returns the second DTO and performs the same caller-owned cleanup.
Observed requested capacities are `[16,10]` and `[16,10,12,6]`; the retry returns
`[16,10,6,0]`. These are the original serializer's actual buffering observations,
not required fragmentation imposed on another implementation.

The observed root exception is the same object as the stream's captured
`TaskCanceledException`, with the original token. Its observed message is
`A task was canceled.` and HResult is `-2146233029`. Cancellation category and
the original token were sealed requirements; exact text, runtime subtype and
within-process exception reference relation were recorded observations.

This stage passes all 26 in-process checks with 402 sealed pins unchanged. It
has zero C10 calls and zero HTTP requests. Compiling the C10 source into this PE
does not imply that the controlled-stream process invokes it.

## 5. Actual C10, transport and ownership algorithm

The existing public C10 signatures are consumed exactly:

| Public operation | Actual return type | Consumer responsibility |
| --- | --- | --- |
| `IHttpTransport.SendAsync(HttpRequest, CancellationToken)` | `ValueTask<HttpResponse>` | Await the response using the original caller token |
| `HttpResponse.ReadBodyAsync(CancellationToken)` | `IAsyncEnumerable<ReadOnlyMemory<byte>>` | Obtain one enumeration for this response body |
| `HttpResponse.DisposeAsync()` | `ValueTask` | Dispose the response after its inner body consumer is finished |

The C10 client opens the response, constructs a native stream bridge over the
body enumeration, and awaits original STJ `DeserializeAsync` with the retained
type info and token. The `await using` scope disposes that bridge before the
outer finally disposes the response. The fixed C# includes its original comment
that this method was initially compiled for metadata only; the later HTTP
stage's actual two calls supersede that stage-local comment without editing the
sealed source.

The byte bridge implements one concrete adaptation: copy slices from the
current response window into the destination memory. It awaits `MoveNextAsync`
only when that window is empty; a successful move supplies a new current window,
and false supplies real EOF. The unused tail remains in the same current window
until a later read. It implements no JSON codec, DTO construction, converter or
error substitution. A canceled caller token is checked before reading; the
enumerator itself also receives the token used to create it.

The native transport calls original `HttpClient.SendAsync` with
`ResponseHeadersRead`. It obtains the actual response stream from original
`HttpContent.ReadAsStreamAsync`. The handler disables proxy and redirect use;
the client timeout is infinite, so the tested cancellation is not introduced by
an HttpClient timeout token. Both requests are bodyless GETs to a loopback TCP
listener on an OS-selected port.

| Owner | Owns and releases | Deliberate separation |
| --- | --- | --- |
| C10 client | Its native bridge and the outer response scope | Bridge cleanup completes before response disposal |
| Byte bridge | One actual body enumerator and its current byte window | It disposes the enumerator, not the raw HTTP stream |
| Body enumerator | Its cursor/current window and one active read at a time | It records the exact response stream; each published chunk uses a fresh array |
| Response | The HttpResponseMessage and request message | Disposing the message owns the content stream; it runs after enumerator cleanup |
| Native harness | HttpClient, handler, listener and service tasks | Its counters describe explicit harness owners, not runtime-internal resources |

The body enumerator requests at most sixteen bytes per underlying read. Each
yield has a new owned array; no reused mutable array is advertised as stable
memory. The observation retains those arrays and DTOs deliberately. Neither
retention nor explicit release counters are garbage-collection evidence.

The service's first response declares a 32-byte body, writes only the prefix,
and keeps the connection open until after client cancellation and cleanup. The
second response writes the entire body. Service events are recorded, but no
server-write event or sleep drives the cancellation gate.

## 6. HTTP result, strict identity and cleanup ordering

At the HTTP gate, three real client tasks are incomplete: the underlying
`Stream.ReadAsync`, body `MoveNextAsync`, and C10 root. One converter call and
the Value setter have completed, with partial Value 103. The actual stream type
is `System.Net.Http.HttpConnection+ContentLengthReadStream`.

The SendAsync, ReadBodyAsync, GetAsyncEnumerator and underlying ReadAsync tokens
all equal the original caller token. The enumerator's reader is the exact
stream owned by its response. There is one body enumeration and one active
move, with no EOF and no cleanup before cancellation.

| Observed causal point | Required/observed relation |
| --- | --- |
| Pending second underlying read | Converter/Value effects already exist; read, move and root are incomplete |
| Caller cancellation | The harness cancels the original token after that gate |
| Underlying failure | `ReadError` captures the actual cancellation exception; active move ends |
| Inner cleanup | Enumerator disposal occurs once and marks its cursor closed |
| Outer cleanup | Response, response message and request message are disposed once, after the enumerator is closed |
| Service release | Harness releases the first connection only after those client cleanup events |
| Retry | A distinct response and reader use the same retained JSON scope and reach real EOF |
| Retry completion | Enumerator then response are each disposed once; only then does the root return instance 2 |

The first root is canceled without returning a DTO. Its observed exception is
the same object as the captured underlying-read exception, with the original
token. Its observed `TaskCanceledException` message is
`The operation was canceled.`, HResult `-2146233029`. This differs from the
controlled-stream text and does not violate any sealed requirement.

The retry produces the complete `203/7/5` DTO. The actual first HTTP reader
returns `[16]` before cancellation; retry returns `[16,16,0]`. The two requests
are `GET /first HTTP/1.1` and `GET /retry HTTP/1.1`. The service closes both owned
connections; client, handler and listener cleanup each runs once. These are
observations of this native composition, not promises about socket fragmentation
or framework-internal pool/registration/OS leak behavior.

All eighteen HTTP in-process checks pass and all 416 stage pins remain stable.
This adapter's enumerator and response `DisposeAsync` implementations return
completed ValueTasks. The state machine has real cleanup await sites, but this
input does not exercise cleanup that suspends or faults. That separate gap is
not filled by the successful canceled read.

## 7. Actual PE requirements for the future generated path

The common PE contains 33 TypeDefs including Module, 251 MethodDefs and seven
async state machines. These totals include native instrumentation and the
source-generated context, so they are not a generated-client demanded-body
count. The HTTP PE has 24 TypeDefs, 165 MethodDefs and five state machines on the
native transport/server side; emitting that test server is not a generated
client requirement.

| Actual state-machine origin | TypeDef | MoveNext | IL bytes | EH |
| --- | --- | --- | ---: | ---: |
| `C10ClientInput.ReadAsync` | `0x0200001f` | `0x060000f6` | 855 | 3 |
| `NativeC10BodyStream.ReadAsync` | `0x02000021` | `0x060000fa` | 352 | 1 |
| `NativeC10BodyStream.DisposeAsync` | `0x02000020` | `0x060000f8` | 212 | 1 |
| `NativeEntry.ReadAsync`, controlled reference only | `0x02000018` | `0x060000e7` | 182 | 1 |

The actual `AsyncStateMachineAttribute` points to each declared type, and the
types implement `IAsyncStateMachine`. C10's state retains transport, request,
token, JSON scope, response, byte bridge, pending return and exception storage,
plus `AsyncTaskMethodBuilder<Early>` and four awaiter fields:

| Awaited operation | Retained awaiter | AwaitUnsafeOnCompleted IL offset |
| --- | --- | ---: |
| SendAsync | `ConfiguredValueTaskAwaiter<HttpResponse>` | 106 |
| DeserializeAsync | `ConfiguredValueTaskAwaiter<Early>` | 322 |
| Stream DisposeAsync | `ValueTaskAwaiter` | 464 |
| Response DisposeAsync | Nongeneric `ConfiguredValueTaskAwaiter` | 683 |

Physical C10 IL contains SetResult/SetException and two
`ExceptionDispatchInfo.Capture`/`Throw` pairs. The C# awaited cleanup lowers into
two catch-object preservation regions plus the outer catch-Exception builder
fault region; it is not represented as three physical finally clauses. Its
region intervals are try `[234,387)` / handler `[387,399)`, try `[174,604)` /
handler `[604,616)`, and try `[7,809)` / handler `[809,834)`.

The byte bridge uses `AsyncValueTaskMethodBuilder<int>` and the nongeneric
value-task builder, typed `IAsyncEnumerator<ReadOnlyMemory<byte>>` MoveNext and
Current calls, memory slicing/copying and `IAsyncDisposable.DisposeAsync`.
Physical method tokens, MethodSpec arguments, field types, raw IL hashes and EH
tables are retained in the metadata reports and independent review. This is a
direct fixed-PE dependency inventory, not a full transitive framework body
closure or an independent compiler-admission proof.

## 8. Concrete remaining generated mechanisms

| Required mechanism | What the physical input demands | Current boundary |
| --- | --- | --- |
| Async continuation and builders | General Task/ValueTask state updates, by-reference builder/state-machine calls, completed and pending await paths, retained receivers and GetResult behavior | Not implemented/admitted by the current synchronous research profiles |
| Async result/error and cleanup | Preserve pending value, cancellation or exception across awaited inner and outer cleanup, including actual interface/virtual calls and EDI propagation | Physical sites are observed; tested cleanup itself completes synchronously |
| C10 transport binding | Exact existing public declarations, response/body/dispose ownership and cancellation mapping | Native adapter is an executable reference, not a generated host binding |
| Stable byte and incremental reader state | Memory/ReadOnlyMemory ranges and ownership across awaits, fill-capacity-or-EOF semantics, final-input flags and continuation buffers | Service windows cannot be treated as parser blocks by assumption |
| JSON/type-info/converter closure | Retain scope identity, converter effects and partial-object state through original-provider materialization semantics | E01 remains inherited evidence; no new BCL/member credit is added |
| Generated transport host | A real admitted Fetch or other selected host implementation with corresponding cancellation/error/cleanup observations | Native HttpClient completion does not establish browser or Fetch execution |

Existing implementation packets retain ownership: JS-ASYNC,
JS-TASKS-CANCELLATION, JS-ITERATORS and JS-EXCEPTIONS own suspension and error
semantics; JS-MEMORY-SPANS, JS-IO-HOST and JS-CLIENT own memory and transport;
JS-JSON-READER, JS-WIRE-CODECS and JS-WIRE-MATERIALIZATION own reader and object
state; JS-MODULE-LINK, JS-VALIDATION and JS-INTEGRATION own physical closure and
acceptance. Their existing implementation paths and public interfaces remain
in force. This reference adds no task, public declaration or product authority.

The next implementation must close these concrete requirements using actual
source/PE bodies and shared public contracts. Relabeling a synchronous profile,
substituting a handwritten JSON/client body, or assigning native harness results
to a generated target would not supply the missing evidence. There is no new
current-core refusal run here because an unchanged known profile rejection
would not establish an async implementation.

The separately prepared pending-cleanup inputs will be evaluated under their
own fixed sources, expectations and execution receipts. They are not included
in this article's one reconstructed definition, one new native composition,
two native processes or successful-result accounting.

## 9. Preserved failures and independent review

Both native input compilations and both native reference processes pass on their
first recorded attempts. The real failure belongs to the separate passive
metadata reader. Its first compilation exits zero; its first read exits `-6`
because Module's nil BaseType is decoded as TypeDef row zero before the nil
check. Original source, binary, stderr and input seal remain in `metadata-01`.

The separately preserved `MetadataReaderV2.cs` changes only the order of that
`IsNil` check. Its build and read of the same common PE pass in `metadata-02`.
The same v2 binary then reads the HTTP PE once without another build. Neither
metadata tool loads or invokes a target assembly. This is not a C10, native
reference or compiler-core refusal.

The author performs 573 passive consistency checks across 443 unique assets.
That is explicitly an author check. The independent reviewer separately reads
the physical PE bytes, including all 57 TypeDefs and 416 MethodDefs, actual
signatures/owners/attributes/interfaces, body bytes, EH intervals, call tokens
and MethodSpec instantiations. It also rechecks sealed expectations, raw native
observations, source pin joins, copy equality and all five pin domains, then
rehashes its 479-file union. All 32,173 assertions pass.

The independent review invokes no compiler, native reference, previous metadata
reader, Producer, Verifier, consumer or generated target. A reviewer preparation
script once omitted a Python `json` import while writing an origin receipt;
that local scaffolding error is retained separately, before the actual review
ran. The actual review passes on its first invocation. It changes no input,
expectation, source, provider or reference result.

| Stage pin domain | Retained pins | Interpretation |
| --- | ---: | --- |
| Controlled reconstruction | 402 | Before native compile/run; stable afterward |
| First metadata reader | 407 | Includes retained reader failure; stable afterward |
| Corrected metadata reader | 407 | Separate corrected reader identity; same fixed common PE |
| Native C10/HTTP | 416 | New harness plus fixed common PE/provider closure |
| HTTP metadata read | 420 | Reused v2 tool plus new HTTP PE |

These domains overlap and must not be added as unique assets. Review assertion
counts are also not added to reference calls, target rows or language/BCL
coverage.

### Scoped cleanup of duplicate research files

A separate reviewed housekeeping action removes 64 old duplicate JSON files,
totalling 329,303,563 content bytes. It rehashes all 64 retained same-content
witnesses and finds no direct intersection with the 323 current JSON documents
checked in that audit. It removes zero whole directories and zero current
assets. Observed free space changes from 10,851,848,192 to 11,181,338,624 bytes,
a 329,490,432-byte increase. That is a filesystem observation while other agents
may write, not an exclusive per-file allocation guarantee. The cleanup review
and execution receipts are separate from the native/compiler results below;
this housekeeping contributes no technical coverage or execution count.

## 10. Primary receipts and reproduction boundary

| Evidence | SHA-256 |
| --- | --- |
| Complete native result | `628ce6bbf824240f6fc0668f0db76878a95367bd6d0af17e0e5b554bb6c8c9cb` |
| Common input seal | `953066f362fd801b8ef96f4a989f66ddc66c6399facfef6821c7714defc7d5a8` |
| Common binary/context seal | `9fb2f491bc08434900507c7ac50c8a417e18c31b54582072b36e7b27e9dcd6d3` |
| Controlled native execution | `dd9bcbb7e35279a4b4788dc2108886dd5b948fddcde6070cff30477e8a4261ac` |
| Controlled raw observation | `8c3c110fa95bd3f77bf6987b9b99e0816050993fa79ea42cdc2a17fa8d8ab620` |
| HTTP input seal | `00002daeb4100080fdb975ab649095fc85adfc688a4a9720a7e91196312391d8` |
| HTTP binary/fixed-input seal | `6b097761188c79c80ac704c5b92a4cda838e2bb7d13427af167b96d9db501415` |
| HTTP native execution | `12e35651c17a8803cb36c8c13e88106bac8411bb4a6fb223acbd1f7ffab4f6ae` |
| HTTP raw observation | `574d5f56dfce02b3d28448158e84b84ae0487922b34e2e3256ad032ab96f111a` |
| First metadata-reader execution/failure | `bc21962bcb2b458520613f3c8069a50fa88b57e7df667d02848da21f87961f54` |
| Corrected metadata-reader execution | `1d020edc89836d73ecdcecedc28e75b2a94c3f004c61a90b501dc2fd214ec5c5` |
| Common physical metadata | `59722c73a8a577027f4578466bfdae0c5568387360e001c99067f1fb1871f581` |
| Reused-reader HTTP metadata execution | `9f7496604035501feb4557f3ce2a660408e35a66e0bf4738a30538f15381fec1` |
| HTTP physical metadata | `dbca96ea7a0714bca1c2df4c93a96914831e1ec0aa98a0ce239e134bdea8af1d` |
| Direct static dependency inventory | `5a0a4f9ea9ff0aa9599bcdeb3ee0b023a5115d16035e31681800ac90bf5e125b` |
| Author passive consistency check | `72b2dc3bcb38554cc2470f41b70768de5c8c4a53bbdbe0e56947e29f3d465032` |
| Independent physical/raw review | `d2feea3aaf5ae94fdca40e78aa90f0fd733ddbd83896c477ff53771e789d0fa0` |
| Independent review notes | `7e4de9fb2cc37802964d9f77c95d8c66b1d97dde9e6bddd44bd90d4fa55a89a6` |
| Scoped duplicate cleanup review | `b123b433aae84adda8c6a4c33918eedf7de5202e7cf347a66466d4fd41f43813` |
| Scoped duplicate cleanup execution | `66440b4687af37e1c925f15cb2e63e370910989ddaf93c5f5a59cc07c0c4f639` |

The full pin map records all source, PE, output and review associations. Both
native processes record the actually loaded input/provider SHA and MVID; the
build response files and binary-before-native seals preserve the corresponding
inputs. The maintained formal source map is a separate inherited source record.

The following are the exact retained process argument vectors, in recorded
stage order. They document the completed experiment; this publication does not
run them. Existing frozen attempt paths must remain intact. Any future rerun
needs a new authorized output directory and a new seal, with references to the
same intended input bytes rather than overwriting these receipts.

### attempt-01 / 01-compile-native

Actual exit code: `0`.

```sh
/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet /workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll -noconfig @/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/compile.rsp
```

### attempt-01 / 02-native-reference

Actual exit code: `0`.

```sh
/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet /workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll /workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/native
```

### metadata-01 / compile-passive-reader

Actual exit code: `0`.

```sh
/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet /workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll -noconfig @/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/metadata-01/compile.rsp
```

### metadata-01 / read-fixed-pe

Actual exit code: `-6`.

```sh
/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet /workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/metadata-01/StaticMetadata.dll /workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll /workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/metadata-01/metadata.json
```

### metadata-02 / compile-passive-reader

Actual exit code: `0`.

```sh
/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet /workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll -noconfig @/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/metadata-02/compile.rsp
```

### metadata-02 / read-fixed-pe

Actual exit code: `0`.

```sh
/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet /workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/metadata-02/StaticMetadata.dll /workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll /workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/metadata-02/metadata.json
```

### http-attempt-01 / compile-native-http

Actual exit code: `0`.

```sh
/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet /workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll -noconfig @/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/http-attempt-01/compile.rsp
```

### http-attempt-01 / native-http-pair

Actual exit code: `0`.

```sh
/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet /workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/http-attempt-01/bin/NativeHttpReference.dll /workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/http-attempt-01/native
```

### http-metadata-01 / read-fixed-http-pe

Actual exit code: `0`.

```sh
/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet /workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/metadata-02/StaticMetadata.dll /workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/http-attempt-01/bin/NativeHttpReference.dll /workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/http-metadata-01/metadata.json
```

There are two native-input compiler invocations and two native reference
processes. Separately there are two passive-reader builds and three passive
reads, one failed and two successful. The STJ source generator runs within its
actual common C# compilation. No dependency restore, new TypeScript extraction,
Korda Producer/Verifier, consumer or generated target is invoked.

## Appendix A. Complete compiled C# inputs

All four fences below preserve the exact source bytes used by their respective
compiler invocation, including comments. Instrumentation is retained so that
the cancellation gate, observations and ownership counters remain reviewable;
it is not relabeled as generated application code.

### A.1 DTO, converter, retained scope and controlled stream

`ReferenceInput.cs`, SHA-256 `1ab5a31149d29d089de50629de378de50bd987991d8f67cc2e70c6cce7737acc`.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Text.Json;
using System.Text.Json.Serialization;
using System.Text.Json.Serialization.Metadata;
using System.Threading;
using System.Threading.Tasks;

namespace RetainedReadNext01;

// Reconstruction of exactly the published E01 Early/mid-cancel/16-byte row,
// retained as a native oracle for the prospective C10/transport composition.
public readonly record struct Atom(int Number);

public static class Observation
{
    public static readonly List<Early> Instances = new();
    public static readonly List<string> ModelEvents = new();
    public static readonly List<string> IoEvents = new();
    public static RetainedScope? Scope;
    public static int BeforeCalls, AfterCalls, ValueSets, IdSets, TailSets;
    public static void Io(string value) { lock (IoEvents) IoEvents.Add(value); }
}

public sealed class Early : IJsonOnDeserializing, IJsonOnDeserialized
{
    private Atom _value;
    private int _id, _tail;
    [JsonIgnore] public int InstanceNumber { get; }
    public Early()
    {
        InstanceNumber = Observation.Instances.Count + 1;
        Observation.Instances.Add(this);
        Observation.ModelEvents.Add($"ctor:{InstanceNumber}");
    }
    public Atom Value
    {
        get => _value;
        set { _value = value; Observation.ValueSets++; Observation.ModelEvents.Add($"value:{InstanceNumber}:{value.Number}"); }
    }
    public int Id
    {
        get => _id;
        set { _id = value; Observation.IdSets++; Observation.ModelEvents.Add($"id:{InstanceNumber}:{value}"); }
    }
    public int Tail
    {
        get => _tail;
        set { _tail = value; Observation.TailSets++; Observation.ModelEvents.Add($"tail:{InstanceNumber}:{value}"); }
    }
    public void OnDeserializing() { Observation.BeforeCalls++; Observation.ModelEvents.Add($"before:{InstanceNumber}"); }
    public void OnDeserialized() { Observation.AfterCalls++; Observation.ModelEvents.Add($"after:{InstanceNumber}"); }
}

public sealed class AtomConverter : JsonConverter<Atom>
{
    public int Calls;
    public readonly List<object> ReaderObservations = new();
    public readonly List<JsonSerializerOptions> ActualOptions = new();
    public override Atom Read(ref Utf8JsonReader reader, Type type, JsonSerializerOptions options)
    {
        int raw = reader.GetInt32();
        int call = ++Calls;
        int value = raw + 100 * call;
        ActualOptions.Add(options);
        ReaderObservations.Add(new { Call = call, Raw = raw, Result = value,
            reader.IsFinalBlock, reader.BytesConsumed, reader.TokenStartIndex,
            reader.CurrentDepth, TokenType = reader.TokenType.ToString(),
            ExactValueType = type == typeof(Atom),
            SameRetainedOptions = ReferenceEquals(options, Observation.Scope!.Options) });
        Observation.ModelEvents.Add($"convert:{call}:{raw}:{value}");
        return new Atom(value);
    }
    public override void Write(Utf8JsonWriter writer, Atom value, JsonSerializerOptions options) =>
        throw new NotSupportedException("This native input is read-only.");
}

[JsonSourceGenerationOptions(GenerationMode = JsonSourceGenerationMode.Metadata)]
[JsonSerializable(typeof(Early))]
internal partial class InputJsonContext : JsonSerializerContext { }

public sealed class RetainedScope
{
    public readonly AtomConverter Converter;
    public readonly JsonSerializerOptions Options;
    internal readonly InputJsonContext Context;
    public readonly JsonTypeInfo<Early> TypeInfo;
    public RetainedScope()
    {
        Converter = new AtomConverter();
        Options = new JsonSerializerOptions { DefaultBufferSize = 16 };
        Options.Converters.Add(Converter);
        Context = new InputJsonContext(Options);
        TypeInfo = Context.Early;
    }
}

public static class NativeEntry
{
    public static async Task<Early?> ReadAsync(Stream stream, RetainedScope scope,
        CancellationToken cancellation) =>
        await JsonSerializer.DeserializeAsync(stream, scope.TypeInfo, cancellation).ConfigureAwait(false);
}

// A real managed Stream boundary, not an HTTP server or generated reader.
public sealed class ControlledReadStream : Stream
{
    private readonly byte[] _bytes;
    private readonly bool _holdAfterPrefix;
    private int _position;
    private bool _closed;
    public readonly string Name;
    public readonly TaskCompletionSource<bool> PendingEntered = new(TaskCreationOptions.RunContinuationsAsynchronously);
    public Task<int>? PendingReadTask { get; private set; }
    public Exception? ReadError { get; private set; }
    public CancellationToken ObservedReadToken { get; private set; }
    public int AsyncReads, SyncReads, BytesDelivered, EofReturns;
    public int ActiveReads, ActiveRegistrations, CancellationCallbacks;
    public int DisposeCalls, DisposeAsyncCalls, OwnerCleanupAttempts, OwnerCleanupCompleted;
    public int SerializerExitDisposeCalls = -1, SerializerExitDisposeAsyncCalls = -1;
    public readonly List<int> RequestedSizes = new();
    public readonly List<int> ReturnedSizes = new();
    public ControlledReadStream(string name, byte[] bytes, bool holdAfterPrefix)
    { Name = name; _bytes = bytes; _holdAfterPrefix = holdAfterPrefix; }
    public override ValueTask<int> ReadAsync(Memory<byte> buffer, CancellationToken cancellation = default)
    {
        ObjectDisposedException.ThrowIf(_closed, this);
        AsyncReads++; RequestedSizes.Add(buffer.Length);
        Observation.Io($"{Name}:read:{AsyncReads}:capacity:{buffer.Length}:position:{_position}");
        if (_holdAfterPrefix && _position == 16)
        {
            if (PendingReadTask is not null) throw new InvalidOperationException("Unexpected second held read.");
            PendingReadTask = HoldReadAsync(cancellation);
            return new ValueTask<int>(PendingReadTask);
        }
        cancellation.ThrowIfCancellationRequested();
        int count = Math.Min(buffer.Length, Math.Min(16, _bytes.Length - _position));
        _bytes.AsMemory(_position, count).CopyTo(buffer);
        _position += count; BytesDelivered += count; ReturnedSizes.Add(count);
        if (count == 0) EofReturns++;
        Observation.Io($"{Name}:return:{count}");
        return ValueTask.FromResult(count);
    }
    private async Task<int> HoldReadAsync(CancellationToken cancellation)
    {
        ActiveReads++; ActiveRegistrations++;
        ObservedReadToken = cancellation;
        var completion = new TaskCompletionSource<int>(TaskCreationOptions.RunContinuationsAsynchronously);
        CancellationTokenRegistration registration = cancellation.Register(() =>
        {
            Interlocked.Increment(ref CancellationCallbacks);
            Observation.Io($"{Name}:cancellation-callback");
            completion.TrySetCanceled(cancellation);
        });
        Observation.Io($"{Name}:read-pending");
        PendingEntered.TrySetResult(true);
        try { return await completion.Task.ConfigureAwait(false); }
        catch (Exception error) { ReadError = error; Observation.Io($"{Name}:read-exception:{error.GetType().Name}"); throw; }
        finally { registration.Dispose(); ActiveRegistrations--; ActiveReads--; Observation.Io($"{Name}:read-finally"); }
    }
    public override Task<int> ReadAsync(byte[] buffer, int offset, int count, CancellationToken cancellation) =>
        ReadAsync(buffer.AsMemory(offset, count), cancellation).AsTask();
    public override int Read(byte[] buffer, int offset, int count)
    { SyncReads++; throw new NotSupportedException("Synchronous read would be a different input."); }
    public override ValueTask DisposeAsync()
    { DisposeAsyncCalls++; _closed = true; Observation.Io($"{Name}:dispose-async"); GC.SuppressFinalize(this); return ValueTask.CompletedTask; }
    protected override void Dispose(bool disposing)
    { if (disposing) { DisposeCalls++; _closed = true; Observation.Io($"{Name}:dispose"); } }
    public override bool CanRead => !_closed;
    public override bool CanSeek => false;
    public override bool CanWrite => false;
    public override long Length => throw new NotSupportedException();
    public override long Position { get => throw new NotSupportedException(); set => throw new NotSupportedException(); }
    public override void Flush() => throw new NotSupportedException();
    public override long Seek(long offset, SeekOrigin origin) => throw new NotSupportedException();
    public override void SetLength(long value) => throw new NotSupportedException();
    public override void Write(byte[] buffer, int offset, int count) => throw new NotSupportedException();
}
```

### A.2 Real C10 caller and native byte-window bridge

`C10ClientInput.cs`, SHA-256 `eec8423f30dbda85389206c6748393fc7cfb0fc35b1df48f8e450d3610fd6f99`.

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

### A.3 Controlled native schedule and observations

`NativeRunner.cs`, SHA-256 `d11ca4ecbbcf4f6228f1b27e5b5b426c4c4c2c3b7891b542e6f3b36470f8144b`.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Reflection;
using System.Security.Cryptography;
using System.Text;
using System.Text.Json;
using System.Threading;
using System.Threading.Tasks;

namespace RetainedReadNext01;

public static class NativeRunner
{
    private static readonly List<object> Checks = new();
    private static readonly List<string> Failures = new();
    private static void Check(string name, bool pass)
    { Checks.Add(new { Name = name, Passed = pass }); if (!pass) Failures.Add(name); }
    private static object Snapshot(ControlledReadStream stream, Task task, RetainedScope scope) => new
    {
        TaskCompleted = task.IsCompleted, TaskCanceled = task.IsCanceled,
        scope.Converter.Calls, Constructed = Observation.Instances.Count,
        Observation.BeforeCalls, Observation.AfterCalls, Observation.ValueSets,
        Observation.IdSets, Observation.TailSets,
        Instances = Observation.Instances.Select(x => new { x.InstanceNumber, Value = x.Value.Number, x.Id, x.Tail }).ToArray(),
        stream.ActiveReads, stream.ActiveRegistrations, stream.BytesDelivered, stream.EofReturns,
        stream.DisposeCalls, stream.DisposeAsyncCalls, stream.OwnerCleanupAttempts, stream.OwnerCleanupCompleted,
        stream.SerializerExitDisposeCalls, stream.SerializerExitDisposeAsyncCalls,
        stream.AsyncReads, stream.SyncReads, stream.CancellationCallbacks,
        RequestedSizes = stream.RequestedSizes.ToArray(), ReturnedSizes = stream.ReturnedSizes.ToArray(),
        PendingActualRead = stream.PendingReadTask is { IsCompleted: false },
        OptionsReadOnly = scope.Options.IsReadOnly,
        ExactTypeInfoOptions = ReferenceEquals(scope.TypeInfo.Options, scope.Options),
        SameContextTypeInfo = ReferenceEquals(scope.Context.Early, scope.TypeInfo),
        SameConfiguredConverter = ReferenceEquals(scope.Options.GetConverter(typeof(Atom)), scope.Converter)
    };
    private static async Task<Early?> ReadOwnedAsync(ControlledReadStream stream, RetainedScope scope, CancellationToken cancellation)
    {
        try { return await NativeEntry.ReadAsync(stream, scope, cancellation).ConfigureAwait(false); }
        finally
        {
            stream.SerializerExitDisposeCalls = stream.DisposeCalls;
            stream.SerializerExitDisposeAsyncCalls = stream.DisposeAsyncCalls;
            stream.OwnerCleanupAttempts++;
            await stream.DisposeAsync().ConfigureAwait(false);
            stream.OwnerCleanupCompleted++;
        }
    }
    public static async Task<int> Main(string[] args)
    {
        if (args.Length != 1 || Directory.Exists(args[0])) throw new ArgumentException("One fresh output directory is required.");
        Directory.CreateDirectory(args[0]);
        string prefix = "{\"Value\":3,     ", suffix = "\"Id\":7,\"Tail\":5}";
        byte[] complete = Encoding.UTF8.GetBytes(prefix + suffix);
        var scope = new RetainedScope(); Observation.Scope = scope;
        using var cancellation = new CancellationTokenSource();
        var first = new ControlledReadStream("first", Encoding.UTF8.GetBytes(prefix), true);
        var second = new ControlledReadStream("retry", complete, false);
        object? pendingSnapshot = null, firstSnapshot = null, finalSnapshot = null, failureObservation = null;
        Exception? fatal = null, caught = null;
        Early? firstResult = null, secondResult = null;
        Task<Early?>? firstTask = null, secondTask = null;
        int deserializeCalls = 0;
        try
        {
            Check("payload exactly 16+16 bytes", Encoding.UTF8.GetByteCount(prefix) == 16 && Encoding.UTF8.GetByteCount(suffix) == 16);
            deserializeCalls++; firstTask = ReadOwnedAsync(first, scope, cancellation.Token);
            Task gateOrCompletion = await Task.WhenAny(first.PendingEntered.Task, firstTask).WaitAsync(TimeSpan.FromSeconds(10));
            if (!ReferenceEquals(gateOrCompletion, first.PendingEntered.Task))
                throw new InvalidOperationException("The native operation completed before its required actual pending read.");
            pendingSnapshot = Snapshot(first, firstTask, scope);
            Check("actual read task and native root both pending", first.PendingReadTask is { IsCompleted: false } && !firstTask.IsCompleted);
            Check("one active read and registration", first.ActiveReads == 1 && first.ActiveRegistrations == 1);
            Check("pending read follows exactly sixteen delivered bytes", first.BytesDelivered == 16 && first.EofReturns == 0);
            Check("one converter and early construction before cancel", scope.Converter.Calls == 1 && Observation.Instances.Count == 1);
            Check("early Value effect visible before cancel", Observation.Instances.Single().Value.Number == 103 && Observation.ValueSets == 1);
            Check("suffix and after callback have not run", Observation.IdSets == 0 && Observation.TailSets == 0 && Observation.AfterCalls == 0 && Observation.BeforeCalls == 1);
            Check("actual read captured original caller token", first.ObservedReadToken == cancellation.Token);
            Check("serializer has not disposed input at gate", first.DisposeCalls == 0 && first.DisposeAsyncCalls == 0);
            cancellation.Cancel();
            try { firstResult = await firstTask.WaitAsync(TimeSpan.FromSeconds(10)); }
            catch (OperationCanceledException error) { caught = error; }
            firstSnapshot = Snapshot(first, firstTask, scope);
            Check("first root canceled with no returned DTO", firstTask.IsCanceled && caught is OperationCanceledException && firstResult is null);
            Check("original cancellation token survives", caught is OperationCanceledException oce && oce.CancellationToken == cancellation.Token);
            Check("first effects persist", scope.Converter.Calls == 1 && Observation.Instances.Count == 1 && Observation.Instances[0].Value.Number == 103);
            Check("serializer does not own supplied Stream", first.SerializerExitDisposeCalls == 0 && first.SerializerExitDisposeAsyncCalls == 0);
            Check("first owner cleanup completes exactly once", first.OwnerCleanupAttempts == 1 && first.OwnerCleanupCompleted == 1 && first.DisposeAsyncCalls == 1 && first.DisposeCalls == 0);
            Check("first read and registration ended", first.ActiveReads == 0 && first.ActiveRegistrations == 0 && first.CancellationCallbacks == 1);
            failureObservation = new { Type = caught?.GetType().FullName, Message = caught?.Message, HResult = caught?.HResult,
                SameReadException = ReferenceEquals(caught, first.ReadError),
                OriginalToken = caught is OperationCanceledException e && e.CancellationToken == cancellation.Token };
            deserializeCalls++; secondTask = ReadOwnedAsync(second, scope, CancellationToken.None);
            secondResult = await secondTask.WaitAsync(TimeSpan.FromSeconds(10));
            finalSnapshot = Snapshot(second, secondTask, scope);
            Check("retry succeeds after real EOF", secondTask.IsCompletedSuccessfully && second.EofReturns == 1 && secondResult is not null);
            Check("same retained converter advances once", scope.Converter.Calls == 2 && secondResult!.Value.Number == 203);
            Check("retry complete payload", secondResult!.Id == 7 && secondResult.Tail == 5 && second.BytesDelivered == 32);
            Check("partial and successful DTOs have different identity", Observation.Instances.Count == 2 && ReferenceEquals(secondResult, Observation.Instances[1]) && !ReferenceEquals(Observation.Instances[0], secondResult));
            Check("retained options and typeinfo identity", ReferenceEquals(scope.Context.Early, scope.TypeInfo) && ReferenceEquals(scope.TypeInfo.Options, scope.Options) && scope.Options.IsReadOnly);
            Check("both converter calls use same options receiver", scope.Converter.ActualOptions.Count == 2 && scope.Converter.ActualOptions.All(x => ReferenceEquals(x, scope.Options)));
            Check("second serializer does not dispose stream", second.SerializerExitDisposeCalls == 0 && second.SerializerExitDisposeAsyncCalls == 0);
            Check("second owner cleanup exactly once", second.OwnerCleanupAttempts == 1 && second.OwnerCleanupCompleted == 1 && second.DisposeAsyncCalls == 1 && second.DisposeCalls == 0);
            Check("all explicit pending resources ended", first.ActiveReads + second.ActiveReads == 0 && first.ActiveRegistrations + second.ActiveRegistrations == 0 && first.SyncReads + second.SyncReads == 0);
            Check("exact model effects", Observation.BeforeCalls == 2 && Observation.AfterCalls == 1 && Observation.ValueSets == 2 && Observation.IdSets == 1 && Observation.TailSets == 1);
            string[] expectedEvents = { "ctor:1", "before:1", "convert:1:3:103", "value:1:103", "ctor:2", "before:2", "convert:2:3:203", "value:2:203", "id:2:7", "tail:2:5", "after:2" };
            Check("ordered managed model events", Observation.ModelEvents.SequenceEqual(expectedEvents));
        }
        catch (Exception error) { fatal = error; Failures.Add("Unexpected native stage failure: " + error); }
        finally
        {
            // Watchdog/failure teardown never counts as successful owner cleanup.
            if (firstTask is { IsCompleted: false }) { cancellation.Cancel(); try { await firstTask.WaitAsync(TimeSpan.FromSeconds(10)); } catch { } }
        }
        Assembly stj = typeof(JsonSerializer).Assembly;
        object report = new
        {
            Identity = "FS-NEXT-RETAINED-READ-PAIR-01/native-reconstruction/1",
            DefinitionStatus = "reconstruction of one published E01 row; zero new algorithm credit",
            Passed = Failures.Count == 0, Failures, Checks, ActualDeserializeAsyncCalls = deserializeCalls,
            ActualNativeProcesses = 1, ActualHttpRequests = 0, ActualC10ClientCalls = 0, ActualGeneratedTargets = 0,
            PrefixHex = Convert.ToHexString(Encoding.UTF8.GetBytes(prefix)).ToLowerInvariant(),
            SuffixHex = Convert.ToHexString(Encoding.UTF8.GetBytes(suffix)).ToLowerInvariant(),
            Pending = pendingSnapshot, AfterFirst = firstSnapshot, AfterRetry = finalSnapshot,
            CancellationObservation = failureObservation, Fatal = fatal?.ToString(),
            ModelEvents = Observation.ModelEvents.ToArray(), IoEvents = Observation.IoEvents.ToArray(),
            ConverterReads = scope.Converter.ReaderObservations,
            InputAssembly = new { Path = Assembly.GetExecutingAssembly().Location, Mvid = Assembly.GetExecutingAssembly().ManifestModule.ModuleVersionId,
                Sha256 = Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Assembly.GetExecutingAssembly().Location))).ToLowerInvariant() },
            OriginalProvider = new { Path = stj.Location, Identity = stj.FullName, Mvid = stj.ManifestModule.ModuleVersionId,
                InformationalVersion = stj.GetCustomAttribute<AssemblyInformationalVersionAttribute>()!.InformationalVersion,
                Sha256 = Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(stj.Location))).ToLowerInvariant() },
            RuntimeVersion = Environment.Version.ToString(),
            Boundary = "Only ordinary native controlled Stream reconstruction. No HTTP, Fetch, generated C10/codec, compiler admission or target is established. Explicit cleanup counters do not prove GC or pool/OS leak freedom."
        };
        File.WriteAllText(Path.Combine(args[0], "observed.json"), JsonSerializer.Serialize(report, new JsonSerializerOptions { WriteIndented = true }) + "\n");
        return Failures.Count == 0 ? 0 : 1;
    }
}
```

### A.4 Native transport, loopback service and HTTP observations

`NativeHttpReference.cs`, SHA-256 `efcc80ee6cd433b66f7fd2ab2841d9790074e3a6e3c9ce72c32a46fdf35e174a`.

```csharp
using System;
using System.Collections.Generic;
using System.Collections.Immutable;
using System.IO;
using System.Linq;
using System.Net;
using System.Net.Http;
using System.Net.Sockets;
using System.Reflection;
using System.Security.Cryptography;
using System.Text;
using System.Text.Json;
using System.Threading;
using System.Threading.Tasks;
using Korda.JavaScript.Wire;
using RetainedReadNext01;

namespace NativeHttpRetainedRead01;

// Ordinary native reference only. This calls the already-fixed C10 client PE.
internal sealed class Trace
{
    private readonly object _gate = new();
    private readonly List<string> _events = new();
    internal readonly List<TrackedResponse> Responses = new();
    internal readonly TaskCompletionSource<bool> EligiblePendingRead = new(TaskCreationOptions.RunContinuationsAsynchronously);
    internal int SendCalls, HttpClientDisposeCalls, HandlerDisposeCalls;
    internal void Event(string value) { lock (_gate) _events.Add(value); }
    internal string[] Events() { lock (_gate) return _events.ToArray(); }
    internal void ObserveActualPending(TrackedEnumerator body)
    {
        if (body.Response.Ordinal == 1 && body.LastReadTask is { IsCompleted: false }
            && body.LastMoveTask is { IsCompleted: false } && Observation.Scope!.Converter.Calls == 1
            && Observation.ValueSets == 1)
        {
            Event("client:eligible-actual-read-and-move-pending");
            EligiblePendingRead.TrySetResult(true);
        }
    }
}

internal sealed class NativeTransport : IHttpTransport
{
    private readonly HttpClient _client;
    private readonly Trace _trace;
    internal NativeTransport(HttpClient client, Trace trace) { _client = client; _trace = trace; }
    public async ValueTask<HttpResponse> SendAsync(HttpRequest request, CancellationToken cancellation)
    {
        int ordinal = ++_trace.SendCalls;
        if (request.Method != "GET" || request.Body is not null || request.ContentType is not null)
            throw new NotSupportedException("This fixed reference requires a bodyless GET.");
        var nativeRequest = new HttpRequestMessage(HttpMethod.Get, request.Uri);
        foreach (var header in request.Headers) nativeRequest.Headers.Add(header.Name, header.Values);
        _trace.Event($"client:{ordinal}:send-response-headers-read");
        HttpResponseMessage? message = null;
        try
        {
            message = await _client.SendAsync(nativeRequest, HttpCompletionOption.ResponseHeadersRead, cancellation).ConfigureAwait(false);
            _trace.Event($"client:{ordinal}:headers:{(int)message.StatusCode}");
            Stream stream = await message.Content.ReadAsStreamAsync(cancellation).ConfigureAwait(false);
            var response = new TrackedResponse(ordinal, message, nativeRequest, stream, cancellation, _trace);
            _trace.Responses.Add(response);
            return response;
        }
        catch { message?.Dispose(); nativeRequest.Dispose(); throw; }
    }
}

internal sealed class TrackedResponse : HttpResponse
{
    internal readonly int Ordinal;
    internal readonly HttpResponseMessage Message;
    internal readonly HttpRequestMessage Request;
    internal readonly Stream RawStream;
    internal readonly CancellationToken SendToken;
    internal readonly Trace Trace;
    internal CancellationToken ReadBodyToken;
    internal TrackedEnumerator? Body;
    internal int ReadBodyCalls, GetEnumeratorCalls, DisposeCalls, MessageDisposeCalls, RequestDisposeCalls;
    internal bool Closed, EnumeratorClosedBeforeResponseDispose;
    internal TrackedResponse(int ordinal, HttpResponseMessage message, HttpRequestMessage request, Stream stream, CancellationToken token, Trace trace)
    { Ordinal = ordinal; Message = message; Request = request; RawStream = stream; SendToken = token; Trace = trace; }
    public override int StatusCode => (int)Message.StatusCode;
    public override ImmutableArray<HttpHeader> Headers => Message.Headers.Concat(Message.Content.Headers)
        .Select(x => new HttpHeader(x.Key, x.Value.ToImmutableArray())).ToImmutableArray();
    public override IAsyncEnumerable<ReadOnlyMemory<byte>> ReadBodyAsync(CancellationToken cancellation)
    {
        if (++ReadBodyCalls != 1) throw new InvalidOperationException("This response has one body enumeration.");
        ReadBodyToken = cancellation; Trace.Event($"client:{Ordinal}:read-body");
        return new BodyEnumerable(this);
    }
    public override ValueTask DisposeAsync()
    {
        DisposeCalls++;
        if (Closed) throw new InvalidOperationException("Response owner disposed twice.");
        Closed = true; EnumeratorClosedBeforeResponseDispose = Body?.Closed == true;
        Trace.Event($"client:{Ordinal}:response-dispose");
        Message.Dispose(); MessageDisposeCalls++;
        Request.Dispose(); RequestDisposeCalls++;
        return ValueTask.CompletedTask;
    }
    private sealed class BodyEnumerable : IAsyncEnumerable<ReadOnlyMemory<byte>>
    {
        private readonly TrackedResponse _response;
        internal BodyEnumerable(TrackedResponse response) => _response = response;
        public IAsyncEnumerator<ReadOnlyMemory<byte>> GetAsyncEnumerator(CancellationToken cancellation = default)
        {
            if (++_response.GetEnumeratorCalls != 1) throw new InvalidOperationException("One enumerator per response.");
            _response.Trace.Event($"client:{_response.Ordinal}:get-enumerator");
            return _response.Body = new TrackedEnumerator(_response, cancellation);
        }
    }
}

internal sealed class TrackedEnumerator : IAsyncEnumerator<ReadOnlyMemory<byte>>
{
    internal readonly TrackedResponse Response;
    internal readonly Stream Reader;
    internal readonly CancellationToken EnumeratorToken;
    internal CancellationToken LastReadToken;
    internal Task<int>? LastReadTask;
    internal Task<bool>? LastMoveTask;
    internal Exception? ReadError;
    internal readonly List<int> RequestedSizes = new(), ReturnedSizes = new();
    internal readonly List<byte[]> OwnedChunks = new();
    internal int MoveCalls, ReadCalls, ActiveMoves, BytesDelivered, EofReturns, CurrentGets, DisposeCalls;
    internal bool Closed, Ended;
    private ReadOnlyMemory<byte> _current;
    internal TrackedEnumerator(TrackedResponse response, CancellationToken token)
    { Response = response; Reader = response.RawStream; EnumeratorToken = token; }
    public ReadOnlyMemory<byte> Current { get { CurrentGets++; return _current; } }
    public ValueTask<bool> MoveNextAsync()
    {
        if (Closed) throw new ObjectDisposedException(nameof(TrackedEnumerator));
        MoveCalls++;
        LastMoveTask = ReadNextAsync();
        Response.Trace.ObserveActualPending(this);
        return new ValueTask<bool>(LastMoveTask);
    }
    private async Task<bool> ReadNextAsync()
    {
        ActiveMoves++;
        try
        {
            if (Ended) return false;
            // Every yielded window owns a new array. No reusable transport buffer
            // is exposed as if it were a stable C10 byte window.
            byte[] buffer = new byte[16];
            ReadCalls++; RequestedSizes.Add(buffer.Length); LastReadToken = EnumeratorToken;
            Response.Trace.Event($"client:{Response.Ordinal}:underlying-read:{ReadCalls}");
            LastReadTask = Reader.ReadAsync(buffer.AsMemory(), EnumeratorToken).AsTask();
            int count = await LastReadTask.ConfigureAwait(false);
            ReturnedSizes.Add(count); BytesDelivered += count;
            Response.Trace.Event($"client:{Response.Ordinal}:underlying-return:{count}");
            if (count == 0) { EofReturns++; Ended = true; _current = default; return false; }
            OwnedChunks.Add(buffer); _current = buffer.AsMemory(0, count); return true;
        }
        catch (Exception error)
        { ReadError = error; Response.Trace.Event($"client:{Response.Ordinal}:underlying-error:{error.GetType().Name}"); throw; }
        finally { ActiveMoves--; }
    }
    public ValueTask DisposeAsync()
    {
        DisposeCalls++;
        if (Closed) throw new InvalidOperationException("Body enumerator owner disposed twice.");
        Closed = true; _current = default;
        // The response owns the HttpResponseMessage and its Stream; enumeration
        // cleanup only owns this cursor and the yielded window references.
        Response.Trace.Event($"client:{Response.Ordinal}:enumerator-dispose");
        return ValueTask.CompletedTask;
    }
}

internal sealed class LoopbackServer : IAsyncDisposable
{
    private readonly TcpListener _listener = new(IPAddress.Loopback, 0);
    private readonly CancellationTokenSource _lifetime = new();
    private readonly Trace _trace;
    internal readonly TaskCompletionSource<bool> ReleaseFirst = new(TaskCreationOptions.RunContinuationsAsynchronously);
    internal Task Completion = Task.CompletedTask;
    internal int Requests, ConnectionsClosed, DisposeCalls;
    internal readonly List<string> RequestLines = new();
    internal Uri BaseUri = null!;
    internal LoopbackServer(Trace trace) => _trace = trace;
    internal void Start()
    {
        _listener.Start();
        BaseUri = new Uri("http://127.0.0.1:" + ((IPEndPoint)_listener.LocalEndpoint).Port + "/");
        Completion = ServeAsync();
    }
    private async Task ServeAsync()
    {
        for (int ordinal = 1; ordinal <= 2; ordinal++)
        {
            using TcpClient client = await _listener.AcceptTcpClientAsync(_lifetime.Token).ConfigureAwait(false);
            try
            {
                NetworkStream stream = client.GetStream();
                var header = new List<byte>(); byte[] one = new byte[1];
                while (header.Count < 8192)
                {
                    int n = await stream.ReadAsync(one, _lifetime.Token).ConfigureAwait(false);
                    if (n == 0) throw new EndOfStreamException("Request ended before headers.");
                    header.Add(one[0]); int count = header.Count;
                    if (count >= 4 && header[count - 4] == 13 && header[count - 3] == 10 && header[count - 2] == 13 && header[count - 1] == 10) break;
                }
                string requestLine = Encoding.ASCII.GetString(header.ToArray()).Split("\r\n")[0];
                RequestLines.Add(requestLine); Requests++; _trace.Event($"server:{ordinal}:request:{requestLine}");
                string text = "HTTP/1.1 200 OK\r\nContent-Type: application/json\r\nContent-Length: 32\r\nConnection: close\r\n\r\n";
                await stream.WriteAsync(Encoding.ASCII.GetBytes(text), _lifetime.Token).ConfigureAwait(false);
                byte[] body = Encoding.UTF8.GetBytes(ordinal == 1 ? "{\"Value\":3,     " : "{\"Value\":3,     \"Id\":7,\"Tail\":5}");
                await stream.WriteAsync(body, _lifetime.Token).ConfigureAwait(false);
                await stream.FlushAsync(_lifetime.Token).ConfigureAwait(false);
                _trace.Event($"server:{ordinal}:wrote:{body.Length}");
                if (ordinal == 1) await ReleaseFirst.Task.WaitAsync(_lifetime.Token).ConfigureAwait(false);
            }
            finally { ConnectionsClosed++; _trace.Event($"server:{ordinal}:connection-owner-exit"); }
        }
    }
    public async ValueTask DisposeAsync()
    {
        DisposeCalls++; ReleaseFirst.TrySetResult(true); _lifetime.Cancel(); _listener.Stop();
        try { await Completion.ConfigureAwait(false); } catch (OperationCanceledException) { }
        _lifetime.Dispose();
    }
}

public static class HttpReferenceRunner
{
    private static readonly List<object> Checks = new();
    private static readonly List<string> Failures = new();
    private static void Check(string name, bool passed) { Checks.Add(new { Name = name, Passed = passed }); if (!passed) Failures.Add(name); }
    private static object Snapshot(Trace trace, RetainedScope scope, Task root, TrackedResponse response)
    {
        TrackedEnumerator body = response.Body!;
        return new
        {
            RootPending = !root.IsCompleted, RootCanceled = root.IsCanceled,
            UnderlyingReadPending = body.LastReadTask is { IsCompleted: false }, MoveNextPending = body.LastMoveTask is { IsCompleted: false },
            scope.Converter.Calls, Constructed = Observation.Instances.Count, Observation.BeforeCalls, Observation.AfterCalls,
            Observation.ValueSets, Observation.IdSets, Observation.TailSets,
            Instances = Observation.Instances.Select(x => new { x.InstanceNumber, Value = x.Value.Number, x.Id, x.Tail }).ToArray(),
            scope.Options.IsReadOnly, SameTypeInfoOptions = ReferenceEquals(scope.TypeInfo.Options, scope.Options),
            SameConfiguredConverter = ReferenceEquals(scope.Options.GetConverter(typeof(Atom)), scope.Converter),
            response.Ordinal, response.StatusCode, response.ReadBodyCalls, response.GetEnumeratorCalls,
            ResponseDisposeCalls = response.DisposeCalls, response.MessageDisposeCalls, response.RequestDisposeCalls,
            response.EnumeratorClosedBeforeResponseDispose, EnumeratorDisposeCalls = body.DisposeCalls,
            body.ActiveMoves, body.MoveCalls, body.ReadCalls, body.BytesDelivered, body.EofReturns, body.CurrentGets,
            body.Closed, ReaderType = body.Reader.GetType().FullName,
            SameReaderAsResponse = ReferenceEquals(body.Reader, response.RawStream),
            SameSendBodyToken = response.SendToken == response.ReadBodyToken,
            SameBodyEnumeratorToken = response.ReadBodyToken == body.EnumeratorToken,
            SameEnumeratorReadToken = body.EnumeratorToken == body.LastReadToken,
            RequestedSizes = body.RequestedSizes.ToArray(), ReturnedSizes = body.ReturnedSizes.ToArray(),
            PublishedChunkCount = body.OwnedChunks.Count,
            DistinctOwnedChunkArrays = body.OwnedChunks.Distinct(ReferenceEqualityComparer.Instance).Count(),
            Events = trace.Events()
        };
    }
    private static object AssemblyPin(Assembly assembly) => new
    {
        Path = assembly.Location, Identity = assembly.FullName, Mvid = assembly.ManifestModule.ModuleVersionId,
        Sha256 = Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(assembly.Location))).ToLowerInvariant()
    };
    public static async Task<int> Main(string[] args)
    {
        if (args.Length != 1 || Directory.Exists(args[0])) throw new ArgumentException("Fresh report directory required.");
        Directory.CreateDirectory(args[0]);
        var trace = new Trace(); var server = new LoopbackServer(trace);
        var handler = new SocketsHttpHandler { UseProxy = false, AllowAutoRedirect = false, MaxConnectionsPerServer = 1 };
        var client = new HttpClient(handler, disposeHandler: false) { Timeout = Timeout.InfiniteTimeSpan };
        var transport = new NativeTransport(client, trace); var scope = new RetainedScope(); Observation.Scope = scope;
        using var cancellation = new CancellationTokenSource();
        object? pending = null, canceled = null, retried = null, errorObservation = null;
        Exception? fatal = null, caught = null; Task<Early?>? first = null, second = null;
        Early? firstResult = null, secondResult = null; int calls = 0;
        try
        {
            server.Start();
            var firstRequest = new HttpRequest("GET", new Uri(server.BaseUri, "first"), ImmutableArray<HttpHeader>.Empty, null, null);
            calls++; first = C10ClientInput.ReadAsync(transport, firstRequest, scope, cancellation.Token);
            Task winner = await Task.WhenAny(trace.EligiblePendingRead.Task, first, server.Completion).WaitAsync(TimeSpan.FromSeconds(12));
            if (!ReferenceEquals(winner, trace.EligiblePendingRead.Task)) throw new InvalidOperationException("C10 root or server ended before the actual pending-read gate.");
            var firstResponse = trace.Responses.Single(); var firstBody = firstResponse.Body!;
            pending = Snapshot(trace, scope, first, firstResponse);
            Check("three actual client tasks pending before cancellation", !first.IsCompleted && firstBody.LastReadTask is { IsCompleted: false } && firstBody.LastMoveTask is { IsCompleted: false });
            Check("prefix delivered before gate with no EOF", firstBody.BytesDelivered == 16 && firstBody.EofReturns == 0);
            Check("early converter setter effects precede cancel", scope.Converter.Calls == 1 && Observation.Instances.Count == 1 && Observation.Instances[0].Value.Number == 103 && Observation.ValueSets == 1);
            Check("suffix setters and completion callback absent before cancel", Observation.IdSets == 0 && Observation.TailSets == 0 && Observation.AfterCalls == 0 && Observation.BeforeCalls == 1);
            Check("same token and actual response reader", firstResponse.SendToken == cancellation.Token && firstResponse.ReadBodyToken == cancellation.Token && firstBody.EnumeratorToken == cancellation.Token && firstBody.LastReadToken == cancellation.Token && ReferenceEquals(firstBody.Reader, firstResponse.RawStream));
            Check("owners have not cleaned before cancellation", firstBody.DisposeCalls == 0 && firstResponse.DisposeCalls == 0 && firstBody.ActiveMoves == 1);
            trace.Event("harness:cancel-original-token"); cancellation.Cancel();
            try { firstResult = await first.WaitAsync(TimeSpan.FromSeconds(12)); } catch (OperationCanceledException error) { caught = error; }
            canceled = Snapshot(trace, scope, first, firstResponse);
            Check("first C10 root is canceled with original token", first.IsCanceled && firstResult is null && caught is OperationCanceledException e && e.CancellationToken == cancellation.Token);
            Check("early state retained after cancel", scope.Converter.Calls == 1 && Observation.Instances.Count == 1 && Observation.Instances[0].Value.Number == 103);
            Check("first enumerator owner exactly once and no active move", firstBody.DisposeCalls == 1 && firstBody.ActiveMoves == 0 && firstBody.Closed);
            Check("first response owns one message and request cleanup after enumerator", firstResponse.DisposeCalls == 1 && firstResponse.MessageDisposeCalls == 1 && firstResponse.RequestDisposeCalls == 1 && firstResponse.EnumeratorClosedBeforeResponseDispose);
            errorObservation = new { Type = caught?.GetType().FullName, Message = caught?.Message, HResult = caught?.HResult,
                SameUnderlyingReadException = ReferenceEquals(caught, firstBody.ReadError),
                OriginalCallerToken = caught is OperationCanceledException oce && oce.CancellationToken == cancellation.Token,
                ReadExceptionType = firstBody.ReadError?.GetType().FullName };
            trace.Event("harness:release-first-server-after-client-cleanup"); server.ReleaseFirst.TrySetResult(true);
            var retryRequest = new HttpRequest("GET", new Uri(server.BaseUri, "retry"), ImmutableArray<HttpHeader>.Empty, null, null);
            calls++; second = C10ClientInput.ReadAsync(transport, retryRequest, scope, CancellationToken.None);
            secondResult = await second.WaitAsync(TimeSpan.FromSeconds(12));
            await server.Completion.WaitAsync(TimeSpan.FromSeconds(12));
            var retryResponse = trace.Responses[1]; var retryBody = retryResponse.Body!;
            retried = Snapshot(trace, scope, second, retryResponse);
            Check("retry successful after real response EOF", second.IsCompletedSuccessfully && secondResult is not null && retryBody.BytesDelivered == 32 && retryBody.EofReturns == 1);
            Check("same retained converter and complete retry DTO", scope.Converter.Calls == 2 && secondResult!.Value.Number == 203 && secondResult.Id == 7 && secondResult.Tail == 5);
            Check("distinct partial and successful DTO instances", Observation.Instances.Count == 2 && ReferenceEquals(secondResult, Observation.Instances[1]) && !ReferenceEquals(Observation.Instances[0], secondResult));
            Check("same retained options typeinfo and converter actual receiver", ReferenceEquals(scope.TypeInfo.Options, scope.Options) && scope.Options.IsReadOnly && ReferenceEquals(scope.Options.GetConverter(typeof(Atom)), scope.Converter) && scope.Converter.ActualOptions.Count == 2 && scope.Converter.ActualOptions.All(x => ReferenceEquals(x, scope.Options)));
            Check("retry enumerator and response cleanup each once", retryBody.DisposeCalls == 1 && retryBody.ActiveMoves == 0 && retryResponse.DisposeCalls == 1 && retryResponse.MessageDisposeCalls == 1 && retryResponse.RequestDisposeCalls == 1 && retryResponse.EnumeratorClosedBeforeResponseDispose);
            Check("exactly two real transport requests", trace.SendCalls == 2 && server.Requests == 2 && trace.Responses.Count == 2 && server.ConnectionsClosed == 2);
            Check("one body enumeration per distinct response", trace.Responses.All(x => x.ReadBodyCalls == 1 && x.GetEnumeratorCalls == 1) && !ReferenceEquals(firstResponse, retryResponse) && !ReferenceEquals(firstBody.Reader, retryBody.Reader));
            string[] events = { "ctor:1", "before:1", "convert:1:3:103", "value:1:103", "ctor:2", "before:2", "convert:2:3:203", "value:2:203", "id:2:7", "tail:2:5", "after:2" };
            Check("ordered model effects match fixed oracle", Observation.ModelEvents.SequenceEqual(events));
        }
        catch (Exception error) { fatal = error; Failures.Add("Unexpected HTTP reference failure: " + error); }
        finally
        {
            if (first is { IsCompleted: false }) { cancellation.Cancel(); try { await first.WaitAsync(TimeSpan.FromSeconds(5)); } catch { } }
            client.Dispose(); trace.HttpClientDisposeCalls++; handler.Dispose(); trace.HandlerDisposeCalls++;
            try { await server.DisposeAsync(); } catch (Exception error) { Failures.Add("Server cleanup failure: " + error); }
        }
        object report = new
        {
            Identity = "FS-NEXT-RETAINED-READ-PAIR-01/native-c10-http/1", Passed = Failures.Count == 0, Failures, Checks,
            ActualC10ClientCalls = calls, ActualHttpRequests = server.Requests, ActualGeneratedTargets = 0,
            NativeProcesses = 1, OriginalControlledStreamCampaignRerun = false,
            Pending = pending, AfterCancel = canceled, AfterRetry = retried, CancellationObservation = errorObservation,
            Fatal = fatal?.ToString(), ModelEvents = Observation.ModelEvents.ToArray(), ConverterReads = scope.Converter.ReaderObservations,
            Events = trace.Events(), Server = new { BaseUri = server.BaseUri?.ToString(), server.Requests, server.RequestLines, server.ConnectionsClosed, server.DisposeCalls },
            trace.HttpClientDisposeCalls, trace.HandlerDisposeCalls,
            NativeRunnerAssembly = AssemblyPin(Assembly.GetExecutingAssembly()), FixedC10InputAssembly = AssemblyPin(typeof(C10ClientInput).Assembly),
            OriginalJsonProvider = AssemblyPin(typeof(JsonSerializer).Assembly), OriginalHttpProvider = AssemblyPin(typeof(HttpClient).Assembly),
            PublicContracts = AssemblyPin(typeof(IHttpTransport).Assembly),
            Boundary = "Native-only same-input C10/HttpClient oracle. Real client ReadAsync/MoveNext/root pending tasks gate cancellation, not server writes. Body enumerator owns cursor/windows; response owns message/stream. No generated client/codec/Fetch, core admission, GC, framework-internal registration, connection-pool or OS leak proof."
        };
        File.WriteAllText(Path.Combine(args[0], "observed.json"), JsonSerializer.Serialize(report, new JsonSerializerOptions { WriteIndented = true }) + "\n");
        return Failures.Count == 0 ? 0 : 1;
    }
}
```
