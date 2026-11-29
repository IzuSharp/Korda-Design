# Code First contracts and shared C# logic

Status: proposed implementation contract, version 0.1.0. Direction Korda-React-01.
This document owns **JS-C10 (Code First)** and **JS-C11 (shared logic)**.
The implementation has not been authorized. Source-backed mechanisms and executed
probes are in [full-stack-sources.md](full-stack-sources.md) and
[full-stack-validation.md](full-stack-validation.md).

## 1. Boundaries and the selected route

One C# contract describes request/response types and service operations. A semantic
extractor produces a versioned wire model. Separate generators produce typed C#
clients, exact JS codecs and optional .NET server adapters. Business logic sharing
is a different pipeline: the same ordinary C# source is compiled for .NET and the
JavaScript target, with transitive platform checking.

The compiler core has no dependency on ASP.NET, a database, EF Core, React,
OpenAPI, a transport or a contract attribute library. JS-C10 consumes the frontend's
bound symbols through a public adapter; it does not add HTTP concepts to core IR.
JS-C11 is a generic platform/dependency policy, also useful without HTTP.

Selected mature components are official System.Text.Json source generation on
.NET, optional ASP.NET minimal endpoint generation, standard Fetch on JS and normal
HTTP streaming. FS-S01–06 establish the serializer/endpoint model. Kiota's staged
model and NSwag's transport generation inform adapters, but their default numeric
and requiredness mappings are not the wire authority (FS-S07–09, FS-E03).

DTO materialization uses a typed construction plan and a pull JSON reader. It
preserves ordinary managed constructors, accessors, callbacks, identity and the
selected serializer's failure timing. FS-S12–14 and FS-E08/09 establish why a
whole-object JSON.parse conversion is insufficient. The default Code First mode
buffers bytes, then performs synchronous full-input materialization on both
targets; buffering does not eagerly validate or materialize the document.

There is no implicit remote execution of arbitrary shared methods. Calling an
ordinary shared rule remains local. Calling a generated service client performs
the explicitly declared operation. A database implementation stays on the server.

## 2. Public authoring contract

The following names are the proposed JS-C10 API, not already released packages.
Attributes are ordinary metadata; clients and server adapters are generated.

```csharp
[HttpContract("/invoices")]
public interface IInvoices
{
    [Get("/{id}")]
    Task<InvoiceDto> GetAsync(
        [Path] long id, CancellationToken cancellation = default);

    [Post("")]
    Task<InvoiceDto> CreateAsync(
        [Body] CreateInvoice request, CancellationToken cancellation = default);

    [Get("/changes")]
    IAsyncEnumerable<InvoiceDto> Changes(
        CancellationToken cancellation = default);
}

[WireContract]
public sealed record InvoiceDto
{
    public required long Id { get; init; }
    public required decimal Total { get; init; }
    public required DateOnly Due { get; init; }
    public required DateTimeOffset Created { get; init; }
    public required string Customer { get; init; }
    public string? Note { get; init; }
}
```

The generated `InvoiceApiClient : IInvoices` takes an `IHttpTransport`; applications
use `new InvoiceApiClient(new FetchTransport("/api"))` on the JS target or an
HttpClient transport on .NET. Transport configuration supplies credentials,
headers and a trusted base URL. Contract DTOs do not carry service credentials.

ASP.NET integration generates an explicit `MapInvoiceApi` extension accepting a
typed `IInvoices` implementation. It uses normal endpoint metadata and the chosen
serializer context. Authentication, authorization, validation and middleware
remain normal server responsibilities; generating a client grants no authority.
Minimal APIs, controllers or another .NET server may instead consume the same wire
manifest through their adapter. No reflection scan of every loaded assembly is
required.

A callback property in a DTO, an arbitrary Stream inside JSON, an unbound type
parameter, ref return or unsupported custom converter is a contract diagnostic.
These are wire-schema restrictions, not bans on internal C# language constructs.
Binary bodies and streaming are explicit operation modes below.

## 3. Canonical wire model

The following record shapes define the serialization boundary. They contain owned,
immutable IDs and values, never Roslyn, JsonTypeInfo or OpenAPI object instances.

