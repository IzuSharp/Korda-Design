# Kotlin/JS product baseline and capability coverage

Status: research baseline and required implementation scope, version 0.2.0 candidate.
**Kotlin/JS plus Kotlin Wrappers is a minimum product-capability reference, not
the upper bound of C# support.** A working React example is insufficient to
accept the compiler, library, interoperability or development environment.

The baseline is Kotlin **2.4.21**, commit
`9180ce6a7a7d3627f88b424717583f28ddca052d`, verified against the official stable
release and the installed release compiler. Kotlin Wrappers and its actual
generator/npm versions are independently pinned in
[typescript-sources.md](typescript-sources.md). Current C# is independently
inventoried in [language-coverage.md](language-coverage.md), including all 193
entries in the pinned official version history plus base-language supplements.
That inventory remains mandatory even where Kotlin has no equivalent feature.

Canonical shared declarations now live in [public-contracts-core.md](public-contracts-core.md), [public-contracts-backend.md](public-contracts-backend.md) and the ecosystem declaration units linked from [public-contracts.md](public-contracts.md). The selected hybrid source frontend preserves source intent, then reuses official Roslyn synthesis and verified IL import into one canonical region IR. None of the Kotlin capability rows authorizes a second IR or weakened C# semantics.

## 1. How the coverage record is normalized

Each row below joins these maintained records:

| Record | Required contents |
|---|---|
| `KP-*` row here | Kotlin feature, real extent/limits, C# correspondence, implementation decision, local evidence and acceptance obligation |
| `KS-*` / `BS-*` in [kotlin-sources.md](kotlin-sources.md) | Exact upstream version/full SHA/path/symbol, inspection scope, test-source map and reuse/license decision |
| `F*`, `CS-*`, `CB-*` in [language-coverage.md](language-coverage.md) | Individual C# features, official specification/proposal, Roslyn/.NET semantic authority and implementation task |
| `B*` in [csharp-target-profile.md](csharp-target-profile.md) | Library compatibility families, exact-member manifest requirements and platform/host policy |
| `KV-*` in [kotlin-validation.md](kotlin-validation.md) | Actual local commands, outcomes, corrected failures and explicit limits |
| `SV-*` in [semantic-validation.md](semantic-validation.md) | Actual .NET/semantic prototype evidence, separate from the Kotlin probes |
| Round-two L/B/N/F evidence joined in section 7 | Actual shared-compiler language, BCL, native/import/export, React and Code First experiments; bounded by their independent axes |
| JS-C03 / JS-C04 / JS-C05 / JS-C06–08 / JS-C12 | Authoritative IR, backend, runtime, import/export/binding/Props and tooling contracts |

This avoids copying a full source citation and a full C# specification into
every historical feature row while preserving a complete, navigable join. A
family's successful example does not mark all of its member features verified.

`Stable` below means a released internal language/library facility without the
specific experimental gate being discussed. `Opt-in` means the actual release
still carries an experimental annotation/flag. `Source` means inspected code;
`Local` means an executed case. **All Korda implementations are proposed/planned**,
except explicitly bounded research prototypes. No row here is a production
support claim.

### Four independent axes

1. **Internal language:** can the compiler preserve the behavior of a C# program?
2. **Library compatibility:** do the referenced .NET members have implementations
   with the selected profile's semantics?
3. **JS import:** can generated code correctly call/construct/access a native
   JavaScript entity with the declared ownership, this and optionality rules?
4. **JS/TS export:** can JavaScript call the exposed C# API, and do declarations
   accurately describe the actual runtime surface?

The same generic function can work internally and be exportable, while an inline
reified Kotlin helper works internally but is prohibited from direct export.
Likewise, a native Promise import does not prove C# Task behavior, and a generated
`.d.mts` does not prove a compatible Dictionary implementation.

## 2. Released-feature and documentation checks

KS-14's `LanguageFeature` table and actual release behavior establish these
important distinctions:

| Feature in the pinned release | Actual status |
|---|---|
| Context parameters | Enabled in language 2.4; KV-06 compiles/runs one without an experimental context flag |
| Suspend function export | Enabled in language 2.4; the old enabling flag is redundant; KV-01 returns a real Promise |
| Suspend-lambda parameter export | Still a separate experimental flag; KV-05 fails under warnings-as-errors without it |
| Value-class export | Language 2.4 feature gate enabled; original upstream export fixture passes |
| Value classes in external declarations | The executed upstream fixture still emits an experimental warning |
| Uuid / Clock | Uuid stable since 2.4, Clock stable since 2.3; KV-11 verifies basic operations |
| JS atomic classes | `ExperimentalAtomicApi`; implementation uses ordinary single-agent fields, not shared-memory synchronization |
| `JsSymbol` / `JsNoRuntime` | Experimental markers remain despite SinceKotlin versions 2.3/2.4 |
| Annotation-class / star-projection export entries | Source feature entries target language 2.5; not promoted into the stable 2.4 baseline |
| Full value classes and certain interface-export forms | Experimental source entries, not stable capability claims |
| `@JsExport` annotation | Still marked `ExperimentalJsExport`; individual export features can nevertheless be released/default-enabled |

The pinned `annotationsJs.kt` KDoc still lists some old restrictions, including
suspend/enum export, which do not match the current checker/feature gates and
executed suspend fixture. The actual checker and release experiments take
precedence over that stale summary. Similarly, the moving docs' `es2020` CLI
spelling was rejected by this release; `es2015` plus the BigInt flag was tested.
This study therefore records both practical maturity and real opt-in boundaries.

## 3. Language capability matrix

All rows inherit the full version/source/license records above. Reusable
architecture means selective algorithm adaptation; C# semantic behavior comes
from the named `F` family and its official Roslyn/.NET sources.

