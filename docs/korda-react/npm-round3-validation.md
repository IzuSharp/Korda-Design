# Round-three binding, React and native-boundary validation

Status: active Linux x64 research, continuing the fixed inputs in
[npm-round2-validation.md](npm-round2-validation.md). These are executed research
increments and implementation decisions. Product implementation remains planned.
Temporary compiler extensions, consumers, generated output, browser bundles and
observations remain outside both repositories.

## 1. Execution route and evidence boundaries

The same research compiler consumes real C# source, official Roslyn Emit, verified
static IL import, owned typed control-flow nodes and static JavaScript emission.
Native bindings register exact metadata members; they do not replace consumer
methods with handwritten JavaScript. Ordinary and optimized artifacts have
separate execution records. React and npm retain their actual native runtimes.
The binding experiment additionally runs the real TypeScript 6.0.3 Checker,
normalizes its types and generates the C# facade consumed by that compiler.

Earlier increments use a compact research graph. R3-N09 below now executes a
closed producer/consumer route through the actual public C07 records; complete
C07 variant and service coverage remains planned. Successful source/IL execution
also does not discharge every
C03 region invariant or production optimization gate. Compiler, binding, adapter
and browser input/output hashes are checked before execution. A later provider
change invalidates admission of the earlier output; a checkpoint result is not
silently promoted to a result for the changed provider.

| Increment | Actual completed measurement | Separate scope |
| --- | --- | --- |
| R3-N01 React Compiler regions | Three admitted regions, seven rejected Hook-flow inputs; eight Chromium configurations and 96 native/generated DOM comparisons | Production/development React × plugin off/on × ordinary/optimized managed output |
| R3-N02 current React runtime APIs | Seven paired runtime families, plus per-root useId observations; four Chromium configurations and 196 paired DOM observations | Production/development × ordinary/optimized output; Hook scheduling, subscriptions, suspension, Activity and Fragment refs |
| R3-N03 official TS declaration projections | 60 selected upstream aliases plus five targeted inputs; 65 roots, 131 type nodes, 77 C# declarations; 25 C# positive/negative consumers; 21 runtime scenarios per emitted variant | Adapted declaration dependency closures, not the full TypeScript conformance harness |
| R3-N04 native exception and Promise boundaries | 29 checks per emitted variant: 22 generated source scenarios and seven explicit adapter/identity/scheduling controls | Actual generated callbacks and async bodies, with native-host controls and exact boundary policy |
| R3-N05 browser/Node workers and transfer ownership | Two Node main/worker and two Chromium main/DedicatedWorker executions; 24 root/profile decisions, nineteen admitted and five rejected | Ordinary/optimized output; native DTO copy, buffer transfer and specifically Int32 shared storage |
| R3-N06 real npm lifecycle and accessible Dialog | 24 Checker roots, 94 type nodes, eleven facade declarations and fifteen C# surface checks; three lifecycle scenarios per Node variant and per browser configuration; 24 paired Dialog observations | Zustand, React Hook Form, React Router and Radix; four browser configurations; explicit application adapters and independent original-library controls |
| R3-N07 automatic re-export typing and direct package imports | Four roots, 28 type nodes, two facade declarations and ten C# checks; eighteen inputs per Node variant and per four browser configurations | Actual type-only re-exports, bare package imports and direct original React Router functions; no runtime application entry |
| R3-N08 imperative/optimistic Hooks, server streams and hydration | 24 Node native/generated stream pairs, four exact server HTML pairs; twelve browser stream pairs and 44 paired lifecycle checkpoints | Production/development × ordinary/optimized; pipeable and Web readable streams; actual server snapshot/ID hydration and independently controlled task completion |
| R3-N09 real Checker through canonical C07 and independent consumer | 16 roots, 30 canonical types, two signatures, nineteen symbols and 245 inputs; eighteen C# declarations, thirty C# checks, 36 protocol rejections, eleven identity controls, and 44 runtime scenarios per Node variant/per browser configuration | Actual shared record assembly; closed types only; separate twelve-export/two-module predicate fixture, source perturbation, relocation and upstream-diagnostic controls |

The installed baseline remains React 19.3.1, React Compiler 1.0.0, TypeScript
6.0.3/7.0.2, .NET 11 and Roslyn 5.12.0. New extraction uses the stable TS6 public
API. These new tuple consumer checks do not claim a new TS7 embedding adapter.
The observed Chromium version is 158.0.8127.0. Pins, licenses and installed npm
artifact identities remain in [typescript-sources.md](typescript-sources.md).

## 2. R3-N01: a safe React Compiler output boundary

R2-N09's forced opaque wrapper remains a semantic negative: a successful plugin
transformation can leave state at zero after a click. This increment tests two
specific output representations instead of inferring correctness from a
CompileSuccess event.

