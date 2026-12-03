# Package compatibility, source reuse and maintenance

Status: proposed **JS-C14 / JS-C15, candidate version 0.2.0** for Korda-React-01.
Package names below are the intended product layout, not a claim that these
packages have already been published. This direction is independent of historical
Korda and ORM release/acceptance records.

## 1. Independently usable layers

| Package/module | Public responsibility | Allowed dependencies / runtime boundary |
| --- | --- | --- |
| Korda.JavaScript.Sdk | MSBuild assets, CLI orchestration and compatible reference metadata | Build-time .NET compiler modules and isolated npm build tools |
| Korda.JavaScript.Compiler | Frontend adapters, IR, passes, linker, backend contracts | Core abstractions never reference React, a specific npm library or ASP.NET |
| Korda.JavaScript.Interop | Exact external declaration attributes and native-value facades | Small C# compile-time surface plus explicit, independently trimmable adapters |
| @korda/javascript-runtime | C# semantic helpers: types, numeric, value/ref, exceptions, async and selected BCL | Browser/Node ESM subpath modules; no mandatory CLR or compiler interpreter; explicit dynamic-code helpers are linked only when requested |
| @korda/javascript-emitter | Isolated mature AST-printer adapter | Build-time only; pinned Babel packages and protocol |
| @korda/typescript-extractor | Program/Checker adapter and normalized graph protocol | Build-time only; selected TS6 public API, TS7 conformance lane |
| Korda.Bindings.Browser / Korda.Bindings.Node | Host-specific generated facades and manifests | Interop only; Browser package does not import Node globals |
| Korda.React / Korda.React.Dom | Single Props authoring API, Hooks, handles and renderers | Interop + browser declarations; actual React/React DOM are npm peers |
| Korda.React.Server | Node/streaming server renderer bindings and SSR entrypoints | React + Node/common web-stream types; no Browser capability imported merely for server rendering |
| Korda.Bindings.<Publisher>.<Library> | Independently shipped third-party typed bindings | Versioned binding manifest + actual npm peer; no compiler-core edits |
| Korda.Contracts / Korda.Client | Code First attributes, generated-client contract and transport interfaces | No mandatory server implementation or React dependency |
| Korda.Contracts.Compiler / Korda.Contracts.Codecs | Build-time wire extraction, construction plans, managed codec IR and .NET context generation | Owned compiler contracts and serializer policy; neither module is a browser runtime dependency |
| @korda/wire-codecs | Granular UTF-8 pull-reader, token-writer and scalar boundary helpers | Generated managed materializers link only needed helpers; ordinary runtime semantics remain in their existing owners |
| Korda.AspNetCore | Optional server mapping/serializer integration | Official ASP.NET/System.Text.Json on .NET only |
| @korda/vite | Build-service/module-map integration and development diagnostics | Vite plus optional official React development plugin |

A React-free library must not contain React imports. A Browser-only application
must not contain Node shims merely because the build service runs in Node.
A decimal-free app must not retain the decimal helper through a barrel side
effect. Package tests inspect actual generated import graphs, not only project
reference declarations.

Compiler and runtime can share a versioned contract package. They do not share
mutable provider objects or a mandatory monolithic runtime initialization.
Subpath exports expose granular helpers; sideEffects metadata is explicit for
modules that really execute global initialization.

## 2. Binding and semantic package manifests

A NuGet facade and its npm runtime are related distributions, not interchangeable
version numbers. Each binding manifest records:

```text
schemaVersion, bindingId, facadePackage/version/contentHash
npmPackage, npmVersionRange, resolvedVersion, packageIntegrity
declarationPackage/version/integrity, exportSubpath, resolutionConditions
extractorAdapter/version, checkerVersion, extensionVersions
bindingGraphHash, generatedSurfaceHash, hostCapabilities
interopAbiVersion, requiredRuntimeAbiRange, peerDependencies
sourceProvenance[], corrections[], unresolvedInstantiations[]
```

Exact resolution belongs to the application's lockfiles. A generated facade may
declare a tested peer range, but upgrading the actual package still runs shape and
runtime smoke tests. Distinct declaration/runtime release numbers are retained:
the research used React 19.3.1 with @types/react 19.3.3. Do not force them to look
identical or infer support solely from a matching major version.

