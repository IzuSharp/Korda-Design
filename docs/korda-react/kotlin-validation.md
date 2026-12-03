# Kotlin/JS and emitter validation

Status: actual local research for Korda-React-01, observed on 2026-11-29.
These experiments validate upstream behavior and selected architecture mechanisms.
They do not establish complete Korda language support, BCL compatibility or product
performance. Temporary compiler installations, clones, probe programs, generated
files and logs are excluded from both document repositories.

## Environment and reproducibility

| Component | Observed version or identity |
|---|---|
| Kotlin compiler | 2.4.21, official release archive |
| Kotlin source | `v2.4.21`, `9180ce6a7a7d3627f88b424717583f28ddca052d` |
| Compiler archive SHA-256 | `7cc140e76daf416a0424a5557f99afd7ca89ebd463ea1101261e3e01c33e75cd` |
| JDK | OpenJDK `21.0.13.1+2-1-deb13u1-Debian` |
| Node | `24.22.3`, Linux |
| TypeScript used for upstream declaration checks | `6.0.3`, public CLI and `transpileModule` |
| Babel generator / types / parser | `8.1.4` / `8.1.3` / `8.1.3` |
| Babel source | `v8.1.4`, `fea299601299eac3eb60ec645617ce040b7ad3a7` |
| Source-map decoder for the printer probe | `@jridgewell/trace-mapping 0.3.31` |

Release and immutable-source links are in [kotlin-sources.md](kotlin-sources.md).
The compiler source was read and the released compiler was executed. A full
Kotlin bootstrap, all Kotlin compiler tests, a full Gradle multiplatform build
and the complete Babel test runner were not executed.

The common two-stage command form actually used is below. Paths are placeholders
for a fresh local experiment, not a request to commit generated files. Keep the
KLIB input outside the JS output directory: the compiler can clean its output
directory, including a nested input file.

```bash
"$KOTLIN_COMPILER/bin/kotlinc-js" Baseline.kt \
  -ir-output-dir klib -ir-output-name baseline \
  -libraries "$KOTLIN_COMPILER/lib/kotlin-stdlib-js.klib" \
  -target es2015 -Xes-long-as-bigint -Xsuspend-lambda-exporting

"$KOTLIN_COMPILER/bin/kotlinc-js" \
  -Xir-produce-js -Xinclude="$PWD/klib/baseline.klib" \
  -ir-output-dir release -ir-output-name baseline \
  -libraries "$KOTLIN_COMPILER/lib/kotlin-stdlib-js.klib" \
  -module-kind es -Xgenerate-dts -source-map \
  -source-map-embed-sources always -Xir-dce \
  -target es2015 -Xes-long-as-bigint -Xsuspend-lambda-exporting
```

The original run also passed `-Xir-produce-klib-file` and
`-Xenable-suspend-function-exporting`. Both emitted useful warnings: packed KLIB
is already the default since 2.4.20, and suspend-function export is already
enabled for language version 2.4. The replay recipe removes those redundant
flags without changing the tested mechanism. Suspend-*lambda* export remains
an opt-in feature and is a separate claim.

## Results index

| ID | Actual experiment | Outcome | Scope limit |
|---|---|---|---|
| KV-01 | Kotlin semantic baseline, ESM exports and JS consumer | Compilation/link exit 0; 11 external assertions plus internal checks passed | Small research corpus, not full Kotlin or C# conformance |
| KV-02 | Same KLIB with/without DCE, source maps | Unused sentinel removed only in DCE build; source maps decoded and embedded source counts checked | One module and one run; sizes are observations, not budgets |
| KV-03 | Separate library/app KLIBs, backend incremental cache, changed inline body | Clean/warm runs returned 42; changed library returned 43 with unchanged app KLIB | Tests backend invalidation, not every frontend incremental path |
| KV-04 | Two untouched upstream Kotlin/TS export fixtures | Both upstream `box()` functions returned `OK`; strict TS checking exit 0 | Collections deliberately tested without DCE due upstream skip metadata |
| KV-05 | Five negative/gated compiler cases | Every expected failure occurred, exit 1 | Diagnostics distinguish export restrictions from internal support |
| KV-06 | Broader language/stdlib program | Compile/link exit 0; `OK:37` | 37 focused assertions, no exhaustive BCL/platform equivalence claim |
| KV-07 | Babel AST printer, C# origins, map decoding, Node stack, upstream fixtures | Six expression checks, 23 map mappings, six exact upstream output matches | Manually constructed lowered AST; not a Roslyn-to-JS compilation |
| KV-08 | Same common Kotlin rule compiled for JVM and JS, expect/actual seam | Both output exactly `12:4,6:6` | CLI-level code sharing, not a full Gradle/IDE test |
| KV-09 | Babel-built declaration AST consumed by TS 6 and TS 7 | Both strict checks passed, including five expected negative cases | Boundary-model/printer experiment, not complete export coverage |
| KV-10 | Babel CJS, AMD and UMD transforms plus map composition | Twelve module assertions passed; CJS stack retained `Model.cs:4:40` | Small module graph; dynamic imports/cycles require additional product tests |
| KV-11 | Current stdlib time/Uuid/encoding and single-agent atomic operations | Compile/link exit 0; `OK:9` | Atomic API opt-in; no multithreaded atomicity claim |
| KV-12 | Native JS function/class/shape/callback/Promise and Node module imports | Compile/link exit 0; seven internal import assertions plus Promise round-trip passed | Real import path, not complete npm binding coverage |

