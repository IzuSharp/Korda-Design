# Round-four generated managed objects and construction

Status: bounded research on the fixed Linux x64 runtime and Node. Product
implementation remains unauthorized. This increment extends the shared public-C03
route from [generated arrays](runtime-arrays-round4.md) with ordinary managed
class allocation, exact instance fields, real constructor bodies and direct
instance calls. The existing 807-type Contracts assembly is unchanged.

The original Tuple fixture executes **two roots and eight records**. Independently
authored class, call-order and constructor-failure fixtures execute **179 records**
across four fixed-PE publications. A separate owner development fixture executes
nine records. Each publication follows actual managed IL → public RegionBody →
separate verifier → static ordinary/compact JavaScript. Native and both generated
formats agree. The independent reviewer freshly imported and ran all 179 records
with its own oracle and runner; the nine development records remain owner evidence.

The physical BCL body join and historical member accounting belong to
[the managed-reference review](bcl-managed-reference-round4.md). Method counts,
closed instances, inputs and IL instructions are not interchangeable member counts.
The independently joined four executed members add four keys/four rows to the
historical union, making 528 keys/523 rows. That cross-publication union is not
a claim that all 528 keys ran on this candidate's public-C03 route.
Prepared interface cases and independent malformed-input materials are not
execution evidence in this increment.

## 1. Fixed execution and publication identity

The target remains SDK 11.0.100, runtime 11.0.0, C# 15 and Linux x64. Contracts
remain aggregate candidate 0.4.0, C03 wire 0.2. The optional profile is
`r4-managed-objects-c03`; preceding scalar, value and array profiles retain their
names. The emitter recipe is `r4-c03-emitter/5-managed-objects`.

| Frozen candidate-1 asset | SHA-256 |
| --- | --- |
| Contracts DLL | `4ce13a70956f425e6f1a837f7a27c11c2354d647bd594f95b1a663b956ba10c3` |
| Producer DLL | `14a50e3957a20e3ba6533e9529b45c5017a55adda8c7b94a051e6e425c25bbb7` |
| Separate verifier DLL | `c2158560567377cc2eb5f91eb8d66cda4c776122d274c96007876b7904b55d49` |
| C03-only consumer source | `710d52591dbb24e41417d51cb9a59f4222b81c0e1f18f6f2a468565c4de8ef71` |
| Shared Runtime source | `4aad86abc78f4b39d9444bb438dc93e59ce794a064179f411d57488b6bffa716` |
| Emitted Runtime | `17c09d41c7695d84dca617fed0daa60645c10b36d6d9abc88246a43e1993d51f` |
| Public Wire/protocol source | `03b2b6455fe4447299b270fe765a26fccf41deed4bc9e354c6ce1385d543c763` |
| Explicit mutation rehasher DLL | `6f3c1663481ff6f3c725fdd9cb8a135fea4479e7606ae6d0fe7cbb42f198b37a` |
| Candidate-1 seal | `38a5cafb0d416bcd3ed649bbed878b8bcca1a87ea73f3726e18c6bbce03f905b` |

Ordinary, compact and Runtime recipe fingerprints are respectively
`327444ce44685cc26221396350bac6d521353798c2d57734529e0458894f231b`,
`a53c3531f01c73bb2cf936011895f9e248f9f69400549a614f34055ae3ecffe3`
and `33436288c7be71add9d2bd6799df9db6151585f8c2957d00a2a24ae9aab068e7`.
The seal binds eleven primary assets and six helper/configuration assets. The
same seventeen assets remained unchanged during the final owner and independent
executions. The preceding array publication retains its own distinct source,
executable and recipe identities.

CoreLib's fixed PE SHA-256 remains
`44c059630500c14dff53fea4d8f9fa7b52bc4a2311787ec04d9ec631cfdf1974`.
Requests for the original and independent fixtures use their already compiled
PEs with `Builds=[]`. A Roslyn rebuild is not used as a substitute for same-PE
comparison. The two call publications deliberately differ by five instruction
opcodes, as specified in Appendix A.3.

## 2. Original body closure and exact public identity

The first attempt with the preceding array producer actually stopped at
`newobj` in PairSum, without publishing canonical C03. That two-root request
establishes one observed first blocker, not two individually examined roots.
The new profile imports both original Tuple roots and the actual provider
constructor/getter bodies. Object's constructor is retained as a real body;
its empty implementation is not replaced by a BCL-name shortcut.

| Physical CoreLib body | MethodDef | Raw IL SHA-256 |
| --- | --- | --- |
| Tuple<T1,T2> constructor | `060027ac` | `17642c6fdbddeee5e133269e6f4cc68b0d10299e1b84d1edd781b2937b9ec1f1` |
| Tuple<T1,T2>.get_Item1 | `060027aa` | `0189bff1805761315c48ecae0860b5fa11a7875bfc08ac151389fd997b309feb` |
| Tuple<T1,T2>.get_Item2 | `060027ab` | `213f9ded3a63988ae43a58cc204efce28bcfb9118b23cab2f6ea299c4f45f53d` |
| Object constructor | `06000634` | `684888c0ebb17f374298b65ee2807526c066094c701bcc7ebbe1c1095f494fc1` |

