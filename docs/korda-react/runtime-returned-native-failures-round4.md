# Returned native cleanup failure, source provenance and retry: round four

Status: finite generated Linux x64 research on a separate source-origin successor.
Two new authored input definitions pass ordinary and compact static JavaScript
in four fresh processes. The actual returned native function can fail after
native removal, reach a managed filter before inner cleanup, retain the runtime
subscription roots, and release those roots after a successful same-handle retry.
The raw fixed PE, independent C03 admission, actual returned loader bytes and
strict reference witnesses support this boundary. Source provenance is explicit;
these authored failures are not attributed to an npm package.

The common runtime algorithm remains byte-identical to the preceding native-EH
core. The successor changes source admission, a genuinely optional inverse-view
helper, and the source-inclusive publication recipe. Existing four-case Zustand
compatibility is a separate affected replay below. No new BCL member credit,
public contract change or product implementation authority follows.

## 1. Connected question and actual source boundary

The preceding [managed/native exception research](runtime-managed-native-eh-round4.md)
and [associated native errors](runtime-associated-native-errors-round4.md)
already retain the finite error-association and foreign-boundary algorithms.
This input asks a different connected question: when a generated managed root
invokes an actual returned native function, can a native failure reach the real
managed filter before its inner finally, while the failed invocation retains
the subscription roots and a successful retry of the same handle releases them?

The returned closure is explicitly authored for this study. Its deliberate
failure is not attributed to Zustand, nanostores or another npm provider. The
earlier nanostores proposal remains an unexecuted alternative. The actual
runtime files used here come from the pinned TypeScript Program's Emit; the
historical hand-authored `.mjs` sketch is not used as emitted evidence.

Two source definitions, RF00 and RF01, share the same accepted source and fixed
PE. Each case has its own fresh process, provider and runtime, followed by the
ordered roots `Install(0)`, `FirstAttempt(0)` and `Retry(0)`. Only the provider's
initial fault flag differs. Each root is followed by exactly twelve typed reads
of the fixture's own fields: nine integer counters and three references. No
callback delivery or host invocation of the returned function occurs in this
generated schedule.

The whole managed root has no CLR oracle: its generated native declarations are
physically bodyless. No substitute implementation or trivial managed mirror is
introduced to manufacture one. The actual native reference runs the same
TypeScript-emitted closure in two fresh processes and makes twenty-six checks
per case. It supplies the native behavior and identity projection only. The
fixed-PE metadata, source-derived managed expectations, independent admission
and generated observations have separate authority.

## 2. Complete sealed source and finite definitions

The following three fences are copied exactly from the sealed files. Their
SHA-256 values are retained in the artifact table below; independent review
compares each complete fence with its fixed source bytes. In particular, the C# comment beginning
`Uncompiled sketch` is a retained historical preparation comment. It is not a
current status claim. The actual compiler, PE and C06 receipts below establish
the later completed stages; changing that sealed comment would change the input.

### 2.1 Authored native provider

```typescript
// Independent authored native fixture. This is not Zustand or nanostores code,
// and does not claim an existing npm provider's failure behavior.
export type DemoState = {count:number; label:string};
export type StateListener = (current:DemoState, previous:DemoState) => void;
export const retainedNativeError = new Error('prepared authored native release failure');
let armed = false;
let offCalls = 0;
let cleanupCalls = 0;
let nativeFinally = 0;
let lastReturned: (() => void) | null = null;
type Registration = {listener:StateListener; active:boolean};
const registrations = new Set<Registration>();

export function subscribe(listener:StateListener):() => void {
  const record = {listener, active:true};
  registrations.add(record);
  const off = () => {
    offCalls++;
    if (!record.active) return;
    record.active = false;
    registrations.delete(record);
    cleanupCalls++;
    try {
      if (armed) throw retainedNativeError;
    } finally {
      nativeFinally++;
    }
  };
  lastReturned = off;
  return off;
}

export function configureFault(value:boolean):void {
  if (registrations.size !== 0 || offCalls !== 0) throw new Error('fresh fixture required');
  armed = value;
}
export function observeNative() {
  return {activeRegistrations:registrations.size, offCalls, cleanupCalls, nativeFinally, lastReturned};
}
```

The first call removes the native registration and changes `record.active`
before the authored failure point. Its `finally` then completes exactly once.
A second call to that original closure increments `offCalls` and returns before
the removal, cleanup and native-finally steps. `lastReturned` remains a strong
reference to the original closure, whose record also retains its listener.
The runtime-root bookkeeping in this study therefore proves no collection or
native object-lifetime claim.

### 2.2 Checked direct alias

```typescript
import { subscribe as authoredSubscribe } from './authored-provider.mjs';
export type DemoState = import('./authored-provider.mjs').DemoState;
export type PlainSubscribe = (listener: (current: DemoState, previous: DemoState) => void) => () => void;
export const subscribe: PlainSubscribe = authoredSubscribe;
```

The selected `subscribe` value is the imported function itself. There is no
wrapper around it, no merge export, and no unrelated npm dependency pin. The
checker resolves the imported alias to the authored function declaration and
checks the selected narrow callable shape. The actual emitted selection has a
single static import of the actual emitted authored module.

### 2.3 Managed fixture

```csharp
#nullable enable
using System;
using Korda.NativeCallableFailureNext01.Generated;

namespace NativeCallableFailureNext01;

// Uncompiled sketch; Generated declarations and exact C06 admission do not exist.
public static class ReturnedFailureFixture
{
    public static int Trace, InnerFinally, OuterFinally, FilterCalls, Catches;
    public static int FilterSawInnerFinally, CallbackAttempts, RetrySucceeded, RetryFinally;
    public static Unsubscribe? Handle;
    public static Exception? Filtered, Caught;
    private static void Mark(int digit) => Trace = unchecked(Trace * 10 + digit);
    private static void Observe(View_DemoState current, View_DemoState previous) => CallbackAttempts++;
    private static bool Select(Exception error)
    {
        Filtered = error;
        FilterCalls++;
        FilterSawInnerFinally = InnerFinally;
        Mark(3);
        return true;
    }
    public static int Install(int unused)
    {
        Handle = NativeProvider.subscribe(new StateListener(Observe));
        return 1;
    }
    public static int FirstAttempt(int unused)
    {
        Trace = InnerFinally = OuterFinally = FilterCalls = Catches = 0;
        FilterSawInnerFinally = RetrySucceeded = RetryFinally = 0;
        Filtered = Caught = null;
        try
        {
            try
            {
                Mark(1);
                Handle!();
                Mark(2);
                return 10;
            }
            finally { InnerFinally++; Mark(4); }
        }
        catch (Exception error) when (Select(error))
        {
            Caught = error;
            Catches++;
            Mark(5);
            return -100;
        }
        finally { OuterFinally++; Mark(6); }
    }
    public static int Retry(int unused)
    {
        try
        {
            Mark(7);
            Handle!();
            RetrySucceeded++;
            Handle = null;
            Mark(8);
            return 20;
        }
        finally { RetryFinally++; Mark(9); }
    }
}
```

The fixed definitions derive the following expectations before any generated
execution. Body entries count actual managed method invocations, while runtime
helpers and native function calls remain separate quantities.

| Definition | First result and trace | Retry result and final trace | Managed entries by root | First-call runtime roots | Native state after retry |
| --- | --- | --- | --- | --- | --- |
| RF00, failure disabled | `10`, `1246` | `20`, `1246789` | `1 + 5 + 4 = 10` | Already released; zero roots. | Zero registrations; two `offCalls`; one cleanup and native finally. |
| RF01, failure enabled | `-100`, `13456` | `20`, `13456789` | `1 + 7 + 4 = 12` | One subscription retains two roots despite zero native registrations. | The same retry succeeds and releases once; two `offCalls`, one cleanup and native finally. |

