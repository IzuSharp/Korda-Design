# Round-two npm, binding and React validation

Status: active Linux-only research. This ledger extends
[npm-validation.md](npm-validation.md); it does not reinterpret its finite
first-round evidence as complete binding or React support.

## Baseline audit

The first-round extractor checked 16 roots and emitted 149 graph nodes. Its C#
projection loop selected four fixed shape names. Open conditionals retained source
text, named members were largely deferred, and no broad set of real npm library
consumers traversed a common C# compiler. Those are concrete implementation gaps,
not platform exclusions. The existing five-method/six-JSX Roslyn experiment and
native React comparison remain valid within their recorded scope.

Round two separates declaration diagnosis, semantic extraction, C# declaration
compilation, source-to-IR/lowering, emitted JS, actual package execution and native
reference comparison. Graph size is not the number of verified public APIs.

## R2-N01: fixed tool and package identities

The Linux execution baseline retains Node 24.22.3, .NET SDK 11.0.100/C#15,
TypeScript 6.0.3 extraction, TypeScript 7.0.2 independent checks and React/React DOM
19.3.1. The npm registry was queried again on 2026-11-29; packages were installed
with exact versions and integrity-locked dependencies. Install scripts were
disabled. Package artifact identity is not automatically a verified source commit.

| Additional package | Actual selected version | Principal type/runtime question |
| --- | --- | --- |
| @mui/material | 9.6.0 | Overridable component Props, union extension and module augmentation |
| antd | 6.7.2 | Generic Select values/options, inherited Props and callbacks |
| @tanstack/react-router | 1.170.46 | Path/search inference, route-tree generics and loader contracts |
| @tanstack/react-table | 9.3.1 | Feature/data/value generics, dependent column/accessor types |
| react-router | 8.5.3 | Template path parameters, route unions and native navigation |
| zustand | 5.1.0 | Store generics, overloaded setters, subscribe identity |
| @reduxjs/toolkit | 2.15.0 | Payload actions, reducer/thunk generics and state behavior |
| react-hook-form | 7.92.0 | Recursive field paths, indexed value types and form lifecycle |
| zod | 4.6.7 | Distinct input/output inference, validation and errors |
| recharts | 3.11.2 | Typed data keys, callback unions, SVG and chart rendering |
| babel-plugin-react-compiler | 1.0.0 | Actual generated-component eligibility and memoization boundary |

