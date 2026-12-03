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
| FS-S20 | Runtime v11.0.0, same FS-S04 immutable pin | [JsonSerializerOptions.cs][e04-options]: `GetTypeInfoNoCaching`; [JsonSerializerOptions.Caching.cs][e04-cache]: `GetTypeInfoInternal`, `CachingContext.CreateCacheEntry`, `GetOrAddCacheEntry`, `TrackedCachingContexts.GetOrCreate`, `TryGetContext`, `EqualityComparer.Equals`; [JsonTypeInfo.cs][e04-type-info]: `EnsureConfigured`, `Configure`, `ConfigureProperties` | E04 separates resolution/publication from configuration and its cached exception. The owned runtime adapts these algorithms; the full Runtime cache/configuration bodies are not compiled unchanged. The declared 64 weak-slot, first-context options and collection lifecycle controls have independent native and generated execution; current publication admission remains the validation record's responsibility |
| FS-S21 | Same Runtime pin | [ConfigurationList.cs][e04-list]; [DefaultJsonTypeInfoResolver.cs][e04-default-resolver]: `GetTypeInfo`, `ModifierCollection`; [JsonTypeInfo.cs][e04-type-info]: `JsonPropertyInfoList`, `SortProperties`; [JsonPropertyInfo.cs][e04-property-info]: `EnsureChildOf`, `ShouldSerialize`, `DetermineIgnoreCondition`, `DetermineSerializationCapabilities` | Preserve null/readonly/parent/index validation order, stable equal-Order behavior, modifier freezing and metadata ownership. Source algorithms guide the owned leaf implementation; an ordinary JS array is not the list contract |
| FS-S22 | Same Runtime pin | [ObjectDefaultConverter.cs][e04-object-converter]: `OnTryRead`, `OnTryWrite`; [JsonPropertyInfoOfT.cs][e04-property-of-t]: `GetMemberAndWriteJson`, `ReadJsonAndSetMember`, `DetermineIgnoreCondition`; [JsonTypeInfoResolverWithAddedModifiers.cs][e04-added-modifiers]: `GetTypeInfo` | E04 compiles its owned C# codec and actual modifier/accessor/creator/callback bodies. The traversal and effective-policy algorithms are rewritten for the closed profile; they are not unchanged original converter bodies or the complete serializer |
| FS-S23 | Same Runtime pin | [Utf8Parser.Integer.Signed.D.cs][e04-int32d]: `TryParseInt32D`; [Int32Converter.cs][e04-int32-converter]: `ReadNumberWithCustomHandling`; `Utf8JsonReader.TryGet.cs`: `GetInt32`, `GetInt32WithQuotes`, `TryGetInt32Core` | A complete 142-line selected Int32D method span is compiled with explicit byte-span-to-char-span and helper-name adaptations. Require full consumption after JSON unescaping. This preserves the selected signed decimal algorithm, not arbitrary NumberStyles, floating, UTF-8 or numeric parsing |
| FS-S24 | Same Runtime pin | [JsonReaderHelper.cs][e04-reader-helper]: `ContainsSpecialCharacters`, `AppendEscapedPropertyName`; [ReadStack.cs][e04-read-stack]: `JsonPath`; [ThrowHelper.Serialization.cs][e04-throw-helper]: `ReThrowWithPath`, `AddJsonExceptionInformation`; `JsonConverterOfT.ReadCore.cs` | E04 rewrites the object-property path segment algorithm and adapts numeric conversion errors to the string-input reader's consumed-byte position. It does not compile the full ReadStack, continuation/array path traversal or all exception-wrapping bodies unchanged |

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

## E04: effective runtime metadata, original tests and adapted algorithms

Every Runtime source below uses commit
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, with MIT notices retained in the
scratch ports. E04 distinguishes three executable sources: unchanged selected
upstream test methods and required user types; an owned C# codec compiled through
the actual PE/import/emission route; and exact admitted metadata/reader/writer
leaves whose implementation adapts Runtime algorithms. Inspecting or adapting a
Runtime implementation method is not evidence that its complete original body
ran. Current execution and publication admission belong to
[full-stack-validation-round3.md](full-stack-validation-round3.md).

### Sixteen original STJ test methods

The first ten methods retain their complete bodies, public JsonSerializer and
metadata calls, required nested type bodies and JsonConstructor/JsonPropertyOrder/
JsonIgnore attributes. Only test-registration attributes, source-file composition,
using directives and the counting Assert harness are adapted. The original
boolean theory runs in both declared modes. These ten methods execute eleven
invocations and 88 original assertion calls in official .NET and both generated
variants. Their complete method bodies and retained types were rechecked against
the fixed source pin in the combined E04 publication.

