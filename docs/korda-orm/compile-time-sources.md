# Compile-time source inheritance and compiler boundaries

Status: proposed implementation specification for `Korda-Orm-01`. The source
inspection in this document supports the compiler contracts; it does not claim
that the product already contains these adaptations. Product implementation and
cross-platform acceptance remain unauthorized. [Compile-time design](compile-time-design.md)
owns the selected route, [shared contracts](contracts.md) own the interfaces,
[implementation specification](implementation-spec.md) owns
the implementation sequence, and [precompilation coverage](precompile-coverage.md)
owns the SQL-language coverage obligations.

The compiler must provide an ahead-of-time route for essentially the whole
reviewed jOOQ SQL language. A small SELECT probe establishes a transformation
mechanism, not the final language scope. EF's supported LINQ operators, query-root
rules and SQL-pregeneration limits do not define Korda's SQL coverage. The
compile-time frontend and runtime DSL use the same SQL semantics and renderers.

## Pinned sources and maturity

The following versions were inspected on 2026-11-28. Pin a source change, not a
moving branch or a project name.

| Source | Exact baseline | Rights and stability boundary |
| --- | --- | --- |
| EF Core | `v11.0.0`, [`9e685c7a52d1a344d133a3d370e458db97417b3f`](https://github.com/dotnet/efcore/tree/9e685c7a52d1a344d133a3d370e458db97417b3f) | [MIT, .NET Foundation and Contributors](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/LICENSE.txt). Query precompilation APIs carry the `EF9100` experimental marker; their `Internal` namespaces expressly lack public API compatibility guarantees. |
| Roslyn used by the .NET 11.0.100 SDK | Compiler `5.12.0-1.26529.118`; [`e0bd2197e4b99450c257606527b04d451ae92293`](https://github.com/dotnet/roslyn/tree/e0bd2197e4b99450c257606527b04d451ae92293) | [MIT](https://github.com/dotnet/roslyn/blob/e0bd2197e4b99450c257606527b04d451ae92293/License.txt), with [third-party notices](https://github.com/dotnet/roslyn/blob/e0bd2197e4b99450c257606527b04d451ae92293/THIRD-PARTY-NOTICES.txt) reviewed against the components actually shipped. Public syntax, symbol and operation APIs are the reuse surface; compiler internals are evidence, not a new compiler fork. |
| MSBuild used by the .NET 11.0.100 SDK | VMR component [`04f6ca98499000e99aeb73133737f792ed6fdadf`](https://github.com/dotnet/msbuild/tree/04f6ca98499000e99aeb73133737f792ed6fdadf) | The inspected [IBuildEngine4 source](https://github.com/dotnet/msbuild/blob/04f6ca98499000e99aeb73133737f792ed6fdadf/src/Framework/IBuildEngine4.cs) carries the .NET Foundation MIT header. Use the public task API and SDK target hooks; internal teardown source establishes the lifetime boundary, not a dependency on private MSBuild types. |
| ASP.NET Core Request Delegate Generator | `v11.0.0`, [`1def4cdc07dc10fc267136060e3ef5c1a96d4a99`](https://github.com/dotnet/aspnetcore/tree/1def4cdc07dc10fc267136060e3ef5c1a96d4a99) | [MIT](https://github.com/dotnet/aspnetcore/blob/1def4cdc07dc10fc267136060e3ef5c1a96d4a99/LICENSE.txt); inspect the [third-party notices](https://github.com/dotnet/aspnetcore/blob/1def4cdc07dc10fc267136060e3ef5c1a96d4a99/THIRD-PARTY-NOTICES.txt) for any copied supporting source. HTTP binding and endpoint execution are not SQL dependencies. |
| ComputeSharp | `v3.2.0`, [`9a7c9e0c755bf68447f7293e5729547750fe6be3`](https://github.com/Sergio0694/ComputeSharp/tree/9a7c9e0c755bf68447f7293e5729547750fe6be3) | [MIT, Sergio Pedri](https://github.com/Sergio0694/ComputeSharp/blob/9a7c9e0c755bf68447f7293e5729547750fe6be3/LICENSE). Reuse concerns its compiler organization and reviewed source algorithms; GPU runtimes, native compilers and HLSL semantics are outside the dependency closure. |

The official [NuGet version index](https://api.nuget.org/v3-flatcontainer/microsoft.entityframeworkcore/index.json)
and remote Git tag both confirmed EF 11.0.0. GitHub's `releases/latest` selected
an older major's servicing release during this inspection; that endpoint is not
the version-selection rule. EF's own
[dependency file](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/eng/Versions.props)
uses Roslyn 5.9.0. That is distinct from the compiler shipped in the SDK.
The SDK compiler reports VMR revision
`297acf930fb0f5c07fd4e51d78e521b4ad2e5d1f`; its
[source manifest](https://github.com/dotnet/dotnet/blob/297acf930fb0f5c07fd4e51d78e521b4ad2e5d1f/src/source-manifest.json)
maps the Roslyn component to the commit above. Do not use the VMR revision as
though it were a commit in `dotnet/roslyn`.

The pinned Roslyn
[interceptors design](https://github.com/dotnet/roslyn/blob/e0bd2197e4b99450c257606527b04d451ae92293/docs/features/interceptors.md)
records stable interceptor support from the .NET 9.0.2xx SDK onward. This does not
remove EF's separate experimental designation. Older C# 12 preview documentation
must not be used to label the current compiler feature or EF subsystem
interchangeably.

## What is inherited

The classifications below have precise meanings. **Direct API reuse** calls an
unmodified supported library. **Source adaptation** starts from identified
upstream source and retains its relevant algorithm, attribution and regression
cases while replacing the domain dependencies. **Algorithm inheritance** keeps
the reviewed algorithm but changes its representation. **Mechanism inheritance**
keeps the build or compiler arrangement. **Reference only** establishes a limit
or informs a decision. These are future implementation obligations, not claims
that reading a file already incorporated its code.

| Upstream implementation | Inheritance and Korda seam | Deliberately excluded coupling |
| --- | --- | --- |
| EF [`QueryLocator.Initialize`, `LocateQueries`, `VisitInvocationExpression`, `ProcessQueryCandidate`](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/src/EFCore.Design/Query/Internal/QueryLocator.cs) | Source adaptation: cheap terminal-name filtering followed by semantic method identity; one semantic model per syntax tree; source-local candidate diagnostics. Replace terminal inventory and root checks with the operation catalog. | `DbContext`, `DbSet`, `Queryable`, `Enumerable` and EF-specific terminal recognition. Its backward receiver walk alone does not cover nested eager DSL arguments. |
| EF [`CSharpToLinqTranslator.Translate`, `VisitInvocationExpression`, `VisitIdentifierName`](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/src/EFCore.Design/Query/Internal/CSharpToLinqTranslator.cs) | Source/algorithm adaptation: Roslyn data-flow discovery, overload and type resolution, expected-argument type handling, explicit rejection of unclassified syntax. Korda lowers an already bound operation to the shared SQL model. | LINQ `Expression` construction, real `DbContext` substitution, `FakeFieldInfo`, loading anonymous CLR types and reflection-based method matching. Do not rebuild these to manufacture a LINQ input. |
| EF [`ExpressionTreeFuncletizer.ResetPathCalculation`, `CalculatePathsToEvaluatableRoots`, `ProcessEvaluatableRoot`, `State`, `PathNode`](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/src/EFCore/Query/Internal/ExpressionTreeFuncletizer.cs) | Algorithm inheritance: classify children before parents; distinguish domain structure from runtime values; record an extraction plan separately from the values; use one deterministic traversal for parameter layout and extraction. Korda records typed evaluation occurrences and operation boundaries. | EF model/evaluatability filters, client evaluation through `Expression.Compile`, closure reflection, equality-based merging of evaluated fragments and `Dictionary<string, object?>`. Distinct eager C# occurrences cannot be merged because their syntax looks equal. |
| EF [`QueryCompiler.ExecuteCore`, `CreateCompiledQuery`, `PrecompileQuery`](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/src/EFCore/Query/Internal/QueryCompiler.cs) | Reference and mechanism inheritance: separate build-time compilation from runtime cache population; emit execution artifacts before Native AOT. | EF query cache, model, provider compilation services and executable expression trees. A warmed runtime cache is not compile-time SQL generation. |
| EF [`PrecompiledQueryCodeGenerator.ProcessSyntaxTree`, `GenerateOperatorInterceptorsRecursively`, `GenerateOperatorInterceptor`](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/src/EFCore.Design/Query/Internal/PrecompiledQueryCodeGenerator.cs) | Source/mechanism adaptation for the reviewed interceptor candidate: bind every replaced call, preserve signature identity, generate an operator-specific replacement, and connect the final operation to generated execution. | Query-pipeline reflection, LINQ executor generation, `IQueryable` signatures, EF async adapters and runtime interpreted capture extraction. The whole-query C# rewrite uses Roslyn APIs; it is not an existing EF code path. |
| EF [`PrecompiledQueryContext<T>`](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/src/EFCore/Query/Internal/PrecompiledQueryContext.cs) | Mechanism reference: a replacement can carry already evaluated state through compatible intermediate API return types. | A reusable `IQueryable<T>` implementation is specific to EF's surface. A sealed Korda condition/query wrapper does not acquire this carrier capability automatically. |
| EF [`RelationalShapedQueryCompilingExpressionVisitor.CreateRelationalCommandResolverExpression`](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/src/EFCore.Relational/Query/RelationalShapedQueryCompilingExpressionVisitor.cs) | Reference: distinguish precompiled executor from genuinely pregenerated SQL, and account for bounded SQL variants explicitly. | EF null-compensation, a limit of three nullable parameters, and silent return to relational command-cache processing are not Korda coverage rules. |
| EF [`DbContextOperations.PrecompileQueries`](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/src/EFCore.Design/Design/Internal/DbContextOperations.cs), [`OptimizeDbContext`](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/src/EFCore.Tasks/Tasks/OptimizeDbContext.cs), [`OperationTaskBase`](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/src/EFCore.Tasks/Tasks/Internal/OperationTaskBase.cs) | Source/mechanism adaptation: ordinary MSBuild entry, out-of-process .NET host, resolved compilation inputs, reported source diagnostics and generated output inventory. | Application startup, EF context factories, design services, provider discovery and copying all application dependencies into the compiler host. |
| EF [`Microsoft.EntityFrameworkCore.Tasks.targets`](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/src/EFCore.Tasks/buildTransitive/Microsoft.EntityFrameworkCore.Tasks.targets) and [props](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/src/EFCore.Tasks/buildTransitive/Microsoft.EntityFrameworkCore.Tasks.props) | Mechanism/source adaptation: recursion guard, stale-output invalidation, generated-source inventory, clean handling, per-project invocation and final compilation. | EF property names, the need to instantiate an already compiled application context, and EF's model-generation stage coupling. |
| Roslyn [`SemanticModel`, `IInvocationOperation`, `IArgumentOperation`, conversion operations](https://github.com/dotnet/roslyn/blob/e0bd2197e4b99450c257606527b04d451ae92293/src/Compilers/Core/Portable/Operations/OperationInterfaces.xml) | Direct API reuse: compiler-bound method/receiver/argument identity, evaluation order, parameter mapping, conversions, constants and source locations. | No string-based approximation of overload resolution or general-purpose C# evaluator. |
| Roslyn [`CSharpSyntaxRewriter`](https://github.com/dotnet/roslyn/blob/e0bd2197e4b99450c257606527b04d451ae92293/src/Compilers/CSharp/Portable/Syntax/CSharpSyntaxRewriter.cs) | Direct API reuse for physical replacement of approved query expressions in intermediate compiler input, preserving the original source files. | The visitor does not prove semantic equivalence, run a build or make an ordinary source generator capable of rewriting its input compilation. |
| Roslyn [`GetInterceptableLocation`, `GetInterceptsLocationAttributeSyntax`, `GetInterceptorMethod`](https://github.com/dotnet/roslyn/blob/e0bd2197e4b99450c257606527b04d451ae92293/src/Compilers/CSharp/Portable/CSharpExtensions.cs) and [`LocalRewriter.InterceptCallAndAdjustArguments`](https://github.com/dotnet/roslyn/blob/e0bd2197e4b99450c257606527b04d451ae92293/src/Compilers/CSharp/Portable/Lowering/LocalRewriter/LocalRewriter_Call.cs) | Public APIs are directly reusable for interceptors. Lowering source establishes exactly which original evaluations survive replacement. | Do not copy compiler internals, invent location encodings or assume one terminal interceptor removes its receiver/argument construction. |
| ASP.NET RDG [`RequestDelegateGenerator.Initialize`](https://github.com/dotnet/aspnetcore/blob/1def4cdc07dc10fc267136060e3ef5c1a96d4a99/src/Http/Http.Extensions/gen/Microsoft.AspNetCore.Http.RequestDelegateGenerator/RequestDelegateGenerator.cs), [`InvocationOperationExtensions`](https://github.com/dotnet/aspnetcore/blob/1def4cdc07dc10fc267136060e3ef5c1a96d4a99/src/Http/Http.Extensions/gen/Microsoft.AspNetCore.Http.RequestDelegateGenerator/StaticRouteHandlerModel/InvocationOperationExtensions.cs) | Source/algorithm adaptation: syntax filter, verified assembly/type/method identity, accurate metadata required before optimization, per-item immutable semantic models, diagnostic separation and equivalent generated-definition grouping. | HTTP route semantics and runtime fallback implementation. RDG's fallback is evidence for explicit classification, not permission to label an uncompiled SQL query optimized. |
| ComputeSharp [`HlslSourceRewriter`](https://github.com/Sergio0694/ComputeSharp/blob/9a7c9e0c755bf68447f7293e5729547750fe6be3/src/ComputeSharp.SourceGeneration.Hlsl/SyntaxRewriters/HlslSourceRewriter.cs), [`HlslKnownMethods`](https://github.com/Sergio0694/ComputeSharp/blob/9a7c9e0c755bf68447f7293e5729547750fe6be3/src/ComputeSharp.SourceGeneration.Hlsl/Mappings/HlslKnownMethods.cs) | Algorithm/mechanism inheritance: semantic-model-backed restricted-language transformation, known-operation tables, overload-sensitive mapping, extension partitions and explicit diagnostics. | HLSL output, GPU constraints and reflection-based discovery of its own intrinsic classes. Its descriptor generator does not prove an existing whole-C# compilation-input rewrite mechanism. |

The SQL operation catalog, schema descriptor interpretation, jOOQ semantic
construction, typed parameter packets, Dapper.AOT bridge and supported C# query
contexts are Korda domain adapters. They must have concrete tests and reviewed
contracts; neither EF nor Roslyn supplies them as a public plug-in API.

## What EF actually performs

### Query discovery and build-time conversion

`QueryLocator` first recognizes plausible terminating method names without
querying every invocation's semantic model. It then verifies the declaring type
of the actual method. Its final receiver walk recognizes a context or a context
property; a local query variable is diagnosed as dynamic. Some root checks and
non-extension spellings remain explicit TODOs. Reusing this optimization pattern
does not mean carrying those root restrictions into a SQL-first API.

`CSharpToLinqTranslator.Translate` obtains variables flowing into the expression
through Roslyn data-flow analysis. It resolves the real overload, constructs a
LINQ tree, substitutes a real user context and represents unavailable captures
using fake closure fields. `FakeFieldInfo.GetValue` returns dummy values. The
generator then interprets the penultimate operator chain to obtain the query
expression, removes or normalizes the terminal operation and invokes EF's
`PrecompileQuery` pipeline. These are actual build-time expression execution and
reflection paths, not mere syntax inspection.

Korda must not invoke user constructors, property getters, helper methods,
converters, application startup or database access while discovering SQL shape.
Only compiler constants, generated declarative schema facts and cataloged pure
semantic factories are build-time inputs. A runtime scalar remains a runtime
scalar even when EF might regard the corresponding expression as evaluatable.

### Multi-operation interception and runtime captures

`GenerateOperatorInterceptorsRecursively` traverses from the root toward the
terminal operation. The first replacement creates `PrecompiledQueryContext<T>`;
later replacements receive and forward it. A projection changing the element
type calls `ToType<T2>`. The carrier implements `IOrderedQueryable<T>` so that its
value remains assignment-compatible with the original methods. The final
interceptor invokes the generated executor and applies the terminal collection
operation. Async collection materialization can allocate a separate adapter.

The compiler still evaluates each original receiver and argument before calling
the interceptor. EF exploits this: each operator interceptor extracts its own
runtime parameter values. `ResetPathCalculation` and
`CalculatePathsToEvaluatableRoots` keep parameter naming aligned with the query
pipeline. A non-lambda parameter, such as `Skip`, is received directly. A captured
lambda is still received as an expression tree; generated code follows the
recorded expression path and invokes an interpreted `Expression.Lambda` to obtain
an `object` value for the query-context dictionary.

Consequently, EF's implementation does **not** establish zero expression-tree
construction, zero boxing, zero dictionaries or zero carrier allocations for
Korda. Its value is the proven separation of static compilation, per-operation
runtime extraction and terminal execution. Korda's eager scalar arguments permit
direct typed transfer without that expression interpreter.

For a SQL DSL, traversal must include both the receiver chain and nested
domain-valued arguments: comparisons, arithmetic, projection constructors, sort
expressions, CASE branches, windows, subqueries and CTEs. Replacing only
`ToListAsync`, or only the outer `Select`/`Where` chain, leaves nested construction
running. Every removed invocation needs a classified semantic operation and an
evaluation/validation contract.

### Executor precompilation is not necessarily SQL pregeneration

`QueryCompiler.ExecuteCore` extracts parameters and uses a runtime compiled-query
cache; a cache miss requires dynamic code unless the query was precompiled.
`PrecompileQuery` instead returns a query-executor expression for generated code.
The relational pipeline separately decides whether to pregenerate SQL.

At the pinned commit, `MaxNullableParametersForPregeneratedSql` defaults to three.
More nullable parameters, or an uncacheable value-dependent SQL form, retain
`RelationalCommandCache` processing. The upstream
[pregeneration tests](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/test/EFCore.Relational.Specification.Tests/Query/PrecompiledSqlPregenerationQueryRelationalTestBase.cs)
explicitly exercise this distinction. Korda must separately report fixed SQL,
bounded variants and runtime rendering. It must not inherit
EF's three-parameter threshold or import LINQ null compensation into jOOQ SQL
semantics.

## C# semantic seam: occurrences, conversions and operation boundaries

Roslyn's `IInvocationOperation` declares the traversal order as receiver followed
by arguments. Its `Arguments` collection is in **evaluation order**.
`IArgumentOperation.Parameter` identifies the destination parameter; its ordinal
is an assignment/layout fact, not the order in which named arguments execute.
Record `ArgumentKind`, destination type, `RefKind`, checked context and the
`IConversionOperation` nodes inside `Value`, including `OperatorMethod` and
`IsChecked`; use `SemanticModel.GetConversion` where a syntax conversion needs
confirmation. `IArgumentOperation.InConversion` and `OutConversion` are documented
as applying to Visual Basic reference arguments. They may be retained as audit
facts, but are not the authority for C# scalar conversions and must not replace
inspection of `Value`.

The expanded-params representation needs a separate branch. Roslyn supplies one
`ParamArray` argument with a synthesized array/initializer, or one `ParamCollection`
argument with a collection-expression operation. That argument can be implicit
and have the whole invocation as its syntax. Match the initializer/collection
elements back to their original argument syntax and element conversions. Preserve
construct arguments, custom collection-builder calls and spreads. The selected
version elides only proven compiler-expanded T[] containers; ParamCollection and
explicit array/collection arguments remain their original expressions. In a variadic scalar
call, evaluate all original elements before a snapshot that originally runs
inside the receiving method; nested DSL operations still capture at their own
inner boundaries. The direct Roslyn probe confirmed both aggregate shapes and
the narrower syntax for a checked element. Multi-value operations use a typed
evaluation-group helper: evaluate original arguments/conversions first, then run
the operation's capture sequence inside that helper and return its readonly
token result. The same rule applies to ordinary Between(lower, upper); params
syntax is not the only way to create this boundary.

The parameter planner must use this procedure:

1. Bind the candidate against the resolved compilation. Match exact method
   identity, containing assembly/type, generic construction and receiver kind to
   the operation catalog. A familiar spelling is insufficient.
2. Traverse the bound receiver and explicit argument operations in evaluation
   order. Recurse into cataloged domain operations; preserve each runtime scalar
   expression as a distinct evaluation occurrence. Record parameter ordinal
   separately so named arguments cannot reorder side effects.
   Copy its complete original `ArgumentSyntax.Expression`, matched to the bound
   argument by source containment. An operation's narrower syntax can omit an
   enclosing `checked(...)` expression. Do not skip an argument merely because
   `IsImplicit` is true; conversion binding can have that flag. Distinguish
   defaulted arguments using `ArgumentKind` and the actual source argument.
3. Preserve the original target conversion at that occurrence. Evaluate a user
   conversion once, at runtime. Preserve checked overflow and null behavior.
   Runtime values are never obtained by compiling/interpreting a user expression
   inside the build host.
4. Immediately after an operation's arguments have been evaluated, retain its
   runtime-dependent guards, snapshots and ownership transfers at that same
   operation boundary. Only a guard determined entirely from static inputs may
   be decided during compilation. A guard must not move past later argument
   evaluations, later fluent operators, session acquisition or token acquisition.
5. Assign the resulting typed values to immutable parameter occurrences. Two
   uses of `Next()` or a property getter remain two evaluations. A local variable
   read before and after a mutating call remains two snapshots. Reuse a previously
   captured value only when the original program reuses the same explicit Param,
   already captured token or shared query-node capture identity. A data-flow proof
   must establish reuse of that existing captured slot and snapshot, not merely
   equality or immutability of its raw value. Two Ge(x) calls remain two captures
   even when x is unchanged.
6. Retain branch/short-circuit boundaries. Do not evaluate the unselected arm of
   a conditional value or pre-execute callbacks. Preserve awaiting and exception
   propagation at their original positions. Unsupported C# contexts receive a
   precise diagnostic and the configured runtime path; they do not justify
   dropping the corresponding SQL operation from compiler coverage.
7. Generate execution from the completed packet, preserving the session,
   transaction, cancellation and terminal result type. Rebind transformed source
   and reject any change in the retained expressions' conversions or symbols.

For example, if `Age.Ge(value)` snapshots or validates `value`, then in
`Sql.Select(...).From(...).Where(Age.Ge(value)).Limit(MarkB())` that action must
complete before `MarkB()` runs. Flattening all original scalar expressions into one helper
argument list and snapshotting them afterward violates the original behavior if
the first snapshot throws or observes mutable state. The same rule applies to
collection copying, JSON transport conversion and value-dependent range guards.

The required oracle is an event trace and terminal outcome, not merely equal SQL:
original runtime DSL versus transformed query must record the same user-value,
conversion, snapshot and guard events in the same order, return the same result
or throw the same relevant exception, and stop before the same later events.
Counters for original AST factories, traversal, layout discovery and renderer
must separately remain zero on the fixed compiled path.

## Invocation substitution: evidence and limits

The selected default is physical replacement of approved complete queries in
intermediate C# inputs, followed by ordinary SDK compilation. Multi-operation
interception remains the investigated comparison, not a second shipping compiler
route. The decision uses the source boundaries below and the independent Native
AOT evidence in [compile-time validation](compile-time-validation.md).

| Candidate | Established by upstream source | Korda-specific proof still required |
| --- | --- | --- |
| Ordinary incremental generator alone | Roslyn can add generated trees; RDG demonstrates incremental semantic analysis and diagnostics. | Added SQL or helper methods do not remove existing DSL invocations. A connection to the original call is mandatory. |
| Terminal interceptor | Roslyn substitutes a single bound call after receiver/arguments have been lowered. | It cannot remove preceding or nested AST construction; it is insufficient for the fixed-query guarantee. |
| Complete operation interception | EF demonstrates multiple compatible replacements carrying context through a query. | All eager nested operations, concrete return types, value guards, reentrancy, concurrency and typed state transfer must work. Never use ambient/thread-static mutable capture state or null sentinels whose behavior differs on partially intercepted code. |
| Physical rewrite of approved queries before final compilation | Roslyn provides immutable syntax replacement and semantic analysis; EF demonstrates the separate generation/recompilation build mechanism; ComputeSharp demonstrates restricted domain transformation. | Korda owns the whole-query lowering, intermediate compile-input substitution, fidelity checks and build integration. Neither EF nor ComputeSharp is claimed to ship this exact C# rewrite route. |
| Explicit generated entry point | Ordinary generated C# can execute a typed fixed query without DSL construction. | It is a useful deliberate API where selected, but merely emitting it without connecting normal Fluent calls does not meet transparent compilation. |

The interceptor implementation imposes additional hard limits. It intercepts
ordinary member method calls, not property reads, constructors, user operators,
delegate invocation or local-function calls. Method return/parameter types and
ref kinds must match. A generic interceptor can represent the sum of enclosing
type and method arities. EF's explicit failure for a generic method on a generic
type is therefore an EF generator limitation, not a C# impossibility. Use
`GetInterceptableLocation` and the compiler's attribute syntax API; do not hand
compute file offsets or content hashes. The compiler diagnoses duplicate or
stale interception locations.

For physical rewriting, the original source remains the semantic and diagnostic
authority. Preserve preprocessor symbols, language version, nullable and checked
contexts, aliases, reference identity, file paths and source mappings. A `#line`
directive alone does not preserve all observable behavior:

- Caller-information arguments, especially `CallerArgumentExpression` on an
  enclosing invocation, can change when its argument text is replaced. Preserve
  the original bound implicit value explicitly or reject that rewrite context.
- Moving code into a generated helper can change accessibility, generic scope,
  ref lifetime and overload binding. Carry only speakable typed values across
  that boundary; retain local expression evaluation in its original scope.
- Queries inside quoted expression trees, unsupported ref/out/unsafe flows or
  unclassified callback bodies need an explicit supported transformation or a
  diagnosed runtime path. Syntax similarity is not such a transformation.
- Metadata roots may be elided only when the generated-schema contract proves
  them pure and immutable. An arbitrary property returning a field or table may
  execute user code and must not be treated as schema metadata by its return type.

These constraints delimit C# hosting forms. They must not become a rationale for
supporting only a small subset of jOOQ SQL nodes.

## Build host and shared semantics

EF's build integration is not an ordinary incremental generator. The pinned
targets attach `_EFPrepareForCompile` to compilation, remove stale generated
inputs when the project changes, and add previously generated files from a saved
inventory for incremental builds. `_EFGenerateFilesAfterBuild` or
`_EFGenerateFilesBeforePublish` invokes `_EFGenerateFiles` in a guarded inner
build. For AOT it first builds reflection-friendly managed output with
`PublishAot=false`, a cleared runtime identifier and `SelfContained=false`.
`OptimizeDbContext` depends on `ResolvePackageAssets`, invokes the design tool,
records generated files, and triggers the final build with the relevant sources.

`DbContextOperations.PrecompileQueries` uses `MSBuildWorkspace`, sets a generation
guard to prevent recursive generation, prefers metadata for referenced projects,
loads the project, obtains its compilation, checks compiler errors, and then
calls the generator. `OperationTaskBase` invokes a separate `dotnet exec` tool
with dependency/runtime configuration. `OptimizeDbContext.CopyBuildHost` handles
the workspace's build-host content. These details explain why copying just a
source generator or a `.targets` filename is insufficient.

Korda adopts the independent managed-host boundary, with these differences:

- The host targets `net11.0` and loads the same version of Korda's pure SQL
  semantics, type system and dialect implementation used by the runtime path.
  These assemblies contain no Roslyn, driver, application-startup or EF services.
  The host's Roslyn/workspace/tool dependencies stay in the private build package.
- Compile-time schema facts come from generated declarative metadata and Roslyn
  symbols. The host never creates an application object to discover schema. An
  ordinary schema/DTO generator must have supplied its declarations to the
  analysis compilation before SQL binding; source-generator outputs cannot be
  assumed visible to a sibling generator without an explicit stage.
- A complete first application build is needed by EF because it instantiates the
  context. Korda does not inherit that requirement automatically. It does require
  resolved references, generated schema declarations and the actual parse and
  compilation options. The build contract must specify those inputs before
  invoking analysis and rendering, and compile the approved outputs afterward.
- The compiler input identity includes target framework, configuration, runtime
  profile, language/nullable/checked options, defines, schema/catalog versions,
  reference identities, semantic-renderer versions and hashes of source inputs.
  Changed referenced metadata or dialect settings invalidate affected templates.
  A timestamp-only cache or a hand-assembled reference list is insufficient.
- No build-time dependency, EF Runtime, LINQ translation layer or Roslyn assembly
  enters the application runtime closure. The precompiled output consists of SQL,
  typed layout/parameter transfer, generated mapping references and execution
  code using the already selected Dapper.AOT Runtime.
- Local `dotnet build` and `dotnet publish` are the entry points. Package build
  assets own recursion guards, per-TFM/RID output separation, generated-input
  inventory, clean/rebuild behavior, deterministic output and source diagnostics.
  GitHub Actions is not a compiler dependency.

The .NET 11.0.100 SDK's `Microsoft.Common.CurrentVersion.targets` places
`_GenerateCompileDependencyCache` before CoreCompile; it hashes `@(Compile)` and
writes `CoreCompileInputs.cache`. Roslyn's `Microsoft.CSharp.Core.targets` includes
that cache and `CustomAdditionalCompileInputs` in CoreCompile's incremental Inputs.
The SDK VMR manifest above pins MSBuild to
`04f6ca98499000e99aeb73133737f792ed6fdadf`. The inspected installed target files are
the authority for this ordering. The preparation hook must precede that cache
target, not just CoreCompile, and publish its mode/input/map state as an additional
compiler input. A host cache hit with old generated-source timestamps otherwise
permits reuse of a binary built with precompilation Off. The native experiment
exposed this failure during same-directory mode switching; the build fixtures
must test both directions without cleaning. This is a Korda build adaptation,
not a behavior guaranteed by copying EF's target names.

Build-output ownership uses the public
[IBuildEngine4 registration contract](https://github.com/dotnet/msbuild/blob/04f6ca98499000e99aeb73133737f792ed6fdadf/src/Framework/IBuildEngine4.cs).
Its Build lifetime is longer than one task or project target. The actual
[RegisteredTaskObjectCacheBase](https://github.com/dotnet/msbuild/blob/04f6ca98499000e99aeb73133737f792ed6fdadf/src/Shared/RegisteredTaskObjectCacheBase.cs)
uses TryAdd without replacing/disposal of a losing registration, and invokes
IDisposable during cache disposal. Both
[InProcNode.HandleShutdown](https://github.com/dotnet/msbuild/blob/04f6ca98499000e99aeb73133737f792ed6fdadf/src/Build/BackEnd/Node/InProcNode.cs)
and
[OutOfProcNode.HandleShutdown](https://github.com/dotnet/msbuild/blob/04f6ca98499000e99aeb73133737f792ed6fdadf/src/Build/BackEnd/Node/OutOfProcNode.cs)
dispose Build objects after engine cleanup;
[BuildManager.EndBuild](https://github.com/dotnet/msbuild/blob/04f6ca98499000e99aeb73133737f792ed6fdadf/src/Build/BackEnd/BuildManager/BuildManager.cs)
waits for pending submissions before node shutdown. Korda holds its exclusive
root file lease through that public lifetime, uses an invocation-specific key,
disables early collection and rejects a conflicting same-root build. An atomic
generation-directory switch alone does not protect later SDK Csc/native outputs.

SDK IncrementalClean is another independent boundary: it removes prior
FileWrites absent from the current set. Retained generation files must stay in
current FileWrites even in Off mode until explicit exclusive Clean. The lock file
itself is never listed or unlinked. Design-time schema analysis also keeps a
separate analyzer-config path from the enabled build's staged None metadata.
These rules are exact in the build contract; they are not implied by the lifetime
of the compiler host process or by a successful cache lookup.

This avoids forcing a modern semantic assembly into a portable analyzer's older
load context or maintaining a second renderer for an analyzer target. The
ordinary mapper generator remains a distinct component with its existing
portable dependency rules; do not silently replace its established Roslyn pin
with the build host's compiler version.

## Upstream tests to adapt and additional acceptance obligations

| Source suite | Concrete inherited cases | Korda-specific extension |
| --- | --- | --- |
| EF [`CSharpToLinqTranslatorTest`](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/test/EFCore.Design.Tests/Query/CSharpToLinqTranslatorTest.cs) | Static/instance/extension spellings, generic methods, methods on generic types, optional/params arguments, arrays, conditionals, interpolation, constructors and unsupported syntax. | Compare original bound method and conversion identity; do not test for a LINQ tree. Include named arguments and explicit cross-assembly catalog symbols. |
| EF [`PrecompiledQueryRelationalTestBase`](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/test/EFCore.Relational.Specification.Tests/Query/PrecompiledQueryRelationalTestBase.cs) | Multiple captures in one/different operators, repeated captures, multiple queries, projection type changes, cancellation, sync/async terminals, DML, set operations, raw SQL, dynamic-query rejection and non-domain lookalikes. | Eager nested argument DAGs; distinct side-effectful occurrences; capture/snapshot/guard ordering; typed DTO and original Dapper.AOT execution. |
| EF [`PrecompiledQueryTestHelpers.FullSourceTest`](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/test/EFCore.Relational.Specification.Tests/TestUtilities/PrecompiledQueryTestHelpers.cs) | Compile original source, generate, compile the resulting source and execute; assert generated text and source-local failures. | Include a real Native AOT executable and database, rather than treating the upstream reflection-loaded managed test harness as Native AOT evidence. |
| EF [SQL pregeneration suite](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/test/EFCore.Relational.Specification.Tests/Query/PrecompiledSqlPregenerationQueryRelationalTestBase.cs) | Nullable/non-null parameter cases, many parameters and proof of whether a runtime command cache remains. | Assert exact route classification and zero runtime rendering for fixed Korda SQL; use jOOQ SQL NULL semantics. |
| Roslyn [`InterceptorsTests`](https://github.com/dotnet/roslyn/blob/e0bd2197e4b99450c257606527b04d451ae92293/src/Compilers/CSharp/Test/Semantic/Semantics/InterceptorsTests.cs) | Signature/ref/nullable constraints, generic arity, caller-information behavior, invalid locations, duplicate interception and source accessibility. | Retain the relevant cases for any interceptor route; add partial-chain rejection and nested-query state isolation. |
| RDG [`CompileTimeIncrementalityTests`](https://github.com/dotnet/aspnetcore/blob/1def4cdc07dc10fc267136060e3ef5c1a96d4a99/src/Http/Http.Extensions/test/RequestDelegateGenerator/CompileTimeIncrementalityTests.cs) and [`GroupWith`](https://github.com/dotnet/aspnetcore/blob/1def4cdc07dc10fc267136060e3ef5c1a96d4a99/src/Shared/RoslynUtils/IncrementalValuesProviderExtensions.cs) | Per-item invalidation, equivalent output grouping and stable incremental models. | SQL identity excludes irrelevant file movement while call-site/source-map identity still changes correctly; one changed schema/dialect invalidates its actual consumers. |

The additional compiler fixtures must cover reentrant/concurrent execution,
exceptions during value extraction and snapshots, cancellation, mutable
collections, custom conversions, checked overflow, nullable receivers,
CallerArgumentExpression, aliased references, multi-target builds, clean builds,
stale outputs, no-op builds and failure recovery. These are implementation gates,
not claims that every upstream test or final SQL family has already been run.

## Attribution, maintenance and future extraction

Follow [the upstream policy](upstream-policy.md). An adapted file records upstream
repository, exact commit/path/symbol, local owner, adaptation category, retained
copyright/license, deliberate semantic differences and linked regression cases.
Keep MIT copyright and license text with distributed copies or substantial
adaptations; inspect the actual dependency closure and applicable third-party
notices. An MIT root license is not a substitute for checking vendored material.
Do not copy entire EF, ASP.NET, Roslyn or ComputeSharp trees into the product to
reuse a few compiler mechanisms.

The maintained adaptation manifest must distinguish source copied/adapted during
implementation from algorithms reimplemented against public Roslyn APIs and from
sources inspected only as evidence. A package-level Roslyn dependency is direct
library reuse, not a claim that Korda maintains Roslyn's internal lowerer. EF
public types under an `Internal` namespace are not a stable extension API.

For each compiler/SDK upgrade, review changed syntax and operation shapes,
conversion behavior, interceptor location/signature rules, generated-source
staging and the .NET target/runtime used by the tool host. Re-run the affected
semantic traces and generation fixtures, then the actual Native AOT consumers.
For a shared semantic/catalog upgrade, run compiler/runtime differential rendering
for every affected node family and dialect. A new DSL overload is incomplete
until its compiler metadata and relevant route tests exist; no second handwritten
SQL translator may bypass this gate.

Reusable future infrastructure is limited to source binding, evaluation-plan
representation, diagnostic/source mapping, deterministic emission, build-input
identity and compiler fixtures. SQL AST, SQL types, jOOQ dialect rules and
Dapper.AOT execution remain ORM-specific. Extract shared infrastructure only
after actual use demonstrates the boundary; this study does not start another
DSL framework or alter React/QML plans.

## Fourth-round transparency, automatic mapping and package composition

The fourth round retains every source pin above. It revisits the actual extension
points rather than reopening the selected SQL/runtime architecture.

| Reviewed primary source | Verified behavior and selected adaptation |
| --- | --- |
| EF Tasks [targets](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/src/EFCore.Tasks/buildTransitive/Microsoft.EntityFrameworkCore.Tasks.targets) and [props](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/src/EFCore.Tasks/buildTransitive/Microsoft.EntityFrameworkCore.Tasks.props) | Actual automatic stage defaults, separate tool invocation and generated-source inventory support build-time integration. Its preliminary application/context build remains EF-specific and is not copied into Korda. |
| ASP.NET RDG [Initialize](https://github.com/dotnet/aspnetcore/blob/1def4cdc07dc10fc267136060e3ef5c1a96d4a99/src/Http/Http.Extensions/gen/Microsoft.AspNetCore.Http.RequestDelegateGenerator/RequestDelegateGenerator.cs) | Syntax-provider semantic projection, separate diagnostics and successful endpoint output are real incremental-generator mechanisms. Korda adds its own explicit normal-optimization-miss versus integrity-error classification; RDG does not establish Korda SQL parity. |
| Dapper.AOT [Initialize/Parse/WriteRowFactory](https://github.com/DapperLib/DapperAOT/blob/0e071bf05e54caecfa98c885b075fa3e247f3ecc/src/Dapper.AOT.Analyzers/CodeAnalysis/DapperInterceptorGenerator.cs), [RowPlan.Create](https://github.com/DapperLib/DapperAOT/blob/0e071bf05e54caecfa98c885b075fa3e247f3ecc/src/Dapper.AOT.Analyzers/CodeAnalysis/Model/RowPlan.cs) and [MemberMap.CreateForResults](https://github.com/DapperLib/DapperAOT/blob/0e071bf05e54caecfa98c885b075fa3e247f3ecc/src/Dapper.AOT.Analyzers/Internal/MemberMap.cs) | The row model starts from the actual result ITypeSymbol, discovers accessible members/construction and distinguishes init/required/get-only/deferred construction. A DTO annotation is not inherently necessary. Korda adapts the discovery/emission algorithms to its exact terminals and stricter declared mapping rules; ordinary SG emits public Runtime factories directly. |
| Dapper.AOT [ParamPlan.AppendShapeLambda](https://github.com/DapperLib/DapperAOT/blob/0e071bf05e54caecfa98c885b075fa3e247f3ecc/src/Dapper.AOT.Analyzers/CodeAnalysis/Model/ParamPlan.cs) and [CommandFactory.Cast](https://github.com/DapperLib/DapperAOT/blob/0e071bf05e54caecfa98c885b075fa3e247f3ecc/src/Dapper.AOT/CommandFactory.cs) | Anonymous-type exemplar/type inference can describe a statically compiled binder without executing a shape factory or inspecting members at runtime. The Raw workstream supplies its independent native proof and exact static dispatcher. |
| NuGet [build assets](https://learn.microsoft.com/nuget/concepts/msbuild-props-and-targets) and [PackageReference asset flow](https://learn.microsoft.com/nuget/consume-packages/package-references-in-project-files) | buildTransitive assets flow through package references; analyzer and PrivateAssets behavior is a separate decision. Provider products publish exact Generators/Precompile dependencies; NuGet imports their common build assets once, and the Generators target explicitly adds one matching analyzer. Provider assets do not manually import those targets again. A PrivateAssets=all producer edge must not accidentally remove the build dependency from its published consumer closure. |

Roslyn syntax/symbol/operation APIs and the original Dapper runtime are direct
library reuse. The row planning and build mechanisms are identified algorithm/source
adaptation inputs; the fourth-round small generator is not represented as a copied
complete upstream emitter. Profile-candidate provenance, frozen-capture replay and
cross-consumer mapping identity are the necessary Korda adapters. None requires
runtime IL generation, CLR member discovery or an EF runtime dependency. MIT and
Apache-2.0 provenance/notice obligations remain those in the existing policy.

### Executed transparent consumer

A reconstructed Linux x64 research package uses the official .NET 11.0.100 SDK,
Roslyn 5.12 host, a netstandard2.0 ordinary SG built against Roslyn 4.14, Dapper.AOT
1.1.0 and Microsoft.Data.Sqlite 11.0.0. One pure semantic/rendering DLL is used by
both the independent compiler process and the runtime. The provider probe nupkg
contains private tools/buildTransitive assets; its consumer references only that
product plus a normal separate Models project. Models contains unannotated public
record and record-struct types. An unannotated source class with init properties
is mapped by the same generator.

Normal build automatically rewrites complete supported query expressions into
intermediate source copies. Normal Native AOT publish produces an ELF executable,
which was actually executed. **Twenty-four native assertions passed** through real
SQLite: fixed and bounded conditional queries, true loop-built dynamic queries,
an opaque query helper, a deliberately unbound legal SQL operation, typed DTOs,
empty results, synchronous/asynchronous Dapper execution and pre-cancellation.
Accepted static/profile hits pass AST-construction fault injection and have zero
query AST/render work. Actual-profile misses reconstruct the shared AST from frozen
tokens, with exactly-once user values/Session evaluation and no second snapshot.
An earlier throwing guard prevents later values and Session evaluation.

The final manifest has **13 compiled sites (12 functional, one cost site)** and
three original-source runtime sites. The one extra cost site does not create an
additional functional assertion. Auto→Off→Auto was exercised in the same obj/bin
directories, executing the native program each time; all 24 assertions passed in
each mode. These repeated runs are one suite, not 72 independent cases. The Off
probe retains an analysis/copy host invocation; the production Off no-host/lease
contract remains an implementation fixture. Ordinary SG mappings remained active.

The Auto manifest identifies the deliberately missing exact
`M:Probe.Query.WhereAgeInclusive(System.Int32)` binding. Its consumer executes
correctly, while the separate completeness check rejects that missing binding and
Require fails compilation. Injecting erroneous generated C# also fails Auto;
there is no catch-to-original-source retry. After removing the injected fault, the
native 24-case suite passes again. These are separate negative results, not native
passes for a broken compiler.

A subsequent automatic build preserved the original source SHA-256, and the native
consumer's dependency manifest contained no Roslyn/compiler/EF/generator runtime
entry. This is a bounded single-provider package/rewrite/generation proof. It does
not execute the complete C07/C08 surface, final package identities, profile
catalogues for every database, full source-local generic-demand propagation,
multi-library equivalent/conflicting registration races, IDE hosts or other OSes.
Those remain the exact implementation fixtures in the corresponding task packets.

Reproduction uses a temporary pure-semantics library, runtime facade, separate
model project, ordinary generator, independent Roslyn host and locally packed
provider product. Pack the product and pure dependency into a local feed; create a
consumer with the product PackageReference and ordinary model reference only.
Run `dotnet build -c Release`, then `dotnet publish -c Release -r linux-x64` with
PublishAot enabled, and execute the resulting program. The research Linux runner
used GCC as the Native AOT linker, disabled SDK telemetry/build servers and used
one MSBuild node for the managed sandbox. These are environment conditions, not
framework precompiler settings required from ordinary product consumers. For the
negative controls use the optional Require policy and a fixture-only output-fault
injection; verify a failing exit plus the specific cause. Rebuild Auto in the same
intermediate directory and execute again. Do not upload the disposable projects,
packages, generated source or logs to either document repository.

### Bounded fourth-round cost evidence

Two separate native processes used the same in-memory SQLite session, fixed SQL,
typed capture validation, strict generated RowFactory and original Dapper runtime.
The control called the direct typed execution adapter; the candidate added the
normal profile-hit dispatch produced from Fluent. Each process pinned one allowed
CPU, warmed each path 2,000 times, then alternated ordering across seven rounds of
10,000 queries. Both returned/materialized the same two rows and included normal
resource cleanup. This is not the final public OrmSession wrapper benchmark.

| Process | Compiled/profile-hit median μs/query | Matched typed-adapter median μs/query | Median ratio | Bytes/query, both paths |
| --- | ---: | ---: | ---: | ---: |
| 1 | 11.142 | 7.103 | 1.569 | 1,528 |
| 2 | 7.270 | 7.391 | 0.984 | 1,528 |

Per-round times varied markedly (approximately 6.5–31.9 μs across the two paths).
The data establishes equal measured allocation in this small case; it does not
establish a reliable time ranking or pass the existing 1.15× product time gate.
The first campaign exceeds that prospective limit and is retained, not discarded
to report a favorable result. No extra allocation was observed (+0 B/op), but the
complete public wrapper, all profile-miss/runtime paths and code-size/compile-time
scaling remain future acceptance. Existing 1.15×/+256 B requirements are unchanged.

### Separate final-bridge visibility probe

The final replay API makes an additional visibility boundary explicit:
SqlSemanticBuilder/SqlNode remain internal, so user-assembly generated replay uses
public Fluent structure operations and the five frozen-value bridge signatures
in compile-time-design. A separate two-assembly probe compiled exactly those five
public signatures in a pure contract/runtime library and called them from an
unrelated consumer, with no InternalsVisibleTo declaration. The .NET 11.0.100
linux-x64 publish used GCC and produced a verified ELF Native AOT executable;
RuntimeFeature.IsDynamicCodeSupported was false. It passed **21 assertions**,
separate from the 24 normal-package assertions above.

The checks covered one snapshot for the same frozen token across scalar, list and
Limit/Offset reuse; reuse of one source field preserving its SlotId; a separately
constructed source field receiving a new SlotId; immutable pagination; both empty
In/NotIn shapes remaining present; a default list remaining invalid; invalid
tokens; defensive negative/null pagination validation; and the original negative
guard suppressing a later source action. A separate compile-negative consumer
attempted to name SqlNode and SqlSemanticBuilder and failed with CS0122 for both.
The positive consumer therefore does not rely on friendship or public AST types.

This is a bounded signature/behavior slice with a small internal model and test
observation helpers, not the final C07 implementation or a complete renderer.
Production cross-assembly contract identity, frozen-cell merging, every
ReplayRecipeId and per-family replay SQL/layout/error-order fixtures remain
mandatory implementation acceptance. The two probe suites are not a claim of
45 full-product assertions.
