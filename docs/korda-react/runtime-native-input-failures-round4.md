# Native input failures before a generated managed callback

Status: twelfth clean-environment technical increment, 2026-11-30. Actual execution,
author comparison and independent result review are complete. The Linux x64
research and all 75 planned-candidate product tasks remain open. This record extends
the [fixed callback-fault publication](runtime-native-callback-faults-round4.md)
without changing its compiler, runtime, recipe, public contracts or generated files.

## 1. Result and separate evidence domains

Two new input definitions distinguish failure of a callback's native-to-managed
conversion from failure inside the original package before callback entry. Both
recover on the existing subscription, release through the actual generated C#
ReleaseA method and remain quiet on the next update.

Each ordinary/compact format runs two fresh processes and passes **17 ordered
records, ten managed roots plus two callback bodies = twelve actual managed-body
calls**. There are seven original setState calls, four callback-entry attempts,
two original subscribe calls and two original off calls per format. Callback-entry
attempts are counted before argument conversion, so they do not establish that a
managed callback body began. The two C01 conversion failures produce four
non-managed boundary-throw events; P01's provider failure produces none.

| Execution domain | Actual new work | Limit |
| --- | --- | --- |
| Original npm reference | Two fresh Node processes, eleven native API calls and four raw listener deliveries. C01 accepts the nullable carriers; P01 throws a real TypeError before delivery. | The raw observer has no adapter policy or managed arithmetic. It is never loaded into a generated lane. |
| Same-fixed-PE CLR body reference | One separately compiled harness and one CLR process; three setup calls and one nominal delegate callback to the existing fixture PE. | Only the successful arithmetic/effect body is compared. No native facade, carrier conversion or subscription executes in CLR. |
| Existing generated target | Four fresh Node processes execute the already accepted ordinary/compact modules, actual generated InstallA/ObserveA/ReleaseA bodies and unchanged npm provider. | No Producer, Verifier or consumer invocation; no fixture recompilation or new publication. These are new input executions against the prior accepted publication. |
| Read-only comparison | The author checks every step, counter delta, state relation, loader observation and input pin. | Comparison and source inspection add no target execution or BCL-member credit. |

The original five prepared files were retained byte for byte. Four referenced
preparation records were absent at continuation; the source mapping, compilation
plan, input seal and preparation record were completed before execution. No input
or expected-result correction was needed. The new harness and runner remain
outside the formal repositories.

## 2. Frozen source and actual artifact identities

