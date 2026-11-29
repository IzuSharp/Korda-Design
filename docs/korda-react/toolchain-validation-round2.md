# Original C# debug origins in the round-two compiler

Status: active Linux research, JS-C04/JS-C12 candidate. This is a bounded original
source-map and debugger integration result. It supplements FS-E04's earlier
Babel/Vite map composition probe; it does not claim a complete IDE extension.

## Executed chain

Two real C# source files compile through Roslyn Emit, portable PDB decoding, owned
method/IL origins, static typed import, ordinary and optimized lowering, Babel AST
locations, printing and Source Maps. Alpha.Branch checks a negative argument,
throws InvalidOperationException on that branch, or returns `value * 3 +
Beta.Adjust(value)`. Beta.Adjust returns `value + 7`. The inputs are 2 (result 15)
and -1 (the real generated exception path). Both methods contribute 17 imported
instructions/origin markers.

Each emitted IR instruction retains its exact method identity and IL offset.
The origin table resolves that pair to its portable-PDB sequence point, including
the defining source file. The host transport uses zero-based source coordinates;
Babel locations require one-based lines and zero-based columns. No source span is
inferred by searching a generated name or matching source text.

Before applying user origins, assign every parsed generated AST node an explicit
virtual generated-control source and retain that exact intermediate text as
sourcesContent. Overwrite only statements belonging to a known IR origin with the
C# source span. Unmapped compiler control must remain visibly generated. Merely
removing its Babel loc is insufficient: the tested generator propagated a preceding
C# location into later wrapper mappings, making Module.invoke appear to belong to
Beta.cs. A generated-only line reset did not remove segments Babel had already
emitted with that false source. Explicit generated-control provenance fixes the
cause. Both actual C# files retain their exact original contents in the map.

## Actual Node Inspector observations

Run Node 24.22.3 with `--enable-source-maps` and use its real Inspector protocol.
Resolve the selected Beta.cs line against the debugger's actual breakable generated
locations, then map candidate locations back to the defining C# file/line. A
source-map token position alone can precede a non-breakable location; accepting the
engine's nearest relocation without checking its origin can stop in generated
control code instead.

| Check | Ordinary output | Optimized structured output |
| --- | --- | --- |
| Breakpoint selected on Beta's `value + 7` statement | Actual pause maps to Beta.cs line 5, column 8 (zero-based column) | Same source position |
| Paused parameter storage | Inspector evaluates the real argument slot as 2 | 2 |
| Normal generated return | 15 | 15 |
| Negative input error stack | Throwing frame maps to Alpha.cs line 7, column 13 (display coordinates) | Same source position |
| Generated API wrapper frame | Explicit virtual generated-control source | Explicit virtual generated-control source |
| Original C# contents | Both embedded sources byte-for-byte equal input files | Same |

This is real execution, a real breakpoint and a real emitted stack. The inspector
probe reads the generated argument slot; it is not evidence that a complete
source-language expression evaluator or all original local names are implemented.
The fixture uses two documents specifically to avoid treating one source file's
local origin IDs or positions as globally unique.

## Production algorithm and acceptance boundary

JS-SOURCE-MAPS owns propagation/composition, generated-control origins, source
content policy and original/generated coordinate conventions. JS-DEBUG owns the
runtime/debug manifest, breakable-location resolution and IDE adapter. Retain
ModuleIdentity for every map unit and qualify cross-module diagnostics. PDB spans
serve debugging; they are not stable call-site identities for optional argument,
React freshness or key-order semantics. Those use the independently verified
pre-Emit semantic binding channel.

A source breakpoint resolver intersects reverse source-map candidates with the
engine's possible breakpoints and verifies each resolved position's original
module/file/range. If optimization removes the operation, report that fact or a
specified nearest surviving user operation; never invent a source location for a
helper. Locals/parameters/captured/hoisted values need explicit typed storage and
lifetime metadata, with an OptimizedOut state. Native JS identifiers alone do not
identify C# variables after lowering or bundler renaming.

Reconstruct this fixture from the two method definitions above, preserving the
specified source lines, and compare the actual debugger/stack observations in
both modes. Additional mandatory product cases are multi-module local-ID reuse,
async/iterator suspension, closures, optimized-out variables, bundler map
composition, watch rebuild invalidation, browser breakpoints and source-content
exposure policy. Their algorithms/contracts are required; this two-method result
does not count them as already executed.
