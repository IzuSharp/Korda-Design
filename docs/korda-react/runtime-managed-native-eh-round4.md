# Managed/native exception round trips and initializer cleanup

Status: fourteenth clean-environment technical increment, 2026-11-30
(America/Los_Angeles). This remains finite Linux x64 research. Public Contracts
candidate 0.4.0 contains the same 807 types; C03 wire 0.2 and C07/C10 wire 0.3 are
unchanged. All 75 product tasks remain planned candidates without implementation
authority. [The preceding managed-EH record](runtime-managed-eh-round4.md) retains
its frozen source, inputs, failures and accepted publications.

## 1. Result and evidence boundaries

Two new initializer inputs first pass the unchanged managed-EH core. A separate
core then connects actual generated managed callers, the original Zustand native
functions and generated managed callbacks. A callback's actual managed exception
survives the native round trip as the same object, after callback cleanup. Two
actual native errors are imported as exact opaque CoreLib System.Exception
objects after the native-call barrier leaves. A misleading JavaScript error name
does not grant a managed type identity.

| Evidence lane | Actual work | Scope |
| --- | --- | --- |
| Initializer follow-up on frozen core | Two new fixed inputs, one consumer and four fresh generated processes | Full same-fixed-PE CLR rows match, including messages, HRESULTs, inner chains and nullable reference comparisons. No core change. |
| Managed/native extension | Four new definitions, one static publication and eight fresh generated processes | Two formats each pass normal merge, same-managed-error round trip, revoked-proxy TypeError and retained native Error. |
| C07 admission | Actual TypeScript Program, independent public-record consumer and four hash-refreshed semantic mutations | Concrete subscribe and full-state merge assignments; four mutations refuse without target execution. This is not a second TS type checker. |
| C03 admission | Independent physical-PE/header/ABI validation and 27 native controls | One actual false admission was repaired; identical malicious input bytes now refuse. All final native controls refuse. |
| Affected execution | Nine publications, 44 fresh targets and 114 records per format pass | Changed-core evidence is distinguished from historical execution. |
| Independent result review | 2,708 assertions across 1,503 read assets | Read-only reconstruction of all twelve initial target observations; zero target calls or recompilations by the reviewer. |

There are six new definitions: two initializer and four native-boundary inputs.
Replaying a definition on a changed core is affected evidence, not another new
input. Initializer-only CLR observations and callback-only CLR observations have
different authority; neither is relabeled as a full managed/native CLR execution.

## 2. Initializer combinations on the frozen core

The previous initializer example accessed a failed initializer once and had no
initializer finally. These two inputs add a finally, a second access to a cached
failure, and an arithmetic replacement thrown during cleanup. The fixture was
compiled once. A separate harness executes its two roots in two fresh CLR
processes and reads only the Fixture's 17 fields. It never reads the failing
classes' Value or Zero fields as an observation, which would trigger another
initializer access.

| Input | Root result / trace | Initializer / finally / completed cleanup | Accesses / wrapper filters / catches | Observed exception |
| --- | --- | --- | --- | --- |
| I01 RepeatFailure(0) | 2 / 12345678 | 1 / 1 / 1 | 2 / 2 / 2 | Same observed TIE wrapper and same inner DZ across the two accesses. |
| I02 ReplacingFailure(0) | 1 / 12345 | 1 / 1 / 0 | 1 / 1 / 1 | TIE contains Overflow from cleanup, replacing the original DZ. |

All 44 predeclared semantic checks pass on the CLR. Error-reference equality and
diagnostic text were observed there before generated execution, without assuming
a universal runtime identity guarantee. The generated comparison uses the full
retained CLR row. An absent second reference produces null in the nullable
identity comparison; two missing values are not counted as an identity witness.

Each format executes two generated roots, 22 actual managed bodies, 34 explicit
host field reads and 66 EH events. I01 contributes 13 bodies/38 events; I02
contributes 9/28. The action snapshot precedes every host field read; observation
adds no managed call or EH event. All managed and foreign contexts are empty after
each action and observation. The first publication passes without a backend
change, expected-value repair or failed target replay.

I01's first DZ search stays inside the TypeInitializer barrier. Its finally
finishes before that barrier leaves; only then is TIE created and searched in the
caller. The second access enters no new initializer barrier, creates no new
exception and begins another outer dispatch with the same observed TIE identity.
I02 creates Overflow during cleanup, replaces the pending DZ transfer, leaves the
initializer barrier, then creates and searches a TIE containing Overflow. User
Arithmetic filter counters stay zero, while the compiler's filter arm still
executes its type test. These are distinct observations.

### Complete fixed initializer fixture

The exact compiled source follows. The test harness, expected rows and physical
metadata are local research artifacts; no replacement initializer is used by JS.

