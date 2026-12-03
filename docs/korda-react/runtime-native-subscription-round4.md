# Typed native subscriptions through public C03 and C06

Status: finite research increment, 2026-11-30. The positive behavior,
independent admission defect, narrow repair and affected replays below were
actually observed. Product implementation remains unauthorized.

This increment connects a fresh TypeScript 6/C07 binding to actual compiled C#
method bodies, public C03/C06, independent verification, static JavaScript and
the original Zustand ordinary subscribe function. The callback that updates the
managed counters is generated from the original C# method's IL. The returned
native function becomes a nominal managed Unsubscribe delegate and its actual
Invoke releases the associated subscription roots after calling the original
function.

The author positive passes five observations in each JavaScript format. The
coordinator's separately authored fixture passes five schedules, **28 ordered
host steps and 23 managed-body calls per format**, against predeclared arithmetic
and original npm observations. The existing **33 fixed-PE managed inputs** also
pass fresh CLR, ordinary-JS and compact-JS replay on the new core. These scopes
have different inputs, oracles and counting units; they are reported separately.

## 1. Public contracts, implementation and evidence identities

The finite profile is `interop-01-subscribe-i32`. The aggregate remains candidate
0.4.0 with the actually rebuilt 807-public-type Contracts DLL; C03 remains wire
0.2 and the embedded C07 graph remains wire 0.3. No public record was added.
The implementation uses [the public core records](public-contracts-core.md),
[backend/native contracts](public-contracts-backend.md) and
[ecosystem contracts](public-contracts-ecosystem.md), with the ownership rules in
[compiler-ir.md](compiler-ir.md) and [interop-bindings.md](interop-bindings.md).

The new research components were copied from the permanently frozen
[rebuilt managed compiler](runtime-rebuild-generic-null-round4.md), then changed
under new identities. The copy receipt is SHA-256
`d06c80d1427b96aea85bc388a6d489f95d6e2cbc8f73e1da9194b56773a234af`.
Copying code does not transfer the earlier 611-record or other historical
execution claims. Only the explicit affected replay in section 7 establishes
current execution of the retained managed subset.

| Research component identity, distinguishing first and final gates | SHA-256 |
| --- | --- |
| Contracts DLL | `7d0009720220cb14860aa0a53a1a05526918bbe2c54676f18d4f6f9602be64bc` |
| Producer DLL | `9d781f06628f548a4983c254dcb8e3558975026e04e36323e2c1049b80d23255` |
| Shared Protocol DLL | `afdc229f098d86682fef098eff0c72d16e2cab9122e0589fb04a53d41c995e27` |
| First independent Verifier DLL | `7e4674d91a0c14014c9213af9ff0e561b923b4e58c96d301e2c6b333354dfedb` |
| Final independent Verifier DLL after the owner repair | `a3693f102c48f09461b128f64287be1b13b259033e0170f7bee19bee95a7e9f9` |
| Static consumer source | `9174a65a3d8effba342635395f7c8432815d2bbec6cc41a4c679bc17682d7d5d` |
| Runtime template source after the source-review correction | `9803b9c33decdf1e89a9c14ca4ddc4c794ff229bd5842cc2bffb4bc20cd2c728` |
| Shared JavaScript identity source | `3ca0308f3ebce2b999129d1f2911e9bfc0f5f6461096ba5a78ac14c8a2bfbe04` |

The Producer component seal is SHA-256
`6d30c42424ada990c0b17d88cf06ef63f63fc5f991f883537c0e903fedec671c`.
It binds 16 source/build/executable assets, 180 actual compile references and
seven read-only native/runtime pins. The successful build's 187 source/reference
inputs were unchanged at sealing. Sibling implementations have their own
receipts. The Verifier repair in section 8 has separate proof and recipe
identities; first-candidate evidence is not relabelled as repaired execution.

Execution uses Linux x64, SDK 11.0.100/runtime 11.0.0, C# 15, TypeScript 6.0.3,
Zustand 5.1.0 and Babel parser 8.1.3/generator 8.1.4. Component and binding builds
use csc.dll and explicit local references, without MSBuild, restore or NuGet.
The earlier approval event and its safer build replacement remain classified in
[the rebuild article](runtime-rebuild-generic-null-round4.md); they are not new
failures of the subscription experiment.

## 2. Fresh TypeScript and strong C# binding preparation

Appendix A gives the complete provider. TypeScript checks a real narrowing of
`store.subscribe` to `StoreApi<DemoState>['subscribe']`; the exported value is the
original function, with no handwritten replacement subscribe implementation.
`subscribeWithSelector` is used to construct the original store, but the selected
surface is its ordinary one-listener overload. Selector, equality and fire-once
options are outside this executable profile.

The actual TS Program contains 84 source inputs. The extraction records 87 input
files, including three package/resolution metadata files, and produces nine public C07
types, three signatures and three symbols with zero diagnostics. The selected
export has one call signature and one required listener parameter. Independent
C07 consumption recomputes its finite graph, owner/reference and content facts
before generating the declarations in Appendix B.

| Fresh preparation fact | Identity or measured result |
| --- | --- |
| Frozen preparation seal | `b7294d27f25e545c0ec8720b143c7ba0f871be6f6acdda2799fb97a566e47aaa` |
| C07 graph file bytes | `ad66ede4c6c2da37db8719265f24e7bab9e2ad16dc108368c58839092fc8b8e9` |
| C07 semantic Content | `e54a1f334fc5e7741ff71c4c0a483310c53b9909ae45e951ee17f3e874edbc47` |
| C07 PublicShape | `f509157e029b04e85435c65edcabc499112b386d034c53118e9791d7e502703f` |
| Typed C06 header file | `0a9b4cd69d74d2bd9e1d128816d212408942472fa34fb21d381c0084c0985df0` |
| Header candidate semantic Content | `87ad4874d27a6b414975c7f7f18d6bd86caf35c7aadd53f33cbee9e287686ef2` |
| Header inventory | Nine types, nine selected MethodDefs, five conversions, two callback contracts and one binding; zero imported managed bodies and zero NativeCallPlans. |
| Generated state declaration | Two extern properties, zero backing fields. |
| Nominal callable declarations | Separate StateListener and Unsubscribe delegates. |

The header is a preparation artifact, not an executable BoundModule. It joins
actual generated PE definitions and signatures to C07 facts without inventing
caller NodeIds. The selected C06 binding names the `subscribe` export, has no
receiver, selects the ordinary signature and declares capabilities `node.esm`,
`foreign.invoke`, `delegate.callback` and `subscription.returned-release`.

The five conversions are: native state object to nominal state view, managed
void to native void, native void to managed void, outgoing StateListener to
native callback, and incoming native returned function to Unsubscribe. The
listener contract has two state-view input conversions, a void result, a foreign
callback barrier and preserved invocation identity. It has one Subscription
lifetime, with exact Unsubscribe.Invoke release and
`KeepStrongRootUntilRelease=true`. The returned-callable contract has no
additional ReturnedValue lifetime.