RF01's filter stores the opaque managed error and observes `InnerFinally == 0`.
The inner finally then increments its counter; the catch stores the same managed
error; the outer finally completes. Both managed references must be non-null
and strictly identical. Their private raw cause must be the provider's retained
native `Error`, while neither wrapper may equal that raw object. A successful
retry preserves both error references and clears only the fixture's handle.
RF00 leaves both error references null, so null/null equality is not counted as
an error-identity witness.

The compiled `Observe` method remains an actual demanded body because the
listener is installed, but neither case invokes it. This distinguishes the six
published bodies from the ten or twelve dynamic body entries per case.

## 3. Actual TypeScript/C07 source and emission evidence

One checked TypeScript 6.0.3 project reads seventy-seven source files plus one
resolution input and produces nine public binding types, three signatures,
three symbols and five scopes. Its diagnostics list is empty. The actual
options use strict checking, NodeNext module/resolution, no skipped library
checking, and no emit on errors. The normalized complete options and the
actual absolute output/root paths are both retained and joined.

The independent C07 reader checks the actual graph and per-input bytes,
integrity, logical locations, origins, complete resolution configuration,
module identity and finite callable shape. The source-emission audit separately
uses the same pinned compiler entry, checks the selected direct alias and
authored declaration in source ASTs, checks the emitted static import, excludes
extra runtime imports/dynamic import/require/eval/Function-constructor paths in
this finite source profile, and reproduces both full emitted files.

That audit makes **two isolated `transpileModule` calls**. The pinned compiler's
implementation constructs two internal single-file Programs and its emit
checker/resolver paths for those calls. The audit requests no additional checked
project or project-wide semantic diagnostic pass. `ExplicitCheckerRequests=0`
means no explicit checker request by that audit; it does not mean TypeScript
performs no internal Program/checker work. Thus the account is one checked
project plus two isolated transpiles and their two internal single-file
Programs, not one Program in all execution and not zero compiler work after
the checked project.

The first actual C07 admission exits 3 at `ACTUAL_AUTHORED_PROVIDER_INPUTS`.
The reader wrongly required `fixture/package.json` to have been read by the
Program. These explicit `.mts` inputs did not cause that read. The correction
requires the actual authored source and preserves every existing input-byte,
integrity, origin, configuration and compiler check. It does not insert an
unread package file into C07. A second reader compilation and second admission
accept the exact original C07 and emitted bytes. There is no second checked
project. The first source, binary, refusal and repair record are retained.

| Actual input-stage unit | Count and boundary |
| --- | --- |
| Checked TypeScript project | One; two actual emitted ESM files and one static runtime import. |
| Isolated emission audit | Two transpile calls with two internal single-file Programs; no target/native module import. |
| C07 reader admissions | Two: one reader-origin refusal, one acceptance of unchanged graph/emit. |
| C# compiler invocations for input tools and PEs | Five: reader twice, header tool once, binding PE once, fixture PE once. Core tool builds are separate. |
| Actual C06 extraction | One, from the new real binding PE and accepted C07 facts. |
| Authored native references | Two fresh processes, twenty-six checks each, zero generated managed bodies. |
| Whole-root CLR reference | Zero. |
| Producer and independent Verifier | One successful invocation each, using the same fixed fixture PE. |

The C07 byte hash is `02ac9369bcc18003831bbc281621d6568e397b05888c4d9303683cc8486a3ce5`; accepted facts are `62267ff80fc720086b9839dada0a9da82a3934252b3706aea9f20ba658b61ff0`.
The actual two-output emit receipt is `d8e25b39dee70c5ee439ce9ec1e2e3ec6d657d8f48a4667e08b2d5e646d7ab79`, and the complete
source-emission audit is `4b9367d5a239f9f54352260186e9c3ebf330a52655aa838539a5d31a0c73fbbd`. No binding type count or fixture
name is used as a substitute for these physical and semantic joins.

## 4. Real C06/header PE, fixture IL and accepted C03

The projector emits declarations from the independently accepted C07. Roslyn
compiles a real `GeneratedBindings.dll` once. C06 then reads that exact PE,
including TypeDef/MethodDef ownership, raw signatures, flags, zero RVAs and its
MVID. The header has ten type records and eleven selected bodyless method
records, two nominal delegate declarations and two native-view properties with
no managed backing fields. Its actual managed bodies and generated native-call
counts are zero. The header preserves the complete public C07 graph.

| Physical publication | SHA-256 | MVID |
| --- | --- | --- |
| Binding PE | `345708d3eedbc58bc36cad29687f3d4ff5569ec385d32424e40d801d9938127d` | `c54e4987-622a-4aaf-8314-f1d200630305` |
| Fixture PE | `ff7a888c809401cc0bce852dd0defaca8f9402365e22b6ba6986be492bde7c6f` | `b95cf4e5-d245-4402-9199-3074b638bb72` |

The C06 candidate hash is `aacb3d2bac16923daab63a6b11cf33c5a24f6ab30ac2ebe920de1e39b935a61c`. Its actual selected methods include
`StateListener.Invoke`, `Unsubscribe.Invoke`, the four property accessors,
`NativeProvider.subscribe`, and the four explicit boundary helper methods.
There is no `UnwrapState` declaration. A passive independent reader reopens
the physical CLI tables and joins all eleven selected records to their real
owner, raw signature and zero RVA; it does not load or execute the assembly.

The fixture has six actual methods and twelve observation fields. Its method
body bytes and EH tables are independently read from the fixed PE:

| Actual method | MethodDef token | IL bytes | EH clauses |
| --- | --- | --- | --- |
| `Mark` | `0x06000001` | 16 | 0 |
| `Observe` | `0x06000002` | 13 | 0 |
| `Select` | `0x06000003` | 36 | 0 |
| `Install` | `0x06000004` | 24 | 0 |
| `FirstAttempt` | `0x06000005` | 181 | 3 |
| `Retry` | `0x06000006` | 67 | 1 |

The physical `FirstAttempt` ranges are the inner finally try `[60,87)` and
handler `[87,106)`, the filtered region try `[60,106)`, filter beginning at 106
and handler `[130,160)`, and the outer finally try `[60,160)` and handler
`[160,179)`. `Retry` has try `[0,45)` and finally `[45,65)`. Those ranges join
the admitted C03 nesting; they are not inferred from a source comment or a
synthetic host `try/finally`.

One actual Producer invocation produces three modules, three entries, six
managed bodies and 444 expressions. The independent final Verifier accepts
the exact bytes: input and accepted canonical SHA-256 are both
`3bae281e06bae5bf28a87ff1135487cd757f40645c8a7ef9725601ab69c31ec7`. The proof is `499ab184f9c6a047b367f54a0ad9066266018e49e6d72201308fd1dffa6bac89`; its twenty artifact roles
rehash to the actual tool/source binaries. The 540 sealed import-stage pins
are stable before and after the metadata/Producer/Verifier stages.

The published generated binding ABI has one `ExternalBinding`, five
conversions and two callback contracts. Those five conversions cover the
listener's managed-to-native delegate, returned native-to-managed callable,
incoming state view and the two directional void results. The callback and
returned-callable contracts retain distinct identities and lifetime meanings.
No outgoing structural state view or merge call is present.

## 5. Independent source-kind admission and narrow successor

Two independent reads of the frozen predecessor disproved the initial
same-core assumption. The Producer unconditionally required four
Zustand-specific dependency roles and an inverse-state helper; the Verifier's
subscribe-only branch expected three roles without that helper. This is a
retained source-level finding. No old-core RF import or admission was run, so
it is not an observed old-core refusal.