The direct region is derived from the actual bound C# Context component. Its
admission requires one straight-line block, no EH region, native Props, validated
auto accessors, a side-effect-free registered Props constructor, a fresh Props
object and the exact React intrinsics. A readonly Context field is read through
its managed initialization contract. The emitted body contains the actual
`React.useContext` and `jsx` operations. Props and context updates are therefore
visible to the real React Compiler. The proof records source-method identity,
body hash, accepted nodes and origins; it is not a parallel handwritten component.

State and lifecycle bodies still contain ordinary managed behavior. Their bounded
safe representation calls an always-invoked custom Hook, named according to the
real compiler's Hook convention. That Hook contains `use no memo` and invokes the
generated managed body. The public component calls that Hook; React Compiler may
compile the public function while the opaque managed body remains outside its
memoization. This preserves the cost and limitation of the managed boundary. It
does not expose all internal Hook dependencies or establish direct state-region
optimization.

Hook legality is checked on semantic branch kinds and derived CFG edges, not an
IL mnemonic prefix. The first implementation missed `ble` when matching only
`br*`; the conditional-Hook negative caught that defect. The corrected bounded
analysis checks dominance of normal exits, cycles and EH, and propagates Hook
effects through called managed helpers. An unconditional helper containing
UseState passes and executes in the Counter. The seven rejected inputs are a
direct conditional Hook, a hidden conditional helper, a conditional call to a
Hook helper, a loop, an early return, an EH-protected Hook and an indirect render
delegate without a Hook-effect proof. Arbitrary virtual/native helper summaries
and React `use`'s different legal control flow remain separate product work.

The plugin's normal inference reports three CompileSuccess events: the direct
Context region and two public custom-Hook wrappers. Actual Chromium tests exercise
state 0→1→2, title changes, context light→dark, effect replacement and unmount,
plus callback-ref replacement and cleanup. Every one of the eight configurations
has twelve paired DOM observations, effects/cleanup 3/3, ref mount/cleanup 4/4,
zero page errors and zero retained managed EH frames. These counts describe this
fixture's updates and ref identities, not universal React lifecycle counts.

The source basis is the pinned React Compiler
`Entrypoint/Program.ts` and `HIR/Environment.ts`, including
`OPT_OUT_DIRECTIVES`, function inference and `isHookName`; the upstream
`infer-functions-component-with-hook-call` and JSX inference fixtures provide
the native inference control. No change to the upstream compiler is required.

## 3. R3-N02: current Hook and exotic-component behavior

The generated C# suite adds exact bindings for useId, useDeferredValue,
useTransition/startTransition, useSyncExternalStore, useEffectEvent,
useActionState, use(Task), Activity and Fragment refs. Facades and generated
consumer bodies contain 42 types, 217 methods and 1,627 imported typed nodes at
this checkpoint. The native comparison implements each scenario independently.

| Family | Generated/native observation |
| --- | --- |
| External store | Native subscription receives the updated value five; both unsubscribe on unmount |
| Transition/deferred | Source callback initiates a real transition; the deferred rendered value advances to one |
| Effect event | An effect-installed handler observes the latest committed source state one |
| Action state | A source async reducer crosses an actual await and updates state to one through native action dispatch |
| use(Task) and Suspense | A pending native Promise is represented by a managed Task; resolving it to 42 resumes the suspended generated view |
| Activity | Hidden content disposes effects; showing it restores the retained state one and reconnects effects; final effects/cleanup are 2/2 |
| Fragment ref | The actual FragmentInstance focuses its first focusable child, reports two rectangles and invokes ref cleanup once |

The four configurations each compare seven paired views at seven checkpoints.
useId values are recorded separately for distinct roots; different root IDs are
not a DOM-equality failure. This initial observation does not yet prove every
SSR prefix or hydration-stability case. Subscription counts return to zero,
Fragment mount/cleanup is 1/1, and no page error or stale EH frame remains.

Suspension exposed a real identity requirement: repeatedly adapting one managed
Task must return the same native Promise for the same conversion contract.
Repeatedly adapting one native Promise also returns the same managed Task for
that result/error contract. Recreating the Promise on each render is not an
acceptable use(Task) implementation. Cached adapters remain weakly keyed and
signature-specific. Native subscription cleanup functions enter through their
declared callback adapter.

The inspected React tests include `useEffectEvent-test.js`'s latest-committed-value
and Activity cases and `ReactDOMFragmentRefs-test.js`'s callback-ref, cleanup and
focus cases at the pinned React revision. The local fixtures adapt those
behavioral questions; they do not run React's complete upstream test harness.
Imperative/optimistic hooks, additional Fragment operations, streaming server
rendering/abort, ViewTransition and the remaining stable API inventory still need
their own generated scenarios. Earlier memo/lazy/Portal/hydration evidence is
retained in R2-N07; this table does not multiply those earlier cases.

## 4. R3-N03: official complex types through executed C# tuples

At TypeScript revision `050880ce59e30b356b686bd3144efe24f875ebc8`, the experiment
selects these concrete declaration aliases from `tests/cases/conformance/`:

| Source file | Selected aliases | Count |
| --- | --- | --- |
| `types/conditional/conditionalTypes1.ts` | T00–T05, T10–T17, T20–T23 | 18 |
| `types/mapped/mappedTypes1.ts` | T00–T02, T10–T13, T20–T21, T34–T36, T38, T43–T44 | 15 |
| `types/tuple/variadicTuples1.ts` | TN1–TN7 | 7 |
| `types/literal/templateLiteralTypes1.ts` | EN1, Loc, TS1, TL3, TCA1–TCA2, TJ1–TJ3, T20–T26, RR0–RR3 | 20 |

The extractor retains the original type/interface AST dependency closures and
adds exported alias names. It omits unrelated executable functions and upstream
intentional assignment errors. A lineage record retains each original symbol,
span and file hash. The five additional inputs distinguish exact optional versus
explicit undefined, readonly tuples, nullable values and required undefined.
They are not counted as upstream cases.

The actual Checker reports no declaration errors or unresolved replacement types.
The graph contains seventeen tuple and twenty-nine union nodes. The generated
facade compiles on net11 with zero warnings and errors after suppressing only
CS9113 for deliberately unread external-attribute constructor parameters. Twenty-five
separate C# consumers accept correctly typed construction/reads/writes and reject
wrong arity/types, readonly mutation, forbidden explicit undefined, omitted
required slots and invalid conditional/template alternatives.

This exposed and corrected a real projection defect: an optional tuple element's
read type includes undefined, while its declared write type may exclude it.
The extractor obtains the declared type from the actual tuple property symbol,
then retains the separate checked indexed-read view. It does not delete the word
undefined from a printed type. Canonical C07 TupleElement.Type denotes the
declared element type; Optional adds undefined to the derived read view. This
clarification needs no competing tuple schema.

The generated C# tuple handle has legal-arity constructors and positional or
labelled typed getters. Mutable tuples additionally have explicit setters, whose
parameter is the write type; readonly tuples have no setter. A variadic rest
constructor expands the declared native array, and a required suffix indexes from
the actual tuple length. A rest-destructuring accessor returns a copied segment,
not an undocumented live view. Readonly is a facade restriction, not a claim that
the native array has been frozen.

Actual generated C# executes 21 scenarios in each output variant: fixed and rest
construction, empty rest, length-dependent suffix reads/writes, native identity,
rest snapshot mutation, absent versus own undefined slots, optional writes,
readonly reads, null, required undefined, managed invalid-value errors, and
Boolean/symbol tuple-union alternatives with wrong-length/type rejection. The
runtime adapter uses the graph, not package or scenario names. No EH frames remain.
This finite guard does not establish complete recursive structural validation,
overlap resolution or arbitrary open variadic-type projection.

## 5. R3-N04: generated foreign reentry, errors and Promise faults

One real C# source module supplies callback bodies, outer exception filters,
finally blocks, reentry, typed catches and async state machines. Its six exact
native bindings call native host functions and Promises. A declared research
JavaScriptException facade retains the original thrown value without stringifying
or truth-testing it. A managed exception crossing out and back retains identity.
The module has nine types, twenty-eight methods and 542 imported typed nodes.

The observed ordering is material. When native code swallows a callback error,
the outer managed filter is never evaluated. With rethrow, the generated callback
finally runs, native catch/finally runs, and only then does the outer managed
filter run. Replacement wraps the replacement native error; repeated callback
reentry has distinct managed activations. A throwing filter is ignored and the
fallback catch receives the original exception. Native code never receives an
internal DispatchToken.

Seven values are tested independently for synchronous throw and Promise rejection:
zero, undefined, null, false, native Error, an object and a symbol. Their wrappers
retain the exact value or object identity. The async callback case crosses two
native boundaries around an actual source await; callback and outer finally
ordering and the original managed error identity remain intact.

The adapter controls independently verify cached Task→Promise identity, native
Promise→Task identity, distinct result/error conversion contracts, native callback
reverse identity, completed internal await and external Promise microtask ordering.
Four raw-rejection controls verify that zero/undefined/null/false remain faulted
under an explicitly raw policy. Such controls are not a substitute for the
declared production exception wrapper.

Three defects were resolved before counting the pass. Promise fault state must be
explicit, because truthiness loses zero/false reasons. Task completion must
distinguish an omitted error argument from explicit undefined. Conversion failure
handling must end before calling completion, so a continuation error is not
mistaken for conversion failure and does not complete the same task twice.
Adapter cache keys include exception policy; result type alone is insufficient.
A native Error is not recognized as an already managed exception merely because
the broad runtime catch predicate accepts it; preserved managed identity requires
its actual managed descriptor.

All twenty-nine checks pass in ordinary and optimized output with zero retained
EH frames. Cancellation/AbortSignal policy, async-void, cross-realm error wrappers
and the full lifetime/exception ABI remain separate gates. React's Promise-based
suspension protocol must retain its own declared handling rather than being
wrapped indiscriminately as an ordinary foreign error.

