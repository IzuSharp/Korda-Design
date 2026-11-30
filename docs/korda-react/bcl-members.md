# Exact BCL member inventory and admission ledger

## Scope and evidence boundaries

This ledger deepens the published B01–B34 baseline. The earlier summary of 33 families was a counting error: B34 was already present at Design `35a2f96fd5d0f567671989b9daf4d0eb426846ad`. It is not a new mathematical scope in this round. The execution host is Linux x64. Browser and Node capability constraints remain separate from the operating-system baseline.

An extracted reference member is not an implemented member. Four questions remain independent: C# binding/internal execution, managed BCL behavior, JavaScript import adaptation, and JavaScript/TypeScript export adaptation. This document identifies the managed member; [bcl-implementation.md](bcl-implementation.md) assigns its algorithm and representation; [bcl-validation.md](bcl-validation.md) records actual evidence. Existing family targets are not removed because an experimental helper is incomplete.

## Reference-surface census (BCL-R2-I01)

Roslyn 5.12.0 loaded the real 176 DLLs in `Microsoft.NETCore.App.Ref/11.0.0/ref/net11.0`, using `CSharpCompilation`, `MetadataImportOptions.All`, `GetAssemblyOrModuleSymbol`, `GetTypeMembers`, `GetMembers` and `GetDocumentationCommentId`. The extraction traversed the declaring assembly rather than counting forwarded facade symbols repeatedly. The official [reference pack build](https://github.com/dotnet/runtime/tree/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/Microsoft.NETCore.App.Ref) and [Runtime source](https://github.com/dotnet/runtime/tree/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries) are pinned to Runtime v11.0.0, MIT.

| Quantity | Actual count | Meaning |
|---|---:|---|
| Reference DLLs | 176 | Files loaded, each with SHA-256 and assembly identity |
| Declaring assemblies | 116 | Assemblies with visible declaring types |
| Visible types | 4,293 | Public/protected/protected-internal visible type tree |
| Non-accessor declarations | 63,194 | 46,507 methods, 9,828 properties, 141 events, 6,718 fields |
| Accessor methods | 12,424 | Recorded separately, linked to their property/event |
| Classified into existing 34 families | 2,869 types; 39,137 declarations | Classification, not admission or behavioral coverage |
| Unassigned review surface | 1,424 types; 24,057 declarations | Retained in the local audit; never silently treated as unsupported |

The temporary raw metadata dump is deliberately not a repository artifact. Its final extraction digest is `4572bcda67f30fd53d4196037a83bfd64e1b6c3ca2dfd033db67eb4d97d44a06`. It includes exact assembly identity, type constraints, nullable/ref/scoped/params/default metadata, declared members, accessors, explicit interface members, attributes and signature type dependencies. Signature dependencies are **not** a method-body closure. The implementation resolver must compute a separate reachable-body/helper/host closure.

Final extraction classifies accessors by the actual property/event accessor symbol set. Roslyn reports 153 imported explicit-interface accessors as `MethodKind.ExplicitInterfaceImplementation`; counting only `PropertyGet`/`PropertySet` would incorrectly include them as standalone declarations as well as property links. These members are retained under their exact property/accessor identities, with no API removal. The initial reference totals of 63,347 declarations and 12,271 accessors are superseded by the corrected disjoint counts above.

### Stable identity and implementation selection

Admission keys use full assembly identity, load scope and canonical member signature. Binary content hashes are revisions of an artifact, not managed type identity. A property row owns its exact accessors; an overload with a different ref kind, generic arity or parameter type is a different member. The local short metadata digest is only an audit index. It cannot replace the JS-C03 symbol key.

Each admitted member requires: exact declaration; chosen managed body/intrinsic/host adapter; source pin and symbol; transitive dependency resolution; observable validation/exception order; generic representation requirements; test inputs and expected observations; cost model; and one owner. A host adapter cannot serve as an implicit fallback for a missing managed algorithm.

## Curated target selection and family navigation

The selected surface is **206 types, 11,076 non-accessor declarations and 1,544 accessor methods** across all **34 published families**. These types were selected for language/runtime dependencies, ordinary portable application use, the requested Code First/interop experience and specific mature algorithms under study. Each family file states why each selected type is necessary and preserves its complete declared overloads. Types outside this selection remain an explicit review surface; no absence is classified as impossibility. Closure discovery may add required types/members.

The reference census above is not copied into the target manifest. The selected declarations are a normative API index; prototype implementations, raw extraction files and observation dumps remain outside the repositories. A product manifest can admit only resolved exact members under the declared target profile.

| Family | Selected types | Declarations | Accessors | Managed algorithm route |
|---|---:|---:|---:|---|
| [B01](bcl-members/B01.md) | 5 | 45 | 15 | CoreLib Object/ValueType/Exception plus generated type descriptors and managed EH |
| [B02](bcl-members/B02.md) | 11 | 1,452 | 91 | CoreLib fixed-width numeric implementations plus checked conversion helpers |
| [B03](bcl-members/B03.md) | 5 | 802 | 51 | CoreLib Math/MathF and numeric bit algorithms; platform transcendental accuracy is separate |
| [B04](bcl-members/B04.md) | 1 | 192 | 12 | CoreLib Decimal.DecCalc and decimal digit/format policies |
| [B05](bcl-members/B05.md) | 3 | 558 | 30 | Runtime.Numerics BigIntegerCalculator plus fixed-width Int128/UInt128 |
| [B06](bcl-members/B06.md) | 5 | 616 | 25 | CoreLib String/Char/Rune; identity, Unicode, culture and normalization remain distinct |
| [B07](bcl-members/B07.md) | 4 | 179 | 28 | CoreLib Array/ArraySegment and typed location/rank/copy operations |
| [B08](bcl-members/B08.md) | 3 | 38 | 8 | CoreLib Nullable/Tuple/ValueTuple; exact closed-type generic dispatch and value copy |
| [B09](bcl-members/B09.md) | 20 | 461 | 128 | CoreLib/System.Collections sequence, hash, linked and ordered tree algorithms |
| [B10](bcl-members/B10.md) | 8 | 420 | 105 | Immutable AVL/builder, frozen lookup and concurrent queue/dictionary algorithms with declared memory policy |
| [B11](bcl-members/B11.md) | 4 | 239 | 2 | System.Linq specialized Iterator operators, disposal, comparer, materialization and reduction policies |
| [B12](bcl-members/B12.md) | 5 | 508 | 10 | System.Linq.Expressions node factories/validation and provider-owned query translation |
| [B13](bcl-members/B13.md) | 6 | 57 | 3 | Generated method/target/invocation-list descriptors and multicast ordering |
| [B14](bcl-members/B14.md) | 7 | 212 | 29 | Task completion/continuation/builder policies; explicit Promise interop |
| [B15](bcl-members/B15.md) | 5 | 41 | 7 | Cancellation registrations and source identity; async disposal/enumeration state machines |
| [B16](bcl-members/B16.md) | 5 | 130 | 4 | Managed lock identity/reentrancy, worker storage and explicit blocking capability |
| [B17](bcl-members/B17.md) | 6 | 504 | 75 | Tick/day representation, Gregorian scalar arithmetic and separate clock/timezone providers |
| [B18](bcl-members/B18.md) | 7 | 279 | 167 | Pinned globalization data and portable policies; named ICU/provider version with explicit host differences |
| [B19](bcl-members/B19.md) | 4 | 114 | 4 | Guid layout, seeded Random algorithms, hash policy and separate secure random host provider |
| [B20](bcl-members/B20.md) | 9 | 244 | 51 | Runtime RegexParser/RegexWriter, capture/backtracking/symbolic execution; no blanket native RegExp |
| [B21](bcl-members/B21.md) | 12 | 356 | 47 | Rune/UTF utility scalar cores, fallback buffers, Encoding wrappers and byte-order primitives |
| [B22](bcl-members/B22.md) | 5 | 114 | 16 | Typed location/slice/arena and span lifetime; copy/alias and ref safety in C03/C05 |
| [B23](bcl-members/B23.md) | 7 | 410 | 89 | Source-generated metadata, Utf8JsonReader/Writer algorithms and managed serializer call scopes |
| [B24](bcl-members/B24.md) | 8 | 341 | 32 | Portable stream buffering/state plus explicit host byte source/sink and encoding dependency |
| [B25](bcl-members/B25.md) | 5 | 207 | 64 | Managed URI/header/request policies and declared fetch/Node transport capabilities |
| [B26](bcl-members/B26.md) | 6 | 362 | 110 | Retained reflection descriptors, exact lookup/binding/access checks and generic construction |
| [B27](bcl-members/B27.md) | 4 | 17 | 2 | Microsoft.CSharp binder rule selection plus generated call-site cache |
| [B28](bcl-members/B28.md) | 4 | 108 | 23 | Logical traces/source maps, monotonic clock and host diagnostic adapters |
| [B29](bcl-members/B29.md) | 5 | 52 | 20 | DataAnnotations validators and deterministic shared validation plan |
| [B30](bcl-members/B30.md) | 2 | 40 | 6 | ResourceManager fallback and linked resource/asset manifest |
| [B31](bcl-members/B31.md) | 7 | 558 | 134 | Portable path/environment facades and explicit Linux/Node/browser host capabilities |
| [B32](bcl-members/B32.md) | 5 | 478 | 55 | Verified portable IL, shared typed IR, prepared registry and dynamic domain executor |
| [B33](bcl-members/B33.md) | 5 | 84 | 8 | Ownership/weak-reference handles and explicit GC/finalization observability limits |
| [B34](bcl-members/B34.md) | 8 | 858 | 93 | Runtime scalar complex/vector/matrix/quaternion/bit algorithms, float width and accuracy policy |

## Evidence states and distinct quantities

| State | Meaning | What it does not prove |
|---|---|---|
| T | Exact selected target declaration | Implementation, call execution or behavioral acceptance |
| R | Exact key registered in the BCL research helper registry | All branches, all types or even that a caller reached it |
| S(suite) | Exact member/accessor statically referenced in a completely passing generated suite | The instruction was executed on an input |
| O(suite) | Exact final dispatch observed at runtime in that passing generated suite | Success on every call, complete branch coverage or every generic instantiation |
| BCL-R2-E… | Named compared scenario and semantic observations in the validation ledger | Whole type/family or unrelated overload acceptance |
| R3(E…) | This exact key is registered, statically referenced and actually invoked in both passing variants of the named round-three publication | All branches, the whole type, or agreement with subsequently modified providers |

The round-two publication joins **179 declaration rows** to exact BCL helper registrations, **362 rows** to static references and **336 rows** to actual attempted invocations. These are historical joins at that publication's provider revisions. A property/event row joins its explicitly listed accessors; these are row counts, not separate sums of getter/setter calls. Runtime attempts include calls that throw and retain kind/closed type arguments in the local evidence. Counts of asserted behavioral branches are not inferred from these traces.

The round-two BCL research registry contains **207 exact member keys**, including dependencies outside this selected type set. It is separate from generated managed bodies and the compiler runtime's builtin paths. Round three uses additional private exact bindings; the old 207-key number does not include them. The checked source census, selected surface, registered keys, static references, observed attempts and asserted semantic cases are six independent quantities.

Only suites whose validation lineage, published artifact hashes and recorded provider hashes agree contribute a publication's S/O joins. A changed provider requires a new publication and rerun before a current aggregate can be claimed. The round-two join includes passing language/BCL compiler suites, the actual source-port reference resolver and generated graph lane, and separately validated Full Stack sync/HTTP/writer artifacts. Private renamed algorithm types are not relabeled as their original public types. The graph member trace is the recorded direct generated invocation lane, not an inferred HTTP/browser call count. Full Stack uses its successful domain reports plus browser-provenance artifact hashes; its exact call traces remain Node observations, not an inferred browser call count. Other independently reported npm/React suites retain their own ledger rather than being silently included in these counts.

The [round-three ledger](bcl-validation-round3.md) adds exact `R3` markers to
**455 declaration rows**, joined from 460 exact keys: two B01 argument-exception
rows, four B02 rows, four B03 Double/Math rows, 30 B04 Decimal rows, 38 B05 BigInteger rows,
19 B06 String/Char/Rune rows, ten B07 Array rows, 115 B09 collection/comparer rows,
30 B11 enumeration/Enumerable rows, 64 B17 TimeSpan rows, 35 B18 comparison rows,
58 B20 Regex/capture/collection rows, 44 B21 Encoding/Decoder/Encoder/fallback rows,
one B22 MemoryMarshal array-data dependency and one B31 process-width row. These join
E01, E02b, E03b, E06, E07, E08, E09, E10, E11, E12, E13, E14, E15, E16 and E17.
Decoder.Fallback, Encoder.Fallback, List.Capacity, List.Item and Dictionary.Item
each join their getter and setter to one property row. Original
signatures, accessor links and conversion return discriminators remain intact.
Forty-nine distinct directly referenced public dependency keys outside the selected
206 types and nineteen private decode/representation/throw/weak-storage/list-storage/
hash-casing/raw-move keys remain
separate from these rows. E10 additionally invokes Regex.ToString
and Capture.ToString through exact Object.ToString virtual-slot policies; their two
slot-only keys are not added to this direct-method-reference row count. E15 also
records TimeSpan.Equals(Object) and GetHashCode through exact Object virtual slots,
plus three static-field references/type-policy reads, outside that MethodRef total.
E16 separately records 26 selected concrete keys reached only through exact virtual
slots; these are not additional direct row markers. Its private compiler/provider
composition and independent replay retain their own publication identity, rather
than relabeling the frozen shared provider as freshly tested.

The 455 rows are not added arithmetically to the older 336-row count, which may
overlap and has different provider revisions. E08 joins the specified public
CompareInfo facade while preserving E04/E05's separate portable algorithm evidence;
E09/E12 join selected public UTF-8 Decoder/Encoder state routes and E12 adds exact
Rune/text dependencies. E13 adds six public Span routes, an ASCII stateful factory
profile and seven directly invoked UTF-8 one-shot dependencies; ASCII one-shot
entries remain explicitly rejected. E14 joins 31 public List keys plus two Array
dependencies and List/null-only ToList; all 45 private-manifest keys have positive
direct references and calls, with 34 selected keys sharing 32 rows. E15 adds 68
rows after the existing exception-row overlap: 64 TimeSpan, two Int64 and two
Math dependencies. Its 71 private-manifest keys are positively invoked, with 69
direct row joins and two separately observed virtual slots. E10/E11 join invariant Regex match/capture/collection/split/
replacement/Result routes and scoped String dependencies. E02b contributes two
Double infinity predicates reached by a real consumer. E16 contributes 60 directly
invoked keys sharing 59 rows; overlap with prior publications leaves 53 new keys
and 52 new rows. Its original Dictionary bodies, Contains dependency and finite
Char/Int32/process-width dependencies pass 434 actual requests on an independently
reviewed private composition. A separate 24-input authored supplement independently
executes the original collision-threshold randomized rehash with 216 actual
native/generated hash checks; it adds no public-row credit. The full official
collision suite and other named unexecuted branches remain explicit gaps.
E17 contributes 79 direct keys sharing 78 rows;
overlap leaves 58 new keys/58 rows, including 44 B09, four B07, one B06 and nine
B11 rows. Its 412-request private Queue/Stack publication independently rebuilds
and matches native plus both JS variants. Eleven selected virtual-slot-only keys,
17 outside-inventory public dependencies and seven private dependencies remain
separate; the observed 107 public binding keys are not 107 new rows. The coordinator
reviews this exact join separately from the sealed source/behavior review. These
bounded profiles do not establish whole-type coverage. The separately sealed
[E16/E17 composed-core follow-up](bcl-validation-round3.md#frozen-composed-core-follow-up-for-e16e17-and-nan-guards)
reruns the original PEs with fresh import/emission and the composed primitive
providers. It preserves these exact member scopes and creates no additional rows. Most of the 11,076 selected declarations still
require body/dependency closure and semantic assertions.

[E18](bcl-validation-round3.md#bcl-r3-e18-original-hashset-bodies-and-typed-dependency-closure)
adds the original HashSet source-body profile and 158 ordered behavior inputs.
Its 47 retained member records, 42 compiled HashSet method definitions, 166 broader
family definitions, 32 registered public facades and thirty observed facades are
different quantities. No new direct member-to-declaration join is admitted here:
the cumulative count remains 460 keys / 455 rows, with the prior outside-inventory
and private dependencies unchanged. Two registered but unobserved facades,
unexecuted original official tests, set algebra beyond UnionWith and HashSet's
randomized collision threshold retain separate gates. Dictionary's threshold
proof does not establish the corresponding HashSet branch.

## Per-overload strategies and acceptance rules

Every row carries its exact documentation identity, full declaration, linked accessors, proposed body/semantic route and applicable acceptance rules. The type paragraph supplies full assembly identity and the canonical source family. The member suffix in a strategy is a source-symbol join target, not a claim that a same-named method body has already been reviewed. Full overload signature, generic/ref layout and source conditions must agree before replacement admission.

| Strategy | Implementable route | Required source/body join |
|---|---|---|
| SOURCE:member | Compile a selected upstream C# body or port its exact algorithm to a managed helper | Match the complete overload; record source function, validation order, closure, effects and cost |
| SEMANTIC:member | Use the named C03/C05 typed semantic lowering or runtime protocol | Match width/ref/copy/dispatch/async ABI, never name-only rewriting |
| SLOT:member | Preserve abstract/interface dispatch contract | Actual implementation selected by closed runtime type and exact slot |
| META:member | Constant, metadata or initialized field policy | Literal bits, initialization order and observable identity |
| CODEC/READER:member | Verified managed codec facade/body or strict reader/writer algorithm | Exact serializer policy and generated managed-body mapping before closure |
| PORTABLE-IL:member | Verified portable emission/loading domain | Prepared registry, exact IL validation, metadata and retained dependency closure |
| POLICY:member | Managed facade plus an explicit host/runtime policy | Record precise capability, provider, error/timing and platform limitation; no generic fallback |

| Acceptance code | Per-overload observations required |
|---|---|
| B | Real C# binding to this exact declaration, .NET oracle and generated ordinary/optimized execution |
| M | Exact metadata/constant bits, reflection shape and initialization policy |
| V | Null/range/default/overflow validation and first-failure type, ParamName, timing and post-failure state |
| R | Value copies, aliasing, ref/in/out/readonly/lifetime and span/pointer layout |
| G | Closed generic type/method arguments, constrained/interface slots, equality/hash/default policies |
| I | Reference identity, interning, stable singleton or fresh allocation when observable |
| C | Source callback order/count, mutation during callbacks, exception search and enumeration disposal |
| A | Synchronous completion versus suspension, continuation order, cancellation and cleanup |
| D | Declared encoding/culture/Unicode/number/timezone data version and semantic options |
| H | Actual Linux/Node/browser provider capability, supported operation, failure and scheduling contract |

Rules supplement each other. Member-specific algorithm obligations in the owning task remain mandatory even when a signature alone cannot reveal them. Source candidate links are namespace-qualified repository paths. Their presence is not an implementation or test claim.

## Admission closure and regression gates

1. Re-extract declarations from the pinned reference pack and compare full signatures, defaults, constraints and accessor identities; every changed overload requires a decision.
2. Bind a real C# caller, then resolve its exact managed body/helper and all dependent type initializers, copy policies, callbacks, generic descriptors, metadata, data assets and host capabilities.
3. Record original member identity and selected implementation identity/hash. Source-port bodies remain managed code; they are not NativeCallPlan adapters or an ordinary-code IL interpreter.
4. Execute official .NET and generated ordinary/optimized JavaScript against the named observations. Use runtime invocation traces only as attempted-call evidence, supplemented by branch-specific assertions.
5. Reject unresolved dependency paths with exact member/source context. Keep experimental omissions and genuine host limitations distinct; implementation difficulty never establishes impossibility.

Source/function ports, semantic costs and remaining production closure are in [bcl-implementation.md](bcl-implementation.md); actual scenarios and official test methods/data are in [bcl-validation.md](bcl-validation.md). The shared public contract declarations are authoritative for module identities, typed helper/type policies and diagnostics.
