# Natural Raw SQL over the shared mature execution runtime

Version: **0.4.0 proposed**; ORM-C04/C05/C09. This is the fourth-round
implementation specification. It supplements the explicit
`SqlTemplates.Declare<T>` surface without replacing it or changing the reviewed
jOOQ language denominator. Product implementation remains unauthorized.

## 1. Selected outcome

Ordinary code has a direct path:

```csharp
var users = await session.QueryAsync<UserDto>(
    "SELECT id, name FROM users WHERE age >= @age", new { age },
    cancellationToken: cancellationToken);
```

The normal incremental generator discovers the **actual static argument type**
and closed result type at the resolved Korda call. It emits parameter capture and
the same Dapper.AOT `RowFactory<T>` infrastructure used by Fluent. It does not
require an interceptor, source transformation, `[DbRow]` on an ordinary accessible
DTO, a profile file, a hand-authored layout, or runtime member inspection. The
Fluent optimization host may be Off without disabling this mapping generation.
Installed provider products bring the generator through the automatic asset
contract in [generation integration](generation-integration.md).

Constant text, a finite text choice and genuinely runtime text use the same
execution path. SQL is already text; it is not converted into a Fluent AST and
does not require a SQL parser. Fixed argument and DTO shapes can be generated
even when no possible SQL string is known at build time. SQL syntax, referenced
database objects and actual returned columns are not proved merely because a
string is constant.

`Query<T>`/`QueryAsync<T>` return the first rowset through the retained Dapper.AOT
buffered executor. Additional statements retain the driver's effects and the
upstream command's remaining-result handling; this API does not map additional
rowsets or promise single-statement text. Applications that need their results
use the explicit multiple-result surface. No string-based statement counter is
added to guess that boundary.

## 2. Fixed sources and inheritance

