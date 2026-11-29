# BCL algorithm ports and generated-call contracts

## Boundary and source policy

This is an implementation-level continuation of JS-C05, not a second runtime or an additional public C# API. [bcl-members.md](bcl-members.md) retains exact declared overloads; [bcl-validation.md](bcl-validation.md) distinguishes metadata, isolated algorithm ports and actual generated C# callers. Every source reference in this page uses **dotnet/runtime v11.0.0, `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, MIT**. Reused code must retain the upstream license and notices.

The experiment has real C# input, Roslyn binding/facts, a Roslyn-emitted portable PE, a static IL importer, typed owned IR, lowering and Babel output. Its generated ordinary functions do not run through an IL interpreter. This is explicitly a static-IL frontend experiment; it does not establish the completeness of the independent public-IOperation frontend. Source and exact-member helper bodies participate in one managed exception system.

The current source-based ports are intentionally narrower than the full target surface. They establish the algorithms below and expose integration seams. Missing branch evidence remains visible; it does not remove a target member.

## 1. Typed runtime access required by every port

The generic context supplies a resolved managed type descriptor and operations for `default(T)`, value copy, equality, hash, comparison, allocation, field access and exact managed invocation. A helper receives an already-bound method reference, receiver and arguments evaluated in C# order. The helper does not perform overload resolution from method names.

External mutable value types use an exact type-definition policy with `defaultValue`, `copy`, `allocate`, `getField` and `setField` hooks. The copied value keeps reference fields shared and copies value fields. An opaque-object identity shortcut is invalid for `List<T>.Enumerator`, `Dictionary<TKey,TValue>.Enumerator`, `KeyValuePair<TKey,TValue>` or an interpolated-string handler. BCL-R2-E03/E04 exercised these cases through generated C#.

External interface/virtual dispatch requires exact slot metadata in addition to an exact member binding. A constrained call to `System.Object.ToString()` on a handler must resolve the handler's override before invoking the corresponding helper. The experiment fixed this through a general type policy `virtualSlots` map and an explicit constrained receiver type, rather than a compiler special case for string interpolation.

Public helper calls remain managed calls. A helper with a .NET-owned catch block must install that catch scope before invoking a generated comparer or callback. A JavaScript `catch` outside the runtime's first-pass search is insufficient: an outer managed filter might already have observed the wrong exception.

## 2. COL-LIST: backing storage, copying and versioning

