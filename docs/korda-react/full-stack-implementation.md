# Generated materialization, incremental JSON and asynchronous transport

Direction: Korda-React-01. Round-two candidate, Linux only. This is an active
implementation-level continuation of JS-C10, not a declaration that the complete
serializer or client stack has shipped. Complete cross-module declarations are in
[public-contracts-ecosystem.md](public-contracts-ecosystem.md#wirewirecontractscs).
The first-round bounded evidence remains in [full-stack-validation.md](full-stack-validation.md);
[full-stack-validation-round2.md](full-stack-validation-round2.md) separates the
new actual compilation, algorithm-port and transport observations.

## 1. Semantic pipeline and ownership

The selected pipeline is serializer metadata -> owned WireContractBundle and
ConstructionPlan -> generated typed C# codec -> the ordinary C# frontend and IR ->
ordinary JavaScript output. DTO constructors, accessors, field initializers,
callbacks, equality and snapshots follow that same compiler route. The JSON reader
is a separately owned source-based algorithm port. The transport supplies bytes;
it cannot construct nominal managed objects by assigning native object fields.

The source extractor is a host tool. In the current experiment it consumes a real
.NET 11 source-generated Metadata context through public JsonTypeInfo,
JsonPropertyInfo, AssociatedParameter and ConstructorAttributeProvider APIs.
Reflection used to inspect this host metadata is not a dependency on a browser
CLR. The production adapter must use the approved bound-symbol and generator-stage
contracts, preserving the same resulting decisions. The experiment does not
prove that arbitrary user JsonTypeInfo modifiers can be executed during a build;
effectful/dynamic policies require an explicitly selected resolver/codec contract.

The IR core has no HTTP or serializer provider dependency. The WireContractBundle
stores exact managed symbol identities and serializer policy versions. Generating
C# codec bodies reuses ordinary language lowering instead of introducing a second
ad hoc DTO execution engine. Direct IR generation is allowed only if it constructs
the same checked canonical records and passes the same conformance fixtures.

## 2. Fixed mature-source mapping

All Runtime links below use v11.0.0 commit
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, MIT. Retain its license and notices for
ports. The root below is
[`src/libraries/System.Text.Json/src/System/Text/Json/`](https://github.com/dotnet/runtime/tree/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json).

| Source and named mechanism | Selected adaptation | Independent work |
| --- | --- | --- |
| `Serialization/Metadata/JsonTypeInfo.cs`, `JsonTypeInfoOfT.cs`, `JsonPropertyInfoOfT.cs`: constructor selection metadata, associated parameters, effective property metadata | Extract the effective configured contract and exact creator/accessor/callback symbols; intern constructed wire types before recursive traversal | Provider-independent model, canonical identity/hash, closure diagnostics and source provenance |
| `Serialization/Converters/Object/ObjectDefaultConverter.cs::OnTryRead`, `PopulatePropertiesFastPath`, property-read helpers | Early object allocation; before/after callbacks; ordered property conversion/assignment and required checks | Emit typed calls and managed value/reference handling through ordinary C# IR |
| `Serialization/Converters/Object/ObjectWithParameterizedConstructorConverter.cs::OnTryRead`, `ReadConstructorArguments`, `ReadConstructorArgumentsWithContinuation`; `.Small.cs`/`.Large.cs` argument caches | Constructor/default slots; separate full-input replay and continuation converted-value schedules; required checks before construction | Typed argument/cache records, managed ownership, generated init-accessor thunks |
| `Serialization/ReadStackFrame.cs`: required-property tracking and continuation state | Explicit seen flags/bitset and object/property/converter phase | Stable owned state machine, no retained native reader cursor after a new input revision |
| `Serialization/JsonConverterOfT.ReadCore.cs::ReadCore` | Serializer-owned catch scope, reader/scalar error normalization and user exception propagation | Integrate with the shared first-pass managed EH protocol |
| `Reader/Utf8JsonReader.cs`: Read/ConsumeValue/ConsumeNumber/string/comment state and TrySkip; `.TryGet.cs`: typed scalar reads | UTF-8 token grammar, incremental rollback, exact consumed/depth/error observations, scalar conversion policy | Portable byte cursor, leases/checkpoints, explicit final-block supply and bounded buffer release |
| `Serialization/Metadata/JsonTypeInfoOfT.ReadHelper.cs`: asynchronous read loop and continuation | Supply incomplete input, resume actual managed codec state, retain selected construction schedule | Task/Promise bridge, Fetch response ownership, cancellation/cleanup and HTTP policy |
| `Serialization/Converters/Object/ObjectDefaultConverter.cs::OnTryWrite`, `Serialization/Metadata/JsonPropertyInfoOfT.cs::GetMemberAndWriteJson`, `Serialization/JsonConverterOfT.WriteCore.cs` | Getter-before-ignore/predicate ordering, callback phases, exact member order, nullability and exception-path/identity branches | Generated typed writers, precise predicate/field/getter identities, owned pending-disposable protocol |
| `Writer/JsonWriterHelper.Escaping.cs`; Text.Encodings.Web `DefaultJavaScriptEncoder.cs::EscaperImplementation`, `OptimizedInboxTextEncoder.cs::Encode` | Default BasicLatin ASCII allowlist, short escapes, uppercase scalar/surrogate escaping and invalid UTF-16 replacement | Portable scalar implementation over exact managed UTF-16; incremental destination buffer and selected custom encoder variants |

The first read-plan extractor accepted Int32 and nullable-string property shapes
in ten DTO roots. The separate graph extractor and generator now extend actual
execution to nested objects, List/Dictionary, references, polymorphism and
explicit custom converters (sections 10–11). Each experiment rejects shapes
outside its declared closure; neither is a fallback to object/any or a permanent
restriction on the target profile.

## 3. Extract effective metadata without invoking DTO bodies

Freeze the selected serializer options and resolve each declared root. Read the
selected constructor, effective properties and parameter associations; never infer
parameter binding solely by spelling a property name. Record JsonName separately
from the managed member identity. Resolve callback interface maps to the actual
implementing methods. Track both accessor nullability directions independently.

Each constructor slot records parameter position/type/name, default-presence and
exact default value, whether it is a synthetic member initializer, and whether it
is required under RespectRequiredConstructorParameters. Required properties are a
separate obligation. An ordinary default literal, a missing slot and an explicit
wire null are different states.

The source-generated contract can represent required/init members as creation
initializers. Preserve their declared initialization order after the actual
constructor and before OnDeserializing. Do not turn an init accessor into a raw
field store. The experiment uses exact UnsafeAccessor declarations to reach init
accessors from generated codec code; the compiler's general metadata-directed
accessor synthesis then emits the actual managed call. The production generator
may instead use a legal generated access location under the same exact identity.
No DTO constructor or callback is executed to discover the plan.

The hash includes creator/accessor/callback identities, defaults, initializer
order, null/presence policies, duplicate/required rules, serializer behavior pin,
materialization mode and exact codec identities. Source locations are separate
from semantic identity and still participate in diagnostic/debug artifact caches.

## 4. Materialization algorithms

### Early-object strategy

Validate the root token, call the actual parameterless constructor, and invoke
OnDeserializing. Pull property/value tokens in input order. For a recognized
property, convert the value and call its exact setter/init accessor. The current
Runtime early-object duplicate rejection occurs after the observed assignment;
retain that order rather than applying a generic pre-assignment duplicate check.
Unknown values are skipped by token depth without constructing an object graph.
At object end, invoke OnDeserialized and perform the required checks in the
selected source order. Finish validates remaining input according to the selected
single-root policy.

### Buffered-creator strategy

Initialize typed constructor slots from the effective defaults. Track each seen
property separately. Constructor-bound properties convert into their typed slots.
Record deferred non-constructor properties in input order, including duplicates.
Check required constructor/property obligations before invoking the constructor.
Then run creation initializers, OnDeserializing, deferred assignments and
OnDeserialized in the source-defined order.

The two reader modes have different deferred-value semantics:

| Mode | Deferred property cache | Failure timing |
| --- | --- | --- |
| Full-input replay | Property identity plus a retained raw token/span/checkpoint under an unchanged input lease | Convert when replaying after construction; the constructor may run before a deferred value conversion fails |
| Continuation/streaming | Typed converted property values plus property identity and order | Conversion occurs while consuming input, before later constructor invocation; malformed deferred values can prevent construction |

This distinction is observable through constructor/setter logs and exceptions.
It is not safe to implement both modes with a native JSON.parse result. The
round-two generated C# codecs preserve it with typed deferred values and ordinary
managed List enumeration. Those collections and iterator copies use the same BCL
and runtime policies as arbitrary user code.

The required/default/duplicate schedule is a plan decision, not a hard-coded
runtime type-name switch. Type-specific generated code is expected; selecting a
handwritten answer or body replacement by fixture name is not.

## 5. Pull reader and checkpoint protocol

Store a UTF-8 input block, consumed position, global base offset/line position,
container phase stack, root state, final-block flag and current token. The stack
distinguishes array-value/separator and object-name/colon/value/separator phases.
A successful token advances the corresponding grammar state. If an incomplete
non-final token needs more data, restore the saved position and grammar state.
Invalid final input raises the reader error at the source-defined consumed
position; it must not be converted into an ordinary NeedMoreData result.

Supply compacts only already-consumed bytes, updates the global offset/line state,
then appends the new block. Unconsumed token bytes survive a chunk boundary. A
large scalar token can require memory proportional to that token; the small-token
bounded-buffer result is not a constant-memory promise for arbitrarily long
strings/numbers. Token observations in the experiment copy their raw bytes; the
production lease contract states when a zero-copy span is valid.

Read validates string byte/control/escape structure. GetString performs strict
UTF-8 and escaped-surrogate scalar validation at its own observable operation.
The experiment uses JSON.parse only to unescape one already-validated string
lexeme; it never parses a whole document or materializes native property objects.
Numeric scanning checks JSON grammar before Int32/range or Double conversion;
64-bit/decimal wire policies remain exact and separate from native JS Number.

A checkpoint contains reader identity, input revision, cursor, container stack,
root/current token and final status. Restore requires the same reader and revision.
Supply invalidates prior checkpoints of that reader. CopyValue creates an
independent reader identity and cursor/stack while retaining an immutable input
lease. Each reader releases only its own lease ownership; a pooled producer may
reuse the bytes only after the last retained lease is released. Refill of the
original reader does not mutate a live copy. Copies used for unsuccessful
read-ahead are disposed before awaiting a new block. TrySkipValue saves a checkpoint, advances from a
property name to its value when required, and consumes nested tokens until the
matching depth closes. NeedMoreData restores the checkpoint. A final grammar
error retains the same consumed/current-token state as the selected Runtime.
SkipValue is a separate final-only operation: it rejects a non-final reader
before moving, even if the complete current object is already buffered. Preserve
the framework-marked InvalidOperationException so ReadCore can apply its ordinary
wrap policy. The official incomplete-container fixtures exposed a case where the final number
is committed before the enclosing-container error; that transition is retained.

These operations are declared in IJsonTokenReader/JsonReaderCheckpoint in JS-C10.
A reader implementation cannot silently accept a checkpoint from another reader,
and a codec cannot retain one across asynchronous Supply as if it were stable.

## 6. Serializer EH and actual managed callbacks

ReadCore is a managed exception boundary. Install its catch activation before any
DTO callback. Reader exceptions and marked scalar FormatException or
InvalidOperationException failures are wrapped as the selected JsonException with
path information. JsonException with a missing path receives that path on the same
object; an existing path is retained. NotSupportedException without a path marker
is wrapped with the original inner exception. Unrelated user exceptions, such as
the tested ApplicationException from constructors/setters, rethrow unchanged.

The effect of this boundary is visible with an outer C# exception filter. With a
serializer-owned catch, the throwing setter's finally runs before the outer
filter. With the same direct C# setter call, the outer filter runs during first
pass before that finally. Both paths preserve the original exception object. A
native JS catch added after managed first-pass search cannot repair the order.

Generated codec catch/rethrow, generated DTO bodies and generated outer filter
all participate in the same exception activation system. No manually implemented
DTO body is credited to the round-two generated lane. A reader/transport helper
may implement its own algorithm, but its ownership and EH entry are explicit.

## 7. True asynchronous HTTP and cleanup

The async codec is generated as ordinary C# async Task<T>. It awaits Open,
MoveNext and Finish, and awaits Dispose in finally. The C# state machine, builder,
awaiter and finally lowering use the shared compiler/runtime. The transport does
not invoke a handwritten continuation that directly constructs a DTO.

A managed Task adapter begins the native Fetch/read operation. On native promise
settlement it re-enters the managed runtime, completing the Task exactly once.
Await observes task state and GetResult; native Promise identity is not substituted
for Task identity, canceled status or managed error state.

Register the original CancellationToken before opening the response. Its callback
aborts the owned controller. Check cancellation before native open and before each
read. On failure, consult actual token state and preserve that token in the
OperationCanceledException; an AbortError name alone is not proof that the caller
requested cancellation. Native I/O/status failures follow their declared managed
exception mappings. A Task canceled by the token stays Canceled, not Faulted.

The cursor owns the response body reader, controller, registration and pending
byte state. Normal completion reads to EOF, releases the body lock and unregisters.
A malformed body, user exception, canceled read or HTTP status failure also closes
these resources once. If Open fails before returning a cursor, its helper closes
its own partial resources. Otherwise the generated finally owns disposal.

Canceling an already errored native stream can reject with the same existing
failure. Suppress only that identical recorded failure or the controller's own
abort reason during cleanup. A distinct cleanup failure remains observable and
follows ordinary managed finally exception replacement. Do not catch and discard
all disposal errors. Registration and lock release still occur in finally.

The async lane runs actual HTTP/Fetch response streams on both Node and Linux
Chromium. FS-R2-E10 repeats the generated read/write/HTTP and cancellation/cleanup
observations in the real browser with no Node Buffer shim. The reader's diagnostic
base64 payload uses explicit byte-to-text transport; its token grammar, incremental
state and managed string conversion remain the same byte-reader algorithms.
Host-specific HTTP capabilities, response modes and a complete production
transport still require their declared adapters. Linux-only scope does not merge
browser and Node host capabilities.

## 8. Generated Metadata writers

SerializationPlan is independently extracted from ConstructionPlan. A readable
property is not inferred from the availability of a setter. Retain exact getter
or field identity, stable effective property order, original wire name, ignore
policy, nullability, optional compiled ShouldSerialize entry and callbacks.
Required-on-read does not manufacture a required write operation. A user modifier
must resolve to an admitted compiled predicate/configuration contract; executing
a getter to guess its effect or serializing a provider delegate is forbidden.

For the synchronous Metadata object path, TryWrite checks its converter/depth
rules, invokes OnSerializing, writes the start object, then walks effective
properties. Select the property path before reading its actual getter/field.
Read its value once. Apply the configured default/null ignore test, otherwise
invoke ShouldSerialize after that read. Always-ignored properties are omitted
before getter execution. Validate selected getter nullability, write the exact
property name and dispatch the declared value codec. Complete the property state
only after success. After regular properties, emit admitted extension data, close
the object and invoke OnSerialized. Nested objects use their own typed plan;
array/list elements use the declared element codec and real enumerator lifetime.

The continuation path starts its object/metadata state before OnSerializing and
stores property index/start-token state across flushes. This difference is part
of the selected serializer mode; the synchronous experiment does not accept the
continuation writer. Reference-ignore/preservation, polymorphic metadata and
custom converters likewise have explicit plan branches, not generic native
object spreading. Their algorithms come from the same pinned converter family.

WriteCore is an ordinary managed catch scope. After the selected synchronous
pending-disposable cleanup, framework-marked InvalidOperationException wraps as
JsonException; JsonException with a missing path receives the current path while
preserving identity; a populated path is retained. NotSupportedException without
the path marker wraps as NotSupportedException with the original inner exception;
other user errors rethrow unchanged. SerializerExceptionRule records the match,
condition and action independently. Async pending resources belong to the root
async operation; a distinct disposal failure follows managed finally replacement.

The default encoder is a separate algorithm. Permit the pinned safe BasicLatin
characters; escape quotes, HTML-sensitive characters, plus, grave accent and
backslash as specified by the Runtime. Use the short JSON escapes where selected;
other BMP scalars use uppercase hexadecimal. A valid supplementary scalar emits
its two surrogate escapes, and an invalid UTF-16 unit is replaced before escaping.
The portable scalar experiment does not depend on Node Buffer or JSON.stringify.
Vectorization can be added behind the same exact output contract. Custom encoder
ranges, UTF-8 inputs and number formatting require their own ported algorithms.

The C# generator also needs a separate source-literal encoder: preserve raw UTF-16
wire names and emit legal C# escapes, including U+0085/U+2028/U+2029 and isolated
surrogates. JSON's lexical rules are not the C# source lexical rules.

## 9. Preservation resolver identity

The pinned PreserveReferenceResolver has different per-operation stores. Writing
uses an object-to-string dictionary with ReferenceEqualityComparer; reading uses a
string-to-object dictionary. Create a fresh resolver for each root operation unless
an explicit registered resolver adapter declares another lifetime. Do not share
read and write dictionaries or cache a root resolver in a generated module.

For GetReference, first look up the managed object by reference identity. Return
the existing ID with alreadyExists=true when present. Otherwise increment the
source's unsigned counter, format its decimal ID, add that mapping and return
alreadyExists=false. Value equality is irrelevant, including for boxed values and
managed string instances. The identity hash intrinsic must bypass user overrides;
hash equality alone is never the identity comparison. Managed null/key behavior
continues through the selected dictionary operation.

For AddReference, use TryAdd and throw the source-defined JsonException if the ID
already exists. Do not overwrite the first mapping on this failure. ResolveReference
uses string value equality, returning the original stored object or throwing
JsonException when absent. The later typed materializer checks assignability of
that object; a successful string-key lookup alone does not justify a cast to its
expected wire type. Preserve metadata scanning, registration before callbacks,
collection wrappers and derived-type selection are separate algorithms.

FS-R2-E11 compiles the actual source resolver/comparer bodies and verifies 24 inputs
against the internal Runtime resolver and both emitted variants. Only the empty
ReferenceResolver base constructor, RuntimeHelpers identity hash and the existing
Dictionary.TryAdd insertion algorithm require additional exact leaf bindings.
Exception helpers preserve type while localized messages remain outside the
experiment. This settles the resolver representation and identity algorithm;
the distinct graph traversal and construction mechanisms are exercised in E12.

## 10. Graph traversal, metadata and polymorphic construction

### Effective contracts and executable identities

The graph experiment extracts 322 actual profile/type records under fourteen
configured .NET serializer profiles and a separate runtime type hierarchy. The
generator selects the reachable read/write closure from those records, producing
95 typed plans. It uses exact declaring owners for inherited members and callbacks;
a property name alone is not an executable identity. The original DTO/classifier
source bytes are recompiled under an explicit research assembly relocation, with
that relocation recorded separately from the original metadata owner.

C10 now separates stable source provenance from invocation. WireMethodReference
and WireFieldReference retain their declaring closed type arguments; methods also
retain closed method arguments, dispatch and constrained-receiver type. A target
DTO's type arguments cannot be substituted for an inherited Base<List<T>> member's
arguments. Construction distinguishes allocation plus instance constructor from
an admitted factory delegate. Accessor, field and populate-existing targets are
closed variants. Populate reads the existing member without inventing a setter.

WireDelegatePlan preserves invocation-list order, stop-on-exception, last result
and shared ref arguments. A callable explicitly binds its receiver to the current
DTO or an identified retained service; null receiver means static dispatch.
Arguments bind exact parameter ordinals to the DTO, member value, reader/writer,
serializer options, constructor slot or retained service. A closed static delegate
binds its retained target as an argument, including a null target; it does not
acquire a fabricated instance receiver. Service lifetime, configuration and
implementation hashes are artifact data. Unknown effectful host delegates require
an explicitly admitted runtime provider; build extraction never invokes a DTO
getter or guesses closure contents.

All JSON member, enum and discriminator names use exact UTF-16 code units.
A string discriminator and an equal-looking Int32 discriminator remain different
variants. Ordinary tagged unions and System.Text.Json polymorphism are separate
contracts; their metadata and unknown-case semantics are not interchangeable.

### Reference and metadata schedule

GraphTraversalPlan selects no reference handling, ignore-cycles, standard preserve
or an explicit registered resolver. Standard preserve creates fresh read/write
resolver state per root. A registered resolver factory is invoked per root, but
its provider may deliberately return the same resolver; the contract does not
promise fresh identity unless that provider declares it. Ignore-cycles uses the
current ancestor path, not a global visited set that would suppress a later
noncyclic alias. The no-reference path retains the declared maximum-depth failure.

Metadata scanning is active only for a relevant reference or polymorphic policy.
A plain ordinary object does not reserve every dollar-prefixed property merely
because a dormant scan policy has that flag. For an active scan, preserve the
source's separate `$id`, `$ref`, `$values` and discriminator branches. `$ref` must
be the only property and must resolve to an assignable object. Lists use the
metadata object plus `$values` array wrapper; dictionaries keep their typed key
and element rules. Converter metadata capability and value-type status are
explicit checks, not consequences of the collection's name.

An early object is constructed and registered before OnDeserializing, allowing
self/ancestor references. Duplicate-ID failure happens after the second object
has been constructed but before its before-read callback. A parameterized creator
cannot register an object before it exists: collect arguments and required checks,
construct, register, then invoke callbacks and assignments. The pinned Runtime
keeps a pending parent reference ID during argument buffering and rejects nested
`$id`/`$ref` in that state. Preserve this observed limitation and its exception
phase; it is a serializer-policy boundary, not a JavaScript language exclusion.

Leading-only active metadata rejects any unexpected dollar-prefixed ordinary
property, including unknown names and dictionary keys, at its source-defined
point. An inactive plain-object scan accepts those names. The out-of-order path
distinguishes recognized metadata from unknown reserved names, checkpoints the
first ordinary property, scans the
complete metadata-bearing object, then replays ordinary properties. Metadata
errors can therefore prevent constructor effects which the leading-only path
would already have produced. Seen metadata, pending IDs, reference registration
and reader checkpoints are independent state, not one generic object flag.

### Polymorphism and custom conversion

Read-side unknown discriminators and write-side unknown runtime types have
independent policies. A declared derived type may intentionally have no tag.
Writing first checks exact runtime type; selected fallback can use the base
contract or calculate the nearest declared ancestor from actual base/interface
identities. Search the registered class ancestry first, then interfaces; a second
candidate fails even when the first is a class and the second an interface.
Ambiguous interface diamonds also fail. A nearest-ancestor policy cannot be
implemented by selecting the first registered type or by comparing names.

A TypeClassifier runs before ordinary metadata scanning, on an independent reader
value copy. When preserving references, a leading `$ref` bypasses classification
and uses the existing identity. Null classifier results fail with JsonException;
unrecognized returned types follow the declared read-unknown policy, with the
source's NotSupportedException failure. User exceptions use the shared serializer
EH scope. Non-final read-ahead and final-input timing are specified in section 11.

A custom converter owns its value shape and callbacks unless its explicit plan
says otherwise. Its effective read-null and write-null policies are independent;
they follow the converter constructor/HandleNull rules, including value types.
Use the exact retained converter receiver for Read/Write and retain configured
options. Do not wrap an arbitrary converter in the default object's metadata or
callback sequence. E12 compiles the real stateless custom converter bodies and
HandleNull overrides. Its temporary factory creates a converter per selected call
and supplies a bounded options facade; it does **not** validate stateful converter
reuse, arbitrary options access or modifier-closure reconstruction. The production
service/call contracts above determine those lifetimes without pretending this
fixture tested them.

Round three adds the explicitly admitted stateful service lane in section 13 and
[full-stack-validation-round3.md](full-stack-validation-round3.md). It advances
that bounded evidence without retrospectively changing E12's stateless result.

## 11. Classifier read-ahead and actual asynchronous input blocks

`JsonSerializer.TryReadMetadata` requires a complete current object before invoking
a classifier only when IsFinalBlock is false. It probes a value copy and yields
for more input without advancing the application reader. At final EOF it skips
that completeness probe and invokes the classifier; malformed or truncated input
then fails at the classifier's real reader operation. Prevalidating that final
object would remove observable classifier effects. Out-of-order metadata has the
same non-final completeness guard.

The source StreamReadBufferState fills its capacity or reaches EOF before invoking
the ordinary deserializer. It shifts consumed bytes, grows when retained bytes
exceed half capacity, and supplies the actual final flag. A network read of three
bytes is not necessarily a three-byte reader block. C10 JsonStreamInputPolicy
records requested capacity, fill/adaptive mode, unsuccessful-read threshold,
capacity-provider identity, configuration and implementation hashes. The ordinary
stream and adaptive async-enumerable strategies are separate modes.

The actual E13 adapter follows the ordinary fill/shift/grow policy with explicit
16/16,384-byte requests and a pinned minimum-16 power-of-two capacity rule. A
transport chunk larger than the requested read is retained as a bounded pending
slice. It does not infer EOF from a content-length or a completed JSON object.
Once the current object is complete, the generated async C# method can enter the
classifier/materializer before the HTTP body ends. Its independent reader copy
keeps the complete supplied block and current cursor/container state, including
bytes already buffered after EndObject. It does not clip the input to the object
boundary or replace the final flag. BytesConsumed and TokenStartIndex use the
source-defined current-block coordinates. Trailing-input validation still occurs
afterward. Consumed object chunk references are released, and
trailing whitespace is consumed before refill. Final-input replay retains the
necessary input through materialization. Current-object read-ahead can require
memory proportional to that object; it is not a constant-memory claim.

The reader passed to user code retains the actual IsFinalBlock value. In
particular, public Skip throws on non-final input even when the object fits.
TrySkip can succeed on that same buffered input. Framework-owned metadata/property
skipping uses its continuation-aware operation; it must not accidentally call the
public final-only Skip. The experiment includes both real user classifier styles
and an independent window/offset observer which reads beyond EndObject.
The selected JsonConverterOfT.ReadCore catch converts only framework-marked
FormatException/InvalidOperationException; an ordinary user InvalidOperationException
is preserved. Generated C# performs that catch/wrap and awaits disposal in finally.

E13 compares nine payloads across two capacities and three classifier bodies,
54 requests per emitted variant, with actual .NET HttpClient/DeserializeAsync.
The same generated artifacts also run in Linux Chromium. These observations
settle the buffering/final-flag/callback ordering for the declared lane. They do
not establish every PipeReader, BOM, async-enumerable, custom-stream or cancellation
combination; E07 separately owns cancellation and distinct cleanup-error evidence.

## 12. Costs, validation and implementation closure

For p recognized properties, early-object state is O(p) seen flags plus the reader
buffer. Buffered construction additionally stores constructor slots and deferred
property occurrences. Streaming removes consumed input bytes but can retain O(d)
converted deferred values until construction; full-input replay retains its input
lease. Managed object/struct/string identity and callback costs remain semantic
requirements. Specialization may remove proven redundant copies/checks only when
observable constructor, callback and failure order is preserved.

This checkpoint selects and exercises scalar construction, byte reading,
async transport, nested/list/dictionary traversal, standard reference preservation,
polymorphic metadata/classifier scheduling and explicit stateless custom-converter
routes. The complete target still requires exact per-overload/body closure,
additional registered-service/provider branches, scalar/date/key codecs, broader writer
encoder/number/continuation modes and HTTP body/provider variants. Each uses the
separate selected model/algorithm/provider contracts; no successful graph case
admits untested branches automatically. JS-JSON-READER, JS-JSON-WRITER and
JS-WIRE-MATERIALIZATION own the algorithms; JS-WIRE-CODECS owns generated-code
integration and closure. The original Code First, shared-business, ASP.NET and
Native AOT evidence remains separate and is not recounted as a new round-two pass.

## 13. Stateful service scopes and effective-contract timing

FS-R3-E01 executes configured converter instances, mutable captured predicates,
multicast callbacks and inherited closed-generic accessors through ordinary
generated C# bodies. The 124-input independent STJ/.NET/JS/browser comparison
settles the following admitted algorithm, not arbitrary JsonTypeInfo mutation.

Configuration retains the actual selected converter objects in an options-owned
scope. Do not reconstruct a configured converter per call or use its static type
as its identity. Resolve a lazy per-closed-type metadata entry at the same phase
as the selected resolver. That entry retains the selected callable/delegate
objects. Freeze of options configuration and first type-contract resolution are
different events: a modifier can observe external state at the latter. A later
replacement of an external registration slot cannot replace a delegate already
selected by cached metadata; mutation of the retained delegate's own captured
cell remains visible.

Use weak ownership from options identity to scope where the host permits it;
the scope must not extend every transient options instance's lifetime through an
unbounded global strong map. Keep root-operation traversal/cursor/writer state
outside this shared options scope. Resolve registration IDs to exact admitted
typed services, bind the required arguments once at the declared phase, and
invoke their ordinary compiled bodies. A retained delegate can be invoked through
its exact managed Invoke signature when its runtime invocation list is selected
by the admitted provider; a static one-item method plan must not erase multicast
order, stop-on-throw or last-result semantics.

Configuration and implementation hashes describe immutable input/provider code,
not snapshots of mutable counters, exceptions or captured application state.
An unsupported effectful modifier needs an explicit compiled provider. Build-time
metadata extraction does not inspect arbitrary closure fields or execute getters
to invent such a provider. E02 adds the source-defined failure/reentry state
machine below; the E01 124-input lane is not retroactively relabeled as its proof.

After a custom root converter reports success, retain ReadCore's trailing-input
read when multiple roots are disabled. The converter's effects precede trailing
input failure. Preserve the distinct raw-reader and serializer exception stages,
including JsonReaderException wrapping and marked scalar-conversion failures;
ordinary user exceptions retain identity. Writer lifetime encloses callbacks,
property work, final output and failure paths in managed finally. Publishing the
result does not transfer or suppress disposal ownership.

### 13.1 Activation table and terminal-entry publication

Consume WireServiceBindingPlan and required WireContractBundle.Services from
C10 wire schema 0.3. Its complete legality matrix and reference rules are in
[public-contracts.md](public-contracts.md#7-round-three-service-activation-amendment).
Resolve the qualified registration under its owning ContractId. The live scope
key is options/cache identity plus the exact closed metadata key and registration;
configuration/code hashes are admission data, not substitutes for object identity.
Several callbacks selected by one factory share its retained typed aggregate.

For EffectiveTypeContract, use a terminal tagged entry with either a typed value
or retained ExceptionDispatchInfo; absence is a separate state. Execute:

1. If a terminal entry exists, return its value or rethrow its dispatch.
2. Otherwise call the declared compiled factory with its exact retained receiver
   and legal argument roles. Do not reserve the key before invoking user code.
3. Capture either the successful value or the actual thrown dispatch as a local
   candidate. This capture does not yet decide the caller's result.
4. Publish that candidate only if the key is still absent. Select the existing
   entry if reentrant execution already published one.
5. Return or throw the selected terminal entry, even when it differs in success
   versus failure from this invocation's candidate.

This implements the selected CachingContext.CreateCacheEntry/GetOrAdd behavior.
An inner success can defeat an outer failure; an inner failure can defeat an outer
recovery. Mutable captured values remain live, while a later external registration
replacement does not rewrite the selected aggregate. Cached failures do not retry
merely because user configuration was repaired. FS-R3-E02 executes all these paths
through 152 independent original-STJ/generated-.NET/JS observations per lane,
including actual browser runs. It observes exception identity and effect order;
native stack-string fidelity and concurrent workers are separate obligations.

RetainedConfiguration has no factory and registers the provided live instance
once before freeze. RootOperation runs its factory once per operation and retains
that success within the operation; a failed activation aborts that operation and
does not populate a cache for later roots. Do not dispose an arbitrary service
merely because its root ended. Cursor, writer and transport ownership follow their
explicit protocols and managed finally paths.

### 13.2 Metadata ownership and separately compiled codec bodies

Build the shared DTO/service assembly first. Run the official serializer metadata
producer against that exact reference, recording its assembly/module identity,
content/MVID, closed generic arguments and each accessor's defining member. For
an inherited generic property, retain the constructed declaring base type; do not
relabel it as a property declared on the most-derived DTO. Code generation consumes
the admitted effective plan and provider identities, then the ordinary C# compiler
binds generated accessor/converter/factory calls against the same selected PE.
Original serializer observations are validation data and never generator input.

At link admission, resolve logical assembly identity separately from content hash.
Deduplicate identical identity/bytes; reject different implementations under an
already selected identity in the same load scope. Verify all method/type references
before emission. Apply exact native implementation selection after typed import
validation and before body reachability: traverse either the selected managed body
or the selected native provider's declared dependencies. Retain declaration,
signature, generic context, initialization policy and ABI identity in either case.
Do not traverse an unselected managed fallback merely because its source was
present in the PE, and do not silently delete unresolved dependencies of an active
implementation.

A private bridge ABI may have a finite, explicit relocation table. Validate every
source/target, require an injective mapping, and hash it with the provider closure.
Never generalize this to stripping assembly qualification from managed objects.
Missing or duplicate required providers and replacement of nonadmitted user bodies
are publication errors. Any helper which can call a managed callback, allocate a
managed type or trigger its initializer must declare that retained dependency.

FS-R3-E03 executes this sequence with four real PEs and effective metadata from the
separate defining assembly. The unchanged 152-input service corpus agrees across
original STJ, generated .NET, both JS variants and real Chromium. It specifically
settles independently compiled configured-service/callback/generic-accessor and
writer-lifetime behavior for the admitted profiles; it is not a claim that every
serializer policy or native implementation has already been validated.

### 13.3 Mutable metadata, configuration and equivalent options

FS-R3-E04 extends the service lane to actual compiled DefaultJsonTypeInfoResolver
modifiers, JsonPropertyInfo edits and JsonTypeInfo callbacks. The default metadata
extractor reads the same emitted PE subsequently imported by the JS compiler. It
records PE content/MVID, exact property/field/accessor tokens, constructed defining
types, default ignore/number policies, constructor and callback targets. Runtime
modifiers execute their ordinary compiled bodies against a newly materialized
mutable metadata object; the build does not execute them or serialize their
captured cells. The pinned source paths and original test methods are mapped in
[full-stack-sources.md](full-stack-sources.md#e04-effective-runtime-metadata-original-tests-and-adapted-algorithms).

Keep three distinct objects and states:

| Object | Required state and ownership |
| --- | --- |
| Serializer options | Admitted configuration fields, resolver identity, readonly flag and a strong reference to its selected caching context |
| Caching context | First selected options instance, exact closed-type to terminal entry map, and weak registration in the bounded context tracker |
| Effective JsonTypeInfo | Exact closed type, owning options, mutable property list and delegates, readonly flag, configuration state and retained configuration failure |

The Runtime context tracker has **64 weak slots**. Search all live contexts using
the conservative options equality relation; remember the first empty/dead slot.
Reuse an equal context, otherwise register a new one in that slot. If all slots
remain live, return a new untracked context. Each participating options instance
strongly retains its selected context, and the context retains the first options
actually used to resolve metadata. Creation order alone does not select it. The
factory argument and returned JsonTypeInfo.Options are that canonical first-used
instance, including when another equivalent options instance requests the type.
Do not substitute an unbounded strong map or a map keyed only by options identity.

The full pinned equality relation covers naming policies, reader/reference/encoder
policies, ignore/number/object-creation/unknown/unmapped behavior, buffer/depth and
newline settings, metadata/trailing/nullable/required flags, readonly-member and
field settings, case/indent settings, resolver identity, duplicate-property and
closed-polymorphism settings, and ordered converter/type-classifier identities.
Null and empty lists compare equally. Hashing is only a prefilter, never equality.
The executed E04 facade exposes resolver, IncludeFields, case sensitivity, number,
default-ignore and unmapped-member settings; other setters are unadmitted rather
than silently omitted from equality. The finite JS implementation uses the same
64-slot scan with WeakRef and a separate tracker for each managed runtime. Its
capacity control keeps 65 options strongly reachable; it makes no GC timing claim.

Mutable options bypass the shared cache. Readonly resolution uses section 13.1's
first-terminal-publication rule, capturing managed exceptions before caller
filters run. After selecting a successful raw metadata entry, configure it through
a **separate** state machine: Unconfigured -> Configuring -> Configured. Mark the
metadata readonly before configuration. A recursive request for Configuring
metadata returns the same object; it must not repeat initialization or publish a
second placeholder. Capture a configuration failure on that metadata object and
rethrow the same logical exception on later requests. Repairing an external
modifier variable does not unfreeze or retry a failed object. Equivalent options
share that failure; a different configuration can resolve a new object.

GetTypeInfoNoCaching validates a nonnull resolver result before publishing the
candidate: its closed Type must match the request and its Options must be the
context's canonical options argument. These failures therefore participate in
captured terminal-entry publication. A null resolver result is instead a valid
cached null entry. Public GetTypeInfo requires a nonnull result after selecting
that entry and creates a new NotSupportedException for each call; it must not
convert the stored null into one cached exception. Mutable resolution invokes the
resolver again on each request and can observe a repaired captured return policy.
Readonly resolution retains either the original null or the original captured
type/options mismatch; repairing the external variable does not retry the factory.
For the public missing-metadata error, invoke the resolver's actual virtual
ToString when a resolver exists, then use the resource argument `<null>` if that
result or the resolver itself is null. Preserve the complete message and fresh
public exception identity independently of the cached null entry.

Configuration resolves child metadata before serialization callbacks, getters or
predicates run. It validates effective names under ordinal or ordinal-ignore-case
comparison, required setters and applicable number handling, resolves nullable
children, computes default suppression, and stably orders the public property
list. Mutual recursive metadata is supported independently of cyclic runtime
object values. A modifier which explicitly installs ShouldSerialize clears the
inherited ignore-default suppression flag; global default suppression is inferred
only where the attribute/predicate rules permit it. Preserve property -> enclosing
type -> value type -> options number-policy precedence. An ignored property does
not acquire an otherwise unnecessary child codec or getter invocation.

### 13.4 Configuration collections and public mutation order

Use the pinned ConfigurationList<T> and JsonPropertyInfoList algorithms. For Add,
Insert and indexer assignment, reject a null item/value **before** checking the
owner's mutability; then validate owner kind, property-parent identity, and finally
the List index. Indexer reads check bounds even when the owner is frozen. Remove
and Clear check the owner before changing the list. A scalar metadata Properties
list reports readonly and rejects mutation because its kind is not Object, even
when the JsonTypeInfo itself remains mutable. Preserve exact exception type,
parameter name, source message and list contents after failure.

Creating a JsonPropertyInfo binds it to its originating type. Adding it to a
different type fails, and removal does not release that parent identity. Renaming
the removed property still obeys its original parent's readonly state. Generic
JsonTypeInfo<T>.CreateObject and CreateJsonTypeInfo<T> use the actual closed T;
creating blank metadata clears default properties/callbacks and does not invoke
the resolver. Default resolver null validation precedes freezing; the resolver is
frozen before metadata creation and modifier invocation. The implicit default
resolver is a singleton within the managed runtime. An options copy copies
configuration, not readonly state or an already selected caching context.

The list's structural version is retained by enumerators. MoveNext/Reset after
mutation reject; generic Current retains the source-defined current/default
value and nongeneric Current has its separate start/end check. Delegate-valued
modifier collection equality uses managed delegate equality. Do not put the
mutability guard before read-only operations such as Count, IsReadOnly, Contains
or GetEnumerator: the original empty/nonempty frozen-list tests catch that error.

### 13.5 C10 value entries and root ownership

The existing C10 declaration unit can express the E04 codec without adding a
parallel metadata protocol. Bind exact compiled generic entries as follows:

| Entry parameter | Existing WireCallArgument role |
| --- | --- |
| ReadValue<T>: ref Utf8JsonReader | JsonReader, Ref |
| ReadValue<T>: JsonSerializerOptions | SerializerOptions |
| ReadValue<T>: JsonTypeInfo<T> | RetainedService for the closed metadata registration |
| ReadValue<T>: RootReadScope | RetainedService for this root's read scope |
| WriteValue<T>: Utf8JsonWriter | JsonWriter |
| WriteValue<T>: T | MemberValue |
| WriteValue<T>: JsonSerializerOptions | SerializerOptions |
| WriteValue<T>: JsonTypeInfo<T> | RetainedService for the same closed metadata registration |

The metadata registration can use RootOperation/DoNotCache/ExclusiveRegistration:
its closed-T compiled factory calls the versioned options provider, which already
owns context sharing and configuration. MetadataType remains null for this
activation; T is an exact factory method argument. RootOperation constrains
activation and lookup scope, not freshness of the returned object. This does not
install a second EffectiveTypeContract cache around the provider. The separate
root-scope factory needs no reader argument; the root entry binds its source/path
state before value calls. Several nested values reuse the same root scope.

SerializerOptions retains its declared caller-argument meaning. The compiled
value wrapper explicitly obtains effective options from metadata.Options before
looking up children or applying policy; it must not quietly reinterpret the C10
argument role. This preserves the canonical first-used instance and prevents an
unrelated caller options argument from overriding selected metadata behavior.
Use CodecOwnsValueShape and CodecOwnsCallbacks, with InvokeCodec null policy for
the admitted entry and None read-ahead for its final-input profile. CodecRead owns
one value only: leave the ref reader on that value's terminal token. Initial and
trailing reads, outer exception/path scope, reader leases and writer disposal
remain with the root adapter. A string-root Deserialize method is not a valid
nested CodecRequirement.Read target.

E04 executes two values inside a real array cursor/writer, including nulls,
quoted integer policy, callback order, cursor position and a nested conversion
failure. An independent original STJ ref-reader/writer comparison covers the
value boundary; the nested failure uses original outer-array STJ to supply the
array path. This does not claim a generated general collection codec. The same
admission must reject an ambiguous codec selection when several registrations
share ValueType and no use-site CodecId disambiguates the request.

For integer strings, compile the pinned Utf8Parser.TryParseInt32D algorithm with
its overflow/sign/full-consumption checks, adapting its ASCII byte input to the
already decoded character span. Do not replace it with permissive Number/parseInt.
Conversion errors retain the actual incoming property spelling, Runtime's quoted
path escaping, and UTF-8 line/byte position. These source-backed algorithms cover
the declared Int32/nullable, Boolean/string and ordinary object profile; arbitrary
converter registrations, calendars, streaming continuation and dynamically
changing Code First schemas retain their own admission and execution obligations.

### 13.6 Executable public-record admission and retained argument identity

FS-R3-E05 constructs real WireContractBundle, CodecRequirement,
WireServiceBindingPlan and closed WireMethodReference records against the existing
0.3.0 Contracts assembly. A separately implemented consumer resolves those
transported records to the ordinary compiled factory and ReadValue/WriteValue
bodies. The record producer must not substitute descriptions of a method for its
actual emitted identity, and the consumer must not reconstruct the codec in JS.

Perform admission in the following order, before service or user-body effects:

1. Verify the complete publication/input closure and the declared transport hash
   scheme. Validate required arrays and individual record rows before dereferencing
   them; a null codec, type-index row or method-index row is a structured admission
   diagnostic, not a host TypeError.
2. Join the producer index to independently read PE tables. Match logical assembly
   identity and actual module ScopeName, then MVID/module bytes, type token/name,
   method token/declaring owner/name and raw method IL. A file's basename is not its
   ModuleDefinition.Name. Rehashing internally consistent assertions cannot replace
   the native join. Every selected external framework type uses its defining module.
3. Close declaring and method arguments and validate the actual result/parameter
   types, parameter order, ref modes, dispatch and receiver policy. RetainedService
   has its exact WireServiceReference; other roles cannot silently carry one.
   Validate every factory in a multicast invocation list and its intermediate
   result type, even though only the final result is published.
4. Resolve services by qualified RegistrationId and complete retained reference.
   Build and reject dependency cycles before activation. Two registrations of the
   same managed type are valid when their identities and dependencies differ.
   Bind a selected call's retained arguments by that call's parameter ordinal and
   exact reference. A global search for the single service of a type loses valid
   identity when another same-type dependency exists.
5. Within a RootOperation, invoke factory calls in declaration order, resolve their
   retained dependencies, and publish a successful final value once. Preserve
   DoNotCache on failure and abandon that failed operation's retained values;
   subsequent root attempts run their factories again. A metadata factory can
   return the options provider's already shared JsonTypeInfo while the root-scope
   factory returns a distinct object. Neither behavior changes the lifetime rule.
6. Preserve the concrete managed caller carrier and its actual fields. The compiled
   GetScope/GetMetadata methods retain ordinary null checks and generic casts.
   Before reading or writing a value, use the current metadata/scope field values
   and perform the exact typed metadata cast. The cast failure precedes cursor or
   writer effects. A manually initialized carrier with valid fields follows the
   same semantics; replacing a field cannot leave a stale hidden service value in
   use. The single-value entry never reactivates factories while binding these
   already supplied values.

The research adapter replaces only the three declared C10 caller entry bridges
Begin/Read/Write; the two getters and all codec/factory bodies are ordinary compiled
C#. The existing six E04 transport/policy bridges retain their separate ownership.
This admitted profile uses static call targets and root-operation services. It
does not demonstrate every instance receiver, effective-contract activation,
cross-module target or alternate codec policy already expressible by C10.

### 13.7 Implementation closure and canonical transport hashing

An entry method's IL hash is insufficient for a codec implementation fingerprint.
Changing a reachable Write helper while leaving ReadValue/WriteValue IL unchanged
must invalidate the codec. Retain the independently reproduced changed-callee
control as a required regression.

The executed conservative closure includes the entire defining PE, actual selected
transitive runtime/helper/provider modules, bindings and effective metadata,
Contracts and producer/identity-tool binaries, and compiler/host implementation
bytes. Join the declared closure with the actual compiler publication's module
dependencies, binding inputs and implementation files; merely checking every
declared row allows an omitted provider to disappear undetected. The only explicit
cycle exclusions are the produced wire bundle and its binding index. Validation
tools and their imports have a separate complete build-input seal.

For this profile, service Implementation hashes the domain
`C10-Service-Implementation/2`, newline, closure hash, newline and the canonical
array of every factory method-index entry in invocation order. Codec.Content
uses `C10-Codec-Implementation/1`, newline, closure hash, newline and the canonical
read entry followed by the canonical write entry. The outer bundle hash includes
all service plans and references, role bindings, policies and configuration values,
with its own ContentHash field empty. These hashes describe immutable executable
inputs and plans; they do not serialize live captured fields or deduplicate live
service instances by content equality.

The versioned hash serialization is `c10-canonical-json-utf16-ascii/1`:

- Sort object keys by ordinal UTF-16 code units and preserve array order. Any
  newly admitted polymorphic transport must also include its declared variant
  discriminator in the hashed representation. E05's static-call profile has no
  nonnull polymorphic receiver; section 13.8 separately validates one configured
  ServiceWireReceiver profile.
- Quote strings with exact quote/backslash escaping; use the five standard
  control escapes for backspace, tab, LF, form feed and CR. Encode every other
  code unit below 32 or at least 127 as four lowercase hexadecimal digits after
  `\u`. Encode both units of a supplementary pair separately.
- Write null and booleans as their JSON literals. This record profile uses exact
  safe integers, written in invariant decimal; reject nonintegral, nonfinite or
  out-of-range numeric transport values. Wide/floating managed constants retain
  their separately typed bit/string representations rather than entering a JSON
  Number. Encode the canonical text as UTF-8 before SHA-256.

Do not assume System.Text.Json and JSON.stringify choose the same escaping for
valid Unicode. ASCII, accented text, U+2028, a supplementary character and U+0085
are distinct transport controls. WireUtf16Text remains the representation for
arbitrary wire-name code units; this finite static-call experiment does not prove
all polymorphic record variants' transport behavior.

Whole-PE closure is deliberately conservative: unrelated method or build-identity
changes can invalidate it. The research Host's nondeterministic build identities
therefore do not establish minimal or reproducible cross-build cache keys. A finer
production closure must retain the same changed-callee and provider-omission
rejections while using the shared linker's stable logical identities and separately
versioned diagnostic/source artifacts. The tested conservative route determines
correct invalidation before that optimization; it is not a performance result.

### 13.8 Configured instance receivers across managed modules

FS-R3-E06 connects the existing retained-configuration declaration to an actual
configured converter in a separately defined assembly. It reuses E03's Services,
reader/writer transport and Token codec algorithms. The only codec-source edits
replace the two Token Read/Write callsites with declared boundary wrappers;
GetReceiver remains ordinary compiled C#, including the existing registered-options
lookup and managed cast. The read/write targets remain the original converter
bodies. This requires no new public contract or wire-schema revision.

For the admitted sealed reference instance, retain the exact supplied object under
the qualified service reference. Use SerializerOptions lifetime,
RetainedConfiguration activation, null MetadataType, null Factory, DoNotCache and
ExclusiveRegistration. Original application constructors still execute; null
Factory means this binding does not create a second instance. Configuration hashes
describe registration/call policy and must not substitute content equality for live
options or instance identity. Updating an external configuration dictionary after
registration cannot replace the object already retained by that registration.

Keep registration options and caller options distinct. The compiled GetReceiver
uses the former; the SerializerOptions argument forwards the latter unchanged.
Read binds JsonReader with Ref, DeclaredValueType and SerializerOptions. Write
binds JsonWriter, MemberValue and SerializerOptions. Join their exact ordinals,
closed parameter/result types and ref modes to the defining method. The selected
methods use Virtual dispatch on the exact sealed owner. Preserve its null check
before target-body effects: missing registration, registered null and a registered
object of the wrong managed type are different outcomes. ReadNull/WriteNull remain
InvokeCodec; the converter owns value shape/callbacks and requires no read-ahead.
Root initial/trailing reads and writer finally/disposal remain outside these
single-value calls.

Link the four actual Services, Bridge, Codecs and App PEs by their full managed
assembly identity. Separately bind their MVID/content and the exact defining type
and method tokens; do not erase defining-module identity to make a member name
match. The independent PE reader also derives IsSealed from TypeAttributes and
IsValueType from the actual selected base-type metadata. Compare these facts with
every indexed type row before trusting the sealed-reference profile. The producer's
reflection flag, an internally rehashed index or an unchanged direct-entry IL hash
cannot replace that join.

The immutable implementation closure includes all four PEs, actual selected
helper/provider/compiler/host dependencies, bindings and exact build/validation
tools. Verify provider completeness against the actual emitted module dependency
table, retaining only the two declared wire-output cycle exclusions. E06 uses
the following separately versioned hash domains:

| Fingerprint | Canonical input after the domain, newline, closure hash and newline |
| --- | --- |
| `C10-Retained-Implementation/1` | ServiceType followed by the ordered array of actual Read/Write method-index entries |
| `C10-Codec-Implementation/2` | Ordered array of actual Read/Write method-index entries |

The common text rules remain `c10-canonical-json-utf16-ascii/1`. Apply the same
explicit WireReceiverPlan discriminator configuration to transport, roundtrip and
hash production, preserving the nonnull ServiceWireReceiver and null Factory.
Use the declared generic root type when producing the canonical JSON element.
The retained original failure shows an object-erased canonical root acquiring an
extra root discriminator absent from the actual typed transport. A content hash
must describe the transported representation, including its actual discriminator.

The changed-callee control modifies only Token's constructor assignment. Native
outcomes change while direct Read/Write method-index entries remain identical;
the whole defining PE therefore participates in both implementation fingerprints.
Changing a selected provider while retaining the old implementation fingerprint
must likewise reject, even after outer artifact hashes have been recomputed.

This experiment admits one exact configured converter and registered-options
adapter. Its unchanged Read body neither advances the reader nor uses
typeToConvert. Ref-location/signature and caller-cursor observations do not prove
every mutating-reader behavior or a new observed managed Type comparison. General
converter shapes, interface receivers, async/streaming continuation and other C10
activation profiles keep their separate acceptance. The precise executed controls
and independent review are in
[full-stack-validation-round3 §10](full-stack-validation-round3.md#10-fs-r3-e06-configured-instance-records-across-managed-modules).

### 13.9 Consistent metadata facts and scoped module initialization

The authoritative runtime metadata producer supplies simpleName, isAbstract and
hasPublicParameterlessConstructor on both owned TypeDefs and external type
headers. The approved private dynamic candidate obtains them from the actual
Type.Name, Type.IsAbstract and GetConstructor(Type.EmptyTypes) results. Serializer
Desc values and public ManagedTypeKey records remain references to those type
identities; neither replaces a runtime TypeDef with independently guessed facts.
The constructor fact describes reflection's public zero-parameter constructor
lookup. It does not by itself implement all generic new() constraints or imply
that an abstract type is constructible.

Adapt a producer with exact counted source matches. The preserved MultiHost
adapter attempted to inject moduleInitializer using an outdated TypeDef prefix;
that replacement silently matched zero times after intervening fields changed.
The corrected private adapter requires each of its eleven transformations to
match exactly once. It associates every real type with the actual scoped module
initializer when that defining module has one, and retains the independently
scoped synthetic module record. The linker follows this association as an
initializer dependency and the runtime ensures the owning module before access.
Do not recover a scoped initializer by searching for one unqualified module name.

The separate native/PE differential enumerates all types in three tiny actual
assemblies, then checks emitted external headers. An independent metadata-table
reader checks simple names, Abstract flags and public instance constructor
signatures against reflection. Same full names in different assemblies remain
different scoped type keys. The actual old/new JS execution demonstrates the
initializer defect; E06's original defining PEs have no module initializer, so
this failure does not invalidate its narrower configured-converter result.

Every changed host source and binary must participate in both initial production
and same-PE import. When a separately reviewed producer adds valueLayouts, a
multi-module consumer must explicitly union every module's table and require exact
equality for duplicate scoped closed keys. Inheriting only the first module's
top-level table loses later modules' facts. Layout discovery, override selection
and closed-generic coverage remain separately reviewed work; they are not supplied
by this three-fact repair. The private candidate and independent old/new results
are recorded in
[validation §10.4](full-stack-validation-round3.md#104-private-producer-consistency-and-initializer-repair).
That historical private candidate keeps its original publication. The subsequent
reviewed layout producer and actual E04–E07 composition have separate stages and
evidence in [§13.11](#1311-composed-publications-and-required-layout-union).


### 13.10 Effective-contract factories and one compiled publication owner

E07 connects the existing `WireServiceActivation.EffectiveTypeContract` records
with the already compiled E03 selection algorithm. It consumes the unchanged
Contracts 0.3.0/C10 0.3 declarations. No new activation enum or cache protocol is
needed for the tested shape. The native producer emits two service bindings and
zero codec bindings:

| Binding | Lifetime | Activation | Failure | Publication | Executable input |
| --- | --- | --- | --- | --- | --- |
| Existing `Services` instance | SerializerOptions | RetainedConfiguration | DoNotCache | ExclusiveRegistration | Exact already registered object; Factory and MetadataType are null |
| `CallbackSelection` for closed `Sample` | SerializerOptions | EffectiveTypeContract | CaptureAndReplay | FirstPublishedEntry | One DirectInstance `Services.ResolveSample()` call, a nonnull ServiceWireReceiver and exact closed MetadataType |

A typed factory result is the selected service value. It is distinct from the
metadata type whose effective contract is being selected. Both descriptors must
resolve to exact native definitions. The instance receiver is the retained
registration, not a newly constructed `Services` and not the callback result.

**Binding and key construction.** Resolve the actual defining method from its
module, token, owner/name/IL and the imported static method table. Require the
record's DirectInstance dispatch to match the nonstatic, nonvirtual target;
require no generic arguments, constrained receiver or parameters in this admitted
shape. The target result must be exactly the selection service type. Resolve the
recorded receiver registration, including its configuration and implementation
identity, before generating the call. Preserve the existing compiled
`EffectiveCalls.GetReceiver(options)` registration lookup and managed cast.
Absent, null and wrongly typed registrations remain different managed failures.

The options object owns the outer cache. Its entry key is the versioned canonical
identity below, with UTF-16 ordinal property/string encoding as in §13.7:

```text
C10-EffectiveCache/1 + newline + Canonical({
    ContractId,
    RegistrationId: effective-service-registration,
    MetadataType: exact-closed-TypeInstanceKey
})
```

Generate this key and the retained registration constant before compiling the
callers. Read both constants back from the actual Bridge PE and compare them with
the native public-record index. Configuration/content hashes do not replace the
live options identity. The key intentionally excludes implementation hashes:
including a hash of the compiled caller containing that key would introduce a
content cycle. Publication admission still verifies the complete implementation
closure separately. The legacy application key `type:Sample` cannot collide with
the qualified C10 entry.

**Activation and terminal selection.** There is one cache algorithm. The original
compiled `Codec.SampleScope` retains the following operations and ordering:

```text
existing = OptionsAdmission.Find(options, exactKey)
if existing is captured exception: existing.Throw()
if existing is nonnull: return (CallbackSelection)existing
try:
    candidate = recorded factory invocation
catch managed Exception e:
    candidate = ExceptionDispatchInfo.Capture(e)
selected = OptionsAdmission.Cache(options, exactKey, candidate)
if selected is captured exception: selected.Throw()
return (CallbackSelection)selected
```

`Cache` returns the first terminal entry already published for the same options
and key, or publishes this candidate when absent. A reentrant inner success can
therefore suppress a later outer failure; the suppressed exception must not reach
an outer application filter. An inner captured failure can remain authoritative
after an outer factory recovers. Repeated failures rethrow the same exception
object through the stored dispatch information. Registration errors reached by
factory invocation participate in the same capture/publication policy. They do
not trigger a second JavaScript activation cache or a hidden factory retry.

A per-runtime immutable bound-plan cache may retain resolved callable metadata.
It cannot own the selected service, captured exception or options cache entry.
Only `EffectiveCalls.CreateSelection` crosses the record invocation boundary;
`GetReceiver`, `Services.ResolveSample`, `SampleScope`, callbacks and the actual
reader/writer bodies remain ordinary generated managed code. The five original
GraphNative leaves and five OptionsAdmission leaves form an exact eleven-source-
method allowlist with that one factory bridge. Reject replacement of a service,
codec, cache or callback body. Keep initial/trailing reads and writer disposal in
the existing generated schedule.

**Fingerprint and admission.** Retain the whole four defining/caller PEs, selected
compiler/host/provider modules and build/validation tools in the conservative
closure. Only the two resulting wire documents are excluded from their own input
cycle. The retained instance fingerprint uses the closure plus its exact service
type. The effective fingerprint uses that closure plus the indexed factory target.
Transport hashing covers the nonnull factory and receiver discriminator. Validate
all rows before service activation; enforce the activation/failure/publication
matrix, exact cache key, type/result/receiver/method identity and target arity.
Hash-valid transport is not by itself native definition or executable admission.

**Reconstruction and acceptance.** Preserve E03 Services, Transport and Cases;
change only the counted Codecs registration, factory-call and cache-key sites.
Use original scenarios 30–37 at offsets 0/17, then nine independent controls:
lazy first use, equal configuration with distinct options, cached original failure
identity, inner-success/outer-failure filter suppression, missing/null/wrong-type
registration capture, duplicate registration and legacy-key separation. Compare
all Outcome fields with the exact four-PE native caller and the sixteen original
STJ observations. Execute ordinary and optimized output in Node and Chromium;
check zero frames/active writers after every request. The concrete evidence and
separate refusal controls are in [validation §11](full-stack-validation-round3.md#11-fs-r3-e07-effective-contract-records-and-compiled-cache-publication).
Multicast factories, other service lifetimes, async activation and arbitrary
metadata/converter families retain their independent research obligations.

### 13.11 Composed publications and required layout union

Shared runtime/producer changes require a new publication of every affected
serializer profile. Preserve the exact native PEs, input order and original
expected records; import them again with the selected host, then bind, lower,
emit and execute both outputs. Preserve each earlier stage unchanged. The new
closure identifies the actual ordinary or scoped host source/binary, compiler,
runtime, selected providers, bindings, native readers and validation tools.
Complete source identity does not imply identical module selection: resolve and
check every transitive import before claiming a common compiler/provider closure.

The single-module E04/E05 profiles retain their ordinary type-key domain. The
four-module E06/E07 profiles use the reviewed selected-owned-assembly discovery
rules, module initializer associations and closed value-layout production. A
merge receives an explicit layout policy; these profiles require it:

```text
mergeScopedModules(modules, layoutPolicy = Required):
    require unique defining assembly identities
    definitions = empty scoped definition map
    layouts = empty exact closed-key map
    for each module in the selected assembly order:
        require a valueLayouts table when policy is Required
        add each scoped definition using the existing duplicate-definition checks
        for each (closedKey, layout) in this module's table:
            if closedKey is absent: add its immutable layout
            else: require structural equality of the complete layout record
    return one module with merged definitions and the complete layouts map
```

Equality includes field identity/order, scalar/aggregate shape, sizes, alignment,
offsets and the other recorded layout facts. Do not choose whichever duplicate
appears first when facts differ; do not treat a missing later table as empty.
Equivalent duplicates add no second identity. Keep the selected-owned closed
MethodSpec/body discovery rules in the producer; a post-import union cannot
discover a layout that no defining producer emitted. The expected finite E06
and E07 table sizes and six rejection definitions are in
[validation §12](full-stack-validation-round3.md#12-fresh-e04e07-publications-on-the-composed-compiler).

Relocate only declared import specifiers in retained helpers and bindings.
Reverse that path transformation and compare the resulting bytes with the
original source; any algorithm delta needs its own review and affected tests.
Enumerate the complete module graph from the actual emitted entrypoints and
reject old compiler/provider roots, including transitively imported text or
casing providers. Pin the implementation closure only after this check. A fresh
native producer must reproduce the wire records and PE identities for the new
closure; recomputing an outer content hash cannot admit stale implementation
identities. Keep this whole-closure fingerprint separate from the effective cache
key that is embedded in a caller PE, as required by §13.10.

Acceptance executes native, ordinary/optimized Node and ordinary/optimized
Chromium with complete observations and per-request resource checks. Repeat the
affected parsed/physical/protocol controls and independently review the new
publication. Distinguish independently repeated execution from an audit of
retained mutation records. These steps are now actually complete for the four
specified profiles; no new wire version or product authorization follows.
