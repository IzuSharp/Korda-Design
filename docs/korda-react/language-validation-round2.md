# Round-two language validation and implementation evidence

Status: active Linux research; partial evidence, no product acceptance. This ledger
supplements [semantic-validation.md](semantic-validation.md) and does not relabel
first-round models as generated compiler results.

The [round-three continuation](language-validation-round3.md) preserves this
historical checkpoint and records the subsequent signaling-NaN repair, the
550-input model's transition to actual generated execution, wider raw-float
cases, upstream source reuse and additional language/context experiments.

## 1. Recomputed starting point

The published Design `35a2f96fd5d0f567671989b9daf4d0eb426846ad` was re-read row by
row. The 193 historical entries have exactly these registered evidence classes:

| Registered evidence at round-two start | Rows |
| --- | ---: |
| No local evidence registered | 173 |
| .NET compile/run only, SV-01 | 5 |
| Bounded generated numerical path, SV-02/03 | 2 |
| Manual runtime/Task/iterator model subset, SV-04 | 11 |
| Documentation/compiler-service entry rather than executable language addition | 2 |
| Total historical rows | 193 |

The 24 CB supplements have acceptance obligations but no per-row local evidence
column. Their future expectations therefore count as **zero additional completed
local rows**. Existing SV results may be linked to precise subsets subsequently;
they cannot be inferred from that prose. The 6,225 numerical input cases came from
20 methods and are not 6,225 independently validated language features.

The target profile already contained B01–B34 at that published commit. Earlier
summary text saying 33 BCL families omitted B34 from its count; round two corrects
the count without presenting B34 as a newly expanded scope.

## 2. Real shared experimental route

The Linux experiment uses the verified .NET 11.0.100 SDK / 11.0.0 runtime, Roslyn
5.12.0 and Node 24.22.3. Roslyn's matching source pin is
`1324e1d34a0490454837a22370e75bbaeecffb87`. The route is actual C# binding and Emit,
real PE/portable-PDB import, owned typed IR, explicit lowering, Babel AST/printing
and executed JavaScript. The .NET assembly is independently invoked for the oracle.
See [language-implementation.md](language-implementation.md) for the algorithm and
its relationship to the canonical contracts.

Each run preserves source/tool/body hashes, real operation/CFG facts, decoded IL,
typed block states, source/IL origins, lowered operations, printed output and typed
observations locally. None of these temporary projects or raw outputs is published.
The formal test definitions below and pinned algorithms permit reconstruction.

The conservative and optimized variants share semantic helpers. Their agreement
is a regression check for the named peepholes, not two independent implementations
of the entire language. An entry with several input values is counted once as a
scenario and separately by input count.

## 3. Executed increments

| Evidence ID | Distinct source scenarios / inputs per output variant | Metadata method definitions / imported executable nodes | Observation and exact scope |
| --- | --- | --- | --- |
| R2-L01 | 8 / 8 | 13 / 105 | Int32 wrap/checked overflow, loop, direct call, ref mutation, struct copy, actual constructor/init accessor, typed array |
| R2-L02 | 16 / 16 | 51 / 880 | Class/interface dispatch; generic statics/identity function; boxed mutable struct/interface mutation; closure/local function/foreach capture; delegate combination/removal; in-receiver defensive copy; Nullable; bounded patterns; three EH combinations; iterator early disposal; cctor; array ref; goto |
| R2-L03 | 7 / 7 | 36 / 994 | Completed/incomplete await; fault before incomplete await; await in finally; actual custom completed awaiter; ValueTask; TaskCompletionSource/resumed consumer |
| R2-L04 | 11 / 13 | 139 / 1,355 | Record/record-struct equality and with-copy; ordinary union plus closed hierarchy; extension property/indexer; labeled continue; primary constructor/required/init/field; instance compound assignment; static-abstract generic operator; default interface body; runtime relational/property patterns; declined interpolation handler |
| R2-L05 | 1 / 1 | 11 / 74 | All five UnsafeAccessor kinds: constructor, init setter, private field, static method and static field |
| R2-L06 | 9 / 9 | 18 / 443 | Array/readonly Span, UTF-8 literal data, source and external InlineArray, stackalloc/pointer arithmetic, params ReadOnlySpan, CollectionBuilder and String.AsSpan |
| R2-L07 | 4 / 4 | 5 / 185 | Managed reference identity, null references/empty Span, same-width primitive Unsafe.As reinterpretation and bounds exceptions |
| R2-L08 | 7 / 7 | 45 / 1,775 | Async iterator completion/early disposal/cancellation, token callback order/disposal, canceled Task identity/status, await using and exception replacement across await in finally |
| R2-L09 | 6 / 6 | 6 / 241 | Rectangular array layout/ref iteration, vector covariance and invalid stores/refs/Span, UTF-16 char RVA data and bounds |
| R2-L10 | 13 / 13 | 50 / 388 | Executable source extracted unchanged from 13 pinned Roslyn upstream tests; Console output compared to independent .NET execution; two initialization cases observe normal completion only |
| R2-L11 | 1 / 2 | 14 / 69 | Exact root closure with both interface implementations, delegate target and cctor retained; six unreachable executable bodies removed in optimized output |
| R2-L12 | 10 / 10 | 40 / 488 | Multiple closed interface implementations; constructed override context; virtual/generic/nominal delegate identity; field-event compare-exchange loop; reference variance; actual exception inheritance; same-agent reentrant Monitor; boxed struct equality |
| R2-L13 | 14 / 14 | 29 / 593 | Generated reflection callers and real source target bodies; bounded member/constructor/generic/ref-out invocation plus reflection-owned exception wrapping; typed expression factories/evaluation without eval |
| R2-L14 | 9 / 9 | 18 / 770 | Actual Roslyn CallSite/Binder payloads; dynamic arithmetic/text/member calls, compile-time argument flags, overloads, named evaluation order, checked overflow, failures and polymorphic rule selection |
| R2-L15 | 4 / 4 | 6 / 139 | Exact scalar/array/ReadOnlySpan String.Concat overloads, identity-sensitive empty fast paths, null-array failure and five-part interpolation-like concatenation |
| R2-L16 | 4 / 18 | 9 / 247 input nodes; 337 canonical expressions | Independent public C03 region import, compiled verifier and C03-only static consumer; loops, refs, filters/finally, actual synthesized await state and effects; two Babel formatting variants |
| R2-L17 | Separate regression/model lanes: 48 negation inputs, 8 direct roundtrips, 550 model inputs | Generated negation 6 / 90; roundtrip 1 / 4; isolated model has a separately emitted .NET oracle | Generated 46/48 and 6/8 per variant; two Single signaling-NaN losses remain in each lane. Isolated typed RawSingle model matches all 550 .NET observations; it is not generated compiler support |


