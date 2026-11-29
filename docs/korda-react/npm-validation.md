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

The first TS7 adapter comparison exposed a useful failure: `getTypeOfSymbol`
includes a read-side undefined in optional properties, while a declaration-local
write view under `exactOptionalPropertyTypes` may exclude it. Using
`getTypeOfSymbolAtLocation` at the original declaration produced matching views.
The binding contract therefore records **CanOmit, ReadType and WriteType
separately**. It never strips undefined text from a printed type.

The first jsdom Dialog run failed because the test environment had not installed
`NodeFilter` from its window. Supplying that real DOM interface resolved the test.
This was a harness defect, not evidence that Radix needs a Korda runtime patch.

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

## Pending evidence at this checkpoint

The Node process, jsdom and TypeScript experiments above are complete. A compiled
C# Props surface, a bounded Roslyn Props-to-JSX emitter, a real Chromium run and
the full per-type C# binding projection are separate work items still in progress
at this checkpoint. No result in this file is presented as proof that those
unfinished layers already exist. Full upstream suites, Windows and macOS have
not been executed.