The phase-one static closure has nine closed contexts and six open MethodDefs:
two authored roots and these four provider bodies. Its eighteen token edges
include two allocations, five nonvirtual callvirt sites, one array allocation,
two Object constructor calls, four field stores and four field loads. These
closure facts are separately joined to actual generated-body call traces in the
BCL review. The two private InitOnly fields retain FieldDefs `04000669` and
`0400066a`; four closed field contexts distinguish Tuple<Int32,Int32> from
Tuple<Int32[],Int32>.

The [public C03 declarations](public-contracts-core.md) already contain
`ThisExpression`, `NewObjectExpression`, `DirectInstance`, constructor attributes
and generic owner/argument references. Instance signatures now preserve
`IsStatic=false`. The framed canonical method signature adds an explicit
`HasThis` component for an instance method; the prior static canonical form is
unchanged. This distinguishes instance signatures without folding private PE
tokens or machine-specific paths into managed identity.

Every field reference retains its defining module, field key and complete closed
declaring type arguments. Matching only the Tuple definition or the getter's
Int32 result would be insufficient: both Item2 getters have that result while
their receiver instantiations differ. A legitimate derived receiver is accepted
through the verified substituted base chain, including Tuple's direct call to
Object's constructor on the same allocation.

Dependencies include the declaring type, substituted bases, field/signature
types, referenced fields and constructor/method bodies. The verifier independently
reconstructs required edges from public definitions and RegionBody. Existing
`c03-region-body/0.2` and `c03-field-definition/0.2` content domains are unchanged;
nominal TypeShape dependencies retain their conservative exact provider PE pin.
Raw IL hashes in the table are physical evidence, not those semantic body hashes.

## 3. IL lowering and independent representation checks

| IL or metadata fact | Public C03 and admission rule |
| --- | --- |
| Instance IL argument 0 | `ThisExpression`, Value category, exact declaring type and its type parameters |
| Declared instance arguments | Parameter ordinals start at zero independently of the implicit receiver; IL indices are shifted by one |
| Reference-class newobj | `NewObjectExpression`, exact nonstatic Constructor method, Void constructor result, exact allocation result owner, ordered arguments, empty Initializers and Allocate/Throw/conservative call effects |
| Direct nonvirtual instance call | `CallExpression` with `DirectInstance`, a separate Value receiver, exact substituted target and ordered receiver/argument bindings |
| Nonvirtual callvirt | Capture receiver and arguments, evaluate `IntrinsicId("korda.il", "receiver.nonnull", 1)`, then perform the direct call |
| Reference-class ldfld/stfld | Exact `FieldExpression` Location with Value receiver; explicit typed Load/Store and Throw on possible null dereference |
| Reference-class ldflda | An ordered receiver check at address formation, followed by the retained field location; readonly field addresses are outside this profile |
| Generic value load/store/call/return | Preserve ParameterShape owner/ordinal and explicit CopyExpression/CopyRequired where the closed type may require a value copy |
| Class metadata | Preserve raw Auto layout, declared fields, substituted BaseType, constructor/readonly attributes and exact provider identity |

No receiver or argument is re-evaluated by the static emitter. Stack values are
captured before a later check or call consumes them. The consumer uses the
verified public graph and has no need to reopen the PE. Conversely, its verifier
does not claim that a different, well-typed C03 program still matches the original
IL: deleting an entire null check may describe a legal direct call. Translation
fidelity requires the fixed-PE and execution evidence in Appendix A.3.

An admitted class is an ordinary Auto-layout reference class with a finite exact
base chain. The verifier checks reference-class kind, generic substitution,
sealed-base violations and cycles by definition identity; a growing sequence of
closed arguments cannot evade the base-cycle check. Primitive CoreLib Object
retains its existing PrimitiveShape in signatures. No competing nominal Object
shape is invented to accommodate its real constructor.

Bare generic parameters are not erased to Object. At a boundary requiring copy,
the emitted operation consults the actual closed descriptor. An admitted scalar
or reference retains its value or reference identity; a nonprimitive value uses
the existing byte/GC-slot copy. The verifier checks exact copy type, Value versus
Location category and CopyRequired claims. The generic Cell cases therefore
exercise the same open field/getter/setter body with real value copies.

### Constructor flow and readonly fields

The first constructor profile is deliberately straight-line. The verifier tracks
ordered `this` provenance through executed immutable temporaries and reference
views. A base or delegating constructor call must receive that same tracked
allocation, and every normal return must follow its initialization. Delegating
chains must terminate; Object is the root. A future initializer expression cannot
retroactively establish `this` provenance for an earlier statement.

