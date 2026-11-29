# npm, TypeScript and React validation record

Status: bounded research evidence for Korda-React-01; no product acceptance.
This file contains maintained results and reproduction requirements. Temporary
projects, generated output, package caches and raw logs remain outside the two
document repositories.

## Environment and package identity

Executed on Linux x64 with Node 24.22.3 and npm 11.19.1. Exact direct dependencies:
TypeScript public API 6.0.3; native TypeScript 7.0.2 under an npm alias;
React/React DOM 19.3.1; @types/react 19.3.3; @types/react-dom 19.3.0;
@types/node 24.19.4; TanStack Query core 5.108.4; Radix Dialog 1.3.1;
jsdom 31.0.1; esbuild 0.28.2. The temporary lockfile records transitives and
integrities. The exact inspected source pins and provenance caveat are in
[typescript-sources.md](typescript-sources.md).

Package integrities for the principal real-library inputs:

| Package | npm SHA-512 integrity |
| --- | --- |
| `react@19.3.1` | `sha512-QNhWdt7nrgVWWQG58QuGsAR3jv3Hbe4mb4vz7w2csnHavciZJgda1CPNaldF6eVxv90ud3jUXpKlHL69gO38yw==` |
| `@radix-ui/react-dialog@1.3.1` | `sha512-+0E4qvVTwjAWra9sEhJ+9BTsvHE00zkUuNw1VGh7S+Gc13dfYk+S1PVQdchWDj+XYHhAai7Z7IpzXVDCGsDplg==` |
| `@tanstack/query-core@5.108.4` | `sha512-2Ks5dlLWz4eXJrthOyG0qW3SLt3xx0RrQmAmN0rnmogiaaOYuWiAe6HAm9KE2b2v8nig+vraNz8fsfZ6fF6zFg==` |
| `@types/react@19.3.3` | `sha512-K8uWpJc4teiuOPdiP1umjeA9rGMgVPiXuoL66fcS1QlwBT1WMqY8PORmub9FadopIs+RCW6siYEs7Lpq+vDlog==` |

## Executed experiments