| ID and capability | Kotlin/JS internal support and actual boundary limits | C# correspondence and selected Korda work | Source/local evidence; implementation and acceptance |
|---|---|---|---|
| KP-L01 Primitive/numeric operations | Mature Boolean, signed/unsigned integers, floating point, Char and String. Long has a compiler-selected representation; exported Long needs BigInt configuration. Kotlin has no C# decimal or checked-context equivalent. | F02: preserve width/checked/conversion information; fixed-width Number/BigInt helpers, binary32/16 rounding and .NET-compatible Decimal. Runtime numeric algorithms/tests are reusable; C# policy is independently implemented. | KS-03/06/15; KV-01/06/11. `JS-NUMERICS`, `JS-DECIMAL`: .NET differential boundaries, division overflow, shifts, precision and representation tests. |
| KP-L02 Nullability and conditional access | Mature nullable types, safe calls, Elvis and smart casts. Exported nullability and missing/undefined host values are a separate mapping. | F03: Roslyn flow analysis, Nullable value/boxing/lifted operations; JS-C06 distinguishes absent, undefined and null. Own presence representation and boundary adapters. | KS-02/11; KV-01/06/12. `JS-LOCATIONS` plus interop: nullable boxing, short-circuit effects and exact optional declaration negatives. |
| KP-L03 Classes, interfaces, objects and delegation | Mature inheritance, interface defaults, singleton/anonymous objects and delegation. External structural interfaces lack ordinary Kotlin runtime type identity. | F04: managed descriptors, classes/interfaces, explicit/default interface members, virtual slots and object identity; structural native types stay distinct. Reuse Roslyn bound identities, adapt Kotlin phase/dispatch architecture. | KS-02/03/07/12; KV-01/06 and negative external `is` in KV-05. `JS-DECLARATIONS`: dispatch, inheritance, singleton and host-interface tests. |
| KP-L04 Constructors, fields, properties and initialization | Mature primary/secondary construction, property accessors and lazy/property initialization. Kotlin file/object initialization is not CLR type initialization. | F04: source initializer order, base/this chain, required/init/field-backed properties, per-constructed-type static state and initialization failures. Implement C# initialization state machine; preserve accessor calls. | KS-03/05/21; KV-06 covers basic construction/delegation only. `JS-DECLARATIONS`: .NET initializer order, recursion/failure, required diagnostics and generic statics. |
| KP-L05 Generics, constraints, variance and aliases | Mature generic declarations/use-site variance, bounds and compile-time aliases. Generic exported functions work; erased host syntax does not provide every runtime type observation. | F05: reuse Roslyn binding; shared generic code with dictionaries for copy/box/typeof/new/comparer/slots; optional specialization. C# generic statics remain independent. | KS-02/11/14; KV-01/06/09. `JS-DECLARATIONS`: generic interface/default/static-abstract calls, constraints, variance and runtime type identity. |
| KP-L06 Overloads, inference and dispatch | Mature overload binding, default/named arguments, virtual calls and bridges. Export names/surface require separate handling. | F01/F04: directly reuse Roslyn's chosen symbol, conversions and target typing; no overload resolution in JS emitter. Preserve source argument order separately from parameter order. | KS-01/03/05/11; KV-06 named-argument trace. `JS-FRONTEND`, `JS-DECLARATIONS`: ambiguity negatives, exact target binding and correct host export dispatcher/renaming. |
| KP-L07 Lambdas, SAMs and captures | Mature function values, SAM conversion and shared mutable captures. JS callbacks can be direct where ABI permits, but this/lifetime still matter. | F07: closures over locations, delegate equality/multicast and event lifetime; plain JS callbacks use explicit boundary rules. Port capture/lifting algorithms selectively. | KS-02/03/06; KV-01/06/12. `JS-DECLARATIONS`, `JS-LOCATIONS`: for/foreach capture, recursive locals, delegate identity and callback unsubscription. |
| KP-L08 Local/inline/reified functions | Mature local and inline functions, reified inline tests and non-local control constructs. Reified inline functions cannot be directly exported. | F05/F07: local functions/generic runtime information; inlining is an optimization with body-dependency records, not a required C# source feature. Implement bound semantics even without inline optimization. | KS-03/09/12; KV-01 internal success, KV-05 export rejection, KV-03 invalidation. `JS-LOWERING`, `JS-DECLARATIONS`, `JS-INCREMENTAL`. |
| KP-L09 Extensions, operators and conversions | Mature extension functions/properties and operator conventions. Extension-property export is restricted; Kotlin rules differ from C# extension blocks/indexers and checked operators. | F08: bind C# extension/operator form once, then exact calls and ordered location operations. C# instance compound operators have their own receiver mutation semantics. | KS-03/12; KV-06 internal extension/operator success, KV-05 export negative. `JS-DECLARATIONS`, `JS-LOCATIONS`, `JS-NUMERICS`: selected member and single-evaluation tests. |
| KP-L10 Data, tuples and destructuring | Mature data-class equality/copy/destructuring. Kotlin data classes do not implement every C# record-class inheritance or ValueTuple rule. | F09: preserve official Roslyn synthesis through verified static IL import for records, anonymous types, tuples and deconstruction; retain shallow reference-field behavior and value-field copies. | KS-02/03; KV-01/06/08. `JS-DECLARATIONS`, `JS-PATTERNS`: derived record equality/copy, tuple names/identity and deconstruction effects. |
| KP-L11 Value representations | Kotlin value classes are mature internally, with released 2.4 export additions and experimental external-use details. They are not general mutable C# structs. | F06: explicit CopyValue, boxing/unboxing, readonly defensive copies and managed locations; C# struct semantics are an independent obligation. | KS-03/14; KV-04 original value-class fixture. `JS-LOCATIONS`: mutable/nested/generic structs, nullable boxing and identity. |
| KP-L12 Enums, sealed hierarchies and patterns | Mature enums/sealed types, type tests, smart casts, exhaustive when and guards. Export checks are separate. Kotlin's pattern forms differ from C# recursive/list/span/union patterns. | F09/F10: exact enum underlying types, closed hierarchy/union metadata, Roslyn-guided decision DAG and bound accessors; C# ordinary unions do not automatically erase to native unions. | KS-03/11/12/14; KV-06 sealed guard. `JS-DECLARATIONS`, `JS-PATTERNS`: case addition invalidation, getter order, list/slice and exhaustiveness. |
| KP-L13 Control flow | Mature loops, labels, expressions and tailrec transformations. C# general goto has additional cases. | F11: structured RegionTree plus derived CFG; local state-dispatch fallback for irreducible regions, explicit EH leaves. Do not exclude goto for printer convenience. | KS-03/06; KV-06 loop/short-circuit examples. `JS-LOWERING`, `JS-JS-AST`: labeled control, switch, legal goto and return-through-finally differential tests. |
| KP-L14 Exceptions and cleanup | Mature exceptions/catches/finally. Kotlin has no C# first-pass exception-filter requirement. | F12: two-pass handler search/unwind, dynamic activation identity, FilterBarrier, original rethrow, using/await-using cleanup. Adapt mature state/cleanup algorithms; implement the extra C# semantics. | KS-03; KV-01/06 basic finally only; C# SV evidence owns filter proof. `JS-EXCEPTIONS`: cross-callee filters, replacement throws, reverse disposal and suspended cleanup. |
| KP-L15 Async and coroutines | Mature suspend/continuation machinery and JS Promise bridges; suspend export enabled in 2.4, suspend-lambda export opt-in. kotlinx.coroutines is a separate library. | F13: Task/ValueTask/custom awaiters/builders, cancellation and logical context; synchronous completed-await behavior must match .NET. Promise conversion only at explicit boundaries. | KS-03/14/16; KV-01/05/12. `JS-ASYNC`: synchronous/incomplete traces, custom awaiters, cancel/fault and Promise round trips. |
| KP-L16 Iterators and sequences | Mature lazy sequences, sequence builders and generator conversion. Kotlin internal iteration and native JS iterable protocols are distinct surfaces. | F14: IEnumerable/IEnumerator and async stream state machines with Current/disposal/re-enumeration rules. JS generators may optimize a proven subset. | KS-03/16/20; KV-01/06. `JS-ITERATORS`, `JS-COLLECTIONS`: early disposal, finally, repeat enumeration, async cancellation and native iterable adapters. |
| KP-L17 Delegates and events | Mature function references/closures; no identical .NET multicast-delegate/event language contract. | F07: own delegate target/method identity and invocation list, add/remove semantics, stable JS callback adapter caching. C# event syntax remains in scope. | KS-02/03; KV-12 simple callback only. `JS-DECLARATIONS`: ordering, equality, removal, exceptions and host lifecycle. |
| KP-L18 Attributes, reflection and dynamic trees | Kotlin/JS KClass has limited implemented operations; qualifiedName is unsupported. Annotation classes and export have separate gates. No C# dynamic binder or LINQ expression-tree equivalent. | F16: generated retained metadata, RuntimeBinder-guided dynamic semantics and expression interpreter/compiler seam; Native AOT/ILLink/EF patterns are references. These exceed Kotlin's baseline. | KS-19/14; KV-06 limited reflection. `JS-DYNAMIC`: trimming/retention, reflection construction, named/ref dynamic overloads and expression evaluation without eval. |
| KP-L19 Ref, pointers, layout and concurrency | Kotlin/JS does not supply C# managed refs, arbitrary process addresses or CLR memory layout. Experimental JS atomic wrappers do not synchronize workers. | F06/F20: addressable locations/slices, typed arena pointers, layout/function-table contracts and explicit host atomics; native process addresses require a host bridge. Do not ban stable unsafe syntax wholesale. | KS-02/03/27; KV-11 single-agent atomics only. `JS-LOCATIONS`, `JS-BCL`: alias/layout/lifetime and worker/host capability tests. |
| KP-L20 Compile-time features and version gates | Kotlin context parameters are released in 2.4; contracts and compiler plugins have their own API/gates. The presence of an experimental implementation does not make it stable. | F01/F18: latest stable C# is inventoried independently, including required/init, target inference, collection expressions, extension forms, partial synthesis, directives and generators. Directly reuse Roslyn semantics; do not imitate Kotlin syntax. | KS-01/14/26; KV-06 context parameter and KV-08 shared source. `JS-FRONTEND`, `JS-LANGUAGE-COVERAGE`, `JS-BUILD`: every official stable feature mapped and validated. |

## 4. Standard-library matrix

Library parity is member-level work. The families here establish the Kotlin
reference and selected C# route; JS-C01's `B*` manifest must ultimately name each
supported .NET member, exact semantic provider, host requirement and tests.
Kotlin's stdlib is not the .NET BCL, and shared names are not proof of shared
behavior.