Own instance-field initialization before a base call is retained. Escape of an
uninitialized receiver through an ordinary call, argument or store is outside
the admitted pattern. A readonly instance store requires the exact declaring
constructor and tracked `this`. A base constructor can initialize its own fields
on a derived allocation; a derived constructor cannot directly claim ownership
of the base's readonly fields. Arbitrary constructor CFG and other valid CLI
patterns remain profile gaps, not declarations that the CLI itself forbids them.

## 4. One Runtime for objects, values, arrays and statics

The existing runtime registry owns each class declaration, closed base/field plan,
methods and static initialization state. A private object brand associates one
carrier with its exact closed managed type and logical field slots. A slot key
includes the field symbol and the full closed declaring owner, so inherited or
same-named fields cannot collide. This is logical managed object storage; no CLR
physical reference-class size or field-offset claim is made.

Allocation defaults all base and derived slots once. Scalar fields receive their
typed zero, references receive null, and nested values use the existing value
layout and reference-slot mechanism. Base/delegating calls reuse the same carrier
without reinitializing earlier fields. Reference assignment follows the exact
base chain. Value fields copy their storage while preserving contained reference
identities; reference fields retain the original carrier or array identity.

Static generated functions retain their established ABI. An instance function
adds an explicit receiver: `(typeArgs, methodArgs, self, ...args)`. Registration
records include static/constructor markers and receiver/parameter descriptor
functions. `newObject`, `callInstance` and the explicit receiver check use the
same Runtime and registration transaction. Forged or foreign-runtime class
carriers cannot enter a typed instance method; ordinary Object host-token inputs
retain their earlier explicitly bounded bridge policy.