A separate source-only copy of the frozen managed/native core is made before
the new tool builds. It is unrelated to the paused generic-lifetime Verifier.
Public C03/C05/C06/C07 Contracts remain byte-identical. Private transport and
proof version 6 select `native-callable-01-sync-i32`, require explicit
`NativeProviderSourceKind`, and carry the finite `NativeEmitReceipt`.

| Private source kind | Actual finite source contract |
| --- | --- |
| `ZustandNpm` | Retains the prior physical package/vanilla/middleware dependencies; the original-provider alias dependency is present only with the actual merge form. RF00/RF01 select the other branch; any old-definition compatibility replay is separate evidence. |
| `AuthoredTypeScriptEmit` | Subscribe-only imported ES module. Exactly four dependency roles: `authored-provider-esm`, `selected-typescript-source`, `authored-typescript-source`, `typescript-emit-receipt`. |

The authored receipt schema is `korda.research.authored-ts-emit/1`. It binds the
actual compiler entry (`typescript-compiler-entry`), two source pins, two output
pins and exactly one static import. Producer `NativeSourceAdmission.cs` and
Verifier `ProviderVerifier.cs` implement their checks independently; neither
uses a shared acceptance predicate from the other executable.

The actual joins are:

1. Provider `Module` equals the selected public C07 `BindingModule.Id`.
   The selected module uses Import mode and its `ResolvedInput` selects exactly
   one actual `BindingInput.Key`. The module and input content are identical.
2. The selected-source SHA matches that actual input's content and `sha256-`
   integrity. The distinct authored source matches exactly one other actual
   graph input. Logical input keys are not guessed from path basenames.
3. The four dependency roles, canonical receipt, two sources and two outputs
   have exact normalized paths and physical hashes. The selected output is
   the actual native provider module, while the authored output is the exact
   separate dependency. Source and output paths are distinct.
4. The actual compiler-entry bytes are pinned and receipt CompilerVersion
   equals public `BindingGraph.Extractor.Version`, with Package `typescript`.
   There is no invented `TypeScriptVersion` field in the public tool identity.
5. The receipt's one import joins the selected output to the authored output.
   A plain relative specifier resolves to that exact file. Absolute paths,
   URL schemes, query/fragment, percent-encoding, backslash and control-character
   specifiers are outside this finite source profile. The independent C07
   source/emit audit checks the actual AST import and direct alias, so the
   receipt is not treated as its own compilation oracle.

The consumer includes SourceKind in its native recipe domain and recursively
pins receipt Compiler, Sources and Outputs. The seven unique real files are
the C06 header, selected ESM, authored ESM, two TS sources, receipt and compiler
entry. The receipt itself binds the association and is an outer dependency;
realpath deduplication preserves exact content and role relationships. Emission
checks this inventory before and after. These provenance files are not counted
as the target's returned ESM-source load inventory.

The inverse-state helper is now derived from a real matching
managed-to-native `StructuralViewConversion`. Subscribe-only has no such
conversion, so there is no registered `state.unwrap` member and no corresponding
state type-policy dependency. When a reverse view actually exists, the original
validation/view references must still match the incoming view. This does not
reinterpret a public helper reference as another helper.

The actual RF publication registers exactly six helpers:
`delegate.invoke`, `native.returned.invoke`, `native.error.wrap`,
`native.error.restore`, `state.validate`, and `state.get-or-create-view`.
The exact CoreLib `System.Exception` retains the wrap/restore dependencies,
including for returned-callable invocation. These policies depend on actual
metadata symbols, declared signatures and C05 catalog ownership, not names
alone. Incoming state helpers are declared because the callback signature
requires them, but the two RF paths do not execute a callback conversion.

The actual final Producer is `f58a466c325680bf3635c48ed6ba1d7a414a75025c9b54e827d6b1077c177c46`, Verifier
`ac7efb1c96e060da013f5d12ddc0851c0003c6ec08b4479059eba31f94c5c178`, Protocol `6733ed65e981f70d0ef1de67dfc2d33efed7a356d0e5a50386ea439f85402638`, and unchanged public Contracts
`7d0009720220cb14860aa0a53a1a05526918bbe2c54676f18d4f6f9602be64bc`. The runtime template remains
`17317607c3eda026d7dd16aa866bec19d153f34a1cec132e2f59ae4df72b3455`, byte-identical to the frozen predecessor. The new work changes
source provenance, the actual optional-helper closure and recipe inventory;
it does not add a new error-unwind mechanism or an IL interpreter.

This stage establishes one actual legal acceptance. Source reviews identify
and tighten finite gates before admission; they are not reported as executed
negative-control coverage. The old Zustand results retain their original
authority. Any current-core compatibility replay must report its new source
closure, admission and targets separately, without crediting new definitions.

## 6. Retained runtime algorithms and exact observation boundary

The existing returned-callable adapter records the original native function,
nominal managed delegate type, public callback contract and attached
subscription IDs in a private weak association. Calling that carrier first
checks the exact delegate-invoke member and signature. The adapter calls the
stored native function through the actual `Reflect.apply`, with a ForeignCall
search barrier protecting the current managed activations.

Only an exception from that actual invocation is eligible for native-error
import. Parameter/result conversions and release-bookkeeping failures do not
inherit this meaning. The ForeignCall segment and its barrier leave before
the error is imported into the managed caller. For the supported actual Node
`Error`/`TypeError` brand, the retained helper creates or reuses the exact
opaque managed `System.Exception` and its private raw-cause association.
The Node host and brand policy are finite; this supplies no browser or arbitrary
cross-realm exception claim.

In RF01 the runtime returned-invoke frame identifies its actual managed caller.
The new wrapper begins the existing first search pass while that caller's
three EH activations are still live. The outer filter selects its handler
before the inner managed finally runs. Unwind then runs the inner finally,
enters the selected catch, and finishes the outer finally. Retry has a fresh
normal finally. None of these paths restores or exports the wrapper, because
the root handles the native-origin failure.

Successful result conversion is followed by release of roots attached to that
same returned function and exact public release member. A thrown invocation
does not reach this step. The independent native provider has already deleted
its registration, so native deletion and runtime release must be observed as
different transitions. RF01 deliberately exposes the interval between them.

The preexecution physical plan derives complete method/context/helper/native
maps and the full ordered EH/interop/foreign ledgers from the two explicit
source paths, actual fixed-PE calls/EH regions and accepted C03 identities. It
does not interpret IL or execute the generated program to predict itself.
Its sealed totals are 20/29 EH, 8/9 interop and 0/2 foreign-error events for
RF00/RF01, alongside the 10/12 managed entries. The exact per-stage maps and
identity witnesses are checked before and after all own-field observations.

Host observation has a specific storage effect. After `Install`, only Handle
has been stored by the fixture; the first typed field reads materialize the
nine declared zero integer slots and two null reference slots. The existing
runtime does this through `fieldSlots`. Handle identity and all generated
method/helper/native/EH counters remain unchanged. Later two observations
preserve the resulting static storage. It would be incorrect to require every
snapshot component, including the first lazy storage materialization, to stay
byte-identical during observation.

The source/physical plan review is `be64b0fe390b412264183fa51f9b0bc76e65d2380a6429b4b2b67dfb6caa9098` (119 passive checks,
18 assets); the input/raw-PE review is `2aeee1917b12325a5e57c8ad49bdc150f2c1e5b4656e4f9ecd86a485228f0c2d` (3,260 checks,
547 assets). Neither review invokes a compiler, reference, module, assembly,
Producer, Verifier, consumer, model or generated target. The actual target-result chapter below records the separate raw-observation
review and its authorship boundary.

