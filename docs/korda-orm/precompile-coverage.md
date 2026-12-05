# Complete SQL language coverage and compiler extension contract

Status: **proposed implementation specification** for Korda-Orm-01, third research
round. This is a required coverage plan, not a statement that the product or the
research prototype implements every entry. [Compile-time design](compile-time-design.md)
owns the selected build and call-replacement mechanism. [Compiler sources](compile-time-sources.md)
owns its source inheritance. This document owns the SQL-language denominator,
symbol-to-semantics extension protocol, and family acceptance obligations.

## 1. Required outcome and scope precedence

Every SQL construction capability represented by the reviewed jOOQ baseline must
have a recorded disposition. Every admitted, statically shaped Korda expression
using an implemented capability must be eligible for the same compile-time path,
including nested expressions, subqueries, DML, DDL and advanced types. Adding a
function must not require another C# compiler or another SQL renderer. Basic SELECT
is a useful mechanism probe; it is not the language completion gate.

The earlier finite declarations in [language-surface.md](language-surface.md) and
[implementation-spec.md](implementation-spec.md) remain the initial compatible
surface. Their short function enum, arity-eight conveniences, three mutation
builders and limited capability table do **not** close the final language scope.
The additions below extend that surface. A source gap, unsupported database
capability, unavailable typed codec and unsupported C# construction are distinct
conditions; none may be reported as successful precompilation.

The target is SQL expressiveness with static structure and runtime data. It does
not require evaluating arbitrary C# programs during a build. For example, a
recursive SQL CTE has a finite static SQL graph and is in scope. A runtime C# loop
which appends an unknown number of joins has a dynamic graph and uses the explicit
runtime path. SQL array lambda syntax is also in scope: its body is SQL structure,
not permission to execute a user's delegate in the compiler process.

The four mandatory profiles remain PostgreSQL 18, SQLite 3.45 or later with an
exact recorded native library, MySQL 8.4 and MariaDB 11.8. A family is mandatory
even when its profile row is an evidence-backed unsupported capability. Additional
jOOQ dialects are inventoried as source material and extension candidates; they do
not acquire executable Korda profiles by sharing a dialect name.

## 2. Audited source denominator

