# C# JavaScript Target Profile

Status: proposed design, round-two candidate version 0.2.0. This document defines contract JS-C01;
JS-C02 and JS-C05 are specified in [compiler-frontend.md](compiler-frontend.md)
and [runtime-semantics.md](runtime-semantics.md). It describes the required product,
not a claim that the research prototype already implements it.

## Product and language baseline

Korda is a JavaScript compilation target for C#, with a compatible managed library
surface and explicit JavaScript interoperability. Its minimum product capability
reference is stable Kotlin/JS plus Kotlin Wrappers. The independent C# inventory
in [language-coverage.md](language-coverage.md) governs language scope: a feature
does not disappear because Kotlin has no equivalent. The profile includes stable
C# 15, .NET 11 reference semantics, browser and Node execution, npm libraries,
separate modules, shared application logic, debugging and normal local builds.
Version and source evidence is in [dotnet-sources.md](dotnet-sources.md).

The production compiler consumes source projects and emits ordinary JavaScript,
TypeScript declarations, source maps and a linkable semantic module. No CLR,
WebAssembly runtime or server renderer is required by ordinary client output.
Specific host features can have optional adapters, but those adapters cannot
replace the general JavaScript backend. React uses the single typed Props model
defined in [react-props.md](react-props.md); the language profile also serves
non-React browser programs, Node programs and shared domain libraries.

All stable language constructs have an implementation track. A prototype that
only translates arithmetic, or an example that renders one React component, is
evidence for that bounded route. It is not acceptance of this profile. Implementation
sequencing can put a capability in a later wave; it cannot relabel missing work
as a platform impossibility.

## Four independent coverage axes

Every capability record has four results. They must not be inferred from each
other, and none is a substitute for runtime tests.

| Axis | Question | Example of a distinct result |
| --- | --- | --- |
| `language` | Can correctly bound C# use this construct internally, preserving observable C# semantics? | `long` arithmetic is exact and wraps or throws correctly |
| `library` | Which exact .NET members have compatible implementations, including exceptions and edge behavior? | `Int64.Parse` is a separate implementation from the `+` operator |
| `import` | Can native JavaScript values/functions be described, checked and used from C#? | A JS `bigint` can be accepted as a checked `long` boundary conversion |
| `export` | Can JS/TS callers invoke the API with an honest generated declaration and boundary policy? | A public `long` can export as `bigint`; JSON still requires a separate wire representation |

Each axis uses `planned`, `implemented`, `verified`, `host-adapter`,
`restricted-with-proof`, `not-applicable`, or `research-open`. `Verified` must
identify the symbol/construct, fixture, oracle, compiler/runtime versions and
host. `Research-open` creates an owner and experiment task; it is not permission
to omit the feature. `Restricted-with-proof` requires the exact observable
contract that the selected host cannot provide, the source of that limitation,
and alternatives evaluated. No current research result establishes blanket
non-support for generics, structs, async, dynamic, reflection, refs, pointers,
expression trees or union types.

The initial coverage state is `planned`, with the bounded observations in
[semantic-validation.md](semantic-validation.md). A row can record a successful
semantic model or upstream compiler test without promoting the whole row to
`verified` in Korda.

## Target descriptor

The complete serializable `TargetProfileDefinition` and `ITargetProfileResolver` declarations are maintained with [the public core contracts](public-contracts-core.md). The descriptor belongs to
`src/JavaScript/Korda.JavaScript.Contracts/Profiles/TargetProfileContracts.cs` and contains:

| Field | Required meaning |
| --- | --- |
| `Id`, `Version` | Stable identifier `korda-js-managed-11`, round-two candidate semantic version `0.2.0`; incompatible ABI changes require a new major profile |
| `LanguageVersion`, `ReferencePack` | C# `15.0`, exact .NET 11 reference-pack identity and hash; preview opt-in is a different recorded profile |
| `FrontendPackage` | Exact Roslyn package version and package hash, independently from the SDK compiler version |
| `EcmaVersion`, `DefaultModuleFormat` | Declared emitted-language floor; canonical linked modules are ESM, with explicit alternate packaging handled by the backend |
| `Numerics.NativeIntegerWidth` | 64-bit `nint`/`nuint` for this profile; this is a managed numeric choice, not the address width of JavaScript objects |
| `HostCapabilities` | Explicit flags for DOM, Node APIs, worker messaging, shared-memory atomics, filesystem, network and optional native adapters |
| `LibraryManifest`, `RuntimeAbi`, `InteropAbiVersion`, `InteropAbi` | Exact supported-member content and runtime/import/export boundary versions and hashes |
| `Globalization` | Unicode/culture/time-zone dataset versions and hashes, or explicitly invariant mode; no silent host-dependent substitution |
| `Reflection` | Metadata root/preservation policy and unresolved-reflection diagnostics |
| `DynamicCode` | Portable-code loader scopes, retained/extensible members, synchronous prepared registry and allowed explicit async preparation; ordinary code does not require an interpreter |
| `Optimization` | Checked arithmetic preservation, metadata retention, debug fidelity and legal representation specializations |
| `ToolHost`, `Memory`, `SemanticContent` | Linux host/runtime identity, arena/byte-order/lifetime rules and the semantic descriptor's content hash |

The backend owns the precise ECMA floor in `compiler-ir.md` and its backend design;
this profile requires native BigInt or an equally exact explicit fallback.
Selecting a lower syntax target cannot silently turn 64-bit integers into Number.
Profile identity enters every semantic-module, cache, dependency and package key.
Browser and Node artifacts can share modules when their requirements are within
the intersection of their declared capabilities.

## Language contract

Roslyn remains the authority for parsing, binding, overload resolution, type
inference, accessibility, nullable analysis, escape rules and language diagnostics.
Korda owns translation of the accepted program and compatible runtime behavior.
The stable inventory includes all historical language additions and base-language
rules missing from an additions-only list. New C# 15 unions, closed hierarchies,
collection expression arguments, extension indexers and labeled jumps were
independently compiled locally; this does not imply they have all been lowered by
the Korda prototype. See evidence SV-01 and the source inventory.

Value and reference semantics are mandatory. Struct assignments copy value fields
and preserve aliases in reference fields; boxing has object identity; nullable
boxing follows the underlying type; ref locations preserve aliases and evaluation
order; generic calls retain the runtime facts that are observable. The compiler
may erase allocation, type dictionaries or wrappers only after proving their
absence cannot change program behavior. C# ordinary unions therefore do not
automatically become erased TS unions merely because the declarations look alike.
Managed strings preserve allocation/reference identity as well as UTF-16 value
equality; literal interning, first-insertion Intern behavior and native string
boundaries follow JS-C05. Exact floating constants and bit-observable values retain
their declared raw-bit policy, including NaN patterns; plain Number is not a
universal identity/bit-preserving representation.
R2-L17 confirms why the distinction is necessary: the current generated prototype
still quiets two tested Single signaling-NaN patterns on direct roundtrip, while
an isolated raw-bit model preserves copy/box/ref/negation and matches 550 .NET
observations. The target retains the complete raw-bit obligation; the model is
not credited as shared generated support. Exact mathematical helper selection,
including fused versus unfused estimate operations, belongs to LibraryManifest
and SemanticContent. Explicit FMA and BCL reduction order remain separately
specified; neither ambient host hardware nor typed-array storage chooses them.

The profile must model C# exception filters before unwind, completed-await
synchronous continuation, iterator disposal, checked overflow, numeric conversions,
static initialization, virtual/interface dispatch and user-defined operators.
These are semantic requirements, not optional fidelity modes. Platform-specific
choices permitted by the C# specification are frozen by the profile and tested.
For example, 64-bit native integers and overflowing signed `MinValue / -1` and
`MinValue % -1` follow the observed .NET 11 Linux x64 oracle in this profile.

## Standard library contract and source map

