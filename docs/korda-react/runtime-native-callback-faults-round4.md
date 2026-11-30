# Actual managed callback faults through the typed native boundary

Status: eleventh clean-environment technical increment, 2026-11-30. Four prepared
scenarios pass through the frozen [typed original-package subscription route](runtime-native-subscription-round4.md).
This is finite research evidence on Linux x64; complete research acceptance and
product implementation remain open. All 75 Plan tasks remain planned candidates
without implementation authority.

## 1. Result and evidence domains

An actual C# callback now fails inside original Zustand dispatch after retaining
its earlier field writes. The same registration can fail again or recover after
its denominator changes. Releasing one subscription removes only that handle;
another listener continues. A real generated release also succeeds inside host
JavaScript finally while the original managed error reaches the outer host catch.

Each ordinary/compact format executes four fresh processes, 36 top-level schedule
records, 37 elementary actions, **25 managed roots plus nine callback bodies = 34
actual managed-body invocations**. Five updates throw the expected managed error.
All 57 foreign-boundary entries per format leave in stack order: nine ForeignEntry
and 48 ForeignCall entries. Each observed host boundary has zero active segments.
The observed behavior requires no change to the Producer, Verifier, consumer,
runtime, binding assembly, native headers, provider or public contracts.

| Lane | What actually executes | What the comparison establishes |
| --- | --- | --- |
| Original npm reference | Four Node processes call the exact frozen provider's subscribe, setState and returned off with separate hand-authored reference callbacks. | Original dispatch order, effects before a reference sentinel, release behavior and subsequent updates. The sentinel is not a CLR exception. |
| Same-PE CLR reference | Four CLR processes directly invoke nominal StateListener delegates targeting the one fixed fixture PE. | Nine callback results, five real arithmetic exceptions and observable CLR catch-to-catch identity. The external facade, Install and Release are never called. |
| Generated target | Eight Node processes install actual public-C03-derived static modules and invoke their managed roots; the original provider invokes generated callback bodies. | The combined finite behavior, actual managed errors, boundary cleanup and explicit per-handle roots. No hand-authored reference callback is loaded. |

The host initiates setState. This is not a managed-origin native call that returns
through a managed catch. There is no managed try/catch/finally region in this
fixture, no arbitrary native thrown-value transport, no forced GC and no claim
about error identity before the first host observation.

## 2. Fixed source, physical PE and public IR

The fixture is compiled **once**, directly with the installed SDK 11.0.100 Roslyn
csc, C# 15, the 176 installed net11 reference assemblies and the frozen generated
binding PE. There is no MSBuild, restore, NuGet retrieval or Producer source build
in this increment. Two separate auxiliary compilations build the CLR harness and
metadata-only reader; all three compilations exit 0 without warnings or errors.

The complete fixture source is:

```csharp
#nullable enable
using System.Runtime.CompilerServices;
using Korda.InteropRebuild01.Generated;

namespace Korda.InteropForeignException01;

// Prepared source only. The native declarations remain those in the existing
// generated binding PE. No replacement implementation is supplied here.
public static class FaultCallbacks
{
    public static int Numerator, Denominator, Attempts, Completed, Healthy, Trace, Result;
    private static Unsubscribe? offA, offB;

    // Invoke once in a fresh process/runtime, before creating any subscription.
    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int Reset(int unused)
    {
        Numerator = 0;
        Denominator = 1;
        Attempts = 0;
        Completed = 0;
        Healthy = 0;
        Trace = 0;
        Result = 777;
        offA = null;
        offB = null;
        return 0;
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int SetNumerator(int value)
    {
        Numerator = value;
        return Numerator;
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int SetDenominator(int value)
    {
        Denominator = value;
        return Denominator;
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int InstallA(int unused)
    {
        offA = NativeProvider.subscribe(new StateListener(ObserveA));
        return Attempts;
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int InstallB(int unused)
    {
        offB = NativeProvider.subscribe(new StateListener(ObserveB));
        return Healthy;
    }

    // Numerator and Denominator are runtime fields. This is signed IL div,
    // including its MinValue / -1 overflow, not a checked arithmetic extension.
    // The nominal state parameters are deliberately not dereferenced.
    [MethodImpl(MethodImplOptions.NoInlining)]
    public static void ObserveA(View_DemoState state, View_DemoState previous)
    {
        Attempts = unchecked(Attempts + 1);
        Trace = unchecked(Trace * 10 + 1);
        Result = Numerator / Denominator;
        Completed = unchecked(Completed + 1);
        Trace = unchecked(Trace * 10 + 2);
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static void ObserveB(View_DemoState state, View_DemoState previous)
    {
        Healthy = unchecked(Healthy + 1);
        Trace = unchecked(Trace * 10 + 3);
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int ReleaseA(int unused)
    {
        offA!();
        offA = null;
        return Attempts;
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int ReleaseB(int unused)
    {
        offB!();
        offB = null;
        return Healthy;
    }
}
```