| ID and family | Kotlin/JS actual implementation/limit | Korda strategy and mature reuse | Local evidence and acceptance |
|---|---|---|---|
| KP-S01 Core values/equality/comparison | Stable Object-style equality/hash, Comparable, enum/data conventions; JS representation is adapted by runtime code | F02/F04/F09; .NET operator/Equals/IEquatable/comparer/reference identity kept separate; port applicable Runtime algorithms | KS-15/18; KV-01/06. `JS-DECLARATIONS`, `JS-BCL`: NaN/comparer, boxed identity, enum and record cases |
| KP-S02 Lists, maps, sets and mutable collections | Mature Kotlin collections; semantic hashing/equality, null handling and linked iteration; not just native JS Map | Port .NET collection/comparer/version logic with explicit type-copy semantics; specialize native storage only when equivalent | KS-17/18/20; KV-01/04/06. `JS-COLLECTIONS`: collisions, mutation enumeration, custom comparers and identity |
| KP-S03 Sequences, ranges and algorithms | Mature lazy sequence/range APIs and higher-order operations | LINQ/enumeration/laziness and checked aggregate semantics from .NET; explicit adapters to native Iterable | KS-03/20; KV-01/06/08. `JS-ITERATORS`, `JS-COLLECTIONS`: defer execution, early stop/dispose and repeated use |
| KP-S04 Arrays and typed arrays | Mature generic/primitive arrays internally; export type conversion has special typed-array cases and unsupported/error cases such as some Boolean/Char/Long variants | Managed vectors/rectangular arrays/covariance and typed-buffer views remain separate; explicit copy/view boundary, never blanket aliasing | KS-11/17; KV-04/06. `JS-LOCATIONS`, interop: bounds, copy, array-store checks, typed-array/Long boundaries |
| KP-S05 Text, Unicode and builders | Mature String/Char/StringBuilder, parsing and UTF-8 helpers; JS strings use UTF-16 units | Preserve .NET string/char/encoding rules, comparison/culture and interpolation handler behavior; own compatible APIs and selected Runtime ports | KS-20/28; KV-06. `JS-TEXT`, `JS-TIME-GLOBALIZATION`: surrogate units, identity/interning, invalid encodings, format/culture and C# handler short-circuiting |
| KP-S06 Regular expressions | Uses JS RegExp with Unicode flags, JS pattern syntax and a platform-specific option set | .NET Regex syntax/options/capture/timeout/nonbacktracking behavior needs its own compatible engine/port or explicit API profile; native RegExp is a separate import | KS-28; KV-06 simple groups only. `JS-REGEX`: .NET regex corpus including unsupported-native constructs; no silent pattern reinterpretation |
| KP-S07 Math, random and unsigned APIs | Mature math/numeric operations; default random seeds a Kotlin PRNG from Math.random; crypto randomness is a distinct host facility | Runtime numerical and Random behavior selected per profile; cryptographic APIs use Browser/Node crypto adapters with exact contracts | KS-15/28; KV-06 numeric cases. `JS-NUMERICS`, `JS-MATH`, `JS-IO-HOST`: rounding, edge domains, seeded behavior and host crypto failures |
| KP-S08 Time, durations and identifiers | Duration/Instant/Clock and Uuid exist in current stable stdlib; JS Clock uses Date milliseconds, Uuid uses host Crypto; JVM serialization hooks throw on JS | DateTime/DateTimeOffset/TimeSpan/Guid need .NET ticks/range/Kind/format/byte-order semantics, not Date alone; JS Date/Temporal are separate native bindings | KS-27; KV-11. `JS-TIME-GLOBALIZATION`: ticks/range/timezone, Guid bytes, parser/formatter and deterministic clock tests |
| KP-S09 Encoding and byte utilities | Base64 and HexFormat are present and worked locally; common algorithms have JS actual adapters | Port/use .NET-compatible Base64/hex/UTF encoders and buffer contracts; preserve invalid-input behavior and spans | KS-27/20; KV-11. `JS-TEXT`, `JS-LOCATIONS`: malformed input, offsets, overlap and byte order |
| KP-S10 Coroutines/Promise versus async libraries | Standard coroutine primitives/Promise declaration; structured concurrency and kotlinx.coroutines are additional dependencies | Task/ValueTask/cancellation/AsyncLocal/schedulers are independently modular runtime families; host Promise/AbortSignal adapters explicit | KS-16; KV-01/12. `JS-ASYNC`: complete/fault/cancel and context/disposal behavior |
| KP-S11 Exceptions, Result and lazy/delegated values | Mature Throwable/Result/lazy/delegated-property operations; platform stack/error shape differs | .NET exceptions/IDisposable/Lazy and delegate semantics with helper families; preserve exception class and cause, document host stack mapping | KS-03/19; KV-01/06. `JS-EXCEPTIONS`, `JS-BCL`: filter/unwind/lazy-init modes and exception mapping |
| KP-S12 Reflection and metadata | Bounded KClass: names/type tests/identity; full JVM reflection unavailable | Generated metadata and Native AOT-style roots provide a broader C# reflection route; dynamic tree/binder packages remain independently reachable | KS-19; KV-06. `JS-DYNAMIC`, `JS-PORTABLE-IL`: precise retained sets and verified dynamic/load scopes instead of silent missing members |
| KP-S13 Serialization and application formats | Kotlinx serialization is separate from stdlib; JVM Serializable behavior is not portable to JS automatically | JS-C10 Code First/wire model plus System.Text.Json-compatible generated codecs; schemas and shared semantic code are distinct artifacts | KS-27 explicitly shows JVM-only hooks; full-stack sources/validation. `JS-WIRE-MODEL`, `JS-WIRE-CODECS`, `JS-CLIENT`, `JS-SERVER` |
| KP-S14 Atomic/thread/OS/file/network services | JS stdlib atomic wrappers are experimental single-agent operations; browser/Node APIs are separate bindings; JVM filesystem APIs are not wholesale browser APIs | Portable member manifests and host adapters; workers/shared buffers where supported, Node filesystem/process/native extensions by explicit host capability | KS-21–23/27 and binding source map; KV-11/12 bounded checks. `JS-IO-HOST`, `JS-BCL` plus JS-C09: no browser OS-service fiction; host-positive and host-negative tests |

## 5. Native import and JavaScript/TypeScript export matrix

These rows explicitly distinguish import from export. `@JsExport` is not required
for an internal Kotlin operation, and an external declaration is not evidence
that an arbitrary managed object can be exported without adaptation.

| ID and boundary | Kotlin/JS real capability and limitation | Korda implementation decision | Evidence and acceptance |
|---|---|---|---|
| KP-I01 Native modules and functions, import | External declarations plus JsModule/JsQualifier support real native calls. File-level named declarations and declaration-level module/default imports differ. | JS-C06 `ExternalBinding` records named/default/namespace/side-effect import, specifier/qualifier, exact call shape and package resolution | KS-29; KV-12 exposed and corrected a default/named mismatch. Test every import kind against actual modules, not only `.d.ts` |
| KP-I02 Native classes/properties/this, import | External classes/objects/interfaces provide constructor and member calls without reimplementing the library; structural interface runtime tests are restricted | Distinguish native constructor/prototype identity from managed descriptors; preserve receiver binding, accessor effects and property naming | KS-12/29; KV-05 external type-test negative; KV-12 class/property/default/callback. Test inherited methods, detached callbacks and getter throws |
| KP-I03 Optionality, unions and object shapes, import | External optional/default parameters, dynamic and external interfaces model JS; type expressiveness is bounded and unsafe casts do not add runtime checks | Explicit optional slot and union representation; generated strong shapes plus deliberate checked/opaque adapters where TS has no direct C# equivalent | KS-11/12/29; KV-12 absent property, KV-09 declaration negatives; npm binding probes own real complex types |
| KP-I04 Functions/callbacks/promises, import | Function types and Promise are native interop primitives; suspend conversion has its own machinery | Explicit this/callback lifetime/identity rules and Task↔Promise/AbortSignal contracts; no automatic Task/Promise equivalence | KS-16; KV-01/12. Require callback removal, rejection, reentrancy and cancellation tests |
| KP-I05 Dynamic/native escape, import | Dynamic operations, js expressions and unsafe casts exist, with compiler constraints; structural casts do not validate an object | Separate native JS dynamic operations from C# dynamic binder; checked native shapes where required; typed escape metadata remains visible to optimizer/linker | KS-03/12/29; KV-12 dynamic property. Negative malformed shape and unsupported escape diagnostic tests |
| KP-I06 Primitive/function/class export | Export models generate JS bridges and declarations. Primitive functions/classes work; allowed declaration kinds and names are checked separately | Freeze a public ABI before destructive optimization; same model drives implementation wrappers and declarations; preserve C# internal overload identity | KS-05/11/12; KV-01 and KV-09. JS consumer runtime checks plus TS positive/negative assertions |
| KP-I07 Generic and reified export | Generic identity exported correctly; reified inline direct export prohibited; generic substitution/export ancestry uses its own traversal | TS generics for representable static shape; retain runtime descriptors when C# operations require them; expose explicit factory/handle/adapter where needed | KS-11/12; KV-01 generic identity, KV-05 reified negative. Test constraints, constructed class identity and opaque runtime requirements |
| KP-I08 Long, value and special-type export | Long/ULong need BigInt configuration; value-class exports exist with current gates; other special array forms have actual limitations | BigInt for exact 64/128-bit values; Decimal/value-copy/ref boundaries use declared adapters; never advertise Number when precision is lost | KS-11/14/15/24; KV-01/04. Test min/max, nullable/value copying, invalid native values and declaration fidelity |
| KP-I09 Suspend/async export | Suspend function export works by default in 2.4; suspend-lambda export remains opt-in | Promise-facing wrapper around managed async behavior, explicit cancellation/result/error policy; internal Task semantics unaffected | KS-14/16; KV-01/05. Completed-task internal trace and external Promise ordering tested independently |
| KP-I10 Collection export/import | Runtime supports copy conversions and live views; a live list can require Proxy, so not every conversion is free | Document ownership, aliasing, mutability, comparer and enumeration behavior for each boundary; permit direct native collections only under their contract | KS-17/24; KV-04 original collection fixture. Bidirectional mutation/identity/copy/disposal tests |
| KP-I11 Declaration generation and TS consumers | Compiler emits `.d.ts`/`.d.mts`; it does not thereby support all arbitrary TS type constructs as internal Kotlin types | PublicAbiModel → declaration AST; stable TS6/TS7 CLIs validate real consumers. Binding ingestion is a different pipeline | KS-05/11; KV-01/04/09. Required/readonly/optional/callback/generic/namespace and error cases |
| KP-I12 Exported interfaces, symbols and host implementation | External interfaces can appear in declarations; some implementable-interface/implicit export forms remain experimental. JsSymbol/JsNoRuntime are opt-in | Honest structural/native interface versus managed interface ABI; well-known symbol bindings explicit; runtime checks only when a declared validator/descriptor exists | KS-11/12/14/29. Source-confirmed; specific symbol/interface forms not locally executed. Acceptance requires native implementation and `is`/cast negatives |

The row-to-task join for this boundary matrix is explicit:

| Rows | Implementation packets |
|---|---|
| KP-I01–KP-I12 | `JS-INTEROP`: all native call/export ABI behavior and boundary diagnostics |
| KP-I01–KP-I05, KP-I10, KP-I12 | `JS-TS-EXTRACT`, `JS-BINDING-IR`, `JS-BINDING-GENERATOR`: npm declaration ingestion and normalized generated bindings |
| KP-I06–KP-I12 | `JS-JS-AST`, `JS-EMITTER`: public ABI declaration syntax, actual runtime/declaration output and consumer validation |
| KP-I04, KP-I09 | `JS-ASYNC`: managed async behavior behind the explicit native Promise adapter |
| KP-I07, KP-I08, KP-I10 | `JS-DECLARATIONS`, `JS-NUMERICS`, `JS-LOCATIONS`, `JS-COLLECTIONS`: managed semantic representations consumed by the boundary |

JS-C06/JS-C07 task packets own the detailed member/parameter lowering, unsupported
type diagnostics, generator normalization and upgrade tests. A failing native
import or export fixture is a boundary issue to resolve, not evidence that the
corresponding internal C# feature must be removed.

## 6. Complete ecosystem and development capability matrix

