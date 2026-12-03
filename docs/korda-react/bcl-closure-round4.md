# BCL round four: exact body resolution and automatic IL reuse

## Result and scope

The new resolver joins all **11,076 selected declarations and 1,544 associated
accessors** to the actual .NET 11 reference and implementation metadata. Its
12,620 target entries retain the original 206 types and B01–B34 scope. The body
scan discovers **30,762 MethodDefs**, one runtime array-constructor pseudo member,
**4,332 type definitions** and **380,720 reason edges** across forty actual runtime
modules. No selected join or decoded metadata-token dependency is unresolved.
This is a definition-level static graph. Virtual dispatch, runtime synthesis,
host capabilities and closed generic propagation still require admission.

Two new bounded publications execute **64 original CoreLib MethodDefs** through
the shared public C03 producer, independent verifier and static JavaScript
consumer: twelve BitOperations members with 702 requests, and 52 scalar members
with 2,508 requests. Native .NET, ordinary JavaScript and compact JavaScript
agree on all 3,210 request records. Independent instrumentation observes both
outcomes at all sixteen generated conditional sites. No JavaScript implementation
of these BCL APIs was authored, and no runtime IL interpreter executes their bodies.

A later [affected replay after value and location changes](#affected-replay-after-value-and-location-changes)
freshly executes these same 64 MethodDefs and 3,210 requests with the new frozen
shared core. It adds no new member coverage and preserves the first publication's
identities and branch-instrumentation evidence separately.

Read this with [the target ledger](bcl-members.md),
[source provenance](dotnet-sources.md), [round-three implementation](bcl-implementation-round3.md),
[public C03](public-contracts-core.md) and [runtime semantics](runtime-semantics.md).
The new publications do not replay Dictionary's 434, Queue/Stack's 412 or HashSet's
158 requests. Their historical evidence remains separate. Product tasks remain
planned candidates; these experiments do not authorize product implementation.

## Fixed inputs and identities

The execution host is Linux x64, SDK **11.0.100**, runtime **11.0.0**, with the
SDK's installed `Microsoft.NETCore.App.Ref/11.0.0/ref/net11.0` and actual
`shared/Microsoft.NETCore.App/11.0.0` implementation files. Twenty-seven reference
assemblies participate in the selected-type join; forty runtime modules occur
in the resulting graph. These counts are separate from the earlier census of
176 reference DLLs. The source family remains Runtime
[`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`](https://github.com/dotnet/runtime/tree/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries).
Direct IL evidence identifies the installed binary revision. A source-tree pin
alone does not prove that a locally installed binary was built from that tree.

| Input | Actual identity or revision |
|---|---|
| Reference facade for the 64 executed members | `System.Runtime, Version=11.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a` |
| Reference `System.Runtime.dll` SHA-256 | `4d0bd7f69338e987d460b97733327af1de61f8402c81a447d01cbdbaaa7bc8fc` |
| Implementation assembly for the 64 members | `System.Private.CoreLib, Version=11.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e` |
| Implementation module | `System.Private.CoreLib.dll` |
| CoreLib SHA-256 | `44c059630500c14dff53fea4d8f9fa7b52bc4a2311787ec04d9ec631cfdf1974` |
| CoreLib MVID | `c12b3b25-0721-492f-92ae-ae6f3dce20c4` |
| Public contracts | 807 public declarations in the shared `Korda.JavaScript.Contracts` assembly |
| Contracts SHA-256 | `4ce13a70956f425e6f1a837f7a27c11c2354d647bd594f95b1a663b956ba10c3` |

The runtime version string is not a substitute for a declaration's facade,
implementation assembly, module or revision. MVID and content hash are revision
data; they do not replace managed identity. The same rule applies to native-sized
values: the demonstrated profile is explicitly 64-bit and establishes no 32-bit
native-integer behavior.

### Canonical join

Use a structured tuple or a length-prefixed encoding throughout. The shared C03
encoding counts UTF-16 code units: `Frame(s) = length(s) + ":" + s`, and
`Tuple(tag, items) = tag + count(items) + ":" + concat(Frame(item))`. A module key
contains load scope, assembly name/version/culture/public-key token and module
name. A symbol key contains that module and the canonical declaration. Embedded
delimiters and astral characters are boundary controls, not assumptions about
well-behaved display names.

The resolver performs the following operations in order:

1. Parse every existing family packet's actual declaration and accessor code spans.
   Keep family, declaring reference assembly, type, row and exact documentation ID.
   Load the actual reference assemblies through `MetadataLoadContext`, and verify
   requested assembly identities after binding. Documentation IDs locate candidates;
   they are not the complete overload key. In particular, ordinary IL methods can
   differ only by return type while sharing a C# documentation ID.
2. Follow the real facade/type-forward relationship into implementation metadata.
   Preserve both identities and both file revisions. **152 of 206 selected types**
   are forwarded. Do not replace a facade by an assembly with a similar simple name.
   The observed runtime can return loaded CoreLib 11.0.0.0 when `Assembly.Load` is
   asked for CoreLib 99.0.0.0; explicit full-identity validation is therefore required.
3. Match declaring definition, method name and generic arity, recursive parameter
   and return types, generic binder kind/ordinal, byref/pointer/array shape,
   required/optional modifiers and calling convention. Compare parameter in/out
   metadata as part of the reference-to-implementation check. Retain original
   reference and implementation tokens and raw signature blobs as provenance;
   raw blobs from different modules cannot be compared as if their token spaces
   were identical. Nullable/scoped/default metadata remains a separate contract
   obligation rather than being erased by a display-signature key.
4. Resolve an implementation member absent from the corresponding runtime type by
   walking each ancestor with declared-only members, choosing the nearest matching
   signature. The scan finds **120 inherited target entries**. Flattened reflection
   can conflate a nearer `newslot` with an older same-signature declaration:
   `TypeBuilder.get_Module` must resolve to abstract `System.Type.get_Module`, not
   concrete `MemberInfo.get_Module`.
5. Record **61 implicit value-type default constructors** as zero-initialization
   synthesis with no MethodDef token. Preserve an explicit parameterless struct
   constructor as a real body. Runtime `String[,].ctor(Int32,Int32)` is a separate
   array-constructor synthesis: its pseudo token `0x06000000` has a zero row ID and
   must not inflate the MethodDef count.
6. For generic definitions, normalize runtime reflection's self-instantiation and
   the reference reader's equivalent TypeSpec without dropping type arguments.
   Distinguish type `!0` from method `!!0`, and SZ arrays from rank-one MD arrays.
   A closed call keeps its closed type/method arguments separately from the open
   definition's canonical identity.

The [C# documentation-ID rules](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/documentation-comments)
explain the source index format. Actual token resolution uses
[`Module.ResolveMethod` with generic context](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.module.resolvemethod?view=net-10.0)
and the corresponding type/field/member APIs; matching a printed method name is
never an implementation-selection rule.

## Static dependency algorithm and measured graph

The temporary scanner maintains a MethodDef work queue and a type-definition
work queue. Every dependency records its source, reason, IL offset where present,
original token/table, target definition and contextual target signature. The
definition queue avoids repeatedly scanning the same body while preserving each
call site's constructed context. This quotient does **not** perform the product
linker's closed-context fixed point.

For each method, record declaring type, return and parameters, custom modifiers,
generic-method constraints, locals including pinned locals, EH catch types and
the actual IL body hash. Decode every instruction by its real operand form.
Resolve `call`, `callvirt`, `newobj`, function-address, field, type and `ldtoken`
operands with the method's declaring-type and method generic contexts. Preserve
MethodDef, MemberRef, MethodSpec and TypeSpec distinctions. Record static-field
initializer edges and conservative declaring-type initializer edges; an edge is
not a claim that initialization occurred during an execution.

For each type, retain its base, interfaces, declared field types and modifiers,
generic constraints, value/byref-like flags and layout metadata. Structural
metadata references also receive reason edges. The last review added method
constraints and modifier dependencies that had initially appeared only inside
signature keys. Twenty-two `calli` sites decode their StandAloneSig, including
calling convention, return/parameter types, custom modifiers, array bounds,
pointer and function-pointer shape. Their actual target and host policy remain
explicit obligations.

| Route in the body graph | Entries | Admission meaning |
|---|---:|---|
| Managed IL body | 28,093 | Body exists; target semantics and transitive admission still required |
| Managed IL with an intrinsic marker | 1,329 | Inspect the actual fallback and its dependencies; marker alone neither rejects nor admits it |
| Abstract/interface slot | 699 | Requires concrete closed runtime-type dispatch and retained implementations |
| InternalCall | 139 | Requires the named runtime implementation or a specified semantic lowering |
| P/Invoke | 397 | Requires an explicit native/host capability and ABI |
| Runtime-supplied method | 100 | Requires runtime synthesis; no managed body is inferred |
| UnsafeAccessor runtime synthesis | 5 | Requires exact target binding plus target-runtime synthesis policy |
| Array-constructor synthesis | 1 | Runtime array shape/allocation semantics; no actual MethodDef row |
| **Total** | **30,763** | **30,762 real MethodDefs plus one pseudo member** |

The selected 12,620 target entries have a different distribution: 9,754 managed
methods, 777 managed methods with intrinsic markers, 58 InternalCalls, 190
abstract slots, sixteen runtime-supplied methods, 61 synthesized defaults,
1,319 property declarations, 439 fields and six event declarations. Properties,
fields and events are not method-body counts; their linked accessors remain
separate target entries. Zero scan errors means the recorded static graph was
decoded successfully. It does not mean forty complete assemblies became portable.

### Runtime synthesis revealed by the graph

Treating every body-less extern as an unavailable algorithm misses actual runtime
protocols. The five observed UnsafeAccessors include four targets that can be
resolved in the current native artifact profile:

| Accessor target | Resolution and remaining obligation |
|---|---|
| `AssemblyBuilder.ForceAllowDynamicCode` | Exact declared static method; dynamic-code policy still required |
| `StackTraceSymbols` constructor | Exact declared constructor; diagnostic/symbol-reader closure retained |
| `StackTraceSymbols.GetSourceLineInfo` | Exact declared instance method; diagnostic/host behavior retained |
| `SerializationInfo.ThrowIfDeserializationInProgress` | Exact declared static method; serialization guard semantics retained |
| `DynamicDelegateAugments.CreateObjectArrayDelegate` | Requested NativeAOT-related target type absent from this CoreCLR artifact profile; conditional target/profile obligation remains |

The two stack-trace accessors request an `UnsafeAccessorType` string containing
`System.Diagnostics.StackTrace, Version=4.0.1.0`; this runtime binds the target to
the actual **11.0.0.0** implementation. Store the requested string and actual
identity separately and identify the binding policy. Do not claim that the two
assembly identities are equal. Resolving these four targets adds 508 MethodDefs
to the earlier graph; it still does not supply a JavaScript implementation of
runtime-generated accessors.

Follow the official [UnsafeAccessor contract](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.unsafeaccessorattribute?view=net-10.0)
and [UnsafeAccessorType contract](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.unsafeaccessortypeattribute?view=net-10.0).
The target owner is searched as declared, not through its inheritance hierarchy.
The observed resolver handles this non-generic batch and preserves ambiguity or
missing-target obligations. General generic-constraint matching, field accessors
and modifier disambiguation remain explicit implementation work.

### Admission after discovery

Product admission must resolve every reachable method/context to a verified
portable body, approved synthesis/intrinsic or named host adapter. It must then
close conditional virtual/interface targets, callbacks, reflection retention,
dynamic loading and generic instantiations. Report a root-to-failure reason
chain. A managed body that calls a runtime-only intrinsic cannot be accepted
because its own IL was readable. An absent platform-specific target cannot be
declared universally impossible because it is absent from one runtime build.

The current static scan conservatively retains all references in a body rather
than evaluating runtime feature branches. It is suitable for dependency discovery
and candidate selection. It is not the final tree-shaker, a minimal application
closure, a complete hostile-metadata verifier, or proof of runtime dispatch.
The full raw metadata decoder remains necessary when admitting shapes beyond
the reflection-representable selected surface and the narrow execution profile.

## Original IL execution through public C03

Candidate selection uses the discovered actual body and the current importer's
declared capabilities. For the second batch it selects public static non-generic
methods with Boolean or 32/64/native integral signatures, at most two parameters,
no EH and no unsupported opcodes. Filtering already-targeted BitOperations roots
leaves 52 new members. This is an automated compatibility filter, not a method-name
dispatch table or a hand-written JavaScript substitute.

| Publication | Exact original members | Requests | Public C03 expressions | Actual conditional sites/outcomes |
|---|---:|---:|---:|---:|
| R4-BCL-E01: BitOperations | 12 | 702 | 426 | 6 / 12 |
| R4-BCL-E02: scalar leaves | 52 | 2,508 | 880 | 10 / 20 |

Both publications use the same final shared 807-type contract build and compiler
recipe. The verifier consumes actual public C03 records in another process;
the JavaScript consumer consumes the verified canonical document. Babel's
ordinary and compact outputs are two printers of the generated static program;
compact printing is not an optimizer validation claim. No original official
Runtime test method was executed by these authored boundary datasets.

E01 includes six `IsPow2` overloads for signed/unsigned 32-bit, 64-bit and native
integers, and six `RotateLeft`/`RotateRight` overloads for `UInt32`, `UInt64` and
`UIntPtr`. The two native-width rotations call the corresponding real UInt64
body. The UInt32/UInt64 rotations carry intrinsic markers but have directly
importable portable IL. E02 covers parity/sign predicates, native add/subtract,
comparison and exact conversions, both 32-by-32-to-64 `Math.BigMul` overloads,
five integral `Math.Max` and five `Math.Min` overloads, and six `Sign` members.

The native oracle binds exact assembly/type/method/parameter/return identities
and invokes the actual runtime body. Return type is required to distinguish
conversion overloads. The independent reviewer reimports from the original
requests, runs the verifier and consumer, executes all three lanes and derives
expected values independently: positive population count and fixed-width binary
string rotation for E01; Euclidean parity, sorted extrema, exact multiplication
and fixed-width integer representation for E02. Original expected values never
change to fit generated output. Metadata invocation does not separately prove
all C# source-binding or JavaScript/TypeScript adaptation axes.

### Failures that changed shared mechanisms

The first E01 canonical document incorrectly compared an Int64 branch value to
an Int32 zero. The independent verifier rejected `binary operands`; the producer
was repaired to create a same-width zero. A later verifier revision rejects that
old-format document earlier as `method owner`; retain the original diagnosis
with its original verifier rather than relabeling the newer earlier rejection.

The first E02 attempt did not enter IL import because loading CoreLib again from
an absolute path failed in the host. The repaired loader reuses the loaded
assembly only after matching actual identity and file revision. A second genuine
verifier rejection exposed static methods declared on primitive types: the owner
check had assumed every declaring type was a DefinedShape. The fix preserves
the actual primitive owner identity. An additional malformed C03 return mutation
showed that CLI stack-category compatibility had admitted Int32 as Boolean;
the producer now emits explicit typed coercions and the verifier checks exact
public C03 types. These are shared importer/verifier corrections, not BCL-specific
algorithm patches.

After registration transactions and emission recipes changed the shared runtime,
the reviewer rebuilt both publications again from their unchanged requests and
inputs. The earlier 806, framed-807 and pre-recipe runs remain separate historical
publications. The current final recipe run has:

| Evidence | SHA-256 |
|---|---|
| E01 final canonical C03 | `a5e47b64ffaa287fa8c293f84efb2d011253b760174a3ce41f03f780d216f5df` |
| E02 final canonical C03 | `31b28c9e958cef06786d051e25230a9b1233dabad635520b41b084ec880e7d62` |
| E01 native/ordinary/compact output, each | `c8a352e390be9993a43228601832ecdd1afbe69f7c5fb88197cd5d5bf4064477` |
| E02 native/ordinary/compact output, each | `bfafa1fdb4789b2b3b2438ba77208775a1dd24192271ec524295cae77180c0c8` |

The reviewer checks all shared input/producer/verifier/oracle/consumer/contract
hashes before and after each replay. A separate instrumentation pass wraps each
generated `IfStatement` condition once, returns its original evaluated value,
and joins the generated method ID and branch order to public C03 and the original
IL offset. All six E01 and ten E02 sites take both outcomes in both output formats.
The instrumented outputs still match all original expectations. These sixteen
sites do not imply branch coverage for the other 30,000 discovered methods.

## Exact row credit and historical comparison

The execution join is
`actual call key → full C03 module/symbol → original MethodDef and PE SHA → IL
body SHA → reference facade and exact declaration row`. Every one of the 64
current keys has a positive runtime count in both passing formats and one exact
selected row: **37 B02, fifteen B03 and twelve B34**. Static token edges, imported
methods and registrations receive no extra invocation credit.

Independently parsing the existing `R3(...)` row markers reconstructs exactly
**455 rows and 460 method/accessor IDs**; 92 property documentation IDs are not
additional method keys. All 64 new rows had only `T` evidence, and their exact
method IDs have **zero overlap** with that 460-key set. A union of these separately
sealed ledgers is therefore **524 exact method keys / 519 declaration rows**.
That union is not a single current-core execution report. The current new core
has the 64-member evidence stated here; older source-port/provider publications
retain their own revisions and unexecuted branches.

## Boundary controls and independent review

Fourteen purpose-built resolver controls exercise actual emitted metadata or
actual runtime types. The control executable calls the scanner's canonicalization
boundary independently from its all-BCL traversal. It does not reproduce the
producer's BCL algorithms.

| Control | Required observed distinction |
|---|---|
| Return-only ordinary IL overloads | Equal documentation ID, distinct return-aware signature and key |
| Required return custom modifier | Distinct signature/key; narrow C03 symbol profile rejects the unsupported shape |
| SZ array versus rank-one MD array | Distinct type identities |
| Byref versus unmanaged pointer | Distinct type identities |
| Type versus method generic parameter | `!0` and `!!0` remain different binders |
| MethodSpec generic context | Missing context throws; type Int32/method String context resolves the exact closed target |
| TypeSpec generic context | Resolves the actual `Tuple<Int32,String>` type |
| Token table mismatch | Method resolver rejects a TypeSpec token |
| Implicit versus explicit value constructor | Synthesized default has no MethodDef; explicit constructor retains its body |
| Array pseudo constructor | Zero-RID token is classified as synthesis |
| Delimiter and UTF-16 framing | Ambiguous concatenations stay distinct; one astral character has length two |
| Nearest inherited newslot | TypeBuilder's accessor selects abstract System.Type, not older MemberInfo |
| UnsafeAccessor boundary | Four native targets plus one missing-profile target remain distinct from portable admission |
| Requested assembly revision | CoreLib 99 request returning CoreLib 11 is detected as an identity mismatch |

A separate agent independently reparsed all 34 formal family packets, reconstructing
the 11,076 rows, 1,544 accessors and 206 type/assembly entries, and compared the
complete join multiset. It then actually reran the final scanner in a separate
directory: the resulting summary, joins and compressed graph were byte-identical,
and all fourteen controls passed against that rerun. It separately inspected the
requested-versus-actual UnsafeAccessor identities. This is independent execution
of the same scanner, alongside independent inventory parsing; it is not a second
independently implemented graph algorithm or behavior execution. The exact body
publications received the distinct fresh-import/native/two-output review above.

## Reproduction and continuation

Reconstruct the temporary tools from the specified algorithms and the current
public contracts. Do not restore an old compiler/runtime directory. Read the
fixed SDK installation; disable telemetry and first-use behavior with
`DOTNET_CLI_TELEMETRY_OPTOUT=1` and `DOTNET_SKIP_FIRST_TIME_EXPERIENCE=1` on every
.NET invocation. Build scratch projects with disabled build servers, no external
package source requirement and no shared-workspace mutation.

The repeatable sequence is: regenerate the 34-packet inventory; load and verify
reference/implementation revisions; perform the exact join; traverse actual IL
and metadata; execute the fourteen boundary controls; select admissible actual
IL roots; import them into shared C03; run the independent verifier; emit both
formats; run native and generated request streams; compare independent expected
values; join actual call keys to original tokens/body hashes and formal rows;
then instrument and assert the recorded branch outcomes. Any compiler or runtime
change invalidates its affected publication and requires that affected replay.

For E01, let width be 32 or 64. Build the sorted, range-clipped union of zero,
the signed minimum when applicable, −2, −1, the maximum, and `2^k−1, 2^k, 2^k+1`
for `k ∈ {0,1,2,3,4,5,15,30,width−2,width−1}`. Deduplicate it. This yields
25 inputs for each 32-bit `IsPow2` overload and 28 for each 64/native overload.
For each rotation, cross nine values—0, 1, 2, 3, all bits set, highest bit,
highest bit plus one, repeated hexadecimal A5 and repeated 5A—with ten signed
Int32 counts: minimum, `−width−1`, `−width`, −1, 0, 1, `width−1`, `width`,
`width+1`, maximum. Six rotations contribute 540 requests, yielding 702 total.

For E02 use the following ordered value sets; 64/native values serialize as
decimal strings, avoiding JSON-number precision loss:

- S32: minimum, minimum+1, −2, −1, 0, 1, 2, 3, 65535, 65536, maximum−1, maximum.
- U32: 0, 1, 2, 3, 65535, 65536, `2^31−1`, `2^31`, maximum−1, maximum.
- S64: minimum, minimum+1, `−2^32`, `−2^31`, −2, −1, 0, 1, 2, 3, 65535,
  65536, `2^31−1`, `2^31`, `2^32−1`, `2^32`, `2^53−1`, `2^53`, `2^53+1`,
  maximum−1, maximum. Native signed uses this same 21-value set.
- U64: 0, 1, 2, 3, 65535, 65536, `2^31−1`, `2^31`, `2^32−1`, `2^32`,
  `2^53−1`, `2^53`, `2^53+1`, maximum−1, maximum. Native unsigned uses the
  same fifteen values.

Unary members use their entire input set. Native add/subtract crosses its set
with offsets `Int32.MinValue, −1, 0, 1, Int32.MaxValue`. BigMul uses the complete
S32×S32 or U32×U32 product. For equality/inequality and Max/Min, take the union
of `(x,x)`, `(x,0)`, `(0,x)`, both directions of each adjacent pair and both
directions of the endpoint pair, then sort and deduplicate. These pair sets have
99 S64, 69 U64 and 44 U32 entries. The exact 52-member list below yields 2,508
requests. Preserve `IsPositive(0) == true`, native wraparound and wide results
above JavaScript's exact-number range.

Remaining implementation gates are the product linker's context/dispatch fixed
point; arbitrary signature/constraint and hostile-metadata admission; real
runtime synthesis and host boundaries; instance/value-copy/ref/EH/float and
other unsupported C03 forms; official upstream suites; and every unexecuted
selected member. Broader candidates should enter through this same body/closure
resolver and shared compiler. A larger count of signature matches cannot satisfy
those gates.

## Affected replay after value and location changes

The shared public C03 value/location/copy extension changes the producer,
verifier, emitter, runner and runtime. Its `candidate3` freeze therefore received
a new, independent affected replay of E01 and E02. This replay used the original
request files, input records and expected values. It rebuilt neither CoreLib nor
the shared compiler and did not copy the first publication's emitted JavaScript.
The existing private collection campaigns were not rerun.

The reviewer freshly imported the actual CoreLib IL, ran the independent public
C03 verifier, emitted ordinary and compact modules, and executed both formats
plus the native .NET oracle. The separate mathematical expectations remained
positive-popcount characterization, fixed-width bit-string rotation, Euclidean
parity, sorted extrema, exact products and fixed-width representation. Every
record matched in all three execution lanes and against those expectations.

| Affected campaign | Actual MethodDefs / called keys | C03 expressions | Unchanged requests | Result |
| --- | ---: | ---: | ---: | --- |
| E01 BitOperations | 12 | 426 | 702 | Native / ordinary / compact / independent expected agree |
| E02 scalar members | 52 | 880 | 2,508 | Native / ordinary / compact / independent expected agree |

All 64 positive actual call keys and their call counts agree with the original
inputs. Each new method origin joins the same exact MethodDef token, declaring
assembly, module, MVID and SHA-256-pinned PE, and therefore the same IL-body hash
in the table below. The facade/declaration join still gives 37 B02, fifteen B03
and twelve B34 rows. This is a new execution publication of the same members;
the cross-publication union remains **524 keys / 519 rows**. No whole-BCL closure,
new-member credit, upstream official-suite result or complete value-type
implementation follows from this regression.

The new verifier proof binds its actual binary and the unchanged 807-declaration
Contracts assembly. Both producer/verifier output directories contain that same
Contracts hash. The reviewer recomputed each emitted file hash and each emitter
recipe fingerprint, checked the actual runtime bytes and module descriptors,
and compared 229 input, compiler, runtime, protocol and Babel-package files
before and after execution. Their identities were unchanged throughout. The
reviewed assets and all ordinary/compact/runtime recipe fields match the owner's
final `candidate3` seal.

| New publication identity | SHA-256 or value |
| --- | --- |
| Producer binary | `f0e5c486547b7d34b75a55b977406829e82e0cdf6e768a4f35a3da16b1077f99` |
| Verifier binary | `7609aaf721dccad29600bdd24da2a68ec45155e368a119d840bb6af37ee3253e` |
| Consumer source | `40b6991dc059d7e8f871225218e2b065810ab66cf5f7b9cf143759128718e6f9` |
| Runtime source | `cc6d5364cc7ebc24477e1fac625b73f8ce1ac9b8ca6caf577470ddf7531fb702` |
| Emitted runtime | `89bed3ace4471c21892169f022201dcf33d09c486ea63d71af730d78c0441da2` |
| Recipe version | `r4-c03-emitter/3-values` |
| Runtime recipe fingerprint | `37855905369d476512e6007d8a68876d4d28d925047ca47df7e14883726b4855` |
| New E01 canonical | `ec16a835e6329c5be31339512e11e49d384e5d095adcca88bf5a36676e9a1f5d` |
| New E02 canonical | `31b28c9e958cef06786d051e25230a9b1233dabad635520b41b084ec880e7d62` |
| Independent execution report | `f4bc9eeec79dd52330290c5a42335de21e9a8c07a38e1ff1adfd0741c19d09a8` |
| Independent join to owner seal | `69d97bb42abdde0af21c9245eda1e6de506a25498a98498daa581424aee3d5b6` |
| Owner freeze seal | `179d4c5c86555641a99aa65060e9e3db20c2f2775a647da6471a025c92656a2c` |

E02's canonical bytes happen to equal the first publication. Its new verifier
proof and JavaScript recipes still identify the changed verifier/emitter/runtime;
equal public IR does not make an old proof or installed module current. E01's
canonical revision differs while preserving its 12 methods and 426 expressions.
The three lane output hashes remain `c8a352e390be9993a43228601832ecdd1afbe69f7c5fb88197cd5d5bf4064477`
for E01 and `bfafa1fdb4789b2b3b2438ba77208775a1dd24192271ec524295cae77180c0c8`
for E02.

The temporary reviewer is `research/bcl/review_values_regression.py`, SHA-256
`412c891ebbf37b886ba4b912cec3c8b097253abbc0cd03134a6f84e8e32f948b`.
Run it against the stated frozen assets with a new output directory; it rejects
an existing directory. It invokes producer → verifier → consumer, then native /
ordinary / compact execution, and joins actual traces to the frozen exact member
ledger. Its .NET subprocesses explicitly disable CLI telemetry and first-time
experience. Reproduction must preserve the E01/E02 member and ordered-input
construction specified above, including 64-bit decimal-string transport and the
Linux x64 native-integer profile. The result was sealed separately under
`research/bcl/review-values-candidate3`.

This affected replay did not rerun the branch instrumenter. The sixteen sites /
32 outcomes reported earlier remain bound to their original publication. The
new observations establish retained behavior on the unchanged 3,210 inputs after
the shared-core changes. Product task status and authorization remain unchanged.

## Executed original MethodDefs

The following exact members all have the common CoreLib assembly revision above.
`IL SHA-256` hashes the original method's IL byte stream; the PE hash also binds
token interpretation, locals, EH and all other metadata. Conversion rows retain
their return discriminator. These entries are bounded publication evidence,
not a replacement product manifest.

<!-- Executed-member table is generated from the reviewed exact join. -->

| Family | Exact documentation ID | MethodDef token | IL SHA-256 |
|---|---|---|---|
| B02 | `M:System.Int32.IsEvenInteger(System.Int32)` | `0x06001818` | `79ad1b4f37f4334c304ba01377c352e83fccdbe86101908b98a27e45bf0e7b90` |
| B02 | `M:System.Int32.IsNegative(System.Int32)` | `0x0600181e` | `9f15b80e66f88b8ccdb52aaa51c08411cafbced12460d16724e9f07e225d03de` |
| B02 | `M:System.Int32.IsOddInteger(System.Int32)` | `0x06001821` | `4f86f32cdce011016a83d90d3935a57bab224d331bf4472a13941a974907ad9e` |
| B02 | `M:System.Int32.IsPositive(System.Int32)` | `0x06001822` | `99b14983129be53e9c27164db37b8af7cc06f92a5b6de99c80d5acb869c1a20d` |
| B02 | `M:System.Int64.IsEvenInteger(System.Int64)` | `0x060018ae` | `8d12b6477baa0e09917348a61fb5603941d61e963c34ea15fa9e8f0fa4cee6da` |
| B02 | `M:System.Int64.IsNegative(System.Int64)` | `0x060018b4` | `92be7e535b40a2a62da84044ff692ffdba27d1646e8e2e03c8960b376f8387a2` |
| B02 | `M:System.Int64.IsOddInteger(System.Int64)` | `0x060018b7` | `6c5a38b71ac3df0fbad805e0f35a6a22b048f555822fdbc28cbfbfd72270870a` |
| B02 | `M:System.Int64.IsPositive(System.Int64)` | `0x060018b8` | `fa23c29068f1f7fd3deffebd0e42263631b7cc6a4aa3452f16942b08b6b5642a` |
| B02 | `M:System.IntPtr.Add(System.IntPtr,System.Int32)` | `0x060019af` | `746f1a183daf863024404b4c43b22b53da179377421684ce80181867e0b4d631` |
| B02 | `M:System.IntPtr.IsEvenInteger(System.IntPtr)` | `0x06001a04` | `6a7dc479892a394669fc07044f13dc21dca639373a791e410ada59d48efdf1ca` |
| B02 | `M:System.IntPtr.IsNegative(System.IntPtr)` | `0x06001a0a` | `f1684e8fabbc581f18a149755a514de501c92c068dfd8ba85bb0f676b944b898` |
| B02 | `M:System.IntPtr.IsOddInteger(System.IntPtr)` | `0x06001a0d` | `9d0b10bcfedf7664ae7d387a3dc027de7e260e09528db1efc7cca5a06119a04a` |
| B02 | `M:System.IntPtr.IsPositive(System.IntPtr)` | `0x06001a0e` | `b360c2653ee08b55de436f92e2faffb908dbe0bbe0d3548fb9011d3c16b23b90` |
| B02 | `M:System.IntPtr.Subtract(System.IntPtr,System.Int32)` | `0x060019b1` | `78bb819b73049b8f9b055a1eb488f24bfdb1cce22e3b565a40e34eed88305833` |
| B02 | `M:System.IntPtr.op_Addition(System.IntPtr,System.Int32)` | `0x060019b0` | `746f1a183daf863024404b4c43b22b53da179377421684ce80181867e0b4d631` |
| B02 | `M:System.IntPtr.op_Equality(System.IntPtr,System.IntPtr)` | `0x060019ad` | `7be2d00eb29bd16eb65a437b8d831a31e2106c44dd6b4210795d194f7c182a0e` |
| B02 | `M:System.IntPtr.op_Explicit(System.Int32)~System.IntPtr` | `0x060019a7` | `adcbac7b8af08b926d8d05e9fa88af7195fd6a4ba7c2066d7781f170c5678e00` |
| B02 | `M:System.IntPtr.op_Explicit(System.IntPtr)~System.Int64` | `0x060019ac` | `a1480cb9a86d7a123933f4e8425eac5b404e7944bf7b0fb1f7ace1efb592fc6b` |
| B02 | `M:System.IntPtr.op_Inequality(System.IntPtr,System.IntPtr)` | `0x060019ae` | `30296c81c3ef12afb6ef1b63a48de9e9b061d292e8c860a3c1b4eb24e02289b9` |
| B02 | `M:System.IntPtr.op_Subtraction(System.IntPtr,System.Int32)` | `0x060019b2` | `78bb819b73049b8f9b055a1eb488f24bfdb1cce22e3b565a40e34eed88305833` |
| B03 | `M:System.Math.BigMul(System.Int32,System.Int32)` | `0x060005a5` | `28b67f1eabf304e437cdfa3a9acd4781acfa3c5b6a3959f6a464e54910a3a0ca` |
| B03 | `M:System.Math.BigMul(System.UInt32,System.UInt32)` | `0x060005a4` | `87b11e028ca615deca313d9cc7ea3006047b7b7f4808fe7a5f0846ea9604b11c` |
| B03 | `M:System.Math.Max(System.Int64,System.Int64)` | `0x060005d0` | `9ea48ae88b36ced3ec2f72fbfa6f44eefd349594ab07b185789d9ea128b0de2f` |
| B03 | `M:System.Math.Max(System.IntPtr,System.IntPtr)` | `0x060005d1` | `9ea48ae88b36ced3ec2f72fbfa6f44eefd349594ab07b185789d9ea128b0de2f` |
| B03 | `M:System.Math.Max(System.UInt32,System.UInt32)` | `0x060005d5` | `e59aab6c253f490e63a099dae5bf2a3f9f549102a6021e1f039c4d92630f1678` |
| B03 | `M:System.Math.Max(System.UInt64,System.UInt64)` | `0x060005d6` | `e59aab6c253f490e63a099dae5bf2a3f9f549102a6021e1f039c4d92630f1678` |
| B03 | `M:System.Math.Max(System.UIntPtr,System.UIntPtr)` | `0x060005d7` | `e59aab6c253f490e63a099dae5bf2a3f9f549102a6021e1f039c4d92630f1678` |
| B03 | `M:System.Math.Min(System.Int64,System.Int64)` | `0x060005de` | `ca1b05b9933583ccdd296f2d398d41e4ef980b6f57f88f4ed0311c8f74860b31` |
| B03 | `M:System.Math.Min(System.IntPtr,System.IntPtr)` | `0x060005df` | `ca1b05b9933583ccdd296f2d398d41e4ef980b6f57f88f4ed0311c8f74860b31` |
| B03 | `M:System.Math.Min(System.UInt32,System.UInt32)` | `0x060005e3` | `905ce34fcc1429d6135f390b6f6aa6830f073f83dad698e31469ad7633bbde96` |
| B03 | `M:System.Math.Min(System.UInt64,System.UInt64)` | `0x060005e4` | `905ce34fcc1429d6135f390b6f6aa6830f073f83dad698e31469ad7633bbde96` |
| B03 | `M:System.Math.Min(System.UIntPtr,System.UIntPtr)` | `0x060005e5` | `905ce34fcc1429d6135f390b6f6aa6830f073f83dad698e31469ad7633bbde96` |
| B03 | `M:System.Math.Sign(System.Int32)` | `0x060005f4` | `083176e807398563f50a0713ac162589b115c7fa9d3c09a7d5e248593a52d7d5` |
| B03 | `M:System.Math.Sign(System.Int64)` | `0x060005f5` | `e47150ef33fa6a773b9591e59a7745216969b36a42af42d343ba4c1026e99f89` |
| B03 | `M:System.Math.Sign(System.IntPtr)` | `0x060005f6` | `27051d3f8a95d20443d4a44c40a0fef9b8331654821e19b80ba72c82fa6df571` |
| B34 | `M:System.Numerics.BitOperations.IsPow2(System.Int32)` | `0x0600a95b` | `7fd221897ce40a409fac7cd1446765b3789c9bfa62e3754e88657b7aec217956` |
| B34 | `M:System.Numerics.BitOperations.IsPow2(System.Int64)` | `0x0600a95d` | `45905a02292e345919b28c8251d45d8d2d1ecc669194a38d9a414b8905354228` |
| B34 | `M:System.Numerics.BitOperations.IsPow2(System.IntPtr)` | `0x0600a95f` | `a37b2a6903b3f51f2fda05c39a4609aa7b040afd6d5afefa80ce81ead9e907c9` |
| B34 | `M:System.Numerics.BitOperations.IsPow2(System.UInt32)` | `0x0600a95c` | `e05103010678daa61ce46f681e7e2e92ac7bcebf8eb83604d5103557aac8dd96` |
| B34 | `M:System.Numerics.BitOperations.IsPow2(System.UInt64)` | `0x0600a95e` | `d08508b005915323028b30590dd85b685e1c002f4cd90e662f3cdb4de0667f0b` |
| B34 | `M:System.Numerics.BitOperations.IsPow2(System.UIntPtr)` | `0x0600a960` | `14b336cb179b2a2d4b7b9f19f74861b2a0710ec7e1c509f9a1e7f8f46ab2c385` |
| B34 | `M:System.Numerics.BitOperations.RotateLeft(System.UInt32,System.Int32)` | `0x0600a975` | `b0c24c7fa5da3d4a2d897f2eaf519f2523fddbb0404fd2fab63b3e4a72440f5f` |
| B34 | `M:System.Numerics.BitOperations.RotateLeft(System.UInt64,System.Int32)` | `0x0600a976` | `a80625e59a237ce3b6bc52e671fbee3e78f8327acd2ef7afa6c636c305f3d99d` |
| B34 | `M:System.Numerics.BitOperations.RotateLeft(System.UIntPtr,System.Int32)` | `0x0600a977` | `14b081ddd42bae23c75a9665f218cfc798f8ec3c811dae141ae83ce8ac9b69bd` |
| B34 | `M:System.Numerics.BitOperations.RotateRight(System.UInt32,System.Int32)` | `0x0600a978` | `e516af214345371fef1b75580d96041cc1b7375a320787a95f2157bae3e5dbef` |
| B34 | `M:System.Numerics.BitOperations.RotateRight(System.UInt64,System.Int32)` | `0x0600a979` | `3bf5d87b7156d9c541471280123a1396bcb0107afea85dbd050816f8c21463fd` |
| B34 | `M:System.Numerics.BitOperations.RotateRight(System.UIntPtr,System.Int32)` | `0x0600a97a` | `6b606c9090fbf39cfc13b90814802062d86aea3e298974aa5eb8c52e508ccb97` |
| B02 | `M:System.UInt32.IsEvenInteger(System.UInt32)` | `0x06002983` | `79ad1b4f37f4334c304ba01377c352e83fccdbe86101908b98a27e45bf0e7b90` |
| B02 | `M:System.UInt32.IsOddInteger(System.UInt32)` | `0x0600298c` | `4f86f32cdce011016a83d90d3935a57bab224d331bf4472a13941a974907ad9e` |
| B02 | `M:System.UInt32.Sign(System.UInt32)` | `0x06002979` | `c50956f639bec6db025eac7ba199e13b221e7e5828411a50fff39c44f6109a9e` |
| B02 | `M:System.UInt64.IsEvenInteger(System.UInt64)` | `0x06002a19` | `8d12b6477baa0e09917348a61fb5603941d61e963c34ea15fa9e8f0fa4cee6da` |
| B02 | `M:System.UInt64.IsOddInteger(System.UInt64)` | `0x06002a22` | `6c5a38b71ac3df0fbad805e0f35a6a22b048f555822fdbc28cbfbfd72270870a` |
| B02 | `M:System.UInt64.Sign(System.UInt64)` | `0x06002a0f` | `d3270a9ad28d6f1248202a09281eeff39635a16a05523750cd1ea013555a752f` |
| B02 | `M:System.UIntPtr.Add(System.UIntPtr,System.Int32)` | `0x06002b23` | `746f1a183daf863024404b4c43b22b53da179377421684ce80181867e0b4d631` |
| B02 | `M:System.UIntPtr.IsEvenInteger(System.UIntPtr)` | `0x06002b78` | `6a7dc479892a394669fc07044f13dc21dca639373a791e410ada59d48efdf1ca` |
| B02 | `M:System.UIntPtr.IsOddInteger(System.UIntPtr)` | `0x06002b81` | `9d0b10bcfedf7664ae7d387a3dc027de7e260e09528db1efc7cca5a06119a04a` |
| B02 | `M:System.UIntPtr.Sign(System.UIntPtr)` | `0x06002b6e` | `c72230faae66674f82e387541057ada375dea1e98c451c4bc13c0cec18dfcb9f` |
| B02 | `M:System.UIntPtr.Subtract(System.UIntPtr,System.Int32)` | `0x06002b25` | `78bb819b73049b8f9b055a1eb488f24bfdb1cce22e3b565a40e34eed88305833` |
| B02 | `M:System.UIntPtr.op_Addition(System.UIntPtr,System.Int32)` | `0x06002b24` | `746f1a183daf863024404b4c43b22b53da179377421684ce80181867e0b4d631` |
| B02 | `M:System.UIntPtr.op_Equality(System.UIntPtr,System.UIntPtr)` | `0x06002b21` | `7be2d00eb29bd16eb65a437b8d831a31e2106c44dd6b4210795d194f7c182a0e` |
| B02 | `M:System.UIntPtr.op_Explicit(System.UInt32)~System.UIntPtr` | `0x06002b1b` | `f0410a23b134d119866086fa8e0d136a541f063248d2b015ca7738ca3281a9fb` |
| B02 | `M:System.UIntPtr.op_Explicit(System.UIntPtr)~System.UInt64` | `0x06002b20` | `2d4c3ba070e4d742584dc42d495cb902b0b75e425b900eaa5dd0978a285fb900` |
| B02 | `M:System.UIntPtr.op_Inequality(System.UIntPtr,System.UIntPtr)` | `0x06002b22` | `30296c81c3ef12afb6ef1b63a48de9e9b061d292e8c860a3c1b4eb24e02289b9` |
| B02 | `M:System.UIntPtr.op_Subtraction(System.UIntPtr,System.Int32)` | `0x06002b26` | `78bb819b73049b8f9b055a1eb488f24bfdb1cce22e3b565a40e34eed88305833` |
