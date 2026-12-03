# Managed exception search and cleanup through public C03

Status: thirteenth clean-environment technical increment, 2026-11-30
(America/Los_Angeles). This is a
bounded Linux x64 research compiler/runtime extension. Complete research acceptance
remains open; all 75 product tasks remain planned candidates without implementation
authority. The preceding [native-input failures](runtime-native-input-failures-round4.md)
retain their own frozen core and execution identity.

## 1. Result and evidence units

The new core imports actual exception-handling clauses from fixed .NET PE files,
materializes the existing public C03 region tree, independently verifies that tree
against physical IL, and emits executable ordinary and compact JavaScript. Actual
managed filters run before a callee's finally. A filter's temporary exception stays
inside its search barrier, while its own cleanup still executes. Cleanup can
replace a pending exception; recursive activations, enclosing rethrow state and a
pending return retain their separate identities.

| Final execution lane | Definitions and execution | Comparison boundary |
| --- | --- | --- |
| Initial managed EH fixture | Eight new inputs, eight fresh processes per format, 59 actual managed-body calls per format | Same fixed PE's retained CLR results; ordinary and compact output each pass all eight. |
| Independently authored combinations | Eighteen new inputs: ten EH/initializer paths and eight unsigned comparisons; one process per format, 107 managed-body calls and 144 explicit host field reads per format | Separately prepared source, input definitions and CLR observations; both formats pass all eighteen. |
| Affected existing publications | 86 existing records per format: 33 generic/owner/null, 36 F01–F04 and 17 C01/P01 | Fresh imports, proofs, static emissions and target executions on the changed core, using explicitly retained reference observations. No new-definition credit. |
| Malformed public C03 | 27 final controls refused without canonical/proof publication | Hashes are refreshed; semantic/physical checks, not stale hashes, reject them. No malformed input is executed as target code. |
| Independent result inspection | Complete independent rows, counts, identities and event order reconstructed from source and retained outputs | Read-only review adds no target calls, fixture builds or feature credit. |

There are 26 new input definitions, including eighteen EH/initializer inputs and
eight unsigned-comparison inputs. Final target execution covers 112 records per
format when the 86 affected records are included. These are input records, not
112 implemented language features. Earlier candidate runs are preserved separately
and are not added again to these final counts.

The two new fixtures are each compiled once and executed through a separate CLR
harness. The initial fixture has eight root calls and eighty predeclared checks;
the independent fixture has eighteen root calls and 162 checks. Final replay
reuses their exact PE and CLR observations. No fixture or CLR target is rerun merely
because Verifier identity changed.

## 2. Architecture and source ownership

The route follows the existing [exception protocol](runtime-semantics.md),
[C03 region contract](compiler-ir.md) and [static backend boundary](compiler-backend.md).
Installed Roslyn csc and .NET reflection/metadata supply actual source compilation,
method bodies, clauses, tokens and identities. Babel remains the existing static
JavaScript AST/printer dependency. No ordinary IL interpreter, fixture-answer table
or handwritten replacement for the CLR reference is introduced.

A separate `managed-eh-core-01` starts from 27 retained source/build/project files.
The old `interop-core-01` is unchanged. The research bundle/proof tags advance to
`korda.research.c03-bundle/3-managed-eh` and
`korda.research.c03-proof/3-managed-eh`, with profile `managed-eh-01-sync-i32`.
Public Contracts remains the compiled 807-type candidate 0.4.0; C03 wire 0.2 and
C07/C10 wire 0.3 do not change. Research admission/profile identity and public
contract version are separate facts.

| Component | Actual responsibility |
| --- | --- |
| `producer/EhRegions.cs`, `EhLayout` | Decode physical intervals, group clauses with the same protected interval, distinguish protected/filter/catch/finally arms, derive exact containment and reject crossing/ambiguous regions. |
| `producer/Body.cs`, `BodyBuilder` | Infer entry stacks, construct root-owned typed storage, nested public regions and complete leave paths, and lower actual operations with physical origins and effects. |
| `producer/ExceptionContext.cs`, `Importer.cs` | Close exact exception type/runtime dependencies, require actual initializers and classify constructor metadata. |
| `verifier/EhVerifier.cs` and existing checks | Independently reopen the pinned physical method; check region ownership, clauses, labels, entries, transfers, dependencies and effects against IL. |
| `consumer.mjs` | Accept the independently verified public C03/proof; emit root-owned local storage shared by static method/region closures. |
| `runtime-template.mjs` | Maintain dynamic activation/search/cleanup state and exact managed exception references for the emitted region closures. |

The offline build scripts compile the actual enumerated source files against the
176 installed net11.0 reference assemblies. They record source, reference and
output hashes. No restore or network package resolution is part of these builds.
Fixed-PE import requests have `Builds: []`; the consumer does not open target PEs.

### C03 representation and transfer rules

Each method owns root RegionId 1 and LifetimeId 1. Its LocalDefinitions and
IrExpressions live at the root; child RegionBodies reference the same storage and
have empty local/expression arrays. Node, region and handler identities remain
unique within the method. Physical BlockId is IL offset plus one.