The fixed PE is `ForeignExceptionFixture.dll`, SHA-256
`ca65e5a2aac5ade4996bcf44e05fa4ac441bacf837a8f0d1ffdf787eec0a1c7b`,
MVID `c0245d46-4b50-4ff8-9b3b-730590cfa82e`. Its source SHA-256 is
`d8918e4f0a3ec4752e54652b1dd76e0e37fbb37671a1487de42b7e507c5bb594`.
The actual load scope is `interop-rebuild-01`, assembly version `0.0.0.0`,
empty culture/public-key token and module name `ForeignExceptionFixture.dll`.

An independent physical PE reader verifies all nine MethodDefs and their actual
IL. ObserveA is MethodDef `0x06000006`. Its arithmetic operands come from mutable
static fields; the divisor cannot be replaced with a compile-time answer.

| Actual ObserveA IL offset | Operation and retained ordering |
| --- | --- |
| 7 | Store incremented Attempts. |
| 22 | Store Trace ending in 1. |
| 27, 32 | Load Numerator and Denominator. |
| 37 | Execute signed Int32 div. |
| 38 | Store Result only after successful division. |
| 50 | Store incremented Completed only after successful division. |
| 65 | Store Trace ending in 2 only after successful division. |

ObserveA has no call, newobj, explicit throw or EH clause. The type has no .cctor.
Both Install methods contain actual ldftn, the nominal StateListener constructor
and the generated subscribe MemberRef. The importer consumes those actual
instructions under the existing finite delegate/native profile.

Fresh import, independent verification and Babel emission each exit 0. The
accepted artifact contains three modules, seven Int32(Int32) roots, nine managed
bodies and nine fields. GeneratedBindings supplies six demanded bodyless
declarations; CoreLib contains only the exact partial declarations already
described by the subscription profile. Bodyless declarations are not counted as
managed-body execution.

ObserveA's public C03 RegionBody contains 111 expression records, 26 statements
and 19 importer temporaries. BinaryExpression NodeId 72 is Divide, Int32 TypeId 3,
Checked Unchecked, Effects Read|Throw, with no user operator or lifting. OriginId
102 joins the fixed PE hash, MethodDef `0x06000006` and IL offset 37. These numeric
IDs belong to this module/body artifact and have no cross-module meaning. The
existing finite runtime i32Divide implements both zero-divisor and MinValue/-1
exceptions; Babel emits a static call to that helper within the actual generated
body. There is no interpreter or fixture-result table.

The incoming callback still uses nominal state views and the declared listener
ABI. The two state parameters are intentionally unused by ObserveA/B. This
experiment does not validate state property contents or execute generated state
accessors. The outgoing release retains the exact nominal Unsubscribe Invoke
route and drops the original off function's incidental Boolean return according
to its declared void contract.

## 3. Same-PE arithmetic reference

The separately compiled CLR harness loads that exact fixture PE and the unchanged
GeneratedBindings PE, verified through actual resolved load paths. It creates
real nominal delegates and passes null for both unused state parameters. No
reflection invocation wrapper, facade implementation or replacement callback body
is installed. Its complete source is:

```csharp
#nullable enable
using System;
using System.Collections.Generic;
using System.Text.Json;
using Korda.InteropForeignException01;
using Korda.InteropRebuild01.Generated;

// A separately compiled CLR-only reference harness. It must reference the SAME
// FaultCallbacks PE later imported by the producer, not compile that source again.
// It never calls InstallA/B or ReleaseA/B and never implements an InternalCall.
public static class ClrDirectReference
{
    public static int Main(string[] args)
    {
        if (args.Length != 1) throw new ArgumentException("F01, F02, F03 or F04 required");
        string scenario = args[0];
        var rows = new List<object>();
        var errors = new List<Exception>();
        FaultCallbacks.Reset(0);
        FaultCallbacks.SetNumerator(scenario == "F02" ? int.MinValue : 7);
        FaultCallbacks.SetDenominator(scenario == "F02" ? -1 : 0);
        var a = new StateListener(FaultCallbacks.ObserveA);
        var b = new StateListener(FaultCallbacks.ObserveB);

        object? DescribeInner(Exception? error) => error is null ? null : new
        {
            type = error.GetType().FullName,
            message = error.Message,
            hresult = error.HResult,
            inner = DescribeInner(error.InnerException)
        };

        void Run(string name, StateListener callback)
        {
            Exception? first = null;
            Exception? final = null;
            try
            {
                try { callback(null!, null!); }
                catch (Exception error) { first = error; throw; }
            }
            catch (Exception error) { final = error; }
            int? errorId = null;
            if (final is not null)
            {
                int index = errors.FindIndex(error => ReferenceEquals(error, final));
                if (index < 0) { index = errors.Count; errors.Add(final); }
                errorId = index + 1;
            }
            rows.Add(new
            {
                name,
                error = final is null ? null : new
                {
                    type = final.GetType().FullName,
                    message = final.Message,
                    hresult = final.HResult,
                    inner = DescribeInner(final.InnerException),
                    id = errorId,
                    sameInnerOuter = ReferenceEquals(first, final)
                },
                fields = new[] { FaultCallbacks.Attempts, FaultCallbacks.Completed,
                    FaultCallbacks.Healthy, FaultCallbacks.Trace, FaultCallbacks.Result }
            });
        }

        switch (scenario)
        {
            case "F01": Run("A1", a); Run("A2", a); break;
            case "F02":
                Run("A1", a);
                FaultCallbacks.SetDenominator(1);
                Run("A2", a);
                break;
            case "F03": Run("A1", a); Run("B1-after-separate-host-release", b); break;
            case "F04": Run("B1", b); Run("A1", a); Run("B2-after-separate-host-release", b); break;
            default: throw new ArgumentException("Unknown scenario");
        }
        Console.WriteLine(JsonSerializer.Serialize(new
        {
            lane = "same-PE CLR callback body reference only",
            scenario,
            fixtureAssembly = typeof(FaultCallbacks).Assembly.Location,
            bindingAssembly = typeof(StateListener).Assembly.Location,
            rows,
            nativeFacadeCalls = 0,
            subscriptionOwnershipClaims = false,
            providerDispatchOrderClaims = false
        }));
        return 0;
    }
}
```

The harness's labels mentioning a separate host release describe correspondence
with a native/generated schedule; they are not CLR release execution. The four
runs observe nine direct callback results and five real exceptions. Its executed
control flow also calls Reset four times, SetNumerator four times and
SetDenominator five times: 22 fixture-method calls in that separate CLR lane.
Only the nine callback rows are explicitly observed; there is no profiler count.

| Actual CLR and generated descriptor | Type | Message | HResult | Inner |
| --- | --- | --- | --- | --- |
| Four zero-divisor throws per generated format | System.DivideByZeroException | Attempted to divide by zero. | -2147352558 | null |
| One MinValue/-1 throw per generated format | System.OverflowException | Arithmetic operation resulted in an overflow. | -2146233066 | null |

All five full generated descriptors match the actual CLR descriptors in this
pinned environment, including these observed messages. This does not establish
universal localized-message equality or CLR/JS stack-string equality. Managed
stack strings are not part of this runner's recorded descriptor. F01's two throws
are distinct objects in each independently observed runtime; each throw preserves
its own reference between that runtime's two host catches. No reference is
compared across CLR and JavaScript.

