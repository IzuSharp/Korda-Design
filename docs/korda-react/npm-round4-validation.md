# Round-four open bindings and closed specialization validation

Status: active Linux x64 research. This increment continues
[npm-round3-validation.md](npm-round3-validation.md); it does not replace its
executed closed Zustand, native runtime or installed-package evidence. Product
implementation remains planned. Experimental extractors, consumers, generated
packages and observations remain outside the repositories.

## 1. Evidence lanes and exact inputs

The new declaration experiment uses the official TypeScript 6.0.3 public
Program/Checker API, actual source ASTs and a separately compiled .NET consumer
of the public C07 records. TypeScript 7.0.2 is an independent CLI compilation
oracle; this experiment does not embed a TS7 Checker API. No printed type string
is parsed to reconstruct semantics. Diagnostic display strings are observations.

The source and artifact pins are maintained in
[typescript-sources.md](typescript-sources.md): TypeScript 6.0.3, source revision
`050880ce59e30b356b686bd3144efe24f875ebc8`, npm integrity
`sha512-y2TvuxSZPDyQakkFRPZHKFm+KKVqIisdg9/CZwm9ftvKXLP8NRWj38/ODjNbr43SsoXqNuAisEf1GdCxqWcdBw==`;
TypeScript 7.0.2, npm integrity
`sha512-8FYau96o3NKOhbjKi/qNvG/W5jhzxkbdm5sj9AbZ/5T5sWqn3hJgLfGx27sRKZWTvyzCP8dLRBTf5tBTSRVUNA==`.
The installed TS7 package reports gitHead
`2bd066d87f5bafd315be9f40889d0a60b9e58e0b`; this is not a claim that the previously
inspected source revision `1e4744d68260a7cb91b62b12edc3f6a2187faaf1` reproduces
that published build. The official package declarations and installed compiler
are the immediate API and execution inputs.

The host is Node 24.22.3/npm 11.19.1 and .NET SDK 11.0.100, runtime/reference pack
11.0.0, with C# 15 and warnings treated as errors. Strict, strict null/function/
bind checking, exact optional properties, unchecked indexed reads, NodeNext
module/resolution, ES2024 and noEmit are explicit. All .NET runs disable telemetry;
builds also disable shared compilation and build-server reuse.

| Increment | Completed observation | Evidence boundary |
| --- | --- | --- |
| R4-N01 open alias admission | 16 aliases, 83 canonical types, one generic signature, 27 scopes, 104 Checker type queries and zero source diagnostics | Actual public C07 wire 0.3; bounded symbolic transport and lexical ownership, not complete TypeScript assignability |
| R4-N02 adversarial identity and review | 31 expected rejections, ten actual source variants; six additional invalid records rejected and two legal reviewed sources admitted after repairs | Semantic controls are distinguished from full independent hash admission; repeated runs add no semantic coverage |
| R4-N03 closed AST specialization | 18 requests, 29 checked objects reduced to 28 value classes; separate public graph with 50 types, 18 declaration binders and one nominal recursion anchor | Actual Checker evaluation, public C07 admission and typed projection facts; not the complete public specialization service |
| R4-N04 two installed typed packages | Two local NuGet packages, 18 facade methods, four shape classes, nine literal carriers; 15 positive and 13 negative C# consumers, 16 native .NET observations and eight installed payload comparisons | Authored type-only fixture; no new generated-JavaScript, native npm or React execution claim |

The aggregate declaration candidate is 0.4.0 with 807 public types. C07 uses wire
0.3, while C03 remains 0.2 and C10 remains 0.3. The final shared Contracts SHA-256
is `4ce13a70956f425e6f1a837f7a27c11c2354d647bd594f95b1a663b956ba10c3`.
The preceding 806-type assembly and local candidate-record experiment retain
separate identities; their outcomes are not relabelled as execution against this
807-type assembly. All sixteen formal declaration units were rebuilt after the
approved addition.

## 2. R4-N01: an alias body is insufficient declaration evidence