## 7. Retained failures and their actual attribution

| Stage | Observed issue and retained correction | What did not change |
| --- | --- | --- |
| Source preparation before tools | An overbroad `merge` substring guard matched public `MergedDeclarations`; the guard was narrowed to the residual legacy identifiers. Exact terminal output is retained; the original inline generator is not claimed as a saved source file. | No compiler, TS Program, admission or target had run; no fixture/provider/case changed. |
| Initial input sealing | A review-file path used workspace `reviews` instead of `research/reviews`. The source snapshot and exact terminal error are retained; a full stderr capture is not invented. | No compiler/admission/native reference/target at this failed seal. |
| First actual C07 admission | Exit 3 at `ACTUAL_AUTHORED_PROVIDER_INPUTS`, caused by requiring an unread fixture package file. The v2 reader removes that false requirement and accepts the same graph and Emit. | Actual source, selected shape, TypeScript project, options and emitted JavaScript. |
| Physical-plan preparation | Diagnostic shortening changed `.ctor` to `ctor`. The correction splits `::` first and shortens only the owner namespace. | Real MemberRef, fixed PE, C03, source expectation and runtime. No consumer/target had run in this failure. |
| Coordinator result reader | Four passive false failures required unchanged static storage across the first field reads. The reader now checks the exact eleven default slots materialized on first observation and retains storage equality thereafter. | All actual target observations, code, expected fields, PE, proof and emitted publication; no replay. |

The first C07 refusal is an actual reader-stage failure. The two earlier
preparation errors and the diagnostic-plan error are different units; they
are not additional semantic target failures. The coordinator reader's first report
and correction also remain retained. None requires revising the sealed
behavioral expectations to fit a target observation.

## 8. Actual generated returned-callable execution

The accepted C03 and independent proof feed one actual static-JavaScript consumer
invocation. It emits ordinary and compact variants together. RF00 and RF01 each
run in a fresh Node process for each variant: four processes, twelve generated
root invocations. The host configures the authored provider once, then calls
generated `Install(0)`, `FirstAttempt(0)` and `Retry(0)` in that order. It does not
invoke the returned native cleanup function itself. The callback body `Observe`
is registered but is never delivered in these two paths.

The expectations were fixed from complete authored sources before compilation.
Before emission, a second plan joins their concrete call sites and exception
regions to the actual PE and admitted C03. It predicts full event arrays and
identities rather than evaluating IL. The independent physical reader confirms
three FirstAttempt EH clauses and one Retry finally, the ordered call maps and
the subsequent driver schedule. There is no expected-output input to the emitter.

| Case and root | Return | Trace | Native registrations | Runtime subscriptions / strong roots | Cumulative explicit releases |
| --- | ---: | ---: | ---: | ---: | ---: |
| RF00 Install | 1 | 0 | 1 | 1 / 2 | 0 |
| RF00 FirstAttempt | 10 | 1246 | 0 | 0 / 0 | 1 |
| RF00 Retry | 20 | 1246789 | 0 | 0 / 0 | 1 |
| RF01 Install | 1 | 0 | 1 | 1 / 2 | 0 |
| RF01 FirstAttempt | -100 | 13456 | 0 | 1 / 2 | 0 |
| RF01 Retry | 20 | 13456789 | 0 | 0 / 0 | 1 |

All rows above are measured in both formats. After Install, all nine integer
fields are zero. After FirstAttempt, InnerFinally and OuterFinally are one;
FilterCalls and Catches are one only for RF01. FilterSawInnerFinally and
CallbackAttempts stay zero throughout. RetrySucceeded and RetryFinally become
one after Retry; the other fields keep their preceding values. These checks
cover the complete nine-integer field set, not just the Trace projection.

RF01's original native function removes its registration, increments cleanup,
throws the retained Error and runs its native finally. The runtime then exits
the native ForeignCall barrier and imports the failure as an exact managed
System.Exception. Its filter executes before the inner managed finally: the
filter observes InnerFinally=0, produces digit 3, and only then does inner cleanup
produce digit 4. The selected catch produces digit 5 and the outer finally digit
6. Both finally counters equal one after the root completes.

The strict reference witnesses check non-null values: Filtered and Caught are the
same wrapper, distinct from the raw Error, and both private causes are the exact
retained native Error. The nominal test accepts System.Exception and rejects
SystemException, NullReferenceException, Delegate and MulticastDelegate. Its
descriptor is message `Native Error crossed a managed invocation boundary.`,
HResult -2146233088 and null InnerException. The raw Error association is separate
from InnerException. Both fields retain this same wrapper after Retry. No host
error export is exercised because the managed filter/catch handles the failure.

After FirstAttempt, Handle is still the exact registered managed delegate in
both cases. The native `lastReturned` is also the same original function at all
three observations. On RF01's retry, the authored function sees its inactive
registration and returns normally; the runtime then releases the outstanding
roots. Native offCalls ends at two, while cleanupCalls and nativeFinally each
end at one. RF00's second call similarly does not release a second runtime
subscription. Retry clears the managed Handle field and completes its own finally.

Native registration removal and runtime subscription-root release are separate
events. This experiment does not demonstrate collection: the observer deliberately
retains both handles, and the original native closure and provider's lastReturned
can still keep the callback reachable. No WeakRef timing or leak claim follows
from the zero explicit-runtime-root count.

| Actual entries/events per format | RF00 | RF01 | Total |
| --- | ---: | ---: | ---: |
| Generated roots | 3 | 3 | 6 |
| Managed body entries | 10 | 12 | 22 |
| Runtime helper entries | 2 | 3 | 5 |
| Native invocations | 3 | 3 | 6 |
| Delivered callback entries | 0 | 0 | 0 |
| EH events | 20 | 29 | 49 |
| Interop events | 8 | 9 | 17 |
| Foreign-error events | 0 | 2 | 2 |
| Typed host field reads | 36 | 36 | 72 |

Each case invokes subscribe once and the returned cleanup function twice. The
only helpers actually entered are native.returned.invoke twice per case and
native.error.wrap once in RF01. Registration of six helper declarations does not
establish calls to delegate.invoke, state.validate, state.get-or-create-view or
native.error.restore; their entry counts are zero. The unused bodyless property
declarations likewise do not establish property execution.

All managed frames, EH activations, barriers, handlers, pending transfers and
foreign segments are drained after each root. The first typed observation after
Install materializes nine zero integer and two null reference storage slots;
only Handle had previously been stored. This is the existing runtime's lazy
default-slot behavior. It creates no managed-body, helper, native or EH entries.
The later observations preserve the entire storage snapshot. The source and
observations do not support a blanket claim that every first-read snapshot is
byte-identical before and after observation.

The target loader records nine distinct file sources per process: the driver,
its identity helper, published runtime and identity module, three generated
modules, and two actual TypeScript-emitted provider modules. The independent
reader compares the source bytes returned by the Node loader with each disk
hash and the fixed publication. It also joins the selected module's actual
relative import to the provider and the runtime's actual node:util/types import.
The compiler, TypeScript sources and receipt participate in the seven-file native
provenance aggregate; they are not described as target-executed JavaScript files.

All 734 input pins and eleven publication/specification pins retain their exact
key sets and hashes. No core, source expectation or target driver is repaired
after an actual generated failure: all four first target processes pass. The
owner comparator performs 388 checks. The separate coordinator reader checks
7,586 passive assertions over 763 assets, including repeated exact pin checks;
that number is an audit count, not a count of language or BCL capabilities.

The coordinator reader's first report contains four failed assertions because it
incorrectly required staticStorage to stay identical during the first typed reads.
The source and observed default slots explain those failures. The first reader
and report remain preserved; only that reader's expectation is corrected to the
exact default materialization rule. No compiler, reference, consumer or target
is re-executed during either passive review.