Source: [`System/Collections/Generic/List.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Collections/Generic/List.cs), especially constructors, `Capacity`, `Add`, `AddRange`, `InsertRange`, `RemoveAll`, `RemoveRange`, `ToArray` and `Enumerator`.

The representation is `(element descriptor, typed storage, size, version)`. Capacity and count are distinct. The default grow step chooses four from an empty list and otherwise doubles, then applies the platform array limit and requested minimum. Port array-copy semantics over logical elements; copying a struct copies its value fields, while a referenced object stays shared.

`Add` increments the version before the possible growth path. `RemoveAll` searches for the first removed value, compacts later retained elements into earlier slots, clears the removed tail, and finally commits size/version. A predicate that throws midway can leave partial array writes while size/version have not yet committed. Replacing this algorithm with `filter` would change the observable state and callback order. The isolated oracle records state after every operation, including failures.

`InsertRange` has distinct collection and enumerable paths. The collection path obtains a count and copies; the enumerable path inserts each element in sequence, and an exception can leave a prefix inserted. Self-insertion requires a defined snapshot/copy plan. The `ReadOnlySpan<T>` extension overload is a distinct member and must not inherit evidence from `IEnumerable<T>` insertion.

An enumerator stores collection reference, observed version, cursor and a copied current value. Copying the enumerator copies the cursor/current state but retains the same collection reference. Generic `Current` before/after iteration returns the default value; the nongeneric accessor has different validity checks. The default zeroed enumerator has no collection: its generic current is default, while `MoveNext` raises `NullReferenceException`. Disposal has no collection mutation.

`ToArray()` copies each occupied element. The empty result is `List<T>.s_emptyArray`, shared across empty lists of the same closed `T`; it is **not** `Array.Empty<T>()`. The two caches have distinct managed identities. BCL-R2-E04 verifies that distinction.

Cost: indexed access is O(1); append is amortized O(1); middle insertion/removal is O(n); enumeration and `ToArray` are O(n). Required value-copy cost is paid per copied element. Scalar/non-observable copy elimination is an optimization with proof, not a change to the API contract.

## 3. COL-DICTIONARY: buckets, entries and free-list reuse

Sources: [`Generic/Dictionary.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Collections/Generic/Dictionary.cs) and [`HashHelpers.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Collections/HashHelpers.cs). The examined operations include `FindValue`, `Initialize`, `TryInsert`, `Resize`, `Remove`, `EnsureCapacity`, `TrimExcess`, `CopyEntries` and nested enumerators.

Use one-based bucket heads and entries containing unsigned hash, next index, typed key and typed value. Live links use `-1` as the chain terminator. Removed entries encode the free-list link as `-3 - previousFreeHead`. Count is used entries minus free entries. The current prime table and growth policy are selected from `HashHelpers`; ordinary JS unsigned remainder is the scalar equivalent of the optimized 64-bit `FastMod` bucket reduction for this bounded representation.

Lookup computes the hash, visits only matching bucket entries, compares equal hashes with the selected comparer, and bounds collision traversal by entry-array length to diagnose corrupt/concurrent chains. Insertion preserves the source order of validation, hash/comparer callbacks, duplicate handling, free-list reuse and expansion. Existing-value overwrite does not behave like adding a new entry. Resizing copies entries and rebuilds bucket links from stored hashes; it does not arbitrarily rerun user hash callbacks.

`Remove` and `Clear` do not increment the current Runtime enumerator version. Additions and actual capacity/trim changes do. Enumeration scans entry indices, skips free entries and copies the current key/value pair. A free slot can be reused by a later insertion. Native JS `Map` is not the primary implementation because its key equality, callback behavior and iteration/removal rules differ.

`EnsureCapacity` returns the chosen prime capacity. `TrimExcess` validates requested capacity against count, can be a no-op, and otherwise compacts occupied entries while rebuilding buckets. Adapted upstream cases include requested 13/15/17 all yielding 17, collision cases, no-op versus real version changes, and clear-then-trim cases at counts 1/85/89.

Generic comparer callbacks use exact generated `IEqualityComparer<T>` slots. BCL-R2-E03 includes a real C# comparer class, side-effect counters and aliased modulo keys. `TryGetValue` writes through the actual managed `out` location using the value-copy rule. `KeyValuePair<TKey,TValue>` has two typed copied fields, rather than an untyped native two-tuple.

Cost: expected O(1) lookup/update, O(n) resizing/trim, with declared adversarial-collision handling. The complete string-comparer randomization transition and all alternate-lookup overloads still require their distinct source/acceptance packets; the current integer/custom-comparer port is not evidence for those branches.

## 4. Comparers, binary search and callback exception ownership

Sources: [`EqualityComparer.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Collections/Generic/EqualityComparer.cs), [`Comparer.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Collections/Generic/Comparer.cs), [`ArraySortHelper.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Collections/Generic/ArraySortHelper.cs).

Default equality selects the closed-type strategy: primitives/enums; nullable unwrapping; ordinal string value equality; source `IEquatable<T>`; virtual `Object.Equals`; or the compatible value-type field algorithm. Null checks precede instance calls. A source interface callback remains generated C# code. Record/struct equality cannot be replaced by JS object identity. Default comparer instances are cached by runtime and closed managed type, and are reference-distinct across different closed types.

Default ordering similarly handles null, nullable and the exact `IComparable<T>`/nongeneric comparable route. String ordering depends on the selected culture service; JS lexical `<` is not a permitted substitute. Primitive compare methods may return a difference or a sign depending on the actual member, so callers must not assume all observable integer return values are interchangeable.