“C# compatible standard library” means a generated symbol-level manifest and a
tested implementation for the advertised members. Namespace presence, a type
stub, or successful compilation against a reference assembly does not count as
runtime compatibility. The implementation uses .NET source algorithms where
portable, independently replaces runtime intrinsics and maps host services through
declared adapters. Kotlin's stdlib remains a minimum functional comparison; it
does not define the ceiling of the .NET surface.

The following families are required planning coverage. Runtime source locations
are relative to source DN-B, whose exact pin and license are in
[dotnet-sources.md](dotnet-sources.md). “Source basis” identifies implementation
work to consume or inspect further; only DS entries in that source report assert
actual source reading. Library-wide inspection or execution is not implied.

| ID | Managed family and semantic scope | Source basis / intended implementation | Host and boundary policy | Acceptance owner |
| --- | --- | --- | --- | --- |
| B01 | Object, ValueType, Type, primitive type identity, exceptions | CoreLib `System/Object.cs`, `ValueType.cs`, generated type descriptors and explicit exception facade | Runtime types remain distinct from native JS object shapes | JS-DECLARATIONS, JS-DYNAMIC |
| B02 | Integral types, checked/unchecked conversions, generic math | CoreLib numeric types and Roslyn operator tests; fixed-width Number/BigInt helpers | `long`/`ulong` export as `bigint` or an explicit transport adapter | JS-NUMERICS |
| B03 | Single, Double, Half, Math, MathF | IEEE conversions, fround after Single operations, bit-preserving storage; port edge algorithms | NaN, signed zero and culture-sensitive formatting require explicit tests | JS-NUMERICS, JS-MATH |
| B04 | Decimal, parsing, rounding, formatting, generic math | Port `Decimal.DecCalc.cs` policies over 96-bit coefficient and scale; numeric digit conversion hooks consumed by shared parsing/formatting | Opaque managed decimal or checked string/struct adapter; never implicit JS Number | JS-DECIMAL, JS-TEXT |
| B05 | BigInteger, Int128, UInt128 | `System.Runtime.Numerics` and numeric CoreLib; BigInt with the declared widths and .NET conversions | Native bigint only where the declared ABI matches | JS-NUMERICS |
| B06 | String, Char, Rune, StringBuilder, ordinal comparison | ManagedString identity/intern pool plus CoreLib text algorithms, UTF-16 indices and separate rune enumeration | Native string boundaries unwrap/wrap explicitly; raw primitive representation requires proof that identity is unobservable | JS-TEXT |
| B07 | Arrays, multidimensional arrays, ArraySegment, Index, Range | Runtime array helpers plus generated element-type descriptor, bounds and rank information | Ordinary arrays and typed arrays are selected by layout/ABI; covariance checks remain observable | JS-LOCATIONS, JS-COLLECTIONS |
| B08 | Nullable, ValueTuple, Tuple, records' helpers | Nullable rules, generated structural comparers, value copying and field-order semantics | Typed boundary adapters describe nullability; undefined is a separate native value | JS-DECLARATIONS, JS-COLLECTIONS |
| B09 | List, Dictionary, HashSet, Queue, Stack, sorted collections | Port portable collection algorithms with comparer, versioning and enumerator contracts | JS Map/Set only for cases with proven matching equality and iteration behavior | JS-COLLECTIONS |
| B10 | Immutable, frozen, specialized and concurrent collections | Portable algorithms selected from their Runtime library projects; thread guarantees separated from collection APIs | Single-agent correctness first; worker-shared state needs an explicit concurrent-storage adapter | JS-COLLECTIONS, JS-BCL |
| B11 | IEnumerable, IEnumerator, LINQ Enumerable | `System.Linq/src/System/Linq`; lazy iterators, disposal, ordering, comparers and checked aggregates | JS Array convenience methods cannot replace deferred and exception-timing semantics | JS-ITERATORS, JS-COLLECTIONS |
| B12 | IQueryable, expression trees | `System.Linq.Expressions`; own compatible node graph/interpreter and provider protocol | Query translation is provider-owned; no implicit client evaluation after a translation failure | JS-DYNAMIC |
| B13 | Delegates, multicast events, Action/Func | Roslyn delegate binding plus generated invocation lists and method/target identity | Native callbacks get cached adapters with explicit this/identity/disposal policy | JS-DECLARATIONS; JS-C06 |
| B14 | Task, Task<T>, ValueTask, awaiters and builders | DS-17 plus Roslyn async lowering rules; stateful task facade | Promise conversion at an explicit boundary; rejected Promise and canceled Task are distinct | JS-ASYNC |
| B15 | Cancellation, async disposal, IAsyncEnumerable | DS-18, async iterator and cleanup state machines | AbortSignal bridging preserves cancellation token/source ownership | JS-ASYNC, JS-ITERATORS |
| B16 | Monitor, Lock, Interlocked, Volatile, synchronization | Single-agent reentrancy semantics and shared-buffer worker adapters; memory model documented per storage kind | Main-thread blocking and cross-agent heap identity require explicit restrictions/adapters | JS-LOCATIONS, JS-IO-HOST |
| B17 | DateTime, DateTimeOffset, DateOnly, TimeOnly, TimeSpan, TimeProvider | Tick-based managed representations, timezone conversion and precision rules | JS Date milliseconds cannot be the sole internal representation | JS-TIME-GLOBALIZATION |
| B18 | Globalization, cultures, compare info, normalization and parsing | Versioned data + portable .NET algorithms, or a verified adapter with named differences | Invariant mode is explicit; ambient browser locale is not a hidden default | JS-TIME-GLOBALIZATION |
| B19 | Guid, Random, cryptographic random, HashCode | Layout/format and deterministic algorithm contracts; Web Crypto/Node crypto for security randomness | Seeded Random behavior and security randomness are separate APIs | JS-IO-HOST |
| B20 | Regex and generated regex | Port required .NET regex semantics or interpret compiled regex IR; generator output enters normal frontend | JS RegExp is used only for a proven compatible subset with differential tests | JS-REGEX |
| B21 | Encoding, buffers, UTF-8, BinaryPrimitives | Runtime encoders/decoders and fallback behavior; typed-array storage and DataView where exact | Endianness, malformed sequences and replacement/throw policy are explicit | JS-TEXT, JS-LOCATIONS |
| B22 | Span, ReadOnlySpan, Memory, MemoryMarshal, inline arrays | Location/slice model over managed arrays or explicit byte arenas, lifetime checked by Roslyn | A span is not a freely escaping JS array; unsafe/raw layout has a declared representation | JS-LOCATIONS |
| B23 | System.Text.Json and source-generated metadata | Shared contract graph, compatible serialization adapters and converters; see Code First design | Serialization schema is independent from JavaScript interop ABI | JS-C10, JS-BCL |
| B24 | Streams, readers/writers, async I/O | Portable buffering/encoding; browser and Node stream/file adapters | Browser filesystem access follows granted host APIs; Node adapter uses declared paths/capabilities | JS-IO-HOST; JS-C09 |
| B25 | HttpClient, URI, headers, HTTP requests | Managed facade over fetch/Node transport with documented streaming, cancellation and header behavior | Browser forbidden headers, CORS and transport differences are host constraints | JS-IO-HOST; JS-C09 |
| B26 | Reflection, attributes, Activator, runtime generic construction | Linker-retained descriptors plus preservation analysis from DS-19/20 | Dynamic lookup roots metadata or produces a diagnostic; no silent trimming | JS-DYNAMIC |
| B27 | C# dynamic and Microsoft.CSharp binder | Descriptor-based port of binder rules and call-site caching, DS-21 | Separate from native JS property access, which has different coercion/overload rules | JS-DYNAMIC |
| B28 | Diagnostics, stack traces, tracing, Stopwatch | Source maps, logical async traces, monotonic host clocks and explicit diagnostic adapters | GC/JIT implementation counters need host-specific meaning, not fabricated .NET values | JS-IO-HOST; JS-C12 |
| B29 | Serialization-independent data annotations and shared validation | Portable reflection/source-generated validation plans | Shared contracts use identical nullability and error schemas across backend/client | JS-C11, JS-BCL |
| B30 | Resources, localization, embedded data | Build-time resource manifest and lazy linked assets | Culture/resource fallback is deterministic and versioned | JS-IO-HOST; JS-C04 |
| B31 | File, Directory, Process, Environment, sockets, native libraries | Host adapters for available capabilities; compile-time diagnostics for unprovided symbols | Pure browser profile cannot directly launch an OS process or call an arbitrary machine-code DLL | JS-IO-HOST; JS-C09 |
| B32 | Reflection.Emit, dynamic assembly loading and code generation | Selected verified portable-IL -> common typed IR route; constant bodies precompile, genuinely dynamic bodies use an independently linked no-eval executor; see runtime-semantics.md and DS-31/32 | PE/CIL closure and retention/open-dispatch scope are explicit; synchronous Load/CreateType require prepared registry. Native mixed-mode images/ABIs need host adapters. SV-10 validates a bounded DynamicMethod route | JS-PORTABLE-IL, JS-DYNAMIC; JS-C04 |
| B33 | GC handles, weak references, finalization, unmanaged interop | Managed ownership helpers; host weak-reference facilities where guarantees align; explicit native adapters | Deterministic resource release uses IDisposable; finalization timing is not invented | JS-LOCATIONS, JS-IO-HOST |
| B34 | Complex, vectors, matrices, quaternions and mathematical BCL algorithms | Portable Runtime numeric algorithms, managed value layouts and scalar fallbacks; native kernels only under a stated accuracy contract | No mandatory SIMD/Wasm runtime; hardware acceleration and platform libm accuracy are explicit | JS-MATH |

