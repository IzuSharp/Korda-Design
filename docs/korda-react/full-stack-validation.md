# Full Stack and toolchain validation

Direction: Korda-React-01. Status: bounded research experiments; not product
implementation or overall research acceptance. Date: 2026-11-29.

## Environment and evidence scope

Linux x64, Debian 13; official checksum-verified .NET SDK 11.0.100, runtime and
ASP.NET 11.0.0; C# 15; Node 24.22.3; npm 11.19.1. Tooling pins: Vite 8.4.0,
@vitejs/plugin-react 6.3.0, React/React DOM 19.3.1, @jridgewell/trace-mapping 0.3.31.
The Kiota 1.39.0 Linux x64 release archive matched its published SHA256
`1b8fd9de072113772788328bff9f60a2b4a736e799b88dcda6f0b52fc9c5f07a`.

The system Chromium launcher had no browser binary, and Playwright's normal CDN
returned 403. A separate npm browser distribution, @sparticuz/chromium 158.0.0,
provided an executable that reported Chromium 158.0.8127.0. Real browser tests used
that exact build with its normal web security, not the package's optional
disable-web-security flags. This is one Linux browser-test build; no Windows,
macOS, mobile or all-browser compatibility is claimed.

All sources, generated files, logs, binaries and probes lived outside the document
repositories. Only conclusions, fixtures, environment and reproduction rules are
retained here. .NET CLI telemetry was explicitly disabled for these executions.

## FS-E01: one C# serialization contract and generated JS codec

An ordinary net11.0 project shared this DTO with a minimal ASP.NET server:

| Field | C# type | Fixture | Wire encoding |
| --- | --- | --- | --- |
| id | long | 9223372036854775807 | Decimal string, not JSON number |
| total | decimal | 792281625142643375935439503.35 | Decimal string preserving scale |
| due | DateOnly | 2026-12-31 | ISO calendar string |
| created | DateTimeOffset | 2026-11-29T08:55:33.1234567+08:00 | Preserve offset and seven fractional digits |
| correlation | Guid | 12345678-1234-5678-1234-567812345678 | Canonical string |
| status | enum | Sent | Declared string name |
| customer | required string | Native weave plus U+1F9F5 | JSON Unicode string |
| note | string? | null | Explicit null; omission defaults to null |
| tags | string[] | C#, React | JSON array |
| attachment | byte[] | 0,127,128,255 | Base64 AH+A/w== |

The fixture enabled source-generated `JsonSerializerContext`, camelCase names,
required-constructor/nullability checks, and disabled reflection fallback.
Int64 and decimal converters require string tokens. Decimal validation rejects
scale above 28 or a coefficient larger than 96 bits before calling .NET parsing;
it does not silently round an excessive wire value.

The exporter enumerated the source-generated `JsonTypeInfo.Properties` and emitted
ten descriptors: wire name, kind, requiredness and nullability. A small generation
prototype converted these descriptors to ten direct property decoder/encoder
assignments plus a Fetch client. The generated client was 2,349 bytes before
bundling, excluding codec helpers. JSON schema export used an explicit
`TransformSchemaNode` for custom numeric codecs, because a custom converter alone
does not supply an adequate general schema.

**Results:** CLR roundtrip and three rejection cases passed. The generated JS
codec passed 20 assertions: exact int64/decimal/date-time/binary results, complete
encode roundtrip, omission/default behavior, unknown-field omission, and twelve
invalid inputs including number-token loss, int64/decimal range, excessive scale,
required/null mismatch, enum, date, array and base64 errors. A control demonstrated
that `JSON.parse` of an unquoted int64 maximum cannot roundtrip through JS Number.

**Limits:** this is a ten-kind codec prototype and source-generated metadata
bridge, not the complete future contract compiler. Date parser probes cover the
listed fixtures, not every .NET format or timezone. Decimal arithmetic and full
bit/negative-zero behavior belong to the runtime semantics contract. The codec
generation mechanism is actual execution; the proposed general Roslyn wire-model
frontend still needs product implementation.

## FS-E02: managed and Native AOT HTTP differential

The same server source used official minimal endpoint generation and the same
serialization context. It exposed an invoice GET, typed echo POST, structured 404,
cancellable delayed response, NDJSON stream and local-only test counters. The JS
client was run independently against a managed process and an actual Linux native
executable.