Hash algorithms must satisfy the selected equality relation and have an explicit stability policy. `Single`/`Double` normalize all NaNs and both zero signs in `GetHashCode`, as their actual source does. The local string experiment ports `String.GetNonRandomizedHashCode` for collection/hash invariants. It is not a claim to reproduce the per-process randomized public string hash numerically. Public string hash, collection collision re-randomization and exported persistent hashes are separate contracts; persistence must not use an unspecified process hash. Default object/type identity hashes are process-local. Tests compare equality/hash consistency and collection behavior, not randomized hash values across independent .NET/JS processes.

`List<T>.BinarySearch` performs argument checks before delegating to `ArraySortHelper<T>`. Its core loop uses `lo + ((hi - lo) >> 1)`, compares the middle element with the searched value and returns the complemented insertion index on failure. `ArraySortHelper` owns a catch of `Exception` and wraps comparer failures in `InvalidOperationException` with the original inner exception.

The helper therefore installs a managed catch activation before the callback. On a callback failure, the callback's `finally` executes before the wrapper is raised; an outer filter then observes the wrapper. BCL-R2-E03 verifies the actual trace `compare;finally;filter:InvalidOperationException;catch;` through generated callback bodies. Direct JS exception wrapping after dispatch would violate this sequence.

## 5. TEXT-HANDLER: buffer aliases and constrained overrides

Source: [`DefaultInterpolatedStringHandler.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Runtime/CompilerServices/DefaultInterpolatedStringHandler.cs), constructors, `GetDefaultLength`, `AppendLiteral`, `AppendFormatted`, `ToStringAndClear`, `Clear` and growth helpers.

The handler is a mutable value containing the UTF-16 buffer/span descriptor, current position, provider and custom-formatter state. A struct copy shares buffer storage but copies position. The selected initial estimate is `max(256, literalLength + formattedCount * 11)` with the source integer arithmetic; allocation/pool strategy remains replaceable only where alias/callback behavior is unchanged. Appending writes UTF-16 code units, not Unicode scalar values.

The generic formatting decision order is custom formatter, null, `IFormattable` (preferring enum/`ISpanFormattable` paths), then virtual `ToString`. Formatting must retain the provider, retries and callback order. The current generated probes verify integer, Boolean, string, null and source `ToString` branches. They do not certify floating-point/culture formats, arbitrary custom formatters or span overloads.

`ToStringAndClear` creates the managed string and clears this handler's buffer/position. The upstream contract says subsequent use of it or another copied handler after clearing is erroneous; the copy experiment observes both aliases before the final clear. It proves shared buffer content and independent copied position without relying on the forbidden post-clear behavior.

## 6. TEXT-BUILDER: chunked UTF-16 storage

Source: [`StringBuilder.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Text/StringBuilder.cs), constructors, `Append`, `AppendSpanFormattable`, `AppendWithExpansion`, `ExpandByABlock` and `ToString`.

The representation stores current UTF-16 array, used length, logical offset, previous chunk and maximum capacity. Default capacity is 16. Expansion chooses `max(required remainder, min(current total length, 8000))`; it allocates before relinking state, copies only the chunk record and preserves previous buffer references. Ordinary append writes into available space and expands only when needed. The exact source check locations matter: a small append that fits an already allocated chunk can exceed the declared maximum capacity, whereas the next expansion fails.

`ToString` allocates a fresh managed string of the total length and copies each chunk to its logical offset, validating bounds. Empty output is the canonical empty string. `Append(object)` invokes the actual managed virtual `ToString`; returning `String(value)` for arbitrary generated classes is incorrect. BCL-R2-E05 exercises source overrides and the maximum-capacity edge.

Runtime-generated record printing also calls `RuntimeHelpers.EnsureSufficientExecutionStack`. The JavaScript research profile uses a declared conservative logical managed-call-depth budget (default 256) and raises `InsufficientExecutionStackException`. This is a host stack policy, not a claim that JS and CLR have the same physical-stack threshold. An unconditional no-op would hide a required runtime dependency.

## 7. Integration and remaining admission work