| Actual result identity | SHA-256 |
| --- | --- |
| New admitted canonical C03 | `3bae281e06bae5bf28a87ff1135487cd757f40645c8a7ef9725601ab69c31ec7` |
| Independent proof | `499ab184f9c6a047b367f54a0ad9066266018e49e6d72201308fd1dffa6bac89` |
| Source/physical pre-execution event plan | `543cb603b2659cf17a49e34536770ea88b5855ef7da27db7117da779c83ef722` |
| Actual consumer/four-target execution receipt | `14b75c302e1a2297a80ab6b573628f6caf934647bd7463a12cd7076d77a18ecc` |
| Actual publication manifest | `75559529e1d43494b0c02eab682686f669c0f62d33fbd8095b596d08ceb0d7a4` |
| Runtime recipe fingerprint | `077595f1f32dba7a15173c11d69de49c5b20860ff5629242402ca30be86cc27f` |
| Ordinary RF00 observation | `bff4ffb5cdf02f8b59cfb7d26dc96808ae28d1e94b9938cc511fcf2e64e310eb` |
| Ordinary RF01 observation | `1b54d337f47477813cb72b25ffe832880c0248c640585fbb0819eb27fb13f856` |
| Compact RF00 observation | `bdd233cf8031abebcd92c5cbd88a124c6580655a78dec43dfffe2e9d7ea965f5` |
| Compact RF01 observation | `42a5e4f08c3212dda1fa122a2a12269d4b8bf0fcf98b6c3c1bc9188fc35ca5d0` |
| Independent input/PE/admission review | `2aeee1917b12325a5e57c8ad49bdc150f2c1e5b4656e4f9ecd86a485228f0c2d` |
| Independent physical-plan review | `be64b0fe390b412264183fa51f9b0bc76e65d2380a6429b4b2b67dfb6caa9098` |
| Final coordinator raw-observation review | `344188d0daee93a8b867261bc93cdb2cf0500963eee2bf1830e70703442440d5` |

The independent input reviewer reads actual PE and C03 bytes, verifies the
twenty proof artifacts and 540 import/admission pins, and performs 3,260 checks
over 547 assets. Its separate physical-plan review performs 119 checks over
eighteen assets. The coordinator authored the source-origin verifier gate and
consumer provenance-inventory changes; it did not author the input fixture,
source expectations, physical event plan, native reference or target driver.
The separate source and input reviews therefore remain part of the assurance
boundary, rather than describing the coordinator as independent of all core code.

These results establish the finite synchronous Node x64 authored-Error path.
They do not establish arbitrary JavaScript thrown values, cross-realm/browser
brands, callback failures in this fixture, async EH, general exception APIs,
whole-root CLR differential behavior, property access, or garbage-collection
behavior. No new BCL member is selected or executed as a newly covered member;
the historical 529-exact-key/524-row union remains unchanged.

## 9. Current-core inherited-source compatibility

The source-kind successor also reimports the existing four-definition
associated-wrapper fixture through its inherited ZustandNpm branch. Its fixed
C# source, PE, bodyless binding PE, C07/C06, original provider, host inputs,
case definitions and reference results are reused unchanged. There are no new
fixture/binding compiles, TypeScript Programs, C07/C06 extractions or native/CLR
reference executions. This is affected compatibility evidence for the shared
source-admission change, not four additional semantic definitions.

The new request changes only Profile, the runtime-source path with identical
runtime bytes, and explicit SourceKind=ZustandNpm. One Producer and one independent
Verifier accept it. The three modules' complete identities, types, fields,
methods, bodies, EH regions and physical PE revisions are unchanged. The exact
old/new canonical diff has 55 leaves: private profile/protocol and derived ABI
identities, seven source paths and catalog content, explicit source kind and
27 derived dependency hashes (24 RuntimeAbi and three PublicAbi references).

Before emission, the passive structural comparison rebuilds profile, public ABI,
empty-native graph, runtime-catalog and member hashes from the actual serialized
records and fixed protocol source. Every changed dependency is joined to its
full provider symbol. The reconstructed expected canonical equals the actual
new canonical. Its 2,684 checks pass. Six conversion keys, two binding keys and
62 managed symbols remain identical. Exactly two complete callback keys change
because their admitted ABI-content component changes; the bijection uses full
structured owner, callback ID and ABI content. It does not strip suffixes, match
names or ignore event/helper columns.

One consumer emits both formats. Four old definitions execute once in each
format, in eight fresh processes. A01 preserves associated wrapper identity
through reimport; A02 also exports the original native cause to the outer host;
A03 swallows the callback error and completes normally; A04 replaces it with the
actual managed DivideByZeroException. Both original selected functions remain
strictly identical before and after. The inverse-view helper is present and
actually entered in these dual-binding cases, while it is absent from RF's
subscribe-only publication.

Per format, the affected replay records four cases, eight generated roots,
65 managed-body entries, 87 helper entries, sixteen native invocations and
sixteen callbacks, 311 EH events, 210 interop events and eighteen foreign-error
events. The four immediate-action host reads are the setup reads; all 128 final
reads include those four and the 31 final fixture reads per case. Each process
returns twelve verified source files with nineteen exact resolution edges.
There are 96 returned file records and 152 resolution edges across all eight
processes. Neither those counts nor the repeated definitions add BCL coverage.

The first consumer and ordinary A01 target exit successfully. Their initial
loader reader then rejects one real entry-resolution row because it expects an
absolute filesystem path as the root specifier; Node supplies that exact driver's
file URL with parentURL=null. The original candidate, script, failure, source
loads and A01 observation remain unchanged. A separate reader v2 changes only
that comparison to the precise file URL, passively validates the existing A01
record, and then a new sealed continuation runs the remaining seven targets.
There is no consumer rerun, A01 rerun, target exit failure, semantic result
change or core repair. The final owner comparison passes 1,908 checks.

The 595 admission pins, 620 consumer/target input pins and eleven publication/
specification pins remain stable. The continuation first pins 640 inputs for
passive validation, then includes the successful A01 review as its 641st input
before running the remaining targets. The final set equals that exact 641-key
pre-target seal. These are distinct phase inventories, not conflicting totals.

A separate coordinator reader independently reconstructs the two full callback
keys and compares thirteen complete semantic observation components, including
all nested maps, field values, reference relations and event arrays, against
the retained original records. It checks current proof/core/provenance and
actual returned-source bytes separately. All 12,445 passive assertions over
672 assets pass. Its first reader paired the 640-key passive seal with the
641-key final target seal by filename; that failed report is retained. The
correction compares the correct target-phase seal and separately verifies that
the only intervening addition is the successful A01 review. No target or
compiler runs during either coordinator review.

| Affected replay artifact | SHA-256 |
| --- | --- |
| Admitted canonical C03 | `806940a779d7a4068dab9996782fc52b8688a008e35f9209d0fc72270eef411f` |
| Independent proof | `500b1d2a2d209a3ee99c94e34b156fe2eac2cdf9c359ba8a4fd704d5c389cf7e` |
| Structured comparison | `3aee39302b6e28f870cc21a46f2ef303a44322207163f202a393f56e82ef3e4c` |
| Complete-key mapping | `0f292f11f125ab5783f39351ec1d27047da31aeaa6886b9bb594968dc0e9c1e5` |
| Pre-target comparison contract | `bbaa6c00e1da6ec67a73c08443cf4eb5ea77ed6d0abd5521cb9450212f969f38` |
| Actual combined execution receipt | `c987b25844d6cf80669af5fde40c975f3c2d8b129ebc245a7e554dba0af6e9db` |
| Actual manifest | `564dbf3ca22ac155663a7ed87f652dc3e01fad759dd31ad44f68304f5743600d` |
| Runtime recipe | `04a8850b39c6b2b5d306411483f83f3ca4829dba95b68dafb3944b210e162bf7` |
| Coordinator full-observation review | `501b79dc9191c2968820238d3d06f133c4c7bd47c86e9d8885afd02c08958a15` |

