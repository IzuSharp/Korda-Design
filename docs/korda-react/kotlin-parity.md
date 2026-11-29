# Kotlin/JS product baseline and capability coverage

Status: research baseline and required implementation scope, version 0.1.0.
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
| KP-L10 Data, tuples and destructuring | Mature data-class equality/copy/destructuring. Kotlin data classes do not implement every C# record-class inheritance or ValueTuple rule. | F09: port Roslyn synthesis recipes for records, anonymous types, tuples and deconstruction; retain shallow reference-field behavior and value-field copies. | KS-02/03; KV-01/06/08. `JS-DECLARATIONS`, `JS-PATTERNS`: derived record equality/copy, tuple names/identity and deconstruction effects. |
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

## 7. Genuine limitations, not difficulty-based exclusions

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

## 8. Completion criteria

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
