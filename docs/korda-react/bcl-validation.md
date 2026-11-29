# BCL local validation ledger

## Evidence rules and environment

The local baseline is .NET SDK 11.0.100 / Runtime 11.0.0 on Debian Linux x64, Roslyn 5.12.0 and Node 24.22.3. Runtime source is pinned to `deae2e32bf0e018e09d64597b7c59b62b73bb3ce` (v11.0.0, MIT). Exact API declarations and extraction counts are in [bcl-members.md](bcl-members.md); algorithms and semantics are in [bcl-implementation.md](bcl-implementation.md).

Tests below distinguish **metadata extraction**, **source-based JS algorithm ports**, and **real generated C# callers**. A seed/input combination is a test case, not a separate supported language feature or BCL member. Temporary prototypes, raw metadata, compiled outputs and logs remain outside the repositories.

The generated lane used real C# source, official Roslyn binding/facts and emitted PE, a static IL importer, typed owned IR, semantic lowering and Babel-printed ordinary JavaScript functions. Both unoptimized and optimized emitted modules were executed. This evidence does not claim that every public-IOperation frontend adapter or the entire production compiler is complete.

## BCL-R2-E01: List/Dictionary algorithm differential

**Observed:** 123 scenarios, 4,340 per-operation observations, zero differences between real .NET operations and the source-based ordinary-JS ports. This lane directly tests the algorithms; it is not generated-caller evidence.

Each observation includes return value, managed exception type, `ArgumentException.ParamName`, full collection state/order, count, capacity and comparer/predicate trace. Forty scenarios are deterministic seeded 100-operation sequences. The remainder are concrete boundary, mutation, comparer and adapted official-test cases.

Official adaptation sources at the fixed Runtime pin:

- [`Dictionary.Generic.Tests.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Collections/tests/Generic/Dictionary/Dictionary.Generic.Tests.cs): `EnsureCapacity_Generic_CapacityIsSetToPrimeNumberLargerOrEqualToRequested` with 13/15/17→17; invalid capacities; collision/clear/trim behavior; real versus no-op enumerator invalidation.
- [`List.Generic.Tests.Remove.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Collections/tests/Generic/List/List.Generic.Tests.Remove.cs): `RemoveAll` all/none/default/null and `RemoveRange` tuples `(10,3,3)`, `(10,0,10)`, `(10,10,0)`, `(10,5,5)`, `(10,0,5)`, `(10,1,9)`, `(10,9,1)`, `(10,2,8)`, `(10,8,2)` plus invalid grids.
- Self/range insertion probes cover the collection/enumerable algorithms. They do **not** certify the distinct `ReadOnlySpan<T>` extension overload present in `List.Generic.Tests.InsertRange.cs`.

Additional probes preserve predicate failure mid-compaction, capacity/trim return values, key collisions, reused free slots, iterator current/default states, removal/clear during enumeration, duplicate insertion and failure-state snapshots. The port retains the selected prime-table/bucket/entry algorithms rather than replacing collections with native JS containers.

## BCL-R2-E02: generated collection callers

**Observed:** one C# source, seven methods, 323 typed IR nodes, 35 requests (five seeds per method), both emitted variants with zero differences and zero remaining managed EH frames.

Entrypoints: list mutation/indexing/capacity; list `foreach`; list version invalidation; dictionary mutation/lookup/`out`; dictionary `foreach`/key-value copying; dictionary removal during enumeration; dictionary real trim invalidation. Seeds are `-2, 0, 1, 123, 999`.

The helper boundary uses exact CLR member keys and closed generic descriptors. `TryGetValue` writes through a real generated managed location. Constructor/accessor/loop/catch behavior belongs to actual compiled C# source. The algorithm bodies called by those functions are the separately identified source ports.

## BCL-R2-E03: generated copy, comparer and exception timing

**Observed:** five C# types, fifteen compiled methods, 338 typed IR nodes; seven public scenario entrypoints × five seeds = 35 requests. Both emitted variants pass all requests with zero remaining EH frames.