```csharp
public sealed record WireContractBundle(
    string SchemaVersion, string ContractId, string ContentHash,
    ImmutableArray<WireType> Types,
    ImmutableArray<WireOperation> Operations,
    ImmutableArray<CodecRequirement> Codecs,
    ImmutableArray<ConstructionPlan> Construction,
    ImmutableArray<ContractOrigin> Origins);

public sealed record WireProperty(
    string ClrMemberId, string JsonName, WireTypeId Type,
    bool RequiredOnRead, bool RequiredOnWrite,
    WireNullPolicy NullPolicy, WireDefault ReadDefault,
    WireIgnoreCondition WriteIgnore, string? CodecId);

public sealed record ConstructionPlan(
    WireTypeId TargetType, ManagedTypeKey ManagedType,
    SerializerBehaviorVersion Behavior, MaterializationMode Mode,
    ConstructionStrategy Strategy, SymbolReference? Creator,
    ImmutableArray<ConstructorSlot> Arguments,
    ImmutableArray<CreationInitializer> CreationInitializers,
    ImmutableArray<MemberReadPlan> Members,
    SerializerCallbacks Callbacks, AssignmentSchedule Schedule,
    SerializerExceptionPolicy Exceptions);

public sealed record WireOperation(
    string OperationId, string HttpMethod, RouteTemplate Route,
    ImmutableArray<WireParameter> Parameters,
    WireBody? RequestBody, ImmutableArray<WireResponseDescriptor> Responses,
    StreamingMode Streaming, ImmutableArray<ContractOrigin> Origins);
```

`WireType` is a closed union: scalar, enum, object, tagged union, list, map,
nullable and named reference. A constructed generic DTO receives a canonical
identity derived from its definition plus constructed arguments. Recursive types
intern their ID before member traversal. Object references in JSON require an
explicit reference-preservation codec; an ordinary recursive schema does not
authorize cyclic runtime object graphs.

An operation parameter records its source (path/query/header/body), wire name,
type, requiredness, format, explode/style rule and declaration order. Cancellation
is transport metadata and never a JSON parameter. Route tokens must resolve to
exactly one path parameter; duplicate HTTP method/path pairs, conflicting wire
names and multiple ordinary JSON bodies are errors.

Canonical hashes include schema/codec versions, member names, shape, null and
presence rules, serializer policies, operation encoding and constructed generic
arguments. Declaration locations are stored separately and do not perturb
semantic hashes. This follows the independently inspected incremental
System.Text.Json pattern (FS-S04, FS-S06).

Construction choices also enter the hash: selected creator/accessor identities,
effective defaults, source-generated creation-initializer order, callbacks,
duplicate/required-check schedules and full-input versus continuation mode.
`SymbolReference` is the canonical cross-module identity owned by JS-C03.
ManagedTypeKey records that identity plus constructed type arguments; it is
distinct from a JSON shape. The codec builder resolves these references into its
module's MethodReference/TypeId. Module-local method/type indices are never
persisted as globally meaningful wire IDs.

ConstructorSlot records parameter/member identity, argument ordinal, type,
effective default, conditional requiredness, codec and whether it is a synthetic
member initializer. MemberReadPlan records name/case lookup, converter, constructor
association or exact field/accessor target, null/ignore rules and a missing action.
`LeaveConstructedMemberUnchanged` and `UseConstructorParameterDefault` are distinct.
CreationInitializer records the actual generated initializer order and input slot.
Callbacks are exact managed symbol references, not JS property-name conventions.
The plan's schedule fixes duplicate/required checks and serializer EH behavior;
it is not an unordered collection of field assignments.

Creator is mandatory for a creation strategy and absent only for an explicit
populate/registered-adapter strategy that supplies its target another way.
SerializerBehaviorVersion includes the Runtime/source-generator policy and
source-generation mode. The initial context selects Metadata mode for its read
and write entrypoints. A generated SerializeHandler fast path is a different
recorded choice, requiring verified getter/callback/error equivalence before use.

## 4. Extraction and serializer agreement

The standard Code First template has a normal Contracts project referenced by
Client and optional Server projects. Contracts contains DTO/service declarations
and shared rules, not consumers of the client that has yet to be generated.
This gives generation a real acyclic build boundary:

1. Build the Contracts project with its ordinary source generators. Freeze the
   resulting reference assembly, generated semantic/source manifest and hashes.
   A generator-created DTO is now a real referenced type, not an assumed sibling
   generator output in an unfinished compilation.
2. Resolve attributed roots by exact assembly-qualified symbol identity. Traverse
   only reachable operation and DTO types; intern recursive references.
3. Read supported System.Text.Json attributes and configured naming/ignore/enum
   policies. Resolve constructor/member assignments and distinguish C# required
   initialization from JSON read/write requirements. Freeze the effective creator,
   synthetic initializer slots, ordinary init accessors, callbacks and missing
   actions from the selected source-generation policy, including SetsRequiredMembers.
4. Produce a closed `WireContractBundle`; report every unrecognized converter,
   policy or member shape with its originating member and dependency path.
5. Before the consumer's final compilation, write its client/server sources and
   JsonSerializerContext declaration as generated Compile inputs. JS-WIRE-CODECS
   owns the shared context writer; JS-SERVER consumes its output and generates
   endpoint/options registration, not a second serializer-policy implementation.
   The managed codec plan is generated from the same frozen model. Re-freeze input hashes after
   this stage; generation is not a side effect inside an emitter pass.
6. Run the consumer's ordinary final C# compilation and official STJ generator.
   STJ sees both the initial context declaration and referenced DTO metadata.
   Do not expect it to see another generator's new regular output in the same
   driver pass. Final compilation retains all normal Roslyn diagnostics.
7. In conformance tests, enumerate the official generated JsonTypeInfo and compare
   effective member names, requiredness, polymorphism and converters with the model.

There is no fixed-point generator loop. A contract project that depends on its
own not-yet-generated client is rejected as a generation cycle. A future
single-project convenience must implement this same explicit contract-unit and
final-consumer separation; it cannot silently rerun opaque generators until names
bind. Source generator assemblies and inputs are pinned per stage.

JsonTypeInfo is a verification oracle and optional import path; the ordinary
client build does not start the server to discover a contract. ASP.NET's optional
build-time OpenAPI generation can invoke application startup (FS-S03), so it is
not the canonical contract extractor.

Arbitrary user converters need an explicit registered `CodecRequirement` with a
.NET implementation, JS implementation, wire schema, version and shared fixture
corpus. An unconstrained JSON schema is not evidence of a safe typed conversion.
Adapters may add supported policy implementations through a versioned registry;
unknown ones fail with KJSWIRE0002 instead of falling back to object/dynamic.

## 5. Wire values and their exact meaning

These are deliberate protocol choices, distinct from JS native ABI conversions.

| C# value | Default wire contract | JS representation / relevant limit |
| --- | --- | --- |
| bool | JSON boolean | Native Boolean |
| string | JSON string | JS-C05 managed string: fresh nonempty identity per decode, canonical String.Empty for empty, no implicit interning; text/escaping preserved |
| byte/sbyte/short/ushort/int/uint | JSON integer within declared bounds | Number after integral/range validation |
| long/ulong, Int128/UInt128, BigInteger | Base-10 string with explicit signedness/width | BigInt plus declared-width check; no intermediate Number |
| float/double | Finite JSON number by default, including a preserved -0 token | Number; typed writer uses Object.is(value, -0); named NaN/infinities require an explicit codec version |
| decimal | `decimal-text-v1`: decimal string, scale <= 28 and coefficient <= 96 bits | Decimal runtime value; exact numeric value and scale, zero sign normalized by protocol |
| decimal requiring GetBits identity | Explicit `decimal-bits-v1`: four unsigned 32-bit words in documented .NET GetBits order | Validate reserved bits, scale and sign; no host-endian byte inference |
| DateOnly / TimeOnly | ISO calendar / seven-digit fractional clock string | Calendar/time value, not automatic JS Date |
| DateTimeOffset | Offset-preserving roundtrip string, seven fractional digits | Ticks/offset representation; JS Date conversion is explicitly lossy |
| DateTime | `datetime-v1` object with decimal-string ticks and Utc/Local/Unspecified kind | Preserve public value/kind; local-zone conversion follows the declared target timezone policy |
| TimeSpan | Decimal-string signed ticks | Int64 ticks; no millisecond truncation |
| Guid | Canonical D-form string | Validated Guid value; case normalized by codec |
| enum / flags | Declared string names; flags arrays or numeric policy only when selected | Unknown values rejected or explicitly represented by the versioned policy |
| byte[] | Base64 for JSON; binary body for large payloads | Uint8Array with explicit copy/ownership rule |
| T[] / List<T> | JSON array | Generated element codec; null element policy retained |
| Dictionary<string,T> | JSON object under a documented key policy | Own-property map; dangerous-looking names remain data, never prototype mutations |
| Nullable<T> / nullable reference | JSON null where permitted | Null is distinct from absence |
| Patch<T> | Omitted, null, or value, as the member schema permits | Three explicit states; not inferred from T? alone |

