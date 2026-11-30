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
| Public CompareInfo | Six String Compare, twelve String/Char IndexOf, twelve String/Char LastIndexOf signatures; GetCompareInfo(String) and Name | Runtime CompareInfo validation/slicing bodies, E04/E05 portable ICU algorithms, native-facade empty/backward policy, custom Runtime search-break profile, exact ordinal and ASCII policy | BCL-R3-E08 |
| Public UTF-8 Decoder | Encoding.GetDecoder; Decoder Reset, two GetCharCount, two GetChars and array Convert signatures; Fallback getter/setter and FallbackBuffer getter | Runtime DecoderNLS, Encoding.Internal, DecoderFallback and replacement/exception buffer bodies; scalar Rune decoding, typed spans, exact validation and custom virtual fallback callbacks | BCL-R3-E09 |
| Public Regex match/capture/split | Two constructors, selected instance metadata/IsMatch/Match/Matches/Split entries and Match/Group/Capture/collection objects | Runtime public validation, metadata, collection and Split bodies; the existing portable parser/writer/interpreter; exact public object/virtual-slot and argument-error adapters | BCL-R3-E10 |
| Public Regex replacement and callback dependencies | Six instance Replace signatures, Match.Result(String); String ToUpper/ToLower and invariant counterparts, Format(String,Object) with string/null argument | Runtime replacement parser/rule/simple-text/segment/evaluator bodies, weak-storage boundary, TextInfo/ICU scalar casing and ValueStringBuilder format grammar | BCL-R3-E11 |
| Public UTF-8 Encoder and Rune dependencies | Encoding.GetEncoder; Encoder array Count/Bytes/Convert, Reset and fallback properties; Rune DecodeFromUtf16 and TryEncodeToUtf8; String.ToCharArray | Runtime EncoderNLS, Encoding.Internal, UTF8Encoding scalar hooks, original fallback buffer and Rune bodies; managed locations, exact exceptions and real custom callbacks | BCL-R3-E12 |
| UTF-8/ASCII Encoder and Decoder span profiles | Six public Span Count/GetBytes/GetChars/Convert signatures; ASCII constructor/Encoding.ASCII factory; existing array/state entries under both profiles | Runtime Encoder/Decoder span wrappers composed with NLS state bodies; ASCII fast/fallback paths, scalar narrowing/widening, per-Encoding strategy identity and real custom pair callbacks | BCL-R3-E13 |
| Public List bulk, predicate and storage state | Three constructors; Add/Insert/AddRange/InsertRange, Clear/RemoveAt/RemoveAll; Find/FindAll/FindLast, six FindIndex/FindLastIndex signatures, Exists/TrueForAll/ForEach; three CopyTo signatures, EnsureCapacity and Count/Capacity/Item accessors | Original List bodies with live typed storage, source growth/validation/version order, exact array collection slots and reference-containing tail clearing; bounded List/null ToList dependency | BCL-R3-E14 |
| Public TimeSpan arithmetic | Five constructors, components/totals, integer/floating factories, comparison/equality/hash, arithmetic and operators; 66 exact TimeSpan entries | Original TimeSpan bodies, scalar BigMul and private Int128 word arithmetic, original Int64 comparison/hash and Math rounding/absolute-value dependencies; exact typed value/field/virtual-slot boundary | BCL-R3-E15 |
| Original Queue/Stack and enumeration dependencies | Exact public constructors/content/capacity/enumeration entries; scalar Array searches; SequenceEqual, ElementAt and expanded ToList dependencies | Original Queue/Stack/EnumerableHelpers/empty-enumerator bodies, E14 live List storage, exact interface slots and bounded scalar comparer/span adapters | BCL-R3-E17 |
| Original HashSet and typed dependencies | Six exact constructors; content/capacity/predicate/copy/enumeration entries for the specified Int32/String/Double/Single profiles | Original HashSet bodies, E16 hash/comparer closure, E17 Int32 guards/List source, explicit typed Array.Clone and four pinned enumeration resources | BCL-R3-E18 |
| Exact infinity predicates | Double.IsNegativeInfinity(Double), IsPositiveInfinity(Double) | Runtime Double equality bodies with the shared raw-NaN value boundary; exact UInt64 bit construction in the compiled caller | BCL-R3-E02b |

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
exact type policy. E08 supplies the separately bounded public facade below.

## CompareInfo facade and Runtime search profile

E08 retains the selected public validation and span-slicing bodies from Runtime
[`CompareInfo.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Globalization/CompareInfo.cs).
Exact original public keys redirect to renamed compiled bodies. String.TryGetSpan
becomes the same unsigned bounds test followed by an actual typed span. ThrowHelper
calls become exact argument exceptions with ParamName. Culture comparison/search
uses the E04/E05 source algorithms and admitted ICU76 data. Ordinal comparison
uses the fixed Unicode16 ordinal-casing primitive; ordinal search retains UTF-16
indices and uses that same comparison policy for non-ASCII candidate windows.

The native wrapper in
[`pal_collation.c`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/native/libs/System.Globalization.Native/pal_collation.c)
adds observable policy around usearch: empty source comparison, backward zero-length
end adjustment, and an external customized break iterator. The latter is a distinct
portable rule profile. Standard E05 UAX #29 boundaries remain available separately.
Runtime's six-script Consonant/Virama and nonzero-CCC Extend/ZWJ sets are generated
from fixed Unicode16 data and independently verified over every code point against
ICU76 UnicodeSet. The state machine retains control exclusions, Hangul, Prepend,
extended pictographic chaining, RI parity and the selected Indic sequence rule.
Supplying the external iterator also changes StringSearch's conditional allowance
for matches ending within a grapheme cluster; replacing only the CRLF decision
would leave that dependency unresolved.

The ASCII shortcut uses actual Runtime
[`CompareInfo.Icu.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Globalization/CompareInfo.Icu.cs)
locale/options eligibility and its original ReadOnlySpan<Boolean> HighCharTable.
A conservative whole-input guard takes the ordinal route only when every source
and target unit qualifies. All other text takes CE search. This handles the long
official near-match without claiming that every source optimization or SIMD
implementation has been ported. The private binding module contains 42 exact keys;
the new public-facade admission join intentionally selects its 32 CompareInfo keys.
The remaining ordinal, data and exception dependencies retain their own identities.

Factory/name behavior is implemented for ten registered culture names and 57
option packs, including the two selected sort aliases. The small profile cache is
a declared research data scope, not the complete CultureInfo cache/data/fallback
policy. Full CompareInfo, SortKey, CultureInfo and provider admission still requires
the remaining exact public entries and their own assertions. E08's 5,606 requests
and 32 selected rows are different quantities.

## UTF-8 Decoder state and fallback

Runtime
[`DecoderNLS.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Text/DecoderNLS.cs),
[`Encoding.Internal.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Text/Encoding.Internal.cs),
[`Decoder.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Text/Decoder.cs),
[`DecoderFallback.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Text/DecoderFallback.cs),
[`DecoderReplacementFallback.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Text/DecoderReplacementFallback.cs)
and `DecoderExceptionFallback.cs` supply the selected MIT source bodies. Nine
renamed source classes retain the carry/drain, fallback buffer, count/conversion,
flush/completion and reset state machines. Public exact bindings redirect the
selected UTF-8 Decoder calls to these compiled bodies.

The original four-byte carry word becomes an owned four-byte array. Pointer entry
wrappers become typed spans after the original null/index/count validation; array
entry signatures and first-failure order remain observable. The Encoding source's
commented scalar reference loops replace its accelerated primitive calls. Their
Rune decoder is the already tested UTF-8 maximal-invalid-subpart primitive, and
UTF-16 emission preserves surrogate-pair destination requirements. These are
explicit representation/primitive substitutions, not a claim that the original
SIMD or unsafe buffer implementation was compiled unchanged.

Replacement and exception fallbacks use their original buffer algorithms. A
small adapter preserves the original public custom-fallback object and invokes its
virtual CreateFallbackBuffer/Fallback/GetNextChar/MovePrevious/Remaining/Reset
members through the shared compiler. Stable wrapper identity is maintained for
the default fallback and buffer, and the original custom objects are returned by
the corresponding getters. Setting Fallback while a buffer has remaining data
throws before replacing either object. Count/drain failure, partial conversion,
reset and custom callback failures are tested separately from final decoded text.

E09's 34 additional exact keys are all statically referenced and invoked. Twenty
keys join 19 selected rows: 14 B21 rows, four Char/Rune dependency rows in B06 and
one ArgumentException row in B01. Thirteen public dependency keys concern
unselected fallback-buffer/replacement/exception or argument-exception types;
the private DecodeFirstRune key is not promoted to a public Rune API. The full
signature, source and invocation join remains separate from the 605 stateful
requests and 331 upstream assertions. Localized messages are simplified while
exception category, ParamName and fallback byte/index information are retained.

## UTF-8 Encoder state, fallback and public Rune dependencies

E12 ports original bodies from Runtime
[`EncoderNLS.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Text/EncoderNLS.cs),
[`Encoder.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Text/Encoder.cs),
[`EncoderFallback.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Text/EncoderFallback.cs),
[`EncoderReplacementFallback.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Text/EncoderReplacementFallback.cs)
and `EncoderExceptionFallback.cs`. The same pin supplies Encoding.Internal,
Encoding overflow helpers, UTF8Encoding.GetEncoder/TryGetByteCount/EncodeRune and
Rune.DecodeFromUtf16/TryEncodeToUtf8. These are compiled private source bodies;
public bindings retain the original exact signatures and an explicit UTF8Encoding
receiver profile. Other encodings do not silently enter the UTF-8 algorithm.

Array entry validation remains in its original order. Pointer tails become typed
spans, with the original mustFlush/throwOnOverflow/charsUsed/completed state updates.
Encoding.Internal's commented scalar reference loops replace accelerated primitives.
Rune's original UTF-16 decoder and UTF-8 writer execute as generated C#, including
incomplete/invalid distinction, maximal invalid subsequence, whole-scalar capacity
checks and untouched destination canaries. UTF8Encoding's scalar hooks and Encoding's
overflow/reset decisions are selected from their original bodies, not an output table.

A pending high surrogate is retained across count-only calls. The byte-producing
drain clears it at the original point, including the source's exceptional-state
behavior. Invalid carry reaches fallback with index -1. A destination too small
for a fallback Rune restores one or two UTF-16 units using MovePrevious; remaining
fallback state is separate from consumed input and completed. Replacement fallback
preserves doubled payload for a surrogate-pair fallback, recursion rejection,
Remaining, rewinding and Reset. Invalid custom fallback UTF-16 throws through the
original GetNextRune path. Original custom fallback and buffer objects retain their
identity, and their virtual callbacks execute as compiled user code. Private
Encoding strategy storage is cached by public Encoding identity: fresh Encoders
share that Encoding's default fallback while keeping distinct mutable buffers.
Per-Encoder replacement does not mutate the Encoding or another Encoder.

The private exception representation bridge stores CharUnknown, CharUnknownHigh,
CharUnknownLow and Index and preserves IsUnknownSurrogate's high-unit predicate.
Localized resource text is simplified; public exception constructors, localization
and arbitrary exception serialization are not admitted by this bridge. The Rune
constructor adapter now writes an existing managed receiver location as well as
returning a new value. String.ToCharArray's exact no-argument dependency copies
UTF-16 code units through managed array stores in place of Buffer.Memmove, preserving
empty-array sharing and nonempty-array freshness.

Forty-three private-manifest keys and the shared String.ToCharArray key have direct
method references and positive counts in both variants. Twenty-nine keys join 28
selected rows: 16 B21, 11 B06 and one B01. Six keys were already joined by earlier
publications; E12 adds 15 B21 and seven B06 declaration rows to the cumulative join.
Its other 14 public dependency keys and one private exception bridge remain outside
the selected rows. At E12, public span/pointer Encoder overloads, other encodings, arbitrary
custom Encoding subclasses, full fallback equality/hash/static-singleton APIs and
native performance remain separate closures. Public Rune coverage is limited to
these exact signatures and their stated scalar/UTF-16/capacity boundaries.

## UTF-8 and ASCII span/state profiles

E13 extends the E09/E12 source closures using original Runtime
[`Encoder.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Text/Encoder.cs),
[`Decoder.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Text/Decoder.cs),
[`EncoderNLS.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Text/EncoderNLS.cs),
[`DecoderNLS.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Text/DecoderNLS.cs)
and [`ASCIIEncoding.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Text/ASCIIEncoding.cs).
The exact new span signatures are Encoder.GetByteCount(ReadOnlySpan<Char>,Boolean),
GetBytes(ReadOnlySpan<Char>,Span<Byte>,Boolean) and Convert with its three out
arguments, plus the corresponding Decoder byte/char Count/GetChars/Convert
signatures. The original public wrappers supply nonnegative span lengths and a
nonnull pinnable reference even for an empty span. Their NLS pointer-state bodies
are composed directly with typed spans, preserving counters, flush, fallback and
completion logic while removing those guaranteed pointer-null/negative-length
checks. The composition does not allocate an intermediate input or output array.
Public pointer entry points are not admitted by this adaptation.