| ID and capability | Kotlin/JS + Wrappers baseline/source | Korda selected route and independently implemented portion | Local evidence and required gate |
|---|---|---|---|
| KP-E01 Complete JS backend | K2 frontend/IR/KLIB/link/lowerings/JS AST, KS-01–06 | Roslyn frontend plus independent typed C# IR, semantic passes and direct JS backend; Babel reused for printing | KV-01/06/07; `JS-FRONTEND`, `JS-IR`, `JS-LOWERING`, `JS-JS-AST`, `JS-EMITTER`; all language gates, not React-only |
| KP-E02 Runtime/standard-library modules | Kotlin common/JS stdlib, KS-15–20/27/28 | Independently reachable .NET-compatible helper/library families, exact symbol manifests, no complete CLR payload | KV-01/06/11 plus semantic probes; `JS-BCL` and domain tasks with member-level closure |
| KP-E03 npm strong binding generation | Wrappers' actual TypeScript/generator tooling, independently pinned source map | TS Checker ingestion → provider-independent binding IR → generated C# declarations/metadata, with explicit gaps/overrides | Real npm corpus in npm-validation; `JS-TS-EXTRACT`, `JS-BINDING-IR`, `JS-BINDING-GENERATOR` require package-upgrade diff and consumer tests |
| KP-E04 Independent third-party binding packages | Wrappers modules distributed separately from compiler | Separate NuGet compile-time bindings and npm runtime dependency metadata; adding a library normally changes bindings, not compiler | JS-C14/JS-PACKAGES plus binding packets; build a separately published/local-packed binding against the same compiler ABI |
| KP-E05 React public API | Wrappers Props/FC/Children/Hooks/Context/Ref model and actual React runtime | One strongly typed declarative Props model using C# initialization/generics/Lambda; actual jsx/jsxs runtime; no primary or equivalent Fluent Builder API | React/Roslyn/browser probes in npm-validation; `JS-REACT` tests inferred props, callbacks, children, key, ref, optionality and snapshot behavior |
| KP-E06 Browser API and UI ecosystem | Browser/DOM/SVG/events plus independent npm wrappers | Native generated bindings for browser APIs and ecosystem libraries; CSS/source-distributed packages handled by their normal toolchain categories | JS-C09/JS-C14 corpus, real Chromium tests; `JS-DOM`, `JS-REACT-ECOSYSTEM` require representative DOM/event/timer/fetch and library-specific integration |
| KP-E07 Node extension capability | Kotlin JS Node target, npm modules, external declarations, KS-21/22/29 | Node host package and native module bindings; filesystem/network/worker/native extension capability separately declared from browser profile | KV-12 actual `node:path`; `JS-NODE` plus `JS-BCL` host-positive/browser-negative tests |
| KP-E08 Code sharing | Common-source/expect-actual, common stdlib and KLIB model, KS-01/26 | One portable C# business-rule source compiled independently to .NET and JS; target adapters and transitive API closure | KV-08 JVM/JS shared rule, root full-stack probes; `JS-SHARED`: same corpus/results and server-only dependency rejection |
| KP-E09 Code First contracts | Multiplatform/serialization ecosystem is a reference, not an implicit RPC runtime | Shared C# wire model, explicit generated HTTP client/server contracts and codecs; API calls remain remote calls with auth/cancel/errors | Full-stack source/validation; `JS-WIRE-MODEL`, `JS-WIRE-CODECS`, `JS-CLIENT`, `JS-SERVER` |
| KP-E10 Modules and linking | KLIB symbol linking; ESM/CommonJS/AMD/UMD/plain formats and output granularity, KS-04/05/21/29 | Semantic artifact/symbol/ABI linker with ESM canonical output, optional mature format adapters and correct initialization/identity | KV-01/03/04/10; `JS-MODULE-LINK`: cycles, live exports, cross-assembly identity and formats |
| KP-E11 Incremental compilation | Source compilation plus backend fragment/cache dependency machinery, KS-09/10/21 | Separate frontend, lowering, print and bundler caches; content/version keys and category-aware inverse dependencies | KV-03 inline-body invalidation; `JS-INCREMENTAL`: clean equivalence for body/ABI/constant/type/metadata/origin changes and deletions |
| KP-E12 Optimization and DCE | Roots, class/slot fixed point, optimization phases and AST cleanup, KS-07/08 | C#-aware reachability, explicit reflection/export/callback/type-init roots; proof-based copies/boxing/inlining, later bundler optimization | KV-02 DCE, root bundle result; `JS-DCE`, `JS-PERFORMANCE`: effects retained, runtime-family absence, correctness and measured cost |
| KP-E13 Maps, debugging and IDE | Source maps, CLI/Gradle tooling and browser tests, KS-13/21/23 | Original C# origins through printer/bundler, normal debugger hooks, MSBuild/Roslyn diagnostics and editor integration | KV-02/07/10 plus actual Vite/Chromium breakpoint; `JS-DEBUG`, `JS-BUILD`: original locations, async/inline origins and IDE workflow |
| KP-E14 Normal local build/test/deploy | Dedicated Gradle/npm resolution/test runners, KS-21–23 | Ordinary `dotnet` compiler tasks, locked Node/npm tools, Vite dev/build, Node and browser tests, standard static/server deployment | Root local Vite development/production and full-stack tests; `JS-BUILD`, `JS-VITE`, `JS-INTEGRATION`, `JS-ACCEPTANCE` |

## 7. Round-two evidence joined to every baseline row

The 60 baseline rows above retain their pinned Kotlin source and KV evidence.
The experiments below deepen Korda's side; they do not change a Kotlin source
observation into a C# implementation claim. Every row is joined once. `L`, `B`,
`I` and `E` identify the internal-language, managed-library, native-import and
JS/TS-export axes respectively. Tooling/product rows state their additional
workflow boundary. A blank or unexecuted boundary receives no credit from a
neighboring successful axis.