### Preparation controls and independent replay

| Preparation suite | Actual result and boundary |
| --- | --- |
| TypeScript surface, ten definitions | Four accepted: typed listener, fewer callback parameters, zero callback parameters and a value-returning callback assignable to the selected void callback. Six refused: missing listener, selector overload, wrong parameter, wrong state write, undefined listener and extra unsubscribe argument. |
| C# surface, eighteen definitions | Six accepted: two typed parameters, method group, number/string reads, number/string writes, returned callable and explicit listener variable. Twelve refused: missing listener, selector overload, different nominal delegate, Action in place of StateListener, nonvoid method group, public construction of the opaque view, two wrong property assignments, unknown property, extra unsubscribe argument, wrong listener arity and a void property-expression callback. |
| C07/consumer controls | Ten graph negatives and one changed-admitted-facts snapshot negative refused. Unknown kind/missing signatures fail structural reading; the other graph controls check exact references, scope, arity and content/configuration identities. The snapshot mismatch produces no generated declaration directory. |

These are genuine compiler and graph-consumer observations. In particular,
compiling `view.count` or `view.label` does not execute those members, and a
TypeScript callback assignment rule is not substituted for C# nominal delegate
conversion. The C# refusals retain their actual CS diagnostics; the TS refusals
retain actual diagnostic codes 2554, 2345 or 2322 as applicable.

The coordinator actually replays all nine preparation stages using the owner's
scripts. Graph bytes, admitted facts, generated source, binding DLL, prepared
entry DLL and semantic header tables reproduce. Receipt SHA-256 is
`c7ddc1b3f7b2f2ade2933c6a953bbf4643dc849352a2b11149043d0559783cf3`;
its replay summary is
`7463aaab79a77a66a72ffb6e3db5df3855118b6c02bac3d36e6e4dea7cc8bed0`.
The coordinator checks the seal and exact binding identity before replay, and
compares all 406 frozen inputs and 127 artifacts after replay. It does not claim
an additional complete coordinator pre-run inventory. This repeats the same
control definitions, with zero C03 requests and zero generated npm calls at this
preparation stage.

## 3. Real compiled inputs and the first import refusal

The author source in Appendix C is passed through the Producer's actual Roslyn
`CSharpCompilation.Emit`: CSharp15, Release, deterministic output and semantic
source name `Entry.cs`. Emit succeeds. The copied, unextended importer then
actually stops at:

> `PROFILE: opcode ldftn at 13 in Int32 Install()`

The receipt is exit 2, `profile-refused`, stage `metadata-il-import`, with no
canonical and zero target executions. Its SHA-256 is
`c9b4b504dc34e6a012914c32bd895f1cac7f8d81dbf6710861c5ad1978933e0e`;
the successful Emit ledger is
`dd030cd64c8d60de8d2946013cbfb3189598091e4fb6e2794c458cd1718281e6`.
All author after-imports reuse that same PE, rather than emitting another
physical fixture or supplying a handwritten target callback.

The coordinator separately compiles Appendix D by directly invoking the local
SDK csc.dll with C# 15, optimization, nullable annotations, deterministic output,
explicit reference assemblies and warnings as errors. This succeeds with zero
warnings/errors, receipt
`59901948078e8055c4e439544540d0d1bfe4bc295f2d7470e1a4b15e70255d2a`.
Its Producer request has `Builds=[]` and imports the fixed PE. The coordinator
pipeline does not run the Producer's source Emit step again.

That independently compiled PE is also actually submitted to the frozen,
unextended managed-only importer. It refuses `ldftn at 31 in Int32 Install(Int32)`
with exit 2 before canonical output and with zero target execution. The refusal
receipt is `72a20f358e1a8a46c6b679915f00de8e5f5e820a628923a25b1ebc0ab1b58aab`.
This earlier request has the old profile and logical scope
`interop-independent-fixed-pe`; the admitted native publications below use the
scope required to join the frozen generated header. The PE itself is unchanged.

| Actual assembly/module | MVID | PE SHA-256 |
| --- | --- | --- |
| InteropCoreAuthor / InteropCoreAuthor.dll | `72c39805-ffe0-4474-a958-30ed428477e8` | `8a1b1ad8ab25035c66d5e352ee649b9915658353428951a18c66a231d57c09a1` |
| InteropIndependent / InteropIndependent.dll | `2a975313-4bc3-4b0d-8249-8de839bac7b1` | `17ea3c62d861673531a75c61ddb2d9ba681f25a4997a59f3c3c8477ee1874d9b` |
| GeneratedBindings / GeneratedBindings.dll | `68415603-6f19-4cdd-8fc8-7a3f5d558e9a` | `a2e5f46bcb8f54ef67d2c4a5e44f655e5582f7d53b1e525338fe0bbbb171a6a5` |
| System.Private.CoreLib / System.Private.CoreLib.dll | `c12b3b25-0721-492f-92ae-ae6f3dce20c4` | `44c059630500c14dff53fea4d8f9fa7b52bc4a2311787ec04d9ec631cfdf1974` |

The first three assemblies have version 0.0.0.0 and empty culture/public-key
token. CoreLib has version 11.0.0.0, empty culture and token `7cec85d7bea7798e`.
All imported modules use logical scope `interop-rebuild-01`. Each publication
contains its own entry assembly, GeneratedBindings and CoreLib, not both entry
assemblies. Physical PE hashes/MVIDs/tokens select evidence revisions; they do
not replace logical SymbolKey identity.

The author publication contains five original managed bodies, six demanded
body-null declarations, three fields and 122 public expressions. The independent
publication contains thirteen original managed bodies, the same six body-null
declarations, twenty fields and 651 public expressions. Both have three modules.
CoreLib contributes type declarations and zero executable methods to these
subscription publications.

## 4. Producer semantics and module-qualified ABI ownership

The private envelope is `korda.research.c03-bundle/2-interop`, and its proof is
`korda.research.c03-proof/2-interop`. It contains actual public BoundModules and
RegionBodies, entry selectors and physical revisions, plus runtime catalogs,
native-header artifacts and native-provider artifacts. A catalog has an explicit
owning ModuleIdentity for the public RuntimeTypePolicy and
RuntimeMemberImplementation records it contains. There is no alternative semantic
AST or opcode payload for a universal interpreter.

Existing exact declaration lookup remains: normalize a constructed generic
method to its method definition, then select the actual DeclaringType's generic
definition using DeclaredOnly, declaration owner, module and token. ReflectedType
or a derived receiver view is not the owner. The physical selector stays outside
the semantic key. The new header importer resolves actual definitions and their
roles before allowing any body-null operation.

### Delegate construction and invocation