```csharp
using System;

namespace ManagedEhInitializers;

public static class Fixture
{
    public static int Trace;
    public static int InitializerCalls;
    public static int FinallyCalls;
    public static int FinallyCompleted;
    public static int AccessAttempts;
    public static int ArithmeticFilters;
    public static int WrapperFilters;
    public static int Catches;
    public static int UnexpectedCatches;
    public static int Completed;
    public static int AfterFault;
    public static int CleanupDivisor;
    public static TypeInitializationException? First;
    public static TypeInitializationException? Second;
    public static Exception? FirstFilter;
    public static Exception? SecondFilter;
    public static Exception? LastArithmetic;

    public static void Mark(int digit) => Trace = unchecked(Trace * 10 + digit);

    public static void Reset()
    {
        Trace = 0;
        InitializerCalls = 0;
        FinallyCalls = 0;
        FinallyCompleted = 0;
        AccessAttempts = 0;
        ArithmeticFilters = 0;
        WrapperFilters = 0;
        Catches = 0;
        UnexpectedCatches = 0;
        Completed = 0;
        AfterFault = 0;
        CleanupDivisor = -1;
        First = null;
        Second = null;
        FirstFilter = null;
        SecondFilter = null;
        LastArithmetic = null;
    }

    public static bool Arithmetic(Exception error)
    {
        ArithmeticFilters++;
        LastArithmetic = error;
        Mark(9);
        return true;
    }

    public static bool Wrapper(Exception error, int digit)
    {
        WrapperFilters++;
        if (WrapperFilters == 1) FirstFilter = error;
        else SecondFilter = error;
        Mark(digit);
        return true;
    }

    public static int RepeatFailure(int unused)
    {
        Reset();
        AccessAttempts++;
        Mark(1);
        try { Completed += OnceWithFinally.Value; }
        catch (ArithmeticException error) when (Arithmetic(error))
        {
            UnexpectedCatches++;
        }
        catch (TypeInitializationException error) when (Wrapper(error, 4))
        {
            First = error;
            Catches++;
            Mark(5);
        }

        AccessAttempts++;
        Mark(6);
        try { Completed += OnceWithFinally.Value; }
        catch (ArithmeticException error) when (Arithmetic(error))
        {
            UnexpectedCatches++;
        }
        catch (TypeInitializationException error) when (Wrapper(error, 7))
        {
            Second = error;
            Catches++;
            Mark(8);
        }
        return Catches;
    }

    public static int ReplacingFailure(int unused)
    {
        Reset();
        AccessAttempts++;
        Mark(1);
        try { Completed += ReplacingFinally.Value; }
        catch (ArithmeticException error) when (Arithmetic(error))
        {
            UnexpectedCatches++;
        }
        catch (TypeInitializationException error) when (Wrapper(error, 4))
        {
            First = error;
            Catches++;
            Mark(5);
        }
        return Catches;
    }
}

public static class OnceWithFinally
{
    public static int Zero;
    public static int Value;

    static OnceWithFinally()
    {
        Fixture.InitializerCalls++;
        Fixture.Mark(2);
        try
        {
            Value = 7 / Zero;
            Fixture.AfterFault++;
        }
        finally
        {
            Fixture.FinallyCalls++;
            Fixture.Mark(3);
            Fixture.FinallyCompleted++;
        }
    }
}

public static class ReplacingFinally
{
    public static int Zero;
    public static int Value;

    static ReplacingFinally()
    {
        Fixture.InitializerCalls++;
        Fixture.Mark(2);
        try
        {
            Value = 7 / Zero;
            Fixture.AfterFault++;
        }
        finally
        {
            Fixture.FinallyCalls++;
            Fixture.Mark(3);
            Value = int.MinValue / Fixture.CleanupDivisor;
            Fixture.FinallyCompleted++;
            Fixture.Mark(8);
        }
    }
}
```

## 3. New native inputs and independently retained references

The input author sealed seven source/definition files before any compiler,
TypeScript Program, native reference or generated target ran. Their preparation
comments and status fields intentionally remain unchanged; later receipts record
execution. GeneratedBindings and each of the two managed fixtures were compiled
once. Their actual PEs remain fixed for all later admission and target stages.

### Actual TypeScript selection

TypeScript 6.0.3 checks both assignments in the following source. The finite merge
alias takes one complete DemoState and returns void. Optional replacement flags,
partial states and updater callbacks are not added to the managed API.

```typescript
// Proposed checker input only. No TypeScript checking or emission has run.
// NodeNext resolves this source reference to the existing provider.mts.
import { store, subscribe as originalSubscribe } from '../interop-rebuild-01/provider.mjs';
import type { DemoState as OriginalState, PlainSubscribe as OriginalSubscribe } from '../interop-rebuild-01/provider.mjs';

export type DemoState = OriginalState;
export type PlainSubscribe = OriginalSubscribe;
export type MergeState = (state: DemoState) => void;

// Actual checker assignment must prove both narrowings before C07 admission.
export const subscribe: PlainSubscribe = originalSubscribe;
export const mergeState: MergeState = store.setState;
```

The Program reads 85 source files plus three actual resolution metadata inputs,
reports zero diagnostics and produces public C07 with 11 types, four signatures,
five symbols and seven scopes. The independent C# consumer checks source path,
hash and byte count; compiler options; module and selected-value identities; the
five exact exports; and the merge's nonoptional state argument and void result.
The projector independently readmits C07 and requires the same admitted fact bytes.

A separately authored read-only review recomputes the UTF-16/domain hashes of the
original graph and all four mutated graphs, rechecks the 88 actual input files,
selected symbols, module origins, thirteen real header MethodDefs and helper
projection lineage, and reads the retained target function-identity observations.
Its 1,854 assertions across 341 assets pass with zero subprocesses. The initial new-input stage
counts one TS Program, two positive C07 admissions (initial and projector
readmission), and four negative admissions. The extraction receipt has no
returned-source loader witness for the TypeScript implementation or Node; later
target loader records do not retroactively supply that earlier-stage evidence.

The actual TS emission includes a selection module and a provider copy. Neither
is substituted for the original runtime provider. A separately generated alias
imports the frozen original provider and exports exactly its subscribe function
and store.setState function. Its provenance explicitly joins the admitted C07
selection and facts. Every native reference and target checks both function
identities by === before and after execution. No second store is created.

Four semantic C07 mutations refresh the affected hashes: rebinding merge to
subscribe, replacing its state argument with Number, replacing its result with
Number, and redirecting the selected module. They refuse respectively at
SELECTED_VALUE_SYMBOL_IDENTITY, MERGE_EXACT_SHARED_STATE_ARGUMENT,
MERGE_VOID_RESULT and SELECTED_MODULE_IDENTITY. These are public-record admission
checks; they rerun neither the TS Program nor generated target code.

### Complete managed round-trip fixture