## 4. Complete schedules and actual observations

Every case starts a fresh process and fresh store at count 0, label zero. Updates
1, 2 and 3 use fresh partial objects with labels one, two and three respectively.
Vectors below are [Attempts, Completed, Healthy, Trace, Result]. H is the active
subscription count; every live handle has two explicitly recorded strong roots.
Every table row has zero active foreign segments after the action. The values
match the prepared manual vectors, the original-package reference and both static
formats. Native handle slots are reference bookkeeping, not measured generated
roots or an inspection of Zustand's private Set.

Each Int32 root receives the displayed argument; Reset, Install and Release take
0 where the argument is otherwise unused. Update returns undefined on success.
DZ and OV denote the complete descriptors in section 3.

### F01: repeated-divide-zero-release

| Step | Actual action | Completion | Field vector | H |
| --- | --- | --- | --- | --- |
| 1 | Reset(0) | 0 | `[0, 0, 0, 0, 777]` | 0 |
| 2 | SetNumerator(7) | 7 | `[0, 0, 0, 0, 777]` | 0 |
| 3 | SetDenominator(0) | 0 | `[0, 0, 0, 0, 777]` | 0 |
| 4 | InstallA(0) | 0 | `[0, 0, 0, 0, 777]` | 1 |
| 5 | setState(1, one) | throw DZ | `[1, 0, 0, 1, 777]` | 1 |
| 6 | setState(2, two) | throw DZ | `[2, 0, 0, 11, 777]` | 1 |
| 7 | ReleaseA(0) | 2 | `[2, 0, 0, 11, 777]` | 0 |
| 8 | setState(3, three) | undefined | `[2, 0, 0, 11, 777]` | 0 |

### F02: signed-divide-overflow-and-recovery

| Step | Actual action | Completion | Field vector | H |
| --- | --- | --- | --- | --- |
| 1 | Reset(0) | 0 | `[0, 0, 0, 0, 777]` | 0 |
| 2 | SetNumerator(-2147483648) | -2147483648 | `[0, 0, 0, 0, 777]` | 0 |
| 3 | SetDenominator(-1) | -1 | `[0, 0, 0, 0, 777]` | 0 |
| 4 | InstallA(0) | 0 | `[0, 0, 0, 0, 777]` | 1 |
| 5 | setState(1, one) | throw OV | `[1, 0, 0, 1, 777]` | 1 |
| 6 | SetDenominator(1) | 1 | `[1, 0, 0, 1, 777]` | 1 |
| 7 | setState(2, two) | undefined | `[2, 1, 0, 112, -2147483648]` | 1 |
| 8 | ReleaseA(0) | 2 | `[2, 1, 0, 112, -2147483648]` | 0 |
| 9 | setState(3, three) | undefined | `[2, 1, 0, 112, -2147483648]` | 0 |

### F03: faulting-first-listener-survivor

| Step | Actual action | Completion | Field vector | H |
| --- | --- | --- | --- | --- |
| 1 | Reset(0) | 0 | `[0, 0, 0, 0, 777]` | 0 |
| 2 | SetNumerator(7) | 7 | `[0, 0, 0, 0, 777]` | 0 |
| 3 | SetDenominator(0) | 0 | `[0, 0, 0, 0, 777]` | 0 |
| 4 | InstallA(0) | 0 | `[0, 0, 0, 0, 777]` | 1 |
| 5 | InstallB(0) | 0 | `[0, 0, 0, 0, 777]` | 2 |
| 6 | setState(1, one) | throw DZ | `[1, 0, 0, 1, 777]` | 2 |
| 7 | ReleaseA(0) | 1 | `[1, 0, 0, 1, 777]` | 1 |
| 8 | setState(2, two) | undefined | `[1, 0, 1, 13, 777]` | 1 |
| 9 | ReleaseB(0) | 1 | `[1, 0, 1, 13, 777]` | 0 |
| 10 | setState(3, three) | undefined | `[1, 0, 1, 13, 777]` | 0 |