Both RF and this affected replay use the same final Protocol, Producer, Verifier,
consumer, runtime template, public Contracts and fixed Node binary. They have
separate actual C03/proof/publication identities because they are different
inputs and provider sources. This establishes six distinct definitions per
format on that successor: two new RF definitions and four affected definitions,
in twelve fresh target processes overall. It does not transplant the earlier
118-record corpus or all historical BCL evidence onto the new core.

## 10. Reproduction and evidence joins

The study root is
`/workspace/scratch/fb50e887a06b/research/native-callable-failure-next-01`;
the independent successor tools are in sibling `native-callable-core-01`.
`reproduction-commands.json` retains the exact argument arrays of all three
actual input-stage receipts. It preserves stage exit codes and source-stage
authority, including the first C07 exit 3. These are recorded actual commands,
not a claim that this documentation preparation executed them again.

For an audit, first rehash the stored input and proof artifact maps. Read the
original and accepted canonical bytes, actual header/metadata and emission
receipt without rebuilding the fixed fixture. For a deliberate new replay,
use a new empty output directory and the frozen PE/source/requests. Never
overwrite the retained failed or successful evidence. A minimal separate
import/admission/emission replay has this command shape:

```sh
study=/workspace/scratch/fb50e887a06b/research/native-callable-failure-next-01
core=/workspace/scratch/fb50e887a06b/research/native-callable-core-01
dotnet=/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet
node=/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node
replay="$study/replay-new-01"
mkdir "$replay"
"$dotnet" "$core/producer/bin/Release/net11.0/Producer.dll" \
  "$study/actual-inputs-01/request-01.json" "$replay/import"
"$dotnet" "$core/verifier/bin/Release/net11.0/Verifier.dll" \
  "$replay/import/canonical.json" "$replay/verified"
"$node" "$core/consumer.mjs" "$replay/verified/canonical.c03.json" \
  "$replay/javascript" "$replay/verified/proof.json"
```

A new target replay must build a fresh spec from that publication's actual
manifest/canonical/proof hashes and the unchanged cases, with one fresh process
for each case and format. The retained `execution-01/run-first.py` records the
original seal, one consumer, four fresh target commands, passive loader logs,
per-case observations and comparisons; `run-case.mjs` itself records rather
than asserts the semantic observations. The comparator then checks the full
maps and event arrays. A new replay is separate evidence and is not performed
to fill this draft.

Recreating the TypeScript/header pipeline is a different stage: use the
retained extractor, corrected C07 reader, source-emission audit, projector,
offline compiler response files and header tool in a fresh publication.
The actual first extraction is preserved, so simply auditing its receipt does
not create another TS Program. Rebuilding the fixture would create another PE
publication and must not silently replace this same-PE experiment.

The following physical byte pins identify the exact input, compilation,
admission and runtime artifacts. These are reproducibility identities, not
files distributed by this documentation repository:

| Source or evidence role | SHA-256 |
| --- | --- |
| `provider-source` | `7dc377e6b16637eb9c95cc1d6247341e8983dbec2f58996900557d5d4e4f5568` |
| `selection-source` | `3d9503eeee80372ec1a75ec0e3e163395041aaed9016e725218bb1f970922d99` |
| `fixture-source` | `fcb56608c01dd6ffd3a603a2a0b16535a339a25fec60fe8f82fb5fff4b14c53e` |
| `case-definitions` | `620ba046b7e6045710c26b5662757191228abcf25c5e2627284c68ec517a2230` |
| `c07-bytes` | `02ac9369bcc18003831bbc281621d6568e397b05888c4d9303683cc8486a3ce5` |
| `facts` | `62267ff80fc720086b9839dada0a9da82a3934252b3706aea9f20ba658b61ff0` |
| `emit-receipt` | `d8e25b39dee70c5ee439ce9ec1e2e3ec6d657d8f48a4667e08b2d5e646d7ab79` |
| `source-emission-audit` | `4b9367d5a239f9f54352260186e9c3ebf330a52655aa838539a5d31a0c73fbbd` |
| `selected-esm` | `bda32adc87f58b18891e07f42657c2a96fa2c2307dc6ca8ab150526908db5d40` |
| `authored-esm` | `647e6a0826320f131fbf82ca126b95ecdae18cf579ad08dc734d87e981791e4c` |
| `binding-pe` | `345708d3eedbc58bc36cad29687f3d4ff5569ec385d32424e40d801d9938127d` |
| `header-candidate` | `aacb3d2bac16923daab63a6b11cf33c5a24f6ab30ac2ebe920de1e39b935a61c` |
| `fixture-pe` | `ff7a888c809401cc0bce852dd0defaca8f9402365e22b6ba6986be492bde7c6f` |
| `physical-metadata` | `502a24b694ddc6f5b5c3470691a969ac54bb7316090dfcc2ffe8b9fc3c6fa12f` |
| `accepted-canonical` | `3bae281e06bae5bf28a87ff1135487cd757f40645c8a7ef9725601ab69c31ec7` |
| `proof` | `499ab184f9c6a047b367f54a0ad9066266018e49e6d72201308fd1dffa6bac89` |
| `initial-input-stage` | `3f649c48365e2c7059a018157ce60dcb3c9819bd4c7409356ccaa5c2603a98df` |
| `continued-input-stage` | `8c622cdb947299056cc1e2273d6aa862e16cff63d98ae94099df379cee04e1b9` |
| `import-admission-stage` | `13be0e3ec2b8bbf40055e855e8c11aa2bf3d16325712322eb6b3a05afdffaade` |
| `producer-source-gate` | `ebf563ed1ff32f62cd2f9eae78fc299e113ebbca6768f6bf4fb15b3c4a9a0526` |
| `verifier-source-gate` | `097fd244d9396de3a4a47ed57b0c4afab292e7b40e2b1837c2de3b5d9358610f` |
| `consumer-source` | `eaaebc1e59e186257df581caed938868c152d5644c2ac78a9f581f20d7e7814d` |
| `runtime-source` | `17317607c3eda026d7dd16aa866bec19d153f34a1cec132e2f59ae4df72b3455` |


## 11. Implementation and remaining acceptance

The precise implementation obligations remain with the existing owners. The
public Contracts assembly and C03/C05/C06/C07 declarations are unchanged.

| Owner | Required implementation and acceptance behavior |
| --- | --- |
| JS-TS-EXTRACT | Preserve the complete actual Program/resolution-input graph and normalized options; an explicit .mts source does not imply that a nearby package file was read. Distinguish checked-project extraction from isolated emission-audit transpiles and their internal Programs. |
| JS-BINDING-IR | Carry explicit source provenance with exact graph/module/source/output/receipt joins and independent consumer checks. A receipt hash alone does not prove that source and output correspond. |
| JS-BINDING-PROJECTION | Produce actual bodyless binding PEs from the accepted graph; join C06 to physical CLI ownership, signature, flags and RVA. Do not infer property-body execution from header declarations. |
| JS-INTEROP and JS-CLOSURES-DELEGATES | Invoke the exact retained native callable through its admitted nominal delegate contract. Release only its attached roots after normal invocation and result conversion; preserve them on invocation failure and permit the same handle's legitimate retry. Keep native registration state, explicit runtime roots and collection observations distinct. |
| JS-EXCEPTIONS | Leave the foreign search barrier before importing the supported raw Error; preserve exact opaque managed type/cause identity and the existing filter-before-inner-cleanup order. Conversion failures and bookkeeping failures do not become native invocation errors merely because they are near a native call. |
| JS-MODULE-LINK | Include source kind and all physical receipt dependencies in the recipe; recursively bind the actual compiler, both sources and both outputs, while separately verifying actual returned runtime source loads. |
| JS-VALIDATION | Reproduce complete fields, strict identity guards, full event arrays and drained state on both formats. Keep actual reader/driver failures and first-read default materialization visible. Future finite-gate negative controls must be executed and independently attributed before being credited. |
| JS-INTEGRATION | Admit and execute affected inherited-provider paths on the same successor tools and source pins; do not relabel earlier-core coverage as a fresh current-core run. |

