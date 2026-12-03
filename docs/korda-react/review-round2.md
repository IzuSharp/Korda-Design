# Round-two design review and delivery boundary

Direction: **Korda-React-01**. Candidate contracts: **0.2.0**.
Research date: 2026-11-29. Operating-system scope: **Linux only**, with Linux x64
as the actual execution baseline. This review concerns proposed implementation
contracts, bounded experiments and the implementation plan. It does not accept
or authorize the production compiler, packages or deployment.

The [first-round review](review.md) remains historical. Its forty-eight-task graph
and model-level observations are not rewritten as round-two generated-code proof.
The current Plan pins the final reviewed Design commit and owns the authoritative
computed task/edge counts and unique-file handoff.

## Review boundaries and actual corrections

Four concurrent owners divided language/compiler, BCL/Kotlin, interop/npm/Props,
and Full Stack/toolchain/integration work. Formal files and experimental outputs
had exclusive writers. The coordinator joined the contracts and graph and reviewed
publication scope; independent reviewers challenged actual source, emitted
artifacts, oracle values and final documents. This is technical multi-agent review,
not approval by upstream maintainers or an external human reviewer.

| Boundary | Concrete finding and accepted mechanism | Evidence scope |
| --- | --- | --- |
| Source frontend | Public source analysis alone does not replace all official synthesis. Preserve source-only intent in durable carriers, reuse official Roslyn Emit, then verify and freeze static IL into one owned IR. | Actual shared-compiler language corpus plus the separate canonical-region producer/verifier/emitter; not every frontend or optimizer form |
| Canonical contracts | Logical symbol/module identity, content revisions, exact constants, typed locations/regions and source-qualified diagnostics cannot be reconstructed from provider strings. | Complete jointly compiled declaration units, independent protocol consumers and malformed canonical inputs |
| Native argument presence | Omission cannot be recovered by comparing an emitted default value. Preserve original IArgumentOperation presence/source order before Emit. | Eleven native scenarios per output variant and thirteen original-versus-rewritten .NET observations |
| TypeScript index and optional writes | The declared write domain differs from an unchecked optional read. Getter/setter domains and source flow remain separate. | Actual Checker graphs, positive/negative C# consumers and runtime index/presence observations |
| Binding stability | Local IDs in index/binder edges and short unique-symbol names produced unstable or merged graph identities. | Actual Checker insertion/mutation and scoped-symbol controls; finite normalization, not general TS type equivalence |
| Native UTF-16 | Legal C# string escaping did not preserve isolated surrogates through custom-attribute UTF-8 serialization. | Numeric UInt16 metadata transport, canonical native-text records and twelve-unit compiled/runtime roundtrip |
| React ownership and optimization | Reused Props require a snapshot; initializer/key effects must retain source order. Opaque managed dispatch is not transparent to React Compiler. | Actual browser lifecycle/state/ref/SSR/hydration comparisons and a retained stale-state negative under forced memoization |
| Floating representation | Lowering unary negation as zero-minus-value lost positive-to-negative zero. JavaScript Number transport also quiets selected Single signaling-NaN bit patterns. | Shared lowering repaired and all dependent publications rebuilt; remaining Number-carrier negatives and the separate raw-bits model stay explicitly distinguished |
| Unicode and culture | Host ICU/Unicode versions and simplistic Intl option mapping can change observable results. | Fixed-data normalization, explicit fused/unfused numeric providers and source-guided culture comparison lanes; provider/data identities enter the artifact |
| Serializer construction | Slot zero-initialization lost optional constructor defaults; class-plus-interface fallback and unknown reserved-dollar properties had missing branches. | New actual STJ cases, generated managed codec/DTO bodies and exact error/path/effect comparisons |
| Serializer input ownership | Clipping a reader at EndObject hid supplied suffix bytes. Prevalidating final input or allowing final-only Skip on non-final data changed user effects/errors. | Complete independent reader copies/leases, real final flags, source-defined buffer policy and 54 HTTP requests per variant/host |
| Closed wire calls | DTO type arguments do not determine inherited-member contexts; Delegate.Target alone does not distinguish open and closed static calls. | Closed method/field references, explicit receiver/argument roles, ordered invocation lists and actual .NET delegate protocol controls |
| Exception ownership and origins | A bare local origin can identify different documents after cross-module rethrow; diagnostic source does not determine an executable region or transfer owner. | Qualified activation/throw/rethrow origins, explicit PlanOwner for activation definitions/transfers and independent same-local-ID/body-revision controls |
| Planning | Broad parent scopes and aggregate names hid independent algorithms and made final acceptance unclear. | Narrow parent facades, separate algorithm owners, explicit start/acceptance edges and one final owner per complete declaration file |

## Evidence admission and limits

Language, managed-library compatibility, native imports and JS/TS exports have
separate capability states. The maintained inventories contain 193 historical
C# entries, 24 supplements, 34 BCL families and 60 Kotlin baseline rows. The exact
BCL index selects 206 types, 11,076 non-accessor declarations and 1,544 linked
accessors. These counts describe target scope, not implemented support.

Actual generated evidence requires the real C# input, official Emit output, owned
IR, selected exact helpers/providers, JavaScript outputs and current hashes to
belong to one complete admitted run. Final shared lowering changes invalidated
older publications; each affected language, BCL, interop, serializer and debugging
lane was rebuilt before its result was reused. Browser bundle inputs and output
hashes are separately admitted. A failing build cannot reuse stale passing JS.

The [domain evidence ledgers](README.md#round-two-implementation-level-increments)
record exact scenario/input/variant/host boundaries. Canonical formatting variants
are not optimization tests. An attempted member invocation is not an asserted
branch pass. Original .NET versus ported .NET, generated JS versus .NET, and native
JS/React comparators are distinct controls. Source inspection does not count as
execution of an entire upstream test directory.

Important finite limits remain visible: raw-float model evidence is not a complete
shared compiler carrier implementation; culture character-to-collation-element
production has its own current-source/data gate; configured stateful converters
and arbitrary modifier closures are not accepted by stateless codec fixtures;
opaque React wrappers remain opted out of memoization; arbitrary shared managed
references are not accepted by the bounded Int32 worker queue. The target retains
these capabilities with specified representations, source algorithms, provider
policies and independent task gates. They are not removed because the research
prototype implements a smaller executable subset.

## Maintained delivery and future execution

Only formal Design documents and Plan packets/graph/maintained records are
published to the existing task branch and two PRs. Temporary compilers, runtimes,
source ports, cloned dependencies, raw metadata/results, generated bindings,
binaries and agent reports remain outside both repositories and are not uploaded.
Historical database/ORM tasks and accepted states remain untouched.

Foundation instantiates the compiled complete contracts and transfers each file
to its single owner. It does not select a new architecture or design missing
interfaces. Future domain work implements the named algorithms, full member
closure and independent acceptance cases; the current research does not label
those product tasks complete. No new medium-sized React application was made a
research completion criterion.

The final Plan validates the combined dependency DAG, acceptance reachability,
packet/graph consistency and exclusive post-Foundation scopes. Existing document
CI checks current document structure and routing. Ordinary prose selects zero
checks; none of these checks proves production language correctness or performance.
Exact committed revisions, actual CI results and PR linkage are maintained in the
[Plan handoff](https://github.com/IzuSharp/Plan/blob/task/Korda-React-01/ledger/evidence/batches/Korda-React-01/handoff.md).
