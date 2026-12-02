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
runtime. Public C03 remains schema 0.2. No private opcode program is passed to a
JavaScript interpreter. A new research transport profile describes component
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