Resolution conditions include browser/node, import/require, types and explicitly
selected custom conditions. Different paths may resolve different files. NPM-E16
actually resolved Radix import and require declarations separately. The compiler
cannot import a private package path that the export map forbids.

Korda semantic artifacts carry JS-C03/04 schema/runtime ABI, assembly identity,
profile, canonical symbols, dependency summaries, public ABI and source hashes.

Generated Code First codec facades also carry an exact managed implementation
mapping: assembly/member signature, serializer/profile hash, generated semantic
module identity and content hash. Signature binding selects one compatible
managed body before reachability/host closure and lowering; an unused .NET
serializer fallback does not enter the JS dependency graph. Missing, stale or
competing bodies fail the build. Preserve declaration/body origins and hashes.
This uses ordinary managed calls, never a native import or foreign-entry wrapper.
A matching facade assembly supplies C# binding, while the semantic artifact
supplies implementation. Both share a contract identity. The linker rejects a
metadata/implementation mismatch before running the app.

Version ranges are ecosystem-specific expressions with the exact parser package,
version/content and prerelease policy in the canonical JS-C14 declaration. Do not
flatten a union into one minimum/maximum interval. A local check using actual
npm-semver 6.3.2 and RTK's peer expression `^7.2.1 || ^8.1.3 || ^9.0.0` accepted
7.2.1, 8.1.3 and 9.0.0, and rejected 8.0.0, 9.1.0-beta.1 and 10.0.0. This is one
range-algorithm counterexample, not package-wide compatibility acceptance. NuGet
ranges use the independently pinned NuGet parser rules.

## 3. .NET and npm compatibility categories

| Input library | Admission route | What is verified |
| --- | --- | --- |
| Korda JS-target library with reference assembly + semantic artifact | Resolve exact assembly/artifact pair and link | IR/schema/runtime ABI, profile and symbol hashes |
| Portable shared C# source project/package | Compile the same source under each target | Roslyn language semantics plus reachable BCL/host compatibility |
| Standard .NET API with an approved JS implementation | Exact symbol-level compatibility mapping | Semantic test family, helper requirements and versioned deviations |
| Arbitrary CLR-only assembly | Inspect available source/IR/declared adapter; report missing implementation | Successful metadata binding is not JS executable code |
| Pure managed IL library without source/artifact | Explicit verified portable-IL adapter for an admitted member/capability closure | JS-PORTABLE-IL validates tokens/stack/CFG/EH into the shared IR; metadata, lifetime, host and map tests gate admission |
| Native/OS-dependent .NET library | Host-specific adapter if the target can supply its capability | Browser cannot silently emulate a process, DLL entrypoint or OS resource |
| Native JS npm package | Generated/imported facade + exact npm runtime | TS declarations, module conditions, receivers, ABI and behavior |
| Node native add-on | Node-only package/ABI capability | No claim that it executes in a browser |

The primary source frontend does not automatically translate arbitrary IL.
JS-C02 compares IL and source routes; the independently owned JS-PORTABLE-IL
adapter produces the same verified IR for an admitted portable member closure.
Build-time constant bodies use normal static JS emission. Explicit runtime-created
bodies use an on-demand, no-eval typed interpreter under the JS-C05 dynamic-code
contract; ordinary compiled methods do not pass through it. Dynamic code and
binary library admission have separate conformance/capability gates.
Source compilation and linkable semantic artifacts provide a route corresponding
to the verified KLIB dimension. Overall Kotlin parity still requires the complete
capability matrix and product acceptance. .NET ecosystem integration grows
through source, mapped APIs and independently validated adapters.

No package is declared globally compatible merely because it restores. Admission
is per reachable member and capability, with a diagnostic naming the exact
missing symbol and available adaptation route. Conversely, unused server-only
members must not prevent an otherwise portable source library from compiling;
their bodies/resources/source text still must not leak into client output.

## 4. ABI and upgrade policy

Keep these versions independent:

1. C# language/profile inventory.
2. IR and semantic-artifact schema.
3. Runtime ABI and helper calling convention.
4. Public JS/TS export ABI.
5. Binding graph/projection schema and checker adapter.
6. Wire contract/codec version.
7. Build/emitter protocol and debug sidecar schema.
8. NuGet/npm package release versions.