An admitted `ldftn` is a transient compile-time stack marker for the actual
method. Its next instruction must be the selected nominal delegate constructor's
`newobj`, without an intervening CFG entry. The real constructor signature is
`(Object, IntPtr)`, and the first stack operand is null. The target is static,
nongeneric, on a nongeneric owner, has a real managed body, and has parameter and
return types equal to the nominal Invoke signature.

The marker becomes a public DelegateExpression with the exact result type and
original target MethodReference, null receiver and no captures. It cannot become
a general NativeInt value, spill across a branch, escape into a local or pass to
an ordinary call. The real constructor header remains a Signature dependency,
without an invented managed constructor body or runtime call count. Every
selected nominal delegate retains its actual Invoke declaration even when source
IL never invokes that delegate type directly.

The returned Unsubscribe invocation is still a public CallExpression referring
to its exact body-null Runtime member. Its actual callvirt has an explicit
receiver-null check after ordered receiver/argument capture. Runtime helper
selection uses exact member metadata, not a method named Invoke. Direct instance
call semantics of the retained managed subset remain separate from callvirt.

### Actual body-null declarations

| GeneratedBindings MethodDef | Demanded declaration | Actual metadata classification |
| --- | --- | --- |
| `06000006` | `StateListener..ctor(Object, IntPtr)` | Runtime |
| `06000007` | `StateListener.Invoke(View_DemoState, View_DemoState)` | Runtime |
| `0600000b` | `Unsubscribe.Invoke()` | Runtime |
| `0600000e` | `NativeProvider.subscribe(StateListener)` | ManagedIl with InternalCall flag |
| `0600000f` | `NativeViewHelpers.ValidateState(Object)` | ManagedIl with InternalCall flag |
| `06000010` | `NativeViewHelpers.GetOrCreateWeakTypedView(Object)` | ManagedIl with InternalCall flag |

These definitions have null public bodies. Their public binary origin remains
null; physical tokens/raw signatures are preserved in the header/PE evidence.
A nonexistent body is not assigned IL offset zero or a MethodBody dependency.
The header also describes state property accessors; none is imported as an
executable state operation here. The generated facade is not registered as a
native InternalCall implementation in CLR, so this experiment does not execute
that facade in CLR.

### Nominal state, partial runtime declarations and ID remapping

The state is an exact generated-PE DefinedShape(Class), paired with
StructuralViewConversion and NativeBoundaryValue policy. It is an opaque typed
view over a nonnull native object, not an allocated CLR object with invented
backing fields. This profile validates the object carrier and preserves its
nominal descriptor/view identity. It does not validate or read the count/label
properties in generated managed execution.

StateListener and Unsubscribe have separate DefinedShape(Delegate) identities.
The exact CoreLib Delegate and MulticastDelegate bases are runtime-owned partial
declarations: identity, base and attributes only, without ordinary fields,
layout or a completeness claim for interfaces. A metadata-only probe actually
observes ICloneable and ISerializable on both, six declared Delegate fields and
zero declared MulticastDelegate fields. Their omission is not a claim of absence
and grants no base construction, Clone, serialization or interface dispatch.

Header TypeIds are re-interned by actual SourceTypeReference/PE identity into the
ABI owner. Caller types are independently interned in the caller. The author
publication demonstrates the distinction:

| Role | Header TypeId | ABI-provider TypeId | Author caller TypeId |
| --- | ---: | ---: | ---: |
| View_DemoState | 4 | 1 | 5 |
| StateListener | 2 | 3 | 9 |
| Unsubscribe | 1 | 9 | 6 |

These numbers are not global identities. The independent caller's listener is
TypeId 8, not the author's 9. The independent negative that reuses header state
ID 4 in the ABI provider actually names MulticastDelegate there, not StateView.
All cross-owner comparisons must therefore use module-qualified semantic shapes.

### NativeCallPlan and dependency content

The actual subscribe site becomes IntrinsicId
`("korda.native", "foreignInvoke", 1)`, with NativeCallMetadata. Its generic
operand array is empty; the public plan owns its real captured caller NodeIds,
ManagedTypes and source ordinals. The finite plan has no receiver, one Present
non-spread argument at position zero, exact selected signature/conversions,
ForeignBoundary exception policy, capabilities and one Subscription lifetime.
The author publication's DelegateExpression is NodeId 26 and its foreignInvoke
is NodeId 32; those local numbers are not transplanted into the independent body.

NativeEvaluation nodes/types belong to the caller. Conversion types belong to
PublicAbiModel.Module. Exact helper MethodReferences and their owner contexts are
retained when the ABI is re-interned. Source evaluations are captured in IL order,
then their conversions are performed once in SourceOrdinal order.

| Required fact | Dependency kind | Content function | Exact domain |
| --- | --- | --- | --- |
| Managed public RegionBody | MethodBody | BodyHash | Body |
| Body-null method declaration | Signature | MethodHash | Method |
| Field definition | Signature | FieldHash | Field |
| Owned type definition | TypeShape | TypeHash | Type |
| Exact external binding | NativeBinding | BindingHash | NativeBinding |
| Provider public ABI | PublicAbi | PublicAbiHash | NativePublicAbi |
| Exact runtime member mapping | RuntimeAbi | RuntimeMemberHash | RuntimeMember |
| Runtime type policy | RuntimeAbi | RuntimeTypeHash | RuntimeTypePolicy |

Each function hashes UTF-8 `korda.c03.interop/v1/`, its exact domain above, a
newline and canonical public-record bytes. PublicAbiHash first replaces the
ABI's own ContentHash with the empty string; it never hashes that self-content
field's populated value. The transport catalog seal similarly hashes domain
RuntimeCatalog after replacing Content.Sha256 with the empty string. Module
proofs use domain Module and the actual complete BoundModule.

The pre-import header uses the separate `korda.c06.header-research/v1/` prefix:
domain Candidate clears its own Content.Sha256, and domain PublicAbi clears the
header ABI's ContentHash. Canonical object properties are ordered ordinally;
the default System.Text.Json string escaping remains part of the byte encoding,
as the independent-reader correction in section 8 demonstrates. Content pins
are not substitutes for type/owner checks. Module-local IDs remain local after
serialization and hashing.

## 5. Static JavaScript, callable identity and release ownership

The independent consumer emits fixed JavaScript functions for admitted public
bodies and lowers the selected native plan at compile time. It does not read
native expected values or install an IL/C03 expression interpreter. Babel parses,
prints and validates both ordinary and compact output. Original npm modules are
imported by their bound provider identities.

The runtime catalog binds helper authority `korda.interop`, version 1, helper
ABI `(0,3)`, actual full runtime source bytes and actual runtime function symbols:

| Exact helper | Actual source symbol | Boundary |
| --- | --- | --- |
| delegate.invoke | invokeManagedDelegate | Managed |
| native.returned.invoke | invokeNativeCallable | ForeignCall |
| state.validate | validateState | ForeignCall |
| state.get-or-create-view | getOrCreateStateView | ForeignCall |

