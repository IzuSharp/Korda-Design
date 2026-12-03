# Round-four integer division, remainder and effect validation

Status: reviewed, bounded generated execution on the current public-C03 research
core. This increment repairs newly observed omissions in the smaller
clean-environment scalar profile. It does not replace the inherited round-two and
round-three numeric evidence or claim that all those capabilities were present in
that scalar profile. Product implementation remains unauthorized.

## N01: actual failure and fixed target

The coordinator authored eight C# entry methods: division and remainder for each
of `Int32`, `UInt32`, `Int64` and `UInt64`. Official Roslyn emitted their PE once.
Both the failing and repaired publications import **that identical PE** into the
actual public C03 records, run the separate .NET verifier, and print static
JavaScript through Babel. The .NET oracle invokes the same PE. Ordinary and compact
Babel output are two formatting variants; compact output is not an optimization
pass. No ordinary execution uses an IL interpreter.

The fixed target is Linux x64, .NET 11.0.0 / SDK 11.0.100, Node 24.22.3 and C# 15.
The SDK's actual Roslyn assembly reports
`5.12.0-1.26529.118+297acf930fb0f5c07fd4e51d78e521b4ad2e5d1f`.
The target's native integer width is 64 bits. These results do not establish other
architectures or operating systems.

For a signed width, the exact ordered operand pairs are:

1. `(0, 1)`.
2. `(17, 3)`.
3. `(MaxValue, 1)`.
4. `(MaxValue, 3)`.
5. `(7, 0)`.
6. `(0, 0)`.
7. `(MinValue, -1)`.
8. `(-17, 3)`.
9. `(17, -3)`.

For an unsigned width, use the first six pairs with that width's maximum, followed
by `(MaxValue, MaxValue)` and `(0, MaxValue)`. Run both operators for every pair:
two signed widths × two operators × nine pairs plus two unsigned widths × two
operators × eight pairs gives **68 requests**, not 68 distinct algorithms.

Native .NET returns 48 normal values and twenty complete exception observations.
Each observation records the actual managed type, message and recursively null or
populated inner exception. The failing scalar publication differs on eleven
requests in **each** JavaScript format:

| Branch | Requests | Actual .NET | Failing generated result |
| --- | ---: | --- | --- |
| `Int32.MinValue % -1` | 1 | `OverflowException` | Zero |
| `Int64.MinValue / -1` | 1 | `OverflowException` | Wrapped minimum |
| `Int64.MinValue % -1` | 1 | `OverflowException` | Zero |
| Signed 64-bit division/remainder, two zero-divisor pairs each | 4 | `DivideByZeroException` | Native JavaScript error with `Division by zero` |
| Unsigned 64-bit division/remainder, two zero-divisor pairs each | 4 | `DivideByZeroException` | The same native JavaScript error |

The other 57 observations already agree: 48 values and nine managed exceptions.
The failed current-profile evidence is retained separately from the earlier
numeric implementation's already recorded remainder-overflow repair.

## Mature semantics and exact lowering