| Scenario | Required observation |
|---|---|
| Copied list enumerator | Advancing the copy does not advance the original; both refer to the same list |
| Copied dictionary enumerator | Copied current pair and independent cursor |
| Default enumerators | Generic current is default; each `MoveNext` throws `NullReferenceException` |
| Struct in list | Changing a retrieved value field does not change the stored struct; its referenced `Cell` remains shared |
| Struct dictionary value | The same copy/reference rule holds through insert/get |
| Source custom equality comparer | Modulo-equivalent keys overwrite/find correctly, and generated callback counters match .NET |
| Throwing source comparer in binary search | `compare;finally;filter:InvalidOperationException;catch;` |

The last row forced a real architecture correction: the BCL helper's own managed catch scope must exist before comparator invocation. A plain JS catch cannot wrap a dispatch token after an outer filter has already run.

## BCL-R2-E04: generated string-handler and identity probes

**Observed:** one C# type, four methods, 135 typed IR nodes; twenty requests covering `int.MinValue, -2, 0, 1, int.MaxValue`. Both variants pass all requests with zero remaining EH frames.

- A `List<string>` trace survives `ToArray` and subsequent `Clear`, with the correct managed string contents.
- A copied interpolated-string handler shares its buffer and has an independent position. The alias observation is `AC/AC` before the final permitted clear.
- Empty `List<string>.ToArray` results share the list-specific singleton, are distinct from `Array.Empty<string>()`, and the latter is stable across calls.
- Integer, Boolean, null and string interpolation preserves spelling and null-as-empty formatting behavior.

Two failures were diagnosed and fixed before this result: array `String.Concat` had treated the array as one JS value and introduced commas; constrained external-value `Object.ToString` had lost the exact override slot. The fixes are exact member replacement and generic external-slot metadata, respectively.

## BCL-R2-E05: generated comparer/record/StringBuilder integration

This group compiles five types and 42 methods (640 typed IR nodes), with eight public entrypoints and five seeds. It covers record and record-struct equality/hash invariants/printing, source `IEquatable<T>` and `IComparable<T>`, nullable equality/ordering, distinct managed strings compared through both `string` and `object`, closed-type comparer singleton identity, chunked builder append/virtual `ToString`, and the maximum-capacity edge.

The first run passed 35 of 40 requests; record printing exposed `EnsureSufficientExecutionStack` as a real missing dependency. The core then added a declared logical-depth guard rather than an unconditional no-op. **The actual final rerun passed all 40 requests in each emitted variant, with zero remaining EH frames.** Randomized public hash values are not compared numerically between independent processes; equal-value/hash consistency and observable collection/record behavior are compared.

## Reproduction contract for production acceptance

Retain the fixed upstream test methods/data and the exact C# scenario bodies described here. A replacement production run must compile those bodies through the actual product components, execute official .NET and both generated optimization modes, and compare the same observations. It must not select a handwritten expected answer by case name.

Use the common runner contract:

```sh
node tests/JavaScript/Conformance/run.mjs --suite bcl --configuration Release --require-generated
```

The runner's generated requirement applies to every lane called generated. Isolated algorithm/property tests remain valuable and must keep their own evidence label. Exception/identity/ordering observations supplement numeric output, and the absence of remaining EH activations is a required cleanup check.

## BCL-R2-E06: generated LINQ and checked Sum profiles

**Observed generated lane:** 8 types, 35 emitted methods, 662 typed nodes; 9 public entrypoints and 91 requests. Both ordinary and optimized output pass with zero residual managed exception frames. Thirty-five requests exercise deferred source/callback/disposal order, recovery after selector failure, source-sensitive Any/Count, mutation during a list predicate's captured-span terminal path, early First disposal, Range/Aggregate and basic terminals. Fifty-six requests exercise two Sum entrypoints at lengths `31,32,33,64,127,128,129` across four overflow-sensitive input patterns.

