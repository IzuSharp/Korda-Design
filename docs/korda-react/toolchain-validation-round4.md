# Independent ESM loading and immutable generations: round four

Status: active Linux x64 research, 2026-11-30. This continuation closes selected
independent-chunk questions from TG-R3-05/10 using the actual public C03 route.
It does not replay historical generator, Vite, debugger, package-installation or
process-publication suites. It does not accept a complete SDK or optimizer.

## 1. Executed path and exact boundary

The shared producer invokes official Roslyn Emit, reads the resulting managed IL
and writes the declared `BoundModule`/`RegionBody` records. An independently built
.NET verifier checks that transport. A separate Node consumer reads verified C03,
emits static JavaScript, and prints ordinary and compact ESM with Babel. Ordinary
methods do not use a generic IL interpreter. Compact is a printer format, not an
optimization pass. The manifest writer and loader described below are independent
consumers of these outputs. The original DLLs execute separately in collectible
.NET load contexts as the result oracle.

The installed environment is Linux x64, SDK 11.0.100, runtime 11.0.0, C# 15,
Node 24.22.3, Babel parser/types 8.1.3 and generator 8.1.4. Actual SDK Roslyn reports
`5.12.0-1.26529.118+297acf930fb0f5c07fd4e51d78e521b4ad2e5d1f`; this is not silently
identified with the separately pinned Roslyn source/package commit. The common
contract DLL contains 807 public types from all sixteen declaration units,
aggregate candidate 0.4.0; C03 wire remains 0.2.

The emitted integer/static-field profile, independently compiled producer and
verifier, identity encoding and refusal boundaries are specified in
[il-closure-validation-round4.md](il-closure-validation-round4.md). This experiment
adds cross-module delivery and registration; it does not infer support for all
C03 nodes, arbitrary dynamic code, complete public ABI hashing or browser delivery.

## 2. Native Node controls establish host behavior

Ten small native ESM controls execute independently of generated C#:

| Control | Observed Node 24.22.3 result |
| --- | --- |
| Before lazy import | Module evaluation counter is zero |
| Three simultaneous imports of one URL | One evaluation and the same namespace object; the outer Promise objects are distinct |
| Query and fragment variants | Separate module instances and static counters |
| Symlink to the same real path | Same namespace as the canonical path |
| Evaluation throws, then file is rewritten | Same cached error object; the replacement body does not evaluate |
| Missing file is created after resolution failure | First `ERR_MODULE_NOT_FOUND`, then a successful value of 42 |
| Syntax error is repaired at the same URL | First `SyntaxError`, then a successful value of 7 |
| Deferred cyclic imports | Successful value of 28 |
| Eager read through a cyclic temporal dead zone | `ReferenceError` |
| Query on a parent module | Does not propagate to its relative sibling import; direct and parent-exported sibling objects are identical |

The syntax control disproved the initial harness assumption that a parse failure
would remain cached like an evaluation failure. The observed successful retry is
retained; it is not a repaired Node defect. These are native host controls, with
no generated-language or BCL member credit.

