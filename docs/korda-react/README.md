# Korda JavaScript and React direction

**Korda-React-01** defines a modern C# native JavaScript compiler and ecosystem.
Kotlin/JS plus Kotlin Wrappers is the minimum product capability reference;
C# language scope is independently inventoried. React has one strongly typed,
declarative Props authoring model.

Status: architecture feasibility accepted; canonical integration research is active.
Complete product acceptance remains open.
The complete compiled declarations are candidate 0.4.0 in
[public-contracts.md](public-contracts.md), with implementation owners and acceptance
gates in the matching Plan. The first-round review is retained as historical evidence.
The product is not implemented or accepted by these documents, and product execution
is not authorized. Historical database/ORM contracts and acceptance remain intact.

The current operating-system scope is **Linux only**. Local .NET/Native AOT,
Node and browser validation runs on Linux, with Linux x64 as the available test
baseline. Other operating-system ports are outside this work and are not deferred
acceptance gates. Browser/Node capability differences remain explicit.

Round two expands actual generated C# coverage, exact BCL members and overloads,
real npm/Props consumers, compiled shared contracts and implementation packets.
An inventory entry, a proposed acceptance case and an input-permutation assertion
are never counted as separate implemented features. Source compilation, algorithm
ports, manual models and unverified rows keep distinct evidence states.

## Current feasibility decision

The accepted architecture continues through one retained Producer, independent
Verifier, public C03, Consumer/Babel and shared JavaScript Runtime. Official
managed BCL algorithms and ordinary assemblies use that same route. The user
has authorized actual integration research and then the remaining research;
product implementation remains unauthorized.

