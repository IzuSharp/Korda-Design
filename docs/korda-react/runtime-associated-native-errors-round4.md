# Associated native errors through nested generated callbacks

Status: connected research on the frozen managed/native core; complete research
acceptance remains open. Linux x64 and the pinned Node host are the actual scope.
The mechanism extends the evidence in
[managed/native exception round trips](runtime-managed-native-eh-round4.md).
Public contracts and product implementation authority are unchanged.

## 1. Question and evidence boundary

The previous four native definitions establish an initial native wrapper and the
return of an originally managed error. They do not exercise the reverse
association of an already-created wrapper, its second import, or restoration of
the original native error at the generated root's host boundary. Those routes
exist in the frozen implementation but require actual connected observations.

This increment defines four new schedules through one newly compiled fixture.
The generated callback itself calls the original native merge function with a
previously registered faulting view. The inner native failure therefore occurs
while both an outer managed call and a real native callback boundary are active.
After the first wrapper is caught, the callback rethrows it, consumes it, or
replaces it with an actual arithmetic error. One outer handler also rethrows to
the host. This separates error identity from completion, cleanup and native
state effects.

The same final Producer, Verifier, consumer and runtime from the fourteenth
publication are used. The retained TypeScript graph, accepted C07 facts, binding
PE, C06 header and dual-alias provider are unchanged. The header keeps its actual
semantic scope `managed-native-eh-next-01`; the new fixture has its own assembly
and namespace. No TypeScript Program, binding build, core build or old target
corpus is rerun for these new input definitions.

The first actual consumer and all eight fresh generated target processes pass.
Each static format executes four new records, eight generated roots and 65 real
managed bodies. Exact associations, same-runtime references, full source-derived
event sequences, successful release and final drained runtime state agree.
There are 1,580 target comparison checks, followed by a separate read-only
independent review. No fixture, expectation, backend or runtime is repaired
after target execution. One earlier pin-inventory reader failure occurs before
any consumer or target; its separate preservation and correction are recorded
below.

| Actual per-format quantity | Count |
| --- | ---: |
| New definitions / fresh target processes | 4 / 4 |
| Generated roots / real managed bodies | 8 / 65 |
| Generated callback bodies, setup plus main | 12 + 4 |
| Runtime helper calls / native invocations | 87 / 16 |
| EH / interop / foreign-error events | 311 / 210 / 18 |
| Typed fixture-field reads, setup plus final observation | 4 + 124 |
| Actual returned-source files across target processes | 48 |

The narrow CLR reference invokes the new fixture's real Divide method twice.
Two independent original-package references observe native rethrow and swallow
paths. Neither is a substitute CLR implementation of a native InternalCall or a
whole-program managed/native equivalence oracle. The generated targets execute
the actual C03-derived static bodies and original package functions.

## 2. Complete new fixture and native input

The nine source/definition inputs and 45 retained dependency pins are sealed
before compilation or reference execution. The preparation seal is
`7178ad8b3858540b9753d9e88a3d435124023e8cf4ac8b10c21d56aa405d6677`.
Only this fixture is newly compiled, using the retained Roslyn C# 15 compiler,
.NET SDK 11.0.100, 176 installed net11.0 reference assemblies and the unchanged
generated binding assembly. The fixed PE is not rebuilt between its reference,
import, admission and target stages.

### Complete fixture source

