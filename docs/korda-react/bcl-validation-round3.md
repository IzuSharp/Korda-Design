# BCL round-three execution evidence

This continues the [round-two ledger](bcl-validation.md). It records completed
experiments, including failures that changed the implementation. It does not
accept the whole selected BCL or authorize product implementation. The target
remains 206 types, 11,076 declarations and 1,544 linked accessors. Exact member
admission and source dependencies are recorded separately in
[bcl-implementation-round3.md](bcl-implementation-round3.md).

Every generated result below uses real C#, official Roslyn Emit, verified static
IL import, typed owned IR and ordinary/optimized JavaScript. Ordinary and
optimized variants have zero residual EH frames in the successful batches.
A provenance digest identifies the exact completed publication at its recorded
compiler/helper revision; subsequent compiler changes require a fresh rerun.
Raw sources, oracle outputs, binary data and traces remain local research inputs.

## BCL-R3-E01: ordinal equality and Int32 parsing integration

**Observed:** 1,561 inputs in each generated variant, zero differences. The exact
public calls are `String.Equals(String,String,StringComparison)` and
`Int32.Parse(String)`. The consumer constructs text from UTF-16 units, preserving
isolated surrogates. The registered equality helper admits Ordinal and
OrdinalIgnoreCase; non-null culture comparisons require their separate provider.
The Parse fixture declares invariant positive/negative signs and Integer grammar.
It does not establish arbitrary current-culture parsing.

The corpus includes all Unicode 16 simple-uppercase mappings, adversarial
surrogate pairs/lone surrogates, long s and Turkish dotless i, sharp s, different
lengths, null values and invalid comparison modes. Parsing covers Int32 limits,
leading zeroes, signs, permitted ASCII whitespace, trailing NUL, malformed suffixes
and overflow. Format failure takes precedence over overflow when invalid trailing
input remains. Invariant `-0` produces integer zero.

The source anchors are Runtime
[`String.Comparison.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/String.Comparison.cs),
[`OrdinalCasing.Icu.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Globalization/OrdinalCasing.Icu.cs),
[`Number.Parsing.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Number.Parsing.cs)
and native `GlobalizationNative_InitOrdinalCasingPage` in `pal_common.c`.
The latter excludes U+0131 and U+017F from ordinal uppercase equivalence.
Unicode data is versioned; JavaScript full uppercase expansion is not used.

The full-stack generated consumer exposed the original integration defects:
`String.Equals` silently ignored its comparison argument, and the exact
`Int32.Parse(String)` overload had no implementation. The compiler now rejects
an unbound comparison overload explicitly. Exact helper bindings supply the
selected semantics. Provenance:
`20101f3442c21b949de91e5b80edc2708957a8897267b45d9aea40ed0be7deed`.

## BCL-R3-E02: mathematical algorithms after raw-NaN representation changes

The actual BCL-R2-E17 source corpus was rebuilt after the shared runtime introduced
raw-NaN carriers. Bit conversion, sign extraction and CopySign now use the runtime
bit representation; ordinary numeric classification converts the carrier at its
explicit numeric boundary. **52,243 inputs per variant** pass with provenance
`f264a351a3b5e9c2397b4b6d30695f811d876560d9f31e8d09792bd91c9db776`.

The separate unfused-estimate profile passes **12,193 inputs per variant** against
`DOTNET_EnableHWIntrinsic=0`, provenance
`a6f809ea434b4e31911af03b0291d593b22780e536f8e8b9b2eb1930f7c8d3b5`.
Running that profile against default hardware policy first produced the expected
996 matrix-product differences. Selecting matching hardware/helper policy removes
those differences; hiding them with a numerical tolerance would change the test.
The mathematical corpus still compares NaNs by classification. The language
ledger owns its separate exact raw-payload tests.

## BCL-R3-E03: exact Decimal arithmetic and conversion helpers

**Observed:** 5,974 generated inputs per variant, zero differences, provenance
`e8387c22f7a8391aa086f6e4557f8125f9a2cef7e20323c1dd31f7f6ebf5fc2e`.
The C# caller invokes 30 registered exact Decimal keys using the immutable
coefficient/scale/sign type policy. Registration and actual invocation remain
separate; the unsigned constructor is registered but not exercised by this first
completed batch. Helpers are ordinary JavaScript adaptations of Runtime's exact
arithmetic rules using BigInt. The caller is compiled C#; the helpers are not
misreported as compiled `DecCalc` bodies.

| Dataset | Inputs | Assertions |
|---|---:|---|
| Seeded arithmetic and boundary coefficients/scales | 3,500 | Addition, subtraction, multiplication, division, remainder, negation, Abs, five rounding modes, Ceiling/Floor/Truncate, Max/Min, increment/decrement; exact four-word Decimal output |
| Boundary conversions and hashing | 1,008 | 168 representations through hash, currency, signed/unsigned integer and Single/Double output-bit routes |
| Raw IEEE inputs | 1,000 | 500 Double and 500 Single inputs; exact Decimal words or overflow |
| Int64/currency boundaries | 14 | Seven signed values through two constructors/conversions, including Int64.MinValue and zero scale |
| Adapted official Runtime data | 452 | Original expected numeric values, exact bit arrays, comparison results or specified exception categories |

The official source is
[`DecimalTests.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Runtime/tests/System.Runtime.Tests/System/DecimalTests.cs).
Thirty-one original data methods supply 461 rows. This batch adapts 452;
9 object Equals/CompareTo rows remain explicitly excluded. The adapted groups
include float/double and bit constructors, add/subtract/multiply/divide/remainder
valid and exceptional data, rounding modes/digits, currency, GetBits, comparison,
negation and increment/decrement. All 452 independent upstream expectations agree
with the .NET oracle. The generated differential additionally preserves exact
four-word results even where the original assertion only requires numeric equality.