Constructor arguments execute before the allocation operation reaches the target
initializer/body. Strict initialization uses the existing once/failure state;
an ordinary reference-class instance call is not itself a strict cctor trigger.
BeforeFieldInit retains the earlier selected field-triggered policy. The
underlying rules are identified by
[ECMA-335, sixth edition](https://ecma-international.org/wp-content/uploads/ECMA-335_6th_edition_june_2012.pdf),
I.8.9.5 and II.16.1.2; this profile adds a narrower tracked-this constructor rule.

Construction failure does not undo side effects already performed by that
constructor. If it has published `this`, the caller can later observe the
partially initialized object. A subsequent allocation can still succeed. This
is distinct from a failing static initializer's cached failure. The independent
23-record sequence actually observes this distinction without an IL exception
handler in the imported methods.

### Direct call, null and ordered effects

ECMA-335 I.8.4.2 permits a null instance receiver with a qualification for methods
on generic types; I.8.4.4 separately describes nonvirtual invocation. The present
positive null-this observations use nongeneric receivers. Generic null-this has
not been established here, and a narrow literal-null producer refusal does not
mean every indirect route is rejected.

[Newobj](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.emit.opcodes.newobj?view=net-11.0)
identifies the constructor and supplies the newly allocated, defaulted receiver.
[Callvirt](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.emit.opcodes.callvirt?view=net-10.0)
also applies to nonvirtual instance targets and requires its receiver null check.
The original and five-opcode-patched PEs demonstrate the consequences: a null
direct Constant call returns 31; a null direct Read enters its body and fails on
the field access; original callvirt fails before entering either body, after all
argument effects. Argument division can fail before the invocation is reached.
These are observed instruction-order results, not an optimization assumption.

## 5. Actual failures retained and repaired

The owner development fixture first exposed a Boolean-origin arithmetic error.
Its generic struct-copy result was 15 natively but 9 in both generated formats
for all three inputs. The reference/value copy itself was not the failure: the
stack inference retained Boolean after bit-mask arithmetic had promoted the
emitted value to Int32. A subsequent CFG spill normalized the accumulated mask
back to Boolean and lost two bits.

Inference now applies the same arithmetic promotion as expression emission.
Small integer/Boolean arithmetic enters the admitted Int32 stack category;
merges update compatible stack types and revisit affected successors to a fixed
point. Signedness-specific division/remainder and shifts retain their existing
operation rules. Boolean field storage remains typed Boolean. The repair was
executed against the same development PE before regenerating the final candidate.
The initial failure, old producer source/DLL and both output formats remain
separately identified; the final nine-record publication is not a replacement
native oracle.

A private registration control found a diagnostic-boundary defect, not a false
execution acceptance. A receiver descriptor returning null was rejected during
framed-key parsing. The explicit receiver-descriptor guard now rejects it before
allocation/type-key parsing. The preserved before report has 50/52 passing
observations, with that one definition failing its expected diagnostic in two
formats. The final report has 52/52. Ordinary valid behavior is unchanged by this
guard.

## 6. Execution, author controls and independent scope

| Final publication | Records per lane | Open methods | Public expressions |
| --- | ---: | ---: | ---: |
| Original Tuple roots | 8 | 6 | 135 |
| Independent objects | 84 | 19 | 1467 |
| Independent original callvirt | 36 | 18 | 236 |
| Independent patched direct call | 36 | 18 | 221 |
| Independent constructor failure | 23 | 11 | 219 |
| Owner development mechanism | 9 | 7 | 357 |

The first five rows are not one merged program. In particular, the two call PEs
are separate publications with separate initialization state. Repeated provider
definitions are not counted repeatedly as BCL coverage.

The independent 179-record review is bound by SHA-256
`4ea39afd10197f98f53730371d81ad5cebb02a3a443b7d365026d407289934ec`.
It freshly imported the four original PEs, invoked the separate verifier, emitted
both formats, ran a separately authored native oracle and JS runner, and compared
complete records byte-for-byte. All four canonical hashes equal the author's
final publications; all seventeen sealed assets remained unchanged.

The separate independent Tuple execution report is
`c2d8e717f2b3008cce5359be5a61eb8dcb920cbf5b410a8653779a1589f0ed12`;
its actual member join is
`b9b406d935058e6f91e9371e7581d20d5294011a450e0f4c87688876c925b1f8`.
Both generated formats record Object constructor 8, Tuple constructor 8, Item1
11 and Item2 8 calls. These are actual body calls, not just reachable definitions.

### Author C03 controls

The author actually executed one legal roundtrip and 28 refusal definitions.
Body-changing cases explicitly reserialized through public Wire and refreshed
existing body pins; missing-edge and wrong-domain cases kept their intended
defect. The positive canonical remained byte-identical. The verifier, Contracts,
protocol, helper and source canonical are exactly those of the final candidate;
only the later Runtime diagnostic guard changed, so these controls were not
presented as a newly repeated independent set.
The 29-control report identity is
`f15062548ee4e4503fc6cec2743873a5c4651e9f2628cce1b287d5588bcb4ba2`.

| Definition | Observed boundary |
| --- | --- |
| Legal Wire roundtrip | Accepted; canonical bytes unchanged |
| This in static method; wrong This owner | Exact instance owner/type/category refusal, two definitions |
| This changed to Location | Value category refusal |
| Implicit receiver used as declared argument ordinal | Parameter type refusal |
| Allocation targets getter; constructor marked static | Constructor signature refusal, two definitions |
| Allocation result has wrong closed owner | Exact allocation owner/result refusal |
| Allocation of abstract owner | Concrete reference owner refusal |
| Allocation argument order changed | Evaluation-order refusal |
| Allocation lacks Throw; lacks Allocate | Required-effect refusal, two definitions |
| Direct instance call lacks receiver | Dispatch/receiver refusal |
| Item2 call uses other closed Tuple owner | Substituted receiver refusal despite the same Int32 result |
| Field reference uses other owner arguments | Exact class field receiver/owner refusal |
| Readonly store uses non-this; occurs in ordinary method | Writable-location refusal, two definitions |
| Generic CopyType wrong; generic load omits CopyRequired | Exact copy/load contract refusal, two definitions |
| Class base cycle | Cyclic base refusal |
| Constructor-to-Object body edge removed | Missing exact MethodBody dependency refusal |
| Raw IL hash substituted for semantic body content | Content-domain/value refusal |
| Receiver check lacks Throw; class field lacks Throw | Required-effect refusal, two definitions |
| Nonempty NewObject initializer list | Current allocation-profile refusal |
| Base-call node exists but its statement is not executed | Constructor returns before base initialization refusal |
| Constructor delegation cycle | Constructor-chain refusal |
| Instance key loses HasThis component | Signature identity refusal |
| Constructor name and attributes disagree | Exact constructor signature/owner refusal |

The Runtime control set has 26 observations per format, 52 total. It includes
valid generated invocation; five malformed registration descriptors with five
rollback-state observations; four invalid call-time descriptor/arity cases with
four before-body trace observations; a typed getter; forged and foreign-runtime
receiver refusals with unchanged traces; readonly write outside construction;
and constructor invocation on an existing object. Appendix B gives the concrete
operations. These private checks are distinct from public-C03 verification.
The final Runtime report is
`8e38833374bad31bdf612f6321d7b049f27047327b455f9d19ce81dd4e430a7a`;
the retained before report is
`158ae68a0fdef22f277bf3d45db3cd132c94097c309d5fe68938e542eb816bee`.

The independently prepared 21 raw mutation files and independent Wire helper
remain unexecuted in this independent review. Their preparation supplies
no additional acceptance/refusal count. The independent review covers legal
fixed-PE execution and source review; it does not establish an independently
completed adversarial C03 audit.
The separate twelve-item read-only source inspection is identified by
`f31b8ad77ea70f7a8f905f9c7db0b09daf21a5e0659cae70ca5f45ee529f0cc9`;
it contributes zero target executions and zero new admission executions, and
explicitly records the remaining generic-null-this boundary.

## 7. Affected current mechanisms and remaining limits

The final shared core also received the already prepared current regressions;
none adds new member credit. The owner replayed ten source observations across
the generic/static-field and exact-identity-collision publications through all
three lanes. Its 26 existing C03/publication controls were refused, six malformed
PE controls produced no canonical, the existing valid EH body remained a profile
gap, and all eight registration/rollback controls passed. This report is
`e9105875a6fb58b6702cfce19ff440ba862da0e5418bd67aeb40ea444e62cde9`.
It only redirects the prior definitions to fresh output directories.

Independent affected execution covered the current 149 array observations,
130 value/default/closure observations, 138 numeric observations, their existing
semantic/effect controls and the current toolchain generations/workers/refusal
sequence. The corresponding mechanisms and original definitions remain in
[arrays](runtime-arrays-round4.md), [generated values](runtime-generated-values-round4.md),
[numeric validation](numeric-validation-round4.md) and
[toolchain validation](toolchain-validation-round4.md). The BCL review records
the separate 64-member/3,210-input affected replay. This does not replay historical
language/collection campaigns or retroactively replace their evidence identities.

| Independent affected scope | Report SHA-256 |
| --- | --- |
| Arrays: additional 99 records | `a460344770f5620ea86d44554b800d943b690573b276aba25c2a669f17f1a5e4` |
| Arrays: original 50 records / 27 actual MethodDefs | `96776f66f52bc0a1a4e1f3c2e489a6be25fd465889cf495e2c981dc4a1c3d44d` |
| Values: 130 records, existing 22 semantic controls and two missing-provider rollback routes | `599932d72724efb26b045d603aaf338e50b873b53f04eb1484f6209b3aa37515` |
| Numerics: 138 records, including 38 exceptions, and existing 16 effect controls | `f16bf31a60438dedf95f5ac1539d56baf49685f62ec2d2f7c7e92a786f689d7f` |
| BCL scalars: 64 members / 3,210 records | `047c9a751208a86311b669bcb25d7c5b14ddd429ee3a531be392454ad7a00dc8` |
| Toolchain: eight current stages | `ab3a0239d3f91b76a07464d105bf0ae7bea1b8f183a5738696bcaa2887789467` |

Interface/virtual dispatch, value-type instance calls, arbitrary constructor CFG,
general byref calls/returns, delegates/finalizers, non-Auto class layout and broad
generic-constraint completeness remain outside the demonstrated profile. The
prepared ITuple.Length and alternate implementation/null cases are a later gate;
their constant results cannot justify direct-call substitution now. Object host
tokens, branded class carriers and managed String carriers keep their distinct
documented boundaries. General reflection, cross-runtime object transport and
physical CLR object layout are not established by these observations.

## Appendix A. Reconstructible fixed-PE observation definitions

The following definitions preserve operations, ordered inputs and expected
results without retaining temporary projects or raw outputs in this repository.
All integer operations designated `wrap` use unchecked signed Int32 arithmetic.
Let `Min=-2147483648`, `Max=2147483647`, and `eqref` mean managed reference identity.
Host tokens `a` and `b` denote distinct plain reference objects; repeated `a`
arguments within an invocation denote the same object. Null remains null.
ReferenceEquals-shaped source checks in these fixtures lower to reference
comparison instructions; they do not add an Object.ReferenceEquals body credit.

Each publication uses one Runtime/managed loading context for its ordered rows.
The two call publications use different contexts. `Reset` clears the indicated
trace/state but never resets the type-initialization cache. In A.2 and A.3, every
behavior row expands in order to `Reset()`, the named behavior, then `Trace()`;
Reset returns zero. The host catches an exception from the behavior before
invoking Trace, so its side effects remain observable. Exception records compare
the full type, message and null inner exception:

| Short name | Exact type | Exact message |
| --- | --- | --- |
| NRE | System.NullReferenceException | Object reference not set to an instance of an object. |
| DZ | System.DivideByZeroException | Attempted to divide by zero. |
| OV | System.OverflowException | Arithmetic operation resulted in an overflow. |

| Publication | Fixture PE SHA-256 |
| --- | --- |
| Tuple | `6e5c919ee9d0018519ae8ebc485d307d8eeb575b3766b5a5f5cf2a9e76c511a3` |
| Objects | `1ded1f93d6f0553971101ebf4dbeaa7de69af38472806bd4b1e129b81d3180fe` |
| Original callvirt | `26f987f4bc41ac453981d7e0d08dcc2f6abb91a872888deb14855fb667f71821` |
| Patched direct call | `5fa64bb7e084bf14a85b6c04417c784c314dc9f207579405bc0d7af0f8e9a346` |
| Constructor failure | `07e9a28c26cbf2e8e65d0e7be418ba30f9ccbf97493e16cba8a210c9b74e5837` |
| Owner development | `f6f01e69934fd38050d15b87481116066c87712866d80ddeae485bde415648e7` |

### A.1 Original Tuple: two roots, eight records

Both static roots are on `ReferenceProbe.Roots`, return Int32 and use the original
CoreLib Tuple methods. The eight rows execute in the table order with no extra
Reset/Trace calls.

| Root and operation | Ordered arguments | Expected results |
| --- | --- | --- |
| PairSum(first,second): construct Tuple<Int32,Int32>(first,second); return wrap(Item1+Item2) | (0,0), (-5,17), (Max,1), (Min,-1), (123,-123) | 0, 12, Min, Max, 0 |
| PairArrayAlias(seed): allocate Int32[1]; construct Tuple<Int32[],Int32>(array,7); read Item1 to alias; alias[0]=seed; return wrap(pair.Item1[0]+pair.Item2) | -7, 0, Max | 0, 7, -2147483642 |

### A.2 Object identity, generic fields and inheritance: eight roots, 84 records

Types are in `IndependentManagedObjectReview`. `Cell` is a struct with fields
`Object Ref`, `Int32 N`, `Boolean Flag`. `Mark(d)` appends a decimal digit to the
Int32 trace: `trace=wrap(trace*10+d)` and returns zero. `Argument(d,v)` calls Mark
then returns v. The six behavior roots below plus Reset/Trace are the eight roots.
All eight are public static Int32 methods on `IndependentManagedObjectReview.Entry`.
Behavior parameters n/tag are Int32; first/second/value are Object references.

| Class | Fields and exact constructor/method operations |
| --- | --- |
| Holder<T> | Mutable T Value and readonly Int32 Tag. Constructor(value,tag) calls Object constructor, Mark(3), stores Value then Tag. Read returns Value; Write(v) stores Value; ReadTag returns Tag. |
| PlainBase | Readonly Int32 BaseNumber and readonly Object BaseRef. Constructor(n,value) calls Object constructor, Mark(4), stores BaseNumber then BaseRef. ReadBase returns BaseNumber. |
| Derived : PlainBase | Readonly Int32 Extra. Constructor(n,value,extra) calls base(Argument(5,n),value), then Mark(6), then stores Extra. |
| Defaults | Int32 Number, Object Reference, Boolean Flag and Cell Nested; no field initializers; implicit Object constructor. |

Each bit-mask expression adds its weight when the listed predicate is true and
zero otherwise. All referenced reads and writes occur in the stated order.

| Behavior | Exact operations and predicates | Ordered inputs | Result / trace |
| --- | --- | --- | --- |
| ConstructorOrder(n,tag) | Construct Holder<Int32>(Argument(1,n),Argument(2,tag)); return wrap(Read()*31+ReadTag()) | (0,0), (7,-3), (-1,5), (Max,1), (Min,-1) | Results 0,214,-26,2147483618,Max; trace 123 each |
| ReferenceIdentity(n) | first=new Holder<Int32>(n,17); alias=first; second=new Holder<Int32>(n,17); alias.Write(wrap(n+1)); add weights 1:eqref(first,alias), 2:!eqref(first,second), 4:first.Read()==wrap(n+1), 8:second.Read()==n | -1,7,Max | 15 / 33 each |
| ArrayReferent(n) | array=new Int32[1]; array[0]=n; holder=new Holder<Int32[]>(array,29); read=holder.Read(); read[0]=wrap(n+1); add 1:eqref(array,read), 2:eqref(read,holder.Read()), 4:array[0]==wrap(n+1), 8:holder.Read()[0]==wrap(n+1) | -1,7,Max | 15 / 3 each |
| ValueFieldCopy(first,second,n) | Follow the ordered copy procedure below | Outer reference pairs (a,a),(a,b),(null,a),(null,null); inner n=-1,7,Max | 255 / 3 for all 12 |
| InheritedFields(n,value) | item=new Derived(n,value,wrap(n+1)); add 1:item.BaseNumber==n, 2:eqref(item.BaseRef,value), 4:item.Extra==wrap(n+1), 8:item.ReadBase()==n | Outer n=-1,7; inner value=null,a | 15 / 546 for all four |
| DefaultState() | item=new Defaults(); add 1:Number==0, 2:Reference==null, 4:!Flag, 8:Nested.N==0, 16:Nested.Ref==null, 32:!Nested.Flag | () once | 63 / 0 |

ValueFieldCopy performs these operations, preserving each copy boundary:

1. Default a local Cell; write Ref=first, N=n, Flag=true. Construct
   Holder<Cell>(value,23).
2. Change the original local to Ref=second, N=wrap(n+1), Flag=false. Read the
   holder into a separate local copy. Accumulate weights 1 for copy.N==n,
   2 for eqref(copy.Ref,first), and 4 for copy.Flag.
3. Change that copy to Ref=second, N=wrap(n+2), Flag=false. Accumulate weight 8
   for holder.Read().N==n and 16 for holder.ReadTag()==23.
4. Call holder.Write(copy), then set only copy.N=7. Read holder into final;
   accumulate 32 for final.N==wrap(n+2), 64 for eqref(final.Ref,second), and
   128 for !final.Flag. Return the accumulated mask.

There are 5+3+3+12+4+1=28 behavior rows. Expanding each to Reset/behavior/Trace
gives 84 value records, with no exception record. Object source SHA-256 is
`a7db4b63d78c78e462e6fcf4374953417ded8b894910f68ba5ad6e066b8a8893`.

### A.3 Nonvirtual callvirt and direct call: seven roots, 36 records per PE

Types are in `IndependentManagedCallReview`. Probe is a nongeneric sealed class
with Int32 Number. Its explicit static constructor calls Mark(9); its instance
constructor calls Object constructor, Mark(3), then sets Number=7. Constant
returns 31. Echo(v) calls Mark(4) then returns v. Sum(a,b) calls Mark(4) then
returns wrap(a+b). Read(v) calls Mark(4), then returns wrap(Number+v).

Entry's private Receiver(flag) calls Mark(1), then returns null for flag=0 or
new Probe otherwise. Argument(v) calls Mark(2) and returns v; SecondArgument(v)
uses digit 5. The five behavior roots, plus Reset/Trace, are:

- Constant(f): `Receiver(f).Constant()`.
- Echo(f,v): `Receiver(f).Echo(Argument(v))`.
- Sum(f,a,b): `Receiver(f).Sum(Argument(a),SecondArgument(b))`.
- Read(f,v): `Receiver(f).Read(Argument(v))`.
- Divide(f,d): `Receiver(f).Echo(Argument(100/d))`.

All seven roots are public static Int32 methods on
`IndependentManagedCallReview.Entry`; all their parameters are Int32.
Mark(Int32) returns Int32 zero after updating the trace.

The original compiled PE uses nonvirtual callvirt at these five invocation
sites. The second PE changes exactly those five opcode bytes from 0x6f to 0x28,
preserving their four-byte operands and every other PE byte. It retains the
same MVID `f80b14ca-e19e-4e5b-a146-70c3c1bf162b` but has a distinct content hash;
the two revisions are never loaded as interchangeable provider content.

| Ordered behavior | Original result / trace | Patched result / trace |
| --- | --- | --- |
| Constant(0) | NRE / 1 | 31 / 1 |
| Echo(0,7) | NRE / 12 | 7 / 124 |
| Sum(0,3,5) | NRE / 125 | 8 / 1254 |
| Read(0,3) | NRE / 12 | NRE / 124 |
| Divide(0,0) | DZ / 1 | DZ / 1 |
| Divide(0,4) | NRE / 12 | 25 / 124 |
| Constant(1) | 31 / 193 | 31 / 193 |
| Echo(1,7) | 7 / 1324 | 7 / 1324 |
| Sum(1,-2,7) | 5 / 13254 | 5 / 13254 |
| Read(1,3) | 10 / 1324 | 10 / 1324 |
| Divide(1,0) | DZ / 13 | DZ / 13 |
| Divide(1,4) | 25 / 1324 | 25 / 1324 |

Each twelve-row table expands to 36 records. Original callvirt has 29 values and
seven exceptions; patched direct call has 33 values and three exceptions. The
first six rows do not trigger Probe's static initializer in either publication.
Only the first nonnull allocation contributes digit 9. Call source SHA-256 is
`5c5a82ae97839375ea47bbb9d1ce5e8be53e382d023e00a783ad766cf2adf556`.

### A.4 Escaped object after constructor failure: four roots, 23 records

Types are in `IndependentConstructorFailureReview`. PartialObject has readonly
Int32 Before and mutable Int32 After. Its explicit static constructor appends
digit 9. Its instance constructor first calls Object constructor, then Mark(3),
sets Before=numerator, calls Entry.Publish(this), computes and stores
After=numerator/denominator, and finally Mark(4).

Entry retains a static PartialObject reference. Reset clears that reference and
the trace, returning zero. First(v)/Second(v) append digits 1/2 and return v.
Build(n,d) constructs PartialObject(First(n),Second(d)) and returns its After.
Inspect(before,after) returns zero if the retained reference is null; otherwise
it returns `1 + (Before==before ? 2 : 0) + (After==after ? 4 : 0)`. Trace returns
the trace. These are the four public roots; Publish/Mark are body dependencies.
All four roots are public static Int32 methods on
`IndependentConstructorFailureReview.Entry`, with Int32 parameters where shown.
Mark(Int32) and Publish(PartialObject) both return Void; First/Second return Int32.

Execute the five scenarios below in one context, in order. Each sequence is
explicit; the last scenario deliberately omits Reset between its two builds.

| Scenario | Ordered invocation sequence | Ordered results |
| --- | --- | --- |
| 1 | Reset; Build(6,2); Trace; Inspect(6,3) | 0; 3; 12934; 7 |
| 2 | Reset; Build(6,0); Trace; Inspect(6,0) | 0; DZ; 123; 7 |
| 3 | Reset; Build(-6,2); Trace; Inspect(-6,-3) | 0; -3; 1234; 7 |
| 4 | Reset; Build(Min,-1); Trace; Inspect(Min,0) | 0; OV; 123; 7 |
| 5 | Reset; Build(7,0); Trace; Inspect(7,0); Build(8,2); Trace; Inspect(8,4) | 0; DZ; 123; 7; 4; 1231234; 7 |

These are twenty value records and three exception records. No exception handler
inside the imported methods is required: the external oracle/runner catches the
exception before continuing the ordered requests. Source SHA-256 is
`81b18d02e9c08addd4df2a5fb28743a3c2fd79e3f4c838ee0bb7ab6e59b36c59`.

### A.5 Owner development copy/CFG regression: three roots, nine records

Types are in `ManagedObjectDevelopment`. Cell has the same three field kinds as
A.2. Parent<T> has readonly T Value; its constructor assigns Value after Object
construction, and Read returns Value. Child<T> derives from Parent<T>, adds
readonly Int32 Tag, and its constructor calls base(value) before assigning Tag.
This publication has no trace helper.
All three roots are public static Int32 methods on `ManagedObjectDevelopment.Entry`;
their signatures are (Int32), (Int32) and (Object,Int32), respectively.

| Root | Operations | Ordered arguments / expected results |
| --- | --- | --- |
| InheritedScalar(x) | child=new Child<Int32>(x,7); return wrap(child.Value+child.Tag) | 0→7; Min→-2147483641; Max→-2147483642 |
| InheritedArray(x) | array=new Int32[1]; child=new Child<Int32[]>(array,7); child.Value[0]=x; return wrap(array[0]+child.Tag) | -7→0; 0→7; Max→-2147483642 |
| GenericStructCopy(shared,x) | Default original Cell, then Ref=shared,N=x,Flag=true; child=new Child<Cell>(original,7); original.N=wrap(x+1); changed=child.Read(); changed.N=wrap(x+2),Ref=null,Flag=false; saved=child.Read(); return bitwise OR of 1:saved.N==x, 2:eqref(saved.Ref,shared), 4:saved.Flag, 8:child.Tag==7 | (a,0), (null,Min), (a,Max) →15 each |

Before the stack/CFG repair the last three returned 9 in each JS format while
the same physical PE returned 15 natively; the first six already matched. Source
SHA-256 is `725811dd5e6c4e2e36d463ed8e50ff3e5543a1353e01a18d55e144d6d0e07dea`.
This is a development regression definition, not an extra independent class
corpus or additional BCL member credit.

## Appendix B. Existing Runtime observation definitions

Apply each operation to the actual emitted Tuple publication in a fresh Runtime
unless its row explicitly continues the same instance. Run the identical set in
ordinary and compact formats. The private descriptor proxy changes only the
named Tuple constructor record before handing it to normal registration.

| Operation | Observations per format |
| --- | ---: |
| Install complete generated modules atomically, call PairSum(-5,17), expect 12 | 1 |
| Separately delete static marker; delete receiver function; replace receiver function by 42; mark constructor static; mark constructor also a static initializer | Five exact registration-signature refusals plus five rollback observations: invalidated Runtime, zero committed and pending modules = 10 |
| Separately make receiver function return null; parameter function return an object; parameter function return an empty list; replace the constructor function with wrong formal arity | Four exact descriptor/count refusals plus four observations that the constructor's generated-body trace remains zero = 8 |
| Allocate the exact Tuple<Int32,Int32> with (7,8), invoke its actual Item1 body, expect 7 | 1 |
| Invoke that typed getter with a forged plain object; with a correctly allocated carrier from another Runtime | Two typed-receiver refusals plus two observations that the original getter call count remains one = 4 |
| Obtain the readonly field location on the constructed object and try to store outside its constructor | Writable-location refusal = 1 |
| Invoke the constructor on the already constructed object through callInstance | Constructor-context refusal = 1 |

The table totals 26 observations per format. The malformed receiver-result row
is the one whose before diagnostic was framed-key parsing; after correction it
is the explicit receiver-descriptor refusal. Other negative cases, rollback
state observations and ordinary positive behavior are not repackaged as new
control definitions after that fix.