### F04: healthy-first-listener-and-host-finally-release

| Step | Actual action | Completion | Field vector | H |
| --- | --- | --- | --- | --- |
| 1 | Reset(0) | 0 | `[0, 0, 0, 0, 777]` | 0 |
| 2 | SetNumerator(7) | 7 | `[0, 0, 0, 0, 777]` | 0 |
| 3 | SetDenominator(0) | 0 | `[0, 0, 0, 0, 777]` | 0 |
| 4 | InstallB(0) | 0 | `[0, 0, 0, 0, 777]` | 1 |
| 5 | InstallA(0) | 0 | `[0, 0, 0, 0, 777]` | 2 |
| 6 | setState(1, one); finally ReleaseA(0) | throw DZ | `[1, 0, 1, 31, 777]` | 1 |
| 7 | setState(2, two) | undefined | `[1, 0, 2, 313, 777]` | 1 |
| 8 | ReleaseB(0) | 2 | `[1, 0, 2, 313, 777]` | 0 |
| 9 | setState(3, three) | undefined | `[1, 0, 2, 313, 777]` | 0 |

F01 demonstrates two actual faults from the same still-active registration,
then no callback after its own release. F02 changes the denominator to 1 and the
same registration succeeds without replacement. The writes to Attempts and Trace
made before the earlier fault remain; Result and Completed did not execute before recovery.

F03 registers A before B. The first A failure prevents B from running during that
original Set traversal. After releasing A, B runs on the next update. F04 reverses
the registration order: B's earlier effects remain when A fails, and the actual
host finally releases A before the outer catch. A later update reaches B alone.
The native reference supplies an actual ordered callback log. Generated execution
supplies per-update body counts, typed field observations and actual original
provider execution; the deterministic C03 body effects and Trace distinguish the
finite order. It does not supply a general per-instruction callback trace.

### F04's separate elementary actions and error relay

F04 step 6 is one top-level record containing two elementary invocations: the
original setState call and an actual generated ReleaseA call. They have separate
body/helper/native deltas. Its observed host event order and ownership are:

| Host event | Fields | Active handles / declared roots | Actual pending-error relationship |
| --- | --- | --- | --- |
| inner-catch | [1, 0, 1, 31, 777] | 2 / 4 | Retain the original caught ManagedError and rethrow that same value. |
| finally-enter | [1, 0, 1, 31, 777] | 2 / 4 | The original error remains pending; foreign segments are already zero. |
| release-return | [1, 0, 1, 31, 777] | 1 / 2 | Generated ReleaseA returns 1 after the original off succeeds. |
| finally-exit | [1, 0, 1, 31, 777] | 1 / 2 | No replacement error was thrown by release. |
| outer-catch | [1, 0, 1, 31, 777] | 1 / 2 | Actual reference equality with the inner catch is true. |

The runner retains actual caught references until its identity comparisons finish.
Serializing an error description does not create the rethrown value. Its real JS
finally also preserves normal replacement semantics if release unexpectedly
throws; the saved run observes no such replacement. A local ID is assigned by
actual reference equality and is not an identity shared across processes.

The five host points establish observable relay identity across this successful
release. They cannot exclude cloning before the first host catch or prove the
identity of an object at i32Divide's internal creation point. No observer was
added inside that frozen helper. Source inspection and host identity observations
remain different evidence.

### Nine callbacks and eight observable CLR group endpoints

The CLR harness records every direct callback's fields. The generated host reads
fields after each complete update, and at catch/finally points, rather than
between callbacks inside original dispatch. Eight updates invoke callbacks; F04's
first update invokes B and then A. Thus eight generated group endpoints compare
with the corresponding last CLR row, while all nine actual callback-body counts
remain separately checked. F04's intermediate CLR B-only fields are not claimed
as an independently observed generated intermediate state.

## 5. Boundary cleanup, roots and exact counts