The outgoing adapter preserves the managed delegate's exact invocation identity
and invokes the actual generated callback method. The incoming native function
becomes the exact nominal Unsubscribe carrier. The adapter cache and typed-view
cache use weak references; the explicit subscription handle retains its managed
listener and native adapter strongly until its own successful release.

Every actual Unsubscribe.Invoke calls the original returned function. After
that call succeeds and the void result is converted, only that handle's roots
are released. Incidental native Boolean results are discarded at the declared
void boundary. In the duplicate schedule, the same managed delegate object is
subscribed twice, producing the same adapter for the original Set membership;
two returned off handles still make two real original off calls.

Strong-root counts and active-handle transitions below are observed runtime
bookkeeping and original-off behavior. They are not forced-GC, collection or
leak proofs. The fixtures do not execute callback exceptions, failing release,
reentrant callbacks or arbitrary native values.

### A source-review correction before the first proof

Author-v1 bound runtime SHA-256
`dc907e37b66066b3a31521ac7676646c500db7264d864b41c6d1319b66d95a81`
and produced canonical
`0a889e1e868addbf7129094e2d31c10703ed86e4c354dcd27778297dc22e8ae4`.
Before independent admission or any target execution, source review found that
the two state helpers did not explicitly enter/leave their catalog-declared
ForeignCall segment. The runtime owner preserved that source and added those
two boundaries. This is a source-review correction, not a before/after target
behavior failure.

The same-PE author-v2 reimport changes exactly ten paths: four helper
implementation hashes, catalog content and five dependent RuntimeAbi pins.
Bodies, headers, C07/binding facts and PE revisions are unchanged. Its change
receipt is `671653fb32ecb61e9b00a1959abf579eca0f21347a086809d763aeaf5ca0f439`.
The Producer owner's read-only runtime review, with zero target execution, is
`ddacecd9b2402909e8095e3d0117cb12299f101f52eedae209b4175d746ccf0e`.

### Recipe identities and actual loaded bytes

The static recipe version is
`interop-core-01/static-js/1-typed-subscription`. For the first admitted native
publications its fingerprint is
`a562c93529e637fde22952491b4540136964b236049aac98d770c462a90ebca1`.
It includes consumer, runtime, identity, Contracts, Protocol and Verifier bytes,
format, package lock, actual Babel package contents and native artifact contents.
The Babel closure has eleven packages and 165 actual files, aggregate
`076ef50627d2e790c5ba000bae9dafedb21a9b6474a87d5f52c90831a3f9ca2f`.
This aggregate includes resolved physical paths in the new research directory;
its difference from the earlier managed core's aggregate does not itself show a
package-byte update. The five native artifact files are header, provider, Zustand
package metadata, vanilla ESM and middleware ESM; their aggregate is
`ec0c3c4ec8d93af761e7f6ddcc87914705433f4168275695b60c30c493fdb046`.

| Original provider artifact | SHA-256 |
| --- | --- |
| Emitted provider.mjs | `1776bced1388361ac40a555b302e5df802f0570dd74d1b6930b39fee5be1eb36` |
| Zustand package.json | `13ff243063391fd8aef299e96be141f20f1f59ae5e11bafa3a3103976ec662a7` |
| Zustand esm/vanilla.mjs | `27f48c11ca4de834f68c505b695d5e2db1c1ebface7303c0e920ab3957260357` |
| Zustand esm/middleware.mjs | `3f4497e1c6b41b12a8895cadefed805cfbebefa3ee335a2ad75ec312bd3c07f9` |

The independent loader observation checks actual returned source bytes as well
as disk bytes. Each successful schedule observes nine loaded paths and verifies
all seven required original/generated source paths. This is finite loading
identity evidence, not a claim to authenticate arbitrary provider behavior from
a content hash. A Verifier-only repair necessarily changes proof and recipe
pins even when all accepted C03 bytes remain identical.

## 6. Author positive and independent execution

### Author positive

The consumer/runtime author executes the Producer author's Appendix C source.
After each of five operations it calls generated ReadCalls and ReadTrace:

| Operation | Calls | Trace |
| --- | ---: | ---: |
| Install() | 0 | 0 |
| Original store.setState({count:1}) | 1 | 1 |
| Original store.setState({count:1}) again | 2 | 12 |
| Release() | 2 | 12 |
| Original store.setState({count:2,label:"two"}) | 2 | 12 |

Each format records fourteen managed-body calls: Install 1, Release 1,
ReadCalls 5, ReadTrace 5 and OnState 2. It records two native callback entries,
one original subscribe and one actual original off invocation. State validation
and weak-view helpers each run four times, and Unsubscribe.Invoke runs once as
a Runtime helper. StateListener.Invoke is neither a fabricated managed body nor
an extra runtime-call credit. Roots are cleared after off, with zero pending
foreign segments.

| Author positive artifact | SHA-256 |
| --- | --- |
| Accepted canonical | `093424601fdf451fc8009b9457cf9ef7ee37ae35a130dc2b742a3c8e533d0001` |
| First independent proof | `c53d42a1f0dead242f0b93abcfac873d421dbc01923bba39f81e089e16889666` |
| Generated manifest | `c4a43b42e6c288eb6575fa324d62c59ff99a001b6c641ddb69f64fd1f768676e` |
| Actual ordinary observations | `3ecdd35e3f31b48485d8380044e3015c6c168683b87ff49ce3757452c1ab63f2` |
| Actual compact observations | `41a89d8174a17ae6cdee79dfca7ef05f0f103d30030bc5ba3a9fadb5c69223e1` |
| Author integration review | `e108f30d33aea870ae76c51be1e6776a93e09d6f17e80c6e4bbed75861f2e8fb` |

Its 202 pins remain unchanged. The Producer owner's separate nine-step helper
script was only syntax-checked and has zero target executions; it contributes
no additional schedule or observation count.

### Independently authored fixture and original npm comparison

Appendices D and E specify the coordinator's independent C# source and all five
schedules. The predeclared definitions have SHA-256
`82bca2dc9ed3991ffdc91176a11dc0eb12be860d50fed189ccfe7f06b101ba4e`.
They test nonzero/negative/overflowed counters, two separate subscriptions,
the same delegate object subscribed twice, exact returned-handle release and
retained typed-view reference identity. They never access count/label through
the managed state properties.

The coordinator first executes the original npm provider with a separate native
reference callback and checks every ordered result against manual expectations.
That report is `315868b5ac00e656afaf3b18119b87506faf62f514fb3dfb2f5ba926a7b90c31`.
The generated-target runner never reuses that reference callback. The independent
pipeline imports, verifies and statically emits the fixed C# PE; its runtime
driver then loads those generated modules and invokes their managed roots.

