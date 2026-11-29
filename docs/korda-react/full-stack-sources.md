# Full Stack and tooling source investigation

Direction: Korda-React-01. Status: research conclusion, pending independent review.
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

The .NET release baseline was checked against official release metadata and SDK
11.0.100 was checksum-verified. ASP.NET's `releases/latest` endpoint returned the
servicing release 10.0.15 during this study; that endpoint alone did not establish
the highest stable major. The v11.0.0 tag, release metadata and actual SDK/runtime
were checked separately. Do not replace these pins with a moving documentation
selector. Kotlin, Roslyn, React and TypeScript pins are owned by their source maps.

## Actual call chains and conclusions

**System.Text.Json:** attributed context -> `ForAttributeWithMetadataName` ->
semantic type analysis -> equatable `ContextGenerationSpec` -> generated metadata
and serialization code. Diagnostics have their own incremental output because
source locations can change even when the semantic generation model stays equal.
Korda must likewise separate content equality from fresh diagnostic locations.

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

The inspected ASP.NET, .NET Runtime, Kiota, NSwag and Vite files carry MIT licensing;
retain their notices if a specific implementation is copied or ported. Prefer
public packages and APIs for framework integration. A source-inspired algorithm is
recorded as an adaptation; it is not claimed as direct reuse. Any actual port must
record the source commit, symbols, license text, intentional differences and an
upstream-update test owner. No upstream source copies are included in this repo.

Full repositories were not built. The bounded probes use the published .NET SDK,
Kiota CLI, Vite/npm packages and an actual Chromium executable. The generation,
transport and browser results are scoped in the validation document.
