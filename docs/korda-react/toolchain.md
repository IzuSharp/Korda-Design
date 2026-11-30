# Build, development, debugging and deployment contract

Status: proposed JS-C12 candidate version 0.2.0 for Korda-React-01.
The backend artifact/cache definitions in [compiler-backend.md](compiler-backend.md)
are authoritative. This document owns project orchestration, development service,
tool integration and user workflows. Research evidence includes FS-E04,
KV-02/03/07/09 and TG-R3-01–09; these do not mean a complete Korda SDK already exists.

## 1. One normal project workflow

Use ordinary .NET projects and package restore, plus normal npm packages and
lockfiles. The JavaScript profile is a build property; do not invent a .NET TFM
that NuGet or MSBuild does not recognize. A browser client can target net11.0 for
Roslyn binding/reference assemblies while independently selecting JS-C01's
Browser profile and the symbol-level compatible library manifest.

The proposed SDK package imports targets into a normal project:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <LangVersion>15.0</LangVersion>
    <KordaJavaScriptEnabled>true</KordaJavaScriptEnabled>
    <KordaJavaScriptProfile>Browser</KordaJavaScriptProfile>
    <KordaJavaScriptEntry>ClientApp.Start</KordaJavaScriptEntry>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Korda.JavaScript.Sdk" Version="VERSION" />
    <PackageReference Include="Korda.React" Version="VERSION" />
  </ItemGroup>