A public TryStatement carries the actual protected body, ordered clauses, parent
region and optional finally body. FaultBody is null in this profile. The parent is
the nearest enclosing EH region whose physical arm contains this region, not an
enclosing-span guess. Each catch/filter has a
distinct root-owned ExceptionLocal: the actual catch type for typed catch, Object
for a filter. The runtime writes the original exception there before entry;
the entry spill loads that exact local. A filter's compiled isinst and Boolean
code perform its type test and decision.

| Physical operation | Public C03 representation and boundary |
| --- | --- |
| Ordinary branch | Same-arm Goto/If with no ExitRegions; structured protected entry requires an empty stack. |
| leave | Empty evaluation stack and complete inner-to-outer ExitRegions derived from both source and target arms. A nested leave may remain inside an outer finally. |
| endfilter | Store the normalized Boolean result, then jump to an arm-local completion label; FilterPlan reads that stored Boolean. |
| endfinally | Jump to the cleanup's arm-local completion label; no invented method return. |
| throw / rethrow | Actual exception operand / IsRethrow with no operand, respectively. Rethrow requires the active catch context. |
| isinst | AsInstance with exact resolved runtime type. |
| cgt.un on reference/null | Reference NotEqual. |
| cgt.un on Int32 values | Signed comparison of `(a XOR Int32.MinValue)` and `(b XOR Int32.MinValue)`, preserving unsigned order across the sign bit. |

Synthetic completion labels lie beyond the physical label range and retain the
matching real terminator's origin. Metadata default initialization is explicitly
distinct from executable IL-offset-zero operations. Filter/cleanup exits cannot
escape their arm; ordinary branches cannot invent cross-arm transfers. Other
unsigned relational branch forms remain refused in this finite importer.

### Independent admission and exact exception identity

Verifier reconstructs the physical EH layout separately. It joins the pinned PE,
MVID, actual MethodDef, IL bytes and clause metadata to the public tree; validates
clause order/type, parentage, handler uniqueness, root-owned storage, entry spills,
Boolean filter results, terminators, full leave exits and transitive effects; and
requires every physical conditional branch to have exactly one correctly mapped
public If with both successors. Physical ordinary branches must also map to their
real Goto. Public hash consistency alone cannot establish those relationships.

The finite runtime-owned partial type policy contains the actual CoreLib
Exception, SystemException, ArithmeticException, DivideByZeroException,
OverflowException, NullReferenceException and TypeInitializationException.
Only required types and their base closure are emitted. Exact assembly/module/
symbol identities, real base types and attributes govern matching. RuntimeTypePolicy
uses ManagedObject, CopyPolicy.Identity and IdentityObservable=true.

These declarations are opaque partial types. Their arbitrary constructors, fields,
properties, layout, serialization and reflection are not implemented by this
policy. Arithmetic operations add their actual fault-type dependencies; callvirt,
instance field access and explicit throw require NullReferenceException; an actual
static initializer requires TypeInitializationException. Dependencies also apply
to methods without an EH clause. Direct call on a null receiver does not acquire a
callvirt check merely because the new EH runtime exists.

## 3. Executable search, unwind and pending transfers

The emitted method contains static method/region functions sharing its typed
local slots, with statically emitted labeled blocks inside region dispatchers.
Block selection dispatches already emitted JavaScript operations; no IL
bytes, Producer-private instruction list or generic opcode loop runs at target time.
Normal, leave and return completions carry pending values through the enclosing
region functions. Actual code chooses the continuation from the verified C03.

1. Each dynamic entry registers a distinct activation with its invocation/frame,
   lexical region, ordered handlers and current phase. Recursive calls reuse a
   lexical definition but never an activation identity.
2. At the managed throw or fault point, while the faulting frames are still
   active, first-pass search examines eligible handlers before any pending
   managed cleanup. It carries the original
   managed error, selected activation/handler or unhandled outcome in an internal
   dispatch token. Propagating that token does not repeat search.
3. A filter runs above a search barrier. A nested exception may use handlers and
   cleanup established inside the filter; it cannot search below the barrier.
   Unhandled filter failure becomes false after its local cleanup, and search
   resumes with the original exception.
4. Second-pass unwind runs the actual intervening cleanup bodies. Only the selected
   dynamic activation enters its catch. A handler is no longer eligible for its
   own body; an exception from cleanup starts a new search and replaces the pending
   exception/handler rather than entering the stale selected catch.
5. Active catch state is stacked. Leaving a nested catch restores the enclosing
   exception used by rethrow. Explicit throw starts a new search with the actual
   operand reference. Pending return values survive nested cleanup and ordinary
   effects, with parent cleanup transfers restored correctly.
6. A managed exception escaping a root is unwrapped for the host; an internal
   dispatch token is not exposed as the application error. Exact managed error
   references remain associated with the registered runtime type descriptors.

Static initialization has an internal search boundary: an escaping initializer
failure is wrapped in TypeInitializationException before caller filters search.
This does not add a new public SearchBarrierKind. The executed case verifies the
wrapper and its inner type at one access. Its initializer has no finally; cached
failure re-entry and initializer cleanup are separate unexecuted combinations.

ForeignEntry/ForeignCall code retains distinct boundaries. Existing affected
native callbacks still execute and release correctly on this core. A new general
managed-origin → native → generated-callback round trip is not established merely
by the presence of those runtime paths; it remains the next connected experiment.

## 4. Complete fixture and input definitions

