# BCL round-three algorithms and dependency closure

Read the [exact-member inventory](bcl-members.md),
[round-two implementation map](bcl-implementation.md) and
[round-three execution evidence](bcl-validation-round3.md) together. The following
are bounded research implementations and decisions. Product task acceptance still
requires the exact public facade, typed dependency closure and all declared tests.

## Exact source and policy joins

| Contribution | Exact public/algorithm entry | Source body or helper dependencies | Executed evidence |
|---|---|---|---|
| Ordinal equality | `String.Equals(String,String,StringComparison)`; selected modes Ordinal/OrdinalIgnoreCase | Runtime `String.Comparison.Equals`, `OrdinalCasing.Icu.CompareStringIgnoreCase`, ICU ordinal-page exceptions, Unicode 16 simple uppercase table | BCL-R3-E01 |
| Integer parsing | `Int32.Parse(String)` with declared invariant NumberFormatInfo policy | Runtime `Number.TryParseBinaryIntegerStyle`, trailing-NUL consumption, bounded UInt32 accumulator and exact exception precedence | BCL-R3-E01 |
| Decimal | Six constructor signatures; arithmetic operators; `Abs`, three-argument `Round`, `Ceiling`, `Floor`, `Truncate`, `Max`, `Min`, `Compare`, `GetBits`, `GetHashCode`, currency conversions; explicit Decimal to Single/Double/Int64/UInt64 conversions | Runtime `Decimal.cs`, `Decimal.DecCalc.cs`, typed immutable value policy and exact BigInt coefficient primitives | BCL-R3-E03 |
| Collation | `CharsTrie`, `CollationData`, `UTF16CollationIterator`, `FCDUTF16CollationIterator`, `CollationIterator`, `CollationKeys`, `CollationCompare` | ICU root/tailoring Trie2/CE32/context/CE/unsafe-set/compression data; fixed Unicode FCD/NFD; settings, reorder ranges and owned buffers | BCL-R3-E04 |
| Culture search | `StringSearch.Search`/`SearchBackwards`, processed CE iteration, `CollationElementIterator.Next`/`Previous`/`SetOffset` and Unicode grapheme boundaries | E04 data/iteration closure, pattern CE tables, forward/reverse CE buffers and exact source-text offsets; Unicode 16 GCB/Extended_Pictographic/Indic_Conjunct_Break properties | BCL-R3-E05 |
| BigInteger | Byte-array and byte-span constructors; signed/unsigned endian export; exact arithmetic, comparison, shifts, GCD/Pow/ModPow, DivRem and selected bit properties | Runtime `BigInteger.cs`, `BigIntegerCalculator.GcdInv.cs`/`PowMod.cs` semantics; immutable BigInt primitives, generated C# GCD/exponent loops, exact byte/span and out-location dependencies | BCL-R3-E06 |
| Public grouping/lookup/joins | Eight GroupBy, four ToLookup, two Join, two GroupJoin, Empty and one-argument Count signatures | Runtime Lookup/Grouping/Iterator/PartialArrayEnumerator, Join/GroupJoin, Count and GroupBy GetCount bodies; HashHelpers and exact comparer/array/list/argument-exception dependencies | BCL-R3-E07 |

Conversions include their return type in the canonical research method key. Four
`Decimal.op_Explicit(Decimal)` overloads cannot share a key that omits the result
type. Registered constructor overloads are `Int32[]`, `(Int32,Int32,Int32,Boolean,Byte)`,
`Double`, `Single`, `Int64` and `UInt64`. The source fixture and its invocation trace
retain which were actually reached. Property/accessor counts are not fabricated
from a containing type or a similarly named internal source method.

## Decimal representation and arithmetic