The production member resolver maps the exact BCL member after frontend binding and before helper/body closure. Source bodies and managed helpers stay in JS-C03; only genuinely native host calls use JS-C06 barriers. Provenance lists actual replacements and type policies separately from caller methods. The current local registry is an experimental transport, not a permanent alternative to the canonical managed symbol identity.

The exact declaration packets retain unexercised overloads. Those rows require additional concrete ports and generated tests before support is claimed. Constructor variants, comparer factories, alternate lookups, spans, encodings, globalization, regex and mathematical families cannot inherit the result of these collection/text experiments. Their existing target ownership remains in force while this round deepens the source/member/validation join.

## 8. COL-HASHSET, COL-QUEUE and COL-STACK: distinct state machines

Sources at the fixed Runtime pin: [`Generic/HashSet.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Collections/Generic/HashSet.cs), [`Generic/Queue.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Collections/Generic/Queue.cs), and [`System.Collections/Generic/Stack.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Collections/src/System/Collections/Generic/Stack.cs). The generated evidence is BCL-R2-E07.

HashSet uses typed entries, one-based buckets, stored hashes and the free-list encoding already described for Dictionary. An equivalent key is not replaced: `TryGetValue` returns the originally stored value, including its managed reference identity. Null is a valid set element for nullable/reference element types. `AddIfNotPresent` also returns the slot index; set algorithms consume that index directly instead of performing another user-observable hash/comparer call.

`IntersectWithEnumerable` allocates a bitset for original entry slots, marks found slots while consuming the input, then removes unmarked live entries. `SymmetricExceptWithEnumerable` uses separate added/remove bitsets so duplicates in the input do not toggle membership repeatedly. `RemoveWhere` copies the current value before calling the predicate, then increments its removed count only if the subsequent removal actually succeeds; a predicate can itself remove that entry. The optimized empty-set union/constructor copy path requires equality of effective comparer implementations. The prototype tests default-comparer paths; arbitrary custom `Comparer.Equals` side effects and alternate lookup remain explicit unverified branches.

Queue stores `(array, head, tail, size, version)`. Growth copies logical ring order into a new array, resets head/tail and increments version. Stack stores `(array, size, version)` with top at `size - 1`; growth copies storage without changing the enumeration version. Both expose count separately from capacity and copy value-type elements.

| Operation | HashSet | Queue | Stack |
|---|---|---|---|
| Actual `EnsureCapacity` growth | Existing enumerator remains valid | Invalidates enumerator | Existing enumerator remains valid |
| Actual `TrimExcess` compaction | Invalidates enumerator | Invalidates when storage changes | Does not invalidate |
| Remove / clear | Does not increment HashSet version | Dequeue / clear increments | Pop / clear increments |
| Enumerator disposal | Source nested-enumerator policy | Clears current and marks finished | Marks finished; preserves current until a later `MoveNext` |

These are source/version-specific observable policies, not a shared generic “all mutations invalidate” rule. Generic enumerator current/default behavior is also taken from the current nested structs. A copied enumerator retains its own cursor/current while sharing the collection reference.

Costs: amortized O(1) hash insert/lookup under a suitable hash distribution; O(n) worst-case collision traversal with a corruption guard; O(n) set operations plus original-slot bitsets; amortized O(1) enqueue/push; O(n) growth/copy/trim; O(1) dequeuing/popping. Preserve actual callback counts and copied-value cost when optimizing.

## 9. LINQ-ITERATORS: dispatch by source kind and terminal operation

Sources: [`System.Linq/src/System/Linq`](https://github.com/dotnet/runtime/tree/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Linq/src/System/Linq), specifically `Iterator.cs`, `Where.cs`, `Where.SpeedOpt.cs`, `Select.cs`, `Select.SpeedOpt.cs`, `AnyAll.cs`, `Count.cs`, `First.cs`, `Skip.cs`, `Take.cs`, `Range.cs`, `Aggregate.cs` and `Sum.cs`. BCL-R2-E06 validates selected branches through generated C#.

Use explicit iterator state/current/source-enumerator records with `Clone`, `GetEnumerator`, `MoveNext` and `Dispose`. Query construction validates arguments immediately but does not evaluate source elements or callbacks. Multiple enumerations get independent cursors. A callback throwing from an ordinary iterator `MoveNext` does not imply that the enumerator was disposed: the tested selector throws for element 2, then the caller resumes and observes element 3. A JavaScript generator with an unconditional `finally` around that callback would close permanently and change behavior.

`Where`/`Select` fusion composes predicates in source order and selectors in value order while retaining the original input type's copy trait. A terminal operation selects its implementation by the actual source kind. For array/list Select iterators, `Any()` can answer from a cheap count without invoking the selector; `Count()` must execute a selector that may throw or mutate state. Selected list predicates use a captured logical span, so an appended element is not automatically processed and a list-enumerator version check must not be introduced. Generic `IEnumerable<T>` paths invoke the source's exact managed interface slots and dispose on terminal completion/failure.

The current experimental port has bounded Where/Select/Range/Skip/Take and terminal paths. It does **not** claim all indexed overloads, ordering/grouping, the complete partition specialization lattice, all numeric/nullable reductions, or every custom collection path. In particular `Select(...).Skip(...)`, list Aggregate and predicate First must use the matching source specialization before those cases receive acceptance. These are implementation obligations assigned to JS-LINQ, not exclusions from the target.

Cost: query construction O(1) per iterator/fusion node; streamed traversal O(n) with bounded iterator state; materialization O(n) elements; ordering/grouping has its separately specified buffer/comparer cost. A test must assert callback/disposal order in addition to returned values.

### SUM-PROFILE: vectorized checked reduction is observable

The selected Runtime [`Sum.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Linq/src/System/Linq/Sum.cs) uses different span and enumerable paths. `SumSignedIntegersVectorized` accumulates in fixed-width vector lanes, records sign-overflow using `(result ^ previous) & (result ^ input)`, checks overflow flags, reduces lanes with checked addition, then processes the scalar tail. The generic enumerable path performs checked addition in encounter order. Intermediate overflow therefore can differ even if the mathematical final sum fits.