These are the actual two C# fixture sources, compiled with SDK 11.0.100 csc,
C# 15, nullable enabled, optimization and deterministic output, warnings as errors,
`/noconfig /nostdlib+`, and the 176 net11.0 reference assemblies. The installed
runtime is .NET 11.0.0; actual JavaScript execution uses Node v24.22.3. Harnesses
observe these fixed assemblies rather than rebuilding a second expected program.

### Initial two-root fixture

```csharp
using System;

namespace ManagedEhPreflight;

public static class Fixture
{
    public static int Trace;
    public static int FilterCalls;
    public static int FilterFaults;
    public static int FinallyCalls;
    public static int Catches;
    public static int Completed;
    public static Exception? FilterError;
    public static Exception? CaughtError;
    public static Exception? RethrownError;

    private static void Mark(int digit) => Trace = unchecked(Trace * 10 + digit);

    private static void Reset()
    {
        Trace = FilterCalls = FilterFaults = FinallyCalls = Catches = Completed = 0;
        FilterError = CaughtError = RethrownError = null;
    }

    private static int DivideWithFinally(int numerator, int divisor)
    {
        try
        {
            Mark(1);
            return numerator / divisor;
        }
        finally
        {
            FinallyCalls++;
            Mark(3);
        }
    }

    private static bool Filter(Exception exception, int policy)
    {
        FilterCalls++;
        FilterError = exception;
        Mark(2);
        if (policy == -1)
        {
            FilterFaults++;
            return 1 / (policy + 1) > 0;
        }
        return policy > 0;
    }

    public static int FilterFinally(int numerator, int divisor, int policy)
    {
        Reset();
        try
        {
            int value = DivideWithFinally(numerator, divisor);
            Completed++;
            Mark(4);
            return value;
        }
        catch (DivideByZeroException exception) when (Filter(exception, policy))
        {
            Catches++;
            CaughtError = exception;
            Mark(5);
            return -100;
        }
        catch (ArithmeticException exception)
        {
            Catches++;
            CaughtError = exception;
            Mark(6);
            return -200;
        }
        finally
        {
            FinallyCalls++;
            Mark(7);
        }
    }

    public static int CatchRethrow(int numerator, int divisor)
    {
        Reset();
        try
        {
            try
            {
                Mark(1);
                int value = numerator / divisor;
                Completed++;
                return value;
            }
            catch (DivideByZeroException exception)
            {
                Catches++;
                CaughtError = exception;
                Mark(2);
                throw;
            }
            finally
            {
                FinallyCalls++;
                Mark(3);
            }
        }
        catch (ArithmeticException exception)
        {
            Catches++;
            RethrownError = exception;
            Mark(4);
            return -300;
        }
        finally
        {
            FinallyCalls++;
            Mark(5);
        }
    }
}
```

The eight definitions below were specified before target execution. `F/C/H`
means FilterCalls/FinallyCalls/Catches. All calls return normally after the
listed source-level handling. Every row also checks the completion counter,
filter-fault counter and actual local exception-reference comparisons.

| Input | Root arguments | Return | Trace | F/C/H | Completed | FilterFaults | Same filter/caught; caught/rethrown |
| --- | --- | ---: | ---: | --- | ---: | ---: | --- |
| F-normal | `FilterFinally(21, 3, 1)` | 7 | 1347 | 0/2/0 | 1 | 0 | false; false |
| F-accepted | `FilterFinally(21, 0, 1)` | -100 | 12357 | 1/2/1 | 0 | 0 | true; false |
| F-rejected | `FilterFinally(21, 0, 0)` | -200 | 12367 | 1/2/1 | 0 | 0 | true; false |
| F-filter-fault | `FilterFinally(21, 0, -1)` | -200 | 12367 | 1/2/1 | 0 | 1 | true; false |
| F-type-miss | `FilterFinally(Int32.MinValue, -1, 1)` | -200 | 1367 | 0/2/1 | 0 | 0 | false; false |
| R-normal | `CatchRethrow(21, 3)` | 7 | 135 | 0/2/0 | 1 | 0 | false; false |
| R-rethrow | `CatchRethrow(21, 0)` | -300 | 12345 | 0/2/2 | 0 | 0 | false; true |
| R-type-miss | `CatchRethrow(Int32.MinValue, -1)` | -300 | 1345 | 0/2/1 | 0 | 0 | false; false |

### Independent eight-root fixture

The following separately authored combinations fix their source and eighteen
input definitions before compilation or target execution. They exercise the same
general runtime using additional control-flow, identity and numeric boundaries.

