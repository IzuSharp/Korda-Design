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