The generated JsonWireWriter emits trusted typed numeric tokens. For float/double
it writes `-0` when Object.is identifies negative zero; it cannot stringify the
whole object with ordinary JSON.stringify, which normalizes that token to zero.
It rejects non-finite values unless the selected codec explicitly permits them.
FS-E06 tests CLR -> JS -> CLR roundtrips including exact zero/subnormal bits.

The decimal text protocol does not claim raw negative-zero bit identity. Full
runtime decimal bit semantics remain JS-C05; callers requiring bit identity select
the explicit bits codec. The local FS-E01 probe covered text values/scale and
bounds, not the bits codec or every date/zone case.

A missing property follows its construction plan: preserve the constructed member
or supply the creator's effective default, with required checks at their selected
phase. Do not overwrite a missing member with default(T). JSON null must pass its
independent null policy. Output omission follows
`WriteIgnore` and cannot be inferred from truthiness: zero, false and empty string
are values. Extension-data maps preserve own keys with safe data-property writes;
never deserialize through unchecked Object.assign into a prototype-bearing target.

## 6. Generated codecs and client control flow

A CodecPlan combines the frozen wire shape, ConstructionPlan, ordered read/write
steps, conversion predicates, omission and reference/cycle policies. It is consumed
by build-time generation. The managed DTO path produces a JS-C03 BoundModule with
ordinary typed Call/NewObject/field/location operations, exact MethodReference
targets and structured regions. Normal semantic passes, linking, JS AST and the
printer then emit direct JavaScript. There is no second codec EH implementation,
runtime schema interpreter or required reflection serializer in the application.

The generated module retains constructor/accessor/callback/type-initializer
dependencies. It constructs the actual managed class/record/struct representation,
including normal value copies and runtime type behavior. A JSON shape does not
make a DTO an erased JsObject Props facade. A transparent representation can be
optimized only under the same observable-identity/type/accessor proof as ordinary
C# code. Serialization similarly invokes selected getters in serializer order.

### 6.1 Pull reader and materialization modes

The selected reader ports the pinned Runtime Utf8JsonReader scalar/token/state
algorithms into small ordinary-JS helpers over Uint8Array. Preserve MIT provenance
and replace vector/intrinsic paths with equivalent scalar loops. Reuse the tested
JS-TEXT UTF-8/scalar support where its error policy matches. The cursor exposes
Read, TokenKind, byte span/location, GetString/GetNumber, Save/Restore, SkipValue
and FinishDocument. Save includes container/depth/token/line state, not just a
character offset. Helpers have a no-managed-reentry ABI and return typed reader
failures; managed code raises them at the required semantic point.

A token records kind, lexeme start/end, payload start/end, bytes consumed, depth
and escaped state separately. A property-name read also consumes its colon; the
payload end is not the consumed offset. Marks retain buffer identity and reader
options as well as position, token, container, line/byte-column and comma state.
String-input overloads perform the selected strict UTF-16-to-UTF-8 conversion
before byte reading. A replacement-mode TextEncoder is not that conversion;
eager fatal decoding of an entire byte body would instead move later errors early.

Read and typed value conversion are distinct. For example, invalid escaped
surrogates or UTF-8 can fail at GetString after a String token was read. Number
and literal delimiter failures have different timing. UTF-8 byte offsets cannot
be replaced with a JS string's UTF-16 offsets. Comments, trailing commas,
multiple-root input, depth and size policy are explicit serializer options.