```csharp
using System;

namespace ManagedEhIndependent;

public static class Fixture
{
    public static int Trace, FilterCalls, FinallyCalls, Catches, Value;
    public static Exception? First, Second, Caught;
    private static void Mark(int digit) => Trace = unchecked(Trace * 10 + digit);
    private static void Reset()
    {
        Trace = FilterCalls = FinallyCalls = Catches = Value = 0;
        First = Second = Caught = null;
    }

    private static int InnerFinally(int divisor)
    {
        try { Mark(1); return 7 / divisor; }
        finally { FinallyCalls++; Mark(3); }
    }

    private static bool FilterWithCleanup(Exception error, int divisor)
    {
        First = error; FilterCalls++; Mark(2);
        try { return 1 / divisor > 0; }
        finally { FinallyCalls++; Mark(8); }
    }

    public static int FilterBarrier(int policy)
    {
        Reset();
        try { return InnerFinally(0); }
        catch (DivideByZeroException error) when (FilterWithCleanup(error, policy))
        { Caught = error; Catches++; Mark(5); return -100; }
        catch (ArithmeticException error)
        { Caught = error; Catches++; Mark(6); return -200; }
        finally { FinallyCalls++; Mark(7); }
    }

    private static bool Select(Exception error, int digit)
    {
        if (digit == 2) First = error; else Second = error;
        FilterCalls++; Mark(digit); return true;
    }

    private static int InnerReplace(int divisor, int cleanupDivisor)
    {
        try { Mark(1); return 7 / divisor; }
        finally
        {
            FinallyCalls++; Mark(3);
            Value = int.MinValue / cleanupDivisor;
            Mark(8);
        }
    }

    public static int Replacement(int divisor, int cleanupDivisor)
    {
        Reset();
        try { return InnerReplace(divisor, cleanupDivisor); }
        catch (DivideByZeroException error) when (Select(error, 2))
        { Caught = error; Catches++; Mark(5); return -100; }
        catch (OverflowException error) when (Select(error, 4))
        { Caught = error; Catches++; Mark(6); return -200; }
        finally { FinallyCalls++; Mark(7); }
    }

    private static bool AcceptDepth(Exception error, int depth)
    {
        First = error; FilterCalls++; Mark(depth + 4); return depth == 1;
    }

    private static int Recur(int depth, int divisor)
    {
        try
        {
            Mark(depth + 1);
            if (depth > 0) return Recur(depth - 1, divisor);
            return 7 / divisor;
        }
        catch (DivideByZeroException error) when (AcceptDepth(error, depth))
        { Caught = error; Catches++; Mark(depth + 7); return 100 + depth; }
        finally { FinallyCalls++; Mark(depth + 5); }
    }

    public static int Recursive(int depth, int divisor)
    { Reset(); return Recur(depth, divisor); }

    public static int NestedRethrow(int divisor, int nestedDivisor)
    {
        Reset();
        try
        {
            try { Mark(1); return 7 / divisor; }
            catch (DivideByZeroException error)
            {
                First = error; Catches++; Mark(2);
                try { Value = int.MinValue / nestedDivisor; }
                catch (OverflowException nested)
                { Second = nested; Catches++; Mark(3); }
                Mark(4); throw;
            }
            finally { FinallyCalls++; Mark(5); }
        }
        catch (ArithmeticException error)
        { Caught = error; Catches++; Mark(6); return -300; }
        finally { FinallyCalls++; Mark(7); }
    }

    public static int ExplicitThrow(int divisor)
    {
        Reset();
        try
        {
            try { Mark(1); return 7 / divisor; }
            catch (DivideByZeroException error)
            { First = error; Catches++; Mark(2); throw error; }
        }
        catch (ArithmeticException error)
        { Caught = error; Catches++; Mark(3); return -400; }
        finally { FinallyCalls++; Mark(4); }
    }

    public static int PendingReturn(int value)
    {
        Reset(); Value = value;
        try { Mark(1); return Value++; }
        finally
        {
            FinallyCalls++;
            try { Mark(2); Value += 10; }
            finally { FinallyCalls++; Mark(3); Value += 100; }
            Mark(4);
        }
    }

    public static int CctorFailure(int unused)
    {
        Reset();
        try { Mark(1); return InitFailure.Value; }
        catch (ArithmeticException error) when (Select(error, 4))
        { Caught = error; Catches++; Mark(5); return -600; }
        catch (TypeInitializationException error)
        { Caught = error; Catches++; Mark(2); return -500; }
        finally { FinallyCalls++; Mark(3); }
    }

    public static int UnsignedGreater(int a, int b)
    { Reset(); return (uint)a > (uint)b ? 1 : 0; }
}

public static class InitFailure
{
    public static int Divisor;
    public static int Value;
    static InitFailure() { Value = 1 / Divisor; }
}
```

`Min` and `Max` below are Int32.MinValue and Int32.MaxValue. `F/C/H` again counts
only the authored filter helper, finally bodies and catches. `D`, `O` and `T`
stand for the exact System.DivideByZeroException, System.OverflowException and
System.TypeInitializationException types. A dash is null. Each row checks all
five integer fields and exception-type/reference observations, not just Trace.