## 6. Reconstructible inputs and continuing work

The scratch suite names are `round3/react-compiler`, `round3/advanced`,
`round3/types-conformance`, `round3/boundaries`, `round3/hosts` and
`round3/npm-lifecycle`, `round3/direct-bindings`, `round3/react-streams` and
`round3/canonical-bindings`.
Each retains source inputs,
exact-member binding manifests, generated module publications and result records.
The TS suite also retains its adapted-source lineage and C# consumer diagnostics.
Browser execution verifies bundle inputs and output hashes before launch. Source
compilation uses the shared compile command with the declared binding manifests;
the React region pass consumes its admitted bound-module publication, then the
real Babel plugin and esbuild run before Chromium interaction.

These increments close specific gaps in KP-I02–I05, KP-I09, KP-I10, KP-E03,
KP-E05, KP-E06, KP-E07 and KP-E12. They do not change KP-I06–I08/KP-I11 export
evidence, independent binding-package distribution or full-library coverage by
association. The real router/state/form/component consumers in R2-N11/N14 and
Node/resolution controls in R2-N15 remain independent earlier observations.

BrowserMain, DedicatedWorker, ServiceWorker and Node require distinct ambient,
import and runtime capability tests. Successful Int32 shared-memory queue probes
do not authorize arbitrary shared managed references, identity, GC or .NET's full
memory model. Additional worker and npm lifecycle increments below record their
actual generated execution. Continue the remaining SSR/hydration
and React Compiler proof boundaries. None of these finite results authorizes a
product implementation commit or product acceptance.

## 7. R3-N05: actual worker agents and explicit memory ownership

The same generated C# module executes in Node's main thread and an actual
`node:worker_threads` Worker, and in Chromium's main window and an actual module
DedicatedWorker. Both emitted variants pass in both host pairs. The module has
42 types, 64 methods and 218 imported nodes, including a native Payload facade
generated from the Checker graph. Native adapters bind exact byte-view and
Atomics operations; no worker executes a handwritten replacement for the C#
payload transform or arithmetic body.

The window observes document and no process; the DedicatedWorker observes its
WorkerGlobalScope and no document/process. Node's two agents both observe process
and no browser document. A generated window-only call returns the actual document
node type; the generated Node call returns the installed Node version. These
observations distinguish a browser worker from a Node worker rather than treating
all workers as one ambient profile.

postMessage copies the native Payload: mutating the sending object's value to 99
after posting does not change the worker's input one, and its generated transform
returns value two. Transferring an ArrayBuffer detaches the sender's view; the
worker's generated byte mutation returns fourteen from input four and transfers
the result back. An explicit SharedArrayBuffer-backed Int32 view remains shared:
generated Atomics calls in the two agents produce one then two, observed by the
sender. That is a narrow native shared-storage contract, independent of managed
objects and of the separate BCL concurrent-queue experiment.

An actual generated managed envelope containing a Task fails postMessage with
DataCloneError. This is a concrete counterexample to arbitrary managed-object
transfer, not a claim that every ordinary object is unclonable. The selected DTO
adapter, transferred buffers and shared Int32 storage have distinct ownership
rules. None preserves arbitrary managed heap identity, runtime descriptors,
delegates, Tasks or garbage-collector coordination across agents.

The browser's positive shared-memory lane uses actual COOP/COEP response headers
and observes crossOriginIsolated=true. An independent page without those headers
observes crossOriginIsolated=false and no SharedArrayBuffer while Worker remains
available. Availability of worker messaging therefore does not imply permission
for shared memory. The test does not disable browser security.

A bounded admission pass walks exact managed-call metadata from six roots across
BrowserMain, DedicatedWorker, NodeMain and NodeWorker. Nineteen combinations are
admitted; five window/Node capability mismatches produce KJSH1001 with the root,
callee and capability path. This tests a static root-closure algorithm, not the
complete product linker, dynamic dispatch, ServiceWorker, package-condition
closure or proof that all incompatible code was removed from a bundle. Those
remain independent JS-DOM/JS-NODE gates. Workers and loopback hosts are terminated
after observation; all generated runtime frame stacks are empty.

## 8. R3-N06: real package state, cancellation and Dialog lifecycle

The real TypeScript Checker extracts the declared application entry against
Zustand 5.1.0, React Hook Form 7.92.0, React Router 8.5.3 and Radix Dialog 1.3.1.
Its 24 roots produce 94 type nodes, 39 symbols and eleven C# facade declarations.
The generated declarations compile without warnings or errors, suppressing only
CS9113 for intentionally unused external-attribute parameters. Fifteen independent
C# consumer checks exercise required store fields, numeric state, validator and
listener signatures, asynchronous router calls, controlled open state and Dialog
event handlers. Positive consumers compile; each negative produces its expected
Roslyn diagnostic. Actual upstream any/unknown occurrences in ReactNode are
retained and are not fallback types for unresolved extraction.