Do not parse/deduplicate the whole object or prevalidate the whole document.
Nested DTOs consume tokens at their actual conversion point; pre-scanning every
nested value into a generic object would move constructor/error effects. Only a
selected buffered-creator first pass deliberately skips a deferred value.
The Microsoft jsonc-parser adapter used in FS-E08/09 is bounded research tooling;
its recovery, token/error timing and string policy are not the production contract.

Default `BufferedSynchronous` means fully buffering a size-bounded ordinary body,
then calling synchronous span/string deserialization on .NET and the equivalent
JS cursor/materializer. Both DeserializeAsync(Stream) and synchronous
Deserialize(Stream) use the different continuation schedule in the inspected
Runtime. They cannot replace the default mode while claiming identical effects.
NDJSON applies the default mode to each complete bounded frame; binary transport
keeps its separate streaming ownership.

`StreamingContinuation` is an explicit alternative plan: it converts and caches
remaining member values before construction, then assigns them after creation.
Advertising it requires its own chunked/cancellation/failure-timing tests. The
current JS continuation probe models scheduling over buffered input; it does not
establish a complete streaming materializer.

### 6.2 Construction, assignment and serializer exceptions

ReadState contains the pull cursor, current member/path/occurrence, seen/required
bits, constructor slots, deferred ordered cursor checkpoints or converted values,
partial managed instance and serializer EH phase. Its property history is an
occurrence sequence, not a final-value dictionary.

The pinned source-generated profile has two common schedules:

```text
EarlyObject:
  require StartObject; invoke selected managed constructor/factory
  invoke OnDeserializing
  for each property occurrence in input order:
    resolve member and convert at the current cursor, recursively when needed
    invoke selected managed accessor or write the selected field
    mark read / check duplicates at the selected ordinary-object phase
  invoke OnDeserialized; check missing required members; return instance

BufferedFactory, BufferedSynchronous:
  initialize constructor slots with effective defaults
  for each property occurrence:
    resolve member and mark read / check duplicates
    convert constructor or synthetic-initializer arguments now
    otherwise retain its cursor checkpoint and SkipValue
  check required members and configured constructor parameters
  invoke selected constructor; apply creation initializers in generated order
  invoke OnDeserializing
  replay deferred occurrences in input order: restore cursor, convert, write
  invoke OnDeserialized; restore the object's final cursor; return instance
```

Unknown/ignored/populated/reference/polymorphic members follow an explicit selected
plan branch. The above common cases do not authorize a plain-object fallback for
an unimplemented branch. Trusted serializer access uses the exact generated
UnsafeAccessor/creation-initializer plan; it does not permit arbitrary ordinary
C# code to assign init properties after construction.

FS-E08 observes that optional init accessors execute after construction in input
order, including duplicates; missing values preserve initializers. Required
members can instead become synthetic creator arguments and execute once in the
source-generated initializer order before OnDeserializing. Duplicate rejection
and missing-required checks also occur at different phases in the two strategies.
Their observable effects must remain in the implementation, even on invalid input.

The entire root read has the serializer-owned ReadCore managed catch/rethrow:

```text
try:
  result = managed Materialize(cursor, plan)
  cursor.FinishDocument()  // after root callbacks/required checks
  return result
catch managed Exception e:
  decorate/wrap only the selected reader/JSON categories with path information
  rethrow according to the pinned serializer policy
```

This is an ordinary JS-C03 EH region lowered by JS-EXCEPTIONS. In the actual
oracle a direct user throw searches an outer filter before its finally; under
ReadCore the inner catch is selected first, so that finally runs before rethrow
reaches the outer filter. Unrelated user exceptions keep their identity. A
foreign JS import boundary with coincidentally similar ordering is not an
implementation of this managed serializer contract.

Decoded nonempty strings obtain fresh managed identities through JS-TEXT; empty
strings use canonical String.Empty, null stays null, and absent fields keep their
constructed references. No content-based automatic interning occurs. Encoding
extracts text through that representation's defined access, not guessed raw fields.

Metadata-mode encoding uses the selected WriteCore managed scope as well:
ordinary getter/OnSerializing/OnSerialized calls, pending-disposable cleanup on
failure, selected path enrichment and rethrow. The inspected source confirms
this route; FS-E08's four EH observations cover reading, not writer callbacks.
Generated writer getter/callback/cleanup traces remain mandatory product tests.
An optimized writer entry cannot bypass these effects merely to match a faster
unvalidated source-generation mode.