The existing runtime records boundary enter, throw and leave independently of
managed method-body counters. Its structured cleanup leaves a segment even when
the generated callback raises. Each throw event here is a managed ForeignEntry
throw. The already-completed validation/view helper calls do not acquire a new
fault. Root release and bodyless Unsubscribe.Invoke each push a managed frame,
so the release ForeignCall observes managedDepth 2; subscribe observes 1 and the
host-origin callback entry and its conversion helpers observe 0.

The original preparation text had described release depth as 1. Reading the
actual previous successful trace and frozen runtime corrected it to 2 **before
any new generated execution**. The original preparation remains preserved. This
was an accounting correction, not a target failure, and it changed no fixture,
operation or expected field vector. The CLR v2 preparation similarly adds full
message/recursive-inner descriptions without recompiling the fixture source twice.

Each handle's rooted event is joined to its actual release by subscription and
handle identity. A callback fault does not implicitly unsubscribe or clear either
root. After each elementary call, the complete active-handle set matches the
installed-but-not-yet-released handles. Each off clears only its own record after
returning successfully; all handles are gone at each case's end. This is explicit
runtime bookkeeping plus later native behavior, not evidence of garbage collection
or absence of leaks in every closure/cycle.

| Actual generated count, separately for each format | F01 | F02 | F03 | F04 | Total |
| --- | --- | --- | --- | --- | --- |
| Top-level records | 8 | 9 | 10 | 9 | 36 |
| Elementary invocations | 8 | 9 | 10 | 10 | 37 |
| Managed roots | 5 | 6 | 7 | 7 | 25 |
| Callback bodies | 2 | 2 | 2 | 3 | 9 |
| All managed-body calls | 7 | 8 | 9 | 10 | 34 |
| Original setState calls | 3 | 3 | 3 | 3 | 12 |
| Original subscribe calls | 1 | 1 | 2 | 2 | 6 |
| Original returned off calls | 1 | 1 | 2 | 2 | 6 |
| Managed arithmetic faults | 2 | 1 | 1 | 1 | 5 |
| ForeignEntry entries | 2 | 2 | 2 | 3 | 9 |
| ForeignCall entries | 10 | 10 | 12 | 16 | 48 |
| Typed public-static reads | 60 | 55 | 60 | 70 | 245 |

Runtime-helper counters are separate: state.validate 18, state.get-or-create-view
18 and native.returned.invoke 6, giving 42 helper calls per format. ForeignCall
counts additionally include the six original subscribe calls, giving 48. Neither
helper calls, bodyless Invoke dispatch nor static field reads inflate the 34
managed-body count. Closed method-context counts independently agree with those
actual body invocations.

The 245 field reads arise from 36 top-level observations plus 13 catch/finally
observations, five fields each. F04's nested update/release deltas overlap its
top-level record; total counters use the initial/final runtime snapshots instead
of summing overlapping records. The two formats repeat four definitions; they do
not create eight different test definitions or new BCL member credit.

## 6. Identity, loading and review

The public declarations remain aggregate 0.4.0, C03 wire 0.2 and C07/C10 wire 0.3.
The private profile remains interop-01-subscribe-i32. The original TS6/C07 binding
extraction is reused without replay or new coverage credit; TS7 executes zero
times. Exact shared components are unchanged:

| Input or publication | SHA-256 |
| --- | --- |
| Contracts assembly | `7d0009720220cb14860aa0a53a1a05526918bbe2c54676f18d4f6f9602be64bc` |
| Producer assembly | `9d781f06628f548a4983c254dcb8e3558975026e04e36323e2c1049b80d23255` |
| Protocol assembly | `afdc229f098d86682fef098eff0c72d16e2cab9122e0589fb04a53d41c995e27` |
| Verifier assembly | `a3693f102c48f09461b128f64287be1b13b259033e0170f7bee19bee95a7e9f9` |
| Consumer source | `9174a65a3d8effba342635395f7c8432815d2bbec6cc41a4c679bc17682d7d5d` |
| Runtime template | `9803b9c33decdf1e89a9c14ca4ddc4c794ff229bd5842cc2bffb4bc20cd2c728` |
| Generated binding PE | `a2e5f46bcb8f54ef67d2c4a5e44f655e5582f7d53b1e525338fe0bbbb171a6a5` |
| C06 header | `0a9b4cd69d74d2bd9e1d128816d212408942472fa34fb21d381c0084c0985df0` |
| Original provider module | `1776bced1388361ac40a555b302e5df802f0570dd74d1b6930b39fee5be1eb36` |
| Prepared four schedules | `d2285a23dafb7a70e7786ea6ecd396b5845538e05dea57ed4473758b9ca14387` |
| Accepted C03 | `0d505a6f3f33efe609e8d12bb89a4ae14ac8d38ffadb7957cb704bb9b4c58573` |
| Matching proof | `c4bdf6ad5580623baa73619e9650d7503645adf04ce07e42c7a4bb164b53a168` |
| Actual manifest | `57ac5c1a03e35f33ff2cd2c10665ce2109602e047eec2e8d54167f1444f1e190` |