| Input | Root arguments | Return / unhandled error | Trace | F/C/H | Value | First/Second/Caught types | First= caught; Second= caught |
| --- | --- | --- | ---: | --- | ---: | --- | --- |
| B-filter-accept | `FilterBarrier(1)` | -100 | 128357 | 1/3/1 | 0 | D/—/D | true; false |
| B-filter-throws-with-cleanup | `FilterBarrier(0)` | -200 | 128367 | 1/3/1 | 0 | D/—/D | true; false |
| P-finally-replaces | `Replacement(0, -1)` | -200 | 123467 | 2/2/1 | 0 | D/O/O | false; true |
| P-cleanup-keeps-original | `Replacement(0, 1)` | -100 | 123857 | 1/2/1 | -2147483648 | D/—/D | true; false |
| R-dynamic-activation | `Recursive(2, 0)` | 101 | 321455867 | 2/3/1 | 0 | D/—/D | true; false |
| R-unhandled-root-unwrapped | `Recursive(0, 0)` | unhandled D | 145 | 1/1/0 | 0 | D/—/— | false; false |
| N-enclosing-rethrow-restored | `NestedRethrow(0, -1)` | -300 | 1234567 | 0/2/3 | 0 | D/O/D | true; false |
| T-explicit-throw-reference | `ExplicitThrow(0)` | -400 | 1234 | 0/1/2 | 0 | D/—/D | true; false |
| L-pending-return-through-cleanup | `PendingReturn(7)` | 7 | 1234 | 0/2/0 | 118 | —/—/— | false; false |
| I-cctor-wrapper-before-caller-filter | `CctorFailure(0)` | -500 | 123 | 0/1/1 | 0 | —/—/T | false; false |
| U-min-max | `UnsignedGreater(Min, Max)` | 1 | 0 | 0/0/0 | 0 | —/—/— | false; false |
| U-max-min | `UnsignedGreater(Max, Min)` | 0 | 0 | 0/0/0 | 0 | —/—/— | false; false |
| U-minus1-zero | `UnsignedGreater(-1, 0)` | 1 | 0 | 0/0/0 | 0 | —/—/— | false; false |
| U-zero-minus1 | `UnsignedGreater(0, -1)` | 0 | 0 | 0/0/0 | 0 | —/—/— | false; false |
| U-zero-equal | `UnsignedGreater(0, 0)` | 0 | 0 | 0/0/0 | 0 | —/—/— | false; false |
| U-min-equal | `UnsignedGreater(Min, Min)` | 0 | 0 | 0/0/0 | 0 | —/—/— | false; false |
| U-minus1-min | `UnsignedGreater(-1, Min)` | 1 | 0 | 0/0/0 | 0 | —/—/— | false; false |
| U-min-minus1 | `UnsignedGreater(Min, -1)` | 0 | 0 | 0/0/0 | 0 | —/—/— | false; false |

The initializer row additionally requires Caught.InnerException to have type D.
Its authored FilterCalls is zero, while the public filter arm still executes its
isinst and returns false for T. It would be incorrect to report zero C03 filter
entries. The eight unsigned rows each execute actual uint comparison from the PE;
a Boolean-only filter normalization example would not establish high-bit ordering.

### Independently observed event order

Each independent format records 218 EH events: 34 activations, fifteen searches,
thirteen created managed errors, eleven barriers and twenty cleanup transfers.
The read-only reviewer independently reconstructs every event field, including
frame, activation, handler, error, dispatch and parent-transfer identities. This
is a source-specific observation model, not a second implementation of EH.

| Source path | Event and identity relationship checked |
| --- | --- |
| Filter with local cleanup | Trace 128357 or 128367 places filter cleanup before the original callee unwind. A temporary filter error cannot enter an outer handler. |
| Replacement from finally | Two handlers are selected across two searches, but the stale DivideByZero handler never enters; the Overflow handler receives the second error. |
| Recursive entry | Three frames share lexical Recur/region definitions while six activation identities differ; the middle recursive handler catches. |
| Nested catch then rethrow | Inner Overflow catch completion restores the enclosing DivideByZero reference and error ID. |
| Explicit throw | A new search retains the same actual error object and First/Caught reference equality. |
| Pending return | Return 7 survives Value changing to 118; nested cleanup transfers have the correct parent relationship. |
| Initializer failure | Raw arithmetic search stops at the initializer boundary; caller search receives the wrapper and its inner error. |

All recorded method frames, activations, handler scopes, barriers and pending
transfers are empty after each completed root call. Host field reads occur after
the target snapshots and are counted separately from actual managed-body calls.
The independent CLR harness captures type, inner type and local reference flags;
no full message, HResult, localized text or stack equality with CLR is claimed.

## 5. Preserved failures and the correction actually made

| Actual stage | Observed failure | Correction and evidence boundary |
| --- | --- | --- |
| Frozen old-core import | Both EH roots refuse at metadata/IL import with `PROFILE: exception regions ...`; no canonical, proof or JavaScript exists. | The old guard remains. A separate core implements the missing producer, verifier and executable runtime stages. |
| Initial new import | Filter IL contains previously unsupported cgt.un. | General Int32 unsigned-order lowering is added; eight independent high-bit/equality inputs execute it. It is not a filter-result special case. |
| Independent fixture import | The first canonical is rejected at `CCTOR_OWNER`. | MethodBase.IsConstructor was false for the reflected .cctor. Producer now recognizes ConstructorInfo and uses IsStatic to distinguish static/instance constructors. The Verifier gate remains. |
| First consumer attempt | `UNTRUSTED_PROOF_ARTIFACT_PATH` for the newly pinned protocol/verifier build scripts. | Register the two exact trusted roles/paths. No target executes in this failed emission. No unrestricted path trust is added. |
| First affected admission | Five old generic/owner publications fail internally when the physical System.Object..ctor method is resolved; the foreign publication passes. | CoreLib cannot be loaded through that ordinary AssemblyLoadFrom route. Resolve its exact identity through the already loaded typeof(object).Assembly, still checking file hash, MVID, token and body. All six unchanged C03 inputs then pass. |