### 6.3 Generated client and transport boundary

The client generator emits a normal C# implementation of the declared interface.
For the JS target, its source is compiled by the ordinary frontend; codec calls
resolve to the generated managed module, with no accidental foreign-call barrier.
Native Fetch and explicit host primitives alone use JS-C06. For .NET, generated
clients use official source-generated serializer metadata. Both variants consume
the same frozen wire manifest. The local probe generated direct JS as a bounded
mechanism test; it was not a full product C# client generator.

A generated codec facade is ordinary C# with an official-context .NET body. Its
JS-C14 implementation mapping names the exact assembly/member signature,
serializer/profile hash and generated JS-C03 module/artifact identity. The JS
resolver selects exactly one compatible managed body after signature binding and
before reachability/host closure or semantic lowering. The .NET fallback body
does not become a JS dependency. Missing, stale or competing implementations are
build errors. Preserve declaration and generated-body origins and hashes. This
is managed implementation resolution, not ExternalSymbolContract or NativeCallPlan,
and creates no ForeignEntry/ForeignCall barrier.

```text
invoke operation
  validate arguments and build route/query/header components in declaration order
  acquire cancellation registration, rejecting an already-cancelled request
  encode body with the selected codec and content type
  await transport.SendAsync(request, token)
  choose response branch by declared status range and content type
  buffer a bounded ordinary body, then synchronously materialize under its plan
  decode success OR construct declared ApiException/typed problem result
  dispose response/registration in finally, including decode failure
```

Path segments are separately percent-encoded; slashes in a value do not become
route separators. Query lists and empty/null values follow declared style rules.
Never concatenate unescaped user input into the base URL. A request captures one
transport/configuration snapshot; retries require an explicit application policy
and cannot replay a non-repeatable body automatically.

`IHttpTransport.SendAsync(WireRequest, CancellationToken)` returns
`Task<HttpResponse>`. HttpResponse owns status, headers and a byte-stream body.
It is distinct from the build-time WireResponseDescriptor schema record.
FetchTransport adapts AbortSignal/Promise through JS-C06 and JS-C05, not by
changing all C# Task semantics. HttpClientTransport preserves response disposal
and can use ResponseHeadersRead for streaming.

Errors remain distinguishable: pre-request validation, local cancellation,
transport failure, unexpected status, declared API problem and codec/schema
failure. JS exceptions are normalized into the agreed C# exception representation.
A wire validation failure includes operation ID, property path and wire kind
without silently returning default(T). The internal decoder preserves the selected
JsonException/user-exception rules; the generated HTTP client separately wraps
JsonException in a CodecException with the original cause on both targets.
Other user constructor/accessor/callback exceptions propagate unchanged. No layer
dumps credentials or full response bodies.

## 7. Streaming, binary and extension transport

NDJSON response generation writes one encoded element and line delimiter at a
time. The client frames raw bytes on the newline delimiter, retaining incomplete
frames and split UTF-8 bytes across chunks without replacement decoding. Each
complete bounded frame goes to its own UTF-8 cursor and synchronous materializer;
string conversion errors retain their proper phase. This is not whole-stream
buffering. Initial configurable limits are 16 MiB for an ordinary JSON body,
1 MiB per NDJSON frame and depth 64, recorded in the contract/options; endpoints
may select explicit compatible alternatives. Early enumeration disposal cancels
the Fetch reader and request; producer cleanup must occur. FS-E02 exercised first-item delivery and
early server cleanup in managed and Native AOT modes.

Multipart and binary operations have dedicated body descriptors: field name,
filename policy, content type, ownership and stream length if known. Backpressure,
partial reads, abort and disposal are integration gates. Large binary payloads do
not silently pass through the JSON/base64 path.

WebSocket and SSE are independent, optional transport adapters over the same
versioned codec model. They need connection lifecycle/reconnect/event-ID contracts;
ordinary HTTP generation does not pretend those semantics are equivalent.
These are extension tasks within JS-CLIENT's transport registry; basic Fetch and
NDJSON acceptance cannot mark them validated. Browser-specific host capabilities
remain explicit in JS-C09.

