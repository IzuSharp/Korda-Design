# BCL closure under actual generic contexts — round four

## 1. Outcome and scope

R4-B03 closes a specific discovery gap in
[the preceding BCL scan](bcl-closure-round4.md): the same MethodDef must be read
under each required declaring-type and method instantiation. A definition-level
quotient cannot identify the closed static field, initializer or array element
needed by a particular call. The new experiment reads actual implementation PEs,
resolves those contexts independently through System.Reflection.Metadata and
native reflection, and retains an explicit frontier when recursive substitution
can keep producing new contexts.

Fifteen new entry roots and two separately requested exact contexts produce
**60 distinct method contexts over 39 MethodDefs**, 79 root-specific method-body
observations and 380 reason edges. All **219 native metadata comparisons** match:
79 complete IL-body comparisons and 140 token resolutions. Six root queries have
an unresolved expanding frontier; the other eleven have a finite graph within the
selected static profile. Eight recorded deferral events include two contexts
subsequently read through independent finite entry paths. Nine additional
boundary controls pass.

This is metadata discovery plus seventeen native fixture executions. It changes no
shared C03 compiler/runtime, publishes no JavaScript, adds no BCL declaration-row
execution credit, and does not change the preceding 524-key / 519-row ledger
union. The earlier 59/20/42 layout campaigns were not rerun.

