# Independent design review and research acceptance

Direction: Korda-React-01. Contract baseline: proposed 0.1.0. Date: 2026-11-29.
This record preserves the first-round review of bounded mechanisms. Round-two
implementation-level conclusions and review are recorded in
[review-round2.md](review-round2.md); the earlier closure statements below apply
only to that earlier review scope. They do not establish completion of
the expanded generated-code, exact-member and compiled-contract mandate. Neither
round authorizes product implementation or accepts the future product.

Current operating-system scope: Linux only. Other operating-system ports are
outside this work, not outstanding acceptance prerequisites. Browser/Node
capabilities and evidence on Linux remain distinct.

## Review organization and evidence

Four owners worked concurrently: C# semantics/frontend/runtime; Kotlin/IR/backend;
TypeScript/npm/React; and Full Stack/tooling/integration. They wrote disjoint
formal documents and task packets while the coordinator owned cross-contract
decisions, navigation, the dependency graph, CI registration and publication.
Independent review reassigned the important interfaces:

| Reviewer role | Independently reviewed scope | Additional execution |
| --- | --- | --- |
| Kotlin/IR/backend owner | C# frontend/runtime/profile, stable identities, managed strings, EH boundaries and portable IL | Reran the string identity, exception/async barrier, generated/interpreted IL and native-counterexample probes |
| C# semantics owner | Kotlin IR/backend and React representation contracts | Challenged control-flow planning, one-IR ownership, observable boxing/optional state and valid C# authoring shapes |
| TypeScript/npm/React owner | Full Stack, build/package/validation contracts, root-owned task packets and Plan CI | Actual Roslyn generator-visibility experiment, floating zero control, source-generated DTO construction oracle and CI self-tests |
| Coordinator | Cross-contract names/ownership, coverage joins, all task dependencies, package separation and publication scope | Actual shared-source compilation/closure, wire/server/AOT, tooling/browser experiments and integration audits |

This is independent multi-agent technical review, not a claim of approval by the
upstream maintainers or an external human reviewer. Reviewers read the concrete
working files and affected source/experiments; a source checkpoint is never
presented as containing a later uncommitted document. Git history and Plan's
final immutable Design pin identify the delivered revision.

## Findings and corrections

| ID | Finding | Final contract and evidence |
| --- | --- | --- |
| RV-01 | Public Roslyn operations do not represent every stable unsafe construct as an ordinary supported node | JS-C02 has a bounded syntax+semantic adapter whitelist for proven gaps, exact symbol/type/origin checks and a diagnostic for unknown forms. SV-07 exercises actual Operation.None cases; no blanket unsafe-language exclusion |
| RV-02 | Content/profile hashes in a symbol's logical identity would break stable references and cache reasoning | JS-C03 separates ModuleIdentity/SymbolKey from body, profile and ABI revision hashes. One BoundModule and its VerifiedModule wrapper replace competing IR definitions |
| RV-03 | Late goto/exit planning would force the emitter to invent cleanup semantics after EH lowering | JS-C03/04 require early ControlFlowPlan, explicit region exits and shared cleanup ownership. Structured code remains structured; irreducible regions alone need dispatch |
| RV-04 | Attractive Props examples were not necessarily legal C# inference | Real compilation selected Component<P> plus React.Element(handle, new() { ... }); optional callbacks use new(lambda). Raw method-group target inference and direct Lambda-to-JsOptional failures remain negative evidence |
| RV-05 | Erasing every interop value would lose observable nominal/boxing/optional state | Component, ReactNode and JsOptional have explicit readonly value semantics. Lossless transparent cases erase; identity, nested optional state and boxing observations retain necessary representation. NPM-E17 covers bounded examples |
| RV-06 | Native callback reentry could leak an internal EH token or search across a foreign frame incorrectly | Shared ForeignCall/ForeignCallback/ForeignEntry barriers preserve host catch/finally behavior and original error identity. NPM-E18 runs eight real native boundary cases; internal managed calls bypass the foreign entry wrapper |
| RV-07 | An async method's initial synchronous MoveNext has its own builder catch boundary | JS-C05 makes that barrier explicit, including a callee that faults before the first incomplete await. SV-08 includes five .NET/JS-model trace groups; independent rerun passed |
| RV-08 | Primitive JS strings cannot supply observable C# reference identity and Intern semantics | ManagedString retains identity where observed; first Intern preserves the supplied object's identity. Ten assertions and native counterexamples passed. Interop conversion and wire decoding must use the same contract |
| RV-09 | Reflection.Emit and runtime IL had no sufficiently concrete execution route | Typed IL tokens, bounded decode, stack/CFG/EH validation and IL-to-owned-IR are specified. Static known bodies compile to ordinary JS; explicitly dynamic bodies may link a no-eval interpreter. Five real IL bodies passed 612 generated and 612 interpreted cases plus four negatives |
| RV-10 | A normal source generator cannot inspect another generator's fresh regular output in the same driver pass | Built Contracts unit -> frozen metadata -> generated consumer inputs -> final consumer/STJ compilation. FS-E07 actually observes false in one pass and true with explicit staged inputs; no opaque fixed-point loop |
| RV-11 | Ordinary JSON.stringify normalizes negative zero | Typed numeric-token writer emits -0 explicitly. FS-E06 passes 12 CLR/JS/CLR bit comparisons and keeps plain stringify as a failing control |
| RV-12 | A plain parsed object cannot define C# DTO construction, duplicate properties or failure timing | JS-C10 now freezes ConstructionPlan, ordered UTF-8 pull tokens, exact managed body resolution and ReadCore EH. FS-E08 passes 42 generated-plan comparisons/four incorrect-route controls plus four shared-EH comparisons against 46 actual .NET observations; FS-E09 resolves the reader route with 16 .NET inputs. Two other owners reread the final contract |
| RV-13 | Schema response objects and owned HTTP responses had overlapping names | JS-C10 distinguishes WireResponseDescriptor from HttpResponse. JS-WIRE-CODECS alone owns the context writer; JS-SERVER owns endpoint and serializer registration |
| RV-14 | React server execution was insufficiently explicit in packaging | JS-C14 names a separate React server/Node package and independent host capability; the compiler core does not depend on React or a server renderer |
| RV-15 | The validation harness depended on the finished compiler that itself depended on the harness | JS-VALIDATION accepts real .NET/native/IR fixture lanes with honest provenance. C# source-to-JS integration belongs to JS-INTEGRATION; no acceptance cycle |
| RV-16 | Runtime acceptance dependencies and broad BCL ownership prevented honest parallel planning | BCL algorithms have separate text/regex/time/host/math and collection/numeric/dynamic owners. JS-BCL owns the exact-member manifest/resolver and aggregate gate. Native/React/client tasks require their actual async/iterator/value/exception dependencies |
| RV-17 | Diagnostic families and abbreviated path bases could create incompatible consumers or overlapping writers | JS-C01–15 index has one owner per family; Plan execution protocol defines exact aliases and full graph scopes, foundation handoff and one shared-registration owner |
| RV-18 | Documentation/release selectors and broad success wording could overstate current support | Exact release/compiler/package/source pins and executed contradictions are retained. Kotlin opt-ins, TS7 embedding instability, source provenance gaps and bounded model-versus-compiler evidence remain explicit |
| RV-19 | NoPIA/type equivalence was assigned too broadly without a concrete semantic owner | JS-DECLARATIONS owns Runtime-guided TypeIdentifier eligibility and recursive layout/signature equivalence, separate from canonical identity. Native COM remains a host capability. DS-34 explicitly records source/test inspection without claiming local execution |
| RV-20 | Suspension wording risked detaching active callers or replacing IDs referenced by an in-flight exception | JS-C03/05 detach only the current MoveNext segment and preserve logical activation IDs, phase and pending exception/Leave. Resume reconnects the current parent rather than restoring expired caller handlers; the independent authors reconciled these contracts |