The symbol manifest records `AssemblyIdentity + Type + MemberSignature`, profile
version, implementation module, dependency roots, semantic differences, import/
export mappings, and positive/negative fixtures. A build resolves every reachable
managed member against this manifest. If a member is still unimplemented, the
diagnostic names the missing member and task; compilation cannot emit a runtime
stub that silently returns a default value.

The manifest itself is generated from reference metadata and compared with the
planned family coverage so that unlisted members appear as gaps. Package support
then becomes a dependency-closure result, not an unsupported blanket claim that
“all NuGet works” or “no NuGet works.” Portable source packages are compiled through
the same frontend. The selected secondary portable-IL input lane extends coverage for
binary-only packages after dedicated metadata, control-flow and runtime tests;
the source compiler architecture does not preclude that lane.

## Host constraints and alternatives

Restrictions are attached to a host operation, not to a C# spelling. The following
are documented platform boundaries; every wider statement needs its own proof.

| Observation and official source | Consequence | Required alternative / diagnostic |
| --- | --- | --- |
| [ECMAScript agents](https://tc39.es/ecma262/#sec-agents) have distinct execution agents; shared data is explicitly mediated | Arbitrary managed object identity and references cannot be assumed to span workers | Serializable messages, shared byte arenas with atomics, or a remote-object protocol; ordinary same-agent refs remain supported |
| [Atomics.wait](https://tc39.es/ecma262/#sec-atomics.wait) checks whether the agent may suspend; the [HTML agent rules](https://html.spec.whatwg.org/multipage/webappapis.html#integration-with-the-javascript-agent-formalism) allow blocking only shared/dedicated worker agents | A blocking operation cannot merely wait for a Promise whose completion needs the same event loop | Async APIs, worker execution or a clear target diagnostic for that blocking call; `Task` and `lock` language support remain in scope |
| [WebAssembly host bindings / Web APIs](https://webassembly.github.io/spec/js-api/) expose explicitly supplied imports, not arbitrary process memory | Pure JS cannot dereference an arbitrary OS process address or call a platform DLL through a CLR P/Invoke entry point | A managed byte arena for unsafe algorithms, a separately declared Node/native/Wasm adapter where allowed, or a host-specific diagnostic |
| [CSP script source controls](https://w3c.github.io/webappsec-csp/#script-src-unsafe-eval) can disallow string compilation | Expression-tree interpretation and precompiled semantic modules must work without eval | Runtime code generation is a capability with a separate diagnostic; no mandatory eval in normal output |
| [Fetch](https://fetch.spec.whatwg.org/) defines forbidden headers, network and CORS processing | Browser HttpClient adapters cannot promise unrestricted native HTTP behavior | Preserve the host limitation, surface a precise error, provide server/Node transport when the application requires it |

Unsafe C# has a positive design track: represent pointers as arena/offset pairs or
checked numeric offsets, define unmanaged layouts and alignment, lower pointer
arithmetic over typed storage, and preserve fixed/stackalloc lifetimes. Ordinary
JavaScript heap objects do not expose physical addresses, so object-address
observability and arbitrary CLR/native-layout interop require an adapter. This
distinction prevents an implementation difficulty from becoming a ban on all
unsafe syntax. The memory-safety preview is recorded separately from stable
`unsafe`, `ref`, `scoped` and `allows ref struct` features.

## Acceptance and versioning

A profile release requires the following independent gates:

1. Inventory completeness: each stable C# entry and each base-semantic supplement
   has a coverage record, source basis, implementation owner and test status.
2. Language fidelity: .NET-versus-JS differential tests include side effects,
   exception type/order, copies, aliases, numeric bits and suspension order, with
   structured diagnostics for intentionally bounded host operations.
3. Library closure: every reachable advertised symbol resolves to an implementation
   with tests; unimplemented or host-incompatible symbols fail during the build.
4. Interop fidelity: JS import and JS/TS export tests execute independently, including
   native callers, generated declarations, null/undefined/missing distinctions,
   generic boundaries, callbacks and module initialization.
5. Product parity: Kotlin parity rows for modules, npm bindings, React/browser/Node,
   sharing, incremental builds, optimization, maps, debugging and deployment all
   link to their own evidence. A language-only suite cannot satisfy this gate.

Changes to numeric width, value representation visible through interop, exception
mapping, library semantics or metadata preservation are profile changes with
migration tests. Optimizations that preserve all observed contracts can evolve
without exposing new component authoring APIs.

## Round-two compilation and semantic policy refinement

The selected source route uses public Roslyn binding and pre-Emit semantic plans,
then official Emit synthesis and the verified static-IL importer. Ordinary output
remains JavaScript. Direct operation imports are targeted alternatives, not an
obligation to duplicate Roslyn's complete closure/record/state-machine synthesis.
[The frontend decision](compiler-frontend.md) records evidence and remaining gates.

An admitted compilation resolves the profile from both a stable ID and its
required semantic-content hash. The resolver's optional expectedContent supports
discovery; it does not allow an already frozen compilation to omit that identity.
Native width, conversion tables, BCL reduction shape, globalization data, runtime
and interop ABIs, dynamic load scopes and optimization rules are explicit data.
A bare ID is not authority to read mutable ambient defaults. Only Linux tool-host
configurations are in this research scope. Current runtime-differential evidence
is Linux x64; declaring a second architecture does not assert it has been tested.


The independently executed canonical seam is R2-L16: source/PE ownership, exact
closed references, typed locations, loops, filters/finally and synthesized async
state survive into the actual C03 declaration assembly and an independent consumer.
Its resolver catalog is part of the content-bound module closure. The current
research runtime cannot represent two colliding flat textual keys from different
modules; the adapter rejects that condition. This is a bounded implementation gap,
not an unsupported C# feature or a replacement for the target's full module identity.

Generated R2-L12–L15 add named dispatch/delegate, reflection/expression, dynamic
binder and string-overload evidence. Full reflection metadata/constraints, dynamic
operator and inference families, expression capture/loop/EH support, bounded dynamic
rule caching and the remaining 193+24 language obligations remain in scope. Library
algorithm counts, source input counts and canonical node counts do not imply a
higher completed feature count. Imports/exports remain independently verified in
JS-C06/07/08; none of these internal-language results automatically accepts them.