</Project>
```

VERSION denotes the actual future package version chosen by JS-PACKAGES; these are
not published package names/versions being recommended as available today. The SDK
must ship compile-time facades, build assets and diagnostics so ordinary editor
binding and `dotnet build` work without a custom editor fork.

The generated app template supplies package.json, lockfile, Vite configuration,
HTML and a small C# entrypoint. Code First additionally uses a normal Contracts
project and optional Server project: the contract unit builds before generated
client/server sources become consumer compilation inputs. Its local workflow is:

```bash
dotnet restore App.Client.csproj --locked-mode
npm ci
dotnet build App.Client.csproj -c Debug
npm run dev
npm test
dotnet build App.Client.csproj -c Release
npm run build
npm run preview
```

Node-only libraries use `node --test` and package exports instead of a browser
page. Applications may use another bundler through the JS-C04 ESM/maps artifact.
No cloud service, browser IDE, special deployment platform or running .NET server
is required for basic client development.

The actual generator-driver, AdditionalText/configuration and explicit-stage
experiments are recorded in
[toolchain-validation-round3.md](toolchain-validation-round3.md). They establish
the selected generator ordering and input-equivalence behavior; the separate
MSBuild, backend reuse, debugger and process-publication results now have
separate recorded boundaries in TG-R3-06–08.
TG-R3-09 adds actual local NuGet/npm archives, installed consumers, package map
admission and original-source browser debugging through an installed package.

## 2. MSBuild input and target ownership

JS-BUILD owns `Korda.JavaScript.Sdk/buildTransitive/*.props/*.targets`,
the build task and project-input collector. It uses evaluated MSBuild inputs, not
a second hand-written csproj parser. Inputs include:

- Compile items and their canonical content hashes, including linked shared files.
- ReferencePath identities/content hashes and referenced Korda semantic artifacts.
- Analyzer/generator assemblies, AdditionalFiles, editorconfig inputs and options.
- Parse/compilation options: C# version, symbols, nullable, unsafe, checked,
  language-specific feature switches and deterministic-path mapping.
- Profile/capability/library manifests, export roots, binding manifests, codecs,
  package versions and JS-C03/04 artifact schema versions.

Binding facade pre-generation precedes the final snapshot. Code First extraction
consumes the already built Contracts project, then writes generated client/server
and serializer-context declarations as initial consumer Compile inputs. Only then
does the consumer's ordinary source-generator/final semantic compilation run.
Generated files are analyzed before capability checking, linking and emission.
One regular generator cannot assume it sees a sibling's fresh output in the same
driver pass. A generator is build-time .NET code, not browser runtime code.
Analyzer diagnostics retain their original IDs. Unknown generator input changes
invalidate the frontend rather than producing a speculative cache hit.

Target responsibilities are fixed:

| Target | Inputs / outputs | Dependency and failure behavior |
| --- | --- | --- |
| KordaCollectJavaScriptInputs | Evaluated project and resolved project/reference items -> immutable input manifest | After standard reference resolution; validate profile/options/paths |
| KordaResolveJavaScriptDependencies | NuGet binding metadata + npm lockfile -> pinned package resolution manifest | No hidden network install during a compiler semantic pass |
| KordaGenerateBindings | Resolved declarations + binding configuration/closed projection requests -> facade sources and binding manifests | Run actual checker adapter before final C# binding; add generated Compile inputs and freeze their hashes |
| KordaGenerateContracts | Built referenced Contracts unit + JS-C10 policy -> typed client/server/context declarations and codec plan | Explicit pre-generation stage; do not run a server or rely on sibling source-generator visibility |
| KordaCompileJavaScript | Frozen source/reference/generator snapshot + selected generated managed codec plans -> JS-C03 semantic artifacts | Bind signatures, resolve exact profile/body mappings before closure/lowering; C# errors or coverage holes prevent publish |
| KordaLinkJavaScript | Semantic modules + explicit roots/profile -> linked implementation and public ABI | Resolve missing modules/capabilities before emit |
| KordaEmitJavaScript | Linked JS AST/export model -> ESM, declarations, maps, manifest | Mature printer protocol; atomic output publication |
| KordaBuildJavaScript | Aggregate selected compile/link/emit targets | Hook into normal Build when enabled; explicit target is also supported |
| KordaCleanJavaScript | Project-owned output/cache generation | Never delete source, shared npm cache or another project's artifacts |

After either generation target changes sources, KordaCollectJavaScriptInputs
creates the final snapshot; it cannot reuse the pre-generation source hash.
The aggregate order is dependency resolution -> binding pre-generation ->
referenced contract build/extraction -> contract pre-generation -> final input
snapshot -> consumer generators/bind -> semantic compile/link/emit. Unused stages
are skipped explicitly. Generation cycles are diagnostics, not retry loops.

Normal .NET reference assembly generation can coexist with the JS target.
Do not use a successful CLR compilation as evidence that arbitrary referenced
BCL/third-party methods have JS implementations. JS-C01 manifests still decide
reachable member compatibility.

Default intermediate paths are under project `obj/korda-js/<configuration>/<profile>/`.
Final library artifacts are under project `bin/<configuration>/korda-js/`.
Application bundles belong to the application's ordinary Vite dist directory.
These are future product outputs, not files to add to Design or Plan.

## 3. Build service and worker protocols

The CLI is the reproducible reference path. A long-lived local build service is
an optimization for watch/IDE use, not a different semantic implementation.

The complete build, development and typed debug-storage declarations are in
[public-contracts-backend.md](public-contracts-backend.md#buildbuildcontractscs).

BuildRequest carries a unique request ID, frozen input snapshot, target profile,
configuration, roots, source-exposure policy and destination generation ID.
BuildResult contains success/diagnostics, immutable output-manifest hash, changed
module IDs, invalidated dependencies and timing/cache counters. It does not
expose mutable provider objects.

Subprocess protocols use a versioned envelope and length-framed UTF-8 payloads.
Stdout carries protocol only; diagnostics/logs use stderr or typed events.
The startup handshake checks protocol version, adapter version, exact package
identity and supported AST schema before accepting work. BigInt and non-finite
literals use JS-C04's provider-independent tags, not JSON Number coercion.

The service may pool isolated printer/extractor workers. A request owns its
cancellation token and output staging directory; cancellation cannot publish
half an artifact. Do not spawn a Node process for each syntax node or method.
A worker failure produces a reproducible diagnostic and a clean retry boundary,
not a partial success. File writes use temp-plus-rename and manifest-last commit;
readers consume only complete generation IDs.

The service accepts local project roots supplied by the user, not arbitrary
remote source-upload requests. Multiple projects share immutable package inputs,
but their mutable build outputs and caches have distinct ownership.

## 4. Cache/incremental boundary

JS-INCREMENTAL owns semantic cache keys and dependency invalidation under JS-C04.
JS-BUILD owns file observation and build snapshots. Vite owns its transform/module
cache. Each layer reports why it invalidated; none assumes the other's cache is
an authority.

Cache keys include compiler/Roslyn version, parse and semantic options, IR/runtime
ABI, frontend adapter, target profile, source/reference/generator hashes, binding
and wire manifests, optimization mode, emitter adapter and relevant npm pins.
Public signature-only hashing is insufficient after inlining. KV-03 actually
changed a library inline body and invalidated an unchanged consumer artifact.

The watch service coalesces events only before snapshot creation. After a request
starts, a newer edit receives a newer generation ID. If an older build finishes
later, it may populate immutable cache entries but cannot replace the latest
published generation. Vite's inspected transform timestamps follow the same
principle (FS-S10).

Required invalidation fixtures change, independently: private implementation,
public signature, inline body, generic body, attribute, reference version,
generator AdditionalFile, editorconfig, conditional symbol, npm declaration,
runtime helper ABI, codec and source path. Every final incremental result must
equal a clean build semantically and by normalized deterministic artifact hashes.
Interrupted writes, corrupted entries and simultaneous builds fail safely or
recompute. Cache corruption is never accepted as a language diagnostic.

## 5. Vite and React development adapter

The Vite plugin consumes the published module manifest and requests rebuilds
through the build service. `resolveId` maps the project-owned virtual module
namespace to canonical module IDs. `load` returns both code and its original
source map; it does not erase C# origins. Ordinary npm imports pass to Vite's
resolver.

Use the inspected Vite 8.4 `hotUpdate` interface and environment-specific module
graph. Its older `handleHotUpdate` is deprecated in the source pin. Invalidate
only affected JS modules, runtime helpers, declarations and assets; an incompatible
public/runtime ABI change triggers a deliberate full reload.

React Fast Refresh uses actual @vitejs/plugin-react and react-refresh semantics.
The emitted component identity/exports and Hook signature metadata must be
recognized or annotated by the adapter. Merely naming a function with an uppercase
letter does not prove generated code passes the plugin's transform filters.
If generated filenames are .mjs, configure inclusion explicitly or serve a
documented virtual JS ID; acceptance inspects the transformed module for refresh
registration, then verifies retained state in a real browser.

Fast Refresh is a development transform, never a second React renderer.
Compatible function-body edits preserve state under React's rules; changing Hook
order, incompatible exports or a component family requires remount/reload.
Do not promise state retention when React deliberately resets it. Key/ref/Props
semantics continue to come from JS-C08.

The plugin surfaces C# diagnostics in the normal Vite overlay with original paths.
On an invalid edit it retains the last complete module generation and marks the
build failed; it does not present stale code as newly compiled success.

FS-E04 verified a native JS reference component plus an emitted mapped module
through this pipeline, including state-preserving refresh. NPM-E15 separately
exercised actual bounded C# Props-generated output in Chromium. Final product
acceptance must combine the full public C# authoring/build path with the refresh
adapter; neither isolated result alone proves that complete SDK integration.

## 6. Debugging and editor contracts

The round-two [actual source/debugger experiment](toolchain-validation-round2.md)
connects original portable-PDB C# origins through both emitted variants to a real
Node Inspector breakpoint and mapped throw. Generated control has separate
provenance; a missing Babel location must not inherit an unrelated user location.
Breakable locations are resolved and checked against the original source map,
and typed variable storage/liveness comes from the canonical DebugManifest.

Every meaningful semantic node carries an origin or explicit synthesized marker
through lowering. JS-C04 owns the map contract; JS-SOURCE-MAPS owns projection and
composition, and JS-DEBUG owns actual debugger/editor tests. Generated temporaries
can point to the nearest contributing expression,
but synthetic bookkeeping cannot be given a fictitious C# source statement.

Default debug output favors stable, readable names and statement boundaries.
Release output allows mangling, DCE and bundler transforms while retaining
composed maps when enabled. Names are stable per semantic identity, not global
parse order. .NET stack frames and JS native stack formats differ; mapped C#
locations and logical async origins are the stated guarantee.

Editor support builds on normal C# language services: completion, overload
selection, nullable/required/init checks, go-to-definition and refactorings use
real facade types and generated declarations. A Korda analyzer adds profile,
external-binding and portability diagnostics; it does not reimplement Roslyn
IntelliSense. Generated files retain source/provenance links and deterministic
paths so diagnostics can navigate to the source npm declaration when relevant.

A debugger adapter uses existing Chrome/Node debug protocols and source maps.
Required acceptance covers breakpoints in a normal method, nested lambda,
conditional branch, async continuation, generated callback and thrown exception.
A breakpoint hit in generated JS plus a verified mapping is evidence for the
mapping mechanism; automatic C# breakpoint placement and locals presentation need
their own maintained test. FS-E04 makes that distinction.

C# source variables that are split, copied or optimized away cannot all be
presented as ordinary CLR debugger objects. The design exports a versioned
debug-symbol sidecar mapping locals/type descriptors/state-machine fields; the
adapter reports unavailable values honestly. This is a tooling feature, not a
requirement to retain all debug metadata in production.

Maintain debugger session generation separately from build generation. On script
replacement, invalidate script-ID-specific executable locations and resolve the
accepted source ranges against the new script. Prefer attaching before navigation
for the tested Chromium baseline. TG-R3-09 retains a real warm late-attach failure:
valid positions can remain unhit although the source function executes. Preserve
breakpoints by URL/source identity and offer an explicit reload, then verify new
script identity and actual mapped hits. The tested reload succeeds under ordinary
browser flags; it resets application state and is not a transparent attach. Never
label a bound location as a successful hit or silently switch off JIT to pass a
normal debugging claim.

## 7. Tests, SSR and deployment

The SDK templates expose normal CLI tests. Unit/differential tests run under Node;
DOM/browser tests run against actual React and Playwright browsers; TypeScript
positive/negative consumers validate generated declarations. Host-specific suites
use explicit Browser/Node profiles so ambient Node declarations cannot leak into
browser bindings. NPM-E05 tested this distinction.

SSR uses a Node-profile build and actual React DOM server APIs. Hydration uses
the browser-profile build of the same component definitions and compatible
serialization/identifier policies. A mismatched contract hash, nondeterministic
server/client initial data or a browser-only API during SSR is a targeted error or
test failure. Streaming SSR/RSC framework adapters are separately versioned
integrations; base hydration success cannot accept an entire framework's protocol.

Deployment outputs are ordinary static assets or an ordinary Node package.
Static hosting needs the built HTML/assets and its selected routing/base-path
configuration. A separate .NET API can be deployed managed or Native AOT; it does
not need to be co-hosted with the compiler. Client deployments contain no compiler,
Roslyn, Node printer, npm type extractor, source-generator assembly or CLR binary
unless an explicitly separate host adapter requested an artifact for its own use.

The deploy manifest includes asset hashes, entrypoints, public base path, runtime
ABI, package peer ranges and whether source maps are external/published. Template
defaults do not embed secrets. Service-worker/offline adapters must version caches
by asset manifest and are optional; they cannot be silently included by the
compiler.

## 8. Diagnostics and implementation gates

| Diagnostic family | Owner and required failure |
| --- | --- |
| KJSBUILD0001 | Missing/incompatible toolchain or worker protocol; print resolved version and required range |
| KJSBUILD0002 | Incomplete reference/binding/lockfile snapshot; identify missing dependency |
| KJSBUILD0003 | Cancelled/stale/incomplete artifact publication; preserve previous valid generation |
| KJSBUILD0004 | Conflicting output ownership or noncanonical project paths |
| KJSDEBUG0001 | Missing/invalid map chain or protected source exposure |
| KJSDEBUG0002 | Debug symbol/runtime ABI mismatch; do not display guessed values |

Tasks JS-BUILD, JS-VITE and JS-DEBUG own their modules and tests. JS-INCREMENTAL
owns cache correctness; JS-PACKAGES owns dependency distribution; JS-INTEGRATION
owns combined application acceptance. They start against explicit artifact/service
fixtures and do not wait for every C# semantic pass to be complete.

Acceptance requires clean/offline-restored builds, no-op builds, each invalidation
case, concurrent/cancelled builds, real browser refresh, original-source breakpoints,
Node/package consumers, production assets, SSR/hydration, actionable failures and
Linux path case, symlink and output-publication behavior. Linux is the only
current operating-system target; other operating-system ports are outside this
work and are not deferred product gates. First-round browser execution used one
Chromium build on Linux. Each additional Linux browser claim needs its own
debugging, refresh and deployment evidence.

## 9. Executable input, map, cache and publication algorithms

TG-R3-06–08 in [toolchain-validation-round3.md](toolchain-validation-round3.md)
establish the following implementation order. Keep their independent identity
axes; a byte hash is not a replacement for a logical assembly or project identity.

### 9.1 Final evaluated input and implementation closure

1. Run the declared MSBuild graph and explicit target. An evaluated-item query
   alone is not evidence that Build executed. Collect Compile, ReferencePath,
   ReferencePathWithRefAssemblies, Analyzer, AdditionalFiles and EditorConfigFiles
   from the evaluated target instance, retaining kind, metadata, identity and hash.
2. Freeze the final generated trees and relevant compiler/analyzer options.
   Record actual diagnostics and reject a failed generation before publishing
   any new success manifest, even if old bin files still exist.
3. Use reference assemblies for normal consumer binding. Resolve the actual
   implementation and its semantic artifact separately for JS linking. A private
   dependency-body change may leave its reference and consumer PE unchanged while
   changing executable JS behavior. An unchanged facade is not an implementation
   cache hit.
4. Retain module scope, AssemblyIdentity, MVID and exact method identity through
   import. Repeated metadata tokens in different modules must not collide.
   Resolve exact managed/native implementation selection before body reachability;
   keep the chosen provider's dependency closure in the snapshot.

### 9.2 Source acceptance and executable debug positions

The map producer consumes a verified PE/PDB pair. Match CodeView Guid, Stamp and
Age to the PDB identity before using sequence points. Obtain source from the
snapshot, validated SourceLink policy or verified embedded document; never
attach a changed current file solely because its path matches. For embedded
source, validate compression length and declared document checksum before
decoding. Associate each origin with scoped method identity plus IL offset.

Carry origins through semantic transformations to AST nodes and let the printer
produce maps. Label generated dispatch/control origins separately. A bundler
load/transform hook must return the map with code so downstream maps compose.
Keep source-exposure policy explicit when deciding whether sourcesContent is
published. Vite output hashes, its installed identity and the original stage
provenance belong to the resulting artifact record.

For debugger breakpoint resolution, reverse-map source line and column to a
small set of generated ranges, ask the actual engine for executable locations,
then map those locations back to confirm the requested source position. Do not
request a whole huge module and assume the engine returned an uncapped list.
Use typed debug-storage descriptors to read actual argument, closure,
state-machine and iterator cells. If storage is unavailable or ABI-incompatible,
report that condition; do not substitute a guessed source-local value. The
recorded five storage classes have real Node and Chromium pauses, while the
complete C# expression evaluator remains a distinct component.

### 9.3 Two cache values and deterministic insertion

The implementation key covers validated semantic IR, source-semantic plans,
selected roots, actual implementation dependencies, profile, compiler/runtime
ABI, options and optimization mode. The origin key covers exact source texts,
origin tables and mapping policies. The printer/map key includes the relevant
adapter and actual parser/printer package dependency-file closure. A semantic hit can therefore coexist with an
origin miss, as the actual two-blank-line edit demonstrates.

For the pure-managed TG-R3-08 fixture, the semantic projection removes only
origin/source tables, binary-input bookkeeping and sequence points. It retains
every body, signature, effect and root and asserts that source-semantic plans
are absent. This experimental whitelist is not permission to discard unknown
fields from the product C03 cache. A new semantic field changes the schema/key
until its independence from emitted behavior is established.

Each immutable cache entry contains schema, key, payload and payload hash.
Validate them on lookup. Write a complete temporary candidate, flush it and use
an atomic put-if-absent operation. If another writer won, validate its entry and
require deterministic equality. Quarantine corrupt data and recompute. Report
actual importer/linker/emitter/map calls separately from hit counts, so a claim
of skipped work is observable. Compare the final incremental artifacts with
clean output and execute both; hashes alone do not establish semantics.

### 9.4 Publication state machine and recovery

Allocate a monotonically increasing generation under the project publication
lock. The desired record binds generation, snapshot, profile and cancellation
state. A worker's private staging directory carries the same immutable token. The deterministic candidate manifest repeats the snapshot,
source-provenance, backend and profile identities; publisher and reader verify
them against the token/pointer. Keep execution statistics outside that immutable
manifest, so cold and warm computations of identical content remain idempotent.
Worker completion does not authorize publication by itself.

Under the publication lock, recheck that the token is still desired and not
cancelled, then validate the exact artifact set, manifest and all content hashes.
Rename the complete staging directory to its immutable generation destination,
flush the parent, atomically replace the current pointer and flush again. The
pointer contains generation, snapshot, manifest hash and directory identity.
Readers resolve that one pointer and validate its referenced manifest before
loading output. They never infer success by choosing the highest directory name.

An old worker may contribute verified immutable cache entries but cannot replace
a newer desired/current generation. Same-generation repeats are idempotent only
when their complete manifests agree. A failed or cancelled build leaves the last
valid current pointer intact. A crash after directory rename but before pointer
commit leaves an uncommitted candidate; recovery revalidates its token, files and
current desired state before promotion. It must not blindly publish abandoned
directories. This ordering passed separate processes, a forced exit and actual
post-recovery JS invocation on Linux.

The coordinator owns these rules; Vite and IDE consumers use the published
manifest and never reproduce their own weaker stale-result test. Physical file
locks, rename durability and put-if-absent operations are platform adapters.
Only the Linux adapter has been exercised in the current research scope.

### 9.5 Installed package identity and input maps

TG-R3-09's algorithm extends committed-generation admission to installed package
artifacts. Use JS-C14 PackageIdentity and BindingPackageManifest for distribution,
ABI and native-package relationships, and JS-C04 ArtifactManifest/OutputArtifact
for code/declarations/maps. Do not introduce a second public package-map protocol.

1. Finish ordinary NuGet/npm restore outside semantic compilation. Retain the
   effective lock identity, resolved archive integrity, export conditions and
   actual installed package/version. Locate the resolved package root through the
   package manager, canonicalize it, and admit only manifest-listed regular files.
2. Validate archive/manifest identity and exact declaration, code and map hashes.
   Reject path components `.`/`..`/empty, absolute paths, backslashes and symlinks;
   reject repeated profile/variant or physical artifact identities. Lexically
   different paths must not overwrite one canonical artifact entry in a map.
3. Let Vite resolve ordinary npm exports and conditions. Intercept only a resolved
   entry belonging to the admitted package artifact table. Return verified code
   with its verified input map. Recheck immutable artifact identity at build start,
   load and publication; a changed package requires a new accepted generation.
4. Validate source-map version/shape, source/content bounds and source provenance.
   A published source identity includes ecosystem, package name, version, content
   identity, module identity and source-document hash. The one-package experiment
   uses shorter version-qualified URIs; those alone do not prove collision freedom
   for multiple packages, load scopes or identical document basenames.
5. If the bundler treats custom source URIs as relative paths, translate only
   accepted source identities into an absolute reserved virtual namespace during
   input-map loading. Store a bijection to original identities. Translate only
   known virtual paths back in the output path transform, composing with any
   prior transform. Do not read arbitrary paths or infer original text from names.
6. Validate the final map against admitted source text. Multiple map source indexes
   can identify the same source document; reverse-map queries enumerate all of
   them, select generated ranges, and intersect those ranges with actual debugger
   executable locations. Preserve explicit generated-control origins.

The nine actual corruption/structure controls and the unchanged `/./` reviewer
counterexample are specified in toolchain-validation-round3 section 11.3. Reusing
an old archive filename and receiving a successful install is insufficient:
TG-R3-09 exposed stale npm payload reuse and fixed its experiment with a distinct
version plus installed-byte checks. Immutable package publication remains the
product rule. Local packing and inspection do not authorize public publication.

### 9.6 Versioned late-attach recovery

TG-R3-10 separately establishes a recovery without navigation for the reported
Linux Chromium 158.0.8127.0 revision and the accepted TG09 package artifact. Keep
the ordinary debugger-before-navigation route and explicit reload/rebind fallback.
A version-specific recovery profile does not turn an accepted breakpoint into a
confirmed execution hit. Its source and implementation rationale are recorded in
[toolchain-debug-sources.md](toolchain-debug-sources.md).

1. Admit the artifact, map chain, source texts, runtime/debug ABI and current
   script identity before binding. Match the tested host product, reported build
   revision and engine version; an untested browser range is not automatically
   accepted. Rebind after a new script or artifact generation.
2. Resolve original-source ranges through every matching map source index and
   the actual engine's executable locations. Record bound and observed states
   separately. An unexecuted code path is not evidence of the warm-attach failure.
   Do not automatically repeat an arbitrary application call to manufacture a hit;
   use the developer's normal action or an explicitly owned diagnostic fixture.
3. Offer the versioned recovery as an explicit debug-session action. Explain that
   it performs garbage collection and may affect weak-reference/finalizer timing
   and pause latency. The tested retained objects/closures survive; this is not a
   promise that all application-observable GC behavior remains unchanged.
4. Run the recovery only while that session is running, with its source
   breakpoints already installed. Await one HeapProfiler.collectGarbage response.
   The pinned inspector posts a non-nestable foreground task and acknowledges
   completion after collection. Do not initiate this operation while holding the
   application at a breakpoint, silently resume a user pause, or replace the
   response with an arbitrary sleep. GC before attachment is a distinct operation
   and does not establish this recovery order.
5. Preserve the original breakpoint registrations and accepted script. On the next
   intended application execution, require a real pause mapping to the requested
   C# position and resolve actual typed argument/storage values. A successful
   protocol response, an unchanged result or a pause elsewhere is insufficient.
   Keep the state unconfirmed if no matching execution has occurred.
6. Associate asynchronous responses with session, artifact and script generation.
   Cancellation, detach, navigation or HMR invalidates the pending confirmation.
   Discard stale observations and release only this session's temporary resources;
   do not remove unrelated breakpoint registrations or claim to cancel a GC that
   already ran. A failed or unavailable recovery retains the explicit diagnostic
   and the existing reload/rebind option.

The complete experiment first recovers one 0-to-14 source check and then observes
four source/variant checks totaling 77 post-recovery pauses in the same context.
The later three already pause before their respective GC. It is recovery followed
by coverage of four locations, not four independent repairs. The retained runtime
vectors use the original TG09 exception-message normalization.

Temporary native-function breakpoints explain a useful diagnostic difference:
the inspected V8 branch discards all baseline code rather than only the selected
function's code. Keep that experiment, engine tier flags and retaining every
executed closure outside the product algorithm. The observations narrow a
closure-liveness/baseline-debug interaction; the exact engine defect has not been
proved or repaired. No public compiler contract or managed language semantics
change follows from this host recovery profile.

## 10. Immutable independent-module delivery

[Round-four toolchain validation](toolchain-validation-round4.md) supplies actual
separate public-C03 ESM, lazy initialization, reciprocal metadata/cctor cycles and
captured-generation evidence on Linux Node. Use immutable generation directories
for all relative imports. A logical generation ID or root query alone cannot
prevent a host from reusing stale cached namespaces.

Build publication must bind emitter receipts to actual verified module/PE content
and required dependency identities. Runtime admission separately checks resolved
host policy, actual output bytes and namespace registration/recipe descriptors.
Atomically register the complete imported dependency group; an installation error
invalidates that runtime generation and all its callable handles. The previous
complete generation can continue serving requests which captured it, while the
new generation receives independent state. An incompatible public/runtime ABI
requires an explicit reload boundary.

This private research envelope does not create another public build or artifact
contract. JS-C04 manifests, JS-C12 build results and C05 runtime ownership remain
authoritative. The compact output is a formatting variant. A missing browser
binary and rejected pinned browser download block fresh browser replay in the
clean environment; Node results are not promoted into browser/Worker acceptance.