```csharp
#nullable enable
using System;
using Korda.ManagedNativeEhNext01.Generated;

namespace ManagedNativeEhNext01;

// Proposed new fixed-PE source; not compiled or executed during preparation.
public static class ManagedRoundTripFixture
{
    public static int Trace, Phase, PreparedCallbacks, CallbackAttempts;
    public static int CallbackFinally, OuterFinally, FilterCalls, Catches;
    public static int Completed, AfterNative, Releases, Divisor, Result;
    public static int FilterSawCallbackFinally;
    public static View_DemoState? Saved;
    public static Unsubscribe? Handle;
    public static Exception? Original, Filtered, Caught;

    private static void Mark(int digit) => Trace = unchecked(Trace * 10 + digit);

    public static int Install(int unused)
    {
        Phase = PreparedCallbacks = 0;
        Saved = null;
        Handle = NativeProvider.subscribe(new StateListener(Observe));
        return 1;
    }

    private static void Observe(View_DemoState state, View_DemoState previousState)
    {
        if (Phase == 0)
        {
            PreparedCallbacks++;
            if (Saved == null) Saved = state;
            return;
        }
        CallbackAttempts++;
        Mark(2);
        try
        {
            Result = 21 / Divisor;
            Completed++;
            Mark(3);
        }
        catch (DivideByZeroException error)
        {
            Original = error;
            Mark(4);
            throw;
        }
        finally
        {
            CallbackFinally++;
            Mark(5);
        }
    }

    private static bool Select(Exception error)
    {
        Filtered = error;
        FilterCalls++;
        FilterSawCallbackFinally = CallbackFinally;
        Mark(7);
        return true;
    }

    public static int Run(int divisor)
    {
        Trace = CallbackAttempts = CallbackFinally = OuterFinally = FilterCalls = Catches = 0;
        Completed = AfterNative = Releases = FilterSawCallbackFinally = 0;
        Original = Filtered = Caught = null;
        Result = 777;
        Divisor = divisor;
        Phase = 1;
        try
        {
            Mark(1);
            NativeProvider.mergeState(Saved!);
            AfterNative++;
            Mark(6);
            return Result;
        }
        catch (DivideByZeroException error) when (Select(error))
        {
            Caught = error;
            Catches++;
            Mark(8);
            return -100;
        }
        finally
        {
            OuterFinally++;
            Mark(9);
            Handle!();
            Releases++;
            Handle = null;
        }
    }
}
```

### Complete native-fault fixture

```csharp
#nullable enable
using System;
using Korda.ManagedNativeEhNext01.Generated;

namespace ManagedNativeEhNext01;

// Proposed second fixed-PE source. The selected finite native-error wrapper is
// the exact existing CoreLib System.Exception, not a new invented exception type.
public static class NativeFaultFixture
{
    public static int Trace, Phase, PreparedCallbacks, CallbackAttempts;
    public static int FilterCalls, Catches, WrongArithmeticCatches, OuterFinally;
    public static int AfterNative, Releases;
    public static View_DemoState? Saved;
    public static Unsubscribe? Handle;
    public static Exception? Filtered, Caught;

    private static void Mark(int digit) => Trace = unchecked(Trace * 10 + digit);

    public static int Install(int unused)
    {
        Phase = PreparedCallbacks = 0;
        Saved = null;
        Handle = NativeProvider.subscribe(new StateListener(Observe));
        return 1;
    }

    private static void Observe(View_DemoState state, View_DemoState previousState)
    {
        if (Phase == 0)
        {
            PreparedCallbacks++;
            if (Saved == null) Saved = state;
            return;
        }
        // Both prepared native inputs must fail in Object.assign before here.
        CallbackAttempts++;
        Mark(2);
    }

    private static bool Select(Exception error)
    {
        Filtered = error;
        FilterCalls++;
        Mark(7);
        return true;
    }

    public static int Run(int unused)
    {
        Trace = CallbackAttempts = FilterCalls = Catches = WrongArithmeticCatches = 0;
        OuterFinally = AfterNative = Releases = 0;
        Filtered = Caught = null;
        Phase = 1;
        try
        {
            Mark(1);
            NativeProvider.mergeState(Saved!);
            AfterNative++;
            Mark(6);
            return 0;
        }
        catch (ArithmeticException error)
        {
            Caught = error;
            WrongArithmeticCatches++;
            return -900;
        }
        catch (Exception error) when (Select(error))
        {
            Caught = error;
            Catches++;
            Mark(8);
            return -200;
        }
        finally
        {
            OuterFinally++;
            Mark(9);
            Handle!();
            Releases++;
            Handle = null;
        }
    }
}
```

### Complete host input factory

The factory supplies data and the explicit native error object. The retained
Error is thrown by the input Proxy during the real package operation; the factory
does not implement a generated managed callback or native store.

```javascript
// Data factories only. This preparation does not import or execute the provider.
export function createHostInputs(kind) {
  const target = {count: 1, label: 'target'};
  const current = {count: 2, label: 'current'};
  if (kind === 'ordinary')
    return {target, current, revoke: null, retainedNativeError: null};
  if (kind === 'revoked-proxy') {
    const value = Proxy.revocable(target, {});
    return {target: value.proxy, current, revoke: value.revoke, retainedNativeError: null};
  }
  if (kind === 'retained-error-proxy') {
    const error = new Error('prepared native ownKeys failure');
    // A native diagnostic name must not forge an exact managed exception type.
    error.name = 'System.DivideByZeroException';
    const proxy = new Proxy(target, {ownKeys() {throw error;}});
    return {target: proxy, current, revoke: null, retainedNativeError: error};
  }
  throw new Error('Unknown prepared host input kind');
}
```

Every input runs its generated Install(0), then the host calls the original
setState(target, true) and setState(current, true). Two generated Observe calls
in preparation mode retain the first typed view. N01 then revokes that first
proxy. The second current object ensures the later merge does not short-circuit
at Object.is. The baseline snapshot is taken before generated Run and before any
host field reads.

| Input | Run argument | Return / trace | Main callback / finally / outer finally | Essential observation |
| --- | --- | --- | --- | --- |
| M00 | 3 | 7 / 123569 | 1 / 1 / 1 | Successful full-state reverse conversion and merge; original returned release runs. |
| M01 | 0 | -100 / 1245789 | 1 / 1 / 1 | Original, Filtered and Caught are the same actual DivideByZeroException object; outer filter sees callback finally already complete. |
| N01 | 0 | -200 / 1789 | 0 / not entered / 1 | A saved view unwraps without touching its revoked carrier; original Object.assign throws TypeError before native state assignment or callback iteration. |
| N02 | 0 | -200 / 1789 | 0 / not entered / 1 | Original Object.assign reaches the proxy's ownKeys trap; wrapper retains exactly the host's Error despite its misleading managed-looking name. |

