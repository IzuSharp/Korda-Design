# TypeScript, Kotlin Wrappers and React source map

Status: maintained research conclusions for Korda-React-01; contract inputs for
JS-C06–JS-C09, version 0.2.0. The observations below are source reads and bounded
local experiments. They do not accept a production Korda compiler or a complete
npm binding catalogue.

## Verified upstream baseline

Versions were queried from the official GitHub release records and npm metadata
on 2026-11-29. Release numbers do not imply that every API in a package is stable.

| Upstream | Fixed source or package | License and observed role |
| --- | --- | --- |
| TypeScript JavaScript compiler | `v6.0.3`, `050880ce59e30b356b686bd3144efe24f875ebc8` | Apache-2.0; stable public Program/Checker/Printer API, suitable for the default binding extraction adapter |
| TypeScript native compiler | `v7.0.2`, `1e4744d68260a7cb91b62b12edc3f6a2187faaf1` | Apache-2.0; stable Go CLI; native sources reside under `tsc/` in the main TypeScript repository |
| TypeScript npm native package | `typescript@7.0.2`, installed under the research-only alias `ts7` | Its public root exports version information. `unstable/sync` and `unstable/async` expose a useful but explicitly unstable snapshot/checker API |
| Kotlin Wrappers | `2026.11.5`, `8b01510fcad3e6dc985fdc759f5f52e3a9ca3f40` | Apache-2.0; real external declarations, independent packages, Props and maintained generation extensions |
| Karakum | `v1.0.0-alpha.133`, `64c35307615e4a8b45af736cbb1a2c6afbf8861c` | Apache-2.0; actively used generation infrastructure, still an alpha release; source and test reference rather than a mandatory Korda dependency |
| React | `v19.3.1`, `61aa00df822d0eb76d0362eb8b6fdd3527693efe` | MIT; unmodified actual runtime and JSX runtime |
| React declarations | `@types/react@19.3.3`, `@types/react-dom@19.3.0` | MIT; declaration input, independently versioned from runtime |
| TanStack Query core | `@tanstack/query-core@5.108.4` | MIT; actual conditional generics, typed query functions/results, cancellation and cache runtime |
| Radix Dialog | `@radix-ui/react-dialog@1.3.1` | MIT; actual component Props, inherited DOM attributes, callbacks, ref composition and portals |
| Node runtime selected for validation | `v24.22.3`, commit `e63cab040c09d43ceef8cb35508c40044614e906` | MIT and bundled third-party notices; actual installed runtime and matching official versioned API documentation |

