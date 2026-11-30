# Stateful serializers and retained services: round three

Status: active Linux x64 research. This extends
[full-stack-validation-round2.md](full-stack-validation-round2.md), especially
FS-R2-E12's explicitly stateless converter boundary. It records actual original
System.Text.Json execution, metadata extraction, generated managed codec bodies
and ordinary/optimized JS execution. It is not acceptance of every serializer
policy, runtime option or arbitrary modifier. Temporary code and raw output stay
outside the repositories.

## 1. FS-R3-E01: route, inputs and independent comparison

Use .NET SDK 11.0.100 / Runtime 11.0.0, the actual source-generated Metadata
context, Node 24.22.3 and Linux Chromium 158.0.8127.0. The same C# DTO, converter,
service, callback, closure and scenario sources are compiled in the original
STJ oracle and the generated-code lane. Effective JsonTypeInfo records determine
the two object plans: Sample and Packet<Int32>, including the latter's inherited
GenericBase<Int32>.BaseValue owner. Token uses an explicitly admitted custom
converter root. The generator reads those records and explicit service
registration identities, never the expected observations.

The original oracle installs configured converter objects in the options,
registers a WithAddedModifier callback that selects retained DTO callbacks and
ShouldSerialize delegates, and calls the real JsonSerializer. The generated lane
emits ordinary typed C# read/write/control-flow bodies and compiles them together
with the unchanged user source through official Roslyn Emit, static IL import,
owned typed CFG, lowering and Babel. This is the shared experimental CFG route;
it is not a new claim of complete public C03 conformance.

There are 31 behavioral scenarios, each with converter offsets 0, 1, -2 and 17:
124 inputs. The final compiled unit contains four C# files, 19 types, 69 metadata
method definitions and 2,080 imported nodes. All 124 agree across original STJ,
generated C# on .NET, ordinary JS and optimized JS. Comparisons include value,
exact exception type, JSON path, converter/callback counters, ordered side-effect
trace and identity with the original user exception. Every JS run leaves zero
active EH frames. These are input comparisons, not 124 serializer features.

The same modules are bundled and executed in the actual Linux browser. Each
variant repeats all 124 inputs against the original STJ observations with zero
differences, page errors or active EH frames. The browser has no Node Buffer.
Across the two variants, 176 writer creations have 176 exactly-once disposals and
zero active writer leases, including throwing callback/converter paths. This
measures the explicit writer ownership protocol, not deterministic garbage
collection or every possible host resource.

The first 80-input subset passed before the later boundaries were added. It is
contained in the 124 inputs and must not be added again as disjoint coverage.
Before repair, the expanded 120-input corpus exposed 12 original-STJ versus
generated-.NET differences and 16 versus each JS variant. The failing scenario
families were trailing input, post-resolution replacement of retained slots and
repeat configuration on frozen options. The last four-input scenario separately
checks replacement before the first type resolution.

## 2. Reconstructible scenario inventory

Every scenario starts with a fresh Services instance, options MaxDepth=32 and
predicate threshold=4 unless stated. The integer converter adds its offset on
read and subtracts it on write, using checked arithmetic. It counts calls and
checks reference identity with the configured options, their frozen state and
MaxDepth. The Token converter handles null explicitly and retains its own counts.

| Scenario | Operation and observable boundary |
| --- | --- |
| 00 | Read Sample values 3 and 9, then write both through one service/options scope; converter counters accumulate |
| 01 | Write value 7, change the captured threshold to 10, write again; same closure object observes new state |
| 02 | Read value 2 through two scopes with different offsets; state and options identities stay separate |
| 03 | Read Token from null and write it, then write a null Token; HandleNull and configured null output execute |
| 04 | Read Packet<Int32> with Value=5, inherited BaseValue=2 and Label="g"; both Int32 members use the same retained converter |
| 05 | Read lowercase/uppercase property spellings under PropertyNameCaseInsensitive |
| 06 | Read an integer string under AllowReadingFromString |
| 07 | Change MaxDepth after freezing options; InvalidOperationException precedes serializer work |
| 08 | Predicate throws the captured exception; identity and getter-before-predicate order survive |
| 09 | Before callback throws the captured exception before ordinary getters |
| 10 | Multicast before callback: first runs, second throws, third never runs |
| 11 | Multicast predicate's last result is true even when the first result is false |
| 12 | String token under strict numeric policy; reader-marked failure becomes JsonException at the member path |
| 13 | Read Int32.MaxValue through checked offset addition; overflow branches preserve their actual exception type |
| 14 | Int32.MinValue is omitted by the predicate; its converter is not invoked |
| 15 | Read a Token and write the same instance twice; converter counts and options identity persist |
| 16 | Duplicate Value properties invoke the converter/setter for each occurrence in order |
| 17 | Set threshold=-1 and write value zero; the predicate can include a default value |
| 18 | Write U+2028 followed by an isolated high surrogate; exact default encoder output matches |
| 19 | Skip an unknown nested array/object before reading Value |
| 20 | Set threshold=Int32.MinValue and write Int32.MinValue+1; the offset=17 path actually reaches checked write overflow |
| 21 | Bad integer string under the enabled string-number policy; user Int32.Parse failure stays distinct from a reader-marked failure |
| 22 | Null token passed to the integer converter; exact error category, path and prior effects match |
| 23 | A successful Token read from `2 3` must still reject the trailing root value |
| 24 | Resolve Sample once, then replace external retained callback/predicate/converter slots and write again; cached effective delegates and registered converter retain identity |
| 25 | Call configuration again after freezing; registration fails before a second successful configuration |
| 26 | A before callback changes Value to 33; its setter and subsequent getter/converter order match |
| 27 | An after callback throws the captured exception; writer cleanup still runs exactly once |
| 28 | Multicast predicate's last result is false; the converter does not run |
| 29 | A successful custom null read from `null trailing` still rejects malformed trailing input |
| 30 | Replace retained callback/predicate slots after options freeze but before the first Sample resolution; that first resolution observes the replacement |

The offset axis distinguishes configured state and selected overflow paths. It
does not substitute for separate policy/exception scenarios. The integer parsing
leaf uses the admitted invariant NumberFormat profile; arbitrary culture parsing
is outside this fixture. Case-insensitive property lookup uses ordinal Unicode
simple casing, not JavaScript's expansion-producing String.toUpperCase behavior.

## 3. Service identity, configuration and lazy metadata resolution

The critical distinction is between freezing options and resolving a particular
effective type contract. The original WithAddedModifier closure reads its retained
callback slots when the type metadata is obtained. MakeReadOnly does not by itself
eagerly run every modifier for every type. A replacement before first resolution
is therefore visible, while a replacement after resolution does not replace the
delegate already selected for that cached contract. A mutable field captured by
that same selected delegate remains mutable and observable on subsequent calls.

The admitted implementation uses an options-identity service scope. Converter
registrations retain the actual objects selected during configuration. A separate
per-closed-type lazy entry retains the resolved callbacks and predicates after
their first resolution. Access to an external mutable registration dictionary on
every write is incorrect: it changes already resolved delegate identity. An
eager snapshot of all callbacks at options freeze is also incorrect for the
tested lazy modifier. No mutable captured field is serialized into a static
configuration hash.

The temporary .NET scope uses ConditionalWeakTable; the JS leaf uses WeakMap.
The generated C# code performs typed delegate selection and constructs the
resolved callback record. Native scope leaves only retain/retrieve object
references, reject invalid registration and track options state. They do not
execute the DTO, predicate, converter or callback in their place. Scope lifetime
is tied to the options object, while a root operation separately owns cursors,
writers and traversal state.

This is an explicit admitted adapter for the observed modifier shape. The
original arbitrary JsonTypeInfo mutation API is not wholly ported, and the
experiment does not inspect or serialize arbitrary closure internals. Unknown
effectful modifiers still require a compiled managed plan or an explicit provider
with exact identity, initialization and observable scheduling. An extractor must
not execute user getters or sample closures to guess behavior.

WireServiceReference.Configuration fingerprints immutable provider configuration
and registration data; Implementation fingerprints the executable provider/body
closure. Runtime counters, exception objects and captured threshold cells are
retained live objects. Repeated root calls reuse the selected SerializerOptions
service; separate options instances do not accidentally share it. RootOperation
services retain their separately declared factory and disposal semantics.

## 4. Reader completion and exception timing

Returning from a custom root converter does not finish the root serializer. When
multiple root values are disallowed, ReadCore performs its trailing-input read
after the converter succeeds. For `2 3` and `null trailing`, the converter's
counter/effects happen first, then trailing input raises the serializer error.
Prevalidating the whole document would incorrectly remove those effects; omitting
the completion read would incorrectly accept the input.