| ID | Actual execution | Observed result | What it does not prove |
| --- | --- | --- | --- |
| NPM-E01 | TS6 Program/Checker on 16 exported type/value roots from actual Radix/TanStack/Node declarations and targeted type-system fixtures | Zero diagnostics; actual optional properties, six QueryObserverResult alternatives, two overload signatures, mapped template-name properties and closed conditional `number` recovered | Complete C# generator coverage or arbitrary npm compatibility |
| NPM-E02 | TS7 native CLI on the identical positive source and strict config | Exit 0, zero diagnostics | Stable embedding API availability |
| NPM-E03 | TS7 shipped `unstable/sync` API on the same source | 16 roots resolved; six property-shape groups match TS6 after querying the original declaration location | Long-term API compatibility or performance advantage |
| NPM-E04 | Invalid Radix open type, wrong callback parameter, invalid DOM literal, wrong TanStack query result and explicit undefined for a non-undefined optional property | Both compilers reported four TS2322 diagnostics and TS2375; rejection preserved | Identical process exit code: TS6 returned 2 and TS7 returned 1 |
| NPM-E05 | Browser ambient profile with `types: []` importing `node:fs/promises` | Both compilers rejected with TS2591 | A security sandbox; environment restriction also needs resolver/capability policy |
| NPM-E06 | Real React DOM in jsdom: state increment, event callback, effect and ref cleanup | Two renders; Count:2 → Count:3; one effect mount/cleanup and one ref mount/cleanup | Real-browser layout, focus behaviour or complete hooks coverage |
| NPM-E07 | Real React SSR followed by hydration in jsdom | Exact escaped HTML `<section><h1>A&amp;B</h1><span>42</span></section>`; zero recoverable hydration errors | Full streaming SSR, RSC or framework integration |
| NPM-E08 | Real Radix controlled Root, Trigger, Portal, Content, Title, Description and Close | Dialog absent → open → absent; controlled callback values `[true,false]` | Every Radix component or accessibility behaviour in every browser |
| NPM-E09 | Real TanStack Query fetch, cache, typed select and cancellation | Answer 42 reused with one query-function execution; selected result `#42`; cancellation reached AbortSignal and produced TanStack cancellation | A Korda Task/Promise adapter or all query-library APIs |
| NPM-E10 | Production React JSX runtime identity/key/ref/children tests | Fresh key-free Props object reused; key separate; ref stays in Props; key spread causes copy; child array identity retained | Globally zero allocation or zero GC |
| NPM-E11 | JavaScript property-presence and ordered shallow composition | Omission, own undefined and null remain distinct; source getter ran before explicit override | Automatic C# lowering, which has a separate acceptance gate |
| NPM-E12 | Actual TS6 Checker → normalized graph → C# facade generation | 16 roots, 149 graph nodes, zero unresolved-node diagnostics; four generated C# classes for real Radix Dialog fields, mapped callbacks, optional/null fields and an intersection | A complete generator for the entire npm catalogue; named external members remain explicit on-demand references and open conditional types retain their instantiation requirement |
| NPM-E13 | C# 15 / SDK 11.0.100 compilation of Props and the four generated facades | Three positive and eight negative cases passed; required/init, property names, callbacks, generics and exact optional write rejection covered | A complete data-flow analyzer: the local KJSI1203 probe checks the explicit Undefined write, not arbitrary flow-sensitive undefined states |
| NPM-E14 | Actual Roslyn IOperation → bounded Props emitter → JSX-runtime module | Five C# methods generated six JSX calls, 12 ordered writes and two snapshot sites; no manually substituted generated body | General C# compilation, final IR integration, source maps, optimized output or zero allocation |
| NPM-E15 | Real Chromium 158.0.8127.0 running the generated module beside direct React reference code, plus real Radix Dialog | Identical DOM before/after native browser clicks; callbacks `[true,true]`; key and omission/undefined/null checks; getter/override order; mutable source protected by snapshot; Dialog `[true,false]` and trigger focus restored; effects 2/2, ref setup/cleanup 4/4; zero page errors | Firefox/WebKit/Windows/macOS, every React API, RSC or all third-party component libraries |
| NPM-E16 | Actual Node 24.22.3 filesystem, cancellation, events, Buffer, async stream and package condition resolution | Read/write passed; aborted read rejected with `ABORT_ERR`; listener `this` and identity preserved; Buffer view shared storage; async values `[1,2,3]`; Radix import/require resolved distinct `.d.mts`/`.d.ts` files | Browser filesystem availability, Node native add-on portability or complete .NET BCL adapters |
| NPM-E17 | Managed semantic stand-in for explicit Optional state, nesting and boxing | IsDefined separates undefined from defined null/false/zero; a defined outer Optional can contain undefined inner Optional; boxing retains the closed Optional type | JS lowering of nested/boxed Optional, nominal imported views or a complete interop runtime; those remain separate implementation gates |
| NPM-E18 | Shared SV-08 EH model plus actual native JS try/catch/finally and Promise scheduling | Eight cases passed: native swallow/rethrow/replacement, thrown zero, native identity, Promise swallow/rethrow with isolated continuation and pure-managed control; no token leak, original identities retained, zero remaining activations | Compiler-generated C# exceptions, complete Task/Promise conversion, cancellation or all reentrant hosts; this is a hand-lowered policy model using the same C# EH mechanism |

The first TS7 adapter comparison exposed a useful failure: `getTypeOfSymbol`
includes a read-side undefined in optional properties, while a declaration-local
write view under `exactOptionalPropertyTypes` may exclude it. Using
`getTypeOfSymbolAtLocation` at the original declaration produced matching views.
The binding contract therefore records **CanOmit, ReadType and WriteType
separately**. It never strips undefined text from a printed type.

The first jsdom Dialog run failed because the test environment had not installed
`NodeFilter` from its window. Supplying that real DOM interface resolved the test.
This was a harness defect, not evidence that Radix needs a Korda runtime patch.

