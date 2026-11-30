# JavaScript backend, modules, reachability and incremental artifacts

**JS-C04, version 0.2.0 candidate.** JS-C03 defines the semantic input in
[compiler-ir.md](compiler-ir.md). This contract owns lowering of that input into
JavaScript syntax, declaration syntax, linkable artifacts and reachability
summaries. JS-C12 owns MSBuild/Vite/editor orchestration; JS-C06 owns import and
export semantics. None of these contracts makes React a compiler-core dependency. Complete declaration shapes are authoritative in [public-contracts-backend.md](public-contracts-backend.md); [public-contracts.md](public-contracts.md) records the shared `Korda.JavaScript.Contracts` assembly and compile-checked producer/consumer boundary. This document owns algorithms and invariants, not a second declaration schema.

## 1. Selected route and alternatives

The selected route emits **JavaScript directly from the canonical typed region IR**,
with `.d.mts` generated from the same frozen public ABI model. A build-time
adapter uses Babel's mature AST generator for syntax and source maps. Optional
module-format adapters use mature Babel module transforms. Babel, Roslyn and the
TypeScript Checker are not shipped in application runtime bundles.

| Route | Strength | Material limitation | Decision |
|---|---|---|---|
| Roslyn binding/source plans → official synthesis/static IL import → canonical region IR → JS AST/JS and declarations | One semantic lowering pipeline, explicit runtime requirements, original C# origins and normal JS modules | Requires implementing C# semantics and a typed JS AST adapter | **Selected**; semantic probes, printer/maps and real bundler/browser follow-up provide bounded evidence |
| Roslyn semantic IR → TypeScript → JavaScript | A mature TS checker/printer can validate an intermediate syntax layer | TS types cannot supply checked arithmetic, struct copies, exception filters, generic statics or awaiter behavior; adds another full representation, compilation and mapping stage | Useful diagnostic/experimental output, not the canonical production route |
| Translate C# syntax directly to JS/TS | Simple toy output | Loses bound overloads, conversions, ref categories, source evaluation order and many modern language constructs | Rejected as a compiler architecture |
| Feed translated operations into Kotlin IR/backend | Mature lowerings, runtime, DCE and KLIB ecosystem | Kotlin IR and lowering invariants encode Kotlin semantics; C# still needs major extensions; introduces JVM/compiler-version coupling | Use algorithms/tests selectively; do not adopt the whole backend as an implementation dependency |
| Depend on TypeScript 7 internal Go AST/emitter | Mature TS compiler techniques and potential throughput | Public CLI is stable; the inspected programmatic API is explicitly unstable, and Go internal compiler objects are not a stable cross-language IR | CLI validation and isolated research adapter; not the core backend contract |
| Write a complete custom JS printer | Full C# implementation-language control | Precedence, lexical edge cases, modern syntax, escapes and map composition are already solved and heavily tested upstream | Not selected for initial product; reserve replacement behind the emitter protocol if measurements justify it |
| Compile application to a managed Wasm runtime | Broad existing CLR behavior | Changes the requested native-JavaScript execution/product model and imports a runtime architecture the task excludes | Not the default or substitute target |

The Kotlin architectural source map is KS-01–KS-14 in
[kotlin-sources.md](kotlin-sources.md); Babel sources are BS-01–BS-05. The TS7
finding is independently documented in
[typescript-sources.md](typescript-sources.md). Actual bounded probes are
[KV-01–KV-10](kotlin-validation.md). The C# semantic oracle remains .NET, not
Kotlin or TypeScript.

## 2. Target policy and output contract

The initial native-JS profile requires **ES2020 host capabilities**, including
BigInt. The compiler can emit conservative syntax where useful, but cannot make
BigInt work on a host without BigInt simply by changing a syntax target flag.
An older-host profile would need an explicitly selected fixed-width arithmetic
implementation and its own tests. It is not a silent lossy Number fallback.
Browser and Node API availability is a separate host profile under JS-C09/JS-C14.

Default library outputs are:

```text
package.json
dist/index.mjs
dist/index.d.mts
dist/index.mjs.map
dist/chunks/<stable-module-id>.mjs
korda-js/manifest.json
korda-js/ir/<content-hash>.json
korda-js/dependencies/<content-hash>.json
```