Both N paths leave native state === current, enter System.Exception's filter and
catch, and leave WrongArithmeticCatches zero. Filtered === Caught. The original
raw cause is separate from the managed wrapper and from managed InnerException.
N02 has the independently retained creation-point reference. N01 proves an actual
TypeError and private association, but has no independent reference retained at
its engine creation point; it does not receive N02's stronger identity claim.

The same-fixed-PE CLR reference executes only the real M.Observe subpath in one
process: a successful call with trace 235 and a DZ call with trace 245. Fourteen
checks include actual thrown-object === Original. It invokes no native
InternalCall and replaces none. The original-package native reference uses four
fresh Node processes, eight setup callbacks and two main callbacks. Its M01 raw
host Error probe establishes native propagation, not managed exception semantics.
Full generated Run/Install traces are the sealed source-derived predictions,
checked against actual generated execution, not an invented full-root CLR oracle.

## 4. Separate core and public helper representation

The new managed-native-eh-core-01 copies 31 production source/build files from the
frozen predecessor, without copying old binaries or output trees. Its private
research tags are korda.research.c03-bundle/4-managed-native-eh and
korda.research.c03-proof/4-managed-native-eh, with profile
managed-native-eh-01-sync-i32. Public contracts are unchanged. Installed Roslyn,
actual PE metadata, the existing C03 records and Babel static output remain the
route; no ordinary IL interpreter or fixture-result table is introduced.

The actual generated binding PE supplies ten header types, thirteen bodyless
method rows, two external bindings, six conversions and two callback contracts.
Four state-property accessors remain declarations without execution credit. The
following three new helpers are real static MethodDefs with C05
RuntimeMemberImplementation records, exact signatures, source hashes, authority
korda.interop, version 1 and ABI 0.3.

| Helper | Managed declaration | Boundary / effects | Explicit owner dependency |
| --- | --- | --- | --- |
| state.unwrap | UnwrapState(View_DemoState) → Object | Managed; Read, Throw | The exact StateView runtime policy. |
| native.error.wrap | WrapForeignError(Object) → exact CoreLib Exception | Managed; Read, Write, Allocate, Throw | The exact System.Exception runtime policy. |
| native.error.restore | RestoreForeignError(Exception) → Object | Managed; Read, Throw | The same System.Exception policy, following wrap. |

The outgoing StructuralViewConversion preserves the actual incoming Validate and
GetOrCreateWeakTypedView references as its association definition. Producer,
Verifier and consumer require the unique corresponding incoming conversion and
resolve state.unwrap through the exact policy dependency. They do not reinterpret
the incoming helper fields as an inverse helper. The inverse inspects only the
registered managed carrier, its exact descriptor and incoming conversion key,
then returns the retained raw carrier. It does not enumerate, coerce, read or
revalidate that carrier. Array.isArray on an already revoked proxy would move the
fault before the intended package call; N01's actual merge count of one excludes
that false attribution.

Native CallPlan and returned-native-callable use add explicit helper Signature
and RuntimeAbi edges plus Exception TypeShape/RuntimeAbi dependencies. Subscribe
retains its subscription lifetime; merge has no such lifetime. Ordinary authored
calls to these runtime boundary helpers remain refused. Exception declarations
remain opaque runtime-owned partial types; no constructor, reflection, property,
serialization or broad Exception API is implemented by the wrapper policy.

### Source ownership and actual call route

The mature source maps in [dotnet-sources.md](dotnet-sources.md),
[typescript-sources.md](typescript-sources.md) and the
[interop contract](interop-bindings.md) remain authoritative. This work uses
the retained .NET SDK 11.0.100/runtime 11.0.0/C# 15, 176 installed reference
assemblies, TypeScript 6.0.3, Zustand 5.1.0, Babel parser 8.1.3 and generator 8.1.4.
It does not repeat package selection or upstream algorithm research.

Zustand's actual esm/vanilla.mjs createStoreImpl.setState computes nextState,
checks Object.is, evaluates Object.assign before the state assignment, then
iterates the listeners. The returned subscribe handle calls the same listener
Set's delete. esm/middleware.mjs subscribeWithSelectorImpl retains the one-argument
subscription route. Those original package bytes execute unchanged. This source
order explains both the committed state before a callback error and the unchanged
state when Object.assign itself fails; no handwritten store model supplies those
results.

| Research implementation file / member | Specific implementation obligation |
| --- | --- |
| Input c07-consumer/Program.cs and project.mjs | Admit exact checked module/alias/signature/source facts, then generate real declarations from admitted facts and fixed explicit policy. Runtime helpers are generated policy declarations, not npm exports. |
| producer/NativeContext.cs Initialize, RequireForeignDependencies, CallPlan | Resolve actual header PE members and helpers, establish conversion pairing and provider pins, derive per-binding lifetime and emit all type/signature/runtime-ABI dependencies. |
| producer/ExceptionContext.cs MergeCatalogs; Importer.cs method dependency path | Give only exact System.Exception the two wrapper policy dependencies when native headers are active; carry the same dependencies for returned-native-callable invocation. |
| producer/Body.cs call lowering | Preserve real native physical call origins and reject authored direct calls to boundary helpers. |
| verifier/NativeVerifier.cs ReadNativeShape, ReadCatalogs, NativeCall, CheckPhysicalNativeCall | Independently resolve closed native carrier types, actual helper methods and policies; validate evaluation-owner types, lifetimes, semantic dependencies and the real IL call token. |
| consumer.mjs NativeModel.foreignErrorHelpers; ModuleEmitter | Check the exact C05 helpers/policies and emit static conversion, callback and native-binding definitions with explicit exception-helper symbols. |
| runtime-template.mjs unwrapStateView, withNativeInvocation, withForeignSegment | Recover only a registered raw carrier; recognize only an actual failing native invocation; leave the foreign barrier before importing its error and starting outer search. |
| runtime-template.mjs wrapForeignError, restoreForeignError, exportHostException | Preserve registered managed objects or the exact private raw-cause association under the declared finite host profile. |

