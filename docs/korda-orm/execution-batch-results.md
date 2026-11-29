# Batch execution, typed multiple results and complete terminals

Status: fourth-round source-derived design under ORM-C09 version **0.4.0**.
This extends the unchanged Dapper.AOT 1.1.0 single-result execution path. It does
not replace the shared SQL semantics, renderer, driver, pool or protocol. Product
implementation remains unauthorized. [Raw SQL](raw-sql.md) supplies automatic
compile-time parameter capture and result mapping; [contracts](contracts.md) and
[implementation specification](implementation-spec.md) own the common declarations.

## 1. Source findings and the selected reuse boundary

The pinned implementations, rather than similarly named APIs, establish this
choice. All Dapper and Dapper.AOT source adaptation retains Apache-2.0 attribution
and their separate branding notices. Provider sources retain the PostgreSQL,
MIT and native-asset notices recorded in [upstream policy](upstream-policy.md).

| Fixed source / symbols | Observed behavior | Selected use |
| --- | --- | --- |
| [Dapper.AOT 1.1.0, CommandT.Batch](https://github.com/DapperLib/DapperAOT/blob/0e071bf05e54caecfa98c885b075fa3e247f3ecc/src/Dapper.AOT/CommandT.Batch.cs): ExecuteMultiBatch, ExecuteMultiBatchAsync, UseBatch | Has actual DbBatch support, but dispatch depends on the overload. Async arrays and array-backed memory can batch; async List/IEnumerable/IAsyncEnumerable paths are sequential. Batch paths do not assign the Command's transaction or timeout, and async batching does not open a closed connection. Positive batchSize sub-batching remains TODO. | Original sequential repeated-command implementation is reusable with batchSize=0 and a fixed typed layout. Direct native DbBatch is the bounded adapter for explicit transactions/timeouts, heterogeneous commands and result readers. Do not claim one round trip from ExecuteAsync(IEnumerable). |
| [CommandFactory and UnifiedCommand](https://github.com/DapperLib/DapperAOT/blob/0e071bf05e54caecfa98c885b075fa3e247f3ecc/src/Dapper.AOT/UnifiedCommand.cs): Command, BatchCommand, Parameters, CreateParameter | UnifiedCommand is a public parameter target, but its constructors are internal. Command is null on a batch command. Public DbBatchCommand.CreateParameter requires CanCreateParameter. | Keep the original factory protocol for single commands. C09 ParameterTarget accepts a DbCommand or DbBatchCommand without constructing an upstream internal value or moving parameters between temporary commands. |
| [AotGridReader resource](https://github.com/DapperLib/DapperAOT/blob/0e071bf05e54caecfa98c885b075fa3e247f3ecc/src/Dapper.AOT.Analyzers/AotGridReader.cs), [manual integration tests](https://github.com/DapperLib/DapperAOT/blob/0e071bf05e54caecfa98c885b075fa3e247f3ecc/test/Dapper.AOT.Test/Integration/ManualGridReaderTests.cs) | Already contains typed buffered/single/streaming loops over RowFactory, despite QueryMultiple remaining NotAotSupported in Inspection.IsDapperMethod. Async finally blocks call synchronous OnAfterGrid. | Source-adapt the small typed grid implementation and its token allocation protocol; fix asynchronous navigation and cleanup explicitly. Do not expose vanilla Dapper reflective Read<T> APIs. |
| [Dapper 2.1.100 GridReader](https://github.com/DapperLib/Dapper/blob/188094784256da61d7a37c43ea54c64213c2ce7c/Dapper/SqlMapper.GridReader.cs), [async partial](https://github.com/DapperLib/Dapper/blob/188094784256da61d7a37c43ea54c64213c2ce7c/Dapper/SqlMapper.GridReader.Async.cs): OnBeforeGrid/OnAfterGrid/Dispose | Protected construction/navigation can be reused directly, but reader/command disposal and finally advancement can replace an earlier failure. Public mapping members reach Dapper's dynamic deserializer. | Inherit the ordered consumed-result algorithm at source level. A private lease controls reader/command/batch disposal independently and preserves the primary exception. Dapper is a source/reference baseline, not an added mandatory runtime package. |
| [Dapper.AOT WrappedDbDataReader](https://github.com/DapperLib/DapperAOT/blob/0e071bf05e54caecfa98c885b075fa3e247f3ecc/src/Dapper.AOT/WrappedDbDataReader.cs) | Owns the original Command runtime reader lifetime, but the pinned net10 assembly's GetFieldType/GetProviderSpecificFieldType annotations disagree with .NET 11 base methods. The actual strict Native publish reports IL2093. | Do not suppress that diagnostic or fork the runtime. The grid adapter acquires a reader through public provider APIs and the shared typed parameter factory; ordinary buffered/single/streamed Command runtime APIs stay unchanged. Re-evaluate a public wrapped-reader route only after a separately verified dependency upgrade. |
| [Npgsql 11 NpgsqlBatch](https://github.com/npgsql/npgsql/blob/4d174200ed48e3e3ab16419dbf84dd655da59de6/src/Npgsql/NpgsqlBatch.cs), [batch tests](https://github.com/npgsql/npgsql/blob/4d174200ed48e3e3ab16419dbf84dd655da59de6/test/Npgsql.Tests/BatchTests.cs) | Each command has isolated parameters. Default error barriers are off; without an explicit transaction the batch is an implicit transaction. Per-command RecordsAffected is available. | Direct unprepared NpgsqlBatch; retain default error barriers. Respect existing transactions and expose actual count availability. |
| [MySqlConnector 3 MySqlBatch](https://github.com/mysql-net/MySqlConnector/blob/95875a195369f0dd804f63ded2f95da3fed59ec2/src/MySqlConnector/MySqlBatch.cs), [ConcatenatedCommandPayloadCreator](https://github.com/mysql-net/MySqlConnector/blob/95875a195369f0dd804f63ded2f95da3fed59ec2/src/MySqlConnector/Core/ConcatenatedCommandPayloadCreator.cs) | Unprepared batch text is serialized by the provider's mature parameter writer. Prepared and packet-size behavior differ. The type is still documented experimental. Transaction must be assigned explicitly. | Pinned provider leaf with CanPrepare=false and the existing mysqlconnector.text transport identity. Do not implement SQL-value concatenation. Do not promise a fixed number of physical packets. |
| [MySqlBatchCommand](https://github.com/mysql-net/MySqlConnector/blob/95875a195369f0dd804f63ded2f95da3fed59ec2/src/MySqlConnector/MySqlBatchCommand.cs) | RecordsAffected currently returns constant zero. | Per-command count is unknown, not a successful zero. Preserve the total reader/batch count separately. |
| [Microsoft.Data.Sqlite 11 SqliteDataReader](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/src/Microsoft.Data.Sqlite.Core/SqliteDataReader.cs), [SqliteCommand](https://github.com/dotnet/efcore/blob/9e685c7a52d1a344d133a3d370e458db97417b3f/src/Microsoft.Data.Sqlite.Core/SqliteCommand.cs) | Supports semicolon-delimited text and NextResult, but no DbBatch. Async is synchronous work behind completed tasks; Cancel is a no-op. Reader Dispose drains remaining statements and suppresses errors in that drain. | Sequential command batch fallback; true text multiple results remain available. Explicit Complete observes navigation errors; partial disposal promises cleanup, not successful execution or rollback of unread statements. |

The selected extension does contain a small **source-adapted typed row loop** for
multiple results. Earlier blanket wording forbidding any additional row loop is
restricted to reimplementing the existing single-result execution path. The grid
loop preserves the upstream Tokenize-once/Read-per-row algorithm and token-buffer
reuse. Korda adds command admission, result contracts, exception precedence and
ownership; no provider protocol, reflection mapper, retry engine or pool is added.

## 2. Distinct operations and provider capability table

| Operation | Meaning | Baseline route |
| --- | --- | --- |
| Multi-row INSERT | One SQL INSERT with multiple value rows | Existing SQL AST/renderer and ordinary execution |
| ExecuteMany | Same SQL/layout, several frozen argument sets | Original Dapper.AOT sequential reuse with batchSize=0, or the explicit native batch adapter |
| Statement batch | Several different SQL/layout/argument entries | Provider DbBatch; declared sequential fallback where unavailable |
| Multiple-statement text | One caller SQL string, provider-defined statement parsing | One provider command; its parameter namespace is shared by that text |
| Multiple results | One command/batch reader advanced with NextResult | Source-adapted typed grid; no re-execution of SELECTs |
| Bulk import | Provider-specific transfer protocol | Separate provider extension; not implemented by ExecuteMany or Batch |

| Capability | PostgreSQL/Npgsql | SQLite/Microsoft.Data.Sqlite | MySQL/MySqlConnector | MariaDB/MySqlConnector |
| --- | --- | --- | --- | --- |
| DbBatch | Yes | No | Yes, pinned experimental API | Yes, pinned experimental API |
| Text multiple results | Yes, provider legacy text route | Yes | Yes | Yes |
| Separate parameter namespace per DbBatchCommand | Yes | N/A; each sequential command has its own namespace | Yes | Yes |
| Per-command affected count | Supported provider count/sentinel | Each sequential command's returned count | Unavailable in current batch API | Unavailable in current batch API |
| Native async network I/O | Yes | No | Yes | Yes |
| In-flight provider cancellation | Supported, outcome still may be unknown | No sqlite3 step interruption promised | Supported, outcome still may be unknown | Supported, outcome still may be unknown |
| Stored procedures / OUT parameters | Explicit CALL/procedure route; result-row output semantics | Unsupported | Explicit provider procedure route | Explicit provider procedure route |
| Implicit batch atomicity without caller transaction | Npgsql default Sync group provides it | No general guarantee | No general guarantee | No general guarantee |

Native batching reduces command submission/wait boundaries where the provider
supports it. It does not mean one TCP packet, a measured network-round-trip count,
implicit transaction equivalence across databases, or a bulk-copy protocol.
MySQL and MariaDB remain separately tested profiles despite sharing the same driver.

## 3. Public execution surface

The following names are fixed for C09. The implementation specification supplies
the shared contract pointers; ORM-EXECUTION owns the complete exact
ExecutionCommand, IExecutionArguments, ParameterTarget and pending-output
infrastructure. This document owns batch/grid behavior.

```csharp
namespace Korda.Orm.Execution;

public enum BatchTransport { Auto, NativeRequired, Sequential }
public enum BatchTransactionMode { None, Existing, Atomic }
public enum BatchExecutionKind { ProviderBatch, Sequential }
public enum BatchOutcome { Completed, RolledBack, Failed, Unknown }

public sealed record BatchOptions(
    BatchTransport Transport = BatchTransport.Auto,
    BatchTransactionMode? TransactionMode = null,
    int? TimeoutSeconds = null);

public sealed record BatchCommandResult(int Index, int? RecordsAffected);
public sealed record BatchResult(BatchExecutionKind Kind, int? RecordsAffected,
    ImmutableArray<BatchCommandResult> Commands, BatchOutcome Outcome);

public sealed partial class BatchPlan
{
    public static BatchPlan Create(params ExecutionCommand[] commands);
    public static BatchPlan Repeat(RenderedMutationTemplate template,
        IReadOnlyList<ParameterValues> argumentSets);
    public BatchResult Execute(OrmSession session, BatchOptions? options = null);
    public Task<BatchResult> ExecuteAsync(OrmSession session,
        BatchOptions? options = null, CancellationToken cancellationToken = default);
    public ResultReader QueryMultiple(OrmSession session, BatchOptions? options = null);
    public Task<ResultReader> QueryMultipleAsync(OrmSession session,
        BatchOptions? options = null, CancellationToken cancellationToken = default);
}

public sealed class ResultReader : IDisposable, IAsyncDisposable
{
    public int ResultIndex { get; }
    public bool IsCompleted { get; }
    public List<T> Read<T>();
    public Task<List<T>> ReadAsync<T>(CancellationToken cancellationToken = default);
    public T ReadFirst<T>();
    public T? ReadFirstOrDefault<T>();
    public T ReadSingle<T>();
    public T? ReadSingleOrDefault<T>();
    public Task<T> ReadFirstAsync<T>(CancellationToken cancellationToken = default);
    public Task<T?> ReadFirstOrDefaultAsync<T>(CancellationToken cancellationToken = default);
    public Task<T> ReadSingleAsync<T>(CancellationToken cancellationToken = default);
    public Task<T?> ReadSingleOrDefaultAsync<T>(CancellationToken cancellationToken = default);
    public IEnumerable<T> Stream<T>();
    public IAsyncEnumerable<T> StreamAsync<T>(CancellationToken cancellationToken = default);
    public void Skip();
    public Task SkipAsync(CancellationToken cancellationToken = default);
    public void Complete();
    public Task CompleteAsync(CancellationToken cancellationToken = default);
    public void Dispose();
    public ValueTask DisposeAsync();
}
```

Add matching Execute/QueryMultiple extensions on ExecutionCommand. The two- and
three-result convenience overloads on ExecutionCommand/BatchPlan return
`(List<T1>, List<T2>)` or `(List<T1>, List<T2>, List<T3>)`, with Task equivalents.
They use the same ResultReader, require exactly the requested rowset count, and
return the tuple only after Complete succeeds. Mapping<T>.Get().BindRaw is used
for raw results; declared Fluent result shapes use ordinary strict Bind.

Fluent Query<T>/BoundCommand<T>/ReturningMutation<T> gain First,
FirstOrDefault, Single and SingleOrDefault, and corresponding Async terminals.
They call the original Command<TArgs>.QueryFirst/QuerySingle families with the
same generated RowFactory and C04 admission. The default variants return default(T)
when empty; nullable reference annotations do not manufacture Nullable<T> for a
nonnullable value T. Required database NULL still follows the declared mapping
policy and is not treated as an empty result.

Raw equivalents are QueryFirst/QueryFirstOrDefault/QuerySingle/QuerySingleOrDefault
and ExecuteScalar, with Async overloads, as specified in the Raw packet. Scalar
uses the first column of the first row and the statically selected provider codec;
extra columns/rows are ignored deliberately, no row yields default(T), and SQL
NULL is admitted only by a nullable declared carrier. Do not let the convenience
API select arbitrary reflection-based conversion or flatten required NULL into a
successful numeric zero. Implement this with original QueryFirstOrDefault/Async
and a closed first-cell RowFactory (FieldCount>=1, bind ordinal0 only). The pinned
generic ExecuteScalar<T> uses CommandUtils.As<T>, including Convert.ChangeType,
so its same-name API is not the strict codec implementation. This adds no execution
loop or extra query. Explicit scalar semantics are separate from Single.

Scalar Query<T> and Grid Read<T> are different: their rowful mapping requires
exactly one column, even though ScalarCompiledMapping<T>.Members is empty, and
uses ordinal0 with its actual alias. Raw DynamicRecord binds closed cell readers
from actual provider metadata; its first Read constructs one stable shape from
nullable cell descriptors and subsequent rows must match. The exact special-case
and unknown-NULL policies are in ORM-EXECUTION and provider packets; no runtime
reflection or metadata query fills an unknown type.

## 4. Shared command entries and ownership transfer

ExecutionCommand is the only batch entry; Raw, runtime Fluent and compiled Fluent
do not create incompatible command wrappers. It holds exact SQL/profile/command
type/options, a closed typed frozen argument adapter, an explicit internal result
contract and output completion state. ResultKind is UnknownRaw, NonQuery or
DeclaredSingle; nullable public DeclaredResult alone cannot distinguish unknown
Raw arity from a known-zero mutation. A DeclaredSingle retains a closed typed
result carrier and any explicitly supplied CompiledMapping<T>, including a
CompiledQuery constructor mapping; it must not silently fall back to the global
registration instead. It never contains Roslyn symbols or an application
compiler. Reusable static plans contain no ExecutionCommand or request values.

`session.Command(sql, parameters, options)` captures ordinary Raw inputs through
C09's generated binder. For Fluent, `AsCommand(BoundMutation, CommandOptions? options = null)` and
`AsCommand<T>(BoundCommand<T>, CommandOptions? options = null,
CompiledMapping<T>? mapping = null)` validate options/pure arguments and allocate
the immutable entry first,
then atomically transfer the original bound invocation at the final nonthrowing
step. A failed preflight/allocation leaves the original fresh; a successful
transfer makes any later execution of the original fail EXEC-006. An already
consumed original fails before transfer. This is explicit ownership transfer,
not implicit cloning. Templates can be bound again to make new entries.
CompiledQuery/CompiledCommand.AsCommand(in args, options) similarly validate pure
arguments, retain the existing frozen struct/plan/mapping and create a fresh entry;
provider preparation waits until execution. Generated lowering may use this only
for a proven single-use binding region; an escaped original bound object retains
its own consumption state.

An entry starts Fresh and changes once to Claimed, then Completed or Failed.
Create copies the supplied entry array, rejects nulls and duplicate reference
identity, and stores no caller-mutable list. A BatchPlan is also single-use.
Claims occur only after all deterministic validation and cancellation checks,
then session admission. Claim the plan, then its entries in order. A racing
entry claim fails **before any command is sent**; the already claimed prefix
remains consumed, the unclaimed suffix remains fresh, and the plan is failed.
There is no rollback of ownership claims and no lock ordering across plans.
Report only failed index and claimed count, never SQL values. Rebind templates
or recapture parameters for a fresh batch; do not retry a partially claimed plan.

Cancellation before admission leaves plan/entries fresh. Cancellation after
admission consumes the entries already claimed; the execution record distinguishes
NotSent from an unknown post-dispatch outcome. Connection/transaction cleanup and
the session lease still complete exactly once. No exception is converted into a
successful BatchResult.

An empty plan completes the same non-I/O argument/options/capability/transaction
preflight and session/disposed/pre-cancellation checks, then atomically claims the
plan without a session execution lease and returns a zero-command successful
result. Reusing that plan still fails. It opens no connection; Kind labels the
selected route only, with no command dispatched. An empty QueryMultiple returns
an already completed reader. It has zero
rowsets, so a positive-arity tuple fails as missing results. Empty does not bypass
argument validation or make a disposed session usable.

## 5. Admission, transactions, timeout and dispatch

Perform the following sequence for Execute and reader acquisition:

1. Validate public arguments, session state and cancellation.
2. Freeze options; resolve effective transaction mode, complete profiles, entry
   shapes, typed values/codecs, available declared-result contracts and output-slot
   ownership.
   Reject unsupported capabilities and mixed-grid ambiguity at this stage.
3. Select ProviderBatch for Auto when the provider supports it, otherwise
   Sequential. NativeRequired fails before command creation without DbBatch.
   Sequential never claims a network batching benefit.
4. Acquire the session's existing single-operation lease. Claim the plan and
   every entry by the preceding rule. Recheck cancellation before dispatch.
5. Open a borrowed closed connection, recording that this adapter must close it.
   An already-open connection remains open. A session-owned connection is still
   disposed only by its session owner after the operation lease ends.
6. Begin the adapter-owned transaction only for Atomic; configure command/batch
   transaction and timeout explicitly. Create and bind entries only after full
   preflight; a bind/create failure disposes every constructed resource.
7. Native mode creates one provider DbBatch with one DbBatchCommand per entry and
   binds each entry through ParameterTarget. No SQL concatenation or rebasing is
   done by Korda. Sequential mode uses the original Dapper.AOT per-command runtime
   and the same frozen binding, in order. Do not re-enumerate argument sources.
8. Nonquery execution captures counts and output values only after successful
   provider completion. A grid retains the lease/transaction until Complete or
   Dispose. Commit an owned Atomic transaction only on successful completion;
   on failure or premature disposal attempt its rollback.
9. Dispose reader, command/batch, owned transaction, and restore an opened
   connection independently; always release the session lease. Publish staged
   output values only after successful completion/commit and mandatory cleanup.

A null TransactionMode selects Existing when the session has a transaction and
None otherwise. Explicit None rejects a session transaction. Existing requires
the exact session transaction and never commits, rolls back or disposes it.
Atomic requires no existing transaction; an existing one is rejected rather than
silently borrowed. Atomic creates one driver transaction using the session's
normal isolation policy. It does not invent nested transactions/savepoints.

The word Atomic names an explicit database transaction boundary. Database DDL or
procedure behavior that commits implicitly is not made transactional by this API.
Reject a known nontransactional Fluent statement in Atomic mode. Raw SQL is an
escape owned by its author; with no full parser, Korda cannot prove arbitrary raw
SQL avoids implicit commits or transaction-control statements. Document this
provider boundary, and never report a successful rollback after the server may
have committed. Existing likewise retains the provider's actual aborted/usable
transaction state after an error.

The batch owns one effective timeout. An explicit nonnegative BatchOptions timeout
wins only when every explicitly configured entry timeout agrees; otherwise fail
BATCH-OPTIONS before command creation. With no override, explicit entry timeouts
must agree, and otherwise the session/provider default applies. Zero means no
provider command timeout; a negative user timeout is rejected. The provider leaf
must obtain the actual configured default without relying on MySqlBatch's zero
property initializer. Timeout is the provider's command/batch timeout semantics,
not a universal end-to-end deadline; use CancellationToken for caller deadlines.

Prevalidate all entries before dispatch, but server validation can still fail
after earlier statements ran. Npgsql default implicit rollback, an owned
transaction rollback, and MySQL autocommitted prefixes are different observations.
Keep original provider exceptions and attach a small immutable failure context
under Data["KordaBatchFailure"]: actual transport, dispatch started flag, known
failed index if available, confirmed count prefix, and outcome. A network break,
timeout/cancellation after dispatch, commit failure or rollback failure is Unknown
unless the provider supplies reliable contrary evidence. No automatic retry is
performed, and unknown counts are nullable rather than zero.

## 6. Multiple-result boundaries and exact reader state

A generic DbDataReader does not reliably identify the statement that produced
each rowset. A Raw entry can produce zero, one or many. The following rule prevents
a Fluent shape from being checked against a different Raw result by accident:

- One Raw command or a batch with UnknownRaw plus only known NonQuery entries
  maps each actual rowset with BindRaw; known-zero entries add no DTO shape.
- A sequence of Fluent or explicitly declared templates with known rowset
  contracts uses those contracts in declared order. A nonquery result status is
  not a DTO rowset; normalize FieldCount==0 statuses with NextResult before
  choosing the next descriptor, preserving their errors/affected counts.
- A mixed grid containing an unknown-arity Raw entry and a strict Fluent result
  fails GRID-BOUNDARY before execution. Do not downgrade the Fluent result to
  permissive Raw mapping or wait until the final total count to detect ambiguity.
- A caller can use SqlTemplates.Declare with an explicit result contract, one
  all-Raw multi-statement command, or separate execution. Declare is a caller
  semantic assertion, not evidence that a parser proved the text's arity.

Known NonQuery entries assert zero rowsets; DeclaredSingle entries assert one and
retain their typed explicit/default mapping. Use the discriminant, not nullable
shape or SQL text, to classify boundaries. The untyped QueryMultiple facade cannot
know the DTO of a future Read<T>: entry/input/output/boundary checks are preflighted
before dispatch, but that requested T is bound just before its Read with a live
reader already acquired. A missing mapping then aborts and publishes nothing; it
does not prove no SQL was sent. Typed tuple helpers know every T and prebind them
before dispatch. Known declared carriers also permit early strict mapping checks.

Mixed nonquery batches, including a Fluent mutation and a Raw UPDATE, do not need
rowset attribution and remain supported. A future provider-specific reliable
boundary API may extend mixed grids independently; current public reader metadata
is not assumed to provide it.

ResultReader transitions Ready → Reading → Ready/Exhausted; any failure transitions
to Failed; Complete transitions Exhausted → Completed; Dispose from any inactive
state transitions to Disposed. Complete is idempotent after success, and
IsCompleted remains true after its later disposal; early disposal/failure leaves
it false. ResultIndex is the current/next rowset ordinal and equals the consumed
count at exhaustion. One rowset may be consumed once and in order.
Read/Skip/Complete/Dispose cannot overlap an active read or enumerator. A stream is
single-enumeration and forbids overlapping MoveNext/Dispose. On early **row-stream**
exit, advance past its unread rows through the provider's NextResult and allow the
next rowset. On early **grid** disposal, release resources and roll back only an
owned transaction; do not publish output values or claim every statement succeeded.

Tokenize runs once after the first row, followed by typed Read for each row; empty
rowsets do not tokenize. Preserve this prior-runtime boundary. Unknown Raw metadata
is matched against the statically known DTO; ordinary reflection cannot discover
an arbitrary runtime CLR type. A wrong strict shape is reported before a row from
that shape is materialized. Mapping/schema/type errors remain distinct from a
missing result ordinal.

Read advances exactly once on successful EOF/early stream exit. On a mapping,
read or cancellation failure it closes the grid without attempting another
logical result. The async path uses NextResultAsync and async disposal; it must
not inherit AotGridReader's synchronous finally advancement. Skip observes the
provider's drain/navigation errors. Complete consumes explicitly skipped remaining
rowsets only when the reader has no fixed arity contract; fixed-arity convenience
calls reject extra rowsets and cannot silently skip them. A missing rowset fails
before trying to return its DTO list. Buffered tuple helpers return no tuple until
all lists and exact-arity completion succeed.

Dispose is idempotent after state/resources have been atomically taken. It is not
a hidden Complete. SQLite may execute remaining statements while disposing its
reader, and can suppress errors during that drain; an early Dispose therefore
cannot certify no later effects or successful execution. Applications needing
error observation call Complete, and applications needing rollback protection use
a suitable explicit transaction. In-flight cancellation never proves nonexecution.

## 7. Exception precedence and resource lease

Keep reader, command/batch, owned transaction, opened-connection flag and session
lease in one private operation lease. Atomically take each owned reference before
cleanup, so a retrying Dispose cannot run it twice. Provider resources are never
retained in static plans or generic mapping registries. Borrowed transactions and
already-open connections remain borrowed.

If an operation has already failed, preserve that exception object and stack.
Attempt every cleanup action independently, appending secondary failures under
Data["KordaCleanupException"] (a single Exception, or an ordered list for several).
Never advance to the next result after a mapping failure merely because a finally
block runs. If cleanup alone fails, throw its first failure after attempting the
remaining cleanup. Cancellation stays OperationCanceledException; do not replace
it with an invariant wrapper or an automatic retry.

A narrow adapter may own reader acquisition and grid loops because the pinned
runtime does not expose a safe, warning-free .NET 11 multi-result composition.
No parallel implementation of normal QueryBuffered/QueryFirst/Execute is allowed.

## 8. Procedures, outputs, keys and provider extensions

The exact factory is `RawExecutionExtensions.Procedure(this OrmSession session,
string name, RawParameters? parameters = null, CommandOptions? options = null)
: ExecutionCommand`. This Raw-owned thin facade captures parameters and selects
explicit StoredProcedure; core owns command type validation, capabilities and
lease without depending on the RawParameters source leaf. It is independent of
text SQL. Do not infer StoredProcedure
from the absence of whitespace. PostgreSQL follows the provider's CALL behavior;
function results use explicit SELECT. SQLite rejects this capability before
command creation. Routine names/parameter names are validated by the provider
leaf. Korda adds no routine metadata discovery query or runtime member reflection;
MySqlConnector itself can query/cache procedure metadata and perform extra output
retrieval work. No fixed round-trip or zero-metadata-query guarantee is made.

`OutputValue<T>` is a one-invocation destination with IsAvailable, Value and
TryGetValue. RawParameters.WithOutput(name,type,destination) and
WithInputOutput(name,type,input,destination) are the only common OUT/INOUT forms.
Ordinary anonymous/record/struct members are input-only. INOUT input is frozen
when the parameter bag is created; output slots are claimed at admission and
cannot be reused concurrently or reset implicitly.

After the reader is fully completed, capture typed output parameter values before
disposing the command; stage them privately. Publish the staged values only after
successful Complete/nonquery completion, required cleanup and any owned commit.
An early disposal, mapping failure, missing/extra required result, cancellation,
commit/rollback uncertainty or unsupported direction never publishes success.
Value before publication fails EXEC-OUTPUT. Explicit nullable SQL carriers preserve
NULL; output decoding uses a statically registered provider codec, not object
member discovery. ReturnValue is not silently equated with PostgreSQL function
results or MySQL procedure outputs; unsupported directions fail preflight.

The capability disposition is fixed, so an implementation worker does not invent
an unspecified insert/key or bulk API:

| Capability family | This round's decision | Execution boundary |
| --- | --- | --- |
| First/FirstOrDefault/Single/SingleOrDefault, scalar, nonquery, buffered and streamed typed results | Included in C09/Core/Raw/MultipleResults packets | Original Runtime for ordinary single commands; bounded source adapter for Grid |
| Procedure, explicit typed OUT and INOUT | Included for the admitted provider/type subset; SQLite capability rejection | Explicit Raw-owned factory, common lease/slots and provider procedures |
| SQL multi-row INSERT and supported typed RETURNING | Retain existing language/rendering plan | Ordinary typed query/nonquery path, no new generated-key abstraction |
| Provider LastInsertedId and generated keys requiring a follow-up SELECT | Future independent provider extension; no new API specified in this round | Must retain the same leased connection/transaction and expose the extra query/failure semantics |
| PostgreSQL COPY | Future provider extension using the mature provider import API | Distinct streaming/import and transaction contract; database support exists |
| MySqlBulkCopy / LOAD DATA | Future provider extension using reviewed provider APIs | Distinct input/security/transaction contract; database/provider support is not denied |

Do not add an implicit generated-key query to every Execute or obtain a
connection-local key from a different pooled connection. No unspecified
`provider insert/key operation` is delegated to an implementer. Batch does not
implement a bulk-copy protocol, and its native provider route is not advertised
as an equivalent to COPY or LOAD DATA.

## 9. Validation evidence and implementation limits

The fourth-round prototype uses official SDK 11.0.100, C# 15, Linux x64 Native AOT,
Dapper.AOT 1.1.0, Dapper 2.1.100 as a comparison/source fixture, Microsoft.Data.Sqlite
11.0.0, Npgsql 11.0.0 and MySqlConnector 3.0.0. It runs the produced native ELF and
asserts RuntimeFeature.IsDynamicCodeSupported is false. The selected direct-reader
and source-adapted grid path publishes with warnings-as-errors and no new trim/AOT
suppression. The rejected WrappedDbDataReader route retains its actual IL2093
failure; a successful normal runtime query does not prove that wrapper works.

The final single native executable run completed **125 assertions** without new
trim/AOT suppressions. Counts below are disjoint increments from that one run:

| Slice | Executed assertions | Observed scope |
| --- | ---: | --- |
| Native execution guard | 1 | RuntimeFeature.IsDynamicCodeSupported=false |
| SQLite 3.53.4 | 20 | Original repeated-command route; text multiple results, DTO/scalar/empty/partial reads, transaction rollback, pre-cancel and mixed-entry sequential fallback |
| Selected adapted grid and deterministic fault readers | 40 | Missing/extra arity, active-stream exclusion, connection restoration, late SQL errors, SQLite disposal effects, First/Single, sync/async mapping/NextResult/Dispose failures and exactly-once release |
| PostgreSQL 18.7 | 20 | Native batch, same parameter names isolated per entry, explicit and implicit rollback, typed grid, mixed nonquery entries, procedure INOUT/full/early completion, batch cancel/timeout and connection reuse |
| MariaDB 11.8.10 / MySqlConnector 3.0.0 | 22 | Provider batch, typed grid, explicit transaction fix, unavailable per-entry count sentinel, mixed nonquery, two-result OUT/INOUT procedure, completion/early-dispose publication and cancel/timeout/reuse |
| MySQL 8.4.11 / MySqlConnector 3.0.0 | 22 | Same separately executed family obligations, including its actual procedure and cancellation behavior |
| **Total** | **125** | One final complete run, not a sum of overlapping earlier cumulative outputs |

Both original-source feasibility and the **selected direct-reader source adapter**
were executed; the latter was the path used for all real server typed grids and
procedure output staging. The primary exception object survives independent
reader/owner cleanup failures, resources release once, and async navigation uses
NextResultAsync. The mixed-entry fixture shares a frozen closed typed target/binder
between a pre-rendered-template-shaped INSERT and caller-text UPDATE, then checks
both affected count and resulting data. It is a representative composition seam,
not an implemented Korda product Fluent/compiler pipeline.

The prototype's output stage captures parameter values before command disposal,
keeps them unavailable until explicit successful completion, and never publishes
on early disposal. Procedure tests use direct command readers; they do not by
themselves accept every native-batch output/provider type combination. Complete
Atomic-transaction/output/session ownership, the final full public signatures,
zero-field status normalization and the generated mapping integration still belong
to the implementation acceptance matrix. These limits are explicit rather than
inferred from a smaller successful slice.

An earlier MySQL standalone SELECT SLEEP cancellation experiment returned success
instead of an exception. The final cancellation/timeout oracle uses the existing
nontrivial SELECT over fixture rows; it passed on both MySQL and MariaDB. A fired
token alone must never be translated into a guarantee of nonexecution or a forced
failure after the provider actually succeeded.

Reproduce in a disposable net11.0 Native-AOT console using the pinned packages,
closed ItemArgs(long Id,string Name), Item(long Id,string Name), an Int64 factory
and the AotGridReader/GridReader source mechanisms listed above. Keep the original
candidate and selected adapted lease/grid separate. Publish with:

```sh
dotnet publish -c Release -r linux-x64 -p:PublishAot=true \
  -p:TreatWarningsAsErrors=true -p:CppCompilerAndLinker=gcc \
  -p:TrimmerSingleWarn=false -p:UseSharedCompilation=false --disable-build-servers
./out/BatchProbe
```

Create two different typed rowsets, an empty rowset followed by another result,
partial streaming, a trailing failing SELECT, and an SQLite trailing INSERT whose
effect is checked after early disposal. Fault readers throw distinct mapping,
NextResult and Dispose exception instances; a separate owner also throws during
disposal. Assert primary identity, attached secondary failures, zero advancement
on mapping failure, exactly-once releases and async/sync navigation counts.
Do not publish raw source copies, prototype files, logs or binaries to these
repositories or another service.

No Batch-versus-Sequential or Grid throughput/allocation benchmark was measured
in this fourth-round slice. ProviderBatch records an execution mechanism, not an
empirical speedup or a physical network-round-trip count.

Future acceptance additionally covers the complete shared signatures, generated
mapping/parameter registry, explicit outputs, all provider capability cells,
transaction/commit uncertainty, final package consumers, selected CI integration
and performance. Windows/macOS/mobile platforms are not accepted by this Linux run.
The established compiled-Fluent performance limits remain 1.15× and +256 B/op;
new Batch/Grid measurements use equally configured direct-provider/typed upstream
baselines and never weaken those existing gates.


## 10. Implementation leaf boundaries

The existing Execution assembly contains common files plus three independent
source leaves: `Execution/Batch/`, `Execution/MultipleResults/` and `Execution/Raw/`.
No new product package is added. Core owns shared entry/target/result-contract/
output/lease declarations and the ordinary Runtime adapter. Batch owns nonquery
coordination and an unmapped IExecutionReaderLease. MultipleResults accepts Batch,
implements ResultReader and `MultipleResults/BatchPlan.Results.cs` for the sealed
partial BatchPlan, and owns ExecutionCommand.QueryMultiple extensions. Batch does
not depend on MultipleResults or Raw; Raw forwards its grid facade to the shared
result reader. Their separate tests/CI ownership avoids recursive core capture.

The unmapped lease's FinishCurrent stages outputs and closes its exhausted current
reader/command. OpenNextCommand advances only Sequential command sources after
that step. ResultReader owns NextResult and never hides a second provider-reader
proxy. Complete commits an owned transaction, releases remaining ownership and
publishes; Abort preserves a primary failure and discards outputs. An empty plan
uses a zero-command completed source. The exact internal signatures and provider
name/style/default-timeout metadata are in ORM-EXECUTION; the corresponding Batch,
MultipleResults and Raw packets own their leaf algorithms.
