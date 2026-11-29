# Kotlin/JS and JavaScript backend source map

Status: research conclusions for Korda-React-01; implementation contracts are
proposed candidate version 0.2.0. This is a map of inspected implementation and selected
executed fixtures, not a claim that Korda already implements these capabilities.
The capability inventory is [kotlin-parity.md](kotlin-parity.md), the actual
experiments are [kotlin-validation.md](kotlin-validation.md), and the proposed
contracts are [compiler-ir.md](compiler-ir.md) and
[compiler-backend.md](compiler-backend.md).

## Version and provenance

The reproducible baseline is **Kotlin 2.4.21**, Git tag `v2.4.21`, commit
`9180ce6a7a7d3627f88b424717583f28ddca052d`. The official release was published on
2026-10-08; the release API reported `prerelease: false`. Kotlin 2.5 release
candidates were not treated as the stable product baseline. The release archive
`kotlin-compiler-2.4.21.zip` has SHA-256
`7cc140e76daf416a0424a5557f99afd7ca89ebd463ea1101261e3e01c33e75cd`.
The installed compiler was used for the experiments; the compiler repository
was cloned and inspected, but a full compiler bootstrap and its full test suite
were not run. Sources and temporary probes remain outside the document repositories.

Primary version sources:

- [Official release](https://github.com/JetBrains/kotlin/releases/tag/v2.4.21).
- [Immutable Kotlin source tree](https://github.com/JetBrains/kotlin/tree/9180ce6a7a7d3627f88b424717583f28ddca052d).
- [Official release catalogue](https://kotlinlang.org/docs/releases.html).

The release binary is the authority for accepted CLI flags. The moving
[compiler documentation](https://kotlinlang.org/docs/js-ir-compiler.html) described
`-target es2020`, but this installed release rejected that value. The tested
configuration was `-target es2015 -Xes-long-as-bigint`; using BigInt still requires
a host with ES2020 BigInt support. This discrepancy is retained as evidence,
not hidden by substituting a prerelease compiler.

The printer experiment used the separately versioned npm packages
`@babel/generator@8.1.4`, `@babel/types@8.1.3`, and `@babel/parser@8.1.3`.
The [Babel v8.1.4 source release](https://github.com/babel/babel/releases/tag/v8.1.4)
is commit `fea299601299eac3eb60ec645617ce040b7ad3a7`, published 2026-11-27.
Package versions must be resolved independently: `@babel/parser@8.1.4` did not
exist in the registry during this research. The selected package engine range
accepts the locally installed Node 24.22.3.

## Reading conventions

All Kotlin paths below are relative to the immutable source tree above. `JSB`
means `compiler/ir/backend.js/src/org/jetbrains/kotlin/ir/backend/js/` and
`CLI` means `compiler/cli/cli-js/src/org/jetbrains/kotlin/cli/`.
The prefixes are path abbreviations, not alternative repositories.

Evidence terms are precise:

- **Source**: the named implementation was inspected. A test directory alone is
  an inventory of available tests, not a claim they passed here.
- **Local**: the specified experiment ran in this environment; see its `KV` ID.
- **Design**: the C# adaptation is an explicit proposal, requiring product tests.
- **Port**: an algorithm can be selectively translated with provenance and tests.
  It does not mean the Kotlin implementation can be used unchanged for C# semantics.

## Compiler entry, typed IR and phase ordering

| ID | Exact source and symbols | Confirmed behavior and inspection scope | Korda use and local evidence |
|---|---|---|---|
| KS-01 | `CLI/js/K2JSCompiler.kt`; `CLI/pipeline/web/WebCliPipeline.kt`: `K2JSCompiler`, `WebCliPipeline.createCompoundPhase`, `createKlibSerializationPhase`, `JsCliPipeline.createCodeGenerationPhase` | Both files read. The source path selects configuration → frontend → plugin-generated files → FIR-to-IR → KLIB inlining → KLIB serialization. Supplying an included KLIB selects the JS backend pipeline. JS and Wasm have separate backend pipelines. | Adopt a source-to-semantic-artifact stage and a link/emit stage. Do not reuse the Kotlin frontend or introduce Wasm as the ordinary browser execution target. KV-01, KV-03. |
| KS-02 | `compiler/ir/ir.tree/gen/org/jetbrains/kotlin/ir/declarations/IrModuleFragment.kt`; `.../expressions/IrExpression.kt`; `compiler/ir/ir.tree/src/org/jetbrains/kotlin/ir/declarations/IrFunction.kt` | The named files read. A module owns files; expressions carry semantic `IrType`; functions own symbols, type parameters, ordered parameters and bodies. Parameter order includes dispatch, context, extension and ordinary parameters. Visitors and transformations are distinct APIs. | A typed independent IR with explicit symbols, source origins and verified pass invariants. C# managed references, value copies, exception filters and generic statics require additional representations. |
| KS-03 | `JSB/JsLoweringPhases.kt`: first/second phase lowering lists and optimization lowering list | Entire phase-list file read. It explicitly orders validation, inlining and bridges, export adaptation, declaration lowering, coroutine conversion, loops, default arguments, exceptions, type operations, value representation, constructors and final validation. The first phase can inline before KLIB serialization. | Use ordered, named passes with capability preconditions/postconditions. The actual inspected order is expanded below. Korda uses C# ordering, not a literal copy of the Kotlin pass list. KV-01–KV-06. |
| KS-04 | `CLI/pipeline/web/js/JsIrLoweringPipelinePhase.kt`; `JSB/compilerWithIC.kt`: `JsIrLinker`, `JsIrCompilerWithIC.compile`, `lowerPreservingTags` | Lowering pipeline and IC compiler file read. IR symbols are linked, unbound symbols checked, dependencies topologically ordered; cached compilation preserves declaration tags, performs lowerings and generates JS fragments. | Bind exact symbols before code generation. Stable declaration identities and dependency summaries must survive lowering. Missing implementation is a diagnostic rather than a guessed JS call. KV-03. |
| KS-05 | `JSB/transformers/irToJs/IrModuleToJsTransformer.kt`: `generateModule`, `generateProgramFragment` and output-generation paths | Generation entry and output paths inspected. Export models are collected before destructive static lowering; development output is generated before production DCE/optimizations. Granularity choices include whole program, module and file. | Freeze the public ABI before implementation simplification. Produce `.mjs` and `.d.mts` from a common export model, with a separate implementation symbol map. |
| KS-06 | `JSB/transformers/irToJs/IrElementToJsExpressionTransformer.kt`: expression visitor, constant conversion, source attachment | Constant, function and early expression visitor implementations read. BigInt constants are deliberate output cases; `Char` should already have been lowered. Generated nodes carry source information and effect metadata. | Require semantic lowering before AST generation. Printer correctness cannot repair a wrong integer, copy or async representation. KV-01, KV-07. |

The observed Kotlin ordering is relevant because many passes rely on the output
of earlier passes. The following groups summarize the actual ordered list in
KS-03; they are not an assertion that every individual implementation was read:

1. Initial IR validation, inline-cycle checks, JS outlining, `lateinit`, shared
   variables; private inlining and synthetic accessors precede the later full
   inliner, with validation boundaries between them.
2. Constant evaluation, inline-body copying and removing unusable reified export
   bodies; value-class export preparation, default-implementation export
   preparation, suspend export bridges and implicit export marking.
3. Static members, annotations, expect declarations, type aliases and string
   concatenation; callable references, SAM conversion, tail recursion, enums,
   local declaration lifting, inner classes, properties and initializers.
4. Suspend/generator or state-machine transformations and continuation work;
   loops, lazy properties and property accessor conversion; default arguments,
   throwable transformation, varargs, multiple catches and bridges.
5. Type operators, constructors, inline/value-class use and boxing, block
   decomposition, static initialization, calls, name escaping, main-wrapper and
   cleanup, then final IR validation.
6. For production, declaration reachability and removal precede the dedicated
   optimization lowerings and JavaScript AST postprocessing.

This is evidence for an explicitly staged compiler, not evidence that Kotlin
and C# have interchangeable exception, decimal, generic or struct semantics.

## Reachability, incremental compilation, exports and maps

| ID | Exact source and symbols | Confirmed behavior and inspection scope | Korda use and local evidence |
|---|---|---|---|
| KS-07 | `JSB/dce/Dce.kt`: root collection and elimination; `JSB/dce/UsefulDeclarationProcessor.kt`: useful-declaration work queue, constructed classes and virtual dispatch processing | DCE root/removal file read; work-queue and class/override fixed-point sections inspected. Main, exports, tests, initializer effects and external requirements contribute roots. Merely observing direct call syntax is insufficient to remove virtual methods. | Port the graph/fixed-point approach, including reason edges. C# roots additionally include interface slots, generic context, retained reflection, callbacks and lazy type initialization. KV-02. |
| KS-08 | `JSB/optimizations.kt`: `optimizeProgramByIr`, function/class AST postprocessing | File read. DCE precedes the optimization lowerings; AST cleanup follows semantic IR transformations. | Semantic safety first, optional optimizations second. No speculative dropping of a potentially throwing or effectful initializer. |
| KS-09 | `JSB/ic/README.md`; `JSB/ic/CacheUpdater.kt`: `CacheUpdater` dependency/cache update algorithm | README read; cache setup, dirty-file discovery, import/export updates and repeated dependency propagation sections inspected. Per-file direct/inverse dependency metadata and inline-body/import changes affect invalidation. | Two caches: Roslyn-to-IR and IR-to-JS, with independent keys. Cross-module body dependencies must be recorded when inlining is enabled. KV-03 demonstrates changed inline implementation invalidating an unchanged app KLIB. |
| KS-10 | `JSB/ic/HashCalculatorForIC.kt`: configuration hash and declared key lists | Hash computation entry points and compiler/configuration key sections inspected. Compiler version, language version, module kind, granularity and relevant flags affect the cache key. | Include the compiler, runtime ABI, contract version, binding metadata, target profile and emitter adapter in keys. A cache hit must be semantically interchangeable with a clean build. |
| KS-11 | `JSB/tsexport/ExportModelGenerator.kt`; `JSB/tsexport/TransitiveExportCollector.kt` | Export type conversion and transitive collector inspected. Type parameters, nullable types, function types and exported ancestor substitution are explicit. Long/ULong need the BigInt configuration; unsupported typed-array cases produce error types. Non-exported supertype approximation is deliberately separate from internal typing. | Build a separate boundary model. Korda must diagnose an unrepresentable boundary, require a declared adapter, or emit an honest opaque handle; it must not silently generalize internal C# types to `any`. KV-01, KV-04, KV-05. |
| KS-12 | `compiler/fir/checkers/checkers.js/src/org/jetbrains/kotlin/fir/analysis/js/checkers/declaration/FirJsExportDeclarationChecker.kt` | Declaration-kind and export-type checking sections read. Reified inline functions and extension properties have export restrictions; suspend and value-class export are language-version gated. External declarations and export declarations have different purposes. | Separate internal support, import support and export support diagnostics. An export prohibition does not ban that feature inside the program. KV-05. |
| KS-13 | `js/js.sourcemap/src/org/jetbrains/kotlin/js/sourceMap/SourceMap3Builder.kt`; `JSB/SourceMapsInfo.kt` | Builder mapping accumulation/serialization, sources/names/content, ignore-list and Base64-VLQ sections read; map configuration file read. Duplicate/adjacent mappings are normalized. | Use a mature printer's maps and retain original C# source origins through IR. Never invent positions for synthesized code. Compose maps through bundlers. KV-02, KV-07. |
| KS-14 | `core/language.version-settings/src/org/jetbrains/kotlin/config/LanguageVersionSettings.kt`: `LanguageFeature` | Relevant released/experimental feature entries inspected from the pinned Git object. Context parameters, suspend export and value-class export are enabled in 2.4. Suspend-lambda export, full value classes and certain interface-export features still have `sinceVersion = null`. Star-projection and annotation-class export entries target 2.5. | Record the released compiler's feature gates. A feature present in the source tree is not automatically part of the stable 2.4 surface. KV-04–KV-06. |

## Standard library and host boundary

| ID | Exact source and symbols | Confirmed behavior and inspection scope | Korda use and local evidence |
|---|---|---|---|
| KS-15 | `libraries/stdlib/js/runtime/longAsBigInt.kt`: arithmetic, shifts, signed/unsigned conversions | BigInt-backed arithmetic and masking implementation inspected. Signed operations use `BigInt.asIntN(64, ...)`; shifts preserve fixed-width semantics. | Reuse the representation idea. C# checked overflow, division overflow and unsigned rules require their own helpers and .NET differential oracles. KV-01, KV-06. |
| KS-16 | `libraries/stdlib/js/runtime/coroutinesInteropJs.kt`: Promise/generator conversion; `libraries/stdlib/js/src/kotlin/Promise.kt` | Both files read. Promise interoperability is an adapter over coroutine execution; JavaScript Promise is declared as an external class. | Keep C# Task/ValueTask and native Promise as separate abstractions; explicit conversion belongs to JS-C06. Kotlin's suspend machinery is not a replacement for C# awaiter semantics. KV-01. |
| KS-17 | `libraries/stdlib/js/runtime/collectionsInterop.kt`: collection conversion, read-only live views, `Proxy` support | Collection-to-host and host-to-collection adapter sections read. Copying conversions and live wrappers coexist; live list views may use a Proxy. | Give each collection boundary a documented copy/view/ownership rule. No blanket zero-overhead or identity-preserving claim. KV-04. |
| KS-18 | `libraries/stdlib/js/src/kotlin/collections/HashMap.kt`, `InternalHashMap.kt`, `LinkedHashMap.kt` | HashMap implementation and related organization inspected. Equality/hash behavior and null handling are semantic runtime responsibilities; linked collections preserve iteration order. HashMap carries upstream GWT attribution. | .NET `Dictionary`/`HashSet` require comparer and mutation semantics. Native JS `Map` is an external binding, not a transparent implementation of every C# dictionary. KV-01, KV-06. |
| KS-19 | `libraries/stdlib/js/src/kotlin/reflect/KClass.kt`, `KClassImpl.kt`, `KClassesImpl.kt` | `KClass` and implementation read. `simpleName`, instance checks and class identity have implementations; `qualifiedName` is unsupported. Some additional reflection properties remain experimental. | Kotlin/JS does not supply JVM reflection in the browser. Korda can exceed this baseline using generated C# metadata and reachability-aware reflection; there is no reason to ban all C# reflection. KV-06. |
| KS-20 | `libraries/stdlib/js/test/text/RegexJsTest.kt`; `libraries/stdlib/test/text/RegexTest.kt`; `libraries/stdlib/test/collections/SequenceTest.kt`; `libraries/stdlib/test/coroutines/SequenceBuilderTest.kt`; `libraries/stdlib/js/test/core/PromiseTest.kt`; `libraries/stdlib/js/test/reflection/KClassTestJs.kt` | Test paths verified. This is a test-source inventory; the full suites were not executed. Common and platform tests coexist. The local suite exercised regex groups, laziness, UTF-16, collection equality, integer boundaries and reflection separately. | Import the applicable fixture *ideas* and data with license records, then use .NET as the semantic oracle. Kotlin-specific regex or numeric expectations cannot define C# compatibility. KV-06. |

## Build, ecosystem and test-source map

| ID | Exact source and symbols | Confirmed behavior and inspection scope | Korda use and local evidence |
|---|---|---|---|
| KS-21 | `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/ir/KotlinJsIrLink.kt`: `KotlinJsIrLink`, `contributeAdditionalCompilerArguments`, `usingCacheDirectory` | Entire file read. Link inputs are KLIB modules rather than source files. Development mode enables the compiler's own backend cache; external transpilation can be delegated. | Separate MSBuild compile and link tasks; development cache and production reachability are distinct workflows. KV-03 tested the compiler cache directly, not the Gradle task. |
| KS-22 | `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/npm/KotlinNpmResolutionManager.kt`: `ResolutionState`, preparation and installation | State machine and task coordination read. Configuration-time resolvers and execution-time resolution results are deliberately separate. npm inter-project and external dependencies are resolved through a dedicated service. | NuGet binding assemblies and npm runtime dependencies need explicit coordinated metadata and lockfiles. The C# compiler should not become an ad hoc npm resolver. |
| KS-23 | `libraries/tools/kotlin-gradle-plugin/src/common/kotlin/org/jetbrains/kotlin/gradle/targets/js/ir/ConfigureKotlinPlaywrightTestRunner.kt` | Entire file read. Browser runners cover Chromium, Firefox and WebKit; test tasks depend on browser installation and carry per-runner configuration. The file retains TODOs about independent test runs. | Normal CLI and browser testing is a product requirement. Korda's JS-C12 tooling uses ordinary Node/Vite/Playwright processes. This research did not run the Kotlin Gradle browser test workflow. |
| KS-24 | `js/js.translator/testData/typescript-export/js/value-classes/value-classes.kt`, `value-classes__main.ts`; corresponding `collections/collections.kt`, `collections__main.ts` | Exact upstream Kotlin and TS assertion files were compiled and run unmodified. Value-class use in external declarations emitted an experimental warning. Collection fixture carries `SKIP_DCE_DRIVEN`, so the local execution intentionally used the non-DCE output. | A concrete example of compiler-generated JS and `.d.ts` checked together against real TypeScript consumers. Both original `box()` functions returned `OK`; TS 6 strict checking passed. KV-04. |
| KS-25 | `js/js.translator/testData/box/dce/removeUnusedOverride.kt`; `.../box/incremental/inline.kt`, `inlineLambda.kt`, `defaultArguments.kt`, `coroutines.kt`; `.../box/esModules/export/`; `.../typescript-export/js/long-type/` | Test files/directories verified in the pinned Git tree; long-type source inspected, but not executed. The long fixture contains diagnostic markup, an ignored JS backend and a tracked ULong/array limitation; it cannot be counted as a passing CLI test. | Port test families for dispatch, inline-body invalidation, module exports and boundary typing. Preserve skip/diagnostic metadata rather than quoting a directory as a pass result. KV-02/03 are independent local probes. |
| KS-26 | `compiler/testData/codegen/box/contextParameters/`, `.../coroutines/`, `.../js/MultiDollarInterpolation.kt`; `WebFrontendPipelinePhase` and common-source CLI options | Feature test paths and released feature flags verified. Common Kotlin code and target-specific actual declarations were compiled for JVM and JS in the local experiment. | Shared C# business logic requires two real target compilations and a portable API closure; it is separate from merely sharing DTO definitions. KV-08. |
| KS-27 | `libraries/stdlib/src/kotlin/time/Clock.kt`, `uuid/Uuid.kt`; `libraries/stdlib/js/src/kotlin/time/InstantJs.kt`, `uuid/UuidJs.kt`, `io/encoding/Base64Js.kt`, `concurrent/atomics/Atomics.js.kt` | Clock/Uuid declaration gates and the named JS implementations read. Clock is stable since 2.3, Uuid since 2.4. JS wall time comes from Date milliseconds; secure UUID randomness requires host `crypto.getRandomValues`. JS atomic classes remain experimental and use ordinary field operations with no atomic synchronization. | Date/Guid/encoding/atomic compatibility needs explicit .NET and host semantics. Kotlin's single-agent atomic implementation is not evidence that all JS hosts lack workers/shared memory. Nine focused stdlib assertions passed, KV-11. |
| KS-28 | `libraries/stdlib/js/src/kotlin/text/regex.kt`; `libraries/stdlib/js/src/kotlin/random/PlatformRandom.kt` | Regex constructors/options, matching and lazy find-all sections read; random platform file read. Regex uses JS RegExp with Unicode flags and JS pattern rules. Default random seeds a Kotlin PRNG from Math.random. | A C# Regex engine/adapter must preserve its own syntax/options/timeouts; cryptographic randomness uses a separate host contract. KV-06 tests a simple regex, not .NET regex equivalence. |
| KS-29 | `libraries/stdlib/js/src/kotlin/annotationsJs.kt`: `JsModule`, `JsNonModule`, `JsQualifier`, `JsSymbol`, `JsNoRuntime` | Relevant annotation declarations and contracts read. File-level versus declaration-level module mappings differ. `JsSymbol` and `JsNoRuntime` carry experimental markers despite their SinceKotlin versions. | Import-kind, qualifier, native identity and runtime-type-test policies must be explicit data. KV-12 compiled and ran real native ESM and Node imports, including an informative incorrect-default-import failure before correction. |

The Kotlin Wrappers generator, npm declaration provenance, React source and
binding test map are owned by [typescript-sources.md](typescript-sources.md) and
[npm-validation.md](npm-validation.md). Their evidence does not replace the
compiler/runtime baseline above.

## JavaScript printer reuse

All following paths are relative to Babel commit
`fea299601299eac3eb60ec645617ce040b7ad3a7`.

| ID | Exact source and symbols | Confirmed behavior | Reuse decision |
|---|---|---|---|
| BS-01 | `packages/babel-generator/src/index.ts`: `generate`; `src/printer.ts`: `Printer` | `generate` creates options, optional source-map state and the printer. The public generation entry was read and exercised. | Directly consume the pinned MIT npm generator in a build-time process. Do not port a new general JavaScript printer for the first implementation. |
| BS-02 | `packages/babel-generator/src/source-map.ts`: `SourceMap`, `mark`, source-content/input-map handling | Relevant constructor and mapping implementation read. It uses trace/gen mapping packages, tracks file/line/column/name and accepts original source content. | Feed C# locations through an isolated adapter. Use ordinary v3 maps, with range mapping disabled unless the toolchain contract explicitly changes. KV-07. |
| BS-03 | `packages/babel-generator/src/node/parentheses.ts`: precedence table, `BinaryLike`, expression-context handling | Precedence/context sections read. Parenthesis insertion includes associativity, exponentiation, object bodies and syntactic contexts; it is more than joining operator strings. | Use the mature printer rather than handwritten concatenation. Six untouched upstream input/output fixtures matched exactly. KV-07. |
| BS-04 | `packages/babel-types/src/definitions/core.ts`; installed public type/build API | Builder validation exercised. In Babel 8, `BigIntLiteral.value` uses a native JavaScript `bigint`; the initial string-valued construction was rejected. | Korda's wire AST encodes BigInt as a decimal string and hydrates inside the adapter. Preserve negative zero, NaN and infinities with explicit tags too. Never serialize provider AST objects as the core contract. |
| BS-05 | `packages/babel-plugin-transform-modules-commonjs/src/index.ts`; corresponding AMD/UMD `src/index.ts`; `packages/babel-helper-module-transforms/src/get-module-name.ts` | CommonJS transform entry, header/import rewrites, AMD wrapper/dynamic import entry and UMD wrapper/global mapping inspected. All use shared module rewrite infrastructure. Babel 8's `moduleId` belongs to plugin options, not top-level core options. | Optional format adapters use pinned mature transforms, with explicit import-interop policy. CJS, AMD and UMD each passed four import/export/live-value assertions; CJS transformation preserved the C# mapped stack. KV-10. |

The format experiment used `@babel/core@8.1.4`,
`@babel/plugin-transform-modules-commonjs@8.1.4`,
`@babel/plugin-transform-modules-amd@8.1.4` and
`@babel/plugin-transform-modules-umd@8.1.2`. These packages are optional for
non-ESM output; ordinary ESM printing needs only the generator adapter. The same
generator also produced `.d.mts` declarations whose positive and negative
consumers passed TypeScript 6 and 7 (KV-09).

## Reuse, porting and license obligations

Kotlin compiler files cited above normally use **Apache-2.0**, with per-file
copyright headers and the repository license. This does not make every file
in the repository Apache-only: `js/js.ast/License.txt` and the
`JsToStringGenerationVisitor.java` header preserve the **Dart BSD** provenance,
and collection implementations retain **GWT** attribution. Babel packages used
here are **MIT**. A future port must record the exact source file, commit,
license/header, modifications and applicable upstream tests in JS-C15.

The selected implementation strategy is selective:

- **Direct dependency:** Roslyn for source semantics, Babel generator for final
  text/maps, actual npm packages for runtime libraries. Their unstable internal
  data structures do not enter the core IR or binding IR.
- **Algorithm adaptation:** typed passes, inline dependency tracking, class-aware
  DCE fixed points, export models and cache invalidation from Kotlin; these are
  reimplemented in C# around C# semantics and tested against .NET.
- **Potential small source port:** a narrowly identified utility or fixture only
  after its license and adaptation are recorded. There is no blanket commitment
  to copy all of `backend.js`.
- **Independent implementation required:** managed references, struct copies,
  C# checked arithmetic, decimal, exception filters, Task/awaiter semantics,
  generic static state, precise overload identity, .NET-compatible BCL behavior
  and the Korda artifact/ABI format.

Kotlin's compiler and Gradle ecosystem are JVM/Kotlin implementations. Depending
on their whole backend would introduce a second compiler runtime and Kotlin IR
semantics at the heart of a .NET compiler. Their value here is the verified
architecture, algorithms and test catalogue. A literal backend transplant was
not selected, and no temporary source copy is part of the formal deliverable.

## Remaining product validation obligations

The experiments establish feasibility of the selected mechanisms, not full
Korda acceptance. Product tasks must run .NET differential suites, full emitted
ABI typechecking, clean/incremental equivalence, browser/Node tests and compiler
performance measurements. New language-version support requires a fresh review
of `LanguageFeature`, export checks, lowerings and real release binaries; a
moving documentation page or a test directory is insufficient evidence.