- Ordinary recipe: `9323b1a133de7b9beebb4e9d7c6a8f1093e5f98a59712c5dd3bd050815e8f652`.
- Compact recipe: `40f11f14a34a6991a825770d8a0e6fd2a5328b1e080068eb4cc04c5fa243280e`.
- Runtime recipe: `57d7b2ac7dfeabbb30078fb7760c62976d5777565b7cedcc2c712686e38ceb1a`.

These three recipe fingerprints equal the final subscription publication because
the compiler, installed Babel inventory, runtime and native inputs are unchanged.
They do not identify the new fixture's input bytes. The new canonical/proof,
module descriptors, physical revision and generated source hashes bind the new
publication separately. All fifteen proof roles are checked against the exact
existing source/DLL paths and bytes before emission is trusted.

The loader records nine actual modules per target process: runner, runtime,
identity helper, three generated modules and the original provider/vanilla/
middleware modules. All 72 target load observations have returned-source hashes
equal to current disk bytes. The one emitter process records 13 loads: twelve
returned-source matches and one CommonJS disk-only observation. That last record
is not described as returned-source equality. The actual manifest includes eleven
Babel/dependency packages, 165 files and five native/header inventory files.

Generated code and the host import the exact same provider file URL, with no
cache query or second store. The runner explicitly checks subscribe ===
store.subscribe. It calls the original store.setState and contains no replacement
assignment or monkeypatch; a before/after setState reference-equality assertion
is not separately recorded by this generated runner. The reference callback and
sentinel module are absent from every generated load set.

| Completed evidence | Scope | SHA-256 |
| --- | --- | --- |
| Baseline pre-execution seal | 228 inputs before execution | `855664d9eda4412c26e2c260796a0ead31a08f2be8c2c690e679c0aaebbb94d9` |
| Actual native and CLR baseline | 12 successful command stages; fixed fixture compiled once | `4cf7c7330b9bfc5f3dfff1840e02468db7cabeb3eaaa9e91c5eb33db48164383` |
| Baseline final seal | 65 artifact records, inputs unchanged | `966046fbb97d0f96ad6a3bc1a1232f44c7909854391158a1e5d9609b7487b1bd` |
| Independent baseline review | 926 read/recompute assertions; zero target calls | `d340d66ed5d118d543790405a27b0cbf4f849eade8f6db91dfa1989ece1fd4e9` |
| Root actual pipeline | Import, verification and emission; 530 inputs unchanged | `f8b7ea019637e8790dca552a0bd4b82825d94cb4df629e12430bf35e47fb6a3d` |
| Root actual target execution | Eight fresh processes; 545 inputs unchanged | `20c3cd80ed599381c06972cbedcf604ed615b8b773cc925667ff264b7b7e12d0` |
| Root independent comparison | 2202 read/recompute assertions; 588 inputs unchanged | `9754d3e5a5ff2a86a603f61af2712f33f7e6e8ed78170371f37370b5fd9b5ee8` |
| Independent source/artifact review | 8101 read/recompute checks; 589 inputs unchanged; zero target calls | `64d5ac8b142153674448bfd5631fc0bea047148bc4b7c26c93d7f86383c00fdb` |
| Independent generated-outcome review | 7717 assertions; 605 read assets unchanged; zero target calls | `e2e557ba9d82166cc28970b5f3c20006a8a19b1b5a9016adcf248a2e7c2d5ce4` |

