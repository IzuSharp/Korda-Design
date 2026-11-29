# Korda JavaScript contract index

Direction: **Korda-React-01**. The revised complete declarations are **candidate version 0.3.0** in [public-contracts.md](public-contracts.md).
They specify future implementation; publishing research does not authorize product
work or change any historical contract/acceptance state. This independent index
does not add JS contracts to the old database/ORM registries.

The compiled declaration units are canonical for record/interface shapes. Domain
pages own semantics and refer to those units; abbreviated historical snippets
must not define a competing shape. Foundation instantiates these reviewed units
in one pure Contracts assembly and does not invent missing cross-module APIs.

## Authoritative ownership

| ID | Contract | Authoritative document | Producer / consumers |
| --- | --- | --- | --- |
| JS-C01 | C# JavaScript Target Profile and four-axis coverage | [csharp-target-profile.md](csharp-target-profile.md), [language-coverage.md](language-coverage.md), [kotlin-parity.md](kotlin-parity.md) | Profile/coverage registry; every compiler, library and host module |
| JS-C02 | C# source binding and semantic adaptation | [compiler-frontend.md](compiler-frontend.md) | Roslyn adapter -> JS-C03; no provider objects cross the boundary |
| JS-C03 | Typed IR, identities, regions and pass invariants | [compiler-ir.md](compiler-ir.md) | Frontend, semantic passes, linker and backend share one owned representation |
| JS-C04 | JavaScript/declaration AST, emission, modules, DCE and cache artifacts | [compiler-backend.md](compiler-backend.md) | Linked verified IR/PublicAbiModel -> ESM/declarations/maps/manifests |
| JS-C05 | C# runtime and compatible standard-library semantics | [runtime-semantics.md](runtime-semantics.md), BCL inventory in JS-C01 | Semantic lowering -> granular runtime helpers and mapped symbols |
| JS-C06 | Native JS imports and JS/TS exports | [interop-bindings.md](interop-bindings.md#native-call-abi-js-c06), [export model](interop-bindings.md#export-model-and-generated-declarations) | NativeCallPlan/PublicAbiModel; frontend/linker/backend/consumers |
| JS-C07 | Checker extraction, binding IR and C# projection | [interop-bindings.md](interop-bindings.md#binding-graph-and-extraction-algorithm) | Real TS checker -> normalized graph -> facade/manifest |
| JS-C08 | One declarative React Props API and lowering | [react-props.md](react-props.md) | C# authoring + external component metadata -> actual React runtime calls |
| JS-C09 | Browser, worker and Node capabilities | [interop-bindings.md](interop-bindings.md#browser-worker-and-node-profiles-js-c09) | Host-specific facade/runtime manifests -> profile checks and imports |
| JS-C10 | Code First wire model, codecs and typed clients/server adapters | [full-stack.md](full-stack.md) | Bound C# contracts -> wire/construction plans -> managed codec IR and typed generators |
| JS-C11 | Shared C# logic and transitive platform/source-exposure policy | [full-stack.md](full-stack.md#8-shared-source-policy-and-closure-analysis) | Client roots + dependency graph -> admitted symbols/resources/source set |
| JS-C12 | Local build, watch, Vite, maps, debugging and deployment | [toolchain.md](toolchain.md) | Project snapshot -> build service/artifacts -> standard development tools |
| JS-C13 | Differential, integration and performance acceptance | [validation-strategy.md](validation-strategy.md) | Named source/fixture/oracle -> attributable report and explicit gate |
| JS-C14 | Package boundaries, peer resolution and ABI compatibility | [packages-compatibility.md](packages-compatibility.md) | Compiler/facade/npm/runtime manifests -> reproducible package consumers |
| JS-C15 | Mature source reuse, provenance, licensing and upgrades | [packages-compatibility.md](packages-compatibility.md#5-mature-source-reuse-ledger-js-c15) and four source maps | Every direct dependency, port, adapted test and upstream update |

Evidence files are subordinate records, not alternative definitions of an API.
If a probe used an earlier shape or a narrower implementation, the record states
that limit; the authoritative contract owns the final proposed shape.

## Shared representation rules

- JS-C03 is the sole owner of BoundModule, IDs, value/location/ref categories,
  structured regions, semantic effects and IIrPass. Other documents reference
  those names without defining a competing frontend IR.
- JS-C06 owns NativeCallPlan and PublicAbiModel. JS-C04 prints the latter's
  validated grammar; it does not decide which C# type can be exported.
- JS-C07 owns BindingGraph and projection metadata. A provider's printed TS type
  string or in-memory object ID is not a stable graph identity.
- JS-C10 owns WireContractBundle and codec policy. Wire values are distinct from
  native JS ABI values and from internal C# representation.
- JS-C12 owns BuildRequest/Result and orchestration; JS-C04 owns semantic cache
  and artifact identity. Vite's module cache remains Vite-owned.
- JS-C13 owns fixture/report protocols; domains own cases and semantic assertions.
  Handwritten IR/JS fixtures cannot be mislabeled as compiled C# output.

A contract change names its producer, all affected consumers, schema/ABI impact,
cache invalidation and tests. Cross-module types cannot be independently renamed
or extended by a worker without updating that frozen boundary.

## Foundation and parallel ownership

JS-FOUNDATION seeds the frozen public record/interface declarations in their
single pure Contracts assembly under their final namespace/file owners, and creates shared project/test registration. It supplies
no fake production compiler implementation. Upon foundation acceptance, ownership
of each seeded domain file transfers to its named implementation task. Foundation
does not keep editing that file while the domain owner develops it.

Test doubles implement the real frozen interfaces. They enable frontend, IR,
backend, runtime, binding, React, wire and tool workers to start independently.
They establish module-contract behavior only. Acceptance dependencies require
real runtime/upstream modules wherever the task claims their semantics. Final
integration joins the complete public source/build paths.

Shared solution/project references, global dependency pins and central runner
registration have a single integration owner. Domain tasks submit registration
requests rather than editing these files concurrently. This is a concrete file
ownership rule, not merely a claim of parallelism.

## Diagnostics and failure policy

Ordinary C# diagnostics retain Roslyn IDs. Korda diagnostics have stable code,
severity, original source, related origins, capability/contract ID and dependency
trace where relevant. Proposed families are:

| Family | Owner |
| --- | --- |
| KJSFRONT / KJSSEM | Frontend coverage, synthesis and semantic adaptation; detailed codes frozen by JS-FRONTEND |
| KJSIR0001–0008 | JS-C03 invariant failures |
| KJSBE0001–0008 | JS-C04 backend/link/reachability/cache failures |
| KJSI1000–1299 / KJSX1000–1099 | JS import/conversion and JS/TS export failures |
| KJSB1000–1499 | Checker extraction, graph, projection and package generation |
| KJSB2100–3299 | BCL algorithm diagnostics in the disjoint owner ranges below; ordinary invalid API arguments retain managed exceptions |
| KJSH1000–1099 | Host capability/profile failures |
| KJSR1001–1501 | Invalid component/Props representation or lowering |
| KJSWIRE0001–0005 | Wire extraction/schema/converter/compatibility failures |
| KJSSHARE0001–0003 | Platform closure and protected output exposure |
| KJSBUILD0001–0004 / KJSDEBUG0001–0002 | Build publication, protocols and debug/map failures |

Prefix allocations are distinct even where numeric portions coincide. A prototype
error label such as JS1001 or JS1101 is not an independently released diagnostic
registry. Exact owner codes are frozen in implementation without changing the
meaning of the named failure or colliding with another owner.

The BCL child ranges are fixed separately from binding-generation diagnostics:
2100–2199 sequence collections, 2200–2299 hash collections, 2300–2399 ordered
collections, 2400–2499 persistent collections, 2500–2599 concurrent collections,
2600–2699 LINQ, 2700–2799 Unicode, 2800–2899 encoding, 2900–2999 calendar,
3000–3099 Regex parser, 3100–3199 Regex engine and 3200–3299 collation.
Their packets define the named failures; consumers can report an owner's code
without creating a second code definition.

Unknown semantic operations, unresolved symbols, unsupported boundary shapes,
missing helpers and incompatible schemas fail before artifact publication.
A diagnostic cannot silently lower to object/any/default(T), publish partial
declarations or remove the feature from target scope. A true host limitation is
recorded with official evidence and an available adapter/alternative.

## Version linkage

Plan pins one exact Korda-Design Git commit and these contract IDs. Each packet
carries the same pin; the graph is the machine-readable authority for direction,
status, start/acceptance dependencies and packet ownership. All future tasks
remain planned_candidate with implementation_authorized false in this study.

The proposed 0.3.0 declaration version may be accepted as a research/design baseline while the
product remains unimplemented. Subsequent product execution or a contract revision
requires its own explicit authority and evidence; document CI cannot grant it.