The ordinary-JS port implements logical lanes and exact Int32/Int64 wrap/overflow detection; it does not require SIMD or Wasm. The local default Linux x64 oracle used eight Int32 lanes. Two real alternative .NET configurations were also run: hardware intrinsics disabled and AVX disabled. They demonstrate that “Linux” alone does not select a unique reduction order. BCL-R2-E06 records all three configurations and the observed differences.

Production must encode reduction policy in the target/runtime profile and cache key. The experimental generated lane declares the current eight-lane Int32 policy; it must not be advertised as matching every Linux processor/runtime configuration. Shared numeric business rules requiring deterministic overflow select one explicit common reduction policy on both endpoints or use an explicitly sequential algorithm. Exporting an API called `Enumerable.Sum` does not grant permission to silently rewrite its observed target policy.

## 10. UNICODE-SCALAR and ENCODING-UTF8

Sources: [`Rune.DecodeFromUtf8` / `TryCreate`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Text/Rune.cs), [`UTF8Encoding.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Text/UTF8Encoding.cs), and [`Encoding.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Text/Encoding.cs). The Rune link uses the same pin as all sources in this document; selected algorithms are MIT.

The scalar UTF-8 decoder returns `(OperationStatus, scalar, bytesConsumed)`. It checks the lead byte, continuation form, overlong ranges, surrogate range and Unicode maximum in the same order as `Rune.DecodeFromUtf8`. Invalid/incomplete sequences consume their maximal valid prefix. For example an incomplete `E2 82` produces one replacement under final-buffer fallback, while encoded surrogate bytes `ED A0 80` are three invalid maximal subparts and produce three replacements. It never accepts overlong encodings. Rune creation rejects values outside 0–0x10FFFF and the surrogate interval; a failed `TryCreate` writes the default zero Rune.