The raw reader's JsonReaderException and the public serializer's JsonException
are separate stages. The original source's managed catch policy wraps the reader
error with the current path; it preserves ordinary user exceptions and only
converts marked FormatException/InvalidOperationException branches. The .NET
generated control and JS reader adapter initially exposed different stages of
that policy; the repaired root wrapper makes all three observations agree.
Production matching uses the exact admitted exception type identity and policy,
not arbitrary application type-name resemblance.

Writer creation is followed by a managed try/finally encompassing before callback,
getter/predicate/converter work, after callback and final flush. Output publication
does not transfer writer ownership. Success and every observed exception path
dispose the same writer once; an unopened writer is not disposed. The resource
protocol is separate from the user exception comparison, so equal failure values
cannot hide a leaked writer lease.

## 5. Source mapping and tested limits

The selected MIT Runtime source remains
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`. The implementation is grounded in:

- [JsonSerializerOptions.Caching.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Serialization/JsonSerializerOptions.Caching.cs): GetTypeInfoInternal, GetTypeInfoForRootType and cache entry construction.
- [JsonTypeInfoResolverWithAddedModifiers.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Serialization/Metadata/JsonTypeInfoResolverWithAddedModifiers.cs): modifier order over the returned effective type contract.
- [JsonConverterOfT.ReadCore.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Serialization/JsonConverterOfT.ReadCore.cs): converter completion, trailing read and exception-policy order.
- [JsonPropertyInfoOfT.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.Json/src/System/Text/Json/Serialization/Metadata/JsonPropertyInfoOfT.cs): getter/predicate/converter sequencing.

The E01 two effective object plans and one custom root did not establish all options
members, all modifier shapes, cross-assembly linking, concurrent metadata
initialization, cached initialization failures or a complete serializer. E02 below
adds actual failure/reentry evidence without retroactively enlarging E01. Complex
graph/constructor/preserve policies retain the separate round-two evidence; they
are not silently rerun or newly claimed by this smaller service-focused fixture.
The next integration gates combine admitted services with independent modules,
generic dispatch and the existing streaming/graph policies. Full implementation
tasks remain planned candidates until separately authorized.

## 6. FS-R3-E02: compiled resolution factories, failure cache and reentry

This extension moves callback selection into an unchanged user C# method,
Services.ResolveSample. The original WithAddedModifier and the generated lazy
scope both invoke that method. It increments a resolution counter, records its
call, can throw the retained ApplicationException, can reenter resolution once,
and returns one typed CallbackSelection holding Before, After and Predicate.
Those three callbacks share one selection object. They do not trigger three
independent factory invocations. The generated source still comes from actual
effective metadata and explicit provider identities, never expected outcomes.

Keep E01's 31 scenarios and add seven resolution scenarios, with the same offsets
0, 1, -2 and 17: **38 scenarios, 152 inputs**. All inputs agree between original
STJ, generated C# on .NET, ordinary JS and optimized JS. The generated unit has
four files, 19 types, 79 method definitions and 2,522 imported instructions.
Both JS variants leave zero active EH frames. Actual Chromium repeats 152 per
variant with zero differences/page errors, no Node Buffer and 208 writer creations
matched by 208 disposals, zero outstanding leases. The 144-input intermediate
checkpoint is contained in this final corpus; E01's behavioral cases overlap and
are not added as disjoint feature coverage.

| Scenario | Reconstructible operation | Required observation |
| --- | --- | --- |
| 31 | Resolve Sample explicitly; replace the external Before slot; write Value=9 | Resolution count one; the selected original callback runs |
| 32 | Enable ThrowResolution; resolve and catch; disable the flag; resolve again | Count one; the second access throws the identical retained exception |
| 33 | Fail one options scope, then configure and write through a second scope | The second scope resolves successfully once and does not inherit the first failure |
| 34 | The outer factory reenters Resolve; after the inner call returns, replace Before; write Value=9 | Factory count two; the inner selection is retained, so the later outer replacement does not win |
| 35 | Put a nondelegate object in the Predicate slot; resolve and catch; repair the slot; resolve again | The cached InvalidCastException is replayed; factory count remains one |
| 36 | Reenter successfully, then throw the retained failure from the outer factory | Factory count two; the already published inner success wins and serialization completes |
| 37 | Inner factory throws the retained failure; the outer factory catches it, repairs its flag and returns a valid selection | Factory count two; the published inner failure wins and the original exception is replayed |

For scenario 36 at offset zero, the observable prefix is
`ctor;set.value:9;resolve:1;resolve:2;outer.failure;before:1` after the two converter
construction events; the final JSON is `{"Value":9,"Name":null}` and Error is null.
For scenario 37 the prefix ends
`resolve:1;resolve:2;inner.failure:True;outer.recovery`; no serializer callback or
converter runs, Error is System.ApplicationException and SameFailure is true.
The complete comparison includes all prior trace, counter, value, path and
exception-identity fields, not only those illustrative prefixes.

The selected Runtime source's CachingContext.CreateCacheEntry catches a factory
exception into ExceptionDispatchInfo. CachingContext.GetOrAdd selects the cache
entry returned by ConcurrentDictionary publication; a losing factory's own
candidate is not necessarily its caller's result. The admitted JS implementation
preserves that ordering with an options-owned map and compiled factory code.
Read an existing terminal entry; otherwise invoke the factory, produce either
Success(selection) or Failure(captured dispatch), then publish only if absent and
return/rethrow the selected entry. A success payload is distinct from an absent
entry even if an admitted service payload is null. Do not preinstall a recursive
initialization sentinel or suppress a second factory invocation.

The actual experiment uses managed ExceptionDispatchInfo.Capture/Throw and checks
original exception identity. It does not compare every .NET native stack-frame
string, cross-thread racing factory, or physical worker-shared dictionary. Browser
and Node observations establish synchronous same-agent reentry. Cross-thread
publication requires an explicitly shared runtime capability and its own test.
Arbitrary modifier extraction, unrestricted configuration mutation and all
serializer policies remain separate scope.

The evidence requires the additive C10 activation/binding contract and wire schema
0.3 in [public-contracts.md](public-contracts.md#7-round-three-service-activation-amendment).
Its separate 116-check producer/consumer corpus validates the data protocol;
those checks are not recounted as generated serializer inputs.

## 7. FS-R3-E03: effective metadata and codecs across actual assemblies

Compile four independent, versioned PEs with the official C# compiler before
joining their verified imports. Wire.Services contains the unchanged DTOs,
configured converters, captured state and resolution factory. Wire.Bridge contains
the declared cursor/writer and options-storage boundary. Wire.Codecs contains the
generated serializer, and Wire.App contains the independently compiled scenario
caller. Codecs references the actual Services and Bridge PEs; App is compiled
with all three reference inputs. Its emitted AssemblyRef table retains Services
and Codecs, because its body has no direct Bridge dependency. No source
concatenation precedes the cross-module import.

The metadata producer now references the already emitted Wire.Services.dll.
The installed official System.Text.Json source generator produces eight files
for its actual Metadata context, and the emitted original-STJ oracle executes
all 152 requests. Its two effective object plans record their actual declaring
assembly, module MVID and metadata tokens, including the inherited
GenericBase<Int32>.BaseValue property. Both roots and all five selected properties
belong to Wire.Services, Version=1.0.0.0. The generator consumes those newly
extracted plans and explicit admitted service identities to create Codecs.cs;
it never reads the original results. The codec PE is then compiled against the
same defining Services PE. This replaces the preliminary experiment's reuse of
metadata previously extracted from a single assembly.

| Actual lane | Inputs and result |
| --- | --- |
| Original STJ over the separate Services PE | 152 original outcomes; eight actual source-generator outputs; zero oracle-build warnings/errors |
| Generated codecs on .NET over four PEs | 152 complete trace/value/path/error/identity records agree with original STJ |
| Ordinary and optimized static JS | 152 per variant, zero differences and zero retained EH frames |
| Actual Linux Chromium | 152 per variant, zero differences/page errors/EH frames; no Node Buffer |
| Owned writer lifetime, across the two variants | 208 creations, 208 disposals, zero active leases in Node and independently in Chromium |

The imported set contains 19 types, 79 methods and 2,522 instructions. The
behavioral corpus is E02's same 38 scenarios and four offsets, so these inputs
are not added as 152 new independent semantics. They establish that the same
service/failure/reentry behavior survives actual assembly boundaries. Observed
member invocations in each JS variant include 144 generated calls to
Services.ResolveSample, 60/57 generated configured-integer Read/Write calls,
16/16 generated configured-token Read/Write calls and 48/92 generated
ReadSample/WriteSample calls. These user bodies are ordinary compiled methods,
not native replacements or precomputed oracle results.

### 7.1 Native implementation selection precedes reachability

The first actual optimized link failed with KJSLINK0004: it traversed the managed
GraphNative.AttachPath fallback body and reached Type.GetProperty even though
the exact native implementation had already been registered. Preserve this
failed control. Broad reflection roots or open-world linking would conceal the
selection error and incorrectly retain dependencies of an unselected body.

After PE and typed-import validation, resolve each exact implementation binding
before traversing method-body dependencies. In this admitted Bridge profile,
select exactly ten methods: GraphNative's Open, OpenWriter, FinishWriter,
DisposeWriter and AttachPath, plus OptionsAdmission's Register, Freeze, Get, Find
and Cache. Retain their exact declaration/signature identity, mark the selected
provider and omit only the ten unselected managed fallback bodies from subsequent
reachability. All 69 other method records remain unchanged. Providers still own
their explicit dependency/retention declarations; selecting a provider does not
make arbitrary hidden managed callbacks discoverable.

The provider adapter relocates exactly three private bridge ABI types:
GraphNative, GraphOutput and OptionsAdmission. Each target resolves to the Bridge
PE, and the mapping is one-to-one. It translates only those exact leaf-dispatch
and field/allocation ABI identities. It does not strip assembly identity from
DTOs, services, generic arguments or user methods. The relocation table is part
of the transitive provider hash closure. This is a bounded bridge adaptation,
not a second general type-equivalence or assembly-unification rule.

Six negative controls pass before JS publication: removing Services, removing
Codecs, adding an independently compiled different Wire.Services implementation
with the same assembly identity, omitting one required bridge provider, registering
two providers for one owned method, and attempting to replace the user
ResolveSample body. The first three are real PE joins; the last three are exact
implementation-selection controls. Repeated identical PE input is deduplicated.

Independent reviewers checked the imported and selected method records, exact
bridge ownership, relocation injectivity, transitive hashes and absence of
open-world/reflection roots. A separate metadata reader matched both roots and
all five property assembly/MVID/token identities to the actual Services PE,
including the inherited generic property's declaring type; it also verified
the actual oracle and codec AssemblyRef tables. No identity or DCE defect
remained in this profile. Later shared memory-provider changes invalidated
the prior executable's fresh-admission hash. Re-emission and the complete
Node/browser rerun pass under provenance
9c499fa86e15236f44bc7509b8d4ac3436a21ea60753bdd573d768cf5733f313,
with browser bundle e1159e5d159bdc1f5e446b090544512a428c9346e208fb74eb942771155c0408.
As in TG-R3-05, the current executable joins
typed CFGs into one static JS module. General C03 multi-module acceptance,
independent ESM chunk publication, arbitrary provider dependency discovery and
concurrent metadata initialization remain separate tests, not claims of E03.

## 8. FS-R3-E04: compiled modifiers and effective runtime metadata

The final frozen corpus contains **281 main inputs**, plus one cache-capacity
input executed separately in a fresh process for each emitted variant. The
ordinary and optimized static JS modules match every original .NET observation
with a complete raw comparison, including caught exception messages, ParamName,
path, line/byte positions, callback traces and identity flags. The same modules
also pass in actual Linux Chromium 158.0.8127.0 without Node Buffer. Every request
ends with zero retained EH frames and zero active writers. Across the two main
variants, Node and independently Chromium each record 138 writer creations and
138 disposals. Those lifecycle counts are not separate language features.

| Main corpus | Inputs | Actual observation and independent basis |
| --- | --- | --- |
| Captured modifiers and generic DTOs | 24 | Eight modifier scenarios and four nested-generic scenarios, each through original STJ and the owned compiled codec on .NET; actual getters/setters, factory, callbacks, mutable captures and errors |
| First original Runtime selection | 11 | Ten unchanged original test methods, one bool theory twice; 88 assertion calls across 74 original sites |
| Independent metadata/policy controls | 32 | Fourteen metadata controls plus nine paired numeric controls; match the reviewer's 23 frozen original STJ observations, including both numeric lanes |
| Numeric/path controls | 154 | 77 original/owned pairs: quoted and raw Int32/nullable values, property names, case matching, nested and UTF-8 positions, and effective number policies |
| Independent lifecycle controls | 18 | Six additional original Runtime methods with 57 assertion calls; mutable/frozen/scalar lists, parent identity, failure caching, recursive configuration, filter reentry, options identity and enumerator mutation |
| Typed single-value codec entries | 6 | Original .NET ref-reader/writer or outer-array comparison; two values share the outer cursor/writer and root scope; generated execution uses the owned value entry |
| Metadata API mutation controls | 28 | Fourteen operations on mutable and frozen owners, with full error/parameter/current-value comparison |
| Resolver-result admission | 6 | Null, foreign-type and foreign-options returns under mutable/readonly options, two failures followed by a repaired captured return policy; match independent frozen original .NET observations |
| Missing-metadata resolver display | 2 | An absent resolver and an actual compiled resolver whose virtual ToString returns null; both retain the original `<null>` resource argument and complete error message |

The two original-test selections total **16 original methods, 17 invocations and
145 assertion calls**, not 145 additional main inputs. All selected source bodies,
their JSON attributes and the original TestResolver dependency remain intact;
only registration/container/assertion-shim adaptations are documented. The source
map in [full-stack-sources.md](full-stack-sources.md#e04-effective-runtime-metadata-original-tests-and-adapted-algorithms)
identifies each method and the 142-line original integer parser adaptation.

### 8.1 Exact runtime-metadata admission

The official C# compiler emits the test/DTO/codec PE once. The default metadata
extractor and independent PEReader identity extractor consume those exact bytes;
the experimental compiler then imports that same PE, rather than recompiling
source and assuming token/MVID equality. It materializes the initial metadata and
executes modifiers at runtime through ordinary compiled C# calls. No oracle output
or build-time closure snapshot is an emitter input.

The final metadata contains 102 rows, representing both IncludeFields settings for
51 roots. Its identity audit checks 240 accessor, 136 field, 16 callback and 90
constructor occurrences across those rows; these are not distinct accepted BCL
members. All property-to-accessor associations and field tokens match the actual
PE. The decoded input contains 406 source-method records. Only five explicit
GraphNative bridges and PlanPolicies.SuppressDefault may select native helpers;
the other 400 source-method records are not replaced. This ownership audit does
not claim all 400 bodies were reached by a positive test.

Eighteen parsed metadata/binding mutations reject wrong PE hash, MVID, method token
mapping, property accessor/owner/module, field token, callback module, replacement
of an owned test body and duplicate registration. Added controls reject mismatched
property/field types, duplicate type/profile rows, inconsistent row/type keys, a
malformed type descriptor, unknown root, incorrect closed generic owner and a
foreign callback owner. Four additional **physical file
mutations** alter metadata, token mapping, owned source and the imported PE in
turn; fresh admission rejects each. Restore and rehash each original before the
next replay. Parsed-object controls and physical tampering remain distinct.

The checkpoint-five frozen compiler provenance is
`a0b415001542888561c0c4878f899542ebbcb065aa8749826bb984ecace56249`;
the actual defining/imported PE is
`d11fee630c0c419f6d37fea56def0d64671f4680d0d7cfa324aac47fc9718bfd`.
The custom build-input seal is
`65bb4fa5fd9813ef6744ccb3a3e1ffebb6dbd1fa582c8c8d269805a4c5d61beb`,
and the actual browser bundle is
`bc6a5902d78d148d342ce3a00f705657c9ffa4d48c9f7c50d2f224c6eb2a7bc5`.
The reviewed typed-metadata validator is
`67d2bae8b41e0d2169c84bc093329675b11cdb0c689b597ebf8fbf8eaa0f95f9`.
These identities bind this frozen experiment, not every later compiler change.

### 8.2 Reconstructible semantic controls

The captured-modifier fixture renames properties, orders them stably, wraps actual
getters/setters with a mutable delta and trace, removes one property, or adds an
extra property with compiled accessors. It installs a compiled object factory
and all four serialization callbacks. Mutating a captured delta after metadata
resolution remains observable; changing an external registration does not replace
the retained delegate. Exercise a conditional predicate, an attempted late rename,
a throwing getter and a missing required property. The generic fixture closes
Envelope<Envelope<Int32?>> over an inherited generic property, with nonnull/null
values, case-insensitive incoming names and an unknown-member rejection.

Reconstruct the independent policy controls for WhenWritingNull on nonnullable
defaults, JsonIgnore Never versus a global default, an assigned then cleared
ShouldSerialize, custom properties under global defaults, and clearing an
attribute-derived predicate. Observe the public property order before/after
configuration, exact and case-insensitive duplicate names, required-without-setter,
scalar callback assignment, and child configuration failure before callbacks.
Exercise inner-success/outer-failure and inner-failure/outer-recovery metadata
resolution. Nine numeric controls include nullable/root WriteAsString, declaring
type NumberHandling and quoted whitespace, plus sign, leading zero, overflow,
decimal point and negative integer text. The frozen 32-record original-STJ
comparison is byte-identical at
`b8e961d572beb59658486635e15929154a42e18f63437597fdbc3a32db71172f`.

The expanded numeric corpus tests 22 quoted tokens for Int32 and nullable Int32,
seven raw tokens for both types, 13 object property names and the additional
case/nesting/position/policy controls. Names include a dot, space, quote, backslash,
brackets, slash, dollar, tab, U+2028, empty string, accented text and a surrogate
pair. Compare the actual incoming case variant in an error path, and both LF and
CRLF UTF-8 positions. Require complete integer-text consumption; reject whitespace,
fractional text and overflow according to the pinned parser. All 77 native
original/owned pairs agree before checking both generated variants.

Lifecycle resolution starts with the two equivalent-options orders and a distinct
resolver control before a capacity test can fill the tracker. Assert shared
metadata and first-used factory/Options identity for equivalent readonly options;
the changed case setting and distinct resolver select different contexts. The
separate saturation input keeps 65 readonly options and distinct resolvers
strongly reachable, then resolves an equivalent pair: the exhausted 64-slot
tracker yields independent contexts. Run this one input in a fresh process/page
for each JS variant, and compare with the reviewer's separately frozen .NET
capacity observation. No test depends on when a weak target is collected.

For each of mutable object, readonly object and mutable scalar metadata, execute
12 list operations: two invalid reads; null Add/Insert/two indexer assignments;
invalid RemoveAt/Insert/set; foreign Add/set; and Clear. Check exception priority,
parameter names, readonly flags and unchanged count after failure. After removal,
a property retains its original parent for both re-add validation and later
rename/freeze. Verify cached duplicate-name configuration failures retain exception
identity across equivalent options; changed configuration can build a new object.
Mutually recursive A/B metadata resolves each type once and serializes finite
values. A modifier-list reentry control checks filter counts and exact finally
order; a list enumerator invalidates after Add.

The 28 API controls vary NumberHandling -1/7/8/null as applicable across options,
JsonTypeInfo and JsonPropertyInfo; also test global Always ignore and null/empty
property names, each on mutable and frozen owners. Preserve the observed difference:
options and JsonTypeInfo validate number flags immediately; the original property
setter accepts those values at this stage. Freeze checks precede its ordinary
setter value checks. This corpus must not be rewritten to make all three APIs
share one guessed validator.

The six resolver-result inputs execute three GetTypeInfo calls apiece. Return null,
a contract for ResolverReturnOther instead of ResolverReturnNumber, or the right
type owned by foreign options. Repair the captured return policy before call
three. Mutable options call the factory three times, create separate first/second
errors and succeed on the repaired third request. Readonly options call it once:
null remains a cached null entry but creates three distinct public
NotSupportedException objects; a foreign type or options captures and replays
one InvalidOperationException. Compare complete messages, all pairwise exception
identity flags, per-call counts and actual Type/Options identity, without routing
the result object through the serializer under test.

Two further controls obtain metadata with no resolver, or with a compiled resolver
that returns null and whose virtual ToString also returns null. Compare the full
NotSupportedException message. The missing-metadata resource uses `<null>` for
either missing display value; an empty string is observably wrong. The owned
runtime must execute the actual virtual call before applying that fallback.

### 8.3 Typed value boundary and C10 integration

Compile ReadValue<T>(ref Utf8JsonReader, JsonSerializerOptions, JsonTypeInfo<T>,
RootReadScope) and WriteValue<T>(Utf8JsonWriter, T, JsonSerializerOptions,
JsonTypeInfo<T>) as ordinary methods. Select metadata under equivalent options,
then intentionally pass an unrelated caller options argument. The wrapper derives
effective policy from metadata.Options; the string-number policy therefore
survives. C10 retains its existing argument meanings and expresses the two
qualified services without a new record or duplicate effective-contract cache.

Read two object values, null then an object, and two default-valued objects inside
an already-open array. Compare terminal tokens, consumed byte positions, final
array token, trailing read and exact callback order with original .NET value
overloads. Write object/object and null/object through one outer writer and
dispose that writer once at the root. For a malformed inner integer, compare
the rooted `$[0].Value` error and byte position with original whole-array STJ;
a standalone ref-reader serializer would create a new value-root path instead.
The six original .NET controls and owned .NET entries agree completely; only
the owned-entry branch is counted as generated execution. Unadmitted native STJ
ref-reader/writer overloads reject explicitly, rather than being credited as
separate compiled original methods.

### 8.4 Preserved failures and corrections

The first emitted attempt lacked the decoded method-token map. Re-emitting source
for the metadata consumer then produced a different PE; the identity gate rejected
it. Importing the same already-emitted bytes fixed that error. A broad namespace
binding accidentally selected original test bodies as helpers; the corrected
source-owner gate admits only the six named bridges. Neither failed attempt is
counted as successful user-body execution.

The first independent 67-input run had 27 differences among 66 completed requests
and a reentrant-resolution timeout in each JS variant. The bounded rerun preserved
the timeout and all raw outcomes. Capture the logical managed exception in the
factory's own managed scope, retain first publication, and keep configuration
separate; do not retain a stale exception-dispatch token from a previous frame.
The corrected 67-input run passed in full. The later 221-input corpus exposed
36 nullable observation-label differences and 14 real JSON policy/path differences.
The independent observer-only repair fixes reporting; parser, path, null error and
invalid-property-policy corrections fix serializer behavior. These are distinct
causes and coverage axes.

With the combined compiler baseline, those 221 inputs passed before lifecycle
work. The first 239-input run still had 15 lifecycle differences, repaired by the
weak-context selection, list validation/ownership, generic metadata API and
enumerator algorithms above. The isolated 28-input public mutation corpus then
exposed six further false accepts; retain those failures and the exact repaired
inputs. The independent resolver-result controls then expose all six missing
null/type/options checks. The repaired 34-input isolated API corpus incorporates
the unchanged controls. Two additional resolver-display controls initially fail
because an empty string replaced the original `<null>` resource argument. The
repaired isolated 36-input corpus and final 281-input publication preserve and
pass both controls, with complete raw messages in Node and Chromium.

This establishes the described final-input object/Int32/nullable/string/Boolean,
metadata and single-value entry profile. It does not establish arbitrary converter
factories, every public metadata member, streaming continuation, general collection
codecs, concurrent Worker initialization, unrestricted Code First shape mutation
or the entire System.Text.Json implementation. E03's actual cross-assembly lane
and C10's separately compiled declaration/producer-consumer checks remain separate
evidence; E04 does not retroactively broaden their scope.

Independent review initially reproduced three parsed false accepts in the
otherwise sealed 273-input publication: change Sample.Number metadata to String
while retaining its Int32 getter, duplicate the Int32/IncludeFields=false row, or
change a row key without changing its type descriptor. The physical artifact hash
gate already rejected actual file changes; that fact did not establish semantic
validation of those parsed objects. Preserve the exact three original metadata
objects and replay them against their original PE context. The strengthened gate
now rejects each, verifies key/descriptor/profile uniqueness, closes defining
generic types for getter/setter/field comparisons, and validates declaring
ancestors and callback interface targets. The final publication passes that
stronger gate with its unchanged execution semantics. A transient disk-write
failure during the final integration produced no semantic verdict and is not
counted as either a successful run or a meaningful rejection control.

### 8.5 Rebuild on the composed shared compiler

After the reviewed pinning/comparison/field/expression combination, E04 is emitted
and executed again on shared runtime `d3ac68d1` and lowering `1bbaf513`. Its 20
source files, all three request files, selected providers/bindings and browser
entry remain byte-identical to the prior frozen publication. The new stage again
extracts metadata and imports the same already-emitted PE; no cross-build token
or MVID equality is assumed.

The coordinator and independent reviewer each execute .NET's 281 main inputs,
the separate capacity input and six original value-entry controls. Both Node
variants and both Chromium variants match every complete original main record.
Each variant's capacity control uses a fresh process or browser context. Every
request releases its managed frames and writers; each main host again records
138 creations and disposals. All 496 internal invocation rows and counts are
unchanged, including 287 positively executed generated source keys, seven
ReadValue calls and four WriteValue calls per variant. Positive body counts do
not increase the existing source-test or BCL-member totals.

The reviewer reruns both metadata/identity extractors and obtains byte-identical
stage inputs. It independently rejects all eighteen parsed mutations. The
coordinator reruns the four physical mutation/restoration controls; the reviewer
checks their retained outcomes and the four restored files' current hashes,
without claiming a second physical mutation run.

The two 67,584-byte PEs differ in exactly five identified areas totaling 72 bytes:
COFF timestamp, MVID, CodeView stamp/GUID and PDB checksum. All 406 methods have
identical IL, signatures, EH and local headers; metadata is otherwise identical.
The 406 PDB method records and 1,749 sequence points agree. Twenty source-document
checksums agree while their absolute stage paths differ. The research Host does
not request deterministic compilation, so changed build identities are not a
failure of an asserted deterministic Emit mode. This comparison does not ignore
identity during admission: each new extractor and importer consumes its own exact
PE/MVID.

The new compiler publication is
`0c0dc7d385b9aa67a0cbe5b8fe13225d78a9b81fdbde0e73cbd77bda3ae40434`,
its defining/imported PE is
`372daa03872ad58eae14714aa54a17edac66e09724a2df58f951911f5dda037a`,
and its build-input seal is
`a16de138d4b52cd12d8a4de4313d5de0cb8b207d66ba0ed4349c7f39af02d32a`.
The actual browser bundle is
`4b6f3115005246121deeea619ed3efb10524a7510c42098c0c5b29dea14f42b5`.
Independent delta review is
`d787623def342de81a42ce55f139ecbdf9856fe7e62ad85a6d1ea0ae0892aa2e`;
the byte-level PE comparison is
`568864ecfc8e91a939ad88833f5aa9e0b6cc26926910bf29c3e02a61ba3a260f`.
This rebuild retains E04's existing semantic bounds and original source-span
counts. Public C10 record consumption has its own experiment below.

## 9. FS-R3-E05: public C10 records bind actual compiled value entries

This experiment closes the distinction left explicit in E04: the .NET producer
constructs and transports actual public C10 records, and an independently
implemented consumer binds those records to the emitted codec and factory bodies.
Contracts.dll remains the existing declaration candidate 0.3.0 / wire schema 0.3,
with SHA-256
`03d2d53efc06cdb06dda25ce66b4d60abf18632e36132132cfb638c1f2ff3e5f`.
The producer serializes and deserializes WireContractBundle through that assembly
and checks its actual roundtrip before the JS consumer receives the bytes.

Five unchanged C# input files contain 47 source-method records. Three declared
C10 caller bridges perform Begin/Read/Write binding; GetScope/GetMetadata remain
ordinary compiled C# methods. The six E04 transport/policy bridges remain separate.
Codec and factory bodies are never replaced with JS implementations. The binding
index identifies seven closed type rows and five real method definitions. Four
method targets are reached by the main corpus; ForwardScope has separate positive
dependency controls, so five indexed methods are not counted as five main targets.

### 9.1 Main source execution and lifecycle controls

The nine main inputs consist of E04's six original value-entry comparisons and
three root-factory retry cases. The first six compare original STJ with the owned
entry on .NET before the generated paths are run. The three lifecycle inputs use
zero, one or two initial scope-factory failures over three root attempts. Record
attempts, failures, both factory call counts, remaining failures, successful
metadata identity, distinct per-root scopes, repeated same-root scope identity
and the ordered success/failure trace.

The final ordinary and optimized JS modules reproduce all nine complete native
records in Node and actual Chromium 158.0.8127.0. Each invocation leaves zero
managed frames and active writers. Each variant creates and disposes two writers;
the consumer records 95 activation/call/publication events per variant. Events and
repeated inputs are diagnostic observations, not additional language or codec
features. The browser has no Node Buffer. The C10 consumer binds exact closed
ReadValue/WriteValue references and passes the retained metadata/scope arguments;
it does not read expected results as implementation input.

### 9.2 Preserved caller and carrier counterexamples

An independently compiled original CLR caller supplies eight controls: a matching
null read; mismatched generic Read, Write and GetMetadata; and null-operation
GetScope, GetMetadata, Read and Write. The earlier candidate passed the matching
read but failed all seven negatives. It returned null or wrote `[null]` when the
original throws InvalidCastException, and leaked ordinary JS Error/TypeError for
the remaining generic/null cases. The original wrong-type write leaves an empty
outer array. The repair runs the real generated metadata cast before reader or
writer effects and preserves ordinary managed field/getter behavior.

Six further original CLR controls mutate the carrier itself. Replacing Scope
changes the bad-number path to `$[7].Value`; replacing same-T Metadata with strict
options rejects a quoted integer. A manually constructed carrier with valid fields
reads null. Null Scope, null Metadata and a default constructed carrier each fail
with NullReferenceException. The repaired generated path consumes the current
fields for each value call, including manual carriers, instead of a hidden stale
activation snapshot. These controls compare the fields actually recorded by their
native callers, including exception category and I/O effects; they do not assert
unrecorded full exception-message equality.

### 9.3 Native identity, dependency and transport admission

An independent PEReader proof reads assembly/module identities, MVIDs, selected
type definitions and raw method IL from the actual defining and framework PEs.
Keep this separate from the producer's reflection index. The original candidate
falsely admitted a substituted type token, a zero ReadValue IL hash and a
consistently renamed logical assembly while the real PE was unchanged. Those
internally rehashed index assertions now fail their native joins. A self-consistent
JSON hash is not evidence that a claimed method/type exists in the PE.

The original changed-callee control alters only the quoted-integer branch of the
reachable Write helper: actual native outputs change from 3/-2 to 4/-1, while
the entry-method IL remains unchanged. The old producer emitted an identical
bundle. The repaired closure covers the entire defining PE and actual transitive
helpers/providers/compiler inputs. A separate parsed control removes an actual
metadata provider, then recomputes the declared closure and every affected index,
service, codec and bundle hash. Admission still rejects it because the compiler's
actual dependency table contains the omitted provider.

Service identity has its own positive controls. Add a base-scope registration and
let the selected read-scope factory call the actual ForwardScope(base). Metadata,
Scope and ForwardScope run in order; the forwarded instance is retained even
though both services have the same managed type. A legal two-call Scope factory
runs twice, produces distinct objects and publishes the last result. The old
single-call fingerprint and a change confined to the second call reject under
the complete invocation-list fingerprint. Selected-call argument identities replace
the earlier ambiguous global lookup by service type.

Five actual producer/public-record roundtrips use ASCII, accented text, U+2028,
a supplementary character and U+0085 in ContractId. The earlier JS hash disagreed
with native serialization for the last three valid strings. The versioned
ordinal-key/ASCII-escaped UTF-16 canonical writer gives both implementations an
explicit common hash representation, separately from display/transport escaping.
The numeric transport profile admits safe integers only. This does not establish
all polymorphic C10 variants or arbitrary managed floating/wide numeric values as
plain JSON numbers.

The 37 original parsed controls remain separate from those added reviews. They
cover required service tables, registration/reference identity, activation and
failure/publication policy, closed types and methods, exact argument/ref roles,
reader/writer ownership, ambiguous codec selection and an actual compatible
factory cycle. Each rejects before managed calls. An unrehashed content mutation
rejects separately; both explicit codec IDs still select after a valid duplicate
ValueType control. The later review retains three original null Codec/type-index/
method-index rows that leaked TypeError. The final parser rejects those unchanged
JSON inputs with C10R024/C10R007/C10R008, without executing a managed body.
Eight additional current-stage controls per variant reject a null index, missing
Types table, null Methods table, null type key, null method reference, null
parameter row, wrong parameter position and null codec. The last repeats the
codec-row defect against the new stage; these controls are not eight new features.

### 9.4 Final frozen publication and remaining scope

The final publication uses the composed shared runtime and has compiler provenance
`d2c55bab7c032cc063eb080525c41c8c5583e50876e74105920874af3656c46c`,
defining/imported PE
`8397dc11bba8e55d71054cc66405cbecb0cfac1cb5f5837dd1f11af007d773a5`
and actual browser bundle
`325ed8c6e4001295e71ee7b05fc58e8817d908492c5c6d808314948ffc9e9185`.
Fourteen validation-tool inputs, including the gate's consumer and imported E04
validator, are sealed alongside the executable dependency closure. Earlier failed
candidates, the original caller/field/identity/callee/Unicode controls and the
intermediate passing subsets are preserved as their own evidence.

Independent review executes the identity, provider-omission, multicast, same-type
dependency, changed-callee and five native Unicode controls on v4. The final v5
changes only structural index/codec admission and parameter-position validation.
The reviewer checks those code deltas, actual 47-method IL/signature/EH agreement,
metadata apart from MVID, 47 PDB method records and five source checksums. It reruns
both native nine-input branches, both Node/Chromium variants, all eight caller and
six carrier controls per variant, the 37 original parsed controls and the eight
new structural controls. The three frozen v4 null-input files also run unchanged
with the new consumer against both original v4 runtime contexts. The unchanged
v4 closure/Unicode mechanisms retain their v4 execution evidence; they are not
misreported as a second v5 campaign.

The parsed semantic controls execute the exact sealed gate's semantic suffix with
the specified substituted objects, with the complete physical publication gate
passing before and after. They are not separate compiled publications or physical
file-mutation runs. The changed-callee check reuses the preserved actual mutant PE
and executes the repaired native producer to establish fingerprint invalidation;
it does not claim a new generated-mutant execution.

The final independent review is
`f717d1557004a9771b57ae8219d0cf307f0ac93919eaca72aba3112b96b9a353`.
The coordinator verifies its seventeen referenced reports, ten identical stage
files, ten unchanged root tools and the exact two changed tools, and reruns both
v4 and v5 full publication gates. That separate record/seal audit is
`ef1d4c8a245e5c980204cbc2f36504f9386ff9825b838d9533dfa24408752152`.
It does not claim a second coordinator execution of every independent control.

This proves the stated static-call, final-input, single-value and root-operation
profile over real public records and generated bodies. It does not implement
every C10 receiver/lifetime variant, general collection/converter shape, streaming
continuation, cross-module consumer or concurrent Worker initialization. The
declaration unit and its 116 synthetic protocol checks retain their separate
scope. The implementation algorithm, current-field semantics and versioned
closure/hash rules are in
[full-stack-implementation §§13.6–13.7](full-stack-implementation.md#136-executable-public-record-admission-and-retained-argument-identity).

## 10. FS-R3-E06: configured instance records across managed modules

E06 transports real public CodecRequirement, WireServiceBindingPlan and nonnull
ServiceWireReceiver records against the same Contracts.dll and wire schema 0.3.
RetainedConfiguration has Factory=null; the consumer uses the actual already
registered ConfiguredTokenConverter instance. It does not reconstruct its captured
state or duplicate the E03 converter/reader/writer algorithms. The exact source
lineage is in
[full-stack-sources](full-stack-sources.md#e06-configured-instance-and-cross-module-source-lineage).

Four actual PEs define Services, Bridge, Codecs and App separately. The defining
Services PE is the original E03 artifact, SHA-256
`9ee0b1bec560015c59558f4a1900e119440c3e884fbc426b4db14903642a5413`.
All four PE bytes, seven C# source files and request bytes are unchanged between
the independently reviewed initial baseline and final admission candidate. The
final candidate performs fresh PE import and native replay, without a new Roslyn
Emit of those four assemblies. Its 84 source-method records include twelve selected
bridges: ten existing reader/writer/options entries and the two C10 call wrappers.
GetReceiver and all converter/codec bodies remain ordinary compiled C#. The 72
unreplaced source records are not a claim that all those methods execute.

### 10.1 Actual source execution and instance observations

The fifteen main inputs contain the original Token scenarios 03, 15, 23 and 29
at offsets 0 and 17, plus seven authored controls. The eight original selections
match the original STJ oracle's full recorded outcomes and remain part of the
fifteen-input vector; they are not eight additional C10 requests.

| Control | Required observation |
| --- | --- |
| Same configuration, distinct options/instances | Independent counters, exact retained identities and repeated use of the first instance |
| Different caller options | Read/Write receive the caller's actual options; converter Owner remains the registration's original options |
| Registered null | Managed NullReferenceException before converter-body effects |
| Missing registration | Existing registered-options lookup throws KeyNotFoundException |
| Wrong-type registration | Original compiled managed cast throws InvalidCastException |
| Duplicate registration | Original registration rejects before a value call |
| Later external dictionary replacement | The already registered original instance remains in use |

The final native fifteen-input run and ordinary/optimized Node and actual Chromium
158.0.8127.0 runs agree on every recorded Outcome/InstanceOutcome field. Per host
and variant, actual converter Read executes fourteen times and Write nine times.
The 24 C10 value-call events include those 23 target calls and one null-receiver
attempt; they are not 24 positive target-body executions. Each variant creates and
disposes nine writers, with zero active writers and managed frames after every
input. The browser has no Node Buffer. These records do not include exception
messages or arbitrary object graphs.

### 10.2 Identity, physical controls and public-record transport

The producer index contains seven type rows and two actual target methods. The
independent PEReader associates assembly/module identity, MVID/PE SHA, type token,
name, attributes/base type and selected method token/owner/name/IL. The final
candidate adds the PE-backed IsSealed/IsValueType comparisons missing from the
initial gate. Merely editing the flags and recomputing the artifact hashes cannot
change the admitted type facts.

The implementation closure contains 118 inputs, including all four PEs, actual
transitive provider/helper/compiler/host dependencies, binding configuration and
25 exact build/validation inputs with preserved copies. The two generated wire
JSON outputs have explicit cycle exclusions and separate content/publication
identity checks. Expected outcomes are verification inputs, not codec algorithms.

Forty-nine parsed semantic/structural cases execute against each variant: 98
dedicated C10I refusals with no managed calls or remaining frames. They cover
receiver discrimination and exact registration references, null-factory legality,
null/shape/callback ownership, argument/ref/ordinal roles, defining-module targets,
and null/duplicate or inconsistent type/method/index rows.

The owner also actually executes 23 controls on the then-unsealed owned candidate,
restoring bytes and rerunning the complete gate after each one:

- Four raw physical edits: defining PE, caller-options provider, generated module
  and validation-tool copy.
- Fourteen physically replaced index controls with recomputed artifact hashes:
  module/type/method identity, including four sealed/value-type flag mutations.
- Two dependency controls: omission of an actual provider with closure/service/
  codec/bundle hashes recomputed; and a changed actual provider retaining the old
  service/codec implementation fingerprint.
- Three actual emitter invocations: missing bridge, duplicate bridge and attempted
  replacement of the original converter body. Each rejects before output writes.

Five actual native public-record roundtrips use ASCII, accented text, U+2028, a
supplementary character and U+0085. Native canonical bytes and JS hashes agree for
the nonnull ServiceWireReceiver/null-Factory representation. Twenty separate hash
controls reject default-serialization and stale receiver/registration/factory
representations. They are distinct from the application-input vector. The first
object-erased canonical-root failure and its extra root discriminator are retained;
the repair uses typed Canonical<T> and explicit receiver polymorphism. This is not
acceptance of all polymorphic public-record variants.

The real changed-callee PE alters only Token's constructor assignment from value
to value + 1. Both direct converter method-index entries remain identical, but
seven of the fifteen native outcomes change. The final native producer also runs
against that same preserved mutant and changes both implementation fingerprints.
The physical gate rejects the stale PE. No generated-mutant JS execution is claimed.
The separate first-build dependency-walker failure, caused by checking existence
before honoring the two not-yet-produced wire exclusions, is preserved as a build
failure before JS emission, not a semantic comparison result.

### 10.3 Final seal, independent review and remaining scope

The final publication is
`aa6731b80a31947f02a9a8c65f8ed427017ab5877ca75a6878ef611ef49d01cd`,
stage seal
`9bb13693d4ff317df6b7a093006e55f196fe3b712cfdf5a327c0f608fe1c5c37`
and actual browser bundle
`e070f4f1400ddb403463ca365a7eeb5250726a3212891cbe56da5c2f53081ac6`.
The owner's complete source/result/control audit is
`c11f458bb98d0cbb1cef86fcc92b2a8c3ac4f9adf6b4b9560265f104dc24c4ab`.

The coordinator independently reruns native fifteen, both fifteen-input Node and
Chromium variants, 49 parsed controls per variant, five native public-record
roundtrips and twenty hash controls. It reruns the preserved mutant's fifteen
native inputs, confirms the same seven differences, and executes the final producer
and independent PEReader against original and mutant PEs. The direct Read/Write
entries remain equal. The eight original STJ selections retain the coordinator's
separate baseline original-oracle replay with byte-identical source/PE/request
joins. The final review is
`88d38c69f750948e6116ea56dcf3d80177436f79e4f07fa6a88f09ebede4c3cd`.

That reviewer audits all 23 physical controls' saved mutant bytes and restoration;
it does **not** reexecute those physical controls. Both full seals remain unchanged:
224 stage files/77 external snapshots/25 tool copies for the final candidate and
210/71/20 for the first baseline. These seal counts describe preserved records,
not independent semantic features or method coverage.

This evidence closes the specified configured-instance, Factory=null and
cross-module connection. It adds no upstream member/test credit and does not
establish arbitrary converters, interface dispatch, streaming/async continuation
or every service activation. The unchanged Token.Read neither advances its reader
nor uses typeToConvert; ref-signature/location and scalar cursor observations
cannot establish those broader behaviors. Future shared-core composition needs
fresh affected publications and current host-fact production. The concrete
admission, retained identity and hash rules are in
[full-stack-implementation §13.8](full-stack-implementation.md#138-configured-instance-receivers-across-managed-modules).

### 10.4 Private producer consistency and initializer repair

A separate private increment audits eleven metadata-producing source roles and
six frozen E04/E05/E06 decoded modules against the approved dynamic host's three
runtime facts: simpleName, isAbstract and hasPublicParameterlessConstructor. It
keeps serializer descriptions, C10 type keys and PE identity tables distinct from
the authoritative runtime TypeDef/header producer. The existing publications stay
unchanged; this audit does not retroactively add fields to their decoded records.

The original MultiHost source adapter contains eleven replacements. Ten match
once; its outdated moduleInitializer insertion matches zero times and silently
omits the association. The new private adapter checks every replacement's exact
cardinality and fixes that anchor. Both independent E03 serializer-metadata source
rewrites also match exactly once and reproduce the frozen adapted source.

Two private hosts import the same three tiny PEs. The native/reflection/raw-PE
differential checks nineteen independently enumerated owned definitions and all
546 external-header occurrences, representing 197 distinct external headers.
Two synthetic module records are separate from those nineteen reflected types.
The corrected projection has eighteen owning-module initializer associations;
the old projection has none and fails the association check. Seven mutations
cover missing simple names, flipped abstract/constructor facts in owned and
external rows, and removal of an independently enumerated owned type. All reject.
The same-named Twin types in two assemblies retain distinct keys and different
constructor facts. Abstract/public-ctor, optional-argument ctor, implicit/explicit
struct ctor and nested generic names are facts checks, not new() constraint credit.

The subsequent static-JS increment uses those unchanged PEs and the approved
private dynamic runtime. Native execution under each host returns 17 and 29 for
the two module initializers, followed by ``Inner`1``, Twin and Twin for the three name
requests. The old ordinary and optimized modules each return 0,0 for the initializer
requests: two real full-record differences per variant. Both corrected variants
match all five native records. Every case leaves zero frames. The linker records
zero old versus six corrected initializer dependency edges; these six edges do
not represent six distinct initializers. There are two actual module initializers.

