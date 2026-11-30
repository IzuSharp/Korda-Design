# Round-four public bindings and native lifecycle validation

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
| R4-N05 real Zod schema domains | 14 roots/40 public types, 24 TS and 28 C# consumers, 14 managed observations, 22 original-library Node scenarios; independent projection/name controls | Real original package, authored schema adapter; generated C# data carriers do not invoke Zod |
| R4-N06 resumable React lifecycle | 28 native scenario instances and four retained repeated-abort failures; independent minimal reproduction and an isolated official canary comparison | Node renderer only, including its Web-stream API; baseline remains 19.3.1, no new C03/generated-C#/browser claim |
| R4-N07 replay above a pending slot | Original canary: eight failures and eight positive controls; a local PR candidate repairs four development cases with independent algorithm/execution review | Open upstream proposal adapted to one copied development file; production failures retained, original packages unchanged, no official-release or generated/browser claim |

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


## 8. R4-N06: resumable prerender, transport lifetime and a pinned-provider defect

This increment follows the explicit pre-shell, backpressure and resumable-render
boundary left by R3-N08. It does not repeat that increment's generated C# Hook,
ordinary stream or hydration acceptance. The host is Node 24.22.3. The original
`react` and `react-dom` packages remain 19.3.1, with scheduler 0.28.0 and MIT
licenses. The baseline npm integrities are:

| Package | Integrity |
| --- | --- |
| react 19.3.1 | `sha512-QNhWdt7nrgVWWQG58QuGsAR3jv3Hbe4mb4vz7w2csnHavciZJgda1CPNaldF6eVxv90ud3jUXpKlHL69gO38yw==` |
| react-dom 19.3.1 | `sha512-Y0bARz53lhEC1NMCASs0/j+faB/zqt3R8hpvg1e8+61ZVJ4UL0UdC4cBbXfZMcIuhrfgeILTLe+ZeBCavQPtKQ==` |
| scheduler 0.28.0 | `sha512-juorfCmIkIw8tT+p5BXSm6PJjQF/ycEYmKyzURCIt/RaZIhL+PulbQ9Yu2z1HdOJDdqDTlxA1+xKBmHXJsczAw==` |

The registry's react-dom gitHead is the existing inspected source revision
`61aa00df822d0eb76d0362eb8b6fdd3527693efe`. Actual `react-dom/static` and
`react-dom/server` resolution selects `static.node.js` and `server.node.js`.
Both the Node-stream and Web-stream APIs in this probe call the Node renderer;
these are two API surfaces in one host, not browser or edge executions. Load
hooks compare the original module bytes with the files and retain their hashes.
The development/production server renderer file hashes are respectively
`6d62f012eae9a5f4f8e462914be8b5a98e422e38d947006662cfeb097e41e669`
and `42f1bcb129059d13f44e3ccc65517994c151d493b89ec154eba7fb6f7953a563`.

### One checkpoint: observed success and resource boundaries

A complete html/head/body tree contains two separately keyed Suspense boundaries,
application-owned promises, stable useId outputs, two shared resource preloads
and one bootstrap module. The first pass waits for both actual render entries,
then aborts outside rendering. It saves the native opaque postponed object as
JSON without translating its fields. A separate process verifies the checkpoint's
provider/source/hash manifest, reconstructs the same tree and supplies new
application data. The checkpoint preserves rendering work; it does not serialize
application promises, managed Tasks or arbitrary service state.

Seven scenario families run under development/production and Node/Web APIs,
producing 28 successful native instances. They use 44 successful render API calls,
including four complete-render comparison baselines. Four additional attempts to
abort the static continuation again fail as described below and remain failures.

| Scenario | Actual observation |
| --- | --- |
| Checkpoint to server stream | A new process resumes the original boundary IDs and emits each completed leaf once; shell, useId values, both shared preload kinds and bootstrap script agree with the complete-render control without duplicate publication |
| Checkpoint to completed static output | A new process completes `resumeAndPrerenderToNodeStream` or `resumeAndPrerender`, returns no remaining postponed state and produces the same completion bytes as the selected streaming route |
| Signal aborted before the initial call | No root component executes; the API resolves an empty prelude with a resumable root checkpoint |
| Pending root aborted before a shell | The API resolves an empty prelude/checkpoint while application data remains pending; explicit application settlement permits subsequent completion |
| Actual root render error | The API Promise rejects with the original controlled error object and removes its signal listener |
| Changed ancestor key during replay | The renderer reports the unmatched replay path and emits client-recovery instructions instead of falsely claiming that the deferred B leaf completed |
| Destination cancellation | Node destination destruction and Web reader cancellation terminate their transports, while pending application work requires its own explicit cleanup |

The slow Node destination holds its first write callback with highWaterMark 64.
React's all-ready callback occurs before sink finish. Three native write calls
return false, and the observed buffer reaches 263,299 bytes before release;
`end()` has already been requested, so writableNeedDrain is false at that later
observation. Releasing the callback finishes all three writes with intact payload
bytes. This establishes a specific completion/backpressure interaction, not a
hard memory bound. A highWaterMark alone cannot implement a resource budget.

The Web route reads the same completion through 4,096-byte BYOB buffers in 66
chunks. Its allReady Promise has resolved while the renderer's abort listener is
still present; consumption to completion changes that listener count from one to
zero. allReady is therefore insufficient as the sole transport-disposal signal.
Web cancellation preserves the supplied reason at onError and closes the reader.
Node destination destruction rejects the destination with its supplied error,
while React reports its own destination-error category. Explicit renderer abort,
reader cancellation, destination failure and application cancellation need
separate ownership and conversion rules. No retained application promise is
silently counted as cancelled by React.

### Second checkpoint: the 19.3.1 failure and independent reduction