Store, form and router entry points are explicit typed application adapters.
They call the installed packages' real algorithms and expose their selected
operations. Radix Props use selected ComponentProps members from the installed
package. The extraction and execution therefore cover these declared surfaces;
they do not imply that the complete underlying package API has been projected.
The source-to-IL module contains 78 types, 264 methods and 2,103 imported nodes.
Native bindings map the exact generated facade members, including typed callbacks
and Task/Promise results. The generated C# methods control the state changes,
awaiting, validation, subscription disposal and comparison observations.

| Package scenario | Actual observation and independent control |
| --- | --- |
| Zustand selector and state replacement | fireImmediately observes 1/1; a label-only update does not notify the count selector; count and replacement produce 3/1 and 7/3; unsubscribe prevents a later count-nine notification. The previous state object still holds one/start and repeated unchanged reads preserve identity. |
| React Hook Form validation/reset/retention | Twelve fails validation; twenty-five passes with dirty/touched state; reset restores twelve and clean/untouched state. The field is explicitly registered again after reset, so a third validation after unsubscribe really invokes the validator while producing no retained notification. |
| React Router superseded loader | Fast navigation commits seven. A slow loader starts; a following fast navigation aborts its actual Request signal once. Resolving the obsolete loader with ninety-nine does not replace the committed fast route or its seven. |

The three scenarios pass in both emitted variants under Node and in each of four
Chromium configurations, production/development React times ordinary/optimized
managed output. Each result is compared with an independently written control
calling the original package directly. Controls do not call the application
adapter methods or reuse their expected-result constants. Repeating the same
scenario in another host or variant is reported as an execution lane rather than
another supported API.

The generated controlled Radix Dialog additionally uses actual managed UseState,
Portal, Trigger, Content, Title, Description and Close. Each native/generated
pair opens, closes with Escape, reopens, closes with the Close button, reopens and
unmounts. The test waits for the actual focus target to be the Trigger button;
matching body text is insufficient to prove focus restoration. Native and
generated dialogs run sequentially so two focus traps do not interfere. Six
paired checkpoints per configuration give 24 paired observations. Each side
records five controlled-open changes, one Escape callback and three close-auto-
focus callbacks, including unmount cleanup. All four configurations have zero
page errors, zero console errors and zero retained managed EH frames.

These tests add actual library semantics beyond successful calls and initial
rendering. They leave the rest of each package's API, arbitrary resolver/form
options, router fetchers and revalidation, exhaustive Dialog accessibility,
package distribution and tree-shaking costs as separate gates. The selected
original source algorithms and existing package identities are recorded in
[typescript-sources.md](typescript-sources.md); this increment does not claim to
run the complete upstream test harnesses.

## 9. R3-N07: automatic aliases and direct package calls

The automatic extraction audit found a real type-loss defect. A source entry
re-exporting React Router's Path and Zustand's StoreApi as types produced any for
both roots, despite zero TypeScript diagnostics. The research adapter queried the
export alias as a value before checking its target's declaration flags. That
Checker result was incorrectly labelled as explicit upstream any. It was neither
an intentional upstream annotation nor an acceptable projection fallback.

The corrected root traversal resolves an Alias through the public
TypeChecker.getAliasedSymbol API, queries the resolved declaration's type side or
value side as appropriate, and retains both exported and target symbol identities.
The same four roots now produce 28 nodes with no any, unresolved node or TypeScript
diagnostic. Path is a required three-field object; the open StoreApi declaration
retains its actual type parameter and callable structure. The latter is extraction
evidence, not acceptance of an arbitrary open-generic C# projection. The before
and after graphs remain separate reconstructible inputs.

A second defect was in import generation: every import specifier was treated as
a path relative to the compiled directory. Bare `react-router` must remain a
package specifier so the actual host or bundler resolves its conditions. Relative
and absolute path inputs retain their separately defined path treatment.

The repaired route facade has two declarations and ten independent Roslyn
consumer checks. Required fields, incorrect field types, optional read access and
wrong function argument types have concrete negatives; converting Path to
JsExplicitAny is also rejected. The actual generated C# module has 37 types,
58 methods and 254 imported nodes. Generated bindings import parsePath/createPath
directly from the installed original React Router package. The TypeScript source
entry contains declarations/re-exports only and is not executed as a runtime
application adapter.

Eighteen inputs exercise parse/create round trips, empty partial objects, optional
field presence, query/hash normalization, embedded Unicode, a lone surrogate and
NUL. Both Node variants and four Chromium production/development ×
ordinary/optimized configurations agree with independently invoked original
functions, with zero retained EH frames and browser errors. These counts describe
eighteen inputs to two original exports, not eighteen independent APIs.