Actual failures isolated four distinct issues. Value-type constructors initially
returned values without writing their managed receiver locations. JSON Number
transport initially rounded UInt64 input bit patterns; the final fixture uses two
UInt32 words. Same-width UInt64-to-Int64 reinterpretation exposed a shared typed
call boundary defect; the runtime now copies arguments according to the resolved
parameter type, and the original six negative-value cases pass without Decimal
leaf compensation. `FromOACurrency(0)` must retain scale 4, although other currency
values remove trailing decimal zeroes. The helper now preserves that distinction.

The pinned .NET 11 source converts floating input by exact binary expansion and
round-to-even to the representable Decimal value. Historical recipes that retain
only 7 or 15 decimal significant digits do not implement this source revision.
NaN/infinity overflow, underflow to canonical positive scale-zero Decimal, signed
Decimal zero on conversion back to IEEE, and trailing-scale hash normalization
are separate branches. Generic Math dispatch, object overloads, all smaller
integer conversions, parsing/formatting, serialization and the complete 192-row
Decimal surface remain open admission work.

## BCL-R3-E04: portable text-to-element, sort key and culture comparison

**Observed:** 81,145 generated requests per variant, zero differences. Of these,
505 initialize root/tailoring data; **80,640 are semantic CE, key and comparison
observations**. An independent native ICU 76 producer agrees with all 80,640
source-port .NET results. Provenance:
`482c401cbd54c055284fd193b486f179fc2c724da022ba864576372ba4ef3acd`.

The earlier E18 comparison consumed native-produced collation elements. This batch
starts with raw UTF-16 and versioned binary data. Actual compiled ICU4N bodies
perform trie/context lookup, UTF-16/FCD iteration, contraction/expansion and numeric
CE generation, sort-key production and comparison. No Intl.Collator, native ICU
runtime callback or supplied expected CE/key table participates in generated JS.
Native ICU supplies immutable build-time data and the independent oracle only.

The 14,336-pair base grid remains seven cultures × 64 Runtime option combinations
× 32 text pairs. A further 1,792 pairs explicitly turn FCD normalization on for
selected options. Each pair yields two full CE sequences, two complete sort keys
and one comparison, producing 80,640 observations. All 504 distinct tailoring
packs are loaded with the shared root payload. Existing script reorder,
French-secondary, kana/width, Turkish case, numeric, non-ASCII, combining and
ill-formed UTF-16 cases remain present.

Two failed controls materially changed the port. Always using an FCD iterator
changed three out-of-order combining-mark cases when the native collator had
CHECK_FCD disabled; iterator selection now follows the actual settings bit.
Tailoring packs may omit their local unsafe-backward set; reading the following
section as that set corrupted initialization. The reader now checks the serialized
section bounds and inherits the base set where required. An initial shared run
matched exceptions on both sides: those were **not 81,145 successful semantic
observations**. The independent expected-result audit exposed 46,080 failed
observations. Only the final exception-free native audit above is admitted.

The source/reference pins and representation adaptations are in the
[implementation companion](bcl-implementation-round3.md#portable-collation-closure).
This closes the specified portable text/CE/key/compare experiment. It does not
register every `CompareInfo`, `SortKey` or `CultureInfo` public overload, certify
all cultures/data versions, or establish search, reverse offsets and facade
validation. Those have separate implementation and execution obligations.
