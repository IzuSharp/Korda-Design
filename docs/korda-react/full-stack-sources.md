# Full Stack and tooling source investigation

Direction: Korda-React-01. Status: source-backed research conclusion, independently reviewed.
Research date: 2026-11-29. Source inspection does not claim that upstream suites or
the future Korda product have passed. Local execution is recorded separately.

## Immutable source inventory

| ID | Release / immutable source | Files and symbols actually inspected | Reuse decision |
| --- | --- | --- | --- |
| FS-S01 | [ASP.NET Core v11.0.0, 1def4cdc07dc10fc267136060e3ef5c1a96d4a99](https://github.com/dotnet/aspnetcore/tree/1def4cdc07dc10fc267136060e3ef5c1a96d4a99) | `src/OpenApi/src/Services/Schemas/OpenApiSchemaService.cs`: constructor/transform configuration, `CreateSchema`, transformer traversal; `Services/OpenApiDocumentService.cs`: `GetOpenApiDocumentAsync`, transformer lifecycle; `Extensions/JsonNodeSchemaExtensions.cs`: union/discriminator hooks | Use official optional ASP.NET integration; adapt serializer metadata/schema transformation ideas, without making ASP.NET a compiler dependency |
| FS-S02 | Same ASP.NET commit | `src/Http/Http.Extensions/gen/Microsoft.AspNetCore.Http.RequestDelegateGenerator/{RequestDelegateGenerator.cs,RequestDelegateGenerator.Parser.cs,GeneratorSteps.cs}`: `Initialize`, syntax predicate, semantic `TransformEndpoint`, diagnostic/output separation, interceptor grouping | Reuse official endpoint generation on the .NET server; apply the semantic-model-to-equatable-model pattern to Korda generators |
| FS-S03 | Same ASP.NET commit | `src/Tools/Extensions.ApiDescription.Server/src/build/Microsoft.Extensions.ApiDescription.Server.targets`: `GenerateOpenApiDocuments`, command construction, `OpenApiGenerationEnvironment`, build hook | Optional OpenAPI export only; build-time export invokes the application's entry point and is not a universal pure static-contract extractor |
| FS-S04 | [.NET Runtime v11.0.0, deae2e32bf0e018e09d64597b7c59b62b73bb3ce](https://github.com/dotnet/runtime/tree/deae2e32bf0e018e09d64597b7c59b62b73bb3ce) | `src/libraries/System.Text.Json/gen/JsonSourceGenerator.Roslyn4.0.cs`: `Initialize`, `SourceGenerationSpec`, `EmitSource`; `JsonSourceGenerator.Parser.cs`: context/type/property/constructor parsing | Directly consume the official source-generated serialization context on .NET; Korda owns its target-neutral wire model and JS codec generation |
| FS-S05 | Same Runtime commit | `src/libraries/System.Text.Json/src/System/Text/Json/Schema/JsonSchemaExporter.cs`: `GetJsonSchemaAsNode`, `MapJsonSchemaCore`, converter handling, required/nullable/unmapped-property rules | Use the metadata API as a verification oracle and optional schema bridge. Arbitrary custom converters need an explicit schema/JS codec contract; never silently map an unconstrained schema to a safe DTO |
| FS-S06 | Same Runtime commit | `src/libraries/System.Text.Json/tests/System.Text.Json.SourceGeneration.Unit.Tests/JsonSourceGeneratorIncrementalTests.cs`: new/cached/unchanged/modified tracked-step assertions | Reuse the incremental-test method. Inspected these tests; did not run the complete Runtime test suite |
| FS-S07 | [Kiota v1.39.0, ba380a30ec1388a4f48111a7dff36a05d821de5e](https://github.com/microsoft/kiota/tree/ba380a30ec1388a4f48111a7dff36a05d821de5e) | `src/Kiota.Builder/KiotaBuilder.cs`: `GenerateClientAsync`, `CreateUriSpace`, `CreateSourceModel`, `ApplyLanguageRefinementAsync`, `CreateLanguageSourceFilesAsync`; `Refiners/{CSharpRefiner,TypeScriptRefiner}.cs` | Reference the separate URI/model/refinement/writer stages. Keep a versioned optional OpenAPI importer; do not require Kiota's runtime object model for ordinary Code First calls |
| FS-S08 | Same Kiota commit | `src/Kiota.Builder/Writers/TypeScript/TypeScriptConventionService.cs`: `TranslateTypescriptType`; `tests/Kiota.Builder.Tests/Writers/TypeScript/CodeMethodWriterTests.cs`: request/serializer failure fixtures | The inspected mapper converts int64 and decimal to `number`. This is not a lossless C# wire policy. Stable Kiota CLI still labels its TypeScript generator Preview at execution |
| FS-S09 | [NSwag v14.8.0, 9fa77c87ad2653e8f29903b1c0bdecc96d3df165](https://github.com/RicoSuter/NSwag/tree/9fa77c87ad2653e8f29903b1c0bdecc96d3df165) | `src/NSwag.CodeGeneration.TypeScript/TypeScriptClientGenerator.cs`: resolver, operation/DTO generation and templates; C# `CSharpClientGenerator.cs`; `Templates/Fetch.Client.liquid`; `TypeScript.Tests/FetchTests.cs` | Reference explicit request models, per-language writers, binary/form handling and AbortSignal. Do not adopt legacy TypeScript settings or permissive types as Korda's target contract |
| FS-S10 | [Vite v8.4.0, 841132ea38d02036bf436375357779af51a68ce5](https://github.com/vitejs/vite/tree/841132ea38d02036bf436375357779af51a68ce5) | `packages/vite/src/node/server/transformRequest.ts`: pending request timestamp/invalidation; `pluginContainer.ts`: `_getCombinedSourcemap`; `hmr.ts`: `getSortedPluginsByHotUpdateHook`, new/legacy dispatch; `deprecations.ts` | Directly use Vite for app assets, module graph, build and dev server; implement an adapter, not another bundler. Use `hotUpdate`; the old `handleHotUpdate` hook is deprecated in this pin |
| FS-S11 | [@vitejs/plugin-react 6.3.0, 0e95069a8f90489da74371c9ad35dfc619c1b72e](https://github.com/vitejs/vite-plugin-react/tree/0e95069a8f90489da74371c9ad35dfc619c1b72e) | Published package `dist/index.js`, package export/peer metadata: refresh wrapper, compiler option, generated runtime imports; verified npm gitHead | Direct optional build-time dependency; preserve stable component identities, React Hook call shape and source maps through it |
| FS-S12 | Runtime v11.0.0, same FS-S04 immutable pin | `JsonSourceGenerator.Parser.cs`: `TryGetDeserializationConstructor`, `ParseConstructorParameters`, `ParsePropertyInitializers`; `Serialization/Converters/Object/{ObjectDefaultConverter,ObjectWithParameterizedConstructorConverter,ObjectWithParameterizedConstructorConverter.Large}.cs`; `Serialization/Metadata/JsonPropertyInfoOfT.cs`; `Serialization/ReadStackFrame.cs`; `Serialization/JsonConverterOfT.ReadCore.cs`; `Serialization/Metadata/JsonTypeInfoOfT.ReadHelper.cs` | Adapt the effective creator/member/required/duplicate/callback schedules and ReadCore managed catch/rethrow into ConstructionPlan and JS-C03 managed functions. Directly use official .NET metadata; no plain-object materializer or codec-owned EH runtime |
| FS-S13 | Runtime v11.0.0, same FS-S04 immutable pin | `Reader/Utf8JsonReader.cs`: `ReadSingleSegment`, `ConsumeNumber`, `ConsumeLiteral`, `ConsumePropertyName`, `ConsumeStringAndValidate`, `CurrentState`, `Skip`/`TrySkip`; `Utf8JsonReader.TryGet.cs`: `GetString`; `JsonReaderHelper.Unescaping.cs`: transcoding, UTF-8 validation, unescaping; CoreLib `String.CreateStringFromEncoding` | Focused scalar/state-machine port to ordinary JS over Uint8Array; preserve lazy token versus payload conversion, UTF-8 offsets, saved parser state and managed string identity. Replace intrinsics with equivalent scalar operations and retain MIT notices |
| FS-S14 | [Microsoft node-jsonc-parser v3.3.1, 3c9b4203d663061d87d4d34dd0004690aef94db5](https://github.com/microsoft/node-jsonc-parser/tree/3c9b4203d663061d87d4d34dd0004690aef94db5) | `src/impl/scanner.ts`: `createScanner`, `scanNumber`, `scanString`, `scanNext`; `src/impl/parser.ts`: `parse`, `parseTree`, `visit`, literal/property/error handling | Directly reused only in the bounded research adapter. Actual delimiter/error/surrogate/offset differences reject it as a drop-in .NET reader; it is not selected as a product dependency |
| FS-S15 | Runtime v11.0.0, same FS-S04 immutable pin | `Serialization/Converters/Object/ObjectDefaultConverter.cs::OnTryWrite`; `Serialization/Metadata/JsonPropertyInfoOfT.cs::GetMemberAndWriteJson`; `Serialization/JsonConverterOfT.WriteCore.cs` | Extract SerializationPlan independently; generate actual getter/field/predicate/callback calls and source-defined ignore/null/path/exception behavior. FS-R2-E08 checks 36 actual generated writer cases per variant |
| FS-S16 | Runtime v11.0.0, same FS-S04 immutable pin | `Writer/JsonWriterHelper.Escaping.cs`; `src/libraries/System.Text.Encodings.Web/src/System/Text/Encodings/Web/{DefaultJavaScriptEncoder,OptimizedInboxTextEncoder}.cs` | Scalar Default/BasicLatin encoder port with exact UTF-16 replacement and uppercase escapes; FS-R2-E09 compares 65,544 string inputs. SIMD, custom ranges and UTF-8 overloads are separate algorithms, not inferred coverage |
| FS-S17 | Runtime v11.0.0, same FS-S04 immutable pin | `Serialization/{PreserveReferenceResolver,ReferenceResolver}.cs`: constructors, `GetReference`, `AddReference`, `ResolveReference`; CoreLib `System/Collections/Generic/ReferenceEqualityComparer.cs`: `Equals`, `GetHashCode` | Port actual resolver/comparer bodies; bind identity hash independently of virtual value hashing and reuse the source-derived dictionary insertion. FS-R2-E11 compares the actual internal Runtime resolver, ported .NET and generated JS over 24 inputs; JSON metadata traversal remains a separate algorithm |
| FS-S18 | Runtime v11.0.0, same FS-S04 immutable pin | `Serialization/JsonSerializer.Read.HandleMetadata.cs::TryReadMetadata`; `Metadata/PolymorphicTypeResolver.cs::TryGetDerivedJsonTypeInfo`, nearest-ancestor calculation; object/collection converter read/write metadata paths; `JsonConverterOfT.cs` null/converter policy | Preserve separate metadata/polymorphic/reference plans, exact runtime hierarchy and callback/creation order. FS-R2-E12 compiles real DTO/classifier/converter bodies and generated graph codecs; stateless converter evidence does not establish arbitrary configured services |
| FS-S19 | Runtime v11.0.0, same FS-S04 immutable pin | `Serialization/StreamReadBufferState.cs::ReadAsync`, `Advance`, `GetReader`; `JsonSerializer.Read.HandleMetadata.cs` non-final classifier/read-ahead guards; `Reader/Utf8JsonReader.cs::Skip`, `TrySkip`; `ThrowHelper.cs` marked scalar exceptions and `JsonConverterOfT.ReadCore.cs` wrapping | Explicit input-block/capacity provider contract, independent reader copies, full supplied window/current-block offsets and real final flag; final-only Skip remains distinct from partial-capable TrySkip. FS-R2-E13 compares actual .NET, Node and Linux browser outcomes across two capacities and three classifier bodies |

The .NET release baseline was checked against official release metadata and SDK
11.0.100 was checksum-verified. ASP.NET's `releases/latest` endpoint returned the
servicing release 10.0.15 during this study; that endpoint alone did not establish
the highest stable major. The v11.0.0 tag, release metadata and actual SDK/runtime
were checked separately. Do not replace these pins with a moving documentation
selector. Kotlin, Roslyn, React and TypeScript pins are owned by their source maps.

Round-three additions at the same Runtime pin are
`Serialization/JsonSerializerOptions.Caching.cs::{GetTypeInfoInternal,GetTypeInfoForRootType,CachingContext.CreateCacheEntry}`
and `Metadata/JsonTypeInfoResolverWithAddedModifiers.cs::GetTypeInfo`. Their actual
options-freeze versus lazy type-resolution schedule informs FS-R3-E01's retained
service algorithm. `JsonConverterOfT.ReadCore.cs` supplies the post-converter
trailing read and separate JsonReaderException wrapping. The new
[stateful validation](full-stack-validation-round3.md) records actual generated
body comparisons; it is not a complete port of the options metadata cache.

FS-S06 is additionally exercised through the real installed STJ generator in
[toolchain-validation-round3.md](toolchain-validation-round3.md): three adapted
upstream incremental assertions across four input generations. The whole Runtime
test suite remains unexecuted by that bounded adaptation.

## Actual call chains and conclusions

**System.Text.Json:** attributed context -> `ForAttributeWithMetadataName` ->
semantic type analysis -> equatable `ContextGenerationSpec` -> generated metadata
and serialization code. Diagnostics have their own incremental output because
source locations can change even when the semantic generation model stays equal.
Korda must likewise separate content equality from fresh diagnostic locations.

**Managed DTO deserialization:** the source generator selects a constructor and
effective parameter/member metadata. At this pin, optional init accessors can be
generated UnsafeAccessor setters, preserving absent initializer defaults; required
members can become synthetic creator arguments. ObjectDefaultConverter creates
early and converts/writes occurrences in input order. The parameterized converter
collects arguments and checks requiredness before creation; its full-input path
retains reader positions for later member conversion, while continuation retains
already converted values. ReadStackFrame owns the exact duplicate/required phases.
Even synchronous Deserialize(Stream) uses continuation. These are observed
serializer policies, not consequences of C# required/init syntax alone.

`ReadCore` performs trailing-input validation after the root materializer returns,
then catches Exception, enriches selected JSON/reader errors and rethrows. That
managed catch changes outer filter/finally ordering and preserves unrelated user
exception identity. The full body was inspected and independently tested against
direct-C# controls. JS-C10 uses the ordinary JS-C03/05 EH path for the same scope.

`JsonConverterOfT.WriteCore.cs` was also read: metadata-mode writing catches
Exception, disposes pending synchronous resources when appropriate, enriches
selected path errors and rethrows. The source-generated SerializeHandler fast
path is a distinct possible entry. JS-C10 freezes Metadata mode initially and
records entrypoint/mode in SerializerBehaviorVersion. Read-side EH execution is
not reported as a writer-callback test. Round-two FS-R2-E08 now checks actual
generated synchronous Metadata writers/getters/callbacks and exact exception
identity/path branches; continuation writer and pending-enumerator cleanup remain
separate acceptance obligations.

**Reader and string identity:** Read token validation is separate from GetString
and numeric conversion. The inspected reader preserves byte offsets and parser
state, including the colon consumed after a property name. Invalid surrogate or
UTF-8 payloads may fail at GetString rather than Read. StringConverter delegates
through the reader/unescape/encoding path to String.CreateStringFromEncoding:
empty returns String.Empty and nonempty decoding allocates a fresh identity.
Native string equality and whole-buffer eager decoding cannot replace that policy.

FS-E09 compares the actual .NET reader and Microsoft scanner, including number
EOF/delimiters, literal timing, surrogate conversion and UTF-8/UTF-16 offsets.
The focused Runtime port is selected because repairing the other scanner would
still require substantial .NET-specific token/state/error adaptation. Neither
full upstream parser suite was run; exact source tests remain product acceptance.

**ASP.NET:** a bound endpoint invocation becomes an `Endpoint` model; diagnostics
are emitted before valid models produce interceptors and shared helpers. OpenAPI
schema generation consumes JSON metadata and then applies schema and operation
transformers. It does not make a CLR object, a JSON object and a JS object
interchangeable, and it does not validate JavaScript numeric precision.

**Kiota:** OpenAPI -> URI space -> language-neutral source model -> language
refinement -> source writer. This is a useful model for independent import and
generation stages. Its TypeScript numeric mapping and Preview target status are
concrete reasons not to treat its default output as the complete C# Code First
solution. The local fixture additionally generated optional/nullable TS properties
from required C# JSON fields; Korda must preserve its own requiredness contract.

**NSwag:** schema/type resolution and operation models feed independently selected
templates. Fetch cancellation is an explicit generated argument/option. This is
useful source for request construction and transport tests; the whole generator
does not solve source-shared C# business logic or exact numeric codecs.

**Vite:** each transform is associated with its start timestamp. Reuse is rejected
when a module was invalidated later. Maps form a chain and are composed, not
replaced with the last generated JS position. Korda's compiler cache and Vite's
module cache must have different ownership and explicit invalidation messages.

## Licenses and maintenance

The inspected ASP.NET, .NET Runtime, Kiota, NSwag, Vite and node-jsonc-parser files carry MIT licensing;
retain their notices if a specific implementation is copied or ported. Prefer
public packages and APIs for framework integration. A source-inspired algorithm is
recorded as an adaptation; it is not claimed as direct reuse. Any actual port must
record the source commit, symbols, license text, intentional differences and an
upstream-update test owner. No upstream source copies are included in this repo.

Full repositories were not built. The bounded probes use the published .NET SDK,
Kiota CLI, Vite/npm packages and an actual Chromium executable. The generation,
transport and browser results are scoped in the validation document.
