# Full Stack round-two generated validation

Scope: Linux x64, .NET SDK 11.0.100 / Runtime 11.0.0, C# 15, Node 24.22.3,
Chromium 158.0.8127.0,
and the fixed source pins in [full-stack-sources.md](full-stack-sources.md).
Algorithms and exact boundaries are in
[full-stack-implementation.md](full-stack-implementation.md). This ledger is an
active research checkpoint, not acceptance of the complete serializer/runtime.
Temporary projects, generated codecs, source ports, binaries and raw logs remain
outside the repositories.

## Evidence classification

| ID | Lane | Actual scope and result |
| --- | --- | --- |
| FS-R2-E01 | Actual source-generated .NET metadata extraction | Ten DTO roots; exact selected creator/accessor/callback keys, parameter defaults, required flags and creation-initializer order extracted; no handwritten per-DTO strategy input |
| FS-R2-E02 | Real generated C# DTO and codec bodies | Four C# inputs, 18 types, 152 methods, 2,435 typed nodes; 42 prior construction/string cases match .NET in both ordinary/optimized JS variants |
| FS-R2-E03 | Real generated EH integration | Four additional managed/direct setter/constructor scenarios match .NET in both variants, preserving exception identity and distinct filter/finally order; zero remaining EH frames |
| FS-R2-E04 | Source-guided UTF-8 algorithm port | 72 distinct input cases × five chunk modes = 360 observations; all compared token/error observations match actual Utf8JsonReader |
| FS-R2-E05 | Adapted official reader tests and owned cursor protocol | 16 official TrySkip observations match .NET; four checkpoint protocol cases pass; separate small-token buffer observation below |
| FS-R2-E06 | Real generated async C# over actual HTTP | Six C# inputs, 41 types, 241 methods, 7,556 typed nodes; 41 serializer observations match a fresh .NET HTTP/DeserializeAsync oracle in each JS variant |
| FS-R2-E07 | Async lifetime/cancellation branches | Six distinct checks per emitted variant: cancellation before open, cancellation during body read, generated C# catch preserving token, failing HTTP status, broken body stream and distinct disposal failure; all pass with zero remaining EH frames |
| FS-R2-E08 | Actual generated writer and DTO effects | Six effective Metadata object plans; three C# inputs, 12 types, 61 methods and 815 typed nodes; 36 .NET writer observations match in each JS variant, including nested values, arrays, field/getter order, ignore/predicate/nullability/callback and exception identity |
| FS-R2-E09 | Default encoder scalar algorithm | Every single UTF-16 code unit plus eight paired/invalid-sequence inputs: 65,544 exact JSON-string comparisons, zero differences; this is one encoder algorithm lane, not 65,544 features |
| FS-R2-E10 | Actual Linux browser execution | The same generated modules run in Chromium: 42 synchronous, 36 writer, 41 HTTP and six transport checks per emitted variant; the same 65,544 encoder inputs match; no page errors or remaining EH frames |
| FS-R2-E11 | Actual generated preservation resolver | Four source files, eight types, 22 methods and 546 typed nodes; 24 inputs match the actual Runtime resolver and both emitted variants, preserving reference identity, duplicate/missing-ID errors and failure-state contents |

| FS-R2-E12 | Actual generated object graphs and policies | 95 selected read/write plans from 322 effective profile/type records; 54 graph cases match independent original STJ, generated C# on .NET and both JS variants; exact result/error/path/setup/callback order |
| FS-R2-E13 | Classifier buffering over actual HTTP and browser | Nine payloads × two capacities × three actual classifier bodies = 54 requests per emitted variant; actual .NET, Linux Node and Chromium agree; the browser also repeats all 54 graph and 17 enum controls with zero errors/EH frames |

E02/E03 upgrade the existing 46 serializer observations to actual generated
codec/DTO/filter bodies. They are not 46 additional language features. E04/E05 are
reader algorithm and protocol evidence, not C# code-generation coverage. The
async module includes the shared synchronous fixture definitions, so its method
count is not an additional disjoint coverage count. Optimization variants and
repeated input modes are reported separately from feature/member identity.

## FS-R2-E01: effective metadata and generated plans