The ASCII path retains its original semantic fast paths. With a single ASCII
replacement character, GetByteCountFast counts each UTF-16 code unit, including
the two halves of a valid surrogate pair. GetBytesWithFallback emits that one
replacement for each unit; a NUL replacement emits an actual NUL byte. The
corresponding decoder fast path counts one character per byte for a single BMP
replacement. These paths cannot be replaced by a generic scalar/Rune fallback
loop. The original generic fallback path remains for expanding, custom or
unrepresentable replacements. Scalar prefix/narrow/widen loops replace the
ASCII vector primitives; they stop at the first non-ASCII unit or destination
limit. SIMD throughput and allocation parity are outside the evidence.

The Encoding.ASCII getter and ASCIIEncoding constructor create the admitted
stateful-profile carrier. Original default-fallback bodies select ASCII's shared
replacement singleton, UTF-8's per-Encoding U+FFFD replacement, or UTF-8's strict
singleton. A cache keyed by the public Encoding identity supplies the private
strategy to each fresh Encoder or Decoder; each has its own pending state and
fallback buffer. Per-converter fallback changes do not alter the shared strategy.
Four new cross-Decoder identity failures exposed the old decoder adapter's
per-call Encoding reconstruction; the original failing inputs pass after the
cache correction. ASCII also makes the compiled custom Encoder's valid-pair
fallback callback reachable, closing that specific E12 test gap.

The publication registers 83 exact private-manifest keys. Fifty-eight have both
direct method references and positive calls in both variants; 25 uninvoked keys
receive no E13 row credit. Forty-eight selected keys join 46 declaration rows:
37 B21, eight B06 dependencies and one B01 dependency, with each Fallback
getter/setter pair sharing its property row. After prior-record overlap, E13 adds
15 B21 rows: the six span entries, two ASCII factory entries and seven existing
UTF-8 one-shot dependencies now directly invoked in this record. Eight public
dependencies outside the selected types and two private representation/scalar
keys remain separate. The seven one-shot Encoding methods are still restricted
to the UTF-8 receiver; actual ASCII calls explicitly reject with the research
unsupported-member diagnostic. Their seven rejection controls are separate from
the 1,122 positive requests. ASCII one-shot conversion, mutable Encoding cloning
and configuration, UTF-16/UTF-32, custom Encoding subclasses, public pointer
overloads and the remaining fallback APIs still require their own source closure.

## Regex public matching, captures and split

E10 reuses the round-two Runtime parser/writer/interpreter source port and adds
original public bodies from
[`Regex.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.RegularExpressions/src/System/Text/RegularExpressions/Regex.cs),
[`Regex.Match.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.RegularExpressions/src/System/Text/RegularExpressions/Regex.Match.cs),
[`Regex.Split.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.RegularExpressions/src/System/Text/RegularExpressions/Regex.Split.cs),
Capture, Group, Match and their three collection classes. The original lazy
MatchCollection, capture histories, sparse group maps, next-match and split
callback bodies execute as generated C#. Parsing remains dynamic; no expected
match table or JavaScript RegExp supplies results.

The integration keeps the source RunSingleMatch validation/slice/zero-length
advance and Tidy policy, with the existing portable interpreter supplying capture
arrays. Group zero retains the original alias between Group's capture buffer and
Match's first buffer. Search position and the previous match's anchor position
remain distinct: advancing an empty match must not move the `\G` anchor. Each
execution owns its runner/capture state. This adaptation does not reproduce the
original runner cache or its allocation behavior. The original Split callback
loop preserves direction, count, captured-group insertion and final ordering.

Exact public carriers preserve Regex/Match/Group/Capture identity while invoking
renamed compiled bodies. An enumerator adapter forwards Current, MoveNext, Reset
and IDisposable.Dispose to the original collection enumerator. Exact type policies
map Object.ToString's virtual slot to Regex.ToString or Capture.ToString; inheritance
cannot be replaced by a member-name fallback. Parse failures retain the public
RegexParseException category, Error and Offset. The group-name numeric parser
uses the selected NumberStyles.None scalar policy, including UInt32 overflow and
trailing NUL, without claiming the public UInt32 parsing surface.

The 60 registered keys all execute in both passing variants. Fifty-eight have
direct decoded method references; 52 join selected rows: 51 B20 declarations and
the List.Reverse(Int32,Int32) dependency in B09. Regex.ToString and Capture.ToString
are the two additional, observed virtual-slot entries and are kept outside this
direct-reference row count. Four public exception dependencies and two private
representation/throw boundaries remain outside these 52 rows. Full exact
signatures are retained in B20; registration does not admit untouched overloads.

The profile uses invariant culture. The Compiled flag retains matching semantics
through the interpreter, without a generated-code performance claim. Arbitrary
current cultures, static cache APIs, timeout constructors/enforcement, NonBacktracking,
GeneratedRegex/RegexRunner extensibility and the complete generic collection
interface/copy surface remain open. E11 adds replacement/Result separately below.
The research step guard
is not a proof of RegexMatchTimeoutException or production timeout granularity.

## Regex replacement, evaluator callbacks and text dependencies

E11 adds Runtime
[`RegexReplacement.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.RegularExpressions/src/System/Text/RegularExpressions/RegexReplacement.cs),
[`Regex.Replace.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.RegularExpressions/src/System/Text/RegularExpressions/Regex.Replace.cs)
and Match.Result to E10's compiled parser/runner/public-object path.
RegexParser.ParseReplacement, ScanReplacement and ScanDollar retain the original
replacement grammar: numbered/named references, special insertions, literalized
unknown references, malformed braces, ECMAScript's longest valid numeric prefix
and overflowing group numbers. Original rule construction maps sparse capture
numbers to their compact slots. ReplacementImpl and ReplacementImplRTL retain
their direction-specific rule traversal.

Both original output algorithms remain: simple left-to-right text records
offset/count pairs, while backreferences and right-to-left replacement collect
string segments. Source loops preserve no-match/count-zero input identity,
direction, selected count/start, group participation and final ordering.
String.Create's unsafe span-state pointer and allocation are adapted to an owned
char array with the same fill loops. Internal ReadOnlyMemory<char> segments become
immutable string/offset/count values; StructListBuilder keeps its original growth,
copy and append algorithm with owned arrays replacing pool rent/return. Its scalar
reverse uses the source SpanHelpers.ReverseInner swap order with integer offsets.
These storage adaptations do not admit public Memory, ArrayPool or allocation
performance contracts.

The original GetOrCreate condition and weak-cache update execute as C#. Three
private typed bindings provide native weak storage; no public WeakReference type
is counted. The cache is lazily created per regex under the declared single-thread
research profile. Forced collection, Interlocked publication and concurrent cache
lifetime are outside the evidence. A private parse-error boundary preserves the
public RegexParseException type/Error/Offset. A typed MatchEvaluator adapter wraps
each private Match in its stable public carrier before calling the original
compiled delegate. The original callback loops retain unique Match objects,
evaluation order, null/empty output, reentry and exception propagation through the
shared EH mechanism.

The original evaluator helpers also reach real text dependencies. String casing
uses a scalar adaptation of
[`TextInfo.ChangeCaseCommon`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Globalization/TextInfo.cs)
and [`GlobalizationNative_ChangeCaseInvariant`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/native/libs/System.Globalization.Native/pal_casing.c).
It preserves the ASCII unchanged-string identity path, UTF-16 surrogate handling,
simple codepoint mapping and the invariant U+0130/U+0131 exceptions. Unicode 16
provides 1,477 uppercase and 1,460 lowercase mapping pairs; every codepoint's two
simple mappings was independently checked against ICU 76. The public ToUpper and
ToLower entries use the declared invariant current-culture profile, while the
invariant overloads retain their explicit profile. Other culture providers remain
outside this binding. JavaScript full/contextual case conversion is not used.

Format(String,Object) compiles the original String.FormatHelper and
[`ValueStringBuilder.AppendFormatHelper`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Text/ValueStringBuilder.AppendFormat.cs)
grammar, brace escaping, alignment and segment output. Its admitted argument is
String or null and its provider is null; other object formatting is explicitly
unavailable in this binding. A private scalar brace search and owned buffer
replace vectorized search and pooled storage. Custom formatters, IFormattable/
ISpanFormattable callbacks, numeric/date formatting and other Format overloads
remain separate closures.

All 15 newly added keys have direct method references and positive calls in both
passing variants. Twelve join new selected declaration rows: seven in B20 and
five in B06. The three weak-storage keys remain private dependencies. The manifest
also retains E10's 60 registrations; its total of 75 is not a claim that every
inherited entry was exercised again or that the whole Regex/String type is closed.

## List public bulk, predicate and storage state

E14 compiles 35 original members from
[`List.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Collections/Generic/List.cs),
including fields, properties, all three constructor bodies and private growth
dependencies. Thirty-one exact public List method/accessor keys reach those
generated bodies. A private adapter retains the public List object as its owner;
six typed primitives read or write that owner's actual storage, size and version.
Each original field access therefore observes current state. A callback that
mutates the same List does not run against a shadow state copied back later.
The adapter also preserves a backing array already captured by ICollection.CopyTo.

