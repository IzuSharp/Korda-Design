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

## FS-E05: actual shared C# business logic and server-only closure

A separate temporary project consumed the verified Roslyn NuGet 5.12.0 source pin
`1324e1d34a0490454837a22370e75bbaeecffb87`. The same four-method C# source was
compiled to a CLR assembly for the oracle and adapted through a small typed IR to
JavaScript. Its business rule used checked Int64 money in minor units, Int32
quantity/loyalty, boolean decisions, conditional expressions, short-circuiting,
numeric widening, method calls and an explicit argument exception:

```csharp
public static int DiscountBasisPoints(int loyaltyYears, bool premium) =>
    premium ? (loyaltyYears >= 5 ? 1500 : 1000)
            : (loyaltyYears >= 5 ? 500 : 0);
public static long Gross(long unitCents, int quantity) => checked(unitCents * quantity);
public static long ApplyDiscount(long gross, int basisPoints) =>
    checked(gross - checked(gross * basisPoints) / 10000L);
public static long Quote(long unitCents, int quantity, int loyaltyYears, bool premium) =>
    unitCents < 0L || quantity < 0
        ? throw new ArgumentOutOfRangeException("unitCents or quantity")
        : ApplyDiscount(Gross(unitCents, quantity),
                        DiscountBasisPoints(loyaltyYears, premium));
```

**Results:** 42 typed IR nodes; **680 CLR-versus-Node cases passed**, comparing
exact decimal-string Int64 results or exception type. The corpus crossed eight
price boundaries, six quantities, five loyalty boundaries and both premium flags
(480 cases), then added 200 deterministic cases with Random seed 41983.
`Quote(10000, 2, 5, true)` returned 17000 on both targets. A price of
9007199254740993 remained exact in the undiscounted one-item case. Negative inputs
raised ArgumentOutOfRangeException; checked intermediate overflow remained an
OverflowException. Exception message/stack parity was not part of this oracle.

The adapter consumed bound operation kinds and retained origin/type/checked data.
It explicitly handled the conversions around a throw expression and exception
reference instead of silently dropping unrecognized nodes. Arithmetic reused the
separately tested research helper. The small final printer was a probe utility;
the product printer remains the independently validated mature AST adapter.
No loop, collection, custom awaiter or arbitrary exception constructor is claimed
by this four-method compiler prototype.

A second Roslyn-based experiment traversed canonical symbol dependencies from an
entry method. It followed calls, method groups, field initializers and generated
code. **Seven closure cases passed**: two portable/unreachable-server cases were
admitted; five direct, transitive-helper, callback-method-group, static-initializer
and source-generator-produced server calls were rejected. The generated case
actually ran an IIncrementalGenerator before analyzing the resulting compilation.
The transitive diagnostic retained `Roots.Entry -> Roots.Helper -> Server.Read`;
the generated case retained `Roots.Entry -> Generated.Value -> Server.Read`.

Two additional output checks confirmed that the server-only sentinel was absent
from the bounded pricing JS and from a research source-exposure map that admitted
only the shared pricing file. This verifies the proposed separate exposure-set
policy on a small fixture; it is not a full linker, asset or source-map leak audit.
Virtual dispatch, open reflection, package side effects and mixed-file redaction
remain explicit product acceptance cases in JS-SHARED and JS-MODULE-LINK.

These results establish actual shared-source execution beyond DTO sharing and a
working transitive rejection mechanism. They do not claim all C# business logic
already compiles, nor that the entire future compiler ran against the HTTP server.

## FS-E06: finite floating-point wire values and negative zero

Independent review identified a gap in the initial finite-number wire policy.
Source-generated System.Text.Json on .NET 11 emitted -0 for negative Single and
Double zero. Node JSON.parse retained both signs, but ordinary JSON.stringify
changed them to zero. That control falsifies a full bit-roundtrip claim for a
plain stringify-based codec.

A bounded typed numeric-token writer therefore emits `-0` when Object.is(value,
-0), uses ordinary finite numeric serialization otherwise, and rejects non-finite
values. Six pairs covered negative zero, positive zero, smallest positive
subnormals, positive maxima, 0.1 and negative maxima. CLR -> JSON -> Node -> typed
JSON -> CLR passed **12 exact floating bit comparisons**. Separate Infinity and
NaN writes were rejected. Reflection fallback was disabled in the .NET fixture.

This establishes the chosen wire writer mechanism for those values. It does not
test every JSON reader, all halfway float conversions, NaN payloads or a complete
generated codec implementation. The scalar and codec suites retain those gates.

## FS-E07: actual source-generator visibility and explicit stages