All R2-L01–L16 inputs passed their stated two output variants against .NET, with zero remaining
active EH frames. Method counts include abstract declarations and compiler-generated methods in
those assemblies, including bodies not reached by a particular scenario. They are not
additional language feature counts. R2-L01–L15 total **120 distinct entry scenarios and 123 input cases per variant**.
The separately attributed canonical lane R2-L16 adds four source scenarios and
18 inputs; its normal/compact Babel variants are formatting variations, not
optimization evidence. No scenario, metadata definition, assertion or input count
is a language-feature or branch-coverage count. The earlier published 83/86 was
the L01–L11 checkpoint, not a claim that the later runs had already happened.
R2-L17 is an explicitly separate regression and representation experiment; its
remaining generated failures are not included in that all-passing statement or
the 120-scenario/123-input count.

After the typed floating-negation correction, all 27 publications underlying
R2-L01–L15 were regenerated and admitted at the same frozen lowerer
SHA-256 `7b6a9e92bd7e8f642f8b44d7fa0433dea13f7d9934b6074959284bad89c60a48`.
Their unchanged 123 inputs per variant passed with zero remaining EH frames.
The runtime module remained
`aef92a34e17304c63cf0e6fb33ea83781ebb4f735e1b788a0d2259c452cf7e93`.
R2-L16 was separately reconstructed and reverified against the final amended
Contracts assembly, then passed the same 18 inputs, three scheduler snapshots per
variant and fifteen negative cases. Publication count is not scenario or feature count.

R2-L04 consumes actual BCL owner bindings for comparer/StringBuilder members; an
explicit helper binding is recorded independently from the generated source body.
The BCL owner's member/port ledger owns its wider collection/text evidence.
Full Stack and React results are recorded by their owners and are not added to
this language count merely because they use the same experimental compiler.

## 4. Reconstructible source and expected observations

The first increment includes these exact executable shapes:

```csharp
static int Arithmetic(int x, int y) => unchecked(x * y + 3);
static int Checked(int x, int y) => checked(x + y);
static void Add(ref int x) { x += 3; }
static int Ref() { int x = 2; Add(ref x); return x; }
struct S { public int X; }
static int Value() {
    S a = new() { X = 1 };
    S b = a;
    b.X = 5;
    return a.X * 10 + b.X;
}
```

Arithmetic(Int32.MaxValue,2) returns 1; Checked(Int32.MaxValue,1) throws the exact
OverflowException type; Ref returns 5; Value returns 15. The call/loop case sums
0 through 9 and passes the result to Arithmetic with multiplier 2, returning 93.
A constructor stores 3 and an init setter stores 5; a generated method reading
both returns 8. The generated code must perform the actual setter invocation.

The higher-risk observations are deliberately behavioral:

| Input/operation | Expected .NET and generated observation |
| --- | --- |
| Base and interface references to an overriding Derived instance | Virtual/interface result 5 and 6; hidden nonvirtual Base.G and Derived.G remain 1 and 2 |
| Counter<int>.N incremented once; Counter<string>.N incremented twice | Separate 1 and 2; generic identity returns 42 and Box<int>.Get returns 7 |
| Struct N=2 boxed; original changed to 5; unboxed copy changed to 8; boxed interface increment | Original 5, copy 8, box payload 3 |
| Captured x changes after lambda creation; local function invokes it again | Results 7, 18 and final captured value 9 |
| Three foreach capture cells containing 0,1,2 | Invoking the three generated closures returns 0,1,2 |
| Two equivalent delegate entries invoked, one removed, then invoked | Counter 3 and remaining delegate equals original handler |
| in parameter calls mutating struct member | Method sees incremented 3; original remains 2 |
| Callee throw with finally; caller filter accepts | Ordered digit trace 1234: body, caller filter, callee finally, catch |
| Filter calls a throwing helper with finally | Inner filter cleanup runs; filter becomes false; original exception reaches outer catch, trace 124 |
| Finally replaces an already selected exception | Original filter, finally, replacement filter, replacement catch: trace 1234 |
| Create iterator, then break when second item is yielded | Creation trace 0; sum 3; actual iterator finally produces trace 12 |
| Task awaits an already completed Task | Caller sees trace 1234, completed=true, result 7; no unconditional microtask |
| Pending Task.Yield then continuation | Caller-side effect occurs before resume: trace 123 and result 8 |
| Async body faults before first incomplete await | Before observation trace 12; awaiting invokes caller filter/catch and reaches 1234; IsFaulted=true |
| Await in finally with pending exception | Actual Roslyn transformation yields 12345; source-level lexical nesting alone is not the oracle |
| Custom completed awaiter | Actual GetAwaiter/IsCompleted/GetResult trace 123, result 5 |
| Record Point(2,3), with X=5, equal separate instance | Original X=2, copy X=5, value equality=true, reference equality=false, deconstruction 2/3 |
| Declined interpolation handler with ++counter expression | Counter stays zero |
| Five-kind UnsafeAccessor case | Init value 4, private field 5, static method result 12, static field 9 |

The recorder preserves value types, IEEE bit strings and exception type, rather
than flattening every result to an untyped output string. Identity observations
are performed inside the actual generated C# bodies. ValueTask oracle observation
calls its real AsTask/awaiter path; merely serializing a ValueTask's empty public
field projection would not test its result.

## 5. Failures found and repaired in this increment

- CLI Boolean/int32 comparison used JavaScript strict equality, causing a lifted
  Nullable result to be misclassified. The comparer now normalizes CLI Boolean
  operands while typed storage still retains Boolean semantics.
- Field-RVA data was JSON base64. Treating its characters as bytes initialized an
  array with zeros. The importer/runtime now decode actual binary initializer data.
- External mutable value copies lost their fields or retained the same object.
  Explicit per-type value policies now preserve enumerator and handler semantics.
- A constrained call to an external value override could fall through to Object.
  Exact type-policy slot mappings and retained constrained receiver information
  resolve the actual member.
- Recursive attribute arrays exposed reflection provider objects and failed
  metadata serialization. The attribute reader now recursively normalizes values.

These repairs are mechanisms, not test-name exceptions. The relevant generated
callers were rerun after each repair. Broader malformed-input verification, full
bit/conversion coverage and all remaining feature rows still require execution.

## 6. Memory, asynchronous and optimizer observations

| Source shape | Expected .NET and generated result |
| --- | --- |
| Span slice over `[1,2,3,4]`, writing slice index 0 | Length 4, shared array element 8, next slice element 3 |
| UTF-8 literal `"Aé"u8` | Length 3 and bytes 65, 195, 169 |
| Copy an InlineArray containing 2,3,4; change copied element 1 | Original element 3, copied element 9, original final element 4 |
| stackalloc three ints; increment each by ref | Sum 12, first element 3, last element 5 |
| CollectionBuilder receives `[4,5,6]` as actual ReadOnlySpan | Builder result 15; generated Roslyn helper bodies execute |
| `Unsafe.AreSame` for same/different locals, fields and array slots | true,false,true,false,true,false; equality uses storage identity |
| Default Span pinnable reference and `Unsafe.NullRef<int>()` | Both null, same null location; empty Slice succeeds |
| Reinterpret Int32 `0x3f800000` as ref Single, then write 2f | Initial float converts to 1; original integer becomes 1073741824 |
| Async iterator yields 2, awaits, then yields 4; async finally | Sum 6, trace 1356 |
| Break after first async iterator value | Disposal awaits its real finally; trace 1256 |
| Cancel iterator after first value | Catch OperationCanceledException, then finish async finally; result 1,156 |
| Register callbacks 1,2,9, dispose 9, cancel, register 3 | LIFO execution then immediate late registration: 213; canceled/cancelable both true |
| Await a canceled generated Task | Original token equality true, IsCanceled true, IsFaulted false |
| Async disposal and exception replacement | AwaitUsing trace 123; replacement ArgumentException reaches the intended catch after awaited finally |
| Rectangular `int[2,3]` initialized and mutated | Rank 2, length 6, dimensions 2/3; ref write reaches element; pre-ref sum 24 |
| Store Object into a covariantly viewed String array | ArrayTypeMismatchException; identity/type tests still report String[] |
| Obtain writable Object ref or Span from a String[] | ArrayTypeMismatchException in each case |
| Char RVA initializer containing A, é, lone high surrogate | Code units 65,233,55296 without replacement |