The first completed coordinator generated-schedule receipt, labelled
`generated-candidate-2`, is
`71cfe4921b7ed73cd6e7633ebd7c4a0bf11f8d9c1ff32c4146db739ae8f73c3a`.
All ten schedule/format processes pass, with 261 pins unchanged. This is five
input definitions executed in two formats, not ten independent schedule
definitions. It predates the separate Verifier-owner repair in section 8.

| Independent publication | SHA-256 |
| --- | --- |
| Canonical public C03 | `383f420b280b48da59e2e6a2469f4e3ae3be8f21ba6ff7784ce7b72808076857` |
| First independent proof | `1d302c56b02b6d9a5cedb40b9c07fb036c6216b4eeb04ca5b482032f8e0a1289` |
| Generated manifest | `52f6125a31d3eb730ebf18f7deebe148423522b054284cb11e789aa551c69743` |

Each format executes 23 real managed bodies: thirteen public entry invocations
and ten callback invocations. It performs seven original subscribe calls and
seven original returned-off calls. The runner reads exact public static fields
through the host bridge after each step; these reads are not managed getter
calls, and it does not overwrite managed fields to establish expected results.
Runtime-helper counts, exact body contexts, callback contracts, handle identity,
root ownership and balanced boundary stacks are checked separately.

The generated facade has no CLR native registration. Consequently the
subscription comparison is **original npm reference versus statically generated
C# execution**, not same-PE CLR execution of its InternalCall methods. The CLR
comparison in section 7 belongs only to the retained managed input corpus.

## 7. Actual affected replay of the managed subset

The existing fixed PEs and all 33 input definitions from
[the rebuilt generic/null study](runtime-rebuild-generic-null-round4.md) are
submitted to the new implementation. Requests change only to the new profile;
native headers/providers/runtime source are empty or absent. Root actually runs
fresh import, independent verification, static emission, native CLR and both JS
formats. No previous result is reused as if it were a new execution.

| Existing publication | Records per lane | Actual managed-body calls per JS format |
| --- | ---: | ---: |
| BaseMember | 3 | 15 |
| OwnMember | 3 | 15 |
| OwnField | 3 | 12 |
| Generic null callvirt PE | 12 | 74 |
| Generic null direct-call PE | 12 | 86 |
| Total | 33 | 202 |

All ordered values, exception type/message/HResult/inner records and traces
agree. CLR and JavaScript stack text is not equated. Exact body/context counts
and loaded bytes are independently checked. The receipt is
`ce320144585a19ccb454f49651e616801cb028954356626ae09a9057f80a5b43`;
all 270 core/fixture pins are unchanged. Its empty-native-artifact recipe is
`0c24c8ca5d4280f85bb5232ffde6a91977d9b148a0dadc45b556cb911bef33df`,
so it is not assigned the subscription publication's artifact fingerprint.
This adds no distinct input, BCL member or inherited historical acceptance.

After the Verifier repair, the coordinator repeats all five publications and all
33 records in each lane. The final receipt is
`2fc814aa1c718cfd74f2dee0d3d0ecdb5bd146854f10398acaef038bafa2ccee`;
all 270 pins are again unchanged within that run. Each of the five canonical
files is byte-identical to its pre-repair publication, while all five proofs
change with the new Verifier identity. Actual JS body counts remain 202 per
format. The final managed-only artifact recipe is
`ac921d08f933d15a82923da3b783b3aa606a8fe1a44213c314395f768686fdc9`.
This is an affected repetition of the same definitions, not 33 additional cases.

## 8. Independent semantic controls, confirmed defect and repair

The coordinator independently reconstructs the positive canonical bytes and
403 dependency hashes, then creates twelve new semantic mutations. Related body,
ABI, runtime-catalog and dependency content is recomputed for each mutation;
the missing-edge control necessarily has 402 remaining edges. The original
header, generated PE, provider and implementation source are not changed.

All twelve are actually submitted to the first Verifier. Eleven are rejected
with the intended semantic rule and no canonical/proof. One is incorrectly
accepted and produces both artifacts. No mutant is emitted or executed.

| Mutation of otherwise valid public input | First actual result |
| --- | --- |
| foreignInvoke names an absent binding | NATIVE_CALL_BINDING |
| Select another existing native signature | NATIVE_CALL_PROFILE |
| Move the sole argument from position 0 to 1 | NATIVE_ARGUMENT_EVALUATION |
| Reference nonexistent evaluation NodeId | NODE_REFERENCE |
| Declare the listener evaluation as an existing caller Int32 type | NATIVE_EVALUATION_OWNER_TYPE |
| Clear the subscription strong-root requirement | NATIVE_CALL_LIFETIME |
| Replace Unsubscribe.Invoke release with existing StateListener.Invoke | NATIVE_CALL_LIFETIME |
| Remove HostCall from both intrinsic and expression effects | NATIVE_CALL_EFFECTS |
| Remove the demanded native-binding dependency | MISSING_DEPENDENCY |
| Reuse header state TypeId 4 instead of ABI-owner StateView TypeId 1 | NATIVE_ABI_REINTERNED_CONTENT |
| Declare the state validator boundary as Managed instead of ForeignCall | RUNTIME_HELPER_SIGNATURE |
| Move body-null ValidateState from NativeViewHelpers to NativeProvider | Incorrect acceptance, exit 0, canonical and proof written |

The first twelve-control receipt is
`5f6ec3b6d003042134d15e13c79ebae1d00432d823d39406f9745ffa07d5404c`.
It binds 45 unchanged pins. The accepted mutant is
`bc9e031533a97fff2c24f8005a515578ccc566d00fca1ccc0bd71632a3cc76bd`.
It moves actual MethodId 5 from TypeId 10 NativeViewHelpers to TypeId 8
NativeProvider in TypeDefinition.Methods, while retaining the actual PE symbol,
signature and implementation. Both owners exist, and relevant hashes are valid.
This is an actual public declaration-owner admission gap. It is not an observed
callback or JavaScript behavior failure.

### Exact owner repair and same-input independent verification

The fix adds a semantic equality check between the public type found through
`module.MethodOwners[method.Id]` and the actual pinned PE MethodBase.DeclaringType,
converted using the header's load scope. Equality includes the complete nominal
symbol and module identity. It does not compare unqualified TypeId numbers or
accept merely another existing static owner. The check applies to admitted
body-null native/runtime header methods before their implementation flags and
signature are accepted.

Only NativeVerifier.cs and Verifier.dll change among the fifteen proof roles;
the other thirteen proof roles remain unchanged. The execution receipts also
bind the unchanged Producer and its inputs. Contracts, Protocol, Producer, consumer and runtime
source are not modified by this repair. The corrected NativeVerifier source is
`2da1095ac9fb68298ad1820962cb78234396bb85976316166bcbd681cb9e2486`;
the candidate-2 Verifier component seal is
`d7ea9d07285e64387ac7c61b5fbd7bcc3ca47da6d2a0b6b4362f5686944fcde0`.
Its local compilation succeeds with zero warnings/errors. The seal itself
records no target execution; subsequent independent receipts establish results.

