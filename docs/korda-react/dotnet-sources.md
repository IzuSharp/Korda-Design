# C# and .NET source basis

Status: proposed research conclusions; round-two candidate version 0.2.0; contracts JS-C01, JS-C02,
JS-C05 and JS-C15. Sources were inspected on 2026-11-29. Product implementation
and upstream test-suite execution are not claimed.

## Release and provenance

The official [.NET release index](https://builds.dotnet.microsoft.com/dotnet/release-metadata/releases-index.json)
and [11.0 release metadata](https://builds.dotnet.microsoft.com/dotnet/release-metadata/11.0/releases.json)
identify SDK 11.0.100 and runtime 11.0.0, released 2026-11-10. The
[C# language version reference](https://learn.microsoft.com/dotnet/csharp/language-reference/language-versioning)
maps net11.0 to C# 15. Tests explicitly use `LangVersion=15.0`, not `latest` or
`preview`. Memory-safety preview features remain outside the stable inventory.

The downloaded Linux x64 SDK archive has 211,463,422 bytes and SHA-512
`1bec9cca2ec689b1e80245b84f2b53c9441d1aa6daccf2ceb27490768bffa95954fa585bd275def31069d874d543d9ba9e6591fe9ade2dbd9f34ec5c0fd0050c`,
matching the official metadata. It reports Roslyn compiler
`5.12.0-1.26529.118+297acf930fb0f5c07fd4e51d78e521b4ad2e5d1f`.

Do not assume an SDK-looking tag proves source correspondence. During this study,
Roslyn tag `v11.0.100` resolved to `3a38d0c1ca5f8d11dcbb01400ec26eff6d51f609`,
whose LanguageVersion source only enumerates through C# 14. Fetching the SDK
compiler's informational commit from Roslyn failed. Those observations are kept as
provenance limits, not silently repaired by naming a different commit.

The selected reusable frontend dependency is the separately published, non-preview
[`Microsoft.CodeAnalysis.CSharp` 5.12.0](https://www.nuget.org/packages/Microsoft.CodeAnalysis.CSharp/5.12.0).
Its official nupkg's nuspec identifies source commit
`1324e1d34a0490454837a22370e75bbaeecffb87`; that commit was fetched, and its
LanguageVersion source explicitly supports C# 15. The nupkg SHA-256 is
`1f684db4fda171da3b471be3413dbd1bb8ce2bf9525cf9826aa37a5acd171ae0`.
The SDK and NuGet compiler experiments have separate provenance; they are not
asserted to be byte-identical builds. Pin the NuGet package and matching source for
implementation work and revalidate the operation inventory on upgrades.

## Immutable source set

| ID | Repository and immutable commit | Release/source role | License and reuse decision |
| --- | --- | --- | --- |
| DN-R | [Roslyn](https://github.com/dotnet/roslyn/tree/1324e1d34a0490454837a22370e75bbaeecffb87) `1324e1d34a0490454837a22370e75bbaeecffb87` | NuGet 5.12.0 source provenance | MIT; consume public packages; selectively port documented algorithms with notices |
| DN-L | [C# language design](https://github.com/dotnet/csharplang/tree/6ff98c92eea1f76b65912a3f122bb2f67e47671b) `6ff98c92eea1f76b65912a3f122bb2f67e47671b` | Version inventory and individual accepted feature specifications | Reference source, not a blanket MIT code donation: `spec/LICENSE.md` contains a Microsoft copyright notice; no repository-wide root license was found at this pin. Link and independently describe semantics; any copied material needs its applicable permission checked |
| DN-S | [C# standard](https://github.com/dotnet/csharpstandard/tree/c81a425cd353e5d904d2dc3fb1c1865bb0d77176) `c81a425cd353e5d904d2dc3fb1c1865bb0d77176` | Base language semantics; supplemented by later feature specifications | Specification text: CC BY 4.0 (`LICENSE`); repository tools: MIT (`LICENSE-CODE`). Preserve the distinction and attribution when adapting examples or tools |
| DN-B | [Runtime](https://github.com/dotnet/runtime/tree/deae2e32bf0e018e09d64597b7c59b62b73bb3ce) `deae2e32bf0e018e09d64597b7c59b62b73bb3ce` | v11.0.0; CoreLib, collections, LINQ, dynamic binding, AOT and ILLink | MIT; port selected portable algorithms/tests, replace CLR intrinsics and OS assumptions explicitly |
| DN-E | [EF Core](https://github.com/dotnet/efcore/tree/9e685c7a52d1a344d133a3d370e458db97417b3f) `9e685c7a52d1a344d133a3d370e458db97417b3f` | v11.0.0 query translation implementation | MIT; architectural/algorithm reference, no runtime dependency |
| DN-Z | [Razor](https://github.com/dotnet/razor/tree/c640a1c848eac3df62e38409800c1544aa61d0f0) `c640a1c848eac3df62e38409800c1544aa61d0f0` | `NET-SDK-11.0.100` source tag; compiler engineering reference | MIT; phases/source mappings/visitor design reference, no renderer dependency |
| DN-U | [ICU](https://github.com/unicode-org/icu/tree/8eca245c7484ac6cc179e3e5f7c1ea7680810f39) `8eca245c7484ac6cc179e3e5f7c1ea7680810f39` | `release-76-1`, version header 76.1; mature portable globalization algorithm/data reference matching the oracle host's installed ICU 76 family, not a claim that ICU 76 is the newest release | Unicode License V3 / `Unicode-3.0`, plus listed third-party notices; carry applicable code and data attribution, do not label this MIT |

The initial Roslyn main snapshot `e164690274becbc5c503382ad1897efc21012bf2` was
used to locate C# 15 implementations, then replaced as the implementation basis by
the verified NuGet source pin. Do not use moving main links as task inputs.

## Source mapping and actual inspection scope

Paths in this table are relative to the immutable repository above. “Inspected”
means relevant implementations and call sites were read; it does not mean every
file in the enclosing directory or every upstream test was executed.

| Evidence | Pin; path and symbols | Inspected behavior | Korda application / direct reuse boundary |
| --- | --- | --- | --- |
| DS-01 | DN-R; `src/Compilers/CSharp/Portable/LanguageVersion.cs`, `CSharpParseOptions` | Stable language selection and version decoding | Pin C# 15; reject preview unless an explicit future profile is selected |
| DS-02 | DN-R; `src/Compilers/CSharp/Portable/CSharpExtensions.cs`, `GetForEachStatementInfo`, `GetAwaitExpressionInfo`, `GetDeconstructionInfo` | Public semantic information for selected pattern members/conversions | Use resolved members; never redo C# overload or awaiter selection in the JS emitter |
| DS-03 | DN-R; `src/Compilers/CSharp/Portable/Operations/CSharpOperationFactory.cs`, `CreateBoundConversionOperation`; `Core/Portable/Operations/OperationInterfaces.xml` | Bound-to-public-operation projection, including union conversions, checked flags and collection construction arguments; stackalloc/pointer/TypedReference forms deliberately project as None | Public semantic adapter plus a closed syntax/semantic whitelist for real projection gaps; SV-07 locally confirms typed None nodes. Unknown shapes get a diagnostic, not omission |
| DS-04 | DN-R; `src/Compilers/Core/Portable/Operations/ControlFlowGraph.cs`, `Create`, `OriginalOperation`, `Blocks` | Executable-body entry points and graph ownership | Build CFG from method/constructor/initializer bodies; retain original structured regions for exceptions and suspension |
| DS-05 | DN-R; `src/Compilers/CSharp/Portable/Compiler/MethodCompiler.cs`, `LowerBodyOrInitializer` | Local rewrite, extension normalization, async-handler rewrite, closure conversion, iterator rewrite, async rewrite, IL generation | Reuse ordering constraints and tests; the CLR pipeline is not a drop-in JS backend |
| DS-06 | DN-R; `Lowering/LocalRewriter/LocalRewriter_CompoundAssignmentOperator.cs`, `TransformCompoundAssignmentLHS`, `VisitInstanceCompoundAssignmentOperator` | Capture receiver/index once; distinguish C# 14 instance compound operators and ordinary assignment | Port location/evaluation-order rules into JS-C03 locations; do not turn `a[i++] += f()` into duplicate reads |
| DS-07 | DN-R; `Lowering/LocalRewriter/LocalRewriter_ObjectCreationExpression.cs`, `VisitObjectCreationExpression`, `VisitWithExpression` | Arguments, parameter ordering, temporaries, constructors and initializers remain distinct | Common C# creation semantics precede specialized JS-object/Props lowering |
| DS-08 | DN-R; `Lowering/LocalRewriter/LocalRewriter_UsingStatement.cs`, `MakeDeclarationUsingStatement`, `MakeExpressionUsingStatement` | Reverse disposal order, early dynamic conversion, null resource handling, async disposal | Port structured cleanup semantics; JS finally is used only after exception search is correct |
| DS-09 | DN-R; `Lowering/LocalRewriter/LocalRewriter_ForEachStatement.cs`, `VisitForEachStatement`, `RewriteEnumeratorForEachStatement` | Array/string/span fast paths, per-iteration capture, enumerator disposal and async enumeration | Retain source semantic distinction between `for` and `foreach`; implement bounded specialized paths |
| DS-10 | DN-R; `Lowering/AsyncRewriter/AsyncRewriter.cs`, `Rewrite`, `VerifyPresenceOfRequiredAPIs`; `RuntimeAsyncRewriter.cs` | Builder/member verification and CLR state-machine choices | C# await protocol and state machine are reused conceptually; CLR runtime-async support is not emitted into JS |
| DS-11 | DN-R; `Lowering/IteratorRewriter/IteratorRewriter.cs`; `Lowering/ClosureConversion/ClosureConversion.cs` | Captured state, delayed execution, state-machine ownership and rewrite inputs | Own JS state-machine records and capture cells, preserving cleanup and fresh enumerator rules |
| DS-12 | DN-R; `Binder/DecisionDagBuilder.cs`, `DecisionDagBuilder_ListPatterns.cs`; `LocalRewriter_SwitchExpression.cs` | Typed tests, input temporaries, decision DAG and lowering handoff | Selective algorithm port for recursive/list/union patterns; Roslyn remains binding/exhaustiveness authority |
| DS-13 | DN-R; `Symbols/Synthesized/Records/SynthesizedRecordEquals.cs`, `SynthesizedRecordCopyCtor.cs`, `SynthesizedRecordGetHashCode.cs` | Record type equality contracts, field equality, copy and hashing synthesis | Explicit synthesis recipes; synthesized members cannot be assumed to have an IOperation body |
| DS-14 | DN-R; `Symbols/Synthesized/SynthesizedUnionCtor.cs`, `SynthesizedUnionValuePropertySymbol.cs` | Union constructors accept identity/reference/boxing conversion to object; generated Value storage | Preserve ordinary union value semantics and boxing; native interop erasure is a separately checked specialization |
| DS-15 | DN-B; `src/libraries/System.Private.CoreLib/src/System/Decimal.DecCalc.cs`, `ScaleResult`, `VarDecMul`, `VarDecDiv`, `InternalRound` | 96-bit coefficient, scale reduction, sticky remainder, round-to-even and overflow | Port arithmetic policy into BigInt-backed Decimal; do not substitute JS Number or an arbitrary decimal package |
| DS-16 | DN-B; `System/Nullable.cs`; `System/Collections/Generic/EqualityComparer.cs` | Nullable presence/boxing, generic equality dispatch and NaN equality distinctions | Generated type dictionaries, nullable representation and explicit boxing helpers |
| DS-17 | DN-B; `System/Threading/Tasks/Task.cs`, `IsCompletedSuccessfully`, continuation state; `ValueTask.cs`, `_obj`, `_token`, `GetAwaiter` | Completed-result fast path and ValueTask source/token variants | Task/ValueTask facade with synchronous completed-await behavior; Promise is an interop transport |
| DS-18 | DN-B; `System/Threading/CancellationTokenSource.cs`, `Register`, `NotifyCancellation`, `ExecuteCallbackHandlers` | Immediate late registration, callback ordering, registration disposal and cancellation exceptions | Single-agent compatible token/source registry; host cancellation is separately bridged |
| DS-19 | DN-B; `src/coreclr/tools/aot/ILCompiler.DependencyAnalysisFramework/DependencyAnalyzer.cs`, `AddRoot`, static/conditional/dynamic dependency processing | Worklist reachability with reason edges and deterministic ordering | Adapt dependency algorithms to JS symbols/helpers/metadata, without RyuJIT or the native runtime |
| DS-20 | DN-B; `src/tools/illink/src/ILLink.Shared/TrimAnalysis/RequireDynamicallyAccessedMembersAction.cs`; `HandleCallAction.cs`, `FlowAnnotations.cs` | Member-preservation requirements and propagation diagnostics | Metadata requirements participate in linking and cache invalidation; unresolved reflection never silently loses members |
| DS-21 | DN-B; `src/libraries/Microsoft.CSharp/src/Microsoft/CSharp/RuntimeBinder/RuntimeBinder.cs`, `Bind`, `BindCore`, `BindCall` | C# dynamic binding uses typed symbols and overload rules, not arbitrary JS property access | Port binder rules against generated descriptors; explicit native dynamic interop remains a different API |
| DS-22 | DN-E; `src/EFCore/Query/QueryCompilationContext.cs`, `CreateQueryExecutorExpression` | Interception -> preprocessing -> translation -> postprocessing -> shaped compilation | Separate stages and explicit typed IR; the method carries an Experimental attribute and is not a stable production dependency |
| DS-23 | DN-E; `QueryTranslationPreprocessor.Process`; `QueryableMethodTranslatingExpressionVisitor.Translate`; relational `SqlExpression` and `RelationalSqlTranslatingExpressionVisitor` | Structured target expressions, type mapping, nontranslated sentinel and diagnostic context | Target mapping and diagnostic design reference; no SQL node types or EF client-evaluation fallback in the general compiler |
| DS-24 | DN-Z; `src/Compiler/Microsoft.CodeAnalysis.Razor.Compiler/src/Language/RazorEngine.cs`, `Process`; `DefaultRazorOptimizationPhase` | Ordered phases, cancellation and feature-owned passes | Reuse compiler engineering pattern; no Razor/Blazor dependency in application output |
| DS-25 | DN-Z; `DefaultRazorCSharpLoweringPhase.cs`, `WriteDocument`; `SourceMapping.cs`; `CodeGeneration/CodeWriter.cs` | Structured writer, source/generated spans, diagnostics and source checksum ownership | Source-origin propagation and writer testing; use standard JS source-map encoding downstream |
| DS-26 | DN-B; CoreLib `System/Text/UTF8Encoding.cs`, `SetDefaultFallbacks`, decode paths; `System/DateTime.cs`, ticks/kind flags and constructor; `System/TimeZoneInfo.Unix.cs`, `TZif_ParseRaw`, adjustment rules | Throw versus replacement encoding fallback; 100 ns ticks plus kind/ambiguous-DST state; explicit timezone transition data | Port data/edge behavior; native TextDecoder/Date are adapters, not complete replacements |
| DS-27 | DN-B; `System.Text.RegularExpressions/.../RegexParser.cs`, `Parse/ScanRegex`; `RegexWriter.cs`, `Write/Emit`; `RegexInterpreter.cs`, `Scan/Backtrack`; `Regex.cs` factory selection | Tree -> opcodes -> interpreter, timeout check during Backtrack, separate symbolic factory for NonBacktracking, optional Compiled fallback | Selected portable no-eval regex route; preserve capture history/options/timeout. Native RegExp is a separately proven specialization |
| DS-28 | DN-B; CoreLib `System/Globalization/CultureData.cs`, `CreateCultureData`; `CultureData.Browser.cs`, `JSGetLocaleInfo`; `src/mono/browser/runtime/globalization-locale.ts`, `normalizeLocale`, `SystemJS_GetLocaleInfo` | Invariant/ICU/NLS branches; browser locale display names use Intl with normalization/fallback and pointer marshalling | Reuse pure locale normalization/display-name algorithm after removing Wasm pointer plumbing; this does not supply full CultureInfo/CompareInfo equivalence |
| DS-29 | DN-U; `icu4c/source/i18n/collationcompare.cpp`, `CollationCompare::compareUpToQuaternary`; `collationiterator.cpp`, `appendCEsFromCE32`, contraction handling; `source/common/normalizer2impl.cpp`, decomposition/reordering | Primary then secondary/tertiary/quaternary weight comparison; variable weights, script reorder, backwards secondary segments, contractions and normalization buffers | Portable C#-to-JS/JS algorithm port plus pinned data pack; Intl shortcuts only after option/data-version conformance. No mandatory ICU/Wasm runtime |
| DS-30 | DN-B; CoreLib `System/Math.cs`, `IEEERemainder`, Round/Clamp families; `System.Runtime.Numerics/.../Complex.cs`, `Abs`, generic Sqrt delegation; `System.Net.Http/.../HttpClient.cs`, `SendAsync` | Remainder midpoint/negative-zero policy; Complex scaling delegates to numeric kernels; request validation occurs synchronously before async Core/buffering/cancellation | Separate mathematical BCL kernels from raw operators; preserve HttpClient call/error timing in host adapters |
| DS-31 | DN-B; `src/coreclr/tools/Common/TypeSystem/IL/ILImporter.cs`, `FindBasicBlocks`, `FindJumpTargets`, EH target checks, worklist import; `ILReader.cs` | Bounded instruction reads, branch/basic-block discovery, EH range/filter validation and pending-block traversal | Port parsing/CFG verification to the selected portable IL frontend/runtime executor; remove CLR TypeSystem/codegen dependencies |
| DS-32 | DN-B; `System.Reflection.Metadata/.../IL/MethodBodyBlock.cs`, `Create`, local-signature/IL/EH decoding; CoreLib `Reflection/Emit/ILGenerator.cs`; CoreCLR `DynamicMethod.CoreCLR.cs`, `CreateDelegate/GetMethodDescriptor` | Tiny/fat method-body validation, typed emitter overloads and dynamic method creation/empty-body checks; actual native compilation is runtime-specific | Direct metadata package use in the .NET build host; portable browser parser/builder facade and shared verified-IR executor. No assumption that CoreCLR's native handle construction works in JS |
| DS-33 | DN-B; `System.Linq.Expressions/.../LambdaExpression.cs`, `Compile` and `Compile(bool)`; `Interpreter/Interpreter.cs`, `Run`; `Interpreter/LightCompiler.cs`, `TryCatchFinallyHandler.HasHandler/FilterPasses`, typed expression dispatch and ByRefUpdater classes | Runtime selects IL compilation or LightCompiler interpretation; interpreter executes typed instruction frames, preserves handler/filter state and explicitly updates byref arguments | Reuse expression factory/dispatch/frame/copy-back algorithms with owned C05 calls and two-pass exception protocol. CLR reflection invocation and CLR filter unwinding are replaced, not copied as if JS supplied them |
| DS-34 | DN-B; `src/coreclr/tools/Common/TypeSystem/Common/TypeDesc.TypeEquivalence.cs`, eligibility/loadability checks; `Ecma/EcmaType.TypeEquivalence.cs`, `ComputeTypeIdentifierData`; `Common/CastingHelper.TypeEquivalence.cs`, `IsEquivalentToHelper/IsEquivalentToDefType`, structure/delegate comparison; `ILCompiler.TypeSystem.Tests/TypeEquivalenceTests.cs` | Explicit TypeIdentifier scope/name or eligible GUID-derived identity; kind/visibility/generic/nesting checks; separate equivalence relation, recursive layout/signature comparison, generic-interface-only equivalence | Port descriptor-level NoPIA equivalence and matching/nonmatching/loadability tests. Preserve canonical type identity separately; metadata equivalence does not supply an OS COM service. Source/test definitions inspected, not executed in this study |
| DS-35 | DN-B; `src/libraries/System.Private.CoreLib/src/System/Reflection/MethodBaseInvoker.cs`, `CheckArguments`, `InvokeWithNoArgs/OneArg/FewArgs/ManyArgs`, `CopyBack` | Argument validation and typed storage, target-exception wrapping, successful-path ref/out copy-back | Source-guided managed reflection adapter with a real C05 catch scope and exact target calls; R2-L13 runs generated callers and target bodies, not a generated port of this CoreLib file |
| DS-36 | DN-B; `src/coreclr/System.Private.CoreLib/src/System/Delegate.CoreCLR.cs`, `Equals`, `CombineImpl`, `RemoveImpl` | Nominal delegate type, actual method/target/context identity, last matching subsequence removal and no-match identity | Own portable delegate representation and invocation lists; R2-L12 exercises real generated method groups/events plus generic and virtual identity |
| DS-37 | DN-B; `src/libraries/System.Private.CoreLib/src/System/String.Manipulation.cs`, exact `Concat` scalar/array/ReadOnlySpan overloads | Scalar empty-operand and one-element-array identity fast paths differ from multi-element array allocation | Exact-member dispatch to identity-preserving managed strings; R2-L15 exposed and fixed array-to-native-string coercion; object/IEnumerable overloads are separate bindings |
| DS-38 | DN-B; [`src/coreclr/jit/codegenxarch.cpp`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/jit/codegenxarch.cpp), `CodeGen::genCodeForNegNot`, `genIntrinsicBitwiseOp` | Floating negation uses an XOR sign mask, separately from integer negation; it is not floating subtraction from zero | Own typed sign-bit lowering and raw-bit storage; preserve NaN sign/payload and signaling state through negation. R2-L17 distinguishes the repaired generated unary operation from the current Single Number-carrier limitation and an isolated RawSingle model |

The abbreviated paths DS-06 through DS-14 are under
`src/Compilers/CSharp/Portable/`; DS-16 through DS-18 are under
`src/libraries/System.Private.CoreLib/src/`.

DS-26/28/30 CoreLib paths use the same prefix. DS-27's full prefix is
`src/libraries/System.Text.RegularExpressions/src/System/Text/RegularExpressions/`.
DS-30 library prefixes are the corresponding Runtime `src/libraries/<library>/src/`
directories. DS-32 metadata prefix is
`src/libraries/System.Reflection.Metadata/src/System/Reflection/Metadata/`.
ICU inspection covered the named algorithms and version/license, not all culture
data or upstream conformance suites. The chosen data-pack identity is explicit;
the host's `libicu*.so.76` alone does not prove every build/data file equals the
source tag. Direct native version queries returned ICU 76.1.0.0, Unicode 16.0.0.0,
CLDR 46.0.0.0 and ICU timezone data 2024b; the OS tzdata file independently reports
2026c. Final globalization oracles must pin their actual data/version and hashes.
DS-33 uses the prefix
`src/libraries/System.Linq.Expressions/src/System/Linq/Expressions/`.

## Upstream tests to adapt, not merely cite

| Source family | Exact upstream entry points | Required adaptation |
| --- | --- | --- |
| C# numeric lowering | DN-R `src/Compilers/CSharp/Test/Emit/CodeGen/CodeGenOperators.cs` | Preserve C# inputs; compare observable output/exception rather than CLR IL snapshots |
| Structs and enums | DN-R `.../CodeGenStructsAndEnum.cs` | Copies, boxed copies, constrained calls, enum widths and invalid casts |
| Captures | DN-R `.../CodeGenClosureLambdaTests.cs` | for/foreach cells, captured this, delegate identity and invocation order |
| Async | DN-R `.../CodeGenAsyncTests.cs`, `CodeGenAsyncSpillTests.cs`, `CodeGenAsyncEHTests.cs`, `CodeGenAsyncMethodBuilderOverrideTests.cs` | Awaiter protocols, spilling, filters/finally and custom builders; replace IL assertions with trace oracles |
| Iterators | DN-R `.../CodeGenIterators.cs`, `CodeGenAsyncIteratorTests.cs` | Laziness, independent enumeration, early disposal and suspension cleanup |
| Decimal | DN-B `src/libraries/System.Runtime/tests/System.Runtime.Tests/System/DecimalTests.cs`, `DecimalTests.GenericMath.cs` | Constructors/GetBits, arithmetic, rounding, scale, formatting and overflow, including provided MemberData rows |
| Value/null/equality | DN-B same directory `ValueTypeTests.cs`, `NullableTests.cs`, `Int32Tests.cs`, `Int32Tests.GenericMath.cs` | Exact generic and boxed semantics; isolate runtime-specific address/layout assertions |
| Collections/LINQ | DN-B `src/libraries/System.Linq/tests/`; collection tests selected by implemented symbol manifest | Deferred execution, comparer use, exception timing and enumerator mutation; no eager JS Array shortcut |

Upstream test *locations and representative definitions* were inspected. This
study ran the bounded probes in [semantic-validation.md](semantic-validation.md),
not the full Roslyn, Runtime, EF Core or Razor suite. Each future implementation
packet must name the selected test methods it ports and the reason for every
platform-specific exclusion. A passing bounded probe is not blanket test reuse.

## Maintenance decisions

Consume Roslyn as a pinned package, keep Roslyn objects inside the frontend adapter,
and publish no internal compiler type in Korda contracts. Store port provenance per
algorithm/test with source SHA, file, license, local changes and an upstream-update
check. Rebase ports deliberately; do not copy unrelated compiler infrastructure.

Use EF Core and Razor as mature engineering references rather than mandatory
dependencies. Use Runtime algorithms only through a symbol-level compatibility
manifest; CoreLib is not a browser binary dependency. Native AOT/ILLink dependency
analysis supplies a proven model for reachability and reflection diagnostics,
not a JavaScript code generator. The candidate compiler output remains ordinary
JavaScript plus declarations, maps and independently trimmable helpers.