Runtime
[`Decimal.DecCalc.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Decimal.DecCalc.cs)
and [`Decimal.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Decimal.cs)
are pinned at `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, MIT.
The research value stores immutable unsigned magnitude of at most 96 bits, scale
0..28 and a separate sign. Copy/default/constructor policies respect managed value
semantics; constructor calls through a location write that location.

`DecAddSub` alignment and zero-sign decisions become exact signed BigInt sums.
`VarDecMul` preserves the source's small-product underflow/zero distinctions.
`ScaleResult` becomes exact coefficient division with complete discarded remainder,
round-to-even and carry-aware overflow. Every trial rounds from the original exact
coefficient; rounding an already rounded intermediate is forbidden. `VarDecDiv`
keeps exact-divisibility scale behavior separate from nonzero-remainder expansion,
selects a representable quotient and removes trailing zeroes under the source
policy. `VarDecMod` preserves dividend sign and the unchanged smaller-dividend
representation. `InternalRound` separately implements all five midpoint modes.

IEEE conversion decomposes the exact sign, significand and exponent. Powers of two
and five preserve the rational value; final conversion rounds once. Floating output
uses an exact Decimal rational and explicit IEEE rounding instead of Number(decimal
text). Hashing first removes trailing coefficient zeroes; all zero representations
hash identically. Currency conversion preserves scale 4 specifically for zero.
Arithmetic intermediates are bounded by 96-bit operands, scale limits and IEEE
width; this design is not permission to build an unbounded BigInt from arbitrary
parsing input. Parsing and formatting remain separate source closures.

These helpers are a deliberate algorithm adaptation to BigInt, not a line-for-line
translation of DecCalc's multiword buffers, intrinsics or unsafe layout. The
compiled caller and independent expected-value tests validate the listed branches.
The selected 192 declarations and 12 accessors remain the required Decimal target.
Generic Math interfaces, all conversion overloads and object/facade behavior need
exact joins before whole-type admission.

## BigInteger representation and exact selected entries

Runtime
[`BigInteger.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Runtime.Numerics/src/System/Numerics/BigInteger.cs),
[`BigIntegerCalculator.GcdInv.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Runtime.Numerics/src/System/Numerics/BigIntegerCalculator.GcdInv.cs)
and [`BigIntegerCalculator.PowMod.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Runtime.Numerics/src/System/Numerics/BigIntegerCalculator.PowMod.cs)
supply the source semantics. A private immutable BigInt type policy implements
default zero and value copies. Exact primitive helpers replace limb storage;
generated C# implements the Euclidean recurrence and square/multiply recurrence.
The latter preserves negative-exponent rejection, zero-modulus failure and the
negative-base/odd-exponent result sign. It does not port Lehmer acceleration,
Montgomery/Barrett reducers or pooled limb-buffer algorithms.

The 38 executed keys are the two constructors `Byte[]` and
`(ReadOnlySpan<Byte>,Boolean,Boolean)`; `ToByteArray(Boolean,Boolean)`,
`GetByteCount(Boolean)`, `GetBitLength()`, `Abs`, `Compare`, `Max`, `Min`,
`GreatestCommonDivisor`, `Pow(BigInteger,Int32)`, `ModPow`,
`DivRem(BigInteger,BigInteger,out BigInteger)`, `PopCount`, `LeadingZeroCount`,
`TrailingZeroCount`; the getters Sign/IsZero/IsOne/IsEven/IsPowerOfTwo/Zero/One;
addition/subtraction/multiply/divide/remainder, three binary bitwise operators,
ones-complement, negation, three shifts, inequality; and explicit conversion to
Int64. Full parameter and return identities are joined to the B05 declaration
rows. There is no name-only admission for the remaining overloads.

Byte import/export retains two's-complement sign extension, minimal padding,
unsigned rejection of negatives, endian reversal and zero's one-byte encoding.
The constructor writes a managed value receiver when called through a location.
DivRem writes its out argument through the shared location abstraction. Span and
Array.Copy dependencies are explicit. Bit-count semantics retain the source's
32-bit counting convention even though unsigned-right-shift uses 64-bit storage
limbs on the pinned profile; one generic word-size shortcut cannot implement both.

