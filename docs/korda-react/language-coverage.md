# Stable C# language coverage and Kotlin/JS correspondence

Status: proposed coverage baseline, round-two candidate version 0.2.0; contract JS-C01. This inventory
defines required implementation work. It does not claim completed Korda language
support. The independent current language baseline is C# 15 / .NET 11, verified
as described in [dotnet-sources.md](dotnet-sources.md).

## How to read the matrix

The coverage record is a normalized join of three tables: each `CS-*` feature
joins its `F*` family below for Kotlin's real counterpart/source, C# semantic
strategy, reusable code, independent work, acceptance cases and four separate
support axes. `CB-*` supplements cover base-language semantics missing from a
version-additions list. A feature's own linked specification overrides any broad
family summary. Family grouping does not remove individual feature obligations.

The inventory contains all **193 entries** in the pinned official
[Language-Version-History](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/Language-Version-History.md),
including the two entries that describe documentation/compiler services rather
than executable syntax. The final supplements add base-language rules and the
C# 15 runtime-version relaxation described in the official release notes.
Therefore historical release lists are a starting checklist, not the entire
language specification. This is independent of Kotlin's feature set.

`P` means planned Korda implementation. `A` means an explicit boundary/host adapter
is required. `N/A` means that the axis is not a separate runtime operation for
that feature. These are not “supported” labels. Evidence SV-01 is .NET compiler
validation; SV-02/03 are the bounded generated numeric compiler path; SV-04/05
are manually lowered runtime/decimal experiments. No row becomes production
verified from one of these alone. A dash in local evidence means not locally
verified in this study, not technically impossible.

## Round-two evidence join

R2-L01–R2-L17 and R2-CT01 resolve to [language-validation-round2.md](language-validation-round2.md).
L01–L15 are actual source-to-JS experiments through Roslyn.Emit and the static IL
frontend; L16 independently consumes real canonical region records; CT01 is
compile-time-only evidence. These lanes are defined in [language-implementation.md](language-implementation.md).
L17 separately records generated floating-negation/roundtrip regressions, including
the remaining Single signaling-NaN failures, and a passing isolated raw-bit model.
Its model observations do not add generated feature credit or erase those failures.
A row can now have generated evidence for its stated subset while other cases
remain unverified. In particular, required/init diagnostics, complete interface
variance, all patterns and all async protocols do not inherit acceptance from one
positive runtime case. The first-round counts are preserved in that ledger.

## Round-three evidence join

R3-L01–R3-L09 and R3-CT01 resolve to [language-validation-round3.md](language-validation-round3.md).
The starting commit's exact row audit is 110 without evidence, 70 with an
associated generated result, ten compile/.NET-only, one model-only and two
non-executable entries. This corrects the earlier prose count of 68/nine without
changing its historical experiment results. R3-L01 repairs the previously failing
48/8 controls and moves the existing 550 inputs through actual generation.
Additional entries name only the exercised source branches. A feature row with a
runtime subset still retains its other binding, negative, host and combination
obligations; no evidence-link count is a completed-feature count.
The current join leaves no completely unassociated historical row. Association
does not mean complete validation: R3-L09 observes actual embedded types under
the Linux identity-only oracle, while enabled portable equivalence remains open.
The actual generator-driver observations have a separate toolchain evidence identity. Compiler-only metadata in R3-CT01 stays explicitly
separate from generated execution, including async Main and reference assemblies.


The current mutually exclusive historical-row strata are **181 associated with
actual generated execution, 10 compiler/.NET-only, zero model-only, zero without
an association and two non-executable entries** (193 total). This includes two
generator feature rows whose emitted outputs execute; it does not mean the
generator drivers execute in JS. Six rows move from the prior 175/16 split only
after joining their specific existing/new runtime source branches. The ten
remaining compiler-only rows are CS-015/017/049/050/061/079/084/096/106/115.
The 24 supplements separately have 23 generated-subset associations and one
projection-only association (CB-24), with zero blank rows. CB-23 gains only the
reviewed TypedReference subset in R3-L13; managed/native varargs and public C03
TypedReference execution remain separate open obligations. These counts are
an evidence partition, not completion counts. R3-CB01 resolves to the round-three
ledger; a target-reference capability test is distinct from old-runtime execution.

