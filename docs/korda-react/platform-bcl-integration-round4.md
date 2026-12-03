# Platform BCL integration into the canonical compiler

Status: **first complete component accepted through the retained canonical
compiler; ordinary delegates and the first unchanged LINQ closure also accepted;
whole-component scale integration in progress**, following acceptance of the
[platform BCL feasibility decision](platform-bcl-feasibility-round4.md).
Scope remains Linux x64 research, experiments, design and implementation planning.
The product repository is read-only. No product implementation, merge, deployment
or release is authorized by this study.

## 1. Accepted architecture and immediate gate

The selected architecture is official shared managed BCL algorithms, JavaScript
platform implementations, a common managed semantic runtime, and one static
IL/canonical-IR compilation system. The previous feasibility campaign is closed;
this is the separately requested integration phase, not another route-selection
study.

Continue the retained Producer, independent Verifier, C03 Consumer and runtime.
The successful standalone feasibility probe supplies mechanisms and test inputs;
it must not become a second production compiler. Earlier tests retain their
original scope. Only affected integrated mechanisms receive new execution credit.

The first complete component boundary is official `Stack<T>` and its nested
Enumerator, including constructors, public and explicit interface members, and
reachable EnumerableHelpers. Its full 33-method family inventory is distinct
from the earlier 24-method compiled slice and from the complete System.Collections
assembly. Do not call a subset of those members complete component acceptance.

After this gate, expand the same mechanism to LINQ and larger collection
components. Thousand-method source reuse requires actual distinct-method import
and generation counts; thousands of input cases cannot substitute for those
counts. Runtime execution and branch evidence remain separately reported.

## 2. Reused implementation and required joins

The retained source includes the original canonical importer, typed IR records,
independent physical/signature/CFG/EH verifier, JavaScript consumer and shared
runtime. The initial integration uses public C03 schema 0.2; the current
Profile36 amendment in section 32 explicitly advances it to 0.3. No private
opcode program is passed to a JavaScript interpreter. A new research transport profile describes component
providers without defining a second semantic IR.

Existing runtime mechanisms include owner-aware descriptors, closed generic
identity, value-field copying with shared reference fields, managed locations,
closed static state, initializer handling and EH/dispatch infrastructure.
Restore documented array/string behavior into this runtime where the old
temporary implementation is no longer present; use the existing contracts and
affected regression definitions rather than repeating the architecture research.

The integration must join provider selection, arrays, value construction/boxing,
generic copies and interface dispatch through the same compiler and runtime.
Missing semantics are explicit failures; provider membership alone never grants
behavioral acceptance.

## 3. Logical identity and physical provenance

A component request pins every input PE, runtime source, host contract and host
adapter. Type-family rules identify a logical declaration and a physical source
implementation by exact PE hash, MVID and TypeDef token. Nested types and reached
members are matched automatically using complete signatures and generic shape.
Ordinary method names or tokens are not compiler permission lists.

Keep SDK managed identity separate from actual body provenance. A logical module
may contain definitions supplied by multiple physical inputs. Binary origins
must retain the actual source PE and MethodDef/IL position. The verifier must
reconstruct the type-family mapping and each relevant signature independently;
it must not accept the producer's mapping ledger as its proof.

Private implementation layout and helpers need not match the SDK's private
layout. They still require exact physical provenance and independently checked
storage/IR declarations. Public and explicit interface obligations retain the
logical contract. The importer normalizes types consistently across ordinary
consumer signatures, source bodies, locals, calls and stack merges.

## 4. Common generic copy and host boundaries

For an open generic parameter, `CopyRequired` means that the runtime must apply
the copy policy for the actual closed descriptor. Reference and primitive copies
retain their normal identity/value, while structures copy value fields and keep
reference fields shared. Known structures must not bypass copying. This extends
the admitted profile of existing Load/Store/Copy nodes without adding new IR.

The semantic runtime must not import Node modules or read Node process state.
An explicitly injected, separately pinned host adapter owns environment checks
and foreign-error branding. The Node adapter preserves the existing non-reentrant
brand/prototype checks, Proxy rejection and exception wrapping/restoration rules.
Only Node is actually implemented and exercised in this phase. Host-independent
core design does not establish browser or React Native support; mobile research
is outside this round.

## 5. Acceptance and evidence rules

1. Compile an ordinary SDK-reference consumer and a separate ordinary library;
   neither requires special JS attributes or references to an experimental BCL
   namespace. Compile official source with recorded mechanical adaptations.
2. Automatically enumerate the complete component's physical methods and
   distinguish algorithms, interface declarations and platform contracts.
3. Import actual bodies through the retained Producer; admit public C03 through
   the independent Verifier; generate static JS through the retained Consumer.
4. Compare CLR and JS complete observations, including mutable value/reference
   aliasing, all explicit interfaces, enumerator boxing/mutation, construction
   from enumerable inputs, disposal/EH, copying and negative cases.
5. Reuse applicable pinned official tests with exact adaptation provenance.
   Tests whose fixture dependencies are not integrated, and resource/host tests
   not executed, remain explicitly unexecuted.
6. Record all component members, imported/generated/executed physical MethodDefs,
   generic contexts, runtime boundaries and failures separately. Execute negative
   verifier controls for identity, provider, type, body and dependency corruption.
7. Test affected established mechanisms on the actual integrated revision. A
   source rebuild, CLR-only run or independent probe is not canonical execution.

## 6. Accepted Stack component checkpoint

The complete selected component now passes the retained Producer, independent
Verifier, public-C03-only Consumer and shared Runtime. This is new canonical
integration evidence, separate from the earlier standalone feasibility probe.
The ordinary fixture references SDK System.Runtime/System.Collections and a
separate ordinary C# library. It has no source-provider reference or JS-specific
attributes. One type-family rule redirects the SDK Stack contract to the physical
source provider; private helpers retain source identities.

