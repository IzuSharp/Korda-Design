# Korda native JavaScript architecture

Status: research-backed proposed architecture, candidate contracts 0.2.0, Korda-React-01.
This study selects and tests mechanisms; it does not claim a production compiler
or authorize product implementation. The independent [contract index](contracts.md)
is the normative cross-module map.

The [platform BCL feasibility decision](platform-bcl-feasibility-round4.md)
selects shared official algorithms plus a JS platform layer and compatible IL
providers. A real ordinary-assembly/shared-source/static-JS experiment supports
that route. The decision preserves this compiler architecture; the narrow C13
framework-only batch profile is not the full product architecture or a mandate
to import every CoreCLR implementation body.

## 1. Product target

Kotlin/JS plus Kotlin Wrappers is the minimum complete product reference:
language, stdlib, native interop, JS/TS exports, typed npm libraries, browser/Node,
shared code, modules, optimization, incremental builds, debugging and local
tooling. The [Kotlin matrix](kotlin-parity.md) records actual released behavior and
restrictions. It does not define the maximum C# feature set.

The [C# inventory](language-coverage.md) independently starts from stable language
history and specification clauses, then checks current Roslyn/runtime behavior.
The [Target Profile](csharp-target-profile.md) separates internal language,
standard library, JS import and JS/TS export. Implementing a React component does
not accept any of those entire axes.

The shared public declarations live in one pure Korda.JavaScript.Contracts
assembly, with distinct namespace/file ownership and no provider dependencies.
[public-contracts.md](public-contracts.md) defines its complete compilation units.

The output is ordinary JavaScript with declarations and source maps. Normal
compiled code does not run in a CLR, managed Wasm runtime or mandatory interpreter.
Specific dynamic-code APIs may link a separately validated portable-IL interpreter
under CSP. This is a scoped capability and does not replace static compilation.

## 2. Selected compilation and ecosystem paths

```mermaid
flowchart TD
  C["C# source and generators"] --> R["Public Roslyn binding and source plans"]
  R --> P["Roslyn Emit, PE and portable PDB"]
  P --> V["Verified static IL import"]
  V --> I["Owned canonical region IR"]
  I --> L["C# semantic passes and linking"]
  L --> A["Owned JS AST and public ABI"]
  A --> B["Mature printer adapter"]
  B --> O["ESM, declarations and maps"]
  N["npm declarations"] --> T["Actual TypeScript Checker"]
  T --> G["Binding graph and C# facade"]
  G --> R
  W["C# service contracts"] --> M["Wire model and generators"]
  M --> C
```

The wire path is staged across a built contract unit and final consumer
compilation. It is not a cyclic source-generator fixed point. JS-C12 defines
pre-generated bindings, contract build/extraction, context/client generation and
the final frozen input snapshot.

Roslyn owns C# overload/type/accessibility/nullable/escape decisions. The selected
main route is hybrid: capture source/native/React semantic plans through public
binding/operations, reuse official Roslyn.Emit synthesis, then verify and import
static IL into the owned canonical region model. Binary-only assemblies share the
same verified import. Direct public-operation adaptation remains a targeted entry
for analysis and transformations; it is not a requirement to reimplement every
Roslyn synthesized closure, record and async body a second time.

Durable exact symbol/call-site identities bind pre-Emit plans to their consumers;
PDB spans alone are not a semantic join. Complete signatures, modifiers,
accessibility, MethodImpl associations, raw literal/RVA data and EH clauses survive
import. Release Emit does not authorize loss of remaining managed semantics.
The broad experimental compiler has a bounded typed-CFG importer. R2-L16 separately
materializes the actual public canonical region records, verifies them in an
independent compiled consumer and emits static JavaScript from that verified
module-plus-resolver closure. Its loop/ref/filter/finally/async corpus closes that
bounded seam; complete IL/canonical verification and general module loading remain
implementation gates. The core owns its types and passes and exposes no Roslyn
private/provider objects. Detailed source and experiment boundaries are in
language-implementation and JS-C02.

Kotlin contributes verified architecture, algorithms and fixtures: typed IR,
ordered passes, semantic artifacts, graph reachability and incremental dependency
tracking. A literal Kotlin backend transplant would bring Kotlin/JVM assumptions
that do not implement C# copy/ref/decimal/EH/awaiter behavior. The detailed route
comparison is in JS-C02 and JS-C04.

The backend uses a provider-independent typed JavaScript/declaration AST and an
isolated build-time Babel generator adapter. The real TypeScript Checker supplies
npm type semantics and validates declaration consumers; it does not supply C#
runtime semantics. Actual React/npm runtimes remain unmodified dependencies.

## 3. Semantic ownership before syntax printing

C# meaning is explicit before JavaScript generation:

| Concern | Chosen semantic strategy | Evidence / owner |
| --- | --- | --- |
| Numeric widths, checked operations and decimal | Typed operations, deliberate coercions/range checks, BigInt and Decimal helpers | DS-06/15; semantic-validation; JS-NUMERICS/DECIMAL |
| Value types, refs, boxing and generics | Locations/copy/box operations, type dictionaries, stable dispatch and constructed-type static state | JS-C03/05; JS-DECLARATIONS/LOCATIONS |
| Patterns and synthesized members | Bound decisions and source-attributed synthesis recipes | Roslyn DS-12–14; JS-PATTERNS/DECLARATIONS |
| Exceptions and cleanup | Structured regions, first-pass filter search and second-pass unwind, explicit host barriers | JS-C03/05/06; JS-EXCEPTIONS/INTEROP |
| Async and iterators | C# awaiter/builder/state-machine semantics and cleanup; Promise only at the declared boundary | DS-10/17/18; JS-ASYNC/ITERATORS |
| Strings and other identity-sensitive values | Preserve observable managed identity; erase representations only when lossless and unobservable | JS-C05; JS-TEXT/LOCATIONS/INTEROP |
| Dynamic/reflection/expression and portable IL | Retained descriptors, typed binder/trees, verified IL-to-IR and scoped no-eval execution | DS-19–21; JS-DYNAMIC/PORTABLE-IL |
| BCL | Symbol-level compatibility manifest and independently ported/host-adapted families | JS-C01/05; runtime and BCL shard tasks |

A generated `a + b` is insufficient evidence for Int32 overflow, string reference
identity or user-defined operator semantics. A native Promise is insufficient
evidence for synchronously completed C# await. A native outer catch is insufficient
evidence for exception filters before finally. The actual local experiments
include counterexamples to these tempting simplifications.

The production goal is to retain ordinary structured control as JavaScript. The
current experimental backend proves selected acyclic and single-entry loop
rewrites under a code-size gate; other valid regions retain the local fallback. The compiler does not
force every method into a dispatcher or every value into a wrapper. A dispatcher,
identity wrapper, metadata record or helper is used when its semantics require it,
then optimized only under a verified proof.

## 4. Native interop and TypeScript boundaries

JS-C06 has separate import call plans and a public export ABI. It preserves
receivers, overload identity, ordered evaluation, null/undefined/absence,
callbacks and lifetime, arrays/views/copies, errors, modules and Task/Promise
conversion. C# nominal objects and JS structural objects are not accidentally
interchangeable.

TS6's verified stable public Program/Checker API is the selected extraction
adapter; actual TS7 stable CLI consumers are mandatory, and its shipped explicitly
unstable embedding API was separately exercised. All adapters feed one owned
BindingGraph. There is no regex declaration parser or universal object/any fallback.

Type graphs preserve aliases, overloads, generic constraints, unions/intersections,
mapped/indexed/template/conditional forms and recursive references. Closed
projections are resolved by the real checker; symbolic relationships retain an
explicit projection/instantiation contract and diagnostics. Requiredness and
optional write semantics are not inferred from a printed type string.

Internal C# support remains independent from the raw export ABI. A ref-like type
may be fully supported internally and require a scoped adapter at a JS boundary.
Conversely, a structural imported type has no automatic C# class identity.
The coverage records keep those facts in different columns.

## 5. One React API

[JS-C08](react-props.md) owns the only component authoring model:
a typed `Component<P>` handle and `React.Element(handle, new() { ... })`.
Props declarations use required/init, target typing, collections, generics and
Lambdas. Optional callbacks use the actually compiled `new(value => ...)`
spelling where a JsOptional delegate needs a target type.

A function component is declared once as a typed handle; React owns its invocation
and Hooks. Handles also represent intrinsic tags and exotic/memo/lazy components,
so they are not ordinary public delegates with an Invoke path. No Fluent Builder
or equivalent alternate authoring API is maintained.

Fresh transparent Props can lower to a native object literal and actual JSX
runtime call. Key is separate; React 19 ref is an ordinary Props field. Reused
mutable Props take an ordered snapshot so React development freezing cannot mutate
C# observable behavior. Any nominal/boxing/identity observation requiring metadata
or a wrapper is preserved. Zero avoidable overhead is an optimization target,
not permission to change language semantics.

Real Radix and TanStack bindings, browser interaction, ref/effect cleanup,
SSR/hydration and modern APIs have separate coverage. A successful Counter does
not establish the full React ecosystem.

## 6. Full Stack, shared code and tools

JS-C10 uses one C# contract -> canonical wire graph -> generated typed client,
exact codec and optional server adapter. Int64/decimal/date/presence/negative-zero
rules are deliberate protocol decisions. Same-driver source-generator visibility
is not assumed. Official .NET source-generated JSON and optional ASP.NET/Native
AOT supply server integration.

Managed DTO codecs preserve constructor/init/accessor/callback ordering and
string identity. A lazy UTF-8 token cursor and ConstructionPlan feed ordinary
managed IR, including the serializer's own catch/rethrow scope; no foreign-call
boundary or whole parsed object substitutes for that behavior. Default ordinary
bodies buffer bytes and use synchronous full-input materialization on both
targets, while NDJSON does so per bounded frame.

JS-C11 separately compiles business rules for .NET and JS and traverses client
dependency/capability closure, including generators, callbacks and type
initialization. It also filters maps/assets/source content; DCE of an unused
server method cannot make whole-file sourcesContent safe.

JS-C12 integrates ordinary MSBuild, npm, Vite, Node/browser tests, real maps and
debuggers. Frontend cache, backend cache and Vite cache have separate ownership.
Semantic body changes invalidate inlined consumers even when signatures are
unchanged. Normal deployment produces static assets or Node packages.

Packages are independent: compiler, runtime, native interop, binding generator,
browser/Node, React client/server, Code First and server integration. No third-party
UI library or database provider is a compiler-core dependency.

## 7. Decisions that are deliberately not claimed as results

The following require future product implementation and acceptance: exhaustive
stable C# conformance, complete symbol-level BCL compatibility, arbitrary npm
catalogue coverage, required Linux host adapters and the declared Linux browser
matrix, final
IDE experience and product performance budgets. Their algorithms, owners and
tests are specified in the Plan; they are not silently deleted from scope.

Current evidence distinguishes actual source compilation, manually constructed
semantic models, source inspection and design inference. Exact results are in
the domain validation records. First-round independent review found and drove
fixes to generator staging, optional Props, identity, EH host boundaries and
numeric wire behavior; [review.md](review.md) preserves that bounded review.
The [second-round review](review-round2.md) records actual generated-code and
source-port increments, complete compiled implementation contracts and remaining
product acceptance boundaries.

Linux is the only current operating-system target. Other operating-system ports
are not current work or acceptance prerequisites. Linux-hosted browser and Node
profiles still have distinct host capabilities and must be tested separately.

The research/design stage can be accepted only after the concrete contracts,
coverage/source maps, necessary bounded experiments, independent task DAG,
reviews, applicable document CI and two unmerged PRs are complete. It does not
accept or start the future production implementation.