The resulting route is actual C# PE call → public NativeCallPlan → static
conversion/invokeNative → original native function → generated callback →
ForeignEntry export → original native propagation → ForeignCall exit → outer
managed search. Region closures and the two-pass EH algorithm remain the
preceding core's mechanism. The new boundary hooks do not replace its IL importer,
region verifier, static printer or CLR reference with a fixture-specific path.

### Runtime search and error identity

Each actual invokeNative or returned-native-callable Reflect.apply is caught at
that invocation. The runtime records whether that exact invocation threw and
which live generated managed caller owns it. Parameter/result conversion and
release bookkeeping do not automatically become native invocation failures. The
nearest ForeignEntry managed depth excludes suspended outer managed frames from
pre-body callback conversion; returned-callable helper frames resolve to their
real managed caller.

The ForeignCall segment and search barrier pop before error import and the new
outer managed search. Registered managed errors pass through as the same object.
Supported raw native errors receive a runtime-owned opaque instance of the exact
admitted System.Exception descriptor. A private WeakMap retains the native cause;
a reverse association uses WeakRef values. The diagnostic message is fixed and
reads no raw native name, message, getter or coercion method. Managed type matching
uses the admitted descriptor, never the native error's diagnostic name.

At ForeignEntry export, an associated native wrapper can restore its original
native cause; a normal managed exception remains the registered managed object.
The implementation also contains associated-wrapper reuse and outer host export.
Those paths are not claimed executed by these four inputs. Failing returned
release, native swallow/replacement/finally and primitive thrown values remain
separate execution gates.

This is a Linux Node.js v24.22.3 profile. The actual runtime imports
node:util/types.isNativeError and accepts only direct current-realm Error.prototype
or TypeError.prototype after that non-reentrant brand test. Proxy wrappers fail
the brand test before a prototype query. Node version/platform/architecture,
builtin dependency and actual executable hash enter runtime identity and recipe
pins. This profile does not establish browser exception-brand behavior. Unsupported
native thrown values remain raw; no arbitrary value acquires a managed type.

## 5. Actual failures, repair and independent admission

The old-capability Producer was recompiled from the frozen EH Producer sources
against the new protocol. It refuses this exact new input at
NATIVE_HEADER: one external binding, exit 2, without C03. The expanded Producer
imports the same fixed inputs into four modules, twenty methods, ten managed
bodies, 1,035 expressions, 351 statements and four entry roots. A development
compile's missing BindingModel namespace import is retained as a compiler failure;
it is not counted as an admission control or target result.

The independent Verifier initially accepts the legitimate candidate, then tests
27 native semantic mutations. Twenty-six refuse and one is actually admitted:
state-nonobject-native-carrier replaces the C06 and C03 state carrier with
Primitive Number while retaining its TypeId and recomputing header, ABI, catalog
and bundle hashes. The wrongly accepted proof and its nineteen artifact pins,
backend source and tool binaries are archived. No generated target executes this
malicious input.

The added NATIVE_STATE_OBJECT_CARRIER check requires a resolved closed plain
ObjectType without call, construct or index signatures. It does not claim full
state-property validation. The same malicious bytes now exit 4 without proof,
and all final 27 native controls refuse on the final Verifier. The legitimate
canonical bytes remain unchanged and receive a new proof under that Verifier.

An earlier mutation-preparation attempt ran zero Verifier processes: Python's JSON
escaping of plus signs differed from System.Text.Json, and the empty-ABI hash
domain needed the selected profile. The mutation writer was corrected and first
proved an exact byte round trip of the legal canonical. This preparation failure
is preserved separately from the later actual false admission. The final native
matrix reuses the actual prior mutation bytes, not regenerated convenient inputs.

The final native controls have these actual rejection rules. Each row has a
refreshed public hash chain and a separate retained actual Verifier process.

| Malformed input | Final rejection |
| --- | --- |
| `state-nonobject-native-carrier` | `NATIVE_STATE_OBJECT_CARRIER` |
| `inverse-direction` | `NATIVE_MERGE_ARGUMENT` |
| `inverse-native-type` | `NATIVE_STATE_INVERSE_ASSOCIATION` |
| `inverse-no-descriptor` | `NATIVE_MERGE_ARGUMENT` |
| `inverse-helper-reference` | `NATIVE_STATE_INVERSE_ASSOCIATION` |
| `missing-state-inverse-policy` | `NATIVE_HEADER_REQUIRED_POLICY` |
| `missing-exception-wrapper-policy` | `NATIVE_HEADER_REQUIRED_POLICY` |
| `unwrap-foreign-boundary` | `RUNTIME_HELPER_SIGNATURE` |
| `unwrap-hostcall-effect` | `RUNTIME_HELPER_SIGNATURE` |
| `unwrap-signature` | `RUNTIME_HELPER_SIGNATURE` |
| `unwrap-source-symbol` | `RUNTIME_HELPER_SOURCE` |
| `unwrap-runtime-dependency` | `RUNTIME_HELPER_SIGNATURE` |
| `wrap-foreign-boundary` | `RUNTIME_HELPER_SIGNATURE` |
| `wrap-effect-understatement` | `RUNTIME_HELPER_SIGNATURE` |
| `restore-signature` | `RUNTIME_HELPER_SIGNATURE` |
| `merge-retains-subscription` | `NATIVE_CALL_LIFETIME` |
| `subscribe-loses-subscription` | `NATIVE_CALL_LIFETIME` |
| `merge-pure-reader-policy` | `NATIVE_CALL_PROFILE` |
| `wrong-evaluation-owner-type` | `NATIVE_EVALUATION_OWNER_TYPE` |
| `wrong-result-conversion` | `NATIVE_RESULT_CONVERSION` |
| `wrong-native-physical-call` | `NATIVE_PHYSICAL_CALL_TARGET` |
| `missing-unwrap-runtime-dependency` | `MISSING_DEPENDENCY` |
| `missing-wrapper-signature-dependency` | `MISSING_DEPENDENCY` |
| `missing-exception-runtime-dependency` | `MISSING_DEPENDENCY` |
| `missing-state-runtime-dependency` | `MISSING_DEPENDENCY` |
| `provider-missing-original` | `NATIVE_PROVIDER_DEPENDENCIES` |
| `header-helper-refkind` | `HEADER_METHOD_PARAMETER_PROFILE` |