A breaking runtime helper or representation change invalidates consuming artifacts
and caches even if the public C# signature is unchanged. A source-only diagnostic
location change does not invalidate semantic code. A new optional wire field
follows JS-C10 compatibility rules rather than the compiler version.

Upgrades require a separate manifest change, stable-release check, immutable
source/package pins, relevant upstream-source comparison and affected regression
lanes. Never replace a failed current-version result with a prerelease without
recording that different baseline.

The research encountered two provenance limitations: the SDK compiler's
informational Roslyn revision was not fetched, and TS7's npm gitHead did not
resolve from the inspected repository. The implementation frontend therefore uses
the separately verified Roslyn NuGet/source pair. TS7 source tag and executed npm
package remain separately identified; production acquisition must retain official
package integrity and either reconcile the build source or explicitly document
the independently published identities. No byte-for-byte source-build claim is
made for that package. TS6 extraction has its own pinned public-API source.

## 5. Mature source reuse ledger (JS-C15)

The detailed inspected-source inventories are authoritative:

- [dotnet-sources.md](dotnet-sources.md): DN/DS IDs, Roslyn, Runtime/AOT/ILLink,
  EF Core and Razor.
- [kotlin-sources.md](kotlin-sources.md): KS/BS IDs, compiler, stdlib, Gradle,
  export tests, printer and source maps.
- [typescript-sources.md](typescript-sources.md): TypeScript, Wrappers, Karakum,
  actual React and npm declarations.
- [full-stack-sources.md](full-stack-sources.md): FS-S IDs, serializer, ASP.NET,
  client generators and Vite.

| Mechanism | Reuse classification | Required independent Korda work |
| --- | --- | --- |
| Roslyn parse/bind/type/overload/diagnostics/generators | Direct pinned public package | Public-operation gaps, owned semantic adaptation and synthesized-member recipes |
| Roslyn selected lowering and Runtime semantics | Narrow algorithm/test ports after provenance review | JS value/ref/exception/async representation and target-specific runtime |
| Kotlin IR, phase ordering, linker/DCE/cache | Architecture/algorithm adaptation | C#-specific invariants and owned artifact formats; no JVM backend dependency |
| Babel syntax generation/maps/declaration grammar | Direct build-time dependency behind adapter | Provider-independent AST, validation, literal hydration and protocol |
| TS Program/Checker/module resolution | Direct build-time dependency behind adapter | Canonical graph, faithful C# projection, corrections and exact optional-write analysis |
| Kotlin Wrappers/Karakum | Selected API/generation patterns and tests | One C# Props API and lossless mapping policies; do not copy Any fallbacks |
| React, Radix, TanStack and other npm runtimes | Direct unmodified application dependencies | Typed bindings/ABI adapters; no scheduler or renderer reimplementation |
| System.Text.Json and optional ASP.NET | Direct official .NET components | Wire model, exact JS codecs, client source, portability/exposure analysis |
| System.Text.Json reader, construction and ReadCore schedules | Focused MIT algorithm/test ports and semantic-plan adaptation | UTF-8 pull cursor, ordered managed codec IR and serializer-owned EH through the common compiler; the research jsonc-parser adapter is not a product dependency |
| Kiota/NSwag | Stage/transport/model reference; optional adapters | Requiredness/numeric compatibility and Korda Code First contract ownership |
| EF Core/Razor | Mature typed-stage, visitor and source-map reference | General-purpose compiler; no SQL/Blazor target dependency |
| Native AOT/ILLink | Reachability/metadata-analysis algorithms and tests | JS helper/dispatch/metadata graph and deterministic cache integration |
| Vite/official React dev plugin | Direct development/build dependencies | C# module service, map chain, refresh eligibility and diagnostic integration |

A direct dependency, a copied source port, a concept inspired by source and a
test fixture adaptation must be labeled differently. “Read the directory” cannot
be recorded as reuse or test execution.

## 6. Required port record and license handling

Every copied/adapted file or fixture has a maintained provenance record:

```text
localPath, ownerTask, upstreamRepository, immutableCommit
upstreamPath, symbolsOrTests, sourceContentHash
licenseIdentifier, applicableHeaderAndNoticeFiles
reuseKind, intentionalSemanticChanges, platformExclusions
validationFixtureIds, upstreamUpdateOwner, lastReviewedVersion
```