The coordinator submits the exact same twelve candidate files after the fix.
All twelve now exit 4 with SEMANTIC_REJECTION, no canonical/proof and no target
execution. The original accepted mutant retains its exact byte hash and now
fails `NATIVE_HEADER_DECLARING_TYPE`; the other eleven preserve their intended
semantic rules. This final receipt is
`e89e6ed2f5395cae2588a0b4f72044c4e91ddb175d4ef4258e51ae2837f7d369`,
with all 45 pins unchanged. These remain twelve definitions across two verifier
versions, not twenty-four distinct controls.

The coordinator then performs fresh import, verification, static generation and
the same ten schedule/format processes. All five schedules again pass, with
23 managed-body calls per format and all 261 pins unchanged. This final
`generated-candidate-3` receipt is
`a7da0751d41c926098d3e5b1b3cf93ba0ab6e37b4b754a20e676e61764d65629`.
The C03 canonical remains exactly
`383f420b280b48da59e2e6a2469f4e3ae3be8f21ba6ff7784ce7b72808076857`.

| Final independent native publication after the Verifier repair | SHA-256 |
| --- | --- |
| Proof | `3998be7ed880d9eafb10ee77a312f1c12d3430429c9cb253d87589590149f583` |
| Manifest | `eb6036163ec9c0071ce856179824e757f97b3e8aad0c27b75db6d0eda8a4c2e2` |
| Recipe fingerprint | `57d7b2ac7dfeabbb30078fb7760c62976d5777565b7cedcc2c712686e38ceb1a` |

The author five-observation positive was not re-executed under this new Verifier
and keeps its first-candidate identity. The independent final schedules and the
final affected 33 supply the actual repaired-gate execution evidence. The earlier
21 independent object controls remain unexecuted and are not part of these twelve
controls. Neither the positive execution nor this finite admission suite proves
arbitrary PE-to-C03 correspondence or detection of malicious provider behavior.

### Final independent read-only closure

A separate reader performs 777 read/recompute assertions on the final artifacts,
without invoking Producer, Verifier, emitter or any target. Its receipt is
`2bcd857b8606804d039f8289460a6bf77f3fff14e96a56ff945f90af37397413`.
It confirms all twelve mutation byte identities, six unchanged positive
canonicals, the exact two changed proof roles and eighteen independently
recomputed format/runtime recipes across the six publications. Generated module
implementations differ only in their recipe fingerprint; emitted runtime changes
are confined to its Verifier-bound recipe values.

The reader joins all entries, fields, methods and complete module descriptors
to the actual public records, checks each step's counts and compares the full
retained managed value/error/trace records. Final target execution has 152 load
observations with returned source equal to disk bytes. The six emitter processes
have 78 observations: 72 returned-source and six CommonJS disk-only records.
Those six are not relabeled as returned-source evidence. Current execution pin
sets of 261, 270 and 45 files remain unchanged, as do the older core's 260 pins
and the frozen binding's 406 inputs plus 127 artifacts.

The coordinator's first post-proof reader incorrectly left npm integrity's plus
character literal instead of reproducing Wire's uppercase `\u002B` escape. It
stopped after successful import/admission with zero generated targets. Correcting
the independent canonical encoder restores the byte audit; the old reader and
diagnosis remain preserved. A later read-only review identifies potential
failure-path count omission and an imprecise stage label in that driver. The
already completed successful results contain all calls. The final driver still
repairs both issues, counts completed reports even if a later audit fails and
marks missing counts unknown; all ten final reports have complete audited
counts. These are reader corrections, not target compiler/runtime failures.

## 9. Finite conclusions and exclusions

The measured composition establishes a real outgoing nominal delegate, actual
native ordinary subscribe call, incoming typed-view callback, original managed
callback body and returned nominal release invocation through public C03/C06.
The positive schedules distinguish same-object delegate reuse, separate listener
identities and separate returned-handle root ownership. They do not establish
all delegate invocation-list or equivalent-separately-allocated delegate rules.

The profile excludes instance/capturing/generic delegate targets, general
multicast operations, free-standing function pointers, NativeInt value execution,
state property access, arbitrary native bindings and direct calls to body-null
facade/helper declarations outside their admitted plan/catalog roles. Exact
runtime-owned Delegate bases cannot be constructed or operated on as ordinary
objects. Interfaces, arrays, structs, managed EH regions, async and boxing are
not restored by this increment. The real IntPtr parameter in a delegate
constructor header does not enlarge the executable scalar subset.

All subscription schedules complete normally. Callback/native exception
translation, reentry, release failure, GC collection and broad native-value
validation need distinct evidence. The generic null-this rules and typeof(T)
refusals retain their earlier finite boundaries in the rebuild article; this
interop study does not enlarge them. The selected BCL member union is unchanged:
CoreLib declaration presence, runtime helper calls and package operations are
not original managed BCL-body execution credit.

## Appendix A. Complete original provider and compiler configuration

Save the following as `provider.mts`. Its observed source SHA-256 is
`b524d832827f1ca402db35af2d1bfcb5213ba80c1f7cff43cf9c361d361182aa`.
Use TypeScript 6.0.3 and the original Zustand 5.1.0 package.

```typescript
import { createStore, type StoreApi } from 'zustand/vanilla';
import { subscribeWithSelector } from 'zustand/middleware';

export type DemoState = { count: number; label: string };
export type PlainSubscribe = StoreApi<DemoState>['subscribe'];
export const store = createStore(
  subscribeWithSelector<DemoState, [], []>(() => ({ count: 0, label: 'zero' })),
);

// A real checked narrowing to the original ordinary overload, not a wrapper.
export const subscribe: PlainSubscribe = store.subscribe;
```

The TS compiler target is ES2024; module and moduleResolution are NodeNext.
Enable strict, strictNullChecks, strictFunctionTypes, strictBindCallApply,
noImplicitAny, exactOptionalPropertyTypes, noUncheckedIndexedAccess,
resolvePackageJsonExports, resolvePackageJsonImports, esModuleInterop and
allowSyntheticDefaultImports. Disable preserveSymlinks, resolveJsonModule,
verbatimModuleSyntax, skipLibCheck, declaration and sourceMap; enable
noEmitOnError. The root directory contains provider.mts and the output directory
contains its emitted provider.mjs. Read the actual checked export and aliases,
not a handwritten approximation of the package declaration.

The initial store state is exactly `{count:0,label:'zero'}`. Each schedule uses
a fresh process and a fresh module instance; ordinary setState calls use the
partial-object form and do not pass a replacement flag. Rebuilding in another
location requires new physical/content identities rather than claiming these
historical hashes by source resemblance.

## Appendix B. Complete generated C# binding surface