The older 27 managed-EH mutations receive a separate affected admission check.
Their old wire-3 bytes cannot test wire-4 semantic gates: one representative old
input actually refuses at ENVELOPE_VERSION and is counted only as a protocol
fence. For the semantic replay, only Protocol, Profile and each empty ABI are
adapted to the new envelope. Applying that adaptation to the old legal base
produces exactly the fresh Producer's legal bytes. All other malformed semantic
payload remains byte-identical, with both old and migrated hashes recorded.
The 27 migrated inputs each exit 4 at the same semantic rule as the prior final
Verifier, without canonical/proof output. They are not described as identical
complete wire input bytes across versions. Forty-six replay pins remain stable.

All eight pure-managed affected imports receive actual fresh proofs under the
same final Verifier. A separate old-core freeze audit checks all 615 files in the
retained baseline: the file set and every byte remain equal. This distinguishes
new native controls, migrated EH controls, the single protocol fence and legal
positive admission; none is counted as generated target execution.

## 6. Static publication, actual observations and source provenance

The first new native publication and all eight target processes pass. There is no
backend repair, expected-result change or target rerun. Each process creates a
fresh runtime and executes its actual generated Install and Run with the original
package. Only its own fixture fields are read afterward: nineteen M fields or
fourteen N fields. Generated callback bodies remain generated code.

| Input per format | Setup / main / total bodies | EH events | Interop events | Foreign-error events | Host reads |
| --- | --- | --- | --- | --- | --- |
| M00 | 3 / 8 / 11 | 48 | 38 | 0 | 19 |
| M01 | 3 / 10 / 13 | 64 | 40 | 3 | 19 |
| N01 | 3 / 6 / 9 | 42 | 29 | 2 | 14 |
| N02 | 3 / 6 / 9 | 42 | 29 | 2 | 14 |
| Total | 12 / 30 / 42 | 196 | 136 | 7 | 66 |

Per format the four records execute eight generated roots, ten callback bodies,
fifty-two runtime helper calls and twelve native invocations. Native invocations
are four subscribe, four mergeState and four returned release; eight host setup
setState calls are separate. Helpers are twenty state.validate, twenty
state.get-or-create-view, four state.unwrap, four native.returned.invoke, three
native.error.wrap and one native.error.restore. Calling wrap on an already
registered managed error does not allocate a wrapper. Bodyless helpers are not
counted as managed bodies.

The 196 EH events contain 65 barrier entries and matching exits, twelve activation
entries and exits, six cleanup entries and exits, three created exceptions, five
searches, four handler selections/entries/exits, one rethrow, one callback search
with no handler, three filter entries/results and two type misses. The barriers
are 52 ForeignCall, ten ForeignEntry and three Filter.

M01 exports after callback cleanup at EH prefix length 48. The actual native catch
records length 49 after ForeignEntry leaves. Import records length 50 after the
merge ForeignCall leaves; the next EH event is a new outer search for the same
error identity. N01/N02 each record the actual native failure, ForeignCall exit,
wrapper creation and outer search in that order. After every main action there
are no live subscriptions, managed frames, activations, barriers, handlers,
pending transfers or foreign segments.

Each target records thirteen actual returned file-source loads: driver, public
identity helper, frozen input factory, emitted runtime/identity, four emitted
modules, alias, original provider and two Zustand ESM files. All 104 returned
source hashes match the actual disk bytes and relevant pins. The loader also
records runtime.mjs → node:util/types and actual builtin loading. Builtins have no
standalone returned file-source witness; the pinned Node executable owns their
code identity. The consumer records twelve returned sources and one CommonJS
jsesc disk-only record, kept distinct.

All 431 input pins and eleven publication files remain unchanged. The runner's
946 comparisons pass. The independent coordinator reads the sources and retained
observations without using the runner's comparison report as an oracle or
executing targets: actual root/body/field counts, strict-reference observers,
barrier order, raw-error attribution, loader edges and current pins are checked.
The same review independently compares the initializer's full CLR and generated
rows. It is an independent result review, not a second runtime implementation.

## 7. Affected execution and exact compatibility

Eight pure-managed fixed-PE publications are freshly imported, independently
admitted and emitted by the final core. Their 32 actual target processes pass
61 records per format: eight original EH inputs, eighteen independent EH/unsigned
inputs, the two initializer inputs above and 33 generic/owner/null records. Each
format executes 61 roots, 390 managed bodies, 274 explicit host reads, 24 host
writes and 444 EH events. Original isolation is preserved: eight separate original
EH processes, one eighteen-input process, two initializer processes and five
generic processes per format.

The retained exact CLR rows and original generated observations have explicit
comparison contracts. The original-eight/initializer snapshots, independent
method evidence and generic records/call evidence agree in full; no CLR or
fixture is recompiled or rerun. All new foreign-error arrays are empty and no
new native helper executes in this pure-managed lane. All 512 input pins and 78
publication/specification pins remain stable. These are changed-core executions,
not inherited historical success or extra input definitions.

### New compatibility dependency for unchanged old user code

The old binding PE has none of the three new real helper declarations. Its old
closure cannot simply be relabeled as a new-profile publication. A separate
compatibility dependency is therefore compiled once from independently readmitted
current dual-alias C07 facts. This contributes one additional positive C07
readmission, without another TS Program. The original ForeignExceptionFixture PE,
its source, all six old schedules and original provider/package bytes stay fixed.
No user fixture is recompiled. Binding PE SHA/MVID, header, C07/native module,
public ABI and runtime/tool identities deliberately change.

The new dependency preserves GeneratedBindings, Version=0.0.0.0, Culture=neutral,
PublicKeyToken=null, module name GeneratedBindings.dll, namespace
Korda.InteropRebuild01.Generated, helper type NativeViewHelpers and the original
interop-rebuild-01 semantic scope/role IDs. A real two-AssemblyLoadContext metadata
join checks five original types and sixteen original methods, then resolves all
three actual binding-target MemberRefs in the old fixed fixture against both
physical dependencies. Every semantic signature is preserved. Four actual methods
are added: mergeState and the three boundary helpers. Actual old/new MethodDef
tokens, PE hashes and MVIDs are recorded separately; they are never copied or
pretended equal. The import request supplies only the new binding revision.