Preserve file-level licenses and bundled notices. Kotlin generally uses Apache-2.0,
but its JS AST printer retains Dart BSD provenance and collections retain GWT
attribution. C# specification prose and repository tooling have different
licenses; the csharplang source pin does not supply a blanket MIT grant.
The detailed inventories state these distinctions. Do not paste specification
text or entire upstream repositories into product or document repositories under
an assumed common license.

Generated binding/package notices identify declaration inputs and generator
corrections. Shipping a binary dependency, copying a template, porting an
algorithm and quoting specification prose have different provenance; record the
actual act. Maintain an SBOM/package inventory from resolved dependencies, plus
the small explicit port ledger. No copied source is part of this document PR.

Upstream updates are owned by the module that adopted the code. The owner compares
the named symbols/tests, reviews changed behavior and executes its differential
suite. A compiler-wide update report aggregates these records without making
every unrelated task rerun all upstream projects.

## 7. Package acceptance

JS-PACKAGES builds packages from a clean checkout and tests local package archives
in fresh consumers. Test NuGet transitive restore, npm exports/conditions,
declarations, peer resolution, granular runtime imports and license inclusion.
An offline-restored build must not make a hidden network request during semantic
compilation. An intentionally missing package must fail with an actionable
dependency diagnostic, not use a global unpinned installation.

Required consumers are a React-free numeric library, browser React app, Node
library, independent third-party binding package and shared-source .NET/client
contract. Inspect both successful output and failure for mismatched ABI, wrong
profile, incompatible peer, missing semantic artifact and source exposure.
Publication credentials, public registry upload, version release and production
deployment require later explicit authority; creating and inspecting local
package archives is part of implementation acceptance.

## 8. Executed local package boundary and implementation algorithm

[TG-R3-09](toolchain-validation-round3.md#11-tg-r3-09-local-nuget-and-npm-archives-in-installed-consumers)
executes ordinary local pack/restore/install consumers. The managed consumer
restores a separately packed Shared PE plus analyzer/buildTransitive assets,
executes the generator and compiles the actual installed PE into both JS variants.
A distinct npm consumer installs the four self-contained compiled entries and
metadata-derived declarations, executes Node and real Chromium, and preserves C#
source maps through Vite. These two lanes establish real distribution seams;
separately packaged native-library binding metadata remains its own consumer gate.

Treat distribution identity and executable identity as connected immutable facts.
For NuGet, verify package ID/version/content against packages.lock.json and resolve
actual ReferencePath/analyzer/build assets from that cache. Reference-only or
facade assemblies require their matching implementation/semantic artifact; do not
substitute source from a developer checkout. Preserve portable-PDB provenance and
symbols archive pairing. For npm, verify installed version, integrity from the
actual archive receipt, exact allowed payload and effective exports/conditions.
The actual locked-version/content controls yield NU1004/NU1403; npm's fresh-cache
tamper control yields EINTEGRITY. Retain these independent mechanisms.

Use the map-loading algorithm in toolchain section 9.5 for package consumers.
Return code and map together for an admitted resolved package entry. Validate
unique artifact paths and profile/variant ownership before constructing lookup
maps; `/./` aliases must not collapse distinct manifest rows. Compose stable
package/module/source identities through bundling, then inspect the resulting
source text and actual original-source debugger pauses. Default external map
comments alone lost all C# entries in the tested Vite package route.

TG-R3-09's version 1.0.1 contains eleven verified files. Four entries have no
remaining static/dynamic imports; this does not claim arbitrary runtime dependency
elimination. Strict TS6 and native TS7 positive consumers execute; each negative
consumer produces eight diagnostics across five source lines. Public registry
upload, peer/version upgrade coverage, product size budgets and the complete
package matrix remain separate authorized implementation/acceptance activities.


The independent native-binding case is now separately executed in
[N11](npm-round3-validation.md#13-r3-n11-independently-installed-binding-nuget-and-original-npm-runtime):
installed generated facade PE, installed buildTransitive binding manifest, new
PackageReference consumer PE and original independently installed npm package.
Full assembly/MVID/export-token identity, source graph hashes, selected npm export
condition and archive/lock integrity join before emission. Only exact binding-owned
members may become native replacements; consumer implementation bodies remain
compiled. Package upgrades must repeat this join and surface/runtime compatibility
checks; this one closed binding does not admit arbitrary package versions.