The six later methods also retain complete bodies. They use a renamed
`LifecycleOriginalTests` container and a separate Assert alias to avoid duplicate
definitions when combined with the earlier port. Their original nested
`SomeClass` and `RecursiveType` bodies are preserved. The complete TestResolver
source is byte-identical in both ports and is included only once. These six
methods execute six invocations and 57 original assertion calls in official .NET
and both generated variants. The independent frozen-PE, Node and Chromium replay
therefore covers sixteen original methods, seventeen invocations and 145 executed
assertion calls. The original test/helper spans and the counting harness are
checked separately; request counts and harness checks are not additional methods.

| Group | Complete original method | Immutable source | Actual selected assertion count |
| --- | --- | --- | --- |
| Initial ten | `AddPrefixToEveryPropertyOfClass` | [TypeInfoResolverFunctionalTests.cs][e04-test-functional] | 4 |
| Initial ten | `AppendCharacterWhenSerializingField` | [TypeInfoResolverFunctionalTests.cs][e04-test-functional] | 5 |
| Initial ten | `PropertyOrderIsRespected` | [DefaultJsonTypeInfoResolverTests.JsonTypeInfo.cs][e04-test-type-info] | 12 |
| Initial ten | `AddingShouldSerializeToPropertyIsRespected` | [DefaultJsonTypeInfoResolverTests.JsonPropertyInfo.cs][e04-test-property-info] | 8 |
| Initial ten | `RemovingOrChangingShouldSerializeFromPropertyWithIgnoreConditionIsRespected` | [DefaultJsonTypeInfoResolverTests.JsonPropertyInfo.cs][e04-test-property-info] | 9 for true; 15 for false |
| Initial ten | `JsonConstructorAttributeIsOverriddenWhenCreateObjectIsSet` | [DefaultJsonTypeInfoResolverTests.JsonTypeInfo.cs][e04-test-type-info] | 4 |
| Initial ten | `JsonConstructorAttributeIsOverriddenAndPropertiesAreSetWhenCreateObjectIsSet` | [DefaultJsonTypeInfoResolverTests.JsonTypeInfo.cs][e04-test-type-info] | 5 |
| Initial ten | `ClassWithCallBacks_CanCustomizeCallbacks` | [DefaultJsonTypeInfoResolverTests.JsonTypeInfo.cs][e04-test-type-info] | 5 |
| Initial ten | `Test_MyClass` | [OnSerializeTests.cs][e04-test-callbacks] | 17, including assertions reached in its original callback helpers |
| Initial ten | `WithAddedModifier_CanChainMultipleModifiers` | [JsonTypeInfoResolverTests.cs][e04-test-added-modifiers] | 4 |
| Later six | `ModifiersAreMutableAndInterfaceIsImplementedCorrectly` | [DefaultJsonTypeInfoResolverTests.cs][e04-test-resolver] | 28 |
| Later six | `EmptyModifiersAreImmutableAfterFirstUsage` | [DefaultJsonTypeInfoResolverTests.cs][e04-test-resolver] | 6 |
| Later six | `NonEmptyModifiersAreImmutableAfterFirstUsage` | [DefaultJsonTypeInfoResolverTests.cs][e04-test-resolver] | 8 |
| Later six | `AddingNullModifierThrows` | [DefaultJsonTypeInfoResolverTests.cs][e04-test-resolver] | 2 |
| Later six | `AddingNullJsonPropertyInfoIsNotPossible` | [DefaultJsonTypeInfoResolverTests.JsonTypeInfo.cs][e04-test-type-info] | 7 |
| Later six | `RecursiveTypeWithResolverResolvingOnlyThatType` | [DefaultJsonTypeInfoResolverTests.JsonTypeInfo.cs][e04-test-type-info] | 6 |