All listed findings have concrete changes and an independent reread or affected
experiment. No blocking architecture question remains from this review. The final
codec review additionally checked nested token timing, byte-framed NDJSON, exact
managed facade/body resolution and the separate Metadata-mode writer scope.
Writer-callback execution is a future product gate, not inferred from read-side
experiments. Research feasibility and an executable mechanism do not substitute
for the full generated implementation acceptance described in the packets.

## Research evidence and its limits

The source maps identify actual files/symbols, immutable revisions, tests inspected,
reuse versus adaptation and licensing. The validation records separately identify
what ran. Important distinctions are maintained throughout the design:

- .NET feature compilation does not prove Korda lowering.
- A handwritten semantic JS model does not become generated C# output.
- A real TS checker or declaration consumer does not prove C# runtime semantics.
- The arithmetic/shared-rule compilers have bounded accepted operations; they
  are not the complete proposed frontend/backend.
- Actual React, Radix, TanStack and HTTP/AOT/browser probes establish their named
  mechanisms, not the full package catalogue or product acceptance.
- Linux/Node/one Chromium execution does not establish every Linux browser or
  architecture. Product performance gates remain candidate budgets.
- Inspected upstream tests are not described as executed complete upstream suites.

The coverage join contains 193 official historical C# entries, 24 base/current
supplements, 34 BCL families and 60 Kotlin parity rows. The published first-round
profile already contained B01–B34; the earlier review summary's count of 33 was a
counting omission, not a newly added or newly verified family. These define required
scope and acceptance obligations. All product task states remain planned
candidates; no count is presented as the number of implemented features.

## Scope, CI and final linkage

Only Korda-Design and Plan change on task/Korda-React-01. Product Korda is read-only.
Historical directions, contract identities, graph nodes and acceptance records
remain untouched. The independent Plan graph uses the existing shared graph
schema and router, with separate React graph/packet checks. Ordinary Design and
Plan prose still select zero checks.

Plan CI's registration and real-Git regression cases were independently reviewed;
54 self-tests passed. Final committed-diff selection and execution, exact graph
statistics, branch/history/file audits and PR URLs are recorded in the maintained
[Plan handoff](https://github.com/IzuSharp/Plan/blob/task/Korda-React-01/ledger/evidence/batches/Korda-React-01/handoff.md).
Document CI checks structure and routing, never product compiler or benchmark
acceptance. No workflow uploads document artifacts or temporary research output.

The reviewed plan contains 48 candidate tasks. Its combined dependency graph is
acyclic, final acceptance covers every task, and post-Foundation domain scopes
do not overlap. Final graph review retains 47 start edges, 204 acceptance
edges, 245 distinct combined edges and a 16-node longest dependency path, including
the final codec-to-real-module-link acceptance edge. These
are structural counts, not effort estimates or a claim of 47 concurrent workers.

The final Design commit is published before Plan is pinned. Every packet and the
machine graph must reference that exact commit and the same JS-C01–15 contracts.
Two unmerged PRs complete the research delivery. No product implementation,
public deployment, main push or automatic merge follows from this review.