The initial real Checker observation is `Plain = number` and
`Phantom<T, U = number> = number`. Both return the identical checked body Type
object, flags 64, with no alias symbol or alias type arguments. Inferring generic
arity by walking only that object loses both unused parameters and the default.
This is a measured representational gap, not a hypothetical schema preference.

The approved minimal `GenericAliasType` in
[public-contracts-ecosystem.md](public-contracts-ecosystem.md) retains definition,
declaration scope, ordered parameter IDs and target. A nongeneric alias has an
empty parameter list. Plain and Phantom share the number target while their
public declaration records differ. The record does not introduce a runtime object.
A 0.2 reader rejects a 0.3 envelope before kind dispatch and rejects the new kind
when the envelope is maliciously relabelled 0.2. Silent binder-erasing downgrade
is forbidden.

The exact source family is:

```typescript
export type Plain = number;
export type Phantom<T, U = number> = number;
export type Select<T> = T extends { value: infer U } ? U : never;
export type SelectConstrained<T> = T extends { value: infer U extends string } ? U : never;
export type Pair<T, U = T> = [left: T, right: U];
export type Nested<T> = T extends { value: infer U }
  ? U extends readonly [infer H, ...infer R] ? [T, H, R] : U : never;
export type Rebind<T> = T extends { value: infer T } ? T : T;
export type Remap<K extends string> = { readonly [P in K as `on${Capitalize<P>}`]?: P };
export type Values<T> = { -readonly [P in keyof T]-?: T[P] };
export type Getter<T, K extends keyof T = keyof T> = T[K];
export type Pack<T extends readonly unknown[]> = readonly [head: string, ...tail: T];
export type Tree<T> = { readonly value: T; readonly children: ReadonlyArray<Tree<T>> };
export type Callable<T> = <U extends T>(value: U) => readonly [T, U];
export type Route<K extends string> = `route:${Lowercase<K>}`;
export type Query<T> = T extends string ? [T] : T extends number ? [T, T] : never;
export type Dual<T> = T extends [infer U, infer U] ? U : never;
```

Bind references through actual Checker symbols. Install an alias and its
parameters before traversing constraints/defaults/recursive references. An infer
binder is visible in its extends representation and true branch; the false branch
retains the outer environment. A repeated `infer U` denotes one parameter.
Mapped-key constraints use the outer environment; name/value expressions use the
mapped binder. A generic signature binds its own parameters and explicit `this`.
Nominal recursion preserves a definition and argument list without endless body
expansion. Defaults may refer to earlier parameters; a direct constraint cycle is
rejected separately from a legal nominal recursive bound.

Scope identity derives from the named declaration key and labelled semantic
owner path. It excludes source offsets and generic display names. Rooted graph
partition/refinement derives structural type and signature identity from schema
edges, preserving alias nominal identity, scopes and symbolic operands. Type IDs,
complete-options hash, public-shape hash and full-content hash are independent
checks; origins do not enter semantic type identity.

Node and .NET independently encode canonical JSON with ordinal property ordering
and ASCII escapes for every UTF-16 unit at or above U+007F. This was necessary:
a real Greek/Deseret alias and emoji property initially failed the .NET owner/
scope check because the runtimes used different non-BMP escaping. After the fix,
that source passes full independent hash admission. Native literal/key values
continue to use explicit `NativeUtf16Text` code units. An escaped lone surrogate
and U+FFFD remain distinct; they do not pass through a lossy UTF-8 replacement.

## 3. R4-N02: negative controls, independent defects and repairs

The final diagnostics occupy the existing binding-graph range KJSB1101–1199.
Earlier local experiments used KJSB24xx; those historical labels remain in their
original observations only. KJSB2400–2499 belongs to persistent collections and
is not assigned to C07 by this increment.

| Final diagnostic | Tested failure or invariant |
| --- | --- |
| KJSB1160 / 1161 | Unsupported schema; unknown type kind, including the legacy falsely-labelled kind control |
| KJSB1162 | Missing/unknown type fields, invalid enum value or template segment count |
| KJSB1163 | Dangling type, symbol or signature reference, including an orphan record and explicit signature receiver |
| KJSB1170–1172 | Colliding ownership scopes, duplicate/rebound parameter or wrong owner/scope/ordinal |
| KJSB1173 | Unbound reference, default self/forward reference, infer false-branch escape or mapped-constraint capture |
| KJSB1174–1175 | Named arity, mapped constraint agreement or naked-parameter distributivity |
| KJSB1176–1178 | Direct graph/constraint cycle, body substituted for an alias binder or unowned parameter |
| KJSB1180–1184 | Structural ID, effective options, public shape, content or partition convergence |