The [TypeScript 7 announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)
distinguishes the stable native tool from its pending stable embedding API.
The [typescript-go README](https://github.com/microsoft/typescript-go/blob/main/README.md)
now directs work to `microsoft/TypeScript`; its staging repository is archived.
Do not build a long-lived integration against an assumed active staging branch.
The latest npm stable tags observed were TypeScript 7.0.2 and React 19.3.1;
TypeScript 7.1 beta was not selected as the baseline.

The native npm package records `gitHead` `2bd066d87f5bafd315be9f40889d0a60b9e58e0b`.
Fetching that object from the current TypeScript repository failed (`not our ref`).
Consequently the source tag and package are recorded separately. The executed
package is identified by its exact version and package-lock integrity, not falsely
claimed to have been built locally from the inspected tag. The production
dependency acquisition task must reconcile this provenance or build the chosen
adapter from an explicitly pinned source revision.

## TypeScript paths and actual call relationships

Source links in this section use immutable revisions. The default extractor uses
public interfaces rather than depending on checker-private object layouts.

| Source | Inspected symbols and relationship | Korda reuse decision |
| --- | --- | --- |
| [TS6 `src/compiler/program.ts`](https://github.com/microsoft/TypeScript/blob/050880ce59e30b356b686bd3144efe24f875ebc8/src/compiler/program.ts) | `createProgram`, compiler host, module/declaration loading, `getTypeChecker` | Call the actual compiler as an isolated build tool; do not implement npm resolution using string matching |
| [TS6 `src/compiler/checker.ts`](https://github.com/microsoft/TypeScript/blob/050880ce59e30b356b686bd3144efe24f875ebc8/src/compiler/checker.ts) | Export-symbol resolution, `getTypeAtLocation`, `getTypeOfSymbolAtLocation`, `getPropertiesOfType`, signatures, aliases, conditional and mapped-type instantiation | Preserve the checker result as a normalized type graph; do not serialize TS object IDs as stable identities |
| [TS6 `src/compiler/types.ts`](https://github.com/microsoft/TypeScript/blob/050880ce59e30b356b686bd3144efe24f875ebc8/src/compiler/types.ts) | Public symbol/type flags, declaration shapes and TypeChecker contract | Pin the adapter version; convert into Korda-owned IDs, source spans and semantic kinds |
| [TS7 `tsc/internal/compiler/program.go`](https://github.com/microsoft/TypeScript/blob/1e4744d68260a7cb91b62b12edc3f6a2187faaf1/tsc/internal/compiler/program.go) | `NewProgram`, checker pool, per-file checker acquisition, `Emit`, work-group parallel emission, deterministic result collection | Study concurrency and isolation. A C# backend cannot reuse TS checking to supply C# semantics |
| [TS7 checker exports](https://github.com/microsoft/TypeScript/blob/1e4744d68260a7cb91b62b12edc3f6a2187faaf1/tsc/internal/checker/exports.go) | `GetPropertiesOfType`, `GetResolvedSignature`, `GetApparentType` | Source-level Go integration is feasible, but it owns an internal API maintenance burden |
| [TS7 printer](https://github.com/microsoft/TypeScript/blob/1e4744d68260a7cb91b62b12edc3f6a2187faaf1/tsc/internal/printer/printer.go) | `NewPrinter`, `EmitSourceFile`, `Write`, source-map emission | Mature printer reference; not selected as a stable in-process C# library |
| [TS7 API tests](https://github.com/microsoft/TypeScript/tree/1e4744d68260a7cb91b62b12edc3f6a2187faaf1/tsc/_packages/native-preview/test) | Snapshot disposal, project loading, symbol/type queries, source-file handles, sync/async behaviour | Reuse scenarios for adapter conformance; local experiment tested the shipped unstable API separately |
| [TS conformance tests](https://github.com/microsoft/TypeScript/tree/050880ce59e30b356b686bd3144efe24f875ebc8/tests/cases/conformance) | Conditional/mapped types, overloads, module resolution, JSX, declaration emit | Port relevant fixtures and their expected diagnostics subject to source attribution; the complete upstream suite was not run |

The selected stable extraction path is `package resolution → Program → exported
symbols → aliases → instantiated types/signatures → normalized Korda graph → C#
declarations + binding manifest`. Printed type strings are diagnostics only.
They are not the semantic representation. Recursive types must be interned before
descending into their children.

## Kotlin Wrappers: actual generation, not an assumed universal generator

At the fixed Wrappers revision, `gradle/libs.versions.toml` pins Kotlin 2.4.21,
Karakum alpha.133 and Seskar 4.66.0. `gradle/jspkg.versions.toml` still selects
TypeScript `^6.0.3` and React/React DOM `^19.3.1`. A matching release of the wrapper
catalogue does not imply that the generator is stable or lossless for all TS types.

Two real generation paths coexist:

1. `kotlin-react-dom/karakum/build.gradle.kts` selects the repository's
   `karakum.react-dom-declarations` convention. That convention invokes
   `karakum.react.generateKotlinDeclarations` from **generatorlegacybuild** on
   `@types/react/index.d.ts` and `@webref/events/events.json`.
2. `kotlin-node/karakum/build.gradle.kts` uses the external Karakum Gradle plugin.
   Its `main.kt` registers library-specific plugins, injections, annotations,
   naming and inheritance rules. Plugins query the real TypeScript checker when
   resolving aliases and declarations.

The legacy React converter contains explicit text normalization and exclusions.
It is evidence of maintained domain-specific knowledge, not an appropriate
universal parser for Korda. The new generator has a real Program and service
context, but its general union and conditional-type fallback currently emits
`Any`/`Any?` with a comment. **Korda must not inherit that fallback.** It conflicts
with the strong-type requirement. Use closed conditional specialization,
discriminated unions, named literal types, verified projections and explicit
unresolved diagnostics instead.

| Immutable source root | Inspected files | Transferable mechanism |
| --- | --- | --- |
| [Wrappers](https://github.com/JetBrains/kotlin-wrappers/tree/8b01510fcad3e6dc985fdc759f5f52e3a9ca3f40) | `kotlin-react/src/jsMain/kotlin/react/{Props,FC,ReactNode,ChildrenBuilder,PropsWithChildren,useState,RefCallback}.kt` | External Props, actual component-function identity, independent hooks, native React types; translate the experience into C# rather than copying Kotlin syntax |
| Same | `kotlin-react/src/jsMain/kotlin/react/jsx/runtime/jsx.kt` | `key` extraction, copying when needed, child normalization and JSX runtime selection; reference its behaviour and review its allocation costs |
| Same | `kotlin-react/src/jsTest/kotlin/react/{PropsTest,ChildrenTest}.kt` | Composition and zero/one/many child scenarios. Korda defines explicit scalar versus collection semantics instead of silently collapsing a supplied collection |
| Same | `build-logic/generatorlegacybuild/src/main/kotlin/karakum/react/{Generator,Converter,TypeConverter}.kt` | Maintained DOM/event corrections and provenance; do not copy text substitutions as the semantic frontend |
| Same | `kotlin-node/karakum/src/jsMain/kotlin/wrappersgenerator/node/main.kt` and `plugins/{convertConflictingEntityNames,convertOmittedTypeAlias}.kt` | Ordered extension points, original symbol identity, naming conflicts and constrained library corrections |
| Same | `kotlin-browser/src/webMain/generated/web/dom/Document.kt`; `kotlin-web/src/webMain/kotlin/web/events/EventTarget.kt`; `kotlin-web/src/webMain/generated/web/abort/AbortSignal.kt` | Typed native DOM declarations, event types and explicit AbortController subscription cleanup. Browser/web shared declarations use webMain at this pin; React's corresponding sources still use jsMain. Experimental Web API markers are retained |
| [Karakum](https://github.com/karakum-team/karakum/tree/64c35307615e4a8b45af736cbb1a2c6afbf8861c) | `karakum/src/jsMain/kotlin/io/github/sgrishchenko/karakum/generate.kt` | Program construction, import/namespace analysis, plugin setup, traversal, rendering, generated-file conflict handling |
| Same | `extension/plugins/{TypeScriptPlugin,DeclarationMergingPlugin,MappedTypePlugin,convertUnionType,convertConditionalType}.kt` | Checker service and declaration merging are useful patterns; lossy general fallbacks are explicitly rejected |
| Same | `karakum/src/jsTest/resources/` and `src/jsTest/generated/` | Input/output fixtures and independently testable generation extensions; fixtures were inspected, not reported as an executed full upstream suite |

## React source and the Props lowering boundary

The [React JSX element implementation](https://github.com/facebook/react/blob/61aa00df822d0eb76d0362eb8b6fdd3527693efe/packages/react/src/jsx/ReactJSXElement.js)
is the source of the following decisions, also exercised locally:

- `jsxProd(type, config, maybeKey)` can retain a fresh `config` object when it
  contains no `key`. If a key is in `config`, React copies non-key properties.
- React 19 reads the ref from `props.ref`; a compiler must not apply React 18's
  special-ref assumptions to the current contract.
- Development React freezes the element and its Props. Reusing an ordinary C#
  mutable object as the JSX argument would therefore change observable behaviour.
- `jsx` is a compiler target with a fresh-object expectation. Arbitrary repeated
  calls with the same previously exposed object need a snapshot path.

Therefore the compiler emits `key` as the separate JSX-runtime argument while
preserving the source evaluation order, and emits fresh object literals for
initializer expressions. General Props composition is shallow and ordered;
callback and object identity are preserved unless a semantic adapter is required.
No React element, Fiber, scheduler or renderer is reimplemented.

The moving React `createElement` reference page still contained older separate-ref
wording when inspected. The pinned 19.3.1 implementation and actual runtime tests
are the authority for current ref behavior. Development React also creates a
non-enumerable key warning getter; the production and development assertions are
therefore intentionally different.

Node's [versioned filesystem API](https://nodejs.org/docs/v24.22.3/api/fs.html)
and [fixed source revision](https://github.com/nodejs/node/tree/e63cab040c09d43ceef8cb35508c40044614e906)
anchor the selected host baseline. The local test exercised Promise filesystem
calls and AbortSignal, EventEmitter receiver/removal identity, Buffer shared
subarray storage and async stream consumption. `@types/node@24.19.4` is a
separately pinned declaration input; matching the major version does not prove
that every runtime API is covered by that declaration release.

At that Node revision, inspected `lib/internal/fs/promises.js` uses `checkAborted`
and `handleFdClose` around `readFile`; `lib/events.js` dispatches listeners with the
emitter receiver; `lib/buffer.js` constructs a FastBuffer view over the original
ArrayBuffer in `Buffer.prototype.subarray`. These implementations explain the
corresponding native observations; they are not replaced by Korda implementations.

The current API denominator also includes Activity, useEffectEvent, ViewTransition,
transition types and Fragment refs, not just older Counter-era APIs. The
[React 19.3 release](https://react.dev/blog/2026/09/09/react-19-3) distinguishes
stable APIs from platform-specific runtime capabilities. Binding availability is
not proof that a particular browser implements View Transitions.

## Alternatives and maintenance ownership

| Alternative | Decision and evidence |
| --- | --- |
| Direct TS6 public API | Default binding extractor now: real Checker, official stable API, same version used by current Wrappers; package and input hashes are pinned |
| TS7 stable CLI | Mandatory independent typecheck of generated declarations and representative consumers; successfully exercised against the same positive and negative fixtures |
| TS7 unstable embedding API | A viable private adapter candidate, actually exercised. It is not relabelled stable. Keep it behind the same normalized protocol and exact package pin |
| Forked/source-integrated Go checker | Technically possible with inspected internal exports. More maintenance and build provenance responsibility; no need to fork merely to obtain capabilities already verified in the public TS6 adapter |
| Port checker to C# | Rejected as the default: duplicates a large evolving language implementation and its conformance burden without supplying C# runtime semantics |
| Convert `.d.ts` text with regex | Rejected: aliases, declaration merging, conditional instantiation, module conditions and overloads require semantic resolution |
| C# → TS as the semantic solution | Rejected: TS erases types and cannot repair C# numeric, value-copy, identity or exception semantics. TS output remains an optional diagnostic/interop artefact after C# lowering |

Keep source provenance, copied-file notices and behavioural test lineage with each
future adaptation. Package-level Apache/MIT labels are an initial inventory; a
source-copy task must also inspect file headers and bundled third-party notices.

## Round-two source and package additions

The version-specific evidence and connected source-compilation limits are in
[npm-round2-validation.md](npm-round2-validation.md); the exact semantic interfaces
are in [public-contracts-ecosystem.md](public-contracts-ecosystem.md). The first-round
source observations above remain historical evidence, not expanded runtime claims.

The inspected Wrappers `kotlin-node` and `kotlin-typescript` Karakum package locks
resolve TypeScript 6.0.3. Karakum alpha.133 `gradle.properties` selects
TypeScript `^6.0.3` and Wrappers 2026.11.2. The separately released Wrappers
2026.11.5 selects its own versions. A wrapper module/group name mentioning TS7
does not establish that its generator embeds a stable TS7 Checker API.

Additional targeted TypeScript algorithms were read at the fixed TS6 SHA:
`checker.ts:isValidNumberString`, `isValidTypeForTemplateLiteralPlaceholder`,
`inferTypesFromTemplateLiteralType`, `inferFromLiteralPartsToTemplateLiteral`,
and `utilities.ts:isValidBigIntString`. The bounded membership adaptation was
compared with the actual Checker on 186 inputs. That is literal-membership
evidence, not a port of symbolic TypeScript inference. Separate accessor
`getTypeOfAccessors`/`getWriteTypeOfAccessors` semantics are obtained through the
public getter-return/setter-parameter APIs.

React Compiler is independently pinned to `babel-plugin-react-compiler@1.0.0`,
MIT, source `5c15c1cd3442f28044217703b5625f98c40042ee`. The inspected
[Program entry point](https://github.com/facebook/react/blob/5c15c1cd3442f28044217703b5625f98c40042ee/compiler/packages/babel-plugin-react-compiler/src/Entrypoint/Program.ts)
contains `findFunctionsToCompile`, `getReactFunctionType`,
`applyCompiledFunctions` and `OPT_OUT_DIRECTIVES`. Its actual inference fixtures
cover components with Hook calls, JSX and skipped opaque functions. R2-N09 records
the measured stale-state counterexample when an opaque managed dispatcher is
forced through memoization. Successful transformation alone does not prove
compatible component semantics.

The following npm artifacts are original installed inputs, not vendored bindings
or a claim to have built their tarballs from an inspected source checkout. Their
package licenses are MIT; file/bundled notices still require review before any
source adaptation. Package identity and integrity remain distinct from optional
registry gitHead metadata.

| Package | Exact version | Registry artifact integrity |
| --- | --- | --- |
| `@mui/material` | `9.6.0` | `sha512-9nWGE9z2fqHBbf66jrC++VyoK74Hpts7g1k95yCOTHhY6mib4YnYYX74vILoJEapCpfZ6gNNa8EE5jLF9Xhefg==` |
| `antd` | `6.7.2` | `sha512-pOYblXwhVNTUMpRcp2765YYW4i8aq8s3SOZYlP0I/ALI7l9zynXCfofLn+oaEezQeZlvFQFJXXmzK4qr0dXHLw==` |
| `@tanstack/react-router` | `1.170.46` | `sha512-ez1iNIhsPjGlaDHg3BXWs67EWVIYzB2tbopEHYDESdkO7owgkGb5de52+5Kv2v1fxdkggcNzo35bdk4arTVGQw==` |
| `@tanstack/react-table` | `9.3.1` | `sha512-E6Ya5TnY6EaGyZYIUqig/29Lr/gJSAubQkLJFqiWkUl5nRCr0Xr9hvJot+NiRTtG+TzGxHTiqUW3bnLtQxlHug==` |
| `react-router` | `8.5.3` | `sha512-oPYDMFH4CFeJ8n2dKvKHPAByYQhEikuvUf6OruNMuxgrq2hvZn7jz0cO/IdFW//EH1a/Vcwi84v405B2Q/gxTw==` |
| `zustand` | `5.1.0` | `sha512-ciJZlP48M1PTQbVQq81CGVFxHTLpZNrFjKqwjtCU34AWuXTZT/jrF3p9+fI84Cf1eSCMLapxqBy/SNTfwOBuqA==` |
| `@reduxjs/toolkit` | `2.15.0` | `sha512-tHrFdR/AAbhhnL0/D3Abu60mAeyRqMAaq3pMeIKWRFWpzZek9LbGKk9J2U+Cl43FixzEDaYKk3zUoK7sFl98FA==` |
| `react-hook-form` | `7.92.0` | `sha512-O5ILyY5fYHN7N13Pfxpe55KboyNFsJdM03BHpshQkClJd8raugiAUGY7VjifITrfhVxyx81ko25azXCoayhf1w==` |
| `zod` | `4.6.7` | `sha512-g8W2D2kU6a8untc053fX1uVBKzM7yqAxW/3zwk83+6RyF2+SKOuV+c0wBDhUwzV1PaGapmZH+rmcUzPf+3CGwg==` |
| `recharts` | `3.11.2` | `sha512-Shr5Cj5YoZWwxQozz1kLjXeKeupyxOP+VgOkbeEiY5SXM+HI3hruH4VIRH4ShGNS/GNKuuZxKEfvxiVcVrX/Jw==` |

Actual declaration constructs include Button's overrideable literal family,
Select's generic callback/value relation, feature-indexed Table column types,
Router parameter/search inference, Zustand callable SetState overloads, Redux
action/thunk constraints, form field-path indexed types, Zod schema input/output
and chart callback intersections. Native runtime source is selected by the
package's real exports/conditions. In particular Table 9.3.1 uses `useTable` and
feature configuration around `constructTable`; v8 `getCoreRowModel` option examples
are not its current public API. The inspected `constructTable.js`,
`coreRowsFeature.types.d.ts`, `tableFeatures.d.ts` and React `useTable.js` explain
that distinction. The nineteen original upstream declaration failures remain the
unmodified-package negative baseline. R2-N13 independently validates a
version/hash/AST-scoped overlay for seven declaration files: the corrected input
passes strict checking, four Cascader type-equality obligations and ten negative
consumer lines. Original and corrected package-input observations remain separate;
the overlay does not claim every affected native component has executed.

## Resolver, index and identity closure sources

At the same fixed TS6 source, the additional inspected chain is
[`moduleNameResolver.ts`](https://github.com/microsoft/TypeScript/blob/050880ce59e30b356b686bd3144efe24f875ebc8/src/compiler/moduleNameResolver.ts):
`resolveModuleName` selects Node16/NodeNext/Bundler, `getConditions` constructs
condition membership, `loadModuleFromExports`/`loadModuleFromImports` apply the
package export/import map, and `tryLoadModuleUsingPaths` applies path substitutions.
Condition membership is set-like; export-object key order supplies priority.
Preserving input arrays is not permission to sort the package's conditional map.
[`program.ts:getModeForUsageLocation`](https://github.com/microsoft/TypeScript/blob/050880ce59e30b356b686bd3144efe24f875ebc8/src/compiler/program.ts)
accounts for import/require syntax and explicit type-import resolution mode using
the owning Program's options. The research adapter calls these public Program
interfaces and consumes the resulting symbols; private resolver functions above
are inspected semantic sources rather than directly imported internals.

`TypeChecker.getIndexInfosOfType` supplies the declared index value/write domain.
The access expression's unchecked-read policy additionally admits undefined.
That distinction now appears in canonical `BindingIndexSignature` and is tested
through generated C# index reads and writes in R2-N14. Stable graph fingerprints
in R2-N16 are Korda-owned research algorithms. They are not copied from a claimed
public TypeScript structural-equivalence function.

The actual transitive runtime selected for TanStack React Router 1.170.46 is
`@tanstack/router-core@1.171.39`, independently locked at
`sha512-qUhoJ0meuSUqGYQbHbcJYdASr06YtK+bulbj6vtrhKYFkLgkSsZ6tXmMyym7sFxiSJSPYgasgozrL01LyyR/6A==`
(MIT). The inspected artifact's `package.json` maps `./isServer` through
node/browser/import/require conditions. `dist/esm/isServer/server.js` selects
server mode outside its test special case; `client.js` selects client mode.
`dist/esm/router.js` guards `commitLocation`, `buildAndCommitLocation` and
`navigate` with that mode. The actual browser bundle records the client input;
Node resolves the server input. R2-N14/N15 record the resulting different behavior
without attributing this transitive version to the parent package's source tag.

The Node source baseline above remains unchanged. R2-N15 now connects actual
compiled C# to EventEmitter registration/removal and receiver views,
fs/promises read/write/rejection, path.basename and Buffer.byteLength. Buffer
storage aliasing, cancellation and stream enumeration still have their own native
and future compiler acceptance scopes. The generated binding and application
adapter provenance distinguish these new executed operations from the larger
Node declaration catalogue.

## Round-three upstream declaration and React test lineage

At the same TS6 commit, R3-N03 selects sixty concrete aliases from
`tests/cases/conformance/types/conditional/conditionalTypes1.ts`,
`types/mapped/mappedTypes1.ts`, `types/tuple/variadicTuples1.ts` and
`types/literal/templateLiteralTypes1.ts`. It retains their type/interface
dependency closures and original spans/hashes, adds exported aliases, and excludes
unrelated executable functions and intentional assignment-error lines. The
selection and independent generated C# checks are enumerated in
[npm-round3-validation.md](npm-round3-validation.md). This is an adapted declaration
corpus, not a run of TypeScript's complete test harness. Public tuple property
queries preserve declared optional write types separately from indexed read types.

The React Compiler source inspection additionally uses
`compiler/packages/babel-plugin-react-compiler/src/HIR/Environment.ts` at
`5c15c1cd3442f28044217703b5625f98c40042ee`, especially `isHookName` and its
Hook-effect environment. R3-N01 tests a body-derived direct region and an
always-invoked custom Hook with an explicit internal opt-out. The old forced opaque
wrapper remains a negative; three CompileSuccess events alone would not accept
the transform.

At React `61aa00df822d0eb76d0362eb8b6fdd3527693efe`, inspected behavioral sources
include `packages/react-reconciler/src/__tests__/useEffectEvent-test.js` (latest
committed state and Activity interactions) and
`packages/react-dom/src/__tests__/ReactDOMFragmentRefs-test.js` (callback refs,
cleanup and focus). R3-N02 adapts those behavioral questions into actual generated
C# and independent native controls. It invokes installed upstream React and does
not claim to have executed the entire upstream harness or ported Fiber.

R3-N06 inspects and executes the same pinned npm artifacts through selected typed
application entries. Zustand's `vanilla.js:setState` preserves native Object.is,
merge/replacement and listener behavior; `middleware.js:subscribeWithSelectorImpl`
supplies selector equality, previous values and fireImmediately. React Hook Form's
`dist/index.esm.mjs` supplies createFormControl, trigger, _subscribe and _reset;
the fixture explicitly re-registers after reset before testing validation after
unsubscribe. React Router's
`dist/development/lib/router/router.js:startNavigation` aborts the preceding
navigation controller, supplies the loader Request signal and controls completion
of superseded work. Radix's installed Dialog, FocusScope and DismissableLayer
implement the actual portal, Escape handling and focus restoration. The generated
consumer and independent direct-package control execute those algorithms; no
selected runtime method is replaced with a handwritten state machine. These are
package behavior tests, not runs of the upstream packages' complete harnesses.

R3-N08 reads the same pinned React tree's
`ReactHooksWithNoopRenderer-test.js` imperative-handle cases for unchanged and
changed dependencies, and `ReactAsyncActions-test.js`'s custom optimistic reducer
inside an async transition. Generated C# and independent native components adapt
those questions into actual Chromium observations. ReactDOMUseId and the
installed Fizz server/browser implementations supply the server/client ID,
Suspense stream and hydration context. The suite executes the installed
renderToPipeableStream and renderToReadableStream, including controlled failure
and abort; it does not claim a port of Fizz or execution of all upstream tests.


R3-N09 uses the same installed TypeScript 6.0.3 implementation and React Router
8.5.3 declarations/runtime. The canonical producer records the provider entry's
actual file hash, package integrity, parsed options and 245 actual input hashes.
It serializes the existing public C07 declarations, and a separately compiled
.NET consumer references the actual Contracts assembly. The targeted declarations,
36 corrupted protocol inputs, source perturbations, relocation and generated C#
checks are authored research fixtures, not newly claimed upstream conformance
tests. Direct parsePath/createPath controls continue to call the original library.
Raw UTF-16 and IEEE payloads use the existing typed protocol carriers; no provider
object or typeToString expression becomes the public wire representation.

The N09 review repair adds a separate actual Checker program with twelve exports
in two modules, twenty-four types and six signatures. Its five predicates span
all four C07 predicate kinds, including targetless assertion and a non-ASCII
parameter name. The independent consumer preserves them; unsupported C# narrowing
requests are explicitly diagnosed. Same-name exports retain distinct module/type
identities and compile to distinct facades. Eleven closed-identity controls test
recomputed C07 type/signature IDs, exact IEEE bits, table order and equivalent
recursive sharing. These controls and the saved six review counterexamples are
research fixtures, not additional official TypeScript test rows or npm libraries.

R3-N10 uses the installed Zustand 5.1.0 ESM declaration/runtime selected by its
actual import condition. Two real TypeScript instantiation expressions close
createStore to an object state and number, with an empty mutator tuple. Official
TS emission and native reference comparison establish that both aliases are the
original imported function. C07 preserves the Checker's effective callable
intersection and distinct optional property read/write domains.

The selected original tests come from
[vanilla/basic.test.ts](https://github.com/pmndrs/zustand/blob/v5.1.0/tests/vanilla/basic.test.ts)
(Git blob `a3428e97aded0bc357576d5304e709d95f60b014`) and
[vanilla/subscribe.test.tsx](https://github.com/pmndrs/zustand/blob/v5.1.0/tests/vanilla/subscribe.test.tsx)
(Git blob `1f0be154cd2bb196f8968808722fd16cef01e281`). Five exact test call bodies
execute five original assertions against the installed library through official
TS erasure and a bounded owned harness. The separate generated C# lifecycle
controls adapt those semantics and additional reentry/exception questions; they
are not counted as execution of original C# tests or the full Vitest harness.
The installed vanilla implementation and
[src/vanilla.ts](https://github.com/pmndrs/zustand/blob/v5.1.0/src/vanilla.ts)
also explain the two actual number-domain declaration violations. Those values
are explicitly rejected at the typed native boundary, not silently coerced or
reported as semantic equivalence.