```csharp
#nullable enable
using System;
using Korda.ManagedNativeEhNext01.Generated;

namespace ManagedNativeEhAssociated01;

// Prepared new input only. Reuses the already accepted binding PE and header.
// It is not compiled or executed by the preparation/sealing workflow.
public static class AssociatedWrapperFixture
{
    public static int Trace, Phase, PreparedCallbacks, Mode, CallbackAttempts;
    public static int CallbackCatches, CallbackRethrows, CallbackSwallows;
    public static int CallbackReplacements, CallbackFinally, CallbackCompleted;
    public static int AfterNestedNative, GenericFilterCalls, GenericCatches;
    public static int ArithmeticFilterCalls, ArithmeticCatches, OuterFinally;
    public static int AfterOuterNative, HostRethrows, Releases, Divisor;
    public static int ReplacementValue, Result, FilterSawCallbackFinally;
    public static View_DemoState? FaultView, OuterView;
    public static Unsubscribe? Handle;
    public static Exception? FirstWrapper, Replacement, Filtered, Caught;

    private static void Mark(int digit) => Trace = unchecked(Trace * 10 + digit);
    private static int Divide(int divisor) => 21 / divisor;

    public static int Install(int unused)
    {
        Phase = PreparedCallbacks = 0;
        FaultView = OuterView = null;
        Handle = NativeProvider.subscribe(new StateListener(Observe));
        return 1;
    }

    private static void Observe(View_DemoState state, View_DemoState previousState)
    {
        if (Phase == 0)
        {
            PreparedCallbacks++;
            if (PreparedCallbacks == 1) FaultView = state;
            if (PreparedCallbacks == 2) OuterView = state;
            return;
        }

        CallbackAttempts++;
        Mark(2);
        try
        {
            NativeProvider.mergeState(FaultView!);
            AfterNestedNative++;
        }
        catch (Exception error)
        {
            // This strong field keeps the wrapper live across export/reimport.
            FirstWrapper = error;
            CallbackCatches++;
            Mark(3);
            if (Mode == 3)
            {
                CallbackSwallows++;
                Mark(0);
            }
            else if (Mode == 4)
            {
                CallbackReplacements++;
                Mark(9);
                try
                {
                    ReplacementValue = Divide(Divisor);
                }
                catch (ArithmeticException replacement)
                {
                    Replacement = replacement;
                    throw;
                }
            }
            else
            {
                CallbackRethrows++;
                Mark(4);
                throw;
            }
        }
        finally
        {
            CallbackFinally++;
            Mark(5);
        }

        CallbackCompleted++;
        Mark(6);
    }

    private static bool SelectGeneric(Exception error)
    {
        Filtered = error;
        GenericFilterCalls++;
        FilterSawCallbackFinally = CallbackFinally;
        Mark(6);
        return true;
    }

    private static bool SelectArithmetic(ArithmeticException error)
    {
        Filtered = error;
        ArithmeticFilterCalls++;
        FilterSawCallbackFinally = CallbackFinally;
        Mark(6);
        return true;
    }

    public static int Run(int mode)
    {
        Trace = CallbackAttempts = CallbackCatches = CallbackRethrows = 0;
        CallbackSwallows = CallbackReplacements = CallbackFinally = 0;
        CallbackCompleted = AfterNestedNative = GenericFilterCalls = GenericCatches = 0;
        ArithmeticFilterCalls = ArithmeticCatches = OuterFinally = AfterOuterNative = 0;
        HostRethrows = Releases = Divisor = FilterSawCallbackFinally = 0;
        FirstWrapper = Replacement = Filtered = Caught = null;
        ReplacementValue = Result = 777;
        Mode = mode;
        Phase = 1;
        try
        {
            Mark(1);
            NativeProvider.mergeState(OuterView!);
            AfterOuterNative++;
            Mark(7);
            Result = 100;
            return Result;
        }
        catch (ArithmeticException error) when (SelectArithmetic(error))
        {
            Caught = error;
            ArithmeticCatches++;
            Mark(7);
            Result = -300;
            return Result;
        }
        catch (Exception error) when (SelectGeneric(error))
        {
            Caught = error;
            GenericCatches++;
            Mark(7);
            Result = -200;
            if (Mode == 2)
            {
                HostRethrows++;
                Mark(0);
                throw;
            }
            return Result;
        }
        finally
        {
            OuterFinally++;
            Mark(8);
            Handle!();
            Releases++;
            Handle = null;
            Mark(9);
        }
    }
}
```