One-shot UTF8Encoding wrappers perform the exact argument checks before the scalar loop. Replacement mode uses U+FFFD; strict mode raises the managed `EncoderFallbackException` or `DecoderFallbackException` with the original UTF-16 index / byte offset and invalid units. `GetBytes` does not prepend the preamble. `Encoding.UTF8` uses the BOM-enabled singleton; each nonempty `GetPreamble` result is a fresh array so one caller cannot mutate a later result. Maximum count calculations include the extra pending-code-unit allowance and checked Int32 bounds.

The experiment preserves source UTF-16 code units through frontend and IR serialization. Its first strict-fallback run exposed a bug before the encoding algorithm: System.Text.Json had replaced a lone surrogate in an `ldstr` transport string. The corrected host transports `ushort[]` and the emitter reconstructs each unit. Encoding replacement is an operation of the selected managed encoding, never an implicit serialization policy for C# string literals.

This completed batch validates one-shot UTF-8 and selected Rune scalar APIs. Stateful Encoder/Decoder fallback buffers, destination-shortage behavior, custom fallback objects and UTF-16/UTF-32/ASCII remain distinct member/algorithm work. Pinned category/case tables are now exercised in the compiled Regex source chain; that does not admit every public Unicode API. JavaScript Unicode regular expressions or ambient ICU data are not credited as exact .NET Unicode data. UTF-8 scalar conversion is O(n) in input units with O(output) allocation; count-only variants can avoid the output allocation once their identical failure order is established.

## 11. CALENDAR-TICKS: complete integer time representation

Sources: CoreLib [`DateTime.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/DateTime.cs), [`DateOnly.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/DateOnly.cs), [`TimeOnly.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/TimeOnly.cs), and [`TimeSpan.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/TimeSpan.cs). BCL-R2-E09 validates the selected operations.

Store DateTime ticks as an exact integer plus kind state; DateOnly is an exact day number; TimeOnly is ticks within a day; TimeSpan is a signed 64-bit tick count. The experiment uses BigInt and value-copy policies. It does not use native Date as internal storage. Constructor calls through a managed location must initialize that location, while `newobj` returns a fresh value; the same general external value policy handles both.

`DateToTicks` validates the Gregorian date and computes days with the 400-year rule. `GetDate` ports the selected Euclidean-affine algorithm: six-hour division, 100-year quotient/remainder, exact multiplication by 2,939,745, low/high 32-bit extraction and March-based month/day reconstruction. BigInt preserves the intermediate multiplication. `AddMonths` uses the source's negative-month quotient rule and clamps the day to the destination month; `AddYears` handles leap-day clamping. Sub-day ticks and kind are preserved. Bounds failures retain the method's actual parameter name (`months` or `value`).

TimeOnly addition uses signed quotient/remainder, normalizes the remainder into one day and returns the wrapped-day count. TimeSpan add/subtract/negate check signed 64-bit bounds. `FromSeconds(double)` truncates the scaled ticks under the selected Runtime method, whereas multiplication rounds to the nearest tick with ties to even before the overflow check. These are distinct operations and cannot share an indiscriminate `Math.round` helper.

Calendar arithmetic is O(1) integer work with bounded storage. Culture formatting/parsing, alternate calendars, local ambiguous/invalid times, DateTimeOffset conversion, timezone data, clock providers and leap-second host paths remain separate dependencies under JS-TIME-GLOBALIZATION. The tested UTC/unspecified scalar routes do not establish those host/data semantics.

## 12. Remaining foundational research, without reducing target scope

The exact member ledger keeps these obligations visible. Counts of selected declarations or successful inputs do not close them.