| Evidence abbreviation | Authoritative record and measurement boundary |
|---|---|
| L01–L17; CT01 | [Language round-two ledger](language-validation-round2.md#3-executed-increments) and [compile-time corpus](language-validation-round2.md#8-compile-time-positive-and-negative-corpus). Real source scenarios, metadata methods and IR nodes are separate quantities; CT01 is only a diagnostic check. L12–L15 add bounded dispatch/library scenarios; [L16](language-validation-round2.md#12-r2-l16-executable-canonical-region-boundary) is independently verified canonical input and formatting variants, not a general optimizer test. [L17](language-validation-round2.md#13-r2-l17-typed-negation-and-raw-floating-point-storage) separately reports generated 46/48 negation and 6/8 roundtrip controls, plus a 550-input manual RawSingle model; the model does not erase the two generated signaling-NaN failures. |
| B01–B18 | [BCL round-two ledger](bcl-validation.md), where these abbreviations mean BCL-R2-E01–E18. B01 is an isolated algorithm model; B02 onward identify actual generated callers or upstream managed source bodies with the stated helper boundary. E13–E18 add actual collection/math source ports, normalization helpers and collation/data seams; isolated algorithm/data checks are not generated-public-member counts. |
| N04–N16 | [npm/React/export round-two ledger](npm-round2-validation.md). C# compile checks, native observations, TypeScript checks, browser comparisons and optimized variants are separately counted. N14 adds component/callable/indexed bindings; N15 actual Node consumers/resolution; N16 finite conversion-ABI graph identity and publication admission, not general TS type equivalence. |
| F01–F13 | [Full Stack round-two ledger](full-stack-validation-round2.md). These are FS-R2-E01–E13, with metadata, managed codecs, byte cursor, real HTTP, writer and escaping lanes distinguished. F10 is actual browser execution; F11 the compiled resolver; F12/F13 add 54 graph cases, 17 enum controls and 54 pending-HTTP requests per emitted variant on Node/Chromium. |
| D01 | [Original C# source maps and Node Inspector](toolchain-validation-round2.md). Actual pauses, frames and stack locations in two source files; not complete IDE or C# expression-evaluator acceptance. |
| API index | [34 exact BCL family shards](bcl-members.md#curated-target-selection-and-family-navigation): 206 selected types, 11,076 non-accessor declarations and 1,544 linked accessors. Target selection, exact registration, static reference, observed attempted call and asserted behavior remain separate states. |

The common research compiler currently proves the explicitly named source/IL/
JavaScript paths. The selected production frontend must additionally satisfy
all canonical region-IR, source-plan, validation and optimizer obligations in
JS-C02/03. The research method/node totals do not accept those product gates.

### Language rows

| Baseline row | Round-two evidence and axis | What remains required for this row |
|---|---|---|
| KP-L01 | L: L01 checked/wrapping Int32, L04 static-abstract operators and L17 true floating negation. B: B06 declared reduction, B09 ticks, B17 exact FMA and selected Complex/matrix policies. E: N08 exact bigint boundary. | Complete widths/conversions/decimal and raw-bit float transport; L17 retains two generated Single signaling-NaN failures and a separate passing manual representation model. Fused/unfused estimate and reduction policies remain explicit. |
| KP-L02 | L: L02 Nullable and bound conditions; CT01 nullable warning/guard. I: N10 distinguishes omitted, explicit default, undefined and null. E: N08 strict nullability negatives. | All lifted operators, nullable boxing, short-circuit effects and every optional native signature; N10's bounded static signatures are not a platform ceiling. |
| KP-L03 | L: L02/L04 dispatch and default interfaces; L12 separates two closed explicit interface slots, inherited generic override contexts and actual exception base metadata. E: N08 nominal Person facade. | Every explicit/default/variance slot and class-initialization branch; L12 is ten bounded source scenarios, and native structural interfaces retain their separate runtime contract. |
| KP-L04 | L: L01 constructor/init, L02 generic statics/cctor, L04 required/primary constructor/field. B: F02 and F12 actual constructor/setter/callback/default ordering in generated codecs. | All type-initializer recursion/failure and cross-module identity cases; serializer observations apply only to their declared metadata/construction policies. |
| KP-L05 | L: L02 closed generic state, L04 static-abstract calls, L12 closed generic overrides/delegates and IOut<string>→IOut<object>; CT01 constraints/variance diagnostics. E: N08 invariant runtime tokens and stable Box<T> factory. I: N11 closed native component consumers. | Full constraints/variance/ref-like and dictionary-sharing choices; one successful covariance conversion or API factory cannot replace managed constructed-type identity. |
| KP-L06 | L: official Roslyn binding and CT01 ambiguous target-new error; I: N10 source-order traces and exact native parameter positions. E: N08 signature-derived ABI. | Every default/named/ref/params/extension call shape; source absence must survive official Emit independently of its resulting value. |
| KP-L07 | L: L02 mutable/foreach captures and local functions; B: B03/B12 generated comparer closures; I: N07/N11/N14 actual callbacks/lifecycle and N15 repeated Node event removal with stable receiver-specific adapters. | Complete recursive/generic closure, event and ref-safety cases; native callback lifetime and reentrancy remain independent interop obligations. |
| KP-L08 | L: L02 local function and generic identity; inherited Kotlin KV03 still proves only Kotlin inline cache invalidation. | C# inlining dependency records, recursive locals and region legality; no new Korda incremental compiler claim follows from Kotlin's local cache experiment. |
| KP-L09 | L: L04 extension property/indexer and instance compound assignment; CT01 extension diagnostics. | Full checked/user conversions and ordered single-evaluation location lowering. Compile-time extension acceptance is separate from native export naming. |
| KP-L10 | L: L04 record/record-struct/with behavior; B: B05 actual synthesized equality/hash/ToString with exact comparer and StringBuilder dependencies. | Full derived record, anonymous type, ValueTuple and deconstruction closure; unrelated tuple overloads retain their API-index state. |
| KP-L11 | L: L01/L02 mutable copy, boxing and defensive receiver; L06/L07 locations/spans; B: B03 copied enumerator/KVP. E: N08 Sample value copy. | Nested/generic/ref-like layout and every ref/boxing boundary. JS object identity alone is insufficient for a mutable managed value. |
| KP-L12 | L: L04 ordinary union/closed hierarchy and bounded property/relational patterns; CT01 list-pattern diagnostic input. | Full enum widths, recursive/list/span cases and decision-order behavior. A compiling list pattern does not count as executed JS. |
| KP-L13 | L: L01 loops, L02 goto/EH, L04 labeled continue and bounded L16 canonical loops/regions; B: B11 parser/writer/engine and B13–B15 collection source control flow. | All region shapes, legal leaves and irreducible fallback gates. Large imported CFGs do not themselves establish canonical region-IR invariants. |
| KP-L14 | L: L02 two-pass filters/replacement, L03/L08 suspended finally and await-using, bounded L16 canonical EH. B: B03/B12 library catch scopes and F03/F12/F13 serializer scopes/classifier failures. | Full activation/barrier/suspension rules, original identity and stack provenance; distinct native and managed boundaries retain separate tests. |
| KP-L15 | L: L03 completed/incomplete await, ValueTask/custom awaiter; L08 cancellation/cleanup. B/I: F06/F07 and F13 actual pending HTTP/classifier behavior, N15 native asynchronous filesystem. E: N08 Task-to-Promise export. | Custom builders, contexts/schedulers and cancellation breadth. Internal synchronous completion and external Promise scheduling remain distinct. |
| KP-L16 | L: L02 early iterator disposal and L08 async iterator cleanup; B: B06 lazy LINQ and B15 actual compiled snapshot iterator under later queue mutation. | All iterator reuse/Current/error rules and native iterable adapters; B15 does not credit the separate unexecuted Clear-during-enumeration case. |
| KP-L17 | L: L02 multicast; L12 synthesized events, closed generic delegate equality and nominal mismatch rejection. I: N07 callback-ref cleanup, N11 subscriptions and N15 exact on/off identity with receiver-specific adapter caching. | Remaining delegate variance/equality/event and reentrant host branches; cached noncapturing and capturing callbacks retain distinct identity semantics. |
| KP-L18 | L/B: L13 has 14 generated callers of source-guided reflection/expression helpers, including actual compiled private/generic targets and ref/out copy-back; L14 has nine generated dynamic binder scenarios with overload, named-argument order and guarded type rules. | Full retained attributes/constraints, expression loop/try/capture, dynamic generic inference/ref/out/indexer/event/Expando and cache eviction remain distinct gates. Helpers are not represented as compiled CoreLib source ports. |
| KP-L19 | L: L05 UnsafeAccessor, L06/L07 spans/arena/byrefs, L09 arrays, L10 upstream ref tests. B: B15 generated Int32 queue segments run in six real shared-worker executions. | Complete physical/native layout, arbitrary shared-reference ownership and unbounded synchronization; finite Int32 stress evidence is not a general memory-model proof. |
| KP-L20 | L: CT01 has 34 independent source diagnostic snippets, while L04/L06 execute named modern-feature subsets. | Every one of the independently enumerated stable C# rows still needs its declared positive/negative or runtime gate, including generator/build interactions. |

### Managed-library rows

| Baseline row | Round-two evidence and axis | What remains required for this row |
|---|---|---|
| KP-S01 | B: B03/B05 comparer and record/value equality policies; L02 boxing; L12 independently boxed equal structs compare equal while ReferenceEquals is false. L15 exact String.Concat overloads preserve the observed allocation/identity differences. | Each exact overload and representation, randomized hash policy and remaining equality branches; observed helper attempts are not branch coverage. |
| KP-S02 | B: B02/B03/B07 mutable containers; B12 sort callback/failure state; B13 persistent AVL/builder snapshots, B14 frozen hash layout and B15 queue snapshots/ticket wrap plus real Int32 workers. | Remaining original-public-member mappings, bulk/enumerator/specialized-factory branches, persistent dictionary/set and concurrent dictionary/stack. Private source-port types do not automatically admit original public types. |
| KP-S03 | B: B06 actual source-kind-specific LINQ and disposal; L02/L08 iterators. | Remaining operators/overloads, comparer/copy/error timing and declared optimized reduction profiles; native Iterable adaptation is a separate I/E gate. |
| KP-S04 | L/B: L06/L07/L09 typed vectors, rectangular layout, covariance, spans and byrefs; B11 uses typed array storage in generated upstream bodies. | Complete Array.Copy/ConstrainedCopy cast/partial-write/rank cases, and declared native typed-array copy/view ownership. |
| KP-S05 | B: B04/B05 handler/identity/builder, B08 UTF-16/scalars, B12 ordinal text; B16 four normalization String routes under fixed Unicode16; B18 selected collation comparison/data seams. I: N12 exact native UTF-16 keys. | Remaining String/casing/formatting/normalization span overloads and full text-to-collation-element/key/search closure. Host Unicode17 differs from the declared Unicode16 provider. |
| KP-S06 | B: B10 fixed-program engine 1,666; B11 real dynamic parser/writer/engine 2,564 requests in each output variant. | Public Regex facade/overloads, timeout, symbolic mode, replacement/split/cache, full optimizer and GeneratedRegex joint closure. Native RegExp remains a separately proven subset only. |
| KP-S07 | B: B06 checked reduction profiles; B17 actual Complex/Hypot/Matrix source bodies and exact FMA, 52,243 inputs per variant plus 12,193 separately selected unfused-profile inputs. | Other Math/MathF/Random/cryptographic overloads, vector/quaternion/generic closure and named libm accuracy. NaNs in B17 are classified, not proof of payload/signaling preservation. |
| KP-S08 | B: B09 generated Gregorian/day/tick operations; B16 normalization-provider difference and B18 ICU76 data/option comparison establish separate culture mechanisms. | DateTimeOffset/local-time/zone transitions, other calendars/format/parse and Guid policy; chosen source/data routes remain per-member implementation gates, not executed timezone evidence. |
| KP-S09 | B: B08 560 generated Rune/UTF-8 requests including official malformed data; F04/F09 exercise separate JSON byte/escape algorithms. | Stateful/custom fallback, destination partial writes, UTF-16/32/legacy encodings and complete Base64/hex overloads. JSON escaping is not Encoding acceptance. |
| KP-S10 | L/B: L03/L08 builder/task/awaiter/cancellation; F06/F07/F13 pending transport and disposal. I: N15 Node asynchronous file/error paths. E: N08 Promise result/rejection. | AsyncLocal/context, scheduler/builder and cancellation/registration API breadth; no implicit Task/Promise equivalence. |
| KP-S11 | L/B: L02/L08 EH, B03/B12 managed library catches, F03 serializer rethrow identity. | Complete exception/Lazy/initialization/IDisposable member closure, including all failure caching and thread modes; async cleanup credit is confined to its cases. |
| KP-S12 | B: families B26/B32 join L13 retained reflection/activation/exact calls/private generic targets/ref-out/expression evaluation; L14 dynamic binder. | Exact attributes/constraints/retention, broader expressions and verified dynamic IL/load paths require their own acceptance; Kotlin reflection limits are not the ceiling. |
| KP-S13 | B: F01–F09 metadata, generated codec/DTO/EH, byte cursor, HTTP/writer/escaping; F11 actual preservation resolver; F12 54 nested/reference/polymorphic/converter/default cases; F13 54 pending-HTTP classifier windows. | Complete serializer policy, stateful converter/extension-data/populate and generic metadata coverage. F10/F13 browser repeats are explicit host lanes, not additional serializer features. |
| KP-S14 | B/I: F06/F07/F13 actual HTTP, N15 actual Node filesystem/events/errors, B15 finite shared-memory queue workers. | All remaining synchronization/shared references, filesystem/process and OS member/capability semantics. Successful Int32 segments do not imply arbitrary cross-worker heap sharing. |

### Native-import and export rows

| Baseline row | Round-two evidence and axis | What remains required for this row |
|---|---|---|
| KP-I01 | I: N10 source-preserving native calls; N11/N14 real package consumers; N15 eighteen TS resolution configurations and three actual conditional-module executions. | Remaining module formats/cycles/live bindings/error paths and unexecuted package members; closed resolution tests do not prove every package export condition. |
| KP-I02 | I: N07/N11 native properties/callbacks, N12 exact UTF-16 keys, N14 callable objects and optional indexed reads; N15 receiver-specific event callbacks. | Remaining prototype/accessor/this/detached-call combinations and all generated binding shapes; exact metadata text stays lossless before host validation. |
| KP-I03 | I: N04 generated C# surface checks, N05 closed/template membership, N10 eleven runtime presence/order cases, N14 eight positive and 25 negative consumer checks plus executed optional index behavior. | Current unclosed generic/ref/params/extension call-site forms, recursive unions/intersections and optional property breadth. Compile checks remain distinct from runtime evidence. |
| KP-I04 | I: N07 lifecycle/lazy Promise, N11 subscriptions, N14 callable/component callbacks, N15 event identity/removal and async filesystem. E: N08 callback and Task export. | All signature-specific reentrancy, throw identity, ownership and cancellation cases; managed Task semantics retain independent language/library gates. |
| KP-I05 | I: graph-driven property/call adapters in N11/N12 and callable/indexed shapes in N14. | General escape/shape validation and each admitted operation; native accesses do not establish the C# dynamic binder. |
| KP-I06 | E: N08 actual signature-derived 20-export ABI, 17 runtime scenarios and strict positive/negative TypeScript consumers. | Every admitted public export form, overload/name collision and initialization/identity case; the ABI must drive both runtime and declarations. |
| KP-I07 | E: N08 invariant TypeToken<T>, stable Box<T> constructor and copied generic values. I: N11 generic component identity; N16 finite closed conversion-ABI cache keys survive unrelated graph insertion. | Broader constraints/recursive generic shapes/dictionaries. N16 is not a proof of complete TypeScript structural equivalence or arbitrary callback ABI equivalence. |
| KP-I08 | E: N08 signed bigint range/type rejection, checked overflow and Sample struct copy. | UInt64/128, Decimal, nullable/value/ref/export array families with exact declarations and invalid native inputs. No precision-losing Number fallback. |
| KP-I09 | E: N08 Task<long>→Promise<bigint>, fault after actual await and executed emitted TS consumers. | Cancellation, all result/error adapters and explicit scheduling contracts; internal completed Task behavior remains L03's independent obligation. |
| KP-I10 | I/E: bounded table rows/state shapes in N11; managed collections B02/B03/B07 do not independently prove collection export. | Complete copy/view/mutability/comparer/enumerator ownership for each native collection boundary. This row has no new general collection export pass. |
| KP-I11 | E: N08 common ABI→Babel declaration AST→`.d.mts`; TS6/TS7 each accept positives/reject 17 negative lines and execute emitted positives. | Full export declaration surface and source attribution; binding ingestion/conditional-type specialization is a separate N04/N05 pipeline. |
| KP-I12 | I: N04 structural declarations, N12 exact-name transport and N14 actual callable/indexed bindings. | Well-known symbols and native implementations of managed-facing interface contracts still require specific runtime tests; compilation alone does not prove is/cast behavior. |

### Product and toolchain rows

| Baseline row | Round-two evidence and axis/workflow | What remains required for this row |
|---|---|---|
| KP-E01 | L/B/I/E: official-Emit/static-IL research compiler runs language, BCL, React/native, export and codec suites. L16 additionally materializes published C03 records, passes a separate .NET verifier and emits JS only from verified records/catalog: 18 inputs and three controlled suspension snapshots per formatting variant. | L16 is a bounded canonical seam, not all frontend/backend node kinds or a full-language proof. Stable-feature gates, source-plan fidelity and remaining canonical verification still apply. |
| KP-E02 | B: 34-family exact API index, exact helper/source-body mappings and B01–B18 bounded algorithms/data/provider lanes. | Complete per-member executable closure and remaining source/data/host branches; 11,076 selected declarations are target entries, not supported APIs. |
| KP-E03 | I: N03/N04 structured extraction/projection, N05 closed/template queries, N11/N14 connected consumers, N16 stable graph/naming keys and uniform artifact admission. | Full intended TS surface, upgrade/mutation regressions and every generated binding; graph fingerprint equality is only the specified finite conversion ABI. |
| KP-E04 | I/workflow: same compiler consumes independent generated binding graphs and package-specific native metadata in N11. | Actual separately packaged/local-packed NuGet/npm bindings, version compatibility and dependency closure; no new package-publication claim follows from local module consumption. |
| KP-E05 | I/L: N07 fourteen compiled/native DOM pairs, ordered Props/fresh-or-snapshot ownership and lifecycle; N11 generic/table Hook; N14 actual MUI/AntD/RHF/Recharts/RTK/TanStack Router consumers. | Complete unified Props and optimized direct output; measured scaffold/runtime cost is not final zero-overhead acceptance. Opaque-wrapper ReactCompiler counterexamples remain prohibitive. |
| KP-E06 | I/workflow: N07 DOM/portal/SVG/lazy/hydration, N11 routing/state/validation/table, N14 additional real component-library SSR/browser updates and callbacks. | All remaining browser/npm members, failures/disposal and package upgrade behavior; tested components do not cover their packages wholesale. |
| KP-E07 | I/workflow: original Kotlin KV12 node:path; N15 four actual generated Node scenarios per variant (event on/off/receiver identity, async file and ENOENT), four browser builtin negatives and real resolution conditions. | Broader filesystem/network/process/worker/native-extension package coverage and declared host capabilities; N15 is a bounded actual Node corpus. |
| KP-E08 | L/B/workflow: same-source .NET/JS algorithms and managed codecs, explicit B16 Unicode and B17 numeric provider contracts; Kotlin KV08 remains its own shared-source evidence. | Full product portable-closure/server-only reachability checks and independently built front/back projects under identical declared semantics and data. |
| KP-E09 | B/workflow: F01–F13 include actual strict bytes, generated DTO/codec/writer, preservation, nested graphs, polymorphism/converters and pending HTTP, with real Linux browser execution. | Remaining client/server/schema/version/auth/cancel/error policies and serializer branches; 54 graph and 54 HTTP inputs are scoped comparisons, not entire Code First acceptance. |
| KP-E10 | Backend: L11 dependency closure; L16 canonical module/catalog/Contracts proof and adversarial flat-key collision rejection. I: N15 actual module condition selection. | L16 collision is a descriptor-negative test, not a second executed assembly. Full cross-module identity/cycles/live exports/splits/formats remain product gates. |
| KP-E11 | Workflow: current source/runtime/provider/publication hashes reject stale outputs; N16 uniformly admits seven final interop publications and checks unrelated graph-insertion stability. | Actual product incremental rebuild/clean equivalence for all changes/deletions; stable fingerprints and stale-output rejection are not a complete incremental compiler. |
| KP-E12 | Backend: L11 removes six unreachable bodies while preserving two inputs; representation/peephole variants and N07 Props ownership have comparisons. L16 rejects missing Throw/Suspend effects and malformed EH transfers. | L16’s two Babel outputs differ in formatting only and do not add optimization evidence. Full proof-based C# reachability, reflection/open-dispatch roots and cost gates remain; N09’s stale memo counterexample prohibits treating opaque wrappers as transparent. |
| KP-E13 | Workflow: D01 actual original C# origins through portable PDB/printing and real Node Inspector pauses/stacks; earlier Vite/browser maps retained. | Complete multi-module/async/inline maps, IDE launch/step/evaluation and browser rebuild integration; generated-control locations must stay visibly generated. |
| KP-E14 | Workflow: local .NET/ordinary-and-optimized Node, actual Linux Chromium, pending HTTP, existing Vite build/preview and N15 resolution/Node fixtures. | Installed MSBuild/watch/test/deploy/package upgrade workflows and locked performance gates; temporary research CLIs are not product toolchain acceptance. |


## 8. Genuine limitations, not difficulty-based exclusions

The following limitations have actual platform/source evidence and narrow scope:

| Boundary | Evidence | Permitted conclusion and alternative |
|---|---|---|
| Ordinary JS code cannot expose arbitrary CLR/native process object addresses | JavaScript host model plus explicit arena/native-ABI analysis in JS-C01/05; Kotlin JS atomics are not native-memory machinery | Use typed managed locations/arenas or an explicit Node/native/server bridge. Do not claim physical pointer compatibility in a browser; do not ban all ref/unsafe language constructs. |
| Native structural interface has no automatic managed runtime class marker | Kotlin external `is` rejection KV-05 and KS-12/29 | Use a declared shape validator/managed descriptor/opaque handle where runtime tests are required. Internal managed interfaces remain supported goals. |
| Browser profile lacks arbitrary OS services | Browser/Node host split in JS-C09 and exact BCL manifests | Diagnose the reachable member/capability and offer the declared host adapter/remote operation; sharing DTOs must not import server-only code. |
| A host's Number cannot exactly represent every Int64/UInt64 | BigInt export/code generation source and KV-01 boundary wrap | Use BigInt or an explicit textual/word representation. No silent long-to-number precision loss. |
| A plain JS Promise inserts scheduling behavior unlike completed C# await | Independent .NET/JS trace in semantic validation; Kotlin uses a separate coroutine adapter too | Implement managed Task/awaiter behavior and explicit Promise conversion; do not exclude async. |
| Kotlin's own limited reflection and export gates | KS-11/12/14/19 plus positive/negative probes | Describe Kotlin honestly. These limits do not become a C# ceiling; generated metadata and explicit ABI adapters can provide broader capabilities. |

Other unexecuted rows are marked by their actual evidence and assigned acceptance
work. They are not labeled impossible. A product implementation that discovers
an unresolved important capability must return to the named mature code and
specification, compare alternatives and run a new local experiment before
changing the target profile. A schedule preference or difficult port is not
technical grounds for deleting it.

## 9. Completion criteria

Research acceptance requires the source pins, actual experiments, correct
limitations, contracts and detailed task packets to agree. Product acceptance
later requires all of the following independently:

- Full stable C# feature inventory covered by generated-program tests, with
  .NET as semantic oracle and precise target-specific choices where the standard
  permits implementation-defined behavior.
- A closed exact-member standard-library manifest, separate from language syntax
  acceptance; declared host requirements tested positively and negatively.
- Actual native imports and exported runtime behavior, plus strict TypeScript
  positive/negative consumers for the same APIs.
- Independent npm binding packages and the unified declarative Props experience
  against real React/browser behavior, not multiple equivalent UI authoring APIs.
- Shared business logic and Code First remote interaction, each with its own
  validation rather than treating one as evidence for the other.
- Normal local/debug/incremental/production/deployment workflows and measured
  compiler/runtime/bundle costs under JS-C13.

No single React render, arithmetic benchmark, `.d.mts` file, or document-CI
success is sufficient to mark this matrix complete.

## 10. Round-three evidence joined to the same sixty baseline rows

This is an additional evidence join, not a new scope or a replacement for the
Kotlin source study. It contains each of the twenty language, fourteen library,
twelve boundary and fourteen ecosystem IDs exactly once. The historical
round-two join remains in section 7. A generated-associated language row and an
exact BCL member join are different measurements; neither accepts a whole family.

The current sources for this join are
[language-validation-round3.md](language-validation-round3.md),
[bcl-validation-round3.md](bcl-validation-round3.md),
[npm-round3-validation.md](npm-round3-validation.md),
[full-stack-validation-round3.md](full-stack-validation-round3.md) and
[toolchain-validation-round3.md](toolchain-validation-round3.md).
Their source revisions, ordinary/optimized distinctions and host boundaries
apply to every row below. No experiment is counted again merely because it
supports several capabilities.

### Language rows

| ID | Actual round-three evidence association | Boundary still requiring distinct evidence |
| --- | --- | --- |
| KP-L01 | Actual shared compiler repairs the original Single controls and executes the 550-input carrier corpus, 2,947 cross-width inputs and 927 conversion inputs; BCL E03/E06 add compiled Decimal/BigInteger algorithms | Each numeric operator, raw-bit operation and conversion retains its exact assertion domain; family-wide conformance is not inferred |
| KP-L02 | Additional generated source cases exercise nullability, lifted/value behavior and conditional control; N03 checks absent/undefined/null projection and tuple optionality | Native presence and managed nullable values remain separate representations; all null-flow combinations are not one accepted feature |
| KP-L03 | Modern generated cases and actual cross-module TG05 cover inherited/interface/virtual dispatch and shared identity | Every default/static interface/variance interaction still follows its exact language row and generic context |
| KP-L04 | Generated initializer/required/partial cases and TG05 scoped module initializers execute; the private [metadata-producer replay](full-stack-validation-round3.md#104-private-producer-consistency-and-initializer-repair) preserves two old initializer failures and matches all five native records after repair | The reviewed scoped producer now participates in fresh E06/E07 composition with required all-module layouts; module initialization is not every recursive/faulting generic type initializer policy |
| KP-L05 | Shared caller/callee generic-context and EH-context repairs execute; TG05 tests generic statics/interfaces and value/ref behavior across PEs; [public-C03 generic admission](language-validation-round3.md#19-owned-generic-identities-and-exact-constraint-admission-through-c03) has 352 inputs per output and separately verified negatives | The admitted subset does not prove all constraint/variance combinations, cross-module C03 execution or all open/closed reflection contexts |
| KP-L06 | Real binding/Emit diagnostics and supplemental lexical/name tests use official Roslyn; N07 calls actual selected React Router imports | C# binding reuse does not establish every JS export overload dispatcher or named/default boundary |
| KP-L07 | Actual closure/delegate bodies execute in E01–03 and TG05; TG07 inspects the same captured cell changing at real pauses | Complete multicast/event/callback lifetime combinations retain their own corpus |
| KP-L08 | Generated local-function/generic cases remain associated; TG08 proves private-body dependency invalidation and bounded backend reuse | No new claim of whole-program inlining or reified JavaScript export follows from backend cache results |
| KP-L09 | Modern and supplemental generated cases execute extension forms, indexers, operators and conversions with selected official diagnostics | Receiver order, ref mutation and every checked/custom operator combination remain explicit semantic obligations |
| KP-L10 | Official Roslyn-generated record/tuple/anonymous forms remain in the expanded executable inventory; N03 adds real C# tuple projection | TS tuple carriers and managed ValueTuple copies are separate boundaries; all record-inheritance combinations are not accepted by a tuple test |
| KP-L11 | Additional lifetime/layout cases and TG05 observe mutable/nested generic struct copy, boxing and retained reference fields | All unsafe layout/alignment and readonly defensive-copy contexts retain independent checks |
| KP-L12 | Expanded real-source corpus includes modern union/pattern/enum behavior and binding negatives | Ordinary managed unions do not become native TS unions implicitly; exhaustiveness and getter-order branches remain explicit |
| KP-L13 | Actual generated control-flow cases and public-C03 region execution extend prior evidence; independent mutation counterexamples and repaired type/constant/generic admission are recorded in [the C03 ledger](language-validation-round3.md#15-integrated-public-c03-generation-and-independent-consumption) | Those repaired controls do not establish all canonical node families, lifetime proofs or optimizer behavior; executable positives alone do not accept a verifier |
| KP-L14 | Custom builder/context and native-boundary N04 extend real filter/finally/reentry behavior; TG05 fixes derived-exception construction across assemblies | Arbitrary foreign errors, async disposal and every filter/unwind composition keep their exact scope |
| KP-L15 | Custom async builders and logical context execute in the shared chain; N02/N08 exercise Task-backed real Hooks, Suspense and stream lifecycles | React stream abort plus an owned gate is not arbitrary Task cancellation; complete scheduler/context behavior remains distinct |
| KP-L16 | Expanded generated iterators/async iterators, E07 real LINQ enumeration and TG07 paused iterator storage execute | Native iterable adapters and managed async cancellation/disposal are not interchangeable claims |
| KP-L17 | Stateful multicast callbacks, retained converters and reentrant factories execute in E01–03; N06/N08 test real callback/ref cleanup | All managed delegate equality/removal and cross-host lifetime policies remain individually testable |
| KP-L18 | Actual PIA/NoPIA metadata and Linux identity checks extend reflection evidence; [R3-L17](language-validation-round3.md#26-dynamic-invocation-inference-and-authoritative-names) independently replays 157 private dynamic-invocation inputs, including nullable conversions and exact Int32 comparison dependencies; all 157 also pass fresh emission/execution in the reviewed combined-core regression | Linux identity-only controls do not validate portable enabled equivalence; wider binder operations and runtime-created types remain active work |
| KP-L19 | Fixed-buffer, cpblk and ref/location cases execute; [R3-L13](language-validation-round3.md#21-typedreference-execution-metadata-and-exact-pe-boundaries) executes 116 TypedReference inputs per output with separate source/PE negatives; R3-L18 privately verifies live primitive views; N05 runs real worker ownership/atomic controls | TypedReference execution does not close managed varargs or public-C03 admission. Process addresses, aggregate/raw Boolean layouts and typed arena/cross-worker lifetimes retain separate capability and validation requirements |
| KP-L20 | The [current language join](language-coverage.md#round-three-evidence-join) records 181 generated-associated, ten compiler/.NET-only and two non-executable historical rows, with zero unassociated/model-only rows; the 24 supplements have 23 generated-subset associations and one projection-only row, CB-24 | These are evidence categories, not full-feature acceptance. Generator outputs executing in JS does not mean generator drivers execute there; remaining semantic branches retain their own status |

### Managed-library rows

| ID | Actual round-three evidence association | Boundary still requiring distinct evidence |
| --- | --- | --- |
| KP-S01 | Exact scalar comparison/parsing calls, cross-module type identity and BCL E06 generic math execute; the [exact BCL join](bcl-members.md#evidence-states-and-distinct-quantities) records 460 keys across 455 selected declaration rows after E16/E17 | Equals, comparer, identity, hash and ordering remain different contracts; the cumulative join spans named publication revisions and is neither one fresh replay of every provider nor acceptance of all 11,076 target declarations |
| KP-S02 | BCL E07 executes Lookup/grouping/join; E14 adds 1,275 List inputs; [E16](bcl-validation-round3.md#bcl-r3-e16-original-dictionary-bodies-and-dependency-closure) independently replays 434 original-Dictionary/dependency requests, including 194 invocations of 57 original tests; [E17](bcl-validation-round3.md#bcl-r3-e17-original-queuestack-bodies-and-enumeration-dependencies) passes 412 requests including sixty original Queue/Stack tests. Both exact PEs also pass fresh combined-core emission and native/dual-JS replay. A separate 24-input E16 supplement independently executes the original randomized-rehash threshold with 216 collision-hash checks | E14 excludes twelve localized message differences. The full official Dictionary collision suite, its five excluded test dependencies, alternate-key/serialization/ref-return, E17's two inherited constructor profiles and three large-allocation tests, wider set/concurrent and uncalled members remain open |
| KP-S03 | E07 has 994 per-variant inputs, including 22 adapted official methods, 105 upstream assertions and independent callback/disposal/null-order checks | Other ordering, set and reduction source closures require their own exact public tests |
| KP-S04 | Generated array/ref/fixed-buffer paths, 1,297 exact array/interface assignment controls and N05 ArrayBuffer transfer/SAB sharing execute | The tested SZ-array/interface relation does not implement interface operations or rank-one non-SZ metadata; managed bounds/copy semantics remain independent of JS typed-array behavior |
| KP-S05 | E01 ordinal/parsing, E04 text-to-CE/key, E05 search and E08 actual CompareInfo facades execute against fixed native/official expectations | Culture formatting, calendars, all string/builders and all locale/data versions remain member-specific |
| KP-S06 | E10 executes 2,242 matching/capture/split inputs; E11 executes 10,548 replacement/Result/evaluator inputs through real public source and exact dependencies | Complete timeout/resource behavior, static cache overloads and other Regex engines remain active beyond these profiles |
| KP-S07 | E02 rechecks 52,243 mathematical and 12,193 selected unfused-estimate inputs per variant after raw-carrier changes; E03/E06 add exact numeric algorithms | Random/crypto profiles, untested overloads and all NaN payload behavior are separate from these numerical comparisons |
| KP-S08 | Prior DateTime/Guid evidence is retained; [BCL E15](bcl-validation-round3.md#bcl-r3-e15-original-timespan-arithmetic-and-numeric-dependencies) replays 1,729 original-TimeSpan/dependency requests on private and fresh shared publications, with a 66-signature algorithm map | This closes the tested arithmetic/dependency subset; TimeSpan parsing/formatting/provider/span/UTF-8 APIs, whole-date/calendar and timezone behavior remain distinct targets |
| KP-S09 | E09 executes 605 UTF-8 Decoder inputs; E12 executes 1,126 Encoder/fallback/Rune/copy inputs; E13 adds 1,122 UTF-8/ASCII span/state inputs with original Runtime methods, independently reproduced ASCII data and cross-Decoder identity | ASCII one-shot APIs, UTF-16/UTF-32, Base64/hex, public pointer entries and uninvoked overloads retain separate exact closure |
| KP-S10 | Custom builder/context source cases and actual Promise/Task Hook/stream boundaries extend async-library evidence | Structured concurrency, arbitrary scheduler and cancellation races are not accepted by a Promise bridge |
| KP-S11 | E02/E03 compiled factories preserve cached exception identity and both reentrant terminal orders; N04 preserves foreign error values | The measured same-agent resolution policy is not every Lazy mode or a multi-worker shared-object policy |
| KP-S12 | Actual assembly/MVID/token extraction and cross-module identity supplement retained metadata experiments | Full reflection retention, dynamic binder and separately loaded Portable IL remain independent modules |
| KP-S13 | FS E01–04 retain stateful/cross-PE/modifier evidence; [E05](full-stack-validation-round3.md#9-fs-r3-e05-public-c10-records-bind-actual-compiled-value-entries) binds real public records; E06 independently replays fifteen configured-instance inputs and E07 twenty-five effective-contract inputs; [fresh composed E04–E07 publications](full-stack-validation-round3.md#12-fresh-e04e07-publications-on-the-composed-compiler) pass native, dual-Node and dual-Chromium review with complete provider closure | Arbitrary converter families, unrestricted dynamic wire schemas, async/worker activation and other serializer policies/lifetimes remain separate targets |
| KP-S14 | N05 executes Node worker_threads and Chromium DedicatedWorker cloning, transfer and shared-memory cases with positive/negative profiles | Native filesystem/process services stay Node/host-specific; ordinary managed Tasks are not structured-clone objects |

### Native-import and export rows

| ID | Actual round-three evidence association | Boundary still requiring distinct evidence |
| --- | --- | --- |
| KP-I01 | N07 resolves actual type-only aliases through Checker and calls bare-package React Router exports from compiled C# | Named/default/namespace/side-effect imports still retain distinct binding kinds and package conditions |
| KP-I02 | N03/N06/N08 execute typed tuple/object consumers, real component/ref handles and package lifecycle methods | Structural views do not establish native constructor identity or every detached receiver/accessor case |
| KP-I03 | N03 complex types, N07 aliases and N09 public-C07 producer/consumer execution extend automatic projection | N09 now specifically rejects four malformed shapes and preserves predicate/module-export identity in the six original review inputs; general TS assignability remains separate |
| KP-I04 | N04 executes 29 generated/native fault/reentry observations per variant; N08 runs real Tasks, Hooks and streaming boundaries | Callback identity, raw thrown values and Promise fault propagation each keep their own ABI rules |
| KP-I05 | N03/N09 use explicit checked finite-shape/union projections and preserve explicit upstream any | Unknown shapes cannot silently become any; a finite guard is not a general runtime TypeScript checker |
| KP-I06 | The existing 17-scenario ordinary/optimized export corpus is retained | N07 import success does not add a new export scenario or accept every class/function export shape |
| KP-I07 | Existing generic/export and TS consumer results remain the evidence | New internal generic calls and N09 closed projections do not prove arbitrary generic/reified export |
| KP-I08 | Raw integer/floating and tuple carrier tests improve internal/boundary mechanisms | No additional blanket Long/value/special-type export acceptance is inferred; exact existing export profiles remain |
| KP-I09 | Actual Task/Promise imports and lifecycle use are extended in N02/N04/N08 | Those imports are not a new suspend/async export corpus; the prior export lane retains its own scope |
| KP-I10 | N03 executes optional/rest/readonly tuple paths; N05 proves buffer transfer ownership | Tuples, managed collections, JS arrays, native Iterable and transferable buffers are separate conversion policies |
| KP-I11 | N03/N07/N09 produce and compile typed C# binding facades; prior strict TS6/TS7 export consumers remain | Binding extraction/facades are not new TypeScript declaration-export validation; both directions stay separately measured |
| KP-I12 | Existing exported-interface constraints remain; worker/native object boundaries are explicitly checked | No new claim of complete well-known-symbol or host-implemented managed-interface export follows from this round |

### Product and toolchain rows

| ID | Actual round-three evidence association | Boundary still requiring distinct evidence |
| --- | --- | --- |
| KP-E01 | Expanded real C# → official Emit → verified static IL → owned typed representation → ordinary/optimized JS corpus, plus independently consumed public C03 with repaired type/constant and bounded generic admission | All C03 node families, broader constraints, cross-module execution and optimizer admission still require their own evidence; the research backend is not a shipped compiler |
| KP-E02 | Mature Decimal, BigInteger, ICU search/CompareInfo, LINQ and UTF-8 state algorithms now execute through generated callers | Exact selected joins, required target inventory and historical registrations remain separate totals |
| KP-E03 | Actual Checker aliases and public C07 graph feed the same facade generator and compiled package consumers in N07/N09 | Independent Type/Signature/Scope recomputation and eleven identity controls now pass, with a real twelve-export/two-module Checker corpus; open/symbolic scope and general projection remain separate |
| KP-E04 | TG09 packs/restores managed/analyzer assets and compiled npm modules; N11 independently packs/installs the generated Zustand facade and native metadata, imports the installed facade and new consumer PEs, and executes the separately installed original npm runtime in Node/Chromium | The closed package seam is executed; broader ABI upgrades, open generic/middleware projection and other binding packages retain separate gates |
| KP-E05 | N01 safe React Compiler regions, N02 current APIs and N08 Hooks/ref/stream controls use actual official React | Opaque-wrapper unsafe optimization remains rejected; one declarative typed Props API is retained |
| KP-E06 | N06 actual Zustand/router/form/Dialog lifecycle and N08 hydration/store/ref/optimistic checks execute | Application adapters, automatic bindings and framework protocols retain separate scopes |
| KP-E07 | N05 actual Node and browser worker hosts, package/runtime conditions and forbidden clone/profile controls execute | Node native modules and OS services remain capability-specific; no browser equivalence is assumed |
| KP-E08 | E03 shares unchanged DTO/service/converter bodies across original STJ, generated .NET and linked JS assemblies | This is compatible shared code, not automatic admission of arbitrary server dependencies |
| KP-E09 | FS E02–04 establish retained state, terminal factories, cross-module codecs and mutable metadata; E05/E06 bind public records and configured receivers; E07 executes effective-contract factories through one compiled cache owner; fresh composed E04–E07 profiles pass independent native/Node/Chromium review | Arbitrary schemas, service lifetimes, async activation, worker concurrency and remaining client/server policies retain separate gates |
| KP-E10 | TG05 independently compiles ten PEs; E03 independently compiles four service/codec PEs and validates negative joins | One linked static JS module is not independent ESM chunk loading or every multi-load-scope policy |
| KP-E11 | TG06 real MSBuild invalidation plus TG08 measured backend reuse, corruption recovery and concurrent publication execute | Frontend/public-C03 caching, all invalidation categories and watcher coalescing remain separately owned |
| KP-E12 | N01 safe React optimization, TG05 implicit async/module roots and E03 exact native selection before DCE are tested | No optimization may drop observable semantics; these results do not establish all inlining/DCE or performance budgets |
| KP-E13 | TG07 verifies five storage classes in real debuggers; TG09 verifies installed-package maps/cold checks; [TG10](toolchain-validation-round3.md#12-tg-r3-10-versioned-late-attach-recovery-without-reload) independently reproduces version-specific post-binding GC recovery and four subsequent source checks without reload | TG09's original unassisted warm failure remains preserved. Recovery is version/profile-specific; ongoing async workloads, complete IDE expressions and all optimized locals retain separate evidence requirements |
| KP-E14 | TG06–10 execute local MSBuild, actual NuGet/npm installation, Node/Vite/Chromium, clean-equivalent results, durable generation publication and a bounded debugger-recovery policy | End-to-end product SDK/watch workflows, peer upgrades and final product acceptance remain open; no deployment is authorized here |

The row join is complete as an inventory operation. Product/research acceptance
is still open wherever the linked ledgers identify an unresolved technical or
validation branch. No capability is removed because Kotlin lacks it, and no
unfinished C# obligation is converted into a host impossibility.