The actual generated source SHA-256 is
`f6f33ac2b81df131fcef52bbd5755345d6b392ede0a27666593fc5ab68c45b41`.
Build it as GeneratedBindings.dll with the explicit local SDK 11 reference set,
C# 15, nullable enabled, deterministic optimized library output and warnings as
errors. The current definitions contain no public constructor for the state view.
The two helper methods are actual body-null metadata dependencies; the runtime
catalog supplies their selected implementation, not a fabricated IL body.

```csharp
// Generated only from independently re-admitted public C07 facts.
// These external declarations have no managed implementation or JavaScript execution credit.
#nullable enable
using System;
using System.Runtime.CompilerServices;
namespace Korda.InteropRebuild01.Generated;
public sealed class @View_DemoState
{
    private @View_DemoState() { }
    public extern double @count { [MethodImpl(MethodImplOptions.InternalCall)] get; [MethodImpl(MethodImplOptions.InternalCall)] set; }
    public extern string @label { [MethodImpl(MethodImplOptions.InternalCall)] get; [MethodImpl(MethodImplOptions.InternalCall)] set; }
}
public delegate void @StateListener(@View_DemoState state, @View_DemoState previousState);
public delegate void @Unsubscribe();
public static class @NativeProvider
{
    [MethodImpl(MethodImplOptions.InternalCall)]
    public static extern @Unsubscribe @subscribe(@StateListener listener);
}
// Exact declared helper dependencies of the structural-view candidate, not implemented helpers.
internal static class @NativeViewHelpers
{
    [MethodImpl(MethodImplOptions.InternalCall)]
    internal static extern void ValidateState(object rawNativeValue);
    [MethodImpl(MethodImplOptions.InternalCall)]
    internal static extern @View_DemoState GetOrCreateWeakTypedView(object rawNativeValue);
}
```

## Appendix C. Complete author C# fixture

The observed source SHA-256 is
`0a7ffd101743c0a82f42d14863130ef060b9e2e25bc281cb2dbfdac83d521046`.
Compile this source through the Producer's Roslyn Emit path as
InteropCoreAuthor.dll, referencing the exact GeneratedBindings DLL. The four
public static roots have no parameters and return System.Int32.

```csharp
#nullable enable
using Korda.InteropRebuild01.Generated;
namespace InteropCoreAuthor;
public static class Entry
{
    private static Unsubscribe? release;
    private static int calls;
    private static int trace;
    public static int Install()
    {
        calls = 0;
        trace = 0;
        release = NativeProvider.subscribe(new StateListener(OnState));
        return calls;
    }
    public static int ReadCalls() => calls;
    public static int ReadTrace() => trace;
    public static int Release()
    {
        release!();
        release = null;
        return calls;
    }
    private static void OnState(View_DemoState state, View_DemoState previousState)
    {
        calls = unchecked(calls + 1);
        trace = unchecked(trace * 10 + calls);
    }
}
```

| Original author MethodDef | Raw IL SHA-256 |
| --- | --- |
| `06000001` Install | `6e1486806d0da368f4b32e445dff09529585ca7b5a6a23f05241312811d65b4d` |
| `06000002` ReadCalls | `bc6c48d2c39ffaf7f55104bb1a43f5a8dfc09701a7930a63ed0008af0f299d4f` |
| `06000003` ReadTrace | `afd815622e1a8a8fd69ec5272753655b4ec13cd72d697da3539874162164b16f` |
| `06000004` Release | `7d7e5ba31d1a79e68216efb2c17f89ca116428f31736b0ca3cc84be7736ce97f` |
| `06000005` OnState | `69f3e578ca8fd5b79dec44bc0e2004d709e5af7c3f7316bede5bc1671de89b10` |

Raw IL hashes identify physical evidence and are separate from public RegionBody
content hashes. The complete ordered author observation sequence is in section 6.

## Appendix D. Complete independently authored C# fixture

The source SHA-256 is
`c823e9484ecfa1ac5df31cd3070000dccd4066123c504a7f5b5e493d9fde37d7`.
Compile this source separately with local csc.dll as InteropIndependent.dll,
using the same fixed binding reference and the flags in section 3. The Producer
subsequently imports that fixed PE with Builds empty. The nine public roots each
have one System.Int32 parameter and return System.Int32; the four private
callbacks are reached through their real delegate targets.

```csharp
#nullable enable
using System.Runtime.CompilerServices;
using Korda.InteropRebuild01.Generated;

namespace Korda.InteropIndependent;

public static class Single
{
    public static int Count, Trace, SameArguments, Continuity;
    private static Unsubscribe? off;
    private static View_DemoState? last;

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int Install(int initial)
    {
        Count = initial;
        Trace = SameArguments = Continuity = 0;
        last = null;
        off = NativeProvider.subscribe(new StateListener(Observe));
        return Count;
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    private static void Observe(View_DemoState state, View_DemoState previous)
    {
        if (state == previous) SameArguments = unchecked(SameArguments + 1);
        if (last == previous) Continuity = unchecked(Continuity + 1);
        last = state;
        Count = unchecked(Count + 1);
        Trace = unchecked(Trace * 10 + Count);
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int Release(int unused)
    {
        off!();
        off = null;
        return Count;
    }
}

public static class Pair
{
    public static int CountA, TraceA, CountB, TraceB;
    private static Unsubscribe? offA, offB;

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int InstallA(int initial)
    {
        CountA = initial;
        TraceA = 0;
        offA = NativeProvider.subscribe(new StateListener(ObserveA));
        return CountA;
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int InstallB(int initial)
    {
        CountB = initial;
        TraceB = 0;
        offB = NativeProvider.subscribe(new StateListener(ObserveB));
        return CountB;
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    private static void ObserveA(View_DemoState state, View_DemoState previous)
    {
        CountA = unchecked(CountA + 1);
        TraceA = unchecked(TraceA * 10 + CountA);
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    private static void ObserveB(View_DemoState state, View_DemoState previous)
    {
        CountB = unchecked(CountB + 1);
        TraceB = unchecked(TraceB * 10 + CountB);
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int ReleaseA(int unused)
    {
        offA!();
        offA = null;
        return CountA;
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int ReleaseB(int unused)
    {
        offB!();
        offB = null;
        return CountB;
    }
}

public static class Duplicate
{
    public static int Count, Trace, SameArguments, Continuity;
    private static StateListener? listener;
    private static Unsubscribe? first, second;
    private static View_DemoState? last;

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int Install(int initial)
    {
        Count = initial;
        Trace = SameArguments = Continuity = 0;
        last = null;
        listener = new StateListener(Observe);
        first = NativeProvider.subscribe(listener);
        second = NativeProvider.subscribe(listener);
        return Count;
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    private static void Observe(View_DemoState state, View_DemoState previous)
    {
        if (state == previous) SameArguments = unchecked(SameArguments + 1);
        if (last == previous) Continuity = unchecked(Continuity + 1);
        last = state;
        Count = unchecked(Count + 1);
        Trace = unchecked(Trace * 10 + Count);
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int ReleaseFirst(int unused)
    {
        first!();
        first = null;
        return Count;
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int ReleaseSecond(int unused)
    {
        second!();
        second = null;
        listener = null;
        return Count;
    }
}
```

