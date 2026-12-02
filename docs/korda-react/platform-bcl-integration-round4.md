# Platform BCL integration into the canonical compiler

Status: **first complete component accepted through the retained canonical
compiler; larger component integration in progress**, following acceptance of the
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
Producer component command, Verifier `--component`, `batch-consumer.mjs` and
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

First join ordinary delegates and public-only provider contracts without mapping
private implementation layouts onto unrelated SDK private types. Then extend
the same canonical machinery across real source methods and dependencies.
At least 1,000 distinct original managed MethodDefs must be admitted and emitted
to establish thousand-method compilation; executed methods remain a separate
count. A runtime feature flag alone does not remove unsupported physical IL.
Any target-specific feature specialization must have independently verified
selection semantics and a matching CLR oracle. Complete async/Task integration,
wider memory, reflection, host and performance questions remain open and resume
after the unified component-scale gate, as the user requested.