The audit also exposed a separate publication issue: resolving an ESM bare import
with CommonJS require.resolve can hash the wrong conditional export. The installed
Zustand vanilla entry is `vanilla.js` for require and `esm/vanilla.mjs` for import;
the selected React Router entry happens to be identical for both modes. The shared
research walker now records import/require mode, uses actual Node
import.meta.resolve with the importing parent for ESM, retains require resolution
for CommonJS, and hashes the selected files and package manifests. Rebuilt
R3-N06/R3-N07 consumers pass again; the N06 publication explicitly resolves
Zustand's ESM file and validates its hash and package.json. The before-repair
counterexample remains preserved. Browser bundles independently hash their
actual esbuild inputs. This closes that concrete static-import provenance defect;
it does not establish arbitrary dynamic resolution or canonical C07 publication.

## 10. R3-N08: remaining Hook and server/client lifecycle controls

The generated module contains 43 types, 228 methods and 1,656 imported nodes.
Its actual C# bodies call useImperativeHandle, useOptimistic, async
startTransition, use(Task), Suspense, useId and useSyncExternalStore. Exact native
bindings retain the original React implementation. Independent native components
implement the same observable scenarios without calling the generated bodies.

The imperative handle remains the same object after a title-only render with
unchanged dependencies. Two state changes replace it and expose values one and
two; the earlier object still holds zero. Each side creates three handles, and
the ref becomes null on unmount. The optimistic reducer displays ten while its
first application task is pending, then commits base value one. A second pending
action displays eleven; completing that action without a base-state commit
reverts the optimistic value to one. This is an observed rollback after an
explicit no-commit result, not an uncaught-error or cancellation test. The async
action is a compiled C# body whose Task crosses the declared Promise adapter.

For each emitted variant in production and development React, Node executes
renderToPipeableStream and the edge renderToReadableStream against a generated
Suspense tree. Success, rejection and explicit abort produce 24 native/generated
pairs across those lanes. The pending shell is observed before application task
completion. Success later publishes forty-two; rejection/abort report the same
controlled error object as the native control and finish the stream with the
boundary recovery representation. Callback order and initial shell agree; success
also compares the complete emitted HTML. Development error component stacks are
not required to have identical text across two different component bodies.

Abort has two owners in this fixture: the renderer is explicitly aborted and the
application-owned pending task is explicitly settled by its cancellation path.
The test checks both stream completion and application-task settlement. React
stream abort alone is not a promise to cancel arbitrary managed Tasks or network
operations. Node buffers and browser Uint8Array/Web stream operations retain
their actual host representations. The actual browser renderer additionally
executes success/rejection/abort in each of four configurations, adding twelve
native/generated Web-stream pairs.

The separate hydration tree renders the server snapshot seven and an escaped
`A&B` title. Four Node native/generated HTML pairs are exactly equal. Chromium
loads those actual server outputs with the same identifierPrefix, hydrates both
trees without a recoverable mismatch, preserves the server-generated ID, and
updates to the live client snapshot nine. A click changes local state to one;
the external store then changes to eleven. Effects do not run during server
rendering. Each client side records one effect and one cleanup, no retained
subscription and a null imperative ref after unmount.

Eleven paired checkpoints per browser configuration give 44 lifecycle checkpoints;
each checkpoint observes the imperative, optimistic and hydrated roots. All four
configurations have zero page/console errors, zero hydration recovery errors and
zero retained managed EH frames. Observable state, ref and stream conditions
drive the waits. Initial missing list keys were repaired in both source trees
before these development-mode passes; warnings are not treated as successful
clean execution.

The upstream imperative-dependency and optimistic-reducer tests inform these
behavioral questions, while the installed renderer supplies streaming behavior.
This is an adapted source-consumer suite, not the complete upstream harness.
Pre-shell abort/failure, arbitrary stream backpressure/resource limits, resumable
prerendering, ViewTransition and full application-level cancellation remain
separate acceptance work.


## 11. R3-N09: actual canonical binding transport and generated execution

This increment replaces a concrete gap in the binding evidence: the real Checker
now produces the existing public C07 BindingGraph records, an independent .NET
process consumes those records, and facade generation/execution proceeds from
that admitted transport. The positive graph is not a hand-authored protocol
fixture or a renamed compact JSON envelope. The consumer's only explicit
non-framework assembly reference is the separately compiled Contracts.dll; it
calls no Checker or Roslyn service and receives no live provider objects.

### Actual producer and independent admission

The source entry re-exports React Router parsePath/createPath and its Path type,
then declares targeted optional/explicit-undefined/readonly/rest tuples, a
number index signature, a closed mapped object, a recursive interface, a tagged
object union, a readonly array, a numeric template, and exact string/number
literals. The actual TS6 Program has sixteen roots and 37 snapshot nodes. Owned
normalization produces thirty canonical types, two independent signatures and
nineteen symbols, with 245 content-labelled source/configuration/package inputs.
The graph uses the existing C07 0.2.0 declaration shapes without a contract edit.