The later lifecycle batch additionally has thirteen authored controls, including
three 12-operation collection matrices, mutual type configuration, exception
identity and C# filter traces, equivalent-options ownership and a separate
65-retained-options capacity case. These are not additional upstream methods.
Shared metadata in a fresh process retains the first-used options as both
`JsonTypeInfo.Options` and the actual resolver argument. A different resolver,
non-equivalent options, or a full weak-context table can produce a separate
context. The saturation input runs separately in fresh hosts and is excluded
from the combined main request count. No observation promises when weak targets
are collected. Current helper, PE and provider admission is recorded separately
in [the E04 validation record](full-stack-validation-round3.md#8-fs-r3-e04-compiled-modifiers-and-effective-runtime-metadata).

Source ownership is checked by the actual decoded managed method keys. An earlier
namespace selector incorrectly selected original tests in the
`System.Text.Json.*` namespace; its failure remains preserved. Only the five
explicit GraphNative transport bridges and the owned
`PlanPolicies.SuppressDefault` bridge may replace source bodies in that E04
profile. Original tests, DTOs, modifiers, the codec and the numeric parser remain
compiled source. The .NET suppression bridge reads the pinned internal effective
property flag; the generated leaf supplies its owned counterpart. It is not an
unchanged public Runtime API or a general reflection implementation.

### Runtime algorithms and necessary adaptations

Resolution and configuration are separate state machines. Before cache
publication, GetTypeInfoNoCaching validates the resolver's non-null result against
the requested closed type and the canonical options argument. The cache factory
captures a real managed exception before caller filters run and publishes the
first completed entry, including an inner reentrant success or failure. A null
resolver result is a successful null terminal entry; public GetTypeInfo rejects
that result after cache selection. Repeated public null-result failures therefore
need not share the exception identity of a cached resolver or validation failure.
Six authored controls preserve this distinction across mutable/readonly options
and null/foreign-type/foreign-options results, including a repaired third attempt.
They retain their original source and complete independent .NET observations.
Two further controls exercise an absent resolver and a resolver whose ToString
returns null. The selected [ThrowHelper][e04-throw-helper] branch uses
`resolver?.ToString() ?? "<null>"`; the owned helper preserves that fallback and
the complete NoMetadataForType message. These are selected error-path adaptations,
not unchanged execution of the whole ThrowHelper or resource subsystem.

`EnsureConfigured` subsequently freezes options/type metadata, handles recursive
configuration and caches its own exception dispatch. Effective property setup
resolves child contracts, validates name collisions and required setters, applies
default suppression and stable ordering. The adapted metadata leaf must preserve
these phases. A single `resolved` flag or unconditional `ShouldSerialize` call
cannot substitute for them. [FS-S20][e04-cache], [FS-S21][e04-type-info] and
[JsonPropertyInfo][e04-property-info] are the inspected implementation sources.

The owned codec's `Ordered`, `Write` and `Read` methods are authored C# algorithms.
They call the actual managed getters, setters, predicates, creators and callbacks.
Stable insertion sorting implements the selected equal-Order policy; it is not
the original StableSortByKey body. The default-object read schedule invokes
OnDeserialized before the final required-property check, as established by an
independent native counterexample and the pinned object converter. Parameterized
creation, streaming continuations and unrelated converter families retain their
own plans and acceptance gates. [ObjectDefaultConverter][e04-object-converter]
and [JsonPropertyInfoOfT][e04-property-of-t] supply the policy being adapted.

The Int32 quoted-number correction copies the complete selected 142-line
`Utf8Parser.TryParseInt32D` span. Its original body SHA-256 is
`44b7ae1431f99460386706052ada56c9792994fb5fe6ab3161de25bd2c494d50`.
The changes are explicit: private becomes internal, ReadOnlySpan<byte> becomes
ReadOnlySpan<char> over an already JSON-unescaped managed string, the qualified
IsDigit helper becomes an identical local ASCII predicate, and an owned class/
namespace wrapper is added. The sign, leading-zero, digit, overflow and consumed-
length branches are retained. The codec requires consumed length to equal the
unescaped string length, so the parser's valid-prefix behavior cannot silently
accept trailing whitespace or text. The selected branch is compiled C# source;
it is not delegated to JS parseInt or a culture-sensitive integer parser.
[The fixed original method][e04-int32d] and [Int32Converter][e04-int32-converter]
define the relevant source boundary.

For numeric conversion errors, the current string-input adapter passes the
declared metadata type, current path and reader BytesConsumed into its owned
error constructor. It counts UTF-8 byte widths through the consumed token end,
including four bytes for a valid surrogate pair and newline resets, and exposes
Path, LineNumber and BytePositionInLine separately from the message. This is an
adaptation of the fields used by [ThrowHelper][e04-throw-helper], not a claim to
port the entire reader state, incremental stream offset calculation or all error
categories. Object-property path segments use the exact special-character set
from [JsonReaderHelper][e04-reader-helper], choosing dot or single-quoted bracket
notation and escaping apostrophes and backslashes. The builder implementation
is rewritten using managed strings. Array indices, continuation frame traversal
and arbitrary converter/constructor paths from [ReadStack.JsonPath][e04-read-stack]
are outside this particular mapping. The single-value array fixture supplies its
`$[0]` and `$[1]` prefixes from the outer root scope; that does not implement the
general array-stack algorithm. The full method and exception fields must
remain in comparisons; matching only a path suffix is insufficient.

[e04-options]: https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Serialization/JsonSerializerOptions.cs
[e04-cache]: https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Serialization/JsonSerializerOptions.Caching.cs
[e04-type-info]: https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Serialization/Metadata/JsonTypeInfo.cs
[e04-list]: https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Serialization/ConfigurationList.cs
[e04-default-resolver]: https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Serialization/Metadata/DefaultJsonTypeInfoResolver.cs
[e04-property-info]: https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Serialization/Metadata/JsonPropertyInfo.cs
[e04-object-converter]: https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Serialization/Converters/Object/ObjectDefaultConverter.cs
[e04-property-of-t]: https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Serialization/Metadata/JsonPropertyInfoOfT.cs
[e04-added-modifiers]: https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Serialization/Metadata/JsonTypeInfoResolverWithAddedModifiers.cs
[e04-int32d]: https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Buffers/Text/Utf8Parser/Utf8Parser.Integer.Signed.D.cs
[e04-int32-converter]: https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Serialization/Converters/Value/Int32Converter.cs
[e04-reader-helper]: https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Reader/JsonReaderHelper.cs
[e04-read-stack]: https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Serialization/ReadStack.cs
[e04-throw-helper]: https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/ThrowHelper.Serialization.cs
[e04-test-functional]: https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/tests/System.Text.Json.Tests/Serialization/TypeInfoResolverFunctionalTests.cs
[e04-test-type-info]: https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/tests/System.Text.Json.Tests/Serialization/MetadataTests/DefaultJsonTypeInfoResolverTests.JsonTypeInfo.cs
[e04-test-property-info]: https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/tests/System.Text.Json.Tests/Serialization/MetadataTests/DefaultJsonTypeInfoResolverTests.JsonPropertyInfo.cs
[e04-test-callbacks]: https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/tests/System.Text.Json.Tests/Serialization/OnSerializeTests.cs
[e04-test-added-modifiers]: https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/tests/System.Text.Json.Tests/Serialization/MetadataTests/JsonTypeInfoResolverTests.cs
[e04-test-resolver]: https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/tests/System.Text.Json.Tests/Serialization/MetadataTests/DefaultJsonTypeInfoResolverTests.cs

## E05 public-record consumer source lineage

E05 reuses the E04 OwnedCodec, Graph transport wrapper and adapted integer parser
without changing their source bytes. Its value fixture preserves the six E04
read/write scenarios and routes the owned calls through a typed C10 operation
carrier. The added authored C# defines the actual Metadata<T>, Scope and
ForwardScope factories, their observable counters/failures, the real carrier
fields/getters and three retry scenarios. These are compiled research source
bodies, not newly ported Runtime members or additional upstream test methods.

The .NET producer references the unchanged compiled public WireContracts unit.
It reads the actual emitted assembly's closed types/methods and instantiates those
records directly. A separate System.Reflection.Metadata/PEReader program checks
the defining module/assembly tables, MVIDs, type/method tokens and IL bytes without
loading or executing the target assembly. The JS consumer/admission implementation
is independently authored from the public C10 contract; it binds the retained
services and actual generated bodies. It is not claimed as an upstream Runtime
source port or a general IL interpreter.

The mature algorithm/fixture mappings remain those listed for E04 above. E05 adds
no new upstream-span or public BCL-member credit. Its independent original CLR
caller, live-field and changed-callee controls are described in
[full-stack-validation-round3 §9](full-stack-validation-round3.md#9-fs-r3-e05-public-c10-records-bind-actual-compiled-value-entries).
The exact closure, row/native identity checks, Unicode hash algorithm and remaining
profile boundaries are in full-stack-implementation §§13.6–13.7. Source, binary,
tool and observed-result hashes identify each local publication; none of those
temporary implementations or raw records is stored in this documentation repository.

## E06 configured-instance and cross-module source lineage

E06 reuses the exact E03 Services.cs, Transport.cs and Cases.cs bytes and the
original defining Services PE. ConfiguredTokenConverter constructor/HandleNull/
Read/Write, the original registered-options lookup and reader/writer leaves are
unchanged. Codecs.cs has exactly two recorded Token callsite substitutions routing
through InstanceCalls.Read/Write. Root initial/trailing reads, exception-path
handling, writer finally/disposal and every other codec body retain their original
source. There is no second converter implementation in the JS adapter.

The new authored C# consists of the small typed InstanceCalls adapter and seven
instance/options/registration controls. GetReceiver executes as ordinary compiled
C#, preserving its actual lookup and cast. Only Read/Write are declared C10 source
bridges. Eight selected original Token observations are scenarios 03/15/23/29 at
offsets 0/17, compared to the original STJ oracle; they do not create new upstream
test or member credit. The final admission candidate reuses all four previously
emitted PEs and seven source files byte-for-byte, with fresh import/native replay.

The actual native public-record producer references the unchanged Contracts.dll
and roundtrips a nonnull ServiceWireReceiver with null Factory. Its typed canonical
root and explicit WireReceiverPlan discriminator use the same representation for
transport and hashing. The independent metadata-table reader derives selected
type flags from actual TypeAttributes/base-type metadata as well as checking
module/MVID/content and token/IL associations. These producer/consumer/admission
algorithms are authored research implementations, not newly ported Runtime bodies.

The original Token-constructor mutation is an actual separately emitted callee
control: native results change while direct Read/Write entries remain identical.
Its final-producer replay verifies whole-PE fingerprint invalidation without
claiming generated-mutant execution. The exact controls, counts, final source/tool
seals and bounded coordinator review are in
[full-stack-validation-round3 §10](full-stack-validation-round3.md#10-fs-r3-e06-configured-instance-records-across-managed-modules);
[implementation §13.8](full-stack-implementation.md#138-configured-instance-receivers-across-managed-modules)
defines the registration/options and polymorphic-hash rules. The existing E01/E03
source inventory remains authoritative; E06 adds no new mature-source spans.

The later private producer-consistency increment reuses the independently approved
dynamic host's Type.Name, Type.IsAbstract and public empty-constructor facts in
both runtime TypeDefs and external headers. It audits all eleven MultiHost source
transformations and both original E03 serializer-metadata source substitutions.
The preserved zero-match initializer anchor and its correction are authored
producer-adaptation evidence, separate from the unchanged E06 application bodies.
Three small authored assemblies provide the actual module initializers, nested
generic name and same-name/different-assembly constructor controls. Reflection
and an independent PE metadata reader supply the expected facts; generated JS
does not consume expected result vectors. The old adapter's actual 0,0 initializer
outputs and the corrected 17,29 outputs are independently reproduced. Exact
counts, private checkpoints and the original shared/layout integration boundary
are in [validation §10.4](full-stack-validation-round3.md#104-private-producer-consistency-and-initializer-repair).
The later reviewed scoped layout producer and actual four-profile shared-core
composition are separately recorded in
[validation §12](full-stack-validation-round3.md#12-fresh-e04e07-publications-on-the-composed-compiler).
This adds no original Runtime/STJ source body or upstream assertion credit.

## E07 effective-contract source lineage

E07 reuses E03's exact Services, Transport and Cases and the four already emitted
native-preparation PEs. Codecs has one retained registration insertion, one
ResolveSample-to-record-factory substitution and two versioned cache-key
substitutions. Undoing exactly those four substitutions reconstructs the entire
original Codecs file. SampleScope's first-terminal-entry and ExceptionDispatchInfo
algorithm is not rewritten in JavaScript. The authored EffectiveCalls facade
retains generated GetReceiver and admits only CreateSelection as a record bridge.
The nine additional C# controls test options/entry/error/registration identities;
the sixteen selected original cases reuse E03 scenarios 30–37 at offsets 0/17.

The native record producer reuses E06's typed canonical writer, exact assembly/
closed-type identities and token/IL index. Its new tail creates retained and
effective service bindings, with a real ServiceWireReceiver and factory. A native
PE reader checks the two compiled registration/key constants. The JavaScript
consumer validates and calls the actual generated method; it does not supply
expected STJ observations, activation values or exception outcomes. The retained
source inventory and Runtime/STJ commit pins from E03 remain authoritative.
E07 adds no original upstream method, member or assertion credit. Its generated,
browser and protocol observations are in
[validation §11](full-stack-validation-round3.md#11-fs-r3-e07-effective-contract-records-and-compiled-cache-publication),
with reproducible algorithms in
[implementation §13.10](full-stack-implementation.md#1310-effective-contract-factories-and-one-compiled-publication-owner).

The subsequent E04–E07 composed publications preserve those source and PE
identities. The selected producer, required all-module layout union and actual
provider import closure change; original consumer/cache algorithms do not. E07
contains eight unique business C# source files, correcting the earlier nine-file
inventory label without changing the sixteen original plus nine authored inputs.
Independent fresh imports, native record production and native/Node/Chromium
execution are reported separately in
[validation §12](full-stack-validation-round3.md#12-fresh-e04e07-publications-on-the-composed-compiler).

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