| Domain | Evidence now available | Foundational work still needed before broad admission |
|---|---|---|
| Immutable / frozen / concurrent collections | Fixed Runtime library source route and exact public members | Persistent-tree/builder ownership, freeze/hash layouts, concurrent storage and memory policy; official branch-level tests |
| Full LINQ | Generated selected iterator/terminal/reduction branches | Complete source-specialization lattice, ordering/grouping/joins, nullable/decimal and floating aggregates, async/provider distinctions |
| Unicode / encoding | Generated one-shot UTF-8, scalar Rune and malformed-data tests; pinned category/case tables exercised by the Regex engine | Complete public Unicode/casing API mapping, normalization, custom/stateful fallbacks, other encodings and destination buffer partial writes |
| Calendar / globalization | Generated Gregorian/tick arithmetic | Formatting/parsing, calendars, cultures, compare options, timezone transition data and versioned provider differences |
| Regex | Actual Runtime parser/writer/execution/capture algorithms compiled through the shared compiler; 2,564 dynamic match/parse comparisons, plus fixed-program kernel evidence | Full timeout policy, symbolic/nonbacktracking engine, generated-regex closure, full optimization and complete public facade |
| Math / numerics | Existing C05 numeric experiments plus exact member inventory | Per-overload algorithms, platform libm accuracy, decimal formatting, complex/vector/matrix edge cases and generic math closure |
| Reflection / binder / expressions / portable IL | Existing dedicated C# contracts and generated semantic suites | Member retention, complete dynamic rule/cache/metadata paths and verified execution closure, not native JS coercion |
| I/O / network / resources / diagnostics | Declared host capability contracts and root's full-stack experiments | Exact facades, state/error/cancellation order, Linux/Node/browser adapters and source-based portable buffering |

H5 was additionally checked as an ordinary-JS regex reference at commit `7c343e6074da28a22383ae9cd688cc8c23e551f7`, Apache-2.0. Its actual `RegexEngine` throws for Unicode category/block constructions and delegates character scanning to native JavaScript regular expressions; its parser also has explicit gaps. It is not selected as proof of .NET Regex compatibility. Runtime parser/IR/interpreter algorithms remain the primary route. An alternative's unsupported branch is a reason to continue the implementation research, not to remove the corresponding .NET target feature.

## 13. Regex source-port execution and reusable managed algorithm bodies

The selected execution route is the fixed Runtime [`RegexInterpreter`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.RegularExpressions/src/System/Text/RegularExpressions/RegexInterpreter.cs) algorithm compiled as managed C# source through official Roslyn synthesis, verified static IL import and the shared JavaScript backend. The research adaptation has passed [BCL-R2-E10](bcl-validation.md#bcl-r2-e10-upstream-regex-execution-algorithms-compiled-as-ordinary-javascript). This provides a concrete alternative to hand-translating every BCL body: selected upstream bodies can retain C# control flow, value types, generic calls and exception semantics while only their leaf intrinsics/host dependencies receive exact replacement mappings.

The immutable Regex program stores integer opcodes/operands, exact UTF-16 strings and character classes, capture numbering, options and culture/data policy. The runner owns descending backtracking and grouping stacks, a capture-crawl stack, input position and current opcode. First and second backtracking arms have distinct tags; saved positions are restored together with capture changes. `Setjump`, `Backjump` and `Forejump` preserve lookaround/atomic scope boundaries. Empty-loop checks prevent a successful zero-width body from looping forever. Right-to-left is a per-opcode fact, including lookbehind inside a left-to-right match.

[`RegexRunner`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.RegularExpressions/src/System/Text/RegularExpressions/RegexRunner.cs) capture/transfer algorithms and [`Match`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.RegularExpressions/src/System/Text/RegularExpressions/Match.cs) negative capture-link encoding preserve balancing groups and rollback. Successful completion compacts balancing history before exposing Group/Capture results. A last-capture-only representation would fail the public Captures contract.

Character-class membership uses [`RegexCharClass`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.RegularExpressions/src/System/Text/RegularExpressions/RegexCharClass.cs)'s range parity, grouped category tests, negation and iterative subtraction. Category lookup uses the source's 11:5:4 table indexing; whitespace is the table's dedicated flag. Unicode and ECMAScript word boundaries remain distinct. Ignore-case backreferences use the pinned [`RegexCaseEquivalences`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.RegularExpressions/src/System/Text/RegularExpressions/RegexCaseEquivalences.cs) tables with the invariant/non-Turkish/Turkish I policy. Native JS lowercase and RegExp are not substitutes for these operations.