All jOOQ source references below use
[`3c58109e7ab69772de75e640852935ee7e284177`](https://github.com/jOOQ/jOOQ/tree/3c58109e7ab69772de75e640852935ee7e284177),
release 3.21.10. Licensing and notices remain governed by
[upstream-policy.md](upstream-policy.md). No commercial implementation was acquired.

| Reviewed source surface | Observed inventory | Meaning and limitation |
| --- | --- | --- |
| [Core DSL][j-dsl] | 2,165 public static method declarations; 552 distinct names | Includes overloads, aliases, metadata factories and non-SQL entry points. Appendix A assigns every name; the implementation ledger must retain each complete signature. |
| [QOM][j-qom] | 433 public nested interfaces | Includes four container interfaces and several traits. This is neither 433 independent SQL features nor a complete query grammar. Appendix B classifies every interface. |
| Public `org.jooq` source directory | 871 Java files; 777 visible public classes/interfaces/enums and seven annotation types | Thirteen other files contain internal types. Seventy-four have no type declaration after comments are removed, including `package-info.java`; filename existence is not source availability. |
| Source inheritance from `QueryPart` in that directory | 354 public types in the transitive inheritance closure | Step interfaces that do not themselves derive from QueryPart still contribute construction methods and must be visited. |
| QOM-to-implementation filename cross-check | 367 QOM names have a same-named implementation file containing a type; 332 of these declare an `accept` method | Inheritance, traits, alternate filenames and nested implementations account for the rest. Section 8 fixes the exceptional mappings. A count is an audit aid, not a correctness claim. |
| All implementation files containing `accept(Context<...>)` | 505 files: 332 share a QOM name; 173 do not | Appendix D classifies the additional files, including abstract helpers and nested non-rendering scope markers. They are renderer candidates, not 505 independent SQL operations. |
| Files with no actual type declaration | 74 directly under `org.jooq`; 124 directly under `org.jooq.impl` | Appendix E records every filename and boundary. This includes package/service placeholders; it is not a count of commercial SQL features. |
| Nine `org.jooq.util.*.*DSL` classes | 122 declared public static methods; 41 owner/name pairs; 20 names absent from the core DSL | Appendix C includes all owner/name pairs. Five classes have declarations; four only inherit the core DSL. |
| [PostgreSQL extension types][j-pgext] | Range, network, Hstore, Ltree, Citext and associated converters/bindings | These are additional type and binding semantics, not additional core DSL methods. Java bindings are replaced by the existing typed .NET provider contracts. |

The inventory is a lexical/source-structure audit of the fixed checkout: strip
comments, count actual declarations, normalize overloaded names only for the two
appendices, and inspect the relevant implementation and its inherited renderer.
Do not count commented declarations or blank commercial placeholders. Product
tooling must use a real source/API parser for its per-signature ledger; the
research counting method is not a proposed Java parser implementation.

QOM explicitly labels itself experimental, says that some QueryParts only expose
`UEmpty`/`UNotYetImplemented`, and calls out missing SELECT FOR UPDATE model
elements. Therefore the denominator is the union of DSL factories, public Step and
model operations, concrete renderers, dialect DSL additions, and typed schema
metadata. No coverage calculation may use QOM alone. [QOM source][j-qom]

### 2.1 Required maintained ledger

The eventual product language catalogue, generated declarations and compiler
binding table share stable operation IDs. The product coverage ledger contains
one row per **resolved public signature**, with aliases pointing to the same
operation, and the following fields:

| Field | Required content |
| --- | --- |
| `upstream` | Commit, relative file, declaring type, full Java signature; implementation symbol and edition/source availability |
| `familyId`, `operationId` | A family from this document and a stable semantic operation; neither is inferred from display-name similarity |
| `csharpMethods` | Full assembly identity, declaring metadata type, method name, generic arity, parameter types/ref kinds and return type; each supported public overload is listed |
| `argumentBindings` | Ordered semantic roles, source parameter ordinals, optional defaults, params expansion, receiver role and builder transition |
| `semanticConstructor` | Shared node constructor/normalization rule, ordered fields, SQL type/nullability/shape rule, conversion propagation and scope behavior |
| `renderer` | Shared renderer symbol, native syntax or named lowering rule, settings and profile/version preconditions |
| `valuePolicy` | Runtime bind values versus structural constants, list cardinality policy, SQL volatility and whether a lowering duplicates an operand |
| `acceptance` | Positive and negative fixture IDs, expected SQL/layout/shape or diagnostic, applicable database/native consumers |
| `disposition` | `required-planned`, `accepted`, `alias`, `non-language`, `source-unavailable`, `absent-in-pin`, or the specifically reviewed `unsupported-mode`; explanation and owning task |

The compiler never treats `required-planned` as executable support. It accepts an
operation only after its node, renderer, profile capability, codec and binding are
implemented. No empty renderer, raw-token approximation or silent fallback can
make that row `accepted`. For all four profiles the profile state is exactly one
of `native`, `emulated(ruleId)`, `unsupported(reasonId)`, or `unimplemented`; an
unimplemented row is an outstanding task, not an unsupported database feature.
Unregistered profiles are `unknown-profile` and fail before rendering/execution.
A profile absent only from the compiler's optimization candidate set is different:
Auto may use a proved frozen-capture replay with a semantically valid actual
provider profile. Invalid family/version/settings or an unsupported actual SQL
operation still fails before execution. Opportunistic candidates can be omitted
for capability reasons; explicit required candidates cannot silently disappear.

Application Auto policy and catalogue completeness are independent gates. An
available operation whose compiler binding is missing may leave the whole source
site unchanged with ORMPC002/RuntimeMissingBinding, preserving an AOT-safe runtime
path. The internal completeness check remains failed and final product acceptance
cannot mark that operation accepted. Ambiguous/wrong binding, invalid semantics,
corrupt generated code and changed C# meaning are errors. Require still rejects
unproved sites. No fallback shrinks the 62-family/complete declaration denominator.


The acceptance tool checks set equality in both directions: every public language
method resolves to a ledger row, and every binding resolves to the intended
method. It also checks every reachable shared node kind and renderer rule. A
renamed method, new overload or new upstream signature therefore cannot disappear
from the denominator without a reviewed disposition.

#### A02 parameter value inspection and forced rendering

At the jOOQ 3.21.10 pin, `AbstractParam.getValue()` and `$value()` return
the Java field `value`. Neither method produces a SQL node. Record these two
host inspections as `non-language` with their exact source signatures. Korda
keeps frozen payloads private and exposes the typed replay token from
`ParameterValues.GetCaptured<T>(Param<T>)`. Raw values may be mutable; a public
read of the frozen object would also allow an external mutation after capture.

Five further source signatures change actual rendered SQL for existing bound
inputs. They have a distinct, reviewed `unsupported-mode` disposition for the
current runtime and precompiler. This disposition requires an available upstream
declaration, an identified mode conflict and negative acceptance evidence. For
this pin, the allowed set is exactly the five declarations in this table. It
counts toward complete source coverage and separately reports unavailable-mode
rows. It confers zero accepted/emulated public bindings.

| Pinned declaration | Source behavior | Availability reason |
| --- | --- | --- |
| `org.jooq.Param.$inline(boolean)` | `Val.$inline` creates a new Val retaining its value/name/type and sets the requested inline flag. | `a02.parameter-render-mode` |
| `org.jooq.Param.setInline(boolean)` | `AbstractParamX.setInline` changes that flag on the existing object. | `a02.parameter-render-mode` |
| `DSL.inlined(Field<T>)`, `DSL.inlined(Condition)`, `DSL.inlined(QueryPart)` | All three wrap a query part and visit its subtree with the INLINED rendering context, including pre-existing bindings. | `a02.subtree-render-mode` |

Korda chooses structural Literal versus a frozen value slot at construction. The
accepted command/replay modes preserve SQL text and slot identity while values
change. They cannot reread arbitrary frozen arguments and replace markers with
value-dependent SQL. A static compiler may validate an explicitly supplied
structural literal according to its type's recipe; it cannot turn a bound input
into one. These two rendering policies are unavailable on PostgreSQL 18,
SQLite 3.45, MySQL 8.4 and MariaDB 11.8 independent of server grammar. Keep each
source signature and reason in the per-signature ledger, with no CLR method or
executable operation ID. The four-profile negative corpus covers named,
anonymous, repeated, mutable binary and unknown/custom carriers, a mixed
literal/bind predicate and a nested query. Require the original logical slot,
frozen contents and physical occurrences to survive composition or replay.
Check that no public wrapper or compiler binding silently admits either render
mode. Do not assign a structural-only identity operation or a caller-supplied
replacement value as the implementation of an upstream forcing operation.

This decision leaves `Sql.Literal(value, type)` available as an explicit
structural construction and `Sql.Value(value, type)` as an independently frozen
binding. Reopening the five declarations would require an approved explicit
runtime mode, closed per-type/provider SQL literal grammars, a solution for
missing or opaque captures and a distinct command/cache/precompile contract for
value-dependent text. The existing strict and frozen replay contracts continue
to require their fixed shapes.

#### A02 integer value carriers

In the 3.21.10 pin, the six overloads of each of `DSL.inline`, `DSL.val` and
`DSL.value` taking `byte`, boxed `Byte`, `UByte`, `UShort`, `UInteger`
or `BigInteger` preserve five SQL identities. `SQLDataType.TINYINT`,
`TINYINTUNSIGNED`, `SMALLINTUNSIGNED`, `INTEGERUNSIGNED` and
`DECIMAL_INTEGER` establish the operand and return types. Java primitive
`byte` maps to CLR `sbyte`; boxed and unsigned/reference overloads accept a
typed SQL NULL through the lifted carrier. Keep all eighteen inventory entries.

| SQL ID | CLR value | Logical domain | SqlTypes member |
| --- | --- | --- | --- |
| int8 | sbyte | −128..127 | Int8 |
| uint8 | byte | 0..255 | UInt8 |
| uint16 | ushort | 0..65535 | UInt16 |
| uint32 | uint | 0..4294967295 | UInt32 |
| decimal-integer | System.Numerics.BigInteger | finite exact signed integers with scale zero | DecimalInteger |

Include matching `Nullable`-prefixed members. These immutable BCL scalars support
identity snapshots. The implicit A02 overload selects the exact SQL ID and
declared nullability, and preserves the original closed type through capture,
literals, field metadata, generated bind sites and readers. Ordinary values
allocate a slot and replay its frozen contents. Explicit structural literals use
the canonical signed Int64 or unsigned UInt64 payload for the four small
carriers; the containing descriptor distinguishes their SQL identities. For
`TypedLiteral.BigIntegerValue(BigInteger Value)`, use tag 16, a UInt32
little-endian byte length and the shortest little-endian two's-complement
representation (zero is one 00 byte). Preserve the existing tags 0–15. The A02
decimal-integer descriptor is unfaceted; a fractional result, nonfinite numeric
or out-of-range physical value produces a checked conversion failure.

| Profile | Four fixed-width input and output representations | Decimal-integer input and output |
| --- | --- | --- |
| PostgreSQL 18 | use int2 for int8/uint8, int4 for uint16 and int8 for uint32, with checked narrowing on read | Unconstrained NUMERIC with integral value, up to 131072 decimal digits to the left of the decimal point. Do not issue an explicit precision modifier for that maximum. |
| MySQL 8.4 and MariaDB 11.8 | use exact signed TINYINT and unsigned TINYINT, SMALLINT, INT respectively, preserving signedness in provider metadata | DECIMAL(65,0) with an explicit exact transport. Reject magnitudes with more than 65 decimal digits before provider conversion. |
| SQLite 3.45 | use the INTEGER storage class with checked narrowing | Preserve only the exact signed Int64 INTEGER subset. Reject values outside that range before binding or writing a structural literal. Reject REAL and TEXT on read. |

An explicit lossless text adapter for a NUMERIC wire type can parse/format
invariant decimal digits using `BigInteger`, with scale/integrality, wire range,
result type and SQL cast checked. Do not pass a wide value through CLR
`decimal`, floating point, general string inference or driver coercion.
Physical representations are implementation details of explicitly registered
per-profile codecs. The SQL ID, checked conversion ID, profile and profile
version remain visible to preflight and generated command/result binding.
A SQL cast or arithmetic operation requiring a different domain needs its own
reviewed rule. This A02 contract confers no implicit cross-width arithmetic,
generic raw-SQL inference or DECIMAL support outside the stated range.

A declared column or parameter can carry its exact narrow protocol type. An
expression result can be wider. MySQL may report LONGLONG and MariaDB LONG for
`SELECT CAST(255 AS UNSIGNED), -128`. The exact closed reader for small
integers accepts signed/unsigned TINY, SHORT, INT24, LONG and LONGLONG integral
wire values in their actual signedness on both engines, then uses a checked
range test for the logical destination. PostgreSQL projections use an explicit
smallint/integer/bigint cast to the lossless storage width above when literal
or NULL inference would otherwise be ambiguous. PostgreSQL admits int2/int4/int8
integral results with checked narrowing, and SQLite inspects INTEGER storage
after the NULL check. For decimal-integer also admit exact integral wires
under the same checked rules; admit the profile's native exact decimal path
only for PostgreSQL and MySQL/MariaDB. Fractional or floating wires and unsigned
values beyond a signed target fail before a CLR value is returned. Exercise a
parameter, projected structural value, typed NULL, wider accepted wire, negative
unsigned target and positive overflow for each logical carrier and profile.

BigInteger is not a CLR compile-time constant. The strict compiler recognizes
only the exact BCL `new BigInteger(int|uint|long|ulong)` constructor symbols
with an integral constant operand, and the explicit method
`BigInteger.Parse(string, NumberStyles, IFormatProvider)` with a constant
string matching `[+-]?[0-9]+`, the exact constant
`NumberStyles.AllowLeadingSign` and the static
`CultureInfo.InvariantCulture` property. Evaluate these closed recipes with
bounded, checked compiler data and emit canonical tag 16 for the resulting
integer; equivalent signed/leading-zero text yields identical bytes. Use the
existing compiler resource limit with an explicit diagnostic when exceeded.
Accept typed nullable NULL, emitting the ordinary NULL tag and its exact
descriptor. Reject dynamic Parse, a local/captured BigInteger, arbitrary
constructor or conversion and invalid digit sequences as strict structural
inputs. Do not invoke user code or inline a bound value. Runtime `Literal`
with a supplied BigInteger still represents an explicitly requested structural
literal; `Value` accepts a computed BigInteger as a normal frozen slot. The
compiler/Native parity corpus includes positive and negative values above 96
bits via the constant digit recipe, constructor endpoints, invalid digits,
dynamic text/local strict rejection and ordinary bound capture/replay.

Tests exercise typed and nullable inference, width/sign-sensitive fingerprints,
−128/127, 255, 65535, 4294967295, negative and positive multi-byte BigInteger
sign-extension boundaries, values larger than 96 bits, each wire range boundary
and its immediate neighbors, checked result narrowing and rejection before
connection acquisition. Native and generated binds/results must agree; static
method binding alone does not establish driver coverage.

Vendor specifications for the physical ranges are [PostgreSQL numeric types](https://www.postgresql.org/docs/18/datatype-numeric.html), [MySQL integers](https://dev.mysql.com/doc/refman/8.4/en/integer-types.html), [MySQL DECIMAL characteristics](https://dev.mysql.com/doc/refman/8.4/en/precision-math-decimal-characteristics.html), [MariaDB DECIMAL](https://mariadb.com/docs/server/reference/data-types/numeric-data-types/decimal) and [SQLite storage classes](https://sqlite.org/datatype3.html).

#### E05 time with an explicit UTC offset

The four pinned DSL declarations for `currentOffsetTime()` and `offsetTime`
require a date-less wall time, its fractional seconds and its original offset.
The portable SQL ID is `timetz`. Contracts owns the immutable public
`Korda.Orm.SqlOffsetTime(long nanosecondsOfDay, int offsetSeconds)` value with
read-only `NanosecondsOfDay` and `OffsetSeconds`. The first component ranges
from 0 through 86,400,000,000,000 inclusive. The endpoint represents exactly
24:00:00, including its distinction from midnight. The second ranges from
−64,800 through +64,800 inclusive and measures whole seconds east of UTC.
Equality and hashing use both components. The default value is midnight UTC.
SQL NULL uses `SqlOffsetTime?`. Java's OffsetTime supports nanoseconds and
offsets up to 18 hours. PostgreSQL's end-of-day endpoint also has a lossless
representation. [Java OffsetTime](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/OffsetTime.html)
and [PostgreSQL 18 temporal types](https://www.postgresql.org/docs/18/datatype-datetime.html).

Types supplies `SqlTypes.OffsetTime` and `NullableOffsetTime` with default
precision 6. The former explicitly registers its immutable identity snapshot
policy and the latter uses the existing nullable lift. `SqlTypeRules.Define`
requires the `SqlOffsetTime` carrier (or its nullable lift), rejects precision
outside 0–9, and rejects any scale or length on a `timetz` descriptor with
KORM-TYPE-001. An omitted precision means 6. For each non-NULL value,
`ParameterCapture.ValidateValue` checks before and after snapshot that
`NanosecondsOfDay` is a multiple of `10^(9-precision)`. Structural literal
construction applies the same rule. A precision mismatch fails KORM-BIND-005.
The constructor rejects out-of-range components with KORM-TYPE-001.

Add the closed literal case `TypedLiteral.OffsetTimeValue(SqlOffsetTime Value)`.
Its canonical bytes are exactly the one-byte tag 15, followed by the
little-endian signed Int64 nanoseconds of day and little-endian signed Int32
offset seconds. The 13-byte encoding of midnight UTC is
`0f000000000000000000000000`. Midnight at offset −00:00:01 is
`0f0000000000000000ffffffff`. SQL NULL retains the single byte `00`.
Portable structural fingerprints use this tagged payload with the exact SQL
descriptor. Bound parameter values stay outside the structural fingerprint.

Language exposes `Sql.CurrentOffsetTime()` returning `Field<SqlOffsetTime>`
and `Sql.OffsetTime` overloads for `SqlOffsetTime`, `string` and
`Field<SqlOffsetTime>` returning that same field type. The current time is a
server expression, stable at PostgreSQL's transaction time. The value overload
captures one parameter against the default precision-6 descriptor. The string
overload parses an invariant local clock with a mandatory numeric offset or Z
and captures against that same descriptor at the original source call.
Accept HH:mm, optional :ss and optional 1–9 fractional second digits after
seconds. Numeric offsets use ±HH:mm with optional :ss. Reject invalid ranges
and a nonzero component after 24 hours. An otherwise valid value with nonzero
sub-microsecond digits therefore fails KORM-BIND-005 on either convenience
overload. Callers can capture or construct a structural literal at precision 9
through an explicitly declared neutral descriptor.

The field overload requires the exact portable `timetz` SQL identity and
valid facets, and preserves the field's captures, descriptor precision and
nullability. A custom SQL ID or domain using the same CLR type requires a
separately reviewed explicit cast into `timetz`. Passing that foreign field
directly fails KORM-TYPE-001. Existing nullable-field conventions apply.
These operations never consult the host clock, culture, calendar date or zone
database.

The PostgreSQL 18 capability requires a closed, lossless provider codec. Admit
precisions 0–6 and absolute offsets below 57,600 seconds. The unit check and
server offset limits precede dispatch for bound values. Projection and RETURNING
must read both components, including 24:00:00 and offsets with nonzero seconds.
A text transport may bind an invariant string through an explicit `timetz(p)`
SQL cast and use a structural text conversion at the final reader boundary with
a dedicated conversion ID. Keep native `timetz` within operations and retain
SQL NULL independently of midnight. Npgsql's documented default DateTimeOffset
mapping cannot represent the entire domain. A provider must prove its chosen
wire representation and actual AOT reader before advertising support.
[PostgreSQL offset limits](https://github.com/postgres/postgres/blob/REL_18_0/src/include/datatype/timestamp.h)
and [Npgsql time mappings](https://www.npgsql.org/doc/types/datetime.html).

SQLite 3.45, MySQL 8.4 and MariaDB 11.8 have no reviewed offset-preserving
codec or current-offset-time rule. Their first version rejects this SQL identity
with KORM-DIALECT-001 before execution. Required cases distinguish two offsets
at the same wall time, preserve nanoseconds in a precision-9 neutral descriptor,
reject precision loss, round-trip PostgreSQL microseconds and second offsets,
and distinguish SQL NULL, midnight and 24:00:00. Database and compiler acceptance
use the corresponding provider and frontend gates.

#### E05 elapsed day-to-second differences

The four no-unit `timestampDiff` overloads and four no-unit
`localDateTimeDiff` overloads take two local timestamps. Each endpoint is a
raw value or a typed field. They return the signed duration **first minus
second**. The DatePart overloads use their own start/end order and return an
integer count. Keep both operation identities and freeze raw endpoints in
source order. Use the proleptic Gregorian local timeline with 86,400 seconds
per day, independent of the session time zone or daylight-saving changes.
A nullable endpoint yields SQL NULL. Zero elapsed time is an ordinary value.
[TimestampDiff source](https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/TimestampDiff.java).

Use the portable SQL identity `interval-day-second` and the existing CLR
`TimeSpan` carrier for this local-timestamp result domain. Types exposes
`SqlTypes.DayToSecond` and `SqlTypes.NullableDayToSecond` with default fractional
precision 6, explicit immutable identity snapshot and nullable lift. A neutral
descriptor permits precision 0–7, with omission interpreted as 6. Reject other
carriers, scale, length and invalid precision with KORM-TYPE-001.
`ParameterCapture.ValidateValue` checks before and after snapshot that signed
ticks are divisible by `10^(7-p)`. Apply the same rule to structural literals.
Precision loss fails KORM-BIND-005. Signed remainder avoids an absolute-value
overflow at `TimeSpan.MinValue`. The existing literal case
`TypedLiteral.IntervalValue(TimeSpan Value)` keeps byte tag 12 followed by the
little-endian Int64 ticks. Zero is `0c0000000000000000`, minus one tick at
precision 7 is `0cffffffffffffffff`, and SQL NULL retains `00`.
[TimeSpan tick representation](https://learn.microsoft.com/en-us/dotnet/api/system.timespan.ticks).

The difference of two CLR local timestamps fits this signed carrier. The
precision of a difference is the maximum declared endpoint precision, with
an omitted endpoint precision interpreted as 6. Keep the full declared
descriptor and checked result type at both frontends. A general upstream
DayToSecond value outside the CLR range or carrying fractional nanoseconds
between ticks requires a separate carrier or an explicit capability rejection.
Reject any nonzero calendar-month component when reading this duration
identity. Month/year intervals remain independently represented.

| Profile | Required closed codec and grammar |
| --- | --- |
| PostgreSQL 18 | `postgresql.interval-day-second.exact.v1` accepts precision up to 6. Subtract two SQL timestamps without time zone. Bind and read the native interval with zero months. Combine its signed days and microseconds in checked wide arithmetic before converting to Int64 ticks. Reject a nonzero month count, overflow or a value outside its declared precision. |
| MySQL 8.4 / MariaDB 11.8 | `mysql.interval-day-second.micros.v1` / `mariadb.interval-day-second.micros.v1` accept precision up to 6. `TIMESTAMPDIFF(MICROSECOND, second, first)` uses a signed integer. The explicit result conversion checks range and multiplies by ten ticks per microsecond. Bind only exactly representable microseconds and preserve NULL. |
| SQLite 3.45 | `sqlite.interval-day-second.micros.v1` accepts precision up to 6 with the selected invariant local-timestamp codec. Subtract integer whole seconds and exact fractional microseconds for each endpoint. Keep the integer throughout and use the same checked conversion. |

Each profile advertises support only after its actual provider reader/binder and
static Native AOT path have passed. Until then the capability stays closed.
An unavailable codec or descriptor precision fails KORM-DIALECT-001 before
dispatch. A returned interval with an invalid month, range, quantum or storage
class fails KORM-MAP-002. Preserve the logical SQL duration identity through
the MySQL, MariaDB and SQLite physical microsecond transport, including nested
expressions. Check the duration over midnight in both directions, one
microsecond, a negative mixed day/time result, NULL versus zero, neutral
precision 7, long endpoints and checked reader overflow. Preserve original source evaluation
order. Record ordered physical parameter occurrences in the order in which the
SQL renderer emits them, including dialects that reverse the endpoints.
[PostgreSQL interval representation](https://www.postgresql.org/docs/18/datatype-datetime.html)
and [Npgsql interval mapping](https://www.npgsql.org/doc/types/datetime.html#detailed-behavior-reading-values-from-the-database).

#### E05 offset-date-time source disposition

Track the four pinned DSL declarations individually. The raw
`offsetDateTime(OffsetDateTime)` captures the supplied value. The string form
`offsetDateTime(String)` converts at construction. The field form
`offsetDateTime(Field<OffsetDateTime>)` performs a typed SQL conversion.
`currentOffsetDateTime()` is a database clock and uses the active session's
offset. Java's offset date-time exposes its local date/time and offset
independently of its instant. For example, 2024-01-01T00:00Z and
2024-01-01T01:00+01:00 denote the same instant and different local values.
[DSL source](https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/DSL.java)
and [Java OffsetDateTime](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/OffsetDateTime.html).

The declared `SqlTypes.TimestampTz`/nullable carrier accepts UTC instants with
offset zero and its exact declared microsecond-or-coarser quantum. Raw or parsed
values with a nonzero offset fail KORM-BIND-005 before normalization. The
instant constructor can explicitly resolve a zoned string to its UTC instant.
The offset-date-time constructor preserves the offset or fails. A date/time
string whose interpretation needs a default zone requires a declared zone
policy. Reject an otherwise valid zone-dependent form with KORM-TYPE-001 when
the policy is absent. Malformed calendar text follows the ordinary nullable
conversion result. An exact UTC field retains identity, facets and nullability.
An unrelated field using the same CLR carrier fails KORM-QUERY-002.

For the native source subset, require a PostgreSQL 18 profile with a verified
`TimeZone=UTC` session when an operation exposes an observable UTC offset.
The zero-argument function consumes the server transaction clock. Capture and
render never read the host clock or change the connection's timezone. Preserve
the actual UTC bind/read proof independently of SQL-grammar tests.
PostgreSQL stores a UTC instant and derives the display offset from the session.
The PostgreSQL JDBC and Npgsql offset date-time readers expose UTC here.
[PostgreSQL 18 storage semantics](https://www.postgresql.org/docs/18/datatype-datetime.html),
[pgJDBC Java time mappings](https://jdbc.postgresql.org/documentation/query/#using-java-8-date-and-time-classes)
and [Npgsql date/time mappings](https://www.npgsql.org/doc/types/datetime.html).

Keep the arbitrary original-offset requirement attached to each applicable
source row with disposition `required-planned`. Record the UTC-only candidate
method identities separately. The UTC subset alone cannot accept any source
row that also exposes an arbitrary original offset. For PostgreSQL native
timestamptz and SQLite's canonical UTC TEXT storage, the original offset
has no physical representation. SQLite parameters, literals, stored fields and
results of type `SqlTypes.TimestampTz` use `yyyy-MM-ddTHH:mm:ss.ffffffZ`.
The SQLite `currentInstant()` result uses the UTC statement clock at its native
whole-second precision and carries six zero fractional digits. Compare it with
a stored instant and read it through the same strict provider codec. Signed
integer microseconds are the distinct day-to-second duration representation. The MySQL 8.4 and MariaDB 11.8 temporal
columns in the pinned profiles also lack a stored source offset. Give those
physical original-offset paths a specific unsupported reason; keep the UTC
path unimplemented on any profile without its verified codec and settings.
A future declaration of composite storage or explicit encoded columns requires
an independently reviewed logical identity, carrier bounds, canonical literal
encoding, capture policy, SQL operand rules and actual per-provider Native AOT
bind/read evidence. Do not synthesize the original offset from the host, a
connection display format, or a hidden column. The date-less timetz policy
and the UTC-instant type each retain their existing meaning.

#### Q03 PostgreSQL tuple identifiers

PostgreSQL 18 exposes a heap tuple's current location through the system column
`ctid`. Its base type is `pg_catalog.tid`, with a six-byte binary payload.
The pin's `Table.rowid()` and `QOM.QualifiedRowid.$table()` select `ctid`
through the relation's lexical alias on PostgreSQL. An UPDATE or physical
rewrite can move the tuple. Its location carries neither the relation identity
nor a stable application key. Preserve the actual relation in the Q03 field
node and in model read/replacement. [jOOQ QualifiedRowid](https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/QualifiedRowid.java)

Contracts owns the immutable public value `SqlTupleId(uint BlockNumber,
ushort OffsetNumber)` with component-wise equality. All 48-bit patterns can
travel in a value, including offset zero, zero block, and the pair of unsigned
maxima. Constructing a value does not certify a visible tuple at that location.
Types owns the closed descriptors `SqlTypes.TupleId` and
`SqlTypes.NullableTupleId` for SQL identity `postgresql.tid` with
`SqlTupleId` and `SqlTupleId?`. Reject length, precision, scale and a
different underlying carrier for the built-in ID. Use the immutable identity
snapshot for scalar/list capture. Preserve a typed SQL NULL independently of
the present value `(0,0)`.

A structural `TypedLiteral.TupleIdValue(SqlTupleId Value)` uses canonical tag
17 followed by UInt32 little-endian block and UInt16 little-endian offset.
For `(65537,258)` the complete structural literal is `11010001000201`.
The explicit strict structural recipe accepts the exact two-argument
constructor with checked compile-time constant components, and typed nullable
NULL uses the established NULL tag. A calculated tuple ID can use an ordinary
frozen value slot. The compiler emits descriptor/constructor identity without
calling user code. Native and strict parity must distinguish descriptor,
parameter occurrence and structural literal.

The Q03 PostgreSQL source form returns a typed field with the tuple identifier
descriptor and contributes a relation reference. Validate the field's physical
table and lexical scope before resolving the alias. The result in an
outer-join projection can be SQL NULL and requires a nullable read declaration.
SQLite's ordinary rowid tables instead expose a signed SQLite INTEGER, with
explicit physical table-kind and spelling-specific shadowing evidence.
SQLiteDSL.rowid() spells the unqualified `_rowid_`; the qualified Table
form spells `rowid`. For the unqualified spelling, check the complete visible
FROM scope at its use site. The initial admission requires exactly one physical
SQLite rowid relation with complete column metadata and no case-insensitive
`_rowid_` shadow. Reject joins with a competing source, ambiguous lookup and
unproven scopes before writing SQL. In SQLite 3.45.3, if a second joined
table declares a TEXT `_rowid_`, its value can win over the first table’s
implicit integer. For qualified `rowid`, verify the bound table and its own
`rowid` shadow only. MySQL and MariaDB have no corresponding implicit field.
The separate PostgreSQL `oid(table)` source refers to the table's declared
four-byte `oid` column and returns an unsigned value widened to Int64.
Require evidence for that column on the actual table, including system
catalogs. Each of these source forms has its own profile and result metadata.

A PostgreSQL driver claiming `postgresql.tid.exact.v1` binds and reads the
actual binary `pg_catalog.tid` field with unsigned network-order UInt32 block
followed by UInt16 offset. Validate backend type, six-byte payload length and
wire format before decoding. Handle protocol NULL outside the decoder and
reject mismatched result types or malformed non-null lengths. Built-in
execution uses the closed codec only after static registration. An explicitly
registered custom closed PostgreSQL mapping can consume the same physical
type using its distinct conversion identity and exact wire contract. Preserve
the mapping identity through binding, shape validation and generated readers.
A SQL spelling or a `SqlTypes.Define<T>` descriptor alone cannot advertise
the codec. Keep driver packages out of Contracts, Types and Language.
[Npgsql 11 binary converter](https://github.com/npgsql/npgsql/blob/4d174200ed48e3e3ab16419dbf84dd655da59de6/src/Npgsql/Internal/Converters/Internal/TidConverter.cs)

PostgreSQL 18.7 `pg_type` reports `tid / b / 6 / tidsend` and
`oid / b / 4 / oidsend`. In a fresh temporary heap, the first inserted tuple
returned `(0,1)`, type `tid`, and `000000000001` from `tidsend(ctid)`.
Independent `encode(tidsend(value),'hex')` probes returned these wire bytes.

| Value | PostgreSQL network payload |
| --- | --- |
| (0,0) | `000000000000` |
| (1,1) | `000000010001` |
| (65537,258) | `000100010102` |
| (4294967295,65535) | `ffffffffffff` |

### 2.2 Canonical source and package files

The maintained input root is `src/Orm/Language/Catalog/`. Its exact file layout is:

| Relative file | Fixed contents |
| --- | --- |
| `catalog.json` | FormatVersion=1, Kind=`source`, ContractVersion=`0.4.0`, RulesVersion=`0.3.0`, the upstream pin and an ordinally sorted explicit `Files` list of relative path/SHA-256 pairs; the manifest excludes itself |
| `operations/<familyId>.json` | Exactly one file for each of the 62 family IDs in section 6; ordered operation definitions, full-signature rows and source-disposition rows. Empty accepted-operation sets still retain their source-gap/service rows. |
| `profiles/postgresql-18.json`, `profiles/sqlite-3.45.json`, `profiles/mysql-8.4.json`, `profiles/mariadb-11.8.json` | Each profile's exact family/version/settings conditions and per-operation availability, rule, validator, codec and transport metadata. Filenames identify maintained rule sets; they are not consumer profile aliases. |

The source manifest's exact root-key order is FormatVersion, Kind,
ContractVersion, RulesVersion, Upstream, Files. Upstream has Project=`jOOQ`,
Version=`3.21.10`, Commit=the pin above, in that order. Each Files entry has Path
then Sha256. Paths are the listed forward-slash relative paths with no traversal.
The package root inserts SourceCatalogHash after Upstream and before Files.

The operation-file root fields, in order, are `FormatVersion`, `FamilyId`,
`Operations`, `Signatures`, `SourceEntries`. Operations contain the semantic fields
from section 2.1; Signatures contain its upstream and C# full identities and their
binding/operation references; SourceEntries retain non-method QOM/renderer/source
dispositions. This grouping does not change the one-row-per-signature denominator.
Profile-file roots contain `FormatVersion`, `RuleSetId`, `ProfileDomain`, `Entries`.
Each entry references exact OperationId/AvailabilityId pairs and the capability
payload in section 3.3. A profile domain records the full supported version
interval and structural setting constraints, never a connection string.

All files use UTF-8 without BOM, LF, one trailing LF, schema-declared object-key
order, two-space indentation and invariant integer/Boolean/string/null encoding.
Reject unknown/duplicate properties. Sort operation/signature/source/profile
entries by their declared ordinal ID; preserve semantic child, parameter, argument,
clause and test-sequence order inside a row. SHA-256 is lowercase hexadecimal over
exact bytes. `CatalogHash` is SHA-256 over the canonical source catalog.json bytes;
its listed hashes bind the source data transitively. Validation checks that list
against exactly the 62 operation and four profile files before code generation.

The package-owned copy is under `tools/net11.0/any/catalog/`. Keep the same relative
operation/profile filenames and add exactly `method-bindings.json` and
`coverage-manifest.json`, generated from the reviewed source files. The package's
catalog.json has Kind=`package`, retains `SourceCatalogHash`, and explicitly hashes
all 68 payload files; it excludes itself. Method bindings use the main compiler
contract's fields and coverage-manifest uses section 2.1's dispositions/cases.
Do not introduce another package-specific ledger. The build embeds the validated
source CatalogHash in generated closed dispatch tables; it does not hash its own
generated assembly recursively. Host startup verifies the package manifest,
source-data hash, generated-table hash identity and exact ContractVersion `0.4.0` /
RulesVersion `0.3.0` before
using any row. Reconstruct the source manifest by retaining its 66 source payload
entries, setting Kind=source and omitting package-only SourceCatalogHash; its
canonical hash must reproduce SourceCatalogHash. No upstream Java source, audit script, raw probe output or user
runtime value is part of this payload.

## 3. One extension protocol for both frontends

### 3.1 Method identification and dispatch

Use Roslyn's `IInvocationOperation.TargetMethod`, normalize a reduced extension
method through `ReducedFrom`, then use `OriginalDefinition` for catalogue lookup.
Resolve declared methods in the current compilation and compare with
`SymbolEqualityComparer.Default`. Preserve constructed generic arguments for type
checking. A syntax name is only a cheap candidate filter. A user method named
`Select`, a type with the same short name, an unrelated extension overload or an
attribute copied into another assembly is not a registered operation.

At package build time, generate an immutable `MethodBinding` table from the same
reviewed catalogue which generates public declarations. At consumer compilation
time, resolve those entries to symbols once per compilation. Cache that symbol
table within the compilation, never globally across compilations. Use full
metadata identities only as stable persisted keys; do not dispatch semantically
on `ToDisplayString()` text or on a method name alone.

The complete `MethodBinding` fields are fixed in compile-time-design section 4.1,
including `EvaluationRecipeId` and `AvailabilityId`. Its `ParameterRoles` use the
following argument subrecords; these are specification records, not a new public
application API:

```csharp
internal sealed record ArgumentBinding(
    int ParameterOrdinal,
    ArgumentRole Role,
    CardinalityRule Cardinality,
    StaticValueDomainId? StaticDomain);

internal enum ArgumentRole {
    SqlChild, RuntimeValue, StructuralConstant, SchemaReference,
    SqlTypeReference, ResultShapeReference, SqlLambda, SqlChildList,
    RuntimeValueList, ExecutionReceiver, ExecutionOption
}
```

The persisted method identity includes the fields specified by `csharpMethods`
above. The
concrete enum/table values are generated with explicit stable IDs and deterministic
ordering. `SemanticRecipeId` identifies a strongly typed shared factory and
builder transition, not a reflection call, dynamically compiled delegate, SQL text template or arbitrary
plug-in callback.

### 3.2 Lowering an admitted invocation

Apply this algorithm recursively to the complete receiver and argument graph:

1. Resolve the exact method and binding. A missing method binding is a catalogue
   coverage diagnostic, never a guessed ordinary function call.
2. Read bound arguments by `IArgumentOperation.Parameter.Ordinal` to select their
   semantic role. Separately retain their **source evaluation order** for the
   runtime evaluation schedule. Named arguments do not reorder evaluation into
   declaration order. Materialize optional default values from the bound symbol.
3. For `SqlChild`, recursively lower the child using its registered construction.
   For lists, flatten only statically known list/array/collection-expression
   elements with a fixed count. Retain order and duplicate occurrences. This is
   semantic flattening, not permission to erase observable C# collection
   construction. Preserve explicit constructor, builder, Add, enumeration and
   ParamCollection effects under compile-time-design section 4.4; only its
   admitted compiler-expanded array construction can be removed.
4. For `RuntimeValue`, record the typed original expression as a runtime input and
   put a typed placeholder in the semantic graph. The compiler does not call that
   expression. Two source evaluations remain two evaluations even if their text
   matches. An explicitly reused Param has the documented shared-slot identity.
5. For structural constants, accept only Roslyn constants or the explicitly
   supported closed structural constructors. Validate the expected enum/string/
   identifier domain. A runtime string used as a column name is not a bind value.
6. Resolve generated schema/type/result metadata from the versioned portable
   metadata contract. Do not execute static initializers or getters to obtain it.
7. For `SqlLambda`, introduce a scoped SQL-variable binding, analyze the lambda
   body as registered SQL operations, and capture runtime data as ordinary typed
   inputs. Validate escape, shadowing and parameter/result SQL types. Never invoke
   the delegate during a build.
8. Call the same immutable semantic factory used by the runtime frontend with the
   same children, structural data, type and conversion identities. The factory
   validates structure without requiring concrete runtime data.
9. Run the shared validation, profile lowering and rendering passes. Freeze SQL,
   occurrences, result shape and command plan atomically. The compile frontend
   owns no alternative SQL spellings or NULL emulation rules.
10. Give the graph's typed input schedule and frozen plan to the selected call
    replacement/emission stage. If any part of a supposedly static graph still
    needs runtime AST construction or rendering, reject the static classification.

Runtime data checks whose failure depends on a runtime value remain in the typed
generated binding path. Compile-time structural checks must not suppress source
evaluations or alter their exception order; the main compile-time contract owns
the effect-preserving schedule and its guard rules.

### 3.3 What an extension changes

| Extension | Required edits | Edits that are not required |
| --- | --- | --- |
| A scalar function with existing argument and result shapes | Catalogue row(s), generated public overloads and FunctionId, shared type/null rule, shared renderer case, profile entries and fixtures | C# call locator, runtime-value extraction, chain replacement, build pipeline or Dapper execution |
| Another overload or spelling alias | Exact method binding, conversion/default/params rule and overload tests; point to existing operation | A second semantic operation or SQL implementation |
| Another aggregate/window modifier | The relevant typed modifier data/validation and shared renderer; method-to-transition binding | A separate compiler SQL clause emitter |
| New relational grammar | Contracts node and child descriptor, shared factory/validator/renderer, public builder transitions and catalogue bindings | A new domain compiler or a parser for arbitrary C# |
| New database profile | Versioned capability/lowering table and provider codec coverage; package manifest; applicable fixtures | Rewriting the C# frontend for each dialect |
| New user-defined function | Explicit immutable database name/signature/result/volatility metadata, typed factory binding and native profile declaration | Reflection over arbitrary user helper methods or executing them during compilation |

The first implementation uses generated closed tables and switches. It does not
introduce runtime plug-in scanning or an unbounded general DSL compiler. A new
grammar needs a reviewed node contract because SQL semantics really changed; an
ordinary function using an existing grammar needs a catalogue entry. A generic
registry does not supply the missing jOOQ semantics by itself.

The following internal declarations live in Contracts alongside IDialectRules;
they are immutable data, not a runtime extension API:

```csharp
internal enum SqlCapabilityState { Native, Emulated, Unsupported, Unimplemented }
internal enum ExpansionPhase { None, BeforeDialect, Dialect, AfterDialect }
internal enum CommandTransportRequirement { Any, MySqlConnectorText }
internal sealed record DialectCapability(
    string OperationId, string AvailabilityId, SqlCapabilityState State,
    ImmutableArray<string> ValidatorIds, string? LoweringRuleId,
    ExpansionPhase Phase, string? ReasonId,
    ImmutableArray<string> RequiredCodecIds, CommandTransportRequirement Transport);
internal sealed record DialectCapabilitySet(
    string CatalogHash, string RulesVersion, SqlProfile ProfileMetadata,
    ImmutableArray<DialectCapability> Entries)
{
    internal DialectCapability Require(string operationId, string availabilityId);
}
// Added to the existing internal interface:
// DialectCapabilitySet DescribeCapabilities(SqlProfile profile);
```

`DescribeCapabilities` validates the supplied profile and returns the generated
snapshot for its complete metadata. ProfileMetadata has Rules=null; compare
family, minimum/maximum version, placeholder style and every ordinal setting
pair, never a display name or rules-object reference. A capability must hold over
the profile's entire declared version interval. An unknown interval, setting,
transport requirement or rule ID fails before rendering. The set's CatalogHash
and RulesVersion must match the selected semantic catalogue and `rules_version`.
Do not return a mutable profile dictionary as a capability snapshot.

Use the exact OperationId and AvailabilityId from the direct MethodBinding or
its selected receiver entry under compile-time-design section 4.1. The M05
fixed-degree RETURNING source signatures retain separate INSERT, UPDATE and
DELETE coverage for every degree and profile. Each shared C# overload resolves
once. For example, the MariaDB 11.8 catalogue admits fixed INSERT and DELETE
RETURNING and records fixed UPDATE RETURNING as unsupported.
An operation can have several availability variants, for example literal versus
parameter window offsets. Generate one ordinal per sorted `(OperationId,
AvailabilityId)` pair. Require uses the generated closed switch/index to retrieve
that entry and checks both keys; it neither scans the runtime assemblies nor
matches a method/function name. Generate all four dialects' tables from the same
four profile files. No second manually maintained capability registry exists in
Rendering or Compiler. Native requires no lowering ID and Phase=None; Emulated
requires exactly one known rule ID and its declared phase; Unsupported requires a
known reason ID and no lowering; Unimplemented is never executable support.
RequiredCodecIds are exact closed codec identities, not instructions to discover
or instantiate codecs. A non-Any transport requirement constrains the complete
SqlProfile metadata already preserved in the frozen plan.

For contract 0.4 (retaining SQL rules 0.3), MySqlConnectorText is statically satisfied by the selected
ORM-C04 execution implementation: CanPrepare=false, fresh commands and no public
Prepare-mode toggle. Rendering never references Execution and never detects this
policy from request values, first-row behavior or loaded driver types. MySQL and
MariaDB profiles require the immutable setting
`command_transport="mysqlconnector.text"`. DescribeCapabilities validates it;
the ordinary profile hash/equality and existing compiled Profile field preserve
it with rules_version=0.3.0. ORM-C04's existing preflight verifies that the selected
services support that static transport. No extra public plan field or independent
execution-contract-ID format is introduced. Pure SQL/template export preserves
that profile setting for its consumer. Adding prepared transport later
requires an explicitly reviewed profile/execution-contract extension; the same
accepted profile cannot silently change wire mode.

ValidatorIds reference generated strongly typed validator dispatch entries. They
include the operation's existing structural/type/scope rule IDs plus any profile
guards; they are not expression strings or reflected callbacks. The catalogue
defines each validator once with an argument descriptor vector and a positive
and negative case. Fixed shared guard identities include `profile.interval`,
`profile.settings`, `transport.mysqlconnector.text`, `scope.lexical`,
`window.offset.integral`, `window.frame.categories`, `sql.stability.duplicate`,
`collection.correlated-derived`, and `result.closed-codec`. Add an operation guard
through the same declared-ID generation protocol; a missing guard never means
permission to skip validation. Runtime-value checks such as nonnegative captured
offsets remain evaluation/bind guards at their existing time.

The common Rendering pipeline calls expansion passes in this exact order:

1. Validate the source graph, then call DescribeCapabilities once and verify the
   metadata/hash identity. No request values or database connection are supplied.
2. Call `ExpansionLowering.BeforeDialect(root,profile,capabilities)`. Its generated
   ordered rule list resolves named-window inheritance, lowers QUALIFY before
   DISTINCT ON, then applies the declared join/row-quantifier/aggregate/scalar
   expansions. Each pass visits children in semantic order and preserves result,
   scope, conversion and source-expression occurrence identities.
3. Call the existing rules.Lower. That implementation invokes pure NestedLowering
   before its own dialect transforms. Dialects do not reference Rendering;
   Nested references no Rendering, Compiler or Execution assembly.
4. Call `ExpansionLowering.AfterDialect(root,profile,capabilities)` on the resulting
   graph to handle only the catalogue's declared expansion nodes introduced by
   step 3. Its finite generated rule list is a topologically sorted dependency
   graph: each rule declares input tags, emitted tags and a strictly decreasing
   expansion rank. Execute that ordered list once, not an open-ended fixed-point
   loop. It must not introduce Nested nodes or nodes requiring a completed dialect
   phase. Reject an undeclared output tag/rank or remaining mandatory expansion.
5. Revalidate, then use the existing common/dialect writer dispatch to allocate
   final occurrences and result columns and freeze the template. Both frontends
   run these same stages; no phase is copied into the C# compiler.

`ExpansionLowering` is internal to Rendering and owned by Language Expansion in
Rendering/Expansion. Both methods return SqlNode and receive only the three
arguments shown. The source-to-output rule manifest makes phase closure testable;
concrete dialects only implement Contracts interfaces and their own pure rules.
The catalogue's test for an after-phase rule emitting a new NestedMultisetNode
must fail instead of adding a reverse assembly reference or recursively calling
the whole renderer.

### 3.4 Static metadata and evaluation boundaries

| Input | Precompilation rule |
| --- | --- |
| A runtime scalar, nullable scalar, typed array, JSON document, XML document, range, enum or domain value | A runtime slot when the selected profile/codec supports that SQL type; no change to SQL structure |
| SQL literal required by syntax, alias, schema/table/column name, precision/scale, window-frame unit, ordering direction, conflict action or DDL option | A known structural value; enumerate a bounded set of complete plans for an explicitly supported finite branch, otherwise use the reported runtime path |
| `Inline(runtimeValue)` | Not a fixed SQL string. It requires an explicitly admitted runtime rendering mode; never relabel it a normal bind parameter |
| `IN` with a runtime collection | A stable native array/table-valued representation where the existing profile supports it, or a recorded finite cardinality specialization. Unknown cardinality with textual placeholder expansion remains a runtime shape |
| SQL `random`, UUID generation, sequence next value, current timestamp or a UDF | SQL operations evaluated by the database. They are not C# constants. Track their SQL volatility separately from C# expression effects |
| A statically constructed SQL array lambda or recursive CTE | Static grammar with lexical SQL bindings; ordinary recursive lowering of a finite graph |
| A generated schema relation, alias or column handle | Resolve portable metadata and create deterministic lexical relation IDs; do not read runtime objects by reflection |
| An unknown user helper returning a query/field, mutable query variable, runtime collection of fields, custom renderer or delegate | Explicit unsupported-construction diagnostic unless its finite structure is proven by a supported rule; the AOT-compatible runtime frontend remains available |
| A fixed declared SQL template plus typed slots and known result shape | Ahead-of-time template binding is allowed through the existing declared-SQL contract; this is not evidence of typed grammar translation for every token inside that SQL |

## 4. Shared node additions and mechanical API rules

All nodes remain immutable Contracts data. Typed handles/capture sidecars and the
existing visitor/pass ordering remain unchanged. `FunctionId` becomes a generated
closed catalogue covering the scalar IDs below; it is not a user-provided SQL
function name. Existing arithmetic/comparison/CASE nodes retain their dedicated
semantics. The compiler must call the same factories as the runtime path.

The following grammar additions are required; the indicated fields are the
ordered semantic payload. An ID/enum below has a finite declaration generated from
the catalogue and no arbitrary callback member.

| Node or node extension | Ordered payload and validation |
| --- | --- |
| `AggregateCallNode` | Operation ID; ordered arguments; DISTINCT; optional FILTER; within-group sort fields; result SQL type/conversion. Each operation declares its allowed modifiers and empty-set/NULL behavior. Ordered-set and hypothetical-set arguments remain distinct from ordering keys. |
| `WindowCallNode` / existing `OverNode` | Function/aggregate child; named or inline window; null treatment; first/last choice; optional offset/default children; result type/conversion. Function-specific frame/ordering requirements are explicit. |
| `NamedFunctionNode` | Immutable database name; function/aggregate category; declared argument/result descriptors; ordered argument nodes; volatility; profile capability ID. No format string controls SQL syntax. |
| `TableFunctionNode` | Immutable database name or closed built-in operation ID; ordered SQL argument nodes; declared output-column descriptor vector; ordinality flag/column; lateral/correlation permission; alias and lexical RelationId; profile capability ID. Output shape is known before execution. |
| `QuantifiedComparisonNode` | Comparison; left scalar or row; ANY/ALL; subquery or typed array; row degree and comparison descriptors. Preserve three-valued and empty-set semantics. |
| `PredicateNode` additions | XOR, document/JSON predicates, binary and quantified pattern predicates, row OVERLAPS and row distinctness. An operation tag selects source-derived semantics; flags never stand for raw SQL. |
| `SqlFragmentNode` (X01) | Exact profile; ordered literal segments; ordered hole indices; typed SQL children; optional scalar result descriptor (a condition has SQL three-valued truth). There is exactly one more literal segment than holes. |
| `SqlFragmentTableNode` (X01) | Frozen fragment; fresh lexical relation ID; declared alias; nonempty ordered result shape with unique column names. Typed columns preserve conversion IDs and validate against this shape. |
| `SqlFragmentQueryNode` (X01/D05) | Frozen SQL fragment and its declared ordered scalar result shape. The shape defines projection metadata. Only typed fragment holes are SQL expression children. |
| `GroupingNode` | Empty, ROLLUP, CUBE or ordered GROUPING SETS; ordered lists of expression nodes. GROUPING result width/type is fixed by the selected operation. |
| `SeekNode` | Ordered sort descriptors; before/after; typed key values; inclusive/exclusive rule; explicit NULL order. Bind to the same order list as the enclosing SELECT. |
| Relation extensions | Lateral/correlation permission; JOIN type and ON/USING/key mapping; sample method/size/unit/repeatable seed; ordinality; table-function metadata; source/result shape; immutable alias and hints. Preserve lexical relation identity. |
| `SQLLambdaNode` | Ordered SQL-variable declarations and descriptors; body node; captured slot references; result descriptor. Variables have lexical IDs, not globally substituted strings. |
| JSON/XML construction nodes | Ordered members/arguments; key/name/path nodes in their documented roles; NULL/ABSENT policy; RETURNING type; wrapper/empty/error policy; XML document/content and passing mode. |
| `JsonTableNode`, `XmlTableNode` | Input value; static row path; ordered column descriptors with name, type, path, ordinality and allowed default/error policy; result relation/shape. Nested-column grammar is admitted only if present and implemented for that operation/profile. |
| `UdtConstructorNode`, `UdtMemberNode` | Static composite SQL identity and member descriptors; ordered arguments or source/member path; type/conversion. No generated Java Record or runtime DTO member discovery. |
| `SequenceValueNode` | Static sequence descriptor; current/next; result type; SQL volatility. Sequence access is not evaluated at build time. |
| `MergeNode` | WITH definitions; target; USING relation/query; ON; ordered matched/not-matched/by-source clauses; optional result projection. Each action contains its predicate and typed assignment/insert/delete payload. Preserve clause order and disjoint target/source scopes. |
| `DdlCommandNode` | Typed DDL action; object kind/name; existence mode; ordered typed action payload; native/emulation requirement. It cannot contain arbitrary dictionaries of optional strings. The action variants are the complete public Create/Alter/Drop Step operations of the source family in section 6. |
| DDL action payloads | Column definitions carry SQL type/facets/nullability/default/identity/generation; constraints carry ordered columns/expression/referenced key/actions; index carries keys/include/predicate/uniqueness; view carries SELECT/result columns; sequence carries typed options; rename carries old/new names. Alter action variants are mutually exclusive or an explicit ordered action list. |
| `StatementSequenceNode` | Ordered statement nodes and declared result/transaction effects; command plan kind. A sequence is not silently concatenated and submitted as a single command. |

The exact DDL action set is obtained mechanically from the pinned public Step
signatures, preserving the corresponding constructor fields in `*Impl` renderers.
There is no discretionary choice to omit a supported Step because it was absent
from QOM. Constraints, sequence options, column generation and defaults are SQL
structure and use the same descriptors as schema generation.

Extend generated row, tuple, projection and DML value convenience arities through
1..22, matching the pinned jOOQ degree-specialized family. Preserve existing scalar
Select behavior and Row1..8 signatures. Degree-N paths use immutable explicit
typed-shape descriptors; they do not synthesize CLR types. The compile frontend
is degree independent and iterates declared children. Runtime SQL value lists and
unknown projection lists are still subject to section 3.4.

Public spelling follows the already selected C# names. For new entries, convert
Java lower camel case to PascalCase, remove only Java keyword-escape suffixes,
and retain meaningful SQL acronyms consistently with the existing API. Existing
aliases point to one semantic ID. Java `Field<T>`/value/parameter overload groups
become the already established Field/typed-value/Param overload patterns; reference
nullability never creates CLR-overload distinctions. Java `Class<T>`/`DataType<T>`
arguments become the existing static SQL-type descriptors, not runtime reflection.
The complete resulting C# signatures are generated, checked for collisions and
reviewed in the per-signature ledger before publication.

### 4.1 Exact DDL command seam

DDL is a SQL command family and is mandatory. It is not a Mutation subtype. Add
this Contracts handle, with the same internal capture ownership as the existing
query/mutation handles:

```csharp
namespace Korda.Orm;

public sealed class DdlCommand
{
    internal DdlCommandNode Node { get; }
    internal ParameterValues Captured { get; }
    internal DdlCommand(DdlCommandNode node, ParameterValues captured);
}

// Existing Rendering.SqlRenderer facade; same namespace as its current overloads.
public static RenderedMutationTemplate Render(
    DdlCommand command, SqlProfile profile, RenderShape? shape = null);
public static BoundMutation RenderAndBind(
    DdlCommand command, SqlProfile profile, ParameterValues? explicitValues = null);

// Korda.Orm.Execution.DdlExecutionExtensions
public static int Execute(this DdlCommand command, OrmSession session);
public static Task<int> ExecuteAsync(this DdlCommand command,
    OrmSession session, CancellationToken cancellationToken = default);
```

`RenderedMutationTemplate` and `BoundMutation` retain their existing public names
for compatibility, but their non-row command plan can carry DML or DDL. They do
not claim the underlying command changes rows. Execute returns the driver's
actual nonquery integer unchanged, including a provider's DDL sentinel result.
It never fabricates an affected-row count. Compilation emits the common
`CompiledCommand<TArgs>` entry from the main contract. DDL with a result set must
use an explicitly modeled result-bearing command, not discard it through this
seam. Transaction/auto-commit effects remain the selected profile's documented
execution behavior, with no implicit transaction added by the compiler.

Public Create/Alter/Drop factories and their transitions use the source Step
ledger, but do **not** copy the Java Step interface inheritance hierarchy. Use one
immutable `DdlBuilder<TVerb,TObject>` handle plus closed marker types. `TVerb` is
Create, Alter, Drop, Truncate, Comment, Grant or Revoke; `TObject` is Table, Schema,
Database, Domain, Type, Index, View, MaterializedView, Sequence, CommentTarget or
PrivilegeTarget. These
markers live in `Korda.Orm.Ddl`, contain no methods or state, and are not a public
extension mechanism. Only the supported pairs have factory/extension overloads.
The handle has internal `DdlCommandNode Node` and `ParameterValues Captured`
properties and an internal constructor; it exposes no Execute method, mutable
collections or implicit command conversion.

`DdlOperations.ToCommand<TVerb,TObject>(this DdlBuilder<TVerb,TObject> builder)`
is the sole public conversion to `DdlCommand`. Its shared factory validates the
closed pair, completeness and action-specific invariants, then returns the same
immutable node/captures without rendering. An incomplete conversion produces
the same structural error on the runtime and compile frontends. This boundary
keeps incomplete builders out of command execution without creating hundreds of
CLR Step types. ToCommand performs profile-independent validation; Render performs
the selected profile's additional grammar, literal/bind and capability checks.
All factories, transitions and ToCommand are registered pure
operations, so the compiler removes the complete builder graph.

The transition table below is normative. A transition creates a new handle;
the receiver remains unchanged. The ledger supplies the exact source-derived
typed overloads for each listed verb, not arbitrary option dictionaries. `Set`
means a singleton slot which must be absent; selecting a second contradictory
mode is an error. `Append` means an ordered immutable list whose original order
is retained. An explicit replacement operation, where present in the source,
has its own operation ID and does not silently acquire Set behavior.

| Closed builder pair | Initial state | Transitions and completion predicate |
| --- | --- | --- |
| Create/Table | Name, temporary/existence flags; empty elements and no SELECT | `Column(s)`, `Constraint(s)` and `Index(es)` append typed elements; `As(query)` sets the SELECT; `WithData/WithNoData` set one CTAS data mode; on-commit/comment/storage options set their typed slots. Names-only columns require a matching SELECT degree; typed columns without SELECT require known descriptors. A complete empty-table form is admitted only by its explicit profile row at Render. |
| Create/Index | Name or the source's explicit unnamed-index mode, uniqueness/existence flags; no target/keys | `On(table, keys)` sets the target and nonempty ordered keys atomically; `Include(columns)` appends include columns; `Where(condition)` sets the predicate; `ExcludeNullKeys` sets its distinct source-derived option. Completion requires target/keys. Scope-check keys, include and predicate against that target. |
| Create/View or Create/MaterializedView | Name and optional ordered output names; no body | `As(query)` sets one body. Completion requires it, and output-name degree must match its fixed scalar result shape. Plain SQL bodies use the separate declared-SQL contract; a string is not inferred to be typed grammar. |
| Create/Domain | Name; no base type | `As(type)` sets one SQL descriptor; `Default(value/field)` sets one default; `Constraint(s)` append typed constraints. Completion requires a base type and compatible default/check expressions; no Java Class reflection is retained. |
| Create/Type | Name; no representation | `AsEnum(labels)` or `As(attributes)` sets exactly one representation. Keep the source's explicit zero-label enum form as a distinct legal variant where the profile allows it. Attributes carry names and SQL descriptors; duplicate attributes/labels fail according to the selected native grammar. |
| Create/Sequence | Name; source defaults | Start/increment/min/max/cache/cycle/type/ownership options set the corresponding source-defined slots; explicit no-min/no-max/no-cache/no-cycle are tagged alternatives, not missing values. The named/default sequence is complete. Validate type/range/options without evaluating NextVal. |
| Create/Schema or Create/Database | Name/existence mode | The source's supported authorization/options set typed slots; the name alone is complete when allowed by that profile. Do not invent authorization SQL absent from the selected operation. |
| Alter/Table | Target name; no action | Each complete Add/Drop/Alter/Rename operation creates one typed action. A selected column/constraint awaiting its required type/default/new name is incomplete. Ordered multi-action forms are an explicit action-list variant; a second action on a single-action builder fails. Position, cascade/restrict, if-exists and validation modes attach only to the selected action. Completion requires a complete action or nonempty explicit action list. |
| Alter/Domain, Alter/Type, Alter/Index, Alter/View, Alter/MaterializedView, Alter/Sequence, Alter/Schema or Alter/Database | Target name; no action | The ledger's typed rename/default/constraint/value/sequence/owner/namespace action is selected once. Intermediate `Rename(old)` requires `To(new)`; `Alter(attribute)` requires its terminal type/default action. Completion requires exactly the selected action's required operands. Unsupported object/action pairs have no generated method. |
| Drop/Table, Drop/Schema, Drop/Database, Drop/Domain, Drop/Type, Drop/Index, Drop/View, Drop/MaterializedView or Drop/Sequence | Object identity and existence mode | Name-only commands are complete except dialect forms whose index identity requires a table; `On(table)` supplies that identity. Cascade/restrict and supported temporary flags are typed mutually exclusive options. |
| Truncate/Table | Nonempty ordered target list | The target list is complete; restart/continue identity and cascade/restrict select mutually exclusive tagged modes. A profile's DELETE-based lowering must preserve the explicitly requested identity/trigger/count semantics or reject that mode. |
| Comment/CommentTarget | Typed object identity; no comment value | `Is(comment)` supplies the required value, with an explicit remove-comment variant where source/profile allows NULL. Table/view/column/routine and other supported targets carry a typed target-kind subrecord; routine parameter descriptors belong to identity and precede Is. Completion requires the target and value/mode, not an arbitrary identifier string template. |
| Grant/PrivilegeTarget or Revoke/PrivilegeTarget | Nonempty ordered privilege list; no object or principal | `On(object)` sets the typed target. Grant `To(user/role)`/`ToPublic`, or Revoke `From(user/role)`/`FromPublic`, sets one principal. Grant option is a source-defined flag. Completion requires privilege, target and principal; unsupported privilege/object/profile combinations fail before execution. |

The source's `CreateTableStorageStep.storage` overloads are marked PlainSQL. They
stay X01 declared-SQL extensions with static template identity, rather than
allowing free storage text into the typed DDL catalogue. Every generated DDL
overload names one transition above and one payload variant; unsupported edition
placeholders remain source-unavailable rows. No builder executes DDL during
metadata acquisition or compilation. [DDL source families][j-ddl]

#### R01 static routine metadata

Keep the existing typed `Sql.In<T>`, `Out<T>` and `InOut<T>` factories for
`string` and `SqlName`, and the `RoutineParameter<T>.Name`, `Type` and `Mode`
properties. In `Korda.Orm` expose these immutable metadata forms:

```csharp
public sealed class RoutineParameterMetadata
{
    public RoutineParameterMetadata(SqlName? name, SqlTypeDescriptor type,
        RoutineParameterMode mode, bool isDefaulted, bool isUnnamed);
    public SqlName? Name { get; }
    public SqlTypeDescriptor Type { get; }
    public RoutineParameterMode Mode { get; }
    public bool IsDefaulted { get; }
    public bool IsUnnamed { get; }
}

public sealed class RoutineMetadata
{
    public RoutineMetadata(ImmutableArray<RoutineParameterMetadata> parameters,
        ImmutableArray<int> inputOrdinals, ImmutableArray<int> outputOrdinals,
        int? returnOrdinal);
    public ImmutableArray<RoutineParameterMetadata> Parameters { get; }
    public ImmutableArray<RoutineParameterMetadata> InParameters { get; }
    public ImmutableArray<RoutineParameterMetadata> OutParameters { get; }
    public RoutineParameterMetadata? ReturnParameter { get; }
}
```

`RoutineParameter<T>.Metadata` returns its `RoutineParameterMetadata`.
`IsDefaulted` and `IsUnnamed` on the typed handle forward those two facts.
The six named DSL factories set both to false. A generated declaration carries
both facts explicitly. A missing name requires `IsUnnamed`; a generated
placeholder name may coexist with `IsUnnamed=true`. A defaulted argument retains
its declared SQL type and nullability. The model stores no default SQL, CLR
value or executable supplier. Reject an invalid mode, missing type, invalid
ordinal, null metadata entry or uninitialized collection with KORM-TYPE-001.

Copy the parameter list in registration order. Input/output lists contain
strictly increasing, in-range zero-based ordinals. Every ordinal belongs to
at least one input/output list or is the unique return ordinal. A return ordinal
cannot occur in either list. An INOUT registration belongs to both lists.
Accessors reference the same immutable metadata instances as `Parameters`, even
when two declarations have equal names and descriptors. Preserve declared mode
separately from membership. Pinned `Internal.createParameter` constructs an IN
parameter even in older generated code which registers it with
`AbstractRoutine.addOutParameter` or `setReturnParameter`. The latter adds
the return parameter only to the all-parameters list.

The generated metadata fixture declares four ordinals with modes Input,
InputOutput, Input, Input. The first argument is defaulted; the third has no
name; the fourth is the return. Input ordinals [0,1], output ordinals [1,2] and
return ordinal 3 must reproduce those exact lists and identity, with no provider
or callback. Also verify a routine without a return and a named synthetic
placeholder whose unnamed flag is true. Existing v1 schema documents stay
readable; these pure constructors accept emitted closed metadata without any
new database introspection or schema-v1 fields.
[Pinned ParameterImpl](https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/ParameterImpl.java#L222-L234)
and [AbstractRoutine parameter registration](https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/AbstractRoutine.java#L2177-L2205).

#### R02–R03 statement terminals and transaction ownership

`Korda.Orm.SqlStatement` is the closed nonquery handle for session controls and
static blocks. `RollbackStatement` remains usable as a `SqlStatement` and
`ToSavepoint` creates a new handle. The two `Sql.Begin` overloads (params array and enumerable) return
`public sealed class SqlBlock : SqlStatement` with the get-only
`ImmutableArray<SqlStatement> Statements` property corresponding to
`Block.$statements()`. Copy the input once in source order; keep each original
child's immutable handle and capture ownership. Enumeration or array mutation
after the call cannot change the block. The execution/compiled plan retains its
frozen SQL and admission fact, not these construction handles.

Use existing terminal behavior with these
additional overloads in the same classes that own the DDL and nonquery seams:

```csharp
// SqlRenderer
public static RenderedMutationTemplate Render(SqlStatement statement,
    SqlProfile profile, RenderShape? shape = null);
public static BoundMutation RenderAndBind(SqlStatement statement,
    SqlProfile profile, ParameterValues? explicitValues = null);

// Korda.Orm.Execution.SqlStatementExecutionExtensions
public static int Execute(this SqlStatement statement, OrmSession session);
public static Task<int> ExecuteAsync(this SqlStatement statement, OrmSession session,
    CancellationToken cancellationToken = default);
```

Apply the same structural/shape and typed-capture paths as DDL. Compile a static
statement-terminal call with the existing `CompiledCommand<TArgs>` and argument
schedule. The execution boundary preserves the provider's actual nonquery
integer. A plain `Render` permits exporting the SQL independently of session
admission. An unsupported dialect variant fails at Render under its existing
capability rule.

Contracts adds the closed `StatementSessionRequirement : byte` with ordinary
commands `None=0`, `CallerTransaction=1`, `CallerSavepoints=2` and
`DriverOnly=3`. `RenderedMutationTemplate.SessionRequirement` exposes the
immutable value. Existing DDL, mutation and handwritten declared-SQL construction
use their existing admission rules and default to None. Rendering sets this
fact from the typed operation, containing block and selected profile. Bind
retains it on the template. The additional `SqlTemplates.FromCompiledCommand`
overload has exactly the existing parameters followed by
`StatementSessionRequirement sessionRequirement`. The original overload
supplies None. Generated plans pass the recorded enum directly, reject unknown
encoded values with KORM-BIND-002, and use the existing no-AST restoration
and argument-factory path. For a typed statement append the ASCII domain
`statement-session-v1` as UTF-8 preceded by its UInt32 little-endian byte length and the one-byte
requirement to its canonical structural description before hashing. Existing
non-statement v2 fingerprints retain their original byte encoding. A generated
ID and metadata follow the existing compiler trust model in compile-time-design
§5.3. This field does not authenticate manually constructed SQL or parse it.

| Typed operation | Managed session admission |
| --- | --- |
| START TRANSACTION, COMMIT, full ROLLBACK | DriverOnly. The owner begins or finishes its ADO.NET transaction explicitly. Rendering/export remains available. |
| SAVEPOINT, RELEASE SAVEPOINT, ROLLBACK TO SAVEPOINT | CallerSavepoints. Require the attached, active caller transaction validated by ProviderServices, and `ProviderServices.Capabilities.Savepoints`. Execute the native SQL using `DbCommand.Transaction` set to that exact transaction. Leave its commit/rollback/disposal to its owner. |
| PostgreSQL SET LOCAL application_name | CallerTransaction. Require the attached active transaction. The existing PostgreSQL literal-only SET grammar applies. |
| PostgreSQL SET application_name, and profile-supported SET SCHEMA / SET CATALOG | None. Preserve the explicit session setting change. PostgreSQL catalog selection delegates to SET search_path using the catalog's last name segment as in pinned SetCatalog; supported MySQL/MariaDB variants use USE. |
| Other SET/SET LOCAL | DriverOnly until a per-profile rule proves the fixed setting name cannot change transaction ownership or invalidate a required profile setting. This includes MySQL SET autocommit and sql_mode. |
| Static block | Use the most restrictive requirement of its ordered children and the block's selected lowering. An opaque body, unproved transaction effects or transaction-changing lowering is DriverOnly. Unsupported block grammar fails at Render. |

Typed statement execution preflight validates the requested profile and the
existing connection/transaction association. A DriverOnly plan, missing required
caller transaction, or missing savepoint capability yields KORM-EXEC-001 before
lease acquisition, invocation consumption or DbCommand creation. A completed
or wrong-connection transaction retains the same existing diagnostic. A
pre-cancelled async call keeps the existing cancellation precedence. Carry the
same fact on the execution entry of `AsCommand`. Conversion keeps its existing
session-less ownership transfer: a successfully converted bound invocation is
consumed and the resulting execution entry is Fresh. Admission checks later
apply to that entry.
Collection/pipeline preflight checks every entry before consuming any or starting
a batch-owned transaction. A batch-created transaction cannot satisfy a caller
transaction requirement. This also covers direct bound and generated terminals.
Session concurrency, driver errors after dispatch and disposal follow ORM-C04.
The provider's void Save/Release/Rollback(savepoint) methods remain available to
its owner. The SQL terminal uses the driver's nonquery result.

The SQL probe creates a temporary table with 1 in a fresh connection, starts a
transaction, inserts 2, saves `sp`, inserts 3, rolls back to `sp`, releases it
and commits. A second transaction inserting 4 is rolled back. All four native
profiles return [1,2]. In the ADO.NET fixture the caller owns Begin/Commit/full
Rollback. Bind and execute the three savepoint statements through a session
borrowing that transaction, verify `DbCommand.Transaction` identity and the
driver's returned count. Run the same flow using generated commands. With no
attached transaction, or after caller completion, each savepoint operation fails
before dispatch. A block containing a full COMMIT and a prebuilt batch containing
a DriverOnly statement must fail under the same preflight when their SQL grammar
is supported. A clock-independent PostgreSQL SET LOCAL application_name fixture
reads the changed value inside the transaction and restores the prior value on
rollback. The ORM never opens or closes a new owned transaction for these
statements.
[Pinned session syntax](https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/SetCatalog.java#L114-L135).

### 4.2 Exact degree-N and window additions

Extend the existing `Row<T1,...,TN>` and `RowExpression<T1,...,TN>` patterns
through degree 22. The typed projection is `Sql.Select(Field<T>)` returning
`Query<T>` at degree 1. At degrees 2..22, `Sql.Select<T1,...,TN>` takes one
`Field<Ti>` per position and returns `Query<Row<T1,...,TN>>`. The explicit DTO
projection remains `Sql.Project<T>(params IField[] fields)`. Row comparisons
continue to accept the matching `Row<T1,...,TN>` value as their right operand.

For INSERT, generate one `DmlOperations.Values` overload per degree 1..22.
Each returns `InsertBuilder` and takes `this InsertBuilder command` followed by
`Field<Ti> valuei` for each position i in order. The type parameters T1 through
TN are unconstrained. The first two declarations fix the spelling for all degrees.

```csharp
public static InsertBuilder Values<T1>(this InsertBuilder command, Field<T1> value1);
public static InsertBuilder Values<T1, T2>(this InsertBuilder command,
    Field<T1> value1, Field<T2> value2);
```

Each overload appends one row through the existing INSERT value-row operation.
Preserve C# argument evaluation order, then pass the field handles in parameter
order with their descriptors and existing captures. Reuse the same target-column
degree, SQL type and nullability checks as `Values(this InsertBuilder command,
params IField[] row)`. That overload continues to accept explicit field arrays
and runtime-selected degrees. CLR values and parameter handles enter through
`Sql.Value(value, type)` and `Sql.Value(parameter)`; their snapshots and slots
are reused. MERGE value clauses retain their own per-signature coverage entries
under section 5.2.

The explicit N-degree expression surface follows.

```csharp
public sealed class RowExpressionN
{
    public int Degree { get; }
    public ImmutableArray<SqlTypeDescriptor> Types { get; }
    internal RowValueNode Node { get; }
    internal ParameterValues Captured { get; }
    internal RowExpressionN(RowValueNode node, ParameterValues captured);
}

// Sql facade
public static RowExpressionN Row(params IField[] fields);

// ExtendedRowOperations; generate these six comparison names with this signature.
public static Condition Eq(this RowExpressionN left, RowExpressionN right);
// Ne, Lt, Le, Gt, Ge
public static Condition IsDistinctFrom(this RowExpressionN left, RowExpressionN right);
public static Condition IsNotDistinctFrom(this RowExpressionN left, RowExpressionN right);
public static Condition IsNull(this RowExpressionN row);
public static Condition IsNotNull(this RowExpressionN row);
public static Condition In(this RowExpressionN row, Query<DynamicRecord> query);
public static Condition NotIn(this RowExpressionN row, Query<DynamicRecord> query);

// Sql facade / window construction
public static WindowSpec Window(NamedWindow parent);
```

`Sql.Row(IField[])` snapshots the array and requires degree >= 1. It checks every
field handle and descriptor. Matching N-degree rows require equal degree and
component SQL/CLR/nullability/conversion compatibility. `In/NotIn` require a known
scalar-column result shape of that degree; they do not inspect DynamicRecord
values or reflect over DTOs. A fixed N-degree selection can use the existing
`SelectDynamic` with a statically known field list or a generated DTO projection.
Neither N-degree support nor a degree above 22 requires runtime type emission.
Overload tests must prove that existing generic Row calls still bind to their
original typed overloads, and explicitly erased `IField[]` calls select the N form.

Extend `WindowNode` with final optional field `string? BaseWindowName = null`.
`Sql.Window(parent)` creates an empty local specification referring to the named
parent; it copies capture identities without recapturing values. Resolve names in
the enclosing query, detect cycles with a three-state DFS, and normalize only
after the full window declaration set is present. Inheritance requires an empty
child PARTITION BY, an empty parent frame, and no child ORDER BY if the resolved
parent already supplies ORDER BY. A child may add its own frame and exclusion.
Direct `Over(named)` retains the original behavior, including a fully framed
named window. Unsupported WINDOW-clause profiles emit the resolved inline
specification using the same visitor. Check base-window ordering constraints from
the profile and emit definitions in a stable dependency order where permitted.

Keep `WindowBound.Preceding(long)`/`Following(long)` unchanged and add their
`Param<long>` and `Field<long>` overloads. Add `bool IsLiteralOffset` to the handle;
`Offset` returns the existing long only for literal or non-offset bounds and
throws `InvalidOperationException` for a nonliteral offset. Internal payload adds
`SqlNode? OffsetExpression` and the ordinary immutable captured sidecar. Exactly
one literal or expression representation is active. The frame factory merges
each bound's captures in source order. Offset expressions must have a nonnullable
integral SQL descriptor. A runtime Param's explicit value is checked when bound;
the direct scalar occurrence carries C03's NonNegativeInt64 constraint, with the
same shared pure validator on runtime and compiled paths. This is a use-site
constraint: the parameter inside an SQL arithmetic offset retains None, because
its sign does not determine the result's sign. Fixed ListParam shapes, including
zero arity with no occurrences, use C03's explicit ListParameters metadata and
C07's opaque frozen-token/original-Bind protocol. No SQL text scan supplies either
missing metadata field.
An SQL expression's validity remains a database expression rule. A literal-only
profile rejects an expression offset explicitly. This addition does not change
the earlier literal constructor's immediate nonnegative validation.

The accepted long-offset expression forms are fixed as follows; frame unit and
bound kind never become runtime inputs:

| Offset node | PostgreSQL 18 | SQLite baseline | MySQL 8.4 | MariaDB 11.8 |
| --- | --- | --- | --- | --- |
| Nonnegative integral literal | Native | Native | Native | Native |
| Typed runtime Param/parameter field | Native bind | Native bind | Native parameter in the selected text protocol and server-prepared mode | Required through the selected MySqlConnector unprepared text protocol; server-prepared parameter grammar is unsupported |
| Row-independent integral scalar expression, such as literal/parameter arithmetic | Native if it has no row variables, aggregate or window child | Native for a constant numeric expression; no row-dependent/volatile child | Unsupported frame-expression grammar beyond literal/parameter | Unsupported frame-expression grammar beyond a literal supplied by the native syntax or selected driver binding |
| Current-row column expression | Unsupported | Unsupported | Unsupported | Unsupported |

MySqlConnector's selected unprepared command path serializes a typed parameter
using its existing ParseAndBindParameters/AppendSqlString code. Korda still owns
one fixed command template and typed occurrences; it neither inlines the value
itself nor runs SQL rendering. ORM-EXECUTION already fixes CanPrepare=false and
TryRecycle=false. Preserve that policy for the MariaDB parameter-frame case and
include the transport requirement in capabilities and the frozen profile's
command_transport setting. A future prepared
execution mode must reject that case before dispatch. Do not confuse the driver's
normal wire serialization with a Korda runtime AST or SQL-layout pass.
[MySQL frames][mysql-frames] [SQLite frames][sqlite-frames]
[PostgreSQL expressions][pg-expressions] [Driver parameter serialization][mysql-bind]

Frame ordering validates **bound categories**, not absolute offset magnitudes:
UNBOUNDED PRECEDING, offset PRECEDING, CURRENT ROW, offset FOLLOWING, UNBOUNDED
FOLLOWING. Reject an unbounded-following start, unbounded-preceding end or an end
category earlier than its start. Bounds in the same category may describe an
empty frame; do not compare their offsets and reject them. In particular,
`ROWS BETWEEN 1 PRECEDING AND 2 PRECEDING` is valid on all four tested engines
and yields zero for COUNT over every row. Keep an explicitly written zero offset's
bound kind during grammar validation instead of normalizing it prematurely.

The targeted native SQL check used PostgreSQL 18.7, SQLite 3.53.4, MySQL 8.4.11
and MariaDB 11.8.10. On input 1,2,3, one preceding row gives counts 1,2,2;
the reversed same-category frame gives 0,0,0 on all four. Parameter offsets were
verified directly on PostgreSQL, SQLite and server-prepared MySQL; MariaDB's
server PREPARE rejects the marker. Literal arithmetic was accepted by PG/SQLite
and rejected by MySQL/MariaDB; column offsets failed on all four. This is SQL
capability evidence, not full compiler acceptance. The separate MySqlConnector
3.0.0 driver check also executed the fixed `@p0` command through its text protocol
on MySQL 8.4.11 and MariaDB 11.8.10. Reusing the same Int64 parameter object with
values 1 and 2 returned counts 1,2,2 and 1,2,3 respectively; CommandText stayed
identical. Explicit Prepare with Ignore Prepare=false succeeded on MySQL and
failed on MariaDB with error 1064 / SQLSTATE 42000. The driver consumer was
compiled by the pinned local C# compiler with warnings as errors and zero
warnings. This is a separate managed transport experiment, not additional Native
AOT query sites or whole-language compiler proof. Repeat the case through the
implemented generated parameter/layout path at product acceptance.

Acceptance includes typed degrees 1,8,9,22, explicit degree 23, a degree mismatch,
named-window inheritance and cycles, duplicate ORDER/PARTITION definitions, a
parent-frame rejection, and literal/parameter/expression offset branches. A
compiled parameter offset must reuse SQL text when the value changes and retain
the original parameter validation timing.

### 4.3 Complete locking modes and explicit execution boundary

Append `NoKeyUpdate` and `KeyShare` to LockStrength and `WaitFor` to LockWait,
preserving the existing enum values. Append `int? WaitSeconds = null` to
LockClauseNode. The existing Wait means the server's ordinary default waiting
behavior; it does not emit the SQL words WAIT or WAIT n. Add these Language
methods to ExtendedRelationalOperations:

```csharp
public static Query<T> ForNoKeyUpdate<T>(this Query<T> query, params TableLike[] of);
public static Query<T> ForKeyShare<T>(this Query<T> query, params TableLike[] of);
public static Query<T> WaitFor<T>(this Query<T> query, int seconds);
public static Query<T> ForUpdateOfFields<T>(this Query<T> query, params IField[] fields);
public static Query<T> ForShareOfFields<T>(this Query<T> query, params IField[] fields);
public static Query<T> ForNoKeyUpdateOfFields<T>(this Query<T> query, params IField[] fields);
public static Query<T> ForKeyShareOfFields<T>(this Query<T> query, params IField[] fields);
```

The two new strength methods follow ForUpdate/ForShare: copy the OF list, set one
strength and reset waiting to Wait/WaitSeconds=null. The four field conveniences
require local physical ColumnNodes (allowing a nullability/conversion wrapper),
extract their owning relations and deduplicate in first-occurrence order. They
do not emit column names where a profile requires table names. Derived expressions,
ambiguous lineage and an empty field list fail structural validation.

WaitFor requires an existing lock and a nonnegative Int32 structural seconds
value. Its selected mode requires WaitSeconds; all other modes require null.
NoWait, SkipLocked and WaitFor are mutually exclusive; an identical repeated
mode/value is idempotent, and a contradictory selection fails. The constant must
be known to precompile literal WAIT syntax. A runtime seconds value is a dynamic
SQL-shape input, distinct from an ordinary execution cancellation/timeout option.
No bind overload is invented for grammar whose pinned renderer emits a literal.

The three source-model operations on `ExtendedRelationalOperations` return a
new `Query<T>` and model the pinned `SelectQuery` setters. Their signatures are:

```csharp
public static Query<T> SetForLockModeNoWait<T>(this Query<T> query);
public static Query<T> SetForLockModeSkipLocked<T>(this Query<T> query);
public static Query<T> SetForLockModeWait<T>(this Query<T> query, int seconds);
```

With no lock, these operations create an Update lock with no OF targets. With
an existing lock they preserve its strength, ordered OF targets and query block.
They replace the wait mode and its seconds together. NoWait and SkipLocked
clear prior seconds. Wait validates nonnegative seconds under the same
construction and precompilation rules as WaitFor. Earlier query values retain
their complete prior lock. The deprecated upstream `setForUpdateNoWait`,
`setForUpdateSkipLocked` and `setForUpdateWait` delegate to the corresponding
setters and have the same source disposition as aliases.
[SelectQueryImpl source](https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/SelectQueryImpl.java)

The ordinary Fluent methods above keep their existing missing-lock and
contradictory-selection errors. In a two-session fixture, compare setting NoWait
on a query without a lock with an explicit Update/NoWait query. Replacing NoWait
with SkipLocked must skip a held row while the previous query value still reports
the lock error. Verify OF targets, strength and previous seconds independently.
The profile-specific execution rules below apply to both construction surfaces.

| Lock form | PostgreSQL 18 | SQLite | MySQL 8.4 | MariaDB 11.8 |
| --- | --- | --- | --- | --- |
| Update / Share, ordinary wait | Native | Unsupported | Native | Native FOR UPDATE / LOCK IN SHARE MODE |
| NoKeyUpdate / KeyShare | Native | Unsupported | Unsupported | Unsupported |
| OF physical table/alias targets | Native | Unsupported | Native; emit the actual local alias if present, otherwise the local table name | Unsupported |
| NoWait / SkipLocked | Native | Unsupported | Native for the accepted InnoDB locking profile | Native for the accepted InnoDB locking profile |
| WaitFor(seconds) | Unsupported by the single-command execution contract | Unsupported | Unsupported by the single-command execution contract | Native WAIT literal; WAIT 0 has immediate-wait behavior |

The pinned ForLock implementation emulates bounded waits on PostgreSQL with a
prepended SET LOCAL and on MySQL with save/set/restore statements. That structure
could be precompiled, but it is **not** supported by the selected single-command
execution contract. Do not emit hidden session mutations or report unsupported
C# construction. A caller's separately explicit session/transaction commands
remain separate command plans. [ForLock source][j-for-lock]

Validate each lock-bearing query block against the selected native grammar. On
PostgreSQL, reject DISTINCT/grouping/aggregate/window/set-result locks and a lock
target on a nullable outer-join side; explicitly locking the preserved physical
side of an outer join is admissible. OF references must resolve in that block and
are rendered by relation identity, never guessed text. Subquery locks remain on
their own SelectNode, and do not acquire access to sibling/outer targets. A
QUALIFY/DISTINCT ON emulation must not move a lock through a derived layer without
an accepted lock-preserving rule. Engine metadata for MySQL/MariaDB locking
fixtures is explicitly InnoDB; unsupported or unknown engine semantics cannot be
reported as verified locking. [PostgreSQL SELECT][pg-select]
[MySQL SELECT][mysql-select] [MariaDB SELECT][maria-select] [MariaDB WAIT][maria-wait]

Acceptance uses two sessions and an explicit transaction: lock Book 11 in session
one; a NoWait query in session two must fail immediately according to the driver;
SkipLocked returns ordered Books 12,13. MariaDB WaitFor(0) has the same immediate
conflict behavior. PG NoKeyUpdate/KeyShare and MySQL OF aliases have exact SQL and
native lock tests. SQLite and PG/MySQL WaitFor fail before command dispatch with
their distinct reasons. No test assumes that a plain SELECT starts a transaction.

## 5. Common acceptance fixture and profile rules

Use this logical fixture in the family cases below, with the existing profile
type/codec mapping. `Author(Id, Name, Age)` contains `(1, 'Ada', 40)`,
`(2, 'Bob', 20)`, `(3, 'Cy', NULL)`. `Book(Id, AuthorId, Title, Price)` contains
`(11, 1, 'A', 10)`, `(12, 1, 'B', 20)`, `(13, 2, 'C', 5)`. Prices use an exact
integer carrier for common-profile tests; decimal-specific cases use their actual
supported codec. All asserted row sequences have explicit deterministic ordering.

For every family, the static and runtime frontends must produce the same normalized
semantic graph, SQL, ordered parameter occurrences, conversion IDs, result shape
and capability diagnostic for the same metadata/profile. This is a frontend
equivalence test. Separately, reviewed upstream SQL fixtures or real database
results verify the shared renderer; comparing two frontends with the same bug is
not renderer acceptance.

Every public overload has a compile/signature test, including generic closing,
nullable carrier, named/optional arguments and params behavior where relevant.
Every **semantic operation**, rather than merely every family, has a fixture for
its legal argument domain, NULL behavior, nontrivial result and invalid context.
Aliases share runtime fixtures but still have method-binding tests. Each profile
row exercises either its native/emulated result or its exact unsupported reason.
Operation fixtures are reviewed data owned with the port; they are not extracted
from an unavailable upstream test suite.

All successful static cases also execute in a final Native AOT consumer using the
unchanged Dapper.AOT Runtime and the selected mature driver. Fault injection makes
runtime AST factories, renderer entry and fixed-layout analysis throw after build
initialization. The static consumer must still return the expected result. The
dynamic control case must reach the runtime path and remain Native AOT compatible.
No family is accepted on SQL-text generation alone.

### 5.1 Mandatory four-profile expansion examples

`N` means a required native implementation for the selected profile; `E` means a
required shared lowering; `U` means an explicit capability rejection with its
reason. These are planned obligations, not passed product tests. Version-sensitive
subvariants retain separate ledger rows.

| Capability | PostgreSQL 18 | SQLite baseline | MySQL 8.4 | MariaDB 11.8 | Required observable behavior |
| --- | --- | --- | --- | --- | --- |
| DISTINCT ON, stable keys/order | N | E: row number | E: row number | E: row number | First Book per Author ordered by Price descending then Id: `(12,1)`, `(13,2)`; visible shape contains no ranking column |
| QUALIFY, supported stable expression graph | E: section 7 | E: section 7 | E: section 7 | E: section 7 | `row_number(partition AuthorId order Price desc,Id)=1` returns Books 12 and 13; filter precedes DISTINCT and LIMIT |
| Aggregate FILTER for NULL-ignoring count/sum | N | N | E: CASE argument | E: CASE argument | Count books with Price >= runtime 10 is 2; sum is 30; false filter gives count 0 and sum NULL |
| LEFT SEMI / LEFT ANTI JOIN | E: EXISTS / NOT EXISTS | E | E | E | Semi returns Author 1 and 2 once per original left row; anti returns Author 3; right duplicates do not multiply output |
| Row comparisons and NULL predicates | N or source-defined expression | N/E per operator | N/E per operator | N/E per operator | `(1,NULL) IS NULL` is false and `IS NOT NULL` is false; row-IN/quantifier truth tables include NULL and empty input |
| Ordinary and recursive CTE | N | N | N | N | Recursive `1 UNION ALL n+1 WHERE n<3` yields 1,2,3; recursion is SQL work with a static graph |
| Inline/named windows and ordinary ROWS/RANGE frames | N | N | N | N with inline named-window expansion where required | Running integer price sum ordered by Id is 10,30,35; frame and named-definition effects survive precompilation |
| GROUPS frames and EXCLUDE variants | N | N | U: no accepted profile grammar/emulation | U: no accepted profile grammar/emulation | Peer-sensitive fixture distinguishes CURRENT ROW, GROUP and TIES; unsupported clauses fail before command dispatch |
| Native MERGE, ordinary supported actions | N, with action/version rows | U | U | U | Update matched Book price and insert unmatched Book in one command; do not replace it with an unproven upsert or multi-command race |
| Ordinary JSON extraction/construction | N/E per operation | N/E per operation | N/E per operation | N/E per operation | Distinguish missing key, JSON null and SQL NULL; positional nested row order and duplicates remain correct |
| JSON_TABLE typed row source | E: source JSON path table lowering | U: no native grammar or specified equivalent typed/path lowering in this profile | N | N | Input `[{"id":1},{"id":2}]` yields ordered IDs 1,2 and declared ordinality; each selected column has a fixed read codec |
| XMLTABLE | N for accepted XML codec/grammar | U | U | U | Two XML rows produce fixed typed columns; unsupported profiles fail without trying JSON substitution |
| SQL arrays and array lambdas | N/E per operation | U for native SQL-array semantics | U for native SQL-array semantics | U for native SQL-array semantics | Map `[1,2,NULL]` by +1 to `[2,3,NULL]`, filter preserves order; JSON arrays are not silently treated as SQL arrays |
| PostgreSQL range/domain/enum/composite extensions | N/E with declared type codec | U for that PostgreSQL SQL identity | U | U | Typed parameters/results retain logical identity; no conversion to text or JSON without a separately declared lowering |
| MULTISET/nested collection projection | Existing required nested lowering | Existing required nested lowering | Existing guarded lowering | Existing guarded lowering | Author 1 has Books 11,12 in order; Author 3 has an empty collection; duplicates and null leaves survive |
| DDL basic table/index/view/constraint operations | N/E per action | N/E per action | N/E per action | N/E per action | Create the declared object, inspect its metadata, execute a typed query, then drop it; unsupported ALTER actions remain separate rows |

`N/E per operation` is not permission to leave a family unclassified: all operation
rows must be completed before final acceptance. Four-profile coverage means four
explicit outcomes, not four fabricated implementations. Registered extra dialects
use the same node/method catalogue and add their own capability and codec evidence.

### 5.2 Fixed MERGE action and result coverage

MergeNode uses ordered clauses with `MergeMatchKind` values Matched,
NotMatchedByTarget and NotMatchedBySource, and `MergeActionKind` values Update,
Delete, Insert and DoNothing. Each clause contains its optional predicate and
exactly the selected action payload. Update requires assignments; Insert requires
a column/value mapping or explicit default-values mode; Delete/DoNothing have no
assignments. Preserve each clause's order. The shared validator rejects a later
clause of the same match kind after an unconditional one, missing USING/ON,
incomplete actions and degree/type/scope mismatches.

| Operation row | PostgreSQL 18 | SQLite / MySQL 8.4 / MariaDB 11.8 |
| --- | --- | --- |
| Matched: Update/Delete/DoNothing | Native; predicate and assignments may reference target and source | Unsupported MERGE grammar |
| NotMatchedByTarget: Insert/DoNothing | Native; expressions may reference source, not an absent target row | Unsupported MERGE grammar |
| NotMatchedBySource: Update/Delete/DoNothing | Native; expressions may reference target, not an absent source row | Unsupported MERGE grammar |
| Conditional ordered clauses and explicit BY TARGET | Native; first qualifying action per candidate row | Unsupported MERGE grammar |
| Default-values insert and identity override modes | Native with the declared target identity metadata and corresponding insert mode | Unsupported MERGE grammar |
| Returning fixed target/source projection | Native result-bearing command; reuse ReturningMutation<T>, its typed shape/read conversions and CompiledQuery result path | Unsupported; no hidden follow-up SELECT |
| Legacy source `deleteWhere` adapter | Normalize exactly as the pinned implementation: insert a conditional Delete immediately before its associated Update | Unsupported MERGE grammar |

The native action/result syntax is supported by PostgreSQL 18's MERGE grammar.
The jOOQ pin supplies ordered action construction and rendering, but its visible
MergeImpl has no returning method. Therefore this result-bearing addition is
explicitly based on the PostgreSQL specification and the existing Korda returning
contract, not a claimed port of unavailable jOOQ code. [MERGE source][j-merge]
[PostgreSQL MERGE][pg-merge] [PostgreSQL grammar][pg-merge-grammar]

Returning uses the existing typed projection patterns. A source field which can
be absent for a BySource action, or a target field which can be absent in a
returned image, must have an explicitly nullable projected descriptor. Existing
Nullable/NullableReference operations provide that carrier; fail validation if
the selected projection would require an implicit strict-reader conversion.
Source/target aliases keep their distinct relation IDs. A zero-row DoNothing
action does not manufacture a returned row. MERGE without a projection uses the
ordinary nonquery plan and driver's affected count. Old/new image aliases beyond
the exposed typed projection are separate operation rows, not inferred from a
string identifier or counted as part of the pinned jOOQ method inventory.

Use fresh target `(Id,Price)=(11,10),(12,20)` and source `(11,15),(13,5)`.
Matched Update plus NotMatchedByTarget Insert leaves `(11,15),(12,20),(13,5)`;
RETURNING contains `(11,15),(13,5)` as a set. Adding BySource Delete removes 12
and adds its deleted image to the returned set. A source duplicate for 11 must
retain the native cardinality failure. DoNothing for source 13 excludes it from
affected/results. The deleteWhere adapter gets a separate case: update 11 to 15
with delete predicate on the original target `Price>12` retains 11 at 15, matching
the pinned delete-before-update normalization. Do not describe that adapter as
Oracle's general update-then-delete semantics.

#### Deprecated keyed MERGE input

The M04 source inventory includes a second command, the deprecated
`MergeUpsert` returned by the column-list overloads of `mergeInto`. Its
PostgreSQL value-input and query-input branches produce different SQL and have
different concurrency and trigger behavior. Keep an internal
`KeyedMergeNode(Target, Columns, Keys, Source)` with a distinct visitor and
capability entry. Target and column fields use the existing typed physical
nodes. Source is one nonempty `ValuesSource` row or a `QuerySource`. Validate
unique column names, target ownership, source degree and exact ordered
descriptors. The handle has the nonquery result of a mutation. These legacy
signatures supply no RETURNING shape.
[MergeUpsert at the reviewed pin](https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/MergeUpsert.java#L632-L814)

* For PostgreSQL 18 VALUES with explicit keys, validate that every key belongs
  to the target list and emit the pin's single INSERT ON CONFLICT (keys) DO
  UPDATE statement. Its SET list includes the key columns and refers to the
  original input expressions in order. A trigger can change an EXCLUDED row,
  so substituting EXCLUDED expressions would alter observable results.
  If keys are omitted, the pinned INSERT writer chooses the declared primary
  key, regardless of its position in the target list. It may be a
  default-populated column outside that list. Missing primary-key metadata
  fails `KORM-QUERY-002` before publication.
  [Conflict-target selection](https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/InsertQueryImpl.java#L498-L535)
* For PostgreSQL 18 SELECT, use the pin's standard MERGE with a derived query
  source. Each explicit key compares the target column with its corresponding
  projected source position. When keys are omitted, require a declared primary
  key and compare its fields in key order with the first source fields in
  projection order. The input target columns may have different names from the
  key fields. Reject a source shorter than the key or an incompatible comparison
  descriptor before emission. The matched UPDATE uses non-key columns and the
  absent-target INSERT uses every declared column. Reject an empty update
  payload before emission. Validate the derived aliases and scope as for an
  ordinary MERGE. Preserve the native duplicate-source cardinality error.
  For input column `id`, omitted primary key `v` and source `201 AS input_id`,
  compare target `v` to source position one and assign `id` on a match. A
  target row `(id,v)=(41,201)` becomes `(201,201)`. An empty target with
  `v DEFAULT 901` receives `(201,901)`. Explicit `KEY(v)` requires `v` in
  the input target list. Explicit `KEY(id)` on the single `id` input leaves
  the matched update empty. [Pinned positional comparison and assignments](https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/MergeUpsert.java#L660-L714)
* The SQLite rule is unsupported. Under the fixed MySQL and MariaDB contracts,
  an explicit key must be honored. Their source VALUES branch discards those
  keys and their SELECT branch has no executable lowering. Both return
  `KORM-DIALECT-004` for this keyed intent. Applications can independently
  select the existing DML any-unique-key operation. Standard MERGE remains
  governed by the preceding action matrix.

Exercise the two PostgreSQL paths with a secondary key, reordered explicit key
columns, trigger-modified input and duplicate source rows. Compile each typed
column/value degree and the checked runtime-degree entry. All unsupported
profiles fail before a SQL template is published.

### 5.3 Fixed JSON_TABLE boundary

The reviewed JSONTable source exposes ordered typed columns, explicit column
paths and FOR ORDINALITY; it does not expose an unrestricted nested JSON_TABLE
grammar. Its PostgreSQL branch uses jsonb_path_query/jsonb_path_query_first and
declared casts; MySQL/MariaDB use standard JSON_TABLE syntax with required paths.
These exact source-derived variants are required, with profile-specific path,
coercion, NULL and cardinality fixtures. A runtime JSON value is data; the output
column list/type/alias is structure. Path values bind only where the chosen
source/profile branch allows them. [JSONTable source][j-json-table]

For the mandatory SQLite profile, JSON_TABLE is a fixed unsupported capability:
there is no native clause, and this specification does not claim a complete
equivalent JSONPath/typed-column coercion lowering. SQLite's json_each/json_tree
are separate table functions; treating their output as arbitrary JSON_TABLE
would change supported path grammar and conversion/error behavior. They remain
available through explicit typed TableFunctionNode metadata under Q03, and that
is not recorded as JSON_TABLE parity. This is a determined profile boundary,
not a task for an executor to invent an unspecified lowering. [SQLite JSON][sqlite-json]

## 6. Family implementation and acceptance matrix

Paths in the source column are under `jOOQ/src/main/java/org/jooq/` unless a module
is stated. For a QOM function with a same-named implementation, `impl/<Name>.java`
and its `accept`/type constructor are the source; section 8 gives all naming and
trait exceptions. Appendix A and B define the complete membership, not just the
examples in this matrix. All node/factory/renderer work below is mandatory planned
work subject to the explicit source/profile dispositions.

### 6.1 Atoms, conditions and scalar expressions

| ID / family | Upstream symbols and shared implementation | Static data and runtime-value policy | Required positive and negative result |
| --- | --- | --- | --- |
| A00 Model containers | `QOM.Tuple2`, `UnmodifiableMap/Collection/List`; immutable node lists | Preserve element order, duplicate children and exact count; not a SQL operator | Copying a caller list cannot mutate a compiled/runtime template; unknown-length structural enumeration is a dynamic shape |
| A01 Names, fields, types, aliases | `Name`, `Field`, `DataType`, `SQLDataType`, `TableFieldImpl`, `FieldAlias`, `Collated`; existing Column/Alias/Type descriptors | Names, qualification, facets, generated schema identities and aliases are structural; values are not guessed from identifier strings | Quote a column named `order`, distinguish two self-join relation IDs and preserve conversion through alias; unknown/duplicate alias and unavailable metadata fail |
| A02 Values, parameters, defaults | `Param`, `Val`, `Default`, `DSL.val/inline/defaultValue`; Parameter/Literal/Default nodes | Known inline literal versus runtime bound scalar is explicit; default is context-bearing SQL, not CLR default | Repeated Param produces one captured input and the correct multiple occurrences; `DEFAULT` in an illegal predicate and runtime inline data in strict static mode fail |
| A03 Cast and coercion | `Cast`, `Coerce`, `TryCast`, `CastNull`; existing Cast/Nullability nodes plus try-cast operation | Target SQL descriptor is structural; operand is a node/bind value; coerce changes declared typing without inventing SQL CAST | Cast a value to declared Int32 with the existing checked read conversion; nullable try-cast on invalid text follows source/profile semantics; unsupported exact conversion fails |
| A04 Boolean conditions | `Condition`, `And`, `Or`, `Xor`, `Not`, `ConditionAsField`, `FieldCondition`; typed predicates | Preserve SQL three-valued logic and parentheses; C# bool is a parameter unless explicitly structural | `true AND NULL` yields NULL as a projected condition; `false OR true` is true; Boolean-as-field profile lowering preserves nullable result |
| A05 Comparisons, quantified and existence predicates | `AbstractField`, `CompareCondition`, `BetweenCondition`, `InList`, `QuantifiedSelectImpl`, `Exists`, `Unique`; Compare/Between/In/Quantified nodes | Operators/quantifier fixed; operands runtime slots or SQL children; subquery graph static; IN cardinality follows section 3.4 | Age >= runtime 30 returns Author 1; BETWEEN evaluates a captured source value once; ANY/ALL include empty and NULL-containing sets; do not replace NOT IN by naïve NOT EXISTS |
| A06 Text/binary patterns and regex | Field pattern methods, `Like`, `BinaryLike`, quantified variants, `RegexpLike`, `StartsWith/Contains/EndsWith`; typed pattern predicates | SQL pattern values may bind; escape character and selected syntax are validated according to the overload/profile; C# Regex is not automatically translated | `'Ada' LIKE 'A%'` is true; literal `%` with an explicit escape matches literally; binary matching uses binary type and unsupported regex flags/syntax report the exact profile gap |
| A07 CASE and NULL/select functions | `CaseSimple`, `CaseSearched`, `Decode`, `Nvl/Nvl2`, `Nullif`, `Coalesce`, `Choose`, `FieldFunction`, Greatest/Least | Arm count/type fixed; arm data bound; preserve explicit result type/conversion and operator-specific NULL rules | CASE on Age yields known labels; all-NULL coalesce remains NULL; `FieldFunction` positional lookup uses its own overload and is not a named-column factory; incompatible branches fail |
| E01 Arithmetic, transcendental and numeric functions | Arithmetic Field methods and QOM Abs..WidthBucket; existing ArithmeticNode and catalogue FunctionNode | Function/result rule fixed; operands bound; SQL random remains volatile SQL | `power(2,3)=8`, `sin(0)=0`, integral division/modulo follow profile rules; test zero divisors, sign/domain edges and SQL NULL without substituting C# math semantics |
| E02 Bit functions | BitAnd/Or/Xor/Nand/Nor/XNor/Not/Count/Get/Set/Shl/Shr | Integral carrier, bit width and result rule explicit; count/offset values bind only where the profile admits them | `6 & 3 = 2`, `1 << 3 = 8`; signed high-bit and invalid offset fixtures prevent silent CLR-width substitution |
| E03 Character and string functions | QOM Ascii..Upper plus regular-expression replacement; FunctionNode and operation-specific renderer | Text, search, replacement and supported positions bind; SQL charset/collation/format grammar remains declared | `substring('abcd',2,2)='bc'`, replace produces expected text, concat NULL rule matches its operation; Unicode/embedded-NUL/collation cases record real profile behavior |
| E04 Binary functions | BinaryLength/Substring/Position/Concat/Trim/MD5 and related functions | Binary codec and result descriptor fixed; bytes/positions bind; no implicit text encoding | Binary substring of `00 41 FF` preserves bytes; length differs from text character count; a text carrier cannot bind a binary operation |
| E05 Date, time, interval, extract and formatting | Extract, DateAdd, TimestampDiff, CurrentDate/Time/Timestamp, ToChar/ToDate/ToTimestamp and DSL date conveniences; QOM.Convert has the source gap in section 8 | SQL type/time-zone/unit/style metadata fixed; temporal data binds; current-time functions remain server operations | Add one day to 2024-02-28 gives 2024-02-29; extract year is 2024; offset/interval precision tests use the actual profile codec; unsupported interval or style fails |
| E06 System/UUID functions | CurrentCatalog/Schema/User, Uuid, BinToUuid, UuidToBin | Function and binary byte-order option static; runtime UUID/bytes bind; generation is volatile | Round-trip a fixed UUID through its declared binary representation; current schema is executed on the connected database; no build-time environment value is embedded |
| E15 User-defined scalar/aggregate calls | `DSL.function/aggregate/aggregateDistinct`, Function, DefaultAggregateFunction; NamedFunctionNode | Immutable qualified name/signature/result/volatility/profile metadata; ordered typed values bind | A declared scalar function with one integer argument returns its typed result; an undeclared CLR helper or unknown SQL result/codec cannot masquerade as a UDF |

### 6.2 Aggregates, windows, arrays, documents and nested shapes

| ID / family | Upstream symbols and shared implementation | Required static/semantic rules | Required positive and negative result |
| --- | --- | --- | --- |
| E00 Aggregate traits/modifiers | `AbstractAggregateFunction`, `AggregateFunction`, `OrderedAggregateFunction`, FILTER and WITHIN GROUP Steps; AggregateCallNode | Per-operation allowed modifier mask; argument order; NULL retention; DISTINCT and result conversion; FILTER lowering is operation-specific | Count FILTER true/false returns 3/0 for Books; sum false is NULL; JSON/array collection NULL retention is not accidentally changed by a generic CASE rewrite |
| E07 Ordinary/approximate aggregates | Count/CountLarge, AnyValue, Avg, Sum, Min/Max, Product and DISTINCT variants | Exact/approximate result contract and empty-set behavior; retain existing strict numeric conversion IDs | Count books is 3; integer sum is 35; empty sum is NULL; approximate count uses a recorded tolerance/contract and is never claimed exact |
| E08 Statistical/ordered-set aggregates | Corr/Covar/Regr/Stddev/Var, Median, Percentile*, ModeOrdered, MinBy/MaxBy | Percentile/order arguments have separate roles; population/sample distinction and nullable result fixed | On numbers 1,2,3 population variance is 2/3 and sample variance is 1 within declared tolerance; median is 2; percentile outside its domain fails appropriately |
| E09 Array/list/Boolean/bit aggregates | ArrayAgg, ListAgg/BinaryListAgg, GroupConcat/StringAgg aliases, BoolAnd/Or and bit aggregates | Ordered modifiers, DISTINCT, separator, NULL retention and overflow/truncation handling; no hidden session mutation | Ordered titles aggregate as `A,B,C`; duplicate titles are retained unless DISTINCT; NULL separator/empty input use the operation's rules; collection truncation cannot silently pass |
| E10 Window functions and hypothetical-set rank | `AbstractWindowFunction`, RowNumber/Rank/DenseRank/PercentRank/CumeDist/Ntile, Lead/Lag/First/Last/Nth, RatioToReport and RankAgg variants | Bind the correct scalar-window versus hypothetical-set overload; allowed frame/null treatment/first-last/offset/default are explicit | Per-author row numbers choose Book 12 before 11 using Price desc,Id; lag with a typed default is correct on the first row; invalid modifier combinations fail |
| E11 SQL arrays | Array/ArrayQuery, ArrayGet/Concat/Append/Prepend/Remove/Replace/Reverse/ToString/Cardinality/Contains/Overlap and map/filter/match | Element descriptor, NULL element and index base are SQL semantics; runtime typed array is one slot where supported; constructor length is structural | `[1,2,NULL]` retains three elements; SQL index and missing element behavior follow source; empty constructor requires an element type; unsupported array identity does not silently become JSON |
| E12 SQL lambdas | `DSL.lambda`, `Lambda1`, ArrayMap/Filter/AllMatch/AnyMatch/NoneMatch; SQLLambdaNode | Symbolic SQL-variable environment and typed body; closures become data slots; no invocation of application delegates | Map `[1,2]` with `x + runtimeDelta`, delta 2, gives `[3,4]`; a lambda containing an unregistered business method or escaping SQL variable is diagnosed |
| E13 JSON/JSONB scalar/aggregate functions and predicates | JSONArray/Object/Query/Value, JSONGet*, JSONSet/Insert/Replace/Remove/Keys/KeyExists, JSONExists, IS JSON and JSON Steps | Preserve JSON versus JSONB identity, ordered members, SQL NULL versus JSON null, path role, RETURNING/wrapper/on-empty/on-error/null policy | Extract `id` from `{"id":1,"n":null}`; distinguish missing from JSON null; update one path and preserve the others; policy unsupported by a profile fails rather than being dropped |
| E14 XML functions and predicates | XMLElement/Attributes/Forest/Comment/Concat/Pi/Parse/Query/Exists/Serialize/XMLAgg and XML Steps | Names/path/namespace/passing modes are explicit structure; XML content binds through a known codec; SQL NULL/document rules preserved | Construct `<x>1</x>`, parse/query/serialize it with declared document/content mode; invalid XML remains a database/typed-value error, and unsupported profile syntax is rejected |
| N01 Rows, table-as-field and MULTISET | Row1..22/RowN, RowAsField/TableAsField, Multiset/MultisetAgg, row predicates; existing row/nested descriptors | Extend arities mechanically; preserve tuple degree, logical member order, duplicate collection rows, correlated scope, optional-row discriminator and conversion lineage | Author 1 nests Books 11,12; Author 3 has an empty collection; a mixed NULL row is neither all-null nor all-nonnull; degree/type mismatch fails before render |
| N02 JSON_TABLE | JSONTable and JSONTable* Steps; JsonTableNode | Static column list/name/type/path/ordinality; JSON input binds; only implemented nested/error/default grammar is accepted | Two JSON objects yield typed IDs 1,2 and correct ordinality; dynamic column lists or unsupported path/result coercion fail |
| N03 XMLTABLE | XMLTable and XMLTable* Steps; XmlTableNode | Static row/column path and passing mode, typed columns and ordinality; XML input binds | Two XML row elements yield declared typed IDs and ordinality; missing required typed content follows declared NULL/error policy |
| N04 SQL type families, composites and generated schema | SQLDataType, DataType, UDT/UDTField/UDTConstructor, Sequence, EnumType; existing descriptors plus UDT/sequence nodes | Numeric/string/binary/Boolean/date-time/interval/JSON/XML/array/enum/domain/composite identity, facets and carrier are metadata; conversions are closed typed operations | Composite constructor/member access preserves member types; enum/domain binding keeps SQL identity; next sequence value occurs on execution; missing closed codec fails before dispatch |
| N05 PostgreSQL extension types | `jOOQ-postgres-extensions` ranges, network types, Hstore, Ltree, Citext and bindings | Fixed provider type identity, bounds/empty/infinity/null semantics and immutable conversion metadata; no Java binding at runtime | Empty range differs from NULL; inclusive/exclusive bounds round-trip; CIDR/INET and case-insensitive text retain their declared type; unsupported profile/codec is explicit |

#### E13 SQLite SQL/JSON temporal results and session context

For SQLite 3.45, an emulation of `JSON_VALUE` or `JSON_QUERY` returning DATE,
TIME, local TIMESTAMP or a UTC instant must preserve the selected item's temporal
value, precision, wrapper and outcome policies. PostgreSQL 18 supplies the
reference for these emulations. The baseline SQLite profile supplies the engine
version, JSON capability and existing physical codecs. It supplies no PostgreSQL
date field order, session time zone or timestamp for a transaction already
started by the caller. ORM-C04 preserves that caller's transaction.

| Selected input | Observable reference | SQLite capability decision |
| --- | --- | --- |
| A value proved independent of those three inputs | An unambiguous calendar date or local time keeps its fields. An explicit numeric UTC offset determines an instant. | Implement and test the applicable conversion, including declared precision, exact codec bounds, SQL NULL, missing, JSON null and errors. A missing conversion stays unimplemented. |
| Text requiring a session date field order or zone | `01/02/03` as a date has three different results under MDY, DMY and YMD. The unzoned `2024-01-01T00:00:00` denotes different instants in UTC and Honolulu. Its local timestamp interpretation is identical in both. | When the selected operand and result require the absent setting, report the specific unsupported capability before execution. Use the logical result type to determine which setting it needs. |
| Transaction-relative input | For each of the four result types, PostgreSQL resolves `now` relative to transaction start. Two statements in the same transaction see the same value. SQLite's `now` comes from the clock for each statement. | When a selected input requires the absent transaction origin, report the specific unsupported capability before execution. Reading the current application or statement clock, or starting another transaction, changes the result. |

An opaque JSON parameter or column can contain both absolute and
context-dependent inputs. Its lack of a known value does not establish that the
selected input requires a missing setting. Keep the general availability row
unimplemented while any required case lacks a verified lowering or a precise
unsupported decision. A proven literal, constructor or constrained source can
have its own availability. A Bind-phase validator must preserve path selection,
null handling, evaluation order and lazy defaults. Ordinary invalid conversion
still follows the SQL/JSON error policy. A supported conversion outside an exact
physical carrier keeps the checked conversion failure. Neither policy can mask
an unsupported profile operation.

Verify both receivers on the two sides of each distinction, including a caller
transaction opened before the first ORM operation and SQL/JSON defaults with
observable evaluation. These rules determine the capability evidence needed
for the generic RETURNING declarations. The normal coverage gate still requires
every applicable profile entry and negative fixture.
[PostgreSQL date/time inputs](https://www.postgresql.org/docs/18/datatype-datetime.html#DATATYPE-DATETIME-INPUT) ·
[PostgreSQL current date/time](https://www.postgresql.org/docs/18/functions-datetime.html#FUNCTIONS-DATETIME-CURRENT) ·
[SQLite time values](https://sqlite.org/lang_datefunc.html#time_values) ·
[SQLite transaction state](https://sqlite.org/c3ref/txn_state.html)

#### E13 MySQL and MariaDB SQL/JSON temporal results and session context

For MySQL 8.4 and MariaDB 11.8, compare an emulated `JSON_VALUE` or
`JSON_QUERY` temporal conversion with PostgreSQL 18. Preserve the receiver,
path cardinality, wrapping, target precision and lazy outcome policies.
Both profiles pin the target session to `time_zone=+00:00` for the UTC codec.
This setting alone specifies neither PostgreSQL date field order nor a source
session zone for an input that omits its offset. The ordinary profile has no
PostgreSQL transaction start timestamp for a transaction already open at ORM
entry.

| Selected input | Capability decision |
| --- | --- |
| An unambiguous absolute value | Admit a proven input domain when its SQL value, typed wire and failing boundaries agree. A UTC instant with an explicit numerical offset can be independent of all three inputs. Normalize the instant before checking precision and the physical range. |
| A value containing a date whose field order is ambiguous | DATE and local TIMESTAMP can require date field order. A UTC instant can still require field order when the string supplies an offset. TIME can have an independent clock result when all admissible date interpretations yield the same valid clock. Verify validity as well as the returned clock for MDY, DMY and YMD. |
| A local timestamp or named zone interpreted as an instant | A zone-free instant needs the reference session zone. A named zone needs the applicable historical offset and daylight-saving rules for the input instant. The portable profiles guarantee neither a PostgreSQL zone configuration nor loaded server time-zone tables. A local DATE, TIME or TIMESTAMP that ignores a zone suffix retains the reference conversion's individual input rules. |
| A word such as `now` that PostgreSQL interprets from transaction start | Preserve the caller's transaction and its reference instant, including when two statements execute at different wall-clock times. A statement timestamp, the local machine clock and the time the ORM first observes the transaction cannot establish that instant. Words invalid for a particular target remain ordinary conversion errors. |

For a known site that demonstrably requires missing context, use the existing
unsupported-profile diagnostic and identify the missing date order, zone or
transaction clock. An unknown parameter, stored JSON column or captured path
alone proves no such dependency. Keep the generic availability open until the
applicable values, paths and profiles have verified lowering or a precise
unsupported decision. Keep finite proofs under their scoped availability.

Both drivers retain the portable UTC instant interval from
`1970-01-01T00:00:01Z` through `2038-01-19T03:14:07.499999Z` and the
existing local DATE, TIME and DATETIME limits. Compare the input and the
rounded result at both ends. Ordinary SQL conversion errors use the declared
`ON ERROR` policy, including the bounds of an existing scoped SQL conversion.
A successfully converted reference value such as infinity is distinct from
malformed input. Preserve the checked failure at the applicable physical
binding or result-reading boundary. Unavailable context cannot be hidden by
returning a default or SQL NULL. Preserve SQL NULL, a matched JSON null, no
match and a conversion error as separate outcomes.

Exercise both receivers on the supported and rejected sides, including
session-independent TIME, two reference time zones, each date order and
separate statements in a caller-started transaction. Check the values,
database result type and actual invocation of the selected default on each
engine. [PostgreSQL temporal input](https://www.postgresql.org/docs/18/datatype-datetime.html#DATATYPE-DATETIME-INPUT) ·
[PostgreSQL transaction time](https://www.postgresql.org/docs/18/functions-datetime.html#FUNCTIONS-DATETIME-CURRENT) ·
[MySQL temporal functions](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html) ·
[MariaDB NOW](https://mariadb.com/docs/server/reference/sql-functions/date-time-functions/now)

#### E13 SQL/JSON elapsed interval results and input style

For `JSON_VALUE` and `JSON_QUERY` returning `DayToSecond`, PostgreSQL 18 parses the selected value as `interval day to second(p)`. Its `IntervalStyle` affects the interpretation of signs. For example, `-1 day 02:03:04` has an elapsed value of −79,016 seconds under `postgres`, `postgres_verbose` and `iso_8601`. Under `sql_standard` the same text yields −93,784 seconds. An explicit sign on the clock in `-1 day +02:03:04` fixes the elapsed value at −79,016 seconds in all four styles. PostgreSQL uses the caller's setting. The reviewed SQLite, MySQL and MariaDB profiles carry no reference interval input style. [PostgreSQL 18 interval input](https://www.postgresql.org/docs/18/datatype-datetime.html#DATATYPE-INTERVAL-INPUT)

An emulation may admit a selection whose value and fractional precision are independent of the reference style. For a proven selected value that requires the absent setting, report the existing unsupported-profile diagnostic before execution and identify `interval-style` as the missing input. A stored column, captured document or captured path alone establishes no such dependency. Keep the general availability under implementation while an applicable selection lacks a verified decision. Preserve conditional evaluation and the selected default for an empty match or an ordinary conversion error. A successfully parsed interval with calendar months, infinity or a value outside the elapsed CLR carrier keeps its checked transport failure. Exercise nullable and required results, both SQL/JSON receivers and the indicated wrappers in the ordinary and compiled paths.

#### E13 MariaDB 11.8 SQL/JSON aggregate integrity

MariaDB 11.8.10 can truncate an input string in `JSON_ARRAYAGG` and still return
valid JSON with the correct number of elements. Two strings of 18 ASCII characters
require 41 payload bytes between the brackets. A session limit of 41 preserved
both strings. A limit of 40 returned a 17-character final string. A limit of 32
returned nine characters and warning 1260. The server source closes the cut string.
`JSON_VALID`, element count and ordinary JSON decoding all succeed on that result.
A direct JSON_OBJECTAGG result with two 4,000-character values returned all 8,018
bytes at a limit of 4. The same result selected from a materialized CTE returned
four bytes and failed JSON_VALID. The accumulator appends complete entries, but
its declared result width can truncate a subsequent physical row.
[MariaDB 11.8.10 aggregate implementations](https://github.com/MariaDB/server/blob/mariadb-11.8.10/sql/item_jsonfunc.cc#L4512-L4690)

For ordinary E13 arrays the renderer may use the single-command guard below
only when it can prove these conditions.

1. Both the guard and the aggregate observe exactly the same effective input.
   For each input value `v`, construct the same SQL/JSON scalar, Boolean or nested
   JSON representation for both expressions. Let `s(v)` be
   `OCTET_LENGTH(JSON_ARRAY(v)) - 2` in the same connection encoding. For
   `n > 0` effective input rows the required payload is `SUM(s(v)) + n - 1`.
   Compare this value to `@@session.group_concat_max_len` in the same statement.
   Equality is admissible. Quoted strings, escapes, multibyte text, embedded
   documents and SQL NULL encoded as JSON null participate in this calculation.
2. A zero-row ordinary aggregate yields SQL NULL. A zero-row query constructor
   yields an empty JSON array. Explicit omission of SQL NULL, filtering and
   DISTINCT require the same effective rows in both calculations. DISTINCT uses
   the database input equality, including SQL type, collation, NULL treatment and
   choice of representative. Under utf8mb4_general_ci, A and a form one DISTINCT
   input and the pinned aggregate returned ["A"]. Binary encoding yields two.
   Preserve the exact representative and its position under the full declared
   ordering, direction and NULL placement, or reject the variant. Distinct byte
   lengths or distinct serialized JSON values cannot establish this proof.
3. Repeated evaluation is permitted only for expressions proved repeatable by
   the shared effect analysis. A volatile or exception-sensitive value needs
   one materialized evaluation per source row, then both consumers reference
   that stored cell. Ordered query constructors retain source ordering and limits.
   A query proved to yield at most one row can use a scalar SELECT of JSON_ARRAY(v)
   with an outer empty-result fallback. Without an omission clause, prove zero
   rows yields [] and one SQL NULL row yields [null]. With ABSENT ON NULL it yields
   [] for both. These cases require a row-presence distinction.
4. If the payload exceeds the session limit, fail the statement before returning
   user data. One verified MariaDB implementation places a scalar two-row
   subquery in the overflow arm of CASE. MariaDB raises error 1242, SQLSTATE
   21000. Preserve this as the ordinary database error. An unrelated 21000
   must keep its original meaning. The generated command never changes session
   settings and never returns a reserved object within a user's JSON value.

A variant without an exact size, effective-input and evaluation proof fails
before rendering with `KORM-DIALECT-001` and a specific capability reason.
MariaDB JSON_OBJECTAGG requires its own exact result-width proof throughout
direct selection, derived table and CTE materialization, projection, and use by
an outer aggregate. A direct success gives no admission for the other placements.
Preserve duplicate key entries, skip SQL NULL keys, retain SQL NULL values as JSON
null, and preserve first-key JSON_VALUE lookup for duplicate names. Test output
larger than the session limit in every placement, including trailing cell content.
Until the whole path proves integrity, reject the unproved shape before rendering.
The positional ORM-NESTED
budget and its private decoder contract continue to apply to nested collection
results.

### 6.3 Query and modification grammar

| ID / family | Upstream symbols and shared implementation | Required static/semantic rules | Required positive and negative result |
| --- | --- | --- | --- |
| Q01 SELECT, DISTINCT and QUALIFY | Select/SelectQuery/Select*Step, SelectQueryImpl; SelectNode plus section 7 lowerings | Ordered projection and aliases, DISTINCT/DISTINCT ON, WHERE/HAVING/QUALIFY phase order, INTO and options; static shape with runtime values | Basic Age filter returns Author 1; distinct author IDs are 1,2; required DISTINCT ON/QUALIFY cases in section 5 pass without leaking hidden columns |
| Q02 Joins and relationship composition | Table/SelectJoinStep, JoinTable and concrete join classes, onKey/USING/natural/path operations | Join kind and relation graph fixed; conditions bind data; generated keys resolve unambiguously; lateral scope and outer nullability explicit | Inner/left join produces expected Author/Book pairs including Author 3's NULL right row; semi/anti preserve left multiplicity; ambiguous key/path and illegal right reference fail |
| Q03 Relation sources and decorations | DerivedTable, Values, Dual, Lateral, RowsFrom, GenerateSeries, Unnest, WithOrdinalityTable, SampleTable, HintedTable and Table Steps | Source degree/name/alias and decoration fixed; series/sample values bind where syntax allows; static shape may be correlated only with permission | VALUES rows 1,2 and series 1..3 yield fixed typed rows; ordinality follows documented source order; a non-lateral derived table cannot capture a sibling |
| Q04 Scalar/row/quantified subqueries | ScalarSubquery, Select/Row comparison methods, RowSubqueryCondition | Static nested graph and lexical scope; result degree/cardinality/type; runtime captures use outer source-order input schedule | Scalar max Book price is 20; correlated count per Author is 2,1,0; multi-column scalar and illegal outer scope are diagnosed |
| Q05 WITH, recursive and materialized CTE | WithImpl, CommonTableExpressionImpl, DerivedColumnList*, With*Step and SelectQueryImpl | Allocate CTE names/IDs before bodies; fixed columns/types; declared recursion; materialization option per profile | Recursive 1..3 succeeds; repeated references share a definition; forward/recursive legality and column mismatch cases have exact diagnostics |
| Q06 Grouping sets and grouping metadata | EmptyGroupingSet/Rollup/Cube/GroupingSets/Grouping; SelectGroupByStep | Ordered key sets, aggregate scope and GROUPING mask/result are preserved; no compile-only grouping policy | Group Books by Author yields 2 and 1; grand total is 3; profiles lacking accepted grouping-set grammar/emulation reject the exact construct |
| Q07 Window specification grammar | WindowDefinitionImpl, WindowSpecificationImpl, Window*Step | Named/inherited window resolution; partition/order; ROWS/RANGE/GROUPS; bound kinds/offset; EXCLUDE; profile constraints | Running total is 10,30,35; peers distinguish RANGE from ROWS; named windows and inline equivalents match; wrong range key count or invalid bound order fails |
| Q08 Set operations and query tails | Select.union/intersect/except variants and SelectQueryImpl set rendering | Preserve binary tree, ALL/distinct multiplicity, compatible degree/types/conversions, local versus root order/limit/CTEs | `VALUES(1),(1) INTERSECT ALL VALUES(1)` has one 1; EXCEPT ALL leaves one 1; unsupported ALL emulation is not replaced with DISTINCT |
| Q09 Ordering, seek and pagination | SortFieldImpl, SelectSeekStep1..22/N, Limit, SelectQueryImpl.getSeekCondition and limit rendering | Fixed direction/NULL order/seek kind; typed keys/limit/offset are data where syntax allows; preserve ties and total ordering | Order Age desc NULLS LAST then Id; seek after a known tuple returns the correct suffix; OFFSET/LIMIT and WITH TIES have separate cases; no offset approximation for seek |
| Q10 Locks and SELECT effects | ForLock, SelectFor*Step, SelectQueryImpl | Lock strength/OF targets/wait policy and legal query shape fixed; lock-bearing plans preserve session transaction ownership | PG/MySQL supported locking shapes compile with existing transaction semantics; SQLite rejects before execution; unsupported OF/lock+rewrite combinations remain explicit |
| M01 INSERT and conflict actions | InsertImpl/InsertQueryImpl, Insert*Step and Excluded | Fixed target/columns/value-row count or static SELECT source; values bind; defaults/conflict target/update conditions/RETURNING each preserve scope | Insert two rows and return known supported results; conflict update changes only matching key; unknown row count or unsupported returning emulation cannot claim one static command |
| M02 UPDATE | UpdateImpl/UpdateQueryImpl and Update*Step | Ordered typed assignments/row assignments, FROM/join, predicate, tail/RETURNING capabilities; values bind | Update Book 11 price to runtime 15 affects one row; projection/returning codec remains fixed; no implicit all-rows mutation or unsupported multi-command returning |
| M03 DELETE | DeleteImpl/DeleteQueryImpl and Delete*Step | Target/USING/join/predicate/tail/RETURNING graph fixed; preserve existing explicit all-rows policy | Delete only Book 13 and report correct count/result; unsupported profile returning fails before mutation |
| M04 MERGE | MergeImpl, Merge*Step, QOM matched/not-matched/by-source clauses | Ordered clauses and predicates, source/target scopes, insert/update/delete assignments; condition ordering/profile restrictions from source | One matched update and one unmatched insert produce exact final rows; source duplicates, unreachable later clause and unsupported action/version are covered |
| M05 Returning/data-change table expressions | Returning Step families, DataChangeDeltaTable, OLD/NEW/FINAL TABLE | Result shape and delta timing fixed; return/execute command kind distinct; native or proven one-command lowering only | Returned Book row matches the database mutation; old/new images have correct timing; a profile needing an extra statement is not silently admitted |
| M06 Statement collections/batches | Queries/QueriesImpl and the existing execution boundary | Static ordered statement plans may each precompile; batching and result ordering belong to execution; no hidden concatenation | Two precompiled statements retain separate bind layouts/results; transaction failure/order tests use the selected execution contract rather than Java batch APIs |

Window offset overloads which can legally bind an SQL expression extend the
current literal-only WindowBound payload with a typed offset child. The frame unit
and bound kind stay structural. A profile which requires a literal records that
specific constraint; it does not force every window operation onto the runtime
path. Validate negative offset data at the prescribed runtime guard point.

### 6.4 DDL, control statements and service boundaries

| ID / family | Upstream source and shared extension | Required static/semantic rules | Required positive and negative result |
| --- | --- | --- | --- |
| D01 Tables, columns, constraints and truncate | CreateTableImpl, AlterTableImpl, DropTableImpl, TruncateImpl and all corresponding public Steps | Typed ordered column/actions, defaults/identity/generated expressions, table kind, ON COMMIT, CTAS/WITH DATA, cascade/identity behavior; dialect differences from actual branches | Create a temporary acceptance table with ID and nullable value, inspect exact columns, insert/query, alter supported action and drop; SQLite-unsupported ALTER variants produce specific reasons |
| D02 Schemas/databases | Create/Alter/DropDatabaseImpl and SchemaImpl command counterparts | Qualified object name, existence mode, rename/cascade options fixed; never infer current database from build host | Render each supported action; integration uses a disposable allowed schema/database where available; SQLite unsupported schema-management syntax fails |
| D03 Domains/types | Create/Alter/DropDomainImpl, Create/Alter/DropTypeImpl and Steps | Base type/facets/default/constraints/enum labels/composite members and rename/add action fixed | Create a supported PostgreSQL domain/enum/composite and bind its typed value; unsupported profile/action is rejected; duplicate/invalid label/member metadata fails |
| D04 Indexes | CreateIndexImpl, AlterIndexImpl, DropIndexImpl, IndexImpl and Steps | Keys, expression indexes, direction, include/predicate, uniqueness and name/existence mode are typed structure | Create an index on Book.AuthorId and inspect it; partial/include/expression variants have separate capability cases and cannot silently lose clauses |
| D05 Views/materialized views | CreateViewImpl, AlterViewImpl, DropViewImpl and Steps | Fixed SELECT graph/column names, replace/materialized/data mode and namespace; CTAS/view SQL shares the query renderer | Create and query a view filtering Price >= a static value; verify its columns; unsupported materialized/replace action fails rather than becoming ordinary view |
| D06 Sequences | CreateSequenceImpl, AlterSequenceImpl, DropSequenceImpl and Steps | Type/start/increment/min/max/cycle/cache/restart metadata fixed or a legal SQL child; no client-side sequence emulation | Create a supported sequence starting at 5, obtain 5 then 6, alter/drop; unsupported profile rejects creation before command dispatch |
| D07 Constraint expressions | PrimaryKeyConstraintImpl, UniqueConstraintImpl, ForeignKeyConstraintImpl, CheckConstraintImpl, ConstraintImpl | Ordered constrained/reference columns, check node, enforcement/deferral/referential actions; bound data cannot replace an identifier | FK prevents a missing Author reference and CHECK rejects invalid input where supported; illegal column degree and unsupported enforcement options are explicit |
| D08 Comments | Comment, CommentOnImpl and Table/Column/View variants | Object target/type fixed; comment text is a literal when the grammar cannot bind; escaping shared with literal rendering | Comment containing a quote is encoded correctly and round-trips where supported; runtime-varying unbindable comment is a dynamic SQL shape |
| D09 Grants/revokes/security names | GrantImpl, RevokeImpl, Privilege/Role/User | Privilege/object/principal/options fixed; no inference or execution during compilation | Golden SQL and disposable-role integration where the acceptance lane has rights; unsupported privilege/object combinations fail; lack of test-role rights is environment evidence, not SQL support |
| R01 Routine parameter metadata | `DSL.in/out/inOut`, ParameterImpl, Routine; generated metadata contract | Fixed name/type/direction; user-defined function expressions use E15; Java routine execution/reflection is outside the SQL compiler | Parameter direction/type metadata survives catalogue generation; a routine execution helper is not misidentified as a pure Fluent SQL constructor |
| R02 Session/transaction statements | SetCommand/SetCatalog/SetSchema, StartTransaction/Savepoint/ReleaseSavepoint/Commit/Rollback | Fixed command and identifiers; SQL data values bind if legal; execution state/ownership remains explicit | Compile each supported command with correct SQL; integration rolls back known changes; commands cannot bypass or implicitly create an owned session transaction |
| R03 Anonymous blocks | BlockImpl, NullStatement and available statement composition | Ordered static statements; exact profile/block grammar; no attempt to compile arbitrary C# control flow into procedural SQL | A supported empty/static block renders correctly; unavailable DECLARE/IF/LOOP/routine-body grammar has a source-gap disposition and no fake empty body |
| X01 Plain/declared SQL composition | SQLImpl, SQLField, SQLCondition, SQLTable, Query/ResultQuery wrappers and SQL template helpers | Static template text and explicit typed child placeholders; correct lexical placeholder handling; result/parameter descriptors mandatory | A template containing quoted braces/question marks plus a real slot preserves literal text and slot order; untyped result/unknown dynamic identifier fails strict admission |
| X02 Execution/service APIs | DSL.using, DSLContext execute/fetch/transaction/batch/loader, Record/DAO/Result/cursor/listener/export utilities | Non-language disposition; retain the chosen Dapper.AOT/driver execution design | No Java Connection/Configuration/Record reflection path enters a compiled plan; a service API is not counted as a missing SQL renderer |
| X03 Parser/translator | ParserImpl, ParsingConnection, parser settings and dialect translation | Optional SQL-text frontend; a static literal can enter the shared SQL model after an independently accepted parser, without changing Fluent coverage | Parser absent does not block typed Fluent compilation; accepted parser inputs produce the same node graph; unsupported/commercial grammar is not silently ignored |
| X04 Schema acquisition/diff/generation | Meta, Interpreter, Diff, jOOQ-meta, jOOQ-codegen | Static snapshots and typed schema metadata are compiler inputs; live schema acquisition/migration orchestration are separate tools | Schema hash/version mismatch invalidates affected plans; building does not need a live database or replay a migration unless explicitly requested by the schema tool |
| X05 Documented unavailable/absent grammar | Section 9 | Record source/edition/dialect evidence separately; static expressibility alone is not an implemented renderer | Source-gap diagnostics preserve the exact feature/profile; declared SQL support cannot be counted as typed grammar parity |

### X01 declared SQL expression and relation composition

The pinned `Tools.renderAndBind` and `SQLField`/`SQLCondition`/`SQLTable` adapters compose typed children inside a larger SQL graph. The terminal `SqlTemplates.Declare` entry already consumes finished SQL and a physical layout. An intermediate fragment therefore retains child identities and allocates physical parameters through the surrounding writer.

In pure Language, `Sql.Fragment(SqlProfile profile, string text, params SqlTemplatePart[] children)` returns a frozen `SqlFragment`. `SqlTemplatePart.From(IField)` and `From(Condition)` retain the child's node and captured values. `AsField<T>(SqlType<T> type)` declares a scalar result, `AsCondition()` declares a predicate, and `AsTable(string alias, ResultShape shape)` declares a relation with typed columns. A bare relation name is emitted verbatim. Subqueries used as relation text include their required parentheses. The writer quotes the separate alias through the active dialect. Ordinary FROM/USING admits no sibling relation references. A lateral join admits only preceding relations visible at that join, together with its legal outer scope.

Both frontends call the same profile-aware lexical factory. The caller supplies trusted SQL for its declared role and asserts the result descriptors. The lexer validates delimiters and typed holes. SQL grammar, identifiers embedded in literal text and physical result types require separate evidence. Scope validation traverses the typed children. Preserve quoted text and comments. An indexed {n} visits child n. Each ? or :name consumes the next sequential child, including repeated spellings. Visit every physical occurrence in lexical order. Honor the registered PostgreSQL string mode and MySQL/MariaDB quote and backslash modes. Reject unknown holes, unused children, incomplete quoting and mismatched profiles before emission. Strict admission requires static text, profile, role and typed result metadata. Reject unknown dynamic identifiers and unknown result shapes. Scalar/condition fragments represent one expression. Session raw SQL and explicit terminal declaration retain their respective execution contracts.

#### Declared result queries and view bodies

The pinned `CreateViewAsStep.as(SQL)`, `as(String)`, `as(String,Object...)` and
`as(String,QueryPart...)` all supply one result query as the view body.
Use `SqlFragment.AsQuery<TRow>(Projection<TRow> projection)` to declare that
query. Existing `As(Query<TRow>)` accepts the resulting handle. The view
overloads `As(SqlFragment,Projection<TRow>)` and
`As(SqlProfile,string,Projection<TRow>,params SqlTemplatePart[])` use the
same constructor. Typed scalar fields and conditions supply the holes under
the expression fragment rules above.
[CreateViewAsStep](https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/CreateViewAsStep.java)
and [CreateViewImpl](https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/CreateViewImpl.java).

The caller declares a single result query and its nonempty, ordered, uniquely
named scalar output columns. Preserve each alias, SQL descriptor, read
conversion and nullability. The projection fields serve as type witnesses.
The resulting query has only the fragment's captured values. Its semantic
tree and fingerprint exclude witness expressions, relations, slot identities
and values. Use fresh slot-free typed result witnesses for downstream scalar
subqueries, derived columns and view output naming. Both frontends invoke
the same factory. Omitted or ambiguous output metadata fails KORM-QUERY-002.
Strict compilation requires a static profile, text, role, hole types and
result shape.

For this role the profile-aware lexer accepts a single SELECT, including a
WITH clause whose top-level command is SELECT. Reject statement delimiters
outside quotes/comments, a nonquery command, data-modifying WITH bodies, and
SELECT INTO at query-command depth, including the SELECT following WITH,
with KORM-QUERY-002 before rendering. This rejects PostgreSQL table creation
and MySQL/MariaDB variable, OUTFILE and DUMPFILE destinations. Reject
MySQL/MariaDB executable comments in this role, including `/*!` and
MariaDB's `/*M!` form. Quoted INTO text and ordinary comments retain their
ordinary lexical meaning. Typed holes preserve the existing fragment rules. The caller remains responsible for the
meaning and trustworthiness of opaque SQL, identifiers embedded in it and
database functions it invokes. The declaration does not certify database
effects or the physical result layout. The driver and mapper verify available
column metadata and conversions under KORM-MAP-002 and required NULL under
KORM-MAP-003. A profile mismatch follows X01's KORM-DIALECT-001 before
emission. A stored view body with physical parameter occurrences follows the
existing DDL preflight KORM-DIALECT-004. Static structural literal holes are
permitted.

Render the complete query in its original clause order. Its embedding query
or DDL owns any surrounding parentheses. Test a repeated hole, an unused
projection witness with a captured value and an unbound relation, differing
declared aliases/types, an unclosed lexical delimiter and a mismatched source
scope. For each baseline engine create a view over
`SELECT {0} AS n UNION ALL SELECT {0} AS n` with a structural 7, read rows
7 and 7, and drop the view. Exercise a WITH SELECT, a correctly quoted
semicolon, an attempted second command, a data-modifying WITH body and a
declared/actual output mismatch. Reject `WITH a AS (SELECT 1) SELECT * INTO
new_table FROM a`, a MySQL/MariaDB INTO destination and executable comments
containing an INTO clause. Accept SELECT returning the quoted text
`'INTO;'` and an ordinary comment containing INTO. Keep driver/strict-compiler evidence on
their owning packets until the corresponding paths pass.

#### Declared commands, storage clauses and SQL parts

At the pin, `DSL.query(SQL)` constructs a `RowCountQuery` from opaque SQL. Its
source domain includes session statements such as `SET SCHEMA`. The initial
pure nonreturning command supports a single bare INSERT, UPDATE or DELETE.
`SqlFragment.AsCommand()` produces a separate declared command. It has zero
declared rowsets and retains the exact profile and the fragment’s typed inputs.
An UPDATE or DELETE needs an outer WHERE or the caller's explicit
`AsCommand(allowAllRows: true)`. An inner WHERE gives no such permission.
Never synthesize a typed mutation or a typed guard from the opaque text.
Require a static role, profile, text and typed holes for strict compilation.
Reject multi-command text, top-level RETURNING, executable comments and a
different command head before rendering. Reject result-producing command
variants for the selected profile, including MariaDB INSERT RETURNING. The
baseline slice excludes WITH-prefixed commands, DDL, transaction control and
procedure/session commands. Retain each generic source declaration and its
remaining role coverage in the ledger. The role asserts no database effects
or precise row count. ORM-EXECUTION owns driver count semantics and observes
the actual result protocol. Session raw SQL and terminal `SqlTemplates.Declare`
retain their independent binding and execution paths. The latter takes completed
SQL and physical occurrences. [DSL.query](https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/DSL.java#L15986)

The CreateTableStorageStep overloads pass one SQL part after a table
definition. Keep the suffix on that CREATE TABLE node with a separate
profile and clause role. The initial native fixtures use PostgreSQL
`WITH (fillfactor = 70)`, SQLite `WITHOUT ROWID`, and MySQL/MariaDB
`ENGINE = InnoDB`. Admit a verified storage grammar for each profile,
including an explicitly typed structural integer for PostgreSQL's
fillfactor. Reject a second command, a mismatched profile, a relation
reference from a typed hole and a persisted physical parameter before
emission. Additional options remain candidates until verified for their
profile. [CreateTableImpl](https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/CreateTableImpl.java#L339)

`SqlTemplatePart.List` snapshots an ordered collection or parameter array of
typed parts. The writer visits rendering children in order once per list
occurrence and separates them with commas. An immediate empty list reports
no content and consumes neither a separator nor a slot. A collection
containing only immediate empty lists emits no tokens. Preserve the pin's
immediate-list content check when lists nest. Test `List(a,List(),b)` as
`a, b` and `List(List(),List())` as an empty rendering. Declarations provide the grammatical context where a
list is meaningful. `Sql.Raw(profile, text)` preserves trusted fixed text
literally, including ordinary braces and operator punctuation. It adds zero
holes. The literal-only mode uses the same profile-aware quoting, comments
and role checks. Reject ambiguous or unaccounted native bind markers before
strict use. PostgreSQL's JSON existence operator `?` remains SQL punctuation
in this mode. `Sql.Fragment` retains its templated hole semantics. A
descriptor-free field can recover its physical descriptor from exactly one
typed scalar field hole surrounded only by whitespace. Preserve the original
closed carrier, nullability, conversion and capture. Opaque text needs an
explicit `SqlType<T>`. A CLR type name alone cannot establish SQL facets or a
provider mapping. No runtime type discovery supplies a missing descriptor.
[DSL.list](https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/DSL.java#L14174)
and [SQLImpl](https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/SQLImpl.java#L103).

## 7. Required shared lowerings and exact safety conditions

These rules belong to Rendering/Language semantics and are reused unchanged by
both frontends. Compiler code only selects a registered profile and invokes them.
They replace premature blanket exclusions in the earlier finite specification.

### 7.1 DISTINCT ON

Adapt `SelectQueryImpl.EMULATE_DISTINCT_ON` and `distinctOnEmulation()` from the
fixed source. PostgreSQL retains native syntax. For SQLite/MySQL/MariaDB, add a
hidden row-number projection partitioned by the DISTINCT ON keys and ordered by
the original selection order. An outer query filters that rank to 1 and restores
the visible projection, names, conversions, final order, offset and limit. Apply
the original set-operation tail to the same logical root; do not accidentally
apply it to the ranked input. Hidden rank/sort columns never enter ResultShape or
the logical DISTINCT key. Resolve projection aliases before creating new scopes.

Use the existing deterministic alias allocator with reserved generated names and
collision checking. Validate the PostgreSQL-compatible leading-key/order rule
once in the shared model, even for an emulated profile. When the order does not
break ties, the chosen tied row remains unspecified; acceptance fixtures must add
an explicit tie-breaker instead of asserting a deterministic value not promised
by SQL. The ordinary order and NULL-placement renderer supplies the window order.
Any duplicated/moved SQL expression must meet section 7.5's safety contract.

Required cases include Book 12/13 selection, two equal prices with Id tie-breaker,
a NULL key group, nonprojected ordering keys, query-tail LIMIT, nested/set contexts,
alias collision and a volatile key rejected by an unsafe-emulation reason. The
same rejection occurs for runtime and compiled frontends. [Select renderer][j-select]

### 7.2 QUALIFY through a shared specification-based lowering

The pinned source contains the `transformQualify` capability list and a commercial
gate, while the transformation body is absent. This implementation is therefore
an explicitly **specification-based Korda adaptation**, not a port of unseen
commercial code. Public SQL documentation explains the window-result/subquery
filter relationship. [DuckDB QUALIFY][sql-qualify] [PostgreSQL windows][sql-window]

For supported stable expression graphs, use the following deterministic algorithm:

1. Validate the original SELECT before transformation. Resolve visible aliases,
   grouping, aggregate/window phases and lexical scopes. Preserve WITH at the
   correct outer scope and separate DISTINCT, ORDER, OFFSET/LIMIT and set tail.
2. Create a window-producing inner SELECT `W` with the original FROM, joins,
   WHERE, GROUP BY, HAVING and named-window definitions. Its projection contains
   the base/grouped values, aggregate outputs and window outputs needed by the
   visible projection, QUALIFY and ordering. Allocate a typed hidden column for
   each required occurrence. Explicit references to a visible projection alias
   share the referenced occurrence; unrelated textually equal occurrences are
   not merged merely because their strings match.
3. Reconstruct expressions over W's column IDs. Ordinary visible scalar
   expressions not needed by QUALIFY remain in the final projection, after the
   filter. Do not hoist a potentially failing cast/division or volatile UDF just
   to simplify the transform. A visible alias needed by QUALIFY must either be a
   directly lifted phase output or satisfy the safe-evaluation predicate in 7.5.
   Descend into correlated subqueries with a scope-aware substitution visitor;
   never replace identifiers by text.
4. Create a predicate layer `P` projecting required W columns and one nullable
   Boolean `q` computed from the rewritten QUALIFY expression. No window call is
   left in a WHERE clause. Apply no DISTINCT, sort or limit to P.
5. Create the final SELECT over P. Filter with `q IS TRUE`, reconstruct the
   original visible projection and aliases, then apply DISTINCT/DISTINCT ON,
   final ORDER, OFFSET/LIMIT and the original set tail in their original order.
   Hidden columns may support a legal non-DISTINCT ordering, but must never alter
   DISTINCT degree. An otherwise illegal DISTINCT/nonselected ordering is still
   rejected. If DISTINCT ON needs emulation, apply 7.1 to this filtered relation.
6. Revalidate type/scope/phase/capability after rewriting. Lock/INTO or other
   effects which cannot be preserved by the profile's derived-table form fail
   with that precise capability combination. Do not drop the effect.

For the base fixture, W computes `row_number() over (partition by AuthorId order
by Price desc, Id)`; P computes rank = bound limit; the final filter for limit 1
returns Book IDs 12 and 13. Changing the runtime limit to 2 returns 11,12,13 with
the same SQL/layout. Additional cases cover a projected rank alias, NULL predicate
(row excluded), GROUP BY/HAVING followed by windowing, QUALIFY followed by DISTINCT
and LIMIT, a scalar-subquery predicate, and a hidden-name collision. Unsupported
phase-sensitive/volatile combinations receive an explicit shared renderer reason;
they are not mislabeled unsupported C#.

### 7.3 Aggregate FILTER and SEMI/ANTI JOIN

Port `AbstractAggregateFunction.acceptArguments3`, `supportsFilter` and the
operation-specific `applyFilterToArgument` behavior. PostgreSQL/SQLite use native
FILTER where supported. For NULL-ignoring MySQL/MariaDB aggregates, replace only
the declared filterable arguments with CASE WHEN filter THEN argument END; COUNT
star becomes COUNT of CASE returning 1. Preserve DISTINCT, ordering and separator
roles. A NULL-retaining aggregate requires its dedicated source/verified lowering,
not the generic rule. SQL volatile or exception-sensitive duplication is governed
by 7.5. [Aggregate implementation][j-aggregate]

Port JoinTable's semi/anti correlation and scope behavior, lowering to EXISTS or
NOT EXISTS on profiles without the native grammar. The right relation participates
in the predicate scope but not the result relation set. Preserve duplicate left
rows and use the correct Boolean scope for a nested/outer join; do not simply
append every condition to the topmost WHERE. Reject an illegal projection of a
semi-join right-side column. [Join implementation][j-join]

### 7.4 Quantified/row predicate truth tables

The fixed `RowSubqueryCondition.emulationUsingExists` source returns EXISTS or
NOT EXISTS. That implementation must not be treated as a general proof of a
projected three-valued ANY/ALL predicate. Inspect NULL possibility and context
before selecting an EXISTS-only reduction. IN/NOT IN must retain their own NULL
rules. [Row subquery implementation][j-row-subquery]

For the general nullable result on a profile without the native operator, form a
single derived comparison relation with one nullable Boolean `c` per right-side
row. Aggregate three indicator columns (true, false, unknown), coalescing empty
aggregate counts/flags to zero. ANY returns true if any true flag exists, otherwise
NULL if an unknown exists, otherwise false. ALL returns false if any false flag
exists, otherwise NULL if an unknown exists, otherwise true. Build those CASE and
aggregate nodes through shared semantics. This preserves empty-set behavior and
does not turn unknown into false in a projected field. Do not substitute three
independently re-executed copies of a volatile subquery. [SQL truth rules][sql-any-all]

Correlation must remain in a legal SQL query block. PG/SQLite/MySQL may use the
complete correlated comparison-stream form. MariaDB cannot put an ancestor
reference inside that derived table. Its required stable-expression alternative
keeps one uncorrelated RHS query as a derived relation R and computes comparison
`c(left,R)` in the surrounding scalar aggregate SELECT. ANY uses
`CASE WHEN COALESCE(MAX(CASE WHEN c THEN 1 ELSE 0 END),0)=1 THEN true
WHEN COALESCE(MAX(CASE WHEN c THEN 0 WHEN NOT c THEN 0 ELSE 1 END),0)=1 THEN NULL
ELSE false END`; ALL replaces the first test by `NOT c`, returns false on that
branch and true on the final branch. These are typed CASE/aggregate nodes, not
SQL string templates. This branch repeats the stable comparison, not the RHS
query; it requires the section 7.5 value/failure duplication guard.

The unknown indicator deliberately uses Boolean branch fall-through, not
`c IS NULL`. In the MariaDB11.8.10 research probe, nullable row comparison
`(1,2) < (NULL,0)` evaluated to SQL NULL in a row expression while its direct
IS NULL test returned 0. The CASE true/NOT-true/else encoding retained UNKNOWN;
the equivalent per-cell lexicographic comparison also preserved the expected
null test. The final selected aggregate CASE rule was executed on MariaDB11.8.10
and MySQL8.4.11 for a derived RHS, simple correlated RHS and empty RHS. With left
rows (1,2),(2,2) and right rows (1,3),(NULL,0), results were respectively
(ANY=true,ALL=NULL) and (ANY=NULL,ALL=false); empty returned false/true. Keep this
specific engine/version regression in the corpus. Do not generalize the failed
IS NULL spelling into unsupported row quantifiers or claim that Boolean typing
alone proves a renderer's null semantics.

For a simple correlated RHS SELECT, MariaDB can instead retain that source's
FROM/joins/WHERE in the aggregate block and substitute its projection expressions
into c. This branch requires no DISTINCT/grouping/window/set/limit/offset/lock,
stable projection/order expressions, and a local RHS column reference in each
aggregate's comparison so the database binds the aggregate to the intended inner
query level. ORDER without a limit has no quantifier meaning and is omitted only
under that stability proof. Do not wrap the correlated RHS in an illegal derived
table or accidentally aggregate outer rows when all arguments are outer-only.
A more complex correlated RHS needing that layer receives the exact MariaDB
`quantifier.correlated-derived` restriction. Native scalar/row quantifiers and
IN/NOT IN remain independently selected where supported; this limitation does
not exclude their entire SQL family from precompilation.

The mandatory result table is:

| Comparison outcomes in the right-side relation | ANY | ALL |
| --- | --- | --- |
| Empty | false | true |
| true | true | true |
| false | false | false |
| NULL | NULL | NULL |
| true, NULL | true | NULL |
| false, NULL | NULL | false |
| true, false, NULL | true | false |

Test scalar and row degree two, both in a projected condition and a WHERE/NOT/CASE
context. A nonnullable comparison can use the simpler source lowering if its
empty-set behavior also matches. Unknown/volatile comparison streams which cannot
be reduced safely remain a precise profile/lowering limitation, rather than a
claim that row expressions cannot be precompiled.

### 7.5 SQL evaluation metadata and lowering guards

Each semantic operation declares `Immutable`, `StablePerStatement`, `Volatile` or
`Unknown` SQL volatility, plus whether it may raise on otherwise admitted values.
A composite expression combines its children and its own operation. Unknown UDF
metadata is conservative. C# capture evaluation is independent and still occurs
exactly at the source-specified capture point.

A lowering may duplicate an expression only when both its SQL value and failure
behavior are stable for that use. It may move an expression across a filter or
conditional only when doing so cannot expose a previously unevaluated failure or
change observable SQL effects. An optimizer's potential derived-table inlining
is not a universal materialization guarantee. Do not claim a single textual
occurrence proves exactly-once database execution. When a profile has an accepted
materialization technique, that is a separate named rule with tests; otherwise
reject the specific unsafe rewrite. Native rendering remains available when that
profile supports the original grammar.

Further mandatory shared adaptations are NULL ordering (SortFieldImpl), Boolean
as field/condition, null-distinct comparison, named-window expansion, statically
known asterisk exclusion, SELECT INTO/CTAS where the command contract supports it,
and the source-specific JSON/XML/array/nested lowerings. Source implementations and
profile capability rows determine eligibility; the compiler does not maintain a
second abbreviated list.

### 7.6 Nested collections preserve the complete source query

The first direct aggregate recipe in ORM-NESTED is an implementation sequence,
not the final N01 grammar boundary. Implement the source-derived input wrapper
from Multiset.acceptDefaultJSONEmulation: preserve a complete typed source SELECT
or set tree S, expose its outputs through a fresh derived relation D, and build
the positional JSON row R from D's typed columns. DISTINCT, GROUP/HAVING, windows,
sets, source CTEs and pagination remain inside S. Keep all output conversion IDs
and lexical relation identities. The normal nested decoder and one-column
transport remain unchanged. [Multiset source][j-multiset]

Rebind the requested collection order to D and apply it to the outer JSON
aggregate/window. Inner ORDER BY alone is not an ordering contract; the source
has a TODO in precisely that derived-input branch. Add hidden order projections
only when doing so cannot change grouping/DISTINCT/set cardinality. DISTINCT/set
keys must be projected or reconstructible entirely from outputs; otherwise reject
`collection.order-not-projectable`. Hidden keys never enter the transported DTO.
Retain source ORDER/LIMIT/OFFSET together, then apply the declared output order
again after row selection. Use the existing PG/SQLite JSON aggregates, MySQL
full-frame window aggregate plus LIMIT1, or MariaDB guarded aggregate, with D as
their input. Stable-cell/SQL-failure and byte/item/depth guards still apply.

PG18, SQLite and MySQL8.4 admit ancestor references in this scalar-subquery-derived
form. MariaDB11.8 admits the uncorrelated wrapper and direct correlated aggregate
recipe but rejects an ancestor reference inside D. Mark only that combination
`collection.correlated-derived`; no temp-table/session workaround is part of the
single-command contract. Scalar subquery cells follow ordinary cardinality/type/
stability rules. Locks stay in their original query block; data-changing CTEs
retain native context/effect restrictions and are never silently hoisted.
[Derived-table source][j-derived] [MySQL derived tables][mysql-derived]
[MariaDB subquery restrictions][maria-subqueries]

The required wrapper fixture has parent IDs1,2 and child (seq,id,parent) rows
(0,3,1),(1,1,1),(2,1,1). Project id,seq with source order id,seq and LIMIT2:
parent1 yields `[[1,1],[1,2]]`, parent2 `[]`. Group id with count>1 yields
`[[1,2]]`; source row_number yields `[[1,1],[1,2],[3,3]]`; DISTINCT id,0 yields
`[[1,0],[3,0]]`; UNION ALL of the source and id3 branch keeps id3 twice. These five
shapes and a scalar-count cell were executed successfully in the PG18.7,
SQLite3.53.4 and MySQL8.4.11 SQL research probe. MariaDB11.8.10 rejected the
correlated-derived forms with 1054/42S22 and accepted the uncorrelated LIMIT form.
This is lowering evidence only; generated full-source/Native acceptance remains
the corresponding maintained NESTPC corpus in ORM-NESTED and Integration.

## 8. QOM, Step and renderer reconciliation

For the 367 QOM names with a same-named visible implementation file, use that
file's implemented QOM interface and `accept` or inherited render dispatch to
verify the mapping. Filename equality alone is insufficient: `QOM.Convert`, for
example, names `ConvertDateTime` in a permits comment, but that file is an empty
source placeholder. The unrelated Java-value Convert utility is not its renderer.
The following complete exceptional groups cover the 66 names without a matching
file, that Convert collision, and the additional grammar missing from nested QOM.

| QOM/grammar group | Actual source/disposition |
| --- | --- |
| Tuple2, UnmodifiableMap, UnmodifiableCollection, UnmodifiableList | QOM utility implementations; immutable metadata, no independent SQL renderer |
| With; Aliasable | WithImpl; Alias/FieldAlias/TableAlias and their typed delegates; Aliasable is a trait |
| Insert/InsertReturning; Update/UpdateReturning; Delete/DeleteReturning | InsertQueryImpl/InsertImpl; UpdateQueryImpl/UpdateImpl; DeleteQueryImpl/DeleteImpl and their RETURNING handling |
| Merge, MergeMatched, MergeNotMatched, MergeNotMatchedBySource | MergeImpl and its nested clause implementations; preserve action order and by-source distinction |
| PrimaryKey, UniqueKey, ForeignKey, Check | PrimaryKeyConstraintImpl, UniqueConstraintImpl, ForeignKeyConstraintImpl, CheckConstraintImpl |
| True, False, Null | TrueCondition, FalseCondition, NullCondition |
| CombinedCondition; Between; Quantified/QuantifiedSelect | And/Or/Xor via condition bases; BetweenCondition; QuantifiedSelectImpl/QuantifiedArray; traits are not extra syntax |
| QualifiedJoin | JoinTable and concrete qualified join implementations |
| OrderedAggregateFunction, AggregateFunction | AbstractAggregateFunction and concrete aggregate renderers |
| NullTreatmentWindowFunction, WindowFunction | AbstractNullTreatmentWindowFunction, AbstractWindowFunction and concrete functions |
| RowSubquery | An interface declaration only: no implementation/reference other than its declaration was present in the fixed `impl` source. Do not invent a direct renderer or count it accepted; actual row-subquery predicates use RowSubqueryCondition and remain required. |
| AlterDatabase/Domain/Index/Schema/Sequence/Type/View | Corresponding `Alter<Name>Impl` files; AlterTable is additionally required despite no nested QOM.AlterTable interface |
| CreateDatabase/Domain/Index/Table/View/Type/Schema/Sequence | Corresponding `Create<Name>Impl` files and public Steps |
| DropDatabase/Domain/Index/Schema/Sequence/Table/Type/View | Corresponding `Drop<Name>Impl` files and public Steps |
| CommentOn, Grant, Revoke, Truncate | CommentOnImpl, GrantImpl, RevokeImpl, TruncateImpl |
| Ltrim, Rtrim, Md5 | LTrim, RTrim, MD5 respectively; preserve case-sensitive source path |
| XMLConcat, XMLPi, XMLSerialize | Xmlconcat, Xmlpi, Xmlserialize respectively |
| Convert | Source-unavailable: QOM points to ConvertDateTime only in a permits comment; ConvertDateTime.java has no type body. Convert.java is an unrelated Java value-conversion utility and cannot establish SQL renderer coverage. |
| SELECT and clauses not represented by nested QOM | Select/SelectQuery public model methods, SelectQueryImpl, SelectImpl, Limit, ForLock, SortFieldImpl, AsteriskImpl, QualifiedAsteriskImpl; include DISTINCT ON, QUALIFY, seek, flags, locks, hints and tails |
| CTEs/windows/derived lists | CommonTableExpressionImpl, DerivedColumnListImpl and numbered variants, WithImpl, WindowDefinitionImpl, WindowSpecificationImpl; names/definitions are scope-bearing nodes |
| JSON_TABLE / XMLTABLE | JSONTable/XMLTable and public column/path/passing Steps; no complete nested-QOM model is required for frontend admission |
| Type/schema/field/parameter declarations | DataType/SQLDataType and type implementation families, TableImpl/TableFieldImpl, UDT/UDTField, SequenceImpl, Name implementations, Val/Param, schema descriptors |
| Ordinary tuple and DML numbered Step families | Row1..22/RowN, InsertValuesStep1..22/N, MergeNotMatchedValuesStep1..22/N, SelectSeekStep1..22/N and corresponding implementation methods; arity is a generated descriptor dimension |

Every implementation renderer reached by a public construction row must be
classified as an adopted source rule, a shared helper, a specification-based
replacement, or an explicit unavailable/unsupported case. Every helper used by
that renderer must remain inside its permitted pure semantic dependency closure.
Executing/fetching methods encountered while following a Java implementation are
not transplanted into the pure renderer. This check catches semantic work in
SelectQueryImpl/Tools and inherited aggregate/window implementations which a
simple QOM-name enumeration would miss.

## 9. Commercial, absent and service-only boundaries

The absence of source is not proof that a SQL feature is impossible to compile.
It is a provenance condition and, until a specified independent implementation
exists, an honest implementation gap. The catalogue must retain the following
entries instead of deleting them from its denominator.

| Area | Observed source/documentation evidence | Fixed disposition |
| --- | --- | --- |
| QUALIFY transformation and some other optimizer transformations | Transformations calls `requireCommercial`; relevant SelectQueryImpl branches are blank | QUALIFY has the independent required rule in section 7.2. Other transformation options receive individual source-gap/independent-rule rows; a settings property is not implementation evidence. |
| CONNECT BY / START WITH and associated hierarchy functions | ParserImpl uses `parseProKeywordIf`; several public Step files contain no type body | Documented SQL grammar with unavailable source; do not claim an inherited port. A static recursive CTE is supported through Q05 but is not blanket equivalence for hierarchy ordering/cycle semantics. |
| PIVOT | PivotForStep/PivotInStep and relevant implementation are empty in the reviewed public distribution; parser has a pro gate | Source-unavailable typed grammar. Preserve a separate future profile/independent-implementation entry; plain SQL templates do not count as typed PIVOT support. |
| Procedural DECLARE/IF/LOOP, CREATE FUNCTION/PROCEDURE/TRIGGER and related statements | Declaration/If*/Loop*/CreateFunction*/CreateProcedure*/CreateTrigger* placeholders and parser pro gates | Source-unavailable grammar distinct from available basic BlockImpl composition; never emit an empty replacement body. |
| Spatial functions/predicates | Official manual marks these commercial; no corresponding public core DSL function set in this checkout | Record documented function identities and provider geometry/codec requirements separately. An explicitly declared native UDF may be precompiled via E15, but that is not claimed jOOQ spatial port/parity. |
| Temporal periods/versioned tables, synonyms, policy/audit/transform services | Relevant Period/Versions/Synonym/Policy/Audit/Transform placeholders | Per-feature unavailable/service disposition; no use of inaccessible commercial material. |
| MATCH_RECOGNIZE, MODEL and UNPIVOT | No typed MATCH_RECOGNIZE/MODEL construction implementation was found in the fixed reviewed source; ParserImpl contains `TODO UNPIVOT` | `absent-in-pin` for the inspected typed language, rather than invented jOOQ support. Text regex/pattern predicates are fully tracked in A06. Declared SQL can carry a fixed vendor statement under X01 with its separate result/codec contract. |
| Parser extensions, runtime metadata, migration/diff, code generators and Java execution utilities | Public service APIs coexist with SQL construction | Maintain the explicit X02/X03/X04 boundaries. They do not require reintroducing JDBC, LINQ or EF Runtime into a compiled Fluent application. |

The placeholder count in section 2 is deliberately not called a commercial feature
count: `package-info` and several category/tool placeholders are not independent
language features. The official manual's edition banners and generated examples
may differ from what is actually implemented in the public source. Record both;
use the pinned implementation as the port authority. [Parser source][j-parser]
[Transformations source][j-transform] [Spatial manual][j-spatial]

## 10. Mature non-EF extension mechanisms and limits

| Source, fixed pin and license | Inspected mechanism | Korda inheritance and deliberate boundary |
| --- | --- | --- |
| ASP.NET Core RDG v11.0.0, `1def4cdc07dc10fc267136060e3ef5c1a96d4a99`, MIT | RequestDelegateGenerator.Initialize/Parser performs syntax filtering then IInvocationOperation validation. InvocationOperationExtensions checks declaring namespace/assembly and parameter symbol, resolves handler operations, and produces diagnostics. Endpoint/Emitter carry interceptable locations; GroupWith groups equivalent signatures. | Adapt candidate filtering, exact semantic validation, typed domain model, explicit diagnostics and incremental/equivalence tests. Korda has a full SQL dependency graph, not RDG's single Map call. Its reflection/handler/HTTP semantics are not SQL mechanisms. |
| ComputeSharp v3.2.0, `9a7c9e0c755bf68447f7293e5729547750fe6be3`, MIT | ShaderSourceRewriter.VisitInvocationExpression uses SemanticModel/GetOperation/TargetMethod. HlslKnownMethods builds intrinsic and parameter-sensitive maps with a partial extension hook. ComputeShaderDescriptorGenerator produces immutable shader information and separates diagnostic/output streams. | Adapt the domain-bound symbol-to-operation map, specialized lowering hooks, diagnostics and immutable incremental models. Keep jOOQ SQL semantics in shared nodes/renderers; never substitute HLSL rules or execute arbitrary user helpers. |

RDG's `GetInterceptableLocation`/attribute APIs are still locally suppressed with
`RSEXPERIMENTAL002` in the pinned source. ComputeSharp's syntax rewriter produces
HLSL and descriptors through an ordinary incremental generator; its targets check
Roslyn compatibility and analyzer activation. It does **not** establish a mature
precedent for physically replacing the original application's C# Compile inputs.
The selected whole-query C# replacement/build integration is independently tested
as described in the main design. Reading a project is not direct source reuse.
[RDG source][rdg] [RDG symbol validation][rdg-symbol]
[ComputeSharp rewriter][cs-rewriter] [ComputeSharp mapping][cs-mapping]

A proposed source-level adaptation must retain the actual MIT copyright/license
notice and record the exact copied/adapted file. Intrinsic maps based on reflection
in ComputeSharp's build host are source evidence, not an instruction to add
reflection to Korda's Native AOT application. This design chooses generated closed
catalogue tables and current-compilation symbol resolution. The normal mapping
generator remains independent from the compiler host as the main contract states.

## 11. Completion and regression gates

Completion requires all of the following, with product acceptance still occurring
only after implementation authorization:

1. Appendices A/B/C reconcile exactly to the fixed source name inventory: 552 core
   names, 433 QOM interfaces and 41 dialect owner/name pairs. The actual product
   signature ledger additionally reconciles all 2,165 core declarations and 122
   dialect declarations, including aliases and non-language dispositions.
   Appendix D reconciles all 173 additional Context-accept file candidates;
   Appendix E reconciles the 74/124 no-type filename sets.
2. Public Step/model methods and reachable renderer/helper closure have no
   unexplained entries. Blank source/trait/absent entries retain honest statuses.
3. Every implemented SQL operation is registered for both runtime and compile-time
   frontends, with complete type, conversion, result shape and profile outcomes.
   The public runtime language cannot silently outrun compiler bindings.
4. The family fixtures plus every operation's overload, NULL, context and profile
   cases pass. The shared lowerings have independent SQL/result evidence, including
   the truth table and phase/volatility guards in section 7.
5. The final Native AOT corpus reaches every accepted operation family and
   applicable four-profile outcome with runtime AST/render/layout fault guards.
   Source replacement, argument order and complete plan identity are tested in
   the integration lane rather than presumed by this catalogue's completeness.
6. Adding one ordinary scalar function, one overload, one nested grammar family
   and one capability rule uses the section 3 protocol. Tests demonstrate that no
   unrelated C# frontend/build/execution component needs a semantic redesign.
7. A pinned upstream upgrade reports additions/removals/changed signatures and
   altered render rules before changing the accepted denominator. New failures
   are not repaired by silently excluding the affected SQL family.
8. No available mandatory operation/profile remains required-planned or
   unimplemented at the final language-coverage gate. Unavailable source and
   unsupported native/execution/type capabilities require their precise evidence
   and negative fixtures; an unspecified future investigation cannot close a row.

The minimum cross-family corpus includes nested CTE + window + QUALIFY + set tail,
INSERT SELECT from a CTE, MERGE from a derived relation, JSON_TABLE joined to a
physical table, array lambda inside an aggregate/subquery where legal, nested
MULTISET using an aliased conversion-bearing scalar, a parameterized DDL-supported
query source, and an explicit unsupported commercial/dialect construct. This
tests recursive composition, not just one isolated function per table row.



## Appendix A. Exhaustive core DSL name index

This is the reviewed family index for all **552 distinct core DSL method names**.
It is deliberately an index of names, not a substitute for the per-overload
signature ledger. All listed declarations, including deprecated aliases, receive
a disposition. `field`, `condition` and `table` have identifier, SQL-fragment,
subquery or specialized function overloads: their primary family below owns the
index, while the exact signature binding also points to A07/Q04/X01 as appropriate.
`in` in this appendix is routine input-parameter metadata (R01), not the Field IN
predicate. `rank`/`denseRank`/`percentRank`/`cumeDist` include both window and
hypothetical-set overloads under E10. Distinct names are assigned exactly once.

| Family | Core `DSL` method names |
| --- | --- |
| A01 | `asterisk`, `catalog`, `characterSet`, `collation`, `domain`, `field`, `getDataType`, `keyword`, `name`, `noField`, `noPath`, `quotedName`, `recordType`, `rowField`, `schema`, `sequence`, `systemName`, `type`, `unquotedName` |
| A02 | `castNull`, `default_`, `defaultValue`, `inline`, `inlined`, `one`, `param`, `two`, `val`, `value`, `zero` |
| A03 | `cast`, `coerce`, `tryCast` |
| A04 | `and`, `condition`, `falseCondition`, `noCondition`, `not`, `nullCondition`, `or`, `trueCondition`, `xor` |
| A05 | `all`, `any`, `exists`, `notExists`, `notUnique`, `unique` |
| A06 | `escape` |
| A07 | `case_`, `choose`, `coalesce`, `decode`, `greatest`, `if_`, `ifnull`, `iif`, `isnull`, `least`, `nullif`, `nvl`, `nvl2`, `when` |
| E01 | `abs`, `acos`, `acosh`, `acot`, `acoth`, `asin`, `asinh`, `atan`, `atan2`, `atanh`, `cbrt`, `ceil`, `cos`, `cosh`, `cot`, `coth`, `deg`, `e`, `exp`, `floor`, `ln`, `log`, `log10`, `minus`, `neg`, `pi`, `power`, `rad`, `rand`, `root`, `round`, `sign`, `sin`, `sinh`, `sqrt`, `square`, `tan`, `tanh`, `tau`, `trunc`, `widthBucket` |
| E02 | `bitAnd`, `bitCount`, `bitGet`, `bitNand`, `bitNor`, `bitNot`, `bitOr`, `bitSet`, `bitXNor`, `bitXor`, `shl`, `shr` |
| E03 | `ascii`, `bitLength`, `charLength`, `chr`, `concat`, `concatWs`, `digits`, `left`, `length`, `lower`, `lpad`, `ltrim`, `md5`, `mid`, `octetLength`, `overlay`, `position`, `regexpReplaceAll`, `regexpReplaceFirst`, `repeat`, `replace`, `reverse`, `right`, `rpad`, `rtrim`, `space`, `splitPart`, `substring`, `substringIndex`, `toHex`, `translate`, `trim`, `upper` |
| E04 | `binaryBitLength`, `binaryConcat`, `binaryLength`, `binaryLtrim`, `binaryMd5`, `binaryOctetLength`, `binaryOverlay`, `binaryPosition`, `binaryRtrim`, `binarySubstring`, `binaryTrim` |
| E05 | `century`, `currentDate`, `currentInstant`, `currentLocalDate`, `currentLocalDateTime`, `currentLocalTime`, `currentOffsetDateTime`, `currentOffsetTime`, `currentTime`, `currentTimestamp`, `date`, `dateAdd`, `dateDiff`, `dateSub`, `day`, `dayOfWeek`, `dayOfYear`, `decade`, `epoch`, `epochLarge`, `extract`, `extractLarge`, `hour`, `instant`, `isoDayOfWeek`, `localDate`, `localDateAdd`, `localDateDiff`, `localDateSub`, `localDateTime`, `localDateTimeAdd`, `localDateTimeDiff`, `localDateTimeSub`, `localTime`, `microsecond`, `millennium`, `millisecond`, `minute`, `month`, `now`, `offsetDateTime`, `offsetTime`, `quarter`, `second`, `time`, `timestamp`, `timestampAdd`, `timestampDiff`, `timestampSub`, `timezone`, `timezoneHour`, `timezoneMinute`, `toChar`, `toDate`, `toLocalDate`, `toLocalDateTime`, `toTimestamp`, `week`, `year` |
| E06 | `binToUuid`, `currentCatalog`, `currentSchema`, `currentUser`, `uuid`, `uuidToBin` |
| E07 | `anyValue`, `approxCountDistinct`, `approxCountLargeDistinct`, `avg`, `avgDistinct`, `count`, `countDistinct`, `countLarge`, `countLargeDistinct`, `max`, `maxDistinct`, `min`, `minDistinct`, `product`, `productDistinct`, `sum`, `sumDistinct` |
| E08 | `approxPercentileCont`, `approxPercentileDisc`, `corr`, `covarPop`, `covarSamp`, `maxBy`, `median`, `minBy`, `mode`, `percentileCont`, `percentileDisc`, `regrAvgX`, `regrAvgY`, `regrCount`, `regrIntercept`, `regrR2`, `regrSXX`, `regrSXY`, `regrSYY`, `regrSlope`, `stddevPop`, `stddevSamp`, `varPop`, `varSamp` |
| E09 | `arrayAgg`, `arrayAggDistinct`, `binaryListAgg`, `binaryListAggDistinct`, `bitAndAgg`, `bitNandAgg`, `bitNorAgg`, `bitOrAgg`, `bitXNorAgg`, `bitXorAgg`, `boolAnd`, `boolOr`, `every`, `groupConcat`, `groupConcatDistinct`, `listAgg`, `listAggDistinct`, `stringAgg`, `stringAggDistinct` |
| E10 | `cumeDist`, `denseRank`, `firstValue`, `lag`, `lastValue`, `lead`, `nthValue`, `ntile`, `percentRank`, `rank`, `ratioToReport`, `rowNumber` |
| E11 | `array`, `arrayAllMatch`, `arrayAnyMatch`, `arrayAppend`, `arrayConcat`, `arrayContains`, `arrayFilter`, `arrayGet`, `arrayMap`, `arrayNoneMatch`, `arrayOverlap`, `arrayPrepend`, `arrayRemove`, `arrayReplace`, `arrayReverse`, `arrayToString`, `cardinality`, `stringToArray` |
| E12 | `lambda` |
| E13 | `jsonArray`, `jsonArrayAgg`, `jsonArrayAggDistinct`, `jsonArrayLength`, `jsonEntry`, `jsonExists`, `jsonGetAttribute`, `jsonGetAttributeAsText`, `jsonGetElement`, `jsonGetElementAsText`, `jsonInsert`, `jsonKeyExists`, `jsonKeys`, `jsonObject`, `jsonObjectAgg`, `jsonQuery`, `jsonRemove`, `jsonReplace`, `jsonSet`, `jsonValue`, `jsonbArray`, `jsonbArrayAgg`, `jsonbArrayAggDistinct`, `jsonbArrayLength`, `jsonbExists`, `jsonbGetAttribute`, `jsonbGetAttributeAsText`, `jsonbGetElement`, `jsonbGetElementAsText`, `jsonbInsert`, `jsonbKeyExists`, `jsonbKeys`, `jsonbObject`, `jsonbObjectAgg`, `jsonbQuery`, `jsonbRemove`, `jsonbReplace`, `jsonbSet`, `jsonbValue`, `noJsonEntry` |
| E14 | `xmlagg`, `xmlattributes`, `xmlcomment`, `xmlconcat`, `xmlelement`, `xmlexists`, `xmlforest`, `xmlparseContent`, `xmlparseDocument`, `xmlpi`, `xmlquery`, `xmlserializeContent`, `xmlserializeDocument` |
| E15 | `aggregate`, `aggregateDistinct`, `function` |
| Q01 | `select`, `selectCount`, `selectCountLarge`, `selectDistinct`, `selectFrom`, `selectOne`, `selectZero` |
| Q03 | `dual`, `generateSeries`, `lateral`, `noTable`, `rowsFrom`, `table`, `unnest`, `values` |
| Q05 | `with`, `withRecursive` |
| Q06 | `cube`, `emptyGroupingSet`, `grouping`, `groupingSets`, `rollup` |
| Q07 | `groupsBetweenCurrentRow`, `groupsBetweenFollowing`, `groupsBetweenPreceding`, `groupsBetweenUnboundedFollowing`, `groupsBetweenUnboundedPreceding`, `groupsCurrentRow`, `groupsFollowing`, `groupsPreceding`, `groupsUnboundedFollowing`, `groupsUnboundedPreceding`, `orderBy`, `partitionBy`, `rangeBetweenCurrentRow`, `rangeBetweenFollowing`, `rangeBetweenPreceding`, `rangeBetweenUnboundedFollowing`, `rangeBetweenUnboundedPreceding`, `rangeCurrentRow`, `rangeFollowing`, `rangePreceding`, `rangeUnboundedFollowing`, `rangeUnboundedPreceding`, `rowsBetweenCurrentRow`, `rowsBetweenFollowing`, `rowsBetweenPreceding`, `rowsBetweenUnboundedFollowing`, `rowsBetweenUnboundedPreceding`, `rowsCurrentRow`, `rowsFollowing`, `rowsPreceding`, `rowsUnboundedFollowing`, `rowsUnboundedPreceding` |
| N01 | `multiset`, `multisetAgg`, `multisetAggDistinct`, `row` |
| N02 | `jsonTable`, `jsonbTable` |
| N03 | `xmltable` |
| M01 | `excluded`, `insert`, `insertInto` |
| M02 | `update` |
| M03 | `delete`, `deleteFrom` |
| M04 | `mergeInto` |
| M05 | `finalTable`, `newTable`, `oldTable` |
| M06 | `queries` |
| D01 | `alterTable`, `alterTableIfExists`, `createGlobalTemporaryTable`, `createGlobalTemporaryTableIfNotExists`, `createLocalTemporaryTable`, `createLocalTemporaryTableIfNotExists`, `createTable`, `createTableIfNotExists`, `createTemporaryTable`, `createTemporaryTableIfNotExists`, `dropGlobalTemporaryTable`, `dropGlobalTemporaryTableIfExists`, `dropLocalTemporaryTable`, `dropLocalTemporaryTableIfExists`, `dropTable`, `dropTableIfExists`, `dropTemporaryTable`, `dropTemporaryTableIfExists`, `truncate`, `truncateTable` |
| D02 | `alterDatabase`, `alterDatabaseIfExists`, `alterSchema`, `alterSchemaIfExists`, `createDatabase`, `createDatabaseIfNotExists`, `createSchema`, `createSchemaIfNotExists`, `dropDatabase`, `dropDatabaseIfExists`, `dropSchema`, `dropSchemaIfExists` |
| D03 | `alterDomain`, `alterDomainIfExists`, `alterType`, `alterTypeIfExists`, `createDomain`, `createDomainIfNotExists`, `createType`, `createTypeIfNotExists`, `dropDomain`, `dropDomainIfExists`, `dropType`, `dropTypeIfExists` |
| D04 | `alterIndex`, `alterIndexIfExists`, `createIndex`, `createIndexIfNotExists`, `createUniqueIndex`, `createUniqueIndexIfNotExists`, `dropIndex`, `dropIndexIfExists`, `index` |
| D05 | `alterMaterializedView`, `alterMaterializedViewIfExists`, `alterView`, `alterViewIfExists`, `createMaterializedView`, `createMaterializedViewIfNotExists`, `createOrReplaceMaterializedView`, `createOrReplaceView`, `createView`, `createViewIfNotExists`, `dropMaterializedView`, `dropMaterializedViewIfExists`, `dropView`, `dropViewIfExists` |
| D06 | `alterSequence`, `alterSequenceIfExists`, `createSequence`, `createSequenceIfNotExists`, `dropSequence`, `dropSequenceIfExists` |
| D07 | `check`, `constraint`, `foreignKey`, `key`, `primaryKey` |
| D08 | `comment`, `commentOnColumn`, `commentOnMaterializedView`, `commentOnTable`, `commentOnView` |
| D09 | `grant`, `privilege`, `revoke`, `revokeGrantOptionFor`, `role`, `user` |
| R01 | `in`, `inOut`, `out` |
| R02 | `commit`, `releaseSavepoint`, `rollback`, `savepoint`, `set`, `setCatalog`, `setLocal`, `setSchema`, `startTransaction` |
| R03 | `begin` |
| X01 | `list`, `query`, `raw`, `resultQuery`, `sql` |
| X02 | `using` |

## Appendix B. Exhaustive public nested-QOM interface index

All **433 public nested interfaces** are assigned below. This index includes
traits and model-only declarations; section 8 determines the actual renderer.
It does not flatten an interface's operand/modifier properties into an untyped
function name, and it does not imply that every interface has a direct factory.
`In` here is the SQL predicate, unlike `DSL.in` in Appendix A.

| Family | Public nested `QOM` interfaces |
| --- | --- |
| A00 | `Tuple2`, `UnmodifiableMap`, `UnmodifiableCollection`, `UnmodifiableList` |
| A01 | `Aliasable`, `FieldAlias`, `Collated` |
| A02 | `Default` |
| A03 | `Cast`, `Coerce`, `TryCast` |
| A04 | `True`, `False`, `Null`, `CombinedCondition`, `And`, `Not`, `NotField`, `Or`, `Xor`, `ConditionAsField`, `FieldCondition` |
| A05 | `CompareCondition`, `Between`, `InList`, `NotInList`, `SelectIsNull`, `SelectIsNotNull`, `Quantified`, `QuantifiedSelect`, `QuantifiedArray`, `Eq`, `EqQuantified`, `Exists`, `Ge`, `GeQuantified`, `Gt`, `GtQuantified`, `In`, `IsDistinctFrom`, `IsNull`, `IsNotDistinctFrom`, `IsNotNull`, `Le`, `LeQuantified`, `Lt`, `LtQuantified`, `Ne`, `NeQuantified`, `NotIn`, `Unique` |
| A06 | `BinaryLike`, `BinaryLikeQuantified`, `Like`, `LikeQuantified`, `LikeIgnoreCase`, `NotBinaryLike`, `NotBinaryLikeQuantified`, `NotLike`, `NotLikeQuantified`, `NotLikeIgnoreCase`, `NotSimilarTo`, `NotSimilarToQuantified`, `SimilarTo`, `SimilarToQuantified`, `Contains`, `ContainsIgnoreCase`, `EndsWith`, `EndsWithIgnoreCase`, `RegexpLike`, `NotRegexpLike`, `StartsWith`, `StartsWithIgnoreCase` |
| A07 | `Greatest`, `Least`, `Choose`, `FieldFunction`, `Nvl2`, `Iif`, `Coalesce`, `CaseSimple`, `CaseSearched`, `Decode`, `Nvl`, `Nullif` |
| D01 | `CreateTable`, `DropTable`, `Truncate` |
| D02 | `AlterDatabase`, `AlterSchema`, `CreateDatabase`, `CreateSchema`, `DropDatabase`, `DropSchema` |
| D03 | `AlterDomain`, `AlterType`, `CreateDomain`, `CreateType`, `DropDomain`, `DropType` |
| D04 | `AlterIndex`, `CreateIndex`, `DropIndex` |
| D05 | `AlterView`, `CreateView`, `DropView` |
| D06 | `AlterSequence`, `CreateSequence`, `DropSequence` |
| D07 | `PrimaryKey`, `UniqueKey`, `ForeignKey`, `Check` |
| D08 | `CommentOn` |
| D09 | `Grant`, `Revoke` |
| E00 | `OrderedAggregateFunction`, `AggregateFunction` |
| E01 | `Neg`, `Abs`, `Acos`, `Acosh`, `Acot`, `Acoth`, `Add`, `Asin`, `Asinh`, `Atan`, `Atan2`, `Atanh`, `Cbrt`, `Ceil`, `Cos`, `Cosh`, `Cot`, `Coth`, `Degrees`, `Div`, `Euler`, `Exp`, `Floor`, `Ln`, `Log`, `Log10`, `Mod`, `Mul`, `Pi`, `Power`, `Radians`, `Rand`, `Root`, `Round`, `Sign`, `Sin`, `Sinh`, `Sqrt`, `Square`, `Sub`, `Tan`, `Tanh`, `Tau`, `Trunc`, `WidthBucket` |
| E02 | `BitAnd`, `BitCount`, `BitGet`, `BitNand`, `BitNor`, `BitNot`, `BitOr`, `BitSet`, `BitXNor`, `BitXor`, `Shl`, `Shr` |
| E03 | `Concat`, `Ascii`, `BitLength`, `CharLength`, `Chr`, `ConcatWs`, `Digits`, `Left`, `Lower`, `Lpad`, `Ltrim`, `Md5`, `OctetLength`, `Overlay`, `Position`, `Repeat`, `Replace`, `Reverse`, `Right`, `Rpad`, `Rtrim`, `Space`, `SplitPart`, `Substring`, `SubstringIndex`, `ToHex`, `Translate`, `Trim`, `Upper` |
| E04 | `BinaryBitLength`, `BinaryConcat`, `BinaryLength`, `BinaryLtrim`, `BinaryMd5`, `BinaryOctetLength`, `BinaryOverlay`, `BinaryPosition`, `BinaryRtrim`, `BinarySubstring`, `BinaryTrim` |
| E05 | `Extract`, `TimestampDiff`, `Convert`, `CurrentDate`, `CurrentTime`, `CurrentTimestamp`, `ToChar`, `ToDate`, `ToTimestamp`, `DateAdd` |
| E06 | `Uuid`, `BinToUuid`, `UuidToBin`, `CurrentCatalog`, `CurrentSchema`, `CurrentUser` |
| E07 | `CountTable`, `CountLargeTable`, `AnyValue`, `Avg`, `ApproxCountDistinct`, `ApproxCountLargeDistinct`, `Count`, `CountLarge`, `CountMultiple`, `CountLargeMultiple`, `Max`, `Min`, `Product`, `Sum` |
| E08 | `Mode`, `ModeOrdered`, `ApproxPercentileCont`, `ApproxPercentileDisc`, `Corr`, `CovarSamp`, `CovarPop`, `MaxBy`, `Median`, `MinBy`, `PercentileCont`, `PercentileDisc`, `RegrAvgX`, `RegrAvgY`, `RegrCount`, `RegrIntercept`, `RegrR2`, `RegrSlope`, `RegrSxx`, `RegrSxy`, `RegrSyy`, `StddevPop`, `StddevSamp`, `VarPop`, `VarSamp` |
| E09 | `ArrayAgg`, `ListAgg`, `BinaryListAgg`, `BitAndAgg`, `BitOrAgg`, `BitXorAgg`, `BitNandAgg`, `BitNorAgg`, `BitXNorAgg`, `BoolAnd`, `BoolOr` |
| E10 | `RatioToReport`, `NullTreatmentWindowFunction`, `WindowFunction`, `RowNumber`, `Rank`, `DenseRank`, `PercentRank`, `CumeDist`, `Ntile`, `Lead`, `Lag`, `FirstValue`, `LastValue`, `NthValue`, `RankAgg`, `DenseRankAgg`, `PercentRankAgg`, `CumeDistAgg` |
| E11 | `Array`, `ArrayQuery`, `Cardinality`, `ArrayGet`, `ArrayConcat`, `ArrayAppend`, `ArrayPrepend`, `ArrayContains`, `ArrayOverlap`, `ArrayRemove`, `ArrayReplace`, `ArrayReverse`, `ArrayToString`, `ArrayFilter`, `ArrayMap`, `ArrayAllMatch`, `ArrayAnyMatch`, `ArrayNoneMatch`, `StringToArray` |
| E13 | `JSONArrayAgg`, `JSONObjectAgg`, `IsJson`, `IsNotJson`, `JSONArray`, `JSONArrayQuery`, `JSONObject`, `JSONValue`, `JSONQuery`, `JSONGetElement`, `JSONBGetElement`, `JSONGetElementAsText`, `JSONBGetElementAsText`, `JSONGetAttribute`, `JSONBGetAttribute`, `JSONGetAttributeAsText`, `JSONBGetAttributeAsText`, `JSONArrayLength`, `JSONBArrayLength`, `JSONKeyExists`, `JSONBKeyExists`, `JSONKeys`, `JSONBKeys`, `JSONSet`, `JSONBSet`, `JSONInsert`, `JSONBInsert`, `JSONReplace`, `JSONBReplace`, `JSONRemove`, `JSONBRemove` |
| E14 | `XMLAgg`, `XMLQuery`, `XMLElement`, `XMLExists`, `XMLParse`, `IsDocument`, `IsNotDocument`, `XMLComment`, `XMLConcat`, `XMLForest`, `XMLPi`, `XMLSerialize` |
| E15 | `Function` |
| M01 | `Insert`, `InsertReturning`, `Excluded` |
| M02 | `Update`, `UpdateReturning` |
| M03 | `Delete`, `DeleteReturning` |
| M04 | `Merge`, `MergeMatched`, `MergeNotMatched`, `MergeNotMatchedBySource` |
| M05 | `DataChangeDeltaTable` |
| N01 | `RowIsNull`, `RowIsNotNull`, `RowOverlaps`, `RowAsField`, `TableAsField`, `MultisetAgg`, `Multiset`, `TableEq`, `TableNe`, `RowEq`, `RowNe`, `RowGt`, `RowGe`, `RowLt`, `RowLe` |
| N04 | `UDTConstructor` |
| Q02 | `JoinTable`, `CrossJoin`, `CrossApply`, `OuterApply`, `NaturalJoin`, `NaturalLeftJoin`, `NaturalRightJoin`, `NaturalFullJoin`, `QualifiedJoin`, `Join`, `StraightJoin`, `LeftJoin`, `RightJoin`, `FullJoin`, `LeftSemiJoin`, `LeftAntiJoin` |
| Q03 | `HintedTable`, `WithOrdinalityTable`, `TableAlias`, `Dual`, `Lateral`, `DerivedTable`, `Values`, `RowsFrom`, `GenerateSeries`, `QualifiedRowid`, `SampleTable` |
| Q04 | `ScalarSubquery`, `RowSubquery` |
| Q05 | `With` |
| Q06 | `EmptyGroupingSet`, `Rollup`, `Cube`, `GroupingSets` |
| R02 | `SetCommand`, `SetCatalog`, `SetSchema`, `StartTransaction`, `Savepoint`, `ReleaseSavepoint`, `Commit`, `Rollback` |
| R03 | `NullStatement` |

## Appendix C. Complete dialect-specific DSL owner/name index

These are all **41 owner/name pairs** in the nine source DSL subclasses. Resolve
and test all 122 declared overloads. Methods inherited from core DSL are counted
only in Appendix A. Some old vendor APIs remain declared after a server removed
or restricted them; source availability does not override the selected server's
actual capability. Every deprecated alias retains a deliberate mapping/status.

| Owner under `org.jooq.util` | Declared methods and family |
| --- | --- |
| `cubrid.CUBRIDDSL` | `decr`, `incr`: vendor field operations; E01 with a separate CUBRID capability. The four initial profiles have no accepted CUBRID operation. |
| `derby.DerbyDSL` | No declared public static methods; inherits core DSL. |
| `firebird.FirebirdDSL` | No declared public static methods; inherits core DSL. |
| `h2.H2DSL` | No declared public static methods; inherits core DSL. |
| `hsqldb.HSQLDBDSL` | No declared public static methods; inherits core DSL. |
| `mariadb.MariaDBDSL` | E04: `aesDecrypt`, `aesEncrypt`, `compress`, `decode`, `desDecrypt`, `desEncrypt`, `encode`, `password`, `sha1`, `uncompress`, `uncompressedLength`; N04: `enumType`. The vendor encode/decode signatures are not the core CASE-like Decode operation. |
| `mysql.MySQLDSL` | E04: `aesDecrypt`, `aesEncrypt`, `compress`, `decode`, `desDecrypt`, `desEncrypt`, `encode`, `password`, `sha1`, `sha2`, `uncompress`, `uncompressedLength`; N04: `enumType`; M01: `values` conflict-source reference. This `values` is not a VALUES table constructor. |
| `postgres.PostgresDSL` | E11: `arrayAppend`, `arrayCat`, `arrayFill`, `arrayLength`, `arrayOverlap`, `arrayPrepend`, `arrayRemove`, `arrayReplace`, `arrayToString`, `stringToArray`; Q03: `oid`, `only`. `arrayCat` aliases the appropriate array concatenation semantics; dimension/lower-bound options are preserved where declared. |
| `sqlite.SQLiteDSL` | Q03: `rowid`, with SQLite table-kind/shadowing metadata; not an ordinary generated user column by assumption. |

The union contributes 20 names absent from core DSL: `aesDecrypt`, `aesEncrypt`,
`arrayCat`, `arrayFill`, `arrayLength`, `compress`, `decr`, `desDecrypt`,
`desEncrypt`, `encode`, `enumType`, `incr`, `oid`, `only`, `password`, `rowid`,
`sha1`, `sha2`, `uncompress`, `uncompressedLength`. An alias sharing a name with core
DSL still needs its own owner/signature binding and semantic checks.

### E04 vendor binary-string source adaptation

Nine MySQLDSL and MariaDBDSL operations pass byte sequences through the
database. Their pinned Java APIs also declare 33 convenience overloads with
`String` or `Field<String>` operands. The counts below include both source
owners, preserve each full identity, and exclude generic `Field<T>` and
explicit `byte[]` overloads already covered by the binary ABI.

| Source name | Java string overloads | Korda result SQL identity |
| --- | ---: | --- |
| aesEncrypt, aesDecrypt | 3 each | binary |
| compress, uncompress | 3 each | binary |
| encode, decode | 3 each | binary |
| desEncrypt, desDecrypt | 6 each | binary |
| uncompressedLength | 3 | int32 |

Map each listed source signature to its corresponding existing Korda binary
method, preserving the order, arity and raw-value versus field roles. Public
C# operands for these signatures are `byte[]` or `Field<byte[]>` (with the
declared nullable variants). Raw arrays take one defensive capture at the
original source argument. Field operands retain their SQL binary identity and
frozen values. The result has the SQL identity in the table, with the native
NULL rule for that operation and operand set. Two source rows may share a
C# method identity and fixture while remaining distinct entries in the
denominator.

For textual plaintext or a human-readable key the caller performs its chosen
encoding explicitly before construction, or supplies a binary SQL expression
with a separately declared conversion. The binary API never guesses the
connection character set. A caller can round-trip arbitrary ciphertext and
compressed payloads, including embedded zeroes and invalid UTF-8. The
`sha1`, `sha2` and `password` source text overloads remain distinct.
They return ASCII digest text. A declared binary digest form reads the ASCII
bytes with an explicit SQL binary result conversion.

Use a payload containing `00 FF` and a nonempty binary key. Require exact
recovery through compression/decompression and each supported encode/decode
or encrypt/decrypt pair. Verify binary length, SQL NULL versus empty binary,
and the defensive copy by mutating the caller's input after statement
construction. Preserve the checked server version and mode for AES, the
compression capability and applicable legacy method availability. Unsupported
profiles report KORM-DIALECT-001 before dispatch. Compiler and driver acceptance
still requires the ordered binds and actual binary result reader.
[MySQL encryption and compression functions](https://dev.mysql.com/doc/refman/8.4/en/encryption-functions.html),
[MariaDB AES_ENCRYPT](https://mariadb.com/docs/server/reference/sql-functions/secondary-functions/encryption-hashing-and-compression-functions/aes_encrypt)
and [MariaDB COMPRESS](https://mariadb.com/docs/server/reference/sql-functions/secondary-functions/encryption-hashing-and-compression-functions/compress).

## Appendix D. Complete additional renderer-candidate index

The fixed `impl` directory contains 505 files declaring an
`accept(Context<...>)` method, including nested declarations. Of these, 332 share
a name with an Appendix B QOM interface and are reconciled by section 8. The
following **173 additional files** are all assigned below. This is an audited
source-file index, not a count of independent renderers or SQL features.

A00 entries are shared infrastructure or markers. Every other language entry
belongs to its named semantic family; abstract classes are inherited rules,
not extra public syntax. The X01 custom callbacks and X03 parser entries retain
their explicit boundary. ParserImpl contains a nested query-part implementation;
AbstractContext contains a nested no-op scope marker. Neither observation makes
its enclosing service a pure SQL function. Interpreter.accept(Query) and
package-info's functional-consumer accept methods are deliberately outside this
Context-typed renderer search. [Implementation source directory][j-impl]

| Family / required disposition | Implementation file basenames |
| --- | --- |
| A00 shared renderer infrastructure | `AbstractContext`, `AbstractDelegateField`, `AbstractDelegatingQuery`, `AbstractField`, `AbstractFunction`, `AbstractQueryPartMap`, `AbstractTransformable`, `FieldProxy`, `FieldsImpl`, `NoAutoAlias`, `ParenthesisedField`, `QueryPartCollectionView`, `QueryPartMapView`, `ScopeMarker`, `TupleImpl2`, `WrappedList` |
| A01 identity and metadata | `Alias`, `AsteriskImpl`, `CatalogImpl`, `CharacterSetImpl`, `CollationImpl`, `KeywordImpl`, `LazyCatalog`, `LazyName`, `LazySchema`, `NoField`, `QualifiedAsteriskImpl`, `QualifiedAsteriskProxy`, `QualifiedImpl`, `QualifiedName`, `SchemaImpl`, `TableFieldImpl`, `TableImpl`, `UnqualifiedName` |
| A02 bind/literal values | `AbstractParam`, `ConvertedVal`, `LazyVal`, `Val` |
| A04 Boolean construction | `ConditionProviderImpl`, `FalseCondition`, `NoCondition`, `NullCondition`, `TrueCondition` |
| A05 comparison/quantification | `AbstractInList`, `BetweenCondition`, `MapCondition`, `QuantifiedSelectImpl`, `RecordCondition` |
| A07 CASE | `AbstractCaseSimple` |
| E00 aggregate mechanics | `AbstractAggregateFunction` |
| E01 numeric expression | `Expression` |
| E03 text operations | `LTrim`, `MD5`, `RegexpReplace`, `RTrim` |
| E05 temporal operations | `DateDiff`, `DateOrTime`, `TruncDate` |
| E10 window function mechanics | `AbstractLeadLag` |
| E11/Q03 array sources | `ArrayOfValues`, `ArrayTable`, `ArrayTableEmulation` |
| E12 SQL lambdas | `LambdaImpl1` |
| E13 JSON operations/options | `JSONConcat`, `JSONEntryImpl`, `JSONExists`, `JSONFromText`, `JSONNull`, `JSONReturning`, `NoJSONEntry` |
| E14 XML operations/options | `XMLAttributesImpl`, `Xmlconcat`, `Xmlpi`, `Xmlserialize` |
| E15/R01 routine SQL/metadata boundary | `AbstractRoutine` |
| Q01 SELECT and count query shape | `AliasedSelect`, `FetchCount`, `SelectQueryImpl` |
| Q02 empty join sentinel | `NoTableJoin` |
| Q03 relation construction | `FunctionTable`, `NoTable` |
| Q04 scalar projection helper | `ProjectSingleScalarSubquery` |
| Q05 WITH/CTE grammar | `CommonTableExpressionImpl`, `CommonTableExpressionList`, `DerivedColumnListImpl`, `TopLevelCte`, `WithImpl` |
| Q07 window specifications | `WindowDefinitionImpl`, `WindowSpecificationImpl` |
| Q09 order and pagination | `Limit`, `SortFieldImpl` |
| Q10 locking | `ForLock` |
| N01 rows and row predicates | `AbstractRow`, `AbstractRowAsField`, `EmbeddableTableField`, `RowBetweenCondition`, `RowCondition`, `RowInCondition`, `RowIsDistinctFrom`, `RowSubqueryCondition` |
| N02 JSON_TABLE | `JSONTable` |
| N03 XMLTABLE | `XMLTable` |
| N04 declared SQL types | `AbstractDataType`, `DomainImpl`, `QualifiedRecordConstant`, `SequenceImpl`, `TypeImpl`, `UDTFieldImpl`, `UDTImpl`, `UDTPathFieldImpl` |
| M01 INSERT grammar | `FieldMapsForInsert`, `InsertQueryImpl` |
| M02 UPDATE grammar | `FieldMapForUpdate`, `UpdateQueryImpl` |
| M03 DELETE grammar | `DeleteQueryImpl` |
| M04 MERGE grammar | `MergeImpl`, `MergeUpsert` |
| M01/M02/M05 DML/query adapters | `AbstractDMLQueryAsResultQuery`, `AbstractStoreQuery` |
| M06 statement collection | `QueriesImpl` |
| D01 table DDL | `AlterTableImpl`, `CreateTableImpl`, `DropTableImpl`, `TruncateImpl` |
| D02 schema/database DDL | `AlterDatabaseImpl`, `AlterSchemaImpl`, `CreateDatabaseImpl`, `CreateSchemaImpl`, `DropDatabaseImpl`, `DropSchemaImpl` |
| D03 domain/type DDL | `AlterDomainImpl`, `AlterTypeImpl`, `CreateDomainImpl`, `CreateTypeImpl`, `DropDomainImpl`, `DropTypeImpl` |
| D04 index DDL | `AlterIndexImpl`, `CreateIndexImpl`, `DropIndexImpl`, `IndexImpl` |
| D05 view DDL | `AlterViewImpl`, `CreateViewImpl`, `CreateViewWithFieldNameFunctionImpl`, `DropViewImpl` |
| D06 sequence DDL | `AlterSequenceImpl`, `CreateSequenceImpl`, `DropSequenceImpl` |
| D07 constraints/keys | `AbstractConstraint`, `AbstractKey`, `CheckImpl`, `ConstraintImpl` |
| D08 comment DDL | `CommentImpl`, `CommentOnImpl` |
| D09 privileges/principals | `GrantImpl`, `PrivilegeImpl`, `RevokeImpl`, `RoleImpl`, `UserImpl` |
| R01 routine metadata | `PackageImpl`, `ParameterImpl` |
| R03 basic statement blocks | `BlockImpl` |
| X01 declared SQL | `SQLConcatenationImpl`, `SQLCondition`, `SQLField`, `SQLFieldSimple`, `SQLImpl`, `SQLQuery`, `SQLResultQuery`, `SQLTable` |
| X01 custom callback boundary | `CustomCondition`, `CustomField`, `CustomQueryPart` |
| X03 parser boundary | `ParserImpl` |

`CreateViewWithFieldNameFunctionImpl.java` actually declares
`CreateViewImplWithFieldNameFunctionImpl`; resolve the declared symbol rather than
assuming the filename. Its field-name callback is not executed by the compiler:
known output names become structural metadata; an arbitrary application callback
is an unsupported construction. `LazyVal`/LazyName and Custom* likewise do not
permit executing arbitrary lazy suppliers or render callbacks during a build.
Their statically represented metadata or declared-SQL equivalent is a different
registered operation.

The reachability gate also follows inherited accept/accept0 dispatch and helpers
without accept declarations, such as Tools, AbstractWindowFunction, the numbered
Row implementations and statement/model adapters. Each reachable helper edge
records its semantic responsibility or exclusion. The 505-file scan is a second
independent omission check; it never replaces the public-signature reachability
graph or declares unvisited helper code supported.

## Appendix E. Complete no-type source-file boundary

These are the complete no-type filename sets from the two reviewed directories.
A file in this appendix has no actual class/interface/enum/record/annotation type
body after comments are removed. An edition/documentation placeholder is not
available implementation evidence. The family labels identify where the gap is
recorded; they do not assert that every file is a standalone feature or that every
other operation in that family is missing. For example, core SQL arrays remain
required despite unavailable vendor ArrayRecord classes.

### E.1 Public directory: 74 files

| Family / boundary | Filename basenames under `org.jooq` |
| --- | --- |
| N04 collection/record types | `ArrayOrAssociativeArrayRecord`, `ArrayRecord`, `AssociativeArrayRecord` |
| R01 routine definition/call grammar | `CallArgsStep`, `CreateFunctionAsStep`, `CreateFunctionCharacteristicsStep`, `CreateFunctionParametersStep`, `CreateFunctionReturnsStep`, `CreateProcedureAsStep`, `CreateProcedureCharacteristicsStep`, `CreateProcedureParametersStep`, `DropFunctionParametersStep`, `DropProcedureParametersStep` |
| R03 procedural/control grammar | `ContinueWhenStep`, `Declaration`, `ExitWhenStep`, `ForByStep`, `ForInStep`, `IfElseStep`, `IfThenStep`, `Label`, `LoopStep`, `RepeatUntilStep`, `SignalSetStep`, `Variable` |
| D01 trigger metadata/grammar | `CreateTriggerActionStep`, `CreateTriggerEventOfStep`, `CreateTriggerEventOnStep`, `CreateTriggerEventOrStep`, `CreateTriggerEventStep`, `CreateTriggerForStep`, `CreateTriggerReferencingStep`, `CreateTriggerWhenStep`, `DropTriggerOnStep`, `Trigger`, `TriggerEvent`, `TriggerExecution`, `TriggerTime` |
| D02/N04 synonyms/links | `CreateSynonymForStep`, `DropSynonymForStep`, `Link`, `Synonym` |
| Q01 hierarchy grammar | `SelectConnectByAfterStartWithConditionStep`, `SelectConnectByAfterStartWithStep`, `SelectConnectByConditionStep`, `SelectStartWithStep` |
| Q01 document serialization clauses | `SelectForJSONCommonDirectivesStep`, `SelectForJSONStep`, `SelectForXMLCommonDirectivesStep`, `SelectForXMLPathDirectivesStep`, `SelectForXMLRawDirectivesStep`, `SelectForXMLStep` |
| Q02 pivot grammar | `PivotForStep`, `PivotInStep` |
| N04 temporal/version metadata | `Period`, `PeriodSpecification`, `PeriodSpecificationBetweenAndStep`, `PeriodSpecificationFromToStep`, `VersionsBetweenAndStep` |
| X03 parser services | `ParseListener`, `ParseListenerProvider` |
| X04 audit/policy/transform/traversal services | `AuditProvider`, `AuditType`, `ContextPolicyProvider`, `Policy`, `PolicyContext`, `PolicyProvider`, `Replacer`, `Replacers`, `TransformProvider`, `Traverser`, `Traversers` |
| X05 edition marker/non-type file | `Pro`, `package-info` |

### E.2 Implementation directory: 124 files

| Family / boundary | Filename basenames under `org.jooq.impl` |
| --- | --- |
| N04 collection/record types | `ArrayConstant`, `ArrayRecordImpl`, `AssociativeArrayConstant`, `AssociativeArrayRecordImpl` |
| R01 routine definition/call grammar | `Call`, `CreateFunctionImpl`, `CreateProcedureImpl`, `DropFunctionImpl`, `DropProcedureImpl`, `ParameterList` |
| R03 procedural/control grammar | `Assignment`, `Continue`, `DBMS_SQL`, `DeclarationImpl`, `Execute`, `Exit`, `ForImpl`, `Goto`, `IfImpl`, `LabelImpl`, `LabelledStatement`, `LoopImpl`, `Return`, `Signal`, `VariableImpl` |
| D01 trigger metadata/grammar | `CreateTriggerImpl`, `Deleting`, `DropTriggerImpl`, `Inserting`, `TriggerImpl`, `Updating` |
| D02/N04 synonyms/links | `CreateSynonymImpl`, `DropSynonymImpl`, `LinkImpl`, `LinkedTable`, `SynonymImpl` |
| Q01 hierarchy grammar | `ConnectByIsCycle`, `ConnectByIsLeaf`, `ConnectByRoot`, `Level`, `Prior`, `Rownum`, `SysConnectByPath` |
| Q01 document serialization clauses | `ForJSON`, `ForXML` |
| Q02 legacy join/pivot grammar | `Pivot`, `PlusJoin` |
| N04 temporal/version metadata | `FlashbackTable`, `PeriodImpl`, `PeriodRange`, `PeriodSpecificationImpl`, `PeriodTable` |
| E05 style conversion | `ConvertDateTime` |
| E09 vendor collection aggregate | `Collect` |
| E13 vendor JSON helper | `OracleJSONKeys` |
| E14 XML document helper | `Xmldocument` |
| M02/M05 unavailable assignment/relation helpers | `RowAssignment`, `WithTable` |
| X01 custom statement callback boundary | `CustomStatement` |
| X02 Java execution/logging utilities | `SQLExceptionLoggerListener`, `SQLStatement` |
| X03 parser services | `CallbackParseListener`, `DefaultParseListener`, `DefaultParseListenerProvider`, `ParseListeners` |
| X04 audit/policy/transform/traversal services | `AuditGenerator`, `CachingTraverser`, `DefaultAuditProvider`, `DefaultPolicy`, `DefaultPolicyContext`, `DefaultPolicyProvider`, `DefaultTransformProvider`, `Patterns`, `Policies` |
| X05 spatial operations | `StArea`, `StAsBinary`, `StAstext`, `StBoundary`, `StCentroid`, `StContains`, `StCoveredBy`, `StCovers`, `StCrosses`, `StDifference`, `StDimension`, `StDisjoint`, `StDistance`, `StEndPoint`, `StEquals`, `StExteriorRing`, `StGeomFromWKB`, `StGeometryN`, `StGeometryType`, `StGeomfromtext`, `StInteriorRingN`, `StIntersection`, `StIntersects`, `StIsClosed`, `StIsEmpty`, `StIsRing`, `StIsSimple`, `StIsValid`, `StLength`, `StNumGeometries`, `StNumInteriorRings`, `StNumPoints`, `StOverlaps`, `StPerimeter`, `StPointN`, `StSrid`, `StStartPoint`, `StTouches`, `StTransform`, `StUnion`, `StWithin`, `StX`, `StXMax`, `StXMin`, `StY`, `StYMax`, `StYMin`, `StZ`, `StZMax`, `StZMin` |

For `ConvertDateTime`, preserve the QOM.Convert source gap explicitly. A permits
comment and an unrelated same-named Java conversion utility cannot close it.
For the spatial list, retain the original source spelling/casing, including
StAstext/StGeomfromtext. A user-declared native SQL function through E15 can have
a static signature without claiming an implementation of these unavailable
source families. QUALIFY is separately accounted for because it has a visible
entry point and commercial-gated transformation branch, not a blank same-named
file; section 7.2 supplies its independent mandatory lowering.

## Source links

[j-dsl]: https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/DSL.java
[j-ddl]: https://github.com/jOOQ/jOOQ/tree/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq
[j-impl]: https://github.com/jOOQ/jOOQ/tree/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl
[j-qom]: https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/QOM.java
[j-pgext]: https://github.com/jOOQ/jOOQ/tree/3c58109e7ab69772de75e640852935ee7e284177/jOOQ-postgres-extensions/src/main/java/org/jooq/postgres/extensions
[j-select]: https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/SelectQueryImpl.java
[j-aggregate]: https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/AbstractAggregateFunction.java
[j-join]: https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/JoinTable.java
[j-row-subquery]: https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/RowSubqueryCondition.java
[j-multiset]: https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/Multiset.java
[j-derived]: https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/DerivedTable.java
[j-for-lock]: https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/ForLock.java
[j-merge]: https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/MergeImpl.java
[j-json-table]: https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/JSONTable.java
[j-parser]: https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/ParserImpl.java
[j-transform]: https://github.com/jOOQ/jOOQ/blob/3c58109e7ab69772de75e640852935ee7e284177/jOOQ/src/main/java/org/jooq/impl/Transformations.java
[j-spatial]: https://www.jooq.org/doc/3.21/manual/sql-building/column-expressions/spatial-functions/
[sql-qualify]: https://duckdb.org/docs/current/sql/query_syntax/qualify
[sql-window]: https://www.postgresql.org/docs/18/tutorial-window.html
[sql-any-all]: https://www.postgresql.org/docs/18/functions-subquery.html
[pg-select]: https://www.postgresql.org/docs/18/sql-select.html
[pg-merge]: https://www.postgresql.org/docs/18/sql-merge.html
[pg-merge-grammar]: https://github.com/postgres/postgres/blob/REL_18_7/src/backend/parser/gram.y
[mysql-select]: https://dev.mysql.com/doc/refman/8.4/en/select.html
[mysql-derived]: https://dev.mysql.com/doc/refman/8.4/en/derived-tables.html
[maria-subqueries]: https://mariadb.com/docs/server/reference/sql-statements/data-manipulation/selecting-data/subqueries/subquery-limitations
[maria-select]: https://mariadb.com/docs/server/reference/sql-statements/data-manipulation/selecting-data/select
[maria-wait]: https://mariadb.com/docs/server/reference/sql-statements/transactions/wait-and-nowait
[sqlite-json]: https://www.sqlite.org/json1.html
[sqlite-frames]: https://www.sqlite.org/windowfunctions.html
[mysql-frames]: https://dev.mysql.com/doc/refman/8.4/en/window-functions-frames.html
[pg-expressions]: https://www.postgresql.org/docs/18/sql-expressions.html
[mysql-bind]: https://github.com/mysql-net/MySqlConnector/blob/95875a195369f0dd804f63ded2f95da3fed59ec2/src/MySqlConnector/Core/StatementPreparer.cs
[rdg]: https://github.com/dotnet/aspnetcore/blob/1def4cdc07dc10fc267136060e3ef5c1a96d4a99/src/Http/Http.Extensions/gen/Microsoft.AspNetCore.Http.RequestDelegateGenerator/RequestDelegateGenerator.cs
[rdg-symbol]: https://github.com/dotnet/aspnetcore/blob/1def4cdc07dc10fc267136060e3ef5c1a96d4a99/src/Http/Http.Extensions/gen/Microsoft.AspNetCore.Http.RequestDelegateGenerator/StaticRouteHandlerModel/InvocationOperationExtensions.cs
[cs-rewriter]: https://github.com/Sergio0694/ComputeSharp/blob/9a7c9e0c755bf68447f7293e5729547750fe6be3/src/ComputeSharp.SourceGeneration.Hlsl/SyntaxRewriters/ShaderSourceRewriter.cs
[cs-mapping]: https://github.com/Sergio0694/ComputeSharp/blob/9a7c9e0c755bf68447f7293e5729547750fe6be3/src/ComputeSharp.SourceGeneration.Hlsl/Mappings/HlslKnownMethods.cs
