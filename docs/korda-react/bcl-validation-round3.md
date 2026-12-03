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

E16's Dictionary publication is an independently reviewed private composition of
the audited memory-view and primitive-hash deltas. Its positive result does not
relabel the frozen shared provider or earlier publications as freshly rerun.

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

## BCL-R3-E16: original Dictionary bodies and dependency closure

**Observed:** 19 real C# source files, 89 types, 502 methods and 9,296 typed IR
nodes; **434 distinct requests** executed against the emitted .NET PE and both
ordinary/optimized JavaScript variants. All 434 native and generated records are
result records and agree in full, with zero residual managed frames after every
invocation. No normalization or matching unexpected exception is counted as a
positive result. This comparison covers the observations made by the fixture;
localized exception messages are not observed or claimed compatible.

This is an independently reviewed **private composition**, combining the separately
reviewed live typed-memory-view and primitive-hash deltas with exact Dictionary and
dependency bindings. The frozen shared compiler/providers were not changed or
freshly rerun by this experiment. Primitive-hash v1 retains its separate result of
191 positive requests out of 192: the remaining default ValueType hash case is not
accepted by the Dictionary result. The private NaN collection-comparer repair is
not part of this composition.

### Original bodies, tests and actual observations

Runtime authority remains
[`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`](https://github.com/dotnet/runtime/tree/deae2e32bf0e018e09d64597b7c59b62b73bb3ce),
MIT. The source audit checks **32 complete upstream files and 322 BOM-aware UTF-16
spans**. It independently reruns the existing extraction/adaptation scripts in
isolated destinations and reproduces all fourteen original algorithm/fixture
source files plus the official-test source, requests and expectations exactly.
The 206 selected algorithm member records include fields and nested declarations;
they are neither 206 executed methods nor the separate 206-type selected BCL scope.

The compiled source includes the selected original Dictionary constructors,
FindValue/TryInsert/Resize/CopyEntries/Remove, views and enumerators, HashHelpers,
KeyValuePair/DictionaryEntry, empty enumerators and string-comparer/hash dependencies.
It retains unsigned bucket selection, free-list encoding, typed copies, source
callback order and ordinary resize/version behavior. The
[implementation companion](bcl-implementation-round3.md#16-original-dictionary-bodies-and-exact-public-facades)
maps every directly joined signature to its original body, dependencies and actual
fixture group. Source extraction, facade registration and a positive call are
recorded separately from unexecuted branches.

| Request group | Requests | Actual scope and independent expectations |
|---|---:|---|
| Original authored Dictionary controls | 52 | Int32 default/custom constant-collision keys; enumeration mutations; live views; array/exact-Dictionary/enumerable/List copy; default/ordinal/ignore-case strings; nongeneric wrong/null arguments |
| Original Runtime test invocations | 194 | 57 original methods and one original helper type; 4,648 original assertion calls and 4,674 instrumented checks, including exception type/ParamName, capacity, order, comparer and mutation assertions |
| Authored assertion canary | 1 | Four deliberately false assertions return four failures, proving that the test adapter does not silently accept its assertions |
| Char formatting routes | 102 | Seventeen UTF-16 units through direct, boxed Object, generic, constrained, null-format IFormattable and ignored-format/provider paths; provider access would throw |
| Invariant Int32 formatting and parsing | 58 | 36 null/empty-format signed-boundary requests and 22 parsing requests covering null, limits, overflow, whitespace, trailing NUL and malformed input |
| Contains dependencies | 24 | Array/yield/custom-ICollection/null sources, string/null values, short-circuit callback counts and enumerator disposal |
| Process width and duplicate-key formatting callbacks | 3 | Explicit Linux x64/native-integer width; original Dictionary formatting callback order and callback failure |

The 187 added dependency requests have **141 independently specified literal
expectations**, all matched by .NET and both generated variants. The remaining
requests compare complete source-produced observations. The original Dictionary
test bodies come from the pinned
[`System.Collections/tests/Generic/Dictionary`](https://github.com/dotnet/runtime/tree/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Collections/tests/Generic/Dictionary)
test family. The selection contains 36 generic, nine nongeneric, six standalone,
two key-view, one key-copy, two value-view and one value-copy methods. Original
collection sizes 0/1/75 and insertion sizes 10/1000 are retained; the million-entry
row is excluded. Deterministic test-base key factories are authored adapters and
are not credited as original test bodies.

Five originally excluded methods remain unexecuted: the unannotated growing
DictResized_CapacityChanged case, ContainsValue_Present, the two IReadOnly view
cases requiring further LINQ closure, and TrimExcessBulk requiring Random.Shuffle.
Implementing a Contains dependency for another test does not retroactively execute
the omitted ContainsValue_Present method.

Original two-parameter Enumerable.Contains/ContainsIterate and Iterator.Contains
bodies supply the new terminal path. The array ICollection.Contains dependency
uses the original scalar EqualityComparer.IndexOf loop with a static receiver
adaptation; custom collection implementations still receive real virtual calls.
Char.ToString returns one UTF-16 code unit and its exact Object slot is preserved.
Char's original IFormattable rule ignores both format and provider. The boxed Int32
format dependency admits only null/empty format with a null provider under the
invariant profile; other formats/providers are explicitly outside the adapter.
Int32.Parse(String) reuses the previously audited invariant Integer grammar.
Environment.Is64BitProcess and IntPtr.Size reflect the declared 64-bit target,
not the host JavaScript Number representation.

### Preserved failures and dependency repairs

| Frozen stage | Requests | Differences per variant | Cause and retained consequence |
|---|---:|---:|---|
| Original admission | 52 | 31 | 24 constrained primitive Object.GetHashCode failures plus six missing exact String.Equals comparison bindings and one List ICollection policy configuration gap |
| First private composition | 247 | 17 | Six IFormattable, six Enumerable.Contains, two process-width and two Int32.Parse dependencies; one original Cyrillic ignore-case test exposed Char.ToString returning decimal digits instead of a character |
| Expanded dependency candidate | 434 | 151 | 94 authored helper API-name errors (`rt.string` instead of `managedString`), 51 concrete Char virtual-slot failures, five array Contains slots and one IntPtr.Size getter |
| Final private v3 | 434 | 0 | Exact dependencies and concrete virtual routing repaired; all prior source/request/expected observations remain unchanged, with one added original array-search source file |

The full earlier PE/source/provider/request/results remain retained. The 51 virtual
failures show why a passing direct Char leaf was insufficient. The source-defined
formatting callbacks and original Cyrillic test were not rewritten to conceal that
dispatch problem. The final 19-source publication retains the previous eighteen
source files byte for byte and the same 434-request file.

### Publication, exact join and independent review

The private publication provenance is
`a3db4a9d8f658f8550c088534723cb47ac6d6cdd9e5ae5ae3000df47534bba1d`;
the native PE is
`c1ab59cdb1cdffed590d5d27dfae71bd66eb3371a4aadcfa62bef50ce1cf42d7`.
Its runtime and memory revisions are respectively
`49eecceb5e27cb48b5d452db5eba405d9d854b48542013133077f482a8769112`
and `47c92e155878bb32b5a647cf85d84d7f7144947556d98536f5b29ba267adf7c9`.
An explicitly recorded output-only writer gzip-stores unsealed AST/maps and verifies
byte-exact restoration; the nine sealed publication artifacts retain their ordinary
format. This storage adaptation changes no import, lowering or generated function.
Three fresh publication gates pass around the native and generated executions.

**60 exact directly referenced and positively invoked binding keys join 59 selected
declaration rows.** Their overlap with the prior 349-key/345-row record adds 53 keys
and 52 rows, yielding **402 keys / 397 rows**. The original declaration, accessor,
strategy and dependency columns are unchanged; only evidence markers are added.
The old exact-join audit and its prior snapshot remain immutable, and the formal
update has a separate versioned audit.

Twenty-six additional selected concrete keys are observed only through exact
virtual slots and receive no direct row marker. Seventeen public dependency keys
outside the selected type inventory (thirteen direct and four slot-only), four
direct private storage/entropy/casing keys and 271 distinct generated trace keys
are separate quantities. The registered ReadUnaligned dependency has zero calls
in this 434-request publication. Its actual fixed-seed hash evidence belongs to the
separate 124-request memory/hash lane and is not added here.

The coordinator independently executes the native PE and both generated variants,
checks all 434 full records and per-invocation frame states, repeats all source-file/
UTF-16/reconstruction checks, recomputes original assertions and independently
joins exact members to the selected rows. The independent review SHA is
`2bdbc185ab374ac07ed5653c2ac5cfb6cfc8365a213081b142d97d8704800b3d`.
The frozen source audit is
`e171a2b543071dcbd6564096929930129d321d6854100ec83b9a2415f2d76a31`
and the exact-member audit is
`6ad24032ffaab8238455b64d0b3da76be1d05ac495075dd0f8fb1ba6f8560fc4`.

In this original 434-request publication, randomized rehash at the collision
threshold was unexecuted; selected source and entropy initialization did not
establish that transition. The independently accepted continuation below supplies
24 authored controls for the natural threshold transition. Alternate-key,
serialization and Dictionary CollectionsMarshal ref-return APIs, default ValueType
hash, Char/Half comparer-versus-key-hash consistency, other untested closed generic
types and general culture/formatting remain open. This bounded private result does
not accept the whole Dictionary type, the 11,076-declaration BCL scope or a product
implementation.
The separately identified [composed-core follow-up](#frozen-composed-core-follow-up-for-e16e17-and-nan-guards)
imports this original PE afresh and records its own provider/closure identity.


### E16 continuation: natural collision-threshold randomized rehash

**Independently accepted execution:** 24 authored public-C# controls match the real
.NET PE and both generated variants in complete 32-field records, with zero
differences and zero EH frames after every invocation. The independent review is
`4d998feb109893e47968c3ef5e292533dc2142b81237e59b872b169ce92ae7fa`.
It repeats all 24 native/two-JS controls and all 216 native/two-source hash checks,
and independently derives every expected field. This is additional branch evidence
under E16. It adds no public-member credit, original-test count or declaration row.

The preceding 434-request publication did not execute this transition. The retained
preparation had 24 successful native-only controls and no emitted/executed generated
Dictionary control. The new publication compiles and executes the real source path;
it needs no new compiler, provider or algorithm repair. Neither the earlier missing
execution nor E16's earlier failure ledger is rewritten as a passing result.

| Evidence quantity | Actual observation and limit |
|---|---|
| C# publication | 14 source files, 43 types, 254 methods and 5,080 typed instructions |
| Prior algorithm sources | 13 original E16 source files are byte-identical; one authored public-call/observation fixture is added |
| Dictionary controls | 3 comparer modes × 4 insertion counts × 2 free-list states = 24 distinct argument tuples |
| Collision-input verification | 216 distinct strings, checked through actual private Runtime hash methods natively and through both newly generated original hash bodies; zero differences |
| Threshold transition | Twelve controls at 100/101 inserts never switch; twelve controls at 102/108 switch on insertion 102 |
| Original-body replacement audit | 151 exact keys in the private Dictionary/hash/comparer algorithm families have no replacement binding; this is not 151 executed methods or public members |
| Explicit boundaries | Five existing private storage/entropy/casing boundaries plus one new read-only ReadState observer; no original Dictionary/comparer/Marvin algorithm is shadowed |
| Closure audit | All 36 actual module dependencies and exact binding/dependency hashes are recomputed; no legacy compiler dependency remains |
| Frozen implementation | All 38 audited composed compiler/host/provider files remain unchanged |

Runtime authority remains `deae2e32bf0e018e09d64597b7c59b62b73bb3ce` (MIT).
`Dictionary.TryInsert` counts traversed bucket-chain entries and, after inserting,
calls `Resize(entries.Length, true)` when `collisionCount > 100` and the comparer
is the original NonRandomizedStringEqualityComparer. The selected original
`Resize(Int32,Boolean)` replaces that internal comparer, recomputes live-entry
hashes and rebuilds buckets. The exact source and host boundaries are explained
in the [implementation continuation](bcl-implementation-round3.md#natural-collision-threshold-rehash-and-read-only-evidence-boundary).

#### Complete input reconstruction

Construct the two ordered key arrays using the pinned original nonrandomized hash
functions, not a handwritten substitute or a process-randomized public String hash.
Enumerate nonnegative integers i in increasing order, using invariant decimal text:

| Dataset | Candidate string | Hash function | Retention rule and endpoint |
|---|---|---|---|
| Ordinal | `"collision-" + i` | String.GetNonRandomizedHashCode | Retain the first 108 candidates with `(UInt32)hash % 197 == 0`; examine i=0..19996, from collision-229 through collision-19996 |
| Unicode ignore-case | `"ёж-" + i` | String.GetNonRandomizedHashCodeOrdinalIgnoreCase | Retain the first 108 candidates with `(UInt32)hash % 197 == 0`; examine i=0..23259, from ёж-953 through ёж-23259 |

The 216 checks independently call the native Runtime methods using an exact private
hash probe and compare both generated original source implementations, including the
unsigned modulo result and zero remaining frames. These are input-construction
checks, not 216 additional Dictionary scenarios. All 108 full 32-bit hashes are
distinct within each dataset. Their shared bucket is zero. Same-bucket collisions
suffice for the actual TryInsert counter; this is not an equal-full-hash corpus.

A request supplies keys, lookupKeys, seedKeys, mode, n and holes to the same real C#
fixture. Modes 0/1 use the ordinal dataset with EqualityComparer<String>.Default /
StringComparer.Ordinal respectively. Mode 2 uses the Unicode dataset with
StringComparer.OrdinalIgnoreCase; lookupKeys replaces its lowercase `ёж-` prefix
with uppercase `ЁЖ-`. Other modes use unchanged lookup keys. seedKeys is the ordered
array `"seed-0"` through `"seed-149"`. Cross each mode with n in 100, 101, 102, 108
and holes=false/true. Request IDs are `mode{mode}-count{n}-holes{0-or-1}`.

For each request, create `Dictionary<String,Int32>(197, comparer)` and read its
initial capacity and internal randomized/nonrandomized flag. If holes=true, Add
all 150 seed keys with values `-i`, then Remove them in the same order, checking that
every removal succeeds. Those are public calls: used count remains 150 and free
count becomes 150. Do not write entries, comparer, count, free count or bucket state.

Add keys[0..n-1] in order with values 1..n. After each Add, read the actual internal
comparer flag and retain the first nonzero transition index. Then record internal
used/free counts and public count/capacity. Lookup every corresponding lookupKey
using TryGetValue; missing keys raise a fixture failure. Accumulate
`sum((i+1)*foundValue)`. Enumerate real KeyValuePairs in order and accumulate
`unchecked(Int32 checksum*31 + pair.Value)`, starting at zero. Compare the public
Comparer by ReferenceEquals with the original comparer object.

Next call EnsureCapacity(500), repeat the state/lookup observations, call TrimExcess,
and repeat them again. Remove lookupKeys[0] with its real out value, TryAdd keys[0]
with value 999, read the indexer through lookupKeys[0], and repeat count, comparer,
lookup and enumeration observations. Finally TryGetValue the absent literal
`"this-key-was-never-inserted"` and record its Boolean and out value. Only these
public operations mutate the dictionary; the observer reads state after them.

#### Exact 32-field result contract

The following indices are zero-based. Let r be 1 when n>=102 and 0 otherwise;
let u be 150 when holes=true and n otherwise; let f be 150-n when holes=true and
0 otherwise. Let S=`n*(n+1)*(2*n+1)/6`. Let O be `[n,...,1]` when holes=true and
`[1,...,n]` otherwise. Define C(O) as the signed unchecked Int32 fold
`acc = acc*31 + value`. O' replaces the value 1 in O with 999. These formulas are
independent literal expectations, also checked against the native records.

| Index | Observation | Required value |
|---:|---|---|
| 0 | Initial public Capacity | 197 |
| 1 | Initial internal randomized flag | 0 |
| 2 | First insertion that switches the internal comparer | 102 when r=1; otherwise 0 |
| 3 | Randomized flag after inserts | r |
| 4 | Internal used count after inserts | u |
| 5 | Internal free count after inserts | f |
| 6 | Public Count after inserts | n |
| 7 | Public Capacity after inserts | 197 |
| 8 | Weighted lookup checksum after inserts | S |
| 9 | Enumeration checksum after inserts | C(O) |
| 10 | Public Comparer retains original object identity | 1 |
| 11 | EnsureCapacity(500) result | 521 |
| 12 | Randomized flag after growth | r |
| 13 | Internal used count after growth | u |
| 14 | Internal free count after growth | f |
| 15 | Weighted lookup checksum after growth | S |
| 16 | Capacity after TrimExcess | 107 for n=100/101/102; 131 for n=108 |
| 17 | Randomized flag after trim | r |
| 18 | Internal used count after trim | n |
| 19 | Internal free count after trim | 0 |
| 20 | Weighted lookup checksum after trim | S |
| 21 | Remove(lookupKeys[0], out value) succeeds | 1 |
| 22 | Removed out value | 1 |
| 23 | TryAdd(keys[0],999) succeeds | 1 |
| 24 | Subsequent indexer value through lookupKeys[0] | 999 |
| 25 | Final public Count | n |
| 26 | Final internal randomized flag | r |
| 27 | Final public Comparer retains original object identity | 1 |
| 28 | Final weighted lookup checksum | S+998 |
| 29 | Final enumeration checksum | C(O') |
| 30 | Absent-key TryGetValue succeeds | 0 |
| 31 | Absent-key out value | 0 |

Compare the complete native/generated record, including array/type representation
and request identity, rather than comparing only a transition Boolean. With holes,
the reused entry slots enumerate in descending inserted-value order; growth and
trim preserve that observable order. Live-entry rehash must skip free entries even
though `_count` is 150 and public Count is smaller.

#### Source, observation and entropy audit

The 13 unchanged files are DictionaryAlgorithms, HashHelpers, NonRandomizedStringComparer,
RandomizedStringComparer, StringHashAlgorithms, MarvinAlgorithms, Utf16Utility,
OrdinalComparers, PairAlgorithms, EmptyEnumerators, ThrowHelper, StorageAdapters and
CollectionsStorage. Six unrelated E16 fixture/dependency files are omitted from
this smaller publication; their previous observations remain at their own publication.
The new control does not execute or reattribute the 57 original E16 test methods.

The native ReadState uses reflection only to read `_comparer`, `_count` and
`_freeCount`. Its exact generated-side private observation binding validates the
Dictionary<String,Int32> facade and owned original instance, reads those fields and
classifies the actual internal comparer type. It writes only a newly allocated
result array. It neither supplies lookup/enumeration answers nor changes the
internal state. This adapter is evidence instrumentation, not a public reflection
implementation or an admitted general Dictionary helper.

The full compiled-method/binding intersection has six keys: the new ReadState and
five preceding adapters, CollectionsStorage.Items/Size, HashStorage.NextSeed and
Ordinal.CompareIgnoreCase/ToUpperOrdinal. All 151 audited private algorithm-family
keys remain generated. Both variants record these positive calls:

| Exact source/dependency path | Calls per variant |
|---|---:|
| NonRandomizedStringEqualityComparer.GetRandomizedEqualityComparer | 8 |
| NonRandomizedStringEqualityComparer.OrdinalIgnoreCaseComparer.GetRandomizedEqualityComparer | 4 |
| RandomizedStringEqualityComparer.Create | 12 |
| RandomizedStringEqualityComparer.OrdinalComparer.GetHashCode | 4,232 |
| RandomizedStringEqualityComparer.OrdinalIgnoreCaseComparer.GetHashCode | 2,116 |
| Marvin.ComputeHash32OrdinalIgnoreCaseSlow | 2,112 |
| Unsafe.ReadUnaligned<UInt32>(ref Byte) exact primitive dependency | 45,512 |
| HashStorage.NextSeed exact entropy boundary | 13 |

The first six rows are original generated C# bodies. ReadUnaligned is the already
present exact primitive adapter, which had zero calls in the original 434-request
E16 publication. Its positive count here is branch/dependency evidence and does not
retroactively add calls to the earlier report or create a public-member row.

The entropy adapter calls Node `crypto.randomBytes(8)` and reads one little-endian
UInt64; it does not use a fixed test seed. The original randomized-comparer constructor
splits that value into p0/p1, and original generated Marvin bodies perform the hash
mixing. The 13 calls consist of one HashStorage static seed plus twelve real
randomized-comparer creations. Independent processes may obtain different seeds
while every recorded dictionary observation still agrees. This establishes the
algorithm/state behavior with an explicit Node host dependency; it does not measure
entropy quality/security or establish a browser entropy adapter.

#### Publication, replay scope and remaining boundaries

The owner checkpoint is
`6c0132c889d151baa5535dc2047d8f5cf380941086eae0475e4b1ee070aae2bd`;
publication provenance is
`223ffffa8f62ea6aa7d7de7c71b2371135dbb42c689dfec52d0e0e2425f048ed`;
the native PE is
`baf9299a17a70e2853db40427d6ba81d4b404d9f00caffbbb58dabf89e0307ad`.
The unchanged request and collision-data digests are respectively
`26f1c4332a4216301c345a10d57ec840cfba4b3c9f0106cb340c630fc57acf6c`
and `03b14ea02d96a4231e2481f107beac45961bf86ac6b5a39b5612d9edcc2a7f43`.

The independent reviewer executes the sealed PE and both generated variants,
derives all 32 expected fields for every input, verifies the 216 native/generated
hash values and each dataset's 108 distinct full hashes, and recomputes the complete
36-module closure. The review checks all thirteen inherited source identities,
normalizes TryInsert/Resize/GetBucket against the pinned Runtime bodies, excludes
replacement bindings for all 151 audited private algorithm keys and verifies all
38 frozen core/host/provider files before and after execution. The review does not
perform another fresh source compilation or rerun the prior 434 requests. Its
actual execution, source and closure checks support this bounded acceptance;
the reconstruction specification below is not a claim of an additional rebuild.

Rebuild the 13 unchanged algorithm/dependency files plus the public control through
Roslyn Emit and the frozen composed compiler, with the existing exact Dictionary
facade/storage/primitive/casing manifests and the separately labeled ReadState
observation. Run all 24 requests against that PE and both generated outputs;
check the 32 fields, literal expectations, original-body calls and per-request EH
state. Independently verify all 216 source hash values and the unsigned bucket
condition. Verify source/provider/publication hashes before execution, after it
and at sealing; a stale or incomplete publication cannot supply a passing report.

There was no core, provider or original-algorithm change. The sole new exact private
key occurs only in this control fixture, so the recently completed 434-request
composed E16 replay remains the relevant unchanged-dependency regression evidence;
it is not counted as an additional execution of 434 requests here. Public member
credit remains the existing 460-key/455-row named-publication join.

The pinned official source anchor
[`HashCollisionScenarios/OutOfBoundsRegression.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Collections/tests/Generic/Dictionary/HashCollisionScenarios/OutOfBoundsRegression.cs)
contains ComparerImplementations_Dictionary_WithWellKnownStringComparers,
GenerateCollidingStrings and the large OutOfBoundsRegression input sequence.
Those methods were inspected, not executed by these 24 authored controls. Full
official collision tests, alternate lookup, serialization and the large InputData
suite remain unexecuted, as do unselected comparer/type/host branches. This bounded
continuation is not whole Dictionary acceptance or product implementation authority.

## BCL-R3-E17: Original Queue/Stack bodies and enumeration dependencies

The sealed private candidate executes **412 distinct real-C# requests** on the
same native PE and ordinary/optimized generated JavaScript. Each variant matches
all 412 complete fixture records and leaves **zero EH frames after every request**.
The independent reviewer also reconstructs the original source/test selection,
recompiles into an empty destination, obtains byte-identical decoded/bound/lowered
modules and both generated files, and executes the new PE against all 412 inputs.
This is bounded Queue/Stack and dependency evidence on a private provider
composition. Its original publication remains distinct from the separately sealed
composed-core follow-up below.

| Request group | Distinct requests | What actually executes |
|---|---:|---|
| Initial authored Queue/Stack scenarios | 25 | Five operation/identity/version scenarios at seeds -2, 0, 1, 123 and 999 |
| Retained source dependency controls | 52 | Array.Resize null/size/alias/struct/reference cases and Int32/null argument guards |
| Original Runtime tests | 256 | 60 original test methods, 30 per collection, at the exact arguments below for both Int32 and String |
| Authored assertion canary | 1 | Four deliberately failing assertions must be caught by the strict assertion adapter |
| Added enumeration/search/callback controls | 78 | Exact interface dispatch, empty singleton, span-storage identity, validation order and disposal observations |
| Total | **412** | 334 previous requests remain an unchanged prefix; 78 controls are appended |

The 256 original-test requests execute **3,118 assertion calls / 3,134 checks**.
The strict assertion shell checks actual scalar or sequence values, exact exception
type and requested ParamName; successful return alone is insufficient. The 257
native counter records, including the separate canary, are independently verified.
Assertions thrown and caught inside a successful fixture are not reported as
additional top-level exception requests. All 412 top-level records are results.

### Source lineage and preserved failures

Source authority is Runtime
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`, MIT. Original bodies come from
`System.Private.CoreLib/src/System/Collections/Generic/Queue.cs`,
`System.Collections/src/System/Collections/Generic/Stack.cs`,
`Common/src/System/Collections/Generic/EnumerableHelpers.cs`, and
`System.Private.CoreLib/src/System/Array.Enumerators.cs` and `ThrowHelper.cs`.
The dependency source map and necessary scalar/storage adaptations are specified
in [E17's implementation section](bcl-implementation-round3.md#17-original-queuestack-bodies-and-exact-enumeration-slots).
The test authority is `System.Collections/tests/Generic/Queue/Queue.Generic.Tests.cs`
and `System.Collections/tests/Generic/Stack/Stack.Generic.Tests.cs` at that pin.
All paths are relative to Runtime `src/libraries/`.

The source extraction uses Roslyn symbol selection and hashed UTF-16 source spans.
Namespace relocation, debugger metadata removal and resource/primitive boundaries
are recorded transformations. The final publication preserves all nine preceding
source files byte for byte: Queue, Stack, EnumerableHelpers, EmptyEnumerators,
ThrowHelper, the two original dependency files, the authored initial scenarios and
the selected official tests. Six added files provide List algorithms/storage,
ToList, scalar array searches, bounded LINQ dependencies, the empty/array enumeration
factory and new controls. Its 15-source compilation contains 53 types, 329 methods
and 6,885 typed instructions. These are publication counts, not public coverage.

The original four `GenericQueueFactory`/`GenericStackFactory` bodies and all 60
selected test bodies remain unchanged. `CreateT`, inherited data construction,
`AddToCollection`, the assertion shell and request dispatcher are authored adapters.
`CreateT(seed)` returns the Int32 seed or String `"v" + seed`; fixture lists use
successive seeds from 9600. `AddToCollection` uses the public Count/Contains and
Enqueue/Push operations. None of those adapters is counted as an original test.

| Frozen stage | Requests | Differences per variant | Finding and repair |
|---|---:|---:|---|
| Initial operation fixture before dependency closure | 25 | Dependencies incomplete | Original source bodies require Resize, argument guards and exact primitive/interface operations; adding those dependencies makes all 25 pass |
| Covariant Resize controls before the recorded v4 repair | 77 | 4 | `object[]` access over actual `string[]` storage was rejected by exact-element comparison; the checked raw-move boundary now distinguishes storage type, access type and destination type |
| Original-test candidate v5b | 334 | 136 | ToList 68, List(IEnumerable) 24, nongeneric IEnumerable 18, direct helper enumeration bypassing type-policy slots 16, Array.IndexOf 6 and LastIndexOf 4 |
| First resumed dependency composition | 334 | 26 | SequenceEqual 12, span SequenceEqual 6, List.Remove 4 and ElementAt 4 still lack exact dependencies |
| Completed original-test dependency composition | 334 | 0 | Compiled scalar/source dependencies and exact virtual interface calls close those selected paths |
| Added control candidate | 410 | 1 | Empty List generic-interface Current incorrectly returned default(T) from an ordinary carrier enumerator |
| Sealed candidate with two singleton controls | 412 | 0 | Empty List/array interface enumeration uses the generated original per-T SZGenericArrayEnumerator.Empty; invalid Current, identity and post-mutation behavior match native |

The failure records remain retained. The fix does not alter the Queue/Stack test
bodies or expected records. All 22 compiler/runtime/host files audited against the
preceding private compiler are unchanged. The bridge uses the existing virtual
resolver and type policies; it adds no second dispatch engine. All 66 compiled
private Queue/Stack members remain unshadowed by JavaScript bindings. The 56 public
Queue/Stack facade registrations invoke the renamed original source bodies; a
registration is not a claim that every registered signature was called.

### Reconstructing the selected original test requests

For each exact method in the following table, retain its upstream body and execute
every listed argument tuple twice: once with T=Int32 and once with T=String.
`()` means no arguments; `sizes` means `(0)`, `(1)`, `(75)`. The original InlineData
values are retained. This produces 128 argument tuples and therefore 256 requests.
The original factory seed rule `count * 34` is preserved. Use real public Queue,
Stack, Array, List and Enumerable calls in the caller; redirect only the generated
side's exact facade mappings to the compiled source bodies.

| Family | Exact original method | Arguments per closed type |
|---|---|---|
| Queue | `Queue_Generic_Constructor_IEnumerable_Null_ThrowsArgumentNullException` | () |
| Queue | `Queue_Generic_Constructor_int` | sizes |
| Queue | `Queue_Generic_Constructor_int_Negative_ThrowsArgumentOutOfRangeException` | () |
| Queue | `Queue_CreateWithCapacity_EqualsCapacityProperty` | (1); (100) |
| Queue | `Queue_Generic_Dequeue_AllElements` | sizes |
| Queue | `Queue_Generic_Dequeue_OnEmptyQueue_ThrowsInvalidOperationException` | () |
| Queue | `Queue_Generic_EnqueueAndDequeue` | (0, 5); (1, 1); (3, 100) |
| Queue | `Queue_Generic_ToArray` | sizes |
| Queue | `Queue_Generic_ToArray_NonWrappedQueue` | sizes |
| Queue | `Queue_Generic_Peek_AllElements` | sizes |
| Queue | `Queue_Generic_Peek_OnEmptyQueue_ThrowsInvalidOperationException` | () |
| Queue | `Queue_TrimAccessWithInvalidArg_ThrowOutOfRange` | (1, -1); (2, 1) |
| Queue | `Queue_TrimAccessCurrentCount_ReducesToCount` | () |
| Queue | `Queue_Generic_TrimExcess_OnValidQueueThatHasntBeenRemovedFrom` | sizes |
| Queue | `Queue_Generic_TrimExcess_Repeatedly` | sizes |
| Queue | `Queue_Generic_TrimExcess_AfterRemovingOneElement` | sizes |
| Queue | `Queue_Generic_TrimExcess_AfterClearingAndAddingSomeElementsBack` | sizes |
| Queue | `Queue_Generic_TrimExcess_AfterClearingAndAddingAllElementsBack` | sizes |
| Queue | `Queue_Generic_TryDequeue_AllElements` | sizes |
| Queue | `Queue_Generic_TryDequeue_EmptyQueue_ReturnsFalse` | () |
| Queue | `Queue_Generic_TryPeek_AllElements` | sizes |
| Queue | `Queue_Generic_TryPeek_EmptyQueue_ReturnsFalse` | () |
| Queue | `Queue_Generic_EnsureCapacity_RequestingLargerCapacity_DoesInvalidateEnumeration` | sizes |
| Queue | `Queue_Generic_EnsureCapacity_NotInitialized_RequestedZero_ReturnsZero` | () |
| Queue | `Queue_Generic_EnsureCapacity_NegativeCapacityRequested_Throws` | () |
| Queue | `Queue_Generic_EnsureCapacity_RequestedCapacitySmallerThanOrEqualToCurrent_CapacityUnchanged` | (5) |
| Queue | `Queue_Generic_EnsureCapacity_RequestedCapacitySmallerThanOrEqualToCount_CapacityUnchanged` | sizes |
| Queue | `Queue_Generic_EnsureCapacity_CapacityIsAtLeastTheRequested` | (0); (1); (5) |
| Queue | `Queue_Generic_EnsureCapacity_RequestingLargerCapacity_DoesNotImpactQueueContent` | sizes |
| Queue | `QueueResized_CapacityUpdates` | () |
| Stack | `Stack_Generic_Constructor_InitialValues` | () |
| Stack | `Stack_Generic_Constructor_IEnumerable_Null_ThrowsArgumentNullException` | () |
| Stack | `Stack_Generic_Constructor_int` | sizes |
| Stack | `Stack_Generic_Constructor_int_Negative_ThrowsArgumentOutOfRangeException` | () |
| Stack | `Stack_CreateWithCapacity_EqualsCapacityProperty` | (1); (100) |
| Stack | `Stack_Generic_Pop_AllElements` | sizes |
| Stack | `Stack_Generic_Pop_OnEmptyStack_ThrowsInvalidOperationException` | () |
| Stack | `Stack_Generic_ToArray` | sizes |
| Stack | `Stack_Generic_Peek_AllElements` | sizes |
| Stack | `Stack_Generic_Peek_OnEmptyStack_ThrowsInvalidOperationException` | () |
| Stack | `Stack_TrimAccessWithInvalidArg_ThrowOutOfRange` | (1, -1); (2, 1) |
| Stack | `Stack_TrimAccessCurrentCount_DoesNothing` | () |
| Stack | `Stack_Generic_TrimExcess_OnValidStackThatHasntBeenRemovedFrom` | sizes |
| Stack | `Stack_Generic_TrimExcess_Repeatedly` | sizes |
| Stack | `Stack_Generic_TrimExcess_AfterRemovingOneElement` | sizes |
| Stack | `Stack_Generic_TrimExcess_AfterClearingAndAddingSomeElementsBack` | sizes |
| Stack | `Stack_Generic_TrimExcess_AfterClearingAndAddingAllElementsBack` | sizes |
| Stack | `Stack_Generic_TrimExcess_DoesNotInvalidateEnumeration` | () |
| Stack | `Stack_Generic_TryPop_AllElements` | sizes |
| Stack | `Stack_Generic_TryPop_EmptyStack_ReturnsFalse` | () |
| Stack | `Stack_Generic_TryPeek_AllElements` | sizes |
| Stack | `Stack_Generic_TryPeek_EmptyStack_ReturnsFalse` | () |
| Stack | `Stack_Generic_EnsureCapacity_RequestingLargerCapacity_DoesNotInvalidateEnumeration` | sizes |
| Stack | `Stack_Generic_EnsureCapacity_NotInitialized_RequestedZero_ReturnsZero` | () |
| Stack | `Stack_Generic_EnsureCapacity_NegativeCapacityRequested_Throws` | () |
| Stack | `Stack_Generic_EnsureCapacity_RequestedCapacitySmallerThanOrEqualToCurrent_CapacityUnchanged` | (5) |
| Stack | `Stack_Generic_EnsureCapacity_RequestedCapacitySmallerThanOrEqualToCount_CapacityUnchanged` | sizes |
| Stack | `Stack_Generic_EnsureCapacity_CapacityIsAtLeastTheRequested` | (0); (1); (5) |
| Stack | `Stack_Generic_EnsureCapacity_RequestingLargerCapacity_DoesNotImpactStackContent` | sizes |
| Stack | `StackResized_CapacityUpdates` | () |

Five methods remain explicitly unexecuted: both
`Queue_Generic_Constructor_IEnumerable` and `Stack_Generic_Constructor_IEnumerable`
require the separate inherited EnumerableTestData profile;
`Queue_Generic_IterateLastIndexOfMaxSizedQueue_DoesNotOverflow` and both
`*_Generic_EnsureCapacity_LargeCapacityRequested_Throws` retain their original
large-allocation requirement. The bounded run does not characterize those methods
as impossible on JavaScript or as passing. Inherited generic/nongeneric collection
suites are not implicitly included by selecting the two concrete test classes.

### Reconstructing the authored controls

The initial 25 requests use each seed in `{-2,0,1,123,999}` with these five scenarios:
Queue capacity 3, enqueue seed+0..5, remove three, enqueue seed+6..9, snapshot then
trim and observe sequence/count/capacity; Queue enumerator invalidation after
EnsureCapacity(100); Stack copied enumerator values before/after EnsureCapacity(100),
TrimExcess and Dispose; Stack push five then TryPop/TryPeek and ToArray; and default
Queue/Stack value enumerators' Current and NullReferenceException behavior. The
compiled fixture also contains other unrequested methods; they earn no evidence.

The 52 retained dependency controls have this complete parameter matrix:

| Dependency | Inputs | Required observations |
|---|---|---|
| Resize<Int32> (20) | old length -1/null, 0, 1, 4 crossed with new length -1, 0, 1, 4, 7; source element i is `17*i-9` | Result length/first/last, old array identity and length; negative size reports ParamName newSize, null ActualValue and unchanged reference |
| Resize<Pair> (5) | new length 0, 1, 2, 3, 7; two values `(7, sharedRef)`/`(11, sharedRef)`, sharedRef.Value=3 | Change old[0].Number to 19 and sharedRef.Value to 23 after resize; distinguish unchanged-array alias, copied struct fields, shared references and default tail |
| Covariant Resize<Object> (5) | actual String[] `{"alpha","beta"}` accessed as Object[]; new length 0, 1, 2, 3, 7 | Same-size retains actual String[] identity and rejects storing Object; changed-size allocates Object[], preserves referenced strings and permits Object stores |
| Int32 argument guards (20) | value Int32.MinValue, -1, 0, 1, Int32.MaxValue; one ThrowIfNegative each, plus ThrowIfLessThan with other Int32.MinValue, 0, Int32.MaxValue | Compare without subtraction overflow; ParamName `range-value`, exact ActualValue and throw ordering |
| Null guard (2) | null and a fresh Object | ParamName `null-value` only for null |

The 78 appended controls use sequences 1..n. Carrier kinds are typed Array, List,
Queue and Stack constructed from that same array. Stack enumeration retains its
reverse order. Every observation is compared as a complete native/JS result record.

| Control group | Input matrix / exact construction | Required observations |
|---|---|---|
| Nongeneric enumeration (12) | four carrier kinds × n=0,1,5 | Current failure before/after traversal, sum/count, Reset followed by first MoveNext/value and whether IDisposable is actually implemented |
| Generic enumeration (12) | same matrix | Current before/after and sum; preserve each source type's default-versus-throw rule rather than imposing one universal rule |
| ToList (12) | same matrix | Count, Capacity and enumeration sum; this extends the earlier E14 List/null-only dependency profile to these four admitted carriers |
| Forward/reverse array search (26) | each direction × `(length,start,count)` in `(-1,-1,-1)`, `(0,-1,0)`, `(0,0,0)`, `(0,1,0)`, `(0,0,1)`, `(3,-1,0)`, `(3,0,-1)`, `(3,3,0)`, `(3,4,0)`, `(3,0,3)`, `(3,2,3)`, `(3,2,0)`, `(3,2,4)` | length -1 means null; other arrays are Range(0,length), searched value is 1; observe index or exact array/startIndex/count ParamName and exception type |
| Mutating SequenceEqual comparer (2) | first List `[1,2,3]` has capacity 3 or 4; second has `[1,2,3]`; first comparator call appends 4 and writes first[1]=90 | Capacity 3 reallocates and the captured old span yields true with three comparisons; capacity 4 mutates the same captured storage and yields false with two comparisons; final count 4/value 90 |
| SequenceEqual disposal (5) | custom left/right sources with lengths (2,2), (1,2), (2,1), or a throwing left/right GetEnumerator | Exact acquisition/MoveNext/Current/disposal log; dispose right before left; a failed right acquisition disposes the already acquired left; failed left acquisition acquires nothing else |
| ElementAt disposal (4) | custom two-item source returning indices 0,1; request -1,0,1,2 | Negative index raises index error without acquiring an enumerator; positive selection or exhaustion disposes the acquired source once |
| Enumerator mutation (3) | List/Queue/Stack of two items; acquire and advance, then Add/Enqueue/Push | Subsequent MoveNext raises InvalidOperationException through the actual implementation's version check |
| Empty List identity (2) | two generic-interface enumerators from an empty List; compare with another empty List or Array.Empty<Int32>; append 1 after acquisition | Shared per-Int32 empty singleton identity; old enumerator remains empty; Current still throws InvalidOperationException |

For disposal reconstruction, source IDs 1/2 are left/right and ID 3 is ElementAt.
Append `10*id` at GetEnumerator, `10*id+1` at MoveNext, `10*id+2` at Current and
`10*id+3` at Dispose. Current returns the zero-based position. Prefix the result
(true=1, false=0, caught InvalidOperationException=-1 for SequenceEqual; selected
value or caught index error=-1 for ElementAt). This definition distinguishes
acquisition failure, premature disposal and a wrong post-short-circuit MoveNext.
The canary separately requires failures for Assert.True(false), unequal scalars,
unequal sequences and an expected InvalidOperationException that is never thrown;
four failures must be observed. The original assertion adapter separately enforces
exact exception type and ParamName on the selected positive tests.

### Exact join, publication and independent review

Each variant records 560 distinct closed invocation records over 325 member keys,
including 185 generated-source keys and 107 public binding keys. Exact static
MethodRefs plus positive binding invocation join **79 keys / 78 selected rows**.
Eleven additional selected keys are reached only through virtual slots, and 17
public dependencies lie outside the selected-type inventory; neither group receives
a direct row marker. Seven private dependencies are recorded separately.

The coordinator-reviewed row join against E16's frozen 402-key/397-row record adds 58 exact
keys/58 rows: B09 44, B07 4, B06 1 and B11 9. The cumulative result is
460 keys/455 rows. This is a finite closed-type/branch evidence join, not acceptance
of each member's entire contract. The 107 public binding keys are never treated as
107 new members. The exact-join candidate audited before row publication has SHA
`52fbaa1df2335ec053be0f7f19eb20498f949c5cdf3bf1fd14d66ad2ecba652a`;
the formal row update records the separate coordinator review. The independent
source/rebuild review below predates this join and is not presented as its audit.

The sealed checkpoint is
`c9b6d31c369c3c7ab9c737dad2c474af9473b7787ee050d0f894d8edb3a749f5`;
publication provenance is
`4b15ca679702339119015adaf940506c221e24807103ef5dd7d911564c26a0fb`;
native PE is
`d7a3b8a3d18e7953181ee340d9db0cdf22e98be1370efdc234a84e71c86b207d`;
and the 412-request file is
`48eb51ff49806a6c4d736103e08f70d30dff3dfedcbc639255a61d44eb10c2dd`.
The independent source/rebuild/native/dual-JS review is
`7357152bcc3f9f258209b2d3a4be064d4b2266e8a41641e6ce24116a2044c3fa`.
These hashes identify retained local evidence; they are not a substitute for the
source, transformations, test matrix and observations specified above.

Reproduction has three separate gates: rebuild the exact selected source and
facade/dependency closure into a new destination; run the public-C# requests on
that destination's native PE; run the identical request file on both generated
outputs and compare complete observations plus per-call frame state. Verify
source/helper/module hashes before and after execution, reject incomplete or stale
publications, and independently count official assertion calls/checks. A second
fresh build must reproduce decoded/bound/lowered/generated artifacts; a different
PE MVID is permitted only with the same source/provenance and native observations.

SIMD/bitwise search acceleration is not imported by the scalar dependencies.
Internal optimized Enumerable.Iterator subclasses, the five excluded original
methods and inherited/stress suites remain open. The reference-covariant Resize
repair does not establish signed/unsigned/enum storage-equivalent raw moves.
Other closed generic types, remaining public/interface branches and universal
provider composition remain obligations; the named composed-core follow-up below
records its own finite fresh-execution scope. No whole Queue/Stack/List/LINQ or product
implementation acceptance follows from this experiment.

### Frozen composed-core follow-up for E16/E17 and NaN guards

A separate local integration publication imports each original, source-derived PE
afresh using the frozen composed host, rebuilds typed IR and emits both JS variants.
It then executes that exact same PE natively and compares every generated result
record, including exceptions/messages where present and EH-frame state after every
request. The original private E16/E17 publication identities remain unchanged.

| Independently identified input group | Requests per variant | Ordinary/optimized differences | Per-call EH violations | New publication provenance SHA-256 |
|---|---:|---|---|---|
| E17 Queue/Stack original sealed PE | 412 | 0 / 0 | 0 / 0 | `a1449621d1693a5ecf3e1224193c2e30cbae41139687b167ba0c21f1ef6d2a7f` |
| E16 Dictionary original sealed PE | 434 | 0 / 0 | 0 / 0 | `fbaed5a0c55f63a395d3bbd438db7600259cc741576a50a98d90c889237a151d` |
| Original NaN collection/comparer requests | 128 | 0 / 0 | 0 / 0 | `9f86611436805a8d7b316f1135cd2b62813457c72e0ec78532eada13d6e5d6ab` |
| NaN/shared-provider guard requests | 152 | 0 / 0 | 0 / 0 | `f85dafca6b7263d83251dc77aea13e560d3bdd035ea7a5102461966c999bac69` |
| Custom Dictionary payload comparer requests | 16 | 0 / 0 | 0 / 0 | `00bdcc75d783635dfcd494fe0fbc10674c80c8df4b83adfb05a27f783db7063d` |

The NaN rows are 296 **request executions** across three identified groups. They
overlap the earlier 280-case observation (128 original, 136 successful guards and
16 custom Dictionary controls); those quantities are not added as new feature or
member coverage. The 16 guard requests that formerly lacked the exact
`HashSet<T>(IEqualityComparer<T>)` constructor now execute through the frozen
`linear-set-runtime` registration and pass. No new Half/comparer/type admission
is inferred from that dependency repair.

The composed runtime is
`807bf36232d0f55131340a227221565d50ac5bf62c174f6f94f6269802421201`;
its memory module remains
`47c92e155878bb32b5a647cf85d84d7f7144947556d98536f5b29ba267adf7c9`.
The actual helper dependency closure contains the composed BCL runtime
`22fa8f6d3ab3b8442123a05f2e05db80da82452a1d528ebbab2cf5cd6492a81a`
and comparers
`03d6e184e7772e7c8c5a08e4eee3d6dc08fe1516104d9b04e48ee9edec5f483c`.
All 38 frozen compiler/host/provider files checked before and after the five groups
are unchanged. The integration checkpoint is
`be5d2ae3e9ae2761651d269837e8b864b1c40236392969fc742f6b8205e57154`.

Provider relocation is explicit. Load the composed base manifest first, then the
original per-group manifests in their sealed order, resolving each source facade's
imports to the composed provider. Eight Queue/Stack and five Dictionary helper
files are copied only to relocate import specifiers; reversing those substitutions
reproduces their original source hashes exactly. Queue/Stack records 59 meaningful
exact override steps, Dictionary 19, and the three NaN groups zero. Those are
registry composition facts, not invocation/coverage totals. The final dependency
closure contains no old compiler/provider file. Unchanged common BCL port modules
remain explicit hashed dependencies.

For Queue/Stack, the four relocated original manifests are the base enumeration
manifest, List source manifest, Queue/Stack v4 source/dependency manifest and added
search/terminal/interface manifest, in that order. For Dictionary they are its base
manifest, original source facade, explicit ReadUnaligned primitive and v3 dependency
manifest. Each NaN group uses its single original manifest over the composed base.
The original source/helper hashes and original PE SHA are checked before import;
new publication hashes are checked before replay, after replay and again at seal.
Only unsealed derived AST/maps are compressed with byte-restoration hashes.

This establishes fresh execution for these named five contributions with one
frozen core and composed primitive providers. Their private original-source facades
are still explicit per-group contributions, not a universal all-domain BCL manifest.
It does not retroactively refresh unrelated earlier publications or accept their
unexecuted branches. Full product ownership, admission and acceptance gates remain
unchanged.

## BCL-R3-E18: Original HashSet bodies and typed dependency closure

**Observed:** 158 authored public-C# requests execute on one native PE and its
ordinary/optimized generated JavaScript. Both variants match all 131 result
records and 27 top-level exception records, including complete messages, with
zero per-request EH-frame violations. The independent reviewer repeats all 158
and a separate fresh 38-request observer run, re-extracts the fixed original source
and audits dependencies. The additional 38 replay is an overlapping order control,
not 38 more distinct inputs. No original official HashSet test or new member row
is credited; the cumulative exact-member join remains 460 keys / 455 rows.

### Original source, exact facade and dependency boundary

The source authority is Runtime
[`HashSet.cs`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Collections/Generic/HashSet.cs)
at the fixed commit, MIT. Roslyn selects 49 normalized records; removing the
serialization constructor and unselected alternate-lookup declaration leaves
47 original records, including fields, properties and nested Entry/Enumerator
bodies. Rename only the source namespace/container and declare the selected
ICollection<T>/IReadOnlyCollection<T> interfaces. Keep all retained member bodies,
including the scalar modulo branch selected with TARGET_64BIT undefined. The
[implementation section](bcl-implementation-round3.md#18-original-hashset-bodies-and-typed-dependency-closure)
fixes the six constructor overloads, content/copy/capacity/predicate/enumerator
signatures and their exact algorithm/dependency mapping.

The public fixture still constructs System.Collections.Generic.HashSet<T>. Its
32-key facade routes to 42 compiled original HashSet definitions, preserving
public reference identity, closed generic arguments, typed value-enumerator
copies, out locations and interface slots. Thirty public keys are observed;
explicit ICollection<T>.Add and HashSet's nongeneric IEnumerable.GetEnumerator
are registered but unobserved. The 166-definition source-family audit is not an
executed-method, public-member or official-test count. No private HashSet
algorithm key is shadowed, and no JavaScript Set/Map supplies set results.

Nine source files from E16's hash/comparer/Marvin/storage/empty-enumerator closure
are unchanged. Its tenth, ThrowHelper, retains original bodies and adds the `match`
and `other` argument names plus the four restored resources below. Three original
E17 dependency files supply Int32 guards/leaves, List algorithms and their separate
ThrowHelper; only their declared exact routing/storage helpers are included.
Array.Clone is a new explicit typed SZ-array storage primitive. All 40 module
dependencies are identified and all 38 frozen core/host/provider files retain
their earlier hashes. This private contribution does not refresh old E16/E17
publications or install a universal all-BCL provider.

### Preserved failures and actual repairs

The first v1 source/PE and its original 112 requests produce **103 differences
per JS variant**. An actual second run of that same PE/JS/input set reproduces
all 103 and zero EH leaks. Both complete failure sets remain retained. The rows
below classify the first observed failure of each request; earlier missing
operations can conceal later dependency failures.

| First observed cause | Requests | Repair in the independent source candidate |
|---|---:|---|
| Missing ThrowIfLessThan<Int32> | 43 | Original E17 ArgumentRange body, exact Int32 comparison leaf and exception constructor |
| Missing ThrowIfNegative<Int32> | 31 | Original E17 ArgumentRange body and Int32 IsNegative leaf |
| Missing List(IEnumerable<Int32>) | 6 | Original E17 constructor and declared live List storage helpers |
| Missing Array.Clone | 2 | Exact runtime element type/length allocation and typed shallow copy |
| Empty Current exception has an empty Message | 21 | Restore the actual four neutral-English CoreLib resource values; preserve original Current/ThrowHelper timing |
| Total | **103** | Original selected HashSet bodies and expected records remain unchanged |

The original HashSetCases.cs bytes are identical across v1, v2 and v3, SHA-256
`0f62dd44a3768f6e821d674ea39c81170f3c25d471bdb3b4f1a2a981ae9ef527`.
Every native record in the final 112-request prefix equals the corresponding v1
native record. The original 27 enumeration calls still end at their top-level
empty-Current exception. A separately named observer catches that exception to
inspect subsequent state; it supplements those calls rather than replacing them.
No exception-message normalization, fixture weakening or expected-value edit is
used to make the original inputs pass.

The four constants are read from pinned CoreLib
[`Resources/Strings.resx`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/Resources/Strings.resx),
file SHA-256 `2d6018218a6b48b3bed8a0d998264c4558076988629ebd5b036125a08341d115`:

| Resource key | Exact neutral-English value |
|---|---|
| InvalidOperation_EnumEnded | `Enumeration already finished.` |
| InvalidOperation_EnumFailedVersion | `Collection was modified; enumeration operation may not execute.` |
| InvalidOperation_EnumNotStarted | `Enumeration has not started. Call MoveNext.` |
| InvalidOperation_EnumOpCantHappen | `Enumeration has either not started or has already finished.` |

### Reconstructing all 158 ordered requests

Each lane starts in a fresh process/runtime. Concatenate the original 112 requests,
then the additional 38, then Single's eight requests. Within each matrix, use the
listed dimension order from left to right, with the last dimension varying fastest.
Booleans are false then true. Integer folds use unchecked `fold * 31 + value` in
actual enumeration order. Copy folds include the entire allocated destination,
including untouched default elements. Compare complete typed records, exact IEEE
bit observations and per-call frame state; do not sort sets or normalize NaNs.

| Group and public fixture entry | Exact argument matrix and construction | Requests |
|---|---|---:|
| HashSetCases.Basic(n,seed,holes) | n=0,1,3,8,21 × seed=-3,17 × holes=false,true. Start capacity 3; holes pre-adds then removes 1000..1019. Insert seed+i, retry seed, remove even i, query all input values, re-add even i, EnsureCapacity(100), TrimExcess, CopyTo(count+2 array,1), TryGetValue(seed) and missing -10000, then Clear | 20 |
| HashSetCases.Constructors(kind,n,sparse) | kind=0..5 × n=0,3,20 × sparse=false,true; input[i]=i%7. Routes: default, capacity n, array, List with default comparer, exact HashSet with the same comparer, exact HashSet with ProbeComparer(100). Source HashSet starts capacity 0 or 300, removes 1 and 3 if n>2; add 999 to the source after copying. Then UnionWith(input), CopyTo, ICollection.IsReadOnly and IReadOnlyCollection.Count | 36 |
| HashSetCases.Strings(mode,includeNull) | mode=default/Ordinal/OrdinalIgnoreCase × false,true. Capacity 3; insert alpha, ALPHA, ёж, ЁЖ, empty, beta, alpha, then null twice when enabled. Probe ALPHA/ЁЖ, remove/re-add alpha, EnsureCapacity(80), TrimExcess and CopyTo(count+2,1,count) | 6 |
| HashSetCases.Custom(mode,failure) | modulus=100,7 × failure=none/next hash/second following equality. Constant hash forces chains. Insert 0..7, attempt Add(15), disable throwing, then Contains(8), Remove(3), Add(10), TryGetValue(10), EnsureCapacity(80), TrimExcess | 6 |
| HashSetCases.Floating(variant) | variant=0..3; even/odd choose the two Double bit/zero orders below; 0/1 use implicit default and 2/3 explicit default. Insert two NaNs and both zero signs, query stored values, EnsureCapacity(50), TrimExcess, enumerate, remove/re-add the second NaN and query through the first | 4 |
| HashSetCases.Enumeration(n,mutation) | n=0,1,5 × mutation=0..8 below. Capacity 40; insert 1..n. Inspect concrete generic Current, move and copy the value enumerator, box/reset one copy, mutate, move each copy, then acquire two empty generic-interface enumerators. Original unhandled empty Current remains | 27 |
| HashSetCases.Predicate(mode) | mode=0,1,2 on values 0..7; remove evens, also remove value 2 inside its callback, or throw at value 3 after prior removals | 3 |
| HashSetCases.Guard(kind) | kind=0..9: negative constructor; null enumerable constructor; negative EnsureCapacity; TrimExcess below Count; null CopyTo array; negative array index; negative count; insufficient array; null RemoveWhere predicate; null UnionWith enumerable. Return exact exception type and ParamName | 10 |
| HashSetObservationCases.Enumeration(n,mutation) | Same ordered 3×9 matrix, separately authored to catch empty Current; return copied/boxed state, movement/reset results, count/capacity, shared-empty identity and generic/nongeneric Current outcomes | 27 |
| HashSetObservationCases.ArrayClone(kind) | kind=0..4: Int32 array; string[] through object[]; struct with reference field; nested reference array; Array.Empty<Int32>. Exact controls below | 5 |
| HashSetObservationCases.EnumerationMessage(kind) | kind=0..5: empty generic Current; empty nongeneric Current; nonempty nongeneric Current before start; MoveNext after Add(9); nongeneric Current after end; Reset after Add(9). Nonempty initial value is 5; return exact type and Message | 6 |
| HashSetFloatingCases.Single(variant,comparerMode) | variant=0,1 × mode=implicit default, explicit default, custom Single.Equals, custom bit equality. Use the exact Single bit/zero orders below; query, EnsureCapacity(40), TrimExcess, CopyTo(count+2,1), enumerate, remove/re-add second NaN and query through first | 8 |
| Distinct ordered authored requests | 112 + 38 + 8; zero original official test methods | **158** |

The nine mutation modes are no operation, Add(1), Add(999), Remove(1), Clear(),
EnsureCapacity(current capacity), EnsureCapacity(100), TrimExcess(current capacity)
and TrimExcess(). Add(1) is a duplicate only when the initial set is nonempty;
the n=0 row deliberately exercises a real insertion. Step returns Current+100 on
successful movement, -1 on end and -77 for InvalidOperationException. The catching
observer uses -77 for invalid nongeneric or empty generic Current. Its 14 fields
are initial generic Current, first step, copied step, boxed Current, Reset status,
Current after Reset, original/copy/boxed movement after mutation, Count, Capacity,
empty-enumerator identity, empty generic Current and empty nongeneric Current.

For custom Int32 comparison, hash calls update
`log = log*31 + 1000 + x`; equality calls update
`log = log*31 + 2000 + x*17 + y`, then compare remainders modulo 100 or 7. The
throw-next-hash and throw-second-equality counters are armed only for Add(15).
Return counters and logs before and immediately after that attempt and at the end,
along with the set folds, count/capacity, phase result, lookup/removal/duplicate
flags, stored TryGetValue result and comparer identity. The predicate observer
returns callback count/log, assigned RemoveWhere result, caught-error flag and
final count/capacity/fold, retaining partial mutations after a throw.

Double's even-order NaNs are `0x7ff8000000000001` and `0x7ff8000000000033`;
odd-order NaNs are `0xfff8000000000002` and `0xfff0000000000001`. Single uses
`0x7fc00001`/`0x7fc00033` and `0xffc00002`/`0xff800001` respectively. Even/variant-0
inserts negative zero then positive zero; odd/variant-1 reverses that order.
Observe original stored payloads through TryGetValue, enumeration/copies and
remove/reinsert. Single's custom comparer always returns hash zero and logs raw
bits; semantic equality uses Single.Equals, whereas bit equality compares the two
Int32 encodings. Its output has 25 fixed fields plus every copied array element's
raw bits: add/query flags and stored bits; initial count; grown/trimmed capacity;
enumeration fold; remove/re-add/requery and replacement bits; final count;
before/after hash/equality/log counters; comparer identity; copy length and data.

The five independent shallow-copy controls have expected Int32 vectors:
`[2,99,0,3]` for modifying only a cloned primitive element;
`[3,5,1,0]` for string[] runtime type and separate array identity;
`[7,99,8,1]` for copied struct scalar and shared reference field;
`[99,0,1]` for separate outer/shared inner array; and `[0,0]` for a new empty array.
The source ConstructFrom still performs its own dense clone or sparse reinsert
branch; the primitive never computes membership, comparer or capacity results.

### Shared empty-enumerator order and complete observations

The isolated 38-request observer batch starts without the original 112. Its
empty generic and nongeneric message records (extra-EnumerationMessage-32 and
-33) contain `Enumeration has not started. Call MoveNext.`. In the final ordered
158-request stream, precisely those two records contain
`Enumeration already finished.`. Both native and both generated lanes agree
within each order. These are overlapping controls, not conflicting expectations.

Pinned HashSet's empty generic-interface path returns
[`SZGenericArrayEnumerator<T>.Empty`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Array.Enumerators.cs).
Earlier constructor/UnionWith inputs enumerate an empty set. Original MoveNext
changes the shared singleton's index from -1 to 0, and Dispose does not reset it.
A later Current therefore selects Ended rather than NotStarted. This state must
remain shared per T and per runtime; allocating a replacement empty enumerator or
resetting it between requests would change the observed source behavior.

### Trace, independent review and reconstruction gates

The final traces retain 1,261 generated AddIfNotPresent, 238 FindItemIndex,
2,856 GetBucketRef, 117 Resize(Int32,Boolean), 67 Resize(), 50 TrimExcess(Int32) and
six ConstructFrom calls per variant. Nine Array.Clone calls include four from two
dense constructors and five direct controls. Actual Int32 comparer callbacks are
138 hashes / 509 equalities; Single callbacks are 36 / 61. One HashStorage seed
initialization occurs, but RandomizedStringEqualityComparer.Create has zero calls.
Neither that seed nor E16's separately executed Dictionary threshold establishes
HashSet randomized-threshold execution.

The facade uses direct runtime.invoke for mapped original entries, so those entry
calls need not create a second runtime.call counter row. Audit the exact target
mapping and the nested generated trace rather than inventing direct counts. The
initial audit-harness assumption to the contrary remains documented separately;
it was an instrumentation correction, not a HashSet implementation repair.

| Sealed identity | SHA-256 |
|---|---|
| Candidate checkpoint | `699b52fb998d9df2153d52e611e6b68508a26e64306aef2b38e4ac95e4a27476` |
| Final source/publication provenance | `0c59e056f383cdedf8438b59ce8983276fdff11839b586bbbaa50caec7e52767` |
| Final native PE | `77b18e02bdff0cad95b6a206a5fed2bf2705433d15c199677ba86623a331e69b` |
| Ordered 158-request file | `9a25a289a91185711d94c329dda571d06b0e13f91a61b30bab66d312edf1dbca` |
| Independent review | `fdfb775c29a53362c429ad01d2e43833581a4a882f9580f1815778fed794cf9e` |

The independent reviewer actually runs native and both JS outputs for all 158
and separately for the overlapping 38. It reruns the fixed Roslyn extractor and
obtains the same 49 selected normalized records, checks all retained source spans,
reconstructs the 47-member body, reads the resource bytes from the fixed Git pin,
and audits 42 private HashSet definitions, the larger 166-definition source family,
32 registered/30 observed facade keys, 40 dependencies and 38 unchanged frozen
files. Original v1's 103 failures and the three prior publication stages are
record/source audits in that review, not independently repeated execution. The
reviewer does not perform a new full source compile or source-map publication.

To reconstruct, extract the named original HashSet members and exact E16/E17
dependencies from their fixed sources; apply only the container/interface, argument
name, resource and explicit primitive boundaries above. Compile the 17-source
final directory with the frozen composed compiler, official Roslyn Emit and the
seven manifests in order: five inherited manifests with old linear HashSet keys
removed, the exact HashSet facade, then the E17-guard/List and Array.Clone additions.
Write a new publication destination. The source-native oracle uses the real public
HashSet, while the generated public calls resolve through the audited facade.
For an exact-PE rerun, import that publication's original PE into a new destination
with the same manifests. Execute the same ordered 158 requests on that PE and both
outputs; execute the separate 38 in new runtimes; compare all raw records, messages,
IEEE bits, callbacks and frame counts. Verify source, binding, dependency and core
hashes before and after. Source compilation, exact-PE import and replay are separate
reported gates; derived-file lossless archives do not alter their identities.

The full original official HashSet suite, set algebra beyond UnionWith,
CreateSetComparer, alternate lookup, serialization, large allocations, concurrent
mutation stress and HashSet's randomized collision threshold remain unexecuted.
The constructor facade admits exact public HashSet carriers only; derived-set and
other variance profiles are not accepted. Array.Clone covers typed SZ arrays,
resources cover four neutral-English strings, and guards cover Int32. No browser,
general localization, new member-row join or product acceptance is claimed.