The selected Runtime algorithms are documented in [bcl-implementation.md](bcl-implementation.md#9-linq-iterators-dispatch-by-source-kind-and-terminal-operation). A selector that throws on element 2 leaves its iterator available for a manual subsequent `MoveNext` yielding element 3. Array Select `Any` can skip the selector, while Count evaluates it. A List.Where terminal predicate that appends an item sees the originally captured length. These observations are generated C# callbacks and actual source iterators, not manually chosen result strings.

**Separate algorithm/configuration lane:** 28 input arrays × 3 actual .NET runtime configurations = 84 comparisons with the logical-lane JS Sum port, all passing. The default Linux x64 process reported hardware acceleration and `Vector<int>.Count == 8`; `DOTNET_EnableHWIntrinsic=0` reported no hardware acceleration; `DOTNET_EnableAVX=0` reported four Int32 lanes with hardware acceleration. Array/span Sum versus forced enumerable Sum differed on 18 of 28 default cases, zero with intrinsics disabled, and 21 with AVX disabled. The difference is intermediate checked-overflow order, not floating-point approximation.

This experiment establishes the need for an explicit reduction profile. The generated lane selects the current eight-lane Int32 policy; it is not a universal claim about all Linux CPUs. The published API exception documentation does not fix a hardware vector lane count. Code sharing requiring deterministic intermediate overflow must choose a common policy on both endpoints. Exact source: `System.Linq/src/System/Linq/Sum.cs`, `SumSignedIntegersVectorized`, at Runtime `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`.

## BCL-R2-E07: generated HashSet, Queue and Stack

**Observed:** 5 types, 12 emitted methods, 494 typed nodes; 10 entrypoints × five seeds = 50 requests. Both output variants pass with zero residual EH frames. Seeds: `-2,0,1,123,999`.

| Scenario | Actual compared observation |
|---|---|
| HashSet union/intersection/symmetric difference | Duplicate inputs do not repeatedly toggle; count, enumeration and SetEquals agree |
| HashSet null / equal distinct strings | Null accepted; equal string is not inserted again; TryGetValue returns original managed string identity |
| HashSet capacity / remove / clear | Existing enumerator follows current Runtime version rules |
| HashSet actual trim | Enumerator invalidated |
| RemoveWhere predicate removes its own element | Only successful post-predicate removals contribute to returned count |
| Queue ring wrap and trim | Logical order, count and capacity agree after wrap/growth |
| Queue growth | Existing enumerator invalidated |
| Copied Stack enumerator with grow/trim | Independent cursors remain valid; disposal retains Current |
| Stack TryPop/TryPeek/ToArray | LIFO order, out values and final content agree |
| Default Queue/Stack enumerators | Current is default; MoveNext throws NullReferenceException |

Official test anchors at the fixed Runtime pin: `System.Collections/tests/Generic/HashSet/HashSet.Generic.Tests.cs::EnsureCapacity_Generic_RequestingLargerCapacity_DoesNotInvalidateEnumeration`; `Queue/Queue.Generic.Tests.cs::Queue_Generic_EnsureCapacity_RequestingLargerCapacity_DoesInvalidateEnumeration`; `Stack/Stack.Generic.Tests.cs::Stack_Generic_EnsureCapacity_RequestingLargerCapacity_DoesNotInvalidateEnumeration` and `Stack_Generic_TrimExcess_DoesNotInvalidateEnumeration`. The batch adapts these version invariants and adds generated alias/callback/identity cases. It does not claim all constructors, CopyTo overloads, custom comparer equality side effects or alternate-lookup branches.

## BCL-R2-E08: generated Rune and UTF-8 with official data

**Observed:** 14 types, 8 emitted methods, 1,994 typed nodes; 560 requests, both variants passing with zero residual EH frames. Of these, 511 adapt actual `System.Runtime/tests/System.Text.Encoding.Tests/UTF8Encoding/UTF8EncodingDecode.cs` data: all 128 ASCII units in three slice positions (384 cases), plus 127 literal byte-array rows for valid/invalid/overlong/incomplete/surrogate/max-scalar/BOM cases. The original upstream expected expressions were retained in the temporary adaptation audit. The tests execute official .NET and actual generated callers; they do not copy those expected expressions into the JS algorithm.

The other 49 requests cover Rune scalar boundaries, UTF-16-to-UTF-8 replacement, strict decoder and encoder exception details, BOM/preamble array identity, and maximum byte-count overflow. Rune values include `-1,0,127,128,2047,2048,0xD7FF,0xD800,0xDFFF,0xE000,0xFFFF,0x10000,0x10FFFF,0x110000`. Strict decoder assertions compare the first invalid byte index and invalid-subpart length; strict encoder assertions compare UTF-16 index and the original unknown code unit.

Two real compiler defects were exposed and corrected before the final passing run:

1. The original decoded IL transport serialized `ldstr` as a normal JSON string, replacing isolated surrogate code units. Three strict-encoder cases failed. The corrected transport uses explicit UTF-16 units; the same unchanged literals now raise the correct managed fallback exception.
2. The enlarged official-data switch compiled successfully, but embedding complete typed method bodies into the runtime manifest caused the printed Babel artifact to exceed a JavaScript string limit. The emitter now keeps full IR in sidecars and serializes only runtime-required metadata into the executable module. Publication remains incomplete on failure, so stale prior output cannot count as a new successful compilation.

The one-shot UTF-8/Rune algorithm boundary and remaining stateful/custom-fallback work are explicit in [bcl-implementation.md](bcl-implementation.md#10-unicode-scalar-and-encoding-utf8). This batch is not an Encoding-wide support claim.

## BCL-R2-E09: generated calendar and tick arithmetic

**Observed:** 4 types, 9 emitted methods, 621 typed nodes; 75 requests, both variants passing with zero residual EH frames. Methods cover DateTime components at the last tick of selected years, month/year addition, DateOnly arithmetic/day-number reconstruction, TimeOnly wrap with signed day count, TimeSpan signed components/overflow/fraction conversion/ties-to-even multiplication.

Years for component extraction are `1,4,100,400,1600,1700,1900,2000,2100,9999`. Month increments include negative/zero/positive cases and both permitted argument extremes; year increments include leap-day clamp and range failures. TimeOnly uses hours `-100,-25,-24,-2,-1,0,1,23,24,25,100`. TimeSpan multiplication checks odd positive/negative tick values at factor 0.5, and explicit Int64 minimum negation / maximum-plus-one failures.

The tests compare values, tick precision, DateTime kind, exact date component reconstruction, out day counts and ArgumentOutOfRangeException parameter names. `FromSeconds(double)` truncation is distinguished from multiplication rounding. Managed constructors called through locations and returned values both use the external value-copy policy. Local-time/timezone/culture parsing/formatting and alternate calendars are outside this batch and remain target work.

## BCL-R2-E10: upstream Regex execution algorithms compiled as ordinary JavaScript

**Observed:** eight adapted C# source files, 17 types, 81 emitted methods and 3,506 typed nodes. There are **1,666 requests**, each comparing match success, absolute UTF-16 index/length, each group's last capture, and every surviving capture's index/length. The source-port .NET assembly agrees with the original .NET Regex on all requests. The same source compiled to ordinary and optimized JavaScript also agrees on all requests, with zero residual EH frames in both variants.

The dataset contains all **1,101 cases** returned by the pinned upstream [`RegexMatchTests.Match_MemberData_Cases`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.RegularExpressions/tests/FunctionalTests/Regex.Match.Tests.cs) for the interpreter engine on .NET 11, plus **565** separately identified balancing, empty-loop, character-class subtraction, sparse capture, Unicode boundary, lookaround, right-to-left and case-equivalence cases. The latter explicitly select invariant, en-US and tr-TR case behavior. The upstream method and its expected success/value assertions are retained in the temporary .NET extraction tool; expected captures are observed from the real Regex implementation rather than embedded in the algorithm.

The actual source bodies include `RegexInterpreter.TryMatchAtCurrentPosition` and its opcode/backtracking helpers, `RegexRunner.Capture/TransferCapture/Uncapture`, `Match.AddMatch/BalanceMatch/TidyBalancing`, and `RegexCharClass` range/category/subtraction membership. The character category and case-equivalence tables come from the same fixed Runtime source, with explicit scalar table lookup. The implementation is compiled C# algorithm code; ordinary application methods are not executed by an IL interpreter. The Regex-specific opcode machine is the upstream domain algorithm.

The adaptation changes namespace/type packaging, replaces the input span with an indexed UTF-16 string, uses scalar IndexOf and conservative candidate scanning, and omits the optional ASCII membership cache. It preserves the backtracking/capture algorithms. A bounded research step budget prevents accidental infinite experiments; it does **not** establish real `RegexMatchTimeoutException` timing. These changes are explicitly recorded with source hashes. The fixed programs were obtained from the real .NET parser by a temporary reflection tool. Consequently this batch proves the engine route for those programs and does **not** prove a JavaScript dynamic parser, symbolic/nonbacktracking engine, production GeneratedRegex integration or every Regex overload.

The first generated run exposed exact missing leaf dependencies: the five-argument `Array.Copy` and two-argument `String.Substring`. The final run uses a managed same-element vector memmove/copy helper and the source-defined substring validation/identity route. Array cast/boxing/widening and rectangular-array copy remain named unclosed branches; this experiment does not certify those branches. Actual runtime invocation records distinguish generated methods, bound helpers and builtins from mere static references.

## BCL-R2-E11: dynamic Regex parser, writer and execution source chain

**Observed:** 20 C# source files, 35 types, 228 emitted methods and 13,573 typed nodes. The input is a runtime pattern string, options, culture policy and input slice; no precomputed program is supplied. `RegexParser` performs capture prescan and pattern scanning, `RegexWriter` emits the opcode/constant program, and the source-ported engine executes it. **All 2,564 requests pass in both ordinary and optimized JavaScript, with zero residual EH frames.** The source-port .NET results were separately joined to the original .NET Regex observations: also 2,564/2,564 equal.

| Dataset | Inputs | Actual comparison |
|---|---:|---|
| E10's complete match dataset | 1,666 | Success, absolute UTF-16 match span, last capture and every surviving capture; now with dynamic parsing/writing in generated code |
| Official parser tests | 898 | 431 successful parses and 467 parse failures; exact `RegexParseError` and UTF-16 offset |

The parser cases retain every `InlineData` row preceding [`RegexParserTests.ParseCheckOffset`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.RegularExpressions/tests/FunctionalTests/RegexParserTests.cs) and [`Parse_Netcoreapp`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.RegularExpressions/tests/FunctionalTests/RegexParserTests.netcoreapp.cs). The real .NET constructor first validates the retained expected error/offset annotations. Generated tests execute the adapted parser and compare to that independent result. No expected result is selected inside the parser by input name. The failures cover 30 distinct parse-error codes, including malformed escapes, capture numbering/names, balancing references, character-class ranges/subtraction, conditional syntax, inline options and overflowing quantifiers.

The actual source chain is [RegexParser.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.RegularExpressions/src/System/Text/RegularExpressions/RegexParser.cs), [RegexWriter.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.RegularExpressions/src/System/Text/RegularExpressions/RegexWriter.cs), required structural routines from [RegexNode.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.RegularExpressions/src/System/Text/RegularExpressions/RegexNode.cs), and construction/canonicalization from [RegexCharClass.cs](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.RegularExpressions/src/System/Text/RegularExpressions/RegexCharClass.cs). The exact property-block table, case-equivalence tables and scalar HexConverter lookup are pinned source data. All are from Runtime v11.0.0, `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, MIT.

The adaptation is bounded and explicit: private pooled/span builders become owned typed C# arrays; private range tuples become a two-char `CharRange` struct; the internal Hashtable facade uses the tested Dictionary port, with source-required sorting of sparse capture numbers. Group elimination, zero/single-child concatenation/alternation reduction and missing conditional branches retain their semantic roles. Other RegexNode optimizations and `RegexFindOptimizations` are omitted. English resource values are retained, but this batch compares error code/offset rather than complete localized exception messages. Case culture is explicitly invariant/en-US/tr-TR. The E10 step-budget guard remains a research limit, not a production timeout implementation.

The final runtime trace contains 281 closed dispatch records covering 257 distinct exact member keys and 7,041,977 invocation attempts in the ordinary variant. These include generated private algorithms, helpers and builtins; they are not 257 accepted public BCL overloads or a branch-coverage percentage. Traces remain temporary evidence, while the formal member ledger records only exact joins. The measured cases establish the dynamic parser/writer mechanism, not complete public Regex construction/options/cache/replace/split/GeneratedRegex/symbolic-engine support.

## BCL-R2-E12: sorting callbacks, failure state and parser text dependencies

**Observed:** one C# source, two types, eight emitted methods and 343 typed nodes; **112 requests**, zero differences and zero residual EH frames in each emitted variant. The source callbacks, exception filters, comparison finally blocks and enumerator observations are compiled C#; selected library bodies are named managed algorithm ports.

`List<T>.Sort(Comparison<T>)` uses the scalar [ArraySortHelper<T>](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Collections/Generic/ArraySortHelper.cs) introsort, median-of-three partition, small insertion sort and depth-limit heap fallback structure. Comparisons copy values through the type policy; callback exceptions run through the same managed catch/search protocol. The test compares **the entire comparison argument trace**, sorted/partially modified contents, callback count, wrapped exception type/inner identity category and preexisting enumerator behavior. Sizes are `0,1,2,3,4,15,16,17,31,64`; source data include pseudo-permuted, reversed and duplicate values. Throw points are comparison 1, 3 and 15. Four inconsistent-comparer cases validate the selected failure path without claiming all undefined-comparer behaviors.

A throwing comparison runs its callee finally before the outer filter observes `InvalidOperationException` with the original `ApplicationException` as inner exception. Failed sorting leaves the list's source-defined version behavior and partial element movement intact. This catches the incorrect design in which an outer filter runs before the library wraps the comparer failure. The corpus does not claim that every heap-fallback branch or custom generic comparer instantiation was reached.

Additional inputs validate Int32 `Array.Sort` at the same ten sizes, StringBuilder.Clear content/capacity/self-return over four initial capacities and four lengths, UTF-16 `String.IndexOf(char,startIndex)` including an isolated surrogate and invalid start positions, and ordinal comparison/null/invalid-mode ordering. StringBuilder's clear route preserves source chunk-capacity behavior. Other string comparison cultures and Array.Sort overloads remain explicit unclosed routes; this test does not silently substitute ordinal comparison for them.

## BCL-R2-E13: compiled persistent AVL and builder snapshots

**Observed:** five C# sources, seven types, 75 emitted methods and 1,525 typed nodes; **68 inputs**, zero differences and zero residual EH frames in each emitted variant. A separate fixture built against unmodified .NET `ImmutableList<T>` produces the same 68 results as the adapted-source .NET assembly. The generated lane compiles the actual selected Runtime Node/facade/Builder bodies; it does not call a handwritten JavaScript tree algorithm.

The input grid is ten seeds `1,2,3,7,17,31,127,int.MaxValue,-1,int.MinValue`, six initial sizes `0,1,2,3,16,65` and 40 operations per sequence. The UInt32 recurrence is `state = state * 1664525 + 1013904223`; the seven operation cases add, insert, remove, replace, clear and append at Count. Before and after each operation, the fixture obtains an immutable snapshot. It checks the new count/content, the immediately preceding snapshot, a checksum over **all retained snapshots**, and repeated `ToImmutable` identity. An independent audit recursively checks every published tree's count, height, AVL balance and frozen flags. Sixty input sequences therefore exercise 2,400 operation steps; this is not 2,400 public members or a branch-coverage percentage.

The remaining eight inputs cover three builder/insert/value-copy scenarios and invalid indices at five sizes `0,1,2,16,64`. A mutable struct inserted into a list remains independent of later source/read-copy mutation; ref-readonly `ItemRef` observes the original value. Referenced objects remain shared. Failed inserts/removes/replacements preserve the prior contents and cached immutable facade.

Official adaptation anchors are [`ImmutableListBuilderTest`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Collections.Immutable/tests/ImmutableListBuilderTest.cs) `ToBuilder`, `BuilderFromList`, `SeveralChanges`, `BuilderReusesUnchangedImmutableInstances`, `Insert`, and [`ImmutableListTest`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Collections.Immutable/tests/ImmutableListTest.cs) `InsertTest`/`InsertBalanceTest`. The seeded-history and mathematical audits are additional tests. The source selection preserves actual method spans/hashes and excludes unselected explicit interface wrappers; exceptions retain type/parameter semantics while localized messages are not asserted.

The experiment uses a private relocated type and validates the selected managed algorithm bodies. Product original-member substitution, the complete public facade, bulk operations and enumerator/version branches remain separate acceptance work. No `System.Collections.Immutable` family-wide registration is inferred from the renamed experimental type.

## BCL-R2-E14: compiled frozen hash layout and comparer traces

**Observed:** four C# sources, 12 types, 31 emitted methods and 1,218 typed nodes; **60 inputs**, zero differences and zero residual EH frames in each emitted variant. The independent original oracle invokes the actual internal .NET `DefaultFrozenDictionary<TKey,TValue>` constructor through reflection. This selects exactly the storage/lookup strategy under test; it does not accidentally compare it with the public factory's different small/Int32/string strategy. All 60 original .NET results equal the source-port .NET results.

Sizes are `1,2,3,4,7,17,33,101,1000,1001`, each with six hash distributions: unique sequential, constant zero, repeated Int32 minimum/maximum/-1/zero, deterministic overflowed multiplication, three repeated buckets, and a prime-multiple sequence. These cover duplicate hash codes, signed-to-unsigned bucket selection, severe collisions and the 1,000-unique-code selection threshold. The test records the actual ordered key/value layout, construction hash callback trace, lookup hash/equality trace, found/missing values and copied mutable struct values. Null keys fail before invoking the comparer. Replacing a source Dictionary value after construction cannot mutate the frozen value; a referenced object inside that value remains shared.

The actual compiled bodies include the complete scalar `FrozenHashTable.Create/CalcNumBuckets/FindMatchingEntries`, the prime table and UInt64 `HashHelpers.FastMod`, storage permutation, default lookup and ref-readonly/null-ref `TryGetValue` path. [Implementation section 16](bcl-implementation.md#16-frozen-hash-layout-collision-selection-and-typed-lookup) names the fixed source files. Owned arrays replace private pooled/span buffers. The fixture captures `KeyValuePair` entries before calling the adapted constructor, so this result is not proof of every source-enumeration or public factory timing rule.

[`FrozenDictionaryTests.LookupItems_AllItemsFoundAsExpected`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Collections.Immutable/tests/Frozen/FrozenDictionaryTests.cs), and its custom zero-hash key types, provide the upstream lookup/collision test basis; the layout/trace and threshold grids are additional adversarial tests. This batch does not credit `MultipleValuesSameKey_LastInSourceWins`, empty/specialized factory identity, alternate lookup, string-specialized strategies or huge-allocation fallback branches as executed. Those have selected upstream implementations and their own exact-member acceptance.

## BCL-R2-E15: compiled concurrent queue and real shared-memory segment

**Observed synchronous lane:** three C# sources, eight types, 42 emitted methods and 1,890 typed nodes; **78 inputs**, zero differences and zero residual EH frames in each emitted variant. A separate fixture against the original .NET `ConcurrentQueue<T>` and, for ticket wrapping, its actual internal segment, agrees with the adapted-source .NET assembly on all 78 inputs. Queue algorithms, the snapshot iterator state machine and exception cleanup are actual generated C# bodies.

| Dataset | Inputs | Compared observations |
|---|---:|---|
| Seeded queue operations | 36 | Seeds `1,2,7,17,127,-1`, initial sizes `0,1,31,32,33,97`, 45 enqueue/dequeue/peek/snapshot/clear steps; contents, count and empty state |
| Captured snapshots | 24 | Sizes `0,1,31,32,33,96,97,1025`, followed by 0/1/32 enqueues and intervening dequeues; the preexisting enumerator remains a snapshot, CopyTo offsets and later Clear agree |
| Mutable values and invalid CopyTo | 2 | Value copy versus referenced-object alias; null/negative/short target exception categories and subsequent state |
| Segment ticket wrapping | 16 | Capacities `2,4,8,32`, starting tickets `0,int.MaxValue-3,int.MinValue,-4`, four fill/full/drain/empty cycles crossing Int32 wrap |

The port includes selected `ConcurrentQueue` constructor, Count/IsEmpty, Enqueue/Dequeue/Peek/Clear, CopyTo and snapshot/enumerator closure, plus the full `ConcurrentQueueSegment` source. The original .NET segment oracle uses reflection only in its fixture. Production JS does not use reflection to interpret queue code. Upstream test anchors are [`ConcurrentQueueTests.CopyTo_AllItemsCopiedAtCorrectLocation`, `Clear_CountMatch` and `Clear_DuringEnumeration_DoesntAffectEnumeration`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Collections.Concurrent/tests/ConcurrentQueueTests.cs); seeded histories, typed aliases and direct ticket-wrap probes supplement them. The tested snapshot captures before later enqueue/dequeue mutation, not after materializing a native JS array. The current fixture consumes that enumerator before Clear; the separate upstream Clear-during-enumeration scenario remains a production follow-up, not an executed case in this count.

**Observed shared-worker lane:** the same generated `ConcurrentQueueSegment<int>` functions run in actual Node workers. Each run has two producers, two consumers and 300 items per producer. Capacities `2,8,32` in each emitted variant yield **six runs of 600 items**. All six pass exactly-once consumption, valid ticket ownership, per-producer FIFO in reserved-head order and zero remaining EH frames in every worker. This is a real concurrent execution of generated functions, not a JavaScript model of the queue algorithm.

The runtime placement adapter creates explicit SharedArrayBuffer-backed Int32 fields for head/tail, slot item/sequence and preservation flags. It resolves the existing managed-location owner/path to the corresponding atomic cell. `Volatile`/`Interlocked` calls use actual Atomics operations; direct field reads/writes use the same cells. Source algorithms and the frozen compiler core are unchanged. The ten private exact leaf mappings are `Volatile.Read(Int32&)`, `Read(Boolean&)`, `Read<T>(T&)`, `Write(Int32&,Int32)`, `Interlocked.CompareExchange/Add/MemoryBarrier`, two SpinOnce overloads and `RuntimeHelpers.IsReferenceOrContainsReferences<T>`. They are separate from the 207-entry shared BCL registry. Single-agent unexpected contention is rejected; a worker wait uses a real timed Atomics wait.

The worker history checks are finite stress evidence, not a complete linearizability proof or an exact scheduling comparison with .NET. Fixed Int32 segments do not establish arbitrary shared managed references, unbounded cross-segment allocation/Monitor, ConcurrentDictionary/Stack, BlockingCollection, browser-main-thread blocking or all memory-model reorderings. Those boundaries stay explicit in [implementation section 17](bcl-implementation.md#17-concurrent-queue-storage-and-actual-shared-agent-execution). The tested synchronous queue remains available independently of shared-worker admission.