The constructor bodies become Initialize overloads on the private adapter, invoked by the exact
public factories. InsertRange's `this == c` test becomes `Owner == c`, preserving
public self-insertion identity. ThrowHelper calls retain exception types and
ParamName while localized messages are outside the profile. Metadata-only
attributes are removed. The remaining validation, allocation, copy, callback,
using/disposal, capacity and version-commit order stays in original C# source.

Array recognition comes from the shared nominal assignability implementation.
That relation has its own array-shape/target tests; it does not provide interface
operations. E14 separately executes the exact ICollection<T>.Count and CopyTo
slots for Int32 SZ-array sources. Their typed leaves follow
[`SZArrayHelper`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/System.Private.CoreLib/src/System/Array.CoreCLR.cs):
array length and the existing Array.Copy operation. List and compiled custom
collection receivers follow their actual virtual slots. Array.Clear is limited
to typed, zero-based SZ arrays and writes managed defaults. The closed-type
IsReferenceOrContainsReferences leaf recursively inspects instance fields;
String and structs containing references clear their tails, while Int32 and
structs without references retain unused values as the original source does.
The Array.MaxLength leaf uses the pinned `0x7fffffc7` constant. Huge allocation
success, multidimensional/lower-bound Clear and all array-interface methods are
not established by these leaves.

Reentry can expose a List state whose logical Count exceeds its current backing
array length. The original indexer first checks Count, then performs the real
array access; both boundaries matter. Likewise, FindLast reads the matching
array slot again after its predicate returns. If that predicate removes an
Int32 element, the original RemoveAt leaves a stale numeric tail slot that this
second read may observe. Replacing these bodies with logical-length-only indexing
or unconditional tail clearing changed actual results and was corrected.
The original RemoveAll loop preserves partial compaction on callback failure;
Find/FindAll can observe callback growth, while ForEach checks the original
version before each callback and on completion.

The test dependency Enumerable.ToList retains the original null check and
List(IEnumerable<T>) construction from
[`ToCollection.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Linq/src/System/Linq/ToCollection.cs).
An exact private guard admits List/null only, making the omitted specialized
Iterator branch unreachable. Two actual array/noncollection controls are rejected
with KJS.UnsupportedMember; this is not general ToList acceptance. The existing
Where/enumerator/Array.Copy dependencies retain their own implementations and
recorded provenance.

All 45 private-manifest keys have direct static references and positive invocation
counts in both variants. Thirty-four selected keys join 32 declaration rows:
31 List keys share 29 rows, with two Array rows and the scoped Enumerable.ToList
row. Capacity and Item each combine two accessors. Five public dependencies
outside the selected types and six private storage bridges remain separate.
There are 31 new rows after the earlier AddRange overlap. The adapter adds a
private owner wrapper and typed call boundaries; this evidence does not claim
native allocation cost or complete List, Queue, Stack, linked, hash, tree,
persistent or concurrent collection coverage.

## TimeSpan arithmetic and original dependency bodies

E15 compiles 112 selected original members from
[`TimeSpan.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/TimeSpan.cs).
The selection includes the readonly tick field, original constants and three
static values, five constructor bodies, component and total properties, integer
and floating factories, comparison/equality/hash, arithmetic and operators.
Sixty-six public method/accessor bindings call the renamed generated bodies.
The public carrier stores the exact Int64 tick value, while typed adapters copy
between public and private values. The original private type initializer supplies
Zero, MinValue and MaxValue through the exact type policy; each public read reaches
that initialized field value.

The multi-component integer factories keep their widened intermediate arithmetic.
Eight original private Int128 members implement the two-word value, signed/unsigned
word comparisons, carry addition and conversions. Three original scalar Math.BigMul
bodies supply signed 64-by-64 products through their unsigned 32-bit partial
products and sign correction. Opposite-sign components can cancel before the
final range check without overflowing an Int64 intermediate. These dependencies
do not admit the general public Int128 API or hardware intrinsic paths.

Floating factories retain the original multiply-to-ticks, NaN and range handling,
including the rounded Double representation of the maximum tick limit. Multiply
and Divide retain their source rounding and named factor/divisor exception rules;
TimeSpan ratios return Double and can produce infinities or NaN. Four original
Math bodies close Round(Double), Abs(Double), Abs(Int64) and the scalar CopySign
dependency, with the original Double sign-mask constant. Round preserves its AMD
AOCL BSD-3-Clause attribution in addition to the Runtime source notices.
Two original Int64 methods close comparison and hash behavior. These dependencies
execute as generated C# source bodies.

ThrowHelper calls are adapted to managed exceptions with the original categories
and relevant ParamName. Localized exception wording is outside the observation
profile. The authored fixtures return tick values, exact floating bit patterns,
comparison/equality/hash results and encoded exception category/ParamName; the
original tests keep their original assertions. A full raw-record comparison means
all fields in those fixture results agree, not that unobserved original exception
messages agree.

The source audit records six pinned upstream files and 314 selected UTF-16 spans.
The included algorithm/dependency total is 130 original members: 112 TimeSpan and
18 numeric dependency members. Test inclusion is recorded separately: 76 original
test/helper bodies, six original test constants and 15 original native-only yield
data methods. The data transports Int64 and Double bit patterns through paired
Int32 inputs and preserves the original boxed TimeSpan/null/string data kinds.
Original bodies that only construct expression trees remain construction evidence;
their presence does not imply execution of the represented lambda.

### Exact TimeSpan signature, body and fixture map

Every code entry in the first column has declaring prefix `System.TimeSpan::`.
Parameter aliases are exact C# aliases: `int` = `System.Int32`, `long` =
`System.Int64`, `double` = `System.Double`, `object` = `System.Object`, and
`TimeSpan` = `System.TimeSpan`. Getters and operators retain their actual method
names; optional parameters do not introduce additional signatures. The table
partitions all 66 manifest keys exactly once. The same-named original bodies run
in `ResearchTime.TimeSpan`; original numeric leaves are renamed to
`IntegerPrimitives`, `NumericMath` and `WideMath` as described above.

The dependency bodies come from the pinned
[`Int64.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Int64.cs),
[`Int128.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Int128.cs)
and [`Math.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Math.cs).
Original test names refer to the included bodies in
[`TimeSpanTests.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Runtime/tests/System.Runtime.Tests/System/TimeSpanTests.cs).
Other fixture names are actual `TimeSpanCases` entry methods. Parenthesized fixture
counts are complete request groups and may recur across rows; they must not be
summed into a larger request or per-signature count. The 226 original integer
requests include both single-unit and multi-component factory tests.

| Exact public keys (count) | Private original body and algorithm steps | Key dependencies | Actual fixture groups |
|---|---|---|---|
| `.ctor(long)`; `FromTicks(long)` (2) | Same constructor and FromTicks wrapper. Store the complete signed Int64 tick value; FromTicks calls that constructor without scaling or rounding. | Readonly _ticks, typed value/receiver copies | Parts (22), FromInteger (62, shared with integer factories); original Ctor_Long and FromTicks |
| `.ctor(int,int,int)` (1) | Constructor → TimeToTicks(int,int,int). Form total seconds in Int64, check the source min/max-second limits, then multiply to ticks. | SecondsPerHour/Minute and MinSeconds/MaxSeconds; ArgumentOutOfRangeException | Constructors (44, shared across four component constructors); original Ctor_Int_Int_Int and its Invalid fact |
| `.ctor(int,int,int,int)`; `.ctor(int,int,int,int,int)`; `.ctor(int,int,int,int,int,int)` (3) | Four- and five-component constructors forward to the six-component constructor. Use the original Int64 scaled component sum in microseconds, check its range, and multiply by ten. This is the original constructor arithmetic, separate from the widened integer factories below. | MicrosecondsPer* constants, MinMicroseconds/MaxMicroseconds; ArgumentOutOfRangeException | Constructors (44, shared); original five-/six-component constructor facts and Invalid facts |
| `get_Ticks()`; `get_Days()`; `get_Hours()`; `get_Minutes()`; `get_Seconds()`; `get_Milliseconds()`; `get_Microseconds()`; `get_Nanoseconds()` (8) | The eight original property getters. Read ticks or divide/remainder in signed Int64 before the Int32 conversion; Nanoseconds scales the remaining tick fraction by 100. Negative components retain truncation toward zero. | Original unit constants; signed division/remainder and narrowing | Parts (22), Fields (1); original constructor and static-field assertions |
| `get_TotalDays()`; `get_TotalHours()`; `get_TotalMinutes()`; `get_TotalSeconds()`; `get_TotalMicroseconds()`; `get_TotalNanoseconds()` (6) | The six original total-property getters. Convert ticks to Double, then divide by the unit scale, or multiply by 100 for nanoseconds. Preserve the source operation order and exact observed result bits. | Int64→Double conversion and IEEE arithmetic | Totals (22); original TotalSeconds_ExactRepresentation |
| `get_TotalMilliseconds()` (1) | Original TotalMilliseconds getter. Divide converted ticks by TicksPerMillisecond, then clamp to the original integer MinMilliseconds/MaxMilliseconds limits. | Double comparisons and original millisecond bounds | Totals (22); original TotalMilliseconds_Invalid |
| `FromDays(int)`; `FromHours(int)`; `FromMinutes(long)`; `FromSeconds(long)`; `FromMilliseconds(long)`; `FromMicroseconds(long)` (6) | Same public wrappers → FromUnits(long,long,long,long) → FromTicks. Reject the unit argument outside the unit-specific bounds before multiplying it by ticksPerUnit. | Original unit/bound constants and signed Int64 comparison; ArgumentOutOfRangeException | FromInteger (62, shared); original *_Int_Single_ShouldCreate/ShouldOverflow and integer precision/range tests |
| `FromDays(int,int,long,long,long,long)`; `FromHours(int,long,long,long,long)`; `FromMinutes(long,long,long,long)`; `FromSeconds(long,long,long)`; `FromMilliseconds(long,long)` (5) | Same public bodies → FromMicroseconds(Int128) → FromTicks. Accumulate exact signed scaled products as Int128; compare the completed microsecond sum with the TimeSpan bounds, then narrow and scale. Opposite-sign terms may cancel before the final check. | Three scalar WideMath.BigMul bodies; private Int128 constructor, long conversions, carry addition and signed-upper/unsigned-lower ordering | Original 226 integer requests across 27 selected methods, including cancellation, intermediate overflow, min/max approximation and precision; the relevant constructors/factories are kept distinct |
| `FromDays(double)`; `FromHours(double)`; `FromMinutes(double)`; `FromSeconds(double)`; `FromMilliseconds(double)`; `FromMicroseconds(double)` (6) | Same public wrappers → Interval(double,double) → IntervalFromDoubleTicks(double). Reject a NaN input, multiply to ticks, reject an out-of-range or NaN result, preserve the rounded-Double MaxTicks equality branch, then truncate to Int64. | Double.IsNaN, IEEE multiply/comparison/conversion, original MaxValue; ArgumentException/OverflowException | FromFloat (162); original FromMinMaxValue_DoesNotThrow, FromDays/Hours/Minutes/Seconds/FromMilliseconds_Netcore theories and Invalid facts |
| `Add(TimeSpan)`; `op_Addition(TimeSpan,TimeSpan)`; `Subtract(TimeSpan)`; `op_Subtraction(TimeSpan,TimeSpan)` (4) | Add/Subtract wrappers → respective original binary operators. Compute the wrapped Int64 sum/difference, compare operand/result sign bits, and throw on the original same-sign addition or opposite-sign subtraction overflow condition. | Int64 wrap and arithmetic right shift; constructor and OverflowException | Binary (196); original Add/Subtract theories and Invalid facts |
| `Negate()`; `op_UnaryNegation(TimeSpan)` (2) | Negate wrapper → original unary-negation operator. Reject MinTicks before negating and constructing the result. | Exact Int64 minimum; OverflowException | Unary (88, shared); original Negate and Negate_Invalid |
| `Duration()` (1) | Original Duration body. Reject MinTicks; keep nonnegative ticks and negate negative ticks. | Signed tick comparison and constructor; OverflowException | Unary (88, shared); original Duration and Duration_Invalid |
| `op_UnaryPlus(TimeSpan)` (1) | Original unary-plus body. Return the value unchanged under the managed value-copy rule. | TimeSpan value policy | Unary (88, shared) |
| `Compare(TimeSpan,TimeSpan)`; `CompareTo(TimeSpan)`; `CompareTo(object)` (3) | Compare/typed CompareTo → original Int64.CompareTo; object CompareTo retains its own guards. Compare with two signed relational tests, not subtraction; object null returns 1, a boxed TimeSpan follows typed comparison, and a different type throws ArgumentException. | IntegerPrimitives.Compare; exact boxing/type tests; IComparable virtual-slot mapping | Compare (49), ObjectCompare (20); original CompareTo_ObjectNotTimeSpan_ThrowsArgumentException |
| `Equals(object)`; `Equals(TimeSpan)`; `Equals(TimeSpan,TimeSpan)`; `op_Equality(TimeSpan,TimeSpan)`; `op_Inequality(TimeSpan,TimeSpan)` (5) | Original object/typed/static Equals wrappers → original tick equality; inequality compares ticks directly. Object equality requires an actual boxed TimeSpan; null and other boxed/reference types return false. Typed equality compares all 64 tick bits. | Exact value boxing/type checks; Object.Equals virtual-slot mapping for Equals(object) | Compare (49), ObjectCompare (20); original EqualsTest, including non-TimeSpan/null values |
| `op_LessThan(TimeSpan,TimeSpan)`; `op_LessThanOrEqual(TimeSpan,TimeSpan)`; `op_GreaterThan(TimeSpan,TimeSpan)`; `op_GreaterThanOrEqual(TimeSpan,TimeSpan)` (4) | Four original operator bodies. Apply the declared signed Int64 relation directly to tick values. | CLI signed comparison at the typed compiler boundary | Compare (49), including extreme negative/positive pairs |
| `GetHashCode()` (1) | Original TimeSpan.GetHashCode → original Int64.GetHashCode. XOR the low Int32 with the arithmetic-shifted high Int32 of the tick value. | IntegerPrimitives.Hash; unchecked narrowing and Object.GetHashCode slot | Parts (22); original EqualsTest equality/hash assertions; independently counted virtual-slot calls |
| `Multiply(double)`; `op_Multiply(TimeSpan,double)`; `op_Multiply(double,TimeSpan)` (3) | Named/reversed wrappers → original TimeSpan×Double operator → IntervalFromDoubleTicks. Reject NaN factor with ParamName=factor; multiply ticks, apply original round-to-even Math.Round, then enforce the common tick-range rule. | NumericMath.Round, Abs(Double), CopySign and Double sign mask; IEEE bit helpers; ArgumentException(String,String) | Scale (585, shared with division), Round (33); original Multiplication/NamedMultiplication, OverflowingMultiplication/NaNMultiplication and named facts |
| `Divide(double)`; `op_Division(TimeSpan,double)` (2) | Named wrapper → original TimeSpan/Double operator → IntervalFromDoubleTicks. Reject NaN divisor with ParamName=divisor; divide ticks, round to nearest even, then reject nonrepresentable results. Zero divisors follow the resulting infinity/NaN range failure. | Same original rounding dependency and IEEE division; ArgumentException(String,String), OverflowException | Scale (585, shared); original DivideByZero/NaNDivision and named equivalents |
| `Divide(TimeSpan)`; `op_Division(TimeSpan,TimeSpan)` (2) | Named wrapper → original TimeSpan/TimeSpan operator. Convert the denominator ticks to Double and perform floating division; the result is Double, including zero-denominator infinity/NaN. | Int64→Double conversion, IEEE divide and exact Double bit observation | Ratio (49) |