The exact-version [Node ESM documentation](https://nodejs.org/download/release/v24.22.3/docs/api/esm.html)
and [ECMAScript 2026 cyclic module evaluation](https://tc39.es/ecma262/2026/multipage/ecmascript-language-scripts-and-modules.html#sec-moduleevaluation)
provide the host model. Korda additionally imposes immutable generation URLs;
its publication policy need not inherit every native retry behavior.

## 3. Actual separately compiled chunk fixtures

Compile three DLLs with deterministic Emit and portable PDBs. `ChunkCore` defines
`Counts.Runs`, `Counts.Failures` and `Arithmetic.Add(x) = unchecked(x + 3)`.
`ChunkApp` reads those two counters without referencing the lazy DLL. `ChunkLazy`
contains two explicit static initializers:

- `State` increments Runs and sets Counter to 100. `Get(x)` returns Add(x)+Runs;
  `Tick()` increments Counter.
- `BadState` increments Failures, then computes `1/(Failures-1)`. `BadRead()` reads
  its initialized field, thereby observing the failed initializer.

The g2 body adds ten to Get without changing its signature. The g3 body changes
Get to two Int32 parameters and adds the second argument. Compile/import each
complete input generation independently. Public C03 contains three modules,
eight method definitions and four fields; g1 has 101 expressions and g2/g3 107.

For each of ordinary/compact and g1/g2, the actual generated route and original
.NET DLLs agree on the complete record:

| Observation | g1 | g2 |
| --- | --- | --- |
| Runs before and immediately after lazy module installation | 0, 0 | 0, 0 |
| Two concurrent requests for Get(10) | 14, 14 | 24, 24 |
| Inputs Int32.MinValue, -1, 0, 5, Int32.MaxValue | -2147483644, 3, 4, 9, -2147483645 | -2147483634, 13, 14, 19, -2147483635 |
| Two Tick calls | 101, 102 | 101, 102 |
| Final Runs and Failures | 1, 1 | 1, 1 |

Both BadRead calls throw `System.TypeInitializationException`, with message
`The type initializer for 'Research.Lazy.BadState' threw an exception.` and inner
`System.DivideByZeroException`, message `Attempted to divide by zero.` The second
outer exception is the same object. The shared runtime's corrected initializer
owner resolution and cached exception wrapper are exercised; ESM installation
itself does not eagerly run the managed initializer.

The four routes have zero complete-record differences. Concurrent loads return
the same namespace and install the lazy module once. This is same-isolate
asynchronous scheduling, not parallel execution of managed methods on threads.

## 4. Actual reciprocal metadata and initializer cycle

Bootstrap a temporary CycleB declaration, compile CycleA against it, then compile
the final CycleB against CycleA. Only the final two DLLs participate in import and
execution. A's initializer calls B.Bump and sets A.Value=17. B's initializer calls
A.Bump and sets B.Value=23. Each Bump increments its own counter. Both Read roots
sum the two counters and two values.

The final metadata graph is genuinely A→B→A. Its public C03 has two modules,
six methods, four fields and 86 expressions. The loader imports every required
namespace and registers the complete group before any managed call. Immediately
after registration the initializer-state table is empty. Ordinary/compact crossed
with first-call A/B gives four independent runtime instances. Original .NET and
all four generated routes return 42 for the first read, ReadA and ReadB; their
four stored fields are 1, 1, 17, 23. Recursive initialization observes the legal
partially initialized state without turning ESM evaluation into a managed cctor.

## 5. Manifest production derives facts from verified inputs

The research writer uses the real public `ArtifactManifest` and `OutputArtifact`
records. Its private generation envelope version 2 adds admission receipts without
changing those public records or their wire version. For each module it:

1. Checks the canonical-byte hash and the exact contract and current verifier DLL
   hashes in the independent proof. A successful proof from an older verifier is
   insufficient.
2. Finds the one actual BoundModule by complete ModuleIdentity. Independently
   hashes that module's minified wire JSON, read with `JsonElement.GetRawText`.
   The producer revision and emitted registration must carry that same hash.
3. Reads the actual PE assembly/module identity, MVID and content hash. Logical
   identity remains separate from revision and semantic content.
4. Derives required modules from actual C03 dependency-provider identities,
   excluding self and deduplicating complete identities. Both the emitter's
   registration descriptor and the caller's claimed dependencies must agree.
5. Checks the exact ordinary or compact output hash against the emitter receipt.
   A correctly rehashed file attached to the wrong truthful PE identity is refused.
6. Reconstructs the emission-recipe fingerprint from a fixed-order eight-string
   JSON array: recipe version, consumer source hash, runtime-template hash,
   contract DLL hash, verifier DLL hash, Babel parser version, Babel generator
   version and output variant. Every source/provider identity is checked against
   the actual current file. Runtime has its own recipe variant and receipt.
7. Computes a bounded public ABI from the fixtures' actual public types, methods,
   return/parameter/ref shape, generic arity, staticness and fields. This fixture
   algorithm is not a claim to hash every attribute/default/export/layout input
   required by the complete public ABI contract.

Each generated module exports a registration descriptor with schema, complete
ModuleIdentity, PE hash, per-module semantic hash, required modules, recipe
fingerprint and ordinary/compact variant. Its static `install(runtime)` registers
that descriptor and emitted bodies. The runtime module exports its recipe
fingerprint. No module embeds the whole bundle hash: a private lazy-body edit
must not rewrite otherwise unchanged App/Core modules.

The independent C# writer and Node loader agree on canonical manifest/envelope
hashes. Text is UInt32 little-endian UTF-16-unit length followed by UInt16 units;
counts and artifact lengths have explicit UInt32/UInt64 widths. Arrays use
specified ordinal sorting and complete module-key framing. Domain/version,
profile, ABI, outputs, dependency identities, public ABI and registration receipts
are included; a manifest does not include its own hash. This is integrity and
pipeline binding within the trusted compiler/publication boundary, not a digital
signature or proof that arbitrary adversarial JavaScript implements an IR.

## 6. Loader algorithm and atomic registration

Admission copies and recursively freezes the generation envelope. It checks
schema, ABI, exact resolved Linux/x64/Node policy, module scopes, complete module
and dependency uniqueness, output paths/kinds/lengths/hashes, registration-owner
and dependency consistency, eager roots, individual manifest hashes and the final
envelope hash. A logical profile named Node is insufficient when its resolved
policy fingerprint differs.

Every allowed output is a simple relative `.mjs` filename. Resolve its real path,
reject missing paths or symlink aliases, read its bytes, and verify length/hash
before native import. A process-wide URL-to-content registry binds each physical
file URL immutably, including failed evaluation attempts. Changed bytes require
a new generation URL. Parent query strings are not used to version a dependency
graph. After import, compare the namespace's descriptor or runtime recipe against
the admitted receipt: this also checks stale namespaces that Node cached through
an earlier import outside this loader.

Collect the transitive module dependency group with a visited set, then import
all namespaces before installation. Import waits never depend on another member's
registration, so a valid cycle does not deadlock. Serialize the synchronous
registration phase for concurrent loads:

1. `beginRegistration()` returns an opaque transaction token.
2. Each install must actually register its expected complete descriptor exactly
   once through the controlled registration facade; a matching exported descriptor
   with an empty install is insufficient. It stages methods, fields and types.
   Managed calls and field access are forbidden during staging.
3. `commitRegistration(token)` validates duplicate/owner requirements and the
   complete dependency set against existing plus staged modules, then atomically
   replaces the registration maps.
4. Only after commit does the loader mark the complete group installed. A thrown
   install, invalid transaction or unsupported asynchronous install discards the
   staging state and permanently invalidates the whole runtime generation.
   Previously exposed runtime handles reject managed operations as well. A failed
   generation cannot be retried as if its earlier partial installation succeeded.

The loader does not transplant live state into another runtime. A request captures
its generation before awaiting import. A later published generation uses another
runtime and another immutable path. Incompatible ABI requests fail before loading
the changed module.

## 7. Generation and negative controls

Four generated controls execute:

- Hold g1's lazy import at a barrier, start g2 and obtain 24, then release g1 and
  obtain 14. Their counters independently produce 101/102 and 101.
- Mutate the original caller-owned manifest object after loader construction;
  the frozen snapshot still returns 14.
- Change only the private lazy body: App/Core emitted bytes and all public ABI
  hashes remain unchanged; Lazy bytes change.
- Compile the real two-parameter g3 signature. Its public ABI changes. An old ABI
  expectation is rejected before lazy import; the admitted new consumer returns
  34 for Get(10,20).

Twenty-two authored refusal controls cover envelope/module schema, runtime/module
ABI, generation and scope, profile, missing output, query alias, kind, length,
hash format, duplicate path/module, stale manifest/envelope, missing/duplicate
exact dependency, missing eager root, corrupted file, missing file and symlink.
All pass on the current generated fixtures. These controls are bounded checks;
independent review then deliberately tested mechanisms they did not exercise.

## 8. Independent review counterexamples and repairs

The first independent review reproduced all eight generated/native route records
without differences, then found five real admission defects in the earlier
writer/loader. Their original inputs and observations remain retained locally:

| Counterexample | Original observation | Required repair |
| --- | --- | --- |
| X01 remove actual App→Core dependency in writer input | Writer seals it; loader marks App installed, then Start fails on an unloaded field | Derive and compare dependencies against actual verified C03 |
| X02 swap actual App and Lazy JS files under truthful PE identities | Writer recomputes hashes and accepts; Start fails on an unloaded method | Bind actual output bytes to the emitter receipt and module registration owner |
| X03 overwrite g1's physical directory with correctly sealed g2 | A new runtime returns stale g1 value 14, despite g2 byte hashes and expected 24 | Immutable URL/content binding plus cached-namespace semantic/recipe checks |
| X04 replace resolved policy with zero hash and reseal | Loader admits and executes | Compare actual resolved policy and current host compatibility |
| X05 register Lazy, then throw from install | Get(10) remains callable with value 14; retry fails on duplicate registrations | Stage a dependency group atomically; poison the entire generation after failure |

These are mechanism defects, not passing tests with altered expectations. The
revised writer/loader and shared registration runtime implement the repairs in
sections 5–6. Root execution repeated the eight affected generated routes, four
generation controls and twenty-two original refusals. The independent reviewer
also executes all eight native/generated routes without differences and rejects
external-preimport stale module/runtime namespaces, stale consumer/runtime/proof
receipts and recipe-field inconsistencies.

The reviewer then found X13: an install body omitted registration while exporting
a truthful descriptor. The first revised loader still marked it installed. The
final facade requires exactly one matching actual registration per install; X13
now fails the generation, leaves the installed set empty and rejects Get through
the already exposed runtime. Final review executes seventeen named assertions
covering the original fixes and new controls, with source/binary hashes unchanged
before and after. Its result SHA-256 is
`f432ad99ffc9d070bfcdc96609064460ca3e675e780cff5d2cff904b50cd6d16`; final loader source
is `61305cc92fe2d60b3b90742582f7df022ad93bfe257eb51cabcd14e08f2bfea2`.
The writer already rejects post-emitter changed code. X05/X13 deliberately reseal
a fault-injected package outside that writer to exercise installation failure;
they do not create a claim to sandbox malicious arbitrary JavaScript.

## 9. Evidence identities and reconstruction

The current common contract SHA-256 is
`4ce13a70956f425e6f1a837f7a27c11c2354d647bd594f95b1a663b956ba10c3`.
Verifier is `c6c94f3e1ffd05a3c670c9175d67bc9b14704a32da3b1e98af669987dc46fdaa`;
static consumer is `fb1c93524f4024ea96990042348a01319dca5a9550b9b1fb5cc5e41d42aeb551`.
The runtime-template hash is
`6d78673454f393b26e175883464a14d422fa880c7b448b97303cabbf5374619d`.
Runtime recipe is `acffb5bbc1253c6639a4c92484cb6221482664d9f3a1a8140424883166d2ff49`.

| Current artifact | SHA-256 |
| --- | --- |
| g1 canonical transport | `de45f17e1699b965ac57604dedb787788feb45dbdd6bc6a0f3ebc9d92f7756ec` |
| g2 canonical transport | `6a81a6a2cf41ab59590a02cefc7f9b1c424498b3952bdabad49a715935be646e` |
| g3 canonical transport | `e91203d831fdeb86a996111834c985f61d8539f19c40ba54d0b73767683185e1` |
| Cycle canonical transport | `13b7e383e458fb3ec081b3502a137b603c510756ebbf9a7eb9a47eae32c3ced9` |
| Independent manifest writer DLL | `820c88ee75d51c57318cbf367b9bd86c00488dc0ab2fd23706df5855537ad7e5` |
| Original-DLL native oracle | `e234e1f8220c4915331a573a35fc54bec31ea9968abea253f2d7022c00dbe2df` |
| Generated complete-record observations | `48e5a4f67b11e1e70d2aa5e05eedc1a6e6069e3d37249c36f5aa8dcd865a2ada` |
| Generation and 22-refusal observations | `50e73fbf4b1eb5b6972905dde2478db7014fd071e7e46b0e52cf8bd32a62ce1e` |
| Cycle observations | `aa0f3a5e61365431e270706d898de6273b58f50fb2ddd119eb706e041a2afa3f` |
| Native host controls | `99d792beabc7ae4ca29a992691dd7d1986af2e9b00bcbc85163aa3924ba2f1af` |

Hashes identify retained experimental evidence, not permanent downloads. Rebuild
from the explicit fixture algorithms, actual Emit options and shared C03 route;
re-run the independent verifier before emission, then produce both artifact
variants and manifest envelopes. Execute original DLLs in separate load contexts
and compare entire records, including exception identity. Reconstruct every
refusal from its stated mutation. Preserve dependency/body/signature differences
and inspect actual emitted-file hashes. No expected return values are inserted
into generated code. Only these formal algorithms, test definitions and
conclusions belong in the repositories; temporary implementations and reports do
not.

## 10. Remaining boundary and environment evidence

A fresh browser replay was attempted separately. `/usr/bin/chromium` is only a
launcher in this environment; `/usr/lib/chromium/chromium` is absent and the real
launch fails. No usable browser executable was found in the shared tool/cache
locations inspected. The installed Playwright 1.62.0 selects pinned Linux Chrome
Headless Shell 151.0.7922.34 (revision 1234). Its ordinary installation download
returns HTTP 403 `Site Unavailable`; all downloader retries fail. There is no new
browser or worker success result in this publication. Earlier explicitly
published Chromium evidence remains valid at its original versions.

The delivery adapter is not a replacement for browser, worker or SSR host policy.
Complete C03 object/reference/async semantics, actual browser delivery and
source-map/debugger composition of these new independently loaded modules remain
separate acceptance work. State-preserving hot replacement is not inferred from
new-runtime generation isolation. The earlier TG-R3-08–10 process/packaging/debug
results are inherited, not relabeled as re-executed under this core.

## 11. Actual Node worker isolation

Eight real `node:worker_threads` workers execute four combinations against the
same sealed generated modules: ordinary/compact crossed with same-artifact and
captured-generation scenarios. Each worker imports the loader, verifies its own
manifest, creates its own runtime and invokes the actual generated C03 entry keys.
Its entry script transports only bounded operation names and integer arguments;
it does not contain replacement implementations of Get or Tick.

For two workers using g1's identical physical module paths, Runs is zero before
and after lazy installation, Get(10) returns 14 in each, and their first/second
Ticks are independently 101/102. Explicitly invalidate one worker's runtime:
its next call rejects while the other still returns 14 and Tick advances to 103.
For each format, hold an old worker before its g1 lazy import, run g2 in a new
worker and obtain 24, then release the old worker and obtain 14. Both first Ticks
are 101. Real worker thread IDs are distinct; these are not same-loop Promise
substitutes for workers.

The result record is SHA-256
`f9b5c0445fa990f5ba22892a891a21fed5cd8b21ae385ea81db979713234f636` and retains every
package/output/runtime hash. An independent reviewer reran all four routes, observed eight distinct worker
thread IDs and checked every actual module byte hash against its manifest.
This demonstrates isolated managed runtimes in Node
workers, not a shared managed heap, CLR threaded-memory/locking semantics,
Browser Workers or automatic CancellationToken propagation. Worker termination
is harness cleanup, not evidence of managed cooperative cancellation.

## 12. Affected replay on the integrated values and numeric core

The common runtime and emitter changed for
[generated values](runtime-generated-values-round4.md) and
[exact integral exceptions/effects](numeric-validation-round4.md). Registration,
recipe admission, static initialization and emitted method bodies are therefore
actually affected. The coordinator reconstructs only this section's existing
g1/g2/g3 and cyclic source fixtures under the new frozen shared core, invokes the
independent public-C03 verifier, and emits both JavaScript formats. Fresh native
observations use these current fixture PEs. This is a necessary integration replay,
not additional scenarios or a replay of all historical toolchain research.

The shared version is `r4-c03-emitter/3-values`, with runtime fingerprint
`37855905369d476512e6007d8a68876d4d28d925047ca47df7e14883726b4855` and runtime bytes
`89bed3ace4471c21892169f022201dcf33d09c486ea63d71af730d78c0441da2`.
The actual manifest writer's only semantic source change is to require that exact
recipe version in both validation and recomputed recipe fields. It still verifies
actual current consumer, runtime source, Contracts, verifier, Babel versions,
module descriptors and artifact bytes. It does not start accepting arbitrary
recipe versions. Public ArtifactManifest wire 0.2, the private Generation/2
envelope and registration/1 descriptor are unchanged. The loader source is
byte-identical to the first publication.

| Executed affected check | Result on the new frozen core |
| --- | --- |
| g1/g2, both formats | Four native/generated complete-record routes agree; lazy installation does not run the managed initializer; exact failed-initializer caching remains intact |
| Generation and upgrade controls | Captured generations remain 14/24 with separate statics; immutable snapshot holds; only the private Lazy body changes code while its ABI remains the same; the actual signature upgrade rejects the old consumer and returns 34 for the new one |
| Manifest/path/content mutations | All original 22 authored refusal definitions are rejected |
| Real cyclic PE/module initialization | Four first-entry/format routes preserve all three reads of 42 and the original static-state observations |
| Real Node worker isolation | Eight actual workers execute two scenarios in two formats, giving four combinations; independent 101/102 counters, surviving-worker 103 after explicit invalidation of its peer Runtime and before terminating either thread, and old/new generation results all agree |
| Independently authored review controls | The coordinator reruns the unchanged seventeen assertions and eight baseline routes, changing only output-stage paths; all pass |

The last row is explicitly **coordinator execution of independently authored
controls**, not a claim that their original author performed another fresh review.
It again observes the actual manifest writer's refusal of missing declared
dependencies, swapped output ownership, stale emitter/verifier/runtime facts and
recipe inconsistencies. Real module installation faults, empty installation,
cached stale namespaces and reused URLs remain refused, with failed generations
poisoned before later calls. The five actual C03 layout/copy/closure refusals and
two missing-layout-provider rollback routes are recorded in the values increment,
not added to this established seventeen-assertion count.

| New publication identity | SHA-256 |
| --- | --- |
| g1 public C03 transport | `1dfe23c03a3e05346c1c6b7bf532556f5743ead794753e8bba0d8dd0252adebf` |
| g2 public C03 transport | `6976f2b3a1b9aa0fec3ea5bc897e85c582f07be83f3a158d58aeba813a570968` |
| g3 public C03 transport | `496e112b56ba906cec0bc535dd6dea2e0b0f99006253815883fc64e81c83f893` |
| Cyclic public C03 transport | `f42da0fc0df7ee5a7ed2114546fd01a66a38a57739a5bee61a837980ee0105b6` |
| Manifest writer source / binary | `9b9cd83c0f71d8b4c92632618173de2183b2b45df34689cf514fd641db47ec44` / `8318f1a1a38d6f3c1bca29e2438ca3cab5d060e54ceec437b174768cd1b8c4c5` |
| Unchanged loader source | `61305cc92fe2d60b3b90742582f7df022ad93bfe257eb51cabcd14e08f2bfea2` |
| Generated complete records | `6c7dd0dd81af6a5aa3a93fcb6f069851fdf5f7b3e58782a31da814282a952b9c` |
| Generation and 22-refusal observations | `a8efeb50658c132e37ee43546b8cfd97f08abdd732fea81031ffb4ca35f73606` |
| Cyclic observations | `3a0db9800f9c5de7c75a75c05bc8f4e7c58a0b41d1da22814863ff8bf8c3e59e` |
| Eight-worker/four-combination observations | `ae137c90618b734a55465f7310e78d829c79c70df36eb7969236685ebb933e18` |
| Coordinator replay of independent controls | `a6071371a7783ec2295f6088b427583e93038ee625639c69c1065220852a189b` |

All eleven frozen core source/binary/contracts assets are checked after these
replays and remain unchanged. The unchanged native Node engine controls are
inherited without another execution. This increment performs no browser run;
the concrete browser executable/download block in section 10 remains. Shared
managed memory, full ABI coverage, state-preserving replacement and optimized
source-level debugging are not inferred from these passing affected routes.

## 13. Actual reference resolution can precede the requested hint path

The independent started-property-policy review exposes a separate build-fixture
failure on SDK 11.0.100. Two revisions of `PolicyOracle.dll` have the same assembly
name/version. The review first builds against the original binary into a custom
`bin-before` directory inside the project, then changes `HintPath` to the repaired
binary and builds into `bin-after`. Both custom directories fall within the
project's default item globs. The second executable actually loads the original
binary. Its seven observations are preserved as a stale-reference execution and
are not credited to the repaired policy. A subsequent Rebuild with an absolute
current hint still copies the original binary; the binary-identity check rejects
that result before another semantic execution.

The actual `ResolveReferences` output identifies the cause. `ReferencePath` and
`ReferenceCopyLocalPaths` retain the requested current `HintPath`, but their
`FullPath` points to the old DLL in the custom output subtree and `ResolvedFrom`
is `{CandidateAssemblyFiles}`. The installed SDK's
`Sdks/Microsoft.NET.Sdk/targets/Microsoft.NET.Sdk.props` places that search source
before `{HintPathFromItem}`. Its `Microsoft.Common.CurrentVersion.targets` passes
the project's `Content` and `None` items to the candidate-file parameter. This
matches the official [reference-resolution search rules](https://learn.microsoft.com/en-us/visualstudio/msbuild/resolveassemblyreference-task)
and [SDK search-path explanation](https://learn.microsoft.com/en-us/visualstudio/msbuild/troubleshoot-assembly-references).
Rebuild does not change the declared search order. This is an input-isolation
error in the review project, not an observed SDK defect.

For this single-source review project, `EnableDefaultItems=false` plus an explicit
`Compile Include="Program.cs"` removes prior artifacts from the candidate input
set. The final build's copied and actually loaded policy hashes match the repaired
binary. The same seven C# control definitions now give one admitted native
serialization, two installation refusals and four operation-entry refusals;
29 independent assertions pass. The policy implementation is unchanged by this
build correction. The complete serializer scope and failure distinctions belong
to [the Full Stack record](full-stack-validation-round4.md).

| Actual build/review identity | SHA-256 |
| --- | --- |
| Original policy actually selected in the rejected build | `2d1b46a6b0753ac07ccbc659bd1b3ba9a69f34c3654692d12cb3c0ee329d67db` |
| Repaired policy requested and finally loaded | `20d5a1aa9bf62c50e54b2e93adef2708207df534659704e854fca028a1893b38` |
| Installed SDK common targets / SDK props | `85fef9a5d1f8b3652572ffad3533e4a236593e975ee60f7cf408b2b8056da205` / `7fd232e82336f58e087b850af9bfb3522320c0b1807049cd13ca73d319e0383f` |
| Actual reference-resolution output | `a464242dfa907ea5347ed4b08af74031c75b7d1569af7bbd1b24df730c2a5a8d` |
| Unchanged seven-control source | `b0294bb7bf5c336ceded597fee96e44c16fdf0c2a5508e8a66938482193880c8` |
| Explicit-input project / final reviewer binary | `9be07d48c24de0e199fe2883f07fc8cf4ec440219db010dc89b5189fcdd28ab5` / `07bebf4a53b67f96d3b9272550b0d20c1b2f55ad1d33acefb5aa0a39dc43d1d4` |
| Final seven-control review / source-and-resolution audit | `096dbf346f894e1188305a4c6db30f5cd4aea36ad363302e12b881ad03e9cf7a` / `64b1d387c1721cba9460df01693f687aa9954c4a8068f8879abfb0ba48d60123` |
| Independent read-only SDK/input-resolution cross-review | `b75674245e306d0f69b1c9b09de5d516ef0440e4e9e3d12dafe121354b74c8c5` |

The independent cross-review checks thirteen source, selected-path and identity
facts against the actual SDK files and both resolution-output tables. It does not
rebuild the fixture or add another seven-case execution.

JS-BUILD must capture the actual resolved compiler/reference inputs after SDK
resolution, including the selected path/content and resolution provenance. A
requested hint or matching assembly name cannot substitute for that observation.
Generated output, history and cache directories must be excluded from source and
candidate-item discovery, or deliberately included in the declared input graph.
The production SDK should retain legitimate user resources and normal MSBuild
resolution semantics; the review project's explicit-item setting is not a blanket
replacement for arbitrary application item lists. Cache/watch decisions must
account for the effective item and resolution inputs, then verify the selected
bytes. This measured case strengthens those obligations without claiming a new
complete watch, SDK or package-upgrade acceptance campaign.

## 14. Affected replay on the array and dependency-admission core

The [array integration](runtime-arrays-round4.md) changes emitted parameter
metadata, String carriers, entry generic arguments, registration recipes and
public-body/field dependency checks. The coordinator therefore rebuilds this
document's existing g1/g2/g3 and cycle publications from their original source
definitions on the frozen array candidate, then repeats their affected native,
ordinary/compact and real-worker routes. This is current integration evidence,
with no additional scenario or BCL-member credit.

The seal is
`ac6f0b2adbc370bc17855fb9936a12840d05fe8be466be12df5f203cb28c5022`.
The recipe is `r4-c03-emitter/4-arrays`, Runtime fingerprint
`88aad3c5b1fb08578d53749ce8c21bdea644db7d786805db20125e0d7354d80a`
and emitted Runtime SHA-256
`fd7ccd5984771da79b17c985cf167276dd042847abc872d36b834fe54bd2fa39`.
Current C03 proofs require `r4-c03-dependencies/2`; method bodies now use the
versioned public RegionBody content domain described in the array record. Old
raw-IL requirements are not relabelled as those semantic hashes. Fresh imports
and current verifier/consumer receipts cross this boundary.

The manifest writer changes only its two required recipe-version literals from
the values recipe to the array recipe. The loader source is unchanged. Public
ArtifactManifest wire 0.2, Generation/2 and registration/1 remain unchanged.
Both the writer and loader continue to check the actual artifacts and admitted
recipe fields; changing a version label alone does not admit stale output.

| Actual affected execution | Result |
| --- | --- |
| g1/g2 in ordinary/compact | Four complete native/generated records agree, including lazy installation and failed-initializer identity |
| Captured generations, immutable snapshot, private body and signature change | All four existing generation controls pass; old/new calls remain 14/24, and the new signature returns 34 only to its matching consumer |
| Authored manifest/path/content negatives | All 22 existing refusal definitions pass |
| Reciprocal cycle, first A/B in both formats | Four routes retain the expected reads and initialization state |
| Node worker_threads | Eight actual workers complete four original isolation, explicit Runtime-invalidation and captured-generation combinations; thread termination is later harness cleanup |
| Independently authored controls executed by the coordinator | Eight baseline routes have zero differences; all seventeen admission/rollback assertions pass |

| Current artifact or observation | SHA-256 |
| --- | --- |
| g1 / g2 public C03 | `14407ba14b7adf5ac817ba2b3e0242e3395442336bb8b09955d83f07b0b4088e` / `24b631b74cd1b85be982b4974993ccee02cf738e9eb5919f33f45e9c64b13998` |
| g3 / cycle public C03 | `ca69688361a24431cfafd27dc582348036d490979f70047768908c5a18a3a8a1` / `79ea29272fff5a6f6d326e7887d369e65bfe6a0168ee14b0e5963e2bbd51c005` |
| Manifest writer source / binary | `d632808e00ed0487d44a294e6a67f3e32a78500994253fe30b22a0dccf654305` / `554150fba2d015e05d4a03e116750934a24e1ba322b7bdf6425fbf751678b5a9` |
| Unchanged loader | `61305cc92fe2d60b3b90742582f7df022ad93bfe257eb51cabcd14e08f2bfea2` |
| Generated complete records / generation and refusal records | `c77387b11a906fb09c7d41c1535677ee465b0c23f0fd493d801268832e0efc41` / `6cbf9f37685e6ca40fa4b2481cbbeb960602a7c7bff5a099a46753bb78181e5f` |
| Cycle / worker records | `aa0f3a5e61365431e270706d898de6273b58f50fb2ddd119eb706e041a2afa3f` / `29d3dd586ab656ac91d3a8ffe80f2189b9d18d2d8be9116a14d1d64a33d47d29` |
| Coordinator execution of independent controls | `4b4e4f2cb45407f2013b2c80d42f2bb49683373d74f5e5cec016b10c38a67f2a` |
| Full affected execution/identity receipt | `35ab10f7f0d736edff5a2730dd29199790994faa5010ccb79d6f1989cec03480` |

All eleven core and six auxiliary rehasher assets are checked before and after
this replay and remain unchanged, as do the writer and loader during execution.
The separate original ten native Node host controls are inherited. There is no
new browser run, source-debugging campaign, shared managed worker heap, complete
generic ABI or state-preserving hot-replacement claim. The concrete browser block
and the remaining toolchain research stay open.

## 15. Affected replay on the managed-object core

The [managed-object integration](runtime-managed-objects-round4.md) adds instance
method identities, class field storage, constructor invocation and receiver
operations. The coordinator repeats the established eight-stage publication and
execution procedure on its frozen candidate. It freshly prepares the same
g1/g2/g3 and reciprocal-cycle sources, independently verifies public C03, emits
both formats, writes the actual artifact manifests, and runs the existing
generation, cycle and Node worker controls. This is a necessary affected replay;
the original scenario definitions in sections 1–10 remain its reconstruction
inputs, and it adds no feature or BCL-member credit.

The core seal is
`38a5cafb0d416bcd3ed649bbed878b8bcca1a87ea73f3726e18c6bbce03f905b`.
Its recipe is `r4-c03-emitter/5-managed-objects`, with Runtime fingerprint
`33436288c7be71add9d2bd6799df9db6151585f8c2957d00a2a24ae9aab068e7`
and emitted Runtime hash
`17c09d41c7695d84dca617fed0daa60645c10b36d6d9abc88246a43e1993d51f`.
Public Contracts, the `r4-c03-dependencies/2` content domains, ArtifactManifest
wire 0.2, Generation/2 and registration/1 are unchanged. The manifest writer
changes only its two expected recipe literals from the array recipe; the loader
source remains byte-identical. Current verifier and emitter receipts still bind
actual input and output content.

All four ordinary/compact g1/g2 routes match the fresh native observations. The
four generation controls retain old/new results 14/24, independent static state,
an immutable generation snapshot, and result 34 only for the matching changed
signature. All 22 established authored manifest/path/content refusals pass.
The reciprocal cycle completes all four first-A/first-B routes. Eight actual
Node workers complete the four existing isolation, explicit Runtime invalidation
and captured-generation combinations. In the isolation pair, one Runtime is
explicitly invalidated and the other worker still returns 14 and advances its
counter to 103; both threads are terminated afterward. This sequence does not
test calling the surviving worker after terminating its peer thread.
The coordinator also executes the unchanged independently authored
control program: eight baseline routes have no differences, and all seventeen
admission/rollback assertions pass. That is a new execution by the coordinator,
not a new execution by the original control author.

| Current artifact or observation | SHA-256 |
| --- | --- |
| g1 / g2 public C03 | `b9954213c7c44468f4e11461e0d2a3e64876804fb1fc4eae4c20355c49bec703` / `51c0c9f074771c74e69b244b54c8b91fea0700d0fd705289c3b07bded6e34a90` |
| g3 / cycle public C03 | `1581567809b9c4a3c37f2dd7799bcd73c1eb9051eae3a02d7b6cdb06da507d26` / `d796fad99055d141bbbfc1a169e17a515631e2fbb33f8bd45722f8123fa989c6` |
| Manifest writer source / binary | `a4225bbb3bfbe6b7b1028505d42b3c352dc98c5be945d5291e26da19d061558e` / `0e152ea12e694644514d94cf36bbc8cb45f1eb8c4b48bfa5ef84dd15a0996f6b` |
| Unchanged loader | `61305cc92fe2d60b3b90742582f7df022ad93bfe257eb51cabcd14e08f2bfea2` |
| Generated complete records / generation and refusal records | `682d55e1542ac11aeaba0fb3d86e2ad025abc849bcef0fce7e0b9e11257dbd25` / `651bea5c5cdd4e29507eb0653e0109564e0d7e2e4bc5988a98fb7901135e8ab2` |
| Cycle / worker records | `e7cafbcdfc394eecb9bbc037b8c873a66a074d88220af6e25e2e53549c2879bd` / `397d79e2812c409c0c9b65fecc00b5fedfb890ebf0f51b2839e0db6b8e47dede` |
| Coordinator execution of independent controls | `278c206c553622de5faa7973a0f08876aec784cbee385d8d3a5361ce1aeb3ebc` |
| Full affected execution/identity receipt | `ab3a0239d3f91b76a07464d105bf0ae7bea1b8f183a5738696bcaa2887789467` |

All seventeen core/helper assets, the writer source/binary and the loader remain
unchanged throughout this replay. The original ten separate native host controls
are inherited without reexecution. No new browser, debugger, complete generic
ABI, shared managed worker heap or state-preserving replacement acceptance is
claimed. In particular, the managed-object behavioral review does not replace
the separate unresolved interface-dispatch and wider lifetime obligations.