Before targets, an explicit bijection is sealed between two complete old callback
keys and two complete new keys, derived from actual ABIs and the same real
managed delegate contracts. Five complete conversion keys, the subscribe binding
key and complete managed symbols remain identical. Only those two full callback
pairs may change in the identified counter/event fields. No ABI suffix, unknown
identity or partial name is dropped. Changed parameter origins are independently
joined to actual metadata; numeric ID coincidence is not a semantic match.

One new consumer publication and twelve fresh targets pass all 53 retained
records per format: 36 F01-F04 records and 17 C01/P01 records, comprising 54
elementary actions. Per format they execute 35 managed roots, nineteen original
native state updates, 46 managed bodies, 61 helpers, sixteen native calls and
thirteen callback entries. They read 360 fields and record 169 EH events,
179 interop events and five new foreign-error events. Sixty-two returned file
sources per format match actual bytes and pins.

The predeclared change is exactly five native.error.restore calls and five
callback-error-export events: F01 contributes two, F02/F03/F04 one each, C01/P01
zero. The original semantic rows, all old counters and interop events agree after
only the sealed complete-key replacements. Full new EH/foreign event sequences
are derived from the old schedules and frozen kernel rules before target runs,
then compared event by event. Native wrap, reverse unwrap and the new merge
binding each have zero calls in these old host-origin schedules. C01's raw
pre-body Error and P01's original Object.assign TypeError retain their types,
identities, cleanup and release behavior.

A pretarget reviewer caught a prose classification error in the sealed comparison
contract: it called C01's raw Error a TypeError. The original contract bytes are
preserved; a separate pinned addendum and execution-preparation correction record
the retained Error/NATIVE_STATE_OBJECT_REQUIRED and instanceOfTypeError=false.
The precise existing error comparison, inputs, numeric expectations and required
new event counts do not change. This is a preparation-text correction, not a
failed generated target or an expected outcome fitted after execution.

The first twelve compatibility targets pass all 5,506 comparisons. All 432 input
pins and thirteen publication/specification pins remain stable. The six original
schedules each keep a fresh process per format. New native and pure-managed
recipe fingerprints differ because their actual provider/header closures differ;
the compatibility publication also has its own distinct recipe.

The complete affected replay therefore uses nine consumers and 44 targets,
passing 114 records and 436 actual managed bodies per format. The two initializer
records already belong to those 114; adding the four new native definitions gives
118 distinct records and 478 managed bodies per format on the current core.
The earlier frozen-core initializer execution is a separate observation of the
same two definitions, not two more definitions or current-core target calls.

### Independent affected-result review and staged seals

The coordinator independently reads all 44 affected raw observations: 3,167
assertions and 44,720 compared semantic leaves across 754 assets pass, with zero
compiler/reference/target invocations. Complete old pure rows/method evidence and
available snapshots agree; complete native semantic rows, host events, elementary
actions, old counters and interop structures agree under the two declared full-key
pairs. Every new restore delta and export identity/order is checked separately.
Exact returned-source closures are reconstructed from each actual publication,
its driver and declared native/input dependencies, then checked against loaded
bytes. Different publications have different module counts and source closures.

The initial pre-consumer pin files contain 511 pure and 431 compatibility inputs.
The first emitted manifest supplies the already copied package-lock pin. Explicit
pre-target seals then contain 512 and 432 inputs and match the final sets exactly.
The pure post-emission publication seal contains 68 files; ten generic per-format
specifications are added and sealed before any target, producing the final 78.
Compatibility has thirteen publication/specification pins throughout its target
stage. The combined reader checks 561 distinct input pins and 91 publication/
specification pins. No existing pin changes its value during these stages.

The independent reader preserves two failed review attempts: the first mistakenly
compared seals from different stages and expected snapshot fields absent from the
older eighteen-input report; the second assumed every pure target loaded the same
number of files. The reader now uses the exact pre-target seals, compares only
actually retained old fields while separately checking new observations, and
reconstructs each real module closure. These are reader corrections. No fixture,
input expectation, core, proof or generated target is changed or rerun.

## 8. Reproducible identities