The wrong .cctor canonical is
`8297049a24f370e350c95d4aa177a1b9257611aadfaa4fd03de79962d3d804d3`;
its retained refusal is
`91b59637f59f8f7769bd923cd672423db2ad1037b242c80cb679f0f5b84b9fed`.
The repaired canonical is the final independent canonical in §6. The fixed PE,
source-level input definitions and CLR observations are unchanged.

### Three actual false admissions

Independent inspection produced three schema-valid malicious C03 inputs whose
content/dependency hashes were refreshed. The then-current Verifier actually
accepted them and wrote canonical/proof. The final Verifier rejects the exact
same input bytes. Those wrongly admitted artifacts are preserved locally and were
never executed as generated targets.

| Malicious change | Identical before/after input SHA-256 | Final refusal |
| --- | --- | --- |
| Retarget CatchClause.ExceptionLocal to an unused same-type local while the entry spill still reads the old local | `57fd606e1412c379ba3d671aa1013758c43f130aef7daca144088aab47e14786` | EH_ENTRY_EXCEPTION_LOCAL_LINEAGE |
| Move actual InitLocals default stores behind the Try | `7a44cf02907b0b276862aa10e583645dcca3578caa6800bb85f7fb99e7c94ce1` | EH_INITIALIZER_PLACEMENT |
| Delete an entire physical conditional If in a filter | `18d40c40feefe2e5b8f6056bac9eec7779f224d22630a5ed6977068dbfb5a64f` | EH_PHYSICAL_CONDITIONAL_COMPLETENESS |

The chronology matters. The first attempt ran only two controls and wrongly
accepted both. The repaired two were refused; the then-complete 26-control matrix
was refused. A newly added missing-If control subsequently exposed the third
false admission. Its identical bytes were refused after the branch-completeness
repair. All 27 were then refused, and all 27 ran again on the final Verifier after
the separate CoreLib loading repair. It would be false to describe an initial
27-control run, or to count these repeated controls as new definitions.

The initial verifier source snapshot was reconstructed from the actual changes
and checked file by file against its old receipt. Its original DLL was not
separately copied; the actual recorded DLL hash and wrongly accepted proofs remain.
Later intermediate source and DLL snapshots are retained. Only final proofs are
consumed by the final target publications.

The independent mutation implementation first round-trips the unmodified baseline
with no byte/hash change. After mutation it refreshes known body/method/field/type/
runtime-policy dependencies and runtime catalog content. A modified root with no
incoming body dependency can correctly have zero dependency hashes to update.
Every final control reaches a semantic refusal, exits 4, and writes neither
canonical nor proof. The first observed rule is recorded below; it does not mean
all later rules were independently reached.

| Final control | First actual refusal |
| --- | --- |
| entry-local-retarget | `EH_ENTRY_EXCEPTION_LOCAL_LINEAGE` |
| metadata-initializer-after-try | `EH_INITIALIZER_PLACEMENT` |
| missing-physical-conditional | `EH_PHYSICAL_CONDITIONAL_COMPLETENESS` |
| wrong-parent | `EH_REGION_PARENT_OR_ID` |
| missing-physical-clause | `EH_CLAUSE_COUNT` |
| wrong-catch-type | `EH_EXACT_CATCH_TYPE` |
| wrong-clause-order | `EH_EXCEPTION_LOCAL_TYPE` |
| duplicate-handler-id | `EH_HANDLER_ID_OR_LOCAL` |
| leave-no-exits | `EH_LEAVE_EXIT_REGIONS` |
| leave-reversed-exits | `EH_LEAVE_EXIT_REGIONS` |
| leave-enters-handler | `EH_LEAVE_TARGET_PATH` |
| ordinary-cross-arm | `EH_CONDITIONAL_SUCCESSORS` |
| ordinary-spurious-exit | `EH_ORDINARY_BRANCH_ARM` |
| filter-nonboolean | `FILTER_BOOLEAN` |
| filter-result-constant | `EH_FILTER_RESULT_STORAGE` |
| finally-method-return | `EH_RETURN_SCOPE` |
| filter-completion-fake-origin | `EH_LABEL_ARM` |
| physical-method-token-swap | `EH_ACTUAL_METHOD_IDENTITY` |
| physical-origin-byte-mismatch | `BINARY_ORIGIN` |
| catch-expression-moved-root | `EH_EXPRESSION_ARM` |
| exception-policy-identity | `EXCEPTION_RUNTIME_POLICY` |
| exception-wrong-base | `CONVERSION_TYPE` |
| exception-wrong-attributes | `EXCEPTION_ACTUAL_ATTRIBUTES` |
| missing-catch-runtime-dependency | `MISSING_DEPENDENCY` |
| filter-child-effects-omitted | `CHILD_EFFECTS` |
| divide-throw-effect-omitted | `DIVIDE_EFFECT` |
| rethrow-explicit-flag | `EH_THROW_PHYSICAL_OPCODE` |

Two observer-only corrections are also retained. The first old-core preflight
reader omitted the actual `PROFILE:` prefix in its assertion; fixing that reader
completed the second import attempt without rerunning CLR. The independent
JavaScript result reader initially required a returned-source hash for every
consumer load. Its first failed review is preserved: twelve emitter loads have
returned-source hashes, but jsesc's CommonJS record supplies a disk hash only.
Neither correction rewrites target code, definitions or an executed failure.