Kotlin Wrappers `2026.11.5` at
[`8b01510fcad3e6dc985fdc759f5f52e3a9ca3f40`](https://github.com/JetBrains/kotlin-wrappers/tree/8b01510fcad3e6dc985fdc759f5f52e3a9ca3f40)
declares `typescript = "^6.0.3"` in `gradle/jspkg.versions.toml`.
The actual `kotlin-node/karakum/kotlin-js-store/package-lock.json` and
`kotlin-typescript/karakum/kotlin-js-store/package-lock.json` resolve 6.0.3.
The latter also pins its declaration input alias to `npm:typescript@6.0.3`.
TS7-oriented generated package-group names do not imply the generator executes
the Go API.

Karakum alpha.133 at
[`64c35307615e4a8b45af736cbb1a2c6afbf8861c`](https://github.com/karakum-team/karakum/tree/64c35307615e4a8b45af736cbb1a2c6afbf8861c)
declares `typescriptVersion = ^6.0.3` and Wrappers 2026.11.2 in
`gradle.properties`; `karakum/build.gradle.kts` consumes the TypeScript wrapper
and the corresponding peer npm package. Both sources retain Apache-2.0 notices.
Microsoft's [TypeScript 7 announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)
confirms the stable CLI versus unavailable stable programmatic API distinction.

## R2-N02: actual upstream declaration failures

A combined real-package Program was run with `strict`,
`exactOptionalPropertyTypes`, `noUncheckedIndexedAccess`, NodeNext resolution and
`skipLibCheck: false`. After correcting the consumer to Table 9's actual
`ColumnDef<TFeatures,TData,TValue>` signature and the ESM declaration import path,
**19 diagnostics remained in upstream declarations**:

- MUI Collapse/Fade inherit an easing field with incompatible optional/undefined
  behavior under exact optional property checking.
- Ant Design's rc-component dependencies include Cascader option/placement,
  PreviewGroup callback and MenuItem inherited-property inconsistencies.
- Redux Toolkit's emitted declaration entries include AsyncThunk configuration
  constraint and TaskAbortError optional-code inconsistencies. Import and require
  declaration paths can report their corresponding copies separately.

These are recorded dependency diagnostics. Extracting a selected type from this
Program is possible, but it is not a clean full-declaration validation result.
Disabling declaration checking would conceal this distinction and is not counted
as a fix. Any production correction must be scoped to the verified package
version, source symbol and input hash, preserve intended native behavior, and
carry positive/negative consumers. R2-N13 closes the tested correction scope in a
separate corrected-input lane: seven pinned files pass strict checking with
independent controls. The original package bytes still produce this nineteen-error
negative baseline; the corrected result does not rewrite that observation.

## R2-N03: structured extraction and compiled contracts

The first expanded checkpoint includes 78 roots from actual npm declarations and focused
language fixtures: closed/open conditionals, infer, mapped key remapping,
template literals, keyof/indexed/typeof, recursive types, overloads, explicit
receivers, constructors, symbol/string/number indexes, optional/rest tuples,
asymmetric accessors, declaration merging and MUI module augmentation.

That checkpoint has no unresolved-type replacement. Explicit upstream any,
unknown, native object and open symbolic nodes remain distinct. This is semantic
extraction evidence, not proof that every node has already become an executable
C# facade. Projection failures remain errors with the relation and requested route.

The C07 record declarations were compiled with .NET 11/C#15 with zero warnings or
errors. They contain independent IDs, typed graph variants, property read/write
separation, generic scopes, predicates, origins and extraction protocol. The React
authoring declarations are compiled in a separate assembly from the semantic
ElementPlan records. The joint contract assembly and connected generated consumers
have their own acceptance gates; compiling declarations does not close them.

## Reconstructible experiment inputs

For the structural corpus, define `Events<T>` with
`[K in keyof T as on${Capitalize<string & K>}]?: (value:T[K]) => void`, a recursive
`Tree { value:number; children:readonly Tree[] }`, a getter of number with a setter
of string-or-number, a readonly tuple with an optional count/rest booleans, and
separate missing/undefined/null property cases. Instantiate Events with
`{save:number;close:string}` and require typed OnSave/OnClose callbacks.

For real roots, select MUI Button color/variant/size/disabled with a declared
tertiary color augmentation; AntD Select<number,{value:number,label:string}>;
Table ColumnDef<{},Row,number>; TanStack route `/rows/$id` with numeric page search;
Zustand StoreApi<Counter>; RTK PayloadAction<number,"counter/add">; RHF nested
user/items paths; Zod object with string name, coerced numeric age and enum roles;
and Recharts LineProps<Row,number>. Preserve full package declaration origins and
separately record every selected member/projection.

Use the exact package versions above, the fixed TypeScript source, the owned graph
and conversion algorithms in [interop-implementation.md](interop-implementation.md),
real Roslyn C#15 compilation, and the shared Linux experimental compiler. Positive
consumers and deliberate wrong-type/missing-required/invalid-literal/unsafe-optional
consumers must be separate compilation units. Generated JS must carry compiler,
source, IR, binding and runtime provenance. The native JS comparator is labelled
as the comparator; it never substitutes for generated C# output.

## R2-N04: generated C# consumers and presence analysis

The first connected projection checkpoint emitted 36 requested root views as 333
C# declarations. The emitted declaration assembly compiled with C#15 with zero
warnings/errors. Thirty independent consumer compilations then produced exactly
the expected result. Positive consumers cover mapped callbacks, required mapped
modifiers, recursive references, overload selection, asymmetric accessor types,
MUI's augmented tertiary color, AntD's numeric value/callback, route parameters and
numeric search, Zod's numeric output, symbol keys, and dependent property access.
Negative consumers exercise missing required members, writes after init, incorrect
callback arguments, invalid literal families, wrong generic values, wrong indexed
results, and nullable/undefined assignments.

The dependent `Box<T>.pick<K extends keyof T>(key: K): T[K]` example projects a
closed shape's keys as `JsPropertyKey<TShape,TValue>` witnesses. Its generated
`Invoke<TResult>` accepts the matching witness, so an ID key returns string and a
count key returns double. C# infers TResult from the witness. Supplying a plain
string key or returning the ID result as double produces the expected C# error.
No object return is substituted.

The binding presence check uses actual Roslyn operations. It propagates Defined,
Undefined and Maybe through the tested local declarations, assignments, user
defined Optional conversions and conditional expressions. An optional native
property that excludes explicit undefined rejects an Undefined or Maybe value with
KJSI1203. The tests include a direct undefined, an aliased local, a conditional
branch and an opaque method result; a known defined local is accepted. This is a
bounded flow experiment. Full CFG joins, loops, interprocedural summaries and the
product analyzer are additional implementation obligations, not implicitly passed
by these thirty cases. Ordinary C# nullable diagnostics are enabled as errors for
the relevant consumer cases.

Two actual generator failures were repaired before this checkpoint: a TypeScript
parameter named `string` needed C# keyword escaping; a unique-symbol property
needed symbol-key metadata instead of a string containing the Checker's display
ID. Named external handles remain explicitly deferred member views. Their
existence does not establish that their entire API has been projected.

## R2-N05: closed requests and template membership

A public TypeScript AST-factory experiment builds imports and synthetic type
aliases from structured requests. Ten requests resolve open conditional,
distributive/nondistributive, mapped/remapped, keyof, indexed, recursive, variadic
and constrained generic forms. Two deliberately invalid constraints produce
TS2344. The normal extraction snapshot now admits those successful closed aliases;
the unsupported direct *open C# projection* still reports its diagnostic and
points to closed specialization or a verified dependent projection.

A separate literal-membership adaptation was compared with the actual 6.0.3
Checker on 186 inputs across six template families: number, bigint, multiple
placeholders, adjacent placeholders, uppercase mapping and boolean/null/undefined.
All comparisons agree. The corpus includes empty strings, spaces, signs, exponent
notation, hexadecimal/binary/octal forms, separators, nonfinite values, repeated
delimiters and Unicode casing. The adaptation follows the pinned
`inferFromLiteralPartsToTemplateLiteral`, `isValidNumberString` and
`isValidTypeForTemplateLiteralPlaceholder` algorithms. Bigint lexical acceptance
is checked against `utilities.ts:isValidBigIntString`; it does not substitute a
Number conversion or assume BigInt constructor syntax is identical.

This verifies concrete runtime checking of string values against those template
families. It does not reimplement symbolic TypeScript inference in the browser;
open inference remains the build-time Checker's responsibility.

## R2-N06: connected React and Linux browser checkpoint

The shared experimental compiler compiled actual C# component bodies, static
handles, object initializers, auto accessors, Context use, state records, updater
closures and SVG attributes through Roslyn Emit, owned typed IR and the static JS
backend. This is the recorded static-IL frontend route, not a claim that a second
IOperation frontend already supports every construct. Framework bindings select
exact declared members/types and retain that replacement provenance. React owns
component invocation through its official JSX runtime.

The initial Linux Chromium 158.0.8127.0 run compared seven generated/native DOM
pairs: four initial component trees, server-markup hydration, and ordinary and
hydrated counter updates. Both counters changed from 0 to 1; Context rendered the
provider value; SVG namespace/attributes agreed. Recoverable hydration errors,
page errors and remaining managed EH activations were all zero. Native comparator
components are separately authored reference code, not substituted generated
bodies. Node SSR also exercised the same generated component implementation.

The expanded Children and Hook dependency collection expressions initially failed
in the compiler's general InlineArray/ReadOnlySpan path. The common memory owner
repaired that path using actual InlineArray metadata, including a single-element
ReadOnlySpan constructor; the React builder now calls the shared span-to-array
operation. Its compiled Children and Hooks subsequently rendered on the server.
The lifecycle, lazy/Suspense, portal, ownership and React Compiler extensions are
recorded below only once their additional comparisons close.

## R2-N07: expanded compiled React lifecycle and ownership

The expanded fixture contains 34 types and 171 compiled methods, with 1,228 owned
IR nodes at its measured checkpoint. It uses the same C# source-to-IR/backend and
actual React 19.3.1. Fourteen generated/native DOM pairs pass in Linux Chromium.
Beyond the initial corpus, these include collection-expression Children, reducer,
ref object, memo/callback/effect dependencies, React 19 callback-ref cleanup,
Task.Yield-backed lazy loading under Suspense, portal content, reused Props and
key evaluation order.

After an update and unmount, both implementations report two effect executions,
two effect cleanups, two callback-ref attachments and two ref cleanups. The tested
ref callback captures its Props: a noncapturing C# lambda can be cached by Roslyn,
so a native reference must reproduce that identity choice before comparing ref
replacement counts. Memo's unchanged Props rerender keeps the label render count
stable. Both normal and hydrated counters update; recoverable hydration/page
errors and remaining EH activations are zero.

The ownership pass reads the shared typed basic blocks and exact resolved
constructor/setter/Element symbols. Its conservative proof recognizes fifteen
fresh sites and retains two reused-object snapshots. It checks constructor purity,
auto setters, aliases and escapes; unknown cross-block ownership keeps the safe
snapshot. The runtime ledger observes twenty-four executions of fresh sites and
two snapshots in this run. Reusing and then mutating a Props object leaves the
first element's title unchanged. A Key/Title/Children initializer records KTC,
with each expression evaluated once; key extraction does not reorder it.

These are Props-copy and semantics measurements. The research compiler still has
method dispatch/runtime scaffolding and is not accepted as the product's final
code-size or zero-overhead backend. Transparent direct field/JSX emission must
retain this proof and all observability requirements through the production
optimizer.

## R2-N08: independent C# export, declaration and TypeScript execution

A separate source file defines Person, a Sample struct, Box<T> and eleven exported
methods. The shared compiler emits 23 real methods and 175 IR nodes. A generic ABI
builder reads their actual signatures, public metadata and source origins. It
produces twenty JavaScript exports through generic boundary adapters; constructor,
method, accessor, closure and async bodies remain the compiled C# bodies.

Seventeen distinct runtime scenarios pass through both generated variants,
independently of npm import/React evidence:

- Signed 64-bit bigint precision, type/range rejection and managed checked overflow.
- Native callbacks, exact callback-exception identity and managed exception export.
- Task<long> to Promise<bigint>, including rejection after an actual managed await.
- Person nominal construction/mutation, reference identity and rejection of a
  structurally similar plain JS object.
- Sample value copying across a boundary and generic value copies.
- A stable closed Box<T> constructor, explicit runtime type tokens for generic
  methods, and reference identity for generic Person values.
- Fresh nonempty/canonical-empty managed string imports.

The ABI—not a handwritten matching declaration—is also consumed by the C04
Babel declaration-AST generator. It emits the `.d.mts` with source/signature/hash
provenance, twenty-six tracked declaration/member entries and twenty-two exported
TypeScript declarations, including the type-token/Box declaration helpers. The
producer verifies the ABI bound hash against the admitted compiler output. TypeToken<T> has an invariant unique-symbol brand; Person and Sample
are nominal facades; Box<T> is branded and its factory returns a typed
constructor. The selected shapes introduce no any fallback.

TypeScript 6.0.3 and 7.0.2 each accept the strict NodeNext positive consumer and
reject all seventeen independent negative lines. Those lines cover bigint versus
number, callback return types, Promise results, generic tokens, nominal mismatch,
Box type arguments/readonly property and nullability. The two compilers can choose
different equivalent diagnostic codes; rejection is checked by the actual failing
source line and obligation. Both positive consumers were then emitted and executed
against the same generated facade, including an awaited task, and passed their
runtime assertions. Keep the seventeen runtime scenarios, seventeen negative
source lines and two compiler runs as separate counts.

## R2-N09: actual React Compiler applicability boundary

`babel-plugin-react-compiler@1.0.0` is pinned independently of React 19.3.1.
Its source commit is
[`5c15c1cd3442f28044217703b5625f98c40042ee`](https://github.com/facebook/react/tree/5c15c1cd3442f28044217703b5625f98c40042ee),
MIT. The inspected call chain is
`compiler/packages/babel-plugin-react-compiler/src/Entrypoint/Program.ts`:
`findFunctionsToCompile` → `getReactFunctionType` → compilation and
`applyCompiledFunctions`; OPT_OUT_DIRECTIVES includes `use no memo`.
Related actual fixtures include `infer-functions-component-with-hook-call`,
`infer-functions-component-with-jsx` and
`infer-skip-components-without-hooks-or-jsx`.

Running its ordinary infer mode over this experiment's complete generated module
produces no CompileSuccess event. A native Hook component is eligible. A forced
`use memo` wrapper around an opaque `managed.invoke(...)` is also transformed,
but its cache cannot see the Hook state inside that invocation. In the actual
browser negative control, clicking leaves that wrapper at 0 while the native
component and `use no memo` wrapper both become 1. No page error is necessary for
this semantic failure.

Therefore eligibility must be proved against the emitted component and Hook
calls. Use a compiler-visible direct component region with valid effects and
dependencies before opting in; otherwise preserve `use no memo` at the public
wrapper. This is a measured boundary and a concrete implementation route, not a
platform exclusion or a claim that adding the Babel plugin completes support.

## R2-N10: source-preserving native argument presence

The static-IL route cannot recover an omitted optional argument from its emitted
default value: `Inspect()` and `Inspect(7)` can otherwise have identical argument
values. The shared compiler now has an explicit pre-Emit native-call-site step.
It uses the actual `IInvocationOperation` and `IArgumentOperation.ArgumentKind`,
records the selected symbol, original source span/hash and each argument's source
ordinal, and generates an attributed trampoline for that particular call site.
The original named argument list is retained. Its .NET body calls the original
facade; the JS binding selects the declared native member using the trampoline's
exact metadata. No PDB-span or literal-value heuristic identifies omission.

Eleven actual C# scenarios pass through both generated and optimized variants.
An omitted trailing argument produces native arity zero; explicitly passing the
same default produces arity one. Interior holes remain undefined slots without
shifting later values. Named arguments evaluate in source order, producing traces
312 and 31, while their captured values reach native positions 1/2/3 and
1/undefined/3. Missing nullable, explicit null, missing Optional, explicit
undefined and explicit zero remain separate. The original and rewritten .NET
assemblies also return identical results for thirteen oracle requests, including
both side-effect traces. This independently checks that the pre-Emit rewrite
preserves the tested managed semantics.

The measured rewritten fixture contains six types, 34 methods and 186 owned IR
nodes. The publication records the binding inputs, native adapter/helper closure,
rewriter source hash, call-site sidecar and original source provenance. These
eleven scenarios and two optimizer variants are separate counts.

This bounded implementation currently admits accessible ordinary static,
nongeneric native methods without ref/params/extension signatures. Other shapes
receive an explicit KJSI1800 diagnostic in this experiment. Production support
must extend the same source-bound presence mechanism to those forms, preserve
their exact argument/conversion/ref semantics and validate source mapping through
the trampoline. The source-operation frontend can directly populate the same
NativeCallPlan; neither route may replace presence with trailing-undefined
trimming or silently treat this bounded restriction as a platform limit.

## R2-N11: compiled npm state, routing, validation and table consumers

The common Checker extractor and C# projector generate the declarations consumed
by actual C# source. The common compiler then emits the C# methods, closures,
generic component bodies and object initializers. A graph-driven native adapter
selects exact member metadata, preserves native property names and converts
callbacks through the shared foreign-entry protocol. It contains no package-name
or scenario-name branch.

The first connected corpus uses Zustand 5.1.0, React Router 8.5.3, Zod 4.6.7 and
TanStack React Table 9.3.1. The application TypeScript module closes the selected
generics, defines its Zod schema and selects the actual table feature set. Those
application setup functions are explicitly TypeScript adapter bodies. The C#
consumer, updater/accessor callbacks and React component bodies are compiled C#.

| Actual generated consumer | Native comparison and result |
| --- | --- |
| Zustand subscription, two updates and unsubscribe | The listener sees current/previous values 3/1; after unsubscribe the final state is 4; the encoded result is 3104 |
| Zustand functional update | The C# callback reads the typed prior state and produces the native label `hello!` |
| React Router literal path match | `/users/42` produces typed parameter `42`; an unrelated path returns null |
| Zod valid input | The generated input shape and native schema produce `Ada:42:1` |
| Zod invalid input | The actual ZodError and its name/age issue data agree with the native control |

These are six independent scenarios, each executed against both emitted
variants. All twelve executions pass with zero residual EH activations. An early
failure in multi-part string concatenation was a shared managed-runtime defect;
the runtime owner fixed the exact string-array overload and added an independent
.NET comparison. The consumer source was not rewritten to bypass it.

Two compiled React scenarios also match native SSR through both variants. The
table component passes a C# generic row accessor into the actual TanStack Hook
and initially renders `4,7`. The generic component closes `GenericLabel<string>`
and renders `typed!`. In Chromium 158.0.8127.0, those two initial comparisons and
the table's post-click comparison all pass: changing Hook state produces `6,10`.
Repeated lookup of the same closed generic component handle returns the same
native function; the int and string instantiations are distinct. Browser errors
and residual EH activations are zero.

Twenty independent C# consumer checks cover the generated required/init members,
wrong numeric values, callback rows/results, overloads, router literals and
nullability, schema fields, and generic Props inference. Keep these compile checks,
the six runtime scenarios, the two SSR cases and the three browser comparisons
separate. They establish this connected subset; they do not establish every
export of these packages or the entire browser/Node ecosystem.

## R2-N12: exact UTF-16 through C# source, metadata and native properties

An actual TypeScript property key contains quote, backslash, U+0085, U+2028,
U+2029, an isolated high surrogate, an isolated low surrogate and a supplementary
pair. Its twelve UTF-16 units are:

```text
113, 34, 92, 133, 8232, 8233, 55296, 120, 57343, 121, 55357, 56832
```

The first experiment escaped each code unit correctly in a regular C# string
token, but stored the property name as an attribute string argument. Actual
Emit/PE attribute decoding replaced each isolated surrogate with replacement
characters. Escaping the source token therefore did not close the metadata
boundary. The pinned Runtime source independently documents the relevant
representation: [BlobReader.ReadSerializedString](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Reflection.Metadata/src/System/Reflection/Metadata/BlobReader.cs)
reads a length followed by UTF-8, and
[CustomAttributeDecoder.DecodeArgument](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Reflection.Metadata/src/System/Reflection/Metadata/Ecma335/CustomAttributeDecoder.cs)
uses that path for attribute strings.

The corrected generator uses a typed `ushort[]` attribute argument when a key
contains an unpaired surrogate. The emitted metadata is read back as actual
numeric attribute elements, range-checked and reconstructed by code unit.
Ordinary valid UTF-16 names can retain the string attribute. Literal-family
attributes are markers: their exact values come from the owned binding graph,
not from a delimiter-joined metadata string.

The fixed experiment regenerates the C# declaration, compiles a real object
initializer and getter through the shared compiler, and executes both JS
variants. The metadata name, native object's key, native stored value and managed
getter result all preserve all twelve units; both executions leave zero EH
activations. The original failing observation is retained as a negative control.

C06/C07 now use the canonical `NativeUtf16Text(ImmutableArray<ushort>)` payload
for native keys/literals/template segments/module specifiers/import-export names
and selected native member names. C04 uses the same payload for arbitrary native
text. The independent contract-consumer roundtrip and invalid-unit check belong
to [the public contract ledger](public-contracts.md#4-actual-local-compilation-and-contract-observations),
not to this two-variant source-compilation count. This experiment does not claim
that every module resolver accepts arbitrary text; it requires the original units
to reach the resolver and its diagnostic without prior replacement.

## R2-N13: explicit corrections for pinned upstream declarations

The original nineteen strict upstream errors in R2-N02 remain recorded. A
separate CompilerHost overlay now applies reviewed AST edits to seven exact
declaration files. It validates package version and the original SHA-256 before
finding the declared syntax node, records each original source span and output
hash, and leaves installed package files unchanged. The corrected whole graph
has zero diagnostics with TypeScript 6.0.3 and `skipLibCheck: false`.

| Pinned package and files | Bounded correction |
| --- | --- |
| `@mui/material` 9.6.0, Collapse/Fade `.d.mts` | Omit inherited `easing` before retaining each component's existing declared easing member |
| `@rc-component/cascader` 1.26.0, Cascader `.d.ts` | Omit the inherited placement conflict; substitute the existing ValueType alias body at its two Required<OptionType> uses |
| `@rc-component/image` 1.10.1, PreviewGroup `.d.ts` | Omit the inherited imageRender member before retaining the group's existing current-aware callback |
| `@rc-component/menu` 1.6.3, MenuItem `.d.ts` | Omit conflicting DOM className/style members while retaining the existing MenuItem declarations and their exact optionality |
| `@reduxjs/toolkit` 2.15.0, `.d.ts` and `.d.mts` | Remove an identity mapped wrapper around the existing thunk-config intersection; permit the explicitly undefined error code already produced by TaskAbortError |

The Cascader edit does not add DefaultOptionType as an intersection: its index
signature could change the `keyof` branch and silently change the public result.
The overlay instead substitutes the original alias's AST with its actual type
arguments. Independent type equalities check default keys, a custom numeric key,
multiple selection and Required optional-value removal.

The independent corrected consumer has zero positive diagnostics and rejects all
ten marked negative source lines. These check easing, cascader value/nesting,
exact menu optionality, group callback information, thunk state/rejection override
and serialized-error code. A native RTK control verifies that TaskAbortError can
own an undefined code and can also carry the supplied string code. No any or
object fallback is introduced by these edits.

Corrections remain package/version/content-specific compatibility artifacts.
They are not silent alterations to TypeScript semantics and are not evidence
that every corrected component has executed. Native component execution has its
own acceptance corpus; a changed version/hash or unmatched AST must stop the
correction with an actionable diagnostic.

## R2-N14: compiled component libraries, callable objects and indexes

The final connected npm consumer comprises 121 types, 471 methods and 2,398 owned
IR nodes. Its actual Checker input has 31 roots; the common projector emits 48
facade declarations. Selected library generics are closed in an explicit
application TS module. All C# component bodies, callbacks, state changes, property
initializers and async consumer methods use the same compiler as R2-N07/N08.
The native binding adapter has no package/scenario-name branch.

| Real installed library | Typed source and observed execution |
| --- | --- |
| MUI 9.6.0 | A Component<MuiProps> for Button carries its declared color/variant/click types; the compiled Hook update changes the button text from 1 to 2 |
| AntD 6.7.2 | Select<number,Choice> keeps numeric value, typed options and onChange; selecting Two changes both native selection and the compiled visible value from 1 to 2 |
| React Hook Form 7.92.0 | The application adapter uses useForm/useWatch with numeric age and min/max validation; compiled state changes 12 to 200 and actual validation changes true to false |
| Recharts 3.11.2 | A typed Row/number line data-key callback executes compiled C#; native and compiled paths/dot coordinates agree, including `M5,80L315,42.5` |
| Redux Toolkit 2.15.0 | A callable action creator retains Invoke and Match; numeric payload 7 matches and an unrelated string is rejected by the actual runtime predicate |
| TanStack React Router 1.170.46 | Compiled C# awaits the selected Promise API and reads typed id/page/path; the browser navigates to `from-csharp:3:/users/from-csharp` |

All four component-library trees match native SSR for both JS variants: eight
executions. In Linux Chromium, four initial comparisons, three interactive
updates, two form-validation comparisons and one client-navigation comparison
pass. Chart callbacks are observed on both sides; the exact callback count is
instrumentation, not a portable React scheduling contract. AntD comparison uses
its selected label, value and expanded state; focus-dependent aria-live text is
not assumed identical after sequentially interacting with two independent roots.
There are no page errors or remaining managed EH activations.

The locked transitive `@tanstack/router-core@1.171.39` selects
`dist/esm/isServer/server.js` in Node and
`dist/esm/isServer/client.js` in the browser bundle. The Node invocation correctly
retains `start:1:/users/start`; that server-conditional no-op is not counted as
client navigation. The generated/native browser comparison establishes the client
route separately. Runtime and declaration conditions must both enter the package
contract, because a type-correct import does not force the same host behavior.

Two additional compiled scenarios expose indexed-read semantics. A number map's
missing key yields undefined, its SetIndex accepts number, a native string array
preserves the changed managed/native string, an out-of-range index is absent,
and a readonly map reads its number. Reading Value on a missing optional array
element reaches the C# InvalidOperationException handler. These join the two RTK
and one Node-conditional navigation scenarios as **five scenarios in each of two
variants**. They remain separate from R2-N11's six scenarios.

The expanded npm C# consumer compilation has **33 independent units: eight
positive and twenty-five negative**. Added cases reject treating an optional
index read as double, writing Undefined to a number index, mutating a readonly
index, a wrong array value, invalid MUI literal/callback, wrong AntD value,
wrong chart callback row and wrong RTK payload. The original twenty cases in
R2-N11 are a subset of these thirty-three, not additional cases to sum.

This closes the selected imported views and interactions. It does not claim the
full polymorphic MUI surface, all RTK reducer/thunk/cancellation operations, every
RHF field-path form, chart layout feature or route lifecycle. Their exact product
acceptance obligations remain in JS-NPM-CONFORMANCE and JS-REACT-ECOSYSTEM.

## R2-N15: compiled Node consumers and actual resolution conditions

A second application module uses the original Node EventEmitter, fs/promises,
path and Buffer APIs. Its five Checker roots yield two generated facade types.
The common compiler emits 38 types, 64 methods and 423 owned IR nodes. Four
scenarios pass in both generated variants:

1. One compiled listener is registered on two channel objects. Events produce
   `A:xB:y`; off/remove prevents a later A event from reaching the listener.
2. Both objects share the same original prototype function. Re-reading one
   object's method returns the same bound C# view, while another receiver gets a
   distinct view. Receiver preservation is measured rather than inferred from
   an identical function pointer.
3. Compiled async C# writes and reads `C#→Node✓`, obtains its twelve UTF-8 bytes
   and `korda.txt` name, and removes the temporary file in the application adapter.
4. An actual ENOENT rejection crosses Promise/Task and reaches the C# catch.

The on/off declarations deliberately use different callback node IDs and
parameter names. Successful removal therefore checks conversion-contract identity
rather than reuse of the same Checker-local node. All eight executions leave
zero EH activations. The same Node-only adapter fails an actual browser bundler
with four unresolved builtin imports: events, fs/promises, path and buffer. This
is a measured host rejection by the bundler, not an already implemented Korda
capability diagnostic. Abortable filesystem, Buffer aliasing and stream semantics
retain their separate first-round/native and future compiled acceptance lanes.

A private conditional-export fixture then runs **eighteen TS6 compilation/config
executions** with `skipLibCheck:false`. They cover NodeNext import versus require,
Bundler/browser conditions, correct and wrong branch literals, paths aliases,
a blocked private package subpath, Node without DOM versus a DOM library input,
exact optional writes, unchecked index reads, augmentation with a required member,
an unknown compiler option and two versions of one cache input. The alias target
requires an explicit ESM-compatible extension in this configuration; its omitted
extension negative is preserved. The same package executes through real Node
import, require and `--conditions=browser`, producing the three intended runtime
branches.

The extraction records the actual resolver mode and selected declaration inputs,
root/extended config hashes, complete parsed option values with provider version,
Program input hashes, package manifests and correction lineage. Changing only the
indexed-access option changes both options and extraction-input fingerprints.
Unknown options produce TS5023, rather than being silently omitted from identity.
This proves these finite resolver/cache observations; it does not establish a
production incremental watcher or full project-reference build implementation.

## R2-N16: stable graph identity and final artifact admission

Independent review found two defects in the initial scratch fingerprint:
index-key/binder-array references leaked local IDs, and same-file unique symbols
could merge by short name. The corrected algorithm follows the node/shape/signature
schema, retains qualified lexical symbol identity and refines the reachable graph
before assigning a canonical rooted descriptor. Diagnostic TS symbol display IDs,
source spans and unrelated declarations no longer supply public names.

Three actual Checker/projector inputs compare the original program, insertion of
an unrelated export, and an intentional property-type change. Five root
fingerprints cover a recursive shape, dictionary, generic Box, conditional/infer
and symbol-key shape. All seven generated type names remain identical after the
unrelated insertion even though the selected root's local ID changes from t18 to
t20. The actual semantic change changes its affected name. Two namespaces with
same-named unique symbols remain distinct. Six separate graph controls check
renumbered index/binder edges, nominal distinction, duplicate-subgraph sharing,
bisimilar recursive cycles, literal `t1` text and rejection of missing stable
symbol identity. This is finite graph normalization evidence, not a claim to
decide general TypeScript type equivalence.

The final broad structural snapshot has 88 roots, 10,051 nodes and 446 symbols,
with zero unresolved replacements and zero corrected declaration diagnostics.
Forty-two requested projections emit 331 declarations; the direct open conditional
request retains KJSB1201 and its closed-specialization route. The declaration
assembly builds with zero warnings/errors, and the original thirty independent
C# consumers still pass, comprising thirteen positives and seventeen negatives.
The earlier 78-root/333-declaration snapshots remain historical checkpoints.

All executable lanes above were rebuilt after the final shared compiler/runtime
and interop-adapter fixes, then admitted with the common publication validator.
It verifies completed publication, matching run/provenance identity, artifact
hashes and the current transitive provider/helper closure. Browser build manifests
also identify every actual input and bundle hash, checked before Chromium runs.
Export declaration generation independently requires the actual admitted bound
hash and records its run/provenance. The seventeen export scenarios pass in each
of two variants; both TS6/TS7 emitted positive consumers execute successfully.
The declaration negatives remain seventeen failing source lines per compiler.

The final rerun preserves R2-N07's fourteen browser comparisons, R2-N11's three,
R2-N14's separate library/lifecycle counts, R2-N10's eleven scenarios in two
variants and thirteen original-versus-rewritten .NET observations, and R2-N12's
twelve-unit roundtrip in both variants. The React Compiler opaque-wrapper
stale-state negative also reproduces against the admitted final source output.
No sum of these heterogeneous observations is presented as a complete API count.