Type IDs derive from the canonical graph descriptors described below, while
symbol keys use package/module and lexical identities. Module exports retain
type-only status and alias targets; their identity includes the module and exact
export name, so equal names in different modules cannot overwrite each other.
The producer records the actual parsed compiler options, represented flags and
additional option values, configuration inputs, resolved library inputs, package
integrities and source spans. It rejects upstream declaration diagnostics rather
than relabelling the resulting Checker any as an intentional declaration. One
actual failing declaration under a synthetic dependency path produces TS2304 and
prevents canonical publication; that dependency is a rejection fixture, not
another npm-library success.

Native property/literal text travels as ImmutableArray<ushort>. The independent
consumer's private projection input preserves that text with an explicit code-unit
carrier until JavaScript reconstructs it. Isolated high surrogate, NUL and isolated
low surrogate therefore remain the exact sequence 55296/0/56320. Numeric literals
carry the signed 64-bit IEEE payload; the producer writes that integer without
first rounding it through a JavaScript Number. The executed numeric literal is
9,007,199,254,740,991. Neither test substitutes a Unicode-scalar string for raw
native UTF-16.

The .NET process validates required tables/constructor fields, registered record
kinds, references, origins, supported enum values, read/write rules, module/input
content, tuple/template shape and its explicitly closed type profile. It
independently recomputes complete-options, public-shape and content hashes from
the wire values, then emits an admitted projection input. This conversion is a
private implementation stage after public transport, not another public schema.
Generation in this mode cannot silently fall back to the live Checker.

Thirty-six individually corrupted wire inputs are rejected with their expected
diagnostic, without incidental input-hash failures. They include missing/null/
duplicate tables or entries, unknown records/fields/enums, dangling type/symbol/
signature references, invalid origin ranges and UTF-16 units, readonly-write
conflicts, multiple tuple spreads, invalid template arity, mismatched hashes,
duplicate exports, misclassified call signatures, an upstream error diagnostic,
an open generic type outside the admitted profile, duplicate native property keys,
invalid BigInt digits, a required tuple element after an optional element, and a
scalar rest parameter. These are protocol negatives; they are not thirty-six
compiled C# scenarios.

### Independent semantic review and module/predicate controls

Independent review retained six exact counterexample inputs before repair. Four
invalid forms had been admitted: conflicting duplicate native properties, the
BigInt spelling 12x, optional-before-required tuple order and a scalar rest
parameter. The repaired structural checks reject each with its specific diagnostic.
BigInt decimal spelling is normalized, tuple optional/spread order is checked,
and a function rest parameter must be final, non-optional and sequence-typed.
Duplicate properties compare exact UTF-16 or unique-symbol keys. Both agents
replayed the saved inputs without changing their bytes; these repairs were first
verified under the previous ID profile, before stronger ID checks were enabled.

The other two counterexamples exposed information loss. A non-null type predicate
became null during lowering, and two modules containing the same sixteen export
names became only sixteen roots. The repaired consumer preserves predicate kind,
parameter position/name and target type, and retains all thirty-two module/export
identities. Projector lookup accepts an explicit module identity and diagnoses an
ambiguous unqualified export. It does not choose the last matching module.

A separate actual Checker fixture exercises those rules with twelve exports from
two source modules, twenty-four canonical types and six signatures. Five real
predicates cover IsParameter, IsThis, AssertsParameter with and without a target,
and AssertsThis. Every predicate field survives independent admission, including
a non-ASCII parameter name. Their C# projection requests receive KJSB1214 because
this profile has no equivalent explicit narrowing projection; they cannot quietly
be emitted as ordinary functions. The remaining seven roots project successfully.
Two different Shared exports become distinct typed facades; five ordinary consumer
declarations using their actual fields, rest calls and tuple constructors compile,
while cross-module wrong-field accesses produce CS1061. An unqualified Shared
request produces KJSB2008. A negative large BigInt and a string containing a CJK
character plus a supplementary-plane character also pass canonical admission.
These are authored protocol/surface controls, separate from the 44 executed
baseline scenarios and from upstream library conformance tests.

### Generated C# and actual native execution

The same projector consumes the independently admitted graph and generates
sixteen roots into eighteen declarations. Its thirty independent Roslyn cases
check required/optional fields, typed imports, exact optional writes, explicit
undefined, readonly/rest tuples, numeric indexing, recursive members, union tags,
raw native keys and literal/template surfaces. The template Parse member is a
compilation/transport observation in this increment, not an executed membership
implementation; earlier literal-membership evidence remains separate.

The source consumer and facade compile to 53 types, 153 methods and 612 imported
typed nodes. Exact bindings include 43 members and 21 native type policies. Both
Node variants and all four production/development × ordinary/optimized Chromium
configurations pass the same 44 scenarios, with zero retained managed EH frames
and no browser page errors. Eighteen scenarios invoke the original React Router
exports directly. The remaining twenty-six execute generated C# bodies over
native tuples, objects, arrays and literal values:

| Behavior | Actual observation |
| --- | --- |
| Tuple presence and writes | Omission has no own array slot; explicit undefined has a present slot. Writes preserve native identity and exact declared value domains. |
| Rest/suffix and readonly views | Empty and nonempty rest spreads retain the required suffix; suffix reads/writes follow actual length. A rest snapshot can change independently of its source. Readonly mutation is a C# negative. |
| Mapped/indexed values | An omitted mapped property stays absent; unchecked numeric reads expose undefined, while writes accept the declared string domain. |
| Raw text and number | Native property creation/read and literal return preserve all three UTF-16 units; the numeric literal retains its exact value. |
| Recursive/native identity | Absent next remains absent, nested values are read, and an actual native self-cycle crosses the handle boundary with identity intact. This does not test general recursive assignability. |
| Tagged union | Compiled constructors, guards and alternative extraction agree on the selected opened/closed shapes; wrong discriminants and wrong field types are rejected. |
| Readonly array | Generated count/index access reads the original native array without copying it. |

The union controls found a real defect: checking only required-key presence
accepted four invalid native values, including kind closed with an opened id and
an opened id containing a string. The preserved before-results name the actual
compiled run and helper hash. The repaired bounded guard checks the admitted
property read domains and discriminants. The four invalid values are covered by
two of the 44 scenarios, not added again to that count. This finite repair does
not establish general TypeScript assignability or recursive union validation.

### Stable identity, provenance and remaining work

The closed identity profile is independently implemented by the JavaScript
producer and the typed .NET consumer. Type/signature IDs are no longer accepted
because their prefix and length look plausible. Its construction is explicit:

1. Build descriptors from the admitted C07 record variants. Follow only declared
   type/signature edges, including closed named expansions and predicate targets.
   Preserve parameter order, overload order, read/write domains, literal payloads
   and other represented fields. Replace nominal references with canonical symbol
   keys and symbol kind. Exclude existing IDs, origins and closed signature scopes.
2. For each requested type or signature, consider only its reachable graph.
   Refine descriptor partitions using the previous class and each outgoing edge's
   class until no class splits. This collapses equivalent shared/duplicated cycles
   without depending on allocation IDs or unrelated table entries.
3. Traverse the resulting rooted quotient in ordinal field order and original
   array order. Number a class on its first visit and emit a reference thereafter.
   Encode strings as exact UTF-16 using a fixed ASCII JSON escape form; preserve
   integer tokens, including all signed 64 IEEE bits, without Number rounding.
4. Hash the encoded root and explicit closed-profile name with SHA-256. Compare
   every incoming TypeId and SignatureId with this result, and derive the closed
   signature Scope from the same signature digest. Wire content/origins remain in
   their separately recomputed complete-options, PublicShape and Content hashes.

Eleven controls exercise this verifier: six reject changed full-length type IDs,
signature IDs, scopes, one exact IEEE bit, a signature body and an object shape
with stale IDs; five admit reordered tables, the correctly reindexed signature
change, one-node and equivalent two-node recursion, and a distinct recursive
property shape. Equivalent cycles share an identity; the changed property does
not. These controls use the independent consumer and remain separate from runtime
coverage. This is a defined closed structural identity profile, not a solver for
all TypeScript equivalence, generic scopes or assignability.

Two fresh Checker runs perturb the source. Adding only a leading comment changes
content and origin offsets while preserving PublicShape and every prior root
TypeId. Adding an unrelated export changes PublicShape while preserving all
sixteen prior root TypeIds. Restoring the original source reproduces the canonical
bytes exactly. A separate local-checkout relocation also reproduces byte-identical
C07 output and passes the independent consumer; no absolute checkout path enters
this fixture's public identity. These are actual source perturbations, not two
serializations of the same constructed object.

The canonical admission records the original transport, input sidecar, exact
Contracts assembly and consumer binary. A separate publication chain joins 278
actual files: the producer/provider/configuration/declaration inputs, independent
consumer build, admitted graph, generated facade, binding implementation and
compiler publication. Node execution and browser bundling verify that chain;
Chromium additionally checks the actual bundle inputs/output. Changing a recorded
provider or input invalidates the prior admission. Source/compiler evidence and
wire-admission evidence remain separately inspectable.

This closes a real closed C07 producer-to-consumer-to-execution path. Full generic
scopes, symbolic conditional/mapped/query variants, merged declaration graphs,
arbitrary module/profile combinations, cancellation/resource publication,
incremental failed-lookup watchers and independent package distribution remain
separate product gates. The consumer verifies the defined closed graph identity
without invoking the Checker; it does not independently prove every upstream
TypeScript typing decision. Full C07 conformance still requires open/symbolic
identity, complete semantic-validation and service tests. The reviewed repair was
recompiled through both Node variants and all four Chromium configurations with
the same 44 passing scenarios; the extra protocol controls do not enlarge that
runtime count.
