# Saved field state across protected entry and writable value receivers

## 1. Actual outcome and finite credit

Six new inputs now pass the shared research path from one fixed C# PE through
public C03, independent Verifier admission, static Babel emission and ordinary
and compact JavaScript. A nongeneric mutable Struct reads its State field into
an Int32 local before entering a try, overwrites State from Shadow inside that
try, and switches on the saved local. The caller invokes that instance method
twice through the same writable local storage. The first call routes from the
old State; the second routes from the replacement left by the first call.
Each call runs its real finally before returning.

The actual new evidence is this composition of exact field identity, a saved
scalar across normal protected entry, copy-required value loads/stores,
writable receiver locations, and the already introduced physical-switch/EH path.
It does not
reclassify basic C# switch, historic value tests, or the previous eight switch
rows as newly solved language coverage. This is the twenty-first Design
increment and a finite research implementation, not a product cutover.

| Actual work or observation for the six new definitions | Count |
| --- | ---: |
| Fixture / ordinary CLR reference-harness compilations | 1 / 1 |
| Reused passive metadata-reader executions / new reader compilations | 1 / 0 |
| CLR processes / ordered roots / typed own-field reads | 1 / 6 / 48 |
| CLR owner checks | 60 |
| Protocol / Producer / Verifier compilations | 1 / 1 / 1 |
| Producer calls / legal Verifier admissions | 1 / 1 |
| Consumer calls / generated processes | 1 / 2 |
| Generated ordered roots and records, both formats | 12 |
| Generated managed-body entries / typed own-field reads / EH events | 36 / 96 / 96 |
| Generated owner comparisons, both formats | 264 |
| Registered Runtime-member / native / callback entries | 0 / 0 / 0 |
| Input recompilations / CLR reference replays / target retries | 0 / 0 / 0 |
| New malformed candidate files / malformed-input Verifier calls | 0 / 0 |
| New BCL-member credit | 0 |

One fresh Node process executes the six original rows in order for each format;
there are two processes, not twelve. All actual build, import, admission,
emission and target commands in this sequence exited zero on their first
executed attempt. The Producer compilation retained two CS1701 warnings and
one CS9236 informational diagnostic. Successful compilation is not described
as warning-free.

The Runtime-member counter records entry into registered methods with
Execution.Runtime. It does not count private operations such as value-buffer
allocation and copying, typed load/store, location creation or EH support.
Those operations execute in this result. Zero registered Runtime-member entries
does not establish zero support operations, zero copies or zero allocations.

Public Contracts remain at 807 types, public C03 remains 0.2, and the retained
BCL union remains 529 stable keys/524 rows. All 75 tasks remain
`planned_candidate`, product implementation authority remains false, and the
74 start / 438 acceptance / 506 distinct edge / 20 path topology is unchanged.
The separately paused generic-constructor lane and broader C10/async work remain
incomplete.

## 2. The fixed source and reference observations

Appendices A and B contain the complete actual fixture and ordinary CLR
reference harness. Appendix C contains the full case definitions and import
request, including `Builds=[]`. The expected rows were fixed before compilation;
their bytes were not changed in response to native or JavaScript observations.

`CapturedState` has two mutable Int32 fields, State and Shadow. `Dispatch`
increments an explicit fixture counter, saves State to `selected`, enters its
try, writes Shadow to State, and switches on `selected`. Cases 1 and 2 share a
body. Every route records a digit, returns an Int32, and appends digit 9 from
the finally. Default returns `400 + selected`, covering a negative and an
out-of-range original state. There is no division, generated exception, filter
or catch in these six new definitions.

`Run` resets all eight observed static fields, initializes one Struct local,
writes its two fields, and calls Dispatch twice. After each call it reads State
from that same local by ordinary value load. It returns `First * 1000 + Second`.
The eight host-observed fields are First, Second, StateAfterFirst,
StateAfterSecond, DispatchCalls, FinallyCalls, Trace and LastRoute.

| Row | Initial State | Replacement | First | Second | Return | Trace | LastRoute |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| ST00 | 0 | 3 | 100 | 300 | 100300 | 1939 | 3 |
| ST01 | 1 | -1 | 200 | 399 | 200399 | 2949 | 4 |
| ST02 | 2 | 0 | 200 | 100 | 200100 | 2919 | 1 |
| ST03 | 3 | 2 | 300 | 200 | 300200 | 3929 | 2 |
| ST04 | -1 | 1 | 399 | 200 | 399200 | 4929 | 2 |
| ST05 | 4 | 0 | 404 | 100 | 404100 | 4919 | 1 |

Every row observes StateAfterFirst and StateAfterSecond equal to Replacement,
DispatchCalls=2, FinallyCalls=2, no escaped root exception and eight own-field
reads. The native harness loads the exact sealed PE, checks the actual assembly
path, resolves the exact static Int32 Run(Int32, Int32) signature, and enumerates
exactly the eight public static Int32 fields declared by FieldStateFixture.
It records the actual PE SHA, MVID, root MethodDef token and root IL hash. Its
reflection and JSON reporting are ordinary reference infrastructure outside the
imported fixture closure.

The native process has six roots and 60 checks: escape status, return, and all
eight fields for each root. Its DispatchCalls/FinallyCalls values are explicit
fixture observations. It does not instrument CLR managed-body entry or EH event
counts. The generated body/event counters described below are actual target
measurements checked against the source-derived expected path, rather than
relabeled CLR instrumentation.

## 3. Actual physical layout, addresses and saved scalar

The 4096-byte fixture PE has SHA-256
`9bf3e6437a1e04a2e9ec41658a4dff9f288a13142e3de976abaef519561e323f`
and MVID `d7951433-1914-445f-91eb-e27a885fe933`. It has three TypeDefs including
the module type, ten fields and two managed MethodDefs. The existing passive
PEReader was executed once; the later independent input reviewer reread the
physical tables and IL without invoking the fixture or compiler.

| MethodDef | Method | IL bytes | IL SHA-256 |
| --- | --- | ---: | --- |
| `0x06000001` | CapturedState.Dispatch | 201 | `91d6ce0df681afddb7e5b0799c40313468de2982c1aef15c34ee09a64aea26cd` |
| `0x06000002` | FieldStateFixture.Run | 136 | `1cad84ab2c1d709d7274cfd7ef55d845dcfe3db0e6a82ef76e6be9faca11e2c6` |

CapturedState is the actual public sealed Sequential value type with the exact
CoreLib ValueType base. Its two physical fields are State `0x04000001` and
Shadow `0x04000002`, in that declaration order. Each is public instance Int32;
the field signature bytes are `06 08`. Physical packing is zero, declared size
is absent/zero, and explicit field offsets are absent. Public C03 records
Sequential/Packing=0/DeclaredSize=null and null FieldLayout offsets. Those null
offsets preserve metadata absence; they are not measurements of CLR offsets 0
and 4. The Runtime separately derives its finite two-Int32 layout.

Dispatch is an instance method with maximum evaluation stack two and two Int32
locals. Its relevant physical sequence is:

| IL offset | Instruction | Meaning |
| --- | --- | --- |
| 12 | `ldarg.0` | Address-like writable Struct receiver |
| 13 | `ldfld 0x04000001` | Read the original State |
| 18 | `stloc.0` | Save that scalar before protected entry |
| 19 | `ldarg.0` | Enter try and retain the destination receiver |
| 20, 21 | `ldarg.0; ldfld 0x04000002` | Read Shadow through the receiver |
| 26 | `stfld 0x04000001` | Overwrite State inside the protected body |
| 31 | `ldloc.0` | Reload the previously saved scalar |
| 32 | `switch [55,81,81,110]` | Four ordered ordinals, including the duplicate target |
| 53 | `br.s 139` | Immediate switch fallthrough, followed by the real default branch |

The finally protects [19,170) and occupies [170,199). Actual leaves at offsets
79, 108, 137 and 168 target 199; the final local load/return is at 199/200.
There is only one physical store to selector local 0. In particular, the field
write at 26 cannot replace that saved value in the subsequent switch.

Run's only physical local is CapturedState. Its initialization uses
`ldloca.s 0` at 48 and `initobj` at 50. State and Shadow are written through
that local's address. The first Dispatch call is `ldloca.s 0` at 72 followed by
call at 74; the second is `ldloca.s 0` at 95 followed by call at 97. Both call
operands resolve to MethodDef `0x06000001`. Their receiver lineage is the same
physical writable local, rather than two by-value arguments. The ordinary
Struct loads at 84 and 107 precede State field reads at 85 and 108.

This is tied to a concrete prerequisite from the retained C10 PE: its MoveNext
reads a state field, stores it in a local before try entry, and switches after
entry. The C10 method has a much larger state-machine field layout and async
operations. This new synchronous two-field input isolates one useful part of
that physical control/storage problem; it does not admit or execute MoveNext.
The earlier [retained HTTP evidence](full-stack-retained-http-read-round4.md)
remains native reference evidence for the broader transport path.

## 4. Public C03 and Producer mechanism

The successor `switch-state-flow-core-01` starts from the frozen seventh shared
research core, with an explicit source-only bootstrap and separate build/output
directories. It does not derive from or resume the paused generic candidate.
Its private bundle and proof versions are `8-switch-state-flow`, and its
profile is `switch-state-flow-01-values`. Public Contracts and their independent
schema versions were not changed.

The accepted canonical has two modules. FieldStateFixture contributes five
Type records, ten fields, two methods/bodies, 429 expressions and 127
statements. CoreLib contributes Object and the exact metadata-only ValueType
partial declaration, with no field or method body. Native headers, providers
and Runtime catalogs are empty. The fixed-input semantic module hashes are
`80096b05b0e507ce0a42103688c5ff439c643006a73fe61f959ab2ed98b817f4`
and `aee2e6395fd84a5b4e222fcb82e729ec749f2b141b2d9d0588071c91a3a70b9b`.