The admitted authored shape remains synchronous and narrow: one imported subscribe,
a two-state listener declaration, a zero-argument void returned callable, one
selected module and one emitted provider module. Its zero-argument/void signature
has no legitimate argument-conversion or result-value-validation failure to claim.
Private runtime-state corruption is not substituted for such an input.

The related generic-lifetime Verifier remains paused at the separately recorded
platform restriction; this study does not resume it or use its incomplete proof.
The retained Full Stack C10/HTTP read, cancellation, ownership and retry composition
is separate ongoing work. Broader runtime, language, BCL, React/host and toolchain
obligations remain open. All 75 implementation tasks retain planned_candidate
status and false implementation authorization; the dependency topology is unchanged.

## 12. Subsequent finite authored-source admission controls

This section records the completed, independently reviewed continuation of
§5's source-admission obligations. It uses the exact frozen private
`6-native-callable` tools and the accepted RF input from §§2–8. It adds no
compiler implementation or runtime change. The seven definitions are one legal
physical-relocation calibration, five semantic source-association failures and
one separate post-admission physical-freshness failure. Their names are P00 and
N01–N06; the physical-freshness control is N05.

The actual stage consists of **six Producer invocations, six independent
Verifier invocations and two consumer invocations**. All fourteen process
receipts are retained. There are zero C# or TypeScript compiler invocations,
zero checked-Program or isolated-transpile invocations, zero native/CLR
references, and zero generated target executions. Existing RF and affected
Zustand observations are not replayed or re-credited.

### 12.1 Fixed baseline, calibration and actual outcomes

The baseline uses the same complete provider, selection and managed sources
already printed in §2, the same physical PEs, actual C07/C06 artifacts and
frozen core identities recorded in §§3–5 and §10. All requests keep
`Builds=[]`. A passive preparation first reproduces the complete original
bundle/header/receipt bytes and their documented hash domains: 68 checks over
58 frozen assets. Thirty new control/preparation files and the actual tools
are separately sealed before any of the fourteen process invocations.

P00 copies only the compiler entry into a regular, separately allocated local
file, with a distinct inode and link count one. Its bytes equal the original
TypeScript 6.0.3 entry. A copied emission receipt names that copy, preserving
its role, hash, version, sources, outputs and imports. The request changes only
the receipt dependency path and actual new receipt hash. Source/output/header
paths, PEs and all semantic C03 modules remain unchanged.

The actual P00 Producer output exactly equals the pre-sealed expected
canonical. Compared with the original RF bundle, its only two structural
differences are the receipt dependency's path and hash. The unchanged
independent Verifier accepts this real Producer output; the consumer then
emits from that exact real canonical/proof pair. This establishes legal
provenance relocation and emission. No emitted application is loaded.

| Definition and exact intervention | Actual Producer result | Actual independent Verifier or consumer result |
|---|---|---|
| **P00 — legal relocation.** Move the receipt and a byte-identical compiler entry as described above, updating declared paths/hashes normally. | Exit 0; exact expected canonical. | Verifier exit 0, then consumer exit 0; seven native provenance files. |
| **N01 — explicit kind/role contradiction.** Change only `SourceKind` from `AuthoredTypeScriptEmit` to the supported enum `ZustandNpm`, retaining the four valid authored dependency roles. | Exit 2, `invalid-input`; `NATIVE_SOURCE: exact artifact role count`. | Exit 4, `SEMANTIC_REJECTION / NATIVE_PROVIDER_DEPENDENCIES`. |
| **N02 — wrong but internally consistent selected input.** Set the copied C07 module's `ResolvedInput` from `fixture/selection.mts` to the existing `fixture/authored-provider.mts`, and its `Content` to that input's real content. Keep the provider selected-source pin on the actual selection. | Exit 2, `invalid-input`; selected C07 input / TypeScript source bytes and integrity. | Exit 4, `SEMANTIC_REJECTION / NATIVE_AUTHORED_C07_SOURCE_HASH`. |
| **N03 — ambiguous authored-content association.** Append a copied authored `BindingInput` with only its key changed to `control-only/authored-input-alias.mts`; retain the actual relative path, package, content and integrity. | Exit 2, `invalid-input`; distinct authored source is an actual C07 Program input. | Exit 4, `SEMANTIC_REJECTION / NATIVE_AUTHORED_PROVIDER_C07_INPUT`. |
| **N04 — valid relative syntax, wrong resolution.** Change only the receipt import specifier from `./authored-provider.mjs` to `./selection.mjs`, retaining its original real importer and authored resolved endpoint. | Exit 2, `invalid-input`; static import resolves to the exact emitted authored module. | Exit 4, `SEMANTIC_REJECTION / NATIVE_AUTHORED_STATIC_IMPORT_RESOLUTION`. |
| **N06 — equal output bytes, wrong declaration path.** Point the receipt's selected-module output at a byte-identical control-owned copy while retaining the provider's original `ModulePath`. | Exit 2, `invalid-input`; receipt selected emitted module / native provider. | Exit 4, `SEMANTIC_REJECTION / NATIVE_AUTHORED_SELECTED_OUTPUT`. |
| **N05 — recursive physical freshness.** After P00's actual acceptance and successful consumer, append one fixed comment only to its isolated compiler copy; retain the accepted canonical, receipt, proof and expected hash. | No Producer invocation; no Verifier invocation. | Consumer exit 2, `NATIVE_PROVIDER_OR_HEADER_PIN`, naming that exact compiler-copy path; no output directory created. |

All five semantic Producer failures occur at `metadata-il-import`, before
canonical publication. For each, the independent Verifier is deliberately
given a separately constructed invalid candidate after the Producer refusal.
That candidate is never labelled a Producer output. Every such Verifier
refuses before writing an accepted canonical or proof; none is passed to a
consumer or target. There is no unexpected admission or earlier schema,
profile or stale-content refusal credited to a deeper source relation.

### 12.2 Normal identity refresh and finite attribution

The semantic controls refresh the normal affected identities before execution.
N01 changes no embedded semantic hash. N04 and N06 serialize a new canonical
receipt, hash its actual bytes and update its exact dependency path/hash in
both request and candidate.

For N02 and N03 the order is explicit:

1. Recompute the C07 `PublicShape` framing over Modules, Symbols, Types and
   Signatures. N02 changes the module; N03's input-only addition leaves this
   value equal. Recompute C07 `Content` with empty Content and the final
   PublicShape, using the documented UTF-16 framing and code-unit lengths.
2. Place the complete graph into the copied C06 header ABI and the matching
   binding-owner C03 public ABI. The fixture/CoreLib empty native graphs stay
   untouched.
3. Recompute the header ABI under
   `korda.c06.header-research/v1/PublicAbi`, then its Candidate-domain content.
   Serialize the header and replace the request/bundle's exact physical header
   path and SHA.