The `korda-js` semantic artifact can be in the package's compiler-facing
distribution or a matching NuGet package, according to JS-C14. A consumer of
ordinary JavaScript needs the `dist` surface, not the compiler IR. Manifest and
ABI versions link the two distributions. The list above is the artifact contract,
not a claim that the proposed package already exists.

Application builds normally keep modules for Vite/bundler processing, allowing
code splitting, npm/CSS/assets and Fast Refresh. The compiler does not bundle
every npm dependency into each emitted file. Ahead-of-time compiled application
code uses ordinary JS execution without a mandatory IR interpreter or CLR
runtime. JS-C05's explicitly requested runtime code-generation family can use
a separately reachable portable-instruction interpreter where host CSP prevents
runtime compilation. That optional feature is not the ordinary execution path
and must not enter bundles which never request it.

An output manifest records schema/compiler/runtime ABI, target profile, root
entrypoints, export hash, module filenames, source-map association, external npm
requirements, side-effect declarations, helper imports and content hashes. The
tool writes outputs to a staging directory and publishes the manifest atomically
only after all required files succeed. A failed print cannot publish a mixture
of old declarations and new JavaScript.

## 3. Typed JavaScript AST

The backend accepts only a verified JS-ready IR capability set. It never guesses
an overload, inserts a C# value copy by syntax heuristic, converts Task to Promise
implicitly, or infers an npm import from a source identifier.

The provider-independent AST is the complete C# discriminated record family in [Backend/JavaScriptAst.cs](public-contracts-backend.md#backendjavascriptastcs). `JS-JS-AST` owns that declaration unit after Foundation's one-time seed. Its node set includes:

| Family | Nodes/payloads |
|---|---|
| Modules | Program, named/default/namespace/side-effect import, named/default/re-export, dynamic import, import metadata |
| Declarations | Function, class, variable binding, lexical scope, parameter, method/accessor, field initialization after semantic lowering |
| Statements | Block, expression, if, while/do/for, switch, label, break/continue, return, throw, try/catch/finally, empty statement |
| Expressions | Identifier reference, exact literal, array/object, property/spread, member/computed member, call/new, unary/binary/logical/assignment/update, conditional, sequence, function/arrow, await/yield when intentionally produced |
| Metadata | Origin ID, resolved lexical binding ID, conservative effects, optional original name, trusted pure-call proof |
| Declaration output | Interface/type alias, type parameter/constraint/default, function/class declaration, property/call/index signature, tuple/union/intersection/reference/array/function types and explicit null/undefined types |

JavaScript and declaration programs have distinct root kinds. A TypeScript-only
node in the JavaScript program is an emitter error; type syntax is never passed
off as executable JS. The declaration node family contains grammar, while
JS-C06's `PublicAbiModel` owns which grammar truthfully describes the boundary.

The AST stores operator enums, not arbitrary operator text. It stores validated
module specifiers and binding identities, not strings of source code. There is
no unrestricted `RawJavaScript` node in ordinary semantic lowering. A deliberate
escape hatch belongs to a separately declared interop capability with source
checking and dependency/effect rules.

### 3.1 Numeric lowering example

For a bound C# `unchecked(a + b)` with Int32 operands, JS-C05 can select a
JS-ready operation equivalent to `(a + b) | 0`. Int32 multiplication needs
`Math.imul`, and checked addition needs a checked helper/range path. A source
`+` bound to a user-defined operator is a call to that operator. These are
different AST inputs; the printer does not choose among them.

The tested printer fixture emitted:

```javascript
export function add(a, b) {
  return a + b | 0;
}
```

The missing optional parentheses are correct under JS precedence. The fixture
was manually constructed after semantic lowering; the separate frontend probe
provides actual Roslyn-to-IR evidence. Keeping those evidence classes distinct
prevents a printer test from being mistaken for a complete compiler.

### 3.2 Names and scopes

Allocate names using resolved binding IDs. Public export names are fixed by
JS-C06. Internal names combine a readable base with a canonical-symbol digest
when needed; collisions extend the digest deterministically. Reserved words,
invalid characters, Unicode identifiers, shadowing, closure captures and
compiler-generated names are checked in lexical scope. String-literal member
names use computed access when necessary. No two overloads collapse merely
because their source names match.