The three static field entries are separate from these 66 method keys:
`System.TimeSpan::Zero`, `System.TimeSpan::MinValue` and
`System.TimeSpan::MaxValue` read the original private type initializer's values
through the exact field policy. `Fields` and the original `Zero`, `MinValue`,
`MaxValue` and boundary tests exercise those routes. `Math.Abs(Int64)` also runs
its original overflow-checking body in the 22 `AbsLong` requests and original
assertion dependencies; it is a separate numeric row, not a TimeSpan method.

All 71 private-manifest keys have positive calls in both variants: 66 TimeSpan,
two Int64, two Math and one argument-exception constructor. Sixty-nine direct
MethodRef keys join 69 rows; TimeSpan.Equals(Object) and GetHashCode have their
separate exact virtual-slot evidence. The three static fields retain separate
field-reference and invocation evidence. The inherited interpolation helper
executes the original tests' diagnostic message construction and receives no new
TimeSpan or numeric-formatting row credit. No whole-type or whole-family closure
is inferred from these results.

The independently reviewed private compiler run and the later shared-composition
run use the same nine source files, two binding manifests and 1,729 requests.
Both execute the closure above with identical fixture records and admitted
binding/field call counts. Their separate publication identities are recorded in
[E15 validation](bcl-validation-round3.md#bcl-r3-e15-original-timespan-arithmetic-and-numeric-dependencies);
the shared replay does not add members or replace the preserved original failures.

Exact original TimeSpan parsing, formatting, provider/span/UTF-8 APIs and remaining
interface members stay open, as do DateTime, DateOnly, TimeOnly, DateTimeOffset,
calendar and timezone behavior.

## 16. Original Dictionary bodies and exact public facades

[BCL-R3-E16](bcl-validation-round3.md#bcl-r3-e16-original-dictionary-bodies-and-dependency-closure)
executes the actual selected Runtime Dictionary bodies through the public managed
facade on an independently reviewed **private** compiler/provider composition.
Its 434 native/ordinary/optimized requests pass with full fixture-record equality;
this is not a shared-provider rerun or acceptance of every Dictionary member.

Source authority is Runtime
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce` (MIT):
[`Dictionary.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Collections/Generic/Dictionary.cs),
[`HashHelpers.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Collections/HashHelpers.cs),
[`NonRandomizedStringEqualityComparer.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Collections/Generic/NonRandomizedStringEqualityComparer.cs),
the original randomized comparer/String/Marvin/ordinal and pair/empty-enumerator
dependencies, and the original
[`Contains.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Linq/src/System/Linq/Contains.cs).
The source audit verifies 32 complete pinned files and 322 UTF-16 spans. Repeating
the existing extraction/transformation scripts in isolated destinations reproduces
all fourteen original algorithm/fixture source files and the official-test source,
requests and expectations exactly. The **206 selected algorithm member records**
include fields and whole nested declarations; this number is neither executed
method breadth nor the separate 206-type normative BCL inventory.

The public facade constructs renamed original Dictionary objects, maps exact
generic/interface slots and retains a per-runtime wrapper identity for reference
objects. Enumerator and KeyValuePair wrappers use typed copy/default policies.
Public Count/CopyTo calls on arrays and Lists remain real interface calls; successful
array casts alone do not establish those methods. String raw storage becomes owned
NUL-terminated UTF-16 arrays; original hashing/mixing and casing fallback order stay
in compiled C#. Owned char arrays replace stack/ArrayPool scratch. The scalar modulo
branch is selected explicitly, with little-endian storage and a 64-bit native-integer
profile. Entropy and versioned ordinal casing remain explicit dependencies.

### Exact public-key to algorithm mapping

All **60 keys** below have an original public MethodRef in decoded IL and positive
binding calls in both variants; they join **59 selected rows**. `!0`/`!1` denote
declaring-type parameters and `!!0` a method parameter. The complete signatures
remain visible even when several share an algorithm. Existing helper dependencies
are distinguished from the newly compiled Dictionary/Contains bodies.

| Exact directly joined keys | Original body / algorithm | Key dependencies | Actual fixture groups |
|---|---|---|---|
| ``System.Collections.Generic.Dictionary`2::.ctor()``; ``System.Collections.Generic.Dictionary`2::.ctor(System.Int32)``; ``System.Collections.Generic.Dictionary`2::.ctor(System.Collections.Generic.IEqualityComparer`1<!0>)``; ``System.Collections.Generic.Dictionary`2::.ctor(System.Int32,System.Collections.Generic.IEqualityComparer`1<!0>)``; ``System.Collections.Generic.Dictionary`2::.ctor(System.Collections.Generic.IDictionary`2<!0,!1>)``; ``System.Collections.Generic.Dictionary`2::.ctor(System.Collections.Generic.IDictionary`2<!0,!1>,System.Collections.Generic.IEqualityComparer`1<!0>)``; ``System.Collections.Generic.Dictionary`2::.ctor(System.Collections.Generic.IEnumerable`1<System.Collections.Generic.KeyValuePair`2<!0,!1>>,System.Collections.Generic.IEqualityComparer`1<!0>)`` (7) | Seven original constructor bodies → Initialize/AddRange. Keep null and negative-count/capacity validation, prime allocation, comparer selection, exact-Dictionary/array/List/enumerable copy branches and duplicate handling. | HashHelpers; exact comparer identity; ICollection Count/CopyTo; E14 List storage and CollectionsMarshal.AsSpan; typed KVP copies. | Basic/Copy/Strings; original constructor, copy-exception and duplicate-source tests. |
| ``System.Collections.Generic.Dictionary`2::Add(!0,!1)``; ``System.Collections.Generic.Dictionary`2::set_Item(!0,!1)``; ``System.Collections.Generic.Dictionary`2::TryAdd(!0,!1)`` (3) | Original TryInsert with None/ThrowOnExisting/OverwriteExisting. Hash and equality precede source-defined duplicate/free-list/growth behavior; ordinary resize rebuilds chains from stored hashes. | Declared key GetHashCode/EqualityComparer; copied key/value state; source callback EH; ThrowHelper formatting callbacks. | Basic; enumeration mutations; original TryAdd and insertion-order tests; FormattingCallback. |
| ``System.Collections.Generic.Dictionary`2::ContainsKey(!0)``; ``System.Collections.Generic.Dictionary`2::TryGetValue(!0,!1&)``; ``System.Collections.Generic.Dictionary`2::get_Item(!0)`` (3) | Original FindValue, unsigned bucket selection, matching-hash equality and bounded chain traversal. Keep the null-ref sentinel distinct from a value containing default(TValue); TryGetValue writes its real out location. | Typed byrefs/default/copy; equality/hash strategy; missing-key ThrowHelper. | Basic/Strings; original Cyrillic OrdinalIgnoreCase test and lookup/removal assertions. |
| ``System.Collections.Generic.Dictionary`2::Remove(!0)``; ``System.Collections.Generic.Dictionary`2::Remove(!0,!1&)`` (2) | Original bucket unlink and free-list encoding -3-oldFreeHead. Capture out value before clearing reference-containing storage; preserve removal version behavior. | IsReferenceOrContainsReferences; managed out locations; default/copy and comparer callbacks. | Basic/Enumeration; original remove-first/current/last and absent/default-key tests. |
| ``System.Collections.Generic.Dictionary`2::ContainsValue(!1)`` (1) | Original live-entry scan, null branch and value/reference comparer paths; free entries are skipped. | Closed TValue equality and null/default semantics. | Original NotPresent/DefaultValuePresent/DefaultValueNotPresent tests. |
| ``System.Collections.Generic.Dictionary`2::get_Count()``; ``System.Collections.Generic.Dictionary`2::get_Comparer()``; ``System.Collections.Generic.Dictionary`2::get_Capacity()`` (3) | Original used-minus-free count, entry capacity and public underlying-comparer projection. | Owned original fields and IInternalStringEqualityComparer projection. | Basic/Strings; constructor/capacity and comparer identity assertions. |
| ``System.Collections.Generic.Dictionary`2::EnsureCapacity(System.Int32)``; ``System.Collections.Generic.Dictionary`2::TrimExcess(System.Int32)``; ``System.Collections.Generic.Dictionary`2::TrimExcess()`` (3) | Original EnsureCapacity/Resize and TrimExcess/CopyEntries. Retain no-op decisions, negative/smaller-than-count validation, prime sizing, live-entry compaction and actual-change version increments. | HashHelpers primes; typed Array.Copy/Clear; copied Entry arrays. | Enumeration; original ensure/trim/prime/collision-chain tests, including counts 1/85/89. |
| ``System.Collections.Generic.Dictionary`2::Clear()`` (1) | Original count/free-list reset and clearing of occupied storage/buckets, preserving the current Runtime version rule. | Exact Array.Clear overloads and typed default values. | Enumeration; original clear-then-trim assertions. |
| ``System.Collections.Generic.Dictionary`2+Enumerator::MoveNext()``; ``System.Collections.Generic.Dictionary`2+Enumerator::get_Current()``; ``System.Collections.Generic.Dictionary`2::GetEnumerator()``; ``System.Collections.Generic.Dictionary`2::get_Keys()``; ``System.Collections.Generic.Dictionary`2::get_Values()`` (5) | Original cached live KeyCollection/ValueCollection and copied Enumerator. MoveNext checks version, scans live entries, copies Current, and preserves terminal/default state. | Exact public/private wrapper identity and value policies; version/entry fields; KVP. | Enumeration/Views; original insertion order, TryAdd, removal and invalidation tests. |
| ``System.Collections.Generic.Dictionary`2+KeyCollection::GetEnumerator()``; ``System.Collections.Generic.Dictionary`2+KeyCollection::CopyTo(!0[],System.Int32)``; ``System.Collections.Generic.Dictionary`2+KeyCollection::get_Count()``; ``System.Collections.Generic.Dictionary`2+KeyCollection::.ctor(System.Collections.Generic.Dictionary`2<!0,!1>)``; ``System.Collections.Generic.Dictionary`2+ValueCollection::GetEnumerator()``; ``System.Collections.Generic.Dictionary`2+ValueCollection::CopyTo(!1[],System.Int32)``; ``System.Collections.Generic.Dictionary`2+ValueCollection::get_Count()``; ``System.Collections.Generic.Dictionary`2+ValueCollection::.ctor(System.Collections.Generic.Dictionary`2<!0,!1>)`` (8) | Original constructor null guard, live Count, generic CopyTo validation/scan and view GetEnumerator bodies. | Owner Dictionary identity; typed target arrays; original nested enumerators and exception ParamName. | Views; original null-owner, view enumeration and exactly-sized copy tests. |
| ``System.Collections.Generic.KeyValuePair`2::get_Key()``; ``System.Collections.Generic.KeyValuePair`2::get_Value()``; ``System.Collections.Generic.KeyValuePair`2::.ctor(!0,!1)`` (3) | Original two readonly fields, constructor and Key/Value getters in the private Pair representation. | Closed generic field copy/default semantics; boxing at nongeneric enumeration boundaries. | Basic/Copy/Views and original collection/boxed-pair assertions. |
| ``System.Collections.Generic.List`1::.ctor()``; ``System.Collections.Generic.List`1::Add(!0)``; ``System.Collections.Generic.EqualityComparer`1::get_Default()``; ``System.Collections.Generic.EqualityComparer`1::Equals(!0,!0)``; ``System.Collections.Generic.EqualityComparer`1::GetHashCode(!0)`` (5) | Reuse existing exact default-comparer dispatch and E14 List construction/Add/storage. These dependencies are invoked in this publication; E16 does not reattribute their prior helper bodies as original Dictionary source. | Source IEquatable/virtual callbacks, primitive hash v1, generic context and List ICollection policy. | All Dictionary families, explicit List copy path and original generic assertions. |
| ``System.StringComparer::.ctor()``; ``System.StringComparer::get_Ordinal()``; ``System.StringComparer::get_OrdinalIgnoreCase()`` (3) | Exact Ordinal/OrdinalIgnoreCase factories return the renamed original StringComparer subclasses. The empty protected base constructor keeps the already allocated receiver. | Original comparer Equals/Compare bodies; versioned ordinal casing; nonrandomized String hash source. | Strings; comparer/duplicate-source tests and original 33-letter Cyrillic test. |
| ``System.Array::Copy(System.Array,System.Array,System.Int32)``; ``System.Array::Clear(System.Array)``; ``System.Array::Clear(System.Array,System.Int32,System.Int32)`` (3) | Typed Copy and Clear dependencies retain managed bounds/covariance/default behavior and source Dictionary ordering. | Existing Array helpers; primitive live byte view and typed reference-containing arrays. | Resize/trim/clear/copy branches and original array-copy tests. |
| ``System.Linq.Enumerable::ToArray``1(System.Collections.Generic.IEnumerable`1<!!0>)``; ``System.Linq.Enumerable::Contains``1(System.Collections.Generic.IEnumerable`1<!!0>,!!0)`` (2) | Contains uses original two-parameter Contains/ContainsIterate and Iterator.Contains bodies. ICollection.Contains remains observable; other sequences use default equality and finally-disposed enumerators. ToArray retains its existing exact dependency. | Compiled source generic calls; source ICollection override; SZArrayHelper adapter → compiled original EqualityComparer.IndexOf scalar loop. | Original NotPresent/collision-chain tests; 20 Contains and four reference/null sequence requests. |
| ``System.String::Equals(System.String,System.String,System.StringComparison)``; ``System.Char::ToString()`` (2) | Reuse E01 ordinal equality. Char.ToString follows Char → String.CreateFromChar: one UTF-16 unit, including NUL/surrogates. Exact Object.ToString virtual policy routes boxed and constrained Char calls to that same leaf. | ManagedString creation; exact type-policy override; original Char explicit IFormattable ignores format/provider. | Strings/Cyrillic; 102 Char requests over six direct/boxed/generic/constrained/interface routes. |
| ``System.Environment::get_Is64BitProcess()``; ``System.Int32::Parse(System.String)``; ``System.IntPtr::get_Size()`` (3) | Reuse the invariant Integer-grammar Parse leaf. IntPtr.Size follows sizeof(nint); Is64BitProcess follows Size==8 under the admitted 64-bit runtime profile. | E01 parser, primitive layout and explicit target profile; no host-OS-architecture inference. | Original insertion-order/collision-chain tests; 22 parse and one process-width request. |
| ``System.ArgumentException::get_ParamName()``; ``System.ArgumentException::.ctor(System.String,System.String)``; ``System.Runtime.InteropServices.MemoryMarshal::GetArrayDataReference``1(!!0[])`` (3) | Array data reference exposes the original first-element location. Exception constructor/ParamName dependencies preserve managed type/name and key/value formatting callbacks; localized resource text is excluded. | Managed locations; argument helper; exact IFormattable bridge with source virtual implementations resolved first. | List span copy, original exception assertions and FormattingCallback throw/nonthrow requests. |

The separate slot-only ledger records 26 additional selected concrete targets:
List.Count; Dictionary generic/nongeneric enumeration and CopyTo, SyncRoot and
nongeneric IDictionary get/set/Add/Contains/Remove; Enumerator Dispose and its
nongeneric Current/Entry/Key/Value; and view mutation refusal, Contains, nongeneric
enumeration/copy/SyncRoot paths. They are actual calls, but do not acquire a direct
MethodRef row marker through their interface caller. Seventeen other public closure
keys are outside the selected type inventory, including the nested key/value view
enumerators, IEqualityComparer/ICollection slots, IFormattable and exact exception
constructors. Four positively invoked private storage/entropy/casing keys are kept
outside the public-member count.

The primitive GetHashCode and live typed-byte-view fixes are independently reviewed
private deltas; the compiler semantic changes are only their audited composition.
The original fixed-seed/nonrandomized String/Marvin 124-request lane remains separate
evidence at its memory-v2 revision. The byref ReadUnaligned adapter is registered in
this original 434-request candidate but receives no invocation/row credit there.
Selected randomized-rehash source and an entropy call alone did not prove the
Dictionary transition. The separate natural-threshold continuation below records
actual generated branch calls and its accepted independent review.

For numeric IFormattable calls, the added bridge admits boxed Int32 only with null
or empty format and null provider under the invariant-current-culture profile.
Its decimal digits follow Number.UInt32ToDecChars quotient/remainder pair emission;
a fixed scratch buffer replaces the allocation and small-number cache, whose
identity is not claimed. Other numeric formats/providers are not silently ignored.
Source-defined formatting callbacks dispatch before the fallback bridge and retain
their side effects and thrown exception. Char's original explicit interface method
ignores format/provider, which is tested with a provider that would throw if queried.

The corpus covers Int32/String Dictionary use and the separate custom-key formatting
callback cases. String-comparer randomization gains the separately identified
independently accepted 24-control continuation below.
Alternate-key/serialization and Dictionary CollectionsMarshal ref-return entries
remain open. Default ValueType
hash, Char/Half comparer-versus-key-hash agreement, remaining closed types, complete
general numeric/culture formatting and unselected official cases remain separate
obligations. The five originally excluded official methods retain their unexecuted
status; adding Contains for another selected test does not retroactively execute
the excluded ContainsValue_Present test. No million-entry test is claimed.



### Natural collision-threshold rehash and read-only evidence boundary

The [E16 rehash continuation](bcl-validation-round3.md#e16-continuation-natural-collision-threshold-randomized-rehash)
records 24 successful native/ordinary/optimized controls, repeated by the independent
reviewer with all 32 expected fields independently derived. Thirteen original E16
algorithm/dependency files are unchanged; only
an authored public-call fixture and an exact private state observer are added.
No compiler, provider or algorithm repair is needed for the measured path. The
original 434-request report, its failures and its zero ReadUnaligned call count
remain historical facts; this continuation supplies new branch observations.

The authority is Runtime `deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, MIT:
Dictionary.cs, HashHelpers.cs, NonRandomizedStringEqualityComparer.cs,
RandomizedStringEqualityComparer.cs, String.Comparison.cs, Marvin.cs and
Marvin.OrdinalIgnoreCase.cs under `System.Private.CoreLib/src/System/`.
The original test anchor is
`System.Collections/tests/Generic/Dictionary/HashCollisionScenarios/OutOfBoundsRegression.cs`.
Its official comparer/alternate-lookup/serialization and large-input tests are not
credited as executed by the new authored control.

Implement and retain this precise dependency chain:

1. The source constructor recognizes the supported default/Ordinal/OrdinalIgnoreCase
   String comparer and selects its nonrandomized wrapper, retaining the public
   underlying comparer identity. Unsigned hash reduction chooses a bucket. In
   TryInsert, `collisionCount` counts traversed chain entries even if their full
   32-bit hashes differ. No test hook may lower the threshold or write bucket state.
2. Complete the source insertion, including free-slot reuse or used-count increment,
   typed Entry writes, bucket link and version increment. Only then evaluate the
   original guard: reference key, collisionCount greater than HashCollisionThreshold
   (100), and the current comparer is NonRandomizedStringEqualityComparer. Its true
   branch calls Resize with the existing entries length and forceNewHashCodes=true.
3. Resize allocates/copies the Entry array using `_count`, obtains the original
   randomized comparer through GetRandomizedEqualityComparer/Create and recomputes
   hashes only for entries whose next is >= -1. `_count` is occupied-ever storage,
   not public Count; free entries may remain inside its range. In the holes controls,
   `_count` is 150 with only 100..108 live entries. Hashing a removed/default key or
   rebucketing free entries is an implementation error.
4. After both arrays are successfully allocated, install the bucket state and
   rebuild chains from the live-entry hashes, preserving original entry indices,
   free-list state, public count and public comparer projection. Capacity stays 197
   at the threshold transition. Later ordinary growth and TrimExcess retain their
   own source paths and preserve every live key/value and observed enumeration order.
5. Original randomized Ordinal hashing consumes owned UTF-16 bytes through
   Marvin.ComputeHash32. The ignore-case path consumes chars through
   ComputeHash32OrdinalIgnoreCase and its Unicode slow path. Preserve little-endian
   reads, actual byref/range semantics, source casing order and source loops;
   Unsafe.ReadUnaligned<UInt32> is an explicit existing primitive dependency.
6. Keep entropy as a declared host boundary. The measured Node adapter obtains
   eight bytes with crypto.randomBytes and reads UInt64 little-endian. The original
   constructor splits the seed into p0/p1, and generated Marvin mixes it. A fixed
   seed may test deterministic arithmetic separately but cannot replace the declared
   production entropy dependency or establish its security quality.

The 24 controls use three comparer modes, counts 100/101/102/108 and optional
150-slot public Add/Remove setup. Two independently verified ordered datasets of
108 same-bucket strings each are derived from the actual pinned nonrandomized hash
methods. All 108 full hashes are distinct within each dataset; unsigned reduction
places them in bucket zero at capacity 197. At 101 entries the next insertion
traverses 101 existing chain entries;
therefore the real transition occurs at insertion 102. The full reconstruction and
all 32 expected result fields are normative test details in the validation entry.
They include used/free state, public comparer identity, lookup/enumeration checksums,
growth, trim, remove/reinsert and missing out-value behavior. A flag-only test is
insufficient to establish that the rebuilt dictionary still works.

The diagnostic boundary is deliberately narrow. Native ReadState uses GetField /
GetValue; generated ReadState checks the exact Dictionary<String,Int32> facade and
owned implementation, reads `_comparer`, `_count`, `_freeCount` and writes a new
result array. It never stores into the dictionary, recomputes a requested result or
supplies comparer/lookup/enumeration answers. Its declaration is a private evidence
observation, not general reflection or public BCL implementation.

The compiled-method/binding audit finds only this observer and five pre-existing
storage/entropy/casing adapters: CollectionsStorage.Items/Size, HashStorage.NextSeed
and Ordinal.CompareIgnoreCase/ToUpperOrdinal. All 151 audited private algorithm-family
keys are unshadowed. This count does not mean every method was executed. Actual
per-variant generated calls include 12 RandomizedStringEqualityComparer.Create,
4,232 randomized Ordinal hashes, 2,116 randomized ignore-case hashes and 2,112
Unicode slow-path calls. The existing ReadUnaligned<UInt32> primitive now receives
45,512 calls. Thirteen entropy calls correspond to one static HashStorage seed and
twelve comparer constructions. The original source bodies remain the behavior
provider at each algorithm step.

The Node entropy provider is not a browser entropy port or an entropy-security
measurement. The observed caller never requires independently randomized raw hash
bits to match across processes; it requires the entire recorded dictionary state
and public behavior to match. The 216 nonrandomized hash checks are deterministic
input validation and remain separate from these 24 Dictionary executions.

The same frozen composed core/provider already passes the original E16 434-request
regression. No existing algorithm, helper or key changes here; the new private
observation key is reachable only from the new fixture. Repeating 434 would add no
changed-dependency coverage, so it is not claimed as another run. There are no new
public member or declaration-row credits. The accepted independent review in the
validation entry checks the thirteen source identities, 151 unshadowed algorithm
keys, all 36 module dependencies and 38 unchanged frozen core/host/provider files.
It reruns the sealed native PE and both outputs, not a fresh source compilation;
neither the owner nor this review reruns the prior 434 requests for this increment.
Full official collision, alternate lookup,
serialization, ref-return, large-input and other generic/host profiles remain open.

## 17. Original Queue/Stack bodies and exact enumeration slots

[BCL-R3-E17](bcl-validation-round3.md#bcl-r3-e17-original-queuestack-bodies-and-enumeration-dependencies)
closes the selected original Queue/Stack test dependency path on a private
composition: 412 native/ordinary/optimized records agree, including 256 requests
from 60 original Runtime tests and 78 new interface/validation/callback controls.
The independent rebuild reproduces both generated files and intermediate typed
artifacts. The core compiler/runtime/host remains unchanged. This section specifies
the source algorithms and adapters required to rebuild that result, not a type-wide
acceptance decision. The separately sealed composed-core follow-up below retains
its own freshness identity.

### Source and exact public contribution

All Runtime paths below are relative to `src/libraries/` at
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce` (MIT). The finite direct member join is
79 keys/78 rows; 107 observed public binding keys also include 11 slot-only keys and
17 outside-inventory dependencies. Source definitions, registrations, positive
invocation and direct row evidence remain separate quantities.

| Public operation or dependency | Fixed source and compiled algorithm | Required bridge/representation |
|---|---|---|
| Queue<T>: parameterless, Int32 and IEnumerable<T> constructors; Count/Capacity; Clear, Enqueue, Dequeue/TryDequeue, Peek/TryPeek, Contains, ToArray, EnsureCapacity, both TrimExcess signatures and GetEnumerator | `System.Private.CoreLib/src/System/Collections/Generic/Queue.cs`; original head/tail/size/version ring state, growth/SetCapacity, segmented copies, validation and enumeration bodies | Exact closed public signature invokes the renamed original body; reference wrapper keeps one identity per original instance |
| Stack<T>: the same three constructor shapes; Count/Capacity; Clear, Push, Pop/TryPop, Peek/TryPeek, Contains, ToArray, EnsureCapacity, both TrimExcess signatures and GetEnumerator | `System.Collections/src/System/Collections/Generic/Stack.cs`; original array/size/version state, reverse-order scan/copy, growth and enumerator bodies | Real typed arrays and source version policy; Stack capacity-only changes retain their source-specific enumerator behavior |
| Queue/Stack generic and nongeneric IEnumerable slots; IEnumerator MoveNext/Current/Reset and IDisposable | The same original types and nested Enumerator declarations; `Common/src/System/Collections/Generic/EnumerableHelpers.cs`; `System.Private.CoreLib/src/System/Array.Enumerators.cs` | Actual interface maps and type-policy slots, correct closed T, wrapper/box translation and value-copy policy |
| Array.Resize<T>(ref T[],Int32); ThrowIfNegative<Int32>, ThrowIfLessThan<Int32>, ThrowIfNull; Int32 comparison/negative leaves | `System.Private.CoreLib/src/System/{Array,ArgumentOutOfRangeException,ArgumentNullException,Int32}.cs` | Generated original validation/allocation/control flow; explicit typed raw-move and exact argument resource boundaries |
| Array.IndexOf<T>(T[],T,Int32,Int32); LastIndexOf<T>(T[],T,Int32) and (T[],T,Int32,Int32) | `System.Private.CoreLib/src/System/Array.cs` and `System/Collections/Generic/EqualityComparer.cs` | Scalar semantic adaptation retains exact validation order and EqualityComparer<T>.Default; no bitwise/SIMD shortcut claim |
| List(IEnumerable<T>), selected existing List bulk/capacity dependencies; Remove(T) and IndexOf(T) | `System.Private.CoreLib/src/System/Collections/Generic/List.cs`; reuse E14 original constructor/storage/bulk bodies and add original Remove/IndexOf bodies | Live owner/items/size/version storage; selected ICollection Count/CopyTo and generated enumeration callbacks |
| Enumerable.ToList<T>(IEnumerable<T>) | `System.Linq/src/System/Linq/ToCollection.cs`, null check and source List constructor path | E17 extends the earlier private List/null guard to the four admitted Array/List/Queue/Stack carriers; optimized Iterator specializations remain outside this profile |
| Enumerable.SequenceEqual<T>(IEnumerable<T>,IEnumerable<T>) and comparer overload | `System.Linq/src/System/Linq/SequenceEqual.cs`, collection/span/IList and ordinary enumeration paths | Exact-type span detection, captured underlying array and original count, real comparer callbacks and nested using/finally |
| MemoryExtensions.SequenceEqual<T>(ReadOnlySpan<T>,ReadOnlySpan<T>,IEqualityComparer<T>) | `System.Private.CoreLib/src/System/MemoryExtensions.cs`, scalar comparer loop | Length comparison before element access; preserve exact span storage/range and comparer calls |
| Enumerable.ElementAt<T>(IEnumerable<T>,Int32) | `System.Linq/src/System/Linq/ElementAt.cs`, source null validation, IList indexer and ordinary enumerator branch | Real IList slot or generated enumeration/disposal; omitted internal Iterator specializations are an explicit boundary |

The Array/Span/LINQ scalar dependency files are semantic adaptations and are labeled
accordingly; they are not described as byte-for-byte copies of complete upstream
files. Original Queue/Stack test and algorithm bodies remain separately auditable.
No private Queue/Stack algorithm has a replacement JavaScript binding. The public
bridge's 56 registrations point to source methods; the independent audit checks all
66 compiled private Queue/Stack members for accidental shadowing.

### Original state and copy rules

Queue stores `_array`, `_head`, `_tail`, `_size` and `_version`. Enqueue grows when
full; growth copies the occupied first segment and any wrapped remainder, resets
head to zero, and sets tail according to the new capacity. Dequeue advances head,
clears reference-containing removed storage and decrements size. Count and Capacity
read actual source state. Contains searches only occupied ranges; ToArray and CopyTo
preserve queue order over a wrap. Trim/EnsureCapacity use the source's change/no-op
and version rules; they do not inherit List or Stack's policy by name similarity.

Stack stores `_array`, `_size` and `_version`; push grows and appends, pop removes
the last occupied slot and clears reference-containing storage. Enumeration and
ToArray run from the current top downward. Contains uses the reverse scalar search
dependency with the source's empty/start/count rules. Original tests distinguish
Queue growth invalidation from Stack capacity-only preservation. Replacing both
with one generic carrier version rule would erase that distinction.

Reference wrappers retain original object identity within one runtime. Enumerator
wrappers are managed value types: copy/default operations copy the original fields,
including owner reference, version, cursor and Current, rather than sharing one
mutable JavaScript cursor between value copies. Interface boxing copies the value
once into a box; later calls mutate that box's enumerator state. Generic Current
uses the declared T copy policy; nongeneric Current boxes that typed value. Direct
GetEnumerator, generic-interface GetEnumerator and nongeneric-interface
GetEnumerator retain their distinct return/boxing behavior.

### Exact enumeration calls from BCL helpers

A BCL helper invoking an interface constructs the full known method descriptor
with declaring interface, canonical slot, parameter/return types and closed T,
and calls the existing managed resolver with virtual dispatch enabled. It must not
call a leaf `enumerableMember` implementation directly, because that bypasses
source-defined interface maps and Queue/Stack runtime type policies. This defect
was visible in 16 original-test requests before the repair.

| Interface slot | Descriptor and result requirements |
|---|---|
| `IEnumerable<T>.GetEnumerator()` | Declaring type closed over T, return IEnumerator<T>; resolve source/type-policy implementation before an admitted carrier fallback |
| `IEnumerable.GetEnumerator()` | Nongeneric interface, return IEnumerator; preserve actual runtime enumerator type and whether IDisposable is implemented |
| `IEnumerator.MoveNext()` | Nongeneric slot with Boolean return; call the boxed/source implementation and retain its version check |
| `IEnumerator<T>.Current` | Exact generic accessor, return T with typed value-copy semantics |
| `IEnumerator.Current` | Exact nongeneric accessor, return Object after correct boxing and source-defined state validation |
| `IEnumerator.Reset()` / `IDisposable.Dispose()` | Void-returning slots; preserve Reset support, Dispose side effects and original exceptions |

The fallback admits only known array/List or already declared carrier representations.
A missing closed element descriptor or unsupported receiver is an explicit missing
member/representation error. It must not grow into method-name duck typing for an
arbitrary object. Generated user-source enumerators and the original Queue/Stack
policies are resolved before that fallback.

List's generic-interface empty branch is observable. With Count=0, it returns the
original `SZGenericArrayEnumerator<T>.Empty`, the same per-T static object used by
an empty typed array. It does not return a newly boxed ordinary List.Enumerator.
The resumed candidate now invokes a compiled factory returning that original static
field. Repeated empty-List calls and the array path share identity; mutation of the
List afterward does not attach the empty singleton to the mutated owner. Both
Current accessors retain their invalid-state failure. Direct List.GetEnumerator
still returns the ordinary value enumerator with its own Current behavior.

For a nonempty List, the adapter boxes the existing typed ListEnumerator with its
concrete value-type descriptor and correct T. A generic array uses the compiled
original SZGenericArrayEnumerator body. The separate nongeneric array cursor
retains before/after Current validation and Reset; it is not given an invented
IDisposable interface merely because a local helper has a cleanup function.

### Resize/search and List dependency order

Array.Resize first rejects negative newSize, preserving ParamName and reference
state; null allocates the declared T array; unchanged length preserves the same
actual array; changed length allocates T[newSize], moves min(old,new) elements and
then assigns the ref argument. The raw-move bridge carries actual source storage
U[], the legal access view T[], and actual destination T[] separately. With
String[] accessed as Object[], a changed-size resize must allow Object stores in the
new Object[]; unchanged-size resize retains the String[] store check. For structs,
element fields copy by value while embedded references retain identity. A zero
length move does not dereference an empty array. Signed/unsigned/enum storage
reinterpretations mentioned by the original source remain unvalidated here.

Forward IndexOf validates null array, then unsigned startIndex <= length, then
unsigned count <= length-startIndex. It scans `[startIndex,startIndex+count)` with
EqualityComparer<T>.Default and returns the first equal position or -1. LastIndexOf
validates null first; its empty-array branch admits startIndex -1 or 0 and only
count 0. A nonempty array requires startIndex in range and nonnegative count no
greater than startIndex+1, then scans backward. The three-argument wrapper supplies
zero count for an empty array and startIndex+1 otherwise. These checks retain
startIndex-before-count precedence and avoid a JavaScript slicing normalization.

The original List constructor checks source null, obtains ICollection<T>.Count and
uses its actual CopyTo when available; other sources enumerate through exact slots.
List.Remove delegates to original IndexOf and RemoveAt. IndexOf searches only
`_size`, not unused capacity, and RemoveAt retains source shifting, tail clearing,
size and version order. E14's live-storage bridge is reused so callbacks see the
same owner and array; the adapter cannot build a detached List snapshot and copy
it back after a callback.

### SequenceEqual/ElementAt observable branch decisions

SequenceEqual checks first for null and then second, preserving the parameter
name. For two collections it attempts exact-array/exact-List span extraction
before the remaining count/IList path. Type equality matters: a subclass is not
silently treated as exact List<T>. Capture both backing-array identities and their
current lengths once. The scalar span comparer checks lengths, obtains the default
comparer only when needed, compares in order and short-circuits at the first
inequality. A later List growth may replace its live backing array without changing
the captured span's storage. Reading the owner's current `_items` on every step
would be incorrect.

E17's comparator appends 4 and writes element 1 to 90 during its first comparison
of `[1,2,3]`. At initial capacity 3, growth detaches the captured old storage and
three comparisons still yield true. At capacity 4, the captured storage receives
the write and the second comparison yields false. Both leave Count=4 and live
index 1=90. This proves the storage choice separately from count and final values.

If span extraction is unavailable, unequal collection counts return false; the
IList path captures count and uses actual indexer slots. The general path acquires
left then right enumerators, advances left before right, compares Currents only
after both successful moves, and checks one final right MoveNext after left ends.
Original nested using/finally disposes right then left. If right acquisition throws,
left still disposes; if left acquisition throws, right is never acquired. No helper
may pre-enumerate, omit disposal after false or substitute a native iterator protocol
with different exception behavior.

ElementAt validates source, then uses the IList indexer where applicable. In the
ordinary enumerable branch, a negative index fails without acquiring an enumerator;
other indices enumerate until selected or exhausted and dispose exactly once.
The indexer's own validation remains its own managed exception path. Internal
optimized Iterator<T> branches and the Index-based public overload are outside
this experiment; their remaining source closure must be implemented separately.

### Rebuild and integration obligations

E17's validation section fixes all original method/argument selections, authored
control matrices, precise callback event encoding, assertion canaries and evidence
hashes. Rebuild source and both JS outputs, run the native public caller from the
same PE, compare full records and verify per-call frame emptiness. Verify publication
inputs and output hashes around every execution. The 3,118 original assertion calls
and 3,134 checks are an additional gate beyond the 412 request count.

The separately coordinator-reviewed exact-member audit adds 58 keys/58 rows over E16, with finite
closed-type/branch scope; slot-only/outside-inventory dependencies remain explicit.
The formal row markers retain that separate join review. The later
[composed-core follow-up](bcl-validation-round3.md#frozen-composed-core-follow-up-for-e16e17-and-nan-guards)
freshly imports/emits the same original PEs and passes Queue/Stack 412, Dictionary
434 and the distinct NaN groups 128/152/16 with full records and per-call EH checks.
All 13 copied helper files differ only in import specifiers; 38 frozen core/host/
provider files remain unchanged, and final closures exclude old provider files.
Loading the composed base before exact source-facade overrides retains the admitted
HashSet comparer constructor. This verifies the named contributions; a universal
all-domain provider join remains separate. The omitted original/stress tests,
optimized LINQ Iterator paths, other closed generic types and primitive storage
reinterpretations stay named gaps.

## 18. Original HashSet bodies and typed dependency closure

[BCL-R3-E18](bcl-validation-round3.md#bcl-r3-e18-original-hashset-bodies-and-typed-dependency-closure)
executes 158 authored public-C# requests against the real native PE and both
JavaScript variants. It contributes a bounded original-source HashSet path for
Int32, String, Double and Single, including the specified custom comparers. The
independent reviewer reruns all 158 requests and the separate 38-request observer
batch, re-extracts the fixed source and checks the facade/dependency closure.
No official HashSet test or new public-member row is credited.

### Exact source and signature mapping

The authority is Runtime
[`System.Private.CoreLib/src/System/Collections/Generic/HashSet.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Collections/Generic/HashSet.cs),
MIT, file SHA-256
`9251e15c62a0bff756de0ec18fcf64b53b753b935221e2c1454be85d56adb367`.
Roslyn selection returns 49 normalized records. Excluding the serialization
constructor and unselected alternate-lookup nested declaration leaves 47 records,
including fields, properties and the nested Entry/Enumerator declarations; these
are neither 47 public methods nor 47 tests. All retained member bodies remain
unchanged. The container is renamed to `ResearchHash.HashSet<T>` and declares
ICollection<T>/IReadOnlyCollection<T>; its selected members compile to 42 method
definitions. `TARGET_64BIT` remains undefined, so GetBucketRef uses the original
unsigned scalar modulo branch, as in E16.

The facade registers 32 exact public keys. In the table, `H` means
`System.Collections.Generic.HashSet<T>` and `E` means its nested `Enumerator`;
`T` is the closed type argument, and every overload is a separate key. Each key
maps by the exact public/private declaring-type substitution to the retained
original member, including explicit interface names and byref parameters.

| Exact public contribution | Original generated body and state | Required dependencies |
|---|---|---|
| H constructors `()`, `(IEqualityComparer<T>)`, `(Int32)`, `(Int32,IEqualityComparer<T>)`, `(IEnumerable<T>)`, `(IEnumerable<T>,IEqualityComparer<T>)` (6) | Constructor chaining, comparer selection, Initialize, effective-comparer comparison, ConstructFrom or UnionWith, optional duplicate shrink | Original HashHelpers/comparers; ICollection count/enumeration slots; typed arrays; Array.Clone and E17 List constructor for reached branches |
| H `Count`, `Capacity`, `Comparer` getters (3) | `_count - _freeCount`, entry-array capacity and public effective-comparer exposure | Original comparer wrappers and identity-preserving public carrier |
| H `Add(T)` and explicit `ICollection<T>.Add(T)` (2) | AddIfNotPresent, original stored value on duplicate, exact slot result and version change | Default/custom comparer dispatch, stored hash, GetBucketRef, free-list reuse and Resize |
| H `Contains(T)`, `Remove(T)`, `TryGetValue(T,out T)` (3) | FindItemIndex or removal chain; return the stored element; default out value on a miss | Exact hash/equality callback order, managed out location and reference-containing clear |
| H `Clear()` and `UnionWith(IEnumerable<T>)` (2) | Original clear/reset; null guard, same-effective-comparer empty-set shortcut or source foreach insertion | Exact generic enumeration and original ConstructFrom dependency |
| H `CopyTo(T[])`, `CopyTo(T[],Int32)`, `CopyTo(T[],Int32,Int32)` (3) | Original guard precedence and scan of live entry slots | ThrowIfNegative<Int32>, real typed destination stores and source exception policy |
| H `RemoveWhere(Predicate<T>)` (1) | Original live-slot scan, value copied before callback and removal count only after successful Remove | Generated delegate invocation and real reentrant/throwing predicate |
| H `EnsureCapacity(Int32)`, `TrimExcess()`, `TrimExcess(Int32)` (3) | Prime sizing, original resize/compaction and source-specific version policy | HashHelpers, ThrowIfNegative/ThrowIfLessThan<Int32>, new typed entry/bucket arrays |
| H explicit `ICollection<T>.IsReadOnly` getter (1) | Original constant false | Exact ICollection slot |
| H `GetEnumerator()`, explicit generic and nongeneric `IEnumerable.GetEnumerator()` (3) | Original value enumerator; generic empty path returns per-T SZGenericArrayEnumerator<T>.Empty | Source interface slots, boxing, typed enumerator copy and original empty-enumerator bodies |
| E `MoveNext()`, generic `Current`, `Dispose()`, explicit nongeneric `Current` and `Reset()` (5) | Original captured version, live-slot traversal, current/index checks and reset | Typed value state and exact InvalidOperationException resources |

Thirty of these 32 registered keys have positive public binding observations in
both final outputs. Explicit ICollection<T>.Add and H's nongeneric
IEnumerable.GetEnumerator remain registered but unobserved. An interface call,
registration, selected source record and direct inventory row are distinct facts.
No exact member join was prepared; the earlier 460-key/455-row aggregate stays
unchanged.

The facade preserves one public reference carrier per private collection and
copies the underlying typed Enumerator value when C# copies or boxes it. The public type policy
declares exact ICollection, IReadOnlyCollection, ISet/IReadOnlySet and enumeration
slots; declaration alone is not evidence that each slot was exercised. Constructor arguments
unwrap only exact public HashSet carriers for the private ConstructFrom type test.
Derived HashSet and wider variance profiles are not admitted. No JavaScript Set
or Map implements the collection; none of the 42 private HashSet definitions is
shadowed by a binding.

### Hash state, callback order and version rules

Buckets contain one-based entry indices. Each Entry stores HashCode, Next and
Value. Live chains use zero-based Next with -1 as the terminator; removed entries
encode the free-list link with `StartOfFreeList = -3`. Count subtracts `_freeCount`
from the occupied high-water mark `_count`. AddIfNotPresent obtains a hash through
the original default-value or explicit-comparer branch, traverses the bucket and
returns the existing location without replacing an equal stored element. New
insertion reuses a free slot or grows, reacquires the bucket after Resize, writes
the entry and increments `_version`. FindItemIndex, Remove and TryGetValue retain
that exact hash/equality order and the source chain-corruption guard.

Remove unlinks the entry, clears a reference-containing Value, encodes the free
link and increments `_freeCount`; it does not increment `_version`. Clear resets
buckets, entries and counts without changing that version. EnsureCapacity retains
existing enumeration on both no-op and growth paths. TrimExcess validates against
Count, returns when the new prime cannot reduce capacity, and otherwise increments
version and compacts only live entries, rebuilding buckets and clearing free-count
state. Successful new Add invalidates existing enumerators; duplicate Add does
not. HashSet Enumerator.Dispose is the retained empty body. Generic Current reads
`_current`; nongeneric Current additionally rejects the source-defined unstarted
or ended index. These policies must not be replaced by another collection's rules.

ConstructFrom first returns for an empty source. With equal effective comparers,
it compares `ExpandPrime(source.Count + 1)` with source bucket capacity. The dense
path clones both arrays and copies count/free-list state; the sparse path
initializes for live Count and reinserts entries whose Next is at least -1.
Ordinary enumerable construction reserves from ICollection.Count, performs
UnionWith and trims when capacity/count exceeds `ShrinkThreshold = 3`. The fixture
mutates the original set after construction to verify independent storage.
RemoveWhere saves the current value before invoking its predicate, so a predicate
that removes that item itself is not counted twice; an exception leaves earlier
mutations visible.

### Dependencies repaired without changing HashSet bodies

Nine E16 hash/comparer/Marvin/UTF-16/storage/empty-enumerator source files are copied
exactly. The separate ThrowHelper copy retains its bodies, adds the `match` and
`other` argument names, and restores four resource constants. Three E17 files are
also copied exactly: ArgumentRange/Int32 and array dependencies, the distinct
ResearchLinear ThrowHelper and List algorithms. Only their declared exact source
routing and storage helpers are composed with the frozen provider. Guard
instantiations here are Int32; no general numeric static-interface admission
follows.

Array.Clone is an explicit managed storage primitive at the pinned
[`Array.Clone`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Array.cs)
MemberwiseClone boundary. It requires a real typed SZ array, allocates the same
runtime element type and length, and copies each element with managed typed-copy
and typed-store operations. The array identity changes; reference elements and
references inside copied value elements retain their aliases. A string[] viewed
as object[] remains string[] after cloning. The five actual C# controls cover
primitive values, covariance, a struct containing a reference, nested arrays and
empty storage. Multidimensional and nonzero-lower-bound arrays remain outside
this adapter profile. This primitive supplies no HashSet algorithm result.

The four enumeration strings come from pinned CoreLib
[`Resources/Strings.resx`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/Resources/Strings.resx):
`InvalidOperation_EnumEnded`, `InvalidOperation_EnumFailedVersion`,
`InvalidOperation_EnumNotStarted` and `InvalidOperation_EnumOpCantHappen`.
Their original throw sites and timing remain unchanged. This is a neutral-English
resource closure, not general localization or formatting. It resolves all 21
original empty-Message differences by comparing the unchanged original caller's
complete exception records.

The source empty IEnumerable path reuses SZGenericArrayEnumerator<T>.Empty.
Its MoveNext changes `_index` from -1 to 0 even for an empty array, and Dispose
leaves it there. Consequently the two empty-Current message controls report
NotStarted in a fresh isolated 38-request run and Ended after the original 112
requests have enumerated an empty set. Both native and generated outputs preserve
that ordering effect; tests must not reset the singleton or rewrite expected text.

### Trace, review and remaining work

Both final traces contain 1,261 generated AddIfNotPresent calls, 238 FindItemIndex,
2,856 GetBucketRef, 117 Resize(Int32,Boolean), 67 Resize(), 50 TrimExcess(Int32) and
six ConstructFrom calls. Array.Clone runs nine times: four from two dense-copy
constructors and five standalone controls. The Int32 custom comparer records
138 hash/509 equality calls; the Single comparer records 36/61, with complete
argument logs retained. The source-family audit covers 166 definitions and ten
explicit entropy/casing/raw-buffer/List-storage boundary keys, with no algorithm
shadow. Those quantities are not executed-method or public-member totals.

The publication has 40 module dependencies and preserves all 38 frozen
core/host/provider files. One HashStorage seed initialization is observed, but
RandomizedStringEqualityComparer.Create has zero calls: E16's separate Dictionary
threshold evidence does not prove HashSet's conditional rehash branch. The
validation section specifies the unchanged 112-request prefix, extra observations,
raw Single/Double bits, full exception comparisons and independent review.

The full official HashSet suite, set algebra beyond UnionWith, CreateSetComparer,
alternate lookup, serialization, large allocations, concurrent mutation stress,
derived/variance constructor profiles and HashSet-specific randomized rehash remain
open. Browser execution, a universal provider manifest and a new direct member
join are also outside this increment. The recorded source compile/publication
and the reviewer's actual replay/source extraction are separate gates; the
reviewer did not perform another full compile.mjs/source-map publication run.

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
| B09/B10 collections | E14 executes 31 exact List keys; E16 adds original Dictionary Int32/String bodies and 24 independently accepted authored natural-threshold rehash controls; E17 adds selected original Queue/Stack constructors/content/capacity/enumeration and exact dependency slots with 412 private-composition requests; E18 adds 158 authored requests through original HashSet bodies and typed dependencies, without new member-row credit. Full official collection/collision suites, HashSet set algebra beyond UnionWith and its randomized threshold, alternate-key/serialization/ref-return entries, remaining generic-type/hash strategies and unexecuted List/Queue/Stack/interface branches, linked/tree operations, persistent builders, frozen factories and concurrent families remain open |
| B11 LINQ | E07 executes 18 grouping/lookup/join/empty/count signatures; E16 adds two-parameter Contains; E17 extends E14 ToList to admitted Array/List/Queue/Stack carriers and adds both SequenceEqual overloads plus Int32-index ElementAt with span-storage and disposal controls. Contains with comparer, optimized ToList/Iterator branches, remaining overloads, ordering/set/numeric reductions and optimized terminal combinations still need exact closed-type evidence; Queryable retains its provider protocol |
| B17/B18 time/globalization | E15 executes 66 exact TimeSpan entries with original arithmetic/dependency bodies, 64 direct TimeSpan row joins and separate virtual-slot/field evidence; parsing/formatting/provider/span and remaining interfaces, DateTime/DateOnly/TimeOnly/DateTimeOffset/calendar/timezone behavior stay open. E08 executes 32 CompareInfo signatures under 57 admitted profiles; remaining prefix/suffix/key/hash/span/Rune and culture/provider/cache behavior stays open |
| B20 Regex | E10/E11 execute selected invariant-culture construction/match/capture/collection/split and instance replacement/Result facades; static/cache APIs, complete interface/copy routes, source-generated and symbolic NonBacktracking engines, timeout policy and remaining option/culture/character-class closure stay open |
| B06/B21 text/Unicode/encoding | E09/E12/E13 cover selected UTF-8/ASCII Decoder/Encoder array/span/state/fallback routes; E12 adds exact Rune and String-copy dependencies, E11 adds invariant casing and string/null-argument format grammar, and E16 adds Char's direct/boxed/constrained/interface formatting plus finite invariant Int32 dependency profiles. ASCII one-shot, UTF-16/UTF-32, pointer/custom Encoding, mutable Encoding configuration and remaining fallback branches, full culture/formatter/alias/error-order contracts and remaining strings/builders/Rune/Char APIs stay open |
| Other selected families | Their exact members retain existing owners and independent C# binding, managed BCL, JS import and JS/TS export evidence axes |

Compiled renamed source kernels remain useful algorithm evidence even when no
original public facade is registered. Conversely, a registered exact key with an
unexecuted branch remains a gap. The new completed experiments improve specific
closures; neither a corpus total nor an expanded plan changes these remaining
implementation obligations.
