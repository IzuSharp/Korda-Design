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

### BCL-R3-E03b: constructor and validation extension

The same caller now passes **6,049 inputs per variant**, provenance
`bf6f87e626729c9e23287574aea3db25ef4a37b97a6a768daaa0118b7c3cfc96`.
The 75 additions cover nine UInt64 constructor values, eight invalid bit arrays,
six explicit scale boundaries, 28 digit/midpoint-mode combinations, and 12 raw
inputs for each IEEE width. All 30 registered Decimal keys are now actually
invoked. The original 452 independent Runtime expectations still pass. This
extends E03 without changing its historical publication or claiming additional
unexecuted Decimal overloads.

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

## BCL-R3-E05: portable culture search, CE offsets and grapheme boundaries

**Observed:** 71,645 generated requests per variant, zero differences, provenance
`ba1a8b773fcd00ae5d14fc203eab1a303e7055cdb8a901552a394247056429df`.
The batch contains 352 root/tailoring initializations and **71,293 independent
semantic observations**, all agreeing with native ICU 76 or the original Unicode
16 expected boundaries. The source publication contains 15 files, 51 types,
369 bound methods and 12,560 typed nodes. Generated JavaScript performs the search;
native ICU remains a data/oracle producer only.

The search grid is nine cultures (en-US, fr-CA, de-DE, tr-TR, ja-JP, sv-SE, es-ES,
hu-HU and cs-CZ) × 39 nonnumeric option profiles × 50 text/pattern pairs. Each pair
checks first-match index/length, last-match index/length and complete forward and
reverse CE/UTF-16-offset sequences: 70,200 observations. Inputs exercise
contractions/expansions, shifted ignorables, NUL, combining order, kana/width,
Turkish case, supplementary/lone surrogates, emoji/ZWJ/RI sequences, Indic
conjuncts and Hangul. Seven option profiles explicitly enable FCD normalization.
ICU StringSearch rejects numeric collation; sorting's numeric result is not reused
as permission to silently implement numeric search differently.