The independent interop reviewer executed two real IIncrementalGenerator instances
using the pinned Roslyn 5.12.0 public package. Producer used ordinary
RegisterSourceOutput to create ProducedType. Observer queried its
CompilationProvider for that type and generated an observed constant.

In one driver pass the final compilation contained ProducedType, but Observer's
constant was false. A second, explicit stage added the producer syntax tree as
input before running Observer; the constant became true. Both final compilations
had zero errors. The recorded output was:

```text
samePassSawProducer=False;explicitSecondStageSawProducer=True;compiler=5.12.0.0
```

This is an ordinary generated-source test, not a claim about every post-initialized
generator path. It justifies an explicit contract build/pre-generation boundary:
generated client/context sources become initial consumer Compile inputs, and STJ
sees referenced DTO metadata. The final product MSBuild target graph still needs
its own incremental/cycle/clean-build tests; the experiment does not claim the
future SDK target implementation already exists.

## FS-E08: managed DTO construction, ordered properties and serializer EH

Independent review identified that the earlier ten-field codec did not establish
ordinary C# DTO construction, identity or error-timing semantics. A new .NET 11
project disabled reflection fallback and used explicit source-generated metadata
for parameterless/parameterized DTOs, optional and required init/set members,
records, strings and throwing constructor/setter fixtures. It retained the actual
generated metadata for inspection. Source generation of metadata still delegates
deserialization to official runtime converters; it is not described as generated
deserialization code for every member.

The oracle produced **46 observations**: 42 construction/string/read-mode cases
and four exception cases including direct-C# controls. Five of the 42 used actual
DeserializeAsync over a stream restricted to three bytes per read. The options
varied AllowDuplicateProperties and RespectRequiredConstructorParameters; C#
required, JsonRequired, nullable annotations and init-only were separate inputs.

| Fixture | Actual result / ordered effects |
| --- | --- |
| Parameterless DTO; input B then A | Constructor, OnDeserializing, setter B, setter A, OnDeserialized |
| Missing optional members initialized to 11 and 22 | No decoder assignments; original defaults and instance methods remain |
| A=1, B=2, A=3 | All three setter calls occur in input order; final A is 3 |
| Same duplicate with duplicates forbidden | Ordinary-object duplicate setter runs before JsonException at $.A; parameterized path rejects before construction |
| Invalid B after valid A | Earlier constructor/callback/A effects remain observable; no B setter |
| Missing JsonRequired A in an ordinary object | OnDeserialized occurs before the missing-property exception |
| Parameterized constructor with optional argument default 41 | Default preserved; missing required constructor argument rejects before creation when that option is enabled |
| Invalid deferred setter value in full-input mode | Constructor and earlier setters run before conversion fails |
| Same invalid value under actual async continuation | Conversion fails before construction, with no DTO effects |
| Optional init members, including repeated fields | Invoked after construction in input order; absence preserves initializer defaults |
| Required init/set members represented as synthetic creator slots | Final argument values assigned once in generated initializer order, before OnDeserializing; input B-before-A does not change that order |
| Positional record with optional Name init | Actual constructor/initializer and repeated Name accessors; absence retains the seed value |
| Equal decoded nonempty strings, including escaped spelling | Equal text, distinct references, no implicit literal interning |
| Empty/null/missing strings | Canonical String.Empty, managed null, or the existing constructed reference respectively |

Eight concrete JS decoders were then generated from explicit ConstructionPlans.
The output was 7,667 bytes excluding reader/helpers/hand-modeled DTO bodies; that
size is a fixture observation, not a product budget. **All 42 cases matched** the
.NET oracle on status, result, exception type, JSON path and ordered effects.
Four executed shortcut controls failed as expected: deduplicating JSON.parse,
eager whole-document validation, primitive string reference equality, and a plain
object without constructor/default/instance behavior.

The constructor/accessor bodies were explicitly hand-modeled JS. Plans were
manually derived from actual generated metadata. Therefore this is genuine
plan-to-JS generation and bounded semantic comparison, **not** an implemented
general C# extractor or source-compiled DTO module. The JS continuation lane
models value-caching order over buffered input; only the .NET side performed
actual chunked asynchronous I/O. The research reader was a bounded Microsoft
scanner adapter with known limitations described in FS-E09.

Two serializer exception cases and two direct-C# controls establish another
essential distinction. A constructor/setter throws the same ApplicationException
inside a try/finally while an outer catch has a filter:

| Call path | Observed order |
| --- | --- |
| Direct C# call | User body, outer filter, user finally, outer catch |
| Source-generated STJ metadata / ReadCore | User body, user finally, outer filter, outer catch |

