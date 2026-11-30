# Implementation specification

Version: **0.4.0 proposed**. This specification fixes the choices left open by the
first research delivery. It is an implementation input, not an installed product.
The implementation packets in Plan must follow these decisions; a discovered
contradiction is returned to the contract owner rather than silently redesigned.
The second-round shared declarations were compiled as a disposable specification check.
Throw-only bodies in that check stand for the algorithms specified here and in the
owning packet; they are not product implementations or acceptable shipping stubs.
The companion language-surface declarations and exact Types snapshot/conversion
helpers also passed separate assembly/public-consumer compilation. Those checks
establish type/accessibility consistency within the recorded earlier surface, not
execution of the specified algorithms. Third-round new signature and native checks
are reported separately in [compile-time-validation](compile-time-validation.md).
The exact compiler/type/capture/build additions are in [compile-time-design](compile-time-design.md),
and mandatory full SQL/API extensions are in [precompile-coverage](precompile-coverage.md).
Fourth-round automatic optimization, natural Raw SQL and execution extensions are
normative additions, with their bounded native evidence kept separate from product
acceptance. Contract version 0.4.0 does not rename the retained SQL rules_version
0.3.0 or invalidate its reviewed SQL scope.

## 1. Decisions that implementers must not reopen

| Subject | Fixed implementation |
| --- | --- |
| Language model | Immutable C# record nodes and immutable arrays; one explicit node-tag dispatch visitor; no generated Java-style grammar-step interface hierarchy |
| Public query | `Query<TRow>` plus `Projection<TRow>`; typed fields and parameters; typed row arities 1–22 plus explicit N shapes under precompile-coverage, with a separate declared `DynamicRecord` for runtime-selected fields |
| Runtime SQL | Any supported runtime combination of the defined nodes; values are parameters by default, including `Eq(value)` convenience calls |
| Invocation values | Runtime uses typed BoundValue cells/ParameterValues; compiled sites use CapturedParameter<T> fields in readonly Args, sharing the same capture primitive; no reflection or object[] protocol |
| Template | `RenderedTemplate<TRow>` has SQL, profile, occurrence layout and result shape, but no request values or reader factories |
| Physical parameters | Allocate one physical parameter per final emitted occurrence; repeated logical slots keep the same value identity; PG uses `$1` onward, the other three profiles `@p0` onward |
| Execution | Pinned, unmodified Dapper.AOT single-result runtime; small source-attributed DbBatch orchestration and typed GridReader adaptation for the additional operations; no general executor, scheduler, connection pool or retry engine |
| Mapping discovery | Closed result types at Fluent/Raw/grid sites generate direct constructors/readers automatically; optional DbRow/DbCompileRow roots, producer markers and final-consumer registrar calls; one generic static slot, no runtime member inspection |
| Generator composition | Provider build assets activate ordinary mapping generation and Auto precompilation; the independent host shares schema/SQL semantics before CoreCompile; no user profile file, direct tool reference or preview API requirement |
| Strict mapping | Validate declared projection compatibility before dispatch and actual columns before materializing the first row; empty results follow the mature runtime's no-Tokenize behavior |
| Command initialization | Small `GetCommand` override disposes if local property assignment/binding fails before factory return; later upstream setters retain their documented preconditions |
| Timeout | `null` retains driver default by passing -1 to Dapper; explicit 0 is unlimited; positive integers are seconds; negative public input is invalid |
| Reuse/cache | Explicit templates and per-live-session weak-key prepared compiled plans; no global shape cache, command recycling, speculative preparation or pooled invocation values |
| Packages | One consumer package, `Korda.Orm`, bundles the core, Execution, provider and tool components under the [distribution contract](architecture.md#public-distribution-and-internal-components). Auto imports the private build assets once. Execution is shared across providers |

The original Dapper.AOT + controlled explicit `DynamicParameters` route remains a
verified compatibility route and benchmark control. The default factory consumes
the known layout directly. It inherits upstream factory construction/binding and
token/read algorithms, with explicit Korda layout and strictness policies. These
policies are small adapters, not a replacement execution engine. The measured
comparison and exact inherited code responsibilities are in
[mature-execution.md](mature-execution.md).

## 2. Project and file boundary

All paths below refer to future authorized work in the product repository. They
do not authorize this research task to create those files there. Each project uses
net11.0/C#15, nullable enabled, deterministic builds and public XML documentation;
the analyzer is the specific netstandard2.0 exception in the generation design.

| Internal project / directory | Required initial files | References |
| --- | --- | --- |
| `src/Orm/Contracts/Korda.Orm.Contracts.csproj` | `SqlTypeDescriptor.cs`, `Identity.cs`, immutable handles, `Nodes/{Query,Expressions,Dml,Relational,Advanced,Nested}.cs`, `ParameterValues.cs`, `ResultShape.cs`, `ParameterLayout.cs`, `Diagnostics.cs`, `Rendering/IDialectRules.cs` | BCL only |
| `src/Orm/Types/Korda.Orm.Types.csproj` | `SqlTypes.cs`, `SqlType.cs`, `ValueSnapshots.cs`, `StaticConversion.cs`, `ConversionComposition.cs` | Contracts; pure typed helpers, no execution registry |
| `src/Orm/Language/Korda.Orm.Language.csproj` | `Query/`, `Expressions/`, `Dml/`, `Relational/` containing operators, `Sql.*.cs` facade fragments and validators | Contracts, Types |
| `src/Orm/Rendering/Korda.Orm.Rendering.csproj` | `SqlRenderer.cs`, `RenderContext.cs`, `ScopeFrame.cs`, `TemplateFingerprint.cs`, `Capability.cs` | Contracts, Types, Language |
| `src/Orm/Dialects/{PostgreSql,Sqlite,MySql,MariaDb}/` | one project each, `Profile.cs`, `CapabilityTable.cs`, `Lowering.cs`, `TypeNames.cs` | Contracts, Types, Language, AdvancedTypes, Nested; never Rendering or provider drivers |
| `src/Orm/Schema/Korda.Orm.SchemaModel.csproj` | `Model/`, `Format/`, `Generation/` files fixed in ORM-SCHEMA | Contracts, Types |
| `src/Orm/Execution/` | `OrmSession.cs`, `QueryExecutionExtensions.cs`, `Mapping.cs`, `LayoutCommandFactory.cs`, `InvocationLease.cs`, `CommandOptions.cs`, `ProviderCodecCatalog.cs`, `ProviderCodecCatalogBuilder.cs`, `ProviderCodecs.cs`, `AssemblyInfo.cs`, `Metadata/ISchemaCatalogReader.cs` | Contracts, Types, Language, Rendering, SchemaModel, Dapper.AOT 1.1.0 |
| `src/Orm/Execution/Batch/` | Immutable BatchPlan, ordered admission and transaction/transport orchestration | Common Execution infrastructure; provider DbBatch capability seam; no Raw or grid implementation dependency |
| `src/Orm/Execution/MultipleResults/` | Typed ResultReader, upstream-derived token/read/navigation algorithms, reader lease and exact-arity terminals | Common Execution infrastructure and Batch reader acquisition seam |
| `src/Orm/Execution/Raw/` | RawExecutionExtensions, generated closed parameter bindings, immutable RawParameters and dynamic-column result adapter | Common Execution infrastructure and closed provider codecs; no SQL parser or runtime compiler |
| `src/Orm/Providers/{PostgreSql,Sqlite,MySql}/` | provider project, `SessionFactory.cs`, `ParameterCodec.cs`, `ReaderCodec.cs`, `ServerProfile.cs`, `MetadataReader.cs` | Execution, SchemaModel, AdvancedTypes, matching dialect(s), and only that provider's driver; MySql references both MySql/MariaDb dialects |
| `src/Orm/Generation/` | `OrmGenerator.cs`, `Models/`, `Emit/`, `Diagnostics.cs` | build-only Roslyn and JSON dependencies |
| `src/Orm/AdvancedTypes/`, `src/Orm/Nested/` | neutral descriptors/operations/decoders from their packets | pure language/types; provider encodings belong to providers |
| `src/Orm/SchemaTool/` | `Program.cs`, `AcquireCommand.cs`, `ValidateCommand.cs`, `GenerateCommand.cs` | Schema plus explicitly selected metadata adapters |

The public SQL array and document carriers used by Language belong to
`Korda.Orm.Contracts`. Their metadata names are ``Korda.Orm.SqlArray`1``,
`Korda.Orm.JsonText` and `Korda.Orm.JsonbText`. This placement lets
`ARRAY_AGG`, SQL array constructors and JSON/JSONB functions expose their actual
result types while AdvancedTypes itself consumes Language. Runtime and compiler
derive the portable CLR identity from this defining assembly, including the
closed element type for an array.

Contracts owns the three readonly values, their existing public construction and
access methods, strict JSON validation and array element snapshot boundaries.
Each array element uses the supplied `SqlType<T>` capture policy. JSONB wraps
the validated JSON bytes and retains its distinct SQL identity. AdvancedTypes
owns descriptor factories, `JsonCodec<T>`, conversions and advanced SQL adapters.
Providers own transport and reader codecs. The AdvancedTypes packet fixes the
value semantics, size limits and negative cases. SQL XML uses its explicitly
declared result descriptor and codec.

Foundation owns all shared immutable node/handle declarations in Contracts. Query,
expressions, DML and relational task owners have disjoint subdirectories under
Language and implement their operations/validation against those declarations;
they do not each edit the project file or move data types into Language. Foundation
creates project files and the initial solution/module entries;
the CI owner maintains shared root and registration files afterward. The language
project includes files by SDK default glob. Public facade fragments are partial
files (`Sql.Query.cs`, `Sql.Expressions.cs`, `Sql.Dml.cs`, `Sql.Relational.cs`) owned
by their respective task, not one shared `Sql.cs` edited by everyone.
The three new Execution directories are independently owned leaves in the same
shipping assembly. Common Execution owns shared declarations and single-result
behavior. The CI aggregate owns the project file; a leaf does not take ownership
of its siblings or impose a new public package.

## 3. Exact common declaration surface

This is the shared surface used by independent implementers. Constructors and
members marked internal are exposed to the named implementation assemblies using
explicit friend-assembly declarations; they are not made public to simplify tests.
The exact implementation friends are Korda.Orm.Types, Korda.Orm.Language,
Korda.Orm.Rendering, Korda.Orm.Execution, Korda.Orm.Dialects.PostgreSql,
Korda.Orm.Dialects.Sqlite, Korda.Orm.Dialects.MySql, Korda.Orm.Dialects.MariaDb,
Korda.Orm.AdvancedTypes, Korda.Orm.Nested, Korda.Orm.Parser,
Korda.Orm.SchemaModel, Korda.Orm.PostgreSql, Korda.Orm.Sqlite, Korda.Orm.MySql
and Korda.Orm.Compiler. The compiler friendship admits only reviewed pure
metadata/node factories; no consumer assembly receives friendship.
Add only explicitly named test assemblies for the described internal fake tests;
never wildcard access. Generators emit public infrastructure calls and need no
friend access from consumer-generated code.
The compile check uses those exact accessibility choices; the public consumer
uses factories and cannot construct unchecked nodes or invocation objects.

```csharp
using System;
using System.Collections.Generic;
using System.Collections.Immutable;

namespace Korda.Orm;

public enum SqlNullability { NonNull, Nullable, Unknown }
public enum DatabaseFamily { PostgreSql, Sqlite, MySql, MariaDb }
public enum PlaceholderStyle { Numbered, Named }
public enum SortDirection { Ascending, Descending }
public enum NullOrder { Unspecified, First, Last }
public enum JoinKind { Inner, Left, Right, Full, Cross, LateralInner, LateralLeft }
public readonly record struct SqlTypeId(string Value);
public readonly record struct SlotId(long Value);
public readonly record struct RelationId(long Value);
public readonly record struct TemplateId(string Value);
public sealed record SqlName(ImmutableArray<string> Segments);
public sealed record TypeFacets(int? Length = null, int? Precision = null,
    int? Scale = null, SqlTypeId? ElementType = null, string? Domain = null);
// Full body/equality/portable identity protocol is fixed in compile-time-design.
public sealed record SqlTypeDescriptor
{
    public SqlTypeId Id { get; init; }
    public SqlNullability Nullability { get; init; }
    public TypeFacets Facets { get; init; }
    public ClrTypeIdentity ClrIdentity { get; }
    public Type ClrType { get; }
    internal Type? RuntimeClrType { get; }
    public SqlTypeDescriptor(SqlTypeId id, Type clrType,
        SqlNullability nullability, TypeFacets facets);
    internal static SqlTypeDescriptor FromMetadata(SqlTypeId id,
        ClrTypeIdentity clrIdentity, SqlNullability nullability, TypeFacets facets);
    public bool Equals(SqlTypeDescriptor? other);
    public override int GetHashCode();
    public override string ToString();
}
public sealed class SqlType<T>
{
    public SqlTypeDescriptor Descriptor { get; }
    internal Func<T, T>? Snapshot { get; }
    internal SqlType(SqlTypeDescriptor descriptor, Func<T, T>? snapshot = null)
        => (Descriptor, Snapshot) = (descriptor, snapshot);
}
public sealed class Param<T>
{
    public SlotId Id { get; }
    public string Name { get; }
    public SqlType<T> Type { get; }
    internal Param(SlotId id, string name, SqlType<T> type) => (Id, Name, Type) = (id, name, type);
}
public sealed class ListParam<T>
{
    public SlotId Id { get; }
    public string Name { get; }
    public SqlType<T> ElementType { get; }
    internal ListParam(SlotId id, string name, SqlType<T> elementType) => (Id, Name, ElementType) = (id, name, elementType);
}
public static class SqlTypes
{
    public static SqlType<T> Define<T>(SqlTypeDescriptor descriptor) => throw new NotImplementedException();
    public static SqlType<T> Define<T>(SqlTypeDescriptor descriptor, Func<T, T> snapshot) => throw new NotImplementedException();
    public static SqlType<T> Define<T>(SqlTypeDescriptor descriptor, SqlType<T> snapshotSource) => throw new NotImplementedException();
    public static SqlType<T?> Nullable<T>(SqlType<T> type) where T : struct => throw new NotImplementedException();
    public static SqlType<T?> NullableReference<T>(SqlType<T> type) where T : class => throw new NotImplementedException();
    public static SqlType<int> Int32 { get; } = new(new(new("int32"), typeof(int), SqlNullability.NonNull, new()), static value => value);
    public static SqlType<long> Int64 { get; } = new(new(new("int64"), typeof(long), SqlNullability.NonNull, new()), static value => value);
    public static SqlType<long?> NullableInt64 { get; } = new(new(new("int64"), typeof(long?), SqlNullability.Nullable, new()), static value => value);
    public static SqlType<string> Text { get; } = new(new(new("text"), typeof(string), SqlNullability.NonNull, new()), static value => value);
    public static SqlType<bool> Boolean { get; } = new(new(new("boolean"), typeof(bool), SqlNullability.NonNull, new()), static value => value);
}

public sealed class ParameterValues
{
    public static ParameterValues Empty { get; } = new();
    public ParameterValues With<T>(Param<T> slot, T value) => throw new NotImplementedException();
    public ParameterValues WithList<T>(ListParam<T> slot, IEnumerable<T> values) => throw new NotImplementedException();
    public static ParameterValues Build(Action<ParameterValuesBuilder> add) => throw new NotImplementedException();
}
public sealed class ParameterValuesBuilder
{
    public void Add<T>(Param<T> slot, T value) => throw new NotImplementedException();
    public void AddList<T>(ListParam<T> slot, IEnumerable<T> values) => throw new NotImplementedException();
}
public interface IField { SqlTypeDescriptor TypeDescriptor { get; } }
public sealed class Field<T> : IField
{
    public SqlType<T> Type { get; }
    public SqlTypeDescriptor TypeDescriptor => Type.Descriptor;
    internal Field(SqlType<T> type) => Type = type;

}
public sealed class Condition { internal Condition() { } }
public static class FieldOperations
{
    public static Field<T> As<T>(this Field<T> field, string alias) => throw new NotImplementedException();
    public static Condition Eq<T>(this Field<T> field, T value) => throw new NotImplementedException();
    public static Condition Eq<T>(this Field<T> field, Param<T> value) => throw new NotImplementedException();
    public static Condition Eq<T>(this Field<T> field, Field<T> value) => throw new NotImplementedException();
    public static Condition Ge<T>(this Field<T> field, T value) => throw new NotImplementedException();
    public static Condition Ge<T>(this Field<T> field, Param<T> value) => throw new NotImplementedException();
    public static Condition IsNull<T>(this Field<T> field) => throw new NotImplementedException();
    public static Condition IsNotNull<T>(this Field<T> field) => throw new NotImplementedException();
    public static Condition In<T>(this Field<T> field, ListParam<T> values) => throw new NotImplementedException();
    public static Condition In<T>(this Field<T> field, IEnumerable<T> values) => throw new NotImplementedException();
    public static SortField Asc<T>(this Field<T> field, NullOrder nulls = NullOrder.Unspecified) => throw new NotImplementedException();
    public static SortField Desc<T>(this Field<T> field, NullOrder nulls = NullOrder.Unspecified) => throw new NotImplementedException();
}
public static class ConditionOperations
{
    public static Condition And(this Condition left, Condition right) => throw new NotImplementedException();
    public static Condition Or(this Condition left, Condition right) => throw new NotImplementedException();
    public static Condition Not(this Condition value) => throw new NotImplementedException();
}
public sealed record SortField(IField Field, SortDirection Direction, NullOrder Nulls);
public abstract class TableLike
{
    public RelationId Id { get; internal init; }
    internal TableLike() { }
}
public sealed record TableKeyDefinition(ImmutableArray<string> Columns,
    bool IsPrimary, bool AllNotNull, bool IsPartial = false);
public sealed class Table : TableLike
{
    internal Table(RelationId id, SqlName name, string? alias,
        ImmutableArray<TableKeyDefinition> keys) => throw new NotImplementedException();
    public static Table Define(SqlName name) => throw new NotImplementedException();
    public static Table Define(SqlName name, ImmutableArray<TableKeyDefinition> keys) => throw new NotImplementedException();
    public Field<T> Column<T>(string name, SqlType<T> type) => throw new NotImplementedException();
    public Field<T> Column<T>(string name, SqlType<T> type, string? conversionId) => throw new NotImplementedException();
    public Table As(string alias) => throw new NotImplementedException();
}
public sealed record ResultColumn(int Ordinal, string Alias, SqlTypeDescriptor Type,
    string? ConversionId = null);
public enum ResultMemberKind { Scalar, RequiredRow, OptionalRow, Collection }
public enum NestedPresencePolicy { Required, Key, AllNull }
public sealed record NestedBudget(int MaxBytes, int MaxItems, int MaxDepth);
public sealed record ResultMember(string Name, int FirstOrdinal, int Width,
    ResultMemberKind Kind, SqlTypeDescriptor LogicalType,
    NestedShapeDescriptor? Nested = null);
public sealed record NestedJsonMember(int CellIndex, string Name,
    ResultMemberKind Kind, SqlTypeDescriptor LogicalType,
    NestedShapeDescriptor? Nested = null, string? ConversionId = null);
public sealed record NestedShapeDescriptor(string Id,
    ImmutableArray<ResultColumn> RowColumns,
    ImmutableArray<ResultMember> RowMembers,
    ImmutableArray<NestedJsonMember> JsonMembers,
    NestedPresencePolicy Presence, NestedBudget Budget, string MappingId);
public sealed record ResultShape(ImmutableArray<ResultColumn> Columns,
    ImmutableArray<ResultMember> Members)
{
    public static ResultShape Flat(ImmutableArray<ResultColumn> columns) => throw new NotImplementedException();
}
public abstract class DynamicCell
{
    public SqlTypeDescriptor Type { get; }
    internal DynamicCell(SqlTypeDescriptor type) => Type = type;
}
public sealed class DynamicCell<T> : DynamicCell
{
    public T Value { get; }
    internal DynamicCell(SqlType<T> type, T value) : base(type.Descriptor) => Value = value;
}
public static class DynamicCells
{
    public static DynamicCell Create<T>(SqlType<T> type, T value) => throw new NotImplementedException();
}
public sealed class DynamicRecord
{
    public ResultShape Shape { get; }
    public ImmutableArray<DynamicCell> Cells { get; }
    internal DynamicRecord(ResultShape shape, ImmutableArray<DynamicCell> cells) => (Shape, Cells) = (shape, cells);
    public T Get<T>(int ordinal, SqlType<T> type) => throw new NotImplementedException();
    public T Get<T>(string alias, SqlType<T> type) => throw new NotImplementedException();
}
public sealed class Projection<TRow>
{
    public ResultShape Shape { get; }
    internal ImmutableArray<IField> Fields { get; }
    internal Projection(ResultShape shape, ImmutableArray<IField> fields) => (Shape, Fields) = (shape, fields);
}
public readonly record struct Row<T1, T2>(T1 Value1, T2 Value2);
public sealed class Query<TRow>
{
    public Projection<TRow> Projection { get; }
    internal Query(Projection<TRow> projection) => Projection = projection;

}
public static class QueryOperations
{
    public static Query<TRow> From<TRow>(this Query<TRow> query, TableLike table) => throw new NotImplementedException();
    public static Query<TRow> Where<TRow>(this Query<TRow> query, Condition condition) => throw new NotImplementedException();
    public static Query<TRow> Join<TRow>(this Query<TRow> query, TableLike table, Condition on, JoinKind kind = JoinKind.Inner) => throw new NotImplementedException();
    public static Query<TRow> GroupBy<TRow>(this Query<TRow> query, params IField[] fields) => throw new NotImplementedException();
    public static Query<TRow> Having<TRow>(this Query<TRow> query, Condition condition) => throw new NotImplementedException();
    public static Query<TRow> OrderBy<TRow>(this Query<TRow> query, params SortField[] fields) => throw new NotImplementedException();
    public static Query<TRow> Distinct<TRow>(this Query<TRow> query) => throw new NotImplementedException();
    public static Query<TRow> Limit<TRow>(this Query<TRow> query, int count) => throw new NotImplementedException();
    public static Query<TRow> LimitLiteral<TRow>(this Query<TRow> query, int count) => throw new NotImplementedException();
    public static Query<TRow> Offset<TRow>(this Query<TRow> query, int count) => throw new NotImplementedException();
    public static Query<TRow> Union<TRow>(this Query<TRow> query, Query<TRow> other) => throw new NotImplementedException();
    public static Query<TRow> UnionAll<TRow>(this Query<TRow> query, Query<TRow> other) => throw new NotImplementedException();
    public static Query<TRow> Intersect<TRow>(this Query<TRow> query, Query<TRow> other) => throw new NotImplementedException();
    public static Query<TRow> Except<TRow>(this Query<TRow> query, Query<TRow> other) => throw new NotImplementedException();
}
public sealed record SqlProfile(DatabaseFamily Family, Version MinimumVersion,
    Version MaximumExclusive, PlaceholderStyle Placeholders,
    ImmutableDictionary<string, string> Settings)
{
    internal IDialectRules? Rules { get; init; }
}
// Full pure node/writer interfaces are fixed in section 6 and Contracts/Nodes.
// This surface excerpt declares their minimal reference names for compilation.
internal interface IDialectRules { }
public sealed class RenderShape
{
    public static RenderShape Empty { get; } = new();
    public RenderShape WithList<T>(ListParam<T> slot, int count) => throw new NotImplementedException();
}
public enum ParameterValueConstraint { None = 0, NonNegativeInt64 = 1 }
public sealed record ParameterOccurrence(SlotId Slot, int ElementIndex, int Ordinal,
    string Name, SqlTypeDescriptor Type)
{
    public ParameterValueConstraint Constraint { get; init; }
}
public sealed record ListParameterShape(SlotId Slot,
    SqlTypeDescriptor ElementType, int Count);
public sealed class RenderedTemplate<TRow>
{
    public TemplateId Id { get; }
    public string Sql { get; }
    public SqlProfile Profile { get; }
    public ImmutableArray<ParameterOccurrence> Parameters { get; }
    public ImmutableArray<ListParameterShape> ListParameters { get; }
    public ResultShape Result { get; }
    internal RenderedTemplate(TemplateId id, string sql, SqlProfile profile,
        ImmutableArray<ParameterOccurrence> parameters, ResultShape result)
        : this(id, sql, profile, parameters,
            ImmutableArray<ListParameterShape>.Empty, result) { }
    internal RenderedTemplate(TemplateId id, string sql, SqlProfile profile,
        ImmutableArray<ParameterOccurrence> parameters,
        ImmutableArray<ListParameterShape> listParameters, ResultShape result)
        => (Id, Sql, Profile, Parameters, ListParameters, Result) =
            (id, sql, profile, parameters, listParameters, result);
}
public static class TemplateBindingExtensions
{
    public static BoundCommand<TRow> Bind<TRow>(this RenderedTemplate<TRow> template, ParameterValues values) => throw new NotImplementedException();
}
public sealed class BoundCommand<TRow>
{
    public RenderedTemplate<TRow> Template { get; }
    public ParameterValues Values { get; }
    internal BoundCommand(RenderedTemplate<TRow> template, ParameterValues values) => (Template, Values) = (template, values);
}
public static partial class Sql
{
    public static Param<T> Param<T>(string name, SqlType<T> type) => throw new NotImplementedException();
    public static ListParam<T> ListParam<T>(string name, SqlType<T> elementType) => throw new NotImplementedException();
    public static Field<T> Literal<T>(T value, SqlType<T> type) => throw new NotImplementedException();
    public static Projection<T> Project<T>(params IField[] fields) => throw new NotImplementedException();
    public static Query<T> Select<T>(Projection<T> projection) => throw new NotImplementedException();
    public static Query<T> Select<T>(Field<T> field) => throw new NotImplementedException();
    public static Query<Row<T1, T2>> Select<T1, T2>(Field<T1> first, Field<T2> second) => throw new NotImplementedException();
    public static Query<DynamicRecord> SelectDynamic(params IField[] fields) => throw new NotImplementedException();
    public static Condition True() => throw new NotImplementedException();
    public static Condition False() => throw new NotImplementedException();
    public static Condition Unknown() => throw new NotImplementedException();
}
public static class SqlRenderer
{
    public static RenderedTemplate<T> Render<T>(Query<T> query, SqlProfile profile,
        RenderShape? shape = null) => throw new NotImplementedException();
    public static BoundCommand<T> RenderAndBind<T>(Query<T> query, SqlProfile profile,
        ParameterValues? explicitValues = null) => throw new NotImplementedException();
}
```

Constructors of `SqlType<T>`, `Field<T>`, `Query<T>` and templates are internal in the
shipping API. Public callers use SqlTypes, table/field factories, Sql.Select and
SqlRenderer. Foundation copies that accessibility and adds only the specified
friend assemblies; the disposable declaration consumer checks the generic surface
and cannot use the internal constructors. `Param<T>` and `ListParam<T>` constructors are internal and their
identity properties read-only; callers cannot fabricate a reused SlotId. Identity
allocation uses Interlocked.Increment per process; IDs are not persisted in schema,
SQL aliases or cross-process cache keys.

Fluent operations are extension methods in the Korda.Orm namespace, while the
immutable data handles live in Contracts. Language owns FieldOperations,
ConditionOperations, QueryOperations and Sql partial facade files; Rendering owns
SqlRenderer and TemplateBindingExtensions. This exact split avoids Contracts →
Language/Types cycles and does not attempt partial classes across assemblies. The
application syntax remains `field.Eq(value)` and `query.Where(condition)`.

The generic overload patterns are fixed, not left for invention: `Ne`, `Lt`, `Le`,
`Gt`, `Ge`, `IsDistinctFrom`, `IsNotDistinctFrom` each have `(T)`, `(Param<T>)`,
`(Field<T>)` forms. Numeric arithmetic is in `NumericFields` with concrete numeric
overloads; text matching/concatenation is in `TextFields`. No unconstrained generic
operator silently converts text to numeric SQL. Row arities 1–22 use the shown
`Row<T1,...,TN>` / `Select` pattern and generated tuple-member factories. The
expressions packet enumerates the exact initial operation set and type rules.

`SqlTypes.Define<T>` requires Descriptor.ClrType to equal typeof(T), a nonempty
stable SQL ID and valid facets. Nullable value representations require SQL Nullable;
a NonNull value type cannot represent SQL Nullable. NullableReference changes SQL
nullability while the runtime CLR Type remains typeof(T). These factories do not
invent provider encodings: a custom SQL ID still needs the statically registered
codec/snapshot contract. `Nullable` preserves ID/facets and changes CLR type to T?.

Scalar Select returns Query<T>. Execution supplies fixed BCL scalar mappings; one
result column is required and its declared alias is used unchanged. Closed Row
arities 1–22 use consumer-generator registrations: the generated module initializer
calls RowMappings<T1,...,TN>.EnsureRegistered(), whose unique closed generic static
constructor registers one RowCompiledMapping instance. Multiple assemblies can
request the same registration safely. An assembly-level DbCompileRow attribute
roots a known closed row hidden behind a generic helper. There is no attempt to
register every possible open generic combination or construct one by reflection.

ResultShape.Columns is physical and Members is logical. Flat validates contiguous
columns/unique aliases and creates one Scalar member of width1 per column. Nested
required/optional rows have explicit ranges; optional presence is first. Nested
RowColumns/RowMembers are relative to that group's start; outer ranges are absolute.
Collections have physical width1 and separate JSON member indices/arity. Bind checks
logical members against DTO metadata; Tokenize checks all physical columns once.
Only present children invoke their logical non-null read delegates.

SelectDynamic freezes an explicitly runtime-selected scalar field list into
Query<DynamicRecord>. Its shape is still typed and known at render/bind time; it
creates no CLR type. DynamicRecord owns one DynamicCell<T> per selected column.
Get<T> requires exact SQL descriptor/carrier agreement and a valid ordinal or unique
Ordinal alias; mismatch fails KORM-MAP-002. The provider prebinds closed dynamic
cell reader delegates for its supported scalar IDs; unsupported or nested dynamic
cells fail before dispatch. A generated DTO is not required for this explicit
allocation-bearing path. No ExpandoObject, runtime class emission or reflected
getter is involved. Result arrays/bytes are owned values, never borrowed reader
buffers.

`Sql.Project<T>` is the explicitly runtime-validated projection entry: it preserves
each field's typed descriptor and validates it against generated Mapping<T> before
execution. The generator also emits `<DtoName>Projection.Create` with one typed
Field parameter per member/constructor argument, giving a compile-time checked
entry without requiring the DTO to be partial or the caller to write a mapper.

### Mutation and declared-SQL surfaces

The exact mutation builders/extensions are fixed in Plan ORM-DML and are part of
this contract: Mutation is the abstract nonreturning base; InsertBuilder,
UpdateBuilder and DeleteBuilder derive from it. ReturningMutation<T> is separate
and carries Projection<T>. SqlRenderer.Render(Mutation,profile,shape) returns
RenderedMutationTemplate; RenderAndBind returns BoundMutation. Corresponding
ReturningMutation<T> overloads return the existing typed template/command.
RenderedMutationTemplate exposes Id/Sql/Profile/Parameters/ListParameters and
Bind(values); its old internal constructor delegates an empty list-shape array
to the new constructor carrying the same ListParameterShape data as a query template;
BoundMutation holds it, values and the same private single-consumption state.
Mutation/BoundMutation Execute/ExecuteAsync return int/Task<int> through Dapper's
nonquery endpoint. ReturningMutation<T> uses ToList/ToListAsync/StreamAsync through
the same typed factory path as Query<T>, never Execute that discards returned rows.

The independent explicit SQL entry is fixed in Rendering:
`SqlTemplates.Declare<T>(string sql, SqlProfile profile,
ImmutableArray<ParameterOccurrence> parameters, ResultShape result)` returns
RenderedTemplate<T>; `DeclareMutation(string sql, SqlProfile profile,
ImmutableArray<ParameterOccurrence> parameters)` returns RenderedMutationTemplate.
Keep these scalar-only overloads and add exact overloads:

```csharp
public static RenderedTemplate<T> Declare<T>(string sql, SqlProfile profile,
    ImmutableArray<ParameterOccurrence> parameters,
    ImmutableArray<ListParameterShape> listParameters, ResultShape result);
public static RenderedMutationTemplate DeclareMutation(string sql, SqlProfile profile,
    ImmutableArray<ParameterOccurrence> parameters,
    ImmutableArray<ListParameterShape> listParameters);
```

The original overloads pass ImmutableArray<ListParameterShape>.Empty. An expanded
list occurrence requires the matching explicit shape entry; it cannot infer zero
arity or a logical list count from the SQL text. Validate nonempty SQL, profile, contiguous ordinals/names, slot/type consistency,
result ranges and declared limits. Do not parse SQL or claim the factory proves
placeholder correspondence, statement semantics or safe interpolation: the caller
explicitly owns those declarations. The executor still validates values/mapping/
provider/lifetime. Fingerprint domain declared-sql-v2 includes exact SQL plus its
profile/layout/list shapes/occurrence constraints/result. This permits SQL + typed parameters + handwritten static
mapping without constructing a Fluent query or requiring a generator.

## 4. Values, snapshots and structural lists

### Internal handle construction boundary

Contracts owns the immutable payloads as well as the public handles, avoiding a
Contracts-to-Language dependency. In addition to the compact declarations above,
the implementation adds these internal constructors/properties, with the same
friend-assembly list: Field<T>(SqlType<T>, SqlNode, ParameterValues),
Condition(SqlNode, ParameterValues), Query<T>(Projection<T>, QueryNode,
ParameterValues), and Table(RelationId, SqlName, string? alias,
ImmutableArray<TableKeyDefinition> keys). Each has readonly
Node and Captured properties; Table exposes an internal TableNode. QueryNode is the
abstract base of SelectNode and SetNode; DmlNode is the base of the three mutation
nodes. Public methods never accept an arbitrary SqlNode. Table.Define allocates a
RelationId; As allocates a new one and Column constructs its ColumnNode against
that table instance. Table.Define(name) declares no keys. The overload freezes the
ordered column-name lists and rejects empty/duplicate columns or multiple primary
keys; As preserves that metadata while allocating the new RelationId. Generated
schema supplies actual declared primary/unique column keys. Expression indexes
are not column keys; partial keys never establish presence or at-most-one proofs.
AllNotNull must be true for a key-based outer-row presence proof. A complete
equality restriction on one nonpartial unique key can establish SQLite scalar
cardinality; a nullable key requires proof that each restricted value is non-NULL.
Manual metadata is an explicit caller assertion and is not a live schema or
uniqueness verification guarantee. Collect does not require a key proof; its
ordering contract and ties are fixed by ORM-NESTED. Projection stores frozen
fields and the union of their values.
ParameterValues.MergeCaptured(left,right) is internal, rejects distinct cells for
one SlotId, and is the sole merge helper used by every language task. Explicit
invocation values cannot override a captured slot accidentally; conflicting cells
fail KORM-BIND-002. With on the final snapshot is the deliberate replacement API.

Every field/condition/query wrapper contains an immutable node reference and an
immutable captured-value sidecar. The node graph contains only logical slot IDs,
types and explicit SQL literals. `field.Eq(value)` allocates a fresh typed slot and
adds `BoundValue<T>(slot, value)` to that sidecar. Combining conditions unions their
sidecars by SlotId; the same captured cell can be shared, while incompatible cells
for the same identity fail. ParameterValues.With returns a new snapshot replacing
that slot; builder Add rejects a duplicate slot instead of silently choosing one. A renderer visits nodes only and never stores the sidecar in
the returned template. `RenderAndBind` joins captured and explicit values once,
derives list cardinalities, renders, and binds that snapshot. Only slots referenced
by the final layout are bound; unused values in a known argument superset are
allowed and never become DbParameters. A typo still fails if a required slot is
missing. This supports optional predicates without rebuilding an argument schema.

The implementation of ParameterValues uses an immutable array of typed cells plus
a SlotId-to-index lookup created during freeze. The mutable builder is single-owner
and never escapes. `With` is a small-copy convenience; large or generated argument
sets use `Build` and freeze once. A cell retains its typed SqlType<T> and T value.
Its internal `ParameterValues.Accept(ParameterOccurrence occurrence, IParameterValueVisitor visitor)` dispatches to the concrete cell, which invokes
`visitor.Visit<T>(type, value, occurrence)`; this dispatch requires no reflection or
MakeGenericType. Only the provider adapter converts to its DbParameter representation.
Normal ADO.NET Value assignment may box value types; typed NpgsqlParameter<T> can
retain T. Neither path is described as universally allocation-free.

Snapshot policy is attached directly to Contracts.SqlType<T> as the internal
Func<T,T>? Snapshot; Contracts never calls back into a Types registry. Define<T>
without a policy attaches identity only to the fixed BCL scalar/nullable whitelist
and a copying policy to byte[]. Unknown custom types, including structs containing
references and arbitrary arrays, retain a null policy for result-only descriptions.
Capturing such a nonnull input fails KORM-BIND-005 until an explicit policy is
supplied. IsValueType is never evidence of deep immutability.

Define<T>(descriptor, Func<T,T>) rejects a null callback. The alternative
Define<T>(descriptor, SqlType<T> snapshotSource) copies the source's policy while
validating the new descriptor; this is the public seam used by generated consumers
that cannot access internal Snapshot. It does not invent a missing source policy.
Nullable lifts the original policy with null bypass; NullableReference likewise
preserves the policy and bypasses accepted null. A missing policy stays missing.
The policy is not part of SQL descriptor equality or template fingerprinting.

With/Add/Eq(value) capture validates input nullability, bypasses accepted null or
calls the policy exactly once, validates its returned value and stores private T.
A required input or copied value that is null fails KORM-BIND-004. Missing/throwing
snapshot policy fails KORM-BIND-005 with its original exception. WithList/AddList
consume the source once and apply the element policy once per input element.
Bind, MergeCaptured and RenderAndBind reuse already frozen cells and do not call
snapshot delegates again. ParameterValues has no public getter exposing a private
mutable T graph. Delegate implementations and provider conversions must be pure.

Types.ValueSnapshots.Array<TElement>(SqlType<TElement>) returns the exact
Func<TElement[],TElement[]> copier: allocate one same-length array, preserve order,
validate each element's nullability and use its declared snapshot policy. Missing
element policy fails instead of shallow-copying an unknown mutable element.
Advanced SqlArray.Create(elementType,values) owns its frozen array and returns
copies of mutable elements through public access; its explicit whole-value identity
policy is therefore safe. JsonCodec<T>.Snapshot serializes with JsonTypeInfo<T>,
then deserializes a private T graph with the same metadata. ParameterValues retains
that private T, and the provider later serializes it for transport. This deliberately
incurs a capture serialization/deserialization and a transport serialization; it
is not an immutable-JSON-byte cell or a zero-copy promise. An explicit immutable
JSON value wrapper may use its declared identity policy instead.

For an expanded list, ElementIndex identifies the element in its one frozen typed
list. The final occurrence ordinal increases for each emitted reference, including
duplicates introduced by a validated lowering. An empty IN emits FALSE; empty
NOT IN emits TRUE; a nonempty NULL-bearing list retains SQL three-valued semantics.
Render requires its structural arity; Bind compares exact actual length and fails
`KORM-BIND-003` before creating a command when it differs. A native array expression
uses a scalar typed array slot and an explicit array operation, not implicit IN
rewriting by Dapper or a provider.

## 5. Fixed node layout and semantic passes

All internal nodes derive from `SqlNode(NodeKind Kind)`. They are immutable sealed
records. Arrays are ImmutableArray values constructed from copies, never wrapped
mutable caller arrays. Use these node records and owning task paths:

The table's owner means the semantic implementation owner; Foundation places the
record declarations in the corresponding Contracts/Nodes file before parallel
work starts. That owner later proposes a reviewed contract edit if a missing field
is discovered instead of adding a second incompatible node type in its assembly.

| Owner | Node records and ordered fields |
| --- | --- |
| Types/query | `ParameterNode(SlotId,SqlTypeDescriptor)`, `LiteralNode(TypedLiteral,SqlTypeDescriptor)`, `AliasNode(SqlNode,string)`; `TableNode(RelationId,SqlName,string? alias,ImmutableArray<TableKeyDefinition> keys)`; ColumnNode includes its optional read ConversionId as fixed in language-surface |
| Expressions | Compare/Junction/Not/NullTest/In plus the exact Between/Arithmetic/Function/Cast/Nullability/Case/Like/Row records in language-surface; result-producing nodes carry explicit ResultType and ConversionId |
| Query | Exact SelectNode with Qualify, DistinctSpecNode and LockClauseNode; JoinNode stores only Right/On, never repeats the already visited left prefix; SetNode preserves its own Order/Limit/Offset/Ctes tail |
| Relational | Exact CteDefinition/Reference, DerivedTable, WindowFrame/Window/NamedWindow, Over, Exists and ScalarSubquery records in language-surface; CTE body may be the explicitly permitted query or returning mutation |
| DML | Exact Assignment/ConflictTarget/Conflict/InsertSource/Insert/Update/Delete/Excluded/ProjectionItem/ReturningProjection records in language-surface; AllowAllRows and Ctes are explicit data |
| Advanced/nested | Exact records in ORM-ADVANCED-TYPES/ORM-NESTED, using the same scope/type/lowering visitors; NestedJsonMember includes scalar-leaf ConversionId |

The common visitor uses a NodeKind switch and exhaustively dispatches the record's
fields. Unknown tags are `KORM-MODEL-001`, never arbitrary ToString output. No
reflection visitor, mutable parent pointer or active driver object is stored.

Pass order is fixed: (1) validate descriptor/slot consistency and lexical scopes;
(2) validate degree, aggregate/grouping and expression context; (3) select checked
profile lowerings; (4) validate the lowered graph again; (5) render SQL, occurrences
and result columns in one traversal; (6) freeze and publish the atomic template.
Failure at any pass returns no executable template. A lowering creates new nodes
and reuses immutable children; it does not mutate the caller's graph.

ScopeFrame contains a relation-ID set, CTE-ID map and parent pointer. An ordinary
subquery resolves local IDs then allowed parent IDs. A non-lateral derived table
cannot capture siblings; a lateral relation can capture preceding FROM bindings.
Alias text is an emitted name, not relation identity. Same-scope duplicate aliases
fail; self joins require distinct aliases/RelationIds. CTE names are allocated and
checked before visiting definitions; only a declared recursive reference can bind
the current recursive definition. Projection aliases resolve in allowed ORDER BY
contexts but are not automatically visible in WHERE.

Grouping is deliberately deterministic: every nonaggregate selected/having/ordered
expression must be a grouping expression or composed solely from grouping keys and
constants. This baseline does not infer functional dependencies from database keys.
Nested aggregates, aggregates in WHERE and window functions in forbidden contexts
fail before rendering. Explicit COUNT has Int64 result and non-null zero; SUM/MIN/
MAX and other nullable aggregates keep their declared SQL empty-set semantics.
Integer SUM has nullable decimal carrier and conversion ID aggregate.int-sum.decimal;
decimal SUM uses aggregate.decimal-sum.decimal, exact numeric AVG uses
aggregate.numeric-avg.decimal, and float/double SUM/AVG use aggregate.floating.double.
Provider closed conversions are checked. SQLite allows integer SUM(Int64 storage
converted exactly to decimal), rejects exact decimal SUM/AVG/integer AVG, and permits
an explicitly Double-cast approximation. Do not silently cast/clamp a wide sum.

## 6. Rendering algorithm and identity

The assembly seam is fixed in Contracts:

```csharp
internal interface IDialectRules
{
    DialectCapabilitySet DescribeCapabilities(SqlProfile profile);
    SqlNode Lower(SqlNode root, SqlProfile profile);
    void Write(SqlNode node, ISqlWriter writer, int parentPrecedence);
}
```

The exact DialectCapabilitySet/entry/enums, shared catalogue hash/validator IDs
and immutable profile/transport rules are in precompile-coverage section3.3.
Foundation declares those records; Language Expansion and dialect owners implement
its one generated capability model, never a parallel renderer/compiler registry.
ISqlWriter exposes SqlProfile Profile {get;}, void Write(string),
void Visit(SqlNode,int), void VisitCore(SqlNode,int), string Quote(SqlName), and
string NextParameter(SlotId,int,SqlTypeDescriptor), plus
string NextParameter(SlotId,int,SqlTypeDescriptor,ParameterValueConstraint).
The old overload forwards Constraint=None. RenderContext implements both.
Each Profile.Create() attaches its immutable static rules instance directly to
SqlProfile.Rules. Rendering consumes that interface and has no project reference
to any concrete dialect or Nested implementation. There is no assembly scan,
module initializer or global registration race. A metadata-only profile created
through its public record constructor can be used with declared SQL; Fluent Render
requires Rules and otherwise fails KORM-DIALECT-001 with the profile factory name.
Rules validate their family and fixed rules_version=0.3.0 setting. A dialect handles a special node
or calls VisitCore, which dispatches the common writer without calling that same
dialect method again. Recursive children use Visit and therefore regain dialect
dispatch. All shared interfaces/nodes live in Contracts; dialect projects never
reference Rendering. The common renderer validates the original graph and obtains
DescribeCapabilities once. ExpansionLowering.BeforeDialect resolves named windows,
QUALIFY before DISTINCT ON, and the declared join/quantifier/aggregate/scalar
rules in the exact order from precompile-coverage section3.3. Each dialect Lower
then invokes NestedLowering(root,profile), a pure transform in Nested, followed
by its own lowering. ExpansionLowering.AfterDialect handles only its declared
new-node closure; it cannot reintroduce a Nested or dialect-specific node requiring
an already completed stage. Revalidate before the single SQL/layout traversal.
A violated stage invariant fails; do not iterate arbitrary rewrites to a fixed point. Nested accepts no RenderContext
and owns no connection. Templates copy profile metadata with Rules cleared; rules
instances are not retained by the execution boundary. These directions prevent
Rendering/Dialect/Nested reference cycles and allow renderer acceptance with a
fixed contract fake before concrete dialect implementations are ready.

RenderContext owns one StringBuilder, occurrence list, result list, immutable
profile and scope stack. It is created per call and discarded afterward; no shared
builder or pooled memory escapes. `Write(string)`, `Visit(SqlNode)`, `Quote(SqlName)`
and `NextParameter(slot, elementIndex, type)` are the only primitive emitter seams.
Precedence is represented by numeric levels; parenthesize a child when its level is
lower than its parent or when equal precedence would change associativity. Set
operations always preserve explicit child grouping, including mixed UNION/EXCEPT.

`NextParameter` appends exactly one occurrence and returns its placeholder. PG's
ordinal in text is index+1 and the provider binds positionally; the occurrence Name
is empty for PG and `p{index}` elsewhere. Named dialects emit `@` plus that name.
Parameter identity never depends on the user's diagnostic name. String literals
are allowed only through explicit Literal nodes and the dialect literal encoder;
ordinary scalar values never enter SQL text. Limit(int) captures an Int32 parameter;
LimitLiteral(int) is an explicit nonnegative structural literal, included in the
fingerprint. Only a literal0/1 can supply SQLite scalar-subquery cardinality proof;
a runtime limit parameter does not acquire that proof.

The result descriptor is built while emitting the final projection/RETURNING list.
Each output has an explicit quoted alias; the provider cannot case-fold it behind
the mapper. No SELECT * is generated for a typed projection. Ordinals are zero-based
and contiguous. Qualifiers/identifiers are separate segments and quote characters
are escaped by doubling according to the selected dialect.

TemplateId is a SHA-256 fingerprint of a versioned canonical binary description:
node tags, ordered children, normalized first-use slot numbers and SQL types/facets,
explicit literal values, aliases, profile/settings, list arities and result shape.
Use UTF-8 length-prefixed strings and little-endian numeric encodings; never CLR
GetHashCode, dictionary iteration order or debug SQL. It is diagnostic/compatibility
identity, not permission to bind another query's SlotIds. The baseline has no global
cross-query template cache. A caller explicitly holds one template and supplies its
declared slots for each invocation.

### Occurrence constraints and logical list shapes

A direct scalar ParameterNode used as the complete window offset carries
Constraint=NonNegativeInt64 on that occurrence. A parameter reused in an ordinary
predicate has Constraint=None there. Do not constrain a parameter merely because
it occurs inside SQL arithmetic: n=-2 in n+5 can be a legal offset. SQL-computed
offset results retain the database's validation. Literal offsets keep their
existing immediate constructor guard. The constraint never becomes a global
facet or mutation of the logical Param descriptor.

Render/Declare/FromCompiled reject unknown enum values or a NonNegativeInt64
occurrence unless ElementIndex=-1 and its type is the nonnullable CLR long carrier
with the integral SQL descriptor; invalid metadata is KORM-BIND-002. Encode the
constraint's stable Int32 value after the occurrence type in both version-2
fingerprints and carry it explicitly through compiler manifests/generated source.

Before lowering, enumerate the final logical query's actually referenced ListParam
nodes in deterministic semantic preorder. Record each distinct logical slot once
as ListParameterShape with its element descriptor and requested RenderShape count.
Count must be nonnegative. This includes Count=0 and entries whose SQL occurrences
are removed by a lowering. A clause already replaced in the immutable source
query is not part of that final logical graph. Bind validates all listed slots in
this order before physical occurrences: missing frozen list is KORM-BIND-001,
non-list/wrong descriptor or closed T is KORM-BIND-002, wrong count is KORM-BIND-003.
An empty declared list still requires a frozen empty list; missing is not empty.
No current list value is enumerated or snapshotted during this check.

Store that array in both template kinds. Each expanded-list physical occurrence
must reference an entry with the same element descriptor and an index in
[0,Count). Scalar occurrences cannot alias one of those logical list slots. An
entry may have zero surviving physical occurrences, but duplicate/conflicting
entries are invalid. A zero-count entry cannot have any physical element. Compare
and hash the complete array; do not reconstruct it from final parameter strings.
Shape-v2 first assigns logical slot ordinals during the existing node traversal,
then appends previously unseen list-shape slots in the array's semantic order.
Encode normalized slot, portable element type and Count for every entry. The same
identity map is used by SQL layout, list shapes and explicit-token bindings.

Contracts owns internal ParameterConstraintValidator.Validate<T>(SqlType<T> type,
T value, ParameterOccurrence occurrence). None performs no value check;
NonNegativeInt64 first validates the metadata, then rejects a negative long with
KORM-BIND-005. The generated closed long branch uses a proven typeof(T)==typeof(long)
check before Unsafe.As<T,long>(ref value); it performs no boxing, reflection or
unchecked cross-type access. Public ParameterCapture.Validate<T>(in
CapturedParameter<T> value,ParameterOccurrence occurrence) checks initialized token
and exact descriptor, then calls that helper. It neither snapshots nor resolves a
provider. Runtime Bind's typed visitor, normal execution preflight and the compiled
writer use this same validator; provider codecs retain their separate validation.
The original explicit Bind/RenderAndBind boundary remains observable. A rewritten
bind must perform these pure checks there, before later session/token arguments.

ParameterValues' public GetCaptured/GetCapturedElement/ValidateCapturedList
infrastructure is fixed in compile-time-design section5.4. Internal
ValidateListShapes(ImmutableArray<ListParameterShape>) uses the existing frozen
list-cell descriptor/count and per-slot lookup to implement the non-generic Bind
pass. It does not discover CLR types or copy list elements. Compiled explicit-value
sites retrieve opaque typed tokens through the original runtime Param handle,
then attach them to generated local layout ordinals; a normalized ordinal is
never used as a lookup key in the caller's ParameterValues.

## 7. Execution facade and state transitions

The public execution namespace is `Korda.Orm.Execution`. Before admission or
command creation, the common facade compares complete selected template/session profiles,
including rules_version and the MySQL/Maria command_transport=mysqlconnector.text
setting. Provider services validate their fixed fresh-command/non-Prepare transport;
a missing or altered setting is KORM-EXEC-001. Runtime and compiled factories both
return CanPrepare=false, so this check introduces no runtime AST or dialect lookup.
Auto profile selection occurs earlier: an exact candidate uses compiled execution;
a proved profile miss may replay frozen values through the public generated-code
bridges before normal rendering. Explicit templates still reject a mismatched
session, and an execution error never selects another path or retries.
ProviderServices adds
ValidateConnection(DbConnection,DbTransaction?), ValidateValue<T>(SqlType<T>,T,
ParameterOccurrence), BindReader<T>(SqlTypeDescriptor,string?) returning
Func<DbDataReader,int,T>, ValidateReaderColumn(DbDataReader,int,ResultColumn,RowMember),
and BindDynamicReader(SqlTypeDescriptor,string?) returning
Func<DbDataReader,int,DynamicCell>, alongside the packet's Profile/Capabilities/
Commands/ValidateParameter/ValidateResult declarations. Connection validation runs
at session construction and preflight; typed value validation runs before admission.
Static conversions are pure, deterministic and side-effect-free, so preflight and
parameter creation can share their validation without a hidden mutable cache.
Profile equality compares family/version interval/placeholders and settings sorted
Ordinal by content, never ImmutableDictionary reference equality.

Execution owns the sole immutable ProviderCodecCatalog and its builder. Exact
IProviderWriteCodec<T>/IProviderReadCodec<T>, AddWrite/AddRead/Build and lookup
signatures are fixed in ORM-EXECUTION. Keys are SQL identity and optional read
conversion ID; buckets retain statically closed invariant interface entries and
select the requested T without reflection, a Type-key dictionary or MakeGenericType.
Invalid/duplicate registrations fail KORM-TYPE-001 while constructing the catalog.
The three provider service constructors take (profile,catalog), and their ordinary
session factories use explicit DefaultCodecs. A custom caller copies a default
catalog in the builder and adds complete closed entries; it cannot overwrite one
silently. Types/AdvancedTypes provide pure factories/conversion helpers, not a
second runtime registry. Execution friend access is limited to the three named
provider assemblies and explicitly named tests.

Before binding a scalar reader, combine RowMember and ResultColumn conversion IDs:
if one is null use the other; if both match Ordinal use it once; if both are nonnull
and differ fail KORM-MAP-002. BindReader receives that effective ID. Alias,
CTE/derived, scalar-subquery, OVER and nested scalar leaves preserve lineage;
CASE/Coalesce/row and set compatibility enforce the fixed matching-ID rules.
Known checked conversion failure is KORM-TYPE-005; required DBNull is MAP-003.

A collection's physical payload uses ReadOnlyMemory<byte> and the dedicated
nested.payload.utf8 read ID with the profile's actual JSON/JSONB/TEXT identity.
The closed codec returns owned strict UTF-8 for the bounded decoder, not a guessed
DTO reader. Optional-row presence is logical Int64 with explicit SQL BIGINT /
INTEGER / SIGNED casts for PG / SQLite / MySQL-Maria and a synthetic long RowMember.
These physical plans are validated once by the outer Tokenize. Decoder budgets
bound accepted data/objects; they do not promise to prevent provider buffering.

Fixed endpoints are:

```csharp
public sealed record CommandOptions(int? TimeoutSeconds = null);
public sealed class OrmSession : IAsyncDisposable
{
    public static OrmSession Borrow(DbConnection connection, SqlProfile profile,
        ProviderServices services, DbTransaction? transaction = null,
        CommandOptions? options = null);
    public static OrmSession Own(DbConnection connection, SqlProfile profile,
        ProviderServices services, CommandOptions? options = null);
    public ValueTask DisposeAsync();
}
public static class QueryExecutionExtensions
{
    public static List<T> ToList<T>(this BoundCommand<T> command, OrmSession session);
    public static List<T> ToList<T>(this BoundCommand<T> command, OrmSession session, CompiledMapping<T> mapping);
    public static List<T> ToList<T>(this Query<T> query, OrmSession session);
    public static Task<List<T>> ToListAsync<T>(this Query<T> query,
        OrmSession session, CancellationToken cancellationToken = default);
    public static IAsyncEnumerable<T> StreamAsync<T>(this Query<T> query,
        OrmSession session, CancellationToken cancellationToken = default);
    public static Task<List<T>> ToListAsync<T>(this BoundCommand<T> command,
        OrmSession session, CancellationToken cancellationToken = default);
    public static IAsyncEnumerable<T> StreamAsync<T>(this BoundCommand<T> command,
        OrmSession session, CancellationToken cancellationToken = default);
}
```

The facade declarations above are the normative product signatures. Their bodies
are specified by the execution packet and mature Runtime calls; they are not
claimed to be the exact connection-only signatures of every research prototype.
ProviderServices is an immutable execution-infrastructure object containing the
profile matcher, CommandFactory<BoundArguments>, declared scalar/advanced codecs
and driver capabilities. Provider factories create it; ordinary applications do
not assemble its fields. Its precise factory members are fixed in ORM-EXECUTION.

For every call: reject a disposed session; honor pre-cancellation; render/bind if
given a Query; validate profile, slot set/types/list arity and projection mapping;
acquire the session's one-operation lease; construct the Dapper command with Text
and the specified timeout; invoke its buffered or streaming method. Release the
lease in a finally after the mature operation/enumerator disposes. No execution
path traverses AST after rendering or parses SQL to rediscover parameters.

An owned session disposes its connection on DisposeAsync; a borrowed session never
disposes the caller connection/transaction. Both preserve Dapper's initial
open/closed-state policy per operation. Concurrent use fails `KORM-EXEC-002` before
sending; it does not queue or create a private scheduler. The lease transitions are
Idle → Active → Idle, with Disposed terminal. DisposeAsync during Active fails
`KORM-EXEC-003`; callers must finish/dispose the active stream first. This avoids
silently cancelling another caller or racing driver disposal.

A streaming wrapper is lazy, single-use and single-enumerator. Its first
GetAsyncEnumerator atomically claims it; another attempt fails KORM-EXEC-004.
MoveNextAsync overlap fails KORM-EXEC-005. It forwards enumeration to the mature
Dapper iterator and forwards DisposeAsync exactly once. Buffered Query calls may be
invoked again; each call creates a fresh bound invocation. A reusable template may
bind again. BoundCommand contains one internal shared atomic InvocationState; after
preflight and session admission, its first 0→1 transition consumes it. A later
attempt fails KORM-EXEC-006 even after another session becomes idle. Pre-cancellation
and failed preflight do not consume it; failure after dispatch does. A failed
command admission releases any session lease it acquired. For a stream, command
admission occurs on first MoveNext, not when creating its wrapper.

Errors preserve the provider exception as the original exception whenever no
Korda-specific context is needed. A conversion/shape wrapper retains InnerException
and ordinal/alias/expected type, never the parameter value. Cancellation and timeout
are not rewritten into successful empty results. Commit failures can have unknown
outcome; there is no retry. Transactions/savepoints use explicit driver operations
through the session/provider APIs described in the provider packets.

## 8. Diagnostic vocabulary and required outcomes

| Code | Condition | Detection / required outcome |
| --- | --- | --- |
| KORM-MODEL-001 | Unknown node tag or inconsistent descriptor | Pure validation; no SQL template |
| KORM-SCOPE-001 | Unbound relation/CTE or forbidden correlation | Pure scope pass; identify offending expression path |
| KORM-SCOPE-002 | Duplicate alias or invalid qualified identifier | Construction/scope validation |
| KORM-QUERY-001 | Invalid grouping/aggregate/window context | Pure semantic pass |
| KORM-QUERY-002 | Incompatible set degree/type or DML assignment | Generic compilation where expressible, otherwise pure validation |
| KORM-QUERY-003 | Update/Delete has neither Where nor explicit AllRows | Pure validation; no executable mutation |
| KORM-QUERY-004 | Invalid window frame/order/bound combination | Pure validation before lowering |
| KORM-BIND-001 | Missing required slot | Bind/preflight, before DbCommand creation |
| KORM-BIND-002 | Conflicting slot/type or duplicate builder entry | Bind/preflight; same label alone is never a collision |
| KORM-BIND-003 | Expanded-list arity differs from template | Bind/preflight; SQL is unchanged |
| KORM-BIND-004 | Null supplied to a required slot | Bind/preflight, retaining declared SQL type for nullable NULL |
| KORM-BIND-005 | Missing codec/snapshot or invalid value facet | Preflight; no reflection fallback |
| KORM-EXEC-001 | Profile/transaction/timeout mismatch | Before sending SQL |
| KORM-EXEC-002..006 | Concurrent session, active disposal, repeated stream, overlapping MoveNext, reused BoundCommand | Exact transitions in section 7 |
| KORM-MAP-001 | Missing or duplicate static mapping registration | Get/Register; no dynamic mapper creation |
| KORM-MAP-002 | Projection mismatch or missing result codec/read conversion/closed type | Preflight; first-row Tokenize validates actual columns |
| KORM-MAP-003 | Required result NULL | Before returning that row; preserve underlying cause |
| KORM-TYPE-005 | Known value/conversion fails its checked representation | Preflight for inputs or before returning that row for outputs; retain cause |
| KORM-DIALECT-* | Unsupported clause/lowering precondition/version | Before rendering/execution, as enumerated by dialect packets |
| KORM-TYPE-*, KORM-NESTED-*, KORM-PARSER-* | Specialized type, nesting or optional parser violation | Defined by the corresponding packet and source mapping |
| ORMGEN* | Generator diagnostics | Exact IDs, source locations and fix instructions in generation-integration.md |

Exceptions use `KordaOrmException` with `Code`, `Operation`, optional `ExpressionPath`,
optional `ColumnOrdinal`/`ColumnAlias`, `Profile`, and InnerException. Invalid public
arguments use ArgumentException/ArgumentOutOfRangeException with the corresponding
code in Data["KordaCode"]. Cancellation uses OperationCanceledException. Error
messages contain type/shape metadata, not SQL values or credentials.

## 9. Required cross-module examples

The canonical fixture has departments `(1,Engineering),(2,Operations)` and users
`(1,Alice,32,1,1),(2,Bob,18,1,1),(3,Carol,NULL,0,2),(4,Dana,44,1,2),
(5,Eve,18,1,NULL)`. Columns are explicit BIGINT/text/nullability metadata; projection
members are `long Id`, `string Name`, `long? Age`. Individual dialects define exact
quoting and boolean transport, without changing these intended values.

| Case | Required input and result |
| --- | --- |
| Optional composition | Active=1 returns IDs 1/2/4/5; add Age>=20 returns 1/4; add Name=Alice returns 1; parameter order follows final SQL |
| Identity | Use the same slot in two predicates: two physical occurrences, one logical value; distinct slots both named `id` retain values 1/2 |
| NULL | `Age.Eq(nullableNull)` returns no rows; `Age.IsNull()` returns ID3; result Age for Carol remains null, never numeric zero |
| Lists | IN []→none, [2]→2, [1,3,5]→1/3/5; changed bound arity fails KORM-BIND-003 |
| JOIN | Left join returns five rows; Eve's department is NULL; absent nested department differs from a present row with nullable members |
| Aggregate | Department counts both 2; max ages Engineering32/Operations44; COUNT(empty)=0 and SUM(empty)=NULL |
| Reordered projection | SQL aliases Name/Id/Age map to the same known User DTO using generated tokens; unexpected alias/duplicate/missing member fails |
| Empty projection mismatch | Empty result returns empty collection; no claim of first-row Tokenize running; direct-reader oracle separately checks schema |
| Resource | Early stream break disposes reader/command, releases session lease and permits the next query; owned/borrowed connection disposition follows section 7 |
| Transaction | Insert ID6 inside a caller transaction is visible there, rollback restores five; committed age change persists; commit failure is not automatically retried |
| AOT | Known DTO classes, records/init and generic facade calls run from native executable; object-template DynamicParameters remains a required failing control |

The final consumer generator roots each referenced CompiledRow(rowType,registrarType,mappingIdentity)
marker by a direct registrar.EnsureRegistered call. That public registrar has one
explicit static constructor and a NoInlining entry; declaring and consumer module
initializers call the same entry. The observed library-only Native AOT failure is
recorded in generation-integration; merely referencing a DTO type does not promise
its library initializer ran. Without generation, callers use explicit static
registration/mapping. Built-in BCL scalars are rooted lazily by Mapping<T>.Get through
BuiltInMapping<T>'s explicit static initialization and a fixed typeof(T) equality
list, not an assembly scan. Preserve an already registered manual mapping.

The original-library probe used repeated named-parameter reuse. The product policy
here intentionally emits one physical occurrence per textual occurrence; do not
copy that probe's shortcut into the renderer. Likewise the probe's small AST and
permissive manually written row factory are not substitutes for the immutable
model, strict generated mapper or final packet acceptance.

## 10. What remains an implementation activity

Implementers write the specified files, port the cited algorithms, integrate the
pinned mature Runtime, run the stated local/native/database cases and correct bugs.
They do not choose another execution engine, change parameter identity, weaken NULL
semantics, invent API names or resolve packet dependency contradictions on their own.
A new requirement returns through a reviewed contract-version change and affected
packet update. Internal optimization may change storage only after measured evidence
and without changing these public/semantic contracts; no packet requires speculative
pooling or a replacement single-result execution loop. The source-derived multiple-result
loop is the precise C09 exception, with its own attribution and failure tests.


## 11. Third-round compiler integration

ORM-C07/ORM-C08 and compile-time-design are normative additions to this shared
surface. Add Contracts/Compilation portable identity, CapturedParameter<T>,
ParameterCapture and SqlPrecompileAttribute; Language/Semantics non-generic shared
construction; Rendering FromCompiled/FromCompiledCommand; Execution/Compiled
PreparedParameterWriter, CompiledArgumentFactory, CompiledQuery and
CompiledCommand; and Compiler/Precompile.Build projects. The precise declarations,
fields, input/output protocol, diagnostics and stage ordering are fixed there.

The runtime Fluent implementation uses the same capture helper and semantic
builder as compile-time lowering. The compiler host never constructs unknown
Field<T> through reflection or executes application initializers. Shared SQL
validation/equality/rendering use portable CLR identity, not RuntimeClrType.
Template canonicalization is korda-sql-shape-v2 with deterministic alpha-renamed
relation/slot identities and preserved repeated-slot relationships.

Normal and compiled buffered async facades have a non-async outer preflight/
admission method and a shared async completion/cleanup helper. This fixes the
synchronous throw boundary on both paths. Streaming retains lazy admission on
first MoveNext and the existing single-use state machine. Generated factories
validate values before admission and command creation; they never weaken strict
mapping, profile, custom codec or ownership checks.

The precompile-coverage extensions are required scope: broad scalar/aggregate/table
functions, row1–22/N, window inheritance/frames, additional relational constructs,
DDL and source-backed dialect emulations. DdlCommand has its own pure node/handle
and DdlExecutionExtensions; it reuses the existing nonrow RenderedMutationTemplate /
BoundMutation naming and preserves the driver's returned nonquery result. Optional
Parser and migration orchestration remain separate from mandatory SQL syntax.

Foundation must compile the complete combined declarations before consumers start.
Its declaration scaffolding is not implementation; real shared construction,
rendering, runtime integration and full catalog conformance are separate acceptance
edges. No owner invents a private descriptor, SQL renderer or generated-code API
because an earlier compact excerpt omitted a third-round addition.


## 12. Fourth-round automatic generation and execution extensions

ORM-C09 joins the shared contract set at version 0.4.0. The exact public Raw
signatures are in [raw-sql](raw-sql.md) section 3; batch/grid/cardinality declarations
and state transitions are in [execution-batch-results](execution-batch-results.md)
sections 3–9. ORM-EXECUTION owns the complete shared infrastructure declarations,
including ExecutionCommand, IExecutionArguments, ParameterTarget, provider batch
capabilities and pending output completion. These are one coordinated surface,
not alternatives to be selected by each implementation worker.

### One mapping and parameter infrastructure

Extend the existing types, in namespace Korda.Orm.Execution, with these members:

```csharp
// Mapping<T>, in addition to the existing strict manual Register:
public static void RegisterGenerated(CompiledMapping<T> mapping, string mappingIdentity);
// CompiledMapping<T>, alongside strict Bind(ResultShape, ProviderServices):
public abstract Dapper.RowFactory<T> BindRaw(ProviderServices services);
// ProviderServices, alongside the existing declared-column BindReader:
public abstract Func<DbDataReader, int, T> BindRawReader<T>(
    DbDataReader reader, int ordinal, RowMember member);
public abstract Func<DbDataReader, int, DynamicCell> BindRawDynamicReader(
    DbDataReader reader, int ordinal);
// CompiledRowAttribute constructor:
public CompiledRowAttribute(Type rowType, Type registrarType, string mappingIdentity);
```

Generated registration compares the complete canonical mapping fingerprint, not
registrar class names. Repeating the same identity is idempotent across concurrent
calls/assemblies; a different identity fails. Manual Register keeps its strict
single-registration behavior. The generator checks referenced producer markers
first, then emits a consumer-local factory for an accessible external closed DTO
without a marker. Records, structs, public constructors and public init/set members
are supported without requiring a user attribute. Ambiguous constructors or
inaccessible construction remain diagnosed; no reflection substitute is created.
Fingerprint contents, compile-time conflict diagnostics and explicit roots are
fixed in generation-integration. Raw anonymous argument registrars use their
separate assembly binding marker and exact RuntimeTypeHandle dispatch described
in raw-sql; that finite table contains only statically emitted binders and does
not inspect members or construct generic code at runtime.

Bind retains declared Fluent projection, nullability, conversion and ordered
physical-column checks. BindRaw uses the same generated member/constructor plan,
then matches actual result names OrdinalIgnoreCase at first Tokenize, selecting
closed provider read delegates once. Duplicate/ambiguous/missing/extra/unknown names fail, including a missing nullable
member; underscores are not normalized. No fabricated static ResultShape claims to
know arbitrary Raw SQL. Each path preserves the mature empty-result boundary:
no row means no Tokenize, so schema drift on empty results needs an explicit
metadata oracle. Scalar Query<T>/Read<T> has its own empty-Members branch: a nonempty rowset must
have exactly one column, read at ordinal zero through the closed T/NULL policy
and actual alias. Raw ExecuteScalar deliberately ignores extra columns/rows by
using the original QueryFirstOrDefault/Async with a static first-cell RowFactory,
preserving closed-codec/NULL rules instead of the original generic scalar helper's
Convert.ChangeType behavior. Mapping a runtime column set uses DynamicRecord and the same
closed provider codecs. BindRawDynamicReader returns a prepared typed-cell
delegate per actual ordinal without reflection or a metadata query. Tokenize caches
aliases/delegates; the first Read builds one actual flat ResultShape from returned
DynamicCell.Type descriptors and caches it. Later cells must match those exact
descriptors. No delegate.Target inspection or generated unknown CLR type is used.
Unknown-schema dynamic values use nullable closed descriptors. PostgreSQL/MySQL
choose from wire metadata; SQLite uses first-row storage or a resolvable declared
type for NULL, and rejects later nonnull storage changes. An initial NULL with no
resolvable closed descriptor fails MAP-002 and requires an explicit declaration;
it is not guessed as object or silently retagged on a later row. SQLite reports
BLOB/byte[] for an undeclared NULL, so initial-NULL inference accepts only proven
INTEGER/REAL/TEXT metadata and rejects ambiguous BLOB/other metadata. A previously
established nullable binary closure may still read subsequent NULL values.

### Commands, parameters and admission

The LayoutCommandFactory constructor is now `(ParameterEncoder encoder,
ProviderServices services)`. The generated CompiledArgumentFactory takes services
in its protected constructor and implements Add(in ParameterTarget, in TArgs);
its internal BindTarget reuses that same typed body for batch commands. Existing
DbCommand writer overloads forward to the target-based API. No temporary command
or second binder is used to bridge those paths. CompiledQuery also exposes the
First/Single/default/Async terminals, and compiled plans expose AsCommand(in args,
options = null), as fixed in compile-time-design and ORM-EXECUTION.

ExecutionCommand is the sole frozen, single-use command entry for Raw, runtime
Fluent and compiled Fluent. Its constructor is internal. Its internal result-kind discriminant distinguishes
unknown Raw arity, known nonquery and one declared rowset; a null ResultShape alone
is not sufficient. A closed declared-result carrier preserves an explicit mapping
or the default Mapping<T> plan without another registry. Raw Command captures an
ordinary known argument object or explicit typed RawParameters; AsCommand transfers
a BoundCommand/BoundMutation only after deterministic construction succeeds. The
original bound invocation then cannot execute separately. Reusable templates and
compiled static plans never retain entries, request values or output destinations.

ParameterTarget is a readonly union of one DbCommand or DbBatchCommand. It exposes
Parameters and CreateParameter and never constructs Dapper.UnifiedCommand through
an internal constructor. The shared write codec's target overload accepts both
forms; its existing DbCommand overload forwards to it. Parameter creation uses the
provider's fixed public parameter factory if a batch command cannot create one.
Moving a DbParameter from a temporary command or reparsing SQL is forbidden.
Provider bindings, SQL type/NULL validation and value snapshots remain identical.

BatchPlan copies entries, preflights all of them and rejects duplicates before
session admission. It claims its plan then entries in source order; a concurrent
claim conflict sends nothing, leaves the claimed prefix consumed and reports its
index/count without values. The suffix remains fresh. NativeRequired rejects an
unavailable provider batch; Auto records ProviderBatch or Sequential truthfully.
None, Existing and Atomic transaction modes retain their different ownership and
server semantics. Unknown commit/dispatch outcomes never become a retry or a
successful affected-row count. SQLite has a sequential fallback; MySqlConnector's
constant per-command zero is represented as unavailable. Exact algorithms are in
execution-batch-results and the Batch packet.

The typed ResultReader owns a single session lease until completion/disposal.
Its result index is a reader rowset index, not automatically a command index.
All-declared results use their strict ordered contracts; all-Raw results bind each
requested type from actual columns. Typed tuple helpers can prebind their known
result types before dispatch. An untyped QueryMultiple cannot validate a future
Read<T> type until Read is requested; failure at that point aborts the owned grid
and withholds output. Mixing unknown Raw rowset counts with declared
Fluent rowsets fails GRID-BOUNDARY before dispatch unless the caller supplies the
explicit declared-result contract. Two-/three-result helpers enforce exact arity
and return only after successful completion. Early disposal releases resources;
it does not assert success or undo unread statements (SQLite may execute them
while disposing its provider reader).

OutputValue<T> is a one-invocation destination. Input/output values snapshot at
construction; output cells are claimed with admission. Read values into a pending
typed completion while provider parameters remain alive, then publish once only
after full reader completion, cleanup and any owned commit succeed. Failure,
early disposal or unknown commit keeps the destination unavailable. Ordinary
anonymous/DTO parameters are Input-only; explicit typed bags select OUT/INOUT.
Provider capability and procedure semantics remain explicit.

### Automatic optimization is independent from AOT eligibility

A normal provider package activates Auto and automatic mapping with no direct tool
reference, profile JSON or mode setting. The candidate catalogue is supplied by
installed provider build assets; it does not assert the runtime session profile.
A compiled hit skips AST/render/layout work. An unproved dynamic site, absent
candidate or missing optimization binding may retain original source with a
reasoned manifest entry, while the mandatory internal coverage check still fails
for a missing required binding. Invalid SQL, ambiguity, corrupt outputs and changed
C# semantics remain errors. Require is an explicit testing/optimization policy;
Off changes optimization, not the ability of statically mapped runtime SQL to run
under Native AOT. Exact frozen replay bridges and the prohibition on recapturing
values are fixed in compile-time-design, including public accessibility from a
consumer assembly and original validation/exception ordering.

The 36-assertion fourth-round pure-contract executable verifies a representative
subset of frozen scalar/list tokens and pure occurrence validation. It is not a
compile or execution of every declaration above. Product Foundation and leaf gates
must compile the entire final combined surface and execute their specified cases;
research probes never count as shipping implementations.