R3-L20 in [validation §30](language-validation-round3.md#30-physical-size-finite-discovery-and-on-demand-closed-layouts)
adds physical sizeof, finite generic discovery and runtime-created layouts for
the stated Sequential profile. It strengthens the existing CS-092/159/173 and
CB-04/12/17 associations without changing any stratum or full-feature status.
Its 184 native probe rows are distinct (PE closure, closed key) observations,
not 184 language features. Source-publication, fresh-import and retained-static-JS
regression routes are counted separately.

## Family strategies, mature source mappings and acceptance

Kotlin counterpart IDs resolve to [kotlin-parity.md](kotlin-parity.md), and exact
immutable Kotlin file/symbol/SHA records resolve to
[kotlin-sources.md](kotlin-sources.md). The Kotlin source pin is 2.4.21,
`9180ce6a7a7d3627f88b424717583f28ddca052d`. DN/DS identifiers resolve to
[dotnet-sources.md](dotnet-sources.md); Roslyn's matching public package source is
`1324e1d34a0490454837a22370e75bbaeecffb87`, Runtime v11.0.0 is
`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`.

| Family | Kotlin counterpart, real extent and exact source mapping | C# strategy; direct reuse / selective port / independent work | Concrete acceptance obligation |
| --- | --- | --- | --- |
| F01 Binding, syntax and compile-time analysis | KP-L06/L20: ordinary binding, inference and analysis; Kotlin spelling/rules differ. KS-01 frontend staging, KS-02 typed symbols, KS-14 released feature gates | Directly reuse Roslyn parsing/binding/diagnostics and constant/caller substitutions, DS-01–04. Independently adapt operations, source origins and exact symbols; do not reimplement overload selection | Ambiguous overload is a compile diagnostic; chosen overload, named-argument evaluation order, target typing, default values and caller expression match .NET |
| F02 Numeric values, literals and operators | KP-L01: fixed-width integer and IEEE families; JS Number and BigInt implementation choices have real limits. KS-15 `longAsBigInt.kt` masks fixed widths; Kotlin lacks C# decimal/checked operator rules | Port C# numeric tests and Runtime numeric/Decimal policies; own width/mode-aware helpers, DS-06/15/16. Never copy Kotlin division overflow policy blindly | All integral widths and shifts, checked overflow, min/-1, NaN/signed zero, conversions and decimal bits/rounding; SV-02/03/05 are bounded subsets |
| F03 Nullability and conditional access | KP-L02: nullable references/values and safe-call syntax; JS optional/missing is a separate interop state. KS-02/03 types/lowering, KS-11 export nullability | Roslyn null-state analysis reused; nullable value/boxing and lifted operations implemented from DS-16; preserve null/undefined/missing at JS-C06 | Nullable boxing, lifted bool/equality, short-circuit side effects, unconstrained T-null patterns; TS boundary must distinguish missing and explicit null |
| F04 Types, members, construction and dispatch | KP-L03/L04/L06: classes/interfaces/constructors/virtual dispatch; CLR static-init/required/init semantics are not implied. KS-02/03 declaration lowering; KS-07 dispatch reachability | Reuse bound symbols and official emitted constructor/initializer/record synthesis, DS-07/13. Own slots, accessors, type descriptors and per-type initialization | Base/this/field order, explicit/default interface methods, covariance, required/init diagnostics, generic static isolation and failed cctor replay |
| F05 Generics, constraints and variance | KP-L05/L08: erased generic code plus specific reified-inline facilities; C# generic runtime observations differ. KS-02 typed parameters, KS-03 bridges, KS-11 exported generic substitution | Roslyn constraints/inference; own shared-body type dictionaries and selective specialization, generic interface/static abstract dispatch; DS-16/19 | `typeof(T)`, `default(T)`, `new T()`, value copy/boxing, comparer, constraints, variance and static-abstract operator calls work in generated code |
| F06 Values, references and ref-like types | KP-L11/L19: Kotlin value classes are not general mutable C# structs; Kotlin/JS has no identical managed-ref contract. KS-03 value lowering, KS-14 value-class feature gates | Port Roslyn location/defensive-copy/evaluation rules, DS-06–09; own copy/box/ref/slice storage with retained lifetime information | Two ref parameters alias correctly; struct value fields copy while reference fields share; readonly defensive copies, ref returns and allowed suspension lifetimes match .NET |
| F07 Functions, captures, delegates and events | KP-L07/L08/L17: functions/closures are mature; C# multicast delegate identity/event removal is additional. KS-02/03 function/closure transformations | Bind exact signatures and import official closure/event synthesis; preserve captured storage and own delegate invocation/equality and adapter caching; DS-11 | for versus foreach capture, recursive local function, capture of struct/this, multicast ordering and removing an equivalent handler; optional lambda args retain defaults |
| F08 Extensions, conversions and user operators | KP-L09: extension functions/properties and operator conventions mature; C# 14/15 extension forms and instance compound mutation are distinct. KS-03 declaration lowerings | Reuse resolved symbols/conversions, selectively port DS-06/07. Extension member lookup disappears after binding; own ordered location/operator sequence | Checked custom conversion/operator selection; receiver/index evaluated once; `+=` instance versus static behavior; extension indexer dispatch |
| F09 Records, tuples, unions and closed hierarchies | KP-L10/L12: data classes, destructuring and sealed type analysis; no identical C# union boxing or record inheritance contract. KS-02/03 declaration/type lowering, KS-11 export model | Import official synthesized record/equality/copy/hash and union bodies DS-13/14; own descriptors and closed-case dependency fingerprint | Derived record equality contract, shallow with-copy, tuple equality, union value-case boxing/default state, exhaustive closed hierarchy invalidation |
| F10 Patterns and deconstruction | KP-L12: when/type tests/smart casts; not identical to recursive/list/span patterns. KS-03 type-operator/switch lowering | Reuse Roslyn bound diagnostics and official lowered decision-DAG bodies; import typed tests, temporaries and effects from DS-02/12. Any targeted direct-operation recipe needs separate oracle evidence | Getter/deconstruct effects occur correct number/order; list/slice/from-end patterns, guards, nullable/generic/union cases and non-exhaustive diagnostics |
| F11 Control flow and assignments | KP-L13: loops, labels, expressions; unrestricted C# goto is additional. KS-03 loop/returnable-block lowering | JS-JS-AST owns early PlanControlFlow and final structured emission; JS-LOWERING owns scheduling. RegionTree/derived CFG and local irreducible dispatch use JS-C03/DS-04; JS-EXCEPTIONS consumes exit paths before emission | goto across legal regions, labeled break/continue, return-through-finally, null-conditional assignment and expression short circuit preserve effects |
| F12 Exceptions, filters and deterministic cleanup | KP-L14: exceptions/finally mature; .NET first-pass filters require additional machinery. KS-03 exception lowering; C# DS-08/10 and DN-S exception rules | Port cleanup ordering, independently implement two-pass search, activation IDs, FilterBarrier and ForeignCallBarrier; runtime-semantics.md is authoritative | Cross-callee filter runs before inner finally; filter exception becomes false without escaping its barrier; foreign callback search stops at native boundary; finally replacement and reverse disposal |
| F13 Async, awaiters, builders and cancellation | KP-L15: coroutines/suspend and Promise adapters are mature but not Task semantics. KS-16 coroutine/Promise implementation; KS-14 export gates | Reuse bound await protocol and official emitted state-machine/spilling bodies DS-10/17/18; own Task/ValueTask/context/cancel facade and synthetic AsyncCompletion handler | Completed await continues synchronously; incomplete/custom awaiter suspends; initial body failure faults its Task before any caller filter; fault/cancel/token identity, async void, cleanup and context flow |
| F14 Iterators and enumerator protocols | KP-L16: sequences/generator conversion/laziness mature. KS-16/20 implementation/tests | Reuse GetEnumerator/Dispose selections and official emitted iterator bodies DS-09/11, own Current/disposal/re-enumeration state | Lazy start, independent enumerations, early break/finally, Current error states, async MoveNext/Dispose and token combination |
| F15 Collections, collection construction and LINQ | Kotlin stdlib collection/sequence APIs are mature; comparer and .NET query timing differ. KS-17/18/20 copy/view adapters, hash implementations and tests | Bind C# construction/builders and query translation; port Runtime collection/LINQ algorithms, own storage fast paths with proof | Source-order constructor/with arguments and spreads; case-insensitive HashSet; lazy Select/disposal; comparer/hash/mutation/overflow behavior |
| F16 Metadata, reflection, expression trees and dynamic | KP-L18: Kotlin/JS KClass supports a bounded surface; qualifiedName unsupported. KS-19 states the real limit. Kotlin does not provide C# dynamic binder or LINQ expression trees | JS-METADATA-REFLECTION ports metadata/annotations DS-19/20/35, JS-DYNAMIC-BINDER owns DS-21 rules and JS-EXPRESSION-TREES owns DS-33 algorithms with owned descriptors; JS-PORTABLE-IL owns dynamic code DS-31/32. EF visitors DS-22/23 are references | Reflection retention and clear trimming diagnostics; overload-sensitive dynamic; expression evaluation without eval; named/optional tree arguments; runtime-created types retain open dispatch and synchronous prepared loading |
| F17 Embedded/native interop metadata | Kotlin external declarations support JS-native bindings; they do not implement CLR COM/NoPIA. KS-11/12 import/export checks | JS-FRONTEND retains metadata; JS-DECLARATIONS ports the separate TypeIdentifier/layout/signature equivalence relation from DS-34. Native COM services require JS-IO-HOST's declared adapter; JS-C06 owns JS bindings | Equivalent imported types resolve predictably without merging canonical identity; eligibility/layout/generic-interface rules and invalid loadability are tested; an unprovided COM service gets the exact member/host diagnostic |
| F18 Build, generators, references and directives | Kotlin compiler plugins/KLIB/maps/build tasks are mature; Gradle is not MSBuild. KS-01/04/13/21/22 | Direct Roslyn generators/compiler APIs plus ordinary build snapshot; owned semantic artifacts/maps and cache contracts. DS-24/25 supply phase/source-span patterns | Generator outputs and defines affect cache keys; reference-only assemblies cannot masquerade as runtime implementations; line mapping survives output |
| F19 Text literals and interpolation | Kotlin strings/templates and UTF-16 JS strings mature; C# handlers can suppress expression evaluation. KS-20 text/regex test inventory | JS-TEXT reuses Roslyn constants/selected handler members; owns UTF-8 data, managed string identity/interning and compatible formatting/library calls; DS-26/28/29 | Raw-string indentation, escapes, UTF-8 bytes, conditional AppendFormatted evaluation, reference/intern identity and culture-sensitive formatting fixtures |
| F20 Unsafe, synchronization and layout | KP-L19: JS-target memory differs from Kotlin/Native; no ordinary JS physical object-address guarantee. KS-02/03 retain type information, not a native-memory implementation | Own arena/offset pointers, layout/slices and function table; port relevant low-level rules after Roslyn safety checks. Lock/atomics select declared host capabilities | Same-arena pointer arithmetic/fixed/stackalloc, layout and lifetime diagnostics; lock reentrancy and worker atomics; explicit diagnostics for arbitrary OS address/native ABI requests |

## Four-axis coverage matrix

The `B*` families below resolve to the standard-library manifest table in
[csharp-target-profile.md](csharp-target-profile.md). Import/export policies resolve
to [interop-bindings.md](interop-bindings.md). A declaration-generation pass does
not establish either runtime language or library fidelity.

| Family | C# internal language | .NET library | JavaScript import | JavaScript / TypeScript export |
| --- | --- | --- | --- | --- |
| F01 | P; Roslyn binding directly reusable | N/A for syntax; referenced members checked separately | N/A for syntax; bound call uses C06 | N/A for syntax; public shape retained |
| F02 | P; generated subset SV-02/03 | P B02–05; Decimal model SV-05 | P/A checked Number/BigInt/decimal adapters | P/A honest numeric types; no lossy implicit long-to-number |
| F03 | P; nullable boxing model SV-04 | P B08 | P distinct null/undefined/absence | P nullable signature + explicit optional slots |
| F04 | P | P B01/B13/B26 | P external class/interface contract | P/A selected public members or opaque handles |
| F05 | P shared dictionaries/specialization | P generic members in each B family | P/A native generic type descriptions; runtime checks where needed | P/A TS generics plus reified boundary metadata when runtime-observable |
| F06 | P; copy/box/ref model SV-04 | P B07/B08/B22 | A ownership/copy/ref callback ABI | A explicit copy/handle/ref protocol; no false by-reference JS number declaration |
| F07 | P; capture model SV-04 | P B13 | P callback this/identity/lifetime adapters | P callback signatures; multicast remains managed behavior |
| F08 | P | P selected operators/conversions | P explicit imported operators/member functions | P named wrapper API when JS lacks the operator contract |
| F09 | P; C# 15 syntax SV-01 | P equality/hash/union metadata | P/A only checked native-union specialization may erase wrappers | P/A data shape, discriminant or opaque value; ordinary C# union is not automatically erased |
| F10 | P | P accessed length/index/deconstruct/comparer members | P patterns over validated host shapes | N/A for pattern syntax; exported result uses its own ABI |
| F11 | P; labels compile in SV-01 | N/A except invoked calls | N/A control syntax | N/A control syntax; function behavior still tested |
| F12 | P; simple filter/dispose model SV-04 | P exception/IDisposable members | A normalize foreign throws at entry | A original error/cause mapping; no internal dispatch token leakage |
| F13 | P; completed Task model SV-04 | P B14/B15/B16 | P/A Promise and AbortSignal adapters | P/A Promise-facing wrapper, cancellation contract and typed result |
| F14 | P; iterator model SV-04 | P B11/B15 | P/A Iterable/AsyncIterable ownership adapters | P/A iterable facade with disposal contract |
| F15 | P; collection arguments compile in SV-01 | P B07/B09–12 | P/A copy versus live view explicitly chosen | P/A native collection view/copy or managed handle |
| F16 | P | P B12/B26/B27/B32 | P native dynamic is a separate API | P metadata is not automatically exposed; exported dynamic surfaces require declared shape/handle |
| F17 | P embedded metadata; host calls checked | A B31/B33 | P JS imports, A native COM service | A native bridge/remote service; no claim browser has OS COM |
| F18 | P compile-time/build integration | N/A generator host is managed build process | P module/reference metadata | P declarations/maps emitted separately from semantic library |
| F19 | P | P B06/B18/B21 | P/A encoding/culture conversion | P native string/byte boundary with explicit encoding |
| F20 | P stable syntax and managed arena route | P/A B16/B22/B31/B33 | A memory/atomic/native ABI capability | A typed buffers/handles; process pointers require host adapter |

All families have a credible implementation route. The named host restrictions in
F17/F20 attach to particular services or address observability, with alternatives
in the target profile. No family is excluded because its implementation is hard.
The final feature gate must record local evidence for every individual feature,
not promote all members of a family because one fixture passed.

## Independent historical feature inventory

Each row retains an official feature/specification reference. GitHub file
snapshots are pinned; historical issue and older Microsoft documentation links are supplemented by the
pinned official history and standard. Source generators, reference assemblies
and ignored directives remain visible as toolchain obligations. They are not
miscounted as new runtime opcodes.
The historical section grouping mirrors that source checklist; it is not used
as an independent assertion of the first release of every older core statement.
Base-statement obligations are checked separately against the standard below.

<!-- The complete 193-row inventory is maintained below, followed by supplements. -->

### C# 15.0 additions

| ID | Official feature authority | Family / implementation task | Local evidence boundary |
| --- | --- | --- | --- |
| CS-001 | [Collection expression arguments](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-15.0/collection-expression-arguments.md) | F15; JS-COLLECTIONS | SV-01: .NET compile/run; R3-L05: actual with(5) constructor selection and element Add execution; other builder/comparer branches remain open |
| CS-002 | [Unions](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-15.0/unions.md) | F09; JS-DECLARATIONS | SV-01: .NET compile/run only; R2-L04: generated modern-feature subset |
| CS-003 | [Closed hierarchies](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-15.0/closed-hierarchies.md) | F09; JS-DECLARATIONS | SV-01: .NET compile/run only; R2-L04: generated modern-feature subset |
| CS-004 | [Extension indexers](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-15.0/extension-indexers.md) | F08; JS-DECLARATIONS | SV-01: .NET compile/run only; R2-L04: generated modern-feature subset |
| CS-005 | [Labeled `break` and `continue`](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-15.0/labeled-break-continue.md) | F11; JS-JS-AST (JS-LOWERING schedule) | SV-01: .NET compile/run only; R2-L04: generated modern-feature subset |

### C# 14.0 additions

| ID | Official feature authority | Family / implementation task | Local evidence boundary |
| --- | --- | --- | --- |
| CS-006 | [Extension methods and properties](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-14.0/extensions.md) | F08; JS-DECLARATIONS | R2-L04: generated modern-feature subset |
| CS-007 | [Extension operators](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-14.0/extension-operators.md) | F08; JS-DECLARATIONS | R3-L05: extension operator source execution |
| CS-008 | [`field` keyword in properties](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-14.0/field-keyword.md) | F04; JS-DECLARATIONS | R2-L04: generated modern-feature subset |
| CS-009 | [Partial events and constructors](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-14.0/partial-events-and-constructors.md) | F04; JS-DECLARATIONS | R3-L02: partial constructor and event accessor execution |
| CS-010 | [User-defined compound assignment operators](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-14.0/user-defined-compound-assignment.md) | F08; JS-DECLARATIONS | R2-L04: generated modern-feature subset |
| CS-011 | [First-class `Span` types](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-14.0/first-class-span-types.md) | F06; JS-MEMORY-SPANS | R3-L02: array/Span/ReadOnlySpan generic inference |
| CS-012 | [Null-conditional assignment](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-14.0/null-conditional-assignment.md) | F11; JS-JS-AST (JS-LOWERING schedule) | R3-L02/L03: skipped RHS, side-effecting field/property/event and awaited assignments |
| CS-013 | [Unbound generic types in `nameof`](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-14.0/unbound-generic-types-in-nameof.md) | F01; JS-FRONTEND | R3-L02: nameof unbound List<> constant |
| CS-014 | [Simple lambda parameters with modifiers](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-14.0/simple-lambda-parameters-with-modifiers.md) | F07; JS-DECLARATIONS | R3-L02: inferred ref lambda parameter and mutation |
| CS-015 | [Ignored directives](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-14.0/ignored-directives.md) | F18; JS-FRONTEND | R3-CT01: FileBasedProgram/directive positives and CS9297/9298/9299 |
| CS-016 | [Optional and named arguments in `Expression` trees](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-14.0/optional-and-named-parameters-in-expression-trees.md) | F16; JS-EXPRESSION-TREES | R3-L05: optional/in-position named tree execution; R3-CT01: CS9307 out-of-order negative |
| CS-017 | [Async main codegen update](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-14.0/async-main-update.md) | F13; JS-ASYNC | R3-CT01: actual async Main entry metadata only |

### C# 13.0 additions

| ID | Official feature authority | Family / implementation task | Local evidence boundary |
| --- | --- | --- | --- |
| CS-018 | [ESC escape sequence](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-13.0/esc-escape-sequence.md) | F19; JS-TEXT | R3-L02: exact ESC code unit |
| CS-019 | [Method group natural type improvements](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-13.0/method-group-natural-type-improvements.md) | F07; JS-DECLARATIONS | R3-L02: natural method group invocation |
| CS-020 | [`Lock` object](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-13.0/lock-object.md) | F20; JS-LOCATIONS | R3-L05/L07: same-agent recursion, copied scopes and exceptional cleanup |
| CS-021 | [Implicit indexer access in object initializers](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/Language-Version-History.md) | F15; JS-COLLECTIONS | R3-L05: implicit indexer initialization/evaluation |
| CS-022 | [`params` collections](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-13.0/params-collections.md) | F15; JS-COLLECTIONS | R2-L06: generated params ReadOnlySpan construction; R2-CT01 compile-time case |
| CS-023 | [`ref`/`unsafe` in iterators/async](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-13.0/ref-unsafe-in-iterators-async.md) | F06; JS-LOCATIONS | R3-L05: ref-like segments before/after await; R3-CT01: Emit-only CS4007 across suspension |
| CS-024 | [`ref struct` interfaces](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-13.0/ref-struct-interfaces.md) | F06; JS-LOCATIONS | R2-CT01: ref-struct constraint diagnostics; R3-L07: actual constrained call on a ref-struct interface implementation |
| CS-025 | [Overload resolution priority](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-13.0/overload-resolution-priority.md) | F01; JS-FRONTEND | R3-L05: selected overload-priority execution |
| CS-026 | [Partial properties](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-13.0/partial-properties.md) | F04; JS-DECLARATIONS | R2-CT01: partial-property metadata; R3-L07: actual split declaration/implementation getter and setter |
| CS-027 | [Better conversion from collection expression element](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-13.0/collection-expressions-better-conversion.md) | F15; JS-COLLECTIONS | R3-L07: selected collection overload execution; R3-CT01: symbol and ambiguity |

### C# 12.0 additions

| ID | Official feature authority | Family / implementation task | Local evidence boundary |
| --- | --- | --- | --- |
| CS-028 | [Collection expressions](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-12.0/collection-expressions.md) | F15; JS-COLLECTIONS | R2-L06: generated collection builder/Span construction; R2-CT01: spread compile-time only |
| CS-029 | [Primary Constructors](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-12.0/primary-constructors.md) | F04; JS-DECLARATIONS | R2-L04: generated modern-feature subset |
| CS-030 | [Inline Arrays](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-12.0/inline-arrays.md) | F06; JS-MEMORY-SPANS | R2-L06: generated inline-array copy/mutation |
| CS-031 | [Using aliases for any type](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-12.0/using-alias-types.md) | F01; JS-FRONTEND | R2-CT01: tuple alias binding; R3-CB01: actual named-tuple alias creation and field access |
| CS-032 | [Ref readonly parameters](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-12.0/ref-readonly-parameters.md) | F06; JS-LOCATIONS | R3-L02: ref-readonly parameter invocation |
| CS-033 | [Nameof accessing instance members](https://github.com/dotnet/csharplang/issues/4037) | F01; JS-FRONTEND | R3-L07: instance-member nameof value; R3-CT01: constant |
| CS-034 | [Lambda optional parameters](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-12.0/lambda-method-group-defaults.md) | F07; JS-DECLARATIONS | R3-L02: omitted and explicit lambda argument |

### C# 11.0 additions

| ID | Official feature authority | Family / implementation task | Local evidence boundary |
| --- | --- | --- | --- |
| CS-035 | [Raw string literals](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-11.0/raw-string-literal.md) | F19; JS-TEXT | R2-CT01: raw UTF8 source compile-time only; R3-L02: raw literal escaping observed after generation |
| CS-036 | [UTF-8 string literals](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-11.0/utf8-string-literals.md) | F19; JS-TEXT | R2-L06: actual UTF8 literal bytes |
| CS-037 | [Pattern match `Span<char>` on a constant string](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-11.0/pattern-match-span-of-char-on-string.md) | F10; JS-PATTERNS | R3-L05: char-Span constant-string match |
| CS-038 | [Newlines in interpolations](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-11.0/new-line-in-interpolation.md) | F19; JS-TEXT | R3-L05: multiline interpolation result |
| CS-039 | [List patterns](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-11.0/list-patterns.md) | F10; JS-PATTERNS | R2-CT01: list-pattern compile-time only; R3-L02: list prefix/slice/last-element pattern |
| CS-040 | [File-local types](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-11.0/file-local-types.md) | F04; JS-DECLARATIONS | R2-CT01: file-local diagnostics; R3-L07: actual file-local type construction/access |
| CS-041 | [Ref fields](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-11.0/low-level-struct-improvements.md) | F06; JS-LOCATIONS | R3-L02: writable ref field aliases caller storage |
| CS-042 | [Required members](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-11.0/required-members.md) | F04; JS-DECLARATIONS | R2-L04: generated modern-feature subset; R2-CT01: required positive/negative diagnostics |
| CS-043 | [Static abstract members in interfaces](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-11.0/static-abstracts-in-interfaces.md) | F05; JS-DECLARATIONS | R2-L04: generated modern-feature subset |
| CS-044 | [Unsigned right-shift operator](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-11.0/unsigned-right-shift-operator.md) | F02; JS-NUMERICS | SV-02/03: generated numeric subset |
| CS-045 | [`checked` user-defined operators](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-11.0/checked-user-defined-operators.md) | F08; JS-DECLARATIONS | R3-L02: distinct checked and unchecked bound operators |
| CS-046 | [Relaxing shift operator requirements](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-11.0/relaxing_shift_operator_requirements.md) | F08; JS-DECLARATIONS | R3-L02: non-Int32 user shift operand |
| CS-047 | [Numeric IntPtr](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-11.0/numeric-intptr.md) | F02; JS-NUMERICS | R3-L02: numeric IntPtr addition |
| CS-048 | [Auto-default structs](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-11.0/auto-default-structs.md) | F06; JS-LOCATIONS | R3-L02: implicit zeroing of unassigned struct field |
| CS-049 | [Generic attributes](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-11.0/generic-attributes.md) | F16; JS-METADATA-REFLECTION | R3-CT01: bound generic attribute and emitted metadata only |
| CS-050 | [Extended `nameof` scope in attributes](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-11.0/extended-nameof-scope.md) | F01; JS-FRONTEND | R3-CT01: parameter nameof in attribute scope |

### C# 10.0 additions

| ID | Official feature authority | Family / implementation task | Local evidence boundary |
| --- | --- | --- | --- |
| CS-051 | [Record structs](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-10.0/record-structs.md) | F09; JS-DECLARATIONS | R2-L04: generated modern-feature subset |
| CS-052 | [With expression on structs and anonymous types](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-10.0/record-structs.md#allow-with-expression-on-structs) | F09; JS-DECLARATIONS | R2-L04: generated modern-feature subset; R3-L02: anonymous with-copy isolation |
| CS-053 | [Global using directives](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-10.0/GlobalUsingDirective.md) | F01; JS-FRONTEND | R3-L07: global using across two files; R3-CT01: binding facts |
| CS-054 | [Improved definite assignment](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-10.0/improved-definite-assignment.md) | F01; JS-FRONTEND | R3-L07: both conditional-out execution branches; R3-CT01: CS0165 negative |
| CS-055 | [Constant interpolated strings](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-10.0/constant_interpolated_strings.md) | F19; JS-TEXT | R3-L02: const interpolation emitted value |
| CS-056 | [Extended property patterns](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-10.0/extended-property-patterns.md) | F10; JS-PATTERNS | R3-L02: nested property path with relational test |
| CS-057 | [Sealed record ToString](https://github.com/dotnet/csharplang/issues/4174) | F09; JS-DECLARATIONS | R3-L05: sealed record ToString result |
| CS-058 | [Incremental source generators](https://github.com/dotnet/roslyn/blob/1324e1d34a0490454837a22370e75bbaeecffb87/docs/features/incremental-generators.md) | F18; JS-FRONTEND | TG-R3-01–04: actual incremental/classic driver, eight emitted source sets and bounded generated execution; [toolchain ledger](toolchain-validation-round3.md) |
| CS-059 | [Mixed deconstructions](https://github.com/dotnet/csharplang/issues/125) | F10; JS-PATTERNS | R3-L02: existing/new variable mixed deconstruction |
| CS-060 | [Method-level AsyncMethodBuilder](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-10.0/async-method-builders.md) | F13; JS-ASYNC | R3-L04: source generic custom builder completed/pending/faulted/cleanup |
| CS-061 | [#line span directive](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-10.0/enhanced-line-directives.md) | F18; JS-FRONTEND | R3-CT01: actual mapped source span |
| CS-062 | [Lambda improvements](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-10.0/lambda-improvements.md) | F07; JS-DECLARATIONS | R3-L02: natural lambda/method group invocation subset |
| CS-063 | [Interpolated string handlers](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-10.0/improved-interpolated-strings.md) | F19; JS-TEXT | R2-L04: generated modern-feature subset |
| CS-064 | [File-scoped namespaces](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-10.0/file-scoped-namespaces.md) | F01; JS-FRONTEND | R3-L07: file-scoped namespace execution; R3-CT01: mixed-form rejection |
| CS-065 | [Parameterless struct constructors](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-10.0/parameterless-struct-constructors.md) | F04; JS-DECLARATIONS | R3-L02: new versus default struct construction |
| CS-066 | [CallerArgumentExpression](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-10.0/caller-argument-expression.md) | F01; JS-FRONTEND | R3-L05: caller-expression text |

### C# 9.0 additions

| ID | Official feature authority | Family / implementation task | Local evidence boundary |
| --- | --- | --- | --- |
| CS-067 | [Records and `with` expressions](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-9.0/records.md) | F09; JS-DECLARATIONS | R2-L04: generated modern-feature subset |
| CS-068 | [Init-only setters](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-9.0/init.md) | F04; JS-DECLARATIONS | R2-L01: generated static-IL subset; R2-CT01: prohibited init assignment diagnostic; R2-L05: actual accessor thunk |
| CS-069 | [Top-level statements](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-9.0/top-level-statements.md) | F01; JS-FRONTEND | R3-L03: actual top-level Emit/entry in upstream source |
| CS-070 | [Pattern matching enhancements](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-9.0/patterns3.md) | F10; JS-PATTERNS | R2-L04: generated modern-feature subset |
| CS-071 | [Native sized integers](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-9.0/native-integers.md) | F02; JS-NUMERICS | R3-L02: signed/unsigned native arithmetic subset |
| CS-072 | [Function pointers](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-9.0/function-pointers.md) | F20; JS-LOCATIONS | R3-L02/L03: managed calli, typed ref/out/in and variant reference signatures |
| CS-073 | [Suppress emitting `localsinit` flag](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-9.0/skip-localsinit.md) | F20; JS-LOCATIONS | R3-L05: initialized explicit storage execution; R3-CT01: actual InitLocals flag/control |
| CS-074 | [Target-typed new expressions](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-9.0/target-typed-new.md) | F01; JS-FRONTEND | R2-L01: generated static-IL subset |
| CS-075 | [Static anonymous functions](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-9.0/static-anonymous-functions.md) | F07; JS-DECLARATIONS | R2-CT01: capture rejection only; R3-L02: static lambda execution |
| CS-076 | [Target-typed conditional expressions](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-9.0/target-typed-conditional-expression.md) | F01; JS-FRONTEND | R3-L05: target-typed conditional result |
| CS-077 | [Covariant return types](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-9.0/covariant-returns.md) | F04; JS-DECLARATIONS | R3-L05/L07: PE MethodImpl and three-level covariant dispatch |
| CS-078 | [Lambda discard parameters](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-9.0/lambda-discard-parameters.md) | F07; JS-DECLARATIONS | R3-L02: repeated discard lambda parameters |
| CS-079 | [Attributes on local functions](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-9.0/local-function-attributes.md) | F16; JS-METADATA-REFLECTION | R3-CT01: local-function attribute metadata only |
| CS-080 | [Module initializers](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-9.0/module-initializers.md) | F04; JS-DECLARATIONS | R3-L02: actual PE module initializer order, once |
| CS-081 | [Extension `GetEnumerator`](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-9.0/extension-getenumerator.md) | F14; JS-ITERATORS | R3-L02: extension GetEnumerator body/current/iteration |
| CS-082 | [Partial methods with returned values](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-9.0/extending-partial-methods.md) | F04; JS-DECLARATIONS | R3-L02: partial method returning Int32 |
| CS-083 | [Source Generators](https://devblogs.microsoft.com/dotnet/introducing-c-source-generators/) | F18; JS-FRONTEND | TG-R3-01–04: actual incremental/classic driver, eight emitted source sets and bounded generated execution; [toolchain ledger](toolchain-validation-round3.md) |

### C# 8.0 additions

| ID | Official feature authority | Family / implementation task | Local evidence boundary |
| --- | --- | --- | --- |
| CS-084 | [Nullable reference types](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-8.0/nullable-reference-types-specification.md) | F03; JS-LOCATIONS | R2-CT01: nullable warning and guarded positive |
| CS-085 | [Default interface members](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-8.0/default-interface-methods.md) | F04; JS-DECLARATIONS | R2-L04: generated modern-feature subset |
| CS-086 | [Recursive patterns](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-8.0/patterns.md) | F10; JS-PATTERNS | R2-L04: generated modern-feature subset |
| CS-087 | [Async streams](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-8.0/async-streams.md) | F13/F14; JS-ASYNC/JS-ITERATORS | R2-L08: actual async iterator completion/cancel/dispose |
| CS-088 | [Enhanced using](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-8.0/using.md) | F12; JS-EXCEPTIONS | R2-L08: using declarations and await using |
| CS-089 | [Ranges and indexes](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-8.0/ranges.md) | F15; JS-COLLECTIONS | R3-L02/L03: from-end index, slice and pattern index setter |
| CS-090 | [Null-coalescing assignment](https://github.com/dotnet/csharplang/issues/34) | F03; JS-LOCATIONS | R3-L02/L03: null-coalescing assignment side effects |
| CS-091 | [Static local functions](https://github.com/dotnet/csharplang/issues/1565) | F07; JS-DECLARATIONS | R3-L02: static local function invocation |
| CS-092 | [Unmanaged generic structs](https://github.com/dotnet/csharplang/issues/1744) | F05; JS-DECLARATIONS | R3-L02: sizeof constrained unmanaged T; R3-L20: physical closed/growing Sequential generic sizeof subset |
| CS-093 | [Readonly members](https://github.com/dotnet/csharplang/issues/1710) | F06; JS-LOCATIONS | R3-L02: readonly member through in receiver |
| CS-094 | [Stackalloc in nested contexts](https://github.com/dotnet/csharplang/issues/1412) | F20; JS-LOCATIONS | R3-L07: stackalloc initializer nested in argument, actual cpblk |
| CS-095 | [Alternative interpolated verbatim strings](https://github.com/dotnet/csharplang/issues/1630) | F19; JS-TEXT | R3-L05: verbatim interpolated string form |
| CS-096 | [Obsolete on property accessors](https://github.com/dotnet/csharplang/issues/2152) | F16; JS-METADATA-REFLECTION | R3-CT01: accessor CS0618 warning and metadata |
| CS-097 | [Permit `t is null` on unconstrained type parameter](https://github.com/dotnet/csharplang/issues/1284) | F03; JS-LOCATIONS | R3-L05: unconstrained generic null predicate |

### C# 7.3 additions

| ID | Official feature authority | Family / implementation task | Local evidence boundary |
| --- | --- | --- | --- |
| CS-098 | [`System.Enum`, `System.Delegate` and `unmanaged` constraints](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-7.3/blittable.md) | F05; JS-DECLARATIONS | R2-CT01/R3-CT01: Enum/Delegate/unmanaged constraint facts and negatives; R3-L02: actual sizeof(T) through a closed unmanaged generic method |
| CS-099 | [Ref local re-assignment](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-7.3/ref-local-reassignment.md) | F06; JS-LOCATIONS | R3-L02: reassigned managed ref targets second storage |
| CS-100 | [Stackalloc initializers](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-7.3/stackalloc-array-initializers.md) | F20; JS-MEMORY-SPANS | R2-L06: generated stackalloc initializer |
| CS-101 | [Indexing movable fixed buffers](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-7.3/indexing-movable-fixed-fields.md) | F20; JS-MEMORY-SPANS | R3-L07: class-owned fixed buffer indexing and value copy |
| CS-102 | [Custom `fixed` statement](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-7.3/pattern-based-fixed.md) | F20; JS-MEMORY-SPANS | R3-L05: source GetPinnableReference fixed body |
| CS-103 | [Improved overload candidates](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-7.3/improved-overload-candidates.md) | F01; JS-FRONTEND | R3-L07: constraint-pruned execution; R3-CT01: constraint/receiver selected symbols |
| CS-104 | [Expression variables in initializers and queries](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-7.3/expression-variables-in-initializers.md) | F10; JS-PATTERNS | R3-L07: initializer/query out-vars execute; R3-CT01: binding facts |
| CS-105 | [Tuple comparison](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-7.3/tuple-equality.md) | F09; JS-DECLARATIONS | R3-L02: tuple equality and named element loads |
| CS-106 | [Attributes on backing fields](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-7.3/auto-prop-field-attrs.md) | F16; JS-METADATA-REFLECTION | R3-CT01: actual emitted backing-field attribute only |

### C# 7.2 additions

| ID | Official feature authority | Family / implementation task | Local evidence boundary |
| --- | --- | --- | --- |
| CS-107 | [Span and ref-like types](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-7.2/span-safety.md) | F06; JS-MEMORY-SPANS | R2-L06/L07: actual Span/readonly Span storage and bounds |
| CS-108 | [In parameters and readonly references](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-7.2/readonly-ref.md) | F06; JS-LOCATIONS | R2-L02: generated static-IL combination; R2-L10: upstream readonly receiver source |
| CS-109 | [Ref conditional](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-7.2/conditional-ref.md) | F06; JS-LOCATIONS | R2-L10: five upstream ref-conditional source cases |
| CS-110 | [Non-trailing named arguments](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-7.2/non-trailing-named-arguments.md) | F01; JS-FRONTEND | R3-L05: non-trailing named-argument evaluation order |
| CS-111 | [Private protected accessibility](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-7.2/private-protected.md) | F04; JS-DECLARATIONS | R3-L05: legal private-protected body; R3-CT01: CS0122 negative |
| CS-112 | [Digit separator after base specifier](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-7.2/leading-separator.md) | F02; JS-NUMERICS | R3-L05: leading base separator literal value |

### C# 7.1 additions

| ID | Official feature authority | Family / implementation task | Local evidence boundary |
| --- | --- | --- | --- |
| CS-113 | [Async main](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-7.1/async-main.md) | F13; JS-ASYNC | R3-CT01: emitted async Main metadata only; R3-L08: async Main source body execution, separate host wrapper |
| CS-114 | [Default expressions](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-7.1/target-typed-default.md) | F01; JS-FRONTEND | R3-L05: default expression values |
| CS-115 | [Reference assemblies](https://github.com/dotnet/roslyn/blob/1324e1d34a0490454837a22370e75bbaeecffb87/docs/features/refout.md) | F18; JS-FRONTEND | R3-CT01: real reference-only PE/attribute/visibility/stubs; not executable |
| CS-116 | [Inferred tuple element names](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-7.1/infer-tuple-names.md) | F09; JS-DECLARATIONS | R3-L07: inferred tuple member values; R3-CT01: symbols |
| CS-117 | [Pattern-matching with generics](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-7.1/generics-pattern-match.md) | F10; JS-PATTERNS | R3-L07: generic pattern on value/reference instantiations |

### C# 7.0 additions

| ID | Official feature authority | Family / implementation task | Local evidence boundary |
| --- | --- | --- | --- |
| CS-118 | [Out variables](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-7.0/out-var.md) | F06; JS-LOCATIONS | R3-L02: out-var storage and value |
| CS-119 | [Pattern matching](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-7.0/pattern-matching.md) | F10; JS-PATTERNS | R2-L02: generated static-IL combination |
| CS-120 | [Tuples](https://github.com/dotnet/roslyn/blob/1324e1d34a0490454837a22370e75bbaeecffb87/docs/features/tuples.md) | F09; JS-DECLARATIONS | R3-L02: typed tuple construction/copy/field use |
| CS-121 | [Deconstruction](https://github.com/dotnet/roslyn/blob/1324e1d34a0490454837a22370e75bbaeecffb87/docs/features/deconstruction.md) | F09/F10; JS-DECLARATIONS/JS-PATTERNS | R2-L04: generated modern-feature subset |
| CS-122 | [Discards](https://github.com/dotnet/roslyn/blob/1324e1d34a0490454837a22370e75bbaeecffb87/docs/features/discards.md) | F10; JS-PATTERNS | R3-L02: out and lambda discards |
| CS-123 | [Local Functions](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-7.0/local-functions.md) | F07; JS-DECLARATIONS | R2-L02: generated static-IL combination |
| CS-124 | [Binary Literals](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-7.0/binary-literals.md) | F02; JS-NUMERICS | R3-L05: emitted binary literal value |
| CS-125 | [Digit Separators](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-7.0/digit-separators.md) | F02; JS-NUMERICS | R3-L05: emitted digit-separated literal value |
| CS-126 | [Ref returns and locals](https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/ref-returns) | F06; JS-LOCATIONS | R2-L02: generated static-IL combination; R2-L07/L10: actual location identity and ref aliases |
| CS-127 | [Generalized async return types](https://github.com/dotnet/roslyn/blob/1324e1d34a0490454837a22370e75bbaeecffb87/docs/features/task-types.md) | F13; JS-ASYNC | R2-L03: generated async/awaiter subset |
| CS-128 | [More expression-bodied members](https://docs.microsoft.com/dotnet/csharp/programming-guide/statements-expressions-operators/expression-bodied-members) | F01; JS-FRONTEND | R3-L02: expression-bodied readonly/generic/operator members |
| CS-129 | [Throw expressions](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/proposals/csharp-7.0/throw-expression.md) | F12; JS-EXCEPTIONS | R3-L02: null-coalescing throw expression and catch |

### C# 6 additions

| ID | Official feature authority | Family / implementation task | Local evidence boundary |
| --- | --- | --- | --- |
| CS-130 | [Online draft specification (documentation entry)](https://github.com/dotnet/csharpstandard/blob/c81a425cd353e5d904d2dc3fb1c1865bb0d77176/standard/README.md) | F18; JS-FRONTEND | Not an executable language addition |
| CS-131 | [Compiler service APIs (tooling entry)](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/Language-Version-History.md) | F18; JS-FRONTEND | Not an executable language addition |
| CS-132 | [Import of static type members into namespace](https://docs.microsoft.com/dotnet/csharp/language-reference/keywords/using-static) | F01; JS-FRONTEND | R3-L05: static import resolved execution |
| CS-133 | [Exception filters](https://docs.microsoft.com/dotnet/csharp/language-reference/keywords/when) | F12; JS-EXCEPTIONS | SV-04: manual runtime model subset; R2-L02: generated static-IL combination; R2-L16: independent canonical filter/finally consumer |
| CS-134 | [Await in catch/finally blocks](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/Language-Version-History.md) | F13; JS-ASYNC | R2-L03: generated async/awaiter subset; R2-L08: awaited cleanup/replacement; R2-L16: canonical awaited finally |
| CS-135 | [Auto property initializers](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/Language-Version-History.md) | F04; JS-DECLARATIONS | R3-L05/L07: actual auto-property initialization |
| CS-136 | [Default values for getter-only properties](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/Language-Version-History.md) | F04; JS-DECLARATIONS | R3-L05/L07: getter-only property initialization |
| CS-137 | [Expression-bodied members](https://docs.microsoft.com/dotnet/csharp/programming-guide/statements-expressions-operators/expression-bodied-members) | F01; JS-FRONTEND | R2-L01: generated static-IL subset |
| CS-138 | [Null propagator (null-conditional operator, succinct null checking)](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/Language-Version-History.md) | F03; JS-LOCATIONS | R2-L12: generated event null-conditional invocation |
| CS-139 | [String interpolation](https://docs.microsoft.com/dotnet/csharp/language-reference/tokens/interpolated) | F19; JS-TEXT | R3-L02: generated standard interpolation with explicit BCL handler binding |
| CS-140 | [nameof operator](https://docs.microsoft.com/dotnet/csharp/language-reference/operators/nameof) | F01; JS-FRONTEND | R3-L02: nameof constants observed at runtime |
| CS-141 | [Dictionary initializer](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/Language-Version-History.md) | F15; JS-COLLECTIONS | R3-L07: dictionary indexer initializer execution |

### C# 5 additions

| ID | Official feature authority | Family / implementation task | Local evidence boundary |
| --- | --- | --- | --- |
| CS-142 | [Asynchronous methods](https://docs.microsoft.com/dotnet/csharp/programming-guide/concepts/async/) | F13; JS-ASYNC | SV-04: completed Task subset; R2-L03: generated async/awaiter subset; R2-L08/L16: generated/canonical suspension cleanup subsets |
| CS-143 | [Caller info attributes](https://docs.microsoft.com/dotnet/csharp/language-reference/attributes/caller-information) | F01; JS-FRONTEND | R3-L05: caller-member substitution result |
| CS-144 | [Fresh foreach iteration variable for capture](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/Language-Version-History.md) | F07; JS-CLOSURES-DELEGATES | SV-04: manual runtime model subset; R2-L02: generated static-IL combination |

### C# 4 additions

| ID | Official feature authority | Family / implementation task | Local evidence boundary |
| --- | --- | --- | --- |
| CS-145 | [Dynamic binding](https://docs.microsoft.com/dotnet/csharp/programming-guide/types/using-type-dynamic) | F16; JS-DYNAMIC-BINDER | R2-L14: generated dynamic callers and bounded managed binder |
| CS-146 | [Named and optional arguments](https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/named-and-optional-arguments) | F01; JS-FRONTEND | R2-L14: named dynamic evaluation; R2-N10 interop: native omission marker subset |
| CS-147 | [Co- and Contra-variance for generic delegates and interfaces](https://docs.microsoft.com/dotnet/standard/generics/covariance-and-contravariance) | F05; JS-TYPE-DISPATCH | R2-L12: generated covariant reference interface subset |
| CS-148 | [Embedded interop types ("NoPIA")](https://docs.microsoft.com/dotnet/framework/interop/type-equivalence-and-embedded-interop-types) | F17; JS-DECLARATIONS/JS-IO-HOST | R3-L09: actual /link embedding and Linux identity-only runtime controls; enabled portable equivalence positive oracle remains open |

### C# 3 additions

| ID | Official feature authority | Family / implementation task | Local evidence boundary |
| --- | --- | --- | --- |
| CS-149 | [Implicitly typed local variables](https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/implicitly-typed-local-variables) | F01; JS-FRONTEND | R2-L01: generated static-IL subset |
| CS-150 | [Object and collection initializers](https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/object-and-collection-initializers) | F04/F15; JS-DECLARATIONS/JS-COLLECTIONS | R2-L01: generated static-IL subset |
| CS-151 | [Auto-Implemented properties](https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/auto-implemented-properties) | F04; JS-DECLARATIONS | R2-L01: generated static-IL subset |
| CS-152 | [Anonymous types](https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/anonymous-types) | F09; JS-DECLARATIONS | R3-L02: anonymous allocation and with copy |
| CS-153 | [Extension methods](https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods) | F08; JS-DECLARATIONS | R3-L03: actual unreduced extension-method function pointer |
| CS-154 | [Query expressions, a.k.a LINQ (Language Integrated Query)](https://docs.microsoft.com/dotnet/csharp/linq/query-expression-basics) | F15; JS-COLLECTIONS | R3-L02: where/select query and Sum through exact BCL bindings |
| CS-155 | [Lambda expression](https://docs.microsoft.com/dotnet/csharp/programming-guide/statements-expressions-operators/lambda-expressions) | F07; JS-CLOSURES-DELEGATES | SV-04: manual runtime model subset; R2-L02: generated static-IL combination |
| CS-156 | [Expression trees](https://docs.microsoft.com/dotnet/csharp/programming-guide/concepts/expression-trees/) | F16; JS-EXPRESSION-TREES | R2-L13: generated expression factories and bounded library interpreter |
| CS-157 | [Partial methods](https://docs.microsoft.com/dotnet/csharp/language-reference/keywords/partial-method) | F04; JS-DECLARATIONS | R3-L02: actual partial method definition/implementation |
| CS-158 | [Lock statement](https://docs.microsoft.com/dotnet/csharp/language-reference/keywords/lock-statement) | F20; JS-LOCATIONS | R2-L12: single-agent reentrant Monitor only |

### C# 2 additions

| ID | Official feature authority | Family / implementation task | Local evidence boundary |
| --- | --- | --- | --- |
| CS-159 | [Generics](https://docs.microsoft.com/dotnet/csharp/programming-guide/generics/) | F05; JS-TYPE-DISPATCH | R2-L02: generated static-IL combination; R2-L12/L13: closed dispatch/context and reflection new T subsets; R3-L20: finite parameter flow and owned runtime Sequential layout construction |
| CS-160 | [Partial types](https://docs.microsoft.com/dotnet/csharp/language-reference/keywords/partial-type) | F04; JS-DECLARATIONS | R3-L02: split partial constructor/event/method declarations |
| CS-161 | [Anonymous methods](https://docs.microsoft.com/dotnet/csharp/programming-guide/statements-expressions-operators/anonymous-functions) | F07; JS-CLOSURES-DELEGATES | R3-L05: captured anonymous-method invocation |
| CS-162 | [Iterators, a.k.a yield statement](https://docs.microsoft.com/dotnet/csharp/language-reference/keywords/yield) | F14; JS-ITERATORS | SV-04: iterator model subset; R2-L02: generated static-IL combination |
| CS-163 | [Nullable types](https://docs.microsoft.com/dotnet/csharp/language-reference/builtin-types/nullable-value-types) | F03; JS-LOCATIONS | SV-04: manual runtime model subset; R2-L02: generated static-IL combination |
| CS-164 | [Getter/setter separate accessibility](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/Language-Version-History.md) | F04; JS-DECLARATIONS | R3-L07: private accessor legal path; R3-CT01: getter/setter diagnostics |
| CS-165 | [Method group conversions (delegates)](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/Language-Version-History.md) | F07; JS-CLOSURES-DELEGATES | R2-L12: virtual/generic method-group identity |
| CS-166 | [Static classes](https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/static-classes-and-static-class-members) | F04; JS-DECLARATIONS | R3-L02: static-class members and module initialization |
| CS-167 | [Delegate inference](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/Language-Version-History.md) | F07; JS-CLOSURES-DELEGATES | R3-L02: inferred natural delegate invocation |
| CS-168 | [Type and namespace aliases](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/Language-Version-History.md) | F01; JS-FRONTEND | R3-L05/L07: type/namespace aliases execute |
| CS-169 | [Covariance and contravariance](https://docs.microsoft.com/dotnet/csharp/programming-guide/concepts/covariance-contravariance/) | F05; JS-TYPE-DISPATCH | R2-L12: covariant interface subset |

### C# 1.2 additions

| ID | Official feature authority | Family / implementation task | Local evidence boundary |
| --- | --- | --- | --- |
| CS-170 | [Dispose in foreach](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/Language-Version-History.md) | F12; JS-EXCEPTIONS | SV-04: manual runtime model subset; R2-L02: generated static-IL combination |
| CS-171 | [foreach over string specialization](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/Language-Version-History.md) | F14; JS-ITERATORS | R3-L02: exact UTF16 foreach including lone surrogate |

### C# 1.0 additions

| ID | Official feature authority | Family / implementation task | Local evidence boundary |
| --- | --- | --- | --- |
| CS-172 | [Classes](https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/classes) | F04; JS-DECLARATIONS | R2-L01: generated static-IL subset |
| CS-173 | [Structs](https://docs.microsoft.com/dotnet/csharp/language-reference/builtin-types/struct) | F06; JS-LOCATIONS | SV-04: manual runtime model subset; R2-L01: generated static-IL subset; R3-L20: native physical-size/offset/alignment and separate hash contribution controls |
| CS-174 | [Enums](https://docs.microsoft.com/dotnet/csharp/language-reference/builtin-types/enum) | F02; JS-NUMERICS | R3-L05: enum underlying-width observations |
| CS-175 | [Interfaces](https://docs.microsoft.com/dotnet/csharp/programming-guide/interfaces/) | F04; JS-DECLARATIONS | R2-L02: generated static-IL combination; R2-L12: multiple closed explicit interfaces |
| CS-176 | [Events](https://docs.microsoft.com/dotnet/csharp/language-reference/keywords/event) | F07; JS-CLOSURES-DELEGATES | R2-L12: actual field-event accessor/CAS loop |
| CS-177 | [Operator overloading](https://docs.microsoft.com/dotnet/csharp/language-reference/operators/operator-overloading) | F08; JS-DECLARATIONS | R2-L04: generated modern-feature subset |
| CS-178 | [User-defined conversion operators](https://docs.microsoft.com/dotnet/csharp/language-reference/operators/user-defined-conversion-operators) | F08; JS-DECLARATIONS | R3-L02: same-parameter Int32/Int64 conversion members remain distinct |
| CS-179 | [Properties](https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/properties) | F04; JS-DECLARATIONS | R2-L01: generated static-IL subset |
| CS-180 | [Indexers](https://docs.microsoft.com/dotnet/csharp/programming-guide/indexers/) | F04; JS-DECLARATIONS | R3-L05: source indexer getter/setter |
| CS-181 | [Output parameters (out and ref)](https://docs.microsoft.com/dotnet/csharp/language-reference/keywords/out) | F06; JS-LOCATIONS | SV-04: manual runtime model subset; R2-L01: generated static-IL subset; R2-L13: reflection ref/out copy-back; R2-L16: canonical ref store |
| CS-182 | [`params` arrays](https://docs.microsoft.com/dotnet/csharp/language-reference/keywords/params) | F15; JS-COLLECTIONS | R3-L02: params array construction/iteration |
| CS-183 | [Delegates](https://docs.microsoft.com/dotnet/csharp/programming-guide/delegates/) | F07; JS-CLOSURES-DELEGATES | R2-L02: generated static-IL combination; R2-L12: nominal/generic/virtual delegate identity |
| CS-184 | [Expressions](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/Language-Version-History.md) | F11; JS-JS-AST (JS-LOWERING schedule) | R2-L01: generated static-IL subset |
| CS-185 | [using statement](https://docs.microsoft.com/dotnet/csharp/language-reference/keywords/using-statement) | F12; JS-EXCEPTIONS | SV-04: manual runtime model subset; R3-L02: generated Dispose after using body |
| CS-186 | [goto statement](https://docs.microsoft.com/dotnet/csharp/language-reference/keywords/goto) | F11; JS-JS-AST (JS-LOWERING schedule) | R2-L02: generated static-IL combination |
| CS-187 | [Preprocessor directives](https://docs.microsoft.com/dotnet/csharp/language-reference/preprocessor-directives/) | F18; JS-FRONTEND | R3-L07: conditional source execution; R3-CT01: defined/disabled/error directives |
| CS-188 | [Unsafe code and pointers](https://docs.microsoft.com/dotnet/csharp/programming-guide/unsafe-code-pointers/) | F20; JS-MEMORY-SPANS | R2-L06/L07: managed arena/pointer/reinterpret subset |
| CS-189 | [Attributes](https://docs.microsoft.com/dotnet/csharp/programming-guide/concepts/attributes/) | F16; JS-METADATA-REFLECTION | R3-L02: Conditional omission suppresses argument effects |
| CS-190 | [Literals](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/Language-Version-History.md) | F01; JS-FRONTEND | R2-L01: generated static-IL subset |
| CS-191 | [Verbatim identifier](https://docs.microsoft.com/dotnet/csharp/language-reference/tokens/verbatim) | F01; JS-FRONTEND | R3-L08: keyword identifiers in actual generated execution |
| CS-192 | [Unsigned integer types](https://github.com/dotnet/csharplang/blob/6ff98c92eea1f76b65912a3f122bb2f67e47671b/Language-Version-History.md) | F02; JS-NUMERICS | SV-02/03: generated numeric subset |
| CS-193 | [Boxing and unboxing](https://docs.microsoft.com/dotnet/csharp/programming-guide/types/boxing-and-unboxing) | F06; JS-LOCATIONS | SV-04: manual runtime model subset; R2-L02: generated static-IL combination; R2-L12: boxed struct equality versus identity; R3-L01: exact raw IEEE carrier in value/ref unbox paths |

## Base-specification and release-note supplements

These obligations are not optional merely because the additions list gives them
no dedicated historical bullet. Standard paths below use DN-S
`c81a425cd353e5d904d2dc3fb1c1865bb0d77176`; later features use the linked proposal
and release source. They inherit the same four-axis records and source/strategy
join as the historical entries.

| ID | Independently checked obligation and official semantic basis | Family / owner | Required positive and negative acceptance | Actual local evidence boundary |
| --- | --- | --- | --- | --- |
| CB-01 | Lexical Unicode, escapes, comments, line endings, literal types and preprocessor conditional sections; `standard/lexical-structure.md` | F01; JS-FRONTEND | Equivalent Unicode identifiers bind; inactive sections do not enter output; invalid tokens retain Roslyn source diagnostics | R3-CB01: escaped/Unicode-format identifiers, distinct normalization forms, LF/CRLF/CR trivia, inactive sections and literal execution; 11 literal-type facts and invalid-token/#error diagnostics remain compiler observations |
| CB-02 | Namespace/type/member name resolution, using aliases/static, extern aliases and accessibility; `standard/basic-concepts.md`, `namespaces.md` | F01/F04; JS-FRONTEND | Two same-named assembly types remain distinct; ambiguous/unavailable names fail before emit | TG-R3-05: actual extern-alias consumers keep equal full names from distinct assemblies separate; R3-CB01: using/static aliases execute, and ambiguous/unavailable/inaccessible/extern-alias boundaries retain exact Roslyn diagnostics |
| CB-03 | Implicit/explicit numeric, enum, reference, boxing/unboxing, nullable, tuple, dynamic, anonymous-function, user-defined and lifted conversions; `standard/conversions.md` | F02/F03/F06/F07/F08; JS-NUMERICS/JS-LOCATIONS | Conversion matrix includes checked bounds, null/unbox errors, lifted operator effects and exact selected user conversion; no generic JS coercion fallback | R2-L01/L02: numeric, boxing, nullable subsets; R2-L17: raw Single copy/box/ref model only, generated signaling-NaN roundtrip remains failing; R3-L01: actual raw carrier copy/boxing and six IEEE width conversions; R3-L06: source-category signedness and checked/unchecked floating integral boundaries |
| CB-04 | Constants, default values, sizeof, typeof, default(T), new T and type tests; `standard/expressions.md`, `unsafe-code.md` | F01/F05/F20; JS-DECLARATIONS/JS-LOCATIONS | Constant overflow diagnosed; generic default/type identity correct; sizeof layout matches profile | R2-L04: typeof/type test subset; R2-L13: generated new T and reflection constructor subset; R3-L20: exact physical sizeof and on-demand closed Sequential layouts |
| CB-05 | Definite assignment, variable categories, parameter passing and evaluation order; `standard/variables.md`, `expressions.md` | F01/F06; JS-FRONTEND/JS-LOCATIONS | Ref/out aliases, property access versus ref return, named arguments and a side-effecting index are evaluated exactly once | R2-L01/L02: ref and value passing subsets; R2-L13: ref/out copy-back; R2-L14: named operand order; R2-L16: canonical ref/location subset |
| CB-06 | Unary/binary/conditional/coalescing/assignment/increment operators, checked/unchecked and short circuit; `standard/expressions.md` | F02/F03/F08/F11; JS-NUMERICS/JS-LOCATIONS/JS-JS-AST | Trace of `&&`, `\|\|`, `??`, `?:`, compound and prefix/postfix forms matches .NET; incorrect duplication is a failing oracle case | R2-L01/L02: arithmetic/control subsets; R2-L17: typed floating negation fixed, current Single bit carrier still incomplete; R3-L01: unchanged 48/8 controls now pass; R3-L02/L03 null-conditional and coalescing effects |
| CB-07 | Array rank, lengths, bounds, vector covariance/store checks, initialization and element copying; `standard/arrays.md` | F06/F15; JS-LOCATIONS/JS-COLLECTIONS | Rectangular arrays and jagged arrays differ correctly; covariant invalid store throws; negative/out-of-range index cannot silently access a JS property | R2-L01/L02: vector initialization/ref subset; R2-L09: rectangular layout/covariance/bounds; R2-L06: element-copy subset |
| CB-08 | All statements: blocks, empty, local declarations, if/switch, while/do/for/foreach, break/continue/goto, return, throw, try, checked, lock and using; `standard/statements.md` | F11/F12/F14/F20; JS-JS-AST/JS-EXCEPTIONS/JS-ITERATORS/JS-LOCATIONS | Ordinary and unstructured control with cleanup; no legal statement omitted from the operation inventory | R2-L01/L02/L04: for/goto/labeled/cleanup subset; R2-L12: reentrant lock; R2-L16: actual canonical loop/try/leave subset |
| CB-09 | Inheritance, hiding versus overriding, abstract/sealed, virtual/interface/default dispatch and explicit implementations; `standard/classes.md`, `interfaces.md` plus accepted later specs | F04/F05; JS-DECLARATIONS | Same name in different slots stays distinct; interface variance/default selection and constrained generic calls match .NET | R2-L02/L04: virtual/interface/default/static-abstract dispatch; R2-L12: multiple closed interfaces and override generic contexts |
| CB-10 | Instance/base/static constructors, const/readonly/volatile fields, static initialization timing/failure, object initialization; `standard/classes.md` | F04/F06/F20; JS-DECLARATIONS/JS-LOCATIONS | Initializer order and cached TypeInitializationException; readonly defensive copies and volatile/atomic policy verified | R2-L01/L02/L04: construction/primary/cctor subset; R3-L02: actual module cctor and default/new struct distinction; R3-L07: actual initializer/query storage; cross-module behavior has separate toolchain evidence |
| CB-11 | Property/indexer accessor behavior, auto properties, init/required, field-like/custom events and multicast delegates; `standard/classes.md`, `delegates.md` plus feature specs | F04/F07; JS-DECLARATIONS | Event add/remove identity, invocation-list order and accessor effects; init is not falsely emitted as Object.freeze | R2-L01/L02/L04: accessor/init/delegate subset; R2-L12: actual field-event accessor/CAS and delegate identity |
| CB-12 | Object/value equality, interface IEquatable dispatch, enum underlying widths, record/tuple equality and hashing; standard types/enums + CoreLib DS-16 | F02/F06/F09/F15; JS-DECLARATIONS/JS-COLLECTIONS | NaN comparer versus operator, boxed equality versus identity, mutable struct and comparer-aware dictionary keys | R2-L02/L04: box/record identity/equality subset; R2-L12: boxed value equality and nominal delegate identity; R3-L01: NaN comparer/operator distinction; R3-L02 tuple equality; R3-L07: source IEquatable span comparison and three-level MethodImpl dispatch; R3-L20: physical versus hash-size accounting, true/hidden slots and InlineArray cache-order controls |
| CB-13 | Exception search, rethrow, filters, finally replacement and static initialization boundaries; `standard/exceptions.md`, statements + Roslyn filter/async-EH tests | F12; JS-EXCEPTIONS | Cross-method filters before inner cleanup; filter barrier; finally throws new exception; rethrow preserves logical dispatch | R2-L02/L03: actual filter/barrier/replacement/async cleanup; R2-L13: reflection-owned catch; R2-L16: independently verified canonical filters/finally |
| CB-14 | Await protocol, custom builders/awaiters, async void, ref safety between suspension points and await in cleanup; accepted async specifications + DS-10/17 | F06/F13; JS-ASYNC | Completed versus incomplete await order, faulted versus canceled result, custom builder and AsyncLocal/context flow | R2-L03: completed/incomplete/custom awaiter/ValueTask subset; R2-L08: cancellation/awaited disposal; R2-L16: controlled suspension snapshots; R3-L04: real generic builder and logical context capture/isolation/suppression |
| CB-15 | Foreach pattern, ref/ref readonly iteration, extension enumerators, array/string/span specialization and disposal; standard statements + DS-02/09 | F06/F14; JS-ITERATORS | Fresh capture per iteration; ref iteration mutates underlying storage; early break disposes and invalid Current follows the chosen interface contract | R2-L02: foreach capture/dispose subset; R2-L06/L09/L10: actual Span/array/ref/readonly source subsets; R3-L02: string UTF16 and extension enumerator execution |
| CB-16 | Iterator laziness, repeatability, exception timing, async iterator cancellation and asynchronous disposal; standard iterators + DS-11 | F13/F14; JS-ITERATORS | Creation has no body effects; independent enumeration; cancellation/dispose across yield/await runs finally exactly once | R2-L02: lazy synchronous iterator/early dispose subset; R2-L08: generated async iterator/cancellation/disposal |
| CB-17 | Pointer types, arithmetic/comparison/casts, address/dereference/member/index, fixed buffers, fixed statement and stackalloc; `standard/unsafe-code.md` | F20; JS-LOCATIONS | Same-arena pointer algorithm and layout; dangling/debug ref diagnosed; unsupported physical/native address requests identify exact capability | R2-L06/L07: actual arena/pointer/location/reinterpret subset; R3-L01: signaling-NaN arena and reinterpretation; R3-L05/L07: custom fixed, movable buffers/copy and nested stackalloc cpblk; R3-L20: physical array stride and prototype-named structured-element byte offsets |
| CB-18 | Managed/unmanaged function-pointer calling conventions and interop attributes; C# 9 function-pointer spec and Runtime interop metadata | F17/F20; JS-LOCATIONS/JS-IO-HOST | Managed function-table signature correct; native calling convention requires an explicit adapter instead of guessed JS invocation | R3-L02/L03: managed default-convention function pointers and real decoded signatures; unmanaged ABI unexecuted |
| CB-19 | Finalizers, weak references, GC lifetime APIs and resource release; standard classes/automatic-memory-management plus Runtime API contracts | F04/F20; JS-LOCATIONS/JS-IO-HOST | IDisposable deterministic cleanup; weak/finalization APIs specify the host guarantee they actually provide; no fabricated collection timing | R2-L02: deterministic iterator cleanup only |
| CB-20 | Attributes/targets/conditional attributes, generic attributes, nullable/ref-safety metadata and conditional calls; `standard/attributes.md`, Roslyn bound symbols | F01/F16/F18; JS-FRONTEND/JS-DYNAMIC | Conditional omission removes argument effects correctly; reflected metadata roots keep selected attributes and constructor data | R3-L02: real Conditional call omission; reflected attribute branches remain pending; R3-CT01: bound generic/local/backing-field attribute metadata, not reflected materialization |
| CB-21 | Lock/Monitor, System.Threading.Lock, Interlocked/Volatile and memory-order guarantees for supported storage; standard statements/classes + Runtime B16 | F20; JS-LOCATIONS/JS-IO-HOST | Reentrant same-agent lock; worker shared-buffer atomic test; main-thread blocking diagnostic is specific and documented | R2-L12: same-agent Monitor and event reference CAS; workers unverified |
| CB-22 | C# 15 non-virtual static interface members when targeting older runtimes; [official C# 15 notes](https://learn.microsoft.com/dotnet/csharp/whats-new/csharp-15#non-virtual-static-interface-members-on-older-runtimes) | F04/F18; JS-FRONTEND/JS-DECLARATIONS | Static interface helper binds under appropriate references; default/static-abstract runtime requirements are not accidentally erased | R3-CB01: actual netstandard 2.0 references distinguish C# 14/15 and runtime capability gates; four emitted libraries execute 10 inputs through imported PE/JS against current .NET, not an old-runtime execution claim |
| CB-23 | Compiler-supported TypedReference/`__makeref`/`__reftype`/`__refvalue`/`__arglist` extension forms; DN-R `CSharpOperationFactory.cs` BoundKind cases | F06/F17/F20; JS-FRONTEND/JS-LOCATIONS | Explicitly inventory nonstandard compiler extensions; typed reference = location + type descriptor; managed varargs pack includes types, native varargs needs ABI adapter | SV-07: public operation projection; R3-L13: actual TypedReference source/PE execution, 116 inputs per output plus eight PE/nine source negatives; managed/native varargs and public C03 remain open |
| CB-24 | Unsupported-operation projection is not unsupported language: stackalloc/pointer/TypedReference nodes can have OperationKind.None; DN-R `CSharpOperationFactory.cs` | F01/F20; JS-FRONTEND | Whitelisted syntax plus SemanticModel adapter recovers type/children/origin; an unrecognized None node fails with source diagnostics, never silent omission | SV-07: projection only; static-IL route does not accept source-operation adapter |

CB-23 is recorded as a compiler extension, separately from standardized stable
language additions. It prevents a public semantic API gap from remaining hidden.
It does not change the language version or claim native varargs work without a
host ABI. CB-22 is a release-note supplement to the historical list, not a seventh
invented C# 15 feature.

## Preview boundary and completion gate

The [official C# 15 notes](https://learn.microsoft.com/dotnet/csharp/whats-new/csharp-15#memory-safety)
explicitly mark the updated memory-safety model as preview. Pointer-context
relaxations, requires-unsafe obligations, `safe`, `unsafe(expression)` and the
`updated-memory-safety-rules` compiler feature therefore belong to a separately
versioned preview profile. Stable unsafe/ref/scoped/function-pointer capabilities
remain in this inventory. This is a release-status distinction, not a technical
claim that preview semantics are impossible to implement.

JS-LANGUAGE-COVERAGE must maintain a machine-readable companion in future product
tests, with each CS/CB ID linked to positive/negative source, exact reference pack,
frontend adapter, semantic pass, runtime/library members, import/export cases and
results. It compares the pinned historical inventory, current release notes,
standard chapter coverage and Roslyn operation/syntax/synthesis inventories. New
upstream entries make the upgrade gate fail until classified; obsolete entries
are preserved with a reason rather than deleted to make coverage look complete.

Every family has a named task and detailed algorithm in the frontend/runtime/IR
design. Final product acceptance requires generated-code evidence for each
required entry and symbol closure for invoked library members. An unsupported
host operation additionally needs the platform proof and alternative route
described by the target profile. A passing React example or a broad “C# supported”
label cannot satisfy this gate.
