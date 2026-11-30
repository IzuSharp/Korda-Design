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

## BCL-R3-E02b: exact Double infinity predicates

**Observed:** 18 raw-bit inputs in each generated variant, zero differences and
zero residual EH frames; all 18 independent expected masks match all three lanes.
Provenance: `edd853a892ff080c55fc2aec68d2cae07e92bbd585000e9a088240d246d80d6c`.
The exact entries Double.IsNegativeInfinity(Double) and IsPositiveInfinity(Double)
retain Runtime
[`Double.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Double.cs)
comparisons with the corresponding infinity. Raw-NaN carriers cross the shared
floatToNumber value boundary. Each entry executes 18 times per variant; the
UInt64BitsToDouble dependency constructs values from exact high/low integer words.
Cases include both signs of zero, subnormal, normal, largest finite, infinity,
quiet NaN and signaling NaN. These are two B03 rows; the BitConverter dependency
is outside the selected type set. The original independent native-store consumer
retained its NumberInfinity source and subsequently passed through these exact
bindings. No Single/Half signature is inferred from the Double result.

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

## BCL-R3-E08: public CompareInfo validation and Runtime search boundaries

**Observed:** 5,606 requests in each generated variant, zero differences in the
declared comparison domain and zero remaining EH frames. The runner compares
returned observations and uncaught exception types, excluding localized uncaught
message text. There are 486 uncaught message-text differences per variant; this is
not whole-record equality or positive message-compatibility evidence. ParamName
and validation-order assertions are checked where the fixture catches and records
them as returned observations. Provenance:
`6ad1b5f528f4856b3e7cac25913eaebd3c28c09cc4da7057ca99a1e002353a73`.
The publication contains 21 source files, 63 types, 659 bound methods and 18,620
typed nodes. Of the requests, 115 initialize the root and 57 culture/option packs;
5,491 execute semantic observations. Thirty-two exact original CompareInfo keys
are registered, statically referenced and invoked in both variants: six String
Compare overloads, twelve String/Char IndexOf overloads, twelve corresponding
LastIndexOf overloads, GetCompareInfo(String), and the Name getter.

| Dataset | Semantic requests | Independent or differential observation |
|---|---:|---|
| Original Runtime data | 2,196 | Literal compare-sign/search-index expectations from 517 rows of ten original data methods, across applicable public overloads |
| Exact-overload matrix | 150 | All six compare and 24 search entries across five cultures |
| Empty/ignorable/surrogate/range intersections | 840 | Six option modes, both directions and seven range combinations across ten input classes |
| Profile names | 6 | Explicit canonical-name expectations, including case-insensitive lookup |
| Original invalid-argument methods | 4 | 218 original exception-type/ParamName assertions; 24 additional span/out assertions remain excluded |
| Combined invalid arguments | 192 | Compare/search first-failure ordering under intersecting null/range/options errors |
| Runtime-specific break rules | 1,911 | Independent native ICU 76 ubrk_openRules expectations for the exact Runtime rule text |
| Public custom-boundary integration | 192 | Actual .NET public searches through control, mixed-script Indic, RI and pictographic sequences |

The original data and negative methods come from Runtime's
[`CompareInfo` tests](https://github.com/dotnet/runtime/tree/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Runtime/tests/System.Globalization.Tests/CompareInfo).
All ten selected data methods execute their original conditional/literal bodies
under the declared Linux/ICU76 profile. The 517 rows include eight cultures and
sort aliases; the complete experiment uses ten named cultures and 57 admitted
option packs. The 2,196 literal observations and 218 exception assertions are
checked independently against the .NET oracle and each generated variant.
Their success is not inferred merely from generated/oracle equality.

The public path preserves Runtime CompareInfo's null/range/options order, span
slicing and backward-search legacy adjustments. Native-facade behavior is also
explicit: an empty source uses culture comparison with the target, and a successful
zero-length backward match advances to the UTF-16 end only when its original
index is at least source.Length - 2. This is distinct from E05's default usearch
engine result for all-ignorable patterns.

The first full public run failed **12 overload observations** of the original
CRLF test: searching for LF in CRLF returned -1 instead of 1. Runtime's
[`pal_collation.c`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/native/libs/System.Globalization.Native/pal_collation.c)
passes a customized external break iterator to usearch. Its BreakIteratorRuleNew
omits CR×LF while retaining the other control exclusions; its Indic rule uses
Consonant/Virama from six scripts and Extend with nonzero combining class or ZWJ.
It has no same-script requirement. This differs from Unicode 16's general GB9c.
The portable implementation now selects that separate profile and supplies it as
the external iterator, disabling default-only midcluster matches. E05's standard
Unicode/default-usearch implementation and original evidence remain unchanged.

The custom table's 223 intervals are independently checked against ICU UnicodeSet
membership over all 1,114,112 code points. Of 1,911 boundary inputs, 1,093 reuse
GraphemeBreakTest text as input only; their expected results come from the actual
Runtime rule text. The 818 additions cover cross-script consonant/virama chains,
CCC-zero Extend/ZWNJ versus ZWJ, CRLF, and odd/even RI runs after text and Prepend.
The independent native audit agrees with the compiled-source .NET implementation
and both generated variants on every boundary. Standard Unicode expected results
are not mislabeled as expectations for the customized profile.

A separate failed control retained the official near-match with more than 5,000
pattern characters:
the unoptimized source CE scan exceeded the research per-request diagnostic window.
The implementation now uses Runtime's exact locale/options/HighCharTable policy
under a conservative all-regular-ASCII guard; other text still takes portable CE
search. The original ReadOnlySpan<Boolean> table exposed a shared one-byte Boolean
memory-read defect. The compiler's memory mechanism was corrected, and the original
Boolean table was retained. Neither a byte-table workaround nor a dropped long
input supplies the passing result. No general search-complexity improvement or
performance parity claim follows from this bounded shortcut.

GetCompareInfo/Name evidence is bounded to the registered profiles. It does not
admit arbitrary cultures, LCIDs, cache invalidation or data-provider discovery.
IsPrefix/IsSuffix, SortKey/hash APIs, Rune/span/out-match-length public overloads,
all iterator state operations and old-ICU break-rule fallback remain separate
obligations. Numeric sorting does not imply numeric search admission. The exact
32 B18 row joins retain these profile and branch limits.

## BCL-R3-E09: public UTF-8 Decoder state and fallback closure

**Observed:** 605 requests in each generated variant, zero differences and zero
remaining EH frames. Provenance:
`465e8d3426e2e6a4a4eb3dfa491557f80913430edc4396bd2092ac61d515a3b8`.
The publication contains 14 source files, 30 types, 154 bound methods and 3,754
typed nodes. All 34 private exact bindings have static references and positive
invocation counts in both variants. Twenty keys join 19 selected declaration rows;
the Decoder.Fallback getter and setter belong to one property row. Thirteen
public dependency keys are outside the selected type set, and one private scalar
decode key remains an internal source dependency.

| Dataset | Requests | Observations |
|---|---:|---|
| Incremental UTF-8 and destination sequences | 438 | GetCharCount/GetChars/Convert/Reset; input and output counts, completion, exact UTF-16 units, pending bytes, retry and buffer guards |
| Fallback property sequences | 2 | Getter/buffer identity, null assignment, pending-buffer assignment rejection and reset/replacement behavior |
| Compiled custom fallback objects | 28 | Fallback/Create/GetNext/Move/Remaining/Reset callback traces, exceptions, surrogate output and original object identity |
| Invalid-argument combinations | 119 | Null/range/count intersections and exact first exception type/ParamName |
| Original Runtime test methods | 18 | Fourteen methods, 331 original-test assertions and two separately identified completion-only Reset invocations |

The state corpus includes valid ASCII/NUL/BMP/supplementary input split at byte
boundaries, overlong/surrogate/out-of-range scalars, stray continuation bytes and
truncated prefixes. Destination capacities 0–3, strict and replacement policies,
empty/multicharacter/supplementary/NUL-containing replacement strings, partial
progress, no-progress overflow and retry after failure remain distinct. Exception
fallback observations preserve the actual unknown bytes and index, including a
negative index when bytes originated in a previous call. GetCharCount observes
pending input without consuming it; Reset clears both pending input and fallback
state. Custom subclasses execute as generated C# through their real virtual slots.

The independent upstream expectations come from Runtime's
[`System.Text.Encoding.Tests`](https://github.com/dotnet/runtime/tree/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Runtime/tests/System.Text.Encoding.Tests):
DecoderConvert2 PosTest3/5/11 and their VerificationHelper;
DecoderGetCharCount2 PosTest1/6/8; DecoderReset PosTest1/2;
DecoderReplacementFallback Ctor_Invalid/CreateFallbackBuffer/Fallback_Char/
MultipleFallback; DecoderExceptionFallback.CreateFallbackBuffer; and
UTF8EncodingGetDecoder.GetDecoder. Original bodies and literal expectations are
retained through the assertion adapter. The independent audit requires the
expected assertion count and successful return for every invocation in the .NET
oracle and both generated variants; equal exceptions cannot satisfy it.

The [implementation companion](bcl-implementation-round3.md#utf-8-decoder-state-and-fallback)
records the original DecoderNLS/Encoding/fallback bodies and mechanical adaptations.
This batch covers the listed array-based Decoder entry points for UTF-8. It does
not admit Encoder state, UTF-16/UTF-32/ASCII or arbitrary custom Encoding subclasses,
all public span/pointer overloads, every fallback subclass contract, localized
exception messages, or the full B21 surface. SIMD performance equivalence is not
claimed for the selected scalar reference loops.

## BCL-R3-E10: public Regex matching, capture objects and split

**Observed:** 2,242 requests in each generated variant, zero differences in the
declared comparison domain and zero remaining EH frames. Returned observations
and uncaught exception types are compared; localized uncaught messages are
excluded. One invalid-pattern request has different uncaught message text in each
variant. The argument/state fixtures separately catch and record exception types,
ParamName and RegexParseException Error/Offset, so those asserted fields remain
inside the comparison. This does not establish message-text compatibility.
Provenance:
`75e50659a012017539bdbf2210c0f888baeca0045fbb90f4d22908358fc90902`.
The publication contains 33 source files, 66 types, 502 bound methods and 18,383
typed nodes. All 60 private exact bindings have positive invocation counts in
both variants. Fifty-eight have direct method references, yielding 51 B20 rows
and one B09 List.Reverse dependency row. The additional Regex.ToString and
Capture.ToString bindings execute through exact Object.ToString virtual-slot
policies, respectively 109 and 2,731 times per variant; they remain separate from
the direct-reference row count.

| Dataset | Requests | Independent observations or purpose |
|---|---:|---|
| Initial public facade scenarios | 24 | Construction, metadata, matching, capture identity, collections and split |
| Original collection test calls | 16 | Twelve original methods, 73 literal assertions, exact enumerator/indexer behavior |
| Original Split data | 81 | Thirty-two upstream rows expanded only into applicable public overloads, literal string-array expectations |
| Original match inputs through the public facade | 1,101 | The round-two upstream inputs and independently recorded .NET capture arrays, now reached through public Regex.Match |
| Stateful match/collection cases | 136 | Seventeen pattern/input pairs, both directions, three Match overload shapes and collection traversal |
| Group-name boundary cases | 36 | Null/missing/numeric names, sparse groups, signs/whitespace/NUL and UInt32 overflow |
| Combined invalid arguments | 768 | Six operations, 64 combinations and both directions; exact exception ordering, ParamName and parse Error/Offset |
| Range intersections | 80 | Five operations, eight start/length intersections and both directions |

The original collection methods are GetEnumerator, GetEnumerator_Invalid,
Item_Get and Item_Invalid/Item_Get_InvalidIndex from Runtime's
[`GroupCollectionTests.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.RegularExpressions/tests/FunctionalTests/GroupCollectionTests.cs),
[`CaptureCollectionTests.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.RegularExpressions/tests/FunctionalTests/CaptureCollectionTests.cs)
and [`MatchCollectionTests.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.RegularExpressions/tests/FunctionalTests/MatchCollectionTests.cs).
Original method bodies, helpers, assertions and method/file hashes are retained
locally. The independent audit checks every expected assertion count and successful
return. Split expectations come directly from
[`Regex.Split.Tests.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.RegularExpressions/tests/FunctionalTests/Regex.Split.Tests.cs)
Split_TestData, including captured separators, right-to-left results, long input
and `\G`/empty-match cases. The 1,101 match capture arrays are recorded oracle
observations, not relabeled literal upstream assertions. The separate audit
checks all 1,198 expected results against .NET and both generated variants.

State observations retain empty-match advancement, balancing captures, sparse and
named group lookup, lookbehind, isolated surrogates and UTF-16 indices. They inspect
Value/ValueSpan/ToString, repeated object identity, Group/Match.Synchronized,
Match.Empty and NextMatch, lazy collection Count/indexing, reset and exhausted
enumerators, IDisposable forwarding and collection synchronization properties.
The fixture does not call GroupCollection.ContainsKey on Match.Empty as a generic
success case: the original .NET object throws there, and empty-match identity is
observed separately. No untested generic interface or CopyTo overload is admitted.

Two retained failure controls changed shared integration. The first public batch
had 17 differences because carriers lacked the exact Object.ToString virtual-slot
mapping; original collection literal assertions exposed this too. The expanded
batch then had two differences in invalid Match slice combinations: the shared
String.AsSpan helper lost the original `start` exception parameter. The compiler
owner corrected String/null/array-specific range behavior from MemoryExtensions
source and independently checked 61 boundary inputs in both variants. E10's
original requests then passed unchanged; no regex-local exception patch was used.

The [implementation companion](bcl-implementation-round3.md#regex-public-matching-captures-and-split)
records the source integration, invariant-culture profile, fresh-runner policy and
public identity adapters. This evidence does not close replacement/Result,
arbitrary current-culture behavior, static caches, all interfaces/overloads,
NonBacktracking, GeneratedRegex, RegexRunner extensibility or timeout/resource
acceptance. The interpreter's diagnostic step guard is not a public timeout.

## BCL-R3-E11: public Regex replacement, Result and callback dependencies

**Observed:** 10,548 requests in each generated variant, zero differences and zero
remaining EH frames. All returned records are also equal field by field; there
are no uncaught exception records or excluded message differences in this batch.
Provenance:
`61a12e21a37ee3e178c83b88166bc0188f6cbbc69695b835a80bec21a6765616`.
The publication contains 44 source files, 84 types, 611 bound methods and 22,011
typed nodes. The original 63 integration controls first passed under this same
publication and are retained separately from the expanded request results.

| Dataset | Requests | Observations |
|---|---:|---|
| Original string Replace data | 191 | Sixty-eight original rows expanded into applicable instance overloads, with literal output expectations |
| Original MatchEvaluator data | 40 | Sixteen original rows, original helper bodies and applicable instance overloads |
| Original corner/substitution/casing data | 20 | Fourteen corner, four substitution and two uppercase-callback rows |
| Original Match.Result calls | 5 | Five original InlineData rows and five successful original Equal assertions |
| Original instance argument assertions | 1 | Twenty selected Throws statements produce 40 counted type/ParamName checks |
| Replacement grammar/state | 726 | Special/named/sparse/numeric references, unknown tokens, overflow, empty replacement, cache-key changes and both directions/ECMAScript |
| Evaluator state and cleanup | 1,386 | Three evaluator overloads, null/empty results, reentry, retained Match identity, NextMatch/Result calls and callback exceptions |
| Match.Result state | 1,518 | Slice-relative matches with original text, named/balanced groups, repeated results, Match.Empty and null/invalid replacements |
| Replacement invalid-argument order | 384 | Null/invalid pattern, null input/replacement, parse overflow, count and start intersections |
| Evaluator invalid-argument order | 192 | Input/evaluator null, count zero/negative and invalid start intersections |
| Simple-case data through public String entries | 5,866 | The 2,933 codepoints present in either simple-case map, in both invariant directions |
| Casing UTF-16/identity boundaries | 64 | ASCII unchanged identity, non-ASCII allocation, Turkish-I exceptions, nonexpanding simple mappings, supplementary/lone surrogates and null |
| Format grammar dependencies | 155 | String/null arguments, escaped braces, alignment, ignored String format specifiers, index/width grammar, malformed input and exact exception category/ParamName |

The independent expected-value audit checks 257 results against the .NET oracle
and both generated outputs: 251 literal string results, five original Result
assertion returns and one return recording the 40 argument checks. It does not
credit equal exceptions as passing assertions. The source test data and evaluator
helpers are from Runtime's
[`Regex.Replace.Tests.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.RegularExpressions/tests/FunctionalTests/Regex.Replace.Tests.cs):
Replace_String_TestData, Replace_MatchEvaluator_TestData,
TestReplaceCornerCases_TestData, TestReplaceWithSubstitution_TestData and
TestReplaceWithToUpperMatchEvaluator_TestData. Replacement data retains the
999-character/group stress rows and Devanagari nonspacing-mark callback example.
The five Result rows and original Equal body come from
[`Regex.Match.Tests.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Text.RegularExpressions/tests/FunctionalTests/Regex.Match.Tests.cs).
The 20 original instance Throws statements are selected from Replace_Invalid;
static/cache/timeout assertions are excluded explicitly. Their source-statement
count and the adapter's two checks per statement are separate quantities.

The twelve newly joined public keys are Replace(String,String),
Replace(String,String,Int32), Replace(String,String,Int32,Int32), their three
MatchEvaluator counterparts, Match.Result(String), String.ToUpper(), ToLower(),
ToUpperInvariant(), ToLowerInvariant() and Format(String,Object). All have direct
method references and positive ordinary/optimized invocation counts. The three
private weak-storage entries also execute; no public WeakReference row is inferred.
These add seven B20 and five B06 rows. Existing E10 registrations retain their
own evidence and are not re-counted as newly exercised public surface.

Native ICU 76 u_toupper/u_tolower independently agree with the fixed Unicode 16
simple mapping data for all 1,114,112 codepoints in both directions. This is a
separate data audit, not an addition to generated request or member counts. The
generated casing fixtures also preserve Runtime's invariant Turkish-I exceptions,
UTF-16 output and the ASCII/non-ASCII identity distinction. Parameterless current-
culture casing is tested under the declared invariant profile; arbitrary culture
mutation or provider behavior is not covered. Format's actual original grammar
executes, but its public binding admits only String/null arguments and null provider.

The new evaluator fixture exposed a compiler integration defect before these
results passed. A leave inside a foreach cleanup exits an inner try while remaining
inside an outer finally; the structural gate initially rejected that valid edge.
After admission was corrected, an independent generated control showed that the
inner leave could overwrite the pending outer completion. The compiler owner fixed
nested pending state and helper exception scopes, preserving invalid-exit controls,
then passed 12 nested-cleanup inputs plus the existing EH/async/context regressions.
The unchanged evaluator method and original 63 requests then passed, followed by
this expanded batch. A disk-capacity failure during an intermediate build was an
environment failure and contributes no semantic pass evidence.

The [implementation companion](bcl-implementation-round3.md#regex-replacement-evaluator-callbacks-and-text-dependencies)
records original parser/rule/output/callback bodies, weak and buffer adaptations,
and the text dependencies. Static Regex caches, timeout enforcement, other culture
providers, symbolic/generated engines, complete collection interfaces, general
formatters and numeric/date formatting remain open. Forced GC, concurrent weak-
cache publication, pooling/SIMD and allocation-performance equivalence are not
established by these semantic requests.

## BCL-R3-E12: public UTF-8 Encoder, fallback and Rune boundaries

**Observed:** 1,126 requests in each generated variant, zero differences and zero
remaining EH frames. All three lanes' records agree field by field; there are no
uncaught exception records or excluded message differences. Provenance:
`4fbec9039dea4f149e37f3bb217489e832de58c5eb1782945de7245e16d818a1`.
The publication contains 15 source files, 31 types, 168 bound methods and 4,581
typed nodes. This comparison does not claim localized error-message compatibility;
fixtures return explicit exception categories, ParamName and fallback character/index
fields, plus the resulting destination buffers and next-call state.

| Dataset | Requests | Observations |
|---|---:|---|
| Incremental Encoder state | 379 | Every selected prefix/suffix split, pending high surrogate, count without committing carry, flush, retry/reset, replacement payloads, no-progress and partial output |
| Fallback property/identity | 2 | Default and custom object identity, buffer retention/reset, null setter, replacement while pending, strict single/pair exception fields |
| Encoding-to-Encoder identity | 2 | Same Encoding shares its default fallback across fresh Encoders; buffers remain distinct; strict fallback singleton, per-Encoder setter/reset and Encoding.UTF8 identity |
| Compiled custom fallback traces | 48 | Single-unit callbacks, callback order, index -1, empty/supplementary/invalid payloads, MovePrevious, Remaining, Reset and callback failures |
| Invalid-argument intersections | 119 | Array null/index/count/destination ordering, invalid ranges and Int32 boundary combinations |
| Public Rune decode/encode boundaries | 550 | Ten literal UTF-16 decode forms, eleven scalar boundaries and capacities 0..4, including untouched destination canaries |
| String.ToCharArray dependency | 8 | Empty sharing, nonempty freshness, null receiver, embedded NUL, supplementary/lone surrogate units and independent array mutation |
| Original Runtime test invocations | 18 | Fifteen original test methods; 131 executed original assertion calls yield 146 counted semantic checks |

The expected-value audit independently checks 578 returned results in all three
lanes: the 550 Rune cases, eight String-copy cases, two cross-Encoder identity cases and 18 original-test count returns.
UTF-16 status/value/consumed expectations are literal boundary values; the expected
UTF-8 bytes also agree with Python's independent UTF-8 codec. The upstream test
assertions are preserved in their original bodies. Fifteen distinct Throws sites
execute 17 times: 15 AssertExtensions.Throws calls check both exact type and original
ParamName, and two Assert.Throws calls check exact type. The 131 source assertion
calls, 146 instrumented checks and 18 request returns are separate quantities.

Test anchors under Runtime
[System.Text.Encoding.Tests](https://github.com/dotnet/runtime/tree/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Runtime/tests/System.Text.Encoding.Tests)
are EncoderConvert2's three UTF-8 partial-conversion methods, EncoderGetByteCount2
PosTest3, EncoderGetBytes2's ASCII/Unicode input methods, EncoderReplacementFallbackTests,
EncoderExceptionFallbackTests and UTF8EncodingGetEncoder. The two original UTF-8
MemberData rows are retained with their source spans; ASCII/UTF-16 encoders, random
rows, pointer tests and unported equality/hash assertions are excluded explicitly.
No passing assertion is credited merely because both implementations throw.

The 43 private-manifest keys all have direct method references and positive counts
in both variants. The separately shared String.ToCharArray entry also executes.
Together, 29 exact keys join 28 selected declaration rows; the two Encoder.Fallback
accessors share one property. Fourteen public dependency keys outside the selected
types and one private exception bridge remain separate. E12 contributes 22 new rows
after overlap with earlier records: 15 B21 Encoder/fallback/Encoding rows and seven
B06 Char/Rune/String rows. These counts do not include every transitive builtin or
infer unexecuted public overloads from a private source method.

The initial expanded batch retained 530 failures per variant. Four hundred Rune
cases exposed a value-constructor adapter returning a value without writing its
managed receiver. Forty-eight custom-fallback cases and 76 state cases reached a
missing shared ReadOnlySpan<T>.Empty entry, and six upstream tests reached an
unregistered String.ToCharArray dependency. The BCL constructor/copy dependencies
and shared Span empty getter were corrected; the original semantic requests then
passed, followed by the eight explicit String-copy controls. Two additional
cross-Encoder identity controls then exposed a private-adapter defect: each
GetEncoder call recreated Encoding state and its replacement fallback. A cache
keyed by the public Encoding object now preserves that strategy identity while
creating separate Encoder/buffer state. Both original failures and the full
1,126-request rerun pass. A first transport
attempt could not deserialize isolated-surrogate JSON strings in the .NET harness;
UTF-16 integer units now construct those same strings inside C#, retaining the
invalid-input cases. That transport failure is not a semantic pass.

The [implementation companion](bcl-implementation-round3.md#utf-8-encoder-state-fallback-and-public-rune-dependencies)
records the exact source bodies, pointer-to-span and primitive substitutions,
UTF-8 receiver policy, custom callback route and exception representation boundary.
This does not close other encodings, public Encoder span/pointer overloads,
custom Encoding subclasses, custom pair-fallback calls from an encoding that
cannot represent a valid supplementary scalar, all fallback APIs, arbitrary
resource growth or native
SIMD/allocation behavior. The source remains O(input + output) with a pending high
surrogate and the declared fallback buffer; byte-count overflow beyond practical
allocated fixtures remains a source obligation rather than an exercised huge input.

## BCL-R3-E13: UTF-8 and ASCII Encoder/Decoder span profiles

**Observed:** 1,122 requests in each generated variant, zero differences and zero
remaining EH frames. All three lanes' records agree field by field, with no
uncaught error records or excluded message differences. Provenance:
`6913c0d85c5c0a12c746c9a620fb5d012d7ccdabc3f27f4fc1688c1aa885c5d1`.
The publication contains 34 source files, 45 types, 285 bound methods and 7,340
typed nodes. Returned exception categories, original units/index, buffer contents,
callback traces and subsequent state are compared; localized exception wording
is not asserted.

| Dataset | Requests | Observations |
|---|---:|---|
| Encoder span/state sequences | 342 | UTF-8/ASCII, every selected split, flush, count without committing carry, destination capacities, replacement/strict modes, NUL/expanding/supplementary replacements and retry |
| Decoder span/state sequences | 362 | UTF-8/ASCII, malformed and incomplete inputs, partial fallback output, count/retry/reset and default-empty spans |
| Cross-Decoder identity | 4 | Shared Encoding fallback, fresh Decoder/buffer state, UTF-8 strict/replacement and ASCII replacement strategies, per-Decoder replacement/reset, Encoding.UTF8 and ASCII factory identity |
| Compiled custom Encoder callbacks | 80 | Eight callback modes, five capacities and both encodings; ASCII valid-pair fallback, invalid replacement units, callback exceptions and retained cursor state |
| Compiled custom Decoder callbacks | 80 | Same profile/capacity matrix with original unknown-byte groups, callback order, pending expansion and reset/failure state |
| Stack-backed span integration | 4 | Encoder and Decoder share bounded stackalloc byte/char spans, preserve guards, report counts and completion |
| Original ASCII data adaptations | 232 | 58 original data rows × array/span × replacement/strict; full output, first non-ASCII offset, unknown units and untouched canaries |
| Original Runtime test methods | 11 | 111 original assertions, including partial conversion and six public Span entry tests |
| Existing UTF-8 one-shot dependencies | 7 | Exact positive calls to Count/GetBytes/GetCharCount/GetMaxByteCount/GetPreamble/two GetString signatures |

The expected-value audit checks 243 returned results independently in all three
lanes: 232 ASCII data adaptations and 11 original-test assertion counts. The
original data generators and expected-byte/string helpers from
[`ASCIIEncodingEncode.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Runtime/tests/System.Text.Encoding.Tests/ASCIIEncoding/ASCIIEncodingEncode.cs)
and [`ASCIIEncodingDecode.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Runtime/tests/System.Text.Encoding.Tests/ASCIIEncoding/ASCIIEncodingDecode.cs)
execute unchanged in the pinned .NET data program. Their four groups contain
518 valid-encode, 144 invalid-encode, 515 valid-decode and 385 invalid-decode rows.
The bounded selection retains original ordinals: 18, 18, 15 and seven rows
respectively, covering ASCII endpoints, Latin-1 endpoints, every later invalid
UTF-16 row, slices and empty data. Character-valued theory rows are transported
as their one-character strings, then integer UTF-16 units preserve lone surrogates.
The original expected helpers determine replacement output. Strict exception
unknown-unit fields are independently derived from the original inputs and the
original first-non-ASCII offset. This adapts data to Encoder/Decoder entry points;
it does not claim execution of the original EncodingHelpers or public Ascii APIs.

Original test bodies come from
[`EncoderSpanTests.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Runtime/tests/System.Text.Encoding.Tests/Encoder/EncoderSpanTests.cs),
[`DecoderSpanTests.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Runtime/tests/System.Text.Encoding.Tests/Decoder/DecoderSpanTests.cs),
ASCIIEncodingGetEncoder/GetDecoder and EncoderConvert2's three ASCII partial
methods. A compiled assertion adapter preserves array equality and counts each
original assertion once. Their 111 assertions comprise 22 Span assertions, two
factory checks and 87 assertions from the original partial-conversion helper.
The mixed ASCII/Unicode method consumes three UTF-16 units while writing one
byte, then drains two pending fallback bytes on a later Convert. Replacing that
stateful behavior with direct per-call character mapping would fail the original
expected consumed/written/completed values.

The first 14-request control had four cross-Decoder identity failures in each
variant. The adapter recreated private Encoding state for every GetDecoder call,
breaking fallback identity between fresh Decoders from the same Encoding. A
private cache keyed by the public Encoding object fixes that identity while
retaining separate Decoder/buffer state. The unchanged control inputs and the
872-request state/callback batch passed before the final official-test expansion.
The two ASCII identity requests differ only in an input strict flag that the
ASCII factory ignores; both use its default replacement strategy, so four
requests do not mean four different Encoding policies. The separate state/data
matrices explicitly assign exception fallback to exercise strict ASCII.
No shared compiler changes were required by E13.

The source audit verifies 34 compiled source hashes, nine publication artifact
hashes, 75 selected upstream UTF-16 spans (57 algorithm/wrapper, 12 original
test/helper and six data/expected-helper spans), and 21 inherited E09/E12 source
hashes. Selected source spans preserve provenance; selection alone does not claim
that every extracted overload executes. Of 83 registered private-manifest keys,
58 are directly referenced and positively invoked in both variants. Forty-eight
selected keys join 46 declaration rows, with 15 new B21 rows after overlap. The
25 uninvoked keys receive no new credit. Eight public dependencies outside the
selected types and two private scalar/exception bridges remain separate.

Seven additional actual generated controls call the unadmitted ASCII one-shot
Encoding entries. Ordinary .NET succeeds; both generated variants explicitly
reject all seven with KJS.UnsupportedMember and leave zero frames. These are
profile-diagnostic controls, excluded from the 1,122 semantic matches. The
[implementation companion](bcl-implementation-round3.md#utf-8-and-ascii-spanstate-profiles)
records the original ASCII special fast paths, typed Span composition and
factory/cache boundary. This evidence does not close ASCII one-shot APIs,
UTF-16/UTF-32, arbitrary Encoding subclasses or cloning/configuration,
public pointer entries, every fallback API or native performance.

## BCL-R3-E14: public List bulk, predicate and live storage boundaries

**Observed:** 1,275 requests in each generated variant, zero differences in
returned fields and uncaught exception types, and zero remaining EH frames.
Twelve requests in each variant have different uncaught localized messages;
both lanes report IndexOutOfRangeException for those original controls. Message
text is excluded explicitly. Caught exception categories and ParamName are
returned by the fixture, and original Throws assertions check exact exception
types. Provenance:
`b455a101b12075db95cac5c904ba4d984a549f3279247ab350ac07105ee69793`.
The publication contains four source files, 35 types, 190 bound methods and 4,298
typed nodes, using the shared compiler after the reviewed array-assignability,
constrained-equality and reference-null corrections.

| Dataset | Requests | Observations |
|---|---:|---|
| Array/list/self bulk calls | 340 | Empty/nonempty/null sources, insertion boundaries, spare/full capacity, self insertion and original enumerator state |
| Compiled ICollection callbacks | 168 | Count/CopyTo order, mutation during each callback, negative/large/misreported count, partial writes, failures, captured backing array and filter/finally state |
| Compiled noncollection enumeration | 56 | Acquisition/MoveNext/Current/Dispose order and exceptions, mutation during enumeration, partial insertion and cleanup |
| Predicate/action callbacks | 162 | Nine predicate/ForEach routes, callbacks that throw/add/clear/replace/remove, first/third/fifth-call boundaries, partial compaction and version behavior |
| Search/capacity validation | 240 | FindIndex/FindLastIndex range/null intersections, Capacity and EnsureCapacity ordering |
| CopyTo validation | 144 | Three exact overloads, source/destination/count/null intersections and partial destination observations |
| Struct copies and aliased fields | 4 | Copied value fields, shared referenced objects, matching after mutation and self bulk operations |
| Structured post-reentry state | 12 | Logical Count versus physical array length, original indexer get/set failures and captured storage |
| Constructor branches | 37 | Array/List/ICollection/enumerator/null sources, callback failures, all three constructor routes and negative/zero/positive capacities |
| Direct mutation/index boundaries | 48 | Insert/RemoveAt/Item get/set, empty/nonempty lists, invalid indices and enumerator state |
| Captured unused tail slots | 12 | Int32, String, struct with references and struct without references after RemoveAt/Clear/RemoveAll |
| Scoped ToList dependency | 2 | List copy and original null-source exception/ParamName |
| Original Runtime test invocations | 50 | Thirteen original methods through declared Int32/String test instantiations, with 164 executed original assertion calls |

The independent expectation audit checks 64 returned results in all three lanes:
50 original-test assertion-counter returns and 14 authored tail/dependency returns.
The original calls total 164; counting type and ParamName separately for the two
AssertExtensions.Throws invocations yields 166 instrumented assertion units.
These are distinct from request counts and from element comparisons inside a
single collection-equality assertion. The 12 tail expectations independently
require retained numeric/plain-struct values and cleared String/reference-struct
slots. No matching pair of unexpected exceptions is counted as a passed assertion.

Original tests come from Runtime
[`List.Generic.Tests.Remove.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Collections/tests/Generic/List/List.Generic.Tests.Remove.cs),
[`List.Generic.Tests.AddRange.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Collections/tests/Generic/List/List.Generic.Tests.AddRange.cs),
[`List.Generic.Tests.InsertRange.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Collections/tests/Generic/List/List.Generic.Tests.InsertRange.cs),
[`List.Generic.Tests.ForEach.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Collections/tests/Generic/List/List.Generic.Tests.ForEach.cs),
[`List.Generic.Tests.Find.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Collections/tests/Generic/List/List.Generic.Tests.Find.cs)
and the shared VerifyList helper. They include all/no-element RemoveAll, null
predicate/action/source checks, self-add through Where with partial mutation,
large-count overflow before allocation, ForEach value verification, search
validation and callback-driven Find/FindAll growth. Test attributes are removed;
the original bodies, assertions, nested large-count collection and VerifyList
remain intact. The upstream factory is an explicit deterministic fixture adapter
using Int32/String values and counts 0, 1 and 6. The two growth tests construct
List<Int32> inside their original bodies regardless of test-class instantiation;
their repeated requests do not establish a second element-type profile.