The source is pinned dotnet/runtime
[`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`](https://github.com/dotnet/runtime/tree/deae2e32bf0e018e09d64597b7c59b62b73bb3ce).
The Stack and EnumerableHelpers algorithms are unchanged. Recorded adaptations
isolate the namespace, restore namespace imports, remove a debugger-proxy
attribute and supply seven resource strings. The existing adapted source files
were reused byte-for-byte. No Stack algorithm is implemented in JavaScript.

| Measurement | Actual result |
| --- | ---: |
| Original source-provider MethodDefs | 36 |
| Complete Stack/Enumerator family, including nonpublic members | 33 |
| Selected source closure, including two EnumerableHelpers methods | 35 |
| Whole publication independently verified/generated managed bodies | 97 |
| Whole publication managed MethodDefs actually invoked | 84 |
| Selected source MethodDefs actually invoked | 35/35 |
| Selected source closed contexts actually invoked | 75 |
| Whole publication closed contexts actually invoked | 126 |
| Ordinary SDK-reference root definitions | 25 |
| Complete CLR/JS observations per JS output variant | 113/113 equal |
| Output variants | ordinary and compact |
| Differences, missing selected methods, leaked execution/EH state | 0 |

The 97 bodies comprise 33 Stack/Enumerator, two source helpers, ten ordinary
library, 51 fixture and one actual CoreLib Dispose body. There are also 49
bodyless declarations, including 39 exact platform declarations spanning 28
runtime roles; declarations do not count as compiled bodies. Five logical modules
retain four actual contributing PEs. The provider ledger has 248 checked bindings.
The unused input helper Reset is outside the selected closure.

Each variant executes the same 113 cases in a fresh Runtime, in the CLR oracle's
order. Both variants total 226 root calls, not twice as many distinct methods.
Observations include complete returned arrays, exact managed exception type and
ParamName, value-copy/reference-sharing effects, generic static state, UTF-16,
explicit interfaces, boxed mutable enumeration, collection construction,
resizing, disposal and finally behavior. Execution counters measure real calls,
not merely emitted declarations. Twelve explicitly adapted official test
definitions are included; the entire inherited official suite was not run.

### Independent checks and corrected counterexamples

The verifier reconstructs physical bodies, provider mappings, signatures,
ordered IL effects, typed stacks, control flow and EH separately from the
Producer. A separate owner reviewed and authored the execution harness. Eight
primary-owner semantic mutations were all rejected after recomputing content
and dependency hashes: source substitution, missing generic copy, missing
unsigned extension, changed UTF-16 data, changed array element type, missing
branch-stack spill, missing finally Dispose and a substituted platform symbol.
These are semantic rejections, not stale-hash checks. Test and verifier ownership
overlap elsewhere is retained; this is not a claim of organizational independence.

A direct current-Runtime CLR/JS differential additionally passes 3,441 numeric
cases. It exposed and corrected both Int32 and Int64 minimum-value remainder by
minus one, which must throw OverflowException. This direct mechanism evidence is
not extra canonical-method coverage. Sixty-two isolated runtime controls and
39 actual platform-signature matches with four negative signature controls are
also supporting checks, not additional BCL methods.

### Exact evidence and reproduction boundary

The research directory is
`/workspace/scratch/c0ef5eaa77c9/research/platform-bcl-integration`.
All accepted executions ran through `checks/offline/no-network`, which denies
network socket operations for the process and its children. The selected SDK is
11.0.100 / runtime 11.0.0 / C# 15; the actual JS host is Node 24.22.3, Linux x64.
The producer request pins 184 PEs, including 181 SDK inputs. The C03 schema is
still 0.2; the component bundle/proof transport is revision 14.

| Artifact | SHA-256 |
| --- | --- |
| Request `tests/out/requests/component-request-009.json` | `8ce39be41f827b57fc646c1d3ad87f077942e63da059e908e851205c699b7d22` |
| Producer and independently admitted canonical bytes | `a787b25ef0e3b2128691f6b4e80d7bfa3de090737b2007e53af484151b9b8713` |
| Proof `checks/admission-006/proof.json` | `fc43e6e648928f1ace6a14a87d2a07f5098c85055f1107b67509561c62bf2dcf` |
| Static publication `checks/publication-001/manifest.json` | `95375cd271d1586d724c4953d78b0d8a5afc4f03f61fa885777db6da0021af4a` |
| Shared Runtime used by accepted publication | `87b8907f5819844f7db1e9fff600bd28d32033a2f1d1ec2b2ee71bc3d182e5c2` |
| JS differential `tests/out/js-001/summary.json` | `fc406494c5e5f0862536d7a747b482dd7fcad58ea057eefd713284c483796805` |
| Frozen selected source/binary/evidence archive | `927c591c3ccaffff2678984a693b6bbffb3d97ca7f16f85e9ee38ec7b2cee126` |
| Build/test source reproduction supplement | `11a341aa6bd598f8e643c3a614e3debb9d1dee7ac0f5975730c605f4fd34ce55` |

The frozen checkpoint records 146 selected files and preserves the accepted
compiler revision before further work. It is an evidence snapshot of the same
compiler, not a second maintained implementation or a complete SDK backup. The
eight-file supplement retains build scripts, ordinary-library and official-test
adapter sources omitted from the initial selection; it adds no test results.
External SDK and Babel inputs are separately pinned. The publication recipe is
`6348a7630b94162e8fd0de4d5f843725aa821a9eaec6ecf6d263f15c157c32d4`;
Babel parser 8.1.3/generator 8.1.4 contents are included in that recipe.

Reproduction entry points are `tests/build.py`, `tests/build-request.py`, the
Producer component command, Verifier `--component`, `consumer.mjs` and
`tests/run-component-js.mjs`. The runner consumes the publication, exact proof,
`tests/cases.json`, ordinary SDK CLR oracle and physical component inventory.
The semantic-negative aggregate is `checks/negative-summary.json`; the independent
numeric comparison is `checks/numeric64/result.json`. Temporary inputs, source,
binaries and raw outputs stay outside the documentation repositories.

### Limits and next integration gate

This accepts the complete Stack/Enumerator member boundary for the executed
inputs; it does not accept all of System.Collections or all inputs. Static
inventory records 46 branch instructions, 84 normal successor edges and two EH
regions. Dynamic branch coverage was not measured. Huge allocations, maximum
capacity, GC and CLR OOM parity were not executed; the Runtime's explicit
allocation profile has a 0x1000000-element cap. No browser/mobile execution or
performance acceptance is inferred.

Continue with the existing complete LINQ source artifact: 80 official inputs,
1,462 MethodDefs and 1,436 IL bodies. Its previous 110,596 CLR assertions are
inherited evidence, not rerun or relabeled as JavaScript. The physical dependency
inventory points to shared delegates, generic variance, managed references,
Span, constrained/static-abstract calls, nullable and numeric behavior. Their
counts overlap and are not predicted pass counts.

Ordinary delegates, generic variance and public-only provider contracts are now
joined as recorded below. Private implementation layouts retain physical source
identities. Extend the same canonical machinery across real source methods and
dependencies.
At least 1,000 distinct original managed MethodDefs must be admitted and emitted
to establish thousand-method compilation; executed methods remain a separate
count. A runtime feature flag alone does not remove unsupported physical IL.
Any target-specific feature specialization must have independently verified
selection semantics and a matching CLR oracle. Complete async/Task integration,
wider memory, reflection, host and performance questions remain open and resume
after the unified component-scale gate, as the user requested.


## 7. Ordinary delegates and the first original LINQ closure

The same compiler now accepts ordinary SDK-reference delegates, captured state,
bound instance methods, closed generic methods and reference-only generic
variance. The consumer emits the existing managed delegate carrier and calls the
shared dispatch runtime. No second closure runtime or JS-specific C# fixture
annotation is introduced. Physical delegate constructor/Invoke headers, target
signatures, ordered `ldftn`/construction effects and bound receivers are checked
independently. Invariant value-type arguments do not gain reference variance;
ambiguous variant interface resolution remains a rejection.

| Actual integrated publication | Ordinary output | Compact output |
| --- | ---: | ---: |
| Delegate/variance roots and complete observations | 4 roots; 36/36 equal | 4 roots; 36/36 equal |
| Delegate publication generated / invoked MethodDefs | 29 / 28 | 29 / 28 |
| Delegate publication invoked closed contexts | 29 | 29 |
| LINQ roots and complete observations | 3 roots; 15/15 equal | 3 roots; 15/15 equal |
| LINQ publication generated / invoked MethodDefs | 34 / 26 | 34 / 26 |
| Original LINQ-source generated / invoked MethodDefs | 14 / 11 | 14 / 11 |
| Differences or leaked execution/EH state | 0 | 0 |

These are separate publications and their method sets are not added together.
The delegate-only publication has zero LINQ source bodies. The LINQ fixture
exercises original Zip/ZipIterator through two traced lazy inputs, captured
selectors, normal and early disposal, selector exceptions and exact null-argument
errors. The SDK-reference fixture, separate ordinary library and original source
provider are unchanged between the CLR oracle and generated runs. No LINQ
algorithm is implemented in the Runtime. The three generated source bodies not
invoked are the iterator's nongeneric GetEnumerator, nongeneric Current and Reset;
their compilation is not described as execution coverage. None of the 14 bodies
is a generated SR resource getter. This is a real LINQ closure, not acceptance of
the complete LINQ assembly or a thousand-method result.

The integration reuses existing public C03 mechanisms for:

- Constant array data: independently check the pinned FieldRVA bytes and the
  exact adjacent allocation/InitializeArray IL sequence, then use typed
  NewArray initializers. Arbitrary RuntimeFieldHandle or structure layouts are
  not invented.
- Enums: preserve nominal type identity and the actual `value__` storage field,
  while using its underlying CLI scalar for stack operations. Dependencies carry
  both nominal type and storage-field authority.
- Iterator cleanup: project actual fault clauses to C03 FaultBody and use the
  existing two-pass managed EH runtime. Cleanup executes only on exceptional
  unwinding; original filter search precedes cleanup.
- Managed thread identity: provide a stable positive Int32 per Runtime instance
  from an explicit single-thread profile, without reading Node process state.
- String.Empty: admit only the exact pinned CoreLib readonly String field as an
  empty interned UTF-16 literal. This is not arbitrary static-field evaluation.

Three delegate semantic mutations and four LINQ mechanism mutations all reject
with refreshed content/dependency hashes. The latter independently reject changed
RVA data, enum storage, fault-to-finally substitution and the empty-string
constant. A separate actual CLR/current-Runtime matrix passes 722 unbox/managed
address cases: enum/underlying aliases require the exact underlying storage kind,
preserve nominal box identity and share address writes. That matrix is direct
Runtime evidence, not additional canonical methods. Open-instance/multicast
and value-type receiver delegates, full Span and general unsafe memory remain
outside these accepted runs.

### Current evidence identifiers

All paths below are relative to the research root recorded in section 6. These
artifacts use the same C03 0.2 contract. The LINQ/body-root transport is revision
15; the earlier Stack and delegate proofs use revision 14 and remain separate
evidence checkpoints.

| Artifact | SHA-256 |
| --- | --- |
| Delegate canonical bytes | `94b0ebd905ed6391076cc9576bdb33a88cb79681e99cea5f046f28a8baa69e9f` |
| Delegate publication manifest | `36fa05de5443daa8ce88c7e2b4373bf712d1a2690552d19e40312a67bb7f3eb9` |
| Delegate differential summary | `df1161135914996e6fbf2c66a13fea2e32fbdc74987af30a25059abf2ccb984d` |
| LINQ request `tests/linq-stage/out/requests/linq-002.json` | `435ce2fa20a71844a5e8d1c519356cc61df9ed7f71a35c37f98a324c46bb7dba` |
| LINQ admitted canonical bytes | `c9d046d31be05b66d638daf4d655c18972a30d7ff48bb96f783920f61bbb554e` |
| LINQ proof `tests/linq-stage/out/admission-linq-004/proof.json` | `ada05309dc1d3fe58445f07d917979f38ebed60f8dcbe719c2ffe2b954ea95c3` |
| LINQ publication manifest | `5212ad31d3cdceec8e06432dddaca448ccfb6c98f153748871abe8c4488f5a41` |
| LINQ differential summary | `0881b9880f1ae37bae637aa18b6a65d24703c83c18b30e906b4e3b76b6eb18e2` |
| Shared Runtime for this LINQ publication | `a9bbed5ad9e07da1c80d7402f2be3cddeff30e6facde04420b129dfac4135de2` |
| Frozen selected LINQ checkpoint | `11e49dcc0b94af0a16f2be367e6412e550b43d87d58213c4d0bfe5146bce17de` |

The snapshot preserves selected source, binaries and evidence for this same
compiler, not a complete external dependency installation. Reproduction uses
`tests/linq-stage/build-request.py`, Producer `--component`, Verifier
`--component`, `consumer.mjs` and `tests/linq-stage/run-js.mjs`. The accepted
request, admitted output and publication are required together. Semantic
negatives are `checks/delegate-negatives-001/result.json` and
`checks/linq-negatives-001/result.json`; enum comparison is
`checks/enum-calibration/js-001/result.json`.

## 8. Scale admission and next mechanism priority

Library compilation now has explicit original-body roots in addition to
executable entry roots. Both use the retained importer and public C03. A body
root selects an actual original IL MethodDef by PE/MVID/token, including open
generic or instance definitions; it does not invent a closed invocation, expose
an executable entry or add an entry-initializer edge. The independent verifier
checks the raw metadata/IL identity and requires that exact physical body to be
present in the final bundle. Ordinary IL calls and initialization triggers retain
their existing obligations. Three independent controls reject duplicate selectors,
missing requested original bodies and an SDK selector whose provider substitutes
a different physical source body.

The automatic campaign partitions every original IL method by actual TypeDef and
MethodDef order, with at most 32 requested roots per unit. Its 128 partitions cover
1,436 definitions. Source compilation provenance identifies 1,430 official-source
or actual Roslyn-generated bodies and six generated SR resource getters; the six
getters are excluded from the thousand-official-source threshold. No source-line
mapping is inferred without a PDB join. Failed units grant no admitted/generated
credit and do not prove that every requested method was attempted.

Compilation counts require the exact admission, canonical bytes, proof and
ordinary/compact generated module hashes, joined through complete logical module
and symbol identities to distinct physical PE/MVID/MethodDefs. Dependencies are
deduplicated across partitions. Runtime invocations and closed contexts are never
used as distinct-method compilation counts. The batch performs no target
executions; representative ordinary-assembly differential gates remain separate.


### First complete deterministic campaign

The first full campaign completes all 128 partitions. Sixteen partitions are
independently admitted and generated; 112 stop at a recorded producer or verifier
failure. The successful physical union contains 104 methods across all inputs:
101 from the source-component PE, comprising **95 eligible official-source bodies
and six resource getters**, plus three dependency bodies. There are zero target
executions in this compilation campaign. The thousand-method gate is **not met**.
Requested roots in failed partitions are not individually labeled attempted or
failed, and their later dependency failures are not yet known.

| First recorded blocker per failed partition | Partitions |
| --- | ---: |
| Abstract class dispatch slot incorrectly required as an IL body | 65 |
| Span or other unmanaged/byref-like storage gate | 11 |
| Opaque runtime reference static-field storage | 11 |
| Managed location transfer across CFG/EH entry | 9 |
| Checked arithmetic opcode not joined to this profile | 7 |
| Constrained dispatch not joined to this profile | 4 |
| Valid throw with additional stack values rejected | 2 |
| Byref-like value declaration | 1 |
| Independent Runtime type-role rejection | 1 |
| Independent exact platform-signature rejection | 1 |

These are partition-first-failure counts, not independent method counts or a
complete dependency census. A diagnostic provenance defect also became visible:
while declaring multiple body roots, the current diagnostic root can remain the
first selected root. It does not invalidate actual rejection or accepted physical
joins, but precise root-to-header causal attribution must wait for a per-root
observation repair. Do not infer that Aggregate itself introduces a Decimal parse
slot merely because both occur in one partition's diagnostic chain.

The strongest immediate multiplier is the abstract class slot/body distinction.
Actual abstract declarations and MethodImpl rows must be retained without a
fabricated body; concrete implementations still require original IL and verified
virtual/interface reachability. Dropping overrides or unsupported dependencies to
inflate method counts is not permitted. A separate ordinary inheritance fixture
will exercise class and interface dispatch. Existing checked arithmetic,
constrained-call and managed-location contracts should be joined before inventing
new semantics. Source selection and JS platform families remain the boundary for
CoreCLR-specific dependencies.

The independent verifier correctly refuses a producer's broad opaque treatment
of arbitrary Exception subclasses, and an unsupported exact platform constructor
signature. Those defenses remain failures until the implementation and precise
contract agree; neither is fixed by weakening the verifier or a per-method pass
list. Nested try entry and filter/fault composition are being joined with a new
ordinary C# fixture whose eight CLR traces are already recorded. It has not yet
received generated execution credit at this checkpoint.

Campaign `scale-prep/campaign-002/campaign.json` SHA-256:
`59ef3f960291f35e5955c96a38d7fec592f5b5e1ea6bfc3db0148860225b873d`;
summary SHA-256:
`0a19b1a722cbfd11e8f4e484490f510ca9ea2f628fe42aadeb2f8c8f7c9133e2`.
The coordinator only invokes the retained compiler/verifier/consumer commands.
Its first infrastructure attempt incorrectly compared a two-field publication
pin with a four-field request pin; that attempt has no campaign result credit.
The corrected full campaign above checks the exact path/hash projection and the
independent full admission pin. Raw artifacts and source snapshots remain outside
the documentation repositories.


## 9. Integrated dispatch, exceptional cleanup and checked arithmetic

The next ordinary-assembly gates use the same Producer, independent Verifier,
public C03 Consumer and Runtime. They add no source-body credit to the LINQ count.

| Gate | Complete CLR/JS observations per output | Generated / invoked MethodDefs | Invoked closed contexts |
| --- | ---: | ---: | ---: |
| Nested iterator fault, throwing cleanup and ordered filters | 8/8 | 15 / 11 | 11 |
| Abstract/base/interface dispatch, generic virtual methods and newslot | 17/17 | 27 / 26 | 45 |
| Checked signed/unsigned 32/64-bit add, subtract and multiply | 1,452/1,452 | 6 / 6 | 6 |

All three pass ordinary and compact output with zero observation differences or
leaked Runtime execution state. Inputs are ordinary SDK-reference C# assemblies;
the dispatch fixture also calls a separately compiled ordinary library. The
checked matrix combines four integer kinds, three operators and 11 by 11 edge
pairs per kind. Python exact integers supply independent expected results;
actual CLR execution supplies the comparison oracle. Overflow is compared as
System.OverflowException. Large 64-bit values are preserved beyond JavaScript
Number's exact integer range. This does not cover checked conversions, native
pointer arithmetic, floating-point overflow or SIMD reduction order.

The importer now distinguishes abstract instance virtual slot declarations from
concrete implementation bodies and queues executable demand before recursive
owner declaration. Inherited reflection members are canonicalized through their
actual declaring TypeDef, preserving exact physical MethodDef identity. A real
first JS run of the dispatch fixture failed 14 normal cases at premature generic
method-parameter binding; its three null-receiver cases passed. The correction
selects the exact virtual slot before resolving that invocation's method generic
arguments, with declaration and implementation retaining their own parameter
owners. The failed run is retained; only the fresh publication receives a pass.

Exception control flow admits an empty-stack physical fallthrough into a nested
protected region's exact start; arbitrary cross-region branches remain rejected.
A valid throw may discard lower evaluation-stack values after preserving their
already-required effects. Filter search, rejected/throwing filters, iterator fault
cleanup, a replacement exception from cleanup and a local cleanup catch now have
complete CLR/JS traces. Checked arithmetic uses the existing C03 Checked and Throw
contracts, explicit unsigned stack normalization, and one bounded exact-integer
Runtime operation before narrowing.

Two filter, three dispatch and two decisive checked-arithmetic semantic mutations
are rejected after dependency/catalog hash recomputation. One preliminary
checked-dependency mutation removed only one of three equivalent required edges;
the verifier correctly accepted the still-complete graph. The corrected control
removes all three and receives MISSING_DEPENDENCY. The insufficient preliminary
mutation is retained and is not counted as a rejected control or verifier defect.

| Accepted artifact | SHA-256 |
| --- | --- |
| Fault canonical | `feb8fd107b3d7a8d5156f4b51dfdd3bae0d9443a3ca1be84b49e83207aedbaff` |
| Fault publication | `58cefc21078c4cf510af7adf756598ca9e5a315264e4d0309618d27e683783ef` |
| Corrected dispatch canonical | `ef1840100f503216efa5f3f06b444fff6e8895811e98ba7da1729dcf1605f605` |
| Corrected dispatch publication | `33eed669079a0ec88d20c12c8155027336cd50fd810afeee0ac741bc487b98ec` |
| Checked publication | `39cbc2b2eaf0ed48bcc5ccfca9f65df8ea495d5e36ae60ea0815c6791bcc8959` |

Reproduction/evidence directories under the research root are
`checks/fault-stage`, `tests/abstract-stage/out` and `checks/checked-stage`.
Decisive negative records are `checks/fault-negatives-001/result.json`,
`checks/abstract-negatives-001/result.json` and
`checks/checked-negative-summary.json`. Their selected frozen snapshots preserve
historical accepted revisions, not a second compiler. The checked snapshot
predates the corrected second negative and does not contain that final aggregate.
Current changed working sources cannot consume the old proof as fresh acceptance.

### Second complete LINQ campaign

Campaign `scale-prep/campaign-003` completes all 128 partitions after abstract,
generic-virtual and exceptional-control-flow integration: 18 accepted and 110
failed. Its exact physical union is 120 managed bodies, including 117 from the
source PE: **111 eligible official-source bodies and six excluded resource
getters**. It accepts 108 requested body roots; transitive dependencies explain
why the deduplicated union differs. Target executions remain zero. The
thousand-method gate remains open. The checked and platform-field revisions
are later changes and receive no extrapolated campaign count.

No abstract-body first failure remains. The largest next first blocker is the
same actual readonly CoreLib field, SZGenericArrayEnumerator<T>.Empty, in 33
partitions. Other first failures include 20 unsupported storage shapes, 13
checked arithmetic operations, ten managed-location CFG transfers, eight sizeof
operations, five static-abstract slot boundaries, five constrained calls, five
byref-like declarations and five inline-array declarations. These are partition
first failures, not independently attempted-method counts. ScratchBuffer is an
ordinary struct with InlineArray(8); its outer SegmentedArrayBuilder is byref-like.
Do not classify the two as the same mechanism. The per-root observation defect
from the earlier campaign is repaired; no inference of causal dependency from a
stale first-root label is retained.

The second campaign manifest SHA-256 is
`7ca8eecaea86a2fdd424e14fd339967a90c41f31e1bf970de8e89c232661f4b7`;
summary SHA-256 is
`b34fa8247543378c8bb7168f645716c618122e80fc70b96f5a982df86a8c803b`.
An independent audit joins all accepted physical definitions and checks 100
ordinary/compact generated JS files. It does not execute target bodies.

The next platform-field gate binds a real FieldDefinition to a typed readonly
Runtime read helper, not an invented getter MethodDef. Only the independently
classified physical field may waive its CoreCLR initializer; ordinary static
fields still require their actual initializer and dependency edges. Source
profiles, precise executable dependency closure, managed references, Span and
inline arrays remain the next common-mechanism frontier. No future pass count
is inferred from a first-blocker histogram.

## 10. Real platform readonly fields and ordinary initialization

The platform catalog now binds the actual pinned CoreLib FieldDef
SZGenericArrayEnumerator<T>.Empty. Public C03 retains FieldDefinition,
FieldExpression and LoadExpression; the helper's MethodSignature describes a
read ABI and does not invent a managed getter MethodDef. The independent verifier
checks original FieldDef identity, exact static/readonly header and field type,
open generic binder, closed return type, helper source hash and effects, and
Signature/RuntimeAbi/owner-TypeShape dependencies. Only this exact field waives
its CoreCLR initializer. Ordinary static field reads, writes and addresses still
require their actual original initializer and dependency edges.

The runtime uses a readonly typed location and the existing per-closed-T empty
array-enumerator cache. Address escape and stores are rejected. Field reads have
separate counters and never become MethodDef or method-call credit. The positive
gate invokes the real private field through an explicitly labeled metadata test
probe, called by ordinary C# source compiled against the pinned installed SDK
runtime assemblies. It adds no public-reference-pack compatibility credit and no
BCL source-body credit. The probe's CLR visibility opt-out is test-only; the
compiler and verifier admit only the precise field contract. A fixture-emitter
nil custom-attribute constructor token and a verifier partial-class static
initialization ordering defect were corrected before acceptance; neither failed
attempt receives positive credit.

Four roots exercise Int32, String and a user struct containing a reference,
repeat reads and cross-type singleton identity, empty enumerator Current errors,
MoveNext/Reset/Dispose, and ordinary one-time static initialization. Each of
ordinary and compact output matches **18/18 CLR observations**, with eight
generated and eight invoked MethodDefs in 12 closed method contexts. One real
platform field is read 198 times across three closed field contexts. There are
zero source-component MethodDefs, differences or leaked execution states.

Five rehashed semantic controls reject: removed readonly header
(PLATFORM_FIELD_HEADER), changed helper effects (PLATFORM_FIELD_GETTER_ABI),
removed reader-to-field RuntimeAbi edges (MISSING_DEPENDENCY), removed ordinary
reader-to-cctor edges (MISSING_DEPENDENCY), and removed ordinary type initializer
header (FRAMEWORK_REQUIRED_PHYSICAL_INITIALIZER). Two additional actual metadata
probe methods containing ldsflda or stsfld are rejected by the Producer and are
never executed. The positive probe alone contains ldsfld; a platform array
interface fallback is not substituted as evidence of that instruction.

| Artifact under the research root | SHA-256 |
| --- | --- |
| `checks/platform-field-stage/probe-008/Korda.PlatformField.Probe.dll` | `aa183cb9f9e4a217aae42dc36be29995afd1c27e865421528868ba0fed2c49a3` |
| `checks/platform-field-stage/admission-002/canonical.c03.json` | `a51ea09eb34837da703927323bc64bd5ffa22ade395a2a3597df7a61e32c8a8f` |
| `checks/platform-field-stage/publication-001/manifest.json` | `c055d97084e39c6adfdf37aa6080d66c4c02715419cd3939bc2bd49d5113829a` |
| `checks/platform-field-stage/js-001/summary.json` | `66711f2418a93427e3982715f90e55fc38a8453cdfa2c7bf81449506663aef07` |
| `checks/platform-field-negatives-001/result.json` | `c23cbd55112f61e2b4f7127aa025100a4a4d0330966363fe4db063106d7f518c` |
| Selected same-compiler field checkpoint | `09ab339a291933a78cb867c7e1c1b4b2b0515f15b893896c01ec282475490920` |

The original LINQ Iterator partition now proceeds beyond the field and reaches
an actual Span signature. It is not yet an accepted partition. No count is
extrapolated from the 33 earlier field-blocked partitions. The next combined
batch follows independently verified demand-driven virtual/interface closure,
so a type declaration does not unnecessarily import all unrelated interface
implementation bodies. The first policy conservatively considers every declared
receiver type, retains every Entry/BodyRoot's original IL and all required
concrete implementations, and includes exact runtime equality/state-machine
implicit demands. It is a new profile/proof revision over the same public C03,
not test-coverage pruning or a second compiler. This integration remains pending.

A new ordinary dispatch fixture also exposes an actual new Object() runtime
construction boundary (NEW_OBJECT_PROFILE) before completing its observations.
That failed publication is retained. Intermediate-override and inherited/runtime
implicit equality cases are being calibrated with a 28-case CLR oracle; they
receive no generated success credit until a fresh complete chain passes.

## 11. Demanded dispatch, platform configuration and the third scale campaign

The pending integration in section 10 is now accepted. Component transport and
proof revision 16 still carry public C03 0.2 through the same compiler. Producer
and independent Verifier each close original Entry/BodyRoot IL, direct calls,
constructors, delegates, initializers and demanded virtual/interface slots to a
fixed point. Every declared receiver remains a conservative candidate. Physical
base/interface/instance-field metadata stays complete; only demanded executable
MethodImpl rows are emitted. The verifier requires the exact independently
reconstructed original-body set, including Runtime equality and async demands.
Dynamic subtype installation requires relinking and verification.

The ordinary SDK-reference fixture and separate library now match **28/28 CLR
observations in each output**: 25 generated bodies, 24 invoked MethodDefs and 53
closed contexts. It covers three-level overrides, intermediate declarations,
generic virtual methods with distinct method/type contexts, struct copies with
shared references, inherited Object.Equals and a derived explicit IEquatable
reimplementation. The first actual revision matched 23/28: Runtime selected
IEquatable by static T and directly called its implementation. The correction
retains the verified declaration/context and uses ordinary dynamic callVirtual;
all five failing derived-receiver cases now match. This is separate from the
earlier new Object() construction failure. No BCL-source count is added.

Four rehashed controls remove required intermediate-GVM, IEquatable or inherited
Object.Equals rows, or replace the concrete IEquatable target. They reject with
DISPATCH_REQUIRED_SLOT_COUNT or DISPATCH_EXACT_PHYSICAL_SLOT_ROW. An unused
virtual method containing a real P/Invoke stays outside the original executable
closure and gains no credit. Requesting that exact method as a BodyRoot reaches
PINVOKE_BODY_BOUNDARY; its target is never executed.

Official LINQ initialization also requires AppContext.TryGetSwitch. The platform
now supplies exact CoreLib TryGetSwitch(string, out bool) and SetSwitch(string,
bool) contracts over a per-Runtime, initially empty managed boolean registry.
Names use ordinal UTF-16 equality; missing values return false and write false;
null/empty validation precedes out writes. Ordinary LINQ cctors and feature-switch
branches remain original IL. Host data, runtimeconfig and environment-property
integration are outside this bounded configuration profile. The ordinary C#
fixture and separate library match **19/19 per output**, with eight generated
and invoked methods. Cross-assembly updates, missing values, case-sensitive and
isolated-surrogate keys, whitespace, exception types/parameter names and
unchanged out values after invalid names are observed. Removing the original
caller's error dependencies rejects with MISSING_DEPENDENCY.

The third complete campaign, `scale-prep/campaign-004`, uses one frozen compiler
revision for all 1,436 original IL definitions in the same 128 deterministic
partitions. **34 partitions are admitted/generated and 94 fail.** The exact
physical union is 244 bodies: 239 from the source PE comprise **233 eligible
official-source or original compiler-generated bodies and six excluded resource
adapters**. There are 226 accepted requested roots. An independent auditor joins
full logical identities, PE/MVID/MethodDef provenance, requests, proofs,
canonical bodies and 196 ordinary/compact JS module files. Target executions
remain zero. Counts from earlier compiler revisions are not added to this union.
**The thousand-method gate remains open.**

First partition failures are storage shapes 32, inline-array declarations 17,
constrained dispatch 12, primitive member owners 11, managed-reference locals 9,
other profile guards 6, byref-like declarations 3, and one each for runtime type
role, sizeof, exact platform signature and virtual delegate target. These are
first failures per partition, not failure counts for individual methods or
predictions of the next pass count. They prioritize shared type/location/runtime
mechanisms. A failed partition may stop before attempting all requested roots.

| Artifact under the research root | SHA-256 |
| --- | --- |
| `checks/virtual-closure-stage/admission-003/canonical.c03.json` | `db81bdcb190f7167431ae261278efcad08e823473323c93632057189f92da401` |
| `checks/virtual-closure-stage/publication-003/manifest.json` | `be59c3dd8ff31da69eab34cefb59cb376bb3883a90fcc55f8c421cd35168deac` |
| `checks/virtual-closure-stage/js-003/summary.json` | `2db09c22e51c8c3468b5302be6bfdfeb4aad6c3b73d67a0fb3646e76b829e0d7` |
| `checks/virtual-closure-negatives-001/result.json` | `135193a6d8e6cac4493c0697bc3ab5fb5ec25eb5cd592416d1e36173db88f56f` |
| `checks/appcontext-stage/admission-001/canonical.c03.json` | `ef36fea8d0b3f82fd67124cd055916881ac6d248b6ed4d7424893f2424f546f6` |
| `checks/appcontext-stage/js-001/summary.json` | `18c7b5a51436eb3bcfdb136e33b0a74ca8bf8c3103c8fd5916244480ee58c255` |
| `scale-prep/campaign-004/campaign.json` | `08649082b3b2d44b0bfd094862fe00fc99a56541201e6929f475bfd231d71bee` |
| `scale-prep/campaign-004/summary.json` | `d26603b2bef66d9ed3f4b7854b4fc980a9a5185e1c42ab88ff8ef9f6c25475e1` |
| Selected dispatch/configuration compiler checkpoint | `602a3f3723e10689fef3823353eb811823f213c9637fb7022453793d846d491b` |

The selected checkpoint preserves source, deployed tools and these observations;
it is neither another maintained compiler nor a complete SDK/OS environment.
Subsequent source changes require fresh requests and independent admission.
The batch coordinator now pins deployed managed dependencies, installed Babel
files and runtime loader files. Optional deterministic partition refinement may
reuse immutable accepted results while splitting every semantic failure by the
same rule; it is implemented but was not used for this campaign.

## 12. Invariant resources and actual LINQ composition

The next actual source closure reaches List<T>.Enumerator.MoveNext, its original
ThrowHelper/SR chain and CoreLib's native resource boundary. This is a legitimate
conservative dependency of the original LINQ List branches; an iterator input
does not prove that those List branches executed. No branch is deleted to avoid
the dependency. The precise platform seam is the pinned private static
System.SR.InternalGetResourceString(string), role `resource.corelib-lookup`.
Original SR getters, GetResourceString, switch handling and the type initializer
remain managed bodies. Only the original bottom lookup is replaced.

The Runtime's invariant string table is extracted from the pinned CoreLib PE's
embedded System.Private.CoreLib.Strings.resources. All **1,459** string pairs
also equal the official source resx at the retained runtime commit: zero missing,
extra or changed pairs. Independently, the Verifier reads the PE ManifestResource
row, bounds and raw resource data, rejects non-string values, and compares the
entire Runtime table with exact ordinal UTF-16 keys and values. It does not trust
the exporter's JSON. The Runtime source hash binds this data; no second resource
transport or private IR is introduced. The original SR initializer and its
dependency edges remain required. MissingManifestResourceException has only the
nominal type contract needed by the original catch. This does not implement
ResourceManager, culture/satellite loading or native resource APIs.

An ordinary SDK-reference List fixture and separate library exercise capacity
errors, insertion, enumeration and actual version-invalidation exceptions.
Each JS output matches **15/15** CLR observations, with 111 generated and 29
invoked MethodDefs. It adds no source-component MethodDef credit. Removing the
original SR initializer dependency rejects with MISSING_DEPENDENCY. Changing a
real resource value, then regenerating the request, Producer catalog and hashes,
rejects with RESOURCE_EXACT_UTF16_KEY_VALUE; the control is not a hash mismatch.
The behavioral oracle compares values, exception types and parameter names;
complete table fidelity is separately established by the PE comparison.

The unchanged ordinary composition fixture has three roots and 780 actual CLR
observations. ArrayPipeline reaches a real ReadOnlySpan<T> local in the original
Enumerable.Aggregate body and remains unadmitted. The other two whole roots are
selected without altering their source: an ordinary yield iterator with a
value type containing a shared reference, Where/Select/Skip/Take, repeat
enumeration, callback effects and disposal; and an exception from the third
selector with observable cleanup. Their 520 CLR inputs include the full range
-128 through 127 and Int32 edge values.

The first resource-enabled publication emitted 249 bodies but the complete JS
run exceeded its 300-second gate. It receives no complete-execution credit.
Eight diagnostic inputs subsequently matched, and a two-input CPU profile found
repeated canonical identity construction in defined/assignable: 2.32 seconds of
self samples within 2.95 seconds of managed-root samples. Setup and hashing are
excluded from that attribution. A generic descriptor cache retains definition,
arity and brand checks, and a relation-string cache retains the actual
assignability algorithm. No source method, output observation or identity format
is changed, and assignability results are not cached.

A fresh request, Producer run, independent admission and publication now match
**520/520 complete observations in each output**, with zero mismatches or leaked
execution state. The publication generates 249 managed bodies and invokes 49 in
59 closed contexts. Exact PE/MVID/MethodDef provenance identifies **126 eligible
official LINQ bodies generated, 32 invoked and 42 source closed contexts**. The
94 uninvoked source bodies remain explicit. Both variants together take 167.579
seconds in this instrumented gate; this is not a product benchmark or a speedup
claim. These 126 bodies are not added to the separate campaign's 233-body union.

| Artifact under the research root | SHA-256 |
| --- | --- |
| `checks/resource-consumer-stage/admission-001/canonical.c03.json` | `c1f96974dce038783bc66628091c22ebfad44a90ceb2cf2ce1f43ab567be8a91` |
| `checks/resource-consumer-stage/js-001/summary.json` | `8b0849f86ebdaacf87278f520406cdbd1445b03568387598e5fc80792b57f100` |
| `checks/resource-data-negative-001/result.json` | `efbdcb93bdbff06dc151c73c5392ba2a8576e6d9b35683311b84928866201a6e` |
| `checks/linq-composition-stage/request-005.json` | `940f8386ccd6da85ee7586bdd125ff4bf1fe1dd0963afb3795c9fd1814a2e634` |
| `checks/linq-composition-stage/admission-005/canonical.c03.json` | `5b4752d56c1a8ecee971e2722648d677a68fa209fa7ee94a33de6c8cde8d0f22` |
| `checks/linq-composition-stage/publication-005/manifest.json` | `235fe64cec80c72e9d98020dbc2c55f493d7a8940881f98c2f6525b508d6ea27` |
| `checks/linq-composition-stage/js-005/summary.json` | `c53b50ec8c5e3e34625f80cb51bce1d14b7d62ddf3c85b2baf5bc3f6fee57c60` |
| `checks/linq-composition-stage/source-origin-join-005.json` | `6395300db3831f4ca6325bd92194e3bbce4c98c280634f811522db9de61271f8` |
| Accepted cached Runtime source | `c6082c58ce82272d5c7b9ebdb2b792b8f7f15a9f2a523012de4d7948b8f1fac1` |

Selected v16 sources and deployed binaries are preserved under
`checks/resource-v16-source`, including the earlier resource Runtime and the
exact cached Runtime override. Changed v17/v18 sources cannot consume old proofs.
The following gate provides new bounded managed-reference evidence. The scale
campaign remains 233 eligible source methods until a fresh campaign is admitted;
no cross-publication sum is permitted.

## 13. Actual managed borrows and original Span bodies

Component transport/proof 17 implements the public managed-reference amendment
inside the retained compiler and Runtime. Public C03 stays 0.2. Reference-slot
load/rebinding and referent read/write are distinct. DeclarationBorrow lifetime
zero is an uninstantiated declaration shape, never an outlives authorization.
Producer and Verifier independently reconstruct original-IL fixed points,
including returned borrows, ref-bearing values and ref/out/receiver writeback on
normal and exceptional paths. Concrete virtual alternatives are joined; one
alternative's default write cannot erase another alternative's local origin.
Unknown or unmodeled borrowing remains a refusal.

An ordinary SDK-reference fixture and separate ordinary library now pass the
whole retained request/Producer/Verifier/Consumer/Runtime chain. Eight roots give
**26/26 complete CLR/JS observations in each of ordinary and compact output**,
zero mismatches and zero leaked execution state. All **41 generated managed
MethodDefs are invoked in 75 closed contexts**. This is not source-LINQ MethodDef
credit. Original Span/ReadOnlySpan algorithms remain imported IL; the four new
platform roles are array-data reference, typed reference addition, typed memmove
and the runtime type's IsValueType predicate.

The cases exercise cross-DLL ref/ref-readonly/in and ref-slot rebinding, live
readonly views, int/string/struct arrays, value copies with shared reference
fields, whole-parent replacement while a borrow remains live, forward/backward/
self overlap, empty/default/null/one-past windows, unchanged destinations after
failed TryCopyTo, CopyTo errors, bounds and covariance. Thirteen normal vectors
compare 139 scalar observations and thirteen exceptional outcomes compare the
original managed observations. No native pointer or stackalloc claim is made.

The independent admission controls preserve their distinct evidential scope:

| Control | Actual result | Boundary |
| --- | --- | --- |
| Original-PE/IL controls | 7 admitted, 15 rejected by Producer | No invalid body executed; negative Verifier credit is not inferred |
| Independent admission of the seven safe controls | 7/7 accepted | 11 body records, not distinct source-BCL credit |
| C03 mutations with recomputed hashes | 8/8 rejected by independent Verifier | Slot load/rebind/copy, lifetime, signature, field metadata, read effects and exception dependencies |
| Direct CLR primitive calibration | 10/10 expected | Null/empty/one-past reference formation only; no invalid dereference or JS credit |

The original-IL cases include local/byvalue-cell escapes, forwarded and
exceptional writeback, readonly merges/fields, scoped escape, ref-like boxing,
uninitialized ref slots and virtual writeback joins. The first C03 negative run
exposed two genuine Verifier gaps: ordinary indirect reads could omit the
NullReferenceException or IndexOutOfRangeException dependencies. The repaired
Verifier requires both edges; the final eight-control run and fresh 26-case
positive chain pass. The earlier six rejections/two wrong admissions are retained
as failures, not silently relabeled. A separate wildcard-origin propagation issue
was found by source review and fixed; it has no executed-counterexample claim.

| Artifact under the research root | SHA-256 |
| --- | --- |
| `checks/span-stage/admission-004/canonical.c03.json` | `555bcec36c1b60b7399cecbfbda8558dbdb026d12af2fa3e513cf970671508d6` |
| `checks/span-stage/admission-004/proof.json` | `a248096e037b7e0527384092232693af79c86edccb35df5c3a5746212112adeb` |
| `checks/span-stage/publication-004/manifest.json` | `bbc37ecc90402bf74fbbd990cc7ae586b8b3242740a8118d715c6adfa35c6fd0` |
| `checks/span-stage/js-004/summary.json` | `748e599e552aa60c2272ebbfd57014ff77b5af53c898c569bcf36c89b149b5ca` |
| `checks/borrow-negative-stage/producer-controls-002/summary.json` | `16c8b97ef7387fbb150936aac985814a62ad70f687c88179c92f7cfc371b57c6` |
| `checks/borrow-negative-stage/verifier-controls-002/summary.json` | `cdc39d6c6017c6422b455808af7f195070d3e773d9bae608aa15c83cbd72bef7` |
| `checks/borrow-negative-stage/c03-negatives-002/result.json` | `34cc64eb8ba427f37edbf8208f68f3f17755791cc7ba8d4969e2ea267e33e020` |
| `checks/accepted-borrow-v17-source/manifest.json` | `c68ffd7490256c4f1a4f176cc7702c4328b2ef9bfe508b572c08cd47ee7cea5e` |

The selected 94-file v17 checkpoint contains sources, deployed tools and exact
evidence pins. It is a preserved revision of the same compiler, not a second
compiler or a complete SDK/OS image. NativeInt/NativeUInt are still bounded to
safe Number integers in this component Runtime; the earlier fixed-64-bit contract
must be reintegrated before claiming general native-integer semantics.

### Actual next blockers and finite adaptation contract

The complete unchanged LINQ composition was attempted again as round 006. It
passes the earlier Span boundary but stops at the exact CoreLib object-reference
Unsafe.As<T>(object) intrinsic. There is no admission, emission or 780-case JS
credit for that attempt. Original placeholder IL for an unmodeled intrinsic is
explicitly rejected; it cannot be counted as a portable managed implementation.

The new ordinary InlineArray fixture has eight roots and **23/23 CLR oracle
observations only**. It covers all elements of int, string, struct-with-reference
and nested buffers; copies, parent replacement, readonly live views, cross-DLL
borrows, bounds and overlap. Actual generated IL exposes a general boundary:
Unsafe.As<TBuffer,TElement>, AsRef, original CreateSpan/CreateReadOnlySpan bodies
and a discarded ldind.u1/pop read probe. Physical inspection, not a helper-name
list, determines these requirements.

The next profile separates Ref ABI binding from actual write permission, retains
per-origin access/scoped transforms across summaries and requires every pointee
write, including scalar and exceptional/virtual writes. Exact byref As admits
only identical types or an actual InlineArray's unique element relation, with a
mandatory runtime guard for open generics. Exact object As admits null and actual
reference-assignable values; other reinterpretation remains outside this profile.
An adjacent discarded read probe can use the existing C03 IntrinsicExpression
only with independent original-IL entry/adjacency checks and retained read/throw
obligations. No observable byte value or synthetic helper MethodDef is invented.
These are integration obligations until fresh gates run. Complete these common
mechanisms, reintegrate affected proven contracts, and rerun the full original
source inventory toward the thousand-method gate. Product authority is unchanged.

## 14. InlineArray, complete ordinary LINQ composition and audited scale

Component transport/proof 18 implements the finite reference-adaptation contract
in public-contracts.md, using the same public C03 0.2 and retained compiler.
Ref ABI binding does not grant write rights; per-origin access/scoped transforms
survive actual-argument substitution, merges and exceptional/virtual writeback.
Exact byref As permits only identical types or the element of a physical
InlineArray; open generic bodies retain a runtime relation check. Object As
preserves valid reference identity. Original Span constructors and algorithms
remain imported. The discarded-read probe verifies original ldind.u1;pop and
read/throw dependencies without inventing a byte value or copying the referent.

| Actual retained-chain gate | CLR/JS observations per output | Generated / invoked MethodDefs | Boundary |
| --- | ---: | ---: | --- |
| InlineArray, round003 | 23/23 | 40 / 33 | Int/string/reference-bearing structs, nested buffers, all-element copies, live aliases and overlap; 54 contexts |
| Full unchanged LINQ composition, round009 | 780/780 | 267 / 70 | 128 eligible official source bodies generated, 41 invoked in 70 source contexts; 87 source bodies uninvoked |
| Direct array/List/struct Aggregate, round001 | 15/15 | 144 / 31 | Actual Span fast paths; four source bodies generated, two invoked |
| Affected boxed Stack enumeration regression | 12/12 | 24 / 23 | Selected unchanged prior CLR inputs; not a new full Stack replay |

Both ordinary and compact outputs have zero mismatches. The full composition
covers actual ordinary yield/cleanup, value-with-reference copies, query
composition, callbacks, repeated enumeration and throwing selectors. Its
ArrayPipeline aggregates an iterator query; it does not itself prove TryGetSpan's
true branch. The separate direct gate closes that gap: exact method counters
observe TryGetSpan 15 times, CollectionsMarshal.AsSpan five times, readonly-span
get_Item 51 times, and the actual reference adaptation/array-data/addition roles.
Counters establish invocation of these paths, not complete dynamic branch
coverage. Neither these source subsets nor contexts are added to the batch union.

The actual failed rounds remain retained. After exact adaptation, Producer007
rejected List<T>.Enumerator.MoveNext's boxed receiver during summary substitution.
The fix retains the actual boxed value cell for every concrete target. Producer008
then succeeded, but Verifier008 incorrectly demanded an executable borrow summary
for the physically abstract source Iterator<T>.MoveNext row. Only physically
verified abstract declarations are excluded from executable summaries; all
concrete targets remain required. Admission009 reuses the pinned Producer008
artifact and performs fresh verification, publication and all 780 comparisons.
Its 274.4-second instrumented JS stage is not a product benchmark.

Thirty-six original-IL borrow controls produce 12 safe admissions and 24 Producer
refusals. The independent Verifier admits all 12 safe inputs; no independent
negative credit is inferred for the other 24. Six rehashed InlineArray C03
mutations all reject: length, required copy, read effect/type/result and exact
RefReadOnly signature. No invalid target executes.

Campaign005 applies the final v18 core to all 1,436 original IL MethodDefs in the
same 128 deterministic partitions. Forty partitions are independently admitted
and emitted, 88 fail, and none is pending. The exact physical union contains
465 bodies: 313 from the source PE, of which **307 are eligible official source
and six are excluded generated resource getters**. There are 270 accepted requested
roots. An independent audit verifies the complete partition inventory and all
228 emitted module files. Target executions are zero; this is not 1,000 accepted
source methods. The 128 bodies in composition009 are a separate publication.

First failures include 24 constrained-prefix partitions, 19 sizeof partitions
(16 reach the same CoreCLR allocation body), 15 primitive-member-owner partitions
(all first reach IntPtr.Size), five typed-null boundaries and five observable-byte
reinterpretations. These counts identify common mechanisms, not predicted passing
methods. Exact original-PE classification splits the 24 constrained failures into
12 static-abstract, four static-virtual-default and eight instance calls. Default
interface conversion fallbacks remain distinct from instance constrained dispatch.

| Artifact under the research root | SHA-256 |
| --- | --- |
| `checks/inline-array-stage/js-003/summary.json` | `6707f44db5501694a35f6fbe37a21474ffffe9eaf48e70fb3f39fe457aa5b778` |
| `checks/inline-array-stage/c03-negatives-001/result.json` | `5d5c1cac23edb29859371ca3225b7afef0e7a72060083c4dc7287530bfb71f8e` |
| `checks/linq-composition-stage/admission-009/canonical.c03.json` | `f5c17b94bc3d0cb533cf9c2ef4a138e6327a2976751f508c021f2cec55ee1d9f` |
| `checks/linq-composition-stage/js-009/summary.json` | `40ad51d64846949d4a1d294ec67c3847ef226703d1de257e1a42231451ba11ef` |
| `checks/linq-composition-stage/source-origin-join-009.json` | `3ab1ffc3d8311b89e0dfcf0859193d4a86b59fbfc19ad2f8767106706fbeb253` |
| `checks/aggregate-span-stage/fast-path-observations-001.json` | `d8d0dfbb14ed70c4372dbf7711fffeea89a5de84f9a4f3831dc473694940d3a3` |
| `scale-prep/campaign-005/summary.json` | `f9967e8ce1da093af6fde47bf16710bcdbed7016eea7bd9984770d9f75fc05b1` |
| `checks/campaign-005-independent-audit.json` | `1d0bd013cdfd44420c504e26d07dbba16f37726f74158af1ab216617fc504d0d` |
| `checks/accepted-components-v18-source/manifest.json` | `f0338f897de39ca150f66076964cc4b7498928fabe78523a02adc317a63461ff` |

The v18 delta preserves changed files against the exact v17 checkpoint, with
per-file hashes. It is a revision of the same compiler, not another compiler.
Historical initial-v18 controls and final-v18 publications retain their own pins.

## 15. Constrained instances, platform allocation and typed nulls

Component transport/proof 19 uses existing C03 Constrained dispatch and an exact
ManagedRef receiver. Original prefix/callvirt, stack, EH and MethodImpl rows are
independently checked. Value receivers retain their cell, reference receivers
read the reference cell, and boxed interface receivers retain the original box.
Original defensive-copy IL remains required. Ten ordinary roots pass **28/28**
complete observations in each output, invoking all 23 generated bodies in 29
contexts: mutable structs/classes, readonly defensive copies, array-element
references, explicit interface implementations with a same-name decoy, boxing,
null receivers and normal/exceptional disposal. Five rehashed controls reject
wrong constraint/category/dispatch/copy/physical target. Static-abstract calls,
primitive/ref-like receivers and unproved Object/default-interface fallback are
not covered by this instance gate.

The exact GC.AllocateUninitializedArray<T>(int,bool) platform entry uses existing
typed allocation for pinned=false. The pinned official CoreCLR source already
allows normal zero-initialized arrays; skipping zeroing is optional. Selecting
this platform seam avoids importing CoreCLR allocation machinery. Reference and
reference-bearing value defaults remain required. Tests initialize all primitive
slots before reads, make no claim about unspecified initial contents, and keep
pinned=true outside the accepted domain. Exact Unsafe.NullRef/IsNullRef roles
preserve a typed null location and observe nullness without dereference.

Six ordinary roots pass **21/21** complete CLR/JS observations per output, invoking
all 12 generated bodies in 18 contexts. Cases include lengths through 2,049,
reference identity and mutation, struct-copy versus shared-reference effects,
three negative-length OverflowExceptions, typed null plus zero offset and live
reference rebinding. The initial C# fixture required scoped ref locals before
CLR calibration; no failed compile receives execution credit. Producer001 then
exposed a genuine duplicate GC type policy from the existing async catalog and
new platform owner. Catalog construction now applies the existing unique-owner
rule while retaining SuppressFinalize; Verifier policy checks were not relaxed.
A fresh full gate002 is accepted. These ordinary gates add no LINQ-source credit.

| Artifact under the research root | SHA-256 |
| --- | --- |
| `checks/constrained-stage/admission-001/canonical.c03.json` | `7f49f4aceebfcd0693acd17567658ef6e251dfc1e189a18da112182dcc052ec5` |
| `checks/constrained-stage/js-001/summary.json` | `65befb8b63793d8f9166317808681ef74e0d7da0f33d1cc094df203d1eef98cc` |
| `checks/constrained-stage/c03-negatives-001/result.json` | `8bc22648f3b70627471b2d8177d984ea1fa9f56372c2f8547dd665c98f404f63` |
| `checks/array-allocation-stage/admission-002/canonical.c03.json` | `4f9774027f2dd73300c9cf6687256cc1419aa23994a7bb868952bdb2c9ba47e1` |
| `checks/array-allocation-stage/js-002/summary.json` | `c94806a80fa3314bb7bbae5b4c41350331fb7f07556bca397599e233b529929b` |
| `checks/accepted-common-v19-source/manifest.json` | `f8f41ba9fdf0c220c58eba7874cc1c991286194c5beb3b61e08fca06b8639939` |

The v19 checkpoint records 97 selected files, with 26 changed files stored against
the v17 base. Constrained001 predates the unrelated Producer GC-owner correction;
its Verifier/Runtime pins are unchanged. Allocation002 includes that correction.
Campaign006 completes the same full 1,436-root/128-partition inventory with the
v19 core: 40 accepted, 88 failed, 270 accepted requested roots, 465 physical bodies
and the same 307 eligible source MethodDefs plus six excluded resource getters.
The independent audit again checks 228 emitted module files; target execution
remains zero. There is no count increase or regression. The newly reached
dependencies are decisive: 18 partitions now share ArrayPool.Shared and its
thread-specific Container storage; 15 first reach primitive static ownership.
The next common gates are a JS platform pooling seam, original static primitive
members, integral unsigned comparison, static abstract/default-interface calls
and the retained fixed-64-bit native contract.
Public primitive ownership already uses PrimitiveShape plus Method collections;
IntPtr/UIntPtr.Size have actual ldc.i4 8;ret bodies and need no named helper.
Current safe-Number NativeInt arithmetic is still not the fixed-64-bit contract.
General native layout, observable byte reinterpretation, broader platform domains,
full component execution and thousand-method admission remain explicit gaps.

Four rehashed allocation/null controls also reject independently: an open generic
allocation signature changed to Int32, the original pinned=false argument changed
to true, a wrong NullRef referent and both required OverflowException dependency
kinds removed. The pinned mutation proves original-IL argument fidelity, not
pinned=true execution support. An independent evidence audit compares complete
case/CLR/JS values and exceptions and checks 233 proof artifacts and ten output
files; it does not merely trust the harness's matched flags.

| Final v19 evidence | SHA-256 |
| --- | --- |
| `scale-prep/campaign-006/summary.json` | `40be17f0bb60f6d4cf763d29016025d1a391e969ae81b40bb757fcd51a61f189` |
| `checks/campaign-006-independent-audit.json` | `9dceea40effb609d8d4b47b8372c659ea112c31c54ba4ec55d591a818eea2f34` |
| `checks/array-allocation-stage/c03-negatives-001/result.json` | `5a7af9d45ad815727a53ffadd8f8913eb6107eeca83c14bea6225ed090369cdb` |
| `checks/array-allocation-stage/independent-evidence-audit-001.json` | `097dff99e81e95e63c801d52b6cef790df7879bfaf40fbf68c577fa8d1313452` |


## 16. Primitive ownership and platform array pooling

Profiles 20 and 21 continue the same compiler and C03 0.2. Primitive owners keep
one PrimitiveShape and their actual Method collections; original static managed
bodies retain physical provenance. IntPtr/UIntPtr.Size import their actual
ldc.i4 8;ret bodies. Integral clt.un uses the original operand width and unsigned
interpretation. Four ordinary roots pass 221/221 observations per JS output,
invoking all 20 generated bodies. Four rehashed owner/initializer/opcode/width
controls reject. The initial Consumer version-guard refusal is retained; fresh
admission/publication002 uses the pinned Producer001 result. This gate does not
establish primitive instance fields or general scalar interface dispatch.

The platform pool seam has three exact roles: ArrayPool<T>.Shared and the actual
SharedArrayPool<T>.Rent/Return overrides. Only SharedArrayPool<T> is opaque;
ordinary subclasses, the base constructor/internal wrapper and actual dispatch
relationships remain managed. Actual virtual/GetBaseDefinition relationships
produce C03 MethodImplementation rows; they are not claimed to be literal raw
MethodImpl-table rows. Demand closure includes the created Shared<T> type, every
concrete target, RuntimeAbi/TypeShape/error dependencies and finite borrow
summaries. Abstract base slots do not intercept ordinary overrides.

The host-independent Runtime keeps shared identity per Runtime and exact closed
T, typed buffers, distinct simultaneous nonempty leases and bounded optional
retention. Clearing before retention uses the existing typed defaults. Empty
arrays have an explicit reusable-empty rule. Foreign, wrong-T and known duplicate
nonempty returns remain unsupported inputs; stale aliases after rerental cannot
all be detected. Exact nonempty capacities/reuse, Create/Configurable, trimming,
threads, huge allocation and host-OOM parity are not established.

Nine ordinary SDK-reference roots pass 28/28 observations per output, invoking
all 18 generated bodies in 29 contexts. Coverage includes sizes through 1,025,
closed-type identity, reference-bearing value copies and clearing, negative/null
exceptions, and a separate ordinary CountingPool<T> subclass. The subclass's
original constructor/Rent/Return execute for int and reference T; no replacement
algorithm is inserted. Six rehashed dispatch, binder, created-type and error-ABI
controls reject independently. The evidence audit checks complete CLR/JS values
rather than trusting the runner's matched flags.

### Original ToArray and SegmentedArrayBuilder integration

Three ordinary consumers use original Enumerable.ToArray and the original
SegmentedArrayBuilder algorithm for integers, reference-bearing structs and a
throwing iterator. The unchanged 27 cases cover lengths 0, 1, 8, 9, 31, 32, 129,
1,025 and 4,097. Round003 passes all 27 complete observations in each output:
48,276 integer slots compared, 77 managed bodies generated and 61 invoked. The
independent physical join gives 21 eligible source bodies generated, 15 invoked
in 29 source contexts; six source bodies remain uninvoked.

Two real failures are retained. Round001 exposed the exact default
OutOfMemoryException constructor; its pinned normal-construction Message and
HResult are now represented by the existing exception ABI, without simulating
memory exhaustion. Round002 reached a 30-second JS invocation timeout on the
4,097-element case. One CPU profile of the unchanged 1,025-element case identified
repeated field-plan identity work. A generic per-Runtime cache stores immutable
plans by actual field definition and closed owner descriptor. Location, receiver,
value, rights, liveness and copy checks are not cached or weakened. Round003 uses
the original 30-second limit and passes; this instrumented result is not a
product performance benchmark.

The independent audit checks 236 proof artifacts and ten generated module files.
For each output it observes Shared/Rent/Return totals of 125/75/50. Each of the
three roots invokes Expand 25 times. Both normal roots invoke builder Dispose
nine times and ReturnArrays six times; the throwing root invokes neither.
Original ToArray has no builder-cleanup finally for source failure. The throwing
cases establish the source iterator's finally and exact exception/trace, not
pool Return coverage. The runner has aggregate helper counters, not per-case
helper deltas; method invocation counts do not establish every branch.

Campaign008 then completes all 1,436 original IL roots in the same 128 partitions:
47 accepted and 81 failed, with 344 accepted requested roots. The independently
verified physical union is 562 bodies, including 393 source-PE bodies: **387
eligible official-source methods and six excluded resource getters**. All 270
emitted module files are checked; this batch executes no targets. The increase
from 307 to 387 is real, but the thousand-method gate remains open. The separately
prepared campaign007 never executed and receives no credit. First failures now
cluster around comparer creation, static-interface dispatch, unsigned division/
remainder, Object/value fallback and unproved byte/layout operations. Failed
partition counts are not individual method failure counts or forecasts.

| Exact evidence under the research root | SHA-256 |
| --- | --- |
| `checks/primitive-static-stage/js-002/summary.json` | `6d60e03b995c11c863a3290dcda59bbf78f3981be38a8569a0493dd23b727982` |
| `checks/primitive-static-stage/negatives-001/result.json` | `9e10e6d84e3728955d4bc4a4acaabc0da6dd9a3304b6b12f9d4ceb22da650914` |
| `checks/array-pool-stage/independent-acceptance-audit-001.json` | `ea43b35adf018fe520475d2188726abe7c882a66494bae17c1f356f5460872af` |
| `checks/linq-array-pool-stage/independent-accepted-003-audit.json` | `c9048974624088ae0f413e90f4205ee933a74c52aad70a3459a9ada451781a03` |
| `scale-prep/campaign-008/summary.json` | `9049f152a055bb9c56983ad46fab50f33906462f692dd5dc8f89ae477ce7a7aa` |
| `checks/campaign-008-independent-audit.json` | `04218b7da396aa499df2388c6b140a9d3334aff43bba3b741a424a30cdb06acb` |
| `checks/accepted-toarray-v21-source/manifest.json` | `52367c09b080b2cb88235f09f5920c66fa38ce37100c31d03378cf952fe2bfd3` |


## 17. Fixed-64-bit native integers

Profile22 integrates the existing fixed-64-bit target contract into the same
Producer, independent Verifier, Consumer and Runtime. NativeInt/NativeUInt use
BigInt while retaining nominal identities distinct from Int64/UInt64. UIntPtr
storage identity remains distinct from the CLI native stack's IntPtr category.
Original checked/unchecked conversion, unsigned arithmetic and overflow effects
are reconstructed from actual IL. Array and borrowed coordinates keep their
original I4/native width; exact bounds precede conversion to a host array index.

C# native shifts exposed original sizeof instructions. Existing public
TypeOperation.SizeOf now supports the 14 admitted scalar kinds, with native width
eight and an Int32 result. Its TypeShape edge binds the unique actual CoreLib
PrimitiveShape owner, not an arbitrary caller-local use or a new DefinedShape.
Metadata-only sizeof neither imports nor executes a physical cctor; executable
primitive members retain their initialization restriction. Only IntPtr/UIntPtr
sizeof execute in this gate. Arbitrary struct/enum/generic byte layouts, raw
pointers, floating/native conversions and huge-allocation parity remain outside
this evidence.

The unchanged ordinary SDK-reference fixture and separate library pass **863/863**
complete CLR/JS comparisons in each output; all 26 generated bodies execute in
29 closed contexts. Cases cover signed/unsigned edges beyond 2^53, comparisons,
wrap/checked operations, generic identity, nominal boxing/unboxing, field/array
storage and value copies. Three-element arrays receive full-width indexes,
including 2^32, so incorrect pre-bounds truncation cannot hide behind small
positive indexes. Small and negative native allocation lengths are also tested.
The first CLR oracle matched 860/863: three unsigned-index expectations missed
the original conv.u8;conv.ovf.i.un OverflowException before array access. The
original failed oracle is retained; only those expectations were corrected from
the unchanged IL, and the fresh CLR oracle matches all 863 before JS comparison.
The first sizeof-opcode refusal and subsequent missing primitive-owner TypeShape
refusal are retained. Neither failure was addressed by changing fixture IL or
weakening independent dependency checks.

A separate unchanged raw-IL PE has 26 mixed I4/native probes. Both generated
outputs match all 26 CLR observations and invoke all 27 bodies, including the C#
wrapper. CLR calibration exposed two incorrect initial expectations: unsigned
checked arithmetic and unsigned branches zero-extend I4, whereas div.un/rem.un/
cgt.un/clt.un sign-extend before unsigned reinterpretation. The corrected
expectations preserve the same PE and the original failed calibration. There
are 26 distinct probes, not 52. The raw PE's actual CoreLib base identity required
SDK Runtime references for its wrapper after a retained refpack CS0012 failure;
this metadata probe is separate from the ordinary refpack compatibility gate.

Nine distinct rehashed Native mutations reject independently: constant width,
index/length narrowing, checked arithmetic width, conversion mode/Throw/error
ABI, and sizeof value/owner dependency. Four separate mixed-opcode extension
mutations also reject. A mutation-construction assertion is preserved and has no
Verifier credit; only the six remaining controls were subsequently executed.
No malformed target ran. The unaffected mechanisms were not broadly replayed.
Instead, 13 original Span, nine InlineArray and four ToArray cases were selected
with exact original-case/CLR pins. All pass both outputs, including overlapping
moves, typed null/one-past boundaries, readonly/reference-bearing copies, nested
inline storage, exceptional iteration and the 4,097-element ToArray case under
the original 30-second limit. These 26 are reused cases, not new case definitions.

None of the 863 ordinary observations, 26 IL probes, execution contexts or
separate source publications is added to the LINQ physical-method union.

| Exact evidence under the research root | SHA-256 |
| --- | --- |
| `checks/native64-stage/manifest-003.json` | `b055f8ea627de89cfe310a9f8ff11a2ed39ae9b6be916484740fec311bca2c7e` |
| `checks/native64-stage/admission-003/canonical.c03.json` | `47eb7972a1b7b496e5876f93fcf4987a30049e882a7f21d350018dffd8cb8047` |
| `checks/native64-stage/js-003/summary.json` | `3bb6a08b3e584aa8a56ea6adf17d63562b9fc2660b477f081c451a492a7afbd0` |
| `checks/native64-stage/mixed-calibration/entry-stage/js-001/summary.json` | `c2502d4676fca0c9b9423e5c94ff80b0c60c6aa90219620200e92c6975320543` |
| `checks/native64-stage/native-negatives-summary.json` | `de5ba6e4e025d6f64cb426828efb736af66e6733ee19aa5e93cadf25dafe4538` |
| `checks/native64-stage/mixed-negatives-001/result.json` | `e0a7dc701f1fd09f59a3b03f81b8a338df74d7670b639b66be1371c4dc264116` |
| `checks/native64-stage/affected-regressions/execution-001.json` | `d8cfbfa785392312d7d72e026119e05c87e04f43fdd3bb676ee64cfc3f8b2f98` |
| `checks/native64-stage/independent-accepted-gates-audit-001.json` | `7d9cc46205c0d189ccda3a1f0195493fed29fee4f5337fcf46d283890d568b05` |
| `checks/accepted-native-v22-source/manifest.json` | `625d408c5bed6fef9bf8c511d847250a0fc88bb3dd656b1dbfb0804e6f70342b` |

## 18. Uniform partition refinement and delegate metadata dependencies

The completed profile22 campaign009 repeats the entire original inventory and
independently retains the same 387 eligible source-body union. Full-width native
semantics are accepted by execution, but those changes alone did not increase
this grouped compilation count. Generic/layout operations, raw constant data,
static interfaces, comparer construction and Object fallback remain real edges.

Campaign010 deterministically bisects **every** failed multi-root partition,
retains every one of the 1,436 roots exactly once, and reuses immutable accepted
units under identical frozen tools. It does not remove roots or change source
IL. All 209 resulting partitions finish: 79 accept, 130 fail, and 510 requested
roots accept. The independent physical union is 731 bodies, of which 562 belong
to the source PE: **556 eligible source methods and six excluded resource
getters**. The audit checks all 454 emitted module files. This increase measures
previously hidden supported roots under the same compiler, not 169 newly
implemented methods. No batch target executes; counts from parent/child runs
are never added together.

Nineteen smaller partitions expose a previously hidden descriptor dependency
omission. Their 27 unreferenced helper rows are all actual delegate.invoke
members of owned delegate TypeDefs; all have zero dependency edges, and none of
these 19 artifacts has a DelegateExpression. Deleting the declarations would be
wrong: Consumer emits each delegate descriptor using its actual Invoke signature,
and Runtime uses that descriptor for construction and invocation ABI checks.
The type itself is therefore a semantic consumer even without a call expression.

The Producer now records the exact delegate TypeDef-to-Invoke Signature and
RuntimeAbi edges with type metadata origins. The independent Verifier reconstructs
the pinned physical delegate and unique Runtime Invoke, validates ownership and
catalog role, and requires both edges and their metadata origin. The existing
unreferenced-helper rejection is unchanged. Runtime and Consumer bytes are
unchanged; no fictitious call or original managed body is added.

A fresh publication of the original four ordinary delegate roots still matches
all 36 CLR observations in both outputs: 29 bodies generated, 28 invoked, zero
LINQ-source credit. A fresh version of the original failed partition134 retains
all 16 original roots and now admits/emits all of them, with 30 total bodies and
zero target executions. Two rehashed controls independently remove the type's
Signature or RuntimeAbi edge while retaining four actual Invoke calls and eight
call-site dependencies; both reject specifically for the missing delegate
metadata obligation. Incidental calls cannot substitute for the type edge.

Prepared campaign011 was stopped before any unit execution after this common
omission was identified; it receives no coverage credit. Campaign012 freshly
processes all 1,436 original roots on the repaired frozen compiler, using 409
uniform deterministic partitions of at most four roots. All finish: 250 accept,
159 fail and 851 requested roots accept. Independent physical joining yields
1,105 original bodies, including 921 from the source PE: **915 eligible official
source bodies and six excluded SR adapters**. All 1,466 emitted module files
and the original complete inventory pass the independent audit. No batch target
executes. This is one frozen publication union, not a sum of earlier campaigns,
separate execution gates, duplicated generic instantiations or public BCL APIs.

An independent original-PE complexity join shows 801 non-accessors, 118 methods
with backward branches, 98 with EH regions, 94 with delegate Invoke and 176 with
interface calls. There are 39,047 original IL bytes / 16,363 instructions; 274
methods have at most five instructions, with a median of ten and maximum 278.
The features overlap and include real compiler-generated iterator/closure bodies.
They establish nontrivial static source coverage, not actual invocation, dynamic
branch coverage or support for every future generic instantiation.

The complete failures contain no recurrence of the unreferenced-delegate helper
error. Their first rejection stages are 154 Producer and five Verifier outcomes.
Original constrained/static calls, primitive/Object contracts, CoreCLR pointer
closures, static RVA data and non-scalar layout remain concrete boundaries.
One actual Verifier failure also identifies a missing `unmanaged` generic flag:
raw `struct,new()` flags alone cannot distinguish a real IsUnmanagedAttribute
from Nullable<T>'s otherwise matching flags. A source/metadata-verified repair
is staged for the next profile; the current admitted artifacts are unchanged.

Campaign013 uniformly bisects all 154 failed multi-root units, producing 308
fresh children and reusing 255 unchanged outcomes (250 accepted and five failed
singletons). Every original root still occurs exactly once. All 563 partitions
finish: 327 accept, 236 fail and 991 requested roots accept. Independent physical
joining yields 1,216 bodies, including 1,029 from the source PE: **1,023 eligible
official-source MethodDefs and six excluded SR adapters**. Every one of the
1,920 emitted module files passes the independent audit. **The thousand-method
compilation gate is met.** This increase of 108 over the parent uses unchanged
frozen tools and original IL, revealing supported roots hidden by partition
failures rather than adding 108 individual implementations.

The final original-PE classification finds 907 non-accessors, 131 methods with
backward branches, 122 with EH regions, 108 with delegate Invoke and 206 with
interface calls. It comprises 43,696 IL bytes / 18,396 instructions; 290 methods
have at most five instructions, with median ten and maximum 278. Feature axes
overlap; 391 methods or owners carry an actual CompilerGenerated attribute.
Neither these static features nor the 1,023 count imply executed branches,
complete LINQ, a single accepted whole-LINQ bundle or 1,023 public target APIs.
The full candidate inventory includes 1,430 eligible source definitions, so the
remaining original roots and their concrete first failures remain explicit.

Core22 is retained as accepted frozen evidence. Static-interface changes now
enter profile23 integration, reusing the same compiler and public C03. The
ordinary CLR30 and original InfiniteSequence CLR24 fixtures are precompiled
oracle evidence only until real Korda gates pass. NativeAOT-backed comparer
construction and RVA-backed readonly spans remain unimplemented proposals.

| Exact evidence under the research root | SHA-256 |
| --- | --- |
| `scale-prep/campaign-009/summary.json` | `0b6fd3a0eca401667bbdeefde7576c801b2018a5dd7d98d9adab740906fa4bae` |
| `checks/campaign-009-independent-audit.json` | `bea5e95804b4f13c154d65c2d2cf1782ad2164d538e0555ccf5992ee84eca3d0` |
| `scale-prep/campaign-010/summary.json` | `c0d25f4ba9424bfb91c377671fcae6c35cb3636ce2d8356272e52433f5bd2ab1` |
| `checks/campaign-010-independent-audit.json` | `c7bed5a37019612671a344256b9c3867b89b16541679afe907602d390a18ee86` |
| `checks/delegate-catalog-stage/audit-001.json` | `a2578c99d9842f588639d0a3408843adef5d007e7f0547bb7ed08af835cb1297` |
| `checks/delegate-catalog-stage/js-001/summary.json` | `291deba73c497c593f2a1bdfb3878a7ed2e682590b3a64d55a46f1ceaac24aa7` |
| `checks/delegate-catalog-stage/representative-001/units/0134/result.json` | `30a8647c51fca8476a289841d53c7d36196ae7775ea914c5c279b021ca898fc9` |
| `checks/delegate-catalog-stage/negatives-001/result.json` | `3f1eaeb9e8a29685969e40da893836e37fde59826d6f0c97bef88193ce2b1f03` |
| `scale-prep/campaign-012/summary.json` | `64dfc51e9fa9ed0d08be8099e9809c1719ec47c78088a351f04a393f81c07de0` |
| `checks/campaign-012-independent-audit.json` | `35544c8d73c7d9e7f9914efaeae25c84948f38b136ebf1b2cd25ce8d251c9b12` |
| `checks/source-complexity-stage/campaign-012.json` | `b53436bbebf8bbdfb649e53acc4bbab4b38e4a382c7574bb580ab0ce02cda769` |
| `checks/accepted-delegate-metadata-v22-source/manifest.json` | `f188c9b45e8a5229e980e85b3e721a1548e7b2ed5a0423847ad504500d660671` |
| `scale-prep/campaign-013/summary.json` | `8e4f15c083d4b696871c1b1a04fe5596b41a544f88ee1eb28d10271250e96456` |
| `checks/campaign-013-independent-audit.json` | `1cee8406b252ddd361db55bb39f0930eaefe18f88ef3aba407aa3caec7ea3e98` |
| `checks/source-complexity-stage/campaign-013.json` | `8b971c2af4ef8f54d1e1e898ac314a9986aef76162e06d1c6ba98325b2937612` |


## 19. Static interface dispatch through the same compiler

Profile23 extends the retained constrained-call path, demanded-slot fixed point,
primitive metadata ownership and common Runtime; public C03 remains 0.2. Original
constrained-prefix/static-call IL keeps its exact interface MethodDef and type
context with a null Receiver. Actual static/static MethodImpl rows select original
managed target bodies. No operator-name substitute or second compiler is added.
Primitive owners keep PrimitiveShape while exposing their actual interface graph
for metadata selection. This does not allow raw scalars as interface object values
or implement primitive instance fields. Method arguments bind by ordinal to the
target's own MVAR identity; required cctors and every target's write/borrow
summaries remain in the same independently reconstructed closure.

The initial supported domain requires a unique selected raw implementation row
whose complete owner view equals the constrained type. Selected inherited bodies,
missing/ambiguous rows, unproved ref-like/ref-return domains and default-interface
fallback explicitly refuse. An independently imported default declaration body
cannot become a fallback. Open generic acceptance is limited to the verified
linked type domain; future types require relinking/reverification.

The newly exposed generic metadata omission is also repaired. Original
IBinaryIntegerParseAndFormatInfo<TSelf> has raw flags 24 and an actual CoreLib
IsUnmanagedAttribute; Nullable<T> has the same raw flags but no such attribute.
Producer now projects the flag from exact attribute identity, and Verifier's
previous FullName-only attribute recognition is tightened to the same actual
CoreLib identity independently. No struct/new-to-unmanaged inference is made.

### Actual ordinary and original-source execution

Both fresh gates pass on the same deployed profile23 tools on their first
canonical attempt. Their expected observations were written before CLR execution;
the prior compiled PEs, cases and CLR results remain unchanged.

| Same-chain gate, per ordinary/compact output | Complete CLR matches | Generated / invoked methods | Source generated / invoked / contexts |
| --- | ---: | ---: | ---: |
| Ordinary static interface, two SDK-reference assemblies | 30/30 | 30 / 26 | 0 / 0 / 0 |
| Original InfiniteSequence, int/long/ordinary struct | 24/24 | 20 / 15 | 9 / 7 / 21 |

The ordinary gate covers explicit implementations with same-named decoys,
reference and value implementing types, method generic parameters, shared nested
references with value copies, separate PerType<int/long> static state and cctors,
original Int32/Int64 operators, and exception/call/finally order. Its 138 Int32
observations and original case order are independently compared end to end.

The original source gate keeps the complete InfiniteSequence/local factory/
iterator path. It enumerates the same source twice and covers zero, single and
multiple items, zero/negative steps, Int32/Int64 wraparound, values beyond 2^53,
and struct Current copies. All 488 Int32 observations match. Original Int32,
Int64 and ordinary First addition bodies are each invoked 50 times per output.
The seven invoked source MethodDefs are the public entry, local factory, iterator
constructor, Dispose, MoveNext, generic Current and generic GetEnumerator, each
in three closed contexts. The two original ThrowHelper methods are generated but
uninvoked; null branches are preserved. This is not full IEnumerator family or
9/9 source execution coverage.

Independent auditing rereads fixed PE metadata and IL: 17 ordinary-publication
and five source-publication static implementation projections, plus four and one
original prefix/call sites, have exact owner and VAR/MVAR identities. Canonical,
proof, publication hashes, physical provenance and complete expected/CLR/both-JS
observations agree. No target is rerun by the audit.

A separate composition check merges all 28 original entries from these two
positive gates and the Native64/instance-constrained regressions into one request.
It retains 189 distinct PE inputs and all five source-family rules; duplicate
input paths are deduplicated only after exact byte checks. Producer, Verifier
and Consumer all pass on the same frozen core, generating 96 distinct physical
methods (nine source methods), ten modules and twenty JS files. No entry or
declared type is removed to pass. This establishes combined compilation in one
declaration domain; it executes no target and does not rerun or claim 945 combined
behavioral cases. The separate whole-source attempt preserves the complete
accepted source set from campaign014; its result is recorded below.

Twelve freshly rehashed semantic mutations all reject: ignored prefix, forged
receiver, same-named wrong implementation, missing primitive row, wrong method
or owner generic context, forged primitive interface view, missing target cctor,
missing target body or slot signature dependency, and removed/forged Unmanaged
metadata. These are semantic failures, not invalid hashes or protocol guards.

Affected Native64 and instance-constrained gates reuse their exact original
PEs/cases/oracles and freshly pass all five stages: 863/863 and 28/28 in each
output. Generated/invoked bodies remain 26/26 and 23/23, with 29 contexts each.
Full values, exceptions and order match; there is no new CLR run or BCL-source
credit. No unrelated full historical suite is repeated.

### A real next boundary: generic numeric conversions

A further ordinary selector-Sum fixture passes all 16 CLR expectations, including
checked positive/negative overflow, selector exception order, cleanup and null
source/selector. Its one canonical attempt stops in Producer, with no Verifier
or JS credit. The exact chain reaches original source Sum (0x06000114), generic
Sum (0x06000119), actual Int32.CreateChecked (0x06001813) and
Int32.TryConvertFromChecked (0x0600182d) at IL41. Pinned original PE bytes show
unbox.any System.Double followed by conv.ovf.i4 in that complete 379-byte body.
Static interface dispatch has reached the real numeric target; checked
floating-to-integral conversion is the next unsupported common operation.
An int-to-int test input does not authorize deleting other original generic
conversion branches. Later branches were not admitted or executed, so fixing
this first failure alone would not establish Sum support.

### Fresh thousand-method replay and the composition boundary

Campaign014 completes all 563 unchanged partitions and all 1,436 original roots
on profile23, with zero reused outcomes. Producer, Verifier and Consumer accept
353 partitions; 210 retain their actual first failure. The independent join
finds 1,309 physical bodies, including 1,084 source bodies: **1,078 eligible
official-source/compiler-generated methods plus six resource adapters**. It
checks all 2,076 emitted module files and 1,043 accepted requested roots.
Compared with campaign013, 55 source bodies are added and none lost; 26 previously
failed partitions accept, and none of the old accepted partitions regresses.

The original-IL complexity join finds 959 non-accessors, 149 methods with
backward branches, 137 with EH regions, 116 with delegate Invoke calls, 222 with
interface calls and 189 with byref opcodes. The bodies total 47,751 IL bytes and
19,957 instructions; 320 contain at most five instructions. These figures describe
the exact admitted source union, not runtime coverage, public API counts or a
complete LINQ bundle. Batch target executions remain zero.

A separate single-publication attempt uses all 1,084 source bodies as BodyRoots,
including the six adapters, and keeps the original 184 PE inputs and five family
rules. Producer stops at original Any (0600000a, IL70) reaching
AppendPrepend1Iterator.TryGetFirst (060001e2, IL22): normal out-bool ldind.u1 is
incorrectly rejected as observable byte reinterpretation. There is no Verifier
or generated-output credit for that attempt. This demonstrates why partitioned
union counts cannot substitute for combined closure integration. The original
failure is retained while the common typed-indirect rule is repaired.

| Exact evidence under the research root | SHA-256 |
| --- | --- |
| `checks/static-abstract-stage/deployed-001.json` | `5f77aca2c0d8cc092edec87fae0a633ff0ecf351b45060bbcc0d65569de86dc5` |
| `checks/static-abstract-stage/js-001/summary.json` | `c7d59f172401f8357bc989a8c7a67b71d92c5252fbcaad464bd72af188bf8db8` |
| `checks/static-abstract-stage/linq-sequence-acceptance/js-001/summary.json` | `db5b18fa796525a1fcda2982a83b1ecfbaefc233a9e14f3916fe92420b6af33c` |
| `checks/static-abstract-stage/negatives-001/result.json` | `2cced9f9c4995960349df11d81325611d99211bb678552dfb8bb105a809b00ff` |
| `checks/static-abstract-stage/artifact-audit-001.json` | `86a685fee4ee70c339c5d2aed54651f7aa0e4d5c5b6228e9439a893b42726217` |
| `checks/static-abstract-stage/affected-regressions/summary.json` | `823bc6207fb2d08df5b31910269d5ddb9bef8a13183894b1f3cef2cd6ae6b353` |
| `checks/static-abstract-stage/linq-sum-acceptance/manifest-001.json` | `07cda45ae0e078f3b0a2c24d9ca39f64365dd594a01a11f3a32867615c25a813` |
| `checks/static-abstract-stage/linq-sum-acceptance/producer-001/producer-failure.json` | `06e09bb80854a1247bfab62a2403fe5fba4d7a31e995b1eba5004f7d39fa40b9` |
| `checks/static-abstract-stage/linq-sum-acceptance/boundary-metadata-001.json` | `825f2e4984fd5b7b688545e653e8538e0b5c261e3b9d65df3f7968452ead9143` |
| `checks/static-abstract-stage/joint-closure/result.json` | `51739cfbf68dcedbc33b168ca662ebc0afbd9ee79256f9a77f748e65fff4836e` |
| `checks/static-abstract-stage/joint-closure/artifact-check.json` | `b86e1ec94f68cfec5a39c072b963949caec220f215593b119edad4b20a941f38` |
| `checks/accepted-static-interface-v23-source/manifest.json` | `e4deb4891fbec2b95e84b95f0f237653515ba9a308921fe0327db2d35898570b` |


## 20. Typed Boolean indirect reads and the next composition defect

The first 1,084-root combined attempt exposes a Producer guard that accepted
ldind.u1 for Byte but incorrectly refused an actual Boolean pointee. Profile24
adds Boolean to that exact allow-set. Existing logical Load(Boolean), Read|Throw,
borrow provenance/permissions/liveness, exception dependencies and Boolean-to-CLI
Int32 normalization remain unchanged. The independent Verifier already checks
that physical opcode/pointee combination. No Runtime semantic change, method-name
mapping or observable byte view of another referent is introduced.

Six ordinary roots with four Boolean combinations pass all 24 cases in both JS
outputs, including 200 integer observations. All 18 generated ordinary bodies
execute. They cover ref/out/in, local/field/array aliases, struct-copy isolation
with shared reference fields, cross-DLL ref/readonly-ref returns, and writes
visible across throw/finally/catch order. Expected observations precede CLR
calibration; actual PE IL contains six ldind.u1 sites.

A separate SDK-reference consumer calls unchanged original LINQ Any/First with
Append/Prepend and an ordinary enumerable. All 24 cases and 768 integer
observations match CLR in both outputs. It generates 69 bodies and invokes 32;
source figures are 43 generated, 13 invoked, 24 closed contexts. Empty, default
values, multiple elements and MoveNext/Current/Dispose exceptions retain complete
observable order. Original TryGetFirst (060001e2) executes 48 times per output,
24 with Int32 and 24 with Boolean; every case executes it twice. Independent
artifact inspection rereads its original IL22 ldind.u1 and confirms logical
Boolean Load(Read|Throw) followed by CLI Int32 normalization. This is actual
source execution, not a claim that all 43 generated source bodies execute.

The identical 1,084-root request then advances beyond that first refusal and
stops at a different integration defect: MaxInteger<T> (06000094, IL82) causes
Double.op_GreaterThanOrEqual (0600115a, IL2) to be imported. The original method
requires T : struct, IBinaryInteger<T>; Double is not a valid candidate. Static
demands were merged by slot MethodDef and considered matching interface rows
without each original call site's complete generic constraints. Both Producer
closure and independent verification require that domain correction; adding
floating comparison support would not repair the false dependency selection.
The failed joint attempt remains recorded separately from the accepted Boolean
gates. No combined thousand-method publication is claimed from either attempt.
Four independently rehashed Boolean mutations reject on pointee type, Read,
Throw and required exception dependency. Two original-IL int/struct observable
ldind.u1 controls still reject in Producer; no Verifier or target execution
credit is assigned to those pre-canonical refusals.

| Exact profile24 evidence under the research root | SHA-256 |
| --- | --- |
| `checks/boolean-indirect-stage/positive-gates-001.json` | `e4d0c0243d6f6393470bca32f1162c2cbaa607296c86bf1d761885d66f8028ec` |
| `checks/boolean-indirect-stage/linq-first-acceptance/artifact-audit-001.json` | `2e10d77244bc7d3cc5b12965a90b4ef32c4ff9f6f01e04b1a6cef66650befcda` |
| `checks/boolean-indirect-stage/review/independent-evidence-001.json` | `f4b906183afb415e7d1570e130b7c74b891804e841d705144de61b558afb35ba` |
| `checks/accepted-boolean-indirect-v24-source/manifest.json` | `079afa846a6cee71e7c12e5c252c6aabc7e1a5b03cc01e3203945c5c50833650` |


## 21. Per-site static constraint domains and ordinary empty values

Profile25 retains each original static constrained call site, its complete slot
view, actual formal owner/ordinal and caller/offset. Producer and independent
Verifier separately unify candidates with that view and check every bound formal's
special/type constraints, including recursively bound owner/method formals.
Call-site, receiver and slot variables have separate instantiation namespaces.
Only proven-incompatible candidates are excluded; unresolved open relations stay
conservative or hit an explicit finite-profile refusal. Global implementation
rows are the union of legal site domains. Each site's borrow summaries and cctor
dependencies retain that site's domain and original IL origin. There is no
allocation/trace-based pruning or new dynamic generic-instantiation authority.

The first new ordinary gate stops before that analysis on a real empty-struct
metadata limitation. Its original PE remains unchanged. The common layout rule
now admits ordinary non-runtime-owned, non-ref-like component structs with
Sequential/Pack0/Size1, no actual instance fields and no InlineArray. Size1 is
preserved as physical metadata; the existing zero-field logical copy is reused.
A related static inspection identifies nominal member ownership: Type.Fields
must include all imported owned fields, while TypeLayout.Fields contains the
complete ordered instance layout only. Static fields keep original ownership,
types, readonly flags and per-closed-type initialization. This does not enable
arbitrary padding, Explicit layout, struct sizeof or byte reinterpretation.

With those common fixes, the same six-root ordinary corpus passes **24/24** in
both outputs, all 33 generated methods execute, and all 112 integer observations
match the prior CLR. Its eight real constrained sites cover struct/class/new,
self-referential interface bounds, owner VAR and method MVAR, cross-owner
constraints, and a loose site that legitimately permits all eight declared user
types. Double remains declared through an original Register<Double> MethodSpec,
but is correctly excluded from MaxInteger's IBinaryInteger domain.

An independent raw-PE/C03 audit checks each site's initializer set and original
IL offset. A compilation-only comparison removes the loose entry while retaining
the same PEs and declared candidate types: 27 bodies are generated, with the two
incompatible slot implementations excluded and the six required implementations
and cctors retained. This comparison runs no target or new CLR and does not
prune the separate 1,084-source-root gate. Unbound owner relations explicitly
retain conservative candidates; the audit does not claim complete existential
generic solving.

Six freshly rehashed semantic mutations reject: a removed physical generic
constraint, a substituted VAR/MVAR owner, a required implementation row, one
site's cctor edge while retaining another site's edge to the same initializer,
forged Size2, and a static field forged into the instance layout. Required-field
ownership checks remain active. Original static-interface30 and
InfiniteSequence24 pass fresh affected gates in both outputs, using unchanged
old PEs/cases/CLR observations and no additional source-method credit.

A separate empty-value corpus passes **8/8** in both outputs, all nine generated
methods execute, and 80 integer observations match CLR. It checks generic
default/Echo, arrays, fields, ref stores, independent closed-generic static state,
boxing identity, unboxing and nominal Empty<Int32>/Empty<Int64> type tests.

The same 1,084 source roots, 184 PEs and five families are then attempted together.
The old MaxInteger/Double false dependency is passed. The actual next refusal is
source MoveNext (06000441, IL113) reaching Double.op_LessThanOrEqual (06001159,
IL2 cgt.un). Independent PE evidence identifies the source owner as Sequence's
DecrementingIterator, constrained by INumber<T>; Double genuinely satisfies
that constraint. This is a floating unordered-comparison gap. Both operands'
original interface row and operator IL are verified; neither a failed constraint
check nor deletion of the source root can resolve it. No combined publication
or thousand-method execution credit is assigned to this failed attempt.

| Exact profile25 evidence under the research root | SHA-256 |
| --- | --- |
| `checks/static-constraint-stage/artifact-audit-002.json` | `0d7ec2a93f13be4d7d7c010ac0722cf1d0945afb38896d6bdef8ce979e994192` |
| `checks/static-constraint-stage/negatives-001/result.json` | `308ae043d6bf5644b7f65e42c559e466be4610d69dd2bd11a313df42614eff08` |
| `checks/static-constraint-stage/floating-boundary-metadata-001.json` | `2422ab0a1c5466407ffdcfa33854b4396545463f0685f406ea9fb4f8b0084e7e` |
| `checks/accepted-static-constraint-v25-source/manifest.json` | `0257865561000fed0b7d833271c7cbe164db10140d96a2dd360cbee5a601d7ae` |


## 22. Same-width floating unordered comparisons

Profile26 imports original Single/Single and Double/Double cgt.un as
LogicalNot(LessOrEqual), and clt.un as LogicalNot(GreaterOrEqual). Existing
public C03 comparison, Boolean negation and CLI Int32 normalization preserve
unordered NaN behavior. Producer captures each original operand once, in order;
Verifier independently reconstructs the opcode, exact same-width types and
original operand lineage from pinned PE bytes. Integer/native/reference rules
remain separate. Consumer changes only the research-profile guard; the shared
Runtime is byte-identical to accepted profile25. Public C03 remains 0.2.

The first ordinary attempt writes canonical IR but fails when its diagnostic
physical ledger tries to serialize a boxed nonfinite floating number as strict
JSON. That failed attempt and its exact unaccepted source are retained. All
Single/Double ledger operands now use width plus fixed-width hexadecimal bits,
including finite values and both zero signs. Strict JSON is retained. The ledger
does not become verification authority: Verifier still reads original PE IL
bytes and compares public FloatingConstant width/bits directly.

The unchanged two-assembly ordinary corpus then passes **344/344** in both JS
outputs: 169 Single pairs, 169 Double pairs and six evaluation-order cases.
Each pair observes direct C# and generic IComparisonOperators comparisons for
all six relational/equality operators. Values include NaN, infinities, signed
zeros, minimum subnormals, extrema and adjacent representable values. Expected
integer observations are fixed before CLR using the encoded IEEE ordering,
NaN and zero rules. Each output matches all **4,152** integer observations,
generates 38 managed bodies and actually invokes 26 in 29 closed contexts.

Independent artifact review joins 26 raw floating constants to public C03 and
the lossless ledger, eight actual static call sites, 24 physical MethodImpl rows,
238 proof artifacts and every generated module. Twelve original Single/Double
comparison bodies are actually invoked. Per output, Single <= and Double >=
each execute 175 times; the other ten execute 169 times each. Every one of the
six side-effect cases observes four comparisons with left-then-right trace12
and exactly one evaluation per operand. This is actual generic numeric dispatch,
not an inferred consequence of ordinary comparisons.

Four fresh mutations recompute all canonical hashes and then reject semantically:
inclusive-to-strict comparison, missing LogicalNot, swapped original captured
operands and a Single load forged as Double. Actual rules are
VALUE_COMPARISON_OPCODE, VALUE_FLOAT_UNORDERED_COMPLEMENT,
VALUE_NODE_TYPE_AND_ORIGIN and LOAD_TYPE. No target executes for these controls.

The identical 1,084-root, 184-PE, five-family request now advances beyond the
original floating refusal. Producer stops after 33.420 seconds at
CONSTRAINED_INSTANCE_PROFILE: original IntersectByIterator.MoveNext (060004cf,
IL108) reaches CoreLib HashSet<T>.Remove (0600a3cd). Its IL71 constrained VAR0 /
IL77 Object.GetHashCode call hits the current blanket Object-fallback guard.
That guard does not prove every closed receiver needs boxing: an actual value
override must receive its original location, a reference receiver its loaded
object, and only a selected base fallback a copied box carrier. This is a new
recorded combined-closure frontier, not a successful publication. Verifier/Consumer and
targets do not run for that request. Reuse the already retained Object-constrained
and primitive-instance research for the next integration; keep all source roots.

Mixed raw floating widths, observable NaN payload identity, checked floating
conversions and complete floating arithmetic remain outside this gate. The
separate selector-Sum failure is not resolved by comparison support. No new
eligible LINQ MethodDef count is assigned: campaign014 remains the last completed
and independently audited batch, with 1,078 eligible definitions.

| Exact profile26 evidence under the research root | SHA-256 |
| --- | --- |
| `checks/floating-comparison-stage/gate-002/result.json` | `09cc5e8d38bf7ed1279b1b58772ad8da8be1276d911b0201d1aeadbb72c2cdf1` |
| `checks/floating-comparison-stage/artifact-audit-002.json` | `eb417bc2faa3038364a04c593b9651277414e7e404a2a11bbc2756111e74ffa4` |
| `checks/floating-comparison-stage/negatives-001/result.json` | `1703984baa258058c2911dc23b2bbddc17b19582655874f251b8c273866db581` |
| `checks/static-abstract-stage/whole-source-closure/profile26-retry/result.json` | `30a3b9ee8eeb02e860c913630263eb49d186bd7d1b1771e3e7706f0a0a8d6d07` |
| `checks/accepted-float-comparison-v26-source/manifest.json` | `5e7235c04d7464af2e412f4b541889dec01ea6515e46bc2e87496823224701d3` |

## 23. Primitive instance storage and actual Object hash dispatch

Profile27 continues the same Producer, independent Verifier, public C03 0.2
Consumer and shared Runtime. A scalar remains the original CoreLib-owned
PrimitiveShape; it does not acquire a second DefinedShape or a raw-field layout.
Original instance IL receives a ManagedRef of that exact scalar. The original
Int32, Int64 and Char GetHashCode bodies therefore execute through ordinary typed
indirect reads and integer operations, without method-specific hash replacements.
Their actual instance bodies contain one, two and two indirect reads respectively.

Receiver representation is independent of value-copy/layout classification.
Producer uses the managed-instance category in original stack inference, This,
direct calls and borrow summaries. Verifier separately checks the physical
IsValueType receiver, public node category/type, original operand lineage and
complete target write summaries. Consumer emits the exact primitive metadata
even for direct-only instance declarations. Runtime obtains readonly and slot
facts through the same metadata lookup used for ordinary values; its normal
location rights, liveness and call-frame rules remain active.

Owned scalar metadata is required for actual primitive receiver evidence in
original MethodSpec/TypeSpec top-level arguments, concrete constrained operands
and box tokens. Producer and Verifier reconstruct this requirement separately.
An ordinary scalar parameter, return value or temporary does not itself assert
an instance receiver. Actual direct interfaces and demanded physical MethodImpl
or GetBaseDefinition rows remain complete. Static and instance rows share the
existing closure and dependencies; no execution-trace pruning is introduced.

The newly admitted Object declaration is the exact original GetHashCode slot.
Resolve its actual target before adapting storage:

| Resolved receiver/target | Required representation |
| --- | --- |
| Reference T | Load the object from its original typed cell, then perform callvirt's null check on that object. |
| Actual value/scalar override | Pass its original managed location; preserve original readonly restrictions and IL defensive copies. |
| Existing box, actual value override | Pass the original box payload location, retaining the box's identity and isolation from the pre-box value. |
| Existing reference/box, reference-owned base target | Pass the original carrier, not its payload location. |
| Unboxed value requiring a base fallback | Still requires a separate proved copy/allocation and default-value-hash contract; this profile does not supply it. |

The original Object.GetHashCode managed body remains in the closure. Its actual
RuntimeHelpers.GetHashCode(Object) MethodDef maps to the precise
`korda.platform.bcl/runtime.identity-hash/1` platform role through the ordinary
RuntimeAbi, full signature, effects and source pin checks. A per-Runtime WeakMap
assigns stable Int32 values to branded managed reference/box carriers; null returns
zero. It does not invoke a virtual override or hash object fields. Cross-process
numeric equality and collision freedom are not part of this contract. Primitive
semantic hashes continue through their original managed methods.

### Ordinary execution, independent controls and retained boundaries

The unchanged SDK-reference two-DLL corpus has 13 roots and **45/45 complete
CLR observations per JS output**, comprising 268 integer observations. All
**35 generated MethodDefs execute**, in 47 closed contexts. Each output invokes
Int32.GetHashCode 22 times, Int64 and Char GetHashCode 18 times each, and the
original Object body four times. The identity leaf executes twenty times.
Mutable value, base-class and derived overrides execute 26, three and five times;
the hidden same-name method is not emitted as a slot implementation.

The reproducible input groups are:

| Ordinary entry group | Inputs | Decisive observation |
| --- | --- | --- |
| MutableRef, ReadonlyValue, BoxedObject, BoxedInterface | Each uses seeds -7, 0, 11 | Value override adds three, increments a shared reference counter and records trace digit 3. Original ref writes back; in-T uses the original ldobj/local defensive copy; a box changes its payload but not the pre-box value. |
| ClassDispatch | Modes 0, 1, 2 | Derived override adds five and returns value+200; base override adds two and returns value+100. A hidden method adding 1000 and returning -700 is never the Object slot. |
| NullAndThrowOrder | Modes 0–3 | Receiver/argument evaluations append 1/2 exactly once; override, finally and catch append 3/4/5-or-6. Expected traces are 1245, 1234, 12346 and 12346. |
| MutableFailure | Success/failure | Preserve mutation and the shared reference write before an actual thrown exception; finally precedes catch. |
| PrimitiveInt32 | MinValue, -1, 0, 1, MaxValue, 0x89abcdef | Direct, constrained and existing-box calls return the original signed Int32 value. |
| PrimitiveInt64 | MinValue, MaxValue, 0x0020000000000001, 0x1234567887654321, -0x0020000000000001, 0 | Direct, constrained and boxed original methods fold the exact two 32-bit words; values above 2^53 remain exact. |
| PrimitiveChar | 0, 0x41, 0x7fff, 0x8000, 0xffff, 0xd800 | Original repeated-word hash, original Char storage and boxed nominal identity agree. |
| PrimitiveLocations | Seeds -9, 5 | Array-element alias and in/ref scalar calls preserve the actual current cell value. |
| IdentityStability, IdentityBypassesOverride | Each uses seeds -2, 7 | Compare same-carrier hash relationships and null zero; identity lookup performs no virtual mutation before the explicit ordinary override call. |

Independent Runtime review found that an existing array-interface whitelist also
intercepted an Object-owned virtual fallback. Restrict that whitelist to an actual
interface owner. A separate unchanged two-DLL array gate then passes **2/2**
observations in both outputs, fourteen integers, with all three generated bodies
invoked. It observes empty/nonempty arrays, aliases, unchanged contents, the
original Object body and the identity leaf. Neither gate is added to the LINQ
source-method union.

The independent artifact audit joins pinned raw PE bodies, seven exact Object
slot rows, three physical constrained sites, primitive typed This/indirect reads,
all emitted modules and every complete CLR/JS record. It reexecutes no target.
The first audit script incorrectly counted scalar temporary reloads sharing an
IL origin as additional indirect reads; that failed audit and its source are
retained. The corrected audit selects the actual ManagedRef operand and verifies
the original 1/2/2 reads. Compiler, fixture and execution artifacts did not change.

Five newly rehashed controls reject semantically: primitive This changed to Value
(`THIS_TYPE`), omitted primitive owner-to-override body dependency
(`STATIC_DISPATCH_MISSING_DEPENDENCY`), an override row changed to the original
Object base (`DISPATCH_EXACT_PHYSICAL_SLOT_ROW`), omitted identity-leaf RuntimeAbi
(`MISSING_DEPENDENCY`) and removed in-T ldobj copy (`LOAD_TYPE`). No invalid target
executes and no hash/profile failure earns semantic credit.

Affected original instance-constrained **28/28** and primitive-static **221/221**
cases pass both outputs using their unchanged PEs, cases and CLR observations.
The first static-regression request omitted its original second DLL and failed
provider resolution; round002 restores that exact input. This is retained
orchestration failure, not a changed compiler or an old-result reuse claim.

Two further ordinary two-DLL gates retain explicit current failures. Default
value/hidden-value/nested-copy cases match their six CLR expectations, but Producer
refuses the actual ValueType.GetHashCode body. Boolean's two CLR cases likewise
remain refused because its real primitive initializer contract is not integrated.
Their Verifier, Consumer and JS stages do not run. String, Enum, Nullable/ref-like
hash domains, arbitrary scalar fields and implicit boxed base fallback also remain
outside this accepted gate. Do not describe identity hashing as default value
hashing or the three primitive bodies as complete primitive support.

### Unchanged combined request and continuation

The original **1,084 source roots, 184 PEs and five families** are retried with
profile27. After 32.360 seconds Producer refuses `SIZEOF_SCALAR_PROFILE` at
CoreLib System.Numerics.Vector<T>.get_Count, MethodDef 0600abc9, IL5. The original
chain is source ToArray0600012a IL18 → iterator ToArray060002c1 IL25 →
FillIncrementing060000e0 IL21 → Vector<T>.Count. The pinned getter IL is
`284d15002bfe1cbf09001bfe1c0400001b5b2a`, including two original sizeof operands.
This passes the prior blanket Object-constrained scan boundary; it does not
establish a successful HashSet closure, complete dispatch fixed point or combined
publication. Verifier, Consumer and target execution do not run for this request.
The last completed audited batch is still campaign014/profile23, with 1,078
eligible source bodies; no new batch count is inferred.

Continue by resolving the exact Vector/sizeof platform contract, the preserved
default-value layout/boxing work and primitive initialization. Existing checked
floating conversion, comparer construction and RVA gates remain separate.
Use the retained physical inputs and mature source rules; do not delete source
roots, fabricate a SIMD width or develop a second compiler.

The accepted source/deployed-tool checkpoint selects 133 files under
`checks/accepted-scalar-instance-v27-source`. It is the same maintained compiler,
not another implementation. Reproduction uses `checks/rebuild-tools.py`, the
ordinary two-DLL fixtures under `checks/constrained-object-stage/fixture`, and
`checks/run-gate.py`; actual execution retains `checks/offline/no-network`.
The five-control script is `run-semantic-negatives.py` in that stage. The exact
unchanged-root coordinator is under `whole-source-closure/profile27-retry`.
External SDK, Node and Babel dependencies retain their prior fixed versions.

| Exact profile27 evidence under the research root | SHA-256 |
| --- | --- |
| `checks/constrained-object-stage/gate-001/result.json` | `03d518d391688d6bcebe0821db4dc2fbeda8f077806d2dda03ded3481fc37323` |
| `checks/constrained-object-stage/array-acceptance/gate-001/result.json` | `7a98bec32e9cbb7a5bd676fb49b8bbd8c7a11570b553032af9d7035ce10dafaa` |
| `checks/constrained-object-stage/fixture/artifact-audit-main-002.json` | `6b78dd7de55ab19274fc433defa48d8876bd0fc95590d7cc66bb5095700a3005` |
| `checks/constrained-object-stage/fixture/artifact-audit-array-001.json` | `9510bdf20c7ba17eefec92af7a91a33abf9476b2b7efc7813d14e9888f041c00` |
| `checks/constrained-object-stage/negatives-001/result.json` | `4fb26269859d7739e5ae4cc9fde5bb427dd5a8b15c1df3ecfe2641c1b555485b` |
| `checks/static-abstract-stage/whole-source-closure/profile27-retry/result.json` | `23819e027fc368db6b5cc0c798fb4b82c5ca54448a0271d0e88ff98c5ef78d2f` |
| `checks/accepted-scalar-instance-v27-source/manifest.json` | `32cf2427f2c19156c1e71a7b17600601f6e912bca1da719a43f0c089ed66dac9` |

## 24. Owned scalar fields and actual type-initialization triggers

Profile28 continues the retained compiler and public C03 0.2. It integrates the
preserved Boolean-initializer boundary from section 23 and three related common
obligations: strict value-instance invocation, direct instance constructors and
ordinary static field address formation. These reuse the existing initializer
state machine and original IL; no per-fixture initialization helper is introduced.

### Physical ownership, dependencies and execution order

An exact CoreLib-owned PrimitiveShape may now own its actual static FieldDefs and
managed `.cctor`. Producer imports original static field signatures and flags,
sorts them by physical token, and emits field-to-owner and caller-to-owner
TypeShape edges. Verifier separately reconstructs those facts, BeforeFieldInit,
the unique original static constructor and its owner link. Scalar instance fields
and constructors remain outside this extension; admitting a static field does not
establish a primitive byte layout. Boolean.TrueString/FalseString are initialized
by their original two readonly stores, not by platform field literals.

The shared initialization predicate and Runtime entry points apply these rules:

| Original operation | Initialization obligation |
| --- | --- |
| Static method, actual instance constructor or value-instance method on a strict owner | Initialize the exact selected method owner before its body. |
| Virtual/constrained call selecting a value-owned target | Retain the real slot target and its own strict initializer dependency at the original caller/IL site. |
| Ordinary static field read/write/address | Initialize its exact closed owner at field address formation, including `ldsflda` whose resulting ref is never read. |
| BFI method call without a static field access | Retain the chosen lazy policy; the call alone does not initialize that owner. |
| Reference instance method or mere default value construction | Do not invent a strict initialization trigger. |

Producer's `ComponentInitialization` centralizes the invocation predicate.
`ComponentDispatchContext` closes actual instance-target initializer edges using
original metadata. Verifier's `ComponentInstanceInitialization` independently
derives that target set from physical MethodImpl/GetBaseDefinition rows. Its
per-site framework check rejects a header-origin dependency even when the correct
initializer body exists elsewhere. Ordinary component callvirt retains conservative
TypeInitialization effects; direct value calls and ordinary static field locations
retain their actual initialization/Throw obligations. The original readonly-store,
borrow, liveness and exceptional-cleanup checks remain active. Legacy profile13
rules are not broadened by the component-only effect amendment.

The shared Runtime calls `ensureInitialized` for the actual strict owner before
the selected body, and for ordinary static fields in `fieldLocation`, rather than
waiting for a later load/store. Closed generic owners have separate storage and
initialization state. Existing running/ready/failed states handle same-owner
reentry, successful single execution and cached failure. A managed initializer
failure finishes its cleanup before exposing a TypeInitializationException with
the original inner exception. Repeated access reuses that failed exception state.
No automatic base/interface traversal is added: a real base `.ctor` call triggers
that base's own obligation. This gate does not validate threads, Workers or
cross-Runtime shared initialization.

### Exact observation leaves and retained failure domains

The first main gate genuinely stops at original Exception.get_InnerException,
MethodDef 0600051d IL1, because its `_innerException` field is platform-owned.
That Producer failure is retained. Two exact base Exception getter mappings expose
the existing managed exception model through `exception.inner-exception` and
`exception.message`. They require the original owner, MethodDef, full signature,
modifiers and flags independently in Producer and Verifier. A derived override
remains a real managed slot target, not a same-name platform mapping.

The private exception record retains an authoritative managed String carrier.
A nonnull constructor message preserves its original reference, including empty
strings. Runtime-created exceptions retain the explicitly constructed message.
Both getters perform their original null-receiver check. Unknown parameterless or
explicit-null default messages remain undefined in this bounded model; their
getter fails `EXCEPTION_MESSAGE_DEFAULT_PROFILE` instead of returning the prior
empty diagnostic placeholder. This is an outstanding valid-input domain, not a
semantic rejection control or complete Exception.Message acceptance.

Static inspection also joins original String.op_Equality060008d1 to
String.Equals060008cf, EqualsHelper060008b2 and GetRawStringDataAsUInt80600090b,
whose subsequent chain needs raw String storage. This is a physical dependency
inspection, not another claimed executed failure. Only exact static
String.Equals(String,String) receives the `string.equals-ordinal` platform role.
The branded UTF16 representation provides null-aware ordinal content equality,
including embedded NUL and unpaired surrogates, without normalization or case
folding. The original operator remains managed IL and retains its exact RuntimeAbi
dependency. Instance, Object and StringComparison overloads receive no new grant.
All three roles use the existing catalog and ABI 0.3; public C03 is unchanged.

### Frozen ordinary cases and independent observations

The main ordinary two-DLL fixture has seven roots and expected integer observations
written before its CLR run. A single Runtime per output retains state across the
ordered cases, matching the original CLR process. Reverse Boolean order is a
separate fresh Runtime. The main corpus preserves the following explicit groups:

| Group | Cases | Decisive observations |
| --- | ---: | --- |
| BooleanState | 2 | Original readonly String fields, original typed Boolean hash and repeat state. |
| StrictInstance | 6 | Concrete constrained, generic constrained and existing-box calls, each first/repeat. |
| StrictDirect | 2 | Actual nonvirtual value-instance call before any static field read. |
| StaticAddress | 4 | Normal and throwing initializer, first/repeat; Ignore(ref field) never reads the referent. |
| FailedInitialization | 2 | Cached outer/inner identity and initializer cleanup on repeated accesses. |
| ReentrantOwners | 4 | A-first/B-first cycles in different closed types, plus repeats. |
| ClosedGenericState | 2 | Separate exact closed-owner state. |

Final revision002 passes the following gates in **both ordinary and compact JS**.
These are separate corpora, not an additive MethodDef or branch-coverage claim.

| Gate | Complete matching cases | Integer observations | Generated / invoked managed MethodDefs |
| --- | ---: | ---: | ---: |
| Main initialization | 22 | 196 | 30 / 29 |
| Reverse Boolean state | 2 | 46 | 5 / 5 |
| Unchanged prior Boolean hash fixture | 2 | 10 | 4 / 3 |
| Exception observation | 4 | 200 | 6 / 6 |
| Ordinal equality and constructor order | 12 | 209 | 10 / 10 |

Main execution reaches 39 closed contexts and exactly fourteen `.cctor` invocations:
Boolean once, StrictValue across four closed owners, one normal address owner,
one throwing address owner, one failing state owner, two each of CycleA/CycleB,
and two generic-state owners. Original Object.GetHashCode is the sole generated
main body not invoked. The independent raw-PE/artifact audit checks all 32 physical
fixture MethodDefs, both constrained sites, actual static fields and original
initializer stores, per-IL initializer edges, every output module and full CLR/JS
records. No target is rerun by that audit.

The four exception cases preserve dynamic TypeInitializationException message
content and reference identity through `new Exception(text, inner)`, repeated
getters, explicit empty messages and null-receiver cleanup. The twelve supplement
cases include null/null, null/empty, case, NUL, unpaired-surrogate and composed/
decomposed comparisons; an equal dynamic/literal String pair with different
references; and constructor order. The latter observes Derived initializer 1,
Base initializer 2, Base body 3 and Derived body 4, then only trace34 on repeat.
Original newobj and base-constructor call sites remain in the generated bodies.

Two additional valid-input gates preserve actual limitations. Parameterless and
explicit-null Exception.Message each have one complete 50-integer CLR oracle.
Producer, Verifier and Consumer pass, then **each JS variant executes the one case
and fails** with `EXCEPTION_MESSAGE_DEFAULT_PROFILE`. The mismatch and hostFailure
records remain; neither gate is counted as accepted or as zero target execution.

Affected original receiver45, constrained28 and static-interface30 pass both
outputs on this exact final revision, using unchanged prior PEs, cases and CLR
oracles. Their generated/invoked MethodDef counts are respectively 35/35, 23/23
and 30/26. These selected regressions cover the changed invocation/initializer
paths without replaying unrelated historical campaigns.

Seven distinct rehashed controls reject semantically: missing BFI field initializer
edge (MISSING_DEPENDENCY); actual value target edge moved to a method header
(FRAMEWORK_SITE_INITIALIZER_DEPENDENCY); removed direct-call initialization effect
(VALUE_PHYSICAL_CALL_EFFECTS); removed static-address initialization/Throw effects
(VALUE_STATIC_FIELD_INITIALIZATION_EFFECTS); forged primitive BFI metadata
(PRIMITIVE_MEMBER_OWNER_METADATA); initializer link changed to a real instance
method (FRAMEWORK_REQUIRED_PHYSICAL_INITIALIZER); and removed ordinal-leaf RuntimeAbi
(MISSING_DEPENDENCY). They use eight Verifier attempts and execute no invalid target.

Preserved research failures remain separate from compiler acceptance. Fixture001
incorrectly expected a direct hash call where Roslyn emitted constrained callvirt;
fixture002 adds a real nonvirtual call without dropping the earlier cases. The
initial artifact-audit paths for reverse/hash did not match their actual directories;
corrected audits read unchanged target artifacts. Negative driver002 expected a
later rule for control six and stopped INCOMPLETE after the real earlier semantic
rejection. Driver003 corrects only that expectation and runs controls six/seven;
control six's canonical bytes are identical across both attempts. The combined
index records each original failure, mutation, hash, phase, rule and contribution.

### Unchanged scale frontier and recovery

The same **1,084 roots, 184 PEs and five families** are retried on final profile28.
Producer stops after 28.666 seconds at the same SIZEOF_SCALAR_PROFILE in original
Vector<T>.get_Count0600abc9 IL5, through ToArray0600012a IL18 → iterator
ToArray060002c1 IL25 → FillIncrementing060000e0 IL21. No later stage or target
executes, and no root is removed. Campaign014/profile23 remains the last completed
audited batch: **1,078 eligible source MethodDefs plus six separately classified
resource adapters**, with zero batch target executions. This initialization
increment grants no new combined-publication or source-count claim.

The next shared work retains the pinned original Vector/Scalar/Span algorithms
and needs an explicit platform size/storage contract, exact hardware capability
and bounded live byte views. A proposed software width is not an observed CLR
width or an accepted generic sizeof rule. Default value hashing, wider layout,
checked floating conversions, comparer construction, RVA and default exception
messages remain distinct open work.

The accepted source/deployed-tool snapshot is
`checks/accepted-initialization-v28-source`, selecting 135 files from the same
maintained implementation. Its manifest joins final revision002 gates and their
independent audits. Reproduction retains `checks/rebuild-tools.py`, the original
two-DLL inputs under `checks/initialization-stage/fixture`, `checks/run-gate.py`
and the stage's semantic-control runner. Every compiler/target execution uses
`checks/offline/no-network`; external SDK, Node and Babel pins are unchanged.

| Exact profile28 evidence under the research root | SHA-256 |
| --- | --- |
| `checks/initialization-stage/gate-002/result.json` | `86f5bc90a65afd6dcc95c11b73b5d29c51622fd7ca67dff5b6b1871ef64de289` |
| `checks/initialization-stage/fixture/artifact-audit-main-002.json` | `ed018a0642808df970758da7a6accb88a11bc67e57fc215a1a9946907c5987f8` |
| `checks/initialization-stage/exception-observation/gate-002/result.json` | `5bf7f77f4ad06352964b7574677d93a560eee11e96af2bd97c128d89ffa85dfe` |
| `checks/initialization-stage/supplement/gate-002/result.json` | `8f08718f552eca9dd9ad8a811804a971436cf38142b26362e457c6e93df9cec4` |
| `checks/initialization-stage/fixture/artifact-audit-additional-002.json` | `5aa777b1968e2f27691e88325d478d62220dfb6df99f8e0b127656971fe830d6` |
| `checks/initialization-stage/semantic-controls-index-002-003.json` | `e30d8c17179d00e9822ee3b6e9332c4520ad571c80fd3e158e4285b838f78be3` |
| `checks/static-abstract-stage/whole-source-closure/profile28-retry/result.json` | `712f629963866fc8ea6b218903b8dd606a07d6b49c77ed6e031fed0a496f8e71` |
| `checks/accepted-initialization-v28-source/manifest.json` | `7c9e44d4f2a12a3bef7de573be5d32d49f87fc3b8f1ae2a1306287635e25774e` |

## 25. Explicit software Vector size and capability queries

Profile29 resolves the preceding Count frontier with an explicit platform size
contract, preserving the same compiler and public C03 0.2. The chosen pure-JS
policy is **16-byte Vector width, hardware acceleration false, fixed native64**.
This is a named target choice included in the profile/Runtime hashes; it is not
an inference from one Linux CPU or permission for general struct/generic sizeof.

Two exact original CoreLib MethodDefs supply the low-level seams:

| Physical query | Exact signature / source body | Execution policy |
| --- | --- | --- |
| Vector.get_IsHardwareAccelerated, 0600aa3f, owner 02000ac6 | `000002`; self-call placeholder `283faa00062a` | `vector.hardware-accelerated` returns false. |
| Vector<T>.get_Count, 0600abc9, owner 02000acf | `000008`; original supported-domain check and two sizeof operands | `vector.count` returns 16 divided by the admitted element width, or throws NotSupportedException. |

Both are public static SpecialName/HideBySig getters, flags 0x896, ImplFlags 0,
with no parameters or return modifiers. Their owners are BFI and have no `.cctor`.
Vector<T>'s actual owner formal, GenericParam 2a000406, has ordinal 0, flags 0 and no
constraints. The compiled ordinary wrappers therefore impose no extra struct
constraint; String/Object are legal static invocations whose Count rejects at
Runtime. Producer and independent Verifier reconstruct the complete physical
identity, signature, owner binder and flags separately. Verifier additionally
checks the exact pinned getter IL. A same-named method or different binder cannot
acquire the role.

The two version 1 roles use the existing `korda.platform.bcl` catalog and ABI 0.3,
with conservative platform effects, source/implementation pins and RuntimeAbi
dependencies. Count supports precisely Byte/SByte, Int16/UInt16, Int32/UInt32,
Int64/UInt64, NativeInt/NativeUInt, Single/Double. Boolean/Char have scalar sizes
but are outside the Vector element domain. The actual original Count callers
carry NotSupportedException TypeShape and RuntimeAbi at each original IL site;
an otherwise correct method-header edge does not discharge that obligation.
The existing scalar `sizeOf` function and Producer/Verifier sizeof admission stay
unchanged. Original Vector<T>.IsSupported (0600abcb) and Scalar<T>.IsSupported (06004a78)
remain managed IL, including Scalar's real twelve-type short-circuit algorithm.

### Calibrated CLR configurations and unchanged ordinary inputs

One ordinary two-DLL fixture contains seven physical MethodDefs and two roots.
Its 22 fixed cases have **462 complete Int32 observations**, written before CLR
execution. Twelve cases cover every supported scalar type. Ten retain Boolean,
Char, Half, Int128, UInt128, Decimal, enum, ordinary struct, String and Object.
Each case observes support and hardware queries before/after four Count calls:
direct and cross-DLL, each first/repeat, with explicit catch and finally traces.

Two fresh CLR processes use the same PEs and independent prewritten rules:

| Configuration | Actual observation | Oracle role |
| --- | --- | --- |
| Default environment | 32-byte Vector, hardware=true; all 22 type/exception/order invariants pass | Record the host-specific width; do not make it the JS constant. |
| DOTNET_EnableHWIntrinsic=0 | 16-byte Vector, hardware=false; all 22 complete literal expectations pass | Exact comparison oracle for the software target. |

The configuration evidence is pinned to official Runtime commit
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`: CLRConfig reads the DOTNET-prefixed
setting, EEConfig tests EnableHWIntrinsic against zero, and JitHost consumes that
same configuration. The complete selected source files and Git blob hashes are
retained with the fixture. These are 44 CLR root executions across two processes,
not 44 software-target cases or a claim about every hardware configuration.

The final round002 canonical gate passes **22/22 in each ordinary and compact JS
output**. All **9 generated managed MethodDefs execute**, in **135 closed contexts**.
Seven bodies are the ordinary fixture/library; two are the original IsSupported
bodies. Count and hardware each execute 88 times as Runtime members, with
`hasManagedBody=false`. The original PE ManagedIl header and ledger indication
that physical IL exists do not make either platform leaf a generated original
body. Both original IsSupported bodies also execute 88 times per output; their
type-equality leaf executes 792 times, matching the original short-circuit order.

Per output, Count has 48 successful queries and 40 captured NotSupportedExceptions.
All 88 finally traces are complete: 48 success traces 1235 and 40 rejection traces 1245.
Every case's complete array of 21 integers matches its CLR oracle. Runtime finishes
ready, with no active call/EH frame, barrier, handler or pending transfer and zero
host operations. Its 728 EH events are events, not an exception count. Method,
context, query, case and integer-observation totals remain separate measurements.

### Independent verification and corrected research attempts

The independent artifact audit reads the fixed PE, both ordinary PEs, actual
C03, physical bindings, every emitted output and complete records. It verifies
both bodyless platform members, the two retained original bodies, all 24 Scalar
typeof operations and 12 type-equality calls, generic namespace/ordinal bindings,
and Count's two actual caller sites: Operations.Count IL 0 and Capture IL 15.
The corresponding exception TypeShape/RuntimeAbi origins match those exact sites.
No target is reexecuted by this audit.

Static review found one candidate001 gap before the main Vector gate: Count uses
`Arg_TypeNotSupported`, but the resource-table verifier initially ran only when
SR.InternalGetResourceString appeared in the bundle. Final build002 also triggers
that verifier from the independently identified physical Count member. It does
not trust a transported role name, add a phantom SR body, or change original SR
initialization. The independent audit parses the original embedded resource
payload directly: **200,636 bytes and 1,459 String entries**, all exactly equal to
the Runtime source and published Runtime tables. This gate contains no SR lookup
method. The verified control-flow/source pins establish the hook path; there is
no claim of a separate dynamic hook-hit counter.

The complete 137-file source/deployed checkpoint for candidate001 is preserved before this
correction. Its affected initialization gate with 22 cases passed both outputs; build002
changes only the Verifier resource trigger. That earlier gate is not described
as a fresh execution under the final Verifier binary.

Four distinct rehashed semantic controls reject: Count's open owner formal changed
to Int32 (PLATFORM_OPEN_TYPE_BINDER); missing Count RuntimeAbi (MISSING_DEPENDENCY);
exception edges moved to a header (PLATFORM_VECTOR_EXCEPTION_SITE_DEPENDENCY); and
a managed body attached to the Count platform declaration
(PLATFORM_MEMBER_PHYSICAL_DEFINITION). They total **five Verifier attempts**, with
three accepted controls from negatives-001 and the fourth from negatives-002. The
first driver's fourth expectation named a later Dispatch rule, so it retained
INCOMPLETE despite a real earlier physical-definition semantic rejection. Only
that expected rule/comment changed. The fourth canonical mutation is byte-identical
on retry; the previous three controls and the compiler are not rerun or altered.

A separate resource-mutation preparation receives **zero semantic credit**.
Its isolated Runtime copy conflicts with the existing trusted Runtime path
requirement. After static confirmation, no canonicalizer, Verifier, Consumer or
target is run for it; its mutation is explicitly unhashed. Neither the fixed
Runtime nor the guard is modified, and no unobserved rejection is claimed.

### Actual next closure frontier and recovery

The unchanged **1,084 BodyRoots, 184 PEs and five families** are retried on final
profile29, with 560 frozen pin records. Producer advances beyond Count and stops
after 30.603 seconds at MANAGED_MEMORY/BORROW_INTRINSIC_BOUNDARY:
ToArray (0600012a) IL 18 → iterator ToArray (060002c1) IL 25 → FillIncrementing (060000e0)
IL 34 → Vector<T>.get_Indices (0600abca) IL 7 → Unsafe.SkipInit (06008289). No Verifier,
Consumer or target executes for this combined request. No root or branch is
removed, including the vector branch guarded by hardware=false.

The next work is the exact SkipInit intrinsic's storage-preserving out contract,
followed by owned Vector storage and controlled lane/byte views. The fixed
SkipInit PE IL is `730f1d00067a`, an allocation/throw placeholder, not a portable
no-op body to import. Its signature is `10010101101e00`. Count acceptance grants
no general Unsafe, RawFloat, bitcast, arithmetic or layout capability. The last
complete audited batch remains campaign014/profile23 with 1,078 eligible source
MethodDefs plus six separately classified resource adapters and zero batch target
executions. No new source-method count or combined publication is assigned.

The accepted checkpoint `checks/accepted-vector-size-v29-source` contains 137 exact
source/deployed files. Reuse the original software cases/CLR oracle and both DLLs
under `checks/vector-size-stage/fixture`; `checks/run-gate.py` uses round002.
The stage's negative runner, immutable per-attempt copies and combined index retain
the actual rule order. The whole-root coordinator is under profile29-retry.
All compiler and target execution remains within `checks/offline/no-network`.

| Exact profile29 evidence under the research root | SHA-256 |
| --- | --- |
| `checks/vector-size-stage/fixture/handoff-001.json` | `121da17e02021062e0e56b2a5645c6aad45cc742014d053c329e1d2a5cc0a2b2` |
| `checks/vector-size-stage/gate-002/result.json` | `ed40526af9e1c12488081f896e2b46d84ddef0f5692897c21ee45affc6e01413` |
| `checks/vector-size-stage/fixture/artifact-audit-002.json` | `9d9c594f41109a883aa9a9d6c29ff399a27512fd3f0855470243814a29e758fb` |
| `checks/vector-size-stage/independent-core-review-002.json` | `7690792c1fbcce50697859638670a700c1ecb4566b41a9aae4b874ed44de7a0c` |
| `checks/vector-size-stage/semantic-controls-index-001-002.json` | `89e0a2e5558654000e7816f37bf47ff8702a64939489478ea90dff3b94221b5e` |
| `checks/vector-size-stage/resource-negative-001/result.json` | `4ee665d92a13e18e7b3a959b51d1c532cdb45664dbe883b5ce921d386e15a097` |
| `checks/static-abstract-stage/whole-source-closure/profile29-retry/result.json` | `60a04e2f9e43016d8e1d431d3efcfa823a80e51823372056aeefe8e2d841faed` |
| `checks/accepted-vector-size-v29-source/manifest.json` | `5d44e865d45a1f95562d4376d9939d333a234494d99eb6a6017a7646c0f3435a` |

## 26. Exact SkipInit no-write intrinsic

Profile30 extends the same retained compiler with the exact physical
`Unsafe.SkipInit<T>(out T)` platform role `borrow.skip-init`. Public C03 stays
0.2; there is no replacement managed body or general Unsafe admission. The
original caller algorithms remain ordinary IL. Existing initialized scalar,
reference, value and admitted ref-like cells keep their values, identity and
embedded borrows after the call.

### Physical declaration and source authority

The fixed CoreLib owner is Unsafe TypeDef `0200079f`, flags `00100181`, BFI with
no initializer. SkipInit is MethodDef `06008289`, flags `0096`, implementation
flags `0100`, raw signature `10010101101e00`. Its single parameter is the exact
Out `!!0&`, with no default, modifiers or explicit scoped/unscoped marker. The
method-owned generic formal `2a001197` has ordinal zero, flags 32 (allows
ref-like types) and no constraints. Producer and independent Verifier check the
physical owner, declaration, binder, signature and original body. Verifier also
checks the exact Intrinsic and NonVersionable attributes.

The original IL `730f1d00067a` constructs PlatformNotSupportedException and
throws. It is a placeholder, not a portable ret body. Fixed official Unsafe.cs
and the JIT importercalls.cpp show the actual intrinsic behavior: preserve the
argument's evaluation effects, then return void without touching the referent.
Both complete source blobs match the release commit deae2e32 and the VMR build
commit 297acf930 recorded by the actual assembly. The read-only contract records
those immutable sources and their hashes; no reconstructed managed body is used.

The existing platform authority, version 1, ABI 0.3, source pin and conservative
Read/Write/Allocate/Throw/TypeInitialization effect envelope remain. That envelope
is an upper bound, not a claim that SkipInit writes. The original declaration
retains its physical ManagedIl provenance but has a null public body and a Runtime
wrapper. Its calls do not count as generated or invoked managed MethodDefs.

### Address evaluation, permissions and borrow state

Normal call validation requires the precise closed referent, a branded writable
location and an active owner frame. The intrinsic then returns void. It performs
no read, write, default initialization, value copy, escape or address retention.
A valid typed null or existing legal one-past handle is accepted without a load.
Address formation is still evaluated once in original order; its side effects,
throws and strict static initializer obligations remain at their original IL
sites. Only the intrinsic's blanket null/bounds dependencies are omitted. Its
Signature and RuntimeAbi edges remain required.

Producer records the writable-address precondition in RequiredWrites without
adding a Writes state delta. Verifier independently reconstructs Out permission
from original IL before its no-state-change summary. Formal/local/external cells
and embedded Span borrows therefore survive generic cross-assembly calls. The
existing readonly AsRef bridge grants Ref ABI binding, not writable Out access.
Unknown, wrong-type, readonly or expired-frame handles retain their existing
rejection rules. No unspecified CLR storage is read to demonstrate this contract.

### Actual positive and negative evidence

A fresh ordinary two-DLL fixture retains seven roots, fifteen physical fixture
MethodDefs and sixteen original SkipInit call sites. Its thirteen complete
expected records were written before compilation. One CLR process executes all
thirteen cases and matches all 147 integer observations without changing the
expectations. Ordinary and compact JavaScript each match the same full records.

| Observation | Accepted result per JS output |
| --- | --- |
| Root cases / Int32 observations | 13 / 147, zero mismatches |
| Generated / invoked managed MethodDefs | 21 / 18 |
| Invoked closed contexts | 24 |
| Exact SkipInit platform invocations | 44; no managed body |
| StrictStorage / FailedStorage initializer invocations | 1 / 1 |
| EH events | 66; all frame/EH counters return to zero |

Initialized integer, Boolean, Char, wide scalar, reference/String, mixed struct
and Span cells retain values and aliases. Returned caller-owned refs and
array-backed Span values remain usable after their generic callee ends. Direct
and cross-DLL address expressions preserve mutation, throwing paths and finally
order. Static field address formation runs the initializer before the leaf;
first and cached initializer failure are observed without reading that field.
Typed null and one-past references are never dereferenced by these cases.

The three generated bodies not invoked are the original Span ThrowHelpers for
ArgumentOutOfRange, ArrayTypeMismatch and IndexOutOfRange. They remain in full
closure and are not credited as executions. Independent raw-PE/output auditing
joins all physical sites, source binders, Runtime wrappers, initialization edges,
full records and counters. Its source/artifact review is distinct from rerunning
the targets. The existing array-allocation/typed-null gate is republished against
this same build and passes 21/21 per output, with twelve generated/invoked bodies.

Two additional legal ordinary C# roots retain an In/readonly helper parameter,
then pass its AsRef bridge directly to SkipInit or through the ordinary generic
Preserve(out T) wrapper. Each actual Producer run refuses BORROW_PROVENANCE for
a readonly reference passed to a writable parameter. A third separate root passes
the AsRef bridge through PreserveAndReturn(ref T), whose Ref ABI can bind it,
then pops the returned reference without dereference. That Producer run refuses
at the interprocedural RequireWrite propagation point in ThroughRef. This
independently exercises the callee's inner Out requirement, rather than another
immediate Out-argument rejection. The two-root and single-root runs each retain
151 unchanged pin records. Together they are three request/Producer attempts,
zero Verifier/target executions and three profile permission refusals; they are
separate from the four rehashed independent-Verifier semantic controls below.

Four distinct semantic controls are each freshly canonicalized and checked by
the independent Verifier. All four reject semantically in one attempt each:

| Rehashed mutation | Actual Verifier rule |
| --- | --- |
| Change Out to Ref, including the catalog signature | PHYSICAL_PARAMETER_SIGNATURE |
| Remove the physical allow-ref-like flag from the formal schema | PHYSICAL_GENERIC_PARAMETER |
| Remove the original SkipInit call's RuntimeAbi edge | MISSING_DEPENDENCY |
| Attach a real same-CoreLib Void donor body to the platform declaration | PLATFORM_MEMBER_PHYSICAL_DEFINITION |

The runner retains the input mutation, canonical bytes, actual rejection phase
and stack, commands and logs. All 605 frozen pin records remain unchanged. There
are four canonicalizations and four Verifier attempts, no driver correction,
Consumer/publication or invalid-target execution. These new controls are not
relabelled historical Vector or readonly-Out evidence.

### Whole-source frontier and recovery

The actual profile30 retry keeps the exact same 1,084 roots, 184 physical PEs,
five provider families and 560 frozen pin records. Producer runs 34.957 seconds,
passes SkipInit and stops at another BORROW_INTRINSIC_BOUNDARY:
ToArray `0600012a` IL18 → iterator ToArray `060002c1` IL25 →
FillIncrementing `060000e0` IL73 → Vector<T>.CopyTo `0600abf1` IL36 →
Unsafe.WriteUnaligned<Vector<T>> `06008280`. There is no later stage or target
execution and no combined publication. The last complete campaign remains
profile23/campaign014 with 1,078 eligible original/source-generated MethodDefs
and six separately classified resource adapters; this retry adds no method credit.

The next integration reuses the existing live typed byte-view design and R3-L18
alias/access-width findings. Original storage identity, little-endian access
width, bounds, writable rights, frame lifetime and raw floating payloads must be
preserved before the original Vector copy path is admitted. General aggregate
layout, arbitrary addresses and unrelated Unsafe operations remain separate.
The exact old private implementation was not recovered in the current workspace;
retained formal design is reusable evidence, not a claim of live integrated code.

The accepted checkpoint `checks/accepted-skip-init-v30-source` contains 137 exact
source and deployed-tool files, plus fourteen evidence pins. The original 102-file
source candidate and 137-file built candidate are also retained. All positive,
negative and whole-source runs use build001 without an intervening core change.
Reproduction retains `checks/rebuild-tools.py`, the ordinary two-DLL sources under
`checks/skip-init-stage/fixture`, `checks/run-gate.py`, the exact rehashed control
runner and both permission-control coordinators. Every compiler/CLR/JS execution
uses `checks/offline/no-network`. Copying or restoring this checkpoint adds no
execution, method-count or acceptance credit.

| Decisive artifact | SHA256 |
| --- | --- |
| `checks/skip-init-stage/read-only-contract-001.json` | `a1bd0cd8578f61fc0ff4963cc21c5adb7f93604055c676956205b43c785340f4` |
| `checks/skip-init-stage/physical-contract-001.json` | `d30477966c3c45d5bfdaaa8de36e0a5f5c55cb0face115e0c0e991287a0ba66b` |
| `checks/skip-init-stage/fixture/handoff-001.json` | `4999ddabd242e3f6ded566f9c860232b2120cb7d64d8997220a9c71066ddd988` |
| `checks/skip-init-stage/gate-001/result.json` | `6b63db77490e04537c5dfd7402dacf2555f595249b3725d985def22a39f5ea22` |
| `checks/skip-init-stage/fixture/artifact-audit-001.json` | `2b672962bd5d4880aa1aab6f94afa8c97560c9f52fb569e08818c45a26c7bc3d` |
| `checks/skip-init-stage/independent-core-review-001.json` | `4105cfe4ce391efa12ec0ea0f185154551b6e895f9aa0d096aafdb9bac02fa5c` |
| `checks/skip-init-stage/semantic-controls-index-001.json` | `0a203e8367ff48d1c61f49cb39859737618d5d2f6b2ec005f0a7fe939d8dc665` |
| `checks/skip-init-stage/readonly-out-controls-001/result.json` | `4d5877625742c628394699b5fe0023a81268865b9137826839fc8f33b35add42` |
| `checks/skip-init-stage/readonly-summary-control-001/result.json` | `ba947c69cb9e99955b0288b2ffecda1877956a17be66b619a9acfe3cc1716c92` |
| `checks/static-abstract-stage/whole-source-closure/profile30-retry/result.json` | `0afd5133d52589ff3b6e8fa4a12eac3a0b627ef84fa3f96a60f88582172c7c8a` |
| `checks/accepted-skip-init-v30-source/manifest.json` | `3c4eda4d178dd122380e99d608325534077363efbc850e57ac34fde0d690b332` |


## 27. Live owned byte views, software Vector storage and raw floating values

Profile31 continues the retained Producer, independent Verifier, Consumer/Babel
and common Runtime through public C03 0.2. It integrates the live typed byte-view
algorithm already specified in runtime semantics and R3-L18, while preserving
the distinction between historical research and the newly executed compiler.
The old private RawFloat implementation was not recovered; its old 359-input and
nineteen-publication counts are not assigned to this integration.

The original CoreLib remains SHA256
`44c059630500c14dff53fea4d8f9fa7b52bc4a2311787ec04d9ec631cfdf1974`, MVID
`c12b3b25-0721-492f-92ae-ae6f3dce20c4`. The immutable physical report reads its
MethodDef, Param, GenericParam, CustomAttribute, FieldDef and layout tables.

### Exact storage contracts and original managed algorithms

| Exact physical definition | Original token | Admitted role / parameter fact |
| --- | --- | --- |
| Unsafe.As<TFrom,TTo>(ref TFrom) | 06008267 | borrow.as; Ref input and Ref result |
| Unsafe.ReadUnaligned<T>(scoped ref readonly Byte) | 0600827e | borrow.read-unaligned; RefReadOnly plus physical scoped marker |
| Unsafe.WriteUnaligned<T>(ref Byte,T) | 06008280 | borrow.write-unaligned; Ref destination, not Out |
| Vector.SetElementUnsafe<T>(in Vector<T>,Int32,T) | 0600ab54 | vector.set-element-unsafe; original In ABI and actual writable capability |

The three Unsafe definitions retain flags0096/Impl0100, actual method-owned
formals with flags32/no constraints, complete raw signatures and exact original
throwing placeholder IL. Their pointer overloads are different definitions and
remain excluded. The setter retains flags0093/Impl0100, its unconstrained
flags0 formal, readonly parameter metadata and original AsRef/As/Add/store IL.
Independent physical matching also checks the real attribute constructor
identities. These catalog entries use the existing platform authority, version1,
ABI0.3 and conservative effects; their public bodies are null and their
invocations are Runtime calls, never generated-original-body credit.

Original Vector constructors, Create loops, indices, GetElementUnsafe, indexers,
WithElement, CopyTo and scalar algorithms remain in the ordinary managed-body
queue. The setter is a low-level storage operation, not an algorithm port or a
hardware-branch deletion. No additional compiler, selected-root trimming or
synthetic per-method JavaScript algorithm is introduced.

A closed byte codec admits exactly SByte, Byte, Int16, UInt16, Int32, UInt32,
Int64, UInt64, NativeInt, NativeUInt, Char, Single and Double. Boolean remains a
logical scalar and is not a raw-byte codec. Exact software Vector<T> uses the
existing twelve supported scalar elements, excluding Char and Boolean. The
existing identical-type As and exact InlineArray-element projection still work.
An actual generic formal is guarded by the same finite closed Runtime domain;
an arbitrary Foo<T> does not acquire byte-layout permission because it is open.
References, GC-bearing payloads, arbitrary aggregates and physical addresses
are not granted by this contract.

Vector<T> retains original TypeDef02000acf, readonly Sequential metadata, no
initializer, and exactly two readonly UInt64 fields: _00/04002308 and
_01/04002309. The original PE has no ClassLayout row or explicit FieldLayout
offsets. Public C03 therefore retains null offsets. Offsets0/8, extent16 and
little-endian order are explicit software-target codec policy, independently
of host hardware. Every original operation with a known Vector storage type
retains TypeShape and both field Signature dependencies at its original IL site;
a method-header edge does not substitute for that site.

### Live storage, permissions and raw floating bits

A view retains the original owner, typed cell getter/setter, byte coordinate,
owned extent, access type, rights and frame lifetime. An array origin uses its
actual element index times the original element width. Later Add operations use
the current access width with exact BigInt arithmetic. Repeated casts normalize
to the same owner and coordinate. Locals, fields, boxes, arrays and InlineArray
cells remain live when ordinary managed code later replaces their values.
There is no authoritative detached byte buffer.

Formation performs no referent read and does not reject a valid null or one-past
handle merely because the requested access width is larger. Actual access checks
the complete owned extent and liveness. A scalar field cannot cross into its
neighbor; array and InlineArray views use their admitted contiguous extent.
The setter additionally bounds its selected sixteen-byte Vector window even
when that view lies inside a larger array. Invalid unsafe extents are explicit
profile refusals, not fabricated range checks attributed to the release PE.

Each load encodes current intersecting cells and decodes the requested bytes.
Each store validates its incoming value, prepares all affected cells, preserves
untouched bytes, and only then commits writes. A fully replaced cell need not
read its previous bit pattern. The original address and call evaluation order,
static initialization, exceptions and finally paths remain in managed IL.

Readonly AsRef grants Ref ABI binding only. WriteUnaligned separately requires
actual writable storage, and the exact setter checks its caller's capability
before forming the original In ABI view. Producer and independent Verifier
propagate these requirements through ordinary Ref wrappers. A readonly field
address may be read, but its provenance remains readonly. The only constructor
exception requires both the exact owning type and matching static/instance
identity. A reference-free byte codec has no embedded-borrow-state delta;
that fact does not remove the real write-permission obligation.

Single and Double retain ordinary numeric values plus immutable private
width/bits carriers for raw constants and byte loads. Raw transfers, local and
field storage, arrays, argument/return copies and boxes preserve signed zero,
infinity, and signed quiet/signalling NaN payloads without a Number roundtrip.
Unary negation flips only the raw sign bit. Numeric comparisons, arithmetic and
conversions decode explicitly; ordinary numeric NaN results have no invented
payload authority. A later byte observation of such a numeric NaN refuses with
FLOAT_NUMERIC_NAN_BITS_PROFILE. Partial writes needing unknown old NaN bits
must refuse before any mutation; a full-cell overwrite does not need old bits.
This is not a general arithmetic-NaN bit-parity claim.

### Actual executable evidence and distinct controls

Both ordinary two-DLL fixtures have expected complete records written before
compilation. Primitive CLR calibration executes 38 cases; software Vector CLR
calibration executes 14 cases with DOTNET_EnableHWIntrinsic=0 and observes the
sixteen-byte/false policy for all twelve supported elements. Ordinary and compact
JavaScript independently match every full expected and CLR record.

| Corpus | Cases / Int32 observations per output | Generated / invoked MethodDefs | Invoked closed contexts |
| --- | --- | --- | --- |
| Owned primitive views and RawFloat | 38 / 1,043 | 38 / 38 | 88 |
| Software Vector storage and original algorithms | 14 / 2,346 | 136 / 52 | 316 |

The two corpora total 52 cases and 3,389 integer observations per output. Their
method/context columns are separate corpus counts, not a deduplicated union.
The 84 uninvoked Vector-closure bodies remain present and receive no execution
credit. Primitive cases include live array/local/field/box views, original-cell
versus access-width arithmetic, cross-cell unaligned and partial writes,
readonly reads, null/one-past formation, and raw Single/Double copies,
classification, negation, partial mutation and later ordinary finite writes.
Vector cases retain original constructors and loops, three CopyTo forms,
independent copies/boxing, parent-array replacement and bounds observations.

Five additional ordinary PE controls are rejected by actual Producer runs with
MANAGED_MEMORY/BORROW_PROVENANCE: direct readonly WriteUnaligned; a cross-DLL
Ref wrapper; an ordinary readonly instance field; a foreign-owner static
initializer writing a readonly static field; and a same-owner static initializer
writing an instance readonly field. All retain the actual AsRef/As/Write call
chain. There are five request/Producer attempts, zero Verifier, CLR or invalid
target executions. These permission refusals are distinct from canonical controls.

| Independently rehashed C03 mutation | Actual Verifier rule |
| --- | --- |
| Remove ReadUnaligned parameter Scoped metadata, including its catalog signature | PHYSICAL_PARAMETER_SIGNATURE |
| Forge Vector _01 physical ByteOffset as 8 instead of null | VALUE_EXACT_FIELD_ORDER_AND_METADATA |
| Replace CopyTo IL36's _01 Signature dependency origin with the method header | BYTE_VIEW_VECTOR_LAYOUT_SITE_DEPENDENCY |
| Relabel the exact WriteUnaligned helper as SkipInit | PLATFORM_MEMBER_SOURCE |

All four semantic controls reject in one Verifier attempt each, with four actual
canonicalizations and zero target executions. A separate first Vector control
runner failed before canonicalization because it incorrectly expected binary
origins for type/field metadata. That driver failure has zero semantic credit;
its logs remain immutable and the corrected runner verifies exact provider
bindings for the real non-binary metadata origins.

### Numeric-NaN storage boundary, separately executed

A third ordinary two-DLL fixture produces an unknown-payload numeric NaN through
original `ldarg.0; ldarg.0; div; ret`, with its expectations frozen before
compilation. It is a Runtime-domain test, not a CLR NaN-payload differential.
Its four roots and four scenarios make seven generated-entry calls per output:
three exact profile refusals, three subsequent managed Observe calls, and one
successful full-cell overwrite. Each ordinary/compact output records eighteen
Int32 observations, twelve generated and twelve invoked MethodDefs, and twelve
invoked closed contexts. Both output variants pass with clean frame/EH state.

| Scenario | Actual required outcome |
| --- | --- |
| ReadUnaligned after As formation over numeric NaN | Exact non-managed FLOAT_NUMERIC_NAN_BITS_PROFILE; Phase10 proves formation completed |
| Original indirect UInt64 load after As formation | Same exact refusal; Phase11 proves formation completed |
| Four-byte write at byte6 of two Double cells | Refuse before committing either cell; subsequent managed Observe retains first-cell bits 3ff0000000000000 and numeric NaN in the second |
| Eight-byte full replacement of the second Double | Succeed without reading unknown old bits; the earlier live view reads exact 7ff8123456789abc and the first cell remains unchanged |

The harness installs only the verified publication and invokes generated managed
entries. It does not call a codec directly or inject storage. Each refusal must
occur before the entry returns and must be an ordinary profile error, not a
managed CLR exception. Runtime call deltas and four original arithmetic-NaN body
calls per output are checked. There are zero CLR runs, zero arithmetic-NaN
payload-equivalence claims and zero additional canonical semantic controls.

Both Roslyn compilations succeeded once. The first pure-Python PE audit then
encountered an empty Field table that its old shared reader assumed existed.
That actual KeyError and its frozen source/DLL/logs remain retained. A separate
v2 reader treats the absent table as zero rows and completes the static audit;
there is no recompilation or compiler/target credit for that bookkeeping repair.

### Actual repairs, unchanged-input reuse and whole-source frontier

Initial source001 and deployed001 remain frozen. Primitive gate001 stopped at
the old Producer blanket readonly-field-address guard; Vector gate001 passed
admission/emission but its first ordinary target call exposed use of a legacy
module-pin field in the new Vector guard. Source002 admits readonly addresses
under existing borrow proofs, tightens the two independent readonly constructor
checks, and reads exact physical contributors from the current component module
descriptor. Both complete positive gates then pass on build002.

Five affected regression groups pass: SkipInit13, array/typed-null21,
Boolean-indirect24, Vector-query22 and initialization22. The 344-case floating
regression exposes a separate existing metadata asymmetry: a static interface
slot declaration loses an actual Boolean generic argument owner while ordinary
RequireMethod retains it. Source003 invokes the same receiver-metadata helper
before opening a slot definition; it does not promote a slot to an executable
body or weaken the independent check. Floating344 then passes a fresh full chain.
All six groups total 446 cases per output; their original PE/cases/CLR are reused.

Between deployed002 and003 only producer/Importer.cs and Producer.dll change.
Seven new Producer runs use the two positive and five successful regression
requests unchanged. Every new canonical input is byte-identical to its original
input and the independent proof's InputSha256. All 741 selected proof, Consumer,
Runtime, host, Node/Babel, generated-module and observation pins remain unchanged.
Their previous downstream evidence is therefore reused with zero new target
executions. The two primitive semantic controls and two readonly parameter
refusals retain their actual build002 provenance; they are not relabelled new
build003 executions. Other new controls retain their actual build003 provenance.

The actual profile31 whole-source retry keeps all 1,084 roots, 184 PEs, five
families and 564 frozen pins unchanged. Producer runs 30.642 seconds and reaches
IR_TYPE_VALUE/SIZEOF_SCALAR_PROFILE: source ICollectionToArray0600012b IL20 →
source CopyTo060002e4 IL22 → CoreLib Span<T>.Fill06001f67 IL14 →
SpanHelpers.Fill<T>06001fa2 IL20, at original generic sizeof. There is no later
stage, target execution or combined publication. The last complete partitioned
campaign remains profile23/campaign014: 1,078 eligible original/source-generated
LINQ MethodDefs plus six separately classified resource adapters. No profile31
whole-source method credit is added.

### Frozen acceptance and independent evidence

The accepted retained-core checkpoint is
`checks/accepted-live-byte-views-v31-source/manifest.json`: 140 files, seventeen
explicit evidence pins, and exactly the final deployed003 source/tool bytes.
Its acceptance is bounded to the positive storage gates, independently checked
controls, affected regressions and explicit unchanged-input reuse above. The
failed combined closure remains a failed combined closure.

The independent artifact audit re-reads original PEs, complete C03 inputs,
proofs, registrations and execution records. It matches all 272 primitive and
391 Vector call sites to actual original instructions and exact generic arguments,
including 31 ordinary Unsafe sites and 10 Unsafe/32 Vector sites respectively.
All thirteen known Vector storage sites retain their original type and both-field
dependencies. Twelve element contexts and original constructor/Create/CopyTo/
WithElement/GetElementUnsafe paths are matched. The 84 uninvoked Vector methods
are exactly three ThrowHelpers and 81 SR getters retained through the original
resource switch. Original GetElementUnsafe executes 840 times per Vector output;
the exact setter instead executes as a bodyless Runtime leaf 82 times.

A separate source review covers live ownership, byte coordinates, all-cell write
preparation, exact Vector windows, permission propagation and RawFloat lowering.
It records the static setter-window and readonly-constructor findings separately
from actual failed gates and the later static-slot metadata repair. The reviewer
also independently compares the seven Producer output pairs and 741 retained
pins. The dedicated NaN artifact audit independently checks every one of its
fourteen generated-entry observations across both outputs. None of these audits
adds compiler or target executions.

Two additional audit bookkeeping failures remain explicit: the first positive
artifact reader treated an integer EH event count as a list, and the first NaN
audit reader expected a command field instead of the new coordinator's argv
field. Corrected read-only readers rerun only their artifact checks. These are
not compiler failures, target failures or semantic controls.

| Decisive retained evidence | SHA256 |
| --- | --- |
| accepted31 source/tool manifest | ba6d2cf3d6315ca6478284ceb699546ba5842642fee984f485fe9749f9d98d91 |
| primitive complete gate002 | 76a6d4f0b6ad30e1c5fee370e32e83d3386c13b598df3e83775e37d27ec68300 |
| Vector complete gate002 | c2c3d2bcff511db143011c0d32a9e7228f907b3f5613a43098d584c166d57a84 |
| independent original/publication/execution audit | 738168833a9531758e1233866d83aeec54d235141a09efac6d07a66718a17d81 |
| independent source review JSON | f40fee6922362d84f59ec49261942e92daa4cd436829c8a4f0ba5cd80388d8e3 |
| seven Producer runs and unchanged downstream pins | 1f7246f1f86257e55e12d3b3d2dd63ea152a1c93bacd645528c4d8c8bdcc0813 |
| six affected regression groups, explicit reuse | dd6798935e043f2a36209b661483dc956879880928dcbd453b496c6fdf522159 |
| four distinct canonical controls | 180a703dc353d2c2530506d19004b54f983dec1a5c81b02985ef0927ad592812 |
| two readonly parameter controls | 6958bda3a91cdc66f87504e909ff6198626f02b2376685c301c38d7a3bace375 |
| three readonly field controls | 9e426a812d7835734b525e99cf86a00c2d1c57cf94a4c94da24304e1204ad045 |
| NaN boundary complete gate | 5139a36a0399c8f23a0928d2410a5d0d34d5b666b36c7922e2287ce40868d4b1 |
| NaN boundary independent artifact audit | f131d046d94b75a036ddc82ca8cefdbc6cb7b68d2e2e814c6ce9d452b9f95fa4 |
| unchanged whole-source retry result | d13f3aec3d7e6da554c47a238d9aa82b568118cd73ceec2ab232605510c844e8 |
| exact next whole-source failure | aacee1b7afa3824a23850243b643856b5c78f63441a9d9a895498e3776dce5d1 |

The next step is an independently bounded generic sizeof contract tied to the
original type operand and exact closed descriptor. Scalar size, raw-byte codec,
reference storage and general aggregate layout are separate permissions. Do not
prune the original branch or infer arbitrary layout from the generic formal.
All compiler, CLR and JavaScript executions use checks/offline/no-network.


## 28. Closed generic size queries and original managed SizeOf

Profile32 continues the same retained compiler and public C03 0.2. It resolves
the actual generic sizeof frontier without deleting the original hardware branch
or granting every closed type a physical layout. Size queries, byte codecs,
reference slots and object layouts remain separate permissions.

### Original instructions and the finite closed domain

The pinned CoreLib identity is unchanged. Original SpanHelpers.Fill<T>06001fa2
contains 862 IL bytes and 345 instructions, including twelve sizeof operations
at IL20/36/58/71/98/129/205/281/303/372/422/456. Each uses original
TypeSpec1b00002d, raw signature1e00, the actual method's MVAR0. Its scalar
fallback starts at IL565. The software hardware-acceleration result is false,
but full import must still retain the other original branches and dependencies.

Original Unsafe.SizeOf<T>06008265 is a portable seven-byte managed body:
FE1C2D00001B2A, or sizeof !!0 followed by ret. Its IL SHA256 is
c1743996b611f409b2013df3a32cd1b7dafcc7e328a4426d5f5fc4d273cdae1c.
It has signature10010008, flags0096/Impl0100, an Int32 result, no parameters,
and actual method-owned GenericParam2a001179, ordinal0, flags32, no constraints.
The independent physical checks retain owner0200079f and attrs00100181,
the original Intrinsic/NonVersionable constructor identities and complete
parameter/modifier facts. This is neither a throwing placeholder nor a new
platform catalog entry: its original body is generated and executed.

The existing C03 SizeOf type operation returns Int32 under unchecked numeric
mode with no effects. The Producer binds its original physical type operand;
the Verifier independently resolves that operand and the actual generic owner.
Runtime substitution supplies the closed descriptor. Equal ordinal numbers do
not make a type-owned VAR and a method-owned MVAR interchangeable.

| Closed descriptor | Size policy | Separate permission retained |
| --- | --- | --- |
| Fourteen scalars | Fixed existing scalar width, including Boolean1, Char2 and native64 | Boolean size grants no raw Boolean codec |
| Eight enum underlying kinds | Exact underlying scalar width | Nominal enum TypeShape and actual value__ Signature remain required |
| Managed reference slot | Eight bytes | No object sizing, object allocation or raw reference-byte permission |
| Exact software Vector<T> over twelve supported elements | Sixteen bytes | Original TypeShape/two-field metadata and the existing bounded storage policy |
| Other legal closed generic actuals | SIZEOF_CLOSED_LAYOUT_PROFILE at the actual operation | No inferred arbitrary struct, Nullable, InlineArray or ref-like layout |

A size query does not initialize its queried type. It does not materialize an
object, visit its fields or grant a byte view. Known enum and Vector operands
retain their original layout dependencies at the actual sizeof instruction.
Generic call/newobj operands independently retain the same existing declaration
and storage metadata closure at their real IL sites. This also preserves layout
evidence when a closed type reaches sizeof through an ordinary generic wrapper.
Method-header dependencies cannot replace the required operation-site edges.
An open actual formal itself is not fabricated as a TypeDef.

### Ordinary two-DLL execution and independent original-body audit

The positive fixture freezes its source, complete expected records and cases
before two Roslyn compilations. One CLR calibration process executes all 41 cases
with DOTNET_EnableHWIntrinsic=0. Both ordinary and compact outputs match every
complete CLR and expected record through the final002 retained toolchain.

| Positive corpus, per output | Actual count |
| --- | --- |
| Cases / Int32 observations | 41 / 630 |
| Generated / invoked managed MethodDefs | 10 / 10 |
| Invoked managed closed contexts | 321 |
| Closed SizeOf types | 40: fourteen scalars, eight enums, six references, twelve Vectors |
| Original Unsafe.SizeOf managed calls | 571 |
| SizeOf Runtime-leaf calls | 0 |

The forty domains use direct, repeated, cross-DLL and type-owner/method-owner
generic calls. A type-owned VAR0 and method-owned MVAR0 are tested with different
closed actuals. The extra Concrete case has genuine sizeof Vector<Int32> at
Entry.Concrete06000004 IL13. Its eight concrete C# enum sizes are folded constants,
not eight extra sizeof instructions; the original generic SizeOf<Enum> call
sites provide the enum evidence. The strict reference-type observation remains
0 before and after the first size query, then becomes1 after Touch and remains1
after another Touch/size query. SizeOf does not trigger the initializer.

The independent artifact audit reads original PE metadata and instructions,
C03, proofs, generated registrations and both complete execution records.
There are fourteen fixture MethodDefs: ten with IL and four runtime delegate
declarations. Nine fixture bodies plus the original CoreLib SizeOf body are
selected. Original PE instructions contain 72 call sites; 71 belong to selected
bodies, including sixteen physical Unsafe.SizeOf sites. The unused default
StrictReference instance constructor, original06000006 IL1 → Object..ctor,
is not selected and receives no generated or execution credit.

The audit independently checks Concrete IL13's Vector TypeShape/two field
Signatures and Concrete IL61's SizeOf<EByte> MethodBody/enum TypeShape/actual
value__ Signature. It verifies all forty closed SizeOf contexts, 571 calls,
type/method generic-owner separation, initializer counters, two EH events and
clean final frame/EH state. It adds no compiler or target executions.

### Independent semantic controls and actual unsupported-size behavior

Four independently rehashed C03 controls each reach the Verifier and reject for
the expected semantic rule. They perform four canonicalizations, four Verifier
runs, zero new Producer runs, zero negative publications and zero target runs.

| Mutation of the accepted positive input | Actual Verifier rule |
| --- | --- |
| Replace original SizeOf MVAR0 with an existing Vector VAR0 of the same ordinal but another owner | VALUE_SIZEOF_PHYSICAL_OPERAND |
| Remove actual formal flags32 consistently from public metadata | PHYSICAL_GENERIC_PARAMETER |
| Remove the actual enum value__ Signature edge at Concrete IL61 | MISSING_DEPENDENCY |
| Move Vector _01 Signature origin at Concrete IL13 to the method header | SIZEOF_LAYOUT_SITE_DEPENDENCY |

The first selector preparation incorrectly assumed Type/Field metadata had
binary origins. It failed before canonicalization or Verifier execution. The
corrected selector checks exact ProviderBindings for the real metadata origins.
That retained driver failure has zero semantic-control credit.

A separate ordinary two-DLL fixture admits six legal closed inputs: a sequential
struct, an InlineArray, Nullable<Int32>, a ref struct, Vector<Boolean> and
Vector<Char>. It calls the same original SizeOf through an ordinary generic
Measure wrapper. The wrapper writes its phase, attempts and input before SizeOf,
and would write completion/Phase99 after return. Every actual size query refuses
with the exact non-managed SIZEOF_CLOSED_LAYOUT_PROFILE. Each refusal is followed
by a generated managed Observe call; no Runtime helper is called directly.

Per ordinary/compact output this is twelve entry calls, six exact refusals,
six Observe returns and thirty Int32 observations. Four generated bodies all
execute in fourteen closed contexts; original SizeOf executes six times in six
closed contexts, with zero Runtime-leaf calls. Observe is exactly
[i,10+i,i+1,0,i], proving the pre-call mutations occurred and post-call mutations
did not. All frames/EH state are clean, with zero EH events. The independent
artifact audit recomputes the per-call managed/context deltas and checks all
seven original call sites, six closed wrapper binders and real type attributes.
There is no CLR oracle, canonical-control credit or invalid-CLR characterization
for these legal inputs. Their physical-size implementation remains open.

The two artifact audits retain their own first pure-Python failures. One assumed
the enum value__ field had token04000001 rather than deriving the actual04000003
after sentinel fields; the other had a bracket parse error. Corrected readers
use the existing immutable products only. No fixture, compiler or target rerun
is assigned to these bookkeeping repairs.

### Actual repair, affected regressions and unchanged whole-source retry

Initial source001/build001 implements generic size operations, but the first
positive gate stops at the pre-existing blanket guard against unmapped Unsafe
definitions. The physical original SizeOf body was still denied. Source002
narrows that guard using independently implemented Producer/Verifier matching
of the exact original portable definition above. Other Unsafe guards remain.
Both candidate source/deployed snapshots and the actual initial failure remain
retained; the successful positive gate uses source002/build002 throughout.

Only eleven source files differ from accepted31: nine modifications and two new
SizeOf helper files. The changes cover body import, independent value/physical
verification, portable entry admission, protocol identity and the existing
Consumer/Runtime size operation. Vector definition recognition is factored from
the same pinned storage predicate. Thirteen deployed DLL/PDB files also change;
there are no source deletions or additional compiler pipelines.

Three affected groups execute freshly on final002: primitive views38, software
Vector storage14 and Vector query22, totaling 74 cases per output. Their original
fixtures, expected records and CLR observations are reused unchanged. Their
separate generated/invoked/context counts remain 38/38/88, 136/52/316 and
9/9/135. These are regressions, not additional distinct MethodDef totals.
Unaffected prior evidence retains its actual original version.

The first whole-source attempt on candidate001 runs one Producer for 26.371
seconds and reaches MANAGED_MEMORY/BORROW_INTRINSIC_BOUNDARY at
ICollectionToArray0600012b IL20 → source CopyTo060002e4 IL22 →
Span.Fill06001f67 IL14 → SpanHelpers.Fill06001fa2 IL83 →
Unsafe.BitCast<T,Byte>0600826e. The final002 retry uses the exact same request
bytes and original path, all 1,084 roots, 184 PE inputs and five families, with
834 distinct frozen file paths. Its one Producer runs 30.741 seconds and reaches
the same category, code and complete physical chain. Diagnostic text and failure
bytes are allowed to differ across the tool revisions. Both actual failures are
preserved, with no later stage, target run or accepted combined publication.

The next helper has a real 66-byte managed fallback, not a throwing placeholder.
Its original body compares sizes and value-type classification, then uses the
existing As and ReadUnaligned primitives. Integration must retain that body and
all of its real failure/dependency paths. The generic guard diagnostic's broad
placeholder wording is not evidence about this physical body. The full original
Fill body has ten BitCast call sites, including wider Vector forms; admission of
the first site alone cannot establish complete closure. Original source defaults
and resource-dependent exception behavior retain their separate boundaries.

The last complete partitioned campaign remains profile23/campaign014: 1,078
eligible original/source-generated LINQ MethodDefs and six separately classified
resource adapters. These two whole-source attempts add no source-method or
thousand-method execution credit.

### Frozen acceptance and recovery

The accepted retained-core checkpoint is
checks/accepted-generic-sizeof-v32-source/manifest.json. Its 142 files exactly
match final deployed002. Acceptance is bounded to the positive gate, semantic
controls, affected regressions and explicit unsupported-domain behavior above.
Original inputs, unsuccessful attempts, source revisions, build tools and the
next actual whole-source failure remain recoverable. Every compiler, CLR and
JavaScript execution uses checks/offline/no-network. Snapshotting, auditing and
restoring files grant no execution or semantic credit.

| Decisive retained evidence | SHA256 |
| --- | --- |
| accepted32 source/tool manifest | 09fae76e6cfae842a73ed9bd94b83f66aa49f468cec8f4f3f169c289bb1ff459 |
| original sizeof contract | e03715f0292016819cdb50957ba18dfdfdd63f0bfe62001033ed818dd73d638f |
| exact portable SizeOf definition | 5fff4c29673655fb17251f7f5c77a66b511a28128e899312f4e291e80e1d126a |
| exact original entry repair002 | b09674bee7807cb08b43607f31f08c19630790bdc7a3513c42c6917edd74189f |
| positive complete gate002 | 2fdc09f0f9426e9b1b58bca85dc3e78346050d9deabe23858e3df9f5c11cb099 |
| positive independent artifact audit | ee27167e3ba7d7a9385931576f2dcb7129a6c8b6949e2038369489c102fa1734 |
| four canonical semantic controls | e6000eb65359a99fa6adfb0b121cb31830efe3f9bc50e7633bff617b9031622c |
| three affected regression groups | 1df8cf0aaa0238c8783f9ab95bc3a2d25ed669a2b522d9d09ad01a18a153468f |
| six-domain Runtime boundary gate | b10b7acc2e7044670e72edc29e5cadc27c68aae82043cae4bd0c030e07e3fd3c |
| Runtime boundary independent audit | b6d9316203dbcd07218dc4156e23f204385db4018d1c1ee67b94c39cc604d248 |
| final002 whole-source retry | 233010d1ef494e9c31659a2d4485fdbfac98db2f19988b2c59ca567dbe9f4b27 |
| final002 exact whole-source failure | 90fe2031f821fa3b3426a0837f7aad2cb4b9eaf26005bfebebba6343bd891727 |


## 29. Portable managed intrinsic bodies and value bit transfers

Profile33 introduces one common physical classification for portable managed
Unsafe bodies. SizeOf and BitCast are two evidence records in that classifier,
independently implemented by Producer and Verifier. This removes an architectural
coupling between the Unsafe owner and mandatory platform substitution while
retaining precise guards for its JIT placeholders and unmodeled definitions.
Original bodies still pass ordinary import, physical/instruction verification,
generic dependency reconstruction and borrow checks. Public C03 remains 0.2;
the research bundle/proof policy is 33-managed-bitcast.

### Shared physical classification and unchanged Runtime

The classifier normalizes MethodSpec to the actual MethodDef, then checks the
fixed CoreLib module and owner, raw signature, static/generic flags, complete
IL, stack/local/EH facts, actual formal owners/ordinals/flags/constraints,
parameters, return and exact annotation constructors/values. It does not infer
portability from a method name, Intrinsic annotation or a generic signature.
The two entries supply data to the same matching logic; neither supplies an
algorithm implementation. The Verifier uses its own table and matching code.

Original SizeOf's size and dependency algorithms remain byte-identical to
accepted32. Its classification now also matches the real tiny-body max-stack8
and NullableContext(2) annotation. Original BitCast has the following facts:

| Physical fact | Original evidence |
| --- | --- |
| Owner / method | Unsafe0200079f / BitCast0600826e |
| Signature and flags | 1002011e011e00; method0096 / implementation0100 |
| Source parameter | Param0800dd00, by-value TFrom, flags0, no modifiers/default/scoped marker |
| Actual formals | 2a001183 TFrom ordinal0 and 2a001184 TTo ordinal1; both flags32, no constraints, Nullable(2) |
| Body | 66 IL bytes, sixteen instructions, seven original call instructions; max stack2, no locals/InitLocals/EH sections |
| Original IL SHA256 | 2c43a8acbe85ad78e6ceae40ca68ce8687db297fab0378d5cd1b1ab5b2af087a |

BitCast first measures !!0 at IL0 and !!1 at IL6. It compares those sizes, tests
the required value-type conditions, and calls original ThrowNotSupportedException
at IL48 for the rejected branch. The successful branch addresses its private
by-value argument at IL53, calls exact As<TFrom,Byte> at IL55 and exact
ReadUnaligned<TTo> at IL60, then returns the value. The helper does not call
Unsafe.SizeOf; its two size instructions use the existing common C03 operation.

The Runtime and its byte codecs remain exactly accepted32 SHA256
c6ce505c9ac8d486f296e5cc945e9a24fee18334cacbd47437f5d308a22c02e1.
Consumer changes only its two research bundle/proof identifiers. Across the
retained source there are six modified files and two added classifiers. No
BitCast leaf, high-level algorithm lowering, identity-return shortcut or new
raw codec is introduced. The ordinary call ABI owns its copied argument cell;
the returned value cannot expose that cell or a caller address.

A raw-PE census reads all 46 Unsafe MethodDefs. Other genuine fallback wrappers
still require address-order, AddByteOffset or native-pointer contracts. Their
original bytes are retained as future inputs to this same classification,
without broadening admission or starting separate per-method compiler paths.

### Full ordinary execution and physical attribution

The two-DLL fixture freezes all complete expectations before its first two
Roslyn compilations. Both succeed once. A single CLR process explicitly sets
DOTNET_EnableHWIntrinsic=0 and matches all 91 cases. Every software Vector case
observes sixteen-byte width, false hardware acceleration and its actual Count.
Ordinary and compact JS independently match all complete expected/CLR records.

| Corpus, per output | Cases | Complete Int32 observations |
| --- | ---: | ---: |
| All thirteen scalar codecs, 47 ordered equal-width type pairs | 47 | 2,510 |
| Single/Double signed quiet/signalling NaN, zero and infinity | 16 | 1,056 |
| Twelve software Vector element domains | 12 | 2,808 |
| Original unequal-size/reference guards with typed catch/finally | 14 | 126 |
| Exactly-once argument evaluation and argument-first throw | 2 | 16 |
| Total | 91 | 6,516 |

The scalar width classes are 2x2 byte types, 3x3 two-byte types, 3x3 four-byte
types and 5x5 eight-byte types. They retain direct, cross-DLL, readonly-by-value
and roundtrip calls with full byte observations. Subsequent independent changes
to source and result distinguish value copies from aliases. Vector cases retain
original constructors and query paths, T-to-Byte and Byte-to-T copies, array and
box copies, and later independent mutations. Readonly wrapper IL1 is an actual
ldobj TFrom before the value call; no caller write capability is granted.

Raw floating cases preserve sign and payload through ordinary transfers,
BitCast, boxing, arrays and unary sign-bit negation. They do not claim a payload
for newly computed arithmetic NaN. Boolean/enum inputs in the primary gate have
unequal finite sizes and take the original managed guard; they receive no
raw-codec acceptance. No default exception Message is read.

Each output generates 116 managed bodies, invokes 25 MethodDefs in 409 closed
contexts and calls original BitCast 357 times in 84 closed TFrom/TTo pairs.
There are zero BitCast Runtime-leaf calls. Existing Runtime As and ReadUnaligned
leaves instead account for 1,152 and 474 calls. Fourteen guard cases execute the
original ThrowNotSupportedException body 28 times through direct/cross-DLL paths.
All 325 EH events and final frame/EH state pass their complete observations.

The original fixture contains 26 MethodDefs: 22 IL bodies and four runtime
delegate declarations. Of 245 original ordinary call sites, 244 join selected
C03 bodies; the unused Marker constructor site remains unselected. The seven
ordinary BitCast sites retain their actual physical arguments. BitCast's own
seven original call instructions correspond to five C03 CallExpressions and two
existing TypeOf projections for GetTypeFromHandle at IL19/36. These projections
do not create generated or invoked callee bodies.

The independent audit enumerates all 91 generated-but-uninvoked bodies: four
ThrowHelpers, 83 SR getters and four SR bodies (GetResourceString,
UsingResourceKeys, .cctor and GetUsingResourceKeysSwitchValue). They remain in
the original Vector array-argument failure closure. No uninvoked body is counted
as executed and no eligible LINQ source count is added by this ordinary corpus.
The audit re-reads PEs, C03, proofs, tool/module pins, complete records and actual
invocation contexts, with zero new compiler, CLR or target executions.

### Independent controls, affected regression and explicit support boundaries

Four controls use the actual accepted ordinary input, preserve original PE
bytes, recompute canonical/dependency/catalog hashes and each reject in one
independent Verifier run. Their selector preparation has zero toolchain/target
executions; the four actual attempts require four canonicalizations, no new
Producer, no invalid publication and no target execution.

| Mutation | Actual semantic rule |
| --- | --- |
| Swap original BitCast IL0/IL6 sizeof operands between its actual MVAR0/MVAR1 | VALUE_SIZEOF_PHYSICAL_OPERAND |
| Remove destination formal flags32 in both public occurrences | PHYSICAL_GENERIC_PARAMETER |
| Move the Vector _01 Signature edge from Operations.VectorCopy06000012 IL101 to its method header | GENERIC_ARGUMENT_LAYOUT_SITE_DEPENDENCY |
| Reclassify original BitCast as bodyless Runtime code, preserving its physical caller demands and signature | DISPATCH_REQUIRED_ORIGINAL_BODY |

The Vector control uses the real call BitCast<Vector<!!0>,Vector<Byte>>.
It does not invent a nonexistent nongeneric Vector<Int32>-to-Vector<Byte> site.
No platform role or catalog entry is fabricated in the bodyless control; the
Verifier independently reconstructs the original body's demand from caller IL.

The affected SizeOf corpus passes a fresh full profile33 chain against its
unchanged PE, cases and earlier CLR records: 41 cases, 630 integers, ten generated
and invoked bodies and 321 closed contexts per output. Only its shared entry
classification changed. The Runtime, size algorithms and other old inputs are
unchanged; unrelated historical gates retain their actual earlier provenance.

A separate two-DLL boundary fixture freezes eleven scenarios before two first-
attempt Roslyn compilations. No CLR error or NaN-payload oracle runs. It uses two
generated roots, Probe and Observe, in 22 alternating calls per output. Both
ordinary and compact executions pass all eleven exact Runtime profile refusals
and all 66 complete Int32 observations:

| Legitimate closed input | Scenarios | Actual Runtime refusal |
| --- | ---: | --- |
| Boolean and ByteEnum source, destination and identity transfers | 6 | EXACT_SOFTWARE_VECTOR_BYTE_LAYOUT |
| Arithmetic Single/Double NaN to integer bits or the same floating type | 4 | FLOAT_NUMERIC_NAN_BITS_PROFILE |
| Initialized ordinary SmallStruct to Byte | 1 | SIZEOF_CLOSED_LAYOUT_PROFILE |

The first diagnostic is the existing byte-domain guard name; it does not classify
Boolean or enum as Vector. Identity transfers still execute the original read
path. Arithmetic NaNs come from actual subtraction and division, and no engine's
payload is adopted as an expected value. SmallStruct refuses at the first
original sizeof, before IsValueType or byte access. None of these refusals is a
managed exception or canonical semantic control.

The ordinary cross-DLL Bridge increments Attempts and records its input/entry
phase before original BitCast at IL28; its Completed and normal-return phase
writes follow the call. Each subsequent Observe returns the full state. Every
case preserves the earlier side effects and leaves Completed zero; only the
four arithmetic-NaN cases set NanFlag. Each output generates five managed bodies,
invokes four MethodDefs in 24 contexts, and executes original BitCast and Bridge
eleven times in eleven exact closed pairs each. Runtime As, ReadUnaligned and
IsValueType counts are 10, 6 and 20. Original ThrowNotSupportedException remains
generated but uninvoked; BitCast Runtime-leaf calls are zero. All frame/EH state
is clean after every refusal and observation.

The first host attempt stopped before importing generated Runtime or executing
a target: its authority check incorrectly compared two complete published
Runtime files whose embedded request/recipe fingerprints differ. The correction
preserves the original 39 fixture pins, expectations and failed log. It verifies
both proofs' common Runtime template and independently reconstructs each complete
file using the actual Consumer recipe substitutions and pinned Babel formatter.
Only the three recipe-data lines differ. One 6.219-second JS-only recovery then
uses the already successful request, Producer, Verifier and Consumer artifacts;
none of those stages or Roslyn/CLR is rerun. The joined gate preserves all actual
attempts and 720 frozen pins. Independent harness review confirms the target
execution loop and semantic expectations are unchanged.

The independent artifact audit re-reads the original PE, all twelve ordinary
call sites, the five BitCast C03 calls/two TypeOf projections/two sizeof binders,
both publications' complete Runtime authority and every actual observation and
per-call counter/context delta. It confirms the four original subtraction/division
paths and the uninvoked ThrowHelper body. Its first static attempt had an overly
narrow stack-selector assumption: destination byte-domain refusal occurs in
ReadUnaligned's ownedByteLocation target-width check before ownedByteRange.
The corrected audit follows that actual source order, preserves the failed
static attempt, and passes without repeating any compiler or target execution.

### Whole-source frontier and frozen acceptance

One Producer-only retry uses all original 1,084 roots, 184 PEs and five provider
families, with 835 frozen file paths. Only Scope and MechanismRevision change
in the request; the Runtime pin is unchanged. It runs 30.058 seconds and stops
at UNKNOWN/PROFILE_REFUSED: ICollectionToArray0600012b IL20 → source
CopyTo060002e4 IL22 → Span.Fill06001f67 IL14 → SpanHelpers.Fill06001fa2 IL323 →
BitCast<T,Vector128<Byte>>0600826e. The refusal is in concrete value-type signature
validation for Vector128's declared size. The diagnostic mentions the existing
Size1 empty-value exception; original Vector128 actually declares size16.
There is no later stage, target execution or accepted combined publication.

The next investigation treats Vector64/128/256/512 as one fixed-layout family,
retaining exact original declared sizes, recursive typed fields and separate
size/storage/lane/hardware permissions. Full source branches remain present.
The profile23/campaign014 complete partitioned result remains 1,078 eligible
original/source-generated LINQ MethodDefs plus six resource adapters. This
whole-source attempt adds no method or execution credit and is not rerun merely
because later gates on the same unchanged candidate finish.

The accepted33 snapshot contains 144 source/deployed files and 29 evidence pins.
Every file is byte-identical to final deployed001; its 109-file source candidate
is the same source revision used for all successful gates and the one whole-root
retry. The manifest status is
ACCEPTED_BOUNDED_PROFILE33_WITH_EXPLICIT_BYTE_DOMAIN_REFUSALS. Freezing performs
no new compiler, CLR, Verifier, JavaScript or target execution. Later fixed-vector
drafts do not contribute to this acceptance. Runtime bytes remain accepted32;
source/proof identities still distinguish this portable-body classifier revision
from earlier profiles.

| Decisive retained evidence | SHA256 |
| --- | --- |
| Original BitCast physical contract | f0d5211b532dce6627ff01358f0399039c3d4b0d0ea999960edc8af9db90d0ba |
| Portable-body implementation receipt | bd85105caaa0f5bd18460758cc4d31e67e7b9092379c57f2aedf19dd1f41671f |
| Original Unsafe body census | cc4c733081d06a3cce37829f84c836b2d6d971abf416e67e7124af827b1fec2c |
| Source candidate001 manifest, 109 files | 40a0afe052cce9527c21092006c15eb2e62f35c3c6646a3003ee2a7251f35f28 |
| Deployed001 manifest, 144 files | ed4d735dfa87289ed6ead959446607dce8d2e0051a2fc6fd8b85fb5e6a159e34 |
| Accepted33 manifest, 144 files / 29 evidence pins | 14537ad0b88eafebffb0bc33754847b83906ddb5bad79dfe9df82f3ae0d3f4cb |
| Positive complete gate001 | 82e72482881ec0d0cf4964e2b38c6b6d5b31e88f5139320c2660abf1aeac1cfd |
| Independent positive artifact audit | 38010c9523d5fddb6e2ec79e78e0d8b513e17a4a761715fed044c49e2f4a4218 |
| Four canonical semantic controls | ccb925bd6ce8f51c2f784f514be51bc9d0815c3427f17e9f642077ededef3db4 |
| Fresh SizeOf regression gate | ccddb949033522104f8bc1c0cb990c23fa3c765a4387a71b0bf3fe08347d91ee |
| Positive/regression pin-preservation join | 8f0ca3a67a01adb918ae9eb6eb908448ec9427a62fd1a80ff177e788bf0128fb |
| Boundary retained-chain gate join | 39334cc2fd1905cca950f4b59d7b725dc2c5bfd355b49b0fd8e26c0b5eb9fcda |
| Boundary actual generated execution | e199be6825a6b33999a329df8ebb804130c649c85de6e27e6870bb507496ae8d |
| Exact Runtime recipe reconstruction | bbde2cbe5f57297958ae8ea9b03b9c046cb5dba73e7967d5afbd186d1b002ba9 |
| Independent corrected-harness review | 744d1bc8e0f16c8cadcd64bd6519ef7bf7ad38f355337710329d85180eccc713 |
| Independent boundary artifact audit | c96f4ea90ffca9b8cf59c431c8e78bd866aaa197e7e9c9f2d38cb0e56bcde52e |
| Whole-source profile33 retry | e8f2aa09abf3c5998da7b3747d3b7318abb1a1e2aed537b7ecf52624d1bf1781 |
| Actual declared-layout frontier | 974f093da25d3e0a9e82ae49dd41f399a063612db080b65666f184de7070d6f5 |

## 30. Certified fixed and software vector layouts

Profile34 connects the four original fixed-width Vector families and the existing
software Vector through one physical layout certificate. It retains original
managed algorithms, public C03 0.2, the common value-copy machinery and the same
owned byte locations. The private bundle/proof policy is
34-certified-vector-layout. This closes the declared-layout frontier above;
the unchanged whole-source roots subsequently reach a separate byte-address
operation. Neither result accepts the complete combined LINQ publication.

### Physical certificates, storage and original algorithms

The fixed CoreLib remains SHA256
44c059630500c14dff53fea4d8f9fa7b52bc4a2311787ec04d9ec631cfdf1974,
MVID c12b3b25-0721-492f-92ae-ae6f3dce20c4. The physical investigation reads
original TypeDefs, ClassLayout, generic formals, field signatures, attributes,
method signatures and complete IL. Eight pinned upstream Vector files and the
two corresponding CoreCLR layout files retain their verified Git blob identities.
The physical certificate is independently reconstructed by Producer and Verifier;
Consumer additionally validates the complete physical identity before Runtime use.

| Family | TypeDef | Original ClassLayout | Actual instance fields |
| --- | --- | --- | --- |
| Vector64<T> | 02000537 | Row65, size8, packing0 | 040010d3 _00:UInt64 |
| Vector128<T> | 0200051c | Row62, size16, packing0 | 040010ca/040010cb _lower/_upper:Vector64<!0> |
| Vector256<T> | 02000525 | Row63, size32, packing0 | 040010cd/040010ce _lower/_upper:Vector128<!0> |
| Vector512<T> | 0200052e | Row64, size64, packing0 | 040010d0/040010d1 _lower/_upper:Vector256<!0> |
| Numerics.Vector<T> | 02000acf | No ClassLayout row; explicit software-target size16 | 04002308/04002309 _00/_01:UInt64 |

These types are public sealed Sequential readonly values with BeforeFieldInit,
no type initializer and no physical FieldLayout offsets. Their field flags and
recursive signatures remain original facts. The actual generic formals have
flags0 and no constraints; no synthetic struct restriction is added. Numerics
width16 is a declared software-target policy, not a claim about every host CLR.

Each certificate flattens the actual recursive fields to UInt64 leaves and
derives little-endian byte positions0,8,... within its fixed extent. Original
C03 field offsets remain null. The existing value-plan logical field index is
not a physical byte offset. All five families retain their complete closed
nominal identity, including actual T, even when their payload layout is equal.
Runtime caches the complete closed certificate under its descriptor and module
scope; matching size alone never grants another descriptor the same authority.

Storage and sizeof are independent of Count, IsSupported and lane operations.
Legal admitted phantom arguments such as Boolean, Char, an enum, Object and a
value type containing an Object field do not change these UInt64 payloads. Their
Vector storage can therefore use the certificate without granting raw storage
for the argument itself. Scalar Boolean, enum and managed-reference byte codecs
remain outside the accepted domain. Pointer, byref, void and ref-like arguments
do not gain permission. Ordinary aggregate and InlineArray physical sizes retain
their existing limitations.

Known layout operations and original generic calls retain the exact TypeShape
and real field Signature dependencies at their original consuming IL offset.
The closure recursively includes each child Vector and its fields, together
with the ordinary dependencies of the actual T. UInt64 leaves use the existing
primitive contract plus their physical field signatures; no fictitious scalar
TypeDef is invented. A dependency somewhere else in the method is insufficient.

The common value plan continues to own copies, field traversal and storage.
There is no second authoritative byte buffer. Byte views retain their original
owner, cell width, accessors, permissions and lifetime. Views created before
whole-cell replacement observe the replacement. Partial stores preflight every
affected cell before mutation, preserve surrounding bytes and keep the existing
raw-floating authority rules.

The exact vector.set-element-unsafe role now covers all five families. Six
physical SetLowerUnsafe/SetUpperUnsafe definitions introduce the two common
vector.set-lower-unsafe and vector.set-upper-unsafe roles for the three larger
fixed families. Their child descriptor comes from the actual parameter and the
recursive certificate, not an externally supplied size. They require writable
caller storage before adapting to the original In ABI. RequiredWrites continues
through ordinary wrappers; a readonly address or readonly field does not acquire
write permission. Part setters accept legal phantom T independently of lane support; element
setters still require one of the twelve supported numeric lane types.
The two 128-bit setters retain implementation flags0100; the four 256/512-bit
setters retain flags0000 rather than copying the first pair's metadata.

Exact fixed Vector128/256/512 hardware getters reuse
vector.hardware-accelerated. The exact Avx.IsSupported060054f9 getter uses the
common hardware.is-supported role and returns false for this software target.
Its real owner is public abstract BeforeFieldInit with Sse42 as base, not a
sealed class. The original Vector64 hardware getter060050df remains its two-byte
managed body. Numerics hardware and Count retain their existing exact contracts.
All mappings keep platform authority korda.platform.bcl, version1, ABI0.3,
physical provenance and existing effect obligations.

Fixed Count, IsSupported, Create, Get/WithElement, Get/WithLower/Upper, AsVector
and the source Fill algorithms remain original managed IL. Twelve numeric lane
types are supported, including native64 and both floating widths; Char is not
a lane type. Original unsupported branches reach the original ThrowHelper,
resource lookup and explicit NotSupportedException(String). The complete
31-character message is observed without accepting unknown default Message.
Original branch bodies are retained even when hardware is false. The actual
Vector128 two-half Create has a literal-false branch in this PE, not an AdvSimd
call. Vector256's actual Avx branch and the original Vector512 construction paths
remain present. Fill's ten original BitCast sites are not pruned or replaced.

### Actual build history and exact dependency membership

The first full build stops with a C# local-name collision in the new managed-
borrow verifier block. It creates no candidate gate or target result. Renaming
that local and its two references to vectorReceiver permits the second uniform
build to pass in 18.645 seconds. The original source001, failed build and the
three-line correction remain preserved separately from source002/deployed002.

The first real request and Producer pass in 0.666 and 17.384 seconds. Their complete
42,242,613-byte C03 contains 213 methods, 178 managed bodies and 9,267 dependency
rows. The independent Verifier then stops at its unchanged 120-second budget
(120.437 observed seconds), before Consumer or target execution. This is an
infrastructure time limit, not a semantic rejection or an accepted gate.

One generic Verifier change builds a lazy per-ModuleIndex membership set of
the complete canonical consumer key, provider key and dependency kind. It retains
the same ordinal string/tuple equality and publishes the set only after complete
construction. All 9,267 original dependency rows still undergo their ordinary
hash, key, origin and semantic verification. There are 3,861 distinct membership
tuples: 446 ordinary, 85 entry and 3,330 CoreLib. RequireSizeSite, the separate
value-layout requirements and all physical-origin checks are unchanged. The
index does not cache acceptance, replace complete identities with hashes or
relax malformed-edge handling.

An independent source review finds no semantic blocker. A Verifier-only build
passes in 6.156 seconds; Producer, Protocol and request/canonical helpers are not
rebuilt. The same request, Producer output and original CLR record are reused.
The new Verifier passes in 57.466 seconds at the same budget, followed by Consumer
in 5.181 seconds and both JavaScript formats in 16.475 seconds. This is one actual
observation on this complete candidate, not a general benchmark, a measured
speedup factor or proof that dependency lookup was the only costly operation.

The final revision changes nineteen source files and adds one shared Producer
layout classifier relative to accepted33. Its source003 snapshot has 110 files;
deployed003 has 145. Protocol is identical across all five deployed copies.
The final Producer is 7f72011b01ee1c3752da26c834c2209255e41bf12aa3bb1979d3aee71d038d4d;
the final Verifier is f19ae2fd2cddc4acdfdc1a1ae5c0a724be86edb4e9be5bbe9cc59167e083e9e5.
The actual accepted join uses request/Producer001 and Verifier/Consumer/JS002;
it does not relabel the second gate as another Producer or CLR execution.

### Complete ordinary fixture and independent attribution

Two ordinary SDK DLLs freeze all complete expectations before their first two
compilations. One hardware-disabled CLR execution matches every row. Both
generated formats independently match all original expected and CLR records.
The fixture has five roots and preserves all 31 ordinary MethodDefs/bodies and
478 original ordinary call sites. Copy checks modify caller storage after a
cross-DLL return, then observe the returned copy independently.

| Corpus, per output | Cases | Complete Int32 observations |
| --- | ---: | ---: |
| Five families, twelve lanes plus five legal phantom arguments | 85 | 1,710 |
| Full storage/copy/array/box/field and live-view observations | 35 | 8,211 |
| Original element algorithms for Byte and bit-preserved Double | 10 | 1,248 |
| Original 128/256/512 half/quarter construction and replacement | 6 | 1,592 |
| Exact software capabilities and measured widths | 1 | 10 |
| Total | 137 | 12,771 |

Each output generates 178 managed bodies, invokes 94 MethodDefs in 706 closed
contexts, and preserves 897 observed EH events with clean final frame/EH state.
Storage covers 35 closed family/argument contexts; sizeof covers 88 contexts,
including all 85 family/argument combinations. The query rows include 60 supported
and 25 typed unsupported cases. These counts do not establish all-lane arithmetic
or official full-suite execution.

The independent physical audit joins all 72 preselected CoreLib definitions:
55 original managed bodies and 17 exact leaves. It matches 832 C03 Call/New
instructions, 122 existing TypeOf projections, and 166 layout-site obligations at
131 distinct original IL sites. Several sites consume more than one layout
argument; 166 is not a count of distinct calls. Four original five-way switches
retain every branch. This preservation gives zero branch-execution credit.

All 213 generated registrations are physically attributed: 178 managed bodies
and 35 Runtime declarations, of which 34 leaves are actually invoked. The 84
generated-but-uninvoked managed bodies are 82 SR getters, original
ThrowNotSupportedException0600257f and Vector128.ToVector256Unsafe06004bdf in the
retained hardware branch. The fourteen byte-view definitions are As/Read/Write,
five element setters and six part setters. Capabilities and managed-body calls
remain separate from these storage leaves. No eligible LINQ source-body union
credit is added by this ordinary fixture.

The first static audit attempt used the wrong spelling for the C03 Readonly
enum. The corrected audit reads the actual spelling and passes; it changes no
fixture, compiler or publication and performs no new target execution. Both
scripts and the failed attempt remain retained.

### Semantic controls and affected execution

Four distinct canonical mutations each preserve the original PEs, recompute
the necessary hashes and reject in one independent Verifier attempt. Their
preparation is read-only; actual execution is four canonicalizations and four
Verifier calls, with no Producer, CLR, Consumer or invalid target execution.

| Mutation | Exact semantic refusal |
| --- | --- |
| Change original Vector128 ClassLayout size16 to8 | VALUE_EXACT_LAYOUT |
| Move the deepest Vector64._00 Signature edge for the original PartsVector512 IL20 call to that method's header | GENERIC_ARGUMENT_LAYOUT_SITE_DEPENDENCY |
| Change the original Vector128 SetElementUnsafe In receiver to Ref in both public occurrences | PHYSICAL_PARAMETER_SIGNATURE |
| Give the unchanged Avx getter the vector.hardware-accelerated role | PLATFORM_MEMBER_SOURCE |

The recursive-layout control preserves all 44 other same-method edges to that
leaf, all parent/child metadata and the real consuming generic call. The ABI
control checks original physical signature fidelity; it is not substituted for
an actual ordinary readonly-address test. Five existing ordinary readonly controls
separately reach BORROW_PROVENANCE in five fresh Producer attempts, covering
direct/cross-wrapper writes and three field/initializer permission cases.
They do not directly invoke the private part setters. No invalid target runs.

Four risk-selected prior positive corpora run fresh full retained chains against
their unchanged original PEs, cases and earlier CLR records. No CLR is replayed.

| Affected corpus, per output | Cases / Int32 observations | Generated / invoked / closed contexts |
| --- | --- | --- |
| Original managed BitCast | 91 / 6,516 | 116 / 25 / 409 |
| Original managed SizeOf | 41 / 630 | 10 / 10 / 321 |
| Existing software Vector algorithms | 14 / 2,346 | 136 / 52 / 316 |
| Existing Vector query policy | 22 / 462 | 9 / 9 / 135 |
| Complete observations across the four independent corpora | 168 / 9,954 | Not an additive MethodDef union |

The last corpus retains Half, Int128, UInt128, Decimal and String unsupported
queries absent from the new 137-case corpus. The unchanged typed-this, static
dispatch, raw floating arithmetic/comparison/conversion and two-phase scalar
write branches do not trigger unrelated historical replays. The required raw
NaN/storage limits remain observed in the following actual boundary gate.

Two versioned boundary gates use their unchanged original DLLs and current
Profile34 tools. Both fresh request/Producer/Verifier/Consumer/JS chains pass
on the first attempt. Their independent artifact audit performs no new compiler
or target execution and joins original IL, actual binders, current proofs,
generated modules, complete records and per-call/context deltas.

| Boundary, per output | Generated root calls | Profile refusals / normal managed returns | Int32 observations | Generated / invoked / contexts |
| --- | ---: | --- | ---: | --- |
| Eleven original BitCast storage scenarios | 22 | 11 / 11 | 66 | 5 / 4 / 24 |
| Six original SizeOf domains under Profile34 | 12 | 4 / 8 | 32 | 4 / 4 / 14 |

BitCast retains six Boolean/enum byte-codec refusals, four arithmetic-NaN raw-bit
refusals and one SmallStruct size refusal. Original BitCast executes eleven
times in eleven contexts, Runtime As/ReadUnaligned/IsValueType counts remain
10/6/20, and original ThrowNotSupported remains generated but uninvoked. Its
summary is byte-identical to Profile33; current proof/module/full-result joins
independently establish that these are actual new Profile34 executions.

The SizeOf version transition preserves the first four unsupported ordinary
layout domains. Vector<Boolean> and Vector<Char> now each return 16 through the
original managed SizeOf body. Their complete Observe records are respectively
[4,99,5,1,4] and [5,99,6,2,5], including the successful completion/phase writes.
The old six-refusal expectations remain immutable historical evidence; new
versioned expectations explicitly account for four refusals and two successful
probes. All six original SizeOf calls and contexts remain observed. Neither
boundary introduces a BitCast or SizeOf Runtime leaf, general aggregate layout
or a raw Boolean/reference codec.

The BitCast host reconstructs the complete historical Profile33 Runtime and both current
Profile34 Runtime files from their exact templates, recipe inputs and pinned Babel
formatter. Historical mutable paths resolve to exact accepted33 snapshot files.
Current template/tool pins match the primary Profile34 publication. The three expected
request/recipe-data substitutions are validated by complete file reconstruction,
not header stripping or cross-profile algorithm-equivalence assumptions.
Independent Python review recomputes the recipe/aggregate identities without
rerunning Babel. One earlier freeze-selector attempt confused a descriptive
profile prefix with the real manifest identifier; its correction precedes all
actual gate commands and has zero pipeline/target executions.

### Whole-source frontier and immutable accepted core

The one whole-source retry keeps all 1,084 original roots, 184 PEs and five
provider families, with 838 frozen file pins. Scope, MechanismRevision and the
RuntimeSource pin are the only changed request fields. Producer runs 28.601
seconds, advances past the previous Fill IL323 layout failure, then stops at
MANAGED_MEMORY/BORROW_INTRINSIC_BOUNDARY:

ICollectionToArray0600012b IL20 → source CopyTo060002e4 IL22 →
Span.Fill06001f67 IL14 → SpanHelpers.Fill06001fa2 IL469 →
Unsafe.AddByteOffset<Byte>(Byte ByRef, UIntPtr)0600826c.

The exact Unsafe definition has neither an admitted Runtime contract nor a
classified portable body in Profile34. No Verifier, Consumer, CLR, JavaScript,
target or combined publication follows. The retained roots are not reduced,
and the unchanged revision is not retried. The next common mechanism is owned
byte-address arithmetic, with original provenance, lifetime, write permissions
and native64 signed/unsigned semantics. It remains unimplemented in this accepted
snapshot; it is not another BCL algorithm port.

The profile23/campaign014 partitioned baseline remains 1,078 eligible original
or Roslyn-generated LINQ MethodDefs plus six resource adapters. This attempt
adds no accepted source MethodDef or whole-component execution credit.

The accepted34 snapshot contains 145 source/deployed files and 52 evidence pins.
Every file equals the final tested deployed003 revision; the 110 source files,
all original candidate snapshots and the 144-file accepted33 predecessor are
also verified. Its status is
ACCEPTED_BOUNDED_PROFILE34_CERTIFIED_VECTOR_LAYOUT_WITH_EXPLICIT_STORAGE_LIMITS.
The evidence pins retain the failed build and first gate, successful corrected
results, the distinct request/Producer001 and downstream002 join, all boundary
reviews and the actual next frontier. Freezing executes no compiler or target.
Later byte-address research contributes no acceptance to this snapshot.

| Decisive retained evidence | SHA256 |
| --- | --- |
| Original fixed/software layout handoff | 64addd1854face01fd84fae442560ef126354e7bcd311c5dc1f7919b9d536320 |
| Original physical layouts and methods | d17d31ce975c61c131ac6d4c5258e02a3536107d4a4aa98738131aa3d03d89be |
| Independent Producer/Verifier source review | 416fc7999e6256180c067c688d9f33b0a0310f89a162e59bb42577430a0f33b8 |
| Independent Runtime/Consumer source review | 6429a4357a1f276a69eed49f7a8ab9892ace9616b1525578dc6a17046a5bef3b |
| Source003 manifest,110 files | 5b04ae5a16715716a03e7e37fd553f0899d4acc3ae99f914893055da733c896b |
| Deployed003 manifest,145 files | 9d3edbf9fa3e3dac535782f8a518a125c2b02b00ad080d0c088d693217e179c8 |
| Independent dependency-index review | 383ce779021907ff57290521a7ef87969bbd2dd77b66861839c724e06f59a0b2 |
| Frozen ordinary fixture handoff | adca1012de59383de9c15da402273c92d3351d1cb4bee5b63a1a5a5cdc116d53 |
| First request/Producer and actual Verifier time limit | e89057b7b75bb065433929118d31b0e6badd558ad2028581c37ff77d18c656ff |
| Successful Verifier/Consumer/JS gate002 | d6c90e0a399174b8725ba20ec71d8bb8f72766e2119683bcceb9c6bfb82019f8 |
| Independent complete primary artifact audit | 62808cc7bd4eec0a5faa18bdf188428bee0aa04db41251f2a25f8ec74a9b1f82 |
| Four rehashed semantic controls | cb247f5a1738abb11d53be651ed220eef8332b5d5b6e8b70d3440c20f6e6c17c |
| Independent semantic-control audit | d477d620e752a91a13f3e001a6506555e50c894943dcd4e407c6439db3c99f02 |
| Four affected positive gates | 3d5daaf0294985f144eddffc08bfb4276b3fcbce45722887d2a158c9b9e3bcd6 |
| Five ordinary readonly refusals | d9d703b9b68d47d2d781a96eda101dc1287486c8ea2f3eeb3e81557d74592b8e |
| Both actual versioned boundary gates | 0cd05012f9c85577e2df285a99f373eef876c49a763db20ee31867a5d79bdfc7 |
| Independent actual boundary artifact audit | 897299665316b8a28e7a3862a6620546d40c28b7abea4ea6e2f67541eef70e0e |
| Whole-source profile34 retry | e14a08ebf0ba95533c7850905a095157245307d7d31782d4d32800a089af2633 |
| Actual AddByteOffset frontier | 6f7c5a468c3f5f45c546b2467d9a98a65ea40ea07f72dbfc54aeaaed2f0c763f |
| Accepted34 manifest,145 files/52 evidence pins | 8c775a10b8fd63ea0e83cfa2b9f2faf0683073ef51c0a594dfb866742623c63a |

## 31. Owned byte-address formation and nominal enum indirect access

Profile35 is accepted for the bounded owned-address contract below. The original
58-case corpus passes CLR and both generated formats with unchanged expected
records. Separate permission, semantic and Runtime-domain controls retain their
actual tool revisions and exact outcomes. The complete 1,084-root retry passes
the prior AddByteOffset frontier and stops at a closed Int64 numeric guard;
it does not publish the combined source closure. Section 30 remains the accepted
Profile34 checkpoint.

Profile35 adds one byte-address operation to the retained Producer, independent
Verifier, public C03 Consumer and shared Runtime. It does not introduce another
compiler or change public C03 0.2. The private bundle/proof policy is
`35-owned-byte-offset`. Two exact CoreLib definitions share the existing platform
authority korda.platform.bcl, role `borrow.add-byte-offset`, version 1 and ABI 0.3.
Their original ordinary callers and complete source Fill body remain managed IL.

### Original source authority and exact platform entries

The fixed CoreLib remains SHA256
44c059630500c14dff53fea4d8f9fa7b52bc4a2311787ec04d9ec631cfdf1974,
MVID c12b3b25-0721-492f-92ae-ae6f3dce20c4. The raw investigation reuses the
retained 46-definition Unsafe census and decodes its original PE; it performs
no target execution. The authoritative
[Unsafe source](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Runtime/CompilerServices/Unsafe.cs)
and [JIT importer](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/jit/importercalls.cpp)
retain Git blobs 9f53bc23e275852f7f965c1397d81da4a0e222c0 and
19b001e5026bb2e52ffddcdc5125fc1e24ee868f. The existing source manifest
independently joins those same blobs to actual VMR build commit
297acf930fb0f5c07fd4e51d78e521b4ad2e5d1f. The compiled PE, including its
CORECLR conditional bodies, remains the source of physical admission facts.

| Original AddByteOffset overload | MethodDef | Raw signature | Method formal | Source / displacement Param tokens | Original body |
| --- | --- | --- | --- | --- | --- |
| Ref T, UIntPtr → Ref T | 0600826c | 100102101e00101e0019 | 2a001181 | 0800dcfc / 0800dcfd | 22-byte placeholder |
| Ref T, IntPtr → Ref T | 06008281 | 100102101e00101e0018 | 2a00118f | 0800dd2c / 0800dd2d | 6-byte placeholder |

Both methods belong to Unsafe 0200079f, whose actual flags are 00100181 and
which has no initializer. Method flags 0096, implementation flags 0100,
Standard calling convention, original names and exact owner identities are
required. The method-owned T has ordinal 0, flags 32 (allows ref struct), no
constraints and its original nullable attribute. Both named parameters have
flags 0, no default, custom modifiers or parameter attributes; the first is Ref
and the second is by value. The return is Ref T with no independent annotated
Param row. Producer and Verifier independently reconstruct all of these facts,
including the exact Intrinsic, NonVersionable and unsigned CLSCompliant(false)
attribute constructor identities and values.

The tiny headers require maxStack 8, no locals, InitLocals=false and no exception
regions. The signed body's six bytes are 730f1d00067a. The unsigned body's
22 bytes are d02d00001b28ea0900066f3606000626730f1d00067a. Both throw
PlatformNotSupportedException; the longer body additionally evaluates typeof(T)
and discards its ToString result. Neither implements address addition. The
source's unsigned-to-signed forwarding return belongs to the non-CORECLR branch
and is not the body in this PE.

The fixed JIT importer implements AddByteOffset as byref GT_ADD without scaling
by T. Its adjacent element Add operation multiplies by the element size. The
shared JavaScript leaf therefore uses byte units and keeps the original native
parameter identity; it cannot call existing `borrow.add` with an unchanged
element count. The two placeholder bodies are retained as physical evidence
but have null public executable bodies. They count as Runtime entries, never
as generated or invoked managed algorithms.

The neighboring SubtractByteOffset definitions 0600828e/0600828f and
ByteOffset 06008286 are not mapped by this increment. ByteOffset additionally
needs an exact same-region relation; two fields sharing an object root do not
establish physical address distance. The new role does not admit native pointer
overloads, address-to-integer conversion or arbitrary address comparison.

### One owned-region address operation

The Runtime uses the existing branded locations and live storage regions. A
location carries its closed referent descriptor, root, path, ownerFrame,
writable/restricted rights and any exact AsRef ABI witness. A byte view adds the
owned byte source and exact byteOffset while keeping those capabilities. The
source provides its complete extent, original cell width and live accessors;
the operation does not construct a detached authoritative byte buffer.

The implementation order is fixed:

1. Require the original typed ManagedRef and a live owner frame. Ordinary Ref
   adaptation must still satisfy Ref ABI binding. Validate the displacement
   using the exact original NativeInt or NativeUInt descriptor.
2. Compute `bits = unsigned64(offset)` with exact BigInt arithmetic. If bits is
   zero, return the original location handle before obtaining any byte width,
   layout certificate or storage codec. This performs no load, copy or store.
3. Refuse a nonzero offset from a typed null. For every other nonzero request,
   obtain the existing owned region and its current byte coordinate. The region
   must have a supported scalar or certified vector storage width.
4. Compute `next = unsigned64(origin + bits)`, then require `next<=ownedLength`. Both
   unsigned64 operations mean modulo 2^64. Formation includes one-past; a first
   out-of-region formation is refused even if a later operation would return.
5. Form a branded byte-view reference of the original T, preserving all source
   capabilities and live accessors. Actual loads and stores separately check the
   complete access width, current permissions and owner lifetime.

The target remains native64 and little endian. Coordinates and extents remain
BigInt until an already bounded finite array index or byte slice needs a host
Number. No Number-based native arithmetic or truncating round trip is allowed.

| Existing origin | Original displacement | Exact coordinate and behavior |
| --- | --- | --- |
| Byte 4 of a twelve-byte array region | IntPtr −1 | Byte 3; T is unchanged and may now be unaligned |
| Byte 4 of that region | UIntPtr ffffffffffffffff | Byte 3 by modulo64 addition, preserving the unsigned ABI |
| Byte 1 of a Byte array | UIntPtr ffffffffffffffff | Byte 0; an observable wrap into the same live region |
| Byte 0 of a region | IntPtr −1 | ffffffffffffffff; formation refuses the out-of-region result |
| Byte 0 of an eight-byte cell | UIntPtr 8 | One-past at 8; no referent read occurs |
| One-past at 8 of that cell | IntPtr −8 | Byte 0 of the original still-live cell |

The nonzero domain reuses thirteen scalar codecs and all five certified vector
families. Arrays use the original element width; a field owns only its own
extent and cannot traverse a neighboring field. Existing byte views retain
their underlying region and coordinate. A view created before whole-cell
replacement observes the replacement. Existing partial stores preflight every
affected cell before mutation and preserve all untouched bytes and raw-floating
authority rules.

Zero remains meaningful for admitted Boolean, enum, Object/String, ordinary
value, ref-like and typed-null locations without granting those types a raw
codec. The role therefore has no unconditional `Storage(T)` admission gate.
Ordinary descriptor and generic constraints still apply. A zero operation also
cannot resurrect a dead frame, upgrade readonly storage or turn explicit Ref
ABI bindability into actual write permission.

One-past is a nonnull reference to the same region. IsNullRef observes false;
a writable SkipInit can validate it without dereference; an in-region retreat
is allowed. `Remaining` is zero there. A real read/write still requires its whole
window and refuses at one-past. A true null remains null after zero and keeps
its prior IsNullRef/`Remaining` behavior.

### Public metadata, dependencies and borrow permissions

The public representation remains a normal exact CallExpression with one method
argument, two ordered arguments and ManagedRef T result. The source argument is
Ref; the original native displacement is by value. Both arguments keep their
source order, parameter ordinals and physical descriptors. Defaulted/expanded
arguments, a constrained receiver or a substituted element-add role are invalid
for this exact call contract. Consumer emits only the independently proved role.

Producer's exact MethodSpec normalization selects the original MethodDef before
matching. Its ordinary MethodRef path retains Signature and RuntimeAbi edges.
Actual generic arguments retain the complete original-site type dependencies,
including every recursive certified vector TypeShape and field Signature. The
independent generic-layout call-site check reconstructs that closure from the
physical caller; a header-origin or unrelated same-method edge cannot replace
the consuming IL-site obligation.

The new leaf forms a reference without accessing its referent. Like exact
SkipInit, it does not add blanket managed access-exception dependencies. Source
and offset expressions retain their own real loads, stores, static-initializer
triggers, exceptions and evaluation order. Existing conservative platform
effects are retained rather than relabeled as a pure ordinary IL method.

Producer and Verifier separately transfer the first argument's source provenance,
lifetime, readonly rights, embedded-borrow facts and Ref ABI witness to the
returned reference. They do not invent a callee-owned origin or memory-state
write. Subsequent actual stores still propagate RequiredWrites through ordinary
wrappers. In particular, in T → AsRef → AddByteOffset → cross-DLL Write cannot
upgrade readonly capability. Returning a reference to a wrapper's local or
by-value argument cell remains a current-frame escape. Returning caller-owned
storage through a wrapper retains the caller's lifetime.

The implementation touchpoints are ComponentBorrowPrimitives and
ComponentPlatformContext for exact Producer admission/dependencies,
ComponentBorrowAnalysis for source transfer, ComponentPlatformBorrows and
ManagedBorrowVerifier for independent checking, the existing Consumer catalog,
and Runtime borrowAddByteOffset. Protocol/profile identifiers and frozen tool
pins change together; the managed API and public C03 record shapes do not.

### Actual first failure and enum repair

The first uniform build succeeds in 21.408 seconds. The first unchanged positive
request then reaches Producer but stops before Verifier at
MANAGED_MEMORY/BORROW_BYTE_REINTERPRETATION. The physical failure is
ZeroViews 06000003 IL 191, a normal ldind.u1 from Tiny : Byte after zero offset.
Producer's older Boolean/Byte rule had treated the nominal enum as a byte
reinterpretation. The same original method also contains stind.i1 at 198 and
ldind.u1 at 201/241. This failure and every original input remain preserved.

The repair classifies scalar indirect opcodes through the enum's exact existing
`value__` field contract while retaining the nominal location, typed load/store
and normal evaluation-stack conversion. Independent Verifier uses its own
validated `EnumUnderlying` physical fact for scalar array/indirect opcode width
and signedness. Token-bearing ldobj/stobj/ldelem/stelem/ldelema still require the
exact nominal type before any primitive classification. Invalid enum metadata
cannot supply the independently required storage fact.

This is a common ordinary enum access rule, not a Tiny-specific override. The
Runtime's prior enum check/default/copy/load/store representation already
supports these typed accesses. No enum byte codec, nonzero enum byte-offset
domain, Unsafe.As permission or lifetime rule is widened. Execution coverage of
this Byte-backed case does not establish an all-eight-underlying-enum test suite.

### Complete ordinary inputs and evidence attribution

Two ordinary SDK-reference DLLs freeze their complete expected Int32 records
before either compilation. One x64/little-endian CLR process with
DOTNET_EnableHWIntrinsic=0 matches 58 scenarios and 3,945 observations with no
expectation changes. That oracle result is separate from all target acceptance.

| Root | Cases | Complete Int32 observations | Main discrimination |
| --- | ---: | ---: | --- |
| ScalarViews | 26 | 1,142 | Thirteen storage types and both native overloads; unaligned retreat, live replacement and partial writes |
| VectorViews | 10 | 2,406 | Five certified widths and both overloads; original cell/child crossings, copies and untouched bytes |
| ZeroViews | 10 | 72 | Boolean, enum, object/null, String, ordinary value, Span and typed-null identity without codecs |
| StorageAndOrder | 10 | 149 | Local/field storage, readonly reads, one-past retreat, caller lifetime, evaluation order and initialization |
| OriginalFill | 2 | 176 | Original Byte/Int32 Span.Fill over initialized guarded slices |
| Total | 58 | 3,945 | Full records, never a checksum substitute |

The original fixture contains 25 ordinary MethodDefs/bodies and 240 original call
sites. Two ordinary AddByteOffset call sites invoke the two exact definitions
through generic cross-DLL wrappers. Original SpanHelpers.Fill 06001fa2 retains
its unsigned sites 469/490/533/553 and every surrounding branch. Under the
software hardware=false policy, those four sites are not reached by the two
Fill cases; their dynamic AddByteOffset count must remain zero. Other roots
directly test the leaf. Preserve metadata coverage and execution coverage as
separate facts; do not manufacture hardware execution or replace Fill.

The repaired source002/deployed002 revision builds in 17.886 seconds and passes
request, Producer, independent Verifier, Consumer and both JavaScript outputs
in gate002. The stage times are 0.415/14.160/35.960/3.280/5.028 seconds. The
gate uses the original two DLLs, expected arrays and CLR record; CLR is not
replayed after the repair. Independent artifact auditing confirms every complete
record: 58 cases and 3,945 integers per output, 148 generated managed bodies,
30 invoked MethodDefs and 147 closed contexts. Each output observes 34 EH events
and clean final frame/EH state.

The audit accounts for every one of the 240 original ordinary calls and joins
all 593 canonical Call/New nodes, 104 existing TypeOf projections and four
original RVA initializers. It reconstructs 25 recursive vector-layout obligations
at 24 distinct original IL sites. All 183 registrations are physically joined:
148 managed bodies and 35 Runtime declarations; 18 Runtime definitions execute.
The 118 generated-but-uninvoked managed bodies include 83 SR getters, four SR
support methods and 31 retained ThrowHelper, BitCast, vector and other algorithm
bodies. No branch execution or whole-source MethodDef union credit follows from
their presence.

| Direct Runtime invocations per output | ScalarViews | VectorViews | ZeroViews | StorageAndOrder | OriginalFill | Total |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Signed AddByteOffset 06008281 | 13 | 5 | 10 | 7 | 0 | 35 |
| Unsigned AddByteOffset 0600826c | 13 | 5 | 10 | 6 | 0 | 34 |

The per-root invocation deltas exactly sum to the aggregate. Both OriginalFill
records independently show zero byte-offset calls and 88 complete observations
each. Their four original sites remain statically verified. The first audit
script used BitWidth where the current IntegerConstant wire field is Width;
its correction changes no source, fixture or publication and performs no new
pipeline or target execution. The failed audit and its original script remain
preserved alongside the successful independent review.

### Separate controls and explicit Runtime domain

Nine ordinary valid-source boundary scenarios are compiled separately and are
never executed on CLR. Their generated Probe/Observe pair records attempts,
phase and all original storage after the actual target refusal. They distinguish
unsupported target-address domains from invalid IL or fabricated CLR exceptions.
Every target invocation must leave a clean frame/EH state.

The frozen source002/deployed002 boundary chain actually passes request,
Producer, independent Verifier, Consumer and both formats. Each output executes
18 generated root calls: nine exact profile refusals and nine successful
Observe returns, comparing 180 complete integers. All six generated managed
bodies execute in ten closed contexts, and each final Runtime is clean. Signed
and unsigned offset leaves execute four and five times respectively. No CLR
boundary target, canonical mutation or ordinary permission control is included
in those counts.

| Target operation | Contract refusal |
| --- | --- |
| Nonzero signed null or unsigned-MaxValue null | NULL_REFERENCE_NONZERO_OFFSET_PROFILE |
| Before-region, beyond-end or native high-bit out-of-region formation | BYTE_OFFSET_FORMATION_EXTENT |
| Full-width read or write at one-past | BYTE_VIEW_ACCESS_EXTENT |
| Nonzero Boolean or reference cell without a byte codec | EXACT_SOFTWARE_VECTOR_BYTE_LAYOUT |

The last diagnostic is the retained width-domain guard name; it does not label
the original Boolean/reference value as a vector. These wider legal Unsafe
expressions remain unsupported by this bounded target. No temporary outside-
region coordinate, nonzero-null arithmetic, arbitrary struct/GC layout or native
address is silently admitted.

Every boundary Observe returns twenty complete Int32 values: attempt and phase
counters, completion/formation/null state, the untouched read sentinel, Boolean
and reference identity, the original marker and all eight bytes. The one-past
read/write cases record successful formation before refusing the access; none
reaches the post-operation completion marker or partially changes storage.
The nine Probe and nine Observe transitions join exactly, with zero live managed
frames, EH activations, barriers, handlers or unresolved transfers before and
after each call. Per output, the four refusal rows above occur 2/3/2/2 times.

Independent review reconstructs both the positive and boundary Runtime files
from the complete pinned template, recipe and Babel parser/generator. All 423
reconstruction pins and both whole-file byte comparisons pass. It imports no
generated Runtime or module. The combined boundary/control audit independently
checks 866 unique input pins, all 36 retained Probe/Observe transitions, every
full observation and each physical Runtime/managed/context delta. This review
performs no new compiler, canonicalizer, Verifier or target execution.

Four ordinary C# compile-only controls actually run against frozen
initial-source-001/initial-deployed-001. Each request succeeds and its one
Producer attempt refuses MANAGED_MEMORY/BORROW_PROVENANCE:

| Original ordinary control | Actual Producer diagnostic |
| --- | --- |
| Readonly source through AsRef and direct zero-offset write | write through readonly managed reference |
| Readonly source through the cross-DLL offset/write wrapper | write through readonly managed reference |
| Return a zero-offset reference to a current-frame local | current-frame or unknown reference escapes |
| Return a zero-offset reference to a by-value argument cell | current-frame or unknown reference escapes |

These are four actual Producer refusals after successful ordinary compilation,
with no Verifier, Consumer, CLR or target execution. Independent impact review
compares source001 with source002: only the enum classification in Body and
SwitchVerifier and the positive harness's new Runtime-call records change.
The control PEs contain no affected enum access, and their borrow provenance,
RequiredWrites, escape analysis and Runtime files remain byte-identical. The
four results therefore remain attributed to deployed001; the current-source
review is a justified reuse decision, not four fresh deployed002 executions.

Four distinct canonical mutations then run against frozen source002/deployed002.
They retain the original physical PEs and request, recompute all required
content hashes and each reach its exact semantic refusal on the first attempt:

| Mutation | Exact independent Verifier refusal |
| --- | --- |
| Reclassify the signed AddByteOffset helper as `borrow.add` | PLATFORM_MEMBER_SOURCE |
| Change its native displacement from NativeInt to NativeUInt in both public signature occurrences | PHYSICAL_PARAMETER_SIGNATURE |
| Delete AllowsRefStruct from its method-owned T in both public signature occurrences | PHYSICAL_GENERIC_PARAMETER |
| Move the deepest Vector64._00 field Signature edge at the original VectorViews IL 82 generic call to that method's header | GENERIC_ARGUMENT_LAYOUT_SITE_DEPENDENCY |

The last control targets Entry.VectorViews 06000002 IL 82, MethodSpec 2b000011,
calling `Operations.Vector<Vector512<Byte>>`. It preserves the real call/body,
the complete physical vector layouts and all three other same-method edges to
the original Vector64._00 field 040010d3. Only the consuming-site Origin changes.
It validates the preserved recursive generic-call obligation; it is not a
direct AddByteOffset leaf-site mutation. Header availability cannot satisfy the
original call's site requirement.

Preparation performs no tool execution. The actual semantic gate records four
successful canonicalizations and four independent Verifier refusals, with zero
Producer, CLR, Consumer or target executions and no negative publication.
Independent review reproduces the accepted baseline's complete canonical bytes,
the four exact minimal mutations, every affected catalog/method/dependency
digest and each final canonical byte stream. The failures are semantic checks,
not stale hashes, transport errors or timeouts.

Risk selection follows the actual source diff. Existing owned codecs,
complete-width access, two-phase writes, vector certificates, size queries,
element-add and raw floating operations retain their previous implementation.
The new 58-case corpus exercises the changed byte-address composition with
scalar/vector storage, live replacement, partial writes, zero types, ordinary
enum access and original Fill. The separate controls cover its new refusal and
permission edges. Earlier positive corpora retain their own profile evidence;
this round does not label them as fresh Profile35 replays.

### Reproduction, whole-source retry and acceptance boundary

The retained stage is checks/owned-byte-offset-stage beneath the same
platform-bcl-integration root. Its read-only-contract-001.md,
physical-contract-001.json and verification-plan-001.json define the complete
algorithm and discrimination matrix. fixture/positive contains the ordinary
Entry/Ordinary source, pre-execution cases/expectations, two frozen input PEs,
the original raw metadata/instruction audit and first CLR result. The separate
fixture/controls and boundary directories retain their ordinary source and
compile-only inputs. They are never sent to the CLR oracle.

Restore a frozen source/deployed revision and its shared Contracts before a
rerun. Execute the existing checks/rebuild-tools.py and checks/run-gate.py under
the retained checks/offline/no-network wrapper. The positive handoff carries the
exact fixture, extra ordinary DLL, cases and oracle paths. Use a fresh round
directory and preserve every earlier failed result. Match each request and proof
to its actual tool, module and Runtime hashes; no stale accepted proof may attest
to changed artifacts. The independent audit joins original physical call sites,
C03, current proof, both generated formats, full records and invocation deltas.

The actual one post-gate whole-source retry keeps all 1,084 roots, 184 PEs,
five provider families and 838 frozen pins. Only Scope, MechanismRevision and
the exact RuntimeSource pin change. Producer runs 27.384 seconds, passes the
prior AddByteOffset frontier, then stops at RUNTIME_PROTOCOL/
NUMERIC_CONTRACT_CONTEXT:

ElementAt 06000043 IL 53 → TryGetElementAt 060002f2 IL 112 →
SampleToList 06000304 IL 223 → Random.NextInt64 06001d23 IL 6 →
`ArgumentOutOfRangeException.ThrowIfNegative<Int64>` 06000bf1.

The current numeric platform contract rejects that closed Int64 context. This
is the actual next shared contract frontier; it is not an execution failure of
the byte-offset fixture. No Verifier, Consumer, CLR, JavaScript or combined
publication follows this Producer refusal. The roots are not reduced and the
unchanged revision is not retried. The next research step must inspect the
original generic numeric guard and its platform/body classification through the
same pipeline.

The profile23/campaign014 partitioned baseline remains 1,078 eligible original
or source-generated LINQ MethodDefs plus six resource adapters. This increment
adds no accepted whole-source union or complete-LINQ execution credit.

The accepted35 snapshot freezes 145 source/deployed files and 50 evidence pins.
Every file equals the final tested initial-deployed-002 revision. Both 110-file
source revisions, both 145-file deployment revisions and the unchanged
145-file accepted34 predecessor are checked before freezing. The accepted status
is ACCEPTED_BOUNDED_PROFILE35_OWNED_BYTE_OFFSETS_WITH_EXPLICIT_ADDRESS_LIMITS.
The evidence pins retain the first enum refusal, both real builds, corrected
positive chain, independent source/output reviews, the explicitly older four
ordinary refusals, current semantic/boundary gates and the actual next frontier.
Freezing copies verified files and executes no compiler or target.

| Decisive retained evidence | SHA256 |
| --- | --- |
| Original byte-offset contract handoff | 21676a568b502ba045208990687a2bfeca40bfd56a9c2dc811a2f12892597680 |
| Original physical definitions and Fill sites | 5bee187a13cd9b020459ca1d71906a86853f3b9c8ce3108540fa784e7efbf028 |
| Independent Producer/Verifier source review | a1bfd98d39a4d28f206b3cffbad7eed296fb5759b0c3100908557af4e74ec4da |
| Independent Runtime/Consumer source review | 6be590a39fc57b6d29b5eaffe946c7b397afaa4cb1a63d47de47e16b2b51af86 |
| Source002 manifest, 110 files | dd9b49ec1911a13b7f43fd4016f25b019a5db07186a527fdf3a2ecc1b27886f5 |
| Deployed002 manifest, 145 files | 22bfb4e2d9ed9f01f8ab483c1670d632217c2790e7fa4e61e284f3664a2dc350 |
| Frozen ordinary fixture and original CLR handoff | b4575542892c7c3688690c9492de8fd519b88892d0baf1f6d29b02f0e20d3c08 |
| First positive gate with enum refusal | af8b8aba602f5daa23af8251a8e13bcfe730221d051d33e28eac5293521e99c8 |
| Actual original enum failure | b6ab52dfc755a003be34e355c978e78c54f4607ca30f5b988c8b1cd3c0084674 |
| Successful complete positive gate002 | f564a57db272f33b5384e8ffeb299e5daa78fea56aa75357519fab4bee222252 |
| Independent complete primary artifact audit | 98fd53b8c3347621055854d3f4733e54bb5402ce42cd661723ee180a19decb51 |
| Independent final enum/harness source-delta review | fc37bd6082123ccbc5dfc20ba7ac9925cd1e31d04e296fa7bfb1d2eacd7facd3 |
| Four ordinary Producer refusals on deployed001 | 286afc9dc83f4e9cfad9b23ab618f7b5565ef76f2c03ad9b31e5ab6fe51ddce4 |
| Independent ordinary-control reuse review for source002 | 36f91e1f9dfbadcfce7676a8682fb08e23c689225048cf7b10760f2b8b49ec98 |
| Nine actual Runtime boundaries in both outputs | 5c43a7c6f3500c4dd3c01db14d5e6ff3bee49a35ef331b1cece1d47b34d853f5 |
| Four rehashed semantic controls | 40a47ddcbe1f5eb2bff505557208c9e8d617434de6cf087709f81f96e7a971b3 |
| Independent complete Runtime reconstruction | 5021f24bbe69737e9aee85a3f0c470e3cd4c056297f8f9f5a767bf8d82c213e2 |
| Independent boundary and semantic-control audit | bb6ab7cb8e1248ff2942391228a23e714222d1ca03a4d8264ff179b699285101 |
| Whole-source Profile35 retry | 42e648bfbe5f2ae79842c8dd30254edb5692a152aa97d99884956abce2fadc11 |
| Actual closed-Int64 numeric-contract frontier | 2c6a3ce79e8f148765f0deda2ab0e28cfd3d986ca4f497795228c65d7a286305 |
| Accepted35 manifest, 145 files / 50 evidence pins | b1bc11902148fae77511820e3113166d4932bd180ddb52e064c7c73f45d52004 |

Official repositories retain only this implementation-level conclusion and
matching task/contract updates. Temporary projects, raw logs, generated output,
upstream source and binary recovery material remain outside them. Document CI
does not authorize product implementation, merge, release or deployment.

## 32. Readonly RVA data and original prime-table execution

Profile36 removes the high-level ThrowIfNegative/ThrowIfLessThan Runtime roles
and retains those original managed bodies and complete exceptional branches.
The unchanged whole-source request first reaches the original HashHelpers
prime table. A general readonly static-data mechanism now admits that table
through the same Producer, independent Verifier, Consumer and shared Runtime.
This is bounded Linux research acceptance; no product implementation is authorized.

### Public representation and physical proof

C03 explicitly advances to **0.3**, adding the non-evaluating
`FieldOperand(FieldReference Field)` union member. All current component modules
use 0.3; no 0.2-compatible encoding or inferred migration is claimed. The sixteen
actual shared-contract source files are frozen beside the tested implementation.
[The public amendment](public-contracts.md#10-readonly-rva-data-and-field-identity-amendment)
is the normative representation and domain boundary.

Only an exact adjacent original `ldtoken FieldDef; call CreateSpan<T>` pair may
project to `korda.il/rva-data-reference/1`, an independently derived floor count
and the original managed `ReadOnlySpan<T>(ref T,int)` constructor. Both original
origins and source argument/evaluation order remain explicit. The field token
has same-PE ownership; the source helper/constructor metadata and full IL are
separately matched by Producer and Verifier. Ordinary static field evaluation
and initialization are not substitutes for this token operation.

Every original FieldRVA byte is public InitialData with its exact hash. A finite
primitive field or empty sealed explicit-layout blob of at most 16 MiB supplies
metadata, never
an ordinary blob runtime value. Both readers independently prove the selected
readable/nonwritable PE section, virtual/raw/file extents, natural alignment,
actual little-endian native64 element width and every FieldRVA interval in that
provider. Unknown, shared or overlapping storage refuses admission. Trailing
bytes remain present; a sub-element field produces a non-null, zero-count view.

Runtime regions are cached by exact scoped module and field, with immutable
private backing bytes and module lifetime. Equal content never merges identities.
The constructor's restricted Ref ABI witness preserves Writable=false. The
separate readonly codec supports fourteen scalar domains and eight nominal
integral enum representations; Boolean bytes are canonical, native integers
exact and floating loads preserve RawFloat bits. Ordinary Boolean/enum raw-byte
permissions remain unchanged. Full-width bounds, lifetime, source readonly
rights and RequiredWrites apply through ordinary wrappers and slices.

### Actual differential and affected gates

All rows below pass Producer, independent Verifier, Consumer and both ordinary
and compact JavaScript. Counts are **per output**, not a sum across formats.

| Gate | Root cases | Complete Int32 observations | Generated / invoked managed MethodDefs | Closed contexts |
| --- | ---: | ---: | ---: | ---: |
| Ordinary C# exact-CreateSpan view | 36 | 1,000 | 51 / 48 | 139 |
| Fresh authored PE additional domains | 22 | 378 | 37 / 34 | 92 |
| Two original prime-table getters | 4 | 292 | 6 / 5 | 5 |
| Unchanged affected Profile35 corpus | 58 | 3,945 | 148 / 30 | 147 |

The ordinary CLR corpus first passes all 50 cases and 1,390 integers. Original
IL inspection then selects 18 exact-CreateSpan roots, retaining 36 of those
cases and 1,000 observations without rewriting expectations or rerunning CLR.
Five Boolean/byte/sbyte/byte-enum getters compile to pointer constructors and
two native getters use ordinary arrays; they receive no RVA execution credit.
The first C# compilation had rejected the original native span syntax. Its
source-only repair preserved the complete prewritten expectation bytes.

The additional PE is freshly authored with MetadataBuilder; it does not patch
an original provider. Its eleven fields/getters cover the excluded scalar
representations, nominal byte enums, quiet NaN payloads, signed zero/infinities,
a seven-byte UInt16 field with one trailing byte, and a three-byte UInt64 field
whose zero-count reference remains non-null. The last is not dereferenced on
CLR. All 22 cases and 378 prewritten observations pass one CLR baseline.

The two main corpora contain 29 distinct roots and **74 generated / 71 invoked**
physical managed MethodDefs. Three original ThrowHelper bodies remain uninvoked.
The ordinary corpus records 70 RVA materializations, 18 typed views and eleven
regions totaling 262 bytes. The authored-PE corpus records 22 materializations,
eleven views and eleven regions totaling 187 bytes. Original constructors,
Slice and BitCast remain managed. Projected CreateSpan/GetSpanDataFrom and
existing InitializeArray projections receive no managed-body credit.

The getter gate executes original CoreLib get_Primes 0600a059 and unchanged
source get_Primes 060001bb, then original managed Length and Item observers.
Four returns match 292 integers, with four RVA materializations and two distinct
288-byte regions despite identical contents. Exactly one source managed body
is generated and invoked. This establishes getter execution only; GetPrime,
IsPrime, HashSet and full LINQ are not covered by that execution count.

The affected Profile35 gate reuses its original DLLs, cases and CLR oracle.
Both outputs freshly match all 3,945 integers on C03 0.3 and record zero RVA
materializations. No broader historical regression replay is claimed.

### Independent controls and retained failures

Six canonical controls retain the original request and providers, recompute
required hashes and reach their intended independent Verifier diagnostic:

| Minimal canonical mutation | Exact refusal |
| --- | --- |
| Change one InitialData byte and rehash content | RVA_PUBLIC_ORIGINAL_BYTES |
| Change the FieldOperand scope | RVA_REFERENCE_FIELD_AND_ELEMENT |
| Increase the derived floor count | VALUE_CONSTANT_LINEAGE |
| Replace nominal enum element with Int32 | RVA_REFERENCE_FIELD_AND_ELEMENT |
| Reorder constructor argument records | RVA_CONSTRUCTOR_ARGUMENT_ORDER |
| Use the metadata-only blob as an ordinary field location | RVA_DATA_ONLY_RUNTIME_VALUE |

The first five are semantic controls; the last is an explicit profile refusal.
They execute six canonicalizations and six Verifiers, with no negative Consumer,
CLR, JavaScript or publication. Two ordinary compiled write controls, direct
and cross-DLL, separately stop in the Producer with MANAGED_MEMORY /
BORROW_PROVENANCE. No invalid write executes on a target.

Seven valid-source Runtime boundary scenarios have no CLR execution. Each
ordinary/compact output records seven exact refusals followed by seven complete
Observe returns, matching 224 integers with clean frames and EH state. The
refusals are two RVA_VIEW_FORMATION_EXTENT, three RVA_VIEW_ACCESS_EXTENT and two
EXACT_SOFTWARE_VECTOR_BYTE_LAYOUT. They distinguish outside-region formation,
one-past/tail/zero-count reads and unchanged ordinary Boolean/enum byte-codec
limits. Each output records 42 materializations and five exact regions;
16 managed bodies are generated and fifteen invoked in 26 contexts.

Independent reviews reconstruct original instructions, unchanged prewritten
expectations, all minimal mutations and canonical hashes, complete generated
Runtime/modules and every recorded observation/invocation delta. A separate
late-change audit verifies that the Producer metadata repair admits scoped
RVA field identity only: ordinary field opcodes still require their previous
storage checks. Deployed005 changes only observer counter recording from004;
the compiler tools, Consumer, Runtime and shared Contracts are identical.

Actual unsuccessful attempts remain identified. The ordinary request initially
referenced a deleted historical provider-list file; the replacement list is
reconstructed from two unchanged current requests and verifies all 181 SDK PEs.
The next attempt exposed a blanket RVA identity refusal, repaired in common
Metadata while retaining ordinary access checks. The authored-PE and boundary
initial runs exposed exact assembly load-path selection issues; colocated,
byte-identical dependencies and explicit provider choices resolve them without
relaxing Verifier checks. The first getter Consumer run exposed provider-plan
JSON key ordering; canonical ordering plus a fresh run scope resolves it while
all provider facts, DLLs and expectations stay equal. None is relabeled as a
semantic or target success.

### Frozen acceptance and unchanged whole-source frontier

Accepted36 freezes 148 source/deployed files and sixteen exact C03 0.3 shared
contract files and 43 evidence pins, matching tested deployed005. Its evidence
includes the actual
failed/successful gates, independent audits and the final whole-source attempt.
The last compiler build is build004;005 is an explicitly recorded observer-only
continuation with no new compiler execution. Freezing itself executes no target.

The unchanged 1,084-root, 184-PE, five-family request verifies 879 immutable pins.
Its one Producer attempt runs 28.767 seconds and stops at HOST_CAPABILITY /
INTERNAL_CALL_BODY_BOUNDARY on:

Aggregate 06000007 IL106 → MoveNext 06000225 IL81 → HashSet constructor
0600a3c5 IL24 → Initialize 0600a3f0 IL1 → GetPrime 0600a05b IL62 →
IsPrime 0600a05a IL7 → **Math.Sqrt(Double) 06000596**.

The exact CoreLib Sqrt MethodDef has InternalCall flags and no IL. Its finite
platform contract is the next research step. No roots or original branches are
removed to bypass it. This Producer refusal is not a combined admission,
publication or execution result. The 1,078-method partitioned historical union
plus six adapters is unchanged; this increment adds no whole-LINQ acceptance.

The user's cleanup instruction deletes old archives, campaign payloads and
unused stages. The current package is standalone and contains an explicit
current-file allowlist; old archive chains and historical raw comparisons are
not recovery prerequisites. Historical document hashes retain their original
meaning without a claim that deliberately deleted bytes remain available.

| Decisive current evidence | SHA256 |
| --- | --- |
| Accepted36 manifest: 148 implementation/tool + 16 Contracts files | a2e7bfe2cc3a41a3f39df309cbf23810b8757dd7ac160ded8223c46472f6acc4 |
| Independent main positive union, 58 cases / 1,378 integers | bc785ae1ae80aea6eac2f4ea8cfc6c70c3a5851924631790106686b032fafa06 |
| Independent canonical and readonly controls | b759658b7d9f17b03e7133abe02cf88bb3f977171b7c8d8326bcc16990568faa |
| Independent late metadata and deployed005 delta | ba6ef1c1fba5057eaab6bd5df915821d0405b0956fa62126389c8e44d88fd6af |
| Independent Runtime boundary006 audit | 4d625f68d2934b9b1d3ca1e03d2b203d1bb36d56ba2a9e1daf54861b8d3d0532 |
| Independent original getter002 audit | 8e37e9ad24805c9993060371610427a6aa922dca6e0ee97c8e08ef68014eb151 |
| Complete boundary/getter Runtime and output reconstruction | a55ce498c6a841a2071509d0174c4f8a1f77bd8d9ed70b15e5f6f4a6d8458aa9 |
| Actual unchanged whole-source RVA retry | a4634293c9e5df0bd1eefc1df2a628797b82bbd9d5f0673b769a5284d446e75b |

## 33. Exact scalar square root and original prime algorithms

Profile37 resolves the preceding exact Sqrt boundary through the retained
Producer, independent Verifier, public C03, Consumer/Babel and shared Runtime.
The original CoreLib and source GetPrime/IsPrime bodies now execute, including
their exceptional and beyond-table branches. Public C03 stays **0.3**; the
sixteen shared declaration files are unchanged. This remains Linux research,
with no product implementation authority.

### Physical and numerical contract

[The platform-member contract](public-contracts.md#11-exact-binary64-square-root-platform-member)
admits only original CoreLib Math.Sqrt MethodDef 06000596, signature
`00010d0d`, with exact owner, parameter, flags, IntrinsicAttribute and provider
identity. CoreLib SHA256 is
`44c059630500c14dff53fea4d8f9fa7b52bc4a2311787ec04d9ec631cfdf1974`, MVID
`c12b3b25-0721-492f-92ae-ae6f3dce20c4`. CoreLib IsPrime 0600a05a calls it
at IL7. Source IsPrime 060001bc resolves its MemberRef through the pinned
System.Runtime forwarder to that same definition.

The new role is `korda.platform.bcl/scalar.sqrt-f64/1`, ABI 0.3. Public
execution metadata remains ManagedIl with InternalCall, IsUnmanaged=false and
a null body. Producer and Verifier independently prove that shape; the private
Runtime dispatch label supplies no managed-body credit. The common catalog
retains its exact source path/hash, signature, conservative effects and ordinary
call-site obligations. Runtime validates one by-value Double, decodes its raw
carrier once and calls Math.sqrt once.

ECMAScript 2025/2026 specifies the Number value of the real square root, with
binary64 nearest rounding and even-significand ties. It preserves both zero
signs and positive infinity; other negatives and NaNs produce numeric NaN.
The [normative links](public-contracts.md#11-exact-binary64-square-root-platform-member)
also identify the limit: numeric NaN carries no promised raw sign or payload.
The implementation therefore returns an ordinary Number and retains the
existing FLOAT_NUMERIC_NAN_BITS_PROFILE refusal on later raw NaN observation.
Original raw inputs and unrelated raw values remain observable.

The installed runtime package's VMR commit
297acf930fb0f5c07fd4e51d78e521b4ad2e5d1f maps to runtime source commit
deae2e32bf0e018e09d64597b7c59b62b73bb3ce. That source identifies the native
sqrt fallback, while the actual CLR gate pins its installed Linux x64 runtime.
No test claims which JIT/FCall route executed, native floating flags or raw
NaN encoding. The CLR environment disables hardware intrinsics and runtime
roll-forward; results are not generalized to other runtimes or host modes.

### Actual finite executions

Prewritten expectations remain byte-identical. The numeric matrix was derived
with integer square root and exact rational midpoint comparisons before any
CLR or target execution. It includes both zeros/infinities, negative one,
exact squares, irrational roots, values adjacent to four, subnormal boundaries,
the smallest normal, largest finite and both signs of quiet/signalling NaNs.
Fourteen cases compare exact non-NaN result bits. Six classify numeric NaN
without reading its result bits; their two literal zero words record the guarded
control path, not a NaN payload. Every case also observes input bits before and
after, argument evaluation, return and managed-exception state.

All positive rows pass the complete retained pipeline and both JavaScript
formats. Counts below are **per output**.

| Gate | Root cases | Complete Int32 observations | Managed generated / invoked | Closed contexts | Runtime Sqrt calls |
| --- | ---: | ---: | ---: | ---: | ---: |
| Ordinary cross-DLL scalar fixture | 20 | 280 | 8 / 7 | 8 | 20 |
| Six original CoreLib/source prime entries | 58 | 342, plus four ArgumentExceptions | 16 / 15 | 15 | 44 |
| Source-owned System.Math.Sqrt lookalike | 2 | 2 | 2 / 2 | 2 | 0 |

The scalar and prime corpora each have one actual pinned CLR baseline. The
lookalike separately matches its unchanged CLR values and executes its own
managed addition body twice. No helper is selected by its source name.
Generated but uninvoked bodies retain their explicit status. The Sqrt leaf
has zero managed calls in every gate.

The original-prime request has 182 exact provider PEs and no provider families.
Its six roots are CoreLib 0600a059/0600a05a/0600a05b and source
060001bb/060001bc/060001bd: get_Primes, IsPrime and GetPrime in each module.
Original managed ReadOnlySpan Length and Item bodies observe returned tables.
Four getter cases compare 292 integers; fifty successful scalar cases compare
fifty more, and four negative GetPrime cases observe ArgumentException with a
null ParamName. Exception messages are not an oracle.

Both modules retain their complete table and algorithm branches. Selected
cases witness first/last table boundaries, exhausted-table search, rejection
of the prime candidate 7200493 by `(candidate-1)%101`, eight following composite
candidates and acceptance of 7200511. Upper-bound cases retain the original
strict Int32.MaxValue search bound and return of the original minimum, even
when that minimum is composite or even. IsPrime(1) preserves the original true
result. No mathematical cleanup is substituted for the source algorithm.

Each output records fourteen getter calls, fourteen GetPrime calls and twenty-five
IsPrime calls **per original module**, and 44 shared Runtime Sqrt calls. Every
one of the 58 case-specific call witnesses matches its prewritten expectation.
Original managed Span observer calls are recorded separately from root/internal
algorithm calls. Two distinct module/field regions each retain all 288 bytes
and fourteen RVA materializations. Four source managed definitions are generated
and invoked. These are selected behavioral witnesses, not a branch-edge coverage
percentage or HashSet/full-LINQ execution claim.

### Refusal boundaries and independent admission

Two minimal C03 mutations are independently canonicalized with dependency and
catalog hashes recomputed. Erasing the original InternalCall flag refuses at
PHYSICAL_METHOD_EXECUTION_HEADER. Replacing the exact helper role refuses at
PLATFORM_MEMBER_SOURCE. Both are SEMANTIC_REJECTION; neither reaches Consumer,
CLR or target execution. The ordinary MathF.Sqrt control separately stops in
Producer at HOST_CAPABILITY / INTERNAL_CALL_BODY_BOUNDARY.

Three target-only probes try to observe raw bits after Sqrt of negative one,
a quiet NaN and a signalling NaN. Each output records exactly three
FLOAT_NUMERIC_NAN_BITS_PROFILE refusals and then three normal managed Observe
returns, comparing fifteen complete integers. The same Runtime records six
Sqrt calls, six ordinary wrapper calls, six argument evaluations and one
original type initializer; ten managed bodies are generated, nine invoked in
ten contexts. All managed-frame/EH state is clean after every step. Complete
ordinary/compact final states agree. No boundary probe executes on CLR or uses
a CLR NaN-bit error oracle.

The observer reconstructs the complete emitted Runtime from the shared source,
exact recipe and pinned Babel toolchain before importing either target. Positive
and boundary Runtime files differ only by their request-derived recipe. Original
adjacent support DLLs are byte-identical and selected by their actual physical
load paths. The numerical matrix, original DLLs and expectations are unchanged.

### Complete-root result and remaining mechanism

The next complete-root attempt keeps **1,084 original source MethodDefs, 184 PEs
and five provider families**, verifies **885 input pins**, and changes only
request Scope, mechanism revision and the exact Runtime pin. One Producer
process runs **31.218 seconds** and advances past the Sqrt frontier to:

Any 0600000a IL49 → GetCount 06000229 IL15 → HashSet constructor
0600a3c4 IL38 → ConstructFrom 0600a3c7 IL41 → Array.Clone 060001f6 IL1 →
Object.MemberwiseClone 06000633 IL4 → ObjectHandleOnStack.Create 060082da.

The actual failure is UNKNOWN / PROFILE_REFUSED, with the diagnostic
`struct fields require ordinary typed value/reference storage System.Object* _ptr`.
Do not relabel that recorded diagnostic as a more precise category. Original
MemberwiseClone contains its allocation, raw-data/size queries and conditional
GC-aware versus ordinary copy paths. The next research identifies the general
object-copy platform contract while
retaining shared Array, HashSet and LINQ algorithms. The platform-BCL decision
permits a precise JS implementation of incompatible CoreCLR services; this
failure does not require porting native pointers, MethodTables or the CLR GC.
No cloning implementation has been admitted in Profile37.

This failed attempt executes no Verifier, Consumer, CLR or JavaScript target and
creates no accepted combined publication. The historical partitioned inventory
of 1,078 source/generated LINQ methods plus six adapters remains separate.
Continue the unchanged whole-root request after the next material mechanism
and its finite gates; complete BCL, language, full-stack and ecosystem research
remain open.

### Frozen acceptance and independent review

Accepted37 freezes **150 implementation/tool files, sixteen unchanged C03 0.3
source files and 37 evidence pins**, exactly matching tested deployed001.
The single unified compiler build passes in 22.042 seconds. All five independent
reviews pass: Producer/Consumer/Runtime source, the separately authored Verifier
slice, scalar/identity/semantic controls, the Runtime boundary and the original
prime algorithms. Reviewers do not promote generated but uninvoked bodies or
static inspection into executed coverage.

The scalar/control audit rechecks 1,023 actual files, raw MethodDef/Param/
Intrinsic rows, mathematical midpoint bounds and every complete observation.
The Verifier review independently reconstructs its nine protocol and 43 Verifier
source aggregates and checks both new hooks without finding relaxed old checks.
The boundary audit checks 658 input pins and every saved before/after state,
plus whole Runtime reconstruction and all six emitted module files.

The original-prime audit rechecks 382 preparation pins and 245 Verifier artifact
pins, all 23 physical retained methods and sixteen generated managed bodies.
All 176 original instructions in the six roots have used C03 origins. All
18 conditional targets, fallthroughs and comparisons, plus calls, arithmetic,
conversions, returns, throws and unconditional branches, match the original IL.
Saved per-case and observer segments independently sum to all final managed,
context, Runtime and RVA counters. No additional compiler, CLR or target run
is credited to these read-only audits.

| Decisive Profile37 evidence | SHA256 |
| --- | --- |
| Accepted37: 150 core/tool and 16 unchanged Contracts files | 8f882f4ec0e05b0f29e0bc2bb1f0a24442f72c367e217582d41f0b5369e5c4cc |
| Bounded acceptance index and all decisive gates | cc8882bf1d0d8d15aa4139607777bb40a5bb5f8a2fd8cf49282b5adf627bbe30 |
| Independent Producer/Consumer/Runtime source review | aad730893a0ee45d4016911252b99f93b95c7cc49a859ac060fa1403d46cf5c2 |
| Independent Verifier physical and call-site review | f54b8c43c57f1ddfda6e30b21aeb4b4470241033883ecd1319e25e6a1ccc9b3b |
| Independent scalar and identity/control results | 481bd46da8e93b0e4fa9f825ec54b60289c701807a5c4e0e05fe36fbe8dff12d |
| Independent NaN-boundary reconstruction and results | 4f54e6e7f5fdd8fb36c8c1c6ad9add692c7778868025f6ef2e37014339ceb0a8 |
| Independent complete original-prime IL/C03/results | ffed8356c94169b7e4db0a0ae5c0698a1c2387f39f825035f063162f67d2ff73 |
| Unchanged whole-source Sqrt retry | eb267b0c9625533fa7868021929d15fc00e1f08a56475d80ad5a7a601f6e8daf |

## 34. General typed shallow copy and nominal Array upcasts

Profile38 admits the general shallow-copy platform service through the same
Producer, independent Verifier, public C03, Consumer/Babel and shared Runtime.
The original managed Array.Clone and Delegate.Clone bodies execute unchanged.
Public C03 remains **0.3**, and all sixteen declaration source files remain
byte-identical. This resolves the preceding native object-copy boundary within
the selected shared-BCL/platform-service split; it does not accept the complete
HashSet or LINQ closure.

### Exact physical service and typed storage

[The public contract](public-contracts.md#12-exact-managed-heap-shallow-copy-platform-member)
defines `korda.platform.bcl/object.memberwise-clone/1`, ABI 0.3, Managed boundary.
Only original CoreLib Object TypeDef 0200006d and MemberwiseClone MethodDef
06000633 qualify. The fixed PE hash/MVID remain those in section 33. The method
has signature `20001c`, flags 0085, implementation flags zero and a 68-byte body
with SHA256 `7a4fa6d4fe5435dab2f56b511dc446697ee58670aaf4fd809fe351e4962ea7b8`.
Its two real method attributes, locals, allocation and two copy branches remain
physical evidence. Public metadata stays FamilyOrAssembly/HideBySignature and
ManagedIl/None, with Body null under the exact Runtime catalog. It does not gain
an invented InternalCall bit or managed-body execution credit.

The Runtime copies complete ordinary class/base field plans, validated arrays
or supported boxes using existing typed storage operations. Fresh value storage
is independent; reference fields and elements preserve aliases, referents and
references back to the source. Arrays preserve actual type, covariance, rank,
lengths, bounds and flat order; empty arrays remain distinct. Boxes receive a
fresh ownerless cell and retain their exact descriptor. Copying RawFloat storage
preserves existing bit authority without conferring it on numeric NaN.

No constructor, cctor, property getter, user callback or recursive graph clone
runs inside the service. Opaque/sidecar brands are refused before ordinary
object fallback. Direct null reaches the existing managed null guard. Original
Array.Clone 060001f6 and Delegate.Clone 06000412 each retain exactly
`0228330600062a`: their original direct call at IL1 reaches the platform leaf.
Producer and Verifier independently retain caller NRE TypeShape/RuntimeAbi
dependencies, one receiver evaluation and conservative platform effects.

### Actual failures and bounded corrections

The first ordinary CLR calibration returned all 244 integers for twenty cases;
nineteen cases matched. F1's signalling Single had already become `ffc12345`
instead of the prewritten `ff812345` in both source and clone observations.
A separate three-input diagnostic recorded 114 words without an expected-value
oracle: dynamic input and direct raw storage preserved the original bits,
whereas a literal-argument helper path quieted the value before the first read.
The exact native JIT optimization was not traced. This did not establish that
clone changed the source or justify emulating the literal construction path.

Fresh ordinary fixture revision002 adds only a NoInlining SingleFromBits(Int32)
wrapper around the original BitConverter call and routes F1's four inputs
through it. Support DLL bytes and all twenty prewritten expected vectors stay
unchanged. One fresh pinned CLR process matches **20 cases / 244 Int32 values**.
The original failed fixture and diagnostic retain separate provenance.

The first Producer success then exposed a real Verifier omission: Snapshot's
original implicit System.Array-to-IEnumerable upcast failed CONVERSION_TYPE at
NodeId 20. The original IL contains no castclass. The shared assignability rule
now recognizes only the original nongeneric Array interfaces IEnumerable,
ICollection and IList, with exact module identities and rank-zero reference
definitions. Existing array-shape and unrelated conversion rules are unchanged;
the admitted implicit upcast retains Read without Throw. A unified offline
rebuild changes only Verify.cs and Verifier.dll within the already frozen
152-file deployment inventory.

The next ordinary target run matches its first seventeen cases and 228 integers,
then stops in the natural temporary-box case at LOAD_COPY_BOUNDARY. That failed
attempt is not successful box coverage, and compact/N0/L0 did not execute.
The box clone had requested a noncopying load of a structured value. A one-line
repair selects the existing `type.kind === 'value'` copy flag, exactly as the
existing unbox path does. Load, box and unbox guards remain unchanged. This
Runtime-only correction requires no additional C# build; it does require a
fresh request, Producer, Verifier, Consumer and both target formats because the
proof-bound Runtime source hash changes.

### Complete finite executions

That fresh positive003 chain passes all five stages. Its immutable matrix and
CLR baseline are unchanged. The following counts are **per JavaScript output**;
ordinary and compact each pass and have equal recorded final Runtime snapshots.

| Gate | Root calls / cases | Complete Int32 values | Managed generated / invoked | Closed contexts | Runtime clone calls |
| --- | ---: | ---: | ---: | ---: | ---: |
| Ordinary cross-DLL clone matrix | 20 | 244 | 56 / 55 | 60 | 19 |
| Nominal Array interface supplement | 3 | 31 | 3 / 3 | 3 | 0 |
| Target-only null/opaque boundary | 4 | 10 | 7 / 7 | 7 | 2 |

The main corpus covers inherited/readonly and closed generic fields, recursive
value copies, reference aliases and self-cycles, native64 values, array actual
types/covariance, vector and general-array shapes, empty extents, raw Single and
Double storage, a natural temporary boxed struct, null callvirt and an ordinary
same-name lookalike. Each output invokes original Array.Clone thirteen times,
SingleFromBits four times, CopyBox once and the source lookalike once. Base and
derived cctors each execute once. The two caught managed exceptions are
witnessed by complete returned vectors; none escapes a root. The platform clone
has zero managed calls. The sole generated but uninvoked managed definition is
original System.ThrowHelper.ThrowNotSupportedException.

The separately prewritten Array supplement passes one original CLR baseline
and the entire target chain. Its vector, 2-by-2 array and 2-by-0 array verify
all three interface identities, counts, rank, length and every enumerated
element. Three actual managed methods execute; no clone service is involved.

The boundary executes D0, O0, R0, O1 in one fresh Runtime per output. D0 is a
fresh authored PE containing `ldnull; call Array.Clone; ret`; it enters the
original managed body and observes the target's explicit NullReferenceException
guard, HResult -2147467261. O0 returns `[1,23,0,7,1]`. R0 reaches original
Delegate.Clone on the ordinary saved Func<Int32>, then refuses with plain
OBJECT_CLONE_UNSUPPORTED_CARRIER. O1 returns `[1,23,1,7,2]`. Each output records
one original Array.Clone, one original Delegate.Clone, two Runtime clone calls
ending in the expected failures, two Seven calls and one cctor. All frame/EH
state is clean after every step. The recorded ordinary/compact snapshots agree.
Neither boundary target runs on CLR;
native direct-null behavior is not an error oracle.

### Independent semantic refusal controls

All seven prewritten mutations start from the complete successful positive003
canonical file. Each changes only its selected semantic cause; Canonicalize
recomputes catalog/dependency hashes, and the independent Verifier produces the
exact expected SEMANTIC_REJECTION. Invalid artifacts never reach Consumer or
target execution.

| Mutation | Actual Verifier rule |
| --- | --- |
| Invent InternalCall on the physical clone header | PHYSICAL_METHOD_EXECUTION_HEADER |
| Replace the exact clone helper role | PLATFORM_MEMBER_SOURCE |
| Omit Allocate from the original call effects | PLATFORM_CALL_EFFECTS |
| Duplicate receiver evaluation | PLATFORM_CLONE_CALL_CONTEXT |
| Remove the caller's exact NRE TypeShape edge | MISSING_DEPENDENCY |
| Remove the caller's exact NRE RuntimeAbi edge | MISSING_DEPENDENCY |
| Retarget the implicit Array upcast to the existing unrelated Node class | CONVERSION_TYPE |

The two dependency controls require the exact missing kind/provider detail.
The last control requires the original selected NodeId detail. Original PEs,
origins, expectations and all other canonical semantics remain unchanged.

### Complete-root frontier and scope

The Profile38 initial deployment's complete-root probe keeps **1,084 original
source MethodDefs, 184 PEs and five provider families** and verifies **891 pins**.
One Producer process runs **28.115 seconds** and stops at
DISPATCH / CONSTRAINED_INSTANCE_PROFILE, with diagnostic
`Object/ValueType/Enum constrained boxing fallback is not implemented`.
The actual chain is ICollectionToArray 0600012b IL20 → original grouping
ICollection.CopyTo 0600018a IL17 → ThrowIfNegative<Int32> 06000bf1 IL16 →
ThrowNegative<T> 06000be8 IL19 → SR.Format 06002040 IL67 → String.Format
06000944 IL38 → String.FormatHelper 0600094d prefix analysis.

Independent original-PE inspection identifies FormatHelper IL73 constrained
ValueStringBuilder TypeDef 0200049f and IL79 callvirt Object.ToString 06000636.
ValueStringBuilder has an actual virtual reuse-slot override, 060047ba. The
diagnostic does not establish that this concrete dispatch requires boxing.
The body also contains localloc and a pointer-based Span constructor before
that call. General nonboxing override dispatch, complete borrow/lifetime
admission and stack-storage semantics require separate work; deleting one
guard would not establish full FormatHelper acceptance.

This probe precedes the Array Verifier and boxed-copy corrections. Producer
source and binary remain byte-identical afterward, but its request/Runtime
hash is not relabeled as a final-deployment run. It executes no Verifier,
Consumer, CLR or JavaScript target and creates no accepted combined publication.
The historical partitioned 1,078 source/generated LINQ methods plus six adapters
remain separate. Shared formatting, collection and LINQ algorithms retain their
branches; no high-level host substitute is introduced to bypass this frontier.

Bare Object and primitive/enum-box clone branches have no direct finite
differential witness. Multidimensional cases cover default contents and shape,
not nonzero multidimensional mutation. No new finalization, native header,
GC/monitor or OOM behavior is claimed. Finite clone and upcast results do not
establish complete Array, HashSet, LINQ, language, ecosystem or product acceptance.

### Frozen acceptance and independent evidence

Accepted38 freezes **152 implementation/tool files, sixteen unchanged C03 0.3
declaration files and 58 evidence pins**, exactly matching tested frozen003.
Its acceptance index joins eleven independent physical, source, contract,
bounded-fix, actual-execution and frontier reviews. Static reviews retain their
static scope; actual behavior comes from the separately recorded finite gates.
No compiler or target is rerun to create this acceptance index or snapshot.

The main independent audit verifies 623 distinct input pins, all 183 actual
provider PEs and the proof/source/assembly/publication joins. It reconstructs
the complete Runtime from the exact template/recipe/Babel inputs, regenerates
all three compact modules byte-for-byte, and checks every registration:
56 ManagedIl, nineteen Runtime and one Declaration. Five original direct clone
call sites are preserved. All 488 main observation words across both formats,
actual call/context counts and recorded snapshots agree.

The supplement and boundary-input audit independently verifies its complete
3/31 results and both freshly authored/compiled boundary PEs. The final actual
controls/boundary audit rechecks 1,507 distinct files, the full seven single-cause
mutations and every changed canonical digest. It reconstructs each mutation's
canonical transport independently. Boundary Runtime bytes match the already
independently reconstructed main Runtime except for one request hash and two
recipe fingerprint substitutions. All three ordinary/compact module pairs
preserve the complete token/registration structure: seven ManagedIl, two Runtime
and one Declaration. Every saved D0/O0/R0/O1 before/after segment, delegate
invocation, method/context sum, failure and integer agrees. The two boundary
Runtime clone calls per output end in the expected failures; they produce zero
successful clone returns. These audits execute no additional target or Verifier.

| Decisive Profile38 evidence | SHA256 |
| --- | --- |
| Accepted38: 152 core/tool and 16 unchanged Contracts files | 594e67b41ffffda98aa9cb7d34783af82b6c97317a03d9a20c4ab657334047e9 |
| Bounded acceptance index and actual gate joins | f18083965bb70aaa5cc0649464d672e998854638ce40ec2a2fe7d164352c6e87 |
| Independent exact physical/Verifier source review | 20f688dc84d97471874fe69bcdfe3ef8e0b36f7dc821ba9130cd8a3fe1e6a0fe |
| Independent final bounded semantic contract | f15505c5231cc3f33a366dd8c22955d4dd6963f3376c8516d49b5288705a2c85 |
| Independent complete main proof/Runtime/AST/observations | bcf4cecace346e862e5dbca9d7816df036f06b0f9a8c91ee685ff73446d83c21 |
| Independent supplement and boundary physical preflight | 95a1a2280fd3a460206cca9cef7c4e5b537cba3e780721b50bf88fab01777ffc |
| Independent actual seven controls and complete target boundary | 86a7b82449f5fb003fb248965894839a65db728a43126acb37c623d4306e1be6 |
| Seven canonical semantic controls | d7f45d2e0268252d0ce454f6330e404d354835ab5829cecca0bbb4a5c2a9866b |
| Target-only boundary gate | d1b7c0bfd80d077f17af9d97f51f70d3522e259432eaffaa47b34267f23401ae |
| Unchanged complete-root initial Profile38 retry | a56f28c0d7b16debdd1c88315e666d1d6642d63bef12e0d14c981292348251b9 |


## 35. Concrete ordinary and borrowed Object-slot overrides

Profile39 continues the retained Producer, independent Verifier, public C03
Consumer/Babel and Runtime. It admits the original constrained Object.ToString
call when an admitted concrete value has its own physical managed override.
Public **C03 0.3**, all sixteen shared declaration sources and the complete
Runtime template remain unchanged from accepted38. The new profile identity
binds the producer/verifier semantics; it does not introduce a new public IR
node, runtime service or high-level formatting implementation. The
[public contract](public-contracts.md#13-concrete-value-overrides-of-the-object-string-slot)
defines the exact receiver and slot boundary.

Accepted39 freezes the exact tested source002/deployed002 candidate: **155
implementation/tool files, sixteen unchanged C03 0.3 declaration files and 26
evidence pins**. Its acceptance index joins the actual positive gate, six
canonical controls, original no-own-override refusal and unchanged whole-root
attempt. Freezing this index and snapshot starts no new compiler or target.
These finite accepted results do not establish complete LINQ or product
acceptance.

### Physical cause and shared implementation

The previous complete-root attempt stopped during prefix analysis of original
String.FormatHelper. Its IL73 constrained ValueStringBuilder and IL79 callvirt
Object.ToString name a real own override, ValueStringBuilder.ToString 060047ba.
The old boxing-fallback refusal therefore described a missing compiler branch;
it did not establish a need to box this concrete ref struct. The selected fix
is common physical slot dispatch, preserving the original formatting algorithm.

The declared target is fixed CoreLib Object TypeDef 0200006d, ToString MethodDef
06000636, raw signature 20000e and its original public virtual managed header.
Both admission sides separately establish the exact type/member identity. They
accept a concrete, fully closed, nonprimitive, nonenum, nonnullable value owner
only after its ordinary complete value/ref-field representation is admitted.
An own target must be the unique nonabstract instance virtual managed method
selected by physical slot ancestry, owned by that exact receiver, nongeneric,
with String result and no explicit parameters. Names, signatures, source
spellings and observed target calls cannot substitute for that proof.

Implementation proceeds through the existing core boundaries:

1. Producer ComponentClassSlots factors the prior class-slot algorithm into a
   common resolver. Its visited ancestry follows original GetBaseDefinition
   and actual class MethodImpl declarations; candidate deduplication uses
   Module/MethodDef identity. ComponentObjectSlots applies the exact Object
   slot and own-body domain. Unrelated new-slot shadows remain separate.
2. Original prefix decoding still requires adjacent callvirt and a single
   control/EH entry. BodyBuilder preserves the exact ManagedRef<T>, original
   receiver evaluation, arguments, effects and call origin. The public
   MethodReference remains DispatchKind.Constrained with its actual type.
3. The Object declaration receives a Signature dependency at this proved own
   call. Its own override receives a real MethodBody demand and a physical
   dispatch row. RequireMethod upgrades a prior slot-only declaration before
   recursive type/slot declaration; later metadata demands cannot downgrade
   an executable root, direct call or reference facet.
4. The independent Verifier reconstructs the original slot and complete body
   closure from physical PEs and request roots. Its raw MethodImpl/ancestry
   resolver is independent of Producer rows. A later executable use still
   requires the original body; the complete body set must exactly match the
   independent demand closure, without adding unrelated generated credit.
5. Borrow verification chooses mutability from the selected actual override
   and owner metadata. It requires exactly that own target and its full
   summary, preserving initialized locations, required writes, ref-field
   permissions and escapes. Original IL supplies defensive copies. The
   Runtime uses the existing constrained-location dispatch with no boxing
   or extra copy and no new frame/lifetime authority.

Global declared-receiver closure remains conservative. Every demanded physical
implementation remains present even when it exposes an unrelated later
unsupported dependency. Concrete call-site borrow substitution excludes
impossible base/reference targets; it does not prune global closure based on
allocations or traces. Strict target-owner initialization remains attached to
the original caller and IL offset. Closed generic owners satisfy the bounded
admission predicate, but no new generic execution corpus is claimed here.
Mixed slot-only and executable-base demand upgrades are source-reviewed; the
finite gate is not a new complete base-body or GetType execution corpus.

### Original fixture and complete differential observations

Two separately compiled ordinary assemblies retain the prewritten nine-case
matrix and the same CLR oracle. The original-PE review finds eight adjacent
constrained Object.ToString sites, zero box instructions and two real
ldobj/stloc/ldloca defensive-copy paths for mutable values received as in.
Readonly value and readonly ref-struct overrides retain their original
attributes and direct readonly locations. The reference-class shadow is an
ordinary source method with no Object-slot override identity.

The cases observe actual values and reference effects, selection counters,
strict cctor count, returned string length/characters, catches and finally
counts. A ref-struct defensive copy isolates its Local field while a ref field
continues to mutate the same original referent. The throwing cases retain
mutations performed before the exception and execute their original finally
blocks; following cases retain clean execution state.

| Corpus, per ordinary or compact JavaScript output | Cases | Complete Int32 observations | Managed generated / invoked | Closed contexts |
| --- | ---: | ---: | ---: | ---: |
| Ordinary mutable/in/readonly/throw, ordinary shadow, borrowed mutable/in/readonly/throw | 9 | 65 | 37 / 37 | 37 |

The positive001 chain passes request, Producer, independent Verifier, Consumer
and the JavaScript runner. Both outputs match every prewritten integer and the
same original CLR observations. All 37 generated physical managed MethodDefs
actually execute. The exact Object.ToString declaration has public Body null,
no runtime implementation, no generated body and zero calls. Its original PE
still contains real IL; that physical fact is not import or execution credit.
The ordinary-source role records zero official source-component counters.

Ordinary and compact have identical recorded final Runtime snapshots, no
active managed/EH state and no host operation. The retained runner records EH
event counts and complete returned vectors, not per-event exception payloads
or branch-edge coverage. These facts establish the nine finite scenarios,
not arbitrary ref-like/generic dispatch or complete formatting.

The independent source and retained-positive review checks 1,041 distinct file
pins. It compares accepted38, frozen source002, deployed002 and live inputs;
joins actual physical method identities to C03/publication/runtime method
sets; matches all vectors; and checks all eight original constrained sites.
It imports no existing review conclusion and starts no additional compiler,
Verifier or target. The Runtime and sixteen shared source declarations are
byte-identical to accepted38.

### Original fallback refusal and canonical semantic controls

A separate ordinary legal source fixture N0 has a value with no own ToString
override. Its original constrained callvirt would need the inherited fallback.
One CSC compile, one request construction and one Producer attempt retain the
prewritten DISPATCH / CONSTRAINED_OBJECT_TOSTRING_OWN_OVERRIDE refusal. No
canonical publication is produced; CLR, Verifier, Consumer and targets do not
run for this control. The final coordinator initially searched stderr for the
structured code and marked its summary unexpected. Independent inspection
confirmed the exact original producer-failure.json category/code and call site,
without changing the original receipt or rerunning anything. This is a Producer
boundary witness, not an independent Verifier execution of the fallback case.

Six single-cause mutations of the complete positive C03 pass through the
canonicalizer and are refused at their prewritten independent Verifier rules. PEs, source, original
origins, expected rules and complete observation vectors remain unchanged.
Invalid canonical artifacts never reach Consumer or target execution.

| Canonical mutation | Actual independent Verifier rule |
| --- | --- |
| Replace the concrete receiver type at one original call | CONSTRAINED_MANAGED_RECEIVER |
| Remove the exact own dispatch row | DISPATCH_REQUIRED_SLOT_COUNT |
| Remove the own original managed body | DISPATCH_REQUIRED_ORIGINAL_BODY |
| Invent readonly on the selected mutable override | PHYSICAL_METHOD_EXECUTION_HEADER |
| Duplicate receiver evaluation | CALL_EVALUATION_ORDER |
| Remove the selected strict owner's cctor dependency | MISSING_DEPENDENCY |

The first three controls completed before the coordinator rejected the fourth
control's legal canonical enum-flag ordering. That stop was a coordinator check,
not a Verifier verdict or a change to the mutated semantic fact. The fourth
canonical artifact is reused byte-for-byte; only its remaining Verifier step
and the two unfinished controls run. Across both retained attempts there are
six Canonicalize processes and six Verifier processes, with no successful
control rerun, core patch, expectation rewrite or target execution.

A separate file-only audit reconstructs the full canonical transport and
applicable content hashes, matches all six original rejection artifacts and
preserves the prewritten semantic changes. The omitted-body control retains
the original MethodBody edge digest because there is no replacement body to
hash; physical original-body closure rejects it before digest validation.
This does not claim a newly valid digest for the absent body. The file audit
starts no additional canonicalizer, Verifier or target and is distinct from
the independent agent's core/positive audit.

### Actual complete-root result and next dependency

One new Producer attempt preserves the exact original **1,084 BodyRoots,
184 PEs and five provider families**, including the same 1,078 eligible
source/generated methods and six separately classified resource adapters.
The preparation and post-run review verify **903 pins**. Only Scope,
MechanismRevision and the current RuntimeSource pin change; root order,
providers, algorithms and exceptional branches do not change.

After **29.334 seconds**, Producer exits 2 at **UNKNOWN / PROFILE_REFUSED**:
original **String.FormatHelper 0600094d, IL17, opcode localloc**. The original
seven-method chain is ICollectionToArray 0600012b → grouping ICollection.CopyTo
0600018a → ThrowIfNegative<Int32> 06000bf1 → ThrowNegative<T> 06000be8 →
SR.Format 06002040 → String.Format 06000944 → String.FormatHelper 0600094d.
The prior constrained precheck now passes and inference reaches the original
instruction flow. IL17 precedes the later constrained call in bytecode order;
this is progression between compiler stages, not a claim that the target ran
through IL79 or completed FormatHelper.

The attempt has zero Verifier, Consumer, CLR and JavaScript executions and no
accepted combined publication. Its failed original body has no import credit.
The historical profile23/campaign014 partitioned 1,078-method union remains
unchanged and is not a new Profile39 whole-source generated result.

At this checkpoint the next research concerned common frame-owned storage and
the original Span constructor, preserving allocation size, initialization,
bounded typed access, lifetime, unwind cleanup and nonescape. The subsequent
fixed projection is recorded in section 36. Original Span-to-string construction,
formatting callback closure and other dependencies still need separate admission
and tests. No high-level formatter, platform string replacement or pruned error
path follows from this Profile39 result.

### Evidence and reproduction boundary

Current evidence lives outside the documentation repositories beneath
checks/constrained-object-slot-stage. The original fixture source, PE reader,
fixed expectation matrix and compiler/CLR preparation define reproduction;
source002/deployed002 identify the actual common implementation. The existing
run-positive coordinator executes the retained five-stage chain. The separate
whole-source coordinator permits only one network-denied Producer and stops
on either failure or success for review. Fresh attempts require fresh result
paths and exact matching input/source/tool pins; unchanged successful gates
are inherited, not rerun for documentation.

| Decisive Profile39 evidence | SHA256 |
| --- | --- |
| Accepted39: 155 implementation/tool and 16 unchanged declaration files | 162a90433f63ce67b89588ecc9b4740c18b79e53b5ac0cf74e6383ea5c8ef219 |
| Bounded acceptance index and actual execution joins | 13e9ae79699673dd05e5f0bfdc5d8f28deedd1cc567274b1312a036c8cb5ff97 |
| Tested deployed002, 155 implementation/tool files and 16 unchanged declarations | e3512e23c54c8d12ea19df99381db14411014847f7d3fe1b1f12743f44d5a03d |
| Actual complete positive chain | 713f2848870e98b9d3a6c75a455fe5650005221900d9ffb25cc44a1a8ebc1603 |
| Complete positive physical/proof/publication/observation joins | 9b09b0ee06ba151e238b9003cfeb9e0dd1c53fcab12ce5185b9eeea552cae541 |
| Independent core and retained-positive audit | 6babe85b7cdb7254c26da94b8556cc1777766d60a329f27096a7c9f53f98ccef |
| Independent original no-own-override refusal review | 8d209f77c08272e58579753b5062b6ec8ad2a944e7e2d86ff8d02c61213838fa |
| Completed three remaining controls, inheriting the original three | c204d89cd6394bae6539a3e4f62a87001188f7a39981028287570741ea533b17 |
| Separate file-only reconstruction of all six controls | c360cbe6c036953673f0d3f038f707dffc01a4c10711401807f46d145f8f1609 |
| Actual unchanged complete-root retry and first failure | 3ae3c3a3af140c66c5aa802b55091201422da9382a9cc8710e4005489ec4cc07 |
| Independent unchanged whole-request/pins/failure file review | c1f84b3fa768ab694cb94109a5459a78d9690aa68da09d3c70c6dabb4388433f |

## 36. Fixed frame-owned scalar storage and original Span bodies

Accepted bounded Profile40 projects a finite original localloc/Span-constructor
slice through the retained Producer, independent Verifier, public C03,
Consumer/Babel and common Runtime. It preserves original Span operations and
ordinary algorithms. Public **C03 0.3** and the sixteen declaration sources are
unchanged; the mechanism/proof revision is **40-frame-storage**. The
[storage contract](public-contracts.md#14-fixed-frame-owned-scalar-storage)
defines the physical, initialization and lifetime boundaries.

The complete fixed positive gate, separately admitted Unknown-byte Runtime
boundaries and six independent canonical semantic controls have passed. The
unchanged whole-root retry reaches a new default Comparer factory boundary.
**Accepted40** freezes the exact tested source002/deployed002 implementation:
157 implementation/tool files, sixteen unchanged declaration sources and 41
evidence pins. Its bounded acceptance index binds these actual results; creating
the index and snapshot executes no compiler or target. This acceptance does not
extend to a complete compiler, formatting closure or combined source publication.

### Original allocation and constructor proof

The preceding whole-source failure was original String.FormatHelper 0600094d
IL17 localloc. Its actual 85-byte body has fat header
`0330040055000000e7010011`, max stack 4, no EH clauses and **InitLocals=false**.
The relevant instructions are IL11 ldc.i4 512, IL16 conv.u, IL17 localloc,
IL19 ldc.i4 256 and IL24 newobj 0a000009, resolving to Span<Char>(void*, Int32).
The typed extent is exactly 512 = 256 * 2. The module's SkipLocalsInit attribute
explains compiler intent; the original method-header flag determines byte state.
The constructor's own header cannot initialize the caller's region.

All constructor identities are checked against retained CoreLib SHA256
44c059630500c14dff53fea4d8f9fa7b52bc4a2311787ec04d9ec631cfdf1974,
MVID c12b3b25-0721-492f-92ae-ae6f3dce20c4. The static PE audit records complete
headers, signatures, flags, parameter metadata, fields and original IL:

| Original constructor | MethodDef | Signature | Actual body |
| --- | --- | --- | --- |
| Span<T>(void*, Int32) | 06001f58 | 2002010f0108 | 46 IL bytes, tiny header ba |
| ReadOnlySpan<T>(void*, Int32) | 06001dac | 2002010f0108 | 46 IL bytes, tiny header ba |
| Span<T>(ref T, Int32) | 06001f5a | 20020110130008 | 15 IL bytes, tiny header 3e |
| ReadOnlySpan<T>(ref T, Int32) | 06001dae | 20020110130008 | 15 IL bytes, tiny header 3e |

The pointer overloads reject reference-containing elements and negative counts,
then store reference and length; they do not prove the allocation's extent.
The ref overloads store those fields directly. The projection therefore requires
a closed supported scalar, positive constant extent and exact byte/count/width
equality, retaining the real ref constructor and its ordinary borrow summary.
The pointer overload receives no generated or invoked managed-body credit.

Producer and independent Verifier separately prove the complete five-instruction
slice, single pointer consumer, size/count lineage, original origin, one entry,
EH region and complete projection. Each accepts the same general physical shape,
without recognizing FormatHelper's name. Pointer temporaries, arithmetic,
multiple consumers, dynamic lengths, actual zero-byte localloc and handler
allocations remain outside the initial domain. The existing public intrinsic
representation carries the actual NativeUInt size, exact element type and actual
InitLocals flag. Its transitive effects are Read, Allocate and Throw: the size
Load contributes Read in addition to allocation's own effects. The ordinary
child-effect rule is preserved.

The physical audit agrees with the retained
[official String source](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/String.Manipulation.cs)
and [Span source](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Span.cs).
Instruction initialization and owner lifetime follow the
[localloc contract](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.emit.opcodes.localloc?view=net-10.0).
These sources explain the design; exact retained PE bytes remain the experiment's
physical authority.

### Common storage, aliases and initialization

Runtime uses a private Byte source with the existing byte-view, scalar codecs,
RawFloat and ownerFrame machinery. A separate per-byte mask distinguishes Unknown
from initialized data. InitLocals=true starts with initialized zeros; false starts
Unknown even though the underlying host buffer is zero-filled. Reads validate
every byte, while full-byte writes need not read an old unknown cell. This is
host heap storage with enforced frame lifetime, not a managed T[] or native
stack allocation, and provides no numeric native address.

Every allocation creates a fresh root. Copies, slices and ref-struct fields
share the correct region and permissions. Original readonly views use existing
borrow rules without freezing valid mutable aliases. A child can return a view
of live caller storage, but cannot return its own new region. Existing escape
analysis explicitly rejects current-frame storage escapes. Owner exit releases
all regions after original finally/fault cleanup; a constructor or child return
does not release parent storage. The common frame finally retains its protected
restore/pop behavior on both managed exceptions and Runtime profile refusals.

Per-allocation, active-payload and active-region limits are respectively 16 MiB,
64 MiB and 65,536. They are explicit bounded-profile resources, checked before
allocation, with no StackOverflowException or OOM equivalence claim. Snapshots
record allocation/release totals, live/high-water storage, initialization state
counts and byte writes without exposing payloads. Unknown-byte access is a
separate Runtime diagnostic; static reference admission is not relabeled as a
complete static byte-initialization proof.

### Complete fixed ordinary execution

The prewritten fixed matrix has fourteen cases and 64 Int32 observations in two
ordinary assemblies. Two offline csc calls compile the immutable source once.
Raw PE audit confirms 22 actual positive-length localloc sites, every exact
constructor slice, legal scoped loop alias retention and the required header
flags before the unique CLR run. The unwritten-zero case requires an actual
InitLocals=true header; SkipLocalsInit cases require false. All 64 CLR values
match the prewritten matrix, without regenerating expectations.

The fixture covers scalar widths 1/2/4/8, char data, copied and sliced aliases,
readonly views, nested caller borrows, exceptional child exit and finally writes,
all-written SkipLocalsInit bytes, raw floating bit patterns, separate regions,
repeated execution of one allocation site, branches outside the slice, a
ref-struct field copy and unwritten initialized-zero reads. The loop keeps the
first allocation's alias across the second write and still reads its old value;
allocation counters alone would not establish that separation.

The unchanged ordinary request, Producer, independent Verifier, Consumer/Babel
and target runner complete in **27.366 seconds**. The positive coordinator adds
zero compiler or CLR executions. All fourteen complete vectors match both the
original CLR oracle and the prewritten expectations in each output format:

| Actual result, per ordinary or compact output | Value |
| --- | ---: |
| Root invocations / complete Int32 observations | 14 / 64 |
| Managed bodies imported / generated / actually invoked | 33 / 33 / 30 |
| Executed closed contexts | 55 |
| Dynamic allocations / releases | 23 / 23 |
| Allocated / released payload bytes | 146 / 146 |
| Peak active allocations / live payload bytes | 4 / 20 |
| Zero-initialized allocations / bytes | 22 / 142 |
| Initially Unknown allocations / bytes | 1 / 4 |
| Explicitly initialized Unknown bytes / Unknown-read failures | 4 / 0 |
| Final active allocations / live bytes | 0 / 0 |

The three generated definitions not invoked are System.ThrowHelper's
ThrowArgumentOutOfRangeException, ThrowIndexOutOfRangeException and
ThrowNotSupportedException. Their retained error branches receive no invocation
credit. Ordinary and compact final recorded states and complete observations match.
Per-case before/after snapshots and deltas verify release after every root.
Peak deltas mean increases in a shared Runtime high-water mark, not each case's
separately measured peak. The complete positive review joins physical allocation
sites, canonical/proof/publication identities, real managed calls and all vectors.
The actual Span ref constructor has 25 calls and the ReadOnlySpan ref constructor
has three; neither pointer constructor has a generated binding or call. The
readonly cases use ordinary Span conversion and do not demonstrate an executed
direct pointer-ReadOnlySpan projection. Method/context counters do not prove
exhaustive branch coverage or original FormatHelper execution.

The actual 173 explicit byte writes per variant also match a supplementary
source-derived check. That metric was not part of the original frozen matrix.
The reviewer initially wrote a total of 193 beside the correct per-case counts;
the arithmetic was corrected to 173 before using any target result. This was a
research-note correction, not a changed expectation or rerun. An independent
retained-positive audit verifies 1,210 file pins and these physical, invocation,
storage and build-lineage joins without another compiler or target execution.

### Separately admitted Unknown-byte boundaries

A third ordinary assembly is compiled once from two separately frozen legal
SkipLocalsInit cases. Raw PE audit confirms two localloc sites with InitLocals=false
and, in the second case, the byte write preceding the Int32 read. This assembly
has no CLR run or value oracle. Its normal request, Producer and independent
Verifier succeed before Consumer or JavaScript execution.

Each of two inputs runs in a fresh Runtime for each output format, giving four
actual target invocations. All four raise exact non-ManagedError
`FRAME_STORAGE_UNINITIALIZED_READ` before any completed observation. The first
case allocates one Unknown byte and reads it unwritten. The second allocates
four bytes, explicitly writes exactly one byte through the existing typed view,
then attempts an Int32 read. Its three remaining Unknown bytes prevent a value
from being exposed. It does not pass by substituting zero data.

Each invocation records one allocation and one release, one Unknown-read failure,
zero active allocations/live bytes and passing managed/EH cleanup predicates. The target records
the named error and counters only; it never reads a returned observation array or
an unknown payload. These are declared Runtime-domain refusals after successful
independent static admission, distinct from malformed-C03 controls and CLR
differential observations. The final runner's physical-root join binds its entry
to the request MethodDef and original ordinary fixture hash.

Complete frameStorage objects are retained directly. Frame/EH cleanup is retained
as the runner's checked predicate flags, not complete raw frame/EH arrays.

Independent retained-result review checks 760 file pins, rereads both original
PE sites and joins original headers, accepted proof, publication, installed
modules and all four exact errors/counters. It reports no must-fix finding and
starts no compiler, CLR, Producer, Verifier, Consumer or target.

### Six independent semantic refusals

Six single-factor mutations of the complete positive C03 have their rules and
original physical witnesses frozen before execution. Each passes once through
the canonicalizer and once through the independent Verifier. Complete affected
content/dependency hashes are reconstructed, while physical PEs, original source,
matrix and all original constructor bodies remain unchanged.

| Canonical mutation | Actual independent Verifier rule |
| --- | --- |
| Forge InitLocals=true at the original false-header allocation | FRAME_STORAGE_ACTUAL_INIT_LOCALS |
| Rebind the allocation size capture to an earlier SSA source | VALUE_CAPTURE_READ_AND_COPY |
| Change the allocation's original scalar element type | FRAME_STORAGE_ORIGINAL_ELEMENT_TYPE |
| Change the original constructor count constant | VALUE_CONSTANT_LINEAGE |
| Duplicate allocation-related evaluation in the statement order | VALUE_STATEMENT_ORDER_AND_OWNER |
| Omit the original ref constructor's MethodBody dependency | MISSING_DEPENDENCY |

All six receive exact SEMANTIC_REJECTION rules, with six canonicalizer and six
Verifier processes, zero compiler/CLR/Producer/Consumer/target executions and
zero physical input mutations. The separate file-only audit reconstructs every
single semantic change and complete canonical round trip, checks each retained
rejection and verifies changed provider digests. The dependency omission leaves
the original constructor body present; it tests the missing required edge and
does not claim a removed body or a repaired dependency. This audit adds no
canonicalizer, Verifier or target run. Legal Unknown-byte Runtime guards remain
separate from these never-executed malformed canonical inputs.

The independent retained-controls review verifies 772 pins and reconstructs all
six changes and refusals separately, with no new canonicalizer or Verifier run.

### One actual build and the observation-runner revision

The actual common build001 succeeds in **20.989 seconds**, with zero warnings
and errors, from source001 containing 122 implementation/tool sources and the
sixteen unchanged declarations. A subsequent runner-only change preserves
frame-storage snapshots, per-case deltas and cleanup checks in the existing
ordinary target runner. Source002 changes only that JavaScript file and reuses
the exact build001 binaries and five identical protocol copies; there is no
second .NET build. Deployed002 contains **157 implementation/tool files and
sixteen declaration files**. The independent source review and runner/build
lineage review identify no must-fix issue and execute no target.

### Unchanged complete-root retry and next dependency

One new Producer attempt preserves all original **1,084 roots / 184 PEs / five
families**, including the 1,078 eligible original/source-generated MethodDefs
and six separately classified resource adapters. Preparation and post-run
verification retain **1,283 input/tool/evidence pins**. Only Scope,
MechanismRevision and the exact RuntimeSource pin change in the request; the
root order, providers, original algorithms and exceptional paths are unchanged.

After **27.603 seconds**, Producer exits 2 with UNKNOWN / PROFILE_REFUSED on
the original default Comparer factory path. The retained dependency chain is
TryGetLast 0600026c → GetComparer 06000287 → Comparer<T>.get_Default 0600a2b5 →
.cctor 0600a2ba → Create 0600a2b4 → ComparerHelpers.CreateDefaultComparer
0600a2c1, IL58 → RuntimeTypeHandle.CreateInstanceForAnotherGenericParameter
06000658, IL19 → System.Runtime.CompilerServices.QCallTypeHandle..ctor(ref
RuntimeType) 060082e2. Original QCallTypeHandle has `_ptr` with field signature
060f01 (void*) and `_handle` with signature 0618 (native int). The pointer field
does not satisfy ordinary typed value/reference storage. The actual declaring
owner of CreateInstanceForAnotherGenericParameter is RuntimeTypeHandle.

The independent whole-request review verifies 1,289 pins, including the attempt's
1,283 frozen inputs and its retained results. It rereads the exact original
constructor, factory call sites and QCallTypeHandle fields without running the
compiler or target.

The first failure has moved beyond the preceding localloc refusal. This remains
a failed Producer closure attempt: its failed body has no import credit, and
Verifier, Consumer, CLR and JavaScript executions are all zero. There is no
accepted combined publication. Neither movement of the first failure nor the
finite storage gate establishes complete FormatHelper, formatting, LINQ or
thousand-method execution. The prior profile23/campaign014 partitioned inventory
retains its own historical evidence.

The next shared mechanism to research is the default Comparer generic factory
and its platform provider. Any design must preserve logical closed-type identity,
original dispatch and initialization obligations without copying native CLR
handle structures into managed storage. That mechanism has no implementation
or execution credit here. Accepted40 remains immutable while that subsequent
mechanism is researched separately.

Dynamic lengths, actual zero-byte localloc, general pointer carriers and native
interop remain separate work. Deferred ordinary C# drafts and prewritten values
are uncompiled and unexecuted; dynamic source syntax does not establish a fixed
IL pattern. Any extension must prove single evaluation, overflow/negative/zero
branches, exact typed extent and owner lifetime. Original formatting callbacks,
Span-to-string, growth/rental paths and other complete-closure dependencies
remain separate gates. Product task authorization is unchanged.

### Evidence and reproduction boundary

Current raw sources, physical inputs, offline commands and receipts live outside
the documentation repository under checks/frame-storage-stage. The ordinary
fixture, unique CLR oracle and successful gates are inherited without replay.
Fresh execution requires a fresh output and matching explicit source/deployed
and tool pins. Documentation review and evidence freezing start no compiler or
target.

| Decisive accepted Profile40 evidence | SHA256 |
| --- | --- |
| Original FormatHelper and four constructor physical audit | 78d7600f97009967ac4af5043f7d2246c5120e0379c19e9109c7048410a2f166 |
| Frozen fixed/dynamic/Unknown prewritten matrix | 2ab4b80d5e6d8fae9371d95e49f7848eecf071e1ef64664871f109a0933504d1 |
| Fixed original-PE/header review, 22 localloc sites | 73536f0581947017c73b1528c9cf47c520856a71508edc1e0c2ec21ce2fe77d3 |
| Unique fixed CLR calibration manifest, 14 cases / 64 integers | 7078fa32d4115ba9763f468b5ef0ff71021a1a69a273c95c418ea08da69d6270 |
| Complete original CLR observation vectors | 7348a393b953d3c22143a33eb76a79e4a7ba29bf320a15cfcaacfe16c46f64d7 |
| Actual successful build001 | ca2be1ed31bff8c894a06e76290a0617f304d329be6002a913c295af125dcd56 |
| Tested source002, 122 implementation/tool and 16 declaration sources | e5c293cb0f4dfc1c5fd7c375fc38e21ea4b037eb4f8c3d44a838623615f39ae7 |
| Tested deployed002, 157 implementation/tool and 16 declaration files | 99b760479f2eaee6e8810d9fc6af7bde8f98d106fccc0944181e7086a5a7e882 |
| Runner-only lineage, reusing actual build001 | 45dd295e188cac1910fba30f44e32d0b88fe5db05ef89d0b2cc0ef60b6c2d61e |
| Independent complete core source review | e2c5e50703970908f8a394c40fb452effdd2f721dc98bc3dc7f31acd827fa735 |
| Independent runner-source and build-lineage review | 4438af0b7ba79c1c71e0b111eed818a9daf42fe1fc191f811392cb94db6ffa4e |
| Actual complete fixed positive chain | 9e7d1600d86f34a9113540c1ec4ff1a4ccc972d3675c5fa092b3582626362428 |
| Complete positive physical/proof/publication/observation review | 58740634a02c38d6cd0cef29c33480da82e84fd490a385061a87fa2709f85e95 |
| Independent retained-positive and build-lineage review | ffa0a8572ec1aeaf0de107a9bff7473403b2a97caae2dd1e0cbf6656e7a4c5a7 |
| Supplementary source-derived byte-write counts and arithmetic correction | dd18e04c4f0050d3690e3b1b376b82bad5a3ea3b3188a25455c22bdc766b92b5 |
| Unknown original-PE/header/partial-write review | 615c7549ccdbc5cbfcbdc04224f4aed623efd9be056d930c14da10de7d479ae0 |
| Actual independently admitted four-guard Runtime gate, zero observations | d9c94c6591f81610eca4e72fc0b09b46191e0f4e6e68870fe103601a7123dbf9 |
| Independent final Unknown coordinator and runner static review | 469cd499ffc36b954325d6f1e54a9f1971807d0c568daaf2b9f2652b9b277236 |
| Independent retained Unknown original-PE/proof/publication/guard review | d9fff13ace1549a2942aa202f12af0098404f20449194b20c8613b2a39394cf0 |
| Six prewritten canonical semantic controls | 140ff9ba10be97aab62fb4ecac38974894c9df9f9bfcee485d7f37d9c29062e4 |
| Separate complete single-factor/hash/refusal file audit | 1b7b6d8f2f213488c87cdb26d0b32244d8d89b1296d7fbab761a616321a2fb12 |
| Independent retained control reconstruction and review | 80214d60e426554cb639cda12527f968ce60b7cda786198ffe3d2261427dcb29 |
| Actual unchanged whole-root retry and new physical frontier | c26524ace2dacb824d27f06914f46aba05f6e2f6e7ff0592917a76cb5933f97f |
| Independent whole-root/physical frontier review | cd0e830c8a2e01babde42c610c98d0a5ff58f8a2e1e4ebad95528ccf19cf0c30 |
| Bounded acceptance index | 81b3f6cf04b5e5e29a0bc34b6b760f93c6dec52e66c8456eee90694b758a99a1 |
| Immutable accepted40, 157 implementation/tool files, 16 declarations, 41 evidence pins | b073fac25dc6e8cedea51c130a697a2d2815f8ce6d9414cf473e0e8564d4f665 |