The first real async-iterator run failed because an await continuation retained a
reusable local reference to a class state machine. The repair is a stable state
machine storage cell: preserve a reference-type state machine instance, copy a
value-type state machine into its first suspension box, and retain that cell for
subsequent turns. Source class methods receive the referenced instance; struct
methods retain a managed location. This is independent of iterator type names.

A real BCL strict-UTF8 caller exposed replacement of lone surrogates in the
System.Text.Json decoder transport. `ldstr` now transports exact UInt16 code units,
and the JS literal builder reconstructs those units without scalar replacement.
The BCL owner's enlarged encoding corpus verified the repaired caller. The same
corpus exposed AST dump growth caused by embedding the full typed IR in runtime
output. Runtime manifests now retain required type/method/EH headers; full IR and
origins remain separate evidence artifacts. Provider AST dumps preserve semantic
syntax fields and tagged BigInt values, with position information in map artifacts.
These are transport and architecture repairs, not extra language-feature credits.

The optimized First assembly emits 12 acyclic structured methods and one
structured loop. Its eight inputs pass against .NET; ordinary output is 103,488
bytes and structured output 83,416 bytes at that checkpoint. An initial shared-tail
cloning strategy increased the linking fixture to 106,273 bytes. A cost gate now
rejects a structured expansion exceeding 105% of its dispatcher estimate. With
that gate and root closure, the linking fixture is 83,602 versus 68,584 bytes and
both inputs pass. These are emitted UTF-8 sizes, not gzip, startup or throughput
claims. They do not establish full DCE, interprocedural optimization or production
performance acceptance.

## 7. Upstream source tests

R2-L10 uses Roslyn source commit
`1324e1d34a0490454837a22370e75bbaeecffb87` and the repository's MIT license. The
executable strings are extracted without editing their C# bodies, compiled by the
same SDK 11/C# 15 research frontend, then invoked at their actual Main method.
Original test harness options and full xUnit execution are **not** claimed.