The [existing C03 declarations](public-contracts-core.md#irirmodelcs) already
provide ValueCategory.Location, LocalExpression, ThisExpression,
FieldExpression, LoadExpression, StoreExpression, CopyExpression,
TypeOperationExpression with TypeOperationKind.Default, and the existing
structured EH records. Location carries
the exact referent TypeId; no new public ReferenceShape, byref parameter schema,
pointer interpreter or C05 helper is invented for this input.

Producer `ValueTypes.cs` independently reads the defining PE's actual TypeDef
and FieldDefs before it constructs the public declaration. Its finite type gate
accepts a nonempty, nonnested, nongeneric, sealed mutable Struct, Sequential
with Pack 0 and no declared size. Every actual instance field, including private
fields, must be an ordinary mutable Int32 field. The six ordinary access values
are retained exactly. Static fields, declared constructors/cctor, interfaces,
readonly/byref-like types, explicit offsets, fixed/inline buffers, custom
modifiers, RVA/marshal data and other field/layout forms remain outside scope.
The declaration includes all actual fields in physical order, not merely fields
directly used by a particular imported method.

The exact CoreLib ValueType is retained as a partial Class with its real
attributes and Object base, and empty fields, methods, interfaces and layout.
It is a metadata marker. It supplies no constructor, method implementation,
boxing operation or new BCL-member credit.

The importer inference stack distinguishes an ordinary Value from an exact
referent Location. Its relevant rules are:

1. Struct `ldarg.0` produces a This Location, and admitted Struct `ldloca`
   produces a Local Location. Neither enters the ordinary value Capture path.
   Direct instance calls require this writable location; class receivers keep
   their inherited Value rules.
2. `initobj` consumes that actual address and produces Default plus Store at
   the real initobj origin. The address node retains the earlier ldloca origin.
3. Ordinary Struct `ldloc` performs a copy-required Load. Its synthetic capture
   Store and subsequent Load are also copy-required. Int32/ref operations retain
   their prior false CopyRequired bit.
4. A Struct Field uses the exact owner/type/field symbol. A Location receiver is
   readable and writable; a copied Struct Value receiver is readable only.
   State/Shadow themselves are Int32 and therefore do not require Struct copies.
5. By-value Struct arguments/returns use an explicit same-type CopyExpression,
   with child effects preserved. This source-implemented branch is not exercised
   by the present input, which has only Int32 parameters/returns.
6. Struct Location is not an ordinary captured Value and is not transferred
   across a basic-block or EH entry. General byref signatures, escapes, indirect
   operations, boxing and generic Struct arguments are excluded.

`DependType` records the exact Struct TypeShape and every physical field
Signature. This direct dependency applies to owners, signatures, actual and
synthetic locals, captures, explicit by-value copies, receiver/field operations
and initialization. A dependency on a callee body is not a replacement for the
caller's own layout dependencies. Field declarations also depend on their exact
owner shape; the Struct depends on the exact ValueType base shape.

In the actual canonical, Run is MethodId 1 and Dispatch is MethodId 2, while
their physical MethodDef ordinals are the reverse. Run's physical local 0 is
LocalId 1. Both Dispatch calls retain that same local in their Location
receiver and explicit evaluation order. The two ordinary Struct reads account
for four copy-required Load nodes and two capture Store nodes. InitLocals and
the real initobj add two further copy-required Stores. Thus the whole actual
canonical contains **four copy-required Loads, four copy-required Stores and
zero explicit CopyExpressions**. These are static node counts, not a dynamic
copy/allocation count.

## 5. Independent physical Verifier and protected-entry proof

The new Verifier is a separate implementation. It receives public C03 and the
pinned revision PE; it does not accept the Producer's private inference state
or physical ledger as authority. `ValueVerifier` recovers actual metadata,
while `ValueFlowVerifier` composes a finite typed projection with the existing
physical EH and switch checks.

| Implementation location | Concrete responsibility |
| --- | --- |
| Producer `ValueTypes.cs:ValueTypes.Require` and `Importer.cs:Mod.DependType` | Physical finite layout and complete direct layout dependency closure |
| Producer `Body` inference/import | Value/Location stack distinction, real address origins, copy-required captures and direct receiver |
| Verifier `ValueVerifier.Initialize` / `ValidateType` | Independent physical type/field/layout and public declaration join |
| Verifier `BodyVerifier.Expression` / `Writable` | Exact referent/category, mutability and copy-boundary rules |
| Verifier `CheckValueMethodProjection` | Physical stack heights plus ordered typed block-to-public projection |
| Verifier `CheckValueSelectorFlow` / `AuditValueOccurrences` | Unique saved field/local path across normal protected entry and executable occurrence ownership |
| Consumer `BodyEmitter` and Runtime `valuePlan` / `newValue` / `localLocation` / `load` / `store` | Static concrete calls, derived finite byte layout, actual storage copies and typed access |

### 5.1 Declaration, type and copy checks

ValueVerifier locates the actual TypeDef and complete field sequence, checks PE
SHA/MVID and exact full symbol ownership, and joins the physical reflection
view to that metadata. A claimed Struct must be an actual admitted value type;
an actual value declaration cannot be silently relabeled Class. The physical
gate verifies raw layout, complete field order/types/access flags and absent
offsets, as well as the finite constructor/static/interface exclusions.
The six ordinary access values match Producer H3. ValueType uses the already
loaded exact CoreLib assembly with the same physical identity checks.

The public type shape, attributes, base, layout entries, field symbols,
accessibility and owners are compared with those physical facts. Method/local/
expression uses require direct complete layout dependencies. Existing content
hash validation remains responsible for every recorded dependency. Struct
assignability does not follow the ValueType/Object chain to create implicit
boxing, and Struct generic arguments are outside the profile.

BodyVerifier checks exact categories and referent types. This must be a Struct
Location for the mutable instance path. A direct receiver must be writable;
a Field rooted in a Struct Value cannot be recursively used as a writable
receiver. Load/Store require CopyRequired exactly for the admitted Struct
referent. Explicit by-value copies must have the same type and preserve their
input effects. Struct NewObject and non-null Struct Declare initializers remain
unsupported. Scalar, class and native paths retain their prior rules.

### 5.2 Ordered physical projection

The new proof path is selected from actual PE storage: the method owner,
physical local signatures or method signature contain an admitted value type.
A public declaration hint cannot activate an otherwise unproved physical path.
The finite projection supports nongeneric, nonvirtual direct methods whose
values are Int32/admitted Struct (or Void return), forward control flow,
finally-only handlers and empty physical block entry/exit stacks. Catch/filter
entry values, loops, arbitrary conditional/reference/native paths and general
byref operations in these value methods remain excluded. Methods without this
value use continue through the inherited path.

The Verifier first decodes every physical instruction and obtains evaluation
stack heights with the inherited worklist. It requires every physical block
leader to have an empty stack, every relevant instruction to be reachable,
and all control transfers to stay within the finite forward-flow profile.
For each block it then consumes the corresponding public statements in exact
order, with their actual origins and owning RegionBody. Physical slot n maps
to LocalId n+1. Synthetic captures must be distinct later locals with the exact
type, root lifetime, source origin and one writer.

The projection checks the supported physical operation's concrete meaning:
arguments and local ordinals, exact constants/operators, exact FieldDef
owner/type/staticness, direct method symbol and receiver/evaluation order,
Default/Store for initobj, and actual branch/leave/return/finally terminals.
Location operands retain their earlier address origin; ordinary capture reads
and copy bits are separately checked. It does not interpret the method's
outputs or select fixture names, tokens, field count or expected rows as its
implementation.

Every executable public statement in a selected value method must be owned by
this projection. Metadata InitLocals initialization, structural Try nodes and
synthetic finally-end labels have their separately retained rules. A recursive
occurrence audit counts executions through expression references without
deduplicating NodeIds: capture stores/RHS and boundary copies have exact
occurrence ownership and captures have one writer. The expansion limit is
1,000,000 visits; it is an explicit finite bound.

### 5.3 Saved field value across normal entry

The switch selector must be the actual load of an Int32 physical local. That
local must have exactly one physical store, sourced from an earlier captured
physical Struct field read. The saved value's EH path must be a prefix of the
switch path. Any additional path segments enter matched protected regions
normally, with empty boundary stacks; they do not enter a handler or cross an
unproved branch. The prefix from method entry to the switch is uniquely
straight-line in this finite profile.

For FieldState, this proves the read at 13 and store at 18 outside the try,
normal entry at 19, the intervening Shadow-to-State write at 26, and the saved
local load at 31. It does not move the earlier expression to the new container,
change an Origin to avoid an EH rule, or replace the saved local with a later
field read. Complete ordered projection supplies the intervening effects and
address lineage; the saved-selector check supplies the cross-container relation.

The inherited switch/EH proof still checks all four ordinals, the repeated
destination, immediate default successor, BreakTarget, exact physical origins,
same-arm branch edges, leave ExitRegions and finally completion. Public labels
use the existing physical-offset-plus-one import convention: the four arms
target 56/82/82/111; the final default and BreakTarget are 54. Each empty-residual
arm contains its single terminal Goto. Existing conditional and terminal
completeness checks still run after value projection.

This algorithm has now compiled and admitted the unchanged legal input. Its
negative-input rejection behavior is not established by the four unexecuted
proposals discussed in Section 10.

## 6. Static backend and actual byte storage

The consumer emits concrete JavaScript functions and region dispatch from the
accepted public records. Babel parses and prints ordinary and compact modules;
the target Runtime receives neither a PE/IL interpreter nor C03 to interpret.
The host runner supplies only installation, typed arguments, calls and
observations. It contains no substitute managed Dispatch implementation.

The Struct uses `CopiedStruct` as the built-in finite representation in the
existing closed-type registry. Its private `valueStorage` WeakMap associates an
opaque value carrier with ArrayBuffer/DataView storage. This is value-instance
storage, not another type-identity registry. A value plan verifies the exact
registered ValueType/Object base relation, zero generic arity, Sequential/Pack
0/no declared size, all field identities in order, Int32 types, mutable instance
ownership and null public offsets. It derives each slot offset as ordinal times
four; the tested value occupies eight bytes. These offsets are an implementation
choice for the verified finite shape, not copied answers from CLR observation.

`defaultValue` creates zeroed storage. `copy` checks the exact runtime type and
duplicates the private buffer. The buffer and DataView are not exposed on the
carrier. Value carriers are not ordinary reference records, so Object checking
and class assignability do not implicitly box them.

All typed locations use the existing location WeakMap. A local location holds
typed read/write accessors to a lexical cell. Separate location objects may
refer to that same cell; their JavaScript object identity is not the storage
identity being claimed. Struct This is the caller's exact writable Location,
and `call` validates that receiver before entering the body. A Field rooted in
a Struct Location resolves the current parent cell on each access, so a later
whole-cell replacement cannot leave it pointing to obsolete value bytes.
A Field rooted in a copied Struct Value is readable but not writable.

Int32 fields use signed little-endian DataView reads/writes. Load and Store
require the public copy bit exactly when their referent is a Struct. A Struct
Store writes a copied value, then returns a separate copied RValue, avoiding an
alias from the expression result back to mutable destination storage. Scalar
and reference paths keep their existing type/identity rules. The actual caller
initializes and mutates one local, passes its writable location twice, and uses
copy-required ordinary reads to observe State after each call.

By-value Struct parameter/return CopyExpressions and some source-level guards
are implemented but are not executed by this input. The six rows prove the
recorded receiver/read-copy composition. They do not separately discriminate
every possible value-copy aliasing scenario, establish allocation counts or
provide a general managed-reference lifetime model.

## 7. Actual commands, toolchain and publication identity

The input uses the retained Linux x64 .NET SDK 11.0.100 and
Microsoft.NETCore.App.Ref 11.0.0. The actual C# compiler reports
`5.12.0-1.26529.118 (297acf930fb0f5c07fd4e51d78e521b4ad2e5d1f)`;
its csc.dll SHA is
`4fb68e07ab5573fd18c3a167159b230c9b39a7d23411defe2fd4420ff0e31e14`.
Fixture and harness response files select preview language mode, nullable,
deterministic optimized builds and warnings as errors. The three shared-core
response files select C# 15, nullable, deterministic optimized builds and
warnings as errors; Producer additionally contains `/warnaserror-:1701`.

| Shared component | Actual C# sources | Actual references | Actual binary SHA-256 |
| --- | ---: | ---: | --- |
| Protocol | 5 | 177 | `0f991c303fce6a8ce954d17cb40ec4f0bb2c537d1a14d795edd9dd56abdbcda9` |
| Producer | 11 | 180 | `0f39ea11f4396b530d7c5e8f36ffc45c6d3bf08f8dda27abe149fd49ca7cbb55` |
| Verifier | 10 | 178 | `36be1136c741b6182e6773c93eaca7ac1f9c244833e623475dede5ca70b14ed8` |

The source-only bootstrap has 34 files; the actual build closure also includes
the newly added source files and the real project/build scripts. The preserved
response files and receipts list every actual source and reference with its
hash. Both explicit project source lists and actual compiler sources include
the relevant value helpers. The proof has 23 artifacts and records Protocol
and Verifier source aggregates; first-publication review independently checked
these, both public module hashes and all semantic dependency contents.

The target is actual Node `v24.22.3`, with binary SHA
`acbe4b8d9153b841ed0697cbfc4f93e767386620edb745ab9358306c0a6f31aa`.
Resolved Babel parser/generator versions are 8.1.3/8.1.4. Their dependency
closure has eleven packages and 165 files, aggregate SHA
`076ef50627d2e790c5ba000bae9dafedb21a9b6474a87d5f52c90831a3f9ca2f`.
The recipe also pins the actual consumer, runtime template, identity module,
package lock, Contracts, Protocol, Verifier, source aggregates and existing host
contract. The inherited Node native-error host descriptor remains part of that
recipe, but these pure-managed targets make no native call.

Canonical SHA is
`df6e70538a1264b6163b56215d9f2e21d75bae6f55b390e957e8a11c5c31d1f7`;
proof SHA is
`228c261c63f08f01fb960855b3379cbffa58a88a0aee2f94549e02f7193b7e1b`.
The shared publication recipe fingerprint is
`d269287b7f34e6d8a09565ba1afd268de6011211378fe7ef7c74596922b45a8b`.
Its ordinary/compact variant fingerprints and complete component lists are
retained in the manifest and reproduction record. The publication/module
envelope strings inherited from the earlier native-callable core are unchanged;
the actual profile, proof, components and recipe identify candidate eight.

The manifest contains two modules in both formats, one runtime and one identity
module: seven physical publication files including the manifest. The raw source
loader recorded eighteen loads/twenty-four resolves for the consumer and eleven
loads/twelve resolves for each target. Required consumer/identity modules and
the target runner/runtime/identity/two generated modules each loaded exactly
once as ESM, with returned-source SHA equal to disk SHA. Non-required CommonJS
loader records are not falsely described as returned ESM source.

The explicit phase pin sets have different scopes: 407 original input files,
512 coordinated-build pins, 536 positive-stage pins and 718 normal-stage pins.
All matched before/after in their actual stage. Each target additionally checked
its own 208-file publication/proof/tool closure. Seven publication files remained
unchanged across both targets. These numbers are not additive input definitions
or independent target processes.

Appendix D preserves the actual command argument vectors as recorded, including
the three csc calls. The three Python build-driver calls merely launch those
three compilations; they do not represent three extra compilers. The normal
runner keeps fresh output paths and stops before targets if emission fails.
No command was rerun while assembling this article.

## 8. Generated observations and review authority

For each format, the target installs the same accepted two-module publication
in one fresh runtime and invokes the six original roots sequentially. It joins
the root, its owner, both actual methods and all eight static fields by complete
public identities. It reads fields through the Runtime's typed host accessor
after each root. It does not shorten a framed key to a display name to select
the actual method or field.

Every observed row matches both the full retained CLR row and the precompiled
case definition: input pair, return, all eight fields, null escaped exception
and eight own-field reads. Both formats report six roots, eighteen actual
managed-body entries, forty-eight typed reads, forty-eight EH events and 132
owner comparisons, with zero failed rows. Each root contributes one Run entry
and two Dispatch entries.

Each Dispatch contributes the event sequence activation-enter, cleanup-enter,
cleanup-leave, activation-leave. The two activations use distinct frames, name
the exact Dispatch method and physical finally region, and own their respective
leave cleanups. After managed action and after host reads, the managed frames,
EH activations/barriers/handlers/pending transfers, foreign segments and
subscriptions are empty. Host reads add no managed-body, registered Runtime-
member, native/callback entry or EH/interoperability/error event. The comparison
does not require static storage bytes to be untouched by observation: ordinary
lazy materialization is distinct from invoking a managed body.

The immediate row JSONL files and final observations are both retained and
agree. The ordinary observation SHA is
`cbbd3383c7c76f4093aa148326dbe75ce9c15227cf4b438e944744656a7dbb65`;
the compact observation SHA is
`d0995680877daf78648d1cd8688c9934121af9f9a5413903807609e42ceabf14`.
The normal execution receipt is
`2284567bc0219a79622f8caa0d0e8996b361a7f7da90bd683a65c79d2559848e`.

The owner runner compared execution-relevant snapshots before and after the
eight reads during execution. It saved the after-action snapshot and the
comparison result, not a second full raw after-read snapshot. Independent
readback checks that assertion against the exact loaded runner, all typed read
records, cumulative after-action snapshots, per-row deltas and final totals.
This evidence must not be described as two independently available raw
snapshots or a measurement of every private support operation.

The evidence roles are deliberately scoped. The input/reference and
Runtime/consumer/driver were authored by the coordinator. Producer/Protocol
were written by another owner; Verifier by a third owner, who also authored
this article's initial draft. Independent source review crossed those ownership
boundaries. Reviewers who authored inherited cores did not claim independent
authorship review of those inherited parts.

| Retained review | Role and actual scope | Passive checks / assets |
| --- | --- | ---: |
| Native input raw review | Physical PE, two writable receivers, complete native rows; no workload replay | 1093 / 430 |
| Producer/Protocol H3 source review | Separate reviewer of the new metadata, location, copy and dependency changes | 239 / 109 |
| Runtime/consumer v2 source review | Separate reviewer of coordinator changes; inherited-work authorship disclosed | 707 / 35 |
| Verifier H2 source review | Producer owner reviews separately authored value proof; no build/admission claim | 35 / 66 |
| Driver source review | Full identity joins, row sequencing and returned-source loading gates | 59 / 21 |
| First build/legal-publication review | Actual build closures, proof/module/dependency hashes and physical/C03 joins | 4579 / 599 |
| Generated raw-result review | Separate reader of actual new publication, full rows, events, source loads and pin closure | 9503 / 756 final |
| Article author readback | Retained legal results and identities; article/Verifier author, not independent implementation review | 2866 / 754 |

All counts in this review table are passive file/data assertions, not additional
program executions or semantic input definitions. Source reviews preserve their
original pre-execution boundary; later actual build/admission/target receipts
provide the subsequent evidence rather than retroactively rewriting a review.

The generated independent reader passed on its first invocation with 9,503
passive checks over 754 original assets. The final seal contains 756 assets,
adding that first report and its notes; it does not add target executions.
Its final SHA is
`e3c673b4cd3b7edd176cad1280480c2f8cfbfe936d981b8b8aa5bc9bead1cf5f`.
The reviewer independently read the complete generated rows, every EH event
field, cumulative execution snapshots, exact source-load sets, full public
publication descriptors and recipe/file closure. Both formats agreed without
a target replay or input change. The reviewer authored candidate-eight
Producer/Protocol and earlier runtime/switch-helper work, but did not author
the new Runtime/consumer or the generated driver; this is not an independent
review of that reviewer's own Producer.

The exact dynamic Dispatch frames in the six-row process are 2/3, 5/6, 8/9,
11/12, 14/15 and 17/18. Activation/transfer identities run 1 through 12.
The review checked complete parent, method, frame, region, activation,
transfer, kind and dispatch fields instead of comparing event names alone.
It also distinguished actual loader file/builtin rows: the consumer loaded
13 files and 5 builtins, each target 5 files and 6 builtins. The consumer's
12 ESM returned-source hashes and each target's five match the actual bytes;
the observed CommonJS jsesc source-return null is preserved. This is an
observed module-loader boundary, not a claim to intercept every internal
CommonJS require or operating-system file read.

## 9. Affected previous switch inputs

The previous eight legitimate switch/EH rows now have a separate actual replay
on this same frozen eighth core. One Producer, one Verifier, one consumer and
two fresh Node processes all exit zero on their first execution. The old
fixture PE, casebook and retained CLR observations are reused without
recompilation or another CLR process. This is eight existing definitions and
zero new definitions, separate from the six new FieldState definitions above.

The new request explicitly uses Scope `switch-eh-affected-core8-01` and profile
`switch-state-flow-01-values`; the old Scope was `switch-eh-next-01`. The actual
PE path, SHA `9ac265c51db7f08189ea87993ad75ab8147db16dfe255ccd831c2b28c3a6c3ad`
and MVID `33da6820-e773-4693-b100-2e4af0f503de` remain the old ones. The new
module identities, full framed symbols, symbol-bearing public records, origins
and dependency contents therefore have their fresh-scope identities. They are
not claimed byte-equal to the old seventh-core C03. The new Producer output is
byte-equal to its own newly accepted canonical; no key suffix is stripped to
make an old/new identity comparison appear equal.

The accepted current canonical is
`f491c3d7e63b773ead960a20cb29f87bc3999887f7a7fa2825ec3e987f4b9e99`,
and its actual proof is
`c25564adcd2abc30d50dced56d5d5496acc7a261ca954f4cac78eef436429d4d`.
It uses the same actual Verifier
`36be1136c741b6182e6773c93eaca7ac1f9c244833e623475dede5ca70b14ed8`
and complete shared publication recipe
`d269287b7f34e6d8a09565ba1afd268de6011211378fe7ef7c74596922b45a8b`
as FieldState. The fixture contributes nine Type records, thirteen fields,
four managed methods/bodies, 778 expressions and 225 statements. CoreLib
contributes six metadata/runtime-owned type records with zero imported method
bodies. This remains the original finite exception/switch scope, without new
Struct inputs or BCL implementation credit.

| Actual affected work or observation | Per format | Both formats |
| --- | ---: | ---: |
| Fresh target processes | 1 | 2 |
| Existing records / root calls | 8 / 8 | 16 / 16 |
| Managed-body entries | 23 | 46 |
| Typed own-field reads | 104 | 208 |
| EH events | 98 | 196 |
| Owner comparisons | 192 | 384 |
| Registered Runtime-member / native / callback entries | 0 / 0 / 0 | 0 / 0 / 0 |

All complete returns, Fields and References agree with the retained same-PE
CLR rows. The two fault rows retain the same non-null managed
DivideByZeroException in filter and catch and observe filter-before-finally
ordering; normal nulls confer no object-identity credit. Current full
method/field/context keys come from the fresh public publication. All observed
contexts are empty, and the host observes thirteen exact own fields per root.
The after-read assertion has the same retained-raw-snapshot limitation as
FieldState: it is checked in the running host, while raw after-action snapshots,
read records, event sequences and totals are saved.

The prepared closure contained 698 pins. The actual execution input set has
702 pins: the initial seal, preparation record, source-review gate and independent
source-review report are the four exact additional gate assets. All predate the
first workload, and all 407 original input pins remain included. The actual stage reports unchanged
input pins and eleven accepted/publication assets. Its final owner seal has
751 unique pins. Each target independently checks its 208-file publication
closure and loads exactly its five required ESM files with matching returned
source hashes. These phase counts describe different inventories, not drift
inside one sealed phase.

The actual execution receipt is
`9bd00a8351ca0472bc9bfaeec21e7b317ec954f823071dd7fc72a21e3788e667`;
the owner result is
`84e78a2388710689f39285cd156affb9b3b13dc602490008a1ea1bf48faca59c`.
No core source, input PE, reference row or definition changed for this replay.
No historical malformed matrix was rerun. The shared-core positive work for
this increment is consequently two legal Producer calls, two legal Verifier
calls, two consumers and four target processes: twelve new-definition records
plus sixteen affected records. Those are 28 executions across fourteen
distinct definitions, of which only six are new.

The independently owned raw-result reader passed its first numbered invocation
with 11,461 passive checks over 761 assets; the final seal has 763, adding its
first report and notes. Final review SHA is
`dd7decabdd3ec86ffcbabdf8633591d9e47062123fa58551269e5d03a01e722e`.
It compared every retained CLR/casebook column, both complete generated row
arrays, all typed read records, event fields, cumulative snapshots, full public
descriptors, recipe components, 23 proof artifacts and exact loader edges. It
also checked the same-object witnesses within each generated runtime; it does
not claim that CLR and JavaScript share object identity. No workload was rerun.

The reviewer is independent of the affected driver/executor and the new
Runtime/consumer changes. That reviewer authored candidate-eight
Producer/Protocol and contributed earlier runtime/switch-proof work, so this
result review does not provide independent implementation review of those own
contributions. Two earlier inline inventory reads stopped on reader assumptions
about an integer pin-count field and an absent DiagnosticName property. Their
exact errors and corrections are retained separately; the numbered reader's
first pass, actual inputs and all five workload results were unchanged.

## 10. Corrections, stopped work and unverified boundaries

Two independent Producer source findings were closed before the first build.
The initial value-field gate allowed the entire raw access mask while inherited
mapping would lose PrivateScope fidelity; H2 limits this new finite path to the
six ordinary access levels. H3 adds direct layout dependencies to every Struct
synthetic Local/Capture and explicit ByValue Copy, including paths without a
physical Struct local in the caller. The fixed input has public fields and an
actual Struct local, so neither finding is a measured failure of this fixture.
Both former source sets and exact refinements are retained. They are not actual
false admissions or repaired target failures.

Two Runtime/consumer findings were likewise source-only. The Runtime now rejects
Struct descriptor arguments at both defined-type and context generic entrances,
matching the profile exclusion. The consumer refuses a non-null Struct Declare
initializer instead of inheriting a direct assignment with an unproved copy
boundary; the actual Producer emits Evaluate(Store). Verifier has the same
finite restriction. The v1/v2 snapshots and four added guard lines remain
preserved. No malformed input was executed to establish either finding.

Before executing the drivers, a source review strengthened the required-source
loader check to require exactly one ESM load with returned-source SHA equal to
disk SHA. The author also corrected an inherited preparation assumption that
the new native RESULT contained an `artifacts` property; the actual preparation
inherits the retained raw review's 430-asset list, including all 407 original
input pins. A prebuild reader separately expected a `passed` property on the
Verifier review, whose actual schema uses a status string. That reader failure
and consequent missing-gate error are retained. They occurred before any
compiler/workload invocation and caused no source or result rewriting.

The Runtime source reviewer retained a reader path/label mistake that compared
the v2 guard against the saved v1 diff filename; correcting the reader path
did not modify the source under review. The build/publication reviewer retained
two initial snapshot-path assumptions and used the actual preserved locations.
These are inspection/preparation issues, distinct from compiler diagnostics,
semantic rejection, emission failure or target failure.

The first generated owner checkpoint used the nonexistent public name
ExplicitCopyExpression in its summary. A separately sealed version 02 corrects
that noun to the actual public CopyExpression. It preserves all measured counts,
source/PE/C03/proof/output bytes and prior checkpoints. The current summary is
`05e67c52b251dc9bc47211abd4e04ae65f91976f7d67527f3271a16e805ea418`;
its 764-pin seal records the additional summaries and notes, without another
workload. The original native RESULT remains its historical checkpoint.

Four malformed-control ideas were discussed after the legal admission. The
platform screened and stopped their preparation. No candidate file was created,
no control Verifier call occurred, and no malformed input was emitted or run.
That activity remains stopped. There is no negative semantic result, false
admission or same-byte repair claim from those four ideas. This article records
the high-level status only; it does not provide their construction steps.

Remaining implementation/evidence limits include wider value layouts, other
field types, generic/readonly/byref-like values, struct constructors/static
storage, interface/virtual dispatch, boxing, general managed-reference
signatures/escapes, arbitrary value-flow joins, loops and handler-entry values
in the new physical value projection. Source-implemented by-value Struct
parameter/return copies are not exercised by the six definitions. No allocation,
GC or adversarial host-isolation guarantee follows from the target counters.

The wider C10 state-machine field shape, async builder/awaiter interfaces,
suspension/resumption and generated transport/read/cancellation/cleanup
composition are not implemented by this increment. The separately paused
[generic-lifetime work](runtime-generic-lifetime-round4.md) remains paused;
its constructor/constraint gaps are not repaired here. Native Full Stack
evidence and old value/array campaigns keep their original authority and
counts. No old matrix is relabeled as a new execution by this article.

## 11. Source and artifact identities

The following are local evidence identities, not uploaded CI artifacts or
runtime dependencies to fetch from this repository. Paths are relative to the
research root unless stated otherwise. Complete compiler response files,
source/reference lists and raw stage receipts remain with the execution record.
Their immutable bytes and the source/algorithm description above support
reconstruction without publishing generated programs, logs or binaries here.

| Role / local path | SHA-256 |
| --- | --- |
| Fixed fixture source: `switch-state-flow-next-01/FieldStateFixture.cs` | `f69245730a76975acc46f1049d69787992bbdd88d9f29f8f9f6e8a0188462c4c` |
| Ordinary CLR harness source: `switch-state-flow-next-01/NativeReference.cs` | `b5850bf4e2247644e8d261f01c3840259048eae7cd0146419e8653c544d42c00` |
| Original six case definitions: `switch-state-flow-next-01/cases.json` | `30e40aee8625a6d43929600f516b1d61cd23ae7e84242542612a0b51405823f3` |
| Actual import request: `switch-state-flow-next-01/generated-stage-01/request.json` | `44beaf1875796747cb3cc3cf6b03434fe2e9cdf0221a1a2623137c4eb3ffff00` |
| Input-stage native driver: `switch-state-flow-next-01/execute-native.py` | `245a6dec04311cdca32117f4dbda1aa81b7394f6b8bce4cb90d9f2053eabd2fe` |
| Fixture response file: `switch-state-flow-next-01/input-stage-01/fixture.rsp` | `b7f3f6647804993d65e02c76bd7f9d6c73da578e922744322e3e396bcc2ed3b7` |
| Reference response file: `switch-state-flow-next-01/input-stage-01/reference.rsp` | `2cb51ea2b9b49a680aa67de565144b615c4b4ffaf45ff2abb0352bd223df5cc7` |
| Fixed fixture PE: `switch-state-flow-next-01/input-stage-01/fixed-pe/FieldStateFixture.dll` | `9bf3e6437a1e04a2e9ec41658a4dff9f288a13142e3de976abaef519561e323f` |
| Actual passive metadata: `switch-state-flow-next-01/input-stage-01/metadata/metadata.json` | `2af776de9f4513fc22809cd473d955fdbe3e6325662def5e3746d6787c044bea` |
| Physical input gate: `switch-state-flow-next-01/input-stage-01/physical-gate.json` | `a3cfd30aefece04f3e44ad5645a2af8423e6dcc27ff7f0c08646426a3c6a243a` |
| Same-PE native observation: `switch-state-flow-next-01/input-stage-01/native/observed.json` | `775f3f81079c11188965c72caad6a3a508bf73e02c53944553d950f534ea54d0` |
| Input-stage execution: `switch-state-flow-next-01/input-stage-01/execution.json` | `718b6272fc552211716e19ce5b1bd1b66012e7ff421229f99c98c891426b2216` |
| Immutable native checkpoint: `switch-state-flow-next-01/RESULT.json` | `106b9555fe3db73356b9ebb744818cc444e0f88a6d54469ccb319fee00726334` |
| Independent native input readback: `reviews/switch-state-flow-input-01/raw-review-01.json` | `eecf7d8f45fea3e7ce699db9b3ed817621e9e3d742de4b1393734b892b21d583` |
| Source-only core bootstrap: `switch-state-flow-core-01/baseline.json` | `0c05dc8e3ce14eb0394e64facdb1cd657d4f42db36073df2003e4034ee06f8b4` |
| Final Producer/Protocol H3 source handoff: `switch-state-flow-core-01/producer/source-only-handoff-03.json` | `cc5f5e878cb075d75106bb6a666f2023c367236b59698dd7580450cdc52883de` |
| Final Runtime/consumer v2 handoff: `switch-state-flow-core-01/runtime-source-handoff-02.json` | `17effd7feae3fa9651c32ce175be651c7dcd2a7bc7542bfb20dfbbe81808d204` |
| Final Verifier H2 source handoff: `switch-state-flow-core-01/verifier/source-only-handoff-02.json` | `e89c345c3ac0551fc608c55a911911c158bb0cc9320c33236a2b00f18ec9d1d6` |
| Producer/Protocol independent source review: `reviews/switch-state-flow-producer-source-01/review.json` | `69a8f690e9967900e718ba09feeebdd79a8b2a881417577b03bc1601c5eb389b` |
| Runtime/consumer independent source review: `reviews/switch-state-flow-runtime-source-01/review.json` | `0d02ca9fa769a7396c0be2c2bf2f5a1f96a549508cfe30c0f0e5028fedd0068f` |
| Verifier independent source review: `reviews/switch-state-flow-verifier-source-01/review.json` | `65724feba9368883e2acd717d0dd9310db0743ed1fe43734469e0f3112904f73` |
| Driver independent source review: `reviews/switch-state-flow-driver-source-01/review.json` | `ddc0aba0cf85adbd16f9c972ba59ed8b6aecb6ded3a6879e5e19ce7fe025833e` |
| Retained prebuild reader failure: `switch-state-flow-core-01/prebuild-preparation-failure-01.json` | `982820f05a4986eb453adedd45ba173896de2f881d05aeeca855c0f83c412c11` |
| Actual three-component builds: `switch-state-flow-core-01/build-stage-01/execution.json` | `615879e0ac632d2bdb150c150bd7f64bbfe9915e39033ec48dd3c009776f6eef` |
| Protocol actual build closure: `switch-state-flow-core-01/build-stage-01/protocol.build-receipt.json` | `966f8304189f134e942d7f222d5cccd5d086c181ee878edc9620cf316caecf80` |
| Producer actual build closure: `switch-state-flow-core-01/build-stage-01/producer.build-receipt.json` | `63035d5e5709db0a40ddd834b0bc228b2e6a774543d27abddb43315288df61fc` |
| Verifier actual build closure: `switch-state-flow-core-01/build-stage-01/verifier.build-receipt.json` | `8b3102533c5b27a5927fa6b19d90d6788ed0c0ab49c1a337d254b143baf03da6` |
| Retained Producer compiler diagnostics: `switch-state-flow-core-01/build-stage-01/producer.stdout.txt` | `1fefdc753714a520d9483d8e3d7dc3a08b80c9de821d001080113b28a2e9e7a3` |
| Actual Protocol binary: `switch-state-flow-core-01/protocol/bin/Release/net11.0/Korda.Research.CoreRebuild.Protocol.dll` | `0f991c303fce6a8ce954d17cb40ec4f0bb2c537d1a14d795edd9dd56abdbcda9` |
| Actual Producer binary: `switch-state-flow-core-01/producer/bin/Release/net11.0/Producer.dll` | `0f39ea11f4396b530d7c5e8f36ffc45c6d3bf08f8dda27abe149fd49ca7cbb55` |
| Actual Verifier binary: `switch-state-flow-core-01/verifier/bin/Release/net11.0/Verifier.dll` | `36be1136c741b6182e6773c93eaca7ac1f9c244833e623475dede5ca70b14ed8` |
| Independent build/publication readback: `reviews/switch-state-flow-build-admission-01/review-01.json` | `6b86fcaf4de0371204a712cd859cd067bbd5d29437c6ec9509e1f9d852900c66` |
| Actual positive-stage receipt: `switch-state-flow-next-01/generated-stage-01/positive-execution.json` | `3be0ac5aadbff2b5c29f066e564cc71f5ac19d48b2c680a34313fe4903cf8b7b` |
| Accepted unchanged canonical: `switch-state-flow-next-01/generated-stage-01/verified-01/canonical.c03.json` | `df6e70538a1264b6163b56215d9f2e21d75bae6f55b390e957e8a11c5c31d1f7` |
| Actual accepted proof: `switch-state-flow-next-01/generated-stage-01/verified-01/proof.json` | `228c261c63f08f01fb960855b3379cbffa58a88a0aee2f94549e02f7193b7e1b` |
| Current static consumer source: `switch-state-flow-core-01/consumer.mjs` | `f440602a55c29cef40935a20071e5b0e31ddbd6a7a84bfb5d523c9bd32a07504` |
| Current Runtime template: `switch-state-flow-core-01/runtime-template.mjs` | `d91be1a98a78ad2b8fe805554efa8cfc3b2c46785b00ad07e9dc98b4ef20fa5d` |
| Actual generated driver: `switch-state-flow-next-01/generated-stage-01/execute-generated.py` | `1036d01fa3acd1339ec0292d26044691835293e4759b84921704ef17a1d84715` |
| Actual target host runner: `switch-state-flow-next-01/generated-stage-01/run-generated.mjs` | `86d5e6f84565ec821157269921dc7273b458e3d9112d7f806fa2e5f269b48281` |
| Pre-target counter-boundary addendum: `switch-state-flow-next-01/generated-stage-01/COUNTER-BOUNDARY-ADDENDUM-01.md` | `a140e704554f79d0e0106962457716d9ccef562681d3b07c860e21d52f30bea0` |
| Normal consumer/target execution: `switch-state-flow-next-01/generated-stage-01/normal-execution-01/execution.json` | `2284567bc0219a79622f8caa0d0e8996b361a7f7da90bd683a65c79d2559848e` |
| Seven-file publication manifest: `switch-state-flow-next-01/generated-stage-01/normal-execution-01/javascript/manifest.json` | `f3f151f757afae2b235ce2ad46f6d89b3c206e35fca73ce0cc1aa16cecda9fe2` |
| Ordinary fixture module: `switch-state-flow-next-01/generated-stage-01/normal-execution-01/javascript/module-000-6d638b3db9aa.mjs` | `b89fdb42fc740c178a80b894c8d4d1310ebeddf112ecb74067a4ceedf40c18a4` |
| Compact fixture module: `switch-state-flow-next-01/generated-stage-01/normal-execution-01/javascript/module-000-6d638b3db9aa.compact.mjs` | `d3037c3ee1f9a0b7e4eb21371eb79d84646d1c3cebbbbdb5225de465882b0da7` |
| Published Runtime: `switch-state-flow-next-01/generated-stage-01/normal-execution-01/javascript/runtime.mjs` | `e8ac7d7c6ece5dbe914f19f7e87a4f59c618577f59db5853d24fbbfa0051548e` |
| Ordinary observations: `switch-state-flow-next-01/generated-stage-01/normal-execution-01/ordinary.json` | `cbbd3383c7c76f4093aa148326dbe75ce9c15227cf4b438e944744656a7dbb65` |
| Compact observations: `switch-state-flow-next-01/generated-stage-01/normal-execution-01/compact.json` | `d0995680877daf78648d1cd8688c9934121af9f9a5413903807609e42ceabf14` |
| Generated independent first report: `reviews/switch-state-flow-generated-independent-01/review-attempt-01.json` | `8e08e4ca292375f65f9e4ffbdc70c9d495f8b9771c189bc8671dcb8aed1aaa6c` |
| Generated independent final report: `reviews/switch-state-flow-generated-independent-01/review.json` | `e3c673b4cd3b7edd176cad1280480c2f8cfbfe936d981b8b8aa5bc9bead1cf5f` |
| Generated independent notes: `reviews/switch-state-flow-generated-independent-01/NOTES.md` | `b657bb09f54b0d369c689bc16dec77776f4d6f223a3bcb13f161727a05180ffe` |
| Preserved first generated owner checkpoint: `switch-state-flow-next-01/GENERATED-RESULT.json` | `0e34b84cc0fabf8052ed3719d3288c851634c671e40a44c0ff1cd5dfca340190` |
| Preserved first generated owner seal: `switch-state-flow-next-01/GENERATED-FINAL-SEAL.json` | `b380ef27a164c6bcbc52595fed10a1b9ba8efd1b9f69f462c50e234627bfb48d` |
| Current generated owner summary, name correction only: `switch-state-flow-next-01/GENERATED-RESULT-02.json` | `05e67c52b251dc9bc47211abd4e04ae65f91976f7d67527f3271a16e805ea418` |
| Current generated owner notes: `switch-state-flow-next-01/GENERATED-NOTES-02.md` | `cbfcd06e453146ae835857ec6eba52f95973f036e8d9b5e7452c0739757216ce` |
| Current generated owner 764-pin seal: `switch-state-flow-next-01/GENERATED-FINAL-SEAL-02.json` | `50e0e5654e24c8e05673aa94e1a939321b9ea1b926f5a092e61fa4ae520d2320` |
| Reused old-eight fixed PE: `switch-eh-next-01/input-stage-01/fixed-pe/SwitchEhFixture.dll` | `9ac265c51db7f08189ea87993ad75ab8147db16dfe255ccd831c2b28c3a6c3ad` |
| Unchanged old-eight definitions: `switch-eh-next-01/cases.json` | `aeea009fa4632865269cdd4d57fe518a9f2c9082ca01d8d4fc865450fbf67c39` |
| Retained old-eight same-PE CLR rows: `switch-eh-next-01/input-stage-01/native/observed.json` | `8f9cdfef38b5faae5fe207dcaa59d21b634c2abca12e9e69be280ff341b15872` |
| Fresh-scope affected request: `switch-eh-affected-core8-01/request.json` | `a98b92c62f08ee81fc7cc0e27b51799db8fbce1e2c71f41b5edc96a56e7fddb6` |
| Actual affected five-stage receipt: `switch-eh-affected-core8-01/attempt-01/execution.json` | `9bd00a8351ca0472bc9bfaeec21e7b317ec954f823071dd7fc72a21e3788e667` |
| Fresh affected accepted canonical: `switch-eh-affected-core8-01/attempt-01/verified-01/canonical.c03.json` | `f491c3d7e63b773ead960a20cb29f87bc3999887f7a7fa2825ec3e987f4b9e99` |
| Fresh affected actual proof: `switch-eh-affected-core8-01/attempt-01/verified-01/proof.json` | `c25564adcd2abc30d50dced56d5d5496acc7a261ca954f4cac78eef436429d4d` |
| Affected publication manifest: `switch-eh-affected-core8-01/attempt-01/javascript/manifest.json` | `abd3b864221ed7b431c978c47cdd16b201c7dc40f3a155fdfae29883c6cf54e7` |
| Affected ordinary raw observations: `switch-eh-affected-core8-01/attempt-01/ordinary.json` | `87818a5d29e3c7c057d8392aa72decac5bcbbeb1029dada9477787b5794be7a5` |
| Affected compact raw observations: `switch-eh-affected-core8-01/attempt-01/compact.json` | `63a62dda0d8e9025cff34cca1aab8c757cecaac2a3691a76dabbb78014d57740` |
| Affected owner result: `switch-eh-affected-core8-01/RESULT.json` | `84e78a2388710689f39285cd156affb9b3b13dc602490008a1ea1bf48faca59c` |
| Affected owner notes: `switch-eh-affected-core8-01/NOTES.md` | `111a374292f8d69234dd8f4334563c14f26703bd4b2586d38481710efef728d0` |
| Affected owner 751-pin seal: `switch-eh-affected-core8-01/FINAL-SEAL.json` | `6c858781007ee59b34d4b4542ae6ceebeab9e8acee3f5cd8717f7338ca224aca` |
| Affected independent first raw review: `reviews/switch-eh-affected-core8-independent-01/review-attempt-01.json` | `c8ddaa1cfd78987fc72d45185fb8e966099736f846a92e91f7685789c088e66f` |
| Affected independent final review: `reviews/switch-eh-affected-core8-independent-01/review.json` | `dd7decabdd3ec86ffcbabdf8633591d9e47062123fa58551269e5d03a01e722e` |
| Affected independent review notes: `reviews/switch-eh-affected-core8-independent-01/NOTES.md` | `9e08731176d95175a544aafabe2a86d5e63f9ed5682d7fcba60ee27e0b29ce68` |
| Retained affected passive inventory errors: `reviews/switch-eh-affected-core8-independent-01/EXPLORATORY-READS.md` | `81cfa1a56777b677a355fcd82d85e58dd2d81fbd6c3f998728aaf13e4b35fa18` |
| Article author legal-evidence readback: `publications/r4u-preparation/legal-evidence-readback.json` | `c618172e1eae369e34b79619718ea8fe5c569e6974058efcacdcd391e59f6b9d` |
| Article author current-summary/affected readback: `publications/r4u-preparation/legal-addenda-readback.json` | `0250bccc9f7f0be127b1876bf0e874a5079ead2760e3b3fa5c56f4bf9b36341a` |
| Recorded commands and full compiler closure: `publications/r4u-preparation/actual-reproduction.json` | `48d0bbe5c7f195d1e9151613197dd859f42456feac9222852e19f7ae6bff481a` |
| Recorded separate affected commands: `publications/r4u-preparation/affected-reproduction.json` | `b491b8d1cb22feb53889c55c61d3e4d4505ca0938b1635b4a7a36510f23bd55d` |

The article assembly's passive evidence report is an author check, explicitly
not an independent Verifier review. It checked the existing legal artifacts and
commands; it ran no compiler, Producer, Verifier, metadata executable, reference,
consumer or target. The independently owned reviews in Section 8 retain their
own distinct scopes and author disclosures.

## Appendix A. Complete actual fixture source

The following fence is byte-for-byte `FieldStateFixture.cs`.

```csharp
using System;

namespace SwitchStateFlowNext01;

// A new nongeneric value-receiver input. The captured selector crosses a real
// protected-region boundary and must survive a write to its originating field.
public struct CapturedState
{
    public int State;
    public int Shadow;

    public int Dispatch()
    {
        FieldStateFixture.DispatchCalls++;
        int selected = State;
        try
        {
            State = Shadow;
            switch (selected)
            {
                case 0:
                    FieldStateFixture.LastRoute = 1;
                    FieldStateFixture.Trace = FieldStateFixture.Trace * 10 + 1;
                    return 100;
                case 1:
                case 2:
                    FieldStateFixture.LastRoute = 2;
                    FieldStateFixture.Trace = FieldStateFixture.Trace * 10 + 2;
                    return 200;
                case 3:
                    FieldStateFixture.LastRoute = 3;
                    FieldStateFixture.Trace = FieldStateFixture.Trace * 10 + 3;
                    return 300;
                default:
                    FieldStateFixture.LastRoute = 4;
                    FieldStateFixture.Trace = FieldStateFixture.Trace * 10 + 4;
                    return 400 + selected;
            }
        }
        finally
        {
            FieldStateFixture.FinallyCalls++;
            FieldStateFixture.Trace = FieldStateFixture.Trace * 10 + 9;
        }
    }
}

public static class FieldStateFixture
{
    public static int First;
    public static int Second;
    public static int StateAfterFirst;
    public static int StateAfterSecond;
    public static int DispatchCalls;
    public static int FinallyCalls;
    public static int Trace;
    public static int LastRoute;

    public static int Run(int state, int replacement)
    {
        First = 0;
        Second = 0;
        StateAfterFirst = 0;
        StateAfterSecond = 0;
        DispatchCalls = 0;
        FinallyCalls = 0;
        Trace = 0;
        LastRoute = 0;
        CapturedState machine = default;
        machine.State = state;
        machine.Shadow = replacement;
        First = machine.Dispatch();
        StateAfterFirst = machine.State;
        Second = machine.Dispatch();
        StateAfterSecond = machine.State;
        return First * 1000 + Second;
    }
}
```

## Appendix B. Complete ordinary CLR reference harness

The following fence is byte-for-byte `NativeReference.cs`. It is outside the
imported fixture closure.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Reflection;
using System.Security.Cryptography;
using System.Text.Json;

namespace SwitchStateFlowNativeReference;

// Ordinary same-PE CLR reference; it observes its own eight static scalar fields.
public static class NativeReference
{
    private static string Hash(string file) => Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(file))).ToLowerInvariant();

    public static int Main(string[] args)
    {
        if (args.Length != 3) throw new ArgumentException("fixed PE, cases and fresh output path required");
        string pe = Path.GetFullPath(args[0]), casesPath = Path.GetFullPath(args[1]), output = Path.GetFullPath(args[2]);
        if (File.Exists(output)) throw new IOException("Refuse to replace an observation");
        using JsonDocument cases = JsonDocument.Parse(File.ReadAllBytes(casesPath));
        Assembly assembly = Assembly.LoadFrom(pe);
        if (!StringComparer.Ordinal.Equals(Path.GetFullPath(assembly.Location), pe)) throw new InvalidOperationException("Unexpected fixture load path");
        Type type = assembly.GetType("SwitchStateFlowNext01.FieldStateFixture", true)!;
        MethodInfo run = type.GetMethod("Run", BindingFlags.Public | BindingFlags.Static, null, new[] { typeof(int), typeof(int) }, null)!;
        if (run.ReturnType != typeof(int)) throw new InvalidOperationException("Unexpected root signature");
        FieldInfo[] fields = type.GetFields(BindingFlags.Public | BindingFlags.Static | BindingFlags.DeclaredOnly).OrderBy(x => x.Name, StringComparer.Ordinal).ToArray();
        string[] names = { "First", "Second", "StateAfterFirst", "StateAfterSecond", "DispatchCalls", "FinallyCalls", "Trace", "LastRoute" };
        if (fields.Length != 8 || fields.Any(f => f.FieldType != typeof(int)) || !fields.Select(x => x.Name).SequenceEqual(names.OrderBy(x => x, StringComparer.Ordinal)))
            throw new InvalidOperationException("Expected exact eight Int32 own fields");
        var rows = new List<object>();
        var checks = new List<object>();
        int failed = 0, rootCalls = 0, reads = 0;
        void Check(string label, bool condition)
        {
            checks.Add(new { Check = label, Passed = condition });
            if (!condition) failed++;
        }
        foreach (JsonElement entry in cases.RootElement.GetProperty("Cases").EnumerateArray())
        {
            string id = entry.GetProperty("Id").GetString()!;
            int state = entry.GetProperty("State").GetInt32(), replacement = entry.GetProperty("Replacement").GetInt32();
            int? returned = null;
            Exception? escaped = null;
            rootCalls++;
            try { returned = (int)run.Invoke(null, new object[] { state, replacement })!; }
            catch (TargetInvocationException error) { escaped = error.InnerException ?? error; }
            var scalars = new Dictionary<string, int>(StringComparer.Ordinal);
            foreach (FieldInfo field in fields)
            {
                scalars.Add(field.Name, (int)field.GetValue(null)!);
                reads++;
            }
            Check(id + "/no escaped root exception", escaped is null);
            Check(id + "/return", returned == entry.GetProperty("Return").GetInt32());
            foreach (JsonProperty property in entry.GetProperty("Fields").EnumerateObject())
                Check(id + "/" + property.Name, scalars.TryGetValue(property.Name, out int actual) && actual == property.Value.GetInt32());
            rows.Add(new { Id = id, State = state, Replacement = replacement, Return = returned, Fields = scalars,
                EscapedRootException = escaped is null ? null : new { Type = escaped.GetType().FullName, escaped.Message },
                OwnFieldReads = fields.Length });
        }
        var report = new
        {
            Identity = "switch-state-flow-next-01/same-fixed-pe-clr-reference/1",
            Passed = failed == 0, Checks = checks.Count, FailedChecks = failed, Rows = rows, CheckDetails = checks,
            ActualReferenceProcesses = 1, ActualRootCalls = rootCalls, HostOwnFieldReads = reads,
            Fixture = new { Path = pe, Sha256 = Hash(pe), Mvid = assembly.ManifestModule.ModuleVersionId.ToString(),
                RootToken = "0x" + run.MetadataToken.ToString("x8"), RootIlSha256 = Convert.ToHexString(SHA256.HashData(run.GetMethodBody()!.GetILAsByteArray()!)).ToLowerInvariant() },
            Cases = new { Path = casesPath, Sha256 = Hash(casesPath) },
            Runtime = new { Environment.Version, CoreLib = typeof(object).Assembly.Location, CoreLibSha256 = Hash(typeof(object).Assembly.Location) },
            GeneratedTargets = 0, ProducerInvocations = 0, VerifierInvocations = 0,
            Boundary = "Actual ordinary CLR roots on one fixed PE; eight own-field reads per root. Internal Dispatch counts are explicit fixture fields, not runtime body-entry instrumentation. No generated, async, BCL or GC acceptance."
        };
        File.WriteAllText(output, JsonSerializer.Serialize(report, new JsonSerializerOptions { WriteIndented = true }) + "\n");
        Console.WriteLine(JsonSerializer.Serialize(new { report.Passed, report.Checks, report.ActualRootCalls, report.HostOwnFieldReads, FixtureSha256 = Hash(pe) }));
        return failed == 0 ? 0 : 1;
    }
}
```

## Appendix C. Complete cases and import request

The first fence is the original `cases.json`, sealed before compilation.

```json
{
  "Identity": "switch-state-flow-next-01/precompiled-six-definitions/1",
  "Purpose": "Actual value-receiver field capture before protected-region entry, preserved through a field write and a second call on the same storage location.",
  "Cases": [
    {
      "Id": "ST00",
      "State": 0,
      "Replacement": 3,
      "Return": 100300,
      "Fields": {
        "First": 100,
        "Second": 300,
        "StateAfterFirst": 3,
        "StateAfterSecond": 3,
        "DispatchCalls": 2,
        "FinallyCalls": 2,
        "Trace": 1939,
        "LastRoute": 3
      }
    },
    {
      "Id": "ST01",
      "State": 1,
      "Replacement": -1,
      "Return": 200399,
      "Fields": {
        "First": 200,
        "Second": 399,
        "StateAfterFirst": -1,
        "StateAfterSecond": -1,
        "DispatchCalls": 2,
        "FinallyCalls": 2,
        "Trace": 2949,
        "LastRoute": 4
      }
    },
    {
      "Id": "ST02",
      "State": 2,
      "Replacement": 0,
      "Return": 200100,
      "Fields": {
        "First": 200,
        "Second": 100,
        "StateAfterFirst": 0,
        "StateAfterSecond": 0,
        "DispatchCalls": 2,
        "FinallyCalls": 2,
        "Trace": 2919,
        "LastRoute": 1
      }
    },
    {
      "Id": "ST03",
      "State": 3,
      "Replacement": 2,
      "Return": 300200,
      "Fields": {
        "First": 300,
        "Second": 200,
        "StateAfterFirst": 2,
        "StateAfterSecond": 2,
        "DispatchCalls": 2,
        "FinallyCalls": 2,
        "Trace": 3929,
        "LastRoute": 2
      }
    },
    {
      "Id": "ST04",
      "State": -1,
      "Replacement": 1,
      "Return": 399200,
      "Fields": {
        "First": 399,
        "Second": 200,
        "StateAfterFirst": 1,
        "StateAfterSecond": 1,
        "DispatchCalls": 2,
        "FinallyCalls": 2,
        "Trace": 4929,
        "LastRoute": 2
      }
    },
    {
      "Id": "ST05",
      "State": 4,
      "Replacement": 0,
      "Return": 404100,
      "Fields": {
        "First": 404,
        "Second": 100,
        "StateAfterFirst": 0,
        "StateAfterSecond": 0,
        "DispatchCalls": 2,
        "FinallyCalls": 2,
        "Trace": 4919,
        "LastRoute": 1
      }
    }
  ],
  "Boundary": "These are new expected rows sealed before compilation, not observed results or async/C10 acceptance."
}
```

The second fence is the actual `request.json` consumed by the successful
Producer. `Builds=[]` reuses the one fixed input PE.

```json
{
  "Profile": "switch-state-flow-01-values",
  "Scope": "switch-state-flow-next-01",
  "Builds": [],
  "Assemblies": [
    "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/input-stage-01/fixed-pe/FieldStateFixture.dll"
  ],
  "Roots": [
    {
      "Name": "Run",
      "Assembly": "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/input-stage-01/fixed-pe/FieldStateFixture.dll",
      "Type": "SwitchStateFlowNext01.FieldStateFixture",
      "Method": "Run",
      "Parameters": [
        "System.Int32",
        "System.Int32"
      ],
      "Returns": "System.Int32"
    }
  ]
}
```

## Appendix D. Actual command argument vectors

These are recorded successful commands, not claims of additional execution.
The response files name every source and reference, their hashes are preserved
in the reproduction record, and existing output directories were never reused
to conceal an earlier attempt.

The first array contains twelve recorded commands for the six new definitions:
four input/reference operations, three component compilations and five legal
publication/target operations. The separate affected array contains its five
legal publication/target commands and reuses the old PE/reference. The three
build-driver argument vectors are parents of the recorded three compiler calls,
not three extra builds. Article assembly executes none of these commands.

```json
{
  "actualNewDefinitionStageCommands": [
    {
      "label": "01-compile-fixture",
      "argv": [
        "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
        "/workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll",
        "-noconfig",
        "@/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/input-stage-01/fixture.rsp"
      ],
      "exitCode": 0
    },
    {
      "label": "02-read-physical-pe",
      "argv": [
        "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
        "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/metadata-02/StaticMetadata.dll",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/input-stage-01/fixed-pe/FieldStateFixture.dll",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/input-stage-01/metadata/metadata.json"
      ],
      "exitCode": 0
    },
    {
      "label": "03-compile-reference-harness",
      "argv": [
        "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
        "/workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll",
        "-noconfig",
        "@/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/input-stage-01/reference.rsp"
      ],
      "exitCode": 0
    },
    {
      "label": "04-run-same-pe-clr",
      "argv": [
        "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/input-stage-01/reference/NativeReference.dll",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/input-stage-01/fixed-pe/FieldStateFixture.dll",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/cases.json",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/input-stage-01/native/observed.json"
      ],
      "exitCode": 0
    },
    {
      "label": "core-protocol-csc",
      "argv": [
        "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
        "/workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll",
        "/noconfig",
        "@/workspace/scratch/fb50e887a06b/research/switch-state-flow-core-01/protocol/compile.rsp"
      ],
      "exitCode": 0
    },
    {
      "label": "core-producer-csc",
      "argv": [
        "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
        "/workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll",
        "/noconfig",
        "@/workspace/scratch/fb50e887a06b/research/switch-state-flow-core-01/producer/compile.rsp"
      ],
      "exitCode": 0
    },
    {
      "label": "core-verifier-csc",
      "argv": [
        "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
        "/workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll",
        "/noconfig",
        "@/workspace/scratch/fb50e887a06b/research/switch-state-flow-core-01/verifier/compile.rsp"
      ],
      "exitCode": 0
    },
    {
      "label": "01-producer",
      "argv": [
        "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-core-01/producer/bin/Release/net11.0/Producer.dll",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/generated-stage-01/request.json",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/generated-stage-01/import-01"
      ],
      "exitCode": 0
    },
    {
      "label": "02-verifier",
      "argv": [
        "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-core-01/verifier/bin/Release/net11.0/Verifier.dll",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/generated-stage-01/import-01/canonical.json",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/generated-stage-01/verified-01"
      ],
      "exitCode": 0
    },
    {
      "label": "01-consumer",
      "argv": [
        "/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node",
        "--experimental-loader",
        "/workspace/scratch/fb50e887a06b/research/native-callable-affected-01/execution/capture-loader.mjs",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-core-01/consumer.mjs",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/generated-stage-01/verified-01/canonical.c03.json",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/generated-stage-01/normal-execution-01/javascript",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/generated-stage-01/verified-01/proof.json"
      ],
      "exitCode": 0
    },
    {
      "label": "ordinary",
      "argv": [
        "/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node",
        "--experimental-loader",
        "/workspace/scratch/fb50e887a06b/research/native-callable-affected-01/execution/capture-loader.mjs",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/generated-stage-01/run-generated.mjs",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/generated-stage-01/normal-execution-01/javascript/manifest.json",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/generated-stage-01/verified-01/canonical.c03.json",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/generated-stage-01/verified-01/proof.json",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/cases.json",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/input-stage-01/native/observed.json",
        "ordinary",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/generated-stage-01/normal-execution-01/ordinary.json"
      ],
      "exitCode": 0
    },
    {
      "label": "compact",
      "argv": [
        "/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node",
        "--experimental-loader",
        "/workspace/scratch/fb50e887a06b/research/native-callable-affected-01/execution/capture-loader.mjs",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/generated-stage-01/run-generated.mjs",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/generated-stage-01/normal-execution-01/javascript/manifest.json",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/generated-stage-01/verified-01/canonical.c03.json",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/generated-stage-01/verified-01/proof.json",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/cases.json",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/input-stage-01/native/observed.json",
        "compact",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-next-01/generated-stage-01/normal-execution-01/compact.json"
      ],
      "exitCode": 0
    }
  ],
  "separateAffectedStageCommands": [
    {
      "label": "01-producer",
      "argv": [
        "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-core-01/producer/bin/Release/net11.0/Producer.dll",
        "/workspace/scratch/fb50e887a06b/research/switch-eh-affected-core8-01/request.json",
        "/workspace/scratch/fb50e887a06b/research/switch-eh-affected-core8-01/attempt-01/import-01"
      ],
      "exitCode": 0
    },
    {
      "label": "02-verifier",
      "argv": [
        "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-core-01/verifier/bin/Release/net11.0/Verifier.dll",
        "/workspace/scratch/fb50e887a06b/research/switch-eh-affected-core8-01/attempt-01/import-01/canonical.json",
        "/workspace/scratch/fb50e887a06b/research/switch-eh-affected-core8-01/attempt-01/verified-01"
      ],
      "exitCode": 0
    },
    {
      "label": "03-consumer",
      "argv": [
        "/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node",
        "--experimental-loader",
        "/workspace/scratch/fb50e887a06b/research/native-callable-affected-01/execution/capture-loader.mjs",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-core-01/consumer.mjs",
        "/workspace/scratch/fb50e887a06b/research/switch-eh-affected-core8-01/attempt-01/verified-01/canonical.c03.json",
        "/workspace/scratch/fb50e887a06b/research/switch-eh-affected-core8-01/attempt-01/javascript",
        "/workspace/scratch/fb50e887a06b/research/switch-eh-affected-core8-01/attempt-01/verified-01/proof.json"
      ],
      "exitCode": 0
    },
    {
      "label": "ordinary",
      "argv": [
        "/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node",
        "--experimental-loader",
        "/workspace/scratch/fb50e887a06b/research/native-callable-affected-01/execution/capture-loader.mjs",
        "/workspace/scratch/fb50e887a06b/research/switch-eh-affected-core8-01/run-generated.mjs",
        "/workspace/scratch/fb50e887a06b/research/switch-eh-affected-core8-01/attempt-01/javascript/manifest.json",
        "/workspace/scratch/fb50e887a06b/research/switch-eh-affected-core8-01/attempt-01/verified-01/canonical.c03.json",
        "/workspace/scratch/fb50e887a06b/research/switch-eh-affected-core8-01/attempt-01/verified-01/proof.json",
        "/workspace/scratch/fb50e887a06b/research/switch-eh-next-01/cases.json",
        "/workspace/scratch/fb50e887a06b/research/switch-eh-next-01/input-stage-01/native/observed.json",
        "ordinary",
        "/workspace/scratch/fb50e887a06b/research/switch-eh-affected-core8-01/attempt-01/ordinary.json"
      ],
      "exitCode": 0
    },
    {
      "label": "compact",
      "argv": [
        "/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node",
        "--experimental-loader",
        "/workspace/scratch/fb50e887a06b/research/native-callable-affected-01/execution/capture-loader.mjs",
        "/workspace/scratch/fb50e887a06b/research/switch-eh-affected-core8-01/run-generated.mjs",
        "/workspace/scratch/fb50e887a06b/research/switch-eh-affected-core8-01/attempt-01/javascript/manifest.json",
        "/workspace/scratch/fb50e887a06b/research/switch-eh-affected-core8-01/attempt-01/verified-01/canonical.c03.json",
        "/workspace/scratch/fb50e887a06b/research/switch-eh-affected-core8-01/attempt-01/verified-01/proof.json",
        "/workspace/scratch/fb50e887a06b/research/switch-eh-next-01/cases.json",
        "/workspace/scratch/fb50e887a06b/research/switch-eh-next-01/input-stage-01/native/observed.json",
        "compact",
        "/workspace/scratch/fb50e887a06b/research/switch-eh-affected-core8-01/attempt-01/compact.json"
      ],
      "exitCode": 0
    }
  ],
  "threeBuildDriverCommands": [
    {
      "component": "protocol",
      "argv": [
        "/opt/codex/runtimes/codex-primary-runtime/dependencies/python/bin/python3",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-core-01/protocol/build-local.py"
      ],
      "exitCode": 0
    },
    {
      "component": "producer",
      "argv": [
        "/opt/codex/runtimes/codex-primary-runtime/dependencies/python/bin/python3",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-core-01/producer/build-local.py"
      ],
      "exitCode": 0
    },
    {
      "component": "verifier",
      "argv": [
        "/opt/codex/runtimes/codex-primary-runtime/dependencies/python/bin/python3",
        "/workspace/scratch/fb50e887a06b/research/switch-state-flow-core-01/verifier/build-local.py"
      ],
      "exitCode": 0
    }
  ],
  "boundary": "Recorded commands only. This passive article preparation executes none of them. Existing result directories remain immutable.",
  "affectedBoundary": "Five legal publication/target commands. Original fixed PE and CLR rows reused; fresh scope and actual current-core canonical. Zero new definitions, fixture builds or CLR replays."
}
```