The earlier nine-request interface control exposed six array-recognition failures.
The shared array relation was corrected and independently checked across its own
shape/target matrix; E14 supplies separate Count/CopyTo execution evidence.
The first 1,164-request List expansion then retained 17 failures per variant.
Twelve came from a logical-length-only indexer returning an absent JS array slot
after a CopyTo callback made Count exceed capacity. One came from RemoveAt clearing
an Int32 tail that the original FindLast rereads after its callback. Original
indexer/RemoveAt bodies corrected those thirteen. The 1,269-request storage batch
then retained only four official VerifyList failures: constrained Int32.Equals
received an unboxed receiver and boxed argument. The shared equality correction
preserves exact boxed types and field virtual Equals calls; an independent null
receiver counterexample additionally required the common constrained-call null
check, while retaining Nullable null behavior. The original test body and all
1,164/1,269 prior request objects remain unchanged in the final expansion.

The source audit verifies four compiled source hashes, nine artifact hashes and
62 selected upstream UTF-16 spans: 45 algorithm/leaf spans and 17 original
test/helper/ToList spans. Thirty-five original List members and sixteen original
test/helper members are included; selection alone does not claim execution of
every extracted overload. All 45 private-manifest keys have direct static
references and positive counts in both variants. Thirty-four selected keys join
32 rows: 29 List, two Array and one scoped ToList row. After the previous AddRange
overlap, E14 adds 31 new rows. Five public dependencies outside the selected
types and six private storage bridges stay separate.