## Appendix E. Complete independent schedules and expected observations

Each table row is one host step, followed by reads of the listed public static
fields. A `setState` row has no managed return value; `—` below means no compared
managed result, not a null returned by a managed method. Release parameters are
always zero. Fresh schedule state and fresh runtime/module instances prevent
previous executions from supplying static fields or subscription caches.

Define `w(n)` as signed Int32 wrapping of integer n modulo 2^32. All managed
counter arithmetic below is unchecked. `S` is SameArguments and `K` is
Continuity. The generated comparison is managed reference identity: two callback
parameters are compared to each other, and a retained last-state view is compared
to the next previous-state view. No state property is read by the callback.

### E.1 Single: three schedules, fifteen steps

Run the same five operations for each seed `s` in `[0,-1,2147483647]`, with a
fresh process per seed/format. Set `a=w(s+1)`, `b=w(a+1)` and `t=w(10*a+b)`.

| Step | Operation | Compared return | Count | Trace | S | K | Active release handles |
| --- | --- | --- | --- | --- | ---: | ---: | ---: |
| 0 | Single.Install(s) | s | s | 0 | 0 | 0 | 1 |
| 1 | store.setState({count:1}) | — | a | a | 0 | 0 | 1 |
| 2 | store.setState({count:1}) again | — | b | t | 0 | 1 | 1 |
| 3 | Single.Release(0) | b | b | t | 0 | 1 | 0 |
| 4 | store.setState({count:2,label:"two"}) | — | b | t | 0 | 1 | 0 |

| s | a | b | t |
| ---: | ---: | ---: | ---: |
| 0 | 1 | 2 | 12 |
| -1 | 0 | 1 | 1 |
| 2147483647 | -2147483648 | -2147483647 | -2147483647 |

Each schedule calls Install once, Observe twice and Release once: four actual
managed bodies, one original subscribe and one original off. The original npm
off returns true, which is discarded by the managed void invocation. The repeated
same-count update still gives a new merged native state object and therefore a
second ordinary callback.

### E.2 Pair: one schedule, seven steps

Read fields in order `(CountA,TraceA,CountB,TraceB)`.

| Step | Operation | Compared return | Field tuple after the step | Active handles |
| --- | --- | ---: | --- | ---: |
| 0 | Pair.InstallA(0) | 0 | (0,0,0,0) | 1 |
| 1 | Pair.InstallB(10) | 10 | (0,0,10,0) | 2 |
| 2 | store.setState({count:1}) | — | (1,1,11,11) | 2 |
| 3 | Pair.ReleaseA(0) | 1 | (1,1,11,11) | 1 |
| 4 | store.setState({count:2}) | — | (1,1,12,122) | 1 |
| 5 | Pair.ReleaseB(0) | 12 | (1,1,12,122) | 0 |
| 6 | store.setState({count:3}) | — | (1,1,12,122) | 0 |

Actual bodies are InstallA 1, InstallB 1, ObserveA 1, ObserveB 2, ReleaseA 1 and
ReleaseB 1: seven in total. There are two original subscribe calls, three native
callback entries and two original off calls. Each off returns true. Releasing A
changes only A's handle ownership and leaves B's subsequent callback observable.

### E.3 Duplicate: one schedule, six steps

The source allocates one StateListener object and passes that same object to
two subscribe calls. This does not test two separately allocated but equivalent
delegates. Read `(Count,Trace,SameArguments,Continuity)`.

| Step | Operation | Compared return | Field tuple after the step | Active handles |
| --- | --- | ---: | --- | ---: |
| 0 | Duplicate.Install(0) | 0 | (0,0,0,0) | 2 |
| 1 | store.setState({count:1}) | — | (1,1,0,0) | 2 |
| 2 | Duplicate.ReleaseFirst(0) | 1 | (1,1,0,0) | 1 |
| 3 | store.setState({count:2}) | — | (1,1,0,0) | 1 |
| 4 | Duplicate.ReleaseSecond(0) | 1 | (1,1,0,0) | 0 |
| 5 | store.setState({count:3}) | — | (1,1,0,0) | 0 |

The original Set receives the stable same adapter. It has one listener member,
while the bridge retains two independent returned-handle lifetimes. The first
off returns true and removes the listener; the second off is still really called
and returns false. Both results are incidental at the managed void boundary.
Actual bodies are Install 1, Observe 1, ReleaseFirst 1 and ReleaseSecond 1: four
in total, with two subscribe calls, one callback entry and two off calls.

Across E.1-E.3, the five schedules have 28 host steps, thirteen managed public
entry calls and ten callback calls per generated format. State validation and
weak-view helpers each execute twice per native callback entry; returned-native
Invoke executes once per actual release. These runtime-helper operations and
host field reads are distinct from the 23 managed-body invocations.

## Appendix F. Replay recipe and evidence boundary

Reconstruction follows these ordered obligations, without embedding expected
answers in the implementation:

1. Compile Appendix A with the fixed TS/package options, extract its actual
   C07 graph and independently admit its owner/type/signature/content facts.
2. Generate and compile Appendix B, join its real metadata to the admitted C07
   facts, and produce header-only C06 conversion/callback/binding metadata.
3. Emit Appendix C through actual Roslyn API; independently compile Appendix D
   with local csc. Keep both physical PEs and their exact references.
4. Import each publication using profile `interop-01-subscribe-i32`, scope
   `interop-rebuild-01`, fixed PE roots, the binding PE in Assemblies, its exact
   NativeHeaders artifact, the exact provider plus dependency pins, and the
   actual runtime source. After initial source Emit, use Builds empty for
   same-PE replay. Resolve each root by exact type, method, parameter and return.
5. Produce public BoundModules/RegionBodies and ABI plans, then run the separate
   Verifier. Consumer input is the accepted canonical plus its matching proof;
   no raw header or expected result bypasses admission.
6. Emit ordinary and compact static JS into fresh directories. Validate the
   recipe, generated module descriptors and all bound source/content pins.
7. In a fresh process for each schedule and format, register the complete module
   set, commit readiness, execute the listed generated roots and original npm
   updates in order, and compare public static observations with the independent
   npm reference/manual sequence. Record actual body/helper/native call domains.
8. Separately rerun the five fixed managed publications and their same 33 inputs
   with empty native configuration. Compare actual CLR errors/values/traces with
   both generated formats, without executing the InternalCall facade in CLR.

The hashes in this article identify observed sources, PEs, public artifacts and
reports. They do not require a future rebuild in another location to reproduce
unobserved binary bytes. Temporary drivers, logs, binaries and package trees stay
outside this repository. This formal record retains the algorithms, complete
fixture definitions, input schedules, observed results, defects and limitations
needed to reconstruct a new experiment under new evidence identities.