Conservative candidate scanning is semantically usable before porting `RegexFindOptimizations`; it must still preserve search start, slice bounds, zero-length advancement and direction. Backtracking has pattern-dependent worst-case cost, so production requires the source-defined timeout checks and an explicit clock/resource policy. The current experiment's step budget is a research guard only. Dynamic parsing/writing is now exercised by BCL-R2-E11. Symbolic execution, complete optimization and public replacement/split/cache policies remain separately owned, with their actual joint behavior accepted by JS-REGEX.

The source-port build records original public member identity, selected source body identity/hash, adaptation rules, required helpers, data assets and source origins. After binding, replacement resolution selects the generated managed body before closure analysis, as for the Code First codec facade. It never marks an ordinary managed body as a foreign call or inserts a general runtime IL interpreter. Missing body/helper dependencies produce the exact closure diagnostic. The formal member index grants only the bounded evidence actually observed; a successfully compiled kernel does not admit an entire assembly automatically.

## 14. Dynamic Regex source chain and closure-driven BCL implementation

[BCL-R2-E11](bcl-validation.md#bcl-r2-e11-dynamic-regex-parser-writer-and-execution-source-chain) resolves the earlier missing dynamic parser mechanism. The selected production route starts from the pinned `RegexParser`/`RegexWriter` managed bodies, with their exact helper/data closure, instead of inventing another pattern grammar. Capture prescan assigns automatic/named/sparse slots before the second scan resolves references. Scoped options use an explicit stack; character-class scanning builds ranges/categories/subtractions; error construction occurs at the original scanner position. Sparse capture maps are converted to dense runtime indices in the writer.

The writer performs its iterative depth-first tree walk using child-index and emitted-offset stacks. Branch targets are patched after child emission; loop bounds and backtracking requirements are explicit. String/character-class constants are interned through the managed dictionary. Necessary structural reductions remove noncapturing Group nodes and normalize omitted conditional branches before writing. Optimizer-only transformations can follow later, but cannot change capture ordering, RTL behavior or error observations. The experimental source port omits those optimizations while proving the conservative route for the recorded cases.

The character-class builder retains `Canonicalize`'s range sorting/merge, negation normalization and category/subtraction rules, together with the pinned property-block and case-equivalence tables. Sorting depends on `ArraySortHelper<T>`'s scalar algorithms, typed copy rules and managed comparer-exception scope. The separate [E12](bcl-validation.md#bcl-r2-e12-sorting-callbacks-failure-state-and-parser-text-dependencies) caller corpus checks comparison traces, partial mutation and failure timing, rather than merely checking that the final values look sorted. The full signature-selected sorting surface remains owned by JS-SEQUENCE-COLLECTIONS.

Private carrier substitutions are implementation choices with explicit costs: array-backed temporary builders allocate instead of renting stack/span storage; indexed strings replace read-only span views; the conservative candidate scanner may do more work than `RegexFindOptimizations`. Table indexing is bounded; scanner/writer work depends on pattern/tree size, character-class sorting is O(r log r), and expanding ignore-case ranges may inspect every UTF-16 unit in a range. Backtracking remains pattern dependent. Production acceptance must include source-defined timeout/clock checks, allocation budgets and the selected optimization policies; the current logical step budget grants no timeout equivalence.

This is also the concrete implementation strategy for the remaining admitted BCL surface: select one exact public overload, map it to a pinned upstream managed body, discover its real transitive closure, compile those bodies through the common frontend/IR/backend, and supply narrow typed intrinsics or host adapters only at genuine leaves. A family-wide namespace rule is not a body map. A reference declaration without a resolved body/helper/data closure is not admitted as executable. Public identity, metadata, exception scopes and source provenance remain tied to the original managed member; private source relocation is represented as a managed-body substitution after binding and before closure. No thousands-of-overloads manual JavaScript rewrite is required by this strategy.

The parser experiment's internal Hashtable/temporary buffer/CharRange substitutions are not evidence for the complete public Hashtable, ValueListBuilder or ValueTuple API. The full BCL index retains each public overload's own status. Other foundational domains in section 12 still require their own algorithm selection, source closure and local conformance; the successful Regex chain does not close them by analogy.
