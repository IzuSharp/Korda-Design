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
normalization boundaries and grapheme boundaries; sorting alone establishes none
of those. Search source adaptation is active separately from the completed E04.

## Selected-surface audit and remaining algorithm work

The complete B01–B34 files were parsed and rejoined as 206 distinct types,
11,076 declaration rows and 1,544 accessor identities. Their source-route and
signature dependency columns are targets, not completed body closures. The prior
179 registered / 362 static-reference / 336 attempted-invocation row totals are
round-two publication evidence. They must not be labeled a current all-provider
join after the shared compiler/helper revisions change.

| Remaining domain | Concrete closure still required |
|---|---|
| B02/B03/B05 numeric types | Public BigInteger/Int128/UInt128 signatures, generic static-interface dispatch, complete conversions/parsing/formatting and arithmetic source/test closure; private mathematical kernels do not establish those public rows |
| B09/B10 collections | Remaining exact List/Dictionary/HashSet/tree operations and interface slots, persistent builders/bulk operations, public frozen factories/alternate lookup, full concurrent families and worker representation policies |
| B11 LINQ | Remaining Enumerable overloads, callback/disposal/failure timing, lookup/group/join/ordering and numeric reductions for each closed type; Queryable retains its provider protocol |
| B17/B18 time/globalization | Exact public tick/calendar/DateOnly/TimeOnly/TimeSpan overloads, parsing/formatting, timezone transitions and data/provider policies, culture facade and search |
| B20 Regex | Public construction/match/replace/split/result facades, source-generated routes, symbolic NonBacktracking engine, timeout policy and complete option/character-class closure |
| B06/B21 text/Unicode/encoding | Remaining strings/builders, Rune/Char mapping and scalar validation; encoding state/fallback destinations, spans, aliasing and error ordering beyond the tested routes |
| Other selected families | Their exact members retain existing owners and independent C# binding, managed BCL, JS import and JS/TS export evidence axes |

Compiled renamed source kernels remain useful algorithm evidence even when no
original public facade is registered. Conversely, a registered exact key with an
unexecuted branch remains a gap. The new completed experiments improve specific
closures; neither a corpus total nor an expanded plan changes these remaining
implementation obligations.