## 8. Shared-source policy and closure analysis

A normal project may compile the same `Shared/*.cs` inputs under net11.0 and a
separate JavaScript profile. There is no invented .NET target framework. MSBuild
supplies explicit source/reference/generator inputs to the JS compiler (JS-C12).
Backend-specific implementations use separate project items or a declared
capability adapter, not undetected runtime fallback.

The platform manifest assigns symbols/packages capabilities such as Portable,
Browser, Node, ServerOnly, NativeProcess, NativeLibrary and ThreadSharedMemory.
These labels are owned metadata on exact symbols. Namespace string heuristics are
not the authority. The browser profile declares which capabilities it can satisfy.

Starting from client entrypoints, JS exports, callbacks, serializer roots and
retained metadata, compute the reachable closure:

```text
queue := explicit roots with an origin/reason edge
while queue not empty:
    pop canonical symbol and constructed type context
    if already processed with these requirements: continue
    reject forbidden required capability with shortest dependency trace
    collect body calls, fields, constructors, accessors, delegate targets,
        dispatch candidates, generic dictionaries, type initialization,
        retained reflection, generated codec and external binding requirements
    enqueue dependencies with their reason and required capability
freeze admitted module and source-exposure set before emit
```

Run generators before closure analysis. A source generator cannot hide a
ServerOnly call by producing it after validation. Virtual/interface roots use the
linker's conservative candidate set. Unknown dynamic/reflection targets require
a declared retention/capability set; never assume they are portable. Importing a
binding's declaration alone is not executing every package function, but a
required side-effect import participates in closure.

A passed graph check is a build compatibility guarantee, not a sandbox against
malicious code running on the build machine. Server secrets are not frontend
configuration. Server-only bodies, string literals, source content and resource
files must not reach executable JS, declarations, maps or assets.

Source exposure needs its own filter: DCE of an unused server member does not
remove that member from a whole-file sourcesContent string. Default production
maps omit embedded sources. Development maps embed only explicitly admitted
client/shared files; mixed files with protected server content omit sourcesContent
unless a line-preserving redaction plan has itself passed exposure tests. Paths
are repository-relative and do not reveal private build directories.

## 9. Compatibility, diagnostics and acceptance

Contract comparison evaluates requests and responses in opposite directions:
a server requiring a new request field breaks old clients; adding an optional
request field does not. A server omitting a previously required response field
breaks consumers. Narrowing accepted enum/input values, changing decimal codecs,
renaming wire members or reinterpreting null requires a declared compatibility
change. Version the wire schema independently from compiler ABI and npm packages.

| Diagnostic | Required condition and evidence |
| --- | --- |
| KJSWIRE0001 | Invalid/ambiguous route, operation ID or body declaration |
| KJSWIRE0002 | Unmapped serializer policy or custom converter; include member path |
| KJSWIRE0003 | Nonrepresentable wire type or open generic; no object fallback |
| KJSWIRE0004 | Conflicting serializer metadata and canonical wire model |
| KJSWIRE0005 | Wire contract compatibility break without declared version change |
| KJSSHARE0001 | Reachable forbidden platform capability with full dependency trace |
| KJSSHARE0002 | Unresolved dynamic/reflection capability closure |
| KJSSHARE0003 | Protected source/resource included in output exposure set |

These numeric families are allocated by [contracts.md](contracts.md).
Prototype diagnostic spellings are evidence only, not a different product registry.

Product acceptance separately requires: positive/negative generated client
compilation; managed and Native AOT server integration; exact wire corpus including
zero sign/bits policy; ordered DTO construction/init/duplicates/callbacks/string
identity, nested-token/error timing and serializer EH; request/error/cancel/stream/binary tests; shared C# source
differentials; generated-code and indirect server-only rejection; source/map/asset
leak scanning; contract-version compatibility tests. FS-E01–09 are bounded
research evidence, not substitutes for those maintained product suites.

Ownership is JS-WIRE-MODEL, JS-WIRE-CODECS, JS-CLIENT, JS-SERVER and JS-SHARED.
They can start against frozen manifests/interfaces independently. Acceptance
requires real serializer, runtime, interop and compiler integration according to
the Plan DAG; JS-INTEGRATION performs the final cross-module application check.