Name tables are frozen before printing and persist across no-change incremental
builds. Module-local source ordering can choose temporary names, but parallel
worker completion order cannot. Minification is a later optional operation;
debug names and the public ABI do not depend on its spelling.

## 4. Isolated emitter protocol

The initial implementation uses a long-lived Node worker with pinned packages:

- `@babel/generator@8.1.4`, `@babel/types@8.1.3` and `@babel/parser@8.1.3`.
- Optional `@babel/core@8.1.4` and module transforms: CommonJS 8.1.4, AMD 8.1.4,
  UMD 8.1.2.

Node is already part of normal npm/Vite development, but its process startup and
serialization costs must still be measured. Reuse a worker across module batches;
do not launch one process per method. The core depends on an emitter interface,
not these provider classes, so another conforming printer can replace it later.

### 4.1 Framing and messages

The protocol name is `korda.emit/1`. Each frame contains a four-byte unsigned
little-endian byte length followed by one UTF-8 JSON object. Standard output is
reserved for framed responses; diagnostics/logs use standard error. The default
maximum frame size is 64 MiB, declared in the handshake. Large projects batch
modules below that bound rather than relying on unbounded reads.

The payload is the canonical `EmissionRequest`, not a provider AST envelope with a different schema. Its `WorkerRequestHeader` carries string request ID, protocol version, generation ID, profile and input hash. Each `EmissionUnit` owns **one module identity**, its JS/declaration programs, its `OriginTable` and its approved `SourceMapInput` content. Equal local origin IDs from two modules cannot share one unqualified table. `EmitOptions` supplies maps, source exposure, ECMAScript target, names, minification and development policy; each `JsProgram` supplies its module format.