The official [C# expression specification, remainder operator](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/expressions)
states the relation between integral division and remainder, including the signed
minimum divided by negative one case. The official
[`OpCodes.Rem` contract](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.emit.opcodes.rem?view=net-10.0)
documents division-by-zero and the Intel minimum/negative-one overflow boundary.
The fixed original Runtime source is
[`src/coreclr/jit/codegenxarch.cpp`, `CodeGen::genCodeForDivMod`](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/coreclr/jit/codegenxarch.cpp).
That function consumes both operands, emits `idiv` for the signed divide/modulo
operations or `div` for unsigned operations, and obtains quotient and remainder
from different result registers. The selected native oracle supplies the exact
observable behavior for this Linux x64 profile; source inspection is not counted
as generated execution.

The repaired consumer applies one rule to both `BinaryOperator.Divide` and
`BinaryOperator.Remainder`, for all six admitted integral kinds: `Int32`, `UInt32`,
`Int64`, `UInt64`, `NativeInt` and `NativeUInt`.

1. Evaluate the left operand exactly once, then the right operand exactly once,
   into separate temporaries before any guard. Retain the C03 evaluation order.
2. Compare the right value with the exact representation's zero, `0` or `0n`.
   Throw the shared profile's managed-tagged `System.DivideByZeroException`, with
   message `Attempted to divide by zero.`, before performing JavaScript arithmetic.
3. For a signed kind, compare the left value with its exact signed minimum and
   the right value with negative one. For **either operator**, throw
   `System.OverflowException`, with message
   `Arithmetic operation resulted in an overflow.`. Checked versus unchecked
   context does not remove this selected division-overflow rule.
4. Perform `/` or `%` only after both guards. Preserve truncation toward zero and
   the dividend's remainder sign. Use Number with the existing 32-bit typed result
   normalization for 32-bit operands; use BigInt and the existing signed/unsigned
   64-bit normalization for the two wide and two native-width kinds.
5. Do not catch an arbitrary native JavaScript error and relabel it after the
   arithmetic. The exact checks precede arithmetic, so neither a native BigInt
   zero-divisor error nor a wrapped signed overflow becomes the managed result.

The experimental emitted expression uses a bounded function expression with two
local temporaries. This is a semantic repair, not a measured optimal code shape.
The current scalar exception representation is the same managed-tagged JavaScript
Error used by this research core; this experiment does not establish every .NET
exception API, resource culture or reflection behavior.

## Effect contract and independent malformed inputs

The failure review also examined the actual imported C03. All eight initial
division/remainder nodes declared `Info.Effects = None` despite the reachable
exceptions. Their results happened to be consumed in this corpus; that does not
make the effect declaration correct for later elimination or movement.

The producer now declares `EffectSet.Throw` on these admitted integral binary
operations. The independent verifier requires it even when the node is marked
unchecked. A future optimizer must preserve potentially throwing evaluation and
may remove this effect only under a separately proved range fact. The contract
does not classify floating division as integer division; floating-point semantics
retain their existing independent rules and evidence.

For each of the eight repaired nodes, the coordinator removes the Throw effect
in a separate malformed public bundle, recomputes actual public wire serialization
and semantic hashes, and invokes the independent verifier. All eight are refused
with `C03_REJECT: missing effect`. A positive public-wire roundtrip is byte-identical
to the admitted bundle and is accepted first. Consequently, stale hashes cannot
explain these semantic refusals. The additional corpus below applies the same
eight negative mutations to its own eight arithmetic nodes; these are affected
profile checks, not sixteen new numeric features.

## N02: native width and observable operand order

The coordinator separately authors four native-width roots: division and remainder
for `nint` and `nuint`. Apply the same nine signed/eight unsigned pair definitions
at the selected 64-bit width. These are **34 operation requests** and verify that
the native kind reaches the same exact lowering rather than a Number coercion.

Four further roots perform Int32/Int64 division/remainder on the results of two
managed helper calls. The left helper changes a static integer trace from `t` to
`t * 10 + 1`; the right helper changes it to `t * 10 + 2`. Each returns its input
unchanged. For each root, use `(17, 3)`, `(7, 0)` and `(MinValue, -1)`. Reset the
trace before invocation and read it afterward through independent public roots.
These are twelve operator calls and 24 reset/read requests. Every observed trace
is **12**, including both exception routes: left-to-right evaluation occurs once
per side before the exception escapes.

Together N02 has **seventy ordered requests**, ten public fixture roots, fourteen
actually imported managed methods and 209 public expressions. Fifty-two requests
return values and eighteen throw. Reset/read results are included in those counts;
they are not additional arithmetic algorithms. Native .NET and both generated
formats agree on all seventy records. An independent integer arithmetic check
uses absolute-value integer quotient plus explicit sign, then `a - quotient * b`
for remainder, and separately checks the expected exception branches and trace.

## Reviewed publication and reproducibility

The current shared assets are the exact frozen values publication described in
[generated value integration](runtime-generated-values-round4.md). Its runtime
recipe is `r4-c03-emitter/3-values`; it uses the unchanged 807-type Contracts
assembly, actual C03 wire 0.2 and the same common runtime used by the values,
original-BCL-body and ESM/Worker affected regressions. No numeric-only replacement
runtime is installed.

| Identity | SHA-256 or exact identity |
| --- | --- |
| N01 C# fixture source | `99064116144962b65eb1f52608e994084c78b6f54b18f92756113320d801496d` |
| N01 original PE, reused unchanged | `8ca12639a60a8ea1ca94485572533ba84eb5e73d14a7fa3789cf27f9cdf11987` |
| N01 MVID | `76c21d72-707a-45bb-b9e5-a63042012984` |
| N01 failing public bundle | `59727bd5bfecb55243b770ede375d34d988337a5e989d7bebf2090bd9a206b1a` |
| N01 repaired public bundle | `d87c9226c5014860f9d8be4b2d392d5b0961d6a44639cda9ac3b7e7433eb3279` |
| N01 ordered input definition | `f393e86eeaae14fe848794ce44017207fb7aaea14479794a7667888af4a980f6` |
| N01 final complete records, each lane | `3bd43f2edc65ad392066b88092d74e1bfbc7562a1e84434b4bceed3bc5316e59` |
| N02 C# fixture source | `6eaed665d8f2e41b083762cd33cb783f3d4ebd8d2f61edce0ee081976bc65c8e` |
| N02 PE | `0709382bcebfdb610a7ca22c50bea16dc2486634dd8f79c29fd07cc13324f5c2` |
| N02 MVID | `16251565-39c3-4c6c-ba07-b761c2c3d3aa` |
| N02 public bundle | `0ef5c343b149e407da2cdc0c908a90927fb6468dae65b29e8f31daff053b7aa4` |
| N02 ordered input definition | `79d46c847ee4e457fde0775246e54c108f8e7fc1eb33ed0ecd4277c8e597aeb6` |
| Coordinator review procedure | `9ef96d54702347417897e8966b0cb77ed1bb792c7728e06c43ae2a78f2aec1c6` |
| Coordinator's complete two-corpus review | `0dea67cfd0ca67e64a636779d441867c9c192e4ec325a75986360454c40d0d79` |

Reconstruct the source directly from the entry definitions and helper algorithm
above. Use official Emit once for N01, preserve its bytes, and feed the same PE to
the failing and repaired importers and the native reflection oracle. Emit N02
independently, then run its same PE through the three lanes. Compare the complete
ordered observations, not only successful arithmetic results. Hashes identify the
actual research publication; a future Emit may have a different MVID while still
executing the same specified corpus, and must record its own identity.

The coordinator actually reimports N01, invokes the separate verifier and Babel
consumer, executes both formats and freshly executes .NET. All 68 native records
are identical to the preserved before-repair oracle; all eleven original
differences disappear. N02 and the effect mutations are then executed independently
against the frozen shared assets. All eleven sealed source/binary/contracts assets
remain byte-identical before and after the review. The core owner independently
executes the unchanged N01 corpus as well; this is a second executor of the same
68 cases, not new input credit.

A second reviewer independently reads the actual fixture/review sources, complete
three-lane outputs, original failure records and all sixteen mutations. It checks
the two native exception/value totals, every trace of 12, actual source/PE/core
hashes and byte-identical positive roundtrips. Apart from the correctly recomputed
semantic revision hash, each malformed bundle changes only one node's Throw
effect to None; its recorded verifier diagnostic is the semantic missing-effect
refusal. No new execution of the 68/70 corpus is claimed for this read-only review.
Its identity is
`be726e60dfa06e6b478628aba8c20b910ec4d01b9bc46f1e17f302a0f7206c1c`.

## Implementation mapping and remaining gates

`JS-NUMERICS` owns exact integral lowering and the operation/width matrix.
`JS-IR` and `JS-STATIC-IL-IMPORT` own truthful effects on imported public records and
independent rejection of omitted effects. `JS-DCE` must consume those facts
when preserving exceptions and operand order. Their future production files remain
the numeric-lowering, IL-import, canonical-verifier and effect-analysis components
already assigned in those tasks; this record adds exact regression definitions,
not a second pipeline or an additional public record. The concrete existing
destinations include `src/JavaScript/Korda.JavaScript.Lowering/Numerics/`,
`packages/javascript/runtime/numerics/`, `tests/JavaScript/Numerics/`,
`tests/JavaScript/Conformance/Fixtures/numerics/` and
`src/JavaScript/Korda.JavaScript.Optimizer/Local/`.

These eighteen public fixture roots are authored C# operators and observation
helpers. **New BCL member credit is zero.** The actual 64 original BCL bodies and
3,210 inputs are an affected shared-core regression recorded separately, not
evidence that every numeric BCL overload now executes. Complete conversion,
floating representation, generic math, parse/format, widened arithmetic and
optimization acceptance retain their inherited results and outstanding branches.
No timing or allocation result is claimed here. All future product tasks remain
`planned_candidate` with `implementation_authorized: false`.