## KV-01: internal language and external ABI are separate

The Kotlin source contained a generic interface and implementation, a data class,
a mutable captured local, inline reified type tests, lazy sequence transformations,
linked map/set operations, Int32 and Int64 overflow, and a typed catch/finally
trace. These operations ran *inside* Kotlin/JS; only a string-returning test
function exposed their result.

Additional public functions deliberately exercised the boundary:

```kotlin
@JsExport fun <T> identity(value: T): T = value
@JsExport fun longIncrement(value: Long): Long = value + 1L
@JsExport suspend fun asyncValue(value: Int): Int = value + 1
@JsExport suspend fun asyncCallback(callback: suspend () -> String): String = callback()
@JsExport fun optional(value: String = "missing"): String = value
@JsExport class Person(val name: String)
```

The generated declarations included `identity<T>(value: T): T`,
`longIncrement(value: bigint): bigint`, `asyncValue(value: number): Promise<number>`,
`asyncCallback(callback: () => Promise<string>): Promise<string>`, an optional
`string` argument and a class with a constructor and name getter. These were
observed compiler output, not handwritten TypeScript declarations.

The JS consumer checked:

1. The internal semantic function returned `baseline:OK`.
2. Generic numeric identity returned the original value.
3. Generic object identity preserved the same JS object reference.
4. `longIncrement(9223372036854775807n)` returned `-9223372036854775808n`.
5. Awaiting `asyncValue(41)` returned 42.
6. A Promise-returning callback flowed through the suspend boundary.
7. A callback rejection reached the caller as a rejected Promise.
8. An absent optional argument selected the Kotlin default.
9. Explicit `undefined` selected the same default.
10. A supplied string replaced the default.
11. Constructing `Person` exposed the expected name.

The source also checked equality/hash of data copies, generic interface dispatch,
reified type checks, mutation visible through a closure, collection results and
the `try,catch,finally` trace. C# exception filters, decimal and struct behavior
were not tested by this Kotlin program and are not implied by these passes.

## KV-02: DCE and maps

Both outputs came from the same semantic KLIB. A function returning
`KORDA_UNUSED_SENTINEL` had no callers and was not exported. The non-DCE development
output retained that string; the DCE output removed it. Both produced usable
module exports.

| Output | JavaScript bytes | gzip bytes | Map sources | Embedded source entries |
|---|---:|---:|---:|---:|
| Development | 619,847 | 85,082 | 17 | 17 |
| DCE release | 108,738 | 19,540 | 10 | 10 |

Both maps used version 3 and included the original `Baseline.kt`. This confirms
that reachability and source-origin preservation operate in the installed
backend. It does not imply every function can be tree-shaken or that a C# runtime
will have the same size. The KLIB stage took 5.051 seconds, DCE generation 6.617
seconds and development generation 7.045 seconds in a single run; startup/cache
noise prevents treating those numbers as a performance comparison.

Korda acceptance must additionally test side-effect-only module imports,
effectful static constructors, external callback roots, virtual/interface calls,
generic instantiations, retained reflection and exceptions thrown by otherwise
unused expressions. A string-sentinel check alone cannot validate those cases.

## KV-03: an unchanged consumer must invalidate on an inline-body change