The seven real methods are Mark, Divide, Install, Observe, SelectGeneric,
SelectArithmetic and Run. The fixture declares 24 integer and seven reference
fields. `FirstWrapper` deliberately keeps the first wrapper strongly reachable
through export and reimport. No observation depends on WeakRef collection timing.
The nested arithmetic catch in mode four executes a real `rethrow`, even though
the separate `CallbackRethrows` application counter remains zero in that mode.

### Complete host data factory

```javascript
// Data/observation factory only. No provider import, callback, wrapper or store.
export function createHostInputs() {
  const retainedNativeError = new Error('prepared associated-wrapper ownKeys failure');
  const target = {count: 10, label: 'fault'};
  const ordinaryOuter = {count: 20, label: 'outer'};
  const current = {count: 30, label: 'current'};
  let ownKeysCalls = 0;
  const faultProxy = new Proxy(target, {
    ownKeys() {
      ownKeysCalls++;
      throw retainedNativeError;
    }
  });
  return {faultProxy, ordinaryOuter, current, retainedNativeError,
    readOwnKeysCalls: () => ownKeysCalls};
}
```

This factory supplies objects, a retained Error and an observation counter. It
imports no provider and implements no managed callback, wrapper, store or error
conversion. The same retained Error is thrown only by the real proxy ownKeys
trap reached from original Object.assign. Setup uses three original
setState(value, true) calls, which replace state directly and never enumerate
the fault proxy. The first two phase-zero generated callbacks save FaultView and
OuterView; the third leaves the supplied current object in the store.

For the main action, Run invokes original mergeState with OuterView. The original
store commits a new ordinary merged object before delivering Observe. Observe's
nested merge with FaultView reaches the sole ownKeys trap and fails before its
own state assignment or listener delivery. Thus the outer state has committed
even when the surrounding generated operation later throws. All four schedules
require final shape `{count: 20, label: 'outer'}` in a new object distinct from
all three input objects, one main callback and one ownKeys call. There is no
nested callback and `AfterNestedNative` remains zero.

## 3. Exact schedules and source-derived observations

Each case and format uses a fresh process. After one generated Install root and
three host replacement updates, the host reads PreparedCallbacks once and
requires three. It then invokes Run(mode) once. A separate final observation
reads all 31 fixture fields after the action; no observation invokes a generated
method or changes the event arrays. There is no host recovery or extra release.

| Definition | Mode and callback action | Outer completion | Trace | Main/total managed bodies |
| --- | --- | --- | ---: | ---: |
| A01 | 1: catch and rethrow the first wrapper | Generic filter/catch returns -200 | 123456789 | 12 / 16 |
| A02 | 2: same callback rethrow; outer catch rethrows | Host receives the exact retained raw Error | 1234567089 | 13 / 17 |
| A03 | 3: catch and consume the first wrapper | Callback completes; outer merge returns 100 | 123056789 | 11 / 15 |
| A04 | 4: Divide(0) replaces the wrapper; nested arithmetic catch rethrows | Arithmetic filter/catch returns -300 | 123956789 | 13 / 17 |

Every case has four setup body entries: Install and three Observe calls. Main
body counts include actual Mark and selected filter calls; helper dispatch and
field observations are not counted as managed bodies. A04's Divide contributes
one actual body. A typed filter arm can execute its generated type guard while
skipping the user filter method: A01/A02 have no SelectArithmetic call, and A04
selects the earlier arithmetic clause without reaching SelectGeneric.

The trace digits follow the complete source. In A02, digit zero is the outer
rethrow marker and appears before outer-finally digits eight and nine. In A03,
digit zero is the callback swallow marker, followed by callback cleanup, callback
completion and normal outer completion. A04's digit nine inside the callback
marks replacement before Divide fails; the last nine still marks successful
release and handle clearing.