The native proof checkpoint is
`f99342115af0efb9f45610869a4adb01fabc5fb33048c61b5dd835e3b0574069`
and its independent build/import/native review is
`c51b18069b7e795ce9a8334994deccded9ff4bf5642e5f4ecd90238a0dd39d7a`.
The separate old/new JS checkpoint is
`c380862e41da95c0d5e4371fecfe4a79641050a70add6c3dc291ddb671e9bfeb`
and its independent actual replay is
`a9d0acdd558fafa740507b9cd3f398e517c27aa708cc2fad7b2da19a8ccee630`.
That reviewer executes both native hosts and all four JS modules, reproduces the
two old failures and corrected matches, and verifies the sixteen new files and
thirteen JS dependencies plus the original 106-file/198-input native seal before
and after execution.

This is an additional private producer/initialization proof, outside E06's fifteen
application inputs. It is not a shared-core merge, a new upstream test, arbitrary
runtime reflection support or a completed default-struct layout producer. E06's
original PEs have no module initializer. Future integration must preserve both
the corrected facts and an explicit cross-module valueLayouts union once that
separate producer is reviewed. See
[implementation §13.9](full-stack-implementation.md#139-consistent-metadata-facts-and-scoped-module-initialization).


## 11. FS-R3-E07 effective-contract records and compiled cache publication

E07 resumes the existing native/protocol preparation without rebuilding its
source or oracle setup. The four exact Services, Bridge, Codecs and App PEs are
freshly imported by the independently corrected scoped metadata host. Native
execution of all twenty-five requests is byte-identical to the preserved native
checkpoint. The emitted route uses the actual public C10 records and one direct
instance factory. This is an extension of E03/E06's finite service profile, not
new upstream test or public-member credit.

### 11.1 Original bodies, cache identity and execution

Services, Transport and the original Cases source remain byte-identical to E03.
The earlier preparation changes Codecs only at four counted occurrences: one
retained registration before Freeze, one factory invocation, and two qualified
cache-key uses. Normalizing those substitutions restores the complete original
file. The unchanged compiled SampleScope remains the sole Find/Capture/Cache/Throw
owner. GetReceiver's original registration lookup/cast and ResolveSample's body
remain generated C#. Exactly eleven declared native bridges are selected: ten
existing reader/writer/options leaves and CreateSelection. No original service,
codec, factory, callback or cache body is replaced by expected output or a second
JavaScript implementation.

The native producer roundtrips two Services entries, one nonnull effective
Factory/ServiceWireReceiver and zero Codecs entries using the unchanged 806-type
Contracts assembly. The effective service's result type is CallbackSelection;
MetadataType is the exact closed Sample definition. A native metadata reader
joins three selected types and one target method to actual PE type flags,
module/MVID/content and token/owner/name/IL. Two Bridge constants match the
qualified retained registration and canonical closed-metadata cache key.

| Evidence axis | Actual executed scope |
| --- | --- |
| Original E03/STJ cases | Scenarios 30–37, offsets 0/17: sixteen selected complete records |
| Added managed controls | Nine requests for lazy/cache/error/options/registration/key identities |
| Native caller | Twenty-five requests against the same four PEs |
| Static JavaScript | Twenty-five requests in each ordinary and optimized Node output |
| Actual browser | The same twenty-five requests in each output under Linux Chromium 158.0.8127.0 |
| Factory activity | Thirty-two recorded direct-instance attempts per output; repeated requests are not thirty-two independent features |
| Resources | Ten created and ten disposed writers per output; zero active writers and EH frames after every request |

All six Outcome fields agree with native observations. The first sixteen also
agree with the preserved original STJ cases; they are part of the twenty-five,
not an additional corpus. Both terminal reentry orders remain in the original
scenarios. The new outer-filter control shows that a winning inner success
suppresses the subsequently thrown outer failure. Missing registration,
present-null receiver and wrong receiver type preserve KeyNotFoundException,
NullReferenceException and InvalidCastException respectively, including stored
ExceptionDispatchInfo and repeated exception identity. Equal configurations with
different options do not share selected objects. A legacy `type:Sample` entry
remains untouched. Browser execution has no Node Buffer or page errors.

### 11.2 Admission and canonical transport controls

Thirty-five distinct parsed mutations run against each emitted runtime, for
seventy refusal observations. They cover missing/duplicate registrations; wrong
lifetimes and activation/failure/publication combinations; null/empty/unadmitted
multicast factories; missing/wrong receiver identity; incorrect direct/static/
virtual/constraint/generic/module targets; unexpected parameters; malformed or
duplicate type/method/module rows; stale runtime/return/owner identities; a stale
cache key or different MetadataType; and an unadmitted codec table. The bundle
content hash is recomputed before semantic admission, so a stale raw hash cannot
stand in for these checks. All refuse with the intended diagnostic prefix before
managed calls, and every request leaves zero frames.

Five additional native public-record roundtrips use ASCII, accented text, U+2028,
a supplementary character and U+0085 in the contract identity. Canonical native
bytes and JavaScript hashes agree for the nonnull effective-factory shape. Fifteen
separate stale-hash mutations change failure policy, remove the factory or change
MetadataType and are refused. These controls are protocol evidence, not additional
application scenarios or execution of an unadmitted service profile.

### 11.3 Private publication and independent review

The connected private checkpoint is
`ac61672bb44a335a0c97b6319bcf2e3549472c06c1f9257d50df9463a58fb428`;
its emitted provenance is
`282e0fe5149c58525913ed86597e1736c93cad4fb3b24957e6a1c374181217df`
and the actual browser bundle is
`1afcd566965e6d273af7aef1570cf57b9d82c723ee01daf483457aa1663292bc`.
The seal covers 191 files and 100 implementation-closure inputs. Those inventories
are not semantic or member counts. The compiler core is still checkpoint seven
for this private run; subsequent composed-core adoption needs its own fresh
publication. The independent reviewer actually reruns all twenty-five native inputs and both
Node/Chromium variants, seventy parsed refusals, five native protocol roundtrips
and fifteen hash refusals. It checks the four original PEs, the original business
source bytes, all 191 sealed files and all 100 closure inputs, then verifies that
SampleScope/GetReceiver/ResolveSample remain generated and that only the stated
eleven bridges are replaced. Its bounded acceptance report is
`4f4f3399a3194f86300372733c65dbd86a9f7966fc8be961bc7e53cdaba2a26b`.
The later composition review recounts eight unique business C# source files,
correcting the old report's nine-file inventory label. PE/source-byte equality
and the sixteen-plus-nine request split are unaffected by this counting correction.
The new source and adapter remain outside the documentation repositories.

This evidence establishes the stated effective-contract, first-terminal-entry
and direct-instance factory path. It does not establish arbitrary factories,
service lifetimes, metadata families, async/streaming activation or all C03 nodes.
[Implementation §13.10](full-stack-implementation.md#1310-effective-contract-factories-and-one-compiled-publication-owner)
provides the exact algorithm, finite replacement boundary and reconstruction
recipe for the future implementation packets.

## 12. Fresh E04–E07 publications on the composed compiler

The reviewed dynamic, memory, hash and metadata repairs now have separate fresh
E04, E05, E06 and E07 publications. These preserve the original business sources,
exact native PEs, requests and expected observations. They import, lower and emit
again with the composed runtime whose SHA-256 is
`807bf36232d0f55131340a227221565d50ac5bf62c174f6f94f6269802421201`.
E04/E05 use the ordinary producer without changing their unscoped identities;
E06/E07 use the reviewed selected-assembly producer and require every module's
layout table. The earlier private stages retain their own evidence identities.

### 12.1 Scope, provider closure and executed observations

| Publication | Preserved inputs and imported methods | Native and each Node/Chromium variant | Resource observations per variant |
| --- | --- | --- | --- |
| E04 composed | One exact PE; twenty business source files; 406 method records; six declared bridges | 281 main inputs and one isolated capacity input; six additional native-only value controls remain separate | Main batch 69 writer creations/disposals; capacity 0/0 |
| E05 composed | One exact PE; five business source files; 47 method records | Nine original-native and nine owned-native observations; the corresponding nine generated inputs | 95 consumer events and two balanced writers |
| E06 composed v2 | Four exact PEs; seven business source files; 84 method records; twelve declared bridges | Fifteen configured-instance inputs | Fourteen original Read calls, nine Write calls, 24 factory events and nine balanced writers |
| E07 composed v2 | Four exact PEs; eight unique business source files; eleven declared bridges | Twenty-five effective-contract inputs, including sixteen original-STJ comparisons and nine authored controls | 32 factory events and ten balanced writers |

Every recorded result field agrees with the appropriate original native caller.
Both ordinary and optimized JavaScript run in Node and Linux Chromium
158.0.8127.0. Every request leaves zero EH frames and active writers; the browser
has no Node Buffer dependency or page errors. Method records, factory events,
writer counts and native-only controls are not independent feature counts.

The complete module graphs contain 25 E04, 29 E05 and 58 E06/E07 dependencies.
All selected compiler/runtime/provider imports resolve to the intended composed
closure. An initial E06/E07 preparation still selected an older text parser/casing
path. Although the selected source bytes matched, that preparation could not
support the new closure claim. The preserved first preparation is superseded by
separate v2 publications with relocated direct and transitive paths. A new guard
rejects a stale provider path before publication, including an unchanged source
file under the wrong compiler root. Expected records and managed algorithms were
not changed to obtain the final result.

E06's four tables contain 6/5/8/11 layouts: thirty occurrences and eleven distinct
scoped keys. E07 has 6/6/8/10: thirty occurrences and ten distinct keys. Each union
rejects a missing table from any of the four modules, a conflicting duplicate
layout and a duplicate assembly identity. Structurally identical duplicate
layouts are retained once. Importing only the first module's table is insufficient.
The earlier three-PE initializer/layout proofs remain separate from these actual
serializer publications.

### 12.2 Admission controls and independent review

Owner execution repeats each affected admission suite against the new stage:
E04's eighteen parsed and four physical controls; E05's thirty-seven parsed,
caller/carrier and selected-entry controls; E06's 49 parsed controls per output,
23 physical/emitter controls, five native protocol roundtrips and twenty hash
refusals; E07's 35 parsed controls per output, five protocol roundtrips and fifteen
hash refusals. E05 also retains its separately identified Unicode/numeric,
null/structural, provider-omission, multicast and original-mutant producer checks.
These are admission and protocol observations, not additional application cases.

Independent review actually repeats all four main native/Node/Chromium profiles.
E04 repeats the 281+1 and six native-only observations, eighteen parsed refusals
and both native metadata readers. E05 repeats both nine-input native callers,
the two generated/browser routes, eight caller and six carrier controls in native
and both JS outputs, thirty-seven parsed refusals, explicit codec selection and
stale-hash rejection. Its original producer and PE reader reproduce the current
stage documents exactly. E06/E07 additionally perform four fresh same-PE imports
each and compare all decoded output bytes with the stage, repeat their parsed
and canonical-protocol suites, and independently exercise all six union refusals.
E07 also actually rejects a transitive old-provider selection.

Physical controls have a different independent-review scope: E04's four and
E06's 23 were executed by the integration owner. The E04 reviewer audits the
owner's current report and restored input hashes; the E06 reviewer additionally
checks saved mutant bytes and restoration. Neither repeats mutation of the frozen
publication. E06's preserved changed-callee experiment has fifteen native inputs,
seven changed observations and actual producer-fingerprint invalidation; that
owner execution is record-audited, not claimed as a second reviewer execution or
as execution of a changed-callee JS module. E05's additional controls beyond the
explicit reviewer list likewise retain their owner-execution evidence.

The reviewer confirms unchanged business-source/PE identities and original
consumer, cache and bridge algorithms. Fresh native identity/record production
matches the current publication byte for byte. Final gates pass after execution:
94 sealed E04 files, 108 E05 files, E06's 125 closure inputs and E07's 196 sealed
files/109 closure inputs remain unchanged. These seal inventories serve identity
checks, not semantic coverage credit.

| Publication | Owner checkpoint SHA-256 | Emitted provenance SHA-256 | Independent review SHA-256 |
| --- | --- | --- | --- |
| E04 composed | `80b99e624d238516fa0951eac497bb7e29324ed781f575f11c1b494d86829299` | `d0a48032222eb82f76c2f6be2b2dc08a15d38b72affcda234adeb170b365b5ba` | `cc9d976526e54748abd759347f030f45812d19ff4240854ac799329e932c0b85` |
| E05 composed | `4664ed6aae41c5e33b42967e2a908137b8a66047cde0c1675a3ca4d197f54c71` | `d2bde246661758499f48f82b846425e5ce98ca9a12e8096982b091eeb40afd99` | `a0cfff4405007d13687033010ff3e3514a82f0b55cc3cffd489df6904812b40a` |
| E06 composed v2 | `dc72aafac522364a98cdc12349b7d1cea05caa132902e9e8e991f5e45c582dcf` | `ceaffd7addab8953291706995f8fa990e92d201d1cd759ccc3c11d64b6a05450` | `5620212f61b82c4422e26f666c94f29e4cbbc40c298fb49d45a13712072cb6da` |
| E07 composed v2 | `ed68c11efb9a9d7a33fe38e9b55babf6cffe9b16ed1507478d298aa48961c33e` | `a3891f3f9248026afc7ed95b3876bcbbc8c012181aad838514266f63d7d6a507` | `fbf2ac9467dada567659a53561c04ef4442ba1d357ec258b101ad70a632bbcd9` |

This closes the required fresh composition for these four finite profiles. It
does not turn every older Full Stack publication into a test of this core, add
upstream source/test/member credit, or accept arbitrary factories, lifetimes,
metadata families, async activation, streaming or worker concurrency. The exact
integration algorithm and ownership boundary are in
[implementation §13.11](full-stack-implementation.md#1311-composed-publications-and-required-layout-union).