| Artifact | SHA-256 |
| --- | --- |
| Initializer fixed PE | `6b1a14c52782b19fec85944d8659d71be8b862bd6c3bd4c9db64a3a857a82304` |
| Initializer frozen-core canonical C03 | `709ea3a9951ee784a0a76335cd24fa08c2e05fdddd5f871a086656bb67f0e675` |
| Initializer frozen-core proof | `962db18c5c8e237851edeeaad2a9a61982e0effef09422c6ca95bc5f421af63c` |
| Initializer execution receipt | `d56c8b03ca16dc3ff8b34e6db9ac831dc2f49acff4343cfe6da8e1de17e78f39` |
| M fixed PE | `85dee48eabe0c689c4874b48437ec22ac4f6d422f7b2311b7e2a35614cc8951b` |
| N fixed PE | `660ff406afa2e41cf07716ae2a857283f05d9d3341c653f8db17881631efd537` |
| New binding PE | `537500dd2660cb7f2f65f26e23fd998099feec7488678adf4c6e929efc55d1d7` |
| C07 raw graph | `f2224c726b421ef45eb93753f1c21ecf324bc2c1c6d62613c1bbda111f922462` |
| C07 admitted facts | `d183a8ea6745724edad280792ab63286652ab9f820885ba35f903958b4404b55` |
| C07 consumer | `ed97d1b46172ec68d7e510066d7af7e5128fbe9bc88e328b45dabc50d6fe40dd` |
| C06 header | `0dbfae662d3ffc8b23ea8413bce678a19ec1e7ebb602a2104608dcc9c89fe134` |
| Protocol | `1ba0d55cf82abfee1e0619f795e8212488fc285344c0131a938b96bb1ee3867a` |
| Producer | `e0a205b160a5f0730233ad2067e2929248f8974f98b4bfe0fd1dc247ab13cfb9` |
| Final independent Verifier | `b08a4a3cae349f41edcd9af960e43e1954ab30c2dbebbfb6ce1e4e6a4d4c9c42` |
| Legitimate C03 | `7df93b4affd7502582eacfa4b4767d87a88e8bd903cd120ca2b07aa6530afcaa` |
| Final legitimate proof | `12ef3bc294e9d25bf92b78a42517c0ea8a09f6426d48fd0e8fe3254dc3a01091` |
| False-admitted and later refused identical mutation | `5820622cdd32960dcbee6fc12ee78cfef2291ef84bec4c9b7246ec26c43b4a7e` |
| Final 27 native controls | `0567a1e862c2abdea573d18522cff7e749c1de99633af39c8e5f6ce2da1eb25d` |
| Consumer | `ed386faa43056f7a1c5669acd416a620c019ea9240f019713cf2c82921c81955` |
| Runtime template | `17317607c3eda026d7dd16aa866bec19d153f34a1cec132e2f59ae4df72b3455` |
| Actual Node executable | `acbe4b8d9153b841ed0697cbfc4f93e767386620edb745ab9358306c0a6f31aa` |
| Pre-target observation plan | `c5bb3aaf7e6afb1353ad65f7955494db3b28fbfda3fde73a3f5419a08aa2f935` |
| Native-target manifest | `2af3014b2a7f8ecfbd3b5d20dbeb021448577186cd34d97717e7e68b45913425` |
| Native-target runtime recipe | `222ed28a149323c9a53e0aaa16fb51d1d5b78a25abd0b55fd1ff2cd1725ef94c` |
| Native-target execution receipt | `ec424c06d81a03fce5fa14ab7a58a88fc3a7ea9f11475e98208052c8373248c4` |
| Migrated 27 EH controls | `764f801b161281a5bd6981087ddd242c4f01d6e8975b9c9af9391f8debccb0e8` |
| Eight affected legal proofs | `467f1d383b21bfefe9ea22b6b264cf0217c41bd2c4a22f9d8a164e1a74c553d8` |
| Old 615-file core freeze audit | `b84e6014e9daaaf8ee733e9427fd27444ca56efab333e342763ec3a352d1546f` |
| Pure-managed affected execution | `ac8db74b9ba82b62300dbbd40f8676c54d5e6079d5e922eb7d62cc24a38c76f7` |
| Pure-managed runtime recipe | `6168d8f64ec01a03ac020b73cb1229c5104429bcd9230aeca6baf1b693ca5d02` |
| Compatibility binding PE | `b7a59143b0143aeec6072283b0f588c55b2140987ac44e351b01b381693a261e` |
| Actual compatibility metadata join | `817cc3b79558534a26358abdb6de20dd287ef23a2a6572bb52965a9a3c4fdc76` |
| Complete callback-key bijection | `a59432c7e22361759d7521f6779dee8292d058ce28120439475329e9947fa2ca` |
| Sealed compatibility comparison contract | `3382a5d527f6d1ff0d72dbb5b6b8b4a8d9f4f985cb61a4e722b4d5bb7966e1a3` |
| Pretarget C01 classification correction | `5348c6274f6df79d085eb20258e0415ad9f1896c58a31d3869929301d74c4085` |
| Compatibility canonical C03 | `984002556632ecb14643169ac6792923fec344e1b161d733705df667f687a105` |
| Compatibility final proof | `cb295c7abeafbf4056f556d3fe13dd54d36a6e3abefd691ecc7da7fb43c08e24` |
| Compatibility target manifest | `502d7308a952616f5996bfba64c575b1de1921383c406921dc84458e3aa9f0ef` |
| Compatibility execution receipt | `d37453a4a5f8ed0d63909ab941439b35eb8670942007f9e64c2c998bb039db04` |
| Compatibility runtime recipe | `c366b955dc56caaa05d14ddc29f06724abeacdd7694d1226e15f947a31842493` |
| Combined affected execution summary | `dfacb79d76a1c47153639769b5553753921b3a3d9673e57806415197cc3ee99a` |
| Independent affected raw-result review | `02425c7a147502c0e3a0b44eafd32bac6278d634add16eb637b17b459a692b47` |
| Independent C07 review | `1c4c3948de5646f9118648d4c66cef898752d241500721c059dfa2a99b91c1aa` |
| Independent root result review | `9661b6b4ebd82d02e6d3ac125003a1f4f23a870f7c6436378e21c07491bff190` |

Execution receipts retain actual commands, process outputs, loaded-source records,
input snapshots and comparisons outside the repositories. Local reproducibility
uses the fixed inputs and fresh output directories; the runner refuses to
overwrite a previous candidate. Neither final target lane recompiles fixtures,
replays CLR or runs Producer/Verifier merely to inspect the result. No raw logs,
prototype source tree, PE, generated publication or archive is uploaded to Git or
Actions artifacts. Formal CI validates documents and the unchanged Plan graph.

## 9. Conclusions and next acceptance gates

The generated route now has concrete synchronous evidence for initializer cleanup
and cached failure, native calls from a managed protected region, a managed
callback's cleanup before outer search, same-managed-error preservation, and two
finite native errors imported with exact nominal identity and retained cause.
The complete research and product acceptance remain open.

Continue the actual associated-wrapper export/reimport route, failing returned
native release, unsupported thrown-value policy, native catch/finally/replacement
with a separately explicit provider input, and browser-host error identity. Keep
conversion failure, real native invocation failure and release-bookkeeping failure
separate. General state-property reads/writes, partial/updater/selector shapes,
broader structural checking, async/promise boundaries, concurrent/cyclic/generic
initializers, precise generic/reference combinations and generated Full Stack
transport retain independent gates.

No BCL member is added to the historical 529-key/524-row union. Earlier object
controls, old native controls and the older 611-case corpus keep their original
execution identities; no unrun row is inherited by this core. Plans remain
planned_candidate, implementation_authorized remains false, and the dependency
graph does not change because these finite research paths pass.