The root independently round-trips canonical bytes, reconstructs module/catalog
hashes and all three recipes, verifies proof artifacts and actual generated
descriptors, and compares the complete saved schedules and event stacks. Runner
exit 0 means the observations and integrity checks completed; the separate root
comparison establishes these target expectations. A failed/missing report keeps
its execution count explicit or unknown rather than being silently counted zero.
Read-only reviews and source checks do not add target invocations.

The separate source/artifact reader directly reconstructs the physical PE's
MethodDef, IL and MVID and joins Divide NodeId 72 to OriginId 102 and IL offset 37.
The separate outcome reader independently checks public identity/content hashes,
all observed field/error/ownership results and each format's complete 131-event
sequence. It first derives helper order from source and cases, then checks the
separately prepared expectation index, whose author had not read generated output.
All actual target processes use Node v24.22.3.

One reviewer initially assumed the emitted runtime was a literal template
substitution; the actual frozen consumer parses and prints it with Babel. The
reviewer corrected that check to verify the recipe, transformation source and
actual emitted/loaded bytes. The reader also corrected its Body dependency-domain
name to the public Wire spelling. These are reviewer corrections, with no change
to candidate artifacts or target results. Formal cross-review checks the two full
source fences and all 36 schedule rows against the frozen definitions and actual
outputs; its initial whitespace-sensitive wording check is corrected in that
reviewer alone. The maintained conclusions preserve those attribution boundaries.

No shared-core repair is needed for these four new definitions. The earlier
33-record affected replay keeps its previous identity and is not claimed as a
fresh replay here. The twelve earlier native-admission refusals keep their own
evidence; this increment adds no malformed-C03 control. The older twenty-one
managed-object controls remain unexecuted. The BCL union remains 529 keys / 524
rows across historical publications; no whole-union current replay follows.

## 7. Reproduction contract and next connected work

Reconstruct the unchanged subscription compiler/provider inputs from the linked
record, compile the complete fixture above once, and preserve its PE for both
CLR and the public-C03 pipeline. The seven request roots are Reset, SetNumerator,
SetDenominator, InstallA, InstallB, ReleaseA and ReleaseB, each with the exact
static Int32(Int32) signature and assembly/type identity above. Build requests
contain no source builds. They use the exact generated binding assembly, native
header, native provider/dependencies and unchanged RuntimeSource.

Invoke Producer on that request, Verifier on its actual canonical input, and the
consumer on the accepted canonical plus matching proof. Fail before any target
load if admission, source pins, recipe or module descriptor checks fail. For each
format and each prepared schedule, use a fresh process, beginInstall every actual
module descriptor, install all static modules and commitInstall before calling a
root. Resolve public Int32 fields from the actual manifest; do not substitute
guessed IDs, copied CLR methods or a host callback. Capture loads and actual
runtime snapshots around each elementary action, then compare the three evidence
domains described above. The repeated signed division uses mutable runtime
fields, and release is always the actual generated entry.

The immediate next boundary work is separately prepared native/provider and
callback-conversion failures, including release after a boundary failure and
correct attribution of failures before a managed callback begins. Any new
runtime/helper or EH capability must use a new core copy with fresh admission,
identities and affected execution; both existing cores remain frozen. Managed
catch/finally/filter lowering, arbitrary native errors, reentrancy, async/realm
transport, captures, state property execution and stronger collection/lifetime
claims remain open.

Exact generic type-context/constraints, reference CFG/call-return lifetimes,
constructor EH, generated Full Stack transport, strong React Props and the complete
remaining language/BCL/host register continue in parallel. Original .NET bodies
remain the preferred implementation, with exact finite runtime/native primitives
where needed. Document CI classifies this article as ordinary prose under the
existing directory rule; it does not accept any product task. Raw experiments,
PEs, generated JS, receipts and logs remain outside the maintained repositories.