The accepted bounded **Profile40** adds fixed frame-owned scalar storage
for an original localloc consumed directly by the exact Span or ReadOnlySpan
pointer constructor. Producer and independent Verifier prove the complete
physical slice, positive byte/count/width equality, original initialization flag,
single evaluation and lifetime. Public **C03 0.3** and its sixteen declaration
sources remain unchanged. The same Consumer and Runtime reuse managed references,
byte codecs and original ref-based Span constructors. See the
[current integration evidence](platform-bcl-integration-round4.md#36-fixed-frame-owned-scalar-storage-and-original-span-bodies)
and [frame-storage contract](public-contracts.md#14-fixed-frame-owned-scalar-storage).

| Actual Profile40 fixed gate, per ordinary or compact JavaScript output | Cases | Complete Int32 observations | Managed generated / invoked | Closed contexts |
| --- | ---: | ---: | ---: | ---: |
| Scalar widths, aliases, readonly views, nested/unwound borrows, raw float bits, repeated allocation and header initialization | 14 | 64 | 33 / 30 | 55 |

Both outputs match every prewritten integer and the unique CLR oracle. Original
PE review confirms 22 allocation sites before that CLR run. Each JavaScript
output performs and releases 23 allocations totaling 146 payload bytes, with
peaks of four live regions and 20 bytes. The retained first alias survives a
second allocation at the same site. Caller storage remains valid across child
returns and exceptions, while every root finishes with zero active/live storage
and clean managed/EH state. The actual original Span and ReadOnlySpan ref
constructors execute; projected pointer constructors receive no body credit.

Two separately compiled SkipLocalsInit cases are admitted by the independent
Verifier and then run in four fresh Runtime instances across the two outputs.
Every invocation produces exact FRAME_STORAGE_UNINITIALIZED_READ before any
completed observation, and releases its region. Writing one byte before an
Int32 read leaves the other three bytes Unknown. These boundaries have no CLR
execution or value oracle. Unknown-byte state remains distinct from reference
validity and is never silently replaced by host-buffer zeros.

Storage uses private host heap bytes with managed frame lifetime and existing
borrow permissions. It claims no native stack address or footprint. The finite
domain permits positive fixed scalar extents up to 16 MiB per region, with
64 MiB active payload and 65,536 active regions. Dynamic extents, actual zero-byte
localloc, general pointers and full formatting remain outside this result.
Readonly source cases use ordinary Span conversion; direct pointer-ReadOnlySpan
projection is physically specified but not newly demonstrated by those cases.

Source002 and deployed002 retain the tested implementation and explicit build lineage.
The single common build001 succeeds with zero warnings/errors; a later change
only preserves allocation snapshots and deltas in the existing JavaScript runner.
The .NET binaries are reused with no second build. Deployed002 has 157
implementation/tool files and sixteen unchanged declaration files. Independent
source and runner-lineage reviews identify no must-fix issue.

Six prewritten C03 controls receive their exact independent semantic refusals,
with no Consumer or target run and no physical input mutation. A separate file
audit reconstructs the complete changed canonical hashes and retained refusals.
The unchanged **1,084-root / 184-PE / five-family** retry advances to the default
Comparer factory after **27.603 seconds**: the original path through
RuntimeTypeHandle.CreateInstanceForAnotherGenericParameter requires the original
QCallTypeHandle constructor's unsupported `Void* _ptr` storage. All 1,283 frozen
input/tool pins and original roots/providers remain unchanged. This Producer refusal has no Verifier,
Consumer, CLR or target execution and no accepted combined publication. Moving
the first failure does not establish complete FormatHelper or formatting closure.
The next mechanism to study is the default Comparer generic factory and its
platform provider, preserving logical type identity without copying CLR handle
internals.

**Accepted40** freezes those 157 implementation/tool files, sixteen unchanged
declaration sources and 41 evidence pins. The bounded index records the finite
positive, Runtime-guard and semantic-refusal gates plus the failed whole-root
attempt; freezing it adds no compiler or target execution. Accepted39 remains an
unchanged historical base: its
[concrete Object-slot override gate](platform-bcl-integration-round4.md#35-concrete-ordinary-and-borrowed-object-slot-overrides)
matched nine cases and 65 integers, with all 37 generated managed bodies invoked,
and retains its six independent refusals and separate inherited-fallback boundary.
Its original String.FormatHelper IL17 localloc frontier motivated this finite
storage rule. Complete formatting, callback closure and Span-to-string
dependencies remain open.

Prior [typed shallow-copy and nominal Array results](platform-bcl-integration-round4.md#34-general-typed-shallow-copy-and-nominal-array-upcasts),
[Sqrt and original-prime executions](platform-bcl-integration-round4.md#33-exact-scalar-square-root-and-original-prime-algorithms)
and [readonly RVA results](platform-bcl-integration-round4.md#32-readonly-rva-data-and-original-prime-table-execution)
retain their original evidence and coverage limits. The profile23/campaign014
partitioned inventory remains 1,078 eligible original/source-generated LINQ
MethodDefs plus six resource adapters. It is not a new Profile40 whole-source
generated result or thousand-method execution. Complete LINQ, remaining
BCL/language branches, full-stack and ecosystem research continue after this
bounded checkpoint.

At the user's request, old archives, campaigns and unused stages were deleted.
Recovery requires one verified standalone current research package containing
explicitly listed current sources, tools, physical inputs and evidence, with no
prior ZIP chain. Document publication alone does not update an older archive.
Historical hashes and conclusions retain their original meaning without a
promise that deliberately deleted raw artifacts remain recoverable. Formal
repositories retain concise decisions, contracts and task obligations.
All 75 product tasks remain planned_candidate with implementation_authorized=false.

## Retained research increments

The clean-environment continuation inherits the ninth checkpoint without
replaying its closed suites. It adds [automatic reference-to-implementation and
IL dependency closure](bcl-closure-round4.md), a [new public-C03 static
cross-module route](il-closure-validation-round4.md), [open C07 alias binders and
strong projection](npm-round4-validation.md), and [independent ESM generation
loading](toolchain-validation-round4.md). Each record separates discovery,
generated execution, inherited evidence and unresolved branches. The amended
Contracts assembly has 807 public types; C07/C10 wire 0.3 and C03 wire 0.2 remain
independent. Complete research acceptance remains open.

The next reviewed increment adds [managed-reference, Auto and Explicit
layout/storage](runtime-layout-round4.md), [actual closed generic BCL
dependencies](bcl-generic-closure-round4.md), and the real Zod input/output and
projection controls in [the maintained npm record](npm-round4-validation.md).
The layout evidence is a component fed by real PE metadata, the generic evidence
is independent metadata resolution/native execution, and the Zod evidence is
native package behavior plus typed projection/consumer validation. None is
relabeled as generated C# execution. Their actual shared-compiler integration is
recorded separately in the following increment.

The third reviewed clean-environment increment executes
[managed value copies, local references and cross-module layouts through actual
public C03](runtime-generated-values-round4.md), and repairs
[integer divide/remainder exceptions and effect declarations](numeric-validation-round4.md)
on that same core. Necessary original-BCL-body and ESM/Node-worker regressions
are rerun on its exact frozen recipe. The maintained npm record also adds real
React prerender/continuation and transport-lifetime observations, two preserved
provider failures, an isolated official-canary comparison and a separately
reviewed local adaptation of an open upstream PR. These React observations remain
native Node provider evidence; browser and generated-C# integration are separate
gates. Array/cache, wider managed references, Full Stack, remaining language/BCL
branches and complete research acceptance continue after publication.

The fourth reviewed increment examines [stateful streaming reads, writes and
async-enumerator continuation](full-stack-validation-round4.md) in the original
System.Text.Json provider. Independent controls distinguish retained application
effects, bytes committed to the stream, task completion, JSON validity and
resource ownership. A real provider failure completes a task with malformed JSON
when a resumed property predicate changes its decision; the original failure
remains explicit. Independent replay also corrects a fixture gate that did not
prove the provider had observed a pending disposal. The prior once-only getter
rule retains its verified synchronous Metadata scope. These are native Linux
observations with actual current-at-experiment C03 refusals, not new generated
serializer or browser acceptance. Array integration and the remaining research
continue separately.

The fifth reviewed increment brings [original empty-array BCL caches](bcl-array-cache-round4.md)
and [typed array storage, value-element locations and managed String identity](runtime-arrays-round4.md)
through the same public-C03/static-JavaScript route. Independent review repairs
dependency and entry admission, a legal export-name failure and lost closed entry
arguments. Public body/field content hashes are independently reconstructed;
affected value, numeric, original-BCL and module/worker publications pass on the
same frozen recipe. Existing BCL member credit is retained without counting the
two already-covered empty-array APIs again. The [Full Stack record](full-stack-validation-round4.md#12-fs-r4-e03-two-explicit-policies-for-an-already-started-property)
adds explicitly different reject-drift and first-selection snapshot policies,
including independently repaired scope/metadata admission. These remain native
adapters with a real current-C03 refusal and preserve the original provider failure.
[Actual SDK reference selection and the affected toolchain replay](toolchain-validation-round4.md#13-actual-reference-resolution-can-precede-the-requested-hint-path)
retain precise input identities. Managed class construction/dispatch, broader
reference lifetimes, alias-occurrence serialization and the remaining research
continue after this publication.

The sixth reviewed increment executes [managed class construction, closed field
storage and precise instance-call behavior](runtime-managed-objects-round4.md).
An independent reviewer joins [four actually called original Object/Tuple
members](bcl-managed-reference-round4.md) to their reference declarations,
implementation PE, MethodDefs and public C03 identities. They add four exact keys
and four rows to the cross-publication ledger, giving 528 keys / 523 rows. The
coordinator independently executes 179 object/call/constructor-failure records;
necessary array, value, numeric, BCL and [module/worker replays](toolchain-validation-round4.md#15-affected-replay-on-the-managed-object-core)
pass on the same frozen candidate. A preserved Boolean-to-Int32 stack-inference
failure informs the implementation. New independent malformed-input execution
remains open; its preparation is not credited as a passed review.

The [same increment's Full Stack work](full-stack-validation-round4.md#16-fs-r4-e04-one-operation-can-contain-two-occurrences-of-one-object)
executes repeated appearances of one object under different property paths and
defines an explicit per-occurrence selection policy. Independent native review
finds and repairs an active-ancestor admission gap while retaining the provider's
malformed-success observation, callback/disposal effects and partial bytes.
These remain native policy results. Interface dispatch, wider lifetimes,
nonempty npm mutators, generated async/transport and the complete remaining
capability register continue after publication.

The seventh reviewed increment executes [exact managed interface dispatch and
explicit implementation identity](runtime-managed-interfaces-round4.md). Two
independent failures distinguish a producer that merges lawful same-name bodies
across interface providers from a verifier that accepts swapped bodies for two
closed instantiations of one interface. Both original failures remain recorded.
Independent execution of the repaired candidate passes 244 fixed-PE records per
native/ordinary/compact lane: 240 reviewer-authored legal records plus four reused
original ITuple records, including direct, inherited and nested generic explicit-owner contexts;
the exact malformed binding is now refused. An owner-authored shared-body
positive remains separate. General class virtual calls, variance, default
interface methods and constrained value receivers retain their own gates.

[Original Tuple interface calls](bcl-managed-reference-round4.md#8-phase-two-original-ituple-dispatch-and-member-accounting)
join one private explicit Length body to one already-selected declaration row.
The cross-publication union becomes 529 method keys / 524 rows; the abstract slot,
authored alternate class and repeated candidate execution add no extra credit.
[R4-N08's actual nonempty Zustand mutator](npm-round4-validation.md)
adds public TS6/C07 extraction, independent consumption, strong C# compile
consumers and native callback-order review. Optional read/write and overload-local
generic rules are explicit. This increment has no generated-C# foreign package
execution, and a valid TS overload pair that cannot yet project unambiguously
to C# is conservatively refused.

The [toolchain record](toolchain-validation-round4.md#17-calling-a-survivor-after-actual-peer-worker-termination)
also adds an independently executed lifecycle control: after one actual Worker
exits and termination completes, its peer continues calling the original
generated g1 package and retains its own static state. This is separate from the
older explicit Runtime-invalidation sequence. The earlier twenty-one independent
managed-object admission preparations remain unexecuted. Exact generic member
ownership, wider reference/CFG/ABI behavior, generated async/transport and the
remaining capability register continue after this publication.

The eighth reviewed increment executes the previously prepared
[cross-module generic member-owner cases](runtime-generic-owners-round4.md).
The inherited base-method route already passes, while the derived method and
field routes expose actual producer exceptions: inherited members from different
modules can reuse the same metadata token. Exact lookup now uses the member's
declaring generic definition, declared-only candidates and its module/token pair.
The public logical keys, Contracts, verifier, runtime and emitter recipe do not
change. Independent fixed-PE execution passes all nine original inputs after
repair, with correct declaring owners and closed Int32 arguments.

The affected fixed-PE replay passes 611 existing interface, class, value, generic
BCL-array/cache and Tuple records per lane. Eighteen existing publications retain
all 152 compared canonical, proof, manifest, runtime and generated-module artifacts
byte-for-byte. Ten separately replayed source inputs are freshly emitted PEs and
retain their own physical revisions. No BCL member credit is added; the historical
union remains 529 keys / 524 rows. A later transient-workspace reset removed the
local prototype and raw outputs; this record preserves the completed observations.
Reconstructing a compiler requires new identities and verification. Generic
null-this, wider reference/CFG/ABI, actual typed foreign calls, generated
async/transport and the remaining register continue after this publication.

The ninth reviewed increment [rebuilds the finite public-C03 compiler and executes
generic null receivers](runtime-rebuild-generic-null-round4.md). The unchanged
sixteen declaration units again compile to 807 public types, with a new DLL
identity. The new Producer, independent Verifier and static Babel consumer earn
their own current evidence: 33 fixed-PE records per native/ordinary/compact lane,
with 202 actual managed-body calls per generated format. The historical 611-record
replay does not transfer to this reconstructed implementation.

The record preserves a real parent/child-effect defect and its independent
rejection, eight new schema/semantic controls, the exact call/callvirt PE pair,
ordered values/exceptions/traces, and separate author execution of nine original
inputs through actual Roslyn Emit. A consumer-only recipe correction binds eleven
installed Babel packages and 165 files; the same 33 records pass again while all
five C03 and five proof artifacts remain byte-identical. A separate typeof(T)
probe has 24 native observations and two actual ldtoken profile refusals, with no
generated result. Original Zustand's five-step native baseline also remains
separate from ongoing typed binding/callback integration. The older twenty-one
independent object controls and broader generated capabilities remain open.

The tenth reviewed increment connects [typed original-package subscriptions to
actual generated C# callbacks](runtime-native-subscription-round4.md). Fresh TS6
Checker facts project into compiled nominal C# bindings, real IL becomes public
C03, and verified static JS calls original Zustand subscribe and returned off.
An author five-step route executes fourteen managed bodies per format. Five
independently authored schedules then pass 28 ordered steps, ten callbacks and
23 actual managed-body calls in each ordinary/compact format, including separate
releases, the same delegate subscribed twice, view reference identity and Int32
wrapping. Host observations remain separately counted.

Twelve hash-refreshed semantic controls expose a real false admission: a bodyless
helper can be assigned to the wrong static owner. Exact actual-PE declaring-type
validation repairs it; the same twelve inputs are now refused, with no target
execution. The positive schedules and all 33 older fixed-PE records pass again
on the final Verifier, preserving 202 body calls per generated regression format.
Full source definitions, intermediate failures, proof/recipe identities and
review attribution remain explicit. No general closure, state-property, throwing
callback, async/browser/worker or full-package acceptance follows. The older
twenty-one object controls remain unexecuted, BCL credit is unchanged, and
generated exception/lifetime, generic/reference and Full Stack work continues.

The eleventh reviewed increment executes [managed callback arithmetic faults
through that same frozen native boundary](runtime-native-callback-faults-round4.md).
Four new schedules pass 36 top-level records and 37 elementary actions per static
format, with 25 managed roots plus nine callback bodies, five actual managed
errors, six original subscribe/off calls each, and balanced foreign-segment
cleanup. A same-PE CLR reference supplies arithmetic effects and complete error
descriptors; original npm references separately supply dispatch/release behavior.
Repeated failure, recovery without re-registration, sibling survival and an
actual generated release inside host finally all pass. Eight observable update
group endpoints are distinguished from nine callback executions. Host catch-to-
catch identity does not establish internal error-creation identity or managed EH.
The compiler/provider/contract bytes and recipe are unchanged; broader native
failures, managed EH, generic/reference and Full Stack work continue.

The twelfth reviewed increment distinguishes [callback-conversion failures from
original-provider failures](runtime-native-input-failures-round4.md) on that same
accepted publication. Each format executes seventeen new steps: ten roots and
two callback bodies, with four callback-entry attempts. Current-null and then
previous-null conversion failures occur before a managed callback body; Zustand
has already committed the replacement state. A revoked Proxy instead fails in
the original merge before assignment or callback entry. Recovery, original off
and post-release silence pass in both cases. Native raw-carrier observations,
the single same-PE CLR body reference and actual generated execution retain
separate meanings. No compiler stage, fixture compilation or old suite is
repeated. True managed EH and the remaining register continue on a separate core.

The thirteenth reviewed increment connects [real managed exception search and
cleanup to public C03](runtime-managed-eh-round4.md). Two fixed PE fixtures supply
26 new inputs: eighteen synchronous EH/initializer paths and eight unsigned
comparisons. Both static formats pass, with final proofs after three preserved
false-admission repairs and a CoreLib loading correction. All 27 hash-refreshed
malformed inputs are refused, and 86 existing records per format pass the affected
replay. Exact dynamic activations, filter barriers, replacement exceptions and
pending transfers are observed; async/fault handlers, broader exception APIs and
managed-origin native round trips remain separate work.

The fourteenth reviewed increment connects [managed/native exception round trips
and initializer cleanup](runtime-managed-native-eh-round4.md). Two initializer
inputs first pass the frozen core; four new managed/native inputs pass a separate
core in both static formats. Actual callback cleanup precedes outer managed
search, the original managed exception retains its identity, and finite native
Error/TypeError imports use an exact System.Exception descriptor with a private
native cause. The real C07 selection and bodyless helper declarations are
independently admitted. One hash-refreshed carrier-type false admission is
preserved and repaired. Nine affected publications pass 114 records per format,
including explicit new binding compatibility for the unchanged old user PE.
This remains a Linux Node profile; associated-wrapper
re-export, failing release and browser-host behavior retain separate gates.

The fifteenth reviewed increment exercises [associated native errors through
nested generated callbacks](runtime-associated-native-errors-round4.md) on the
same frozen core. Four new definitions pass both formats: callback rethrow and
same-wrapper reimport, outer rethrow restoring the original host Error, callback
swallow, and replacement with a distinct managed arithmetic exception. One new
fixed PE, one independent proof and the unchanged native dependency closure lead
to eight fresh target processes. Each format executes 65 managed bodies and
preserves exact state, cleanup and reference relations. The narrow Divide CLR
reference and original-package probes remain separate from generated execution.
Independent raw-result review passes 1,612 assertions across 495 assets. A
pre-consumer pin-reader failure is retained with zero target calls; no target or
backend repair is needed. Failing returned callables, broader generic/reference
lifetimes and generated Full Stack transport continue as separate work.

The sixteenth reviewed increment records [closed generic lifetime inputs and
actual import boundaries](runtime-generic-lifetime-round4.md). Five ordered roots
on one fixed PE pass the complete pure-managed CLR reference, preserving two
closed static owners, original Tuple aliases, partial construction and filter
before finally. The frozen Producer refuses Tuple's declared interfaces; a
successor preserves their real metadata and finite class/new() requirements,
then repairs the actual distinct-reference equality refusal. Its second import
produces nineteen public C03 bodies. Independent passive reviews check the raw
PE, CLR and formal evidence. The successor Verifier remains unfinished after a
draft compilation failure and execution-service screening interruption: no new
admission, proof or generated target exists. The 122/40 planned body counts remain
expectations, and no BCL credit is added. Returned-native-callable source admission
and the remaining connected research continue separately.

The seventeenth reviewed increment records [returned native cleanup failure,
source provenance and retry](runtime-returned-native-failures-round4.md). Two new
explicitly authored TypeScript inputs pass both static formats in four fresh
processes: native failure reaches the managed filter before inner cleanup,
retains two subscription roots, and a successful same-handle retry releases
once. Actual checked Emit, physical bodyless headers, independent C03 admission
and returned-source bytes are joined. A narrow source-origin successor retains
the preceding runtime bytes; four existing Zustand definitions also pass eight
fresh affected targets on it. Their complete fields, identities and events are
compared under two exact structured callback-key changes. Reader-origin failures
and first-read default-slot materialization remain explicit. Neither the six
current-core definitions nor the audit counts add a BCL member or accept broader
host, generic, async or Full Stack behavior.

The eighteenth reviewed increment records [retained-reader cancellation and
retry through native C10 and real HTTP](full-stack-retained-http-read-round4.md).
One controlled-stream reconstruction precedes one new C10/HTTP composition on
the same fixed client PE. Cancellation is gated by actual pending read, move
and root tasks after the converter and first setter have affected a partial
DTO. The same converter/options/type-info scope then supplies a complete retry.
Original HttpClient, STJ and exact public interfaces preserve token, exception
identity and enumerator-before-response cleanup. Physical PE inspection finds
four actual awaiter sites; the tested cleanup itself completes synchronously.
Independent source/PE/result review preserves the reader failure and exact
native-only scope. General async, generated C10/codec/reader/Fetch and pending
cleanup remain open; ordinary buffered client policy and BCL credit are unchanged.

The nineteenth reviewed increment adds [native suspended C10 cleanup and
exception replacement](full-stack-pending-cleanup-round4.md). Three fresh
definitions make both existing cleanup awaits observe authored pending
ValueTasks, retain the original cancellation, then select successful cleanup,
an inner IOException or a later outer IOException. Every same-scope retry
succeeds. The original HTTP owners still dispose synchronously. Separately,
[finite authored-source admission controls](runtime-returned-native-failures-round4.md#12-subsequent-finite-authored-source-admission-controls)
accept one legal relocation, reject five semantic associations in both
Producer and independent Verifier, and reject one changed receipt-recursive
compiler leaf before publication. Complete sources, identities, first failures
and independent reviews remain explicit. These native and admission results
add no generated async, runtime, BCL-member or product acceptance.

The twentieth reviewed increment restores [physical switch/EH admission and
static execution](switch-eh-recovery-round4.md) on a shared successor core.
One fixed PE supplies eight new input rows to the ordinary CLR reference and
both actual generated formats. Duplicate ordinal targets and the physical
default-next instruction are preserved; selector evaluation, complete fields,
non-null error identity and filter-before-finally behavior agree. Independent
controls expose two real initial false admissions, retain their proofs and
subsequently reject the same bytes after a finite selector-provenance repair.
Six further malformed inputs reach their specific semantic refusals. The
runtime and public Contracts remain unchanged. This is current shared-core
recovery evidence, with explicit empty-entry/residual and selector-shape limits;
it does not add historical switch/BCL credit or accept the remaining C10
field-to-local provenance, async continuation and generated transport work.

The twenty-first reviewed increment restores [saved field state and writable
value receivers](switch-state-flow-round4.md) in the shared research path.
Six new fixed-PE rows pass the ordinary CLR reference and both generated
formats: a Struct saves an Int32 field before try entry, overwrites that field,
then switches on the saved local; two calls use the same writable local storage.
The finite Sequential Int32 layout uses actual byte copies and typed Locations.
The unchanged eight earlier switch rows also pass a separately recorded legal
current-core replay; they add no new definitions or CLR-reference executions.
Independent reviews distinguish source gates, actual build/admission and full
target observations. The new input has four copy-required Loads and four Stores,
with no CopyExpression or by-value Struct argument/return execution. Four
proposed malformed controls remain stopped with zero candidates or control
Verifier calls. Wider value layouts, the separately paused generic-constructor
work, C10 async/transport and product acceptance remain incomplete; BCL credit,
public Contracts, planned task states and the dependency graph are unchanged.

The twenty-second reviewed increment executes [ordinary by-value Struct
arguments, returns and detached-local mutation](value-copy-boundaries-round4.md)
on the unchanged eighth shared core. Six new definitions pass one same-PE CLR
reference and both static generated formats. Every format records six roots,
twelve managed-body entries, 48 typed own-field reads and 102 successful checks,
with zero EH events. Complete original, returned and detached fields agree;
the return-only XOR is insufficient evidence. Actual C03 contains fourteen
copy-required loads, fourteen stores and two CopyExpressions. Independent raw
reviews retain the original two-physical-local qualification stop and compare
complete before/after-action/after-read snapshots, exact loaded bytes and package
closure. No core change, rebuild, old-suite rerun or BCL credit occurs. Private
copy/allocation counts and performance remain unmeasured, and wider values,
async/C10 transport, the stopped malformed ideas and product acceptance retain
their separate boundaries.

The twenty-third reviewed increment executes the [original C10 Dispose
component](c10-dispose-component-round4.md) on the unchanged retained PE. Five
new controlled-source definitions cover inline success, pending success,
already-faulted completion, pending fault and direct source throw. The same
original constructor, DisposeAsync and CanRead getter pass one CLR reference,
actual public-C03 admission and both generated formats on the ninth private
core. Each format passes 902 definition comparisons, 902 CLR comparisons and
60 runtime invariants, with 72 original body entries, 95 exact helper entries
and 140 typed field reads. Pending state is copied only after the shared Task
is stored; the original catch preserves sentinel identity and the second
Dispose succeeds before the first pending operation is released. The first
Producer succeeds, two real Verifier failures are retained and corrected,
then the third Verifier accepts. Consumer and both targets each pass first
time. Independent raw review binds actual fieldwise values, MethodImpl dispatch,
original exception regions, complete observations, publication and loaded bytes.
The 48,302,603-byte canonical also exposes repeated identity framing: 98.245668%
of its bytes are framed identity strings. This is a serialization finding,
not a performance or heap measurement. ReadAsync, source-backed ValueTask,
general cancellation/context/scheduling and full CoreLib compilation remain
open. Public Contracts, 529/524 BCL credit, task states and the graph are unchanged.

| Area | New actual evidence and decisions |
| --- | --- |
| Language and runtime | [Generated raw-NaN repair, cleanup, TypedReference, arrays/constrained calls, pinned clearing, field/expression timing, dynamic invocation, live byte views, primitive/default-value hashes and public C03 constraint admission](language-validation-round3.md); checkpoint eight's combined core passes 8,547 request executions per output across 63 publications. The later [physical-size, finite-discovery and on-demand generic-layout increment](language-validation-round3.md#30-physical-size-finite-discovery-and-on-demand-closed-layouts) has separate real-C# regressions, native layout probes and a new source publication. Earlier publications retain their own core. The 181 generated-associated history rows and 23 supplement associations remain distinct from full-feature acceptance |
| BCL algorithms | [Decimal/BigInteger, portable collation, CompareInfo, UTF-8/ASCII stateful spans, Regex, List, original TimeSpan, Dictionary, Queue/Stack and HashSet source closures](bcl-validation-round3.md); 460 exact called keys join 455 selected declaration rows. E16/E17 execute 434/412 requests including selected original Runtime tests. E18 adds an independently replayed 158-request original-HashSet profile with no new member-row credit. [Per-signature algorithms and body/data/admission boundaries](bcl-implementation-round3.md) remain explicit |
| TypeScript and React | [Public C07 production/independent consumption, independently installed native binding packages, closed native factories, callable intersections, exact optional writes, safe React Compiler regions and real streaming/hydration/lifecycle controls](npm-round3-validation.md) |
| Stateful JSON | [E03: four actual PEs; E04: mutable metadata and value entries; E05: real public C10 records; E06: configured instance receivers; E07: effective-contract factory records and one compiled exception/cache owner](full-stack-validation-round3.md), with fresh composed E04–E07 native and Node/Chromium execution, exact PE/service identity, live carrier fields, required all-module layouts, complete provider closure and separately tested admission controls |
| Local toolchain | [Real MSBuild stages, local NuGet/npm installed consumers, original C# breakpoints, package-qualified Vite maps, caching and atomic publication/recovery](toolchain-validation-round3.md), retaining the unassisted warm-attach failure and tested reload route; [pinned debugger sources](toolchain-debug-sources.md) support a separately reviewed recovery without reload |
| Independent review | [Maintained checkpoint reviews](review-round3.md) and the [sixty-row Kotlin evidence join](kotlin-parity.md); both retain unresolved research and actual comparison domains |

The original round-two failures and bounds remain in their historical ledgers.
Their repaired branches are recorded in the new ledgers with exact execution
routes. Remaining language, canonical-IR, BCL, host, module and tooling work stays
open; a new test count cannot close an entire inventory by association.

## Round-two implementation-level increments

| Area | Concrete design and actual evidence |
| --- | --- |
| Shared public declarations | [Compiled contract index](public-contracts.md), [core](public-contracts-core.md), [backend](public-contracts-backend.md), [ecosystem](public-contracts-ecosystem.md) |
| Actual C# compilation | [Implementation](language-implementation.md), [attributable language/diagnostic corpus](language-validation-round2.md) |
| Compatible standard library | [Exact member index](bcl-members.md), [source algorithms and representations](bcl-implementation.md), [bounded generated/model evidence](bcl-validation.md) |
| TS/npm/Props and exports | [Implementation](interop-implementation.md), [independent import/export/runtime evidence](npm-round2-validation.md) |
| Code First and JSON | [Materialization/reader/async implementation](full-stack-implementation.md), [generated and algorithm evidence](full-stack-validation-round2.md) |
| Original-source debugging | [Actual C# maps and Node Inspector](toolchain-validation-round2.md) |

These records specify the selected mechanisms and their actual finite evidence.
Unimplemented product branches retain explicit owners, source algorithms and
acceptance tests. A bounded source port or semantic model does not mark an entire
capability family implemented. [Round-two review](review-round2.md) records the
independent corrections and the research/product boundary.

## Start with the target and architecture

| Document | What it decides |
| --- | --- |
| [Architecture](architecture.md) | Complete pipeline, module boundaries, selected routes and alternatives |
| [Contract index](contracts.md) | JS-C01–JS-C15 ownership, shared types, diagnostics and version linkage |
| [C# JavaScript Target Profile](csharp-target-profile.md) | Language/runtime/host baseline, BCL inventory and separate coverage axes |
| [Independent C# feature inventory](language-coverage.md) | Stable language history plus base-spec/current-runtime supplements and implementation/acceptance mapping |
| [Kotlin/JS parity matrix](kotlin-parity.md) | Real released language/stdlib/interop/ecosystem support, limits and corresponding C# route |

A row's source link, local evidence and proposed implementation are different
claims. Kotlin's internal/export restrictions never become an unexamined upper
limit on C# support. Features are not rejected because implementation is difficult.

## Implementation contracts

| Area | Detailed contract |
| --- | --- |
| Roslyn frontend and synthesis | [compiler-frontend.md](compiler-frontend.md) |
| Typed IR, regions, identities and passes | [compiler-ir.md](compiler-ir.md) |
| JS/declaration AST, modules, linker, DCE and cache | [compiler-backend.md](compiler-backend.md) |
| Runtime, values/refs, numeric, async, EH, reflection and BCL | [runtime-semantics.md](runtime-semantics.md) |
| Native JS, TypeScript bindings, exports and host profiles | [interop-bindings.md](interop-bindings.md) |
| Single React Props API | [react-props.md](react-props.md) |
| Code First and source-shared business logic | [full-stack.md](full-stack.md) |
| MSBuild, local development, Vite, maps and debugging | [toolchain.md](toolchain.md) |
| Differential/integration/performance gates | [validation-strategy.md](validation-strategy.md) |
| Independent packages, compatibility and source reuse | [packages-compatibility.md](packages-compatibility.md) |

The canonical component call is:

```csharp
var view = React.Element(Card, new()
{
    Title = "Summary",
    Disabled = false,
    OnChange = new(value => Save(value)),
    Children = ["Total", 42.0]
});
```

Card is a predeclared `Component<CardProps>`; CardProps supplies required/init and
exact optional-write metadata. The complete declarations, generic example,
Children, key/ref, composition, callback and representation rules are exclusively
in JS-C08. These inference/callback shapes were actually compiled; a raw method
group plus new() and a Lambda assigned directly through JsOptional failed and
were not retained as competing API examples.

## Typed identity and the affected original component

[identity-tree-round4.md](identity-tree-round4.md) records the typed canonical
identity tree, complete positive definitions and exact component request,
independent original-input admission and both generated formats. It preserves
all original behavior/physical scope while reducing actual canonical bytes from
48,302,603 to 2,338,627. Public record shapes, full-identity checking and the
existing product-authority boundary remain unchanged. This is representation
and affected-disposal evidence; original ReadAsync retains its separate gates.

## Original buffered ReadAsync component

[c10-readasync-component-round4.md](c10-readasync-component-round4.md) carries the
fixed original PE through the Memory ReadAsync entry, generic typed tasks,
physical control-flow loops and shared Byte windows. Fourteen original inputs
pass 14,494 definition and 14,494 CLR comparisons in each generated format;
the necessary five-row Dispose regression also passes. The first real Verifier
refusal, immutable correction, complete inputs and independent evidence remain
recorded. Framework members are exact runtime contracts; their official bodies,
source-backed ValueTask, broader arrays/Span/HTTP and performance retain gates.

## Original official Math managed body and next BCL batch

[math-min-managed-body-round4.md](math-min-managed-body-round4.md) records the
actual original CoreLib `Math.Min(Int32, Int32)` body through Producer,
independent Verifier, Consumer and ordinary/compact JavaScript. Nine new CLR
rows pass 171 comparisons; each generated leaf format passes 63 definition + 63
CLR comparisons and 96 invariants, with 9 body/0 helper entries. Each affected
Read format passes fourteen rows totaling 14,494 comparisons per authority,
274 invariants and 334 body/738 helper entries. Complete source/build/admission,
publication/loader and behavior evidence is independently joined; all actual
experimental stages passed first time. Reader corrections remain separate.

The exact official source, physical selector, eight IL bytes/seven instructions,
whole-call versus helper effects, complete definitions and twelve actual argv
arrays are included. The required next direction is automatic batches of at
least 1,000 real MethodDefs, sharing general mechanism fixes and evidence. The
driver records each root and continues the remaining queue after an individual
failure. A 2,048-method first manifest is author-prepared, including 1,895 IL bodies, with
zero actual batch attempts; the absent historical raw graph is not reconstructed
from its 30,762/380,720 documented totals. Public C03/Contracts, product authority
and the maintained historical 529/524 BCL union remain unchanged.

## Mature source maps and actual experiments

| Domain | Immutable source investigation | Bounded local results |
| --- | --- | --- |
| C#/.NET, Roslyn, Runtime/AOT/ILLink, EF Core, Razor and portable algorithms | [dotnet-sources.md](dotnet-sources.md) | [semantic-validation.md](semantic-validation.md) |
| Kotlin compiler/stdlib/KLIB/cache/exports and JS printer | [kotlin-sources.md](kotlin-sources.md) | [kotlin-validation.md](kotlin-validation.md) |
| TypeScript, Kotlin Wrappers/Karakum, React and real npm | [typescript-sources.md](typescript-sources.md) | [npm-validation.md](npm-validation.md) |
| Serializer, ASP.NET, Native AOT, client generators and Vite | [full-stack-sources.md](full-stack-sources.md) | [full-stack-validation.md](full-stack-validation.md) |

Pins were independently checked against actual release/package metadata and source.
The records retain source/binary provenance discrepancies, experimental feature
markers and moving-documentation contradictions. They do not claim full upstream
test-suite execution. Raw clones, prototypes, generated bindings, binaries and logs
are deliberately excluded from this repository.

## Review, Plan and authority

[review-round3.md](review-round3.md) records current independent review scope,
concrete findings and fixes, evidence limits and delivery gates;
[review-round2.md](review-round2.md) and [review.md](review.md) preserve earlier reviews. The corresponding independent Plan
lives under [IzuSharp/Plan/docs/korda-react](https://github.com/IzuSharp/Plan/tree/task/Korda-React-01/docs/korda-react).
Its graph and packets pin one exact reviewed Design commit and distinguish
start dependencies from real acceptance dependencies.

All implementation tasks remain planned candidates without execution authority.
Document CI validates document/graph integrity only; ordinary Design Markdown
selects zero checks under the existing router. No product implementation,
historical acceptance replay or artifact upload is part of this direction.


## Automatic BCL mechanism batches

[bcl-batch-compile-round4.md](bcl-batch-compile-round4.md) records the next actual
round after the Math publication above. A shared provider policy, durable batch
pipeline and general discovery coordinator process all 10,589 eligible physical
MethodDefs in five batches of 2,048 or 2,397. There are 8,711 actual import
entries and 1,878 explicit missing-root-context results. Producer imports 97
original root bodies; Verifier admits 43 and Consumer publishes all 43. Every
root keeps its real result. The original first 2,048 are excluded from subsequent
queues, and all fifteen actual workers pass once without replay or recovery.

Shared first-failure sets now contain 2,572 value declaration ctor/cctor roots,
2,531 scalar/enum/primitive-owner roots, 1,592 String/ldstr roots and 1,878 roots
missing actual generic contexts. Each set is a real mechanism research cohort,
not a prediction that removing one guard makes every method correct. Ordinary
members do not gain permission through additional name/token allowlists.

Full independent raw, physical/typed projection, static publication and final
join reviews cover the complete queue. New publications contain 39 managed-body
instances and five explicit bodyless gc.suppress-finalize helper declarations;
the latter add no original-body or GC behavioral credit. Uniform qualification
of all 43 roots identifies two applicable default-struct getters, both in the
first batch, and no additional matching getter among the new 31.

Those two methods pass one common typed CLR/JavaScript adapter. Each generated
format records two original-body entries, zero helper entries and four complete
field reads; 78 definition and 78 CLR comparisons plus 26 runtime checks pass.
Native has the same 78 comparisons plus two delegate-identity checks. Full
observations, source/build/runtime gates, original failures, exact cases and
22 actual process argument arrays are preserved. Official-test source is linked
without claiming an executed official test. Initialization, virtual receivers,
VM memory/lifetime and platform obligations remain explicit.

The next work continues with shared thousand-root mechanisms and affected batch
validation. Downstream-only changed-stage evidence reuse remains an explicit
unimplemented adapter, not a claimed cache capability. Public C03/Contracts,
75 planned candidates without product authority, graph 74/438/506/20 and the
maintained historical mixed BCL union 529/524 remain unchanged.