The C# experiments rejected two tempting API shapes. A method group plus an
untyped initializer could not infer `Element<P>` (CS0411). Assigning a Lambda
directly to `JsOptional<Action<bool>>` failed with CS1660. A predeclared
`Component<P>` handle and `OnChange = new(value => ...)` compiled correctly.
The final handle is a transparent interop value, constructed from a typed
`Func<P, ReactNode>` when declaring a function component; it has no public Invoke.
The complete eleven-case surface suite, bounded emitter and Chromium differential
were rerun against that final handle shape, not just the earlier delegate sketch.
All three selected facade values (Component, ReactNode, Optional) are readonly
structs. Independent C# review caught that the initial compile-only Optional
stand-in stored only T and could not serve as a CLR presence oracle. Its later
IsDefined representation and NPM-E17 tests address that narrow managed model;
native missing-versus-own-undefined evidence still comes from E11/E14/E15.
The Optional constructor supplies the delegate target type; erasure requires the
explicit interop contract. It is not an arbitrary C# constructor optimization.

The negative C# cases produced CS9035 (missing required), CS8852 (init mutation),
CS0117 (unknown property), CS1661/CS1678 (wrong callback), CS0029 (wrong generic
item), CS1660 and CS0411 above. The generated `absent?: string` property accepts
omission but rejects an explicit Undefined write through the bounded KJSI1203
interop check. `explicitUndefined: string | undefined` remains required.

The Chromium run found two test expectations that needed correction. Development
React installs a non-enumerable key warning getter, so `hasOwn("key")` is not a
valid development assertion that the compiler passed key inside Props. The test
checks the element key and enumerable Props instead; the production test separately
checks the key-free object. Radix restores focus after close processing; the test
waits for the observable focus condition rather than assuming it is synchronous.

An attempted install of `@typescript/typescript6@6.0.3` returned npm ETARGET.
`typescript@6.0.3` exists and was used as the exact public-API dependency, alongside
an alias for native 7.0.2. Documentation must not invent a compatibility-package
patch version from the old package's version number.

## Representative fixture definitions and rerun requirements

Recreate an empty directory outside the document repositories and install the
exact direct versions above using normal npm. Preserve its lockfile locally for
that run. No credentials, production endpoints or product source are required.

The positive TypeScript fixture must include these resolved roots:

```typescript
type DialogShape = Pick<DialogProps,
    "open" | "defaultOpen" | "modal" | "onOpenChange">;
type TriggerShape = Pick<React.ComponentProps<typeof Dialog.Trigger>,
    "disabled" | "type" | "onClick" | "ref">;
type QueryShape = Pick<QueryObserverOptions<number, Error, string, number,
    readonly ["answer"]>, "queryKey" | "queryFn" | "select" | "enabled">;
type QueryState = QueryObserverResult<string, Error>;
type FormEvents = { [K in keyof { save: number; close: string }
    as `on${Capitalize<K>}`]?: (value: { save: number; close: string }[K]) => void };
type Scalar<T> = T extends readonly (infer U)[] ? U : T;
type ClosedScalar = Scalar<readonly number[]>;
type ConditionalOpen<T> = T extends string ? { text: T } : { value: T };
```

Use ES2024, ESNext modules, Bundler resolution, strict checking,
`exactOptionalPropertyTypes: true`, `skipLibCheck: false`, `stableTypeOrdering:
true`, explicit Node types and DOM/DOM.Iterable libs. The browser-negative fixture
changes `types` to `[]`. Invoke each compiler's own `bin/tsc` directly to avoid
the shared executable name selecting the wrong version.

The checker probe must assert original optional flags, required queryKey,
real Query function signatures, original source locations, six result variants,
closed conditional resolution and preservation of an open conditional type.
The TS7 API probe must dispose both snapshot and API process. Reject diagnostics
before emitting any binding summary. Order-independent type inventory equality
does not authorize reordering value expressions.