## 6. Final artifact and review identities

All final new-fixture targets, affected targets and 27 malformed controls use the
same final Verifier identity. Both legal canonicals remain byte-identical to their
Producer outputs; proofs and recipe identity are refreshed for the repaired
Verifier. Earlier successful executions are retained under their earlier proofs
and are not claimed as acceptance of the final binary.

| Artifact | SHA-256 or exact identity |
| --- | --- |
| Public Contracts DLL | `7d0009720220cb14860aa0a53a1a05526918bbe2c54676f18d4f6f9602be64bc` |
| Protocol DLL | `8475b6ecdcc6260348d8d0e39d0e7c7b1e1d640c95ec79cc47115bf6b612468b` |
| Producer DLL | `e33c5b3682f4d5707adb4b3090bbbb876a87979e8ef3cf1a62122f5b62fe8da4` |
| Final Verifier DLL | `b13d52fecb4fde61a058911eca084c5cc367f2cddf29b739b1d900477becd88c` |
| Initial fixture PE | `d94f69bc92549c508c9c11bda7161083299323d4b487ddc269cfb6a4b8937cde` |
| Initial fixture canonical | `f17cc143ee35c188c513291b53f4bf4bd2f991b4222333095f5afba9cc17d760` |
| Initial fixture final proof | `35e99a968bbeff9f88e74f3cadd9a031083fdae2ad904e63ededb9757b882eaf` |
| Initial fixture final manifest | `1a0f90554a5017d23dae7602a25577a4c28f354de02d17adad828d2680464d72` |
| Independent fixture PE | `e7ce8a8282d26613990a7936ba0cbb096206ebd5f728595f75008a7bf0296f65` |
| Independent fixture canonical | `29baa3ab1c7314273f245d79cc9947108bc8dc9fc369cf9860a1f8d04ffa69d4` |
| Independent fixture final proof | `403f46a9ddcad8ae9556c01a47519a75cf86f5fae6b46e468f6e1720423aaa97` |
| Independent fixture final manifest | `2b9d488a393dd82b860382166de8be835e0cc5066e650027401a376c45a48bd9` |
| Final 27-control receipt | `3c0b5b5f5a59f9995b49e5bcf04c1700b6deee776986a8dcf5e5e3988fbbefe3` |
| Final original-eight execution receipt | `6bc833780e7f243ca5907316331322c5646a941836751770d1fa194203f5150d` |
| Final independent-eighteen execution receipt | `8429b86c9156c4495817be039c214041ec71726b6d55c438673f2d747c207bd8` |
| Independent final eighteen-input review | `07884366155f8ba556c46a7318cd0e82e90ab4ccd23b14c2ad4cf91f6b8521ba` |
| Independent final original-eight review | `a5b743442783ea82798a25c104797e6cad2c1b1e6d92f12e5f7fc9e2ef68f797` |
| Independent Verifier result summary | `1a4353271727b0c5b1c7cb4ad19216f39649b42a117433671e22f982920fc5a5` |
| Initial fixture MVID | `7fc549f4-7fb9-4739-a3fd-94a6d4e86072` |
| Independent fixture MVID | `22ce187d-0ebb-46a4-bc51-c1a7c520b624` |
| Final new-fixture and five non-native affected recipe fingerprint | `234776eafc46e1c7b080131927cb0caec949df83c341a412f7a6964308b9649a` |

Each final proof's nineteen artifact pins resolve to its actual six Verifier C#
sources, five protocol sources, the contracts/protocol/verifier binaries, two
project files, two local compiler scripts and identity module. The project source
lists and offline builds include the new files. Source verification checks actual
build receipts, not an unrelated project file or an assumed binary freshness.

The final initial-eight execution retains 240 input pins and seven publication
pins unchanged. Each format has eight roots, 59 managed-body calls, 72 host field
reads and 142 EH events. The final independent-eighteen execution retains 224
input pins unchanged; its separate read-only reviewer checks 432 assets, 1,006
assertions and all 218 events per format. Every retained execution pin also
matches the live final inputs at review time. Assertion counts include pin and
identity checks and are not coverage counts.

A separate Verifier-owner read-only review checks all sixteen original-eight
format rows against retained CLR and prepared expectations, recounts body/field/
event totals, verifies 96 actual returned-source loads and rehashes 466 distinct
files. Its source-aware checks include the filter's temporary error versus the
original handler error and the same-reference rethrow. It executes no target or
compiler. In F-type-miss the C03 filter arm runs its type guard but does not call
the authored Filter method; R-type-miss instead misses a typed catch.

The independent-eighteen reviewer authored the experimental backend but did not
author the coordinator's fixture, input expectations or runner. The review derives
source effects and full event relationships without invoking the author's
comparator or executing any target. This is independent result checking, not an
independently implemented runtime. All seventeen manifest method headers and
21 static EH region sites join the public C03; the target loader observes five
ESM files per format, each with returned-source, disk and publication hashes equal.
The emitter's twelve returned-source observations and one CommonJS disk-only
observation retain their distinct meanings.

## 7. Affected execution on the final core