Actual ReadCore contains a catch(Exception), path classification and rethrow.
That inner catch is the first selected managed handler. Reusing the same
SV-08/NPM-E18 hand-lowered EH model with this ordinary managed scope passed all
four traces, preserved exception identity and left zero active frames. Removing
the ReadCore scope fails the serializer comparison. The coordinator independently
reran the 46-observation .NET oracle, decoder generation, 42 comparisons/four
controls and four EH cases successfully.

The production contract now generates managed JS-C03 codec functions, preserving
real constructor/accessor/callback calls and the serializer-owned EH scope through
the normal compiler. Ordinary bodies buffer bytes then use synchronous full-span
materialization on both targets; NDJSON does so per frame. Native imports are
not a substitute for that managed call chain. Complete nested/populated/reference/
polymorphic and streaming modes still require their named product cases.

## FS-E09: mature ordered-reader alternatives and exact token timing

The independent backend reviewer inspected the full selected Runtime reader/
unescape/ReadCore bodies and actual Microsoft node-jsonc-parser scanner/parser.
The latter was stable npm 3.3.1/tag v3.3.1, source
`3c9b4203d663061d87d4d34dd0004690aef94db5`, MIT; its next prerelease was not used.
Runtime remains the exact FS-S04 pin.

An actual .NET 11 reader program built with zero warnings/errors and recorded
**16 inputs**, including successful token type/start/consumed/depth/raw spans and
separate Read/GetString failures. Fifteen corresponding text inputs ran through
the actual npm scanner; the sixteenth was deliberately invalid UTF-8 bytes,
which cannot be represented as the same input to a UTF-16 JS-string scanner.

| Input family | Actual difference affecting the implementation |
| --- | --- |
| Leading-zero number, or number at final EOF inside an object | .NET fails before returning Number; the scanner returns numeric tokens before structural validation |
| truex | .NET returns True then fails on the next Read; the scanner classifies the whole text as Unknown |
| Escaped unpaired surrogate | .NET can read the String token but GetString fails; the scanner returns a string with no scan error |
| Invalid UTF-8 byte inside a value | .NET Read can succeed before GetString rejects that payload; eager whole-buffer decoding would fail too early |
| Non-ASCII property/value plus duplicate properties | UTF-8 token byte offsets differ from UTF-16 string indices; raw duplicate occurrences are retained |

A bounded strict structural adapter over the scanner passed four ordered-property
checks, three exact raw spans, 14 malformed/nonobject/comment/trailing inputs,
a lazy constructor/setter-before-error trace and separate trailing-content
completion. It supplied FS-E08's small corpus. It did not use a whole parsed
object, but whole-value raw slices still cannot reproduce arbitrary nested DTO
effect timing. It is not a production Utf8JsonReader port or a claim of parser parity.

The selected route is a focused scalar/state-machine port of Utf8JsonReader to
ordinary JS over Uint8Array, with typed pull tokens, exact Save/Restore/SkipValue,
separate typed conversion and strict source-established errors. No intrinsic,
Wasm or complete .NET runtime is required for that algorithm. Actual algorithm
implementation, upstream reader cases, complete offsets/path errors and generated
nested DTO integration belong to JS-WIRE-CODECS. This source/experiment comparison
resolves the architecture choice without claiming that the product reader exists.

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
state-update/dynamic-import/refresh/breakpoint sequence. For FS-E05 compile the
four-method source above with the pinned public Roslyn package, retain bound
condition/call/checked/widening semantics, and run the stated boundary/random
corpus on both emitted CLR and JS outputs. Independently run the seven closure
fixtures, including an actual generator, and inspect the full rejection paths.

For FS-E08, use explicit source-generated metadata with reflection disabled;
implement the table's constructor/accessor/callback traces, optional parameter 41,
initializer defaults and duplicate inputs. Compare synchronous string/span reads
with actual three-byte-chunk async reads. Generate direct decoder code from the
two stated schedules and clearly label independently hand-modeled method bodies.
Compare all result/error/path/effect fields, then run the four rejected shortcuts
and serializer-versus-direct outer-filter controls. For FS-E09 record Read tokens
and GetString errors separately on the listed malformed and non-ASCII inputs,
then compare actual pinned scanner calls without treating lexical scanning as
complete parsing. Keep byte and UTF-16 offset units explicit.

The test fixtures and rules are retained as design inputs; raw prototype projects
are intentionally not deliverables. Future tasks must turn these into maintained,
automated conformance fixtures in the product repository under separate authority.