The complete fixed C# fixture, its emitted IL and accepted C03 body are preserved
in the [preceding article](runtime-native-callback-faults-round4.md#2-fixed-source-physical-pe-and-public-ir).
The current experiment uses the same Numerator=7, Denominator=1 and ObserveA body;
its two nominal state parameters remain unused. The selected generated roots are
Reset, SetNumerator, SetDenominator, InstallA and ReleaseA, each Int32(Int32).
The same manifest also contains InstallB/ReleaseB, but neither executes here.

| Unchanged input | SHA-256 or exact identity |
| --- | --- |
| ForeignExceptionFixture.dll | `ca65e5a2aac5ade4996bcf44e05fa4ac441bacf837a8f0d1ffdf787eec0a1c7b` |
| Fixture MVID | `c0245d46-4b50-4ff8-9b3b-730590cfa82e` |
| GeneratedBindings.dll | `a2e5f46bcb8f54ef67d2c4a5e44f655e5582f7d53b1e525338fe0bbbb171a6a5` |
| Accepted canonical C03 | `0d505a6f3f33efe609e8d12bb89a4ae14ac8d38ffadb7957cb704bb9b4c58573` |
| Accepted proof | `c4bdf6ad5580623baa73619e9650d7503645adf04ce07e42c7a4bb164b53a168` |
| Existing static publication manifest | `57ac5c1a03e35f33ff2cd2c10665ce2109602e047eec2e8d54167f1444f1e190` |
| Existing recipe fingerprint | `57d7b2ac7dfeabbb30078fb7760c62976d5777565b7cedcc2c712686e38ceb1a` |
| Generated runtime module | `824549a73da7298797fc6305b2dc633608b46835c1f12793142ff5c44dce8628` |
| Original provider.mjs | `1776bced1388361ac40a555b302e5df802f0570dd74d1b6930b39fee5be1eb36` |
| Zustand 5.1.0 esm/vanilla.mjs | `27f48c11ca4de834f68c505b695d5e2db1c1ebface7303c0e920ab3957260357` |
| Zustand 5.1.0 esm/middleware.mjs | `3f4497e1c6b41b12a8895cadefed805cfbebefa3ee335a2ad75ec312bd3c07f9` |

Actual Node execution uses v24.22.3. The auxiliary CLR harness is compiled once
with SDK 11.0.100 csc, C# 15, `/noconfig /nostdlib+ /target:exe
/nullable:enable /deterministic+ /optimize+ /warnaserror+`, the 176 net11.0 framework
reference assemblies and those two exact private PEs. Compilation exits zero with
no diagnostics. It runs on the pinned .NET 11.0.0 runtime. The fixture is referenced,
not recompiled; actual loaded fixture and binding paths resolve to the original
files and their hashes agree. No restore or MSBuild executes.

The relevant source behavior remains:

1. Zustand createStoreImpl.setState calculates nextState and previousState. With
   replace=true it assigns nextState before listeners.forEach. With explicit
   replace=false it finishes Object.assign({}, state, nextState) before assigning
   state and invoking listeners.
2. The provider exports the actual store.subscribe reference after
   subscribeWithSelector installs its original overload implementation. The host
   retains that reference and store.setState; both remain identical after each run.
3. The generated C06 callback parameter function converts args[0] before args[1].
   Each carrier conversion calls runtime validateState and then
   getOrCreateStateView. The object guard rejects null before a view is obtained.
4. toNativeDelegate increments callback-entry attempts and enters ForeignEntry
   before parameter conversion. invokeManagedDelegate, and therefore ObserveA,
   executes only after both conversions complete.
5. withForeignSegment records enter/throw/leave and removes its own segment in
   finally. A plain conversion Error is rethrown. The runtime records only its
   non-managed classification at the internal throw events, not its reference.
6. invokeNativeCallable calls the actual returned off and clears that handle's
   subscription roots only after successful native completion. Its declared void
   conversion discards the incidental native Boolean return.

These are the existing algorithms. No new runtime helper, native wrapper or
fixture-result lookup is introduced.

## 3. Complete new input schedules

Every case and output format begins in its own process with the original state
`{count:0,label:'zero'}`. Call Reset once before creating the subscription.
The field vector is `[Attempts,Completed,Healthy,Trace,Result]`; H is the active
handle count. Each active handle records two strong roots. Every completed or
caught step has zero active foreign segments.

### C01: current null, previous null, then recovery

Allocate and retain three distinct plain objects once: one=`{count:1,label:'one'}`,
two=`{count:2,label:'two'}`, three=`{count:3,label:'three'}`. Every update explicitly
uses replace=true. E denotes a plain JavaScript Error with message
`NATIVE_STATE_OBJECT_REQUIRED`, not a ManagedError.

| Step | Actual action | Completion | Fields after action | Original store after action | H |
| --- | --- | --- | --- | --- | ---: |
| 1 | Reset(0) | 0 | `[0,0,0,0,777]` | Initial object | 0 |
| 2 | SetNumerator(7) | 7 | `[0,0,0,0,777]` | Same initial object | 0 |
| 3 | SetDenominator(1) | 1 | `[0,0,0,0,777]` | Same initial object | 0 |
| 4 | InstallA(0) | 0 | `[0,0,0,0,777]` | Same initial object | 1 |
| 5 | originalSetState(null,true) | throw E | `[0,0,0,0,777]` | null | 1 |
| 6 | originalSetState(one,true) | throw E | `[0,0,0,0,777]` | Exact one input | 1 |
| 7 | originalSetState(two,true) | undefined | `[1,1,0,12,7]` | Exact two input | 1 |
| 8 | ReleaseA(0) | 1 | `[1,1,0,12,7]` | Same two input | 0 |
| 9 | originalSetState(three,true) | undefined | `[1,1,0,12,7]` | Exact three input | 0 |

The step-5 callback attempt rejects current args[0] immediately: one validator,
no view creation and no actual ObserveA invocation. In step 6, current one passes
validation and gets a view, then previous args[1]=null fails the second validator.
Again no ObserveA body begins. The corresponding store assignments remain visible;
the adapter error does not roll them back. The first and second errors are distinct
retained objects when compared at the host. Each remains identical between that
invocation's actual inner and outer host catches.

Step 7 validates and obtains views for current two and previous one, then calls
ObserveA once. No resubscription occurs. ReleaseA invokes the original off and
clears its handle; step 9 changes state without a callback. The two failed attempts
do not increment Attempts, Completed or Trace because their managed body never
starts. This differs from the preceding arithmetic-fault experiment, where writes
before division had already executed.

The raw npm reference intentionally applies no carrier guard. Its observed
callback pairs are `(null,initial)`, `(one,null)` and `(two,one)`, all normal
completions. After its original off, the third-object update is quiet. This confirms
that the two generated errors belong to the declared adapter policy, not Zustand.

### P01: revoked Proxy fails before assignment and callback entry

Use the same fresh one/two inputs. Construct one `Proxy.revocable({}, {})`, revoke
it, and pass its proxy to originalSetState with explicit replace=false. No custom
trap or manual throw is supplied.

| Step | Actual action | Completion | Fields after action | Original store after action | H |
| --- | --- | --- | --- | --- | ---: |
| 1 | Reset(0) | 0 | `[0,0,0,0,777]` | Initial object | 0 |
| 2 | SetNumerator(7) | 7 | `[0,0,0,0,777]` | Same initial object | 0 |
| 3 | SetDenominator(1) | 1 | `[0,0,0,0,777]` | Same initial object | 0 |
| 4 | InstallA(0) | 0 | `[0,0,0,0,777]` | Same initial object | 1 |
| 5 | originalSetState(revokedProxy,false) | throw TypeError | `[0,0,0,0,777]` | Exact initial object | 1 |
| 6 | originalSetState(one,false) | undefined | `[1,1,0,12,7]` | New merged object, distinct from one and initial | 1 |
| 7 | ReleaseA(0) | 1 | `[1,1,0,12,7]` | Same merged object | 0 |
| 8 | originalSetState(two,false) | undefined | `[1,1,0,12,7]` | Another new merged object | 0 |

The observed TypeError message in both generated formats and the native reference
is `Cannot perform 'ownKeys' on a proxy that has been revoked`. Its stack points
to Object.assign in the original vanilla module. The semantic acceptance condition
was TypeError, unchanged original-state identity and zero callback/runtime deltas;
that engine-specific message was captured, not chosen as the expected answer.

At step 5, the elementary before/after runtime observations are identical: no
method, closed-context, helper, native-call or callback counter changes; no foreign
event, handle or root changes; and no host field-read operation has yet occurred.
The host catches subsequently perform their own diagnostic reads, separately
counted below. Thus P01 is an actual package failure with no generated boundary
entry. A TypeError caught by the host here is not evidence of transport through
managed code. The original raw reference also delivers nothing at this failed
update, then delivers `(merged-one,initial)` once on recovery.

## 4. Counters, cleanup and observation scope

The counts below are actual results for each output format, independently obtained
in its fresh case processes. They are not multiplied together or added to historical
member-coverage totals.

| Measured domain per format | C01 | P01 | Combined |
| --- | ---: | ---: | ---: |
| Ordered records / elementary actions | 9 / 9 | 8 / 8 | 17 / 17 |
| Actual managed root bodies | 5 | 5 | 10 |
| Actual ObserveA bodies | 1 | 1 | 2 |
| Total actual managed bodies | 6 | 6 | 12 |
| Original host setState attempts | 4 | 3 | 7 |
| Callback-entry attempts | 3 | 1 | 4 |
| ValidateState helper calls | 5 | 2 | 7 |
| GetOrCreateWeakTypedView helper calls | 3 | 2 | 5 |
| Returned Unsubscribe.Invoke helper calls | 1 | 1 | 2 |
| Original subscribe / off calls | 1 / 1 | 1 / 1 | 2 / 2 |
| ForeignEntry / ForeignCall entries | 3 / 10 | 1 / 6 | 4 / 16 |
| Runtime boundary-throw events | 4 | 0 | 4 |
| Host error objects | 2 plain Errors | 1 TypeError | 3 |
| Explicit host static-field reads | 65 | 50 | 115 |

All twenty foreign segments per format leave in stack order. Subscription calls
enter ForeignCall at managed depth one; returned off calls enter at depth two.
Native callback entries and their validation/view helpers have managed depth zero.
Each release removes its own recorded subscription ID and two roots. Both final
handle/root counts are zero. These are explicit bookkeeping and later behavioral
observations, not forced-GC or leak measurements.

Each top-level record reads five static fields. Each caught input failure adds
five reads in the inner host catch and five in the outer host catch. That yields
C01 `(9+4)*5=65` and P01 `(8+2)*5=50`. These reads do not execute a managed body.
The P01 no-runtime-change check uses the elementary snapshot taken before these
catch observations, not the later top-level snapshot.

The existing runtime records two boundary-throw events for each C01 failure: one
validator ForeignCall and its surrounding ForeignEntry. Both report managed=false.
They do not independently witness the error object's reference at creation or at
those internal catches. Only the actual nested host catches compare retained
references. No cross-process, CLR/JS or creation-point identity is claimed.

The original prepared raw-reference helper records `returnedUndefined` as
`value === undefined` even after a caught throw. Therefore P01's throw row contains
true in that field because no value was assigned. The row's completion=throw and
actual caught TypeError take precedence; the field is not a normal-return witness
on that row. The source and raw result are preserved, and the comparison treats
that field as inapplicable for throws. Successful native updates are separately
observed to return undefined. This observation-field limitation did not change the
input, original provider, runtime or generated output and required no target rerun.

## 5. Same-PE successful-body reference

Compile the complete Appendix C harness with the references and flags in section 2,
then resolve ForeignExceptionFixture.dll and GeneratedBindings.dll to the original
fixed files. It calls Reset(0), SetNumerator(7), SetDenominator(1) and a real nominal
StateListener targeting ObserveA, with null passed for both unused view parameters.
The observed field vectors are `[0,0,0,0,777]` before and `[1,1,0,12,7]` after the
callback, with no exception. These match each generated recovery body's effects.

The prepared report calls its source-flow count `explicitFixtureMethodInvocations`
and records four. That is three direct setup calls plus the one callback body,
not four direct calls plus another callback. `actualNominalDelegateInvocations=1`
is an overlapping description of the callback, not a fifth fixture-method call.
There is no dynamic profiler. The CLR run does not invoke InstallA, ReleaseA or
any InternalCall facade, and provides no CLR equivalent of native carrier guards,
the original Proxy failure or the native subscription lifetime.

## 6. Execution and review evidence

The input freeze contains 650 files; execution additionally pins its seal and
preparation record, giving 652 unchanged input files before and after all seven
runtime processes and the one auxiliary compilation. Each generated host also
checks its own 213 selected publication/input pins before and after execution.
The five original prepared files remain unchanged.

The actual Node load hook observes five ESM source returns in each raw-reference
process and ten in each generated process. Each returned source hash agrees with
its disk and pre-execution pin. Generated loads contain the new host runner and
input helper, the original provider and package modules, and the existing runtime,
identity and three selected generated modules. They contain no raw-reference
listener. Load observations are not callback or managed-body counts.

The author read-only comparison checks all seventeen definitions in both formats,
actual method identities, per-step effect/helper/native/entry counts, state and
input reference relations, boundary depths and order, release IDs, callback quietness,
all reference-domain limits and loaded-source identities. Its 2,669 assertions include
file-pin checks; that total is not a language, member or scenario coverage count.
All 699 comparison inputs remain unchanged. No target process is launched by this
comparison.

| Current local evidence identity | SHA-256 |
| --- | --- |
| Exact two-case prepared definition | `1e217feea6d33188cb370cfb55b768cc2576516ac24c6d31efbb18910f59c7d3` |
| Host input/nullable observation source | `59acc813a1c20e0ce1b778da909cc0226be825bbbe6eac0ae5f13c2d630c8f00` |
| Raw original-package reference source | `13449e5d7e040e8fc3705504087fe1fc1cc83d4e154b41f6451ca6ca3ccce421` |
| Same-PE CLR reference source | `7db93763aae4a66b40bf6c04012318ca11a8b00cac8e3b9ef6f8bb4872b6d3d4` |
| New observation runner source | `61e9c6d809402637420578fee837a5b48defe7cde94c03b8a4196c47dc697840` |
| Actual new execution receipt | `7669ef679d6465085c0a994759b499cc7ab5ebbf85b6c8f4d8277e69b03c92de` |
| Author read-only comparison | `58411fbb7dff6cc6c15c48acf23b8b007a773eaf649286954ab73908e4c17b50` |

A separate reviewer independently reads 699 assets, rechecks the 652 execution
input pins and reconstructs all 48 ordered runtime events per format from the
frozen source. Every step's helper/context/native counters, C01 current/previous
conversion boundary, P01 unchanged pre-observation snapshot, handle release and
all forty generated plus ten raw-native ESM source observations agree. The review
does not depend on the author's comparison or rerun any target. Its result SHA-256
is `71b7d05d3d65a2eb4a57acb6ac8ea0e58fe56d3ad3b432d1778116dfd19f7d04`.

The evidence identifiers name temporary local records; raw records, source drivers,
logs, generated outputs, PEs and package trees are not committed or uploaded.

## 7. Reproduction and implementation obligations

1. Restore or reconstruct the preceding fixture/publication with its own verified
   identity. An existing matching publication requires no new import, admission or
   emission. A reconstructed implementation must earn its own acceptance and must
   not inherit these execution receipts.
2. Use Appendices A/B for exact nullable and revoked-proxy input construction and
   the independent raw-native reference. Run each case in a fresh Node process.
   The generated lane may import Appendix A only; it must never import Appendix B
   or supply a host listener to subscribe.
3. Before target execution, check the fixture, binding, canonical, accepted proof,
   recipe, runtime, generated modules, provider and package files. Resolve each
   selected root/field by its manifest identity, require the actual C# owner and
   real managed body, register all three modules and commit runtime readiness.
4. Invoke the section-3 schedule exactly. Use retained original function references.
   InstallA creates the actual nominal generated listener. Read the five declared
   Int32 fields only through the runtime's explicit host-read API. Guard nullable
   and known revoked carriers before property observation; report observer failures
   separately from target errors.
5. Capture runtime state immediately before and after every elementary invocation,
   before host catch reads. Retain actual thrown references through nested host
   catches. Compare per-step body, helper, native and callback-entry deltas separately;
   validate ForeignEntry/ForeignCall nesting and successful-handle release identity.
6. Run Appendix C against the exact fixed fixture and binding once. Compare only
   the successful body effects and declared reference scope. Keep its three setup
   calls and one callback separate from generated subscription counts.
7. Check ordinary and compact observations against all seventeen steps and the
   two distinct raw-reference behaviors. Verify actual loader source hashes and
   all input pins after execution. A read-only comparison is not another target run.

No shared-core change occurred, so this increment does not rerun the old arithmetic
fault, generic-owner, 33-record affected, or older 611-record corpora. Their exact
historical scope is retained. No BCL member is added: the 529-key/524-row union
remains historical. The older twenty-one object controls remain unexecuted.

Next work continues actual managed EH/filter/finally, managed-origin native failures
and precise reference/context lifetimes on an explicitly identified extension of
the core. Arbitrary thrown values, failing off, property typing, general structural
conversion, closure lifetime, weak-cache collection, async/browser/Worker behavior
and generated Full Stack transport remain open. Publication does not grant product,
merge or deployment authority.

## Appendix A. Complete host-input definition

The historical preparation comments in Appendices A-C are retained from the exact
source bytes. The execution described above subsequently ran those sources. This
helper creates inputs and observes carriers; it implements no listener, conversion
or runtime. Object identity is tracked by retained references and WeakMap keys.

```javascript
// PREPARED, UNEXECUTED. Shared host input construction and null-safe observation.
// This module supplies no callback, delegate implementation, adapter, or runtime.
export function createHostInputs(caseId) {
  if (caseId !== 'C01' && caseId !== 'P01') throw new Error('Unknown prepared case');
  const one = { count: 1, label: 'one' };
  const two = { count: 2, label: 'two' };
  const three = { count: 3, label: 'three' };
  let revokedProxy;
  let nextIdentity = 1;
  const identities = new WeakMap();
  function identity(value) {
    if (value === null || (typeof value !== 'object' && typeof value !== 'function')) return null;
    if (!identities.has(value)) identities.set(value, nextIdentity++);
    return identities.get(value);
  }
  function describeCarrier(value) {
    // Do not access count, label, prototype, or keys before these guards.
    if (value === null) return { kind: 'null', identity: null };
    if (value === revokedProxy && revokedProxy !== undefined)
      return { kind: 'known-revoked-proxy', identity: identity(value), inspected: false };
    if (typeof value !== 'object') return { kind: typeof value, identity: null };
    // All other objects reached by these two finite fixtures are plain objects.
    // An unexpected observation error remains separate from the target error.
    try {
      return { kind: 'object', identity: identity(value), count: value.count, label: value.label,
        sameAsOneInput: value === one, sameAsTwoInput: value === two, sameAsThreeInput: value === three };
    } catch (error) {
      return { kind: 'object-observation-error', identity: identity(value),
        observerError: { name: error?.name, message: error?.message } };
    }
  }
  function update(action, originalSetState) {
    switch (action) {
      case 'replace-null':
        if (caseId !== 'C01') throw new Error('Wrong case action');
        return originalSetState(null, true);
      case 'replace-one':
        if (caseId !== 'C01') throw new Error('Wrong case action');
        return originalSetState(one, true);
      case 'replace-two':
        if (caseId !== 'C01') throw new Error('Wrong case action');
        return originalSetState(two, true);
      case 'replace-three-quiet':
        if (caseId !== 'C01') throw new Error('Wrong case action');
        return originalSetState(three, true);
      case 'revoked-proxy-merge': {
        if (caseId !== 'P01' || revokedProxy !== undefined) throw new Error('Wrong or repeated proxy action');
        const pair = Proxy.revocable({}, {});
        pair.revoke();
        revokedProxy = pair.proxy;
        return originalSetState(revokedProxy, false);
      }
      case 'merge-one':
        if (caseId !== 'P01') throw new Error('Wrong case action');
        return originalSetState(one, false);
      case 'merge-two-quiet':
        if (caseId !== 'P01') throw new Error('Wrong case action');
        return originalSetState(two, false);
      default: throw new Error('Unknown prepared update action');
    }
  }
  return Object.freeze({ update, describeCarrier, identity });
}
```

## Appendix B. Complete raw original-package reference

The relative publication-spec lookup denotes the existing pinned provider record.
The raw observer deliberately accepts nullable carriers and records only delivery
and reference relations. Its subscribe setup step discards the function-valued
return into the retained `off` variable; that setup row is not evidence that the
original subscribe API returned undefined. The actual off invocation returns true.

```javascript
// PREPARED, UNEXECUTED. Run only after the coordinator authorizes native execution.
// This raw listener is an oracle; a generated lane must never import this file.
import fs from 'node:fs';
import path from 'node:path';
import crypto from 'node:crypto';
import { fileURLToPath, pathToFileURL } from 'node:url';
import { createHostInputs } from './host-inputs.mjs';

const base = path.dirname(fileURLToPath(import.meta.url));
const [caseId, output] = process.argv.slice(2);
if (!['C01', 'P01'].includes(caseId) || !output || fs.existsSync(output))
  throw new Error('Require C01|P01 and a new output JSON path');
const specPath = path.resolve(base, '../interop-foreign-exception-01/independent/candidate-1/ordinary-spec.json');
const spec = JSON.parse(fs.readFileSync(specPath, 'utf8'));
const digest = p => crypto.createHash('sha256').update(fs.readFileSync(p)).digest('hex');
if (digest(spec.provider.path) !== spec.provider.sha256) throw new Error('Provider bytes changed');
const provider = await import(pathToFileURL(spec.provider.path).href);
const originalSubscribe = provider.subscribe;
const originalSetState = provider.store.setState;
if (originalSubscribe !== provider.store.subscribe) throw new Error('Original plain subscribe alias changed');
const inputs = createHostInputs(caseId);
const initialState = provider.store.getState();
const rawDeliveries = [], steps = [], errors = [];
let ordinal = 0, off;
function errorDescriptor(error) {
  let index = errors.findIndex(value => value === error);
  if (index < 0) { index = errors.length; errors.push(error); }
  return { id: index + 1, isError: error instanceof Error, isTypeError: error instanceof TypeError,
    name: error?.name, message: error?.message, stack: error?.stack ?? null };
}
function observeStore() {
  const value = provider.store.getState();
  return { ...inputs.describeCarrier(value), sameAsInitial: value === initialState };
}
function invoke(name, action) {
  ordinal++;
  const beforeDelivery = rawDeliveries.length;
  let value, error = null, completion = 'return';
  try { value = action(); }
  catch (actual) { completion = 'throw'; error = errorDescriptor(actual); }
  steps.push({ ordinal, name, completion, value: value === undefined ? null : value,
    returnedUndefined: value === undefined, error, deliveryDelta: rawDeliveries.length - beforeDelivery,
    store: observeStore() });
}
invoke('subscribe-raw-carrier-observer', () => {
  off = originalSubscribe((current, previous) => {
    // Deliberately no adapter guard or arithmetic. Null is a real raw delivery.
    rawDeliveries.push({ ordinal: rawDeliveries.length + 1, nativeStep: ordinal,
      current: inputs.describeCarrier(current), previous: inputs.describeCarrier(previous),
      sameCurrentPrevious: current === previous });
  });
});
if (caseId === 'C01') {
  for (const action of ['replace-null', 'replace-one', 'replace-two'])
    invoke(action, () => inputs.update(action, originalSetState));
  invoke('original-off', () => off());
  invoke('replace-three-quiet', () => inputs.update('replace-three-quiet', originalSetState));
} else {
  for (const action of ['revoked-proxy-merge', 'merge-one'])
    invoke(action, () => inputs.update(action, originalSetState));
  invoke('original-off', () => off());
  invoke('merge-two-quiet', () => inputs.update('merge-two-quiet', originalSetState));
}
const report = {
  identity: 'interop-native-input-failures-01/raw-native-carrier-reference/1', caseId,
  nodeVersion: process.version, nodeExecutable: process.execPath,
  provider: { path: spec.provider.path, sha256: digest(spec.provider.path) },
  functionsRetained: { subscribe: originalSubscribe === provider.subscribe && originalSubscribe === provider.store.subscribe,
    setState: originalSetState === provider.store.setState },
  steps, rawDeliveries, caughtErrorCount: errors.length,
  nativeApiCalls: steps.length, rawListenerCalls: rawDeliveries.length,
  managedRootCalls: 0, generatedCallbackCalls: 0, expectationsComparedHere: false,
  boundary: 'Original provider raw carrier delivery only. No adapter guard, managed arithmetic, C03, or generated callback.'
};
fs.writeFileSync(output, JSON.stringify(report, null, 2) + '\n', { flag: 'wx' });
```

## Appendix C. Complete same-PE CLR body reference

```csharp
#nullable enable
using System;
using System.IO;
using System.Security.Cryptography;
using System.Text.Json;
using Korda.InteropForeignException01;
using Korda.InteropRebuild01.Generated;

// PREPARED, UNCOMPILED, UNEXECUTED. Reference the existing fixed fixture PE.
// No Install/Release/InternalCall is reached, and no native carrier is modeled.
public static class ClrCarrierBodyReference
{
    public static int Main()
    {
        string fixturePath = typeof(FaultCallbacks).Assembly.Location;
        string bindingPath = typeof(StateListener).Assembly.Location;
        string Hash(string path) => Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(path))).ToLowerInvariant();
        string fixtureSha = Hash(fixturePath), bindingSha = Hash(bindingPath);
        if (fixtureSha != "ca65e5a2aac5ade4996bcf44e05fa4ac441bacf837a8f0d1ffdf787eec0a1c7b" ||
            bindingSha != "a2e5f46bcb8f54ef67d2c4a5e44f655e5582f7d53b1e525338fe0bbbb171a6a5")
            throw new InvalidOperationException("The actual loaded fixed PE or binding differs");
        int resetResult = FaultCallbacks.Reset(0);
        int numeratorResult = FaultCallbacks.SetNumerator(7);
        int denominatorResult = FaultCallbacks.SetDenominator(1);
        int[] Fields() => new[] { FaultCallbacks.Attempts, FaultCallbacks.Completed,
            FaultCallbacks.Healthy, FaultCallbacks.Trace, FaultCallbacks.Result };
        object? Describe(Exception? error) => error is null ? null : new
        {
            type = error.GetType().FullName, message = error.Message, hresult = error.HResult,
            inner = Describe(error.InnerException)
        };
        int[] before = Fields();
        Exception? caught = null;
        var callback = new StateListener(FaultCallbacks.ObserveA);
        try { callback(null!, null!); }
        catch (Exception error) { caught = error; }
        Console.WriteLine(JsonSerializer.Serialize(new
        {
            identity = "interop-native-input-failures-01/same-pe-single-body-reference/1",
            fixture = new { path = fixturePath, sha256 = fixtureSha,
                metadataMvid = typeof(FaultCallbacks).Assembly.ManifestModule.ModuleVersionId },
            bindings = new { path = bindingPath, sha256 = bindingSha },
            sourceFlow = new { resetResult, numeratorResult, denominatorResult,
                explicitFixtureMethodInvocations = 4, actualNominalDelegateInvocations = 1,
                dynamicMethodProfilerUsed = false },
            before, after = Fields(), error = Describe(caught),
            nativeFacadeCalls = 0, nativeCarrierValidationClaims = false,
            providerDispatchClaims = false, subscriptionClaims = false,
            boundary = "Only the one successful ObserveA body common to C01/P01. Null parameters are unused CLR inputs, not valid native carrier witnesses."
        }));
        return caught is null ? 0 : 1;
    }
}
```