The shared core changed, so earlier publications require affected replay. Six
fresh import requests retain their original Scope, fixed PEs and input-definition
bytes, changing only the research profile and runtime-source binding. Three
closed generic owner cases and the null direct-call/callvirt cases make five
publications; F01–F04 and C01/P01 share the sixth foreign fixture publication.
The original provider, generated binding/header and original package bytes remain
fixed. All six imports, final admissions and emissions complete.

Twenty-two fresh target processes pass **86 existing records per format**. The
33 generic/owner/null records compare directly with retained same-fixed-PE CLR
observations. The 53 F/C/P records compare with their retained previously validated
generated observations and unchanged definitions. Across publications, callback keys join by their exact decoded native-callback/
module/id identity from both pinned manifests; only the publication ABI-content
suffix differs. Diagnostic JavaScript stack paths and line numbers are excluded.
Error kinds, names, messages, managed descriptors, HResults, inner errors and
in-run reference relationships remain compared. Their earlier raw-native and
CLR reference lanes retain their historical identities; no new native or CLR
reference executes in this regression.

| Group per format | Existing records | Actual managed-body calls | Meaning |
| --- | ---: | ---: | --- |
| Generic/owner/null | 33 | 202 | Actual fixed-PE roots and dependent bodies; direct call and callvirt null behavior stay distinct. |
| F01–F04 | 36 | 34 | Prior callback-fault schedules, with nine actual generated callback bodies. |
| C01/P01 | 17 | 12 | Prior conversion/provider failures, recovery and release; four callback-entry attempts include only two actual callback bodies. |
| Total | 86 | 248 | Existing records on the changed core; zero new input-definition credit. |

Each format records thirteen callback-entry attempts across the foreign schedules
and 87 target loader observations. The foreign publication has recipe
`4d6c67ab6dc90d393632be180bc27253d5a045dda9de60c93f97cfede3328ca7`:
its pinned native-provider/header content differs from the non-native recipe,
while compiler/runtime source and final Verifier components match. The root
reader initially assumed all recipes should be equal; that failed reader check
is retained and corrected without changing a publication or running another target.
The 376 execution input pins remain unchanged;
1,138 comparison assertions pass. New EH activations, frames, handlers, barriers
and pending transfers are empty at the recorded top-level completion points.
Those finite checks do not establish collection timing or leak freedom.

The target-execution receipt is
`75c5f2ece78775d20c570268f6601a0c9caa07cdd3fb053f1c181f408937cd43`;
its separate result comparator is
`7fb00c44609bc543094f9708858f7f7cdb1ffa8ddcd06f6479d3d0817ed343f3`.
The five initial CoreLib-loading refusals remain separate from this successful
final execution. No new target failure or backend repair was hidden in the replay. The root's
separate read-only artifact review verifies all 376 current pins, 174 actual target
source loads, six proof/manifest/recipe joins and the two exact fixture sources;
its receipt is `d02843ca7ce530402b5030ccd831a7ace5ea31c7cfca5b54dae44374d81ceee1`.
The final source seal confirms all 275 preflight, 260 prior generic-core and 261
prior interop-core pins still match, including the 93 frozen interop-core files.
Its receipt is `65981d6b19c822820e4fd5f999293c16060e258050c9d6dea571366edbb182b3`.
A local disk-summary script's syntax typo is retained as an observer-only failure;
its correction runs no target or compiler stage.

## 8. Reproduction and remaining boundaries

Reproduction starts from the complete sources and input definitions above, the
pinned SDK/runtime, public contracts and original package/fixture publications.
Build the experimental protocol, Producer and Verifier with their enumerated
offline source/reference lists. Import each exact PE with a no-build request,
verify the resulting public canonical against that PE, then pass only the final
canonical/proof to the static consumer. Run each declared format in its specified
fresh-process layout and capture the actual returned module source. Compare
retained CLR fields/types/reference flags and source-specific EH events with their
own stated observation boundaries. A new binary or recipe requires its own proof
and affected execution, even when its source-level result looks unchanged.

The admitted evidence is finite synchronous typed catch/filter/finally, explicit
leave/throw/rethrow, exact partial exception identities, the stated initializer
wrapper case and the eight unsigned comparisons. It is not a proof of arbitrary
IL-to-C03 semantic equivalence: physical branch/region checks and typed effect
consistency do not establish every arbitrary expression's instruction-by-instruction
meaning. The public C03 pipeline and full product acceptance remain separate.

Fault handlers, async/await EH and suspension, broader exception constructors and
members, cached initializer failure/re-entry, initializer cleanup combinations,
arbitrary interval layouts, general managed/native round trips and full reference/
value/generic/array/interface behavior remain active work. The older twenty-one
object controls remain unexecuted. The older twelve native-admission controls and
larger historical corpus are not silently accepted by this rebuilt extension.

No BCL member is added to the historical **529-key/524-row** union. Public contract
versions, strong React Props direction, Linux scope, all 75 planned-candidate task
states and implementation authorization remain unchanged. Temporary source tools,
PEs, logs, raw output, generated publications and receipts stay outside the formal
repositories; the source definitions in this article document the finite research
experiment, not a production implementation.

Next connect the accepted synchronous mechanism to managed-origin native calls
and callbacks with typed wrapper/exception identity, add the missing initializer
cleanup/re-entry combinations, and continue exact generic/reference behavior,
original .NET body closure and generated Full Stack transport. Publication and
Document CI are review checkpoints within that continuing research.