Two additional actual generated controls call ToList with an array or a compiled
noncollection enumerable. Ordinary .NET returns the expected values; both
generated variants explicitly reject these unadmitted receiver profiles with
KJS.UnsupportedMember and zero frames. They are excluded from the 1,275 semantic
matches. The [implementation companion](bcl-implementation-round3.md#list-public-bulk-predicate-and-storage-state)
records the source/owner bridge, self identity, storage and typed-leaf boundaries.
Remaining List overloads and interfaces, array rank/lower-bound/covariance cases,
general ToList, other container families, enormous allocations and native costs
are not accepted by this batch.

## BCL-R3-E15: original TimeSpan arithmetic and numeric dependencies

**Observed, within the fixture result records:** 1,729 requests, comprising 1,727
distinct type/method/argument inputs, pass in each generated variant. All native
and generated records agree field by field, and every invocation leaves zero EH
frames. Provenance:
`af09db3d47cea51fb216a6b385c97178f2cd10f261c75e46efdcd43ca2d2daa0`.
The publication contains nine source files, 37 types, 304 bound methods and 4,966
typed nodes. This first publication uses the frozen, independently reviewed
comparison/field/constant compiler candidate. The shared compiler replay below
has its own compilation and publication identity.

The observation domain includes exact ticks, component values, Double bit
patterns, comparison/equality/hash results and the original assertion counters.
Authored failure wrappers encode exception category and the ParamName classes
null/factor/divisor/other; original AssertExtensions calls check their exact
expected ParamName. These fixtures do not observe localized Exception.Message.
Complete agreement of their raw result records therefore supplies no exception
message compatibility claim.

| Dataset | Requests | Compared observations |
|---|---:|---|
| Components, totals and static/default values | 45 | Signed tick decomposition, hash, exact Double bits, TotalMilliseconds bounds and MinValue/MaxValue/Zero/default values |
| Constructors and unary/binary arithmetic | 328 | Five constructor routes, addition/subtraction, unary signs, Negate/Duration, tick endpoints and overflow |
| Comparisons, object inputs and ratios | 118 | Typed/static/operators, null/wrong-type/boxed inputs, IComparable slot and Double TimeSpan ratios |
| Integer and floating factories | 224 | Unit-specific range and NaN rules, fractional tick conversion, signed endpoints and integer boundaries |
| Multiply/divide | 585 | Both multiplication operand orders, named methods, rounding, signed zero, NaN/infinity and factor/divisor ParamName |
| Original numeric dependency bodies | 55 | 33 Round(Double) bit observations and 22 Abs(Int64) value/overflow observations |
| Original Runtime tests and data | 374 | 32 original fact requests, 226 integer-factory requests and 116 arithmetic theory-data requests |

The 374 official requests execute **665 original assertion calls** and 698
instrumented checks. Their three groups contribute 140/173, 269/269 and 256/256
respectively. The extra checks are the assertion adapter's category/parameter
checks, not extra original assertions. The 342 parameterized data expectations
are independently checked against their returned counters. The original test
and helper bodies come from pinned
[`TimeSpanTests.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Runtime/tests/System.Runtime.Tests/System/TimeSpanTests.cs):
76 included test/helper bodies, six test constants and 15 original yield data
methods executed by the native data extractor. Test metadata attributes are
removed from the compiled adaptation; original assertions and source statements
remain. Int64 and Double inputs use paired Int32 bit transport. Boxed
TimeSpan/null/string theory values retain their original kinds.

Original integer data includes opposite-sign components whose widened
intermediate values cancel into range, oversized intermediate products, exact
microsecond limits and min/max approximations. The original
FromMilliseconds_Int_ShouldCreate body also constructs three captured-field
expression trees. Those statements remain intact. They exercise expression
construction; the test does not compile or invoke the represented lambdas.
Actual compiled expression behavior has its separate language experiments.

The initial 82-request batch exposed 29 differences, including signed stack
comparison, static-field address policy and missing numeric dependency bodies.
The later 1,613-request batch retained nine original expression-construction
failures. The compiler corrections preserve signed/unsigned CLI comparisons,
exact field-policy access, caller generic context in field handles and the
original captured-field expression construction. Independent controls also
found and corrected nullable comparison, approximate canonical field-owner and
constant snapshot/cache timing defects before this full run. Original controls
and failed artifacts remain retained. A first 1,729-request invocation omitted
the inherited BCL bindings and failed two interpolated diagnostic-message
dependencies; restoring the original two-binding configuration resolved that
runner error without changing the source or expected observations.

The later shared-composition replay has provenance
`c43441bebdbcfc3375a5b47aa8bc95b7bb0b67903d2cd129f27a840d56c35bd0`
and runtime SHA
`d3ac68d1bfbf374d8a312bb5bac83232969f6798eed04dfaf47b87355e0a3e1f`.
It freshly compiles the same nine source files with the original two binding
manifests, then executes the same 1,729 requests against the newly emitted .NET
PE and both generated variants. All complete fixture records agree, each
invocation leaves zero frames, and the source hashes, binding hashes, request
bytes, 71 admitted binding call counts and three field call counts are unchanged.
The fresh publication gate passes after lossless compression of intermediate
AST/maps that are outside the nine sealed artifact files. The original private
publication, binding-omission failure and reports remain separate and preserved.
This is a second compiler-composition gate for the same inputs and member set;
it adds no distinct cases, original assertions or declaration rows.

The source audit verifies six upstream files and 314 selected UTF-16 spans. The
included algorithm/dependency count is 130 original members: 112 TimeSpan and 18
numeric dependencies. All 71 private-manifest keys have positive calls in both
variants. **69 direct keys join 69 declaration rows**: 64 B17 TimeSpan, two B02
Int64, two B03 Math and one existing B01 argument-exception constructor. The
previous exception-row overlap leaves 68 new rows. The cumulative round-three
join becomes 349 exact keys sharing 345 rows.

TimeSpan.Equals(Object) and GetHashCode are reached through exact Object virtual
slots, with 252 and 68 calls per variant. They remain outside the direct MethodRef
row total. Zero, MinValue and MaxValue have real field references and 12, 17 and
17 exact type-policy reads per variant; those field observations are likewise
separate. The inherited interpolation helper supplies original test-message
construction and is not new numeric-formatting evidence.

The [implementation companion](bcl-implementation-round3.md#timespan-arithmetic-and-original-dependency-bodies)
records the original two-word Int128 and scalar BigMul closure, rounding bodies,
typed tick carrier and source/license adaptations. Arithmetic uses bounded
fixed-width operations; no native allocation or timing equivalence is claimed.
Remaining TimeSpan parsing/formatting/provider/span/UTF-8 APIs and interfaces,
general public Int128, DateTime/DateOnly/TimeOnly/DateTimeOffset, calendars and
timezone behavior remain separate required work.
