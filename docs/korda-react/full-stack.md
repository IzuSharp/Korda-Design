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
    ImmutableArray<ContractOrigin> Origins);

public sealed record WireProperty(
    string ClrMemberId, string JsonName, WireTypeId Type,
    bool RequiredOnRead, bool RequiredOnWrite,
    WireNullPolicy NullPolicy, WireDefault ReadDefault,
    WireIgnoreCondition WriteIgnore, string? CodecId);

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
   initialization from JSON read/write requirements.
4. Produce a closed `WireContractBundle`; report every unrecognized converter,
   policy or member shape with its originating member and dependency path.
5. Before the consumer's final compilation, write its client/server sources and
   JsonSerializerContext declaration as generated Compile inputs. JS-WIRE-CODECS
   owns the shared context writer; JS-SERVER consumes its output and generates
   endpoint/options registration, not a second serializer-policy implementation.
   The JS codec
   plan is generated from the same frozen model. Re-freeze input hashes after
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
| bool, string | JSON boolean/string | Native values; UTF-16 strings and JSON escaping preserved |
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

A property absent from input may use a declared default only if `RequiredOnRead`
is false. JSON null must pass its independent null policy. Output omission follows
`WriteIgnore` and cannot be inferred from truthiness: zero, false and empty string
are values. Extension-data maps preserve own keys with safe data-property writes;
never deserialize through unchecked Object.assign into a prototype-bearing target.

## 6. Generated codecs and client control flow

A `CodecPlan` contains ordered field steps, type references, validation predicates,
defaults, omission rules and reference/cycle policy. It is interpreted only by
build-time generators. JS generation produces direct field reads/writes and
imports precisely required scalar helpers. The default runtime does not load a
general reflection serializer or the entire schema graph.

The client generator emits a normal C# implementation of the declared interface.
For the JS target, its source is compiled by the ordinary frontend; generated
native-codec references are typed external calls in JS-C06. For .NET, generated
clients use official source-generated serializer metadata. Both variants consume
the same frozen wire manifest. The local probe generated direct JS as a bounded
mechanism test; it was not a full product C# client generator.

```text
invoke operation
  validate arguments and build route/query/header components in declaration order
  acquire cancellation registration, rejecting an already-cancelled request
  encode body with the selected codec and content type
  await transport.SendAsync(request, token)
  choose response branch by declared status range and content type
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
A decode failure includes operation ID, property path and wire kind without
silently returning default(T). It does not dump credentials or full response bodies.

## 7. Streaming, binary and extension transport

NDJSON response generation writes one encoded element and line delimiter at a
time. The client uses a streaming UTF-8 decoder, retains incomplete code points
and line fragments across chunks, enforces configurable byte/item limits and
yields one element at a time. Early enumeration disposal cancels the Fetch reader
and request; producer cleanup must occur. FS-E02 exercised first-item delivery and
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
zero sign/bits policy; request/error/cancel/stream/binary tests; shared C# source
differentials; generated-code and indirect server-only rejection; source/map/asset
leak scanning; contract-version compatibility tests. FS-E01–05 are bounded
research evidence, not substitutes for those maintained product suites.

Ownership is JS-WIRE-MODEL, JS-WIRE-CODECS, JS-CLIENT, JS-SERVER and JS-SHARED.
They can start against frozen manifests/interfaces independently. Acceptance
requires real serializer, runtime, interop and compiler integration according to
the Plan DAG; JS-INTEGRATION performs the final cross-module application check.