| Source at immutable revision | Actual mechanism | Korda use and boundary |
| --- | --- | --- |
| Dapper.AOT 1.1.0, [`ParamPlan.Create`/`AppendShapeLambda`](https://github.com/DapperLib/DapperAOT/blob/0e071bf05e54caecfa98c885b075fa3e247f3ecc/src/Dapper.AOT.Analyzers/CodeAnalysis/Model/ParamPlan.cs) and [`WriteArgs`](https://github.com/DapperLib/DapperAOT/blob/0e071bf05e54caecfa98c885b075fa3e247f3ecc/src/Dapper.AOT.Analyzers/CodeAnalysis/DapperInterceptorGenerator.cs) | Compile-time member/DbType plans, anonymous-type shape witnesses and directly emitted member reads | Source/algorithm adaptation into the normal Korda generator. Do not depend on the upstream analyzer's internal classes or pretend a Korda method is `SqlMapper`. |
| Same pin, [`CommandFactory.Cast<T>` and `CommandFactory<T>`](https://github.com/DapperLib/DapperAOT/blob/0e071bf05e54caecfa98c885b075fa3e247f3ecc/src/Dapper.AOT/CommandFactory.cs) | A shape lambda supplies generic inference without being invoked; public command construction/binding hooks | Retain the unchanged runtime package. The small raw adapter consumes frozen typed cells through the shared writer and early-initialization cleanup. |
| Same pin, [`RowFactory<T>`](https://github.com/DapperLib/DapperAOT/blob/0e071bf05e54caecfa98c885b075fa3e247f3ecc/src/Dapper.AOT/RowFactory.cs) and generated row plans | Public tokenization/typed-read seam; runtime owns row loops and token storage | Generate a Raw binding mode for the existing mapping. Korda specifies strict aliases, duplicate/missing-member checks and closed codecs. The runtime skips tokenization for an empty rowset. |
| Dapper 2.1.100, [`DynamicParameters.AddParameters`](https://github.com/DapperLib/Dapper/blob/188094784256da61d7a37c43ea54c64213c2ce7c/Dapper/DynamicParameters.cs) and [`SqlMapper.PackListParameters`](https://github.com/DapperLib/Dapper/blob/188094784256da61d7a37c43ea54c64213c2ce7c/Dapper/SqlMapper.cs) | Explicit bags can bind values; object templates can reach runtime IL generation; list expansion rewrites text using regular expressions | Preserve the prior controlled-bag alternative, not the default Raw implementation. Do not accept arbitrary `DynamicParameters(object)` or copy regex expansion as a SQL-aware substitution algorithm. |
| Npgsql 11.0.0, [`SqlQueryParser.ParseRawQuery`](https://github.com/npgsql/npgsql/blob/4d174200ed48e3e3ab16419dbf84dd655da59de6/src/Npgsql/SqlQueryParser.cs) | Driver-owned named-to-positional handling, repeated names, comments, quoted strings/identifiers, dollar quoting and legacy multi-statement text | Direct provider reuse. Korda supplies typed parameters and original text; it does not call this internal parser or create a second parser. |
| Microsoft.Data.Sqlite 11.0.0, [`SqliteParameter.Bind`/`FindPrefixedParameter`](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/src/Microsoft.Data.Sqlite.Core/SqliteParameter.cs) and [`SqliteCommand`](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/src/Microsoft.Data.Sqlite.Core/SqliteCommand.cs) | Native SQLite parameter-index lookup; nonempty parameter names; driver async methods check pre-cancellation then execute synchronously | Direct provider reuse. Native SQLite syntax support is not automatically Microsoft.Data.Sqlite API support; do not promise asynchronous I/O or in-flight cancellation. |
| MySqlConnector 3.0.0, [`SqlParser`](https://github.com/mysql-net/MySqlConnector/blob/95875a195369f0dd804f63ded2f95da3fed59ec2/src/MySqlConnector/Core/SqlParser.cs) and [`StatementPreparer`](https://github.com/mysql-net/MySqlConnector/blob/95875a195369f0dd804f63ded2f95da3fed59ec2/src/MySqlConnector/Core/StatementPreparer.cs) | Driver-owned quotes/comments/parameter token handling; named/positional binding; explicit user-variable and command-type rules | Direct provider reuse. Preserve the fixed text-transport setting and `CanPrepare=false`; Korda does not append values to SQL. |

Dapper/Dapper.AOT are Apache-2.0 at these pins; Npgsql uses the PostgreSQL
license, Microsoft.Data.Sqlite/EF Core and MySqlConnector use MIT. Retain the
specific copyright/notice inventory under [upstream policy](upstream-policy.md).
The Dapper name/logo are not Korda branding. A source adaptation must carry its
attribution; a source-reading citation does not claim implementation reuse.

`CommandFactory.Include` is a lightweight substring test, not a SQL lexer. It
does not establish whether a token occurs in a comment or literal. Korda's raw
binder therefore does not use it to change SQL or infer which values exist.

## 3. Public and generated-code surface

All execution types below are in `Korda.Orm.Execution`; `SqlType<T>` is the
existing pure Korda type. This is the signature inventory; the ordered algorithms
below specify the bodies. Raw code is an independent module inside the existing shared Execution
product. It adds no ninth public package and no reference from pure Language to
Execution, a driver, Roslyn or a runtime compiler.

```csharp
public static class RawExecutionExtensions
{
    public static List<T> Query<T>(this OrmSession session, string sql,
        object? parameters = null, CommandOptions? options = null);
    public static Task<List<T>> QueryAsync<T>(this OrmSession session, string sql,
        object? parameters = null, CommandOptions? options = null,
        CancellationToken cancellationToken = default);
    public static IEnumerable<T> Stream<T>(this OrmSession session, string sql,
        object? parameters = null, CommandOptions? options = null);
    public static IAsyncEnumerable<T> StreamAsync<T>(this OrmSession session,
        string sql, object? parameters = null, CommandOptions? options = null,
        CancellationToken cancellationToken = default);
    public static T QueryFirst<T>(this OrmSession session, string sql,
        object? parameters = null, CommandOptions? options = null);
    public static T? QueryFirstOrDefault<T>(this OrmSession session, string sql,
        object? parameters = null, CommandOptions? options = null);
    public static T QuerySingle<T>(this OrmSession session, string sql,
        object? parameters = null, CommandOptions? options = null);
    public static T? QuerySingleOrDefault<T>(this OrmSession session, string sql,
        object? parameters = null, CommandOptions? options = null);
    public static Task<T> QueryFirstAsync<T>(this OrmSession session, string sql,
        object? parameters = null, CommandOptions? options = null,
        CancellationToken cancellationToken = default);
    public static Task<T?> QueryFirstOrDefaultAsync<T>(this OrmSession session,
        string sql, object? parameters = null, CommandOptions? options = null,
        CancellationToken cancellationToken = default);
    public static Task<T> QuerySingleAsync<T>(this OrmSession session, string sql,
        object? parameters = null, CommandOptions? options = null,
        CancellationToken cancellationToken = default);
    public static Task<T?> QuerySingleOrDefaultAsync<T>(this OrmSession session,
        string sql, object? parameters = null, CommandOptions? options = null,
        CancellationToken cancellationToken = default);
    public static T? ExecuteScalar<T>(this OrmSession session, string sql,
        object? parameters = null, CommandOptions? options = null);
    public static Task<T?> ExecuteScalarAsync<T>(this OrmSession session, string sql,
        object? parameters = null, CommandOptions? options = null,
        CancellationToken cancellationToken = default);
    public static int Execute(this OrmSession session, string sql,
        object? parameters = null, CommandOptions? options = null);
    public static Task<int> ExecuteAsync(this OrmSession session, string sql,
        object? parameters = null, CommandOptions? options = null,
        CancellationToken cancellationToken = default);
    public static ExecutionCommand Command(this OrmSession session, string sql,
        object? parameters = null, CommandOptions? options = null);
    public static ExecutionCommand Procedure(this OrmSession session, string name,
        RawParameters? parameters = null, CommandOptions? options = null);
    public static ResultReader QueryMultiple(this OrmSession session, string sql,
        object? parameters = null, CommandOptions? options = null);
    public static Task<ResultReader> QueryMultipleAsync(this OrmSession session,
        string sql, object? parameters = null, CommandOptions? options = null,
        CancellationToken cancellationToken = default);
    public static (List<T1>, List<T2>) QueryMultiple<T1, T2>(this OrmSession session,
        string sql, object? parameters = null, CommandOptions? options = null);
    public static (List<T1>, List<T2>, List<T3>) QueryMultiple<T1, T2, T3>(
        this OrmSession session, string sql, object? parameters = null,
        CommandOptions? options = null);
    public static Task<(List<T1>, List<T2>)> QueryMultipleAsync<T1, T2>(
        this OrmSession session, string sql, object? parameters = null,
        CommandOptions? options = null, CancellationToken cancellationToken = default);
    public static Task<(List<T1>, List<T2>, List<T3>)> QueryMultipleAsync<T1, T2, T3>(
        this OrmSession session, string sql, object? parameters = null,
        CommandOptions? options = null, CancellationToken cancellationToken = default);
}

public sealed class RawParameters
{
    public static RawParameters Empty { get; }
    public RawParameters With<T>(string name, SqlType<T> type, T value);
    public RawParameters WithPosition<T>(int oneBasedOrdinal,
        SqlType<T> type, T value);
    public RawParameters WithOutput<T>(string name, SqlType<T> type,
        OutputValue<T> destination);
    public RawParameters WithInputOutput<T>(string name, SqlType<T> type,
        T input, OutputValue<T> destination);
    public static RawParameters Build(Action<RawParameterBuilder> add);
}

public sealed class RawParameterBuilder
{
    public void Add<T>(string name, SqlType<T> type, T value);
    public void AddPosition<T>(int oneBasedOrdinal, SqlType<T> type, T value);
    public void AddOutput<T>(string name, SqlType<T> type,
        OutputValue<T> destination);
    public void AddInputOutput<T>(string name, SqlType<T> type, T input,
        OutputValue<T> destination);
}

public static class RawParameterBindings
{
    public static void RegisterGenerated<TArgs>(string bindingIdentity,
        Func<TArgs> typeWitness, Func<TArgs, RawParameters> capture);
}

[AttributeUsage(AttributeTargets.Assembly, AllowMultiple = true)]
public sealed class CompiledRawBindingsAttribute : Attribute
{
    public CompiledRawBindingsAttribute(Type registrarType,
        string inventoryIdentity);
    public Type RegistrarType { get; }
    public string InventoryIdentity { get; }
}

// Members added to existing types, not parallel mapping/provider registries:
// CompiledMapping<T>:
// public abstract Dapper.RowFactory<T> BindRaw(ProviderServices services);
// ProviderServices:
// public abstract Func<DbDataReader, int, T> BindRawReader<T>(
//     DbDataReader reader, int ordinal, RowMember member);
// public abstract Func<DbDataReader, int, DynamicCell> BindRawDynamicReader(
//     DbDataReader reader, int ordinal);
```

`QueryFirst`, `QueryFirstOrDefault`, `QuerySingle`, `QuerySingleOrDefault` and
`ExecuteScalar`, with corresponding Async forms, have the same sql/parameters/
options/cancellation arguments and the C09 cardinality/scalar policy in
[execution extensions](execution-batch-results.md). `QueryMultipleAsync<T1,T2>`
and its sync/two-/three-result forms are convenience forwarding calls to
`session.Command(...).QueryMultiple...`; they must call exact-arity completion.
They do not implement another grid or mapping layer.

Procedure fixes CommandType.StoredProcedure; it never guesses a procedure from
the SQL text. The extension lives in Execution/Raw; omitted/null parameters mean
RawParameters.Empty. Core does not reference the Raw leaf and sees only its shared
ExecutionCommand/IExecutionArguments. Its typed output and completion rules are C09. Korda adds no routine
metadata discovery, but the selected mature driver may query metadata as part of
its stored-procedure implementation; no zero-extra-roundtrip claim follows.

The low-level explicit `SqlTemplates.Declare<T>`/manual mapping path is retained.
A generator-free advanced consumer may use a `RawParameters` bag and an explicit
static mapping through the existing manual execution overloads. Dynamic runtime
parameter count does not require an anonymous CLR type or runtime code generation.

## 4. Automatic parameters without intercepting the call

### Discovery and anonymous-type identity

Recognize resolved Korda terminal and `Command`/Batch entry symbols, including
their normal generic constructions; a matching method name on another type is
irrelevant. Read the parameter expression's type **before conversion to object**.
An `object` local of unknown provenance is not assumed to have a discoverable
shape. Do not follow arbitrary business code to execute a factory at build time.

For a public named type, emit a typed capture function. For an anonymous type,
emit a static shape lambda, such as `static () => new { age = default(int) }`,
and a capture lambda whose parameter type is inferred from that witness. The
witness is never invoked. Its property names, order and closed CLR types must
exactly match the source anonymous type in the same compilation. This follows
the pinned Dapper.AOT shape-cast mechanism without requiring an interceptor.

The normal generated registration stores a statically constructed binder under
`typeof(TArgs).TypeHandle`. The public object overload dispatches by the exact
`parameters.GetType().TypeHandle`, then calls a pre-generated typed cast/capture
delegate. This is a closed static table, **not** member discovery: no GetProperties,
PropertyInfo, assembly scanning, dynamic generic construction, Expression.Compile
or Reflection.Emit is permitted. No missing entry is created by reflecting over
the object. `null` selects Empty, and `RawParameters` selects the explicit bag.

The registration table contains only declared/generated binders; it is not a
SQL-text cache and does not grow for new SQL strings or request values. Identical
registrations of the same closed type and full binding identity are idempotent;
different identities for that type fail KORM-RAW-003. Validate identity and
delegates without invoking the witness/capture during registration. A dictionary
update must not silently replace a registered delegate. An application that loads
additional known assemblies has additional explicit static registrations; arbitrary
assembly unloading/plugin type discovery is not introduced by this task.

Binding identity is the lowercase 64-hex SHA-256 of the fixed ordered descriptor:
contract/cohort version, capture-algorithm version, closed Raw shape identity,
then the ordered members' declaring-type/member identities, alias, declared SQL
type identity/nullability/facets, access path, conversion ID and snapshot-policy
identity. Reuse the common generator's length-prefixed UTF-8 encoding: unsigned
32-bit big-endian byte lengths and array counts, fields in that exact order,
facets in their existing canonical descriptor order. Encode missing optional
fields by their explicit presence flag before any value. Capture-algorithm version
identifies the fixed getter-once/snapshot-once algorithm, not the generated method
name or delegate instance. Exclude the emitting consumer assembly, source path,
location, timestamp, generated method/class/registrar names and runtime values.
The shape identity still includes the **declaring** assembly of the argument
and member types, so different actual CLR types cannot merge. Independent
assemblies producing anonymous types have different CLR types even when their
printed shapes match. Consumer-generated binders for the same public named type
may converge only when the full identity matches.

Closed Raw shape identity is a private generator fingerprint model, not an
extension to shared SQL ClrTypeIdentity. A named type uses tag `raw-named-v1` and
its existing portable closed ClrTypeIdentity. An anonymous type instead uses tag
`raw-anonymous-v1`, its containing assembly's portable identity, property count
and source-order `(property name, closed member CLR identity)` pairs, encoded by
the same length/count protocol. Use that anonymous tag as the declaring identity
of its members too; members use their property name and ordinal, not an invented
named metadata type. Supported automatic members are the closed scalar whitelist
below, so an anonymous member containing another anonymous object is rejected
instead of inventing nested parameter flattening. Normalize nullable reference
annotations out of CLR shape identity; SQL nullability remains the separately
declared/inferred descriptor field. Thus string/string? alone cannot produce
conflicting binders for one actual anonymous CLR type.

Roslyn 5.12's inspected anonymous symbols have empty Name and MetadataName even
for different property names; the pinned
[`AnonymousTypeOrDelegatePublicSymbol` source](https://github.com/dotnet/roslyn/blob/e0bd2197e4b99450c257606527b04d451ae92293/src/Compilers/CSharp/Portable/Symbols/AnonymousTypes/PublicSymbols/AnonymousManager.TypeOrDelegatePublicSymbol.cs)
explicitly returns string.Empty for both. Do not use those fields, ToDisplayString, source
locations or compiler-generated `<>f__AnonymousType` numbers as their canonical
identity. Do not call ClrTypeIdentity.FromRuntime to compare an emitted anonymous
metadata name against this source shape. The runtime registration key remains
the actual closed RuntimeTypeHandle; the shape identity is the static conflict/
inventory evidence attached to its already-generated binder.

Each parameter-generating assembly emits one public
`Korda.Orm.Generated.RawParameterRegistrar_<producerHash>_<inventoryHash>` with a unique static constructor
and public `EnsureRegistered()` marked NoInlining. Its static constructor owns
the local registrations and its module initializer calls EnsureRegistered.
Use the same producer hash as generated external row registrars, the lowercase
SHA-256 of the UTF-8 Roslyn assembly identity display name. Two libraries can
emit identical inventories for one shared named parameter type. Their distinct
registrar names let the final compilation resolve a direct call across both
references. The producer hash participates only in the emitted type name.
The generated assembly `CompiledRawBindings` marker contains this registrar and
the binding-inventory identity; it does not attempt `typeof` on an unnameable
anonymous type. The final consumer's normal generator inspects referenced markers
at compile time and emits direct EnsureRegistered calls, also rooting anonymous
binders implemented inside another assembly. Validate public accessibility,
method signature, inventory version and duplicate identity just as for DTO
registrars. A library module initializer alone is not the trimming proof.

The inventory hash uses the same canonical encoding for inventory version 1,
contract/cohort version and the Ordinal-sorted unique `(closed Raw shape identity,
bindingIdentity)` pairs. InventoryIdentity is `raw-bindings-v1:` followed by that
lowercase 64-hex SHA-256; the registrar suffix is the full hash. Marker validation
rejects unknown inventory versions or malformed hashes without loading/executing
the declaring assembly. The identity is unaffected by discovery order or a
generated source filename.

### Capture and immutability

Anonymous and ordinary argument object members are Input parameters. Source
generation uses supported accessible instance getters, explicit member aliases
and statically declared scalar/codec types. It rejects indexed/static members,
ambiguous effective names, unclosed member types and unsupported objects. Named
type properties use the deterministic member ordering in the common generator;
anonymous properties retain their exact constructor/property order.

For an unannotated supported CLR member, use only these existing SqlTypes defaults;
this table is a closed whitelist, not provider inference from a runtime value:

| Closed CLR member | Inferred existing descriptor |
| --- | --- |
| short / int / long / ulong | Int16 / Int32 / Int64 / UInt64; UInt64 still requires the selected provider capability |
| bool / float / double / decimal | Boolean / Float32 / Float64 / Decimal with their existing default facets |
| Guid / DateOnly / TimeOnly | Uuid / Date / Time |
| DateTime / DateTimeOffset | Timestamp / TimestampTz with the existing exact temporal policy; never infer the machine timezone |
| Nullable<T> for a listed value carrier | SqlTypes.Nullable of that exact underlying descriptor |
| string / byte[] | SqlTypes.NullableReference(Text/Binary); byte[] retains the built-in copy policy |

Natural Raw has no database schema nullability evidence. Reference annotations do
not establish SQL NonNull, so inferred reference inputs deliberately use nullable
descriptors; an explicit typed bag/declaration chooses stricter nullability/facets.
No enum, arbitrary struct, object, stream, enumerable, JSON/array/range/domain or
unlisted integer carrier is silently converted to a listed scalar. Use an existing
explicit declared closed type/codec or RawParameters for those cases. A JSON text
cast intentionally authored in SQL can use a Text parameter; it does not change
that parameter's declared identity into JSON. Missing snapshot policies fail by
the existing KORM-BIND-005 contract.

Each getter is evaluated once in that order; its value passes through the common
`ParameterCapture.Capture` policy once. Retain the resulting typed token in an
immutable raw cell. A failure prevents later captures and precedes admission/
command creation. The SQL expression, argument object and options have already
undergone normal C# argument evaluation before the facade is entered. No lambda
is used to defer or repeat those business expressions.

Each cell contains a name or positional ordinal, declared SqlType, direction and
the already captured closed value; an output cell additionally contains its C09
destination. Internal closed cell classes implement the existing typed value
visitor; there is no arbitrary object[] parameter protocol. `With`/builder Add
capture immediately, and freezing/copying a completed bag never snapshots again.
Mutable arrays/binary/JSON/custom values use their declared snapshot contract.
Repeated SQL references to the same named parameter use that one frozen value.

The common named-input spelling is a prefix-free portable identifier matching
`[A-Za-z_][A-Za-z0-9_]*`. Do not trim it, strip an SQL prefix or normalize its case;
`id` is the bag name when SQL writes @id/:id/$id. Invalid spelling is a capture/
source error. This input-name rule does not constrain returned column aliases.
Common duplicate checks use Ordinal; provider preflight then applies the immutable
`ProviderServices.GetParameterNameRules(commandType)` Named/Positional capabilities
and Comparer to the complete frozen bag. PostgreSQL/MySQL text allow named or
explicit positional style and use OrdinalIgnoreCase; SQLite permits named only
and uses Ordinal. The common procedure surface uses named arguments only where
supported. No driver assembly switch, connection probe or SQL parsing is needed.

WithInputOutput freezes its input immediately; output destinations are not
ordinary captured values. Input-only bags may create fresh invocations repeatedly;
an OutputValue remains single-use under C09. Build marks its builder completed
before returning an immutable copied backing store. A retained builder cannot
mutate that store or append after completion, including when the callback retained
its reference.

The adapter builds provider parameters through C09 `ParameterTarget` and the
existing `PreparedParameterWriter`/closed provider codecs. It can bind a DbCommand
or DbBatchCommand without constructing a temporary DbCommand or transferring its
parameter collection. Preserve the local-command exception cleanup guard on the
direct command path. Never instantiate upstream's internal `UnifiedCommand`
constructor.

Construct each Raw binding ParameterOccurrence in bag order with its canonical
prefix-free name for a named parameter, or the empty string for an explicit
positional parameter. The provider codec sets ParameterName from occurrence.Name.
The retained Fluent renderer already emits an empty Name for PostgreSQL positional
occurrences and p0/p1/... for its named dialects, so this uses one writer protocol
without changing Fluent layouts. A Raw binder does not rename a parameter after
adding it, scan SQL for its token or turn a bag name into a rendered pN name.

## 5. SQL and parameter semantics

Raw means caller-authored SQL structure. Values remain real driver parameters.
Plain string interpolation that embeds user data into SQL is not repaired by this
API; examples must keep user values in the parameter argument. Identifiers are
not value parameters. Choose dynamic structure from trusted application choices
or use the strongly typed Fluent language; never concatenate a value and call the
result parameterization.

| Input or behavior | Required result |
| --- | --- |
| Named scalar object/bag | Bind its declared members, preserving the SQL text byte-for-byte. Unused parameters are permitted where the selected driver accepts them; no Korda substring filter evaluates SQL. |
| Same placeholder used repeatedly | One named value, handled by the provider's native named-parameter logic; Raw is not the renderer's one-physical-occurrence-per-node protocol. |
| Duplicate canonical bag name | Fail before dispatch. Provider-equivalent collisions are also rejected by provider preflight, e.g. its case-insensitive name rules; do not let collection replacement pick a value. |
| Missing parameter | Driver errors propagate with the original cause. Korda does not infer a default value or reinterpret a missing name as a user variable. MySQL user variables require deliberate provider configuration, never automatic enabling. |
| NULL | Keep the declared SqlType/DbType/codec even when no CLR value exists; use DBNull at the provider boundary. Untyped null is not a database type inference mechanism. |
| Named/positional mixture or positional gaps | Fail KORM-RAW-004 before command creation. WithPosition ordinals are 1..N, unique and contiguous at completed-bag validation. Named objects cannot bind positional SQL by property order. |
| Npgsql named / `$1` positional | Named objects use the driver's reviewed parser; explicit positional bags keep unnamed physical parameters in exact order. Do not mix the two styles. |
| SQLite parameters | Use the provider's supported named parameters (`@`, `:`, `$` SQL prefixes). Its `SqliteParameter.Bind` requires a name; an unnamed positional bag fails capability validation. SQLite engine syntax alone does not establish support through this provider. |
| MySQL/MariaDB named / `?` positional | Use the selected connector's existing parameter handling and explicit positional order. Keep fresh text transport, including existing Maria frame limitations. |
| Comments, ordinary/escaped/dollar-quoted strings and quoted identifiers | Leave all SQL characters untouched. The provider owns lexical interpretation. Bind values without injecting literals or replacing tokens in the SQL string. |
| Array/list value | Native arrays are one typed provider value where supported, e.g. PostgreSQL `= ANY(@ids)`. An enumerable is not automatically an `IN` expansion request. No implicit regex-based list expansion; use Fluent `In` or explicit valid parameterized SQL with a typed bag for other databases. |
| Empty native array | Retain the real database's ANY/ALL/NULL semantics. Do not substitute an invented scalar or remove a predicate. |
| JSON, LOB, custom type | Use an explicitly supported closed codec and declared type/facets/snapshot. A raw text SQL cast is also valid when intentionally written by the caller. Missing codec/capability fails before dispatch; no arbitrary runtime serializer is generated. |
| OUT / INOUT | Explicit WithOutput/WithInputOutput and C09 OutputValue ownership. Ordinary objects are not implicitly mutated. Text CALL and true stored-procedure mode remain distinct provider operations. |

SQL values and connection information are excluded from diagnostics by default.
The pre-existing jOOQ language capability contract is unaffected by rejecting a
convenience parameter representation: a typed Fluent/runtime AOT route remains
available for its supported SQL, and normal Raw can execute equivalent valid
parameterized text. This is not a claim of every vanilla Dapper parameter feature.

## 6. One static mapping, two binding modes

`Mapping<T>` remains the only DTO/scalar/closed-row registry. Use the shared
`Mapping<T>.RegisterGenerated(mapping, mappingIdentity)` rule from generation
integration; do not create RawMapping<T>, a DTO Type dictionary or a new reflection
fallback in the product. The research probe used local simplified names only.

`CompiledMapping<T>.Bind(ResultShape, services)` remains the strict Fluent/declared
template path: known physical shape and order are validated before dispatch and
against the first actual row. `BindRaw(services)` uses the **same static member and
constructor plan**, but returns a RowFactory that will establish physical ordinals
from the actual reader. It does not invent a ResultShape from unparsed text.

On the first materialized row, **DTO/closed-row** Raw Tokenize:

1. Reads field count/names and matches the static effective member aliases using
   OrdinalIgnoreCase. Do not remove underscores or invent naming conventions.
   Distinct aliases equal under this comparison are invalid for Raw mapping.
2. Requires all mapped members exactly once, rejects duplicate/unknown/missing
   columns and fixes a reader-ordinal-to-member token plan. A reordered rowset is
   valid when its aliases and types match; a Fluent declared template still has
   its own strict physical-order rule.
3. Invokes `BindRawReader<TMember>(reader, ordinal, member)` once per known member.
   The provider reads its actual metadata and selects an existing closed codec,
   including the member's explicit conversion ID and nullable policy. It does not
   infer arbitrary SQL/CLR compatibility from the DTO or reflect over TMember.
4. Stores only immutable typed reader state for that reader. Generated Read walks
   the fixed ordinal tokens, invokes typed getters, checks required DBNull/checked
   conversions, and invokes the same known constructor/init assignments as Fluent.

Closed Row<T1,...,TN> uses its known Value1..ValueN default member aliases under
this same name rule; callers write matching aliases or use a declared shape.
It does not silently change into arbitrary ordinal mapping.

The built-in scalar mapper is a deliberate separate branch: its Members is Empty,
so Query<TScalar> and ResultReader.Read<TScalar> do not run DTO member-name matching.
On the first row require exactly one physical column, use ordinal 0 and its actual
alias, create RowMember(0, actualAlias, typeof(TScalar), canAcceptNull), and bind
the same closed BindRawReader<TScalar>. Closed Nullable<T> accepts database NULL;
nonnullable value T rejects it. Raw scalar string/byte[] have nullable descriptors
because there is no declared SQL nullability evidence and reference annotations
are erased. Use a declared shape for a required reference-valued scalar. This
does not apply the different ExecuteScalar rule, which deliberately ignores
extra columns/rows. Empty scalar rowsets still do not tokenize.

Implement the strict ExecuteScalar/Async facade through the original
Command<TArgs>.QueryFirstOrDefault/Async and a small first-cell RowFactory<T>:
bind only ordinal0 through the same closed provider codec, allow additional
columns, and preserve no-row default(T). Do not forward to the original generic
ExecuteScalar<T>'s conversion helper:
[`CommandT.ExecuteScalar`](https://github.com/DapperLib/DapperAOT/blob/0e071bf05e54caecfa98c885b075fa3e247f3ecc/src/Dapper.AOT/CommandT.ExecuteScalar.cs)
calls [`CommandUtils.As<T>`](https://github.com/DapperLib/DapperAOT/blob/0e071bf05e54caecfa98c885b075fa3e247f3ecc/src/Dapper.AOT/Internal/CommandUtils.cs),
whose broader conversion/null policy is not the declared Korda codec contract.
This specialization retains the unchanged mature reader loop and adds no query.

DynamicRecord is another existing mapping branch. At Tokenize, retain the actual
nonempty column aliases, reject duplicates under OrdinalIgnoreCase and obtain one
`BindRawDynamicReader(reader, ordinal)` delegate per column. Each provider selects
only its already registered closed scalar codecs from the actual metadata; no
Type-based generic construction, arbitrary GetValue conversion or schema query is
permitted. Its delegate returns an owned DynamicCell with the exact closed SQL
descriptor, using the declared nullable variant for Raw dynamic output so a later
NULL does not change its type. NULL with insufficient metadata to select a known
closed descriptor fails MAP-002 and requires an explicit declared shape; it is
not silently labeled Text. The first Read builds/finalizes one flat shape from
retained aliases and those cells' descriptors; every later row must match those
complete descriptors or fail MAP-002. Freeze each owned cell array with that same
shape. SQLite chooses a supported closed nullable codec from the first current
storage, or known declared metadata for a first NULL; it validates storage on every
later read and rejects an incompatible change. Do not silently relabel a later
heterogeneous storage value or construct a different per-row shape. There is no
unknown-column error merely for a dynamic column,
because the actual supported columns are this branch's explicit runtime model.

SQLite's pinned [GetDataTypeName/GetFieldType implementation](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/src/Microsoft.Data.Sqlite.Core/SqliteDataRecord.cs)
reports BLOB/byte[] for an untyped first NULL as well as binary affinity. This
public metadata does not prove a declared binary type. Accept first-NULL fallback
only for an unambiguous declared INTEGER/REAL/TEXT classification; reject BLOB or
unknown first-NULL classification and require Declare, including a real binary
column whose first value is NULL when these public fields cannot distinguish it.
A previously established nonnull binary codec may accept later NULL normally.

Provider implementations must preserve their real metadata limits. In SQLite,
declared affinity and per-row storage class are different facts; a first-row plan
does not permit an incompatible later storage value. Each closed getter enforces
the declared value/null/conversion policy on every read. A custom provider value
with no known codec is an explicit error, never Convert.ChangeType/Activator.

Automatic name binding covers scalar/flat DTO/closed-row members and members with
a fully declared closed scalar codec. It cannot recover nested required/optional
row presence, MULTISET wire shape or hidden discriminators from arbitrary aliases.
Those structured results use the retained SqlTemplates.Declare<T> plus complete
ResultShape and static mapping; otherwise BindRaw fails MAP-002. A typed terminal
knows its requested T and performs this static check before dispatch. An untyped
Raw QueryMultiple knows no future T; its check occurs when Read<T> is requested,
before materializing that rowset, and failure aborts/releases the active reader.
This does not reduce the existing Fluent/declared-SQL nested result support.

Empty rowsets follow the unmodified Runtime's no-Tokenize behavior. They return an
empty list without promising empty-schema validation. No hidden schema command or
forked reader loop is added to change that behavior. `DynamicRecord` is the explicit
runtime-selected result model; its columns/cells use the existing known dynamic
codec set. Runtime selection of an arbitrary new CLR DTO remains unsupported.

## 7. Execution, Batch and results integration

The direct typed facade validates disposed state, arguments, pre-cancellation, frozen
parameter/profile/codec contracts and static mapping availability before admission.
For buffered Task-returning methods this outer preflight is synchronous, matching
the shared execution boundary. The helper then awaits the original Dapper.AOT
endpoint and releases the same one-operation session lease in finally. Provider
errors, timeout semantics, connection open/closed restoration and owned/borrowed
resources keep the C04 rules.

`session.Command(...)` captures once and returns the shared C09 ExecutionCommand,
with Text mode, the session's real profile, options and an unknown Raw result-shape
marker. It never stores the mutable source object for later getter evaluation.
Batch admission claims its single-use invocation atomically; output destinations
are also claimed. The direct single-query fast path does not allocate this shared
entry merely to reach the same executor. A command's UnknownRaw marker does not
pretend to be a declared result contract. Declared entries retain the C09 typed
result descriptor and any explicit CompiledMapping through the shared carrier;
do not drop an explicit mapper and later select the global default instead.

Raw and Fluent mutations may participate in the same Batch with isolated parameter
collections. Grid reading has a stricter boundary: arbitrary raw text can produce
zero or many rowsets, and DbDataReader does not reliably report originating command
identity. A mixed unknown-Raw/strict-Fluent Grid therefore fails GRID-BOUNDARY in
preflight. Use fully declared `SqlTemplates.Declare` entries with trusted result
contracts or separate operations. All-Raw grids use BindRaw per requested type;
fully declared grids use the supplied strict shapes. Do not align rowsets by raw
entry index or silently weaken Fluent mapping.

The non-generic QueryMultiple/Async facade can validate only inputs, profile and
reader capability before dispatch. Every subsequent Read<T>/Stream<T> resolves
and binds that closed mapping at its read boundary; missing/invalid mapping fails
the active reader and releases its lease. The two-/three-result typed convenience
facades know all requested types, so they prepare all mappings before admission
and dispatch, then pass those exact prepared plans into the shared grid. Neither
form can validate actual column metadata until the first row is available.

Streaming stays lazy, single-use and serialized under the existing lease; early
break/reader failure/cancellation forwards mature cleanup exactly once. Parameters
are captured at the facade/entry boundary, not re-read during enumeration. Output
values become available only after successful complete command/reader processing;
early disposal and failure do not publish apparently complete outputs.

## 8. Diagnostics and required negative boundaries

| ID | Condition | Behavior |
| --- | --- | --- |
| ORMGEN012 | Natural Raw argument shape is statically erased/open/inaccessible or has unsupported implicit members | Source error at the argument; use a supported known shape, RawParameters or explicit static binder. Do not require JIT. |
| KORM-RAW-001 | No statically registered binder for an object crossing a genuinely runtime boundary | Runtime preflight error, zero command dispatch, no discovery attempt. |
| KORM-RAW-002 | Duplicate/invalid names, incompatible declared value or missing explicit type | Capture/preflight error; use the established BIND subtype where it already describes the failure. |
| KORM-RAW-003 | Conflicting generated binders for the same exact CLR type | Registration error preserving both identities; identical registrations are idempotent. |
| KORM-RAW-004 | Named/positional mixture, duplicate/gapped position, or unsupported positional provider | Preflight error, with provider capability category for unsupported forms. |
| Existing MAP/TYPE codes | Raw alias/degree/type/nullability/conversion mismatch | Apply during static mapping preparation or first-row tokenization/read as appropriate; retain ordinal/alias/type context and original cause. |
| Existing EXEC/C09 codes | Session reuse, invocation reuse, reader overlap, incomplete result/output lifecycle | Same behavior as Fluent and Batch, not an independent Raw exception policy. |

Generator and runtime diagnostics have different purposes. Normal closed anonymous
arguments are generated automatically; an erased arbitrary object is a parameter
description gap, not an optimization miss. A generated-code or registration
integrity error must not be hidden by Auto Fluent fallback.

## 9. Actual fourth-round evidence and remaining gates

A new temporary three-project experiment used the official .NET **11.0.100** SDK,
Roslyn **4.14.0** netstandard2.0 normal incremental generator, unmodified
Dapper.AOT **1.1.0**, Microsoft.Data.Sqlite **11.0.0**, Npgsql **11.0.0**, Linux x64
Native AOT and GCC. It compiled the emitter, an external unannotated model library
and an ordinary raw consumer, then ran the native executable. No Fluent optimizer
or interceptor was present. The original local absence of an SDK was addressed by
obtaining the official fixed SDK; an MSBuild worker named-pipe restriction was
handled with normal single-process `-m:1`/disabled shared compiler settings.

The actual route passed **44 SQLite assertions** against SQLite **3.53.4** and
**14 PostgreSQL assertions** against PostgreSQL **18.7**. The final native publish
reported no warnings/errors. Native output reported
`RuntimeFeature.IsDynamicCodeSupported == false`. These cover anonymous and
external struct inputs; external record, class/init, struct and closed generic
DTOs; genuinely runtime text; explicit typed dynamic bags/results; case-insensitive
and reordered columns; duplicate/unknown/missing/extra/null failures; empty-reader
behavior; mutable binary capture; one getter evaluation; getter failure before
command creation; pre-cancellation; early stream disposal; provider-error cleanup;
equivalent/conflicting registrations; literal/comment/injection cases; PostgreSQL
native array/empty ANY/ALL, explicit JSON cast and dollar-quoted/quoted-identifier
handling. Explicit PostgreSQL `$1` parameters ran successfully; SQLite unnamed
positions and mixed positional names were rejected. The never-invoked witness
had a throwing body in an actual negative control that was not executed. SQLite
array rejection happened before command creation. The actual ordinary generator
emitted 11 parameter bindings and eight result factories (10,720 generated UTF-8
bytes). An expected-failure publish separately rejected an erased object and an
implicit enumerable with the prototype's RAWGEN001 diagnostic; this is the
mechanism for product ORMGEN012, not a claim that the entire final diagnostic
catalogue was implemented by the probe.

The probe is a bounded selected-mechanism demonstration, not the full public
Execution facade, every codec, every registrar collision across independently
built assemblies, packaged product consumption, or all four Raw provider lanes.
The new final public declarations, complete positional/output variants, broad negative
corpus and exact package/API tests remain implementation gates unless separately
recorded as executed. Raw factory/lifecycle evidence does not replace the Batch/
multi-result experiments. Other operating systems/mobile targets remain untested.

The separate final declaration/accessibility compilation and its expected-failure
consumer cases are recorded in [fourth-round validation](fourth-round-validation.md).
That check uses reference-only method bodies and is signature evidence; it does
not turn the remaining public APIs/codec variants into executed product behavior.

### Matched Raw cost observation

Two native process campaigns used an in-memory SQLite database, the same one
parameter/two rows, 1,000 warmups per path, seven alternating 4,000-operation rounds
and fixed CPU affinity. Automatic anonymous binding and a hand-authored typed bag
both entered the same public research session, profile validation, Mapping lookup,
strict generated RowFactory, Dapper.AOT executor and resource cleanup. The control
did not bypass the session or weaken row validation. It measures the automatic
argument-dispatch increment over this typed Raw control, not direct-provider speed
or a complete final product/Dapper parity result.

| Path | Campaign 1 median microseconds/query | Campaign 2 median microseconds/query | Bytes/query |
| --- | ---: | ---: | ---: |
| Automatic anonymous Raw | 10.473 | 7.622 | 1,848 |
| Hand-authored typed Raw bag | 8.503 | 7.876 | 1,824 |

The observed allocation difference is 24 bytes for the one anonymous input object.
Both paths include their normal parameter/row/list/provider allocations. Time
ratios of medians were 1.232 and 0.968; campaign 1 automatic samples ranged
7.333–11.474 microseconds and campaign 2 control samples ranged 7.065–13.137.
The shared-host variance and short campaign do not establish stable time parity.
No additional run was used to select a favorable result. These observations
justify retaining separate Raw cost acceptance; they neither pass nor weaken
the existing compiled Fluent 1.15x/+256-byte product gates.

### Reproduction and final acceptance

Reproduction uses fresh temporary projects outside either document repository:
compile the described normal generator and external records; reference the pinned
Runtime/providers; generate the ordinary raw call site; publish/run locally:

```bash
dotnet restore Consumer.csproj --configfile NuGet.Config -m:1
dotnet publish Consumer.csproj --no-restore --disable-build-servers -m:1 \
  -p:UseSharedCompilation=false -c Release -r linux-x64 \
  -p:PublishAot=true -p:CppCompilerAndLinker=gcc -o out
./out/Consumer
```

The default package source is the official NuGet feed. An already restored local
cache may be used as an offline research feed; it is not a new product feed or a
required user step. For PostgreSQL, start an isolated server/data directory and
run the same native executable before shutting it down; do not reuse a service
assumed to outlive an execution environment. Fixtures and output summaries in the
Plan packet are the reproducible specification; temporary source, binaries,
generated code, services, logs and measurements are not repository deliverables.

Full implementation acceptance includes the same configured public wrapper,
profile/codec validation, strict Raw mapping, transaction/cancellation semantics
and resource ownership on both measured paths. Preserve all existing compiled
Fluent performance thresholds. Raw-specific costs are measured separately against
a matched hand-authored typed factory/binding baseline; anonymous-object or DTO
allocations are reported rather than relabeled as framework zero allocation.