The library originally defined `inline fun plusOne(x: Int) = x + 1`; an app
export returned `plusOne(41)`. The two modules were compiled separately. The
experiment passed `-Xklib-ir-inliner=disabled` while creating KLIBs so the body
dependency remained observable by the backend rather than already being copied
into the consumer KLIB. The JS backend used `-Xcache-directory` with verbose
diagnostics.

The cold build took 8.610 seconds and the warm build 4.526 seconds; both returned
42. The library body was then changed to `x + 2` and only its KLIB was rebuilt.
The app KLIB SHA-256 remained
`0be34d85058a9826806be26364fc10e9fff39bd4b29642657544333a2a023d33`.
The next backend run took 5.534 seconds, rebuilt the affected library and app
fragments, and returned 43. Diagnostics identified the library IR change and
updated app imports. The warm no-change run did not report changed files.

This is evidence for dependency-aware invalidation of implementation bodies,
not just public signature hashing. It also demonstrates why an explicit record
of cross-module optimization dependencies is required in JS-C04. There was no
statistical benchmark, distributed cache test or interrupted-cache-write test.
Those belong to implementation acceptance.

## KV-04: untouched upstream TypeScript consumer tests

The exact files below came from Kotlin commit
`9180ce6a7a7d3627f88b424717583f28ddca052d`:

| Fixture | Kotlin source | Original TS assertions | Local result |
|---|---|---|---|
| Value classes | `js/js.translator/testData/typescript-export/js/value-classes/value-classes.kt` | Sibling `value-classes__main.ts` | Compiler and link exit 0, TS check exit 0, `box() == "OK"` |
| Collections | `js/js.translator/testData/typescript-export/js/collections/collections.kt` | Sibling `collections__main.ts` | Compiler and link exit 0, TS check exit 0, `box() == "OK"` |

The fixtures were compiled as the expected plain `JS_TESTS` namespace with
`-Xgenerate-dts`. The TypeScript assertions were transpiled with the public
TypeScript 6 API and evaluated with the compiler output in a Node VM context.
Their original `box()` entrypoints were invoked. No fixture assertions were
edited to make the result pass.

The separate typecheck was:

```bash
node node_modules/typescript/bin/tsc --noEmit \
  --target ES2020 --lib esnext,dom \
  --module NodeNext --moduleResolution NodeNext --strict \
  generated/JS_TESTS.d.ts upstream/fixture__main.ts
```

An initial `--module none` typecheck was rejected by TypeScript 6's deprecation
policy. Correcting the invocation to `NodeNext` made both checks pass without
changing source or generated declarations. This correction was recorded rather
than counting a failed command as a success.

Value classes in **external declarations** emitted an experimental warning;
this is different from ordinary internal value-class use and the language 2.4
value-class export gate. The collections fixture contains `SKIP_DCE_DRIVEN` and
an upstream TODO about static members, so this experiment deliberately did not
claim its DCE configuration passed. The `long-type` fixture was inspected but
not executed: diagnostic markup and ignored-backend metadata make a direct CLI
execution inappropriate. Its tracked ULong/array limitation remains a limitation.

## KV-05: negative and gated cases

| Case | Actual result | Meaning |
|---|---|---|
| Export inline reified function | Compilation error: that declaration kind cannot be exported | The internal inline/reified operation in KV-01 still works. Export is a separate capability. |
| Export extension property | Compilation error: extension property cannot be exported | C# extension support must not be judged solely by an upstream export surface. |
| `x is ExternalInterface` | Compilation error: cannot check an external interface | A structural external declaration has no automatic runtime class identity. |
| Export a suspend-lambda argument without `-Xsuspend-lambda-exporting`, with `-Werror` | Non-exportable parameter warning promoted to error | Suspend function export and suspend-lambda export have different release status. |
| `-target es2020` | Compilation error: unsupported ECMA version | The actual 2.4.21 CLI does not accept the moving documentation's advertised target spelling. |

Every expected failure returned exit code 1. A warning promoted by `-Werror` is
reported as such, not misrepresented as a hard language error in the default
configuration. Korda should similarly distinguish unsupported host ABI,
unsupported platform APIs and invalid source semantics in diagnostic codes.

## KV-06: broader language and standard-library behavior

A second Kotlin module exported a string-returning test function and ran **37
assertions** in a DCE ESM build. Compilation produced no diagnostics; Node printed
`OK:37`. The inputs and expected behaviors were:

| Area | Checks included |
|---|---|
| Object model | Class inheritance, override and super call; interface default method; declaration-site variance; SAM conversion; property delegation with observable old/new values |
| Data and calls | Data-class destructuring and equality; operator extension; ordinary extension; value class; Kotlin 2.4 context parameter resolved through `with` |
| Control and closure | Sealed `when` with a guard; nullable safe-call/Elvis; mutable captured local; named arguments preserving source evaluation order; return through catch/finally |
| Laziness | `sequence`/`yield` stopped after the first two values; range `downTo` with step |
| Numeric | UInt32 and UInt64 wrap; Int32 wrap; signed and unsigned Int64 shifts; truncating signed division/remainder; NaN, infinity and negative zero |
| Text | UTF-16 length of an astral character; regex capture groups; split and lowercase; hexadecimal parse and formatting |
| Collections | Array copy independence, content equality, data-class key equality/hash, linked-map order, sort, set deduplication |
| Limited reflection/errors | `KClass.simpleName`, `KClass.isInstance`, `runCatching` failure |

The program deliberately checked Kotlin semantics. For example, its `Double`
and collection tests are not evidence that JavaScript natively implements the
corresponding .NET APIs. This broader test closes the risk of inferring a mature
language backend from a React-only sample, while leaving C# conformance to the
independent .NET differential work.

## KV-07: mature AST printing and C# source origins

A temporary adapter constructed a Babel AST for two already-lowered operations:
unchecked Int32 addition as `(a + b) | 0`, and an exception throw. AST source
locations pointed to a small C# `Model.cs` fixture. This experiment starts *after*
semantic lowering and therefore does not claim that Babel understands C#.

The generated ESM was 116 bytes before its source-map trailer. Map decoding
found 23 mappings. Running its exception with `node --enable-source-maps`
reported the original **`Model.cs:4:40`** location. Additional syntax/execution
assertions covered:

- Parentheses for `(2 + 3) * 4` and right-nested subtraction.
- Parentheses for a negative base of exponentiation.
- BigInt signed 64-bit wrapping at the boundary.
- Quotes, backslash, newline and an astral Unicode string.
- An object property whose key is a reserved word.

All six cases passed parser round-trip and execution checks. Builder validation
rejected an invalid binary operator. An initial Babel 7-style string argument to
the BigInt literal builder failed; Babel 8 requires a native `bigint`. The
corrected adapter passed. This directly motivates the provider-independent wire
literal representation in JS-C04.

Six untouched upstream Babel generator fixtures also matched their expected
output **exactly** and reparsed successfully:

| Fixture under `packages/babel-generator/test/fixtures/` | Mode |
|---|---|
| `parentheses/binary` | Normal |
| `parentheses/exponentiation` | Normal |
| `parentheses/object` | Normal |
| `parentheses/arrow-function-object-body` | Normal |
| `minified/bigint` | Minified |
| `minified/modules` | Minified |

