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

The temporary read-plan extractor currently accepts Int32 and nullable-string property
shapes in ten DTO roots and rejects other property kinds explicitly. This is a
bounded experiment with a closed target model, not a fallback to object/any and
not an admission rule limiting the full wire profile.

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
Supply invalidates prior checkpoints. TrySkip saves a checkpoint, advances from a
property name to its value when required, and consumes nested tokens until the
matching depth closes. NeedMoreData restores the checkpoint. A final grammar
error retains the same consumed/current-token state as the selected Runtime.
The official incomplete-container fixtures exposed a case where the final number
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

The local async lane uses actual Node HTTP and Fetch response streams. Browser
Fetch lifetime behavior and a production transport abstraction need their own
adapters/tests. Linux-only product scope does not merge browser and Node host
capabilities.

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

## 9. Costs, validation and remaining research

For p recognized properties, early-object state is O(p) seen flags plus the reader
buffer. Buffered construction additionally stores constructor slots and deferred
property occurrences. Streaming removes consumed input bytes but can retain O(d)
converted deferred values until construction; full-input replay retains its input
lease. Managed object/struct/string identity and callback costs remain semantic
requirements. Specialization may remove proven redundant copies/checks only when
observable constructor, callback and failure order is preserved.

This checkpoint settles the selected scalar object construction, reader and async
transport mechanisms. It does not close nested/list/dictionary/polymorphic/custom
converter materialization, reference handling, all number/date codecs, complete
writer encoder/number/continuation modes, or all HTTP body modes. The selected
synchronous Metadata writer/getter/callback/default-escaping route now has actual
generated evidence, including nested objects and arrays. The remaining branches are
active foundational research, not platform exclusions. JS-JSON-READER,
JS-JSON-WRITER and JS-WIRE-MATERIALIZATION separate their algorithms;
JS-WIRE-CODECS integrates generated codecs and closure. The original Code First,
shared-business, ASP.NET and Native AOT evidence remains separate and is not
recounted as a new round-two pass.