`WorkerHello` advertises the exact `ToolIdentity` (version, content, integrity and adapter revision), AST schema, features and maximum frame bytes. `EmissionResult` returns immutable `ArtifactContent` bytes with typed artifact metadata, structured diagnostics, printer identity and the matching input hash. Serialization must preserve these declarations under a versioned mapping, including exact literal payloads; it cannot accept arbitrary provider objects. Unknown node kinds, operators, locations or options fail before publication. All complete signatures are in [Backend/BackendContracts.cs](public-contracts-backend.md#backendbackendcontractscs).

Cancellation is honored between modules. If a synchronous provider operation
cannot be interrupted promptly, the caller terminates that worker, discards the
unpublished batch and starts a clean worker for subsequent requests. Protocol
errors or worker crashes cannot mark a cache entry complete. The build supervisor
owns generation IDs so a stale response cannot overwrite a newer watch build.

The adapter uses `configFile: false` and `babelrc: false` for transformations.
Ambient user Babel configuration must not silently change generated semantics or
cache keys. Only versioned options in the contract reach the provider.

### 4.2 Exact literal transport

JSON's number and string conveniences are not sufficient for all source values:

| Semantic value | Wire payload | Adapter action |
|---|---|---|
| Fixed-width/unbounded BigInt | Canonical signed decimal string, width/sign metadata | Validate canonical spelling; construct native `BigInt`; build Babel 8 BigInt node |
| Float32/Float64 | Exact hexadecimal bit pattern plus width and selected representation | Print native-number expressions only where representation lowering permits them; bit-observable NaN paths use the JS-C05 raw-bit carrier/helper, never unconditional plain `NaN` |
| UTF-16 string literal | Base64 UTF-16LE units | Reconstruct exact code units, including an unpaired surrogate; let the generator escape a JS string literal |
| Char | UInt16 code unit | Lower to the runtime's selected C# Char representation, not a Unicode code-point assumption |
| Decimal | Coefficient/scale/sign data in the semantic helper call | No conversion through JS Number or a printer decimal approximation |

Babel 8's native BigInt literal value was verified locally; a Babel 7-style string
value was rejected. Serializing a Babel AST directly would fail on native BigInt
and would expose a provider schema as the public protocol. The independent wire
model avoids both errors. Provider-version upgrades require adapter tests, not
changes to the semantic core.

NaN needs more than a parseable JS expression. SV-09 records different default
NaN sign bits in the .NET and Node oracles; preserving a payload in one engine's
DataView round trip does not establish a universal Number payload guarantee.
JS-C05 therefore selects a raw-bit carrier/typed-buffer operation for observable
bit flows. A semantic float literal may become a helper call before it reaches
this syntax layer. The printer cannot erase that call or replace it with plain
`NaN`, and lossless JSON transport alone is not evidence of managed bit fidelity.

### 4.3 Declaration printing

The same generator prints declaration ASTs to `.d.mts`/`.d.cts` as appropriate.
This is syntax generation, not compiling C# through TypeScript. KV-09 generated
generic, BigInt, Promise and required/readonly/optional/callback declarations
using public builders; TS 6.0.3 and TS 7.0.2 accepted the positive consumer and
all five expected negative cases under strict and exact-optional checking.

Declarations are generated from the frozen public model, not reconstructed from
minified JS. Private implementation removal cannot erase a public type contract.
An unresolved public type is a diagnostic or a deliberately specified opaque
handle/adapter; it never silently becomes `any`.

## 5. Modules and link algorithm

### 5.1 Semantic modules and output granularity

A semantic module represents a source assembly/project target. A JS output file
may represent a source file, a group of declarations or a whole module. These
identities are separate. Development favors stable per-file/group outputs for
incrementality; production may coalesce them or allow the bundler to choose
chunks. Dynamic-import entrypoints remain separate reachability roots with
declared lazy-loading boundaries.

Each semantic artifact exports a `SymbolIndex`, `PublicAbiModel`, runtime/helper
requirements, direct semantic dependency summary, inline-body references and
initialization descriptors. Imports identify the exact required symbol and ABI,
not only a textual module filename.

The link algorithm is:

1. Read manifests, validate target/schema/runtime ABI compatibility and construct
   the assembly/module dependency graph.
2. Resolve each referenced symbol to a definition or an explicit external binding.
   Check arity, ref shape, generic substitution and dispatch-slot compatibility.
   Report all unresolved/incompatible references with their source origins.
3. Compute strongly connected components. Within an SCC, assign stable symbol
   identities before materializing definitions. Emit class inheritance in its
   acyclic base order and defer cyclic metadata/static-state references through
   descriptor accessors. Do not rely on an early ESM read through a temporal dead
   zone to implement C# initialization.
4. Build slot tables, generic dictionary requirements and initialization edges.
   Produce a resolved module graph and declaration fragments. No optimizer may
   remove an unresolved reference and thereby hide a linker error.
5. Freeze public JS/TS names and boundary bridges before DCE. Add their roots,
   then run the reachability fixed point below.
6. Assign retained declarations to output modules, create imports/re-exports and
   emit maps/manifests. All outputs are deterministic for the same content/config.

### 5.2 Runtime and npm imports

Runtime helpers are symbolic IDs with typed signatures in JS-C05. The linker
maps each used helper family to a versioned runtime package export, coalescing
imports per output module. There is no unconditional import of the complete BCL.
The default core does not know React or a database-specific helper.

An npm import descriptor records module specifier, export path, import kind,
target condition, side-effect status and required runtime version. Default,
namespace, named and side-effect imports have different behavior. CommonJS
interop policy comes from actual package/binding metadata; a universal
`default`-property guess is invalid. Package conditional exports and browser/Node
resolution belong to JS-C07/JS-C14, with the selected resolution included in the
build manifest and cache inputs.

### 5.3 ESM, CommonJS and legacy delivery

ESM is the canonical internal module format. CommonJS, AMD and UMD delivery use
the pinned Babel transforms after semantic lowering. KV-10 executed all three
formats and checked live exported values. UMD/plain-global delivery requires
explicit global mappings; the compiler does not guess a global from an npm
package name. A plain standalone script can use a bundler-produced IIFE with
explicit entry/global exports. This keeps module-format support within the
minimum Kotlin/JS product reference without adopting old syntax as the default.

Disable loose/constant-reexport assumptions unless the ABI proves them safe.
Generated internal imports can use the known compiler-module interop mode;
foreign imports select their recorded mode. A dynamic import requires an actual
loader/bundler strategy for the chosen output format. Unsupported format/loader
combinations produce a precise diagnostic, not a Promise that loads the wrong
module. Module-format tests include cycles, side-effect imports, mutable live
exports, default/named interop and dynamic chunks.

Mixed ESM/CJS package entrypoints can create two copies of module state. JS-C14
must select one canonical implementation instance for a dual package, with
facades that preserve class/function/runtime identities. A CJS canonical module
with an ESM facade is viable for immutable exported bindings; mutable managed
state is exposed through its declared object/property/accessor ABI rather than
copied into an ESM snapshot. If an export shape cannot preserve that identity,
the package must select one module mode or use an explicit adapter and diagnose
the incompatible dual-entry request. Publishing two independently compiled
singleton runtimes is not accepted as transparent dual-mode support.

## 6. Reachability and optimization

The selected algorithm adapts Kotlin's declaration queue plus constructed-class
and virtual-dispatch fixed point (KS-07). It also borrows the explicit dependency
reason discipline studied in .NET Native AOT/ILLink by the C# track. C# semantics
and external escape behavior determine the actual graph.

### 6.1 Graph and roots

Nodes include methods, fields, type descriptors, generic dictionaries, metadata
records, initialization routines, runtime helpers and output module side effects.
Edges have a kind and reason origin. Required kinds are DirectCall, SlotCall,
ConstructType, FieldAccess, TypeInitialization, GenericContext, InlineBody,
MetadataAccess, ExternalEscape, HostCallback, ModuleSideEffect and LazyEntry.

Roots include:

- Application entrypoints, module initializers and requested library exports.
- Methods/properties/constructors reachable through an exported object or a
  documented external callback, including callbacks passed to npm libraries.
- Public boundary bridges, serializer registrations and explicitly retained
  reflection metadata/members.
- Required side-effect imports and operations that may throw or mutate observable
  state, even when their returned values are unused.
- Generic descriptors/dictionaries needed by retained operations and dynamic
  import entrypoints retained by the application.

Reflection can expand roots to a declared set or, when necessary, all applicable
members of retained types. The result may be larger; it is not a reason to
silently remove callable members. The target profile describes APIs that need
explicit metadata preservation or a broader dynamic capability.

`JS-PORTABLE-IL` contributes dynamic-code retention and load-scope requirements.
Runtime TypeBuilder/Assembly.Load can introduce new types, slots and calls;
their declared extension scope must therefore remain open in dispatch analysis.
A newly loaded semantic/portable module carries and validates its complete
dependency closure. References into an existing trimmed module require that
module's declared retention policy or an available compatible implementation;
they cannot silently resolve to removed members. Unknown dynamic use may retain
a broad scope, with its cost reported. Dynamic loading is not an excuse to apply
a closed-world proof that becomes false when the next module is loaded.

### 6.2 Fixed point

```text
enqueue roots with reasons
while work exists or constructed-type/slot sets grew:
    visit each newly reachable declaration once
    add its direct semantic dependencies
    record instantiated/externally-instantiable constructed types
    record reachable virtual/interface slots
    for every newly relevant (type, slot) pair:
        enqueue the actual implementation, bridge and generic context
    apply metadata/export/callback retention rules
remove only declarations outside the completed reachable set
```

Index implementations by slot/type relationships so the algorithm does not scan
all methods for every new edge. Store processed pairs to terminate cycles. The
baseline is conservative for externally extensible classes and objects escaping
to JavaScript. Devirtualization requires proof that accounts for the open host
boundary and declared dynamic-code/load scopes; a C#-only constructed-type list
is insufficient.

The output contains a retention explanation API for diagnostics/performance
reports, such as `export → interface slot → implementation → decimal helper`.
This is essential to explain bundle cost without changing semantics to achieve
a smaller number.

### 6.3 Safe and deferred optimizations

The initial optimization set is typed constant folding, dead local/result
elimination when effects permit, branch simplification, redundant conversion
elimination, copy/boxing elimination with alias/escape proof, direct-call
devirtualization with a closed-set proof, and optional bounded inlining. Each
optimization reports its dependencies and invalidated analyses.

Do not reorder across await, exception search/filter/finally, type initialization,
host calls or uncertain reads/writes. A constructor call is not pure merely
because its result is unused. A JS `/*#__PURE__*/` annotation is emitted only
from a trusted proof/contract; it is not a size-tuning switch. Props literals can
avoid a copy under JS-C08's fresh-ownership proof, while C# ordinary object/struct
semantics remain intact.

Production bundler tree shaking/minification is an additional stage. It does not
replace semantic DCE: a JS bundler cannot infer C# interface dispatch, reflection
or type initialization. Conversely, the compiler should not duplicate mature
bundler handling of npm modules, assets and CSS.

## 7. Incremental compilation and cache contract

Kotlin's separation between source/KLIB compilation and cached IR-to-JS linking
was confirmed by source and KV-03. Korda likewise has separate cache layers:

| Cache | Key inputs | Stored output |
|---|---|---|
| Frontend semantic cache | Source/generated source, compiler/language/options, referenced symbol ABI, analyzer/generator inputs, target profile | Typed IR, diagnostics, public ABI candidates, semantic dependencies and origins |
| Lowering/fragment cache | Semantic body, pass versions/config, relevant runtime ABI, external binding descriptors, observed inline/specialization dependencies | Verified JS-ready declaration fragments and dependency summaries |
| Module/print cache | Retained declarations/root-set hash, name allocation, module format, emitter protocol/package versions/options, origin content | `.mjs`/declaration/map artifacts and manifest data |
| Toolchain package/bundle cache | Runtime implementation, npm lock/resolution, emitted module contents, Vite/plugins/assets/config | Bundled application/library outputs, owned by JS-C12 |

A compiler-version or semantic schema change invalidates incompatible entries.
Runtime helper *ABI* affects compiler lowering; runtime implementation content
also affects packaging/bundling even when emitted import text is unchanged.
Compiler caches must not conceal that downstream change.

### 7.1 Dependency categories and dirty propagation

Each cached declaration/file records direct dependencies with observed hashes:

- `Signature`: parameter/ref/generic/slot/public ABI information.
- `Constant`: consumed compile-time constant or attribute value.
- `Body`: inlined or specialized implementation body.
- `TypeShape`: fields/layout/copy behavior, generic constraints or interface set.
- `Metadata`: retained reflection/serializer information.
- `ExternalBinding`: selected host import/export shape and optionality.
- `Origin`: mapping/name data that can change independently of semantics.

On an edit, compute changed categories, enqueue affected owners through inverse
edges, recompute their summaries, and continue until no observed dependency hash
changes. Removing a file/declaration removes its outgoing and inverse references
and invalidates dependents. A changed virtual target set invalidates relevant
devirtualization proofs. A new export/metadata root reruns reachability even if
method bodies did not change.

Ordinary non-inlined callers need not re-lower solely because a callee body
changed, but the changed callee fragment and any shared chunk still regenerate.
A public signature change can affect frontend binding. A comment-only edit can
reuse semantic IR while replacing origin maps. Inline-body dependencies require
consumer regeneration even when the consumer's source and public ABI are
unchanged; KV-03 observed exactly this case in Kotlin.

### 7.2 Integrity and failure behavior

Entries are content-addressed and immutable after completion. Write a temporary
entry, verify its checksums and manifest, then atomically rename it. A cancellation,
crash, version mismatch or corrupt record is a cache miss with a diagnostic when
useful; it is never permission to use a partially written artifact. Concurrent
builds may share completed blobs but have independent output-generation IDs.
Cache cleanup cannot delete a blob being published by another worker.

For every cache scenario, the acceptance oracle is a clean build under the same
source/configuration graph. Compare runtime behavior, declarations, diagnostics
and normalized artifacts/maps. Faster output is not sufficient if it reuses
stale overload binding, metadata or type initialization.

## 8. Source maps and debugging seam

JS-JS-AST preserves node origins under each EmissionUnit's module and origin table.
JS-SOURCE-MAPS is the single algorithm owner for document resolution, UTF-16
coordinate projection, generated map regions and composition. The downstream
map/build join supplies those source locations to the actual printer; the AST
builder does not maintain a second coordinate projector or require a reverse
dependency on the source-map implementation for its own structural acceptance.

Original C# locations come from the relevant `EmissionUnit`'s JS-C03 origins. The selected frontend retains exact source-plan identity separately from Portable PDB sequence points; a sequence point alone is not a unique join key for native presence/Props semantics. Convert UTF-16 offsets to one-based
lines and zero-based columns for Babel; preserve exact source paths relative to
the project root. Map generated expressions/statements to useful original spans.
Synthetic helpers can point to their parent origin or be unmapped; they must not
claim a nonexistent original line. Keep original symbol names where available.

Use ordinary source-map v3 output with range extensions disabled by default.
Development builds can embed source content. Production source embedding is an
explicit build option. Runtime/vendor source entries can be placed on an ignore
list. Stable project-relative paths and path remapping make builds reproducible
across Linux worktrees and build hosts.

Babel's input-map composition was verified through a CommonJS transform in
KV-10. The independent Vite/Chromium follow-up retained the original C# throw
location after bundling and exercised an actual debugger breakpoint; see
[the tooling result](full-stack-validation.md#fs-e04-source-map-composition-bundling-and-react-development).
Those experiments establish a viable chain. Full C# local inspection, async
logical stacks and IDE integration require JS-C12/JS-DEBUG work and are not
automatically supplied by a map file.

## 9. Diagnostics and observability

Proposed backend diagnostic families:

| ID | Condition | Required behavior |
|---|---|---|
| `KJSBE0001` | Semantic IR has unresolved/unlowered operations | Stop before printing, identify owning pass and origin |
| `KJSBE0002` | Invalid wire AST/literal/operator/location | Reject batch with node path and request/module ID |
| `KJSBE0003` | Emitter protocol/provider version mismatch or worker failure | Discard incomplete output; report exact mismatch/failure |
| `KJSBE0004` | Incompatible module/schema/runtime ABI | Report both module identities and required/actual versions |
| `KJSBE0005` | Unresolved symbol or dispatch target | Report complete symbol key and reference chain |
| `KJSBE0006` | Requested module format lacks a required loader/global mapping | Explain missing capability and compatible configuration |
| `KJSBE0007` | Dual entrypoints would duplicate managed identity/state | Require a canonical implementation/facade or a single mode |
| `KJSBE0008` | Unsupported public declaration shape | Delegate to JS-C06 with the public declaration origin; no `any` fallback |

Compiler diagnostics preserve Roslyn errors separately. Optional trace output
records pass times, cache decisions, reachable-node/edge counts, retention reasons,
AST serialization/printing time and emitted/raw/compressed byte counts. These
are development measurements, not logs committed into Design or Plan.

## 10. Implementation and acceptance boundaries

The detailed task packets are `JS-IR`, `JS-LOWERING`, `JS-MODULE-LINK`, `JS-DCE`,
`JS-JS-AST`, `JS-EMITTER` and `JS-INCREMENTAL`. They can begin against frozen
contract fixtures after `JS-FOUNDATION`. Full acceptance dependencies are separate
from startup dependencies, avoiding a false requirement that every worker wait
for the entire compiler. C# semantic passes, runtime helpers, interop and tooling
own their corresponding directories and feed integration tests later.

Required positive/negative fixtures include:

| Area | Positive fixture | Negative or adversarial fixture |
|---|---|---|
| AST/printer | Precedence, associativity, exponentiation, strings, surrogate units, BigInt, negative zero | Invalid operator/node kind, lost BigInt precision, wrong parenthesis grouping |
| Declarations | Generic/Promise/nullable/optional/readonly/callback shapes checked by TS 6 and 7 | Missing required property, wrong callback, Number/BigInt mismatch, accidental `any` |
| Linker | Two assemblies with distinct equal-named types, generic slots, ESM cycles | Missing symbol, incompatible ABI, accidental name collision, eager TDZ access |
| DCE | Unused pure declaration removed, callback/virtual target retained | Effectful constructor/static initializer removed, exported member dropped, reflection root ignored |
| Module formats | ESM/CJS/AMD/UMD imports and live exports, explicit globals | Wrong default interop, unconfigured UMD global, duplicated singleton across entrypoints |
| Incremental | No change, body change, ABI change, constant change, inline change, origin-only change, file removal | Corrupt cache, interrupted write, stale watch result, changed generic layout |
| Maps | Original C# throw through printer and bundler, inline source chain | Byte/UTF-16 column confusion, absolute machine paths, invented synthesized locations |

Performance gates use JS-C13's repeatable methodology and the specific packet
budgets. Measure frontend, semantic lowering, reachability, wire serialization,
printer, bundler and runtime separately. The selected printer is justified by
actual syntax/map behavior and mature upstream code; its end-to-end throughput
must still pass the large-project acceptance workload. No blanket claim of
zero runtime overhead or universal optimal bundle size is made.

## 14. Canonical 0.2 ownership and implementation boundary

`JS-EMITTER` is the sole post-Foundation owner of `Korda.JavaScript.Contracts/Backend/BackendContracts.cs`. Linker and incremental workers consume/review that file; their implementation directories remain separate. `JS-JS-AST` owns `Backend/JavaScriptAst.cs`. `LinkRequest`, `LinkResult`, `CacheFingerprint`, `SemanticCacheKey`, `ISemanticArtifactCache` and `IInvalidationPlanner` are those shared declarations, rather than independently declared module-specific substitutes. Cache fingerprints include roots, origins, profile, binding/public ABI graphs, pass implementations and provider content; artifact bytes are immutable.

The broad round-two experiment emits ordinary functions through a typed static
CFG and records original IL/source facts. R2-L16 separately verifies and consumes
the actual public canonical region records for its loop/ref/filter/finally/async
corpus. The consumer reads no original IL and checks a proof binding canonical
bytes, exact-member catalog and the declaration assembly. Its two Babel modes
are formatting evidence, not optimizer acceptance. Complete canonical coverage,
localized dispatcher elimination and all optimizer legality gates still require
their owner tests. [compiler-frontend.md](compiler-frontend.md),
[language-validation-round2.md](language-validation-round2.md) and
[bcl-validation.md](bcl-validation.md) distinguish these actual results from
remaining implementation requirements.

## 15. Round-three independent canonical consumer

[R3-C01](language-validation-round3.md#15-integrated-public-c03-generation-and-independent-consumption)
extends the C03-only consumer to actual vector element locations, allocation,
registered array length, literal bits/UTF-16, numeric and boxing conversions,
switch and static-initializer metadata. Sixty-five inputs and three controlled
suspension snapshots match .NET with no residual EH frame. The printed/compact
C03 pair is formatting evidence; only the separate typed baseline exercises its
existing optimizer. Nine additional ref-return/local-ref/parameter-ref reassignment
inputs pass the same route. Hash-bound canonical/catalog proofs reject stale
inputs, while the independent verifier separately rejects type/category and
receiver inconsistencies. The latter checks were necessary to repair three real
false acceptances; a valid hash did not establish valid IR. The emitter also
checks the proof's actual verifier DLL against its successful source/build
manifest. A further 224 actual operator inputs match .NET after payload and
operand/result/category checks were completed for the admitted profile; unsupported
constant/lifted/operator families fail explicitly. 112 boundary negatives and separate build/publication controls
retain this distinction.
R3-C02 then executes 36 owner-aware generic, thirteen constraint and five
independent probe inputs using actual parameter descriptors and exact MethodImpl
joins; unrelated !0/!!0 owners remain distinct. Method/field types are substituted
from verified contexts and source definitions, including ref, constrained calls,
generic catches and async state-machine calls. These records still feed a static
consumer without IL transport. Unsupported families, including general
array-initializer/rank lowering, complete ref-like lifetimes and other constraint
combinations, remain diagnosed or explicit acceptance work. This does not
establish all-node lowering, canonical DCE or cross-module C03 linking.

## 16. Independent chunk admission and registration

[Round-four ESM evidence](toolchain-validation-round4.md) exercises the actual
public C03 across separately emitted modules and preserves five independently
found admission defects. Content hashes alone do not establish a file's semantic
owner, dependency closure or a host's cached namespace identity. Manifest
production joins actual PE revision, independently verified per-module semantics,
required-module identities and emitter-recipe/output receipts. The loader checks
the resolved policy and namespace registration descriptor after import, as well
as reading the bytes before import.

Publish each generation under immutable URLs for its complete relative graph.
Bind a physical URL to one content hash; do not assume a query on a root versions
its siblings. Include compiler, verifier, contract, runtime-template and printer
identities in the emission recipe without embedding a whole-bundle hash into each
module. A private Lazy change must leave unrelated App/Core bytes unchanged.

Import the dependency group before registering its bodies. Registration is a
synchronous transaction with no managed calls or field reads until commit. Validate
closure before exposing any staged maps. A failed install invalidates the entire
generation, including existing runtime handles, and cannot leave callable methods
or a retry path through duplicate registrations. Managed static initialization is
still the C05 state machine, independent of ESM evaluation. The recorded A/B cycle,
lazy cctor, cached initializer failure and captured-generation cases establish
this bounded route; they do not establish arbitrary-module ABI or hot-state
migration support.
