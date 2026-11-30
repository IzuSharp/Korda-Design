# Round-four static IL closure and cross-module public C03

Status: bounded research evidence; complete compiler, Runtime and BCL acceptance
remain open. Linux x64 and Node are the executed hosts. Product implementation is
unauthorized. This document continues the fixed ninth-checkpoint decisions; it
neither reopens the chosen compiler architecture nor relabels historical private
CFG executions as public C03 executions.

## 1. Reconstructed boundary and source identity

The old experimental environments were removed under the current instruction.
The new experiment reconstructs the documented algorithms and the complete
sixteen declaration units from the three public-contract documents. It does not
copy an old experimental compiler. Initial declaration extraction actually exposes
806 public types. After the separately reviewed additive C07 alias record, the
same sixteen-unit assembly exposes 807 public types. The declaration candidate
is 0.4.0; C03 remains wire 0.2 and C10 remains wire 0.3. The old count of 802 refers
to an earlier round-two contract observation.

The read-only execution toolchain is SDK 11.0.100 / runtime 11.0.0 / explicit
C# 15. The actual SDK Roslyn informational identity is
`5.12.0-1.26529.118+297acf930fb0f5c07fd4e51d78e521b4ad2e5d1f`.
These experiments use its actual public `CSharpCompilation.Emit`, not a claim
that this SDK compiler is byte-identical to the separately pinned Roslyn NuGet
package. [The existing source provenance](dotnet-sources.md) retains that distinction.
The actual CoreLib binary is the runtime implementation assembly, SHA-256
`44c059630500c14dff53fea4d8f9fa7b52bc4a2311787ec04d9ec631cfdf1974`.
The reference assemblies and the executable body source are not interchangeable.