There are 31 negative executions: 25 typed semantic record controls, four full
hash-gate corruptions and two legacy schema/kind refusals. Semantic controls
intentionally bypass hash checks so malformed ownership is tested after parsing;
they are not successful publications. Normal extraction, source variants and
package graph admission use the full independent hash gate. The controls retain
wrong nested-signature scopes, repeated binder IDs, erased Phantom arity,
incorrect named arity, inferred-variable leakage, mapped capture, direct cycles,
unknown kinds/fields and all four stale/forged identity domains.

The ten source variants are leading comment, unrelated export, declaration
reorder, actual symbol-based alpha-renaming, removal of unused arity, removal of a
default, constraint change, physical relocation, Unicode declarations and distinct
lone-surrogate/replacement literals. Semantic invariances keep the existing root
IDs; parameter display-name changes can change public shape/content. Arity,
default and constraint changes must change the appropriate declaration identity.
Physical relocation reproduces the entire graph byte-for-byte.

Independent review added six invalid records and two actual valid TS programs:

| Before repair | Repair and observed result |
| --- | --- |
| Four undefined enum integers were parsed and accepted | Disallow numeric enum fallback; all four fail KJSB1162 |
| Missing Signature.ThisType target was unvisited | Validate every signature receiver reference; fail KJSB1163 |
| An orphan ArrayType pointing to a missing type was unvisited | Validate schema references for every table entry, including unreachable records; fail KJSB1163 |
| `CallbackBox<T> = { callback: <U extends T>(value: U) => U }` failed because read/write traversal rebound the same owner | Re-visiting the identical owner is idempotent; distinct owners still cannot claim its parameter; actual source passes full admission |
| `Receiver<T> = (this: T, value: number) => T` erased receiver semantics into an ordinary parameter | Store ThisType separately and reindex ordinary parameters; actual source has one normal parameter and passes full admission |

A separate core reviewer also constructed foreign-alias-owner, duplicate-unused-
binder and foreign-default-scope negatives independently of the original suite.
A second independent run reproduced all 31 final diagnostics and ten source
variants, the six repairs and both legal sources, and admitted the closed graph
before exporting its projection facts. The final reviewed consumer obtains
`GenericAliasType` from the shared Contracts
assembly; a duplicate record in its own experimental assembly is no longer a
compiled input.

## 4. R4-N03: real closed requests and public projection admission

TypeScript AST factories create the following synthetic aliases against the same
source. The actual Program is rechecked before any graph is produced.

| Closed result name | Requested application |
| --- | --- |
| SelectNumber / SelectNever / SelectUnion | `Select<{value:number}>`, `Select<string>`, `Select<{value:string} \| {value:number}>` |
| ConstrainedRejected / ConstrainedAccepted | `SelectConstrained<{value:number}>`, `SelectConstrained<{value:'yes'}>` |
| PairDefault | `Pair<string>` |
| NestedTuple | `Nested<{value:readonly [42,'tail',true]}>` |
| ShadowTrue / ShadowFalse | `Rebind<{value:42}>`, `Rebind<string>` |
| Remapped | `Remap<'click' \| 'change'>` |
| RequiredValues | `Values<{readonly a?:number; b:string}>` |
| GetA | `Getter<{a:number;b:string},'a'>` |
| Packed | `Pack<[number,boolean]>` |
| TreeNumber | `Tree<number>` |
| RouteHome | `Route<'HOME'>` |
| Distributed | `Query<string \| number \| boolean>` |
| UnusedArguments | `Phantom<string,boolean>` |
| UnifiedInfer | `Dual<['left','right']>` |