Arithmetic cost follows the JavaScript engine's BigInt algorithms and operand
size. Modular exponentiation reduces intermediate products; ordinary exponentiation
necessarily grows with its result. The research GetByteCount helper currently
materializes the byte representation, an avoidable allocation recorded as a
remaining cost issue. These experiments establish the tested values and failures,
not unbounded-resource, constant-time or native-performance guarantees.

E06b adds an exact 19-slot BigInteger Generic Math type policy. Source defaults in
[`IAdditionOperators.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Numerics/IAdditionOperators.cs),
[`IMultiplyOperators.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Numerics/IMultiplyOperators.cs)
and [`IUnaryNegationOperators.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Numerics/IUnaryNegationOperators.cs)
justify the checked-default forwarding for this closed type. Other entries bind
the full interface slot to an existing exact public arithmetic/bit/property key.
The mapped MethodRef supplies concrete parameter/return types, so generic argument
copying cannot use an unresolved interface type parameter. This route adds tested
dispatch paths to existing E06 members rather than inventing new public rows.

## Portable collation closure

The managed body source is
[ICU4N Collation](https://github.com/NightOwl888/ICU4N/tree/4862d1788a610266d25587c3f5ec1e74d6c14d02/src/ICU4N.Collation/Impl/Coll),
commit `4862d1788a610266d25587c3f5ec1e74d6c14d02`, Apache-2.0 with upstream ICU notices.
The semantic/data reference is
[ICU release-76-1](https://github.com/unicode-org/icu/tree/8eca245c7484ac6cc179e3e5f7c1ea7680810f39/icu4c/source/i18n),
commit `8eca245c7484ac6cc179e3e5f7c1ea7680810f39`, Unicode license.
Runtime's pinned `pal_collation.c` supplies exact option cloning, kana/width rules
and variable-top policy. The reference provider is Linux ICU 76.1 / Unicode 16.
Older ICU4N source is reconciled and tested against that provider; the whole older
package is not declared equivalent to ICU 76.

The portable route contains the actual CharsTrie reader core, CE32 special-tag
resolution, prefix/contraction matching, expansion/context buffers, numeric CE
encoding, UTF-16 traversal, FCD segment traversal and NFD normalization of affected
segments. Sort-key generation uses the actual ICU4N `CollationKeys` level writers,
compression and sink logic. Comparison uses `CompareUpToQuaternary` with the same
settings/data. String/memory views become immutable strings with retained offsets;
owned character/CE buffers replace private builder/span storage. These adaptations
may allocate more and make no source-performance parity claim.

The binary reader checks section counts/offsets, serialized Trie2 shape, CE32/CE
regions, contexts and unsafe-set bounds. Omitted tailoring data inherits the root
where the format specifies it. The root payload is 577,472 bytes. FCD lookup uses
1,926 nonzero code-point values from the same fixed provider; runtime lookup is
portable binary search. NFD uses the previously independently tested Unicode 16
normalizer. Provider selection is explicit: normalization is performed only when
the actual CHECK_FCD setting requires it. Whole-input normalization would alter
observed behavior and cannot replace the iterator policy.

The public facade must still implement exact range/options/null ordering, culture
selection/caching, invalid provider diagnostics and identity. Search additionally
requires source-text offsets, forward/backward CE processing, expansion boundaries,
normalization boundaries and grapheme boundaries. E05 now executes that source
closure using selected actual
[`StringSearch.cs`](https://github.com/NightOwl888/ICU4N/blob/4862d1788a610266d25587c3f5ec1e74d6c14d02/src/ICU4N.Collation/Text/StringSearch.cs)
and [`CollationElementIterator.cs`](https://github.com/NightOwl888/ICU4N/blob/4862d1788a610266d25587c3f5ec1e74d6c14d02/src/ICU4N.Collation/Text/CollationElementIterator.cs)
bodies. The selected pattern tables, processed-CE forward/backward buffers,
matching and boundary decisions remain compiled C#. Minimal CharacterIterator,
collator storage and break-iterator adapters replace package facade infrastructure.
The Unicode property lookup uses 1,481 compressed ranges; the complete official
grapheme test file validates the boundary algorithm independently. List interface
slot dependencies use the existing managed collection implementation through an
exact type policy. Public culture/search facade admission remains additional work.

## Selected-surface audit and remaining algorithm work

E07 maps the original public Enumerable calls to renamed compiled bodies from
[`Lookup.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Linq/src/System/Linq/Lookup.cs),
[`Grouping.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Linq/src/System/Linq/Grouping.cs),
[`Join.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Linq/src/System/Linq/Join.cs),
[`GroupJoin.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Linq/src/System/Linq/GroupJoin.cs)
and their iterator/count dependencies. Grouping and lookup objects implement the
original IGrouping/ILookup/IEnumerable/IList interfaces. Their hash bucket chains,
insertion-order ring, grouping buffer growth, eager/deferred split, original
iterator state machines and comparator callback order execute as C# source.
HashHelpers' prime sizing and FastMod are compiled source. No native JS Map/groupBy
or substituted expected grouping table supplies results.

The adapter removes debugger-only metadata and unused Iterator Select/Where and
Lookup.ToList paths. The selected Count optimization remains because callbacks
make it semantically observable. Argument helper throws become exact managed
exceptions with ParamName; their localized message text is outside this batch.
Array.Resize/IndexOf and the materialized-array AddRange dependency use explicit
typed helpers. Generated methods retain closed generic arguments, source interface
maps, value copies and shared two-pass exception cleanup. The 24 private exact
bindings all have static references and observed calls: 18 Enumerable entries and
six dependencies. Twenty-two join selected rows; the two exception constructor
types are outside the selected inventory and stay visible as closure dependencies.

The complete B01–B34 files were parsed and rejoined as 206 distinct types,
11,076 declaration rows and 1,544 accessor identities. Their source-route and
signature dependency columns are targets, not completed body closures. The prior
179 registered / 362 static-reference / 336 attempted-invocation row totals are
round-two publication evidence. They must not be labeled a current all-provider
join after the shared compiler/helper revisions change.

| Remaining domain | Concrete closure still required |
|---|---|
| B02/B03/B05 numeric types | E06 executes 38 exact BigInteger entries; remaining BigInteger and Int128/UInt128 signatures, remaining generic static-interface dispatch, complete conversions/parsing/formatting and arithmetic source/test closure stay open |
| B09/B10 collections | Remaining exact List/Dictionary/HashSet/tree operations and interface slots, persistent builders/bulk operations, public frozen factories/alternate lookup, full concurrent families and worker representation policies |
| B11 LINQ | E07 executes 18 grouping/lookup/join/empty/count signatures; remaining overloads, ordering/set/numeric reductions and optimized terminal combinations still need exact closed-type/callback/disposal assertions; Queryable retains its provider protocol |
| B17/B18 time/globalization | Exact public tick/calendar/DateOnly/TimeOnly/TimeSpan overloads, parsing/formatting, timezone transitions and data/provider policies, culture facade and search |
| B20 Regex | Public construction/match/replace/split/result facades, source-generated routes, symbolic NonBacktracking engine, timeout policy and complete option/character-class closure |
| B06/B21 text/Unicode/encoding | Remaining strings/builders, Rune/Char mapping and scalar validation; encoding state/fallback destinations, spans, aliasing and error ordering beyond the tested routes |
| Other selected families | Their exact members retain existing owners and independent C# binding, managed BCL, JS import and JS/TS export evidence axes |

Compiled renamed source kernels remain useful algorithm evidence even when no
original public facade is registered. Conversely, a registered exact key with an
unexecuted branch remains a gap. The new completed experiments improve specific
closures; neither a corpus total nor an expanded plan changes these remaining
implementation obligations.