### Full scalar outcomes

The following table specifies every varying integer field. In every case:
Phase=1, PreparedCallbacks=3, CallbackAttempts=1, CallbackCatches=1,
CallbackFinally=1, AfterNestedNative=0, OuterFinally=1, Releases=1, Divisor=0 and
ReplacementValue=777. Mode is the case's input. Trace is listed above.

| Field | A01 | A02 | A03 | A04 |
| --- | ---: | ---: | ---: | ---: |
| CallbackRethrows | 1 | 1 | 0 | 0 |
| CallbackSwallows | 0 | 0 | 1 | 0 |
| CallbackReplacements | 0 | 0 | 0 | 1 |
| CallbackCompleted | 0 | 0 | 1 | 0 |
| GenericFilterCalls / GenericCatches | 1 / 1 | 1 / 1 | 0 / 0 | 0 / 0 |
| ArithmeticFilterCalls / ArithmeticCatches | 0 / 0 | 0 / 0 | 0 / 0 | 1 / 1 |
| AfterOuterNative | 0 | 0 | 1 | 0 |
| HostRethrows | 0 | 1 | 0 | 0 |
| FilterSawCallbackFinally | 1 | 1 | 0 | 1 |
| Result | -200 | -200 | 100 | -300 |

FaultView and OuterView remain distinct registered views. Handle is null after
the original returned off succeeds once. FirstWrapper is always a non-null,
registered exact CoreLib System.Exception with a private native cause strictly
equal to the retained host Error. It is not that raw Error and its InnerException
does not contain the raw cause.

| Reference property | A01 | A02 | A03 | A04 |
| --- | --- | --- | --- | --- |
| FirstWrapper === Filtered === Caught | true | true | Filtered/Caught null | false |
| Replacement | null | null | null | exact DivideByZeroException |
| Replacement === Filtered === Caught | inapplicable | inapplicable | inapplicable | true, all non-null |
| Replacement distinct from FirstWrapper | inapplicable | inapplicable | inapplicable | true |
| Replacement native cause | inapplicable | inapplicable | inapplicable | absent |
| Host thrown object === retained raw Error | no throw | true | no throw | no throw |

Nullable guards are part of the observer: two null fields are not reported as
successful exception-identity evidence. A04 retains both the first wrapper and
its separate managed replacement, making accidental reuse of the old cause
observable.

## 4. Existing algorithm exercised by the new composition