Twenty-nine actual checked objects contain two structurally identical recursive
Tree views. Partitioning yields 28 value classes. The public closed graph retains
18 separate alias declarations, the checked values, optional read edges and one
named recursion anchor, for 50 public types. The independent .NET process
constructs the actual public records and recomputes all graph hashes before it
exports typed projection facts. Only those admitted facts feed the final C#
generator. An earlier private-snapshot-to-C# prototype remains preliminary
research; its package results are not the final public closed chain.

Mapped readonly handling required another actual repair. A synthetic Remap
property can lack an original property declaration, while a `-readonly` result
can point back to a readonly input declaration. Reading modifiers from that
original declaration gave both answers incorrectly. Query the public Checker's
expanded TypeNode and inspect its actual member modifiers. Readonly Remapped and
mutable RequiredValues now agree with both compiler oracles and C# consumers.
No printed-type reparsing or private Checker flags are used.

The finite managed model uses double/string/bool, a nonconstructible never type,
literal witness types, typed unions, fixed tuple/array carriers, optional presence
and recursive structural classes. It has no object/dynamic/any fallback. Readonly
optional construction is intentionally restricted to the proved finite literal
subset; the typed facts retain the full read type, optional write type and the
construction rule. This subset does not infer a general write domain by deleting
undefined from a readonly getter. General readonly creation, asymmetric accessors,
open generic callables and the complete ClosedProjectionRequest transport remain
separate work.

Fourteen actual TS consumers, five positive and nine negative, agree under TS6
and TS7. They include exact-optional rejection TS2375, readonly assignment TS2540,
and wrong primitive/literal/tuple/tree/template assignments TS2322. The pinned
TS7 CLI returns exit code 1 for these errors; the initial harness expectation of
2 was corrected without changing expected compiler diagnostics.

## 5. R4-N04: two independent installed packages

The final local packages are `Korda.Research.OpenBindings.Core` and
`Korda.Research.OpenBindings.Extra`, version 0.0.4. Extra references installed Core
by exact PackageReference; it does not copy carrier source or use ProjectReference.
Each package contains its compiled facade DLL, admitted closed graph, binding
manifest and buildTransitive props. The manifest names both the open input graph
and new closed graph, source relation, package/version, selected roots and shared
Contracts identity. Its source kind explicitly says `authored-type-only-fixture`.

A separate consumer restores both packages into a cache distinct from the package
build cache, builds with warnings as errors, then executes sixteen native .NET
observations. It verifies recursive carrier identity across assemblies as well as
literal, tuple, optional, mutable/readonly and union behavior. Actual SDK Roslyn
compiles fifteen positive and thirteen negative consumers against the installed
DLLs. The negatives retain CS1503, CS0200, CS0029 and CS7036 as appropriate;
failed inputs are not rewritten into a wider API.

The verifier compares all eight installed payload files byte-for-byte with the
archives, checks each NuGet lock SHA-512, resolves both buildTransitive manifest
items, verifies that no generated carrier source is compiled into the consumer,
and runs the independent C07 gate against each installed graph. A real conflicting
Core 0.0.1/Extra 0.0.4 restore fails NU1605 under warnings-as-errors. An initial
NU1107 expectation was replaced with the actual downgrade diagnostic, not a
weaker success condition.

An independent reviewer repeated installation in another empty cache, built with
zero warnings, executed the sixteen native observations and all 28 Roslyn cases,
and admitted each installed 50-type/18-alias graph through the same complete
public-C07 gate. Independent projection facts and archive hashes agree. Its
review identity is `8b780bb8b4fc9540076e8621edc09493d64199f3c8d861fc1e910e39759450c8`.

These methods are deliberately typed managed identity probes. They do not call
an npm runtime. Their sixteen observations and 28 C# compilations are not added
to R3-N10/N11's generated-JavaScript counts, do not prove a real npm package's
whole API and do not establish React behavior. New mature-library input/output,
transform and mapped-shape roots must pass a separately labelled next increment.

## 6. Reproduction and remaining work