The mature source authority remains Runtime
[`deae2e32bf0e018e09d64597b7c59b62b73bb3ce`](https://github.com/dotnet/runtime/tree/deae2e32bf0e018e09d64597b7c59b62b73bb3ce), MIT:

- `src/coreclr/tools/Common/TypeSystem/IL/ILImporter.cs` and `ILReader.cs`:
  instruction bounds, block discovery and stack worklists.
- `src/libraries/System.Reflection.Metadata/src/System/Reflection/Metadata/IL/MethodBodyBlock.cs`:
  actual PE method-body and exception-table decoding.
- `src/coreclr/tools/aot/ILCompiler.DependencyAnalysisFramework/DependencyAnalyzer.cs`:
  reason-bearing dependency worklists. The wider BCL closure audit remains a
  separate metadata/dependency result, not generated execution of every reached body.
- `src/libraries/System.Private.CoreLib/src/System/Numerics/BitOperations.cs`,
  the integral primitive sources and `System/Math.cs`: original managed IL used
  by the new scalar execution lane. There is no replacement JS BitOperations or
  Math algorithm in this lane.

## 2. Actual producer, verifier and consumer

The source lane performs official Emit to a real deterministic PE and portable
PDB. The binary lane starts with the admitted existing implementation PE. Both
read actual method bodies, tokens, signatures and generic contexts, then create
instances of the published `BoundModule`, `TypeDefinition`, `MethodDefinition`,
`FieldDefinition`, `MethodReference`, `RegionBody`, expression and statement records.

A separately compiled .NET verifier deserializes those real records through a
closed discriminator table. A separate Node consumer reads only the serialized
public C03 bundle and its verified resolver closure. The consumer never reads
original method IL, decodes an opcode or invokes a PE interpreter. It emits
ordinary static JavaScript functions and basic-block control flow; Babel 8.1.4
prints ordinary and compact outputs from the same generated AST. These are two
printing variants, **not two independently validated optimization algorithms**.

The temporary bundle groups multiple real BoundModules, selected exact roots and
PE revision records. It is an experiment publication envelope, not a replacement
public IR schema. Each method body belongs to one module; external signatures
and type references are resolved with their owning modules. Reflection and the
closed JSON adapter run in the .NET research build host. They do not establish
the future product's source-generated serialization implementation.

The admitted subset is static scalar methods, exact static fields and cctors,
selected closed type/method arguments, integer conversions and arithmetic,
comparisons, branches, switches, locals and loops. Int32/UInt32 and Int64/UInt64
retain their exact widths; native integers use the named Linux x64 profile.
Reference/struct operations, arbitrary generic constraints, EH, instance/virtual
calls, arrays, byrefs, pointers, function pointers, custom modifiers and varargs
are not admitted by this newly reconstructed small compiler. Their valid historic
research remains valid for its own implementations. A refusal here is not a new
claim that those C# or CLR capabilities are impossible.

### 2.1. Import and closure algorithm

1. Resolve each exact requested method by declaring assembly, declaring type,
   method name, complete parameter signature and return signature. Return type
   is necessary for conversion operators: IntPtr-to-Int32 and IntPtr-to-Int64
   conversions share the name and parameter list. An ambiguous request fails
   before canonical publication; it never chooses the first reflection result.
2. Keep logical module identity separate from PE hash and MVID. When an explicit
   implementation path names an already loaded assembly, compare the complete
   AssemblyName and actual PE hash before reusing it. A same-identity conflicting
   revision is refused. The CoreLib path initially failed ordinary
   `LoadFromAssemblyPath`; exact identity/content reuse resolves this host-loading
   boundary without changing any BCL method or expected result.
3. Decode instructions with checked operand extents. Discover block leaders from
   entry, branch targets and post-terminator boundaries. Reject targets inside
   operands. Propagate stack categories with a worklist, checking underflow,
   maxstack, calls, returns and merges before constructing semantic nodes.
4. Resolve MethodDef/MemberRef/MethodSpec and FieldDef/MemberRef operands with the
   actual declaring-type and method generic contexts. Keep one imported open
   body per exact definition and explicit arguments on every closed reference.
   A closed field reference carries its declaring-type arguments separately.
5. Discover reachable static method bodies, fields and required declaring-type
   initializers. Each dependency records its exact provider, source origin and
   body/revision facts. A missing body or unimplemented capability fails with no
   accepted canonical output. Full virtual/interface/reflective reachability is
   outside this bounded worklist and remains required in the wider design.
6. Intern module-local IDs. Give each block a label; introduce typed merge locals
   and ordered predecessor-edge stores. Materialize evaluated values in temporary
   locals so a duplicate IL stack value never duplicates a call or field read.
   Emit explicit Load/Store nodes and the required Read/Write/Throw effects.
7. Normalize CLI stack representation into exact C03 types at parameter, local,
   field, merge and return boundaries. Integral signedness/width changes use
   explicit conversions. Integer truth becomes an explicit comparison with a
   zero of the same width; a Boolean signature is not permitted to accept an
   unconverted Int32 expression merely because CLI uses one stack category.
   Arithmetic on small integral operands promotes to the admitted I4 operation;
   narrowing is performed at the declared managed boundary. Signed and unsigned
   comparison/shift semantics are retained explicitly.
8. Verify every scoped method/field target, open-owner/argument arity, local/node
   type and category, effects, origin, branch target, literal width and signature
   join. Defined and primitive declaring types have distinct correct owner rules:
   a real System.Int32 static member is owned by that primitive's CoreLib
   definition; it is not rejected because its TypeShape is PrimitiveShape.
9. Bind canonical bytes, the exact complete module/resolver closure, contract
   binary and verifier identity into the publication proof. A changed artifact or
   incompatible proof is rejected before printing. Generated runtime modules use
   the recorded exact identities; no name-only callback registry replaces them.

This is an implemented bounded import/verifier path. It does not establish the
complete future `IStaticIlVerifier` implementation or every canonical-node matrix.

### 2.2. Collision-free identity encoding

Naive delimiter concatenation is unsafe even when all ordinary fixture names look
harmless. The actual public ModuleIdentity controls reproduce these collisions:

| Components that differ | Old ambiguous result |
|---|---|
| scope `a`, assembly name `b|c`; scope `a|b`, assembly name `c` | Same `|`-joined module string |
| assembly name `A,1`, version `2`; assembly name `A`, version `1,2` | Same comma-joined assembly segment |
| generic argument strings `["A,B", "C"]` versus `["A", "B,C"]` | Same comma-joined argument string |
| zero arguments versus one empty argument | Same empty joined argument string |

Use a length-framed tuple, with lengths measured in **UTF-16 code units**, not
Unicode scalar values, UTF-8 bytes or culture-formatted integers:

`Frame(s) = invariantDecimal(s.Length) + ":" + s`.

`Tuple(tag, values) = tag + invariantDecimal(count) + ":" + concat(Frame(value))`.

A module tuple contains load scope, assembly name, version, culture, public-key
token and module name as six independent items. A symbol tuple contains the
complete module tuple and canonical symbol key. A constructed storage key contains
its definition and each actual argument as independently framed items, including
the argument count. Recursive type/signature keys use the same framing for
owner, generic position, complete parameters and return type. The published C03
records remain structured and unchanged; framing is an internal lookup encoding.

Six module controls and six corresponding symbol controls agree independently
between C# and JS, including empty components, delimiters and an astral Unicode
character. Eight constructed-key controls have no collisions after the repair.
These are protocol tests, not claims that CLR successfully loaded six artificial
assembly names. Actual same-type-name cross-assembly execution is recorded below.

### 2.3. Static state and initialization

Generated functions register exact method definitions and type/field descriptors.
One runtime instance owns a map of constructed static storage and initialization
states. The key is the full scoped definition plus actual type arguments, so
Generic<Int32> and Generic<String> do not share fields. Source cctor bodies are
ordinary imported/generated methods. An explicit cctor is a dependency of a
static call even when that method does not read one of its own static fields.

An initialization has unstarted, running, completed or failed state. Reentrant
access during the same running initializer uses that constructed state. On a
failure, preserve the original managed inner exception, create the correct
TypeInitializationException and cache the same outer exception for later calls.
No second initializer execution follows the cached failure. The independent
lazy-module/toolchain study supplies the actual failure/cancellation/generation
observations; this scalar study does not substitute guessed exception results.
Module-install transactionality is a separate admission boundary: successful
cctor behavior alone does not prove atomic publication of a failed ESM install.

### 2.4. Per-module publication and atomic registration

The later emitter revision supplies a registration descriptor with schema
`r4-c03-registration/1`, exact ModuleIdentity, implementation PE SHA-256,
per-BoundModule SemanticHash, exact RequiredModules, printing variant and emitter
RecipeFingerprint. RequiredModules comes from actual C03 dependency providers;
it is not accepted from an independently authored loader manifest. The private
revision envelope carries the same SemanticHash. Canonical JSON is minified with
the same Wire serializer for each module and the enclosing bundle, so an
independent reader can hash the exact nested module bytes without guessing a
second JSON canonicalization convention. The consumer checks those byte slices.

An emitter recipe binds consumer and runtime source, Contracts and verifier
binaries, Babel parser/generator versions and the formatting variant. The runtime
module exports its own recipe fingerprint. Whole-bundle hashes are absent from
these per-module recipes: an unrelated module's private-body change need not
change an otherwise identical module's JS. Recipe identity also lets the loader
detect an already cached Node namespace for an older artifact at the same URL.
This is an integrity binding, not an authenticity signature or a JS sandbox.

Runtime registration now uses begin/commit/rollback transactions. Registration
validates schema, exact module ownership and all duplicate definitions before
staging them. Commit verifies required modules against committed plus staged
modules, builds replacement maps and publishes them together. Managed calls,
loads and stores are forbidden while an install is pending. A failed group
discards its stage and poisons the generation; previously committed entry handles
also become unusable. Poison/invalidate is sticky. A failed install therefore
cannot expose a partly registered module or let a retry reuse corrupted state.

Eight actual runtime controls pass: atomic group installation; install followed
by a throw without leaked definitions; forbidden execution during staging;
missing dependency at commit; descriptor/definition owner mismatch; unknown
descriptor schema; a later failed install disabling an existing generation; and
invalidation disabling a cached entry. The separate toolchain study owns writer,
URL-cache, lazy-loading and generation observations. These eight controls alone
do not establish that complete loader boundary.

## 3. Actual cross-module fixtures

### Generic MethodSpec and TypeSpec fields

Compile two independent assemblies. The first declares:

```csharp
namespace Left;
public static class Generic<T> { public static int Count = 7; }
public static class Lib
{
    public static T Echo<T>(T value) => value;
    public static int Add(int value) => value + 3;
}
```

The second has `Run(int x)`: increment `Generic<int>.Count`, add two to
`Generic<string>.Count`, then return `Echo<int>(Add(x)) + intCount*100 + stringCount`.
It also has `Loop(n)`, summing the integers from zero through n-1. Run the ordered
requests Run(5), Run(-9), Loop(0), Loop(1), Loop(10) in one fresh runtime. Complete
native and both generated result records are respectively **817, 905, 0, 0, 45**.
The publication has two modules, five source method bodies, one field definition
with two actual constructed storages, and 117 C03 expressions. There are no
hand-authored JS implementations of Echo, Add, Run, Loop or the cctor.

### Same full type and field name in two assemblies

Compile CollisionLeft and CollisionRight independently. Each defines
`Collision.State.N`; initial values are 10 and 100. Each assembly also defines a
uniquely named Gate.Next and Gate.Read calling its own local State. A third
assembly references only those two Gate APIs. Its Mixed() returns
`Left.Next()*1000 + Right.Next()` and Read() returns the equivalent reads.

Ordered Read, Mixed, Read, Mixed, Read produces **10100, 11101, 11101, 12102,
12102** on native and both JS variants. There are three modules, eight method
bodies, two distinct exact FieldDefs and 72 expressions. The shared names are not
renamed to avoid the test. Their full assembly/module ownership keeps their
storage and cctors distinct. This does not establish two different loaded
revisions with the same assembly identity or arbitrary multi-scope loading.

## 4. Original BCL IL execution

The [BCL closure study](bcl-closure-round4.md) owns the exact target-row and input
joins. This compiler consumes its selected real implementation methods directly:

| Publication | Actual method bodies and inputs | Evidence boundary |
|---|---|---|
| BitOperations | Twelve exact static methods: six IsPow2 overloads and six RotateLeft/Right overloads; 702 inputs | Original CoreLib IL, native execution, public C03, ordinary and compact static JS; no source rewrite or algorithm helper |
| Additional integral scalars | Fifty-two exact methods selected from previously target-only rows; 2,508 inputs | Original integral predicates, native-integer operations/conversions and selected Math Min/Max/Sign/BigMul bodies; complete signatures include conversion return type |

The initial BitOperations publication has 404 expressions and fails canonical
verification because a 64-bit truth test was compared with an Int32 zero. The
same-width repair produces 408 expressions and passes its recorded 702 inputs.
The later exact-typed boundary correction has its own source/proof identity;
the intermediate expression counts are not relabeled as that final publication.

The 52-method initial canonical body set has 853 expressions and is refused by
the overly narrow defined-type owner check. The repaired primitive-owner and
explicit typed-boundary version has 880 expressions and matches all 2,508 native
records in both printing variants. BitOperations has an independent second
mathematical check using binary-string rotations and a positive population count;
that mathematical model is an additional oracle, not generated C# evidence.

Selected requests include signed extrema, unsigned high-half values, powers of
two and neighbors, values around 2^53, alternating bits, negative and oversized
rotation counts, native-width wraparound and complete 32-by-32-bit BigMul results.
No expected value is obtained by calling the generated output. The exact ledger
keeps method registration, actual call trace, body hash, member row and semantic
observations separate. The wider dependency scan is not added to these execution
counts.

### Final emitter revision and affected revalidation

The 806-contract results, the first 807/framed-key results and the exact-typed
correction retain separate publication identities. After the per-module recipe
and registration change, the independent BCL reviewer imports the same original
64 MethodDefs again, verifies fresh C03, prints both variants, executes all 3,210
requests against the same native methods and repeats its independent mathematical
checks. All complete records agree. It also joins every observed exact method key
to its MethodDef, implementation body hash and reference-facade declaration.
Sixteen generated conditional sites cover both outcomes in each printing
variant; this does not assert exhaustive path or full input-domain coverage.

The two source fixtures are also executed with this emitter revision: five
generic-context requests and five same-name cross-assembly requests agree in all
three lanes. Shared producer/verifier/consumer/runtime/Contracts identities are
unchanged before and after those runs. Only this increment's affected fixtures
are credited to the new emitter; no historical large corpus is silently moved.

| Final publication | Canonical SHA-256 | Complete native/ordinary/compact output SHA-256 |
|---|---|---|
| Generic source fixture, five requests | `19d57cfedbb61d924f50fd5763eb24fd75519e216b17608ac70b4da572c192aa` | `5acd849dbe3840f608243d63dee2fd437a5b4e11193775e3d369a0082df49c4e` |
| Same-name source fixture, five requests | `67f3c2855cf221f33c07534e999a0e1c19ca3e2aa92ae0bdf605c55825571c6c` | `1d6cdf0b499f85ceaef429f5222297be84292c7557b30287318129ce2cfa8970` |
| BitOperations, twelve methods and 702 requests | `a5e47b64ffaa287fa8c293f84efb2d011253b760174a3ce41f03f780d216f5df` | `c8a352e390be9993a43228601832ecdd1afbe69f7c5fb88197cd5d5bf4064477` |
| Integral scalars, 52 methods and 2,508 requests | `31b28c9e958cef06786d051e25230a9b1233dabad635520b41b084ec880e7d62` | `bfafa1fdb4789b2b3b2438ba77208775a1dd24192271ec524295cae77180c0c8` |

The final shared Contracts binary is
`4ce13a70956f425e6f1a837f7a27c11c2354d647bd594f95b1a663b956ba10c3`;
producer `444f74396ef4e772e049d652d47b84b4ec8fe17adcca20de5f6cfb181fc56dbb`;
verifier `c6c94f3e1ffd05a3c670c9175d67bc9b14704a32da3b1e98af669987dc46fdaa`;
consumer `fb1c93524f4024ea96990042348a01319dca5a9550b9b1fb5cc5e41d42aeb551`.
The emitted runtime hash is
`c0dbbcbdf854d37673ecc7e5665bcc0bf7e75d289c270b1d4a3daa38de88b48a`,
with recipe fingerprint
`acffb5bbc1253c6639a4c92484cb6221482664d9f3a1a8140424883166d2ff49`.

## 5. Retained failures and negative controls

| Failure/control | Actual observation and correction |
|---|---|
| Source cctor identity | First emitted fixture is refused because Reflection's IsConstructor test did not label .cctor correctly. Resolve the actual initializer and mark its exact static-constructor identity; do not weaken the verifier. |
| External same-name owner | A Type header must not acquire local methods/cctor through textual type-name prefixes. Join the actual declaring Type/Module, then validate its public ownership. |
| 64-bit truth zero | Original BitOperations canonical transport is refused for mismatched operand types. Introduce a same-width zero. |
| Primitive method owner | Original 52-method transport is refused because its owner is PrimitiveShape. Add the explicit CoreLib primitive owner mapping. |
| Compatible CLI stack category mistaken for exact C03 type | An authored mutation changes the exported Run return signature from Int32 to Boolean. The original verifier actually accepts it. After explicit producer boundary conversions and exact semantic type checks, the unchanged mutant is refused with `return type`. Its old accepted proof remains identified as a failure. |
| Delimiter key collisions | Two module and two constructed-key collision pairs reproduce; framed encodings distinguish all tested controls. |
| Ambiguous conversion root | A conversion root without its required return discriminator is refused; no arbitrary overload is imported. |

Twenty-three additional C03 structural/semantic mutations are actually refused:
wrong schema, duplicate module/type/method identities, missing body/module,
dangling local type, unknown origin, missing Load/Call effects, damaged method and
field reference-key hashes, wrong method/field generic arity, wrong call result,
omitted argument, incorrect integer payload width/hex, a value used as a load
location, unknown discriminator, foreign generic parameter owner and damaged
method-definition key hash, plus a mismatched per-module semantic hash. Separate
modified-publication/stale-proof and stale-verifier-identity controls are rejected
before JS output. These are named refusal classes, not language
feature coverage.

Six actual PE byte mutations are rejected before accepted canonical publication:
reserved opcode, truncated Int64 operand, entry stack underflow, a branch landing
inside an operand, nil MethodDef and nil FieldDef. The token failures currently
surface the metadata resolver's explicit host exception; normalized product
`KJSIR` diagnostics remain an implementation requirement. A seventh unmodified
valid CLR method with try/catch is refused as the new compiler's EH **profile
gap**, not classified as malformed CLR. Its unchanged native PE actually returns
-1 for a caught zero divisor and 5 for divisor two. These tests do not prove full hostile-PE
verification, custom-modifier decoding or all prefix/EH/lifetime rules.

## 6. Reproduction and integration obligations

1. Materialize the sixteen complete declaration units; use net11.0, LangVersion
   15.0, nullable and deterministic compilation. Record actual public-type count
   and SHA-256. Disable .NET telemetry for these local experiments and disable
   unavailable build servers; the latter is an execution-host constraint.
2. Compile the producer and the separately owned verifier against that same
   assembly. Fix exact source/implementation revisions, selected roots and all
   parameter/return signatures. Emit a new publication directory; never overwrite
   an earlier failing observation and call it a repaired historical artifact.
3. For source fixtures, use actual public Roslyn Emit and retain the same PE for
   native invocation and IL import. For BCL fixtures, import the exact runtime
   implementation MethodDefs. Preserve the declared ordering of stateful requests.
4. Publish public C03 and its exact module/reference closure, independently verify
   it, then let the C03-only static consumer build and Babel-print its JS AST.
   Execute both outputs in fresh runtimes and compare complete typed observations.
   Int64/native64 transport uses exact decimal strings; no JSON Number rounding.
5. Execute the actual negative controls above and the independent reviewer's
   additions. Join source, PE, contracts, canonical bytes, verifier, consumer,
   runtime and generated artifacts by their own hashes. A regenerated source
   publication, exact-PE reimport and replay of existing JS are different gates.
6. Repeat only this increment's actually affected cases after a shared change.
   No historic 8,547-request publication, earlier collection provider or Full Stack
   browser lane is claimed to have been rerun by this new scalar compiler.

The remaining gates include full opcode/prefix/EH/lifetime verification, arbitrary
external loading, constrained/virtual/interface dispatch, complete generic
constraints, all value/reference/layout forms, source-origin/debug fidelity,
canonical optimization and all selected BCL dependencies beyond the executed
scalar subset. The new result establishes a real cross-module public-C03 and
original-managed-IL seam. It does not close the complete research mandate.