4. Recompute the binding owner's public ABI under
   `korda.c03.interop/v1/NativePublicAbi`. Refresh `RequiredContent` on the
   one PublicAbi dependency whose complete provider module owns that ABI.
   Consumer/provider/kind/origin remain unchanged.
5. Serialize the invalid canonical candidate normally and record its actual
   file SHA. No accepted proof, module proof or capability set is invented.

The original checked Program, admitted C07 facts, export origins and emission
audit remain historical input evidence. N02/N03 are deliberately corrupted
candidate graphs, not new actual C07 extractions. N02 retains 78 unique input
keys and the module/input content agreement. N03 has 79 unique keys and
creates two content associations without a duplicate-key shortcut. This
finite source-role rule does not assert that public C07 universally forbids
two real files with identical bytes.

N06 is credited only for the first selected-output/provider path join. Its
retained import endpoints do not validate the relocated copy as their
importer; no later relation is claimed valid. The structural differences are
P00 2, N01 1, N02 8, N03 6, N04 2 and N06 2. An added input object is one
structured difference in that accounting, not one scalar leaf.

### 12.3 Genuine accepted proof followed by one recursive leaf change

P00's real proof contains the same twenty Contracts/Protocol/Verifier tool
artifacts as the original proof. The compiler entry is absent from that list.
The positive consumer's seven-file native inventory reaches the relocated
compiler through `sourceEmission.compiler`. The physical recipe changes
legitimately because the declared receipt/compiler paths are recipe inputs.

Before N05, the actual canonical and proof retain their accepted bytes, all
twenty proof artifact pins still match, and all six top-level native
provider/header/dependency pins match. Among thirty sealed new inputs, the
isolated compiler copy is the only changed file. All fifty-eight frozen
assets and the separately pinned executable tools remain unchanged.

The compiler entry's original SHA is
`569177652966bd528c319171c7dd22860dbf72bde116cbc4f644f1d02bb12e39`;
the copied entry after the one fixed ASCII comment has SHA
`b03de0f6bfd9fd6ae3409ab12c51ac4650fdb879699dac9da69d226f86b37457`.
The original installation is untouched. The consumer diagnostic names
`native-callable-source-controls-01/cases/P00/artifacts/typescript.js`
under the local research root, and refuses before creating the new output.

This is a receipt-recursive physical check after genuine proof acceptance,
distinct from top-level tool or provider-pin checking. N05 intentionally does
not refresh the expected inner hash: stale physical bytes are its condition.
It is counted separately from the five normally hash-refreshed semantic
controls.

The isolated copy remains in its changed state for review. Its successful P00
publication is historical evidence and is not advertised as currently
replayable against the now-drifted copy. No restore, repeat consumer call or
target execution conceals that state.

### 12.4 Independent review and reproduction identities

The independently authored passive reader reconstructs full candidate and
request bytes directly from the baseline and public framing rules; it does
not invoke the experiment author's encoder, Producer, Verifier, consumer or
generated JavaScript. It compares every retained difference and first reached
predicate, checks all fourteen actual process receipts, reproduces module
semantic digests and publication recipe/native artifact hashes, and verifies
the genuine proof and isolated physical change.

The review passes **665 passive checks across 327 read files**, with no
remaining finding. Its preparation initially failed `ast.parse` because a
new reader token `else79` lacked a space. The original source and diagnostic
are preserved. That failure invoked no experiment; the corrected passive
reader passed on its first actual review invocation. No core, input,
expectation, proof or reference was modified.

| Retained local record | SHA-256 |
|---|---|
| Fixed control definitions, `controls.json` | `a0ba9e64ff5cf1bf8f6af4712f348f77e388754fdf31960069d077139d66318a` |
| Preparation and normal refresh rules | `fa21925b2f3a0143b5d6e121a3b1975afbbc417f706ebc5560946c95e1a69624` |
| Baseline passive inspection | `f815ef9c0c586c66561a749301a574c924c6fe8cdfd41d099eefef1153b8b920` |
| Pre-execution seal | `c88b42f82c8512ad07844866a7005d8503f05be8e36328fb6cdea512edf5df93` |
| Actual fourteen-stage execution | `d5c2735e60a51d64631dbe6ac93ffc25b612b828ad657a0d650607c4ddc94581` |
| Final owner result | `88d0b702d563bcffe9201428981b88585b012f60cc58718a371f37ca533f3e0c` |
| Final owner explanatory notes | `8e555e1cc2a4089ab47695033b8c86900abc083cf3df39ce58f3ce301716f994` |
| Actual P00 accepted canonical | `fc331f409760e29934b81ff2e752f4fbdbe2776e800ea7065676c0f30c25f493` |
| Actual P00 proof | `95eefeb8c4ac4c087b904f62b0cc2f4ecbc8b1f2f06368db012fa1713b8c5d9d` |
| Actual P00 emitted manifest | `70db412278aa4b07074739668eaaf79606243ce5f274c1841405b667d22667ed` |
| Actual P00 runtime recipe fingerprint (derived domain) | `cd1a3189e8f7a35f76a9b1d734d7e596a9abe86c5bce3376a8e750b22a4ea74a` |
| N05 precondition across proof, top-level pins and recursive leaf | `62524fb51e3be5b24de1fa3ddcaa0314043e61280fb6395faea7310f4f21bdee` |
| Independent review | `bf98d4498eea8efeb80e254e5ca473800b2e147c33c00c2bd0a5f03e55a7f5b7` |
| Independent explanatory notes | `256d1bb0ef2b1ad5992fea902aa4485d50bb2d54946acc5d525df33afa7a7e6e` |

The runtime recipe row is the SHA-256 of its canonical component array; the
other table rows identify file bytes. Stability claims above describe the
sealed experimental interval. This later authorized section append preserves
the complete frozen article as a byte prefix; the original article is also
retained at Design commit `cdb49b7b4f3d64d1865b65079ca787b9f7ec814b`.
The experiment seals and results are not rewritten to hide that later
documentation change.

The local experiment driver is
`0331c500d03ecebb0d0d7857efffd751a7d900ba1dcf1201ba907430cfbecaf0`.
The actual commands use the pinned .NET host to run frozen `Producer.dll`
with each control request and a fresh output, then frozen `Verifier.dll`
with the real P00 output or the explicitly invalid candidate and another
fresh output. The two consumer commands use the pinned Node host with the
real P00 accepted canonical/proof and distinct publication destinations.
Their complete argument vectors, order, exit codes, stdout and stderr are
retained in the actual execution receipt. These source-level definitions and
identity-refresh rules are the durable reproduction specification; raw
drivers, candidates, binaries and logs remain local.

### 12.5 Implementation obligations and remaining coverage

JS-TS-EXTRACT, JS-BINDING-PROJECTION, JS-BINDING-IR, JS-INTEROP,
JS-MODULE-LINK, JS-VALIDATION and JS-INTEGRATION must preserve the distinction between checked-source facts,
candidate graphs, physical provenance and independent admission. Supported
source kinds need exact role domains, selected-source joins, unique finite
authored-source association, actual relative import resolution and exact
selected-output/provider path agreement. Publication must rehash recursive
receipt leaves after proof validation. A valid logical relocation and a stale
physical leaf require different acceptance outcomes.

These controls do not establish compiler-version mismatch handling,
arbitrary same-version compiler substitution, all selected-source receipt
paths, dynamic import/require or traversal variants, universal duplicate-key
rules, or general source-to-output semantic equivalence. They add no managed
body, native callback, subscription release, GC, async, Browser, Full Stack or
BCL runtime coverage. The independently paused generic Verifier is untouched.
The historical 529 exact BCL keys and 524 rows remain unchanged, and all
implementation authority stays with the existing planned-candidate gate.