The local research suite is `interop`: `baseline.mjs`, `extract.mjs`, the independent
`consumer`, `controls.mjs`, `specialize.mjs`, `closed-graph.mjs`,
`project-closed.mjs`, `test-projections.mjs` and the local package verifier. Rebuild
the formal Contracts assembly first. Run open extraction and admission, controls,
AST specialization, closed public graph creation and full typed admission before
projection/packing. Build Core, restore/pack Extra from Core's feed, then restore
and build the independent consumer. Compare exact diagnostics, graph identities,
archive bytes and actual installed references; a metadata inventory is not a
runtime test.

Retain the original failed probes and corrected results with distinct source,
producer, consumer and contract hashes locally. An assembly change invalidates
later evidence until affected consumers are rebuilt. A source or provider change
invalidates the graph and the packages containing it. Versioned graph negotiation
and the source relation are required even when two aliases have equal result types.

Remaining gates include complete open symbolic C07 variants, overloaded and
constructor scopes, predicates and merged declarations in this new profile,
intersections/indexers/type queries, budget/cancellation/service lifetimes, complete
assignability, native ownership/conversion and general strong generic projection.
The existing R3 evidence still owns its tested closed predicates, packages and
native runtime routes. This bounded increment must not turn those historical
results into missing work or broaden them by association.

R4-N05 below records the subsequent real Zod increment. Its native runtime and
typed data projection lanes remain distinct from R4-N01–N04 and generated-JS
interop acceptance.


## 7. R4-N05: original Zod input/output and optional-domain semantics

The next increment installs the original `zod@4.6.7`, using the existing
[fixed package integrity](typescript-sources.md),
`sha512-g8W2D2kU6a8untc053fX1uVBKzM7yqAxW/3zwk83+6RyF2+SKOuV+c0wBDhUwzV1PaGapmZH+rmcUzPf+3CGwg==`.
The registry reports MIT and gitHead `b500a2ee95134f81d74da7911d7378dd2853d042`;
that metadata does not prove a reproducible source build. No package declarations
or runtime files are patched. TS/Babel pins remain unchanged.

The inspected package basis is `v4/core/core.d.ts:input/output`,
`v4/core/schemas.d.ts` object/union/record, optional/default/prefault/nonoptional
and readonly internals, `v4/classic/schemas.d.ts` public methods,
`v4/core/util.js:partial/required`, and the corresponding constructors in
`v4/core/schemas.js`. The latter runtime file has SHA-256
`0ee56e8afbae28eeb1060a162ad7e56f0675ee6fb83f0ae56bea2e088f6cdbc0`.
The source is used as an API and behavioral reference, not ported into a library
emulation. All validation invokes the installed original runtime.

An authored application schema selects real library generics. Its profile
contains a `'profile'` tag, a trimmed string transformed to its numeric length,
a `z.coerce.number<string>().int().default(7)` count, readonly boolean array,
optional string note and required nullable string. Other roots apply
`partial().required()`, exhaustive enum-key records, a discriminated union whose
successful data changes from string input to numeric output, and a string
transform with `default(99)` versus `prefault('  hello  ')`.
This configured-schema boundary is explicit: it does not extract every open Zod
constructor or generate the library's complete parse API.

| Lane | Actual result |
| --- | --- |
| Real Checker and public transport | 14 exported input/output roots, 29 checked objects, 40 canonical public types, 14 alias scopes, zero diagnostics; 171 inputs including 95 Zod declarations |
| Independent typed projection | 26 admitted value nodes, nine structural classes, five literal carriers and two-/three-alternative unions |
| TS6/TS7 consumers | 24 source units: eleven positive and thirteen negative; exact codes agree under both pinned compilers |
| Generated C# data consumers | 28 units: fourteen positive and fourteen negative; fourteen native .NET observations |
| Original Zod runtime | 22 native Node scenarios; 95 actually loaded original Zod ESM files, each load's bytes checked against the file and hashed |
| Additional boundaries | Four projection/admission refusals, three real source controls, and a separate exactOptional source with two TS and two C# consumers |

The original 31 damaged-graph and ten source-variant artifacts also pass the new
consumer's affected regression gate. Those 41 repetitions are not new Zod type
or runtime scenarios. The public Contracts assembly remains the same 807-type
artifact; this increment adds no contract record.