The independently executed Vite/Chromium follow-up is recorded by the tooling
owner in [full-stack-validation.md](full-stack-validation.md#fs-e04-source-map-composition-bundling-and-react-development). It tested map
composition, splitting, removal of an unused sentinel, actual browser execution
and development refresh. That evidence must remain distinct from the 23-mapping
printer test above.

## KV-08: common-source business rule on two targets

The same `Common.kt` contained a data class, a copy operation and a business rule
over map/filter/list operations. It declared an expected `seed()` function;
separate JVM and JS files supplied the same `actual` implementation. Compilation
used `-Xmulti-platform -Xcommon-sources=Common.kt`. The JVM build produced a normal
executable jar; the JS build produced a KLIB and then DCE ESM.

Both processes printed the exact same output, including its terminating newline:

```text
12:4,6:6
```

This validates the architectural distinction between common semantic code and
target-specific implementations. Korda's corresponding acceptance requires
building one C# business-rule source for both .NET and the JS target, running the
same input corpus, and rejecting transitively server-only APIs. Shared DTO
generation alone does not satisfy that requirement.

## KV-09: declaration AST and two TypeScript consumers

The printer adapter built declaration nodes directly with Babel's public type
builders: a generic identity function, a BigInt boundary, a Promise result and
an interface with required/readonly/optional fields and a callback. The generated
`.d.mts` was reparsed and consumed using both TypeScript **6.0.3** and **7.0.2**:

```bash
node node_modules/typescript/bin/tsc --noEmit --strict \
  --exactOptionalPropertyTypes --target ES2020 \
  --module NodeNext --moduleResolution NodeNext consumer.mts
```

Both CLI checks returned 0. Five `@ts-expect-error` cases were all used: missing
required property, assignment to a readonly property, passing Number to BigInt,
a callback with the wrong parameter type, and explicit undefined in an optional
property that allowed absence but not undefined. Thus the negative checks would
also fail if the emitter accidentally weakened the declarations. JS-C06 owns
the semantic export model; Babel prints its syntax without performing C# or
TypeScript semantic inference.

## KV-10: module-format adaptation

A module imported a named `seed`, exported a mutable `count`, an incrementing
function and a default object. `@babel/core@8.1.4` with the CommonJS/AMD plugins
at 8.1.4 and UMD at 8.1.2 transformed it. The generated modules executed in
independent Node VM host contexts implementing the respective require/define/
global delivery mechanisms. Each format passed four assertions: initial count
40, increment result 41, live exported count 41 and default/named function
identity. UMD used explicit global mappings; no npm package name was guessed
into a global identifier.

The initial attempt placed `moduleId` at the Babel core options level, which
Babel 8 rejected. Reading `get-module-name.ts` established its plugin-level
location; the corrected configuration passed. No loose or constant-reexport
assumption was enabled.

The C#-origin ESM fixture from KV-07 was also transformed to CJS with its input
source map. `node --enable-source-maps` still reported `Model.cs:4:40` from the
thrown error. The experiment verifies this bounded import/export/mapping path,
not all module-cycle, dynamic-import or mixed ESM/CJS singleton behavior; those
have explicit acceptance fixtures in JS-C04.

## KV-11: current standard-library additions and host limits

A DCE ESM module passed nine assertions covering Base64 encode/decode, hexadecimal
bytes, stable Uuid parsing/16-byte conversion, random UUID version/variant shape,
Instant parsing/epoch milliseconds, Duration arithmetic, Clock.System access and
AtomicInt compare/exchange/update behavior. It printed `OK:9` with no compiler
diagnostics. Only the atomic API required the explicit ExperimentalAtomicApi
opt-in in addition to the probe's export opt-in.

The inspected source is KS-27/28. Clock is stable in 2.3 and Uuid in 2.4; a
SinceKotlin annotation alone was not treated as evidence of stability where an
experimental annotation remains. The JS clock implementation uses Date's
millisecond wall time, UUID randomness uses the host Crypto API, and JS AtomicInt
is ordinary single-agent storage without atomic synchronization. This test does
not prove shared-memory atomics or JVM serialization support. Those distinctions
matter when defining the corresponding .NET and host capabilities.

## KV-12: actual JavaScript imports and a Node host API

The Kotlin module imported a hand-authored native `.mjs` containing named
functions and a named class. Calls exercised two numeric arguments, construction,
a mutable property, a native default parameter, a callback, an external interface
view over a plain object with an absent nullable property, and dynamic access to
a property with a non-identifier name. An external `node:path` object called
`basename`. Seven internal checks passed. A native Promise-returning function
was returned through an exported Kotlin function and awaited from JS; it yielded
42, making eight positive boundary assertions in total.

The first attempt attached `@JsModule("./native.mjs")` to each function/class.
Inspection of generated code showed **default imports**, and Node correctly
rejected the module because the native fixture had only named exports. The
correct declaration file used `@file:JsModule("./native.mjs")` with its external
members. Compilation and execution then succeeded without altering the native
exports. The Node external object used a namespace import. This is practical
evidence that a strong type declaration is insufficient unless its import-kind
metadata also matches the actual host module.

## Consequences for implementation acceptance

The successful mechanisms justify a typed semantic IR, explicit boundary models,
direct JavaScript output, a mature AST printer, dependency-aware caching and
normal native JavaScript tooling. They do not remove any of the following gates:

1. C# language semantics must be tested against .NET, including failure paths,
   evaluation order, value copies, managed references, checked arithmetic,
   exception search/unwind order and custom awaiters.
2. BCL APIs need their own compatibility inventory and differential tests.
3. Imported host objects and exported C# objects need separate ABI tests and
   TypeScript positive/negative consumers.
4. Optimization and incrementality must preserve the clean-build result under
   the same input, configuration and dependency graph.
5. Performance requires repeatable workload definitions and statistically useful
   samples. The one-run timings and byte counts here are observations only.

No platform capability is declared impossible merely because it was not covered
by these local probes. Unexecuted areas are explicitly assigned future acceptance
tests in the implementation plan.