For runtime probes, import the actual npm runtimes. Exercise the React runtime
in development for `act`/effects/hydration and separately in production for
identity/allocation-structure observations. Do not measure a development runtime
and report production performance. Register browser globals from jsdom before
importing DOM-dependent packages. Clear QueryClient resources and unmount every
root before ending the process.

## Reproduction of the added compiler and browser probes

The C# surface probe first referenced the SDK's actual Roslyn assemblies and parses
with `LanguageVersion.CSharp15`. The final eleven-case suite and bounded emitter
were then rerun successfully with the selected public NuGet
`Microsoft.CodeAnalysis.CSharp@5.12.0`, whose verified source identity is recorded
in [dotnet-sources.md](dotnet-sources.md). The probe supplies ordinary .NET stand-ins only for
compile-time shape validation. Those stand-ins are not a React renderer and do
not establish allocation behaviour. All dotnet invocations set
`DOTNET_CLI_TELEMETRY_OPTOUT=1`.

The emitter compiles its declarations and input first, rejects Roslyn errors,
then traverses `IMethodBodyOperation`, `IInvocationOperation`,
`IObjectCreationOperation`, initializer assignments, collection expressions,
delegate creation and expression Lambdas. It rejects unhandled operations.
Only explicitly identified ReactNode/Optional conversions erase. It evaluates
arguments and ordered initializer writes into temporaries before extracting key.
The generated module imports the real `react/jsx-runtime`.

The browser probe bundles that generated module, direct reference components and
the actual React/Radix packages with esbuild. A loopback HTTP server serves the
result. Playwright launches the parent's installed Chromium with only the normal
headless/container flags; web security is not disabled. It uses browser clicks,
compares both DOM trees, awaits dialog presence/absence and focus restoration,
then unmounts every root. The explicit copy probe evaluates the source getter
before overrides and verifies that development freezing does not freeze the
caller's original object.

## Remaining acceptance boundary

These experiments establish a feasible, concrete implementation route. The full
per-type C# projection, general optional-value flow analysis, compiler integration,
all React APIs, full upstream suites and cross-platform/browser coverage remain
implementation acceptance work. The emitted prototype intentionally retains
temporary variables and IIFEs; it is not a performance result or production
optimizer. No complete compiler or npm parity claim follows from the finite
tests above.

## NPM-E18 foreign exception boundary details

The experiment copies the already tested SV-08 `search/protect/Token` model into
the isolated interop probe and extends it with ForeignCall/ForeignCallback barriers
and weak error associations. It does not alter the C# researcher's source or create
a competing exception policy. Its host functions are actual native JS, with real
try/catch/finally and Promise scheduling.

Native swallow produced `callback-body, callback-finally, native-catch,
native-finally, caller-after`, with no caller filter. Rethrow produced the same
first four events followed by `caller-filter, caller-catch`, with the original
managed exception identity. Native finally replacement selected the replacement
exception. Native `throw 0` retained zero, and an original native Error passed
through a managed callback without changing identity.

The Promise case suspended with zero ambient activations, ran an unrelated
managed handler, then performed native callback/catch/finally. Only the original
caller's restored continuation ran its filter. The pure-managed control still
ran the outer filter before the callee's finally. All eight cases ended with zero
activations and no internal Token reaching a host catch/rejection. A separate
reviewer read and reran the probe successfully. Product acceptance must reproduce
these traces through actual compiled C# and the real exception/async modules.

## Round-two continuation

This ledger preserves the first-round observations and their finite scopes.
The Linux-only connected compiler, broader Checker/projection corpus, compiled
React lifecycle, exports, React Compiler and source-preserving native-presence
experiments are recorded separately in
[npm-round2-validation.md](npm-round2-validation.md). Do not add those later
scenario counts to earlier totals without joining their distinct case identities.

R2-N14–N16 additionally record compiled component libraries, actual Node consumers,
conditional exports and corrected stable graph identities. The final source/binding
outputs and browser bundles pass publication/provenance admission before execution.
First-round model/native results remain labelled at their original layer.