### Preserve explicit undefined independently from omission

The preceding finite projector correctly refuses the real profile's optional
write domain rather than widening it. Zod's ordinary optional string admits
explicit undefined as well as absence. Its declaration-derived WriteType is a
string/undefined union; the corresponding exact-optional authored fixture from
R4-N03 had a narrower declared domain. `CanOmit` alone cannot choose between them.

The extended projector retains that entire write union and represents omission
separately. Its managed carrier can distinguish absent, present undefined and
present string. Nullable required properties remain required constructor inputs
with a distinct null alternative. The defaulted count is optional on input but
required numeric output; the name transformation changes string to number; the
required mapped shape removes optionality and undefined. No source member is
replaced by object/dynamic/any, and no undefined alternative is stripped from a
read type to guess a write rule.

A fourth actual source control changes only the note to
`z.string().exactOptional()`. The Checker still reports `CanOmit=true`, but the
declared write type becomes string. The independent public graph and projection
produce `JsOptional<string>`. A TS source that explicitly writes undefined fails
TS2375 in both compilers; the matching C# assignment fails CS0029. Original Zod
accepts omission and a string, rejects explicit undefined with `invalid_type` at
`note`, and the ordinary optional baseline accepts that same explicit value.
The two TS and two C# units are additional controls, not included in the 24/28
baseline totals.

Open relations, unsupported asymmetric optional writes and the unproved readonly
optional construction domain remain explicit KJSB1201 projection refusals after
valid C07 transport. A request to project after bypassing graph hashes is rejected
before any facts are emitted. Complete graph admission and complete C# projection
are separate gates.

### Native observations and content identity

The 22 native scenarios test transformed/coerced values; defaulted output presence;
absent versus present undefined; wrong tag and numeric domain; frozen array and
object mutation failures; default bypass of the transform versus prefault traversal
and its actual callback trace; partial/required omission and undefined; exhaustive
record keys and missing/extra-key errors; and both discriminated branches plus an
invalid tag. Runtime error paths are checked as structured values. These cases
use original Zod ESM under Node, not a handwritten replacement or a managed method
lowered to a JavaScript template.

Three real source perturbations bound the result. An invalid configured-schema
`default` call yields TS2769 and publishes no graph in its fresh request directory;
this is a consumer-source error, not an upstream package declaration defect.
Changing note from optional to required changes its public property contract and
makes the original library reject both absent and undefined inputs. Changing
`default(99)` to `default(100)` leaves the public type shape unchanged but changes
the full content identity and actual native result. A semantic type hash therefore
cannot admit a runtime provider or invalidate all behavior caches by itself.

### Independent review failures and actual repairs

The initial independent review reproduced the complete baseline and exactOptional
control, then supplied four counterexamples that passed the prior stage too far:

| Counterexample | Original failure | Corrected rule and observation |
| --- | --- | --- |
| Add both `NameLength` and `nameLength` to the real schema | Capitalization merged names and the generated C# failed CS0102 | Allocate names over the entire shape, retain each exact native key and use an injective UTF-16 suffix for collisions; the independently re-extracted source now builds |
| Add a required `event` property | An unescaped constructor parameter caused C# syntax errors | Escape parameter identifiers and qualify assignments with `this`; the real source now builds |
| Remove the array's readonly wrapper | Public ArrayType passed, but generation referenced missing JsArray<T>, causing CS0246 | Generate the mutable carrier as well as the readonly carrier; the actual changed schema now builds |
| Change an admitted fact from string to number while retaining its graph hash and success flag | The forged facts generated and compiled an incorrect C# surface | Pin the independent consumer revision, rerun full admission/projection and compare output bytes before generating any C#; the forged facts now fail KJSB1183 |