The [official continuation API](https://react.dev/reference/react-dom/static/resumeAndPrerenderToNodeStream)
describes repeated abort/continuation with an opaque serializable postponed state.
On the actual 19.3.1 package, resuming an already emitted Suspense boundary while
its data is still pending, then aborting outside rendering, instead rejects with:

> It should not be possible to postpone at the root. This is a bug in React.

The main two-boundary fixture reaches this result in all four configurations:
A is ready, B is pending, and a second static checkpoint is never produced.
The report explicitly keeps `allRequestedCapabilitiesPassed=false`. Successful
direct server resume and successful completed static resume do not accept this
second-abort capability.

Independent review reduces the failure to a complete html/head/body tree with a
single Suspense boundary and one pending promise. The same component definitions
are used with an original in-memory checkpoint, a same-process JSON round trip,
and a new-process JSON round trip, under both environments and both API surfaces.
All twelve repeated-abort requests reject. Twelve initial checkpoints and four
ready-data completion controls succeed. The 20 review processes make 28 API
calls. Immediate rejection handlers establish that this is a catchable API
Promise rejection: abort() returns normally, with zero uncaught-exception and
unhandled-rejection events. All twelve rejected renders remove their signal
listener; their application promises still require explicit settlement.

The pinned [ReactFizzServer source](https://github.com/react/react/blob/61aa00df822d0eb76d0362eb8b6fdd3527693efe/packages/react-server/src/ReactFizzServer.js)
explains the failing path. `replaySuspenseBoundary` creates the resumed boundary
without initializing its postponement tracking. A subsequent
`finishAbortedTask` calls `trackPostpone`, whose `trackPostponedBoundary` requires
that tracking and throws the observed invariant error. The original source file's
Git blob is `1f249556b94a9c94a41921cd973405a4f1109cdf`, SHA-256
`3faa2b7e3eeae7044e84f58884ebae2c372ce45b9186c170c377f90366616cbb`.
The installed development renderer retains the same path. No React implementation
was patched or substituted in the baseline experiments.

### An actual official fix comparison, without changing the baseline

This defect was already recognized upstream. [PR 37876](https://github.com/react/react/pull/37876)
merged on 2026-10-19 as `e92156b119d847b8dfa0fd1c5bb77ef5563962ec`.
Its source initializes tracking in `replaySuspenseBoundary`, keeps an already
assigned boundary ID in `trackPostponedBoundary`, and routes partially completed
postponed boundaries through the partial-output queue in `finishedTask`.
The preceding [PR 37853](https://github.com/react/react/pull/37853) had retained a
failing full-flow regression. These source records explain the observed defect;
a merged source change alone does not establish a fixed npm provider.

The registry supplies a matching original react/react-dom pair,
`19.3.0-canary-edae846a-20261125`, gitHead
`edae846a9a17442c00429f2b15375afbfa0376c9`. GitHub's comparison with the fix commit
reports ahead 79, behind zero and that fix as merge base. The selected package
therefore contains the known source fix; the comparison does not isolate the
behavior of a single commit from the other subsequent changes. This exact pair
is installed in a separate minimal directory. Its react integrity is
`sha512-qxH+JM2Z2Mc7jv6sREa99t5USaim8w8PtvdB3QnlyFeMMe4E5EMdtfPwB0ScqrrjupocKPkRAkylu6FJIWrUeA==`;
react-dom integrity is
`sha512-tX504L0NOz3EWYTxJI4pOSev/tUqnpvDf/Atzs7K0Zj6ycPfozi3R8mAZLMJowJTcJFCobRMam2OLVPCpaZnig==`.

One unchanged, provider-neutral full-document input is run against both pairs.
All four 19.3.1 configurations reject the second static pass. All four isolated
canary configurations complete initial abort, a second checkpoint with A complete
and B still postponed, then the final streaming B completion. The original two
boundary IDs survive; the combined output has one shell, one A and one B and no
client-recovery instruction. Both abort phases keep their original reason
identity, remove signal listeners and leave application cleanup explicit.
Independent review repeats all eight provider/configuration runs and those value,
identity and byte checks. This is an experimental native-provider comparison;
the shared 19.3.1 pin and lock remain unchanged, and no canary becomes the product
baseline by association.

The provider-neutral first checkpoint has SHA-256
`4d14b0403f6b11bad3c172b78710f08a4561359c2bdd42277cc7969465accd61`.
Its bytes are equal across these selected provider/configuration runs. The
canary's second checkpoint is
`7cf2a2a9af4ceb5a39343ae92bc80f8d2f006dcf184114dce5f0705f2d709af6`.
This finite equality does not establish cross-version checkpoint compatibility.
The related [PR 37974](https://github.com/react/react/pull/37974), concerning abort
while replaying above an inner slot, remains open and unmerged at the 2026-11-30
inspection. That branch is outside this experiment's successful capability claim.

### Reproduction, identity and remaining acceptance

The local native suite is `interop/react-prerender`. `worker.mjs` and `run.mjs`
produce the baseline matrix; `compare-provider.mjs` is the unchanged source used
by `run-provider-comparison.mjs` for both original package pairs. Independent
review additionally uses its own single-boundary source. Output directories,
opaque checkpoints, complete loaded-module hashes, original failures and upstream
source/PR records remain local. The key frozen SHA-256 identities are:

| Artifact | SHA-256 |
| --- | --- |
| Main native worker | `ddf8f3c1678b151c5fc3e4426c44fa7e50982da51dc0fa2b4107eaabb781b9d1` |
| Main matrix report | `b7eda93d66c6726c7d0ebe0b0700a9d7855bb6d336eb4726b0f656160d01f3d0` |
| Independent complete matrix | `259648f6530fafbfeca3be4315f5e935b02bcbea1abeb09a4f7cddb72a483f50` |
| Independent minimal single-boundary source | `757097b4143b4be73d0f775ebbcf4d54b59383eccdaa10f321263cb5adff3966` |
| Independent twelve-failure reduction | `5b2075c554e305a3d3d48ec82e580ef4796ed10dd2b7c049f48d031cfb83002e` |
| Unchanged two-provider input | `9dd87dfe20ece30708a5d3ef9933c7c0dabd3c3a00d479b58c06fbe19fae368c` |
| Two-provider comparison | `44fdcc030a97e70d01d5f2542a49c122b2a877eb106d7a15ab10acb9781a3635` |
| Independent two-provider comparison | `6ecdff2d092bb1c5d1675e1db3dd5dcd78f7e2717b4e85316231ec56e4bb64a3` |
| Isolated canary package lock | `0df62eb299f3c1cb421e63ebfb571931ca8093288126148f98c41b82b816d6e6` |

This suite directly invokes original React APIs. It does not enter the shared
C03 producer, execute generated C# async/Promise/stream code, run browser hydration
or validate DOM application of the completion scripts. It adds no generated-C#
scenario to R3-N08. The binding product still needs typed static-result/postponed
handles, exact provider/version admission, application/renderer/transport lifetime
ownership and the corresponding real generated path. Baseline repeated abort,
arbitrary replay-above-slot behavior, resource budgets, full application
cancellation and browser lifecycle acceptance remain explicit gates.


## 9. R4-N07: abort while replaying above a pending slot

The isolated official canary from R4-N06 is tested without modification against
the further scenario described by [open PR 37974](https://github.com/react/react/pull/37974).
The experiment adapts that PR's synchronous/asynchronous test questions into a
complete html/head/body tree. It invokes the installed original renderer, not the
proposed patch or a reproduction of React's implementation.

A Suspense boundary contains Wrapper, which returns a section containing Wait.
During the initial pass Wrapper renders normally and Wait suspends. An external
abort creates an opaque checkpoint and an initial prelude containing both the
fallback and a hidden partial section with an inner placeholder. The continuation
then changes only the application data condition: Wrapper itself suspends before
React can reach the original Wait slot. One variant aborts synchronously from
Wrapper, following the upstream proposed regression; the other aborts externally
after the actual Wrapper entry is observed. No timing-only sleep determines when
the request is interrupted.

Development/production and Node/Web APIs inside Node produce eight above-slot
cases. Every continuation Promise resolves, but `postponed` is null, no Hello
completion is emitted and a `$RX` invocation targets the original boundary.
This is client-recovery output, not a retained server continuation and not the
19.3.1 invariant Promise rejection from N06. The abort reason remains the supplied
object, signal listeners are removed, and application data still requires its own
settlement. No browser has executed the recovery scripts in this experiment.

Two controls per configuration preserve the exact same initial checkpoint.
With the data ready, all four continuations emit the Hello completion without
client recovery. If Wrapper remains available and interruption happens only after
reaching the original inner slot, all four requests retain another checkpoint and
later emit Hello. Both original template IDs have corresponding completion
references. This isolates the failing point to interrupted traversal before the
slot, rather than an invalid original checkpoint or general inability to complete.
The total is sixteen processes, eight failed capabilities and eight successful
controls; their 36 API invocations are execution bookkeeping, not 36 capabilities.

The output oracle respects React's partial-output protocol. The initial hidden
section can precede a later separate Hello segment and its insertion instruction;
requiring one contiguous `<section>Hello</section>` in the final chunk was an
incorrect initial harness expectation. The preserved correction verifies the
actual placeholder references, emitted value and absence/presence of recovery
instructions. It does not emulate a browser or claim that concatenating chunk text
executes the insertion protocol.

At the inspected PR head `9bd17764efdee0473de4efbc6b3a6cff64ceeef8`, the proposed
change records remaining content nodes/slots in the boundary tracking object and
handles both synchronous replay interruption and a replay task without a new
Segment. The installed canary has the earlier tracking/ID repair but not those
proposed fields/branches. The PR was still open and unmerged at inspection. This
original-provider lane executes no proposed patch or source build and retains
every failure. A separately identified local adaptation follows below.

The frozen input SHA-256 is
`f8b8e68e85c130d0ea105064428af3d811e27171d8e7b40870e68d1e95a592af`,
its driver is
`2d6c64d88d58581f9226e4932944f3e146bcd087124817b5d5525e3d04e48a5c`,
and the initial complete observation report is
`15db9e9f92163708ce141adff2a3d8cc1919e31883ebae771d6da163903337f6`.
Independent review reruns all sixteen cases and parses their HTML/placeholder
relationships without executing scripts. Its report is
`3c4c2a48e40807c44e6966dd52b2656fd5bdeb7f091a8914d8c3f7d5bd3074fc`.
A further independent fixture holds the exact same initial checkpoint and waits
until Wrapper has suspended while the inner Leaf has not been called. External
abort gives null postponed state/client recovery in all four configurations;
merely fulfilling Wrapper's data gives one Hello text value without recovery in
all four. Those eight runs/sixteen API calls isolate interruption from suspension
itself; they are additional controls, not additional supported capabilities.
Their report identity is
`94d63496348160193c7be073bff41b30e71354ddad945a8cff91115b56ef9057`.

The canary lock and loaded development/production renderer bytes remain unchanged
throughout. As in N06, these are original native Node observations; shared C03,
generated C#, browser completion and hydration receive no new acceptance claim.

### Local adaptation of the upstream PR candidate

A separate directory copies the original canary's react, react-dom and scheduler
packages, then applies the proposed algorithm to the development Node renderer.
This artifact is labelled `local-adaptation-of-upstream-pr-candidate`. It is not
an official npm release, a merged upstream change, a rebuilt React distribution
or a product provider. The original 19.3.1 installation, isolated official canary
and their lockfiles remain unchanged. The copied acquisition lock records the
original packages; its npm integrity must not be attributed to the patched file.

The adapter checks the original file hash, requires exactly one match for each
of three hunks, records the before/after text and variable mapping, and syntax
checks the resulting JavaScript. A complete comparison over the three copied
package directories finds exactly one changed file:
`react-dom/cjs/react-dom-server.node.development.js`. Both API surfaces still call
that existing Node renderer. No replacement renderer or result simulator is used.

| Upstream algorithm at the inspected PR head | Adaptation in the installed development renderer |
| --- | --- |
| Preserve remaining replay content in the resumed boundary | Add contentNodes/contentSlots to the existing tracked object; source request/keyPath/childNodes/childSlots map to bundle replay/request/keyPath/type respectively |
| Preserve slots when synchronous replay aborts before reaching them | In the existing replay catch, require an aborted request, tracked postponements and remaining content; record the original content arrays/slots in the postponed boundary instead of publishing client recovery; keep the existing recovery branch for other cases |
| Preserve slots when an aborted replay task has no new Segment | Before the existing non-null-Segment path, handle a null Segment with tracked remaining content, record those slots, finish fallback tasks and the replay task; the following existing branch is byte-preserved |

The unmodified development renderer SHA-256 is
`cd90d7d64b8455a1cbc84b6f56690ccf2b28c63e161f44049da7f3e95d25cf43`;
the candidate is
`3db6e4a31c56d3f90a6b46573acad0db484dcb6018fb3857a559889e7b20ccce`.
The production renderer remains
`a5532ea2357e9f461404812f53dfe337a5c94ed3e19bd4ae7320196f99eba8db`
and serves as an unchanged negative control. The adapter carries the inspected
PR head `9bd17764efdee0473de4efbc6b3a6cff64ceeef8` and exact source mapping; it does
not claim to reproduce an upstream production build.

One provider-neutral observer runs the same tree and first/second interruption
conditions against both directories. The Wrapper/Wait/App source is byte-identical
to the earlier failing input. The observer follows a retained second checkpoint
through a third pass instead of assuming that the previously observed failure
must recur.

| Provider and environment | Above-slot result, two interruption modes × two APIs |
| --- | --- |
| Original official canary, development | Four null-postponed/client-recovery failures remain |
| Original official canary, production | Four null-postponed/client-recovery failures remain |
| Local PR candidate, development | Four second checkpoints retained, then Hello completes with both original placeholder references and no client recovery |
| Local PR candidate, production | Four original failures remain; this renderer was not patched |

Each provider also passes the eight ready/inner-slot positive controls. The
32 processes make 76 API calls, including the extra completion pass on each
successfully retained candidate checkpoint. Initial checkpoint/prelude bytes are
equal between providers; control outputs and all production results also remain
equal. Development above-slot completion is the changed observation. These counts
do not turn a finite local development repair into general replay acceptance.

The affected N06 scope is rerun against both directories with its original tree
body unchanged. Each provider passes the previous 28 lifecycle instances and
44 API calls, including four complete-render baselines; the combined execution
uses 56 worker processes. Per-configuration HTML, boundary/useId and resource
observations, pre-shell/error outcomes, backpressure and cancellation observations
agree. This is regression evidence for the three local hunks, not new scenario
coverage or evidence for the untouched production failure.

Independent review rebuilds the candidate in another directory and obtains the
same development file bytes. Scanning all 85 files in the three packages confirms
the single changed file; all three exact-match replacements replay identically.
The reviewer separately retrieves the upstream file at the fixed PR head, Git
blob `dfe69dcde540fc35c1fd2adf2727a7431a0282c2`, and checks each mapping against the
actual replay nodes/slots and task assignments, including equivalence of the
preserved non-null-Segment return path.

Its own development fixture runs four processes/ten API calls on Node and Web
APIs. The initial checkpoint matches its earlier official-canary control. Wrapper
is already suspended and the inner Leaf has not been called when the experiment
chooses abort or data fulfillment. Both abort cases now retain a second checkpoint
and complete Hello on a third pass; both data-wake controls complete directly.
The original `$RS(P:1)` and `$RC(B:0,S:0)` references are present, with one emitted
Hello and no client recovery. No DOM insertion script is executed. At final static
Promise fulfillment the signal listener count is still one; consuming the prelude
changes it to zero. An initial review assertion expecting zero before consumption
was corrected and retained, reinforcing the transport-lifetime boundary from N06.

| Local candidate artifact | SHA-256 |
| --- | --- |
| Exact-match adapter | `e6bf985b525be71bba24f2be9ecdff4bbe056d7d1be8d3b1c1d79167d54cad09` |
| Candidate manifest with three source mappings | `f1bc975b91b4e5c3b5a67c2d786cdd725b873778c33e3f440c53f745207470b5` |
| Common two-provider observer | `655e6b21439c01cb7d58903ed48c576852f976d0fc06e23525bb73cbffdefb8a` |
| Unchanged above-slot tree body | `ccad806dfe9fd4ed0f926d98bdf42db44c7d7b2e07cd5270cd2206382837c070` |
| 32-process comparison | `41facb78218aafdf4cd2f4f92ed544cf46def93b02289753abfc38325cde443e` |
| Provider-selecting regression worker | `4ac8aae39825780321cd804b2a6dfec0d25466f49ea2148871c16d7be844aca8` |
| Unchanged N06 tree body | `2ce4591f8b57c7ef177820b6af1a856770a2e0b888c0ff40c1720e1cab063a70` |
| Affected-scope comparison | `e1e140cf5eebc6ff0d81721e8a0cb899289ead000a8eb85c35c5728b656cef5c` |
| Independent mapping, reconstruction and execution review | `95476dd498e24869eb4b966c7a18602ca52eee19aa8e848a947d40da4e0125ad` |
| Independent abort/wake/third-pass execution | `eb02aec7c50fc73662ae3bc748fa81a7795d7b2159264f4c6080a8d738df4b4c` |

The adapter, candidate packages, complete before/after mapping and observations
remain local. The baseline and official-canary capability reports remain false
for the failed operations. The candidate has no production, browser, hydration,
generated-C# or shared-C03 acceptance. A future official provider must be admitted
and tested under its own exact identity even if its upstream source incorporates
this proposal.

### Product capability boundary

The product policy must gate the specific requested server-resume capability by
its admitted provider/version. The 19.3.1 provider fails the repeated-boundary
case; the isolated canary passes that finite case but fails replay-above-slot
continuation. A fulfilled Promise and null postponed state are insufficient
criteria for successful server completion when errors/client recovery occurred.
If an application permits client recovery, retain that distinct outcome. A request
requiring continued server rendering must reject the unproved capability rather
than silently reporting recovery output as its successful completion.


## 10. R4-N08: original Zustand selector overloads and bounded generic projection

The real Zustand 5.1.0 `subscribeWithSelector` middleware preserves both subscribe
call signatures and the selected-value binder through an actual TS6 Checker,
public C07 wire 0.3, independent typed .NET admission, and a generated C# surface.
This closes one concrete endpoint inside R3-N10's remaining nonempty-mutator
boundary. The original package, C07 model, generated declarations, managed carrier
execution and original-library JavaScript are distinct evidence lanes. The new
facades have no foreign-call implementation: generated C# invokes npm zero times,
C03 requests are zero, and generated JavaScript execution is zero. R3's executed
closed factory/package routes retain their own earlier identities and scope.

### Exact provider, request and evidence lanes

The isolated installation pins the original registry tarball
[`zustand-5.1.0.tgz`](https://registry.npmjs.org/zustand/-/zustand-5.1.0.tgz), SHA-256
`f3ce315f91392a416e3d4f4cc2da2db00934ed6140fbc688fadd2b5030c79c4b`, integrity
`sha512-ciJZlP48M1PTQbVQq81CGVFxHTLpZNrFjKqwjtCU34AWuXTZT/jrF3p9+fI84Cf1eSCMLapxqBy/SNTfwOBuqA==`.
All 52 regular package files, 111,698 bytes, match the tarball byte for byte,
with no extra installed package file. The independent read-only source audit
checks that join and actual SHA-512 integrity. Its target/Checker/C07/C03/native
execution counts are zero; subsequent execution reviews are identified below.
No shared TS/Babel/React/Zod dependency is reinstalled or changed by this increment.

The source input is the following declaration request. The native observer uses
its own fresh stores with the same initial shape; it does not execute this
TypeScript declaration fixture as a generated C# program.

```typescript
import { createStore, type StoreApi } from 'zustand/vanilla';
import { subscribeWithSelector } from 'zustand/middleware';
export type DemoState = { count: number; label: string };
export const initializer = subscribeWithSelector<DemoState, [], []>(
  () => ({ count: 1, label: 'one' }));
export const store = createStore(initializer);
export type Subscribe = typeof store.subscribe;
export type AppliedMutators = NonNullable<typeof initializer.$$storeMutators>;
export type PlainSubscribe = StoreApi<DemoState>['subscribe'];
```

TS6 6.0.3 uses its public Program/Checker, the strict NodeNext/ES2024 configuration
in §1, exact optional properties, unchecked indexed reads, no emit, and
`skipLibCheck=false`. TS7 7.0.2 is a separate actual CLI oracle. The request
contains 84 Program inputs: the fixture, 75 standard-library declarations, and
eight original Zustand declarations. The real Checker reports one applied
mutator tuple entry, `['zustand/subscribeWithSelector', never]`. Only `DemoState`,
`Subscribe`, and `PlainSubscribe` become exported public C07 roots. This is not
transport of the whole StateCreator definition, arbitrary Mps/Mcs algebra,
conditional-type implementation, or module augmentation graph.

| Lane | Actual final result | Limit on the conclusion |
| --- | --- | --- |
| Checker/public C07 | 25 canonical types, 12 signatures, 15 scopes, three aliases, 84 actual input byte joins | One nonempty middleware endpoint; three requested roots |
| Separate .NET admission | Public records from the unchanged 807-type Contracts assembly; independent reference/scope/type/options/public-shape/content checks | The consumer does not rerun TypeScript or independently infer its declaration semantics |
| Generated declarations | Two data classes, two interfaces and three Invoke methods; actual new DLL build | Original two Subscribe overloads plus one PlainSubscribe overload; no foreign implementation |
| TS source consumers | 15 positives and ten exact-diagnostic negatives in each of TS6 and TS7 | 25 source definitions, not 50 different capabilities |
| C# source consumers | 13 positives and 14 exact-diagnostic negatives against the actual generated DLL | Emission/typing only; these facade call bodies are not invoked |
| Managed probe | 13 open metadata, three closed metadata and eight local carrier checks | 24 checks; local delegate execution is not npm or C03 execution |
| Original package | Twelve author scenarios, 40 assertions, two actually loaded original ESM files | Counts include six package/load identity assertions; no browser or generated-C# route |
| Negative transport/projection controls | Eight semantic, four complete-hash, one reexecuted-facts control; separate authored overload control | Expected refusals and authored types are not additional original-package runtime scenarios |

The actual ESM runtime entries are `zustand/vanilla` and the
`zustand/middleware` bundle. The latter contains the selector middleware; a
child `.d.mts` re-export does not establish a same-named runtime child module.
Node load hooks record the two returned source byte sequences and compare them
with installed files before and after execution. Unsubscribe remains `() => void`
in the public declarations and `Action` in C#; the implementation's incidental
`Set.delete` boolean is not projected into that public result.

### Signature ownership, optional domains and call-shape limits

Each overload receives an owner path before signature scope derivation. A
singleton callable retains its prior path; the two Subscribe calls use distinct
ordered overload owners. The actual generic signature's U is reused at selector
return, both selected-listener parameters and both equality-function parameters.
Same spelling and ordinal do not identify a binder: upstream `Write<T,U>`, the
fourth StateCreator parameter and `WithSelectorSubscribe`'s infer T have different
owners. No printed type string is parsed into the graph. Unsupported checked
kinds are refused rather than widened to object/any.

The projector first reruns the pinned independent .NET consumer into a new
facts file and compares the supplied snapshot byte for byte. It constructs the
full output in memory before publication, carries source type/signature IDs and
external names, and allocates managed names over complete member/type scopes.
`DemoState` has double Count and string Label. `SubscribeOptions<U>` carries
optional `Func<U,U,bool>` EqualityFn and optional bool FireImmediately. The
ordinary Invoke accepts `Action<DemoState,DemoState>`; the generic Invoke accepts
`Func<DemoState,U>`, `Action<U,U>` and optional `JsOptional<SubscribeOptions<U>>`.
Both return `Action`. Reflection verifies the exact same method-owned generic
parameter, not a matching display name, through all these positions.

| Source domain | Admitted C07 meaning | Bounded C# representation and observation |
| --- | --- | --- |
| Optional options argument | CanOmit plus Options<U>/Undefined union | Default `JsOptional<SubscribeOptions<U>>`; omitted and explicit undefined TS arguments both correspond to absent carrier; C# omission and explicit default compile |
| Optional property read | Bool/Undefined or equality-function/Undefined union | `JsOptional<bool>` or `JsOptional<Func<U,U,bool>>`; IsPresent distinguishes absence and reading Value while absent throws locally |
| Exact-optional property write | Separately declared bool or equality-function domain; CanOmit remains true | Some accepts the declared type; explicit JsUndefined carrier is CS0029, and an undefined property initializer is TS2379 |
| Present false | A present boolean value, distinct from omission | Some(false) retains IsPresent=true and Value=false in actual managed execution |
| Carrier reset to default | Local data construction/absence policy | Does not establish an external property write, deletion, or JavaScript property omission |

This JsOptional carrier has absent/Some(T) states and no present-Undefined state
for those exact property domains. It collapses omitted and explicit-undefined
optional arguments. No serializer or foreign-call bridge has executed argument
elision, object-property omission or deletion. The earlier native-facing
CounterPatch SetCount repair remains valid; the local data carrier here does not
replace an independently specified foreign setter/conversion policy.

TypeScript and C# accept different callback source shapes. TS accepts a single
parameter callback returning `state.count` for the two-parameter void listener,
and also accepts a two-parameter callback returning the sum of the two counts.
The matching C# expressions produce CS1593 and CS0201 respectively; a proper
two-parameter block/statement listener compiles. These measured differences
prevent an inference of complete TS-to-C# assignability or callback-shape parity.

### Twelve reconstructible original-package scenarios


Every row uses a fresh store initialized to `{count:1,label:'one'}`. Each
subscription is disposed by its own returned callback when it was successfully
created. Errors use a fresh sentinel object and compare caught identity, not its
message. The 40 assertions include six package/load-identity checks; they are
not 40 independent capabilities.

| Case | Exact action and expected observation |
| --- | --- |
| Two overloads and two closed U values | Register count selector, label selector, then whole-state listener. Set label to `two`, then count to 2: label `(two,one)`, whole `(1,two;1,one)`, number `(2,1)`, whole `(2,two;1,two)`. Dispose all; setting both to 3/three adds no events. |
| One-argument value-returning callback | Call `subscribe(state => { record(state); return state.count; })`. No initial call; label two then count 2 produces whole states `(1,two)`, `(2,two)`. Return value is ignored; it is the plain overload. |
| Immediate identity and off | Select the state object with `fireImmediately:true`. Immediate pair is the exact same reference with count 1. Call off twice, set count 2: still one callback. |
| Immediate setState reentry | Immediate count callback records `(1,1)` and sets count 2 once. New listener is not registered yet. After subscribe returns, set count 3: second event is `(3,1)`, not `(3,2)`. |
| Immediate setState then throw | First install a whole-state listener. Immediate selected callback records `(1,1)`, sets count 2, then throws sentinel. Catch exact sentinel; count remains 2. External set count 3 calls existing listener `(3,2)`, while failed outer selected callback remains at one call. Existing listener also observed `(2,1)`. |
| Initial selector throws | Initial selector increments a counter then throws. Exact sentinel is caught; a later count 2 update produces no further selector or listener call: counters `(1,0)`. |
| Object.is | Set count NaN before subscribing. Then set NaN, +0, -0, -0. Five selector evaluations total; listener pairs exactly `(0,NaN)`, `(-0,0)`. |
| Custom parity equality | Select `{parity:count%2, observed:count}`. Set 3, 4, 6. Equality pairs use observed values `(1,3)`, `(1,4)`, `(4,6)`; only listener event `(4,1)`. Suppressed slices do not replace the last notified slice. |
| Equality throws | Throw from equality when new slice is 2. The update already committed count 2, but saved slice stays 1. Next update 3 emits `(3,1)`; equality observed `(1,2)`, `(1,3)`. |
| Listener throws | Listener records then throws at next=2. State and saved slice have advanced. Next update 3 emits `(3,2)` following `(2,1)`. |
| Notification selector throws | Initial selector returns 1; at state 2 it throws. Store state 2 remains, saved slice stays 1; update 3 emits `(3,1)`. Selector inputs were 1,2,3. |
| Nested registration during immediate callback | Immediate outer callback installs an inner count subscription. Updating count 2 runs inner `(2,1)` before outer `(2,1)` because inner registration preceded outer registration. Each off removes its own listener. |

These observed orderings agree with the fixed bundle's sequence: read equality
option, evaluate initial selector, read immediate option, call immediate listener,
then invoke the original subscribe. A thrown immediate callback prevents that
outer registration but does not roll back effects already performed. The two separately authored review groups below are recorded separately.


### Twenty-five TS and twenty-seven C# source definitions

Each TS row is a separate source unit with imports of `store` and the types
`DemoState`, `Subscribe`, `PlainSubscribe` from the fixture above. No diagnostic
is filtered. The following statement bodies define all 15 positive and ten
negative inputs; listed sets are exact unique diagnostic-code sets in both
compiler versions.

| Case | Exact statement body after the common imports | Expected TS6 and TS7 outcome |
| --- | --- | --- |
| T01 plain-overload | `const off:()=>void=store.subscribe((next,previous)=>{const n:number=next.count+previous.count;});off();` | Zero diagnostics |
| T02 number-selector | `store.subscribe(s=>s.count,(next,previous)=>{const n:number=next+previous;});` | Zero diagnostics |
| T03 string-selector | `store.subscribe(s=>s.label,(next,previous)=>{const n:string=next+previous;});` | Zero diagnostics |
| T04 record-selector | `store.subscribe(s=>({parity:s.count%2,label:s.label}),(next,previous)=>{const n:number=next.parity+previous.parity;},{equalityFn:(a,b)=>a.parity===b.parity});` | Zero diagnostics |
| T05 typed-options | `store.subscribe(s=>s.count,(next,previous)=>{}, {equalityFn:(a,b)=>a===b,fireImmediately:true});` | Zero diagnostics |
| T06 explicit-undefined-argument | `store.subscribe(s=>s.count,(next,previous)=>{},undefined);` | Zero diagnostics |
| T07 empty-options | `store.subscribe(s=>s.label,(next,previous)=>{},{});` | Zero diagnostics |
| T08 function-selector | `store.subscribe(s=>()=>s.count,(next,previous)=>{const n:number=next()+previous();},{equalityFn:(a,b)=>a()===b()});` | Zero diagnostics |
| T09 independent-U-instantiations | `store.subscribe(s=>s.count,(a:number,b:number)=>{}, {equalityFn:(a:number,b:number)=>a===b});store.subscribe(s=>s.label,(a:string,b:string)=>{}, {equalityFn:(a:string,b:string)=>a===b});` | Zero diagnostics |
| T10 plain-type-call | `declare const plain:PlainSubscribe;plain((next,previous)=>{const s:string=next.label+previous.label;});` | Zero diagnostics |
| T11 single-argument-return-is-ignored-listener | `const off:()=>void=store.subscribe(state=>state.count);` | Zero diagnostics |
| T12 two-argument-return-is-ignored-listener | `const off:()=>void=store.subscribe((state,previous)=>state.count+previous.count);` | Zero diagnostics |
| T13 optional-read-includes-undefined | `type Options=NonNullable<Parameters<Subscribe>[2]>;declare const options:Options;const flag:boolean\|undefined=options.fireImmediately;` | Zero diagnostics |
| T14 outer-generic-forwarding | `function forward<U>(selector:(state:DemoState)=>U,listener:(next:U,previous:U)=>void):()=>void{return store.subscribe<U>(selector,listener);}const off=forward(s=>s.count,(a:number,b:number)=>{});` | Zero diagnostics |
| T15 detached-callable-independent-U | `const detached:Subscribe=store.subscribe;detached(s=>s.count,(a:number,b:number)=>{});detached(s=>s.label,(a:string,b:string)=>{});` | Zero diagnostics |
| T16 missing-all-arguments | `store.subscribe();` | TS2554 |
| T17 number-selector-string-listener | `store.subscribe(s=>s.count,(a:string,b:string)=>{});` | TS2322 |
| T18 number-selector-string-equality | `store.subscribe(s=>s.count,(a,b)=>{}, {equalityFn:(a:string,b:string)=>a===b});` | TS2322 |
| T19 wrong-fire-type | `store.subscribe(s=>s.count,(a,b)=>{}, {fireImmediately:"yes"});` | TS2322 |
| T20 optional-read-is-not-required-bool | `type Options=NonNullable<Parameters<Subscribe>[2]>;declare const options:Options;const flag:boolean=options.fireImmediately;` | TS2322 |
| T21 explicit-undefined-equality-property | `store.subscribe(s=>s.count,(a,b)=>{}, {equalityFn:undefined});` | TS2379 |
| T22 explicit-undefined-fire-property | `store.subscribe(s=>s.count,(a,b)=>{}, {fireImmediately:undefined});` | TS2379 |
| T23 plain-type-has-no-selector-overload | `declare const plain:PlainSubscribe;plain((s:DemoState)=>s.count,(a:number,b:number)=>{});` | TS2554 |
| T24 fourth-argument | `store.subscribe(s=>s.count,(a:number,b:number)=>{}, {}, 1);` | TS2554 |
| T25 one-U-cannot-be-number-and-string | `store.subscribe(s=>s.count,(a:number,b:string)=>{});` | TS2345 |

Each C# row is independently emitted with C#15, nullable checking and warnings
as errors. It references the newly compiled binding DLL and the net11.0 reference
pack. The common wrapper imports System and the generated namespace, declares
`public readonly record struct Slice(double Parity, string Label)`, and places
the shown body in `static void Run(Subscribe api, PlainSubscribe plain)`. These
bodies are not run. The 13 positives and 14 negatives are as follows.

| Case | Exact body of the common C# Run method | Expected emitted result |
| --- | --- | --- |
| C01 positive-plain-overload | `Action off=api.Invoke((next,previous)=>{_ = next.Count+previous.Count;});off();` | Success, zero diagnostics |
| C02 positive-number-selector | `api.Invoke(s=>s.Count,(next,previous)=>{double value=next+previous;_ =value;});` | Success, zero diagnostics |
| C03 positive-string-selector | `api.Invoke(s=>s.Label,(next,previous)=>{string value=next+previous;_ =value;});` | Success, zero diagnostics |
| C04 positive-record-selector | `api.Invoke(s=>new Slice(s.Count%2,s.Label),(next,previous)=>{_ =next.Parity+previous.Parity;});` | Success, zero diagnostics |
| C05 positive-typed-options | `var options=new SubscribeOptions<double>(JsOptional<Func<double,double,bool>>.Some((a,b)=>a==b),JsOptional<bool>.Some(true));api.Invoke(s=>s.Count,(a,b)=>{},JsOptional<SubscribeOptions<double>>.Some(options));` | Success, zero diagnostics |
| C06 positive-explicit-undefined-argument | `api.Invoke(s=>s.Count,(a,b)=>{},default);` | Success, zero diagnostics |
| C07 positive-empty-options | `api.Invoke(s=>s.Label,(a,b)=>{},JsOptional<SubscribeOptions<string>>.Some(new()));` | Success, zero diagnostics |
| C08 positive-function-selector | `api.Invoke(s=>(Func<double>)(()=>s.Count),(next,previous)=>{_ =next()+previous();});` | Success, zero diagnostics |
| C09 positive-independent-U-instantiations | `api.Invoke<double>(s=>s.Count,(a,b)=>{});api.Invoke<string>(s=>s.Label,(a,b)=>{});` | Success, zero diagnostics |
| C10 positive-plain-interface | `plain.Invoke((next,previous)=>{_ =next.Label+previous.Label;});` | Success, zero diagnostics |
| C11 positive-optional-read-presence | `var options=new SubscribeOptions<double>();JsOptional<bool> flag=options.FireImmediately;_ =flag.IsPresent;` | Success, zero diagnostics |
| C12 positive-mutable-typed-options | `var options=new SubscribeOptions<double>();options.EqualityFn=JsOptional<Func<double,double,bool>>.Some((a,b)=>a==b);options.FireImmediately=JsOptional<bool>.Some(false);` | Success, zero diagnostics |
| C13 positive-outer-generic-forwarding | `static Action Forward<U>(Subscribe target,Func<DemoState,U> selector,Action<U,U> listener)=>target.Invoke<U>(selector,listener);_ =Forward<double>(api,s=>s.Count,(a,b)=>{});` | Success, zero diagnostics |
| C14 negative-number-selector-string-listener | `api.Invoke(s=>s.Count,(string a,string b)=>{});` | CS0411 |
| C15 negative-explicit-U-string-listener | `api.Invoke<double>(s=>s.Count,(string a,string b)=>{});` | CS1661, CS1678 |
| C16 negative-number-options-string-equality | `new SubscribeOptions<double>(equalityFn:JsOptional<Func<string,string,bool>>.Some((a,b)=>a==b));` | CS1503 |
| C17 negative-wrong-fire-type | `var options=new SubscribeOptions<double>();options.FireImmediately=JsOptional<string>.Some("yes");` | CS0029 |
| C18 negative-optional-read-is-not-required-bool | `var options=new SubscribeOptions<double>();bool flag=options.FireImmediately;_ =flag;` | CS0029 |
| C19 negative-explicit-undefined-equality-property | `var options=new SubscribeOptions<double>();options.EqualityFn=JsOptional<JsUndefined>.Some(JsUndefined.Value);` | CS0029 |
| C20 negative-explicit-undefined-fire-property | `var options=new SubscribeOptions<double>();options.FireImmediately=JsOptional<JsUndefined>.Some(JsUndefined.Value);` | CS0029 |
| C21 negative-plain-interface-no-selector-overload | `plain.Invoke(s=>s.Count,(double a,double b)=>{});` | CS1501 |
| C22 negative-fourth-argument | `api.Invoke<double>(s=>s.Count,(a,b)=>{},default,1);` | CS1501 |
| C23 negative-missing-all-arguments | `api.Invoke();` | CS1501 |
| C24 negative-independent-options-cannot-cross-U | `api.Invoke<double>(s=>s.Count,(a,b)=>{},JsOptional<SubscribeOptions<string>>.Some(new()));` | CS1503 |
| C25 negative-selector-must-be-callable | `api.Invoke<double>(5,(a,b)=>{});` | CS1503 |
| C26 negative-one-parameter-void-listener-shape | `api.Invoke(state=>state.Count);` | CS1593 |
| C27 negative-two-parameter-value-expression-void-listener-shape | `api.Invoke((state,previous)=>state.Count+previous.Count);` | CS0201 |

The separate managed probe loads the exact generated assembly and checks its
hash before inspecting metadata. Its 13 metadata checks cover that loaded
identity, two Subscribe overloads, method-owned U, selector U/input, both listener
U positions, options U, both equality U positions, optional bool carrier,
optional argument default, callable void unsubscribe, complete-state ordinary
listener and the plain interface. Three MakeGenericMethod checks close U as
double, string and Func<double>. Eight executed carrier checks cover initial
absence, present false, two numeric delegate calls, separate string delegate
values, packed options reference identity, absent Value refusal, null Some
refusal and mutable state values. No foreign facade method is invoked.

### Actual local failures, fixes and rejection controls


The 13 public graph/snapshot controls are separate from the package's API cases:

| Mutation | Gate | Expected diagnostic |
| --- | --- | --- |
| Reuse ordinary overload owner scope for generic overload | Semantic, hashes deliberately bypassed | KJSB1172 |
| Remove method binder list | Semantic | KJSB1173 |
| Put generic U in ordinary overload return | Semantic | KJSB1173 |
| Change U ordinal from 0 to 1 | Semantic | KJSB1172 |
| Use one signature in two overload owner slots | Semantic | KJSB1172 |
| Erase undefined from optional property read | Semantic | KJSB1162 |
| Point optional read at missing node | Semantic | KJSB1163 |
| Give U a foreign scope | Semantic | KJSB1172 |
| Change source-input hash without updating graph content | Complete hash admission | KJSB1183 |
| Change number node to string without updating type identity | Complete hash admission | KJSB1180 |
| Change public-shape hash | Complete hash admission | KJSB1182 |
| Change complete-options hash | Complete hash admission | KJSB1181 |
| Change admitted facts number to string while retaining admission/content claims | Reexecute fixed typed consumer and byte-compare facts | KJSB1183; all three existing generated files and compiled DLL stay unchanged |

The original N04 consumer actually refused the first new overloaded graph with
KJSB1172 (`output-v2/original-consumer-refusal.json`). Its original declaration
profile was narrower; it was not silently changed. The new local consumer adds
per-overload owner paths while preserving singleton paths.

An initial local extraction incorrectly reused the property symbol type for an
optional read without including implicit undefined. The producer now keeps the
declared exact-optional write type separate from the wider read union; the new
consumer refuses the preserved old graph with KJSB1162
(`output-v3/old-optional-read-refusal.json`). The thin prior source/binary is in
`revisions/before-optional-read`. This is a repaired local extractor/admission
defect, not a Zustand or TypeScript provider failure.


### Same-named overload binders and the actual C# ambiguity


This is an authored type-only control, not a third real package overload or an
extra native capability. `source-inputs/authored-overload-scopes.mts` replaces the
logical Subscribe alias with a type literal containing the original plain
overload plus two independently generic `<U>` overloads. Both generic overloads
have selector/listener/optional-options; the second additionally has an optional
fourth marker of its own U. The two U parameters share name and ordinal 0 but
have different owners and public IDs. TS6 resolves a two-argument call to generic
overload index 1, and TS7 accepts the same caller.

The original local projector emitted both as C# overloads; generation and DLL
build succeeded, but an actual two-argument caller failed CS0121. That observed
failure, old projector source, inputs, generated source/DLL, and compiler result
remain in `source-controls-authored-before` and
`project-before-overload-guard.mjs`. The historical probe's successful process
exit means its expected **CS0121 negative** was verified, not that the caller
compiled successfully.

The fixed projector conservatively compares the accepted arity intervals and
alpha-normalized parameter-domain prefixes of method overloads with equal generic
arity. If an accepted arity has identical C# parameter prefixes, it refuses
KJSB1201 before writing C#; resolved-overload dispatch has not been implemented.
The exact same public graph now takes that refusal. Borrowing the first U in the
second selector return is independently refused KJSB1173. Reprojecting the real
package baseline leaves all three generated source/project/metadata files
unchanged. The earlier attempted intersection source was separately refused by
the producer and is preserved under `source-controls-before`; intersection
projection is not claimed.


For reconstruction, replace only the fixture's Subscribe alias with the type
literal below and keep the original initializer, state and other aliases. This
is the authored control's complete three-overload shape.

```typescript
export type Subscribe = {
  (listener: (state: DemoState, previous: DemoState) => void): () => void;
  <U>(selector: (state: DemoState) => U,
      listener: (next: U, previous: U) => void,
      options?: { equalityFn?: (a: U, b: U) => boolean;
                  fireImmediately?: boolean }): () => void;
  <U>(selector: (state: DemoState) => U,
      listener: (next: U, previous: U) => void,
      options?: { equalityFn?: (a: U, b: U) => boolean;
                  fireImmediately?: boolean }, marker?: U): () => void;
};
```

Call an ambient value of this type with `api(s => s.count, (next, previous) => {})`.
TS6 resolves index 1 and TS7 accepts it. Before repair the analogous C# call is
CS0121. The same graph after repair reaches KJSB1201 before C# output. The two
U records both have ordinal zero and name U but different public IDs/scopes;
mutating the second selector return to the first U is KJSB1173 in the separately
labelled semantic mode. The preserved first attempt expressed the extra shape as
an intersection and was refused by the producer; it has no successful C07 or C#
credit. Supporting that intersection or resolving this overload family remains
separate work.

### Independent execution and new legal-API controls

The coordinator executes the frozen author replay in a new output directory.
It checks 499 input rows and 199 result/history rows, 695 distinct resolved file
targets, against the seal before and after execution. All remain unchanged. The complete 25-case
TS6/TS7 suite, 27-case C# suite, 24 managed checks, twelve native scenarios,
13 graph/snapshot controls and authored-overload controls execute successfully.
All sixteen stable result comparisons pass; the seal check is separate from that
sixteen-entry dictionary. This is independent execution of the author's driver,
with zero independently authored new cases in that review.

Generated source bytes remain identical. The fresh DLL is
`968a603316baeccff52edf64077a5ad16d54642084e8efa3d7fe143836a4a38c`,
while the author's fresh-directory DLL is
`37c63693dcf99b6e9a13591367fc6eee633a25884498ee6e546fb1d85e9363ff`.
These are distinct binary revisions from separate fresh builds; each probe
checks the hash of the DLL it actually loads. The independent managed probe is
`4a49f6e061167951e25ab090ac7653214b5cd81e609c8310c490ecaa209044bd`.
The review does not claim binary identity or new foreign runtime execution.

A second reviewer prepares its source and handwritten expected object before
execution, then runs two original-package API groups under the frozen provider.
Both complete observed objects equal the handwritten expectation. They supplement
the author matrix, whose count stays twelve.

| Independently authored group | Complete input and decisive result |
| --- | --- |
| Inner subscription survives outer immediate failure | Begin at 1/one and install an existing whole-state listener. Outer count subscription uses fireImmediately. On its first callback, record outer 1/1, create an inner count subscription, set 2/two, then throw the exact sentinel. No outer unsubscribe returns; an inner handle does. Existing and inner observe 2/1. Set 3/three: existing then inner observe 3/2. Invoke inner off, set 4/four: only existing observes 4/3. Invoke existing off, set 5/five: no event. Outer/inner/existing totals are 1/2/3; cumulative event counts are 3/5/6/6. State updates and the separately completed inner registration are not rolled back. |
| Plain callback identity versus selected wrappers | Use two fresh 1/one stores. On the first, subscribe the exact same whole-state function twice, set count 2, invoke first off, set 3, invoke second off, set 4. Cumulative callbacks are 1/1/1; the shared function is one Set entry. On the second, subscribe the exact same selector and selected callback twice. Initial selector calls are two; set 2 invokes both wrappers, first off then set 3 invokes the remaining wrapper, second off then set 4 invokes neither. Cumulative callbacks are 2/3/3 and selector counts at registration/2/3/4 are 2/4/5/5. Each selector registration owns its wrapper and unsubscribe. |

The same review compiles two independent original-declaration TS sources under
TS6 strict/exact-optional/unchecked-index checking with no skipped library checks.
Five compile-only subscription witnesses are a detached number call, detached
string call, plain-call assignment, and outer generic forwarding closed once as
number and once as string; the wrapper forwards selector, listener and equality
function with the same U. A type equality witness confirms the one-entry mutator
tuple. That witness function is not imported or invoked by the runtime driver.
These are two TS6 source files and five compile-only witnesses, not five extra
runtime calls or a second TS7 review. The reviewer executes no author replay,
C07 mutation, C03 or managed program in this separate review. All original package
files and the ten shared dependency pins remain unchanged.

### Identity, reproduction and remaining implementation work

| Current or retained artifact | SHA-256 |
| --- | --- |
| Declaration fixture | `bdce5448581c28fcadb2f5e9988d8c37763fe5f4abda57f8102cb31023782568` |
| Original provider manifest | `fdc1e86d05b4b2bebc53cc8935b64f2d360ca73793a3325c19eed57a405433ae` |
| Loaded original middleware bundle | `3f4497e1c6b41b12a8895cadefed805cfbebefa3ee335a2ad75ec312bd3c07f9` |
| Loaded original vanilla entry | `27f48c11ca4de834f68c505b695d5e2db1c1ebface7303c0e920ab3957260357` |
| Original selector declaration | `7841bca23a8296afd82fd036fc8d3b1fed3c1e0c82ee614254693ccd47e916fc` |
| Native twelve-scenario observer | `13b943031ab0c09f4351f2bfed867b83e73b6e8bfe9d183e9bf57adef7eed9bf` |
| Current producer source | `fcf9fac9f2ff3b37c7213be8e30d20e4431daaf688a297806a77839d52c520df` |
| Current typed consumer source / DLL | `f9093fa61ac5bfe7d34f661a08be006e3b7571ceff89fc0e2de10d30862ecbb8` / `fac607cc6648a6272f85551c0df3b469674c27317b006e2366a6e89422cb82bb` |
| Prior optional-read producer / consumer source | `e787a85329a724cc1050aaebf5bae9af0184adffbd67798bac55c2352d73c1fa` / `8cb106d8c1f4515f1e89a40d657ff75f941cb6521f3e55cac22e9b164cc9c23c` |
| Prior optional-read consumer DLL | `ffd050abc89ca8b37ca74af3489b7c264df8c6af2703531ba3ce713a680373eb` |
| Projector before overload guard / current | `155977887cd9da3ccac5a4b8d4537d35f2d43695245db536ee83d4cf93ca31ca` / `8b4bde955ff48351d74a5fe98f92dd75030a5f9d03651e131efb0e4178c9d249` |
| Authored overload source / graph content | `13f6875471a31c48b9f6299af73e9376488674ed3558e68567f1c7cc10cada2d` / `72ab0f5ef8ccd5d0a1e0810b60cfca0f1778b94fce14c02e3f38d7486a0c96a9` |
| Prior ambiguous C# DLL / actual caller diagnostic report | `30f45337ca783618a1949338e058655819ec9b95efa44c48db67124aeadc5848` / `b68b4f584e6f56e1b29300aa3b87cbcbe230ae34d22d1e16930b0c71069ed006` |
| Generated C# source | `819c5eed3d0313faf02052c8367be8cab196b5b0703c8536d5e35763576fbe6c` |
| Public graph content / public shape | `0b4982ff199207e12a3713ef0eb35aa426ef582a5772ee8852975eeae55229ca` / `5d1b77384433cdc090eab4f43240399f21bf1943abb004ae00d01e897bb93f70` |
| Frozen author seal / summary | `a30c1ae1c2c611e17195393cf24812297e1ef6715de0942de3495c3c2809fd88` / `caab339c76506b6415a55a702114ea4bce34c9d444d5067f59d796fd2c45b90a` |
| Independent read-only original-package review | `da0650b209700f205e47e453d1f691955247734139f74c0678bb752722c6cee1` |
| Coordinator's complete frozen replay review | `915fc3bd9053fef3515d906fceb5f8e6bfafdc31d60dec642bb6004f8b0cc994` |
| Separately authored original-API/TS review | `a6d93a9bc46edec11c19df633948a779c2a2219d40bf1d8062d321ce867d3907` |

The scratch suite is `interop/zustand-selector`; its single replay takes a new,
nonexistent output directory. Reconstruct the package from the exact tarball and
integrity, use the source definitions and options above, and rebuild the unchanged
shared Contracts candidate before the separate consumer. Rejoin every actual
Program source to its graph input hash, independently admit C07, reexecute that
consumer before private-facts projection, build the generated source, and feed
that actual DLL to both C# compilation and the loaded managed probe. The replay
uses explicit Compile items and isolated output/intermediate directories; it does
not rebuild the shared core, reinstall npm or reuse a stale generated reference.
Source/provider/configuration changes require their own graph and downstream
identities. Re-executing the same suite adds confidence, not new semantic coverage.

The aggregate candidate remains 0.4.0/807 and the Contracts hash remains the one
in §1. No new public kind is introduced. The bounded producer/projector excludes
general intersections, recursive shapes, arbitrary unions, constructors/indexers,
arrays, mixed callable/property objects, explicit receiver/rest profiles, nested
open generic delegates, and constraints/defaults without a specified projection
rule. It does not establish arbitrary overload resolution, complete assignability,
all middleware combinations, a package distribution route for these new facades,
or React integration. Number, string, simple record and function U examples are
finite typing evidence. Runtime conversion, callback retention/exception order,
argument/property presence and native ownership must be implemented and tested
through the actual C06/C03 route before these newly generated interfaces can claim
npm execution. Product tasks remain planned candidates.