| Upstream file under `src/Compilers/CSharp/Test/Emit/CodeGen/` | Exact test methods | Observable scope |
| --- | --- | --- |
| [CodeGenRefReadonlyReturnTests.cs](https://github.com/dotnet/roslyn/blob/1324e1d34a0490454837a22370e75bbaeecffb87/src/Compilers/CSharp/Test/Emit/CodeGen/CodeGenRefReadonlyReturnTests.cs) | CallsOnRefReadonlyCopyReceiver; RefReadOnlyParamCopyReceiver | Both preserve readonly receiver values and print 0/0 |
| [CodeGenRefConditionalOperatorTests.cs](https://github.com/dotnet/roslyn/blob/1324e1d34a0490454837a22370e75bbaeecffb87/src/Compilers/CSharp/Test/Emit/CodeGen/CodeGenRefConditionalOperatorTests.cs) | TestRefConditionalOperatorInRefReturn; InRefArgument; AssignmentTargetUsed; IncrementUsed; InRefAssignment (each retains the full TestRefConditionalOperator prefix) | Selected ref target, assignment and increment results; byte-exact captured Console output |
| [CodeGenStructsAndEnum.cs](https://github.com/dotnet/roslyn/blob/1324e1d34a0490454837a22370e75bbaeecffb87/src/Compilers/CSharp/Test/Emit/CodeGen/CodeGenStructsAndEnum.cs) | ValInstanceField; ValStaticField; AddressUnbox; ValueTypeWithGeneric; InplaceCtor001; InplaceInit002 | First four have printed value observations; final two exercise initialization/constructor control flow and normal completion but no additional value assertion |

The generic test prints `Abc`, `255`, and `q`. It exposed an observer adapter
mistake that read a parameter's key instead of its nested TypeReference key,
printing the char code 113. The exact Console Char overload now converts a UTF-16
unit as a character. This correction is separate from generic dispatch correctness.

## 8. Compile-time positive and negative corpus

R2-CT01 contains **34 independent source snippets**: 16 accepted positive cases,
17 required errors and one required nullable warning. All matched the predeclared
diagnostic IDs. This is Roslyn compile-time evidence only; it does not count as
34 executed JavaScript features. Each snippet is a separate C# 15 library
compilation, nullable enabled and unsafe allowed, with the same .NET 11 references.
The complete snippets and expected diagnostics are below. Other warnings are
retained but are not silently promoted to errors.

| Case | Complete source | Required result |
| --- | --- | --- |
| required_positive | `public class C {public required int X {get;init;}} public class P {public static C M()=>new(){X=1};}` | No errors |
| required_missing | `public class C {public required int X {get;init;}} public class P {public static C M()=>new();}` | CS9035 |
| required_visibility | `public class C {private required int X {get;init;}}` | CS9032 |
| init_assignment | `public class C {public int X {get;init;}} public class P {public static void M(){var c=new C();c.X=2;}}` | CS8852 |
| readonly_field | `public class C {readonly int x;public void M(){x=1;}}` | CS0191 |
| readonly_struct | `public readonly struct S {public int X;}` | CS8340 |
| ref_escape | `public class C {public static ref int M(){int x=1;return ref x;}}` | CS8168 |
| out_assignment | `public class C {public static void M(out int x){}}` | CS0177 |
| readonly_ref_write | `public class C {public static void M(in int x){x=2;}}` | CS8331 |
| ref_capture | `using System;public class C {public static Action M(ref int x)=>()=>x++;}` | CS1628 |
| static_lambda_capture | `using System;public class C {public static Func<int> M(){int x=2;return static()=>x;}}` | CS8820 |
| generic_class | `public class G<T> where T:class{} public class C {G<int> value=new();}` | CS0452 |
| generic_struct | `public class G<T> where T:struct{} public class C {G<string> value=new();}` | CS0453 |
| generic_unmanaged | `public class G<T> where T:unmanaged{} public class C {G<string> value=new();}` | CS8377 |
| variance_invalid | `public interface I<out T>{void M(T value);}` | CS1961 |
| variance_positive | `public interface I<out T>{T M();} public class C {public static I<object> M(I<string> x)=>x;}` | No errors |
| static_abstract_missing | `public interface I<T> {static abstract int M();} public class C:I<C>{}` | CS0535 |
| target_new_ambiguous | `public class A{}public class B{} public class C {static void M(A a){}static void M(B b){}public static void Run()=>M(new());}` | CS0121 |
| nullable_flow | `public class C {public static int M(string? x)=>x.Length;}` | warning:CS8602 |
| nullable_guard | `public class C {public static int M(string? x)=>x is null?0:x.Length;}` | No errors |
| alias_tuple | `using Point=(int X,int Y);public class C {public static Point M()=>new(1,2);}` | No errors |
| file_local | `file class Hidden{}public class C {public static object M()=>new Hidden();}` | No errors |
| list_patterns | `public class C {public static int M(int[] a)=>a switch{[1,..,var last]=>last,_=>0};}` | No errors |
| collection_spread | `public class C {public static int[] M(int[] a)=>[0,..a,9];}` | No errors |
| primary_constructor | `public class C(int n){public int M()=>n;}` | No errors |
| raw_utf8 | `public class C {public static int M()=>"""abc"""u8.Length;}` | No errors |
| params_collection | `using System;public class C {static int F(params ReadOnlySpan<int> a)=>a.Length;public static int M()=>F(1,2,3);}` | No errors |
| ref_struct_interface | `public interface I {int M();}public ref struct S:I {public int M()=>1;}public class C {public static int F<T>(T x) where T:I,allows ref struct=>x.M();}` | No errors |
| extension_members | `public static class E {extension(int n){public int Twice=>n*2;}}public class C {public static int M()=>2.Twice;}` | No errors |
| field_property | `public class C {public int X {get=>field;set=>field=value<0?0:value;}}` | No errors |
| partial_property | `public partial class C {public partial int X {get;set;}}public partial class C {public partial int X {get=>1;set{}}}` | No errors |
| union_closed | `public union U(int,string);public closed record B;public record A(int N):B;public class C {public static int M(B b)=>b switch{A a=>a.N};}` | No errors |
| scoped_escape | `public class C {public static ref int M(scoped ref int x)=>ref x;}` | CS9075 |
| required_sets_constructor | `using System.Diagnostics.CodeAnalysis;public class C {public required int X {get;init;}[SetsRequiredMembers]public C(){X=1;}}public class P{public static C M()=>new();}` | No errors |

## 9. R2-L12: generic dispatch, delegates and identity

All ten actual source methods now match .NET in both compiler variants. The first
adversarial run failed nine of ten; the recorded repair changes general descriptor,
slot, delegate and value rules rather than recognizing test names.

| Source scenario | Exact observation |
| --- | --- |
| One class explicitly implements ISelect<int> and ISelect<string> | Results 11 and 22; the two closed slots remain distinct |
| GenericDerived<T> overrides GenericBase<T[]>.Tag<U> | Closed type T=String and method U=Int32/String produce 11/12 |
| Capture Base.Get and Derived.Get delegates from one derived instance | Both invoke override 2; delegates compare equal |
| Generic<int> versus Generic<string> method delegates | false/true for different/equal closed contexts; removing an absent entry retains the original delegate identity |
| Add same handler twice, invoke, remove once, invoke | Counter 3 through Roslyn's actual generated event accessors |
| Combine Action with a different nominal delegate type | Equals=false; Combine throws ArgumentException |
| IOut<string> viewed as IOut<object> | Type test and returned string both succeed |
| ArgumentOutOfRangeException caught as ArgumentException; IndexOutOfRangeException as SystemException | Counter 3 from actual base metadata |
| Nested lock on the same object | Counter 2; Monitor.IsEntered=false after exit; this is a single-agent test |
| Separately boxed equal/unequal structs | Equals results 1,1,0; ReferenceEquals=0 |

This does not accept worker synchronization, arbitrary interface ambiguity,
all variance conversions or type equivalence. JS-TYPE-DISPATCH and
JS-CLOSURES-DELEGATES own the additional algorithms and acceptance inputs.

## 10. R2-L13 and R2-L14: generated callers of managed dynamic libraries

These are ordinary generated C# callers invoking independently implemented,
source-guided JS library algorithms. Their reflection/expression/binder helpers
are not represented as generated CoreLib source ports. Reflection targets such as
constructors, accessors, private methods and generic methods are actual generated
C# bodies. Expression interpretation is restricted to the Expression library;
ordinary C# compilation does not depend on that interpreter.

| Evidence and case | .NET and generated observation |
| --- | --- |
| L13 exact Add(Int32) lookup/invoke | Result 5, target field remains 2, Name is Add |
| L13 reflection ref/out argument array | Copy-back becomes 5/10 |
| L13 field and property writes | Field 4, property 4, actual setter trace 1 |
| L13 private method / constructor / Echo<int> / new T | Results 6 / 8 / 9 / 7 |
| L13 ambiguous Add lookup | AmbiguousMatchException caught |
| L13 invoked method throws inside finally | Target trace 12 completes before reflection wrapper's caller filter 3; final 123 and inner InvalidOperationException |
| L13 typed lambda checked x*2+3 | Inputs 4/-2 produce 11/-1 |
| L13 Block/Variable/Assign, Conditional, exact MethodInfo call | 25; 0/5; 12 |
| L13 checked expression overflow | OverflowException caught |
| L14 dynamic Int32 arithmetic with input 5 | 7/15 |
| L14 dynamic managed string concatenation | abc |
| L14 property write and actual generated method call | 3/7/trace1 |
| L14 object-typed argument versus dynamic Int32 versus String | Selected overloads 1/2/3 |
| L14 Pair(second:Mark(2),first:Mark(1)) | Result 12 with source-side effect trace 21 |
| L14 checked overflow / missing member / invalid explicit conversion | Corresponding OverflowException / RuntimeBinderException / RuntimeBinderException caught |
| L14 same call site receives Int32, Int64, Int32 | Sum 12, using rules guarded by actual managed type |

The prototype does not yet implement all reflection constraints/attributes,
expression capture/loop/try families, dynamic generic inference/ref-out/custom
operators/indexers/events/Expando behavior or a bounded rule-cache eviction policy.
The current dynamic rule Map is unbounded. These remain explicit task obligations;
no missing operation is treated as raw JavaScript property access.

## 11. R2-L15: overload identity and managed string allocation

The unchanged actual C# expression `name + ":" + age.ToString() + ":" + count.ToString()`
compiled to String.Concat(String[]) and first exposed the wrong result
`Ada,:,42,:,1`. The repaired exact-overload dispatch returns `Ada:42:1`.
For a fresh single-character string s, the observed ReferenceEquals sequence is:
Concat(s,empty)=true; Concat(new[]{s})=true; Concat(new[]{s,empty})=false;
Concat(Array.Empty<string>()) equals canonical Empty. ReadOnlySpan containing
"a", null and "b" produces "ab"; a null array throws ArgumentNullException.
The source basis is Runtime String.Manipulation.Concat, DS-37. Object/IEnumerable
and other unimplemented overloads require their own exact binding; they do not
inherit these results.

## 12. R2-L16: executable canonical region boundary

The same real C# assembly supplies nine methods and 247 imported executable nodes.
An independent adapter builds the actual public C03 records: **337 expressions,
40 RegionBody records, five TryStatement records, one recovered LoopStatement,
one FilterPlan and two calls with Suspend effects**. Separate .NET producer and
verifier projects reference the real Contracts assembly, with no copied model
classes; each builds with zero warnings/errors. The verifier materializes
BoundModule, verifies its typed records, and emits a content-bound proof. The
independent JS consumer reads only the verified canonical records plus their
verified exact-member catalog. It does not execute or recover original IL bodies.

The catalog supplies declaration/signature facts for source and referenced members,
including their full ModuleIdentity and closed type/method arguments. Actual PE
metadata and the referenced runtime types determine module ownership. The proof
binds **both** canonical bytes and catalog bytes, together with Contracts.dll.
This is a verified module-plus-resolver closure, not a claim that one BoundModule
file contains every external definition. The current research runtime's flat key
ABI rejects colliding consumed identities instead of silently conflating modules.

The reconstructible source shapes are:

```csharp
static int trace;
static int LoopFinally(int n) {
    int sum = 0;
    try { for (int i = 0; i < n; i++) sum += i; }
    finally { sum += 10; }
    return sum;
}
static void Bump(ref int n) { n = checked(n + 3); }
static int RefValue(int n) { Bump(ref n); return n; }
static void Throw() {
    try { trace = trace * 10 + 1; throw new InvalidOperationException(); }
    finally { trace = trace * 10 + 3; }
}
static bool Filter() { trace = trace * 10 + 2; return true; }
static int FilterFinally() {
    trace = 0;
    try { Throw(); }
    catch (InvalidOperationException) when (Filter()) { trace = trace * 10 + 4; }
    return trace;
}
static async Task<int> AsyncFinally() {
    trace = 0;
    try { trace = 1; await Task.Yield(); trace = trace * 10 + 2; }
    finally { await Task.Yield(); trace = trace * 10 + 3; }
    return trace;
}
```

Loop inputs -1,0,1,2,3,4,10,100,1000 produce 10,10,10,11,13,16,55,4960,499510.
Ref inputs -10,-3,0,1,2147483644,2147483645,-2147483648 produce -7,0,3,4,
2147483647, OverflowException, -2147483645. FilterFinally produces 1234;
AsyncFinally produces 123. Both canonical Babel formatting variants match all
18 .NET observations, with no residual managed EH activations.

A queued .NET SynchronizationContext and a controlled JS microtask queue execute
the same synthesized await body one continuation at a time. Initial / first resume /
cleanup resume snapshots are trace 1/12/123, pending true/true/false and queued
1/1/0. JS has zero active synchronous frames at all three observation points.
This tests suspension detachment and resume execution under a declared scheduler;
it does not establish arbitrary ExecutionContext/SynchronizationContext support.

Fifteen negative inputs exercise actual consuming boundaries:

| Mutated input | Required observed refusal |
| --- | --- |
| Non-Boolean FilterPlan result; a method return inside filter | CANONV016; CANONV013 |
| Store to a value; unknown expression; source span outside file | CANONV021; CANONV015; CANONV007 |
| Lost leave exit chain; protected-body goto into its own catch | CANONV031; CANONV033 |
| Changed generic context or declaring module | CANONV023 for each |
| Missing Suspend or potentially throwing Load effect | CANONV017 for each |
| Raw transport property inserted into RegionBody | Actual System.Text.Json unmapped-member rejection |
| Catalog changed after verifier proof | CANONE011 before emission |
| Same canonical name in a different module/load scope | Canonical reference resolves separately; current flat runtime adapter rejects collision with CANONE010 |
| Unsigned branch without a normalized unsigned semantic operand | CANON0006, rather than silently emitting a signed comparison |

The latter collision is a descriptor-adversarial test, not execution of a second
.NET library. These refusals validate the stated boundary only. Full malformed PE,
prefix/signature/lifetime verification, all canonical node kinds, arbitrary
irreducible/exception combinations and general module loading remain explicit
implementation gates. The source plan/canonical algorithms are specified in
[language-implementation.md](language-implementation.md).

## 13. R2-L17: typed negation and raw floating-point storage

The real source-port mathematical corpus exposed a general lowering error:
floating IL `neg` had been emitted as `0 - value`. Positive zero consequently
remained positive, and NaN sign/quieting behavior differed from true unary negation.
The pinned x64 JIT source uses a sign-bit XOR for floating negation, DS-38.
The shared lowerer now selects unary minus for Double, `fround(-value)` for its
current Single Number representation, and retains the existing typed integer
checked/unchecked paths. This repair changes the general typed operation, not
the mathematical fixture or its oracle.

The six actual C# negation methods use BitConverter to expose exact words. Fourteen
patterns each for Single and Double cover both zeros, infinities, least subnormals,
largest finite values, ±1, two quiet payloads and two signaling payloads. Five values
each exercise checked and unchecked Int32/Int64 negation: minimum, maximum, -1, 0
and 1. Before repair, ten of the 48 inputs failed in each output variant. After
repair, 46 pass and the two Single signaling-NaN cases below still fail. All twenty
integer controls pass, including checked minimum overflow. No NaN normalization
is used in these bit observations.

| Actual generated operation | .NET expected bits | Current generated bits | Classification |
| --- | --- | --- | --- |
| `-Single` from `00000000` | `80000000` | `80000000` | Repaired |
| `-Double` from `0000000000000000` | `8000000000000000` | `8000000000000000` | Repaired |
| `-Single` from `7fc01234` | `ffc01234` | `ffc01234` | Tested quiet payload/sign preserved |
| `-Single` from `7f800001` | `ff800001` | `ffc00001` | Signaling state lost in current Number carrier |
| `-Single` from `ff800001` | `7f800001` | `7fc00001` | Same representation gap |
| Direct Single BitConverter roundtrip of `7f800001` / `ff800001`, with no negation | Original inputs unchanged | `7fc00001` / `ffc00001` | Independent control isolates prior representation loss |

The one-method direct-roundtrip control has eight inputs: both zeros, infinities,
quiet NaNs `7fc01234`/`ffc05678` and signaling NaNs `7f800001`/`ff800001`.
Six pass and two fail in both generated variants. This prevents attributing a
preexisting Number conversion loss to the repaired unary operation. The current
experimental Number implementation does not satisfy the target's complete raw-bit
obligation. The passing Double patterns also do not prove portable preservation
through every ECMAScript operation or host.

### Isolated RawSingle representation experiment

The selected C01/C05 design already requires raw-bit values where bit observations
are possible. A separate, explicitly manual model now exercises that choice
against an actual emitted .NET source oracle. It keeps an immutable UInt32 payload
for Single and never sends copy, field/array storage, boxing, unboxing or negation
through Number. Copy preserves the bits; negation XORs `80000000`; a box has distinct
managed identity and a typed payload; value-unbox copies it, while ref-unbox exposes
the box's payload location. Null and wrong-type unbox have distinct exceptions.

For the tested Linux/.NET 11 arithmetic profile, an input NaN is quieted by setting
`00400000` while retaining sign/payload. If both operands are NaN, the left operand
wins for each tested operator; otherwise the NaN operand wins. Non-NaN invalid
arithmetic returns the profile's `ffc00000`. Only the selected finite arithmetic
path converts to Number and rounds its result to binary32. This is a named-profile
algorithm, not a claim that NaN propagation is universally fixed across runtimes.

The complete 550-input construction is reproducible:

| Group | Inputs and expected observation |
| --- | --- |
| Eight storage/identity operations × 16 patterns = 128 | Roundtrip; Copy through local, field and array; GenericCopy; Box/value-unbox; BoxIdentity; Negate; BoxCopy mutation; UnboxRef mutation |
| Five binary operators × 84 operand pairs = 420 | `+`, `-`, `*`, `/`, `%`; 12 pairs place each of six NaNs beside +1 in either order, 36 pairs cross six finite zero/unit/subnormal values, and 36 pairs cross the six NaNs |
| Two invalid unbox operations | Double box to Single throws InvalidCastException; null to Single throws NullReferenceException |

The sixteen storage patterns are `00000000`, `80000000`, `7f800000`, `ff800000`,
`00000001`, `80000001`, `7f7fffff`, `ff7fffff`, `3f800000`, `bf800000`,
`7fc01234`, `ffc05678`, `7f800001`, `ff800001`, `7f812345`, `ff812345`.
The finite arithmetic set is ±0, ±1 and ±least-subnormal; the NaN set is the final
six patterns. Box identity observes separate boxes unequal by reference, an alias
equal, and the original managed Single type. Unboxed-copy mutation leaves the box
unchanged; ref-unbox mutation changes the box and leaves the original unboxed value
unchanged. All 550 actual .NET comparisons pass. The 180 both-NaN comparisons
establish the stated left-operand selection only for these five operations and
patterns on the named oracle.

This model proves a concrete representation mechanism, not a completed shared
compiler retrofit. Full Single/Double/Half transport, conversions, all arithmetic
special values and flow analysis still require the JS-NUMERICS/JS-LOCATIONS gates.
The generated failing cases remain permanent expected-to-pass product obligations;
they cannot be normalized away, replaced by this manual model, or declared unsupported.

## 14. Outstanding coverage and next gates

The historical matrix remains the source of individual feature obligations.
This ledger does not mark an entire family complete because one scenario passed.
The generated, compile-time, canonical and library increments close only their
named subsets. Additional stable rows, custom builders/context scheduling, full
dynamic/expression/reflection behavior, complete canonical/IL verification and
cross-module identity and the exact floating representation gap above remain
active work. Native presence has a bounded generated
marker experiment; source-level maps have a separate debugger experiment. Neither
claim extends automatically to untested source shapes or modules.

Future implementation tasks retain their existing authorization state. The local
experiment is evidence for detailed algorithms; it is not a committed product
compiler or permission to start production implementation.