A second independent review then found three additional real exported aliases:
`event` caused C# syntax errors, a new object named `JsNull` collided with its
carrier, and `DataWitnesses` collided with both the generated container and its
method. All three had passed extraction/admission/generation before actual C#
builds failed. The same allocator now handles the entire type namespace and
facade-method scope as well as object members and constructor parameters. It
reserves helper names, escapes keyword tokens and uses an injective UTF-16 name
when allocation collides. Ordinary unique names stay unchanged. The report keeps
exact external aliases and their managed type/method mapping; native property
keys retain their member/parameter mapping. Independent re-admission of the same
three graphs, regeneration and actual builds now succeed. These are general
emitter mechanisms, not switches for particular Zod names. Native array ownership,
indexed presence and conversion remain their product owners' broader obligations.

The same private-facts trust issue affected the earlier R4-N04 bridge. Its guard
now reruns the original pinned consumer and rejects altered facts. The original
producer and consumer binaries remain unchanged. The author rechecked the eight
existing package payload identities against the 0.0.4 archives. Independent bridge
review separately compares three regenerated C# sources with the published source
snapshot and six graph/manifest/props payloads with the archives; it does not
rebuild or reverify the two binary DLLs. The original complete installed-package
review remains the binary/behavior evidence. No package was repacked under an
existing version. An altered fact file fails KJSB1183 while all existing generated
files remain unchanged.

Independent review reran all three legal source counterexamples through extraction,
full admission, generation and actual C# builds, and observed pre-generation
refusal for the forged snapshot. Seven additional managed value observations keep
both case-distinct fields independent, exercise the keyword member, and write a
mutable array index; three corresponding original-Zod source variants also pass.
The affected 28 C# baseline compilations and fourteen managed data observations
pass after both naming fixes. Original failed source/build outputs and the
corrected results remain distinct local evidence.

The final source/consumer identities are:

| Artifact | SHA-256 |
| --- | --- |
| Configured Zod schema source | `1a866e70288f1342fa1831f6be60d049df2db73e4a5a7d55ae6599c05827fadd` |
| Real Checker producer | `f9085be9395b89014d06a7f8f9d737c8fa195d7f2944065089b3542f2047529b` |
| Independent typed consumer DLL | `b4d43544553b8d0a7b46e5f7b4d64c7478ada330cf2b48c49dc80c4c4c01061f` |
| Final guarded projector | `82b8e2896729fc4c1573abc09fef726f754e62bd63c702d94e369ef49634ffdf` |
| Public graph file | `3f9cfb3418901bf5fe3a59efce4470d0052d2c1999d4278246d609302533fafa` |
| Independently admitted fact file | `2d4d0926d67d65de6ca30df4cd1d38572bd8b3cbb0d0885d7e7955599944f91a` |

The graph's canonical Content identity is
`ffea5928a6aeec50c1c569e8881dc3f0792d789d7f080996b763d1320687d3fd`;
this is distinct from its file-byte hash. Independent baseline review identity is
`71209e57d8d24f5872155a0069a18e306a1885add09c2cd6caf05f72604f380c`.
The first four repair review is
`e949be421a2908874262148a4da42863ac36ddffc7504edb956e6acd7074b347`
and retains its then-current projector identity. The subsequent same-graph root
name review of the final projector is
`4d826acf083c5bbd7829be20e0bcefeb5a45161da265166f006afddf01b4cea8`.
The separate R4-N04 bridge review is
`93332d8d1f790c4f5f3bc72f968aa21505dd4272c02d45d2c5d368ae13a125dc`.
The original 807-type Contracts identity is unchanged.

### Scope and reproduction

The suite is `interop/zod`: its actual Program emits the schema module; the public
graph is admitted by a separate Contracts-referencing consumer; the projector
reexecutes that fixed consumer before code generation; the real SDK compiles the
generated data assembly and positive/negative consumers. `native.mjs` observes
actual ESM load bytes and invokes original Zod. `controls.mjs` exercises stage
boundaries and source changes; `exact-optional.mjs` independently rebuilds the
exact-optional variant. Review outputs use independent directories.

This is a real mature-package declaration/runtime increment with an authored
schema adapter. The generated C# assembly represents the admitted data contracts
and its managed observations. It does not yet call Zod through C06/C03, execute
C#-generated JavaScript, establish native-array ownership, or accept full open
Zod/TypeScript assignability. Those obligations remain visible. The separately
completed R3 generated Zustand path is not rerun or enlarged by association.
