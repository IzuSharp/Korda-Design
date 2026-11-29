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