Finite permutation/reset recognition and the rule that a deferred context is not
processed were already established in
[language implementation §20](language-implementation.md#20-physical-size-and-on-demand-closed-generic-layouts)
and [validation §30](language-validation-round3.md#30-physical-size-finite-discovery-and-on-demand-closed-layouts).
This result reuses that design for the external BCL and field/initializer graph;
it is not a new discovery of the termination criterion or a replacement layout
factory. Product task authorization remains unchanged.

## 2. Fixed inputs and independent observations

The execution profile is Linux x64, SDK 11.0.100, runtime 11.0.0, C# 15 and
optimized net11.0 fixture IL. No additional package is required. The fixture
assembly has version 1.0.0.0 and no public-key token. Implementation assemblies
have version 11.0.0.0. System.Private.CoreLib uses token `7cec85d7bea7798e`;
System.Linq and the actual System.Runtime forwarding module use
`b03f5f7f11d50a3a`.

| Actual input | SHA-256 |
| --- | --- |
| System.Private.CoreLib.dll | `44c059630500c14dff53fea4d8f9fa7b52bc4a2311787ec04d9ec631cfdf1974` |
| System.Linq.dll | `3a4c80f3fbeb9c7a99aff53623a2db9e4bc7860cc8d5a5d89fdb95a94c29d7b3` |
| Actual System.Runtime.dll forwarding module | `d36da36c6b86bad312797f124690230170e1916a7dbac8e77f7d0b58d22319ab` |
| New fixture PE | `2e2e6bee781d0749b85e0fb489605ecbb8f6aec8318d66129c4245f54f656cc9` |
| Scanner binary | `4ac7c843f2ba27da1464248ceb85f81cc9411366e8d1d2ab64b495b9a45eaa26` |

The fixture MVID is `37892a60-cc72-4d92-a0db-ac9f2796160d`; CoreLib's is
`c12b3b25-0721-492f-92ae-ae6f3dce20c4`. These are revision observations, not
substitutes for assembly/type identity. The runtime forwarding module above is
also distinct from the System.Runtime reference assembly used for compilation.
The preceding BCL study retains that reference/implementation distinction.

The primary resolver uses PEReader, MetadataReader and an
[ISignatureTypeProvider-based MethodSpec decoder](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.metadata.methodspecification.decodesignature?view=net-10.0).
It does not call native ResolveMethod/ResolveField/ResolveType to choose the
target. The comparison lane loads exactly matching implementation bytes and
uses those native APIs with the same concrete type and method arguments.
[ResolveMethod's context parameters](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.module.resolvemethod?view=net-10.0)
refer to the containing type and method where the token occurs. They are not
interchangeable with the target method's newly decoded arguments.

The two lanes share output framing and the pinned input list. They independently
resolve metadata operands; they are not two unrelated implementations of the
entire closure strategy. Native invocation occurs only after scanning each new
fixture root. Reading metadata does not execute its body to discover targets.

## 3. Context representation and token resolution

Keep logical module identity separate from PE revision. Use the established
UTF-16 length framing for load scope, full assembly identity and module name.
Within one immutable PE, a MethodDef token is an exact physical selector. This
prototype indexes that selector with ordered closed owner and method arguments;
it does not introduce a replacement public SymbolIdentity or promise that tokens
survive recompilation. A reusable product cache must also bind the revision and
policy and use the linker's canonical member identity.

Represent a named type by module identity, full definition name and an ordered
argument vector. Keep type variables `!n` and method variables `!!n` distinct.
Represent arrays, managed references, pointers and modifiers structurally when
decoding signatures. Do not infer the owner from a method's display string.
The selected execution examples use named types and single-dimensional arrays;
merely having a decoder branch for another form does not admit its runtime
behavior.

Resolve each actual metadata operand in this order:

1. Bind AssemblyRef by full name/version/culture/token against the fixed file
   profile. Resolve TypeRefs through their real scopes and ExportedType
   forwarders, including nested type names. A same-simple-name version mismatch
   is not a successful binding. Multi-module forwarding is outside this study.
2. Decode a TypeSpec using the source context. For a MemberRef, that produces the
   target declaring type and its concrete arguments. Separately decode the member
   signature using that target definition's open type formals; target method
   formal slots remain distinct. Preserve the actual argument vector for later
   substitution, rather than erasing the declaration's formal slots during join.
3. Select exactly one target MethodDef using name, generic arity, calling
   convention, required parameter count, full parameter types and return type.
   Field selection likewise matches the open field signature, then obtains its
   actual substituted field type. A FieldDef operand already identifies its exact
   row. No inherited or
   ambiguous name-only fallback is used in this selected profile.
4. Decode MethodSpec arguments using the caller's context, check target arity,
   and attach those arguments to the already selected target definition. A target
   may exchange a declaring-type argument and a method argument; the mixed-binder
   fixture exercises that transition.
5. Read the target body, locals and signature in the resulting context. Retain
   the source module, IL offset, opcode, original metadata token/table and target
   context on each dependency edge. A failure to resolve a required context is
   an explicit failure, not permission to erase its arguments.

For each body, native GetMethodBody yields identical IL bytes. For each selected
operand, native ResolveMethod/ResolveField/ResolveType yields the same definition
and closed owner/arguments; field type is compared separately. The 140 token
checks comprise 92 MemberRefs, 29 TypeSpecs, fourteen MethodSpecs and five FieldDefs.
They are observations across roots, including one repeated mixed-binder control,
not 140 distinct definitions or executed call sites.

### 3.1. Preserved failure: closed signatures can collapse distinct overloads

An additional actual-PE control exposed a defect after the initial 51-context
baseline had passed. ClosedOverloads<T> declares Pick(T) returning 1 and Pick(Int32)
returning 2. One generic wrapper calls through its T parameter; a second calls
through an Int32 parameter. At T=Int32, both substituted signatures look identical,
but their MemberRefs still identify different open declarations. The first
resolver substituted before matching and failed with two candidates for this
valid emitted program. Native metadata retains the distinction.

The rejected fixture PE is
`4ed4f04f71574120b1c09db96b47f39009491096b20ee40aeea306ad5a16c528`;
the failed scanner is
`d7d7ec88a6e3f8bf3c52bfec560dac68f6422f928bfe97ef69a4a604f1074400`.
The unchanged PE executes natively and its wrapper expression 1+2−3 returns zero.
The final scanner and expanded fixture revisions are listed in §2.

The repair joins the MemberRef signature under the target owner's open formals,
then attaches the concrete owner arguments. Apply the same order to fields.
The final fixture also declares PickGeneric<U>(T,U) returning 11 and
PickGeneric<U>(Int32,U) returning 22, reached through corresponding wrappers at
T=Int32,U=Int64. All four targets resolve to the correct distinct MethodDefs in
both metadata lanes, and the native root returns 1+2+11+22=36. Each overload pair
has one substituted signature but two definition identities. Preserve the
earlier failure separately; initial baseline success did not establish this rule.

## 4. Actual BCL field and initializer closure

The four BCL entry fixtures call Array.Empty or Enumerable.Empty with Int32 and
String. Enumerable fixtures cast the returned value to the corresponding array
and read Length; this checks the pinned implementation used here rather than
declaring an API guarantee for every future Enumerable implementation.

| Actual definition | MethodDef | IL-body SHA-256 |
| --- | --- | --- |
| System.Array.Empty<T>() | `06000205` | `d7cd8c694f84edbb952be10456d82c6b4e2ef29ff811d0ea17cc52e69d489c71` |
| System.Array.EmptyArray<T>..cctor() | `06000242` | `656e6ae6da20c9e8c976aa1bca89b5e3e876bd3c90596428c40d4dff9d16b7e9` |
| System.Linq.Enumerable.Empty<T>() | `06000051` | `6c2f1b03079120f0cd517a61b154a4854c7ab4a9cdd46e8aaacadb83d5623129` |

The real dependency chain is Enumerable.Empty<T> to Array.Empty<T>, then the
closed EmptyArray<T>.Value field and that closed type's initializer. The
initializer's newarr operand resolves to the concrete element type. Int32 and
String share the same open MethodDef and IL-body hash but have distinct method
contexts, static fields, initializer contexts and array types. Native calls reuse
the same empty array for repeated Int32 requests and return a distinct String
array. This is a native control, not JavaScript cache implementation evidence.

Initialization edges require two different rules. Every actual static-field
access retains its closed owner and potential initializer, including accesses
inside an initializer. Entry to an ordinary static method also requires the
declaring initializer when the type lacks BeforeFieldInit. A method that returns
a constant can therefore still introduce a required initializer. The documented
[BeforeFieldInit rule](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.typeattributes?view=net-10.0)
allows a static call without forcing that initialization; do not impose the
precise rule on such a type or claim an exact eager initialization schedule.

The new StrictEntry<T>.Run returns 19 without reading its own fields. Its explicit
initializer creates T[0] and increments a separate counter. Calls under Int32 and
String produce two initializer contexts and exactly two native increments.
LooseEntry<T>.Run returns 23; its inline array initializer leaves BeforeFieldInit
set, so this method-only route has no required initializer edge. Its initializer
must still be available if a field is later accessed. This selected graph does
not claim all legal eager initialization choices or a complete runtime retention
policy.

## 5. Finite substitution and expanding requirements

Reuse the formal-position relation established in the earlier layout study. For
each call or initializer transition, record whether each source formal appears
directly in a target argument, under a type constructor, or not at all. Constants
have no source dependency. Compose these relations along the complete path to
every matching ancestor definition. A constructor-bearing edge inside a cycle
of the composed position graph witnesses potential expansion. Merely containing
another argument as a subtype is insufficient: swapping Int32 and Box<Int32> is
finite.

Each root query has its own processed/deferred sets. The 60-context total is a
deduplicated identity union of those observations, not one combined-root worklist
or a maximal global finite prefix. A product linker may share successful reads
across roots, while retaining every root's explanation and updating obligations
when an independently admitted context satisfies them.

The position graph covers both declaring-type and method slots, with separate
positions before composition. The helper Box<T> is an empty reference class.
Slot<T> has an explicit initializer assigning a static readonly T[] field to
new T[0]. Each relevant helper reads that field, forcing the closed field and
initializer dependencies to accompany its method context.

| New entry | Context transition and native request | Scanned method contexts | Unresolved frontier |
| --- | --- | ---: | ---: |
| ArrayInt / ArrayString | Array.Empty<Int32/String>(); return Length | 3 each | 0 |
| EnumerableInt / EnumerableString | Enumerable.Empty<Int32/String>(); cast and return Length | 4 each | 0 |
| Permutation | Permute<T,U> to Permute<U,T>; start Int32,Box<Int32>, depth 4 | 5 | 0 |
| MixedPermutation | Mixed<T>.Run<U> to Mixed<U>.Run<T>; same starting arguments, depth 5 | 5 | 0 |
| ConstantReset | ResetA<T> to ResetB<Box<T>> to ResetA<Int32>; start String, depth 5 | 9 | 0 |
| TransientWrap | Shift<T,U> to Shift<Box<U>,Int32>; start String,Int64, depth 6 | 9 | 0 |
| Growing | Grow<T> to Grow<Box<T>>; start Int32, depth 4 | 3 | 1 |
| MutualGrowing | GrowA<T> to GrowB<Box<T>> to GrowA<T>; start Int32, depth 5 | 5 | 1 |
| ExplicitAnchors | Three direct Grow calls at Int32, Box<Int32>, Box<Box<Int32>>, each depth zero | 7 | 1 |
| StrictTypeEntry | StrictEntry<Int32>.Run plus StrictEntry<String>.Run | 5 | 0 |
| RelaxedTypeEntry | LooseEntry<Int32>.Run | 2 | 0 |
| FieldInitializerGrowth | Read InitGrow<Int32>.Value with the mutable expansion flag false | 2 | 1 |
| CollapsedOverloads | Four wrapper calls distinguish Pick(T)/Pick(Int32) and the corresponding generic-method pair at T=Int32,U=Int64 | 9 | 0 |
| Two exact demands | Independently request Grow at one and three Box levels, depth zero | 2 each | 1 each |

At depth zero the recursive helpers return their Slot-array lengths plus a
constant: 3 for Permute, 5 for Mixed, 7 for ResetA/B, 11 for Shift, 13 for Grow,
and 17 for GrowA/B. Otherwise each adds one and invokes the stated transition at
depth minus one. Permute/Mixed also read both zero-length Slot arrays on every
call. Expected native entry results are respectively 0/0/0/0, 7, 10, 12, 17,
17, 22, 39, 38, 23, 29 and 36; both exact demand requests return 13.

ConstantReset demonstrates why a constructor on one edge does not establish
infinite growth: the return edge discards that argument. TransientWrap has a
constructor dependency from one position to another, with no sustaining cycle;
it settles to the Box<Int32>,Int32 context. Both finite graphs complete without a
global nesting or context-count cutoff.

For growth, record the exact deferred context, the repeated ancestor, composed
formal-position relation and a root-to-edge chain. Do not place an unread target
in the processed set. ExplicitAnchors first discovers a growing edge and then
reaches its target directly from another root-body call. Two such deferrals are
removed after successful metadata reads; the next expanding context remains
visible. The algorithm does not claim a maximal finite prefix of every possible
mixed graph.

FieldInitializerGrowth supplies an independent path to expansion. Its explicit
initializer assigns Value from InitGrow<Box<T>>.Value when a mutable Boolean flag
is true, otherwise 29. The flag is false for native invocation. Static discovery
still retains both branches and records the exact chain:

`entry → InitGrow<Int32>.Value → InitGrow<Int32>..cctor →
InitGrow<Box<Int32>>.Value → its .cctor obligation`.

This path contains no recursive method call instruction. Its expansion arises
from field ownership and initialization. It is not a claim that the native
false-flag run executed that branch or that method recursion is CLR-invalid.

## 6. On-demand policy and completion state

A shared executable body and an unbounded set of potential closed metadata
contexts are different resources. Preserve the open body/template once. At an
actual later demand, resolve the exact requested owner/method arguments and
derive their required fields, initializers and runtime types. Cache only a
successfully read/admitted exact context under the current revision and policy.
Keep an active marker for cycles separately from completed entries and from
deferred obligations; remove active work on failure.

The two new demand queries originate from actual earlier MemberRef/TypeSpec
transitions, with recorded source reason edges. They read Grow<Box<Int32>> and
Grow<Box<Box<Box<Int32>>>> independently. Both discover their exact Slot field
and initializer and run natively at depth zero. Both still retain a next-growth
frontier. The finite number of requests is a fixture input, not an enumeration
limit used to certify completion.

A product linker needs separate states for definition availability, successful
context decoding, finite static closure, retained expansion obligation and
runtime admission. A finite metadata graph is not sufficient execution evidence.
The 27 observed newarr sites therefore retain closed-array allocation
requirements and source chains; no JavaScript allocation implementation is
inferred. These are root-specific occurrences, not 27 distinct allocation bodies.

The preceding definition scan remains useful for implementation inventory and
route classification. It must not suppress the exact generic context when
feeding the existing linker. Nor should this bounded method-context experiment
replace the linker's concrete virtual dispatch, generic constraints, callbacks,
reflection/dynamic retention, host capabilities, EH, arbitrary inherited-member
binding or full type-layout closure. Those remain independent gates. This
scanner explicitly rejects instance-method and EH bodies outside its selected
profile. The closure strategy can expose obligations without predicting whether
every runtime branch will execute or proving termination of arbitrary programs.

## 7. Controls and reproduction gate

The nine controls verify: one MethodDef/body with distinct closed contexts;
distinct generic static fields and cctors despite shared tokens; missing method
context rejecting the Empty<T> field operand; a field token rejected as a method;
separate type/method binder positions; native empty-array reuse per closed type;
precise versus BeforeFieldInit policy with two native initializations; and a
same-simple-name CoreLib version-99 request rejected by the exact profile binder;
and two pairs of distinct MethodDefs whose substituted signatures coincide.
Missing generic arguments fail in both the metadata decoder and native resolver.

To reproduce this study, build the helper families and roots described above as
one optimized net11.0 assembly, preserving explicit versus inline initializers.
Use a separate scanner executable with no package source, the fixed runtime PE
set and the contextual decoding procedure in §3. Read every selected IL body
through PEReader; independently compare native body bytes and every concrete
call/field/type operand before accepting its observation. Invoke only the
seventeen finite native requests, then verify the root counts, context transforms,
initializer distinctions and unresolved frontiers in §5. An external watchdog
can stop a broken experiment but must never convert an unfinished graph into a
successful semantic result.

Run .NET with `DOTNET_CLI_TELEMETRY_OPTOUT=1` and
`DOTNET_SKIP_FIRST_TIME_EXPERIENCE=1`; disable build servers for the isolated
rebuild. Record fixture/scanner/source and actual module hashes before and after
the run. The scanner source checkpoint is
`64dc266d424259cf926b124a8a16d29543a3ec94ca66b700fd213f81bc1cbeee`;
the fixture source checkpoint is
`1a1bf3d79fcb0eb415126934103d1757f037fe938ede9d1c36c5e4d417ce4515`.
The final graph SHA is
`679311a28ac2acafbd3d7c5f77110a554c4efdd687e223a9b149b76ab8982c91`;
native metadata observations SHA is
`157d187b7531bb38a5ece2b042965da9cd8b1b019e7ec312170b910b6dcf7454`.

An independent reviewer reads the resolver and reruns the final scanner and
fixed fixture in a separate directory. Graph, summary, native metadata,
native execution and boundary-control JSON all match byte for byte. The reviewer
also builds independent three-position controls: (T,U,V) → (U,Box<V>,Int32)
completes, while (T,U,V) → (U,V,Box<T>) retains a growth witness. Its independently
authored Pick(T)/Pick(Int32) bodies return 7 and 70; two wrappers minus 70 return
7 natively and join distinct MethodDefs. The combined reviewer variant has 64
contexts, 353 edges, 209 matching metadata observations, seventeen passing native
requests and nine passing boundary controls. Those changed-fixture quantities
remain separate from the final base counts above.
The final independent review report SHA-256 is
`aec55c1eb8c70cb7e8e6701346e0dbd8d55751bdf60d758500eab865037c9650`.

Implementation, raw graphs, probes and logs remain temporary. The reusable
deliverable is the decoding and completion-state procedure, new fixtures,
actual-PE observations and explicit limits recorded here. No declaration or
public contract has changed.