The implementation ownership and public contracts remain those in
[the preceding source map](runtime-managed-native-eh-round4.md#source-ownership-and-actual-call-route).
Producer imports the real PE/EH regions into public C03; the independent Verifier
reopens the exact physical metadata and validates body contents. The consumer
emits ordinary and compact static JavaScript through Babel. No IL interpreter,
fixture-answer table or host implementation of Observe runs at target time.

The accepted three-module bundle contains seventeen methods, seven managed
bodies, 1,004 expressions and two entry roots. Observe has three exact exception
regions: an inner arithmetic catch, its enclosing generic catch, and callback
finally. Run has its filtered catches inside an outer finally. The final
Verifier independently checks these physical clauses and their public region
representation; the declared input is not treated as proof of its own legality.

The runtime uses these already-frozen functions:

| Function / storage | Actual responsibility |
| --- | --- |
| `withNativeInvocation` | Capture failure of the actual Reflect.apply and its owning managed frame; leave its ForeignCall segment/barrier before import and renewed search. |
| `wrapForeignError` | Return a registered managed error unchanged; otherwise require the finite exact native profile, reuse a live associated wrapper or create one exact System.Exception. |
| `nativeErrorCauses` / `nativeErrorWrappers` | WeakMap wrapper-to-private-cause and WeakMap raw-error-to-WeakRef-wrapper associations. No native name, message or coercion establishes managed type identity. |
| `withForeignSegment` | Run callback cleanup, export a registered managed exception through the actual ForeignEntry contract, then leave its segment/barrier before native propagation. |
| `restoreForeignError` | Use the exact declared helper and private association to return the raw cause; an unassociated registered managed exception remains itself. |
| `exportHostException` | Restore an associated raw cause after generated root cleanup, before that root frame's final pop. |
| `hostForeignErrorCause` | Read the private association for observation only; it changes no public contract, generated body count or native carrier. |

For A01/A02, the first native import creates E1 for raw N1. Callback catch stores
E1 strongly. After rethrow and callback finally, callback export restores N1.
The outer original native invocation throws N1; only after its ForeignCall has
left does the outer import find the same live E1. The selected outer filter and
catch therefore see the first wrapper. A02 performs one further host export
after outer finally and successful off. Its host witness is direct strict
equality with the retained creation-point object, in addition to event IDs.

A03 consumes E1 in the callback. The original outer merge completes without a
second import or error export. A04 creates managed E2 in Divide, keeps E1 in its
field, and exports E2 as an unassociated registered managed error. The outer
import returns E2 itself. It must neither restore N1 nor select the generic
wrapper's nominal type in place of the arithmetic replacement.

These identity relationships are within one runtime instance and the observed
strong-retention interval. They do not promise identity after wrapper collection,
across runtimes or across processes. The original off remains successful in all
four schedules; a failing returned callable is still a separate open gate.

## 5. Actual input, reference and admission stages

The initial input stage passes without source, expectation, binding or core
repair. One fixture compilation, one CLR reference-harness compilation, one CLR
process, two original-package processes and one Producer import all exit zero.
The 240 input pins remain unchanged. The fixed fixture PE is
`7368161c5c0f605503fbfdd34b4504ae9c0ea021312a2c216240ceb2daa3ec49`,
MVID `27bbdd2b-9356-4f50-9e5e-9c144d4a880e`.

The actual CLR invokes the same PE's private Divide method with three and zero:
the first returns seven; the second throws System.DivideByZeroException with
HResult -2147352558 and no inner exception. Its actual diagnostic message is
retained in the reference row. It calls none of Install, Run, Observe or the
native InternalCall declarations. This narrow evidence supports the arithmetic
replacement body, not wrapper, native-boundary or whole-program behavior.

The two original-package probes each execute one subscribe, three replacement
updates, one outer merge, one nested merge and one off, plus three explicit
getState observations. Each has four native callback deliveries, one ownKeys
trap and one callback finally. Rethrow reaches the outer native catch as the
same retained Error; swallow completes normally. Both observe that the state
committed before callback delivery remains the final state after the nested
failure. Their explicitly native callback is never supplied to a generated
target and does not implement managed EH or wrappers.

The independent final Verifier executes exactly once and accepts the unchanged
Producer canonical on its first invocation. It retains all nineteen proof
artifacts, rehashes the 240 original input pins, and seals 247 admission-stage
pins before and after the call. The accepted canonical SHA-256 remains
`e3ee0f90783fec3d4716b23e41df829086c0f11a82d6ceeaaff78db042ffe2bf`;
the proof is
`1f94633352aa0bde2d7635cc5dd3b86df49c2716fa3788d9e02ef4d43ee261de`.
No source, capability, Verifier or expected input changes are made for this
positive admission. The preceding native and EH negative controls retain their
own actual receipts; this new input admission does not claim that they ran again.

## 6. Actual static execution, ordering and independent review

Before emission, the actual admitted method symbols, five region IDs and handler
IDs are joined to an explicit finite source-path event model. That model executes
no IL, generated JavaScript, runtime or provider. The complete pre-consumer seal
records zero prior consumer and target calls. One consumer then emits the two
static formats and eight fresh processes execute the four cases. All nine
commands exit zero on their first actual invocation.

| Case | Setup / main / total bodies | Helpers | EH events | Interop events | Foreign-error events |
| --- | ---: | ---: | ---: | ---: | ---: |
| A01 | 4 / 12 / 16 | 22 | 80 | 53 | 5 |
| A02 | 4 / 13 / 17 | 23 | 83 | 53 | 6 |
| A03 | 4 / 11 / 15 | 20 | 65 | 51 | 2 |
| A04 | 4 / 13 / 17 | 22 | 83 | 53 | 5 |
| **Per format** | **16 / 49 / 65** | **87** | **311** | **210** | **18** |

All scalar outcomes and strict-reference relationships in section 3 are observed
as specified. The 87 helpers comprise 32 validators, 32 typed-view acquisitions,
eight reverse-view lookups, four returned-callable invocations, seven wraps and
four restores. The sixteen native calls comprise four subscribe, eight merge
and four original off invocations. Twelve direct host setup updates remain a
separate count. No unrelated symbol is dropped to obtain those totals.

### Error identity and event order

In each process, the first actual inner native catch is recorded with raw native
identity 1 and no managed identity. Its ForeignCall leaves before exact
System.Exception identity 1 is created. Import then reports
`new-native-wrapper` while the outer ForeignCall and callback ForeignEntry still
surround the current managed callback. The inner search cannot select the outer
Run handler through that boundary.

A01/A02's callback cleanup finishes before `callback-error-export` restores raw
identity 1. The actual outer Reflect.apply failure sees that same raw identity
with no managed nominal classification. ForeignEntry and outer ForeignCall leave
before `associated-managed` reimport returns managed identity 1. No second
wrapper is created. The outer user filter sees CallbackFinally=1. A02's final
`host-error-export` occurs after the complete outer cleanup and release event
prefix; the host directly catches the original retained Error. The frozen call
implementation emits that export before its root frame's final pop. The final
snapshot independently confirms that no frame remains.

A03 has only the inner native-throw/import pair. The callback and outer call both
complete, and no callback export, second native failure/import or host export is
recorded. A04 separately creates managed arithmetic identity 2. Its nested catch
rethrows identity 2, callback export records `associatedNative=false`, and the
outer native failure/import preserve registered-managed identity 2. FirstWrapper
still holds identity 1 and its original cause. The complete selected-filter and
rethrow sequence is compared in addition to the application counters.

The complete EH, interop and foreign-error arrays match the event model sealed
before execution in both formats. All method/context/helper/native/callback maps
also match. Each final snapshot has empty managed frames, EH activations,
barriers, handlers, pending transfers, foreign segments and subscriptions. The
original returned off succeeds once per case, and the generated finally clears
its handle. These are explicit finite bookkeeping and subsequent-state results,
not a collection or leak experiment.

### Observation and returned-source boundaries

There are 32 typed field reads per process: one PreparedCallbacks read before
Run and all 31 fields afterward. The final per-format count is 128. The immediate
post-action count of four across the format is a different observation moment;
the later 124 reads add no generated body or event. Every other snapshot field,
including static values and all counters/arrays, remains unchanged by observation.

Each target returns twelve actual source files: its driver, protocol identity,
generated runtime/identity/three modules, host factory, unchanged alias, original
provider and two original Zustand modules. Every returned hash matches its
pinned disk bytes. The runtime's actual resolution/import edge to
`node:util/types` is recorded and the Node executable remains pinned. The
consumer separately has twelve returned-source files and one jsesc CommonJS
disk-only observation; the latter has no returned-source claim.

All 453 input pins are already present before the consumer. Initial, pre-target
and final pin inventories are identical; all eleven publication/specification
files remain stable after their pre-target seal. Unlike the preceding affected
replay's explicitly staged additions, this input inventory needs no subsequent
file addition.

### Preserved pre-consumer reader failure

The first orchestration attempt calls `.items()` on an upstream pin inventory
that is actually a 240-record array. It fails before creating the candidate
directory, with zero consumer and zero target invocations. The original runner
bytes, command, exit code and traceback remain preserved. The traceback is a
transcription of the actual process output and is labeled as such in its receipt.

The corrected reader iterates each actual record's path and SHA-256. It also
adds the three retained failure files to the pre-execution pin set. These changes
affect only orchestration and evidence preservation. No fixture, expected scalar,
event model, binding, core or target action changes. The later successful
consumer and eight target processes are their first actual executions.

### Independent raw-result review

The coordinator independently reads all eight raw target observations and
reconstructs body calls, all 24 scalar fields, seven reference-field roles,
helper symbols, native/callback totals, nullable identity guards and exact native
state from the complete source. It does not invoke the author's finite event
model, compiler, reference programs or targets. Complete exception descriptors
are compared; the arithmetic replacement descriptor joins the same-fixed-PE CLR
row only within that row's declared scope.

The reader checks both boundary exits before renewed outer search, callback
cleanup before export, the actual owning managed frames, absence of duplicate
wrapper creation, native-versus-managed classification, direct retained-cause
and host-reference witnesses, and drained state. It reconstructs the exact
per-format returned module closure and verifies disk/returned hashes and the
runtime-to-builtin resolution edge. It also rehashes the actual input and
publication pin sets and checks that all post-action observations preserve every
other snapshot field.

All **1,612 assertions over 495 distinct read assets** pass. The independent
receipt is
`8d5c53b9e7cdc4b20512089e9f2f543404c46b9e6beb5feb52d437b9a21c5862`.
This adds no target executions. The direct identities remain observer witnesses
inside each actual runtime; intermediate native-hop identity uses the recorded
catch/export IDs joined to the directly retained cause. No observer is inserted
into original package code.

## 7. Exact identities and reproduction

| Artifact | SHA-256 |
| --- | --- |
| Complete fixture source | `6327d9f8203d333b5cd9ce0b509005b2f0a9db9a11a5472fcaf1a9cda03abbd2` |
| Host data factory | `26e199203e48445186da8a55a50ab34f3424d8391f4954df89ff5ef63513eb3f` |
| Sealed case definitions | `685ac1b87cd9f3cbfa72d90911d242468401fbf932f3673b621410f344f22f63` |
| Initial source seal | `7178ad8b3858540b9753d9e88a3d435124023e8cf4ac8b10c21d56aa405d6677` |
| New fixed fixture PE | `7368161c5c0f605503fbfdd34b4504ae9c0ea021312a2c216240ceb2daa3ec49` |
| Input-stage receipt | `0f1913b97c8bf30de9f453d5c58568b37ddeeff748ee32cf88d4850d770a46a8` |
| Same-PE CLR observation | `9945a452ae9e16df343bf02c9b21b893563651c4e7d3b148620de90b9ce21516` |
| Original-native reference receipt | `8ede55b0ac1378c2c98674f52a0787a576fe01accbfc82a7e4d71cd93ce8298b` |
| Producer canonical | `e3ee0f90783fec3d4716b23e41df829086c0f11a82d6ceeaaff78db042ffe2bf` |
| Physical metadata ledger | `9fa805f6f0d7bd67be2b3d544c32f171affc1ee7c06b7727f55029533fe5fa38` |
| Independent admission receipt | `49477c30b8d859716e44459a7f7b322636df4407b42720f4f5e54d86b137804f` |
| Independent accepted proof | `1f94633352aa0bde2d7635cc5dd3b86df49c2716fa3788d9e02ef4d43ee261de` |
| Frozen protocol assembly | `1ba0d55cf82abfee1e0619f795e8212488fc285344c0131a938b96bb1ee3867a` |
| Frozen Producer assembly | `e0a205b160a5f0730233ad2067e2929248f8974f98b4bfe0fd1dc247ab13cfb9` |
| Frozen Verifier assembly | `b08a4a3cae349f41edcd9af960e43e1954ab30c2dbebbfb6ce1e4e6a4d4c9c42` |
| Frozen consumer source | `ed386faa43056f7a1c5669acd416a620c019ea9240f019713cf2c82921c81955` |
| Frozen runtime source | `17317607c3eda026d7dd16aa866bec19d153f34a1cec132e2f59ae4df72b3455` |
| Source observation plan | `bd6a8cecd629826f05772ab76522e4c319117c00e8fbdd933df000adb4f93b0a` |
| Actual-C03 event plan | `bcf6d5b68d67789cde4e59b0312d7beef9f04c62fed950b95c71c38d75139675` |
| Pre-consumer executable seal | `ba4ae043972a0836b5eec9d1862eea35db4ade1f1e3a06e1321e4213d140c2ac` |
| Actual target driver | `123c42d27126f641669e039c44005d18f0546f15ecb8aa3a194b255c3b321c97` |
| Failed pre-consumer runner | `ca5d6f16e5dc0107ed0ccb1f779560f987d2949da93cb083efd7a7264e9b9890` |
| Pre-consumer failure receipt | `29824e961fbce12388b40a5acad750fe3c72da0fdc9a754196115438244422e0` |
| Executed orchestrator | `0200db53daa3b5f0c8d74731efd7329522e9705277327b992b4f7e5ce3f689ce` |
| Static publication manifest | `2b8a917d82e0b83cea4a6ffc3cd30d5730e7962d074fc89ffaae77ef391ec91b` |
| Actual execution receipt | `a72a2b4704a281cb1007977d37bf34091c3dc0f8a5939b7867e10cc96fca946e` |
| Independent result reader | `6218a8a224159e62a95a1de041bb719e08101af56f7a9b90f538ec6067a8d727` |
| Independent result review | `8d5c53b9e7cdc4b20512089e9f2f543404c46b9e6beb5feb52d437b9a21c5862` |

The recipe fingerprint is
`222ed28a149323c9a53e0aaa16fb51d1d5b78a25abd0b55fd1ff2cd1725ef94c`,
exactly equal to the preceding four native definitions. It includes the same
provider/header closure, toolchain and backend sources. Separate non-native and
compatibility publications retain their own existing fingerprints. Equality of
core code does not erase those deliberately different dependency closures.

Reproduce the new source definitions with the pinned compiler, existing binding
PE and installed reference list. Do not regenerate the accepted TypeScript,
C07/C06 or native alias merely because the fixture is new. Import the actual
fixed PE with its exact retained semantic scope, independently admit that C03,
and seal the complete actual-symbol/region event plan before emitting and
running the four schedules in both formats. Compare source-derived outcomes,
full event/identity relationships and actual loaded source bytes. Retain the
separate scope of the arithmetic CLR and raw-native reference projections.

The preceding 118-record current-core corpus keeps its own valid publication
and execution identities. The frozen core, provider and contracts are unchanged
here, so these four additional definitions do not require a full historical
replay. They add no BCL member or declaration-row credit to the historical
529-key/524-row union. Formal source, algorithm, test and result records are
published; prototype code, raw outputs, binaries and temporary receipts remain
outside both repositories.

## 8. Remaining connected research

Continue actual returned-native-callable failure, including the distinction
between native invocation failure and bookkeeping after a successful release.
Native catch/finally/replacement requires its own genuine native input; changing
the original Zustand off into a throwing wrapper would not establish its
behavior. Unsupported thrown values, browser hosts, other realms, subclasses,
async/promise boundaries and broader callback/view policies remain independent
gates under the existing contracts.

Exact generic contexts and constraint operations, broader managed reference and
constructor lifetimes, original .NET body closure and generated Full Stack
DTO/transport remain active. Strong React Props and the complete language, BCL,
npm and host targets are unchanged. All 75 implementation tasks remain planned
candidates without product authority. This publication is a persistence point;
connected research continues.