Build a .NET 11 source-generated Metadata context for DefaultDto, RequiredDto,
ParamDto, ParamRequiredDto, InitDto, RequiredInitDto, RecordDto, StringDto,
EhSetterDto and EhCtorDto. Freeze the options and inspect the real configured
JsonTypeInfo. Read ConstructorAttributeProvider, Properties,
AssociatedParameter, getter/setter PropertyInfo and exact callback interface maps.
The published construction fixtures and traces are described under FS-E08 in
[full-stack-validation.md](full-stack-validation.md#fs-e08-managed-dto-construction-ordered-properties-and-serializer-eh).

The extraction produces typed constructor slots, optional default 41 where
selected, required-property/constructor rules, and source-generated required/init
creation order. It rejects a property kind outside the current Int32/string
experiment explicitly. An extracted schema row is not proof that its body ran.
E02/E03 provide that separate execution evidence.

## FS-R2-E02/E03: ordinary source bodies throughout

Generate typed C# codecs from those plans. Use actual constructors, interface
callbacks, typed deferred values and List enumeration. Exact init/setter access
uses declared UnsafeAccessor metadata synthesized through the general compiler
route. Compile the actual DTO source and generated C# codecs with Roslyn, import
the emitted portable IL into owned typed IR, lower and print with Babel, then run
both emitted variants. No DTO body or expected result is selected by fixture name.

The 42 cases cover input property order, repeated properties under permissive and
rejecting policies, missing/default/required values, constructor and setter
failures, malformed JSON/scalar values, ordinary and required init members,
records, string equality/reference/empty/null identity, and the distinct
full-input versus continuation schedules. Compare status, snapshot, exact error
kind, JSON path and full side-effect trace with the original actual .NET oracle.
All 42 match in each variant. The original stream-mode cases in this lane use
synchronously supplied byte blocks; true pending I/O is E06.

The four EH cases add a real generated outer filter around setter and constructor
failures. In the serializer path the trace is throwing body -> finally -> outer
filter -> outer catch. In the direct call path it is throwing body -> outer filter
-> finally -> outer catch. Setter construction adds its ordinary constructor
trace. Every filter/catch confirms identity with the original exception object.
All four match in both variants, with zero retained managed activations.

## FS-R2-E04: byte reader differential

The oracle executes actual System.Text.Json.Utf8JsonReader and records each token's
kind, byte start/end, depth, raw bytes, escape flag, decoded UTF-16 units or
GetString error, Int32 conversion and Double bit pattern. Errors include exact
reader error type, line number and byte position. Run the same 72 inputs as one
block and chunks of 1, 2, 3 and 7 bytes.

Inputs include valid nested grammar, scalar/number boundaries, escapes, comments
under disallow/skip/allow modes, trailing commas, depth limits, multiple-root
policy, malformed/truncated/control/overlong UTF-8, isolated escaped surrogates,
invalid JSON numbers and incomplete containers. Compare Read errors separately
from GetString errors. All 360 observations match; the same suite remains passing
after consumed-buffer release was implemented.

The reader is a Runtime-guided port, not the complete upstream implementation.
JSON.parse is used only for a single validated string lexeme's unescape. Tests do
not validate an entire document before the managed materializer sees its first
property. A document-wide native parser would alter the recorded effect timing.

## FS-R2-E05: official skip cases and buffer leases

At the pinned Runtime commit, adapt `Utf8JsonReaderTests.cs::BasicSkipTest` inputs
`[]`, `[1,2,3,4,5]`, `{"foo":1}`, `{"foo":[1,2,3]}`, and the four corresponding
incomplete inputs under `BasicTrySkipIncomplete`. Run each with both final-block
flags: 16 comparisons. Preserve the actual .NET success/exception and post-call
BytesConsumed/TokenType state. The first port passed 13/16; the three failures
identified the final-number-before-container-error transition. After correcting
that state commit, all 16 match and E04 still passes.

The four owned protocol checks are: restore/replay under the same lease yields
the same end token; incomplete Skip restores its start; Restore after Supply is
rejected; Restore with a different reader identity is rejected. These enforce the
public reader-checkpoint contract, not an invented native Utf8JsonReader method.

For a separate 48,891-byte array of small numbers, seven-byte supplies produced
10,002 tokens with a peak reader-owned buffer of 12 bytes. This observation excludes
the fixture's input storage and any caller-retained tokens. It is not a general
constant-memory guarantee: an individual large token and deferred DTO values can
require proportionate storage.

## FS-R2-E06/E07: pending HTTP, generated state machines and cleanup

Run a real local Node HTTP server and the client/oracle in the same Linux process
orchestrator. The server writes UTF-8 payloads in three-byte pieces on asynchronous
ticks. The .NET control uses HttpClient ResponseHeadersRead, a stream adapter
limiting each read to three bytes and yielding asynchronously, and the actual
source-generated JsonSerializer.DeserializeAsync contract. It has reflection-based
serialization disabled. The JS side uses real Fetch and response.body.getReader;
it does not gather the whole response before materialization.

Use the 41 ordinary object inputs from the previous serializer table, excluding
the two-instance string identity case and the separate four outer-filter cases.
Generate async Task<T> codec source from the same effective plans and compile its
actual await/catch/finally state machines. All 41 returned tasks are observed
pending initially. Compare status, snapshot, exception kind, path and ordered
constructor/accessor/callback traces against the fresh .NET asynchronous oracle.
All 41 match in both emitted variants. Each response cursor is disposed exactly
once, its stream lock released and its cancellation registration removed.

Additional branches are distinct lifetime checks, not differential claims for
all native network errors:

| Branch | Observed invariant |
| --- | --- |
| Token canceled before open | Task is Canceled with OperationCanceledException carrying the original token; no registration remains |
| Cancellation during an unfinished response | Pending read is aborted; original token identity is preserved; body lock and registration are released |
| Generated C# catch | A real async catch of OperationCanceledException evaluates token equality as True |
| HTTP status 500 | Faulted Task with the declared HttpRequestException mapping; partial resources disposed |
| Connection broken after a partial object | Faulted Task with IOException; pending body resources released |
| Distinct disposal failure during cancellation | A controlled native-reader adapter throws a fresh IOException from cancel; generated async finally replaces the pending cancellation with that exact exception object, and releases lock/registration |

Every branch passes in both variants and leaves zero managed EH frames. Cleanup
suppresses only the same recorded native failure/own abort reason from canceling
an already errored stream; an unrelated cleanup error remains observable. A fetch
AbortError spelling alone is never used to assert managed token cancellation.

## FS-R2-E08/E09: real writer bodies and default escaping

Create six actual C# DTO roots with effectful getters, one included field,
explicit property ordering/name, WhenWritingNull/Default/Never/Always policies,
a static custom ShouldSerialize predicate, getter nullability, before/after
callbacks, nested typed objects and Int32/string arrays. Use the actual .NET
source-generated Metadata resolver with reflection-based serialization disabled.
Extract configured property/getter/field/callback/predicate identities without
executing DTO effects. Unrecognized effectful resolver delegates require an
explicit adapter; they are not sampled or turned into object-valued metadata.

Generate ordinary C# writer functions from those effective plans. Compile those
functions and the actual DTO/factory/predicate bodies through the common Roslyn,
static IL, owned IR and JS route. Native helpers implement token output and
source-guided scalar escaping; no helper replaces a DTO getter, callback,
predicate or generated writer body. The 36 requests compare exact JSON output,
exception category/path, original/inner exception identity and ordered effects.
All 36 match .NET in each emitted variant with zero remaining EH frames.

The cases distinguish getter execution from omission: a zero/null property getter
still runs before the corresponding value is skipped; an Always-ignored getter
does not run. The custom predicate executes after its getter. OnSerializing runs
before the first ordinary property, can change a later getter result, and
OnSerialized runs only after successful object output. Nested getters and array
elements use generated typed code. Null from a non-nullable getter is accepted or
rejected according to the selected RespectNullableAnnotations flag.

Getter and before/after callback failures include ApplicationException,
InvalidOperationException, JsonException without a path, JsonException with an
existing path, and NotSupportedException. The selected WriteCore policy preserves
ordinary user exception identity, attaches a missing JSON path to the same
JsonException, retains an existing path, and wraps a NotSupportedException lacking
the path marker while preserving it as the inner exception. This exposed a missing
WrapAsNotSupportedException action/condition in the initial C10 declarations;
the complete contract now records that branch explicitly.

Port the scalar BasicLatin/default encoder decisions from JsonWriterHelper,
DefaultJavaScriptEncoder.EscaperImplementation and OptimizedInboxTextEncoder.
Compare all 65,536 single UTF-16 values, then eight sequences covering valid
surrogate pairs, repeated/unpaired surrogates, maximum scalar, HTML-sensitive
characters and Unicode line/paragraph separators. All 65,544 exact serialized
strings match .NET. Isolated surrogates become escaped replacement characters;
valid supplementary scalars emit two uppercase surrogate escapes. This lane does
not claim arbitrary custom encoder ranges, UTF-8 overloads or floating-point
formatting. Those have separate source algorithms and acceptance packets.

A real property name containing U+2028 also exposed a source-generation error:
JSON.stringify emitted a raw C# line separator. The generator now writes C#
string literals by exact UTF-16 code units, escaping non-ASCII code units and
preserving the original JSON name. C# source-literal encoding and JSON wire
escaping are independent operations.

## FS-R2-E10: the same generated programs in a real browser

Bundle the already verified ordinary and optimized modules with the exact runtime
and helper dependencies using esbuild's browser target. Only file-URL import
resolution changes; no alternative DTO/serializer bodies or handwritten browser
results replace the compiled functions. Record bundle, source, oracle and generated
provenance hashes. Run the result in Linux Chromium 158.0.8127.0 and explicitly
assert that the browser has no Node Buffer shim.

The earlier reader used Buffer only to encode/decode its diagnostic raw-token
payload. Replace that transport with bounded UTF-16 byte-string chunks and native
base64 byte conversion, retaining Uint8Array parsing and TextDecoder validation.
Recompile both reader-dependent modules and rerun all Node reader, synchronous,
exception and HTTP comparisons before the browser run. Existing provider hashes
cannot certify artifacts produced before this change.

A local HTTP server sends the exact oracle inputs in three-byte writes. The
browser consumes its real Fetch ReadableStream. All 42 synchronous DTO/string
observations, 36 writer observations and 41 asynchronous HTTP observations match
the existing independent .NET controls in each emitted variant. The tasks are
initially pending; callbacks, nominal DTO identity, errors and path/effect traces
remain attributable to actual generated C# bodies.

All six transport checks also pass per variant: pre-open cancellation, cancellation
during a pending body read, generated same-token catch, HTTP 500, a truncated
declared-length stream and a distinct disposal failure replacing cancellation.
Locks and registrations are released, disposal runs exactly once, and managed EH
frames return to zero. The default encoder repeats all 65,544 inputs with zero
differences. Chromium reports no page errors. These are additional host observations
of the same cases, not additional independent language or BCL features.

## FS-R2-E11: reference identity through the actual resolver algorithm

Port the pinned `PreserveReferenceResolver` and `ReferenceEqualityComparer` source
bodies with namespace/class packaging changes. Keep the real public
`ReferenceResolver` base. Compile these sources and their callers through the
same Roslyn, owned IR and static JavaScript route. The .NET control separately
constructs the actual internal Runtime resolver and executes the same public
AddReference/GetReference/ResolveReference operations. Compare that control with
the ported .NET program before comparing both generated JavaScript variants.

There are four scenarios and 24 parameterized inputs: write identity and read
lookup at five integer seeds each; five failure/empty-ID branches; and nine
growth/reverse-lookup sizes from zero to 1,000 objects. All 24 ported .NET results
match the actual Runtime. All 24 results also match in each emitted variant, with
zero remaining managed EH frames. These counts do not establish JSON metadata
parsing or whole object-graph materialization.

Equal-valued distinct objects, separately boxed equal integers and separately
allocated equal strings receive distinct write IDs. A repeated reference reuses
its ID. Overridden Equals/GetHashCode counters remain zero. Read IDs use string
value equality: a newly allocated equal ID resolves to the original object.
Duplicate and missing IDs throw JsonException; duplicate insertion preserves the
first mapping. Null IDs retain ArgumentNullException with parameter `key`; an
empty string ID is accepted. Growth inputs confirm sequential IDs and reverse
lookup without invoking value equality.

Three exact leaf bindings supplement the existing BCL registry: the empty public
base constructor, RuntimeHelpers.GetHashCode(Object)'s identity operation, and
Dictionary<string, object>.TryAdd's existing source-derived insertion algorithm.
The identity hash never calls Object.GetHashCode or an override; the dictionary
leaf enters the managed exception mechanism. Two source ThrowHelper leaves retain
JsonException categories; localized error text is outside this observation. No
native helper replaces the resolver's control flow or its compiled caller bodies.

## Reconstruction and current limits

Recreate the named DTO fixtures from FS-E08, obtain the pinned official sources and
build a fresh source-generated Metadata context. Generate codecs following the
algorithms in full-stack-implementation and the complete JS-C10 declarations.
Execute the actual .NET control and generated JS for the same concrete inputs and
compare the specified observations. The runtime/helper manifest must identify
exact replaced members and type-copy policies; ordinary DTO/codec bodies must
remain generated. Record source/compiler/provider hashes and reject stale output
from a failed compilation.

The production acceptance commands belong to the final owner packets, including
JSON reader, writer, materialization and client transport suites. This checkpoint
has not established complete nested read/polymorphic/reference-preserving converters,
all writer encoder/number modes, every browser transport mode, complete HTTP body modes or
all standard-library codecs. These obligations remain in scope. The earlier Linux
managed/Native AOT server and shared-business evidence is retained separately,
without reclassifying it as new round-two generated coverage.

## FS-R2-E12: actual managed graph and converter bodies

The independent original oracle uses actual System.Text.Json with fourteen
configured profiles. Extraction produces 322 effective profile/type records,
including creator/member/callback identities, requiredness, reference and
polymorphism policies, converter/null behavior and runtime hierarchy facts.
The separate generator selects 95 reachable read/write plans. It does not read
expected outcomes when emitting codecs. Original Dtos.cs and Classifier.cs bytes
are unchanged when recompiled under the explicitly recorded experimental assembly
owner; that owner relocation is not silently treated as original module identity.

The final combined graph/async artifact has **thirteen C# source files, 47 types,
307 emitted methods and 13,516 typed nodes**. Its ordinary and optimized outputs
share one complete admitted publication. Actual constructors, field/property
access, callback/classifier/converter bodies, runtime type checks, typed List and
Dictionary operations, reference-resolver calls and EH are compiled C#. Byte
reader/writer operations and explicit host/type leaves remain separately identified.
The source-guided metadata scan and generated codecs are not a native JSON.parse
materializer. There are no fixture-name replacements of user method bodies.

| Case IDs | Distinct scenarios | Observations compared with original STJ |
| --- | ---:| --- |
| G01–G06 | 6 | Nested list/dictionary, required null/missing, required constructor before effects, parameterized reference limitations and preserved construction |
| G07–G16 | 10 | Self/nested aliases, list/dictionary roots, missing/duplicate IDs, extra `$ref` properties, leading/late metadata and standalone `$values` |
| G17–G19 | 3 | Preserve-cycle write, ignore-cycle write and resolver reset between two root operations |
| G20–G25 | 6 | String/Int32 tags, unknown read policy and late discriminator ordering |
| G26–G31 | 6 | Unknown derived fail/base/nearest, tagless declared type, ambiguous interface ancestry and polymorphic reference output |
| G32–G35 | 4 | Actual custom Read/Write bodies, default null bypass and an actual HandleNull override |
| G36–G41 | 6 | Classifier reader copy, null/unknown result, user exception, leading-reference bypass and unknown-result fallback |
| G43–G44 | 2 | Mixed registered class/interface nearest-ancestor ambiguity and the corresponding class-only success |
| G45–G51 | 7 | Unknown dollar-prefixed names at leading/late positions, out-of-order metadata, inactive ordinary objects and dictionary metadata |
| G52–G55 | 4 | Actual optional constructor defaults 41/seed, a supplied ID, explicit null and fully supplied values |

All 54 cases agree in three separate comparisons: original STJ versus generated
C# on .NET, then original STJ versus each generated JS variant. The comparison
includes exact result text, exception type, JSON path, setup trace and ordered
constructor/accessor/callback trace. Both variants retain zero EH activations.
The original oracle's G42 streaming probe is **not** counted as a generated sync
case; E13 supplies an independent actual pending-I/O experiment.

Independent review exposed three additional generator defects before this final
run: class-plus-interface ambiguity was not rejected, unknown dollar-prefixed
properties escaped active metadata checks, and constructor slots lost nonzero
declared defaults. G43–G55 are new actual STJ controls for those shapes. The
generator now retains typed optional defaults and rejects unsupported default
kinds explicitly; zero initialization is not a replacement for metadata.

A concrete defect was found in external enum formatting: JsonTokenType values
initially printed numeric bytes in generated traces. The corrected exact enum
metadata comes from the pinned Runtime declaration and participates in the boxed
Object.ToString virtual dispatch. Seventeen separate controls cover all twelve
named values and byte wrap/unknown values -1/12/128/255/256, matching .NET in each
variant. This bounded unflagged-byte enum adapter does not claim full Enum/flags
formatting coverage.

The stateless converter cases do not prove reuse of a stateful options-owned
converter, arbitrary JsonSerializerOptions methods, arbitrary modifier captures,
all generic DTO metadata or all extension-data/populate branches. Those are
explicit executable-plan/service contracts and per-branch implementation gates.
The complete C10 definitions are compile-checked with closed generic member keys,
receiver/argument roles, ordered delegates, exact UTF-16 names and independent
read/write policies; a structural round trip is not reported as codec execution.

## FS-R2-E13: final flags, read-ahead and user effects over HTTP

The server sends real UTF-8 HTTP bodies in three-byte writes on asynchronous ticks.
The independent .NET client uses HttpClient ResponseHeadersRead and the actual
JsonSerializer.DeserializeAsync<Entity> with an options clone selecting
DefaultBufferSize 16 or 16,384. The generated C# client awaits actual Fetch-based
open/read/finish/dispose tasks. Transport chunks are filled into explicit reader
blocks using the source's ordinary stream policy, rather than being relabeled
as STJ input blocks.

Nine payloads are valid nested data, invalid trailing input, classifier-null,
classifier-throw, truncated input, short malformed data, a classifier throw before
later malformed data, early malformed data with padding, and a valid object with
trailing whitespace. Each runs with both capacities and three actual C# classifier
bodies: the original uses Skip; the second uses TrySkip and records IsFinalBlock;
the third records TokenType, BytesConsumed, TokenStartIndex and IsFinalBlock at
entry, records cursor offsets at completion, then calls Read after EndObject to observe the remaining
supplied window. The grid is **54 requests per output variant**, not 54 independent language
features. Every Task is pending initially; all exact outcomes/traces match the
fresh .NET control. Every opened cursor is disposed once and releases its stream
lock; every completed case leaves zero managed EH activations.

The differential found and corrected two implementation errors. First, probing a
truncated final object before the classifier suppressed its `classify.start`
effect. The pinned source guards completeness probing with `!IsFinalBlock`.
Second, permitting public Skip on a complete non-final object erased the actual
framework-marked InvalidOperationException and ReadCore JsonException wrapping.
TrySkip succeeds on that same complete object. The final fixture retains both
outcomes; neither classifier body is rewritten to obtain a preferred result.
The generated framework metadata/property loops use continuation-aware skipping.

A further independent review found that clipping a non-final reader handoff at
EndObject hid already-buffered suffix bytes and changed current-block offsets.
The corrected handoff copies the complete reader state and immutable input lease,
with an independent cursor and reader identity. It retains the actual final flag
and same-block suffix. The third classifier's exact cursor/offset/final observations
now agree with .NET across the full grid; Supply never overwrites a live copy's
input. Completing object read-ahead alone does not permit forcing final EOF.

The same admitted ordinary/optimized modules run in actual Linux Chromium
158.0.8127.0: **54 graph cases, 17 enum controls and 54 HTTP requests per variant**,
all passing with no page errors or remaining EH frames. No Node Buffer shim is
present. The browser artifact records the admitted compiler publication and bundle
hash. Host differences are tested as distinct execution lanes, not inferred from
a Node-only result.

The graph read-ahead buffer is proportional to the current object or selected
input block. Final EOF and trailing-input validation remain observable. Collected
object chunks are released after non-final materialization handoff; consumed
trailing whitespace does not cause repeated capacity growth. The experiment does
not establish every stream capacity provider, BOM branch, PipeReader mode,
async-enumerable buffering, stateful converter or cancellation combination.
E07's cancellation/error-identity observations remain a separate bounded lane.
