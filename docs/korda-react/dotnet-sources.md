# C# and .NET source basis

Status: proposed research conclusions; version 0.1.0; contracts JS-C01, JS-C02,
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
| DS-03 | DN-R; `src/Compilers/CSharp/Portable/Operations/CSharpOperationFactory.cs`, `CreateBoundConversionOperation`; `Core/Portable/Operations/OperationInterfaces.xml` | Bound-to-public-operation projection, including union conversions, checked flags and collection construction arguments | Public semantic adapter; closed coverage switch rejects an unmapped operation |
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

The abbreviated paths DS-06 through DS-14 are under
`src/Compilers/CSharp/Portable/`; DS-16 through DS-18 are under
`src/libraries/System.Private.CoreLib/src/`.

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