The other 1,093 observations execute every test row in Unicode 16
[`GraphemeBreakTest.txt`](https://www.unicode.org/Public/16.0.0/ucd/auxiliary/GraphemeBreakTest.txt),
preserving exact UTF-16 boundary positions. The portable table and UAX #29 rules
cover control/CRLF, Hangul, Extend/ZWJ/SpacingMark/Prepend, RI parity, extended
pictographic sequences and Indic-conjunct rule GB9c. These expected boundaries
are read from the official test, not inferred from the port's own classification.

Actual failures exposed independent layers. ICollection/IList dispatch on the
owned List implementation needed exact type-policy slot mappings. Long CE packing
then exposed the shared `conv.u8` source-width defect: an Int32 all-ones value must
zero-extend its 32 source bits, not become 64 all-ones bits. The language runtime
now preserves that source category. Native comparison separately found older
ICU4N signed CE/variable-top comparisons; these are reconciled to ICU 76's uint32
ordering. A zero-CE pattern's backward result must move one Unicode code point,
including a surrogate pair, rather than return the target end or decrement one
code unit. The original failed inputs remain in the passing corpus.

This closes the specified source search/offset/boundary experiment. It does not
yet bind public CompareInfo IndexOf/LastIndexOf/IsPrefix/IsSuffix overloads, certify
their null/range/options error order, exercise every SearchIterator state operation,
or admit arbitrary data/provider revisions. Empty-string public facade rules and
the all-ignorable-pattern engine rule are separate obligations.

## BCL-R3-E06: BigInteger public arithmetic and byte representation

**Observed:** 3,190 generated inputs per variant, zero differences, provenance
`97aa1ca7c07a166b590d9907e1b8f1f9d3f239254d4de2a2a23b86efecc7281d`.
All **38 registered exact BigInteger keys** have observed calls. The C# consumer
uses public BigInteger APIs; generated C# helper bodies perform Euclidean GCD,
binary exponentiation and modular exponentiation over exact BigInteger primitive
operations. Primitive value/byte/bit helpers use BigInt. This is an algorithm
adaptation, not a claim that the full optimized BigIntegerCalculator has been
compiled or that its allocation/performance characteristics were retained.

The base 2,794 inputs include 83 signed boundary/random values up to 2,048 bits,
18 arithmetic/bitwise/shift operations, signed comparison, quotient/remainder,
sign/parity/power-of-two and bit/byte counts, four byte-layout directions, 450
modular-power inputs, a 125-input negative/zero argument cross-product and 144
short-byte layout combinations. BigInteger output is transported as integer byte
arrays; no JSON Number intermediate can round an arbitrary-precision value.

Official Runtime
[`ToByteArray.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Runtime.Numerics/tests/BigInteger/ToByteArray.cs)
supplies the original `FromIntTests_MemberData`, `FromLongTests_MemberData` and
`FromStringTests_MemberData` methods and their `MatrixGenerator`. Their 228 rows
retain original signed/unsigned and endian expectations, including 4,096-bit
string seeds. The adaptation adds 228 exports and 168 successful reverse imports,
giving **396 independent upstream observations**, all passing. The 60 negative
unsigned exports require OverflowException rather than accepting the raw expected
array intended for the other branches of the original test.

The first run exposed 27 unsigned-right-shift differences. The pinned .NET 11
implementation uses native-size 64-bit limbs on this profile and preserves signed
results in specific zero/excess/whole-limb branches. For example, `-1 >>> 31`
is 8,589,934,591, while `-2 >>> 127` is -1 and a shift by zero preserves the input.
The adapted source branch structure now passes the original unchanged inputs.
Treating this operator as an ordinary JavaScript unsigned shift or rounding its
width to 32 bits was incorrect. A separate unresolved Array.Copy dependency in
the DivRem consumer was fixed by selecting the existing exact BCL provider.

This batch does not admit Int128/UInt128, all BigInteger constructors/conversions,
formatting/parsing, object equality/hash, generic static-interface dispatch or
the complete B05 surface. The 38 exact rows and their source/representation
dependencies are identified in the implementation companion and member inventory.

### BCL-R3-E06b: BigInteger through Generic Math static interface slots

The same 83 values now exercise 18 operations through
`GenericOperation<T> where T : IBinaryInteger<T>`: **1,494 inputs per variant**,
zero differences, provenance
`cb17d37bbc6db00decc5aae5c6cf103cfbfb841d45748694de06643ee054b923`.
Nineteen exact static interface slots resolve to their concrete BigInteger
implementations, retaining the concrete parameter and return descriptors. The
checked addition/multiply/negation default interface bodies delegate to the
corresponding unchecked operators in the pinned Runtime sources; that selection
is specific to unbounded BigInteger and cannot be reused for fixed-width types.

The real Roslyn output exposed a verifier defect before execution: legal
`constrained.` followed by a static interface `call` was rejected by a rule that
only admitted `callvirt`. The shared gate now checks the target's actual interface
type header and static method kind. After admission, the unchanged fixture exposed
all 1,494 unresolved slot calls; the private exact BigInteger type policy then
closed those 19 slots. No arbitrary static call bypass or name-only fallback was
added. This is bounded generic-dispatch evidence, not all Generic Math conversions,
default interfaces or other numeric types.

## BCL-R3-E07: public LINQ grouping, lookup and join source closure

**Observed:** 994 real generated requests per variant, zero differences and zero
residual EH frames, provenance
`b8859ffdae34e68bf4ac3662d5084ef0946754c20e22bff12b285be478c087fa`.
The publication has 12 source files, 60 types, 335 bound methods and 5,336 typed
nodes, including its consumers and assertion adapter. Eighteen exact public
Enumerable signatures dispatch to compiled Runtime source bodies: eight GroupBy,
four ToLookup, two Join, two GroupJoin, Empty and one-argument Count. This is a
public-facade experiment, not only execution of renamed algorithm consumers.

| Inputs | Count | Required observations |
|---|---:|---|
| Grouping, result projection, lookup and joins | 544 | Group/element order, duplicate keys, hash collisions, custom comparer, empty sources, lookup membership/indexing, repeatable value arrays |
| Original Runtime test methods | 22 | 105 successful assertions, including bool keys with int elements, null keys/elements, grouping IList operations, unsupported mutations, index errors and exact ParamName |
| Stateful enumeration/callback scenarios | 300 | Acquisition, MoveNext/Current/Dispose, key/element/result/comparer call order, early stop, no iteration, repeat iteration, empty outer/inner, injected failures and cleanup |
| Simultaneous invalid arguments | 128 | Four facade families × 32 null masks; first rejected parameter and eager validation timing |

The original methods come from
[`GroupByTests.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Linq/tests/GroupByTests.cs),
[`ToLookupTests.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Linq/tests/ToLookupTests.cs)
and [`JoinTests.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Linq/tests/JoinTests.cs).
The selected groups are six `Grouping_IList`/`ICollection` tests; ToLookup Empty,
UniqueElementsElementSelector, Count, SingleNullKeyAndElement and all ten selected
null source/selector variants; Join SkipsNullElements and SelectorsReturnNull.
Their test bodies and literal expectations are retained. A small compiled assertion
adapter replaces Xunit invocation, with a successful positive assertion count
required independently; matching exceptions are not credited as passing tests.

The initial same-type integer matrix passed while 16 official methods failed.
The bool-key tests exposed caller/callee generic-signature context confusion:
`Func<!1,!0>.Invoke(!1)` inside `Lookup<bool,int>` copied the caller-substituted
element type using the callee's parameter positions, turning each nonzero element
into Boolean true before invoking the Int32 selector. Typed call normalization now
distinguishes those two signature contexts. Generic exception catches separately
required the EH frame's closed type/method context. The original official tests
pass after the shared fixes. Public invocation also imports raw transport arrays
with declared managed element descriptors, preserving existing managed identities.

A further failed control showed that enumerating a GroupBy result iterator to
implement Count incorrectly invoked its result selector. One trace had two extra
callbacks; another threw where .NET returned the group count. Actual Runtime
Count and the four GroupBy optimized GetCount bodies now execute through the same
source route. All 300 stateful traces agree after that correction, including
source disposal before deferred result projection and inner buffering before join
results. The full signature/dependency join adds 22 selected rows; two exact
argument-exception constructors are additional dependencies outside the 206 types.

This batch does not admit every Enumerable terminal/ordering/set/reduction overload,
all Iterator speed paths or all collection operations. AddRange is exercised here
with materialized arrays; its self-alias/custom-ICollection callback branches need
their own assertions. Array.Resize/IndexOf are bounded generic dependencies, and
exception message localization is not asserted. Cost/performance equivalence with
the full Runtime implementation is not established.