**Results:** each mode passed 31 assertions. In addition to FS-E01, the runs verified
typed GET and POST roundtrip, numeric-token rejection with HTTP 400, stable 404
error fields, pre-aborted request rejection, transport abort observed by the
server, first stream item before completion, and server stream cleanup after early
consumer abort. These are finite local functional tests, not a throughput or
remote cancellation timing guarantee.

The native build used:

```bash
DOTNET_CLI_TELEMETRY_OPTOUT=1 DOTNET_CLI_USE_MSBUILD_SERVER=0 \
dotnet publish Server.csproj -c Release -r linux-x64 \
  -p:PublishAot=true -p:CppCompilerAndLinker=gcc --disable-build-servers
```

The native executable was 10,734,224 bytes, SHA256
`d9375a675a5842039c1fd73a3152b7e1332d771a0aa38ed1d3771786d8007844`.
This is a probe server size, not a framework overhead measurement. No .NET runtime
or WebAssembly was loaded in the JavaScript client.

Two real integration issues were resolved: the SDK's MSBuild server connection
timed out, so builds disabled build servers; a Task-returning `HttpContext` stream
lambda selected a RequestDelegate overload that failed interceptor signature
checking (CS9144), so the probe used an explicitly result-returning endpoint. This
does not justify disabling endpoint checks or claiming the ambiguous form works.

## FS-E03: mature client generator comparison

Kiota 1.39.0 generated a TypeScript client from the fixture's OpenAPI 3.1 document.
Generation completed, but the tool explicitly reported the TypeScript target as
Preview. It retained the custom numeric fields as strings while warning that their
custom format names were ignored. Its model made even required fields optional and
nullable. Source inspection independently found int64/decimal -> Number mapping
for ordinary numeric schemas. These are concrete adaptation requirements, not a
reason to discard mature URI/model/writer techniques.

NSwag source and relevant Fetch/AbortSignal tests were inspected; its complete
upstream suite was not executed. Korda uses a canonical wire contract and its own
exact codecs, with optional adapters for existing OpenAPI descriptions.

## FS-E04: source-map composition, bundling and React development

The compiler-backend research supplied an actually printed Babel AST fixture
`model.mjs`/map with original locations in `Model.cs`. That fixture is a manually
constructed semantic-lowered AST, not a claim that a complete C# application was
compiled. The Vite adapter supplied both code and the input map to the normal
pipeline. A native JS React reference application imported it.

**Production build:** Vite 8.4.0 created two JS chunks and one CSS asset. The final
maps retained 17 C# mappings, including the intentional throw at Model.cs:4:40.
A lazy import remained separate, and an unused sentinel export disappeared from
executable JS. The main JS was 221.42 kB, gzip 69.38 kB in the tool's rounded report;
the build reported 345 ms in this single run. React itself is included. This is a
functional build observation, not a Korda size or compilation-speed commitment.

**Real browser:** development and production preview both rendered, handled state
updates, loaded the dynamic chunk and applied CSS. With state equal to 2, changing
the component label triggered Fast Refresh and retained state 2. Chromium's
Debugger protocol hit the generated throw breakpoint at zero-based line 4; the
separately verified map relates it to the C# source location. The expected mapped
error was observed. Production preview had no unexpected page errors.

## Reproduction definition

Recreate temporary projects outside both repositories. Pin the versions and source
commits in [full-stack-sources.md](full-stack-sources.md). Share the DTO above
between a source-generated JSON export console and `Microsoft.NET.Sdk.Web` server.
Use the exact fixture values, explicit string numeric converters, generated
property metadata and codec rules above. Run the positive/negative assertions,
then start each server and its client test in the same local process environment.
Terminate each test server after completion. Generate the OpenAPI description from
the same wire schema and compare Kiota output without treating its annotations as
validation. For tooling, pass the backend's code+map through a Vite `load` result,
build with ES2020/maps/manifest, trace the final mappings, and repeat the browser
state-update/dynamic-import/refresh/breakpoint sequence.

The test fixtures and rules are retained as design inputs; raw prototype projects
are intentionally not deliverables. Future tasks must turn these into maintained,
automated conformance fixtures in the product repository under separate authority.
