# Closed generic lifetime: physical inputs and import boundaries

Status: actual same-PE CLR and Producer evidence; independent admission and
generated execution remain incomplete. This article adds no accepted generated
record or BCL member. Linux x64 is the scope. Public C03 and the existing
Contracts assembly remain unchanged.

## 1. Connected question and retained evidence

The previous [object runtime](runtime-managed-objects-round4.md) and
[generic constraint research](language-validation-round3.md#19-owned-generic-identities-and-exact-constraint-admission-through-c03)
already establish bounded algorithms on their named historical cores. Their
179 object records, generic results and independent controls remain valid there.
They do not establish this combination on the rebuilt managed/native core:
method-generic factories, original Tuple bodies, two closed generic static owners,
and an instance constructor that publishes its partially initialized receiver
before an arithmetic failure and executes a finally during unwind.

Five new ordered inputs use a single pure-managed fixture. They run in one fresh
CLR process so same-owner history and other-owner preservation are observable.
The same unchanged PE is subsequently submitted to the frozen Producer, then
to one material successor Producer. The first actual refusal is the predecessor's
interface profile. The first new Producer reaches a second, genuine reference
equality limitation. Its general repair produces complete public C03 on the
second new import. No fixture source, CLR expectation or fixed PE is rebuilt
or changed to avoid either boundary.

| Stage | Actual result | Meaning |
| --- | --- | --- |
| New fixture and reference/metadata tool | One compilation each, both successful. | New physical PE and a separate reference reader; no product build. |
| Same fixed PE on CLR | One process, five ordered root calls, 179 checks and 145 typed field reads pass. | Full pure-managed semantic reference for these five roots. Internal method-body counters are not instrumented. |
| Frozen managed/native Producer | One import exits 2 at ``PROFILE: implemented interfaces System.Tuple`2[T,System.Int32]``. | Actual finite-profile refusal; no canonical, proof or target. |
| Successor Producer | Two successful builds, two imports. First refuses `ceq operand types`; second produces two modules, nineteen bodies and 1,801 expressions. | Actual Producer result and public metadata, not independent acceptance. |
| Successor Verifier | A copied-old Protocol 5 baseline compiles; the new metadata-checking draft does not compile. No admission runs. | No valid new proof. The old-semantics baseline cannot substitute for one. |
| Successor backend | Two syntax checks pass. | Source preparation only; no physical-plan execution, consumer or generated target. |

The 122 proposed managed entries and forty original-provider entries per format
remain expectations. No new JavaScript result is claimed for this input. The
previous frozen core, native cases and associated-error results are unchanged
and are not replayed to manufacture current-core acceptance.

## 2. Complete fixed fixture and ordered definitions

This is the exact source sealed before its first compilation. Its leading
preparation comments retain their original temporal meaning. Nullable annotation
context is supplied by the explicit compiler response file. The fixture uses
normal Roslyn C# 15 Emit with the retained .NET 11 reference assemblies.

```csharp
// Source-level proposal only. This file has not been compiled or executed.
// Actual PE, metadata, opcode, token and body identities are later gates.
using System;
using System.Runtime.CompilerServices;

namespace GenericLifetimeNext01;

public sealed class Alpha
{
    public int Value;
    [MethodImpl(MethodImplOptions.NoInlining)] public Alpha() { }
}

public sealed class Beta
{
    public int Value;
    [MethodImpl(MethodImplOptions.NoInlining)] public Beta() { }
}

public static class Factory
{
    // Its unused T prevents parameter/result checks from substituting for
    // explicit constraint satisfaction at the MethodSpec boundary.
    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int ConstraintOnly<T>() where T : class, new() => 31;

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static Tuple<T, int> Wrap<T>(T value, int tag) where T : class, new()
        => Tuple.Create<T, int>(value, tag);

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static Box<T> Build<T>(T value, int numerator, int denominator)
        where T : class, new()
    {
        Entry.Mark(2);
        return new Box<T>(value, numerator, denominator);
    }
}

public sealed class Box<T> where T : class, new()
{
    public static Box<T>? Published;
    public readonly Box<T>? Previous;
    public readonly Tuple<T, int> Pair;
    public int After;
    public int FinallyCount;

    [MethodImpl(MethodImplOptions.NoInlining)]
    public Box(T value, int numerator, int denominator)
    {
        Entry.Mark(3);
        Previous = Published;
        Published = this;
        try
        {
            Pair = Factory.Wrap<T>(value, numerator);
            Entry.Mark(4);
            After = numerator / denominator;
            Entry.Mark(5);
        }
        finally
        {
            FinallyCount++;
            Entry.Mark(6);
        }
    }
}

public static class Entry
{
    public static int Trace, Result, ConstraintWitness, FilterCalls;
    public static int FinallyAtFilter, PairAtFilter, AfterAtFilter;
    public static int CtorFinallyAfter, OuterFinally, After, Tag;
    public static int Alias, AfterMutation, OtherPresentBefore;
    public static int OtherPreserved, OwnReplaced, OwnersDistinct, PreviousLink;
    public static object? Input, PublishedBox, ReturnedBox, PairObject, PairFirst;
    public static object? PreviousOwn, OtherBefore, OtherAfter, PreviousThroughObject;
    public static Exception? FilterError, CaughtError;

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static void Mark(int digit) => Trace = unchecked(Trace * 10 + digit);

    [MethodImpl(MethodImplOptions.NoInlining)]
    private static void Reset(object? previousOwn, object? other)
    {
        Trace = 0;
        Result = 777;
        ConstraintWitness = 0;
        FilterCalls = 0;
        FinallyAtFilter = -1;
        PairAtFilter = -1;
        AfterAtFilter = -1;
        CtorFinallyAfter = 0;
        OuterFinally = 0;
        After = 777;
        Tag = 777;
        Alias = 0;
        AfterMutation = 777;
        OtherPresentBefore = other == null ? 0 : 1;
        OtherPreserved = 0;
        OwnReplaced = 0;
        OwnersDistinct = 0;
        PreviousLink = 0;
        Input = null;
        PublishedBox = null;
        ReturnedBox = null;
        PairObject = null;
        PairFirst = null;
        PreviousOwn = previousOwn;
        OtherBefore = other;
        OtherAfter = null;
        PreviousThroughObject = null;
        FilterError = null;
        CaughtError = null;
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    private static bool SelectAlpha(ArithmeticException error)
    {
        FilterError = error;
        FilterCalls++;
        FinallyAtFilter = Box<Alpha>.Published!.FinallyCount;
        PairAtFilter = Box<Alpha>.Published!.Pair == null ? 0 : 1;
        AfterAtFilter = Box<Alpha>.Published!.After;
        Mark(8);
        return true;
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    private static bool SelectBeta(ArithmeticException error)
    {
        FilterError = error;
        FilterCalls++;
        FinallyAtFilter = Box<Beta>.Published!.FinallyCount;
        PairAtFilter = Box<Beta>.Published!.Pair == null ? 0 : 1;
        AfterAtFilter = Box<Beta>.Published!.After;
        Mark(8);
        return true;
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    private static void ObserveAlpha(Alpha input)
    {
        var box = Box<Alpha>.Published!;
        var pair = box.Pair;
        var first = pair.Item1;
        PublishedBox = box;
        PairObject = pair;
        PairFirst = first;
        Alias = first == input ? 1 : 0;
        input.Value = unchecked(input.Value + 1);
        AfterMutation = pair.Item1.Value;
        Tag = pair.Item2;
        After = box.After;
        CtorFinallyAfter = box.FinallyCount;
        PreviousThroughObject = box.Previous;
        PreviousLink = PreviousOwn == PreviousThroughObject ? 1 : 0;
        OtherAfter = Box<Beta>.Published;
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    private static void ObserveBeta(Beta input)
    {
        var box = Box<Beta>.Published!;
        var pair = box.Pair;
        var first = pair.Item1;
        PublishedBox = box;
        PairObject = pair;
        PairFirst = first;
        Alias = first == input ? 1 : 0;
        input.Value = unchecked(input.Value + 1);
        AfterMutation = pair.Item1.Value;
        Tag = pair.Item2;
        After = box.After;
        CtorFinallyAfter = box.FinallyCount;
        PreviousThroughObject = box.Previous;
        PreviousLink = PreviousOwn == PreviousThroughObject ? 1 : 0;
        OtherAfter = Box<Alpha>.Published;
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int RunAlpha(int numerator, int denominator)
    {
        Reset(Box<Alpha>.Published, Box<Beta>.Published);
        var input = new Alpha();
        input.Value = numerator;
        Input = input;
        ConstraintWitness = Factory.ConstraintOnly<Alpha>();
        try
        {
            Mark(1);
            ReturnedBox = Factory.Build<Alpha>(input, numerator, denominator);
            Mark(7);
            ObserveAlpha(input);
            Result = unchecked(After + Tag);
            return Result;
        }
        catch (ArithmeticException error) when (SelectAlpha(error))
        {
            CaughtError = error;
            Mark(9);
            ObserveAlpha(input);
            Result = -200;
            return Result;
        }
        finally
        {
            OuterFinally++;
            OtherPreserved = OtherBefore == OtherAfter ? 1 : 0;
            OwnReplaced = PreviousOwn == PublishedBox ? 0 : 1;
            OwnersDistinct = (object?)Box<Alpha>.Published == (object?)Box<Beta>.Published ? 0 : 1;
            Mark(0);
        }
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    public static int RunBeta(int numerator, int denominator)
    {
        Reset(Box<Beta>.Published, Box<Alpha>.Published);
        var input = new Beta();
        input.Value = numerator;
        Input = input;
        ConstraintWitness = Factory.ConstraintOnly<Beta>();
        try
        {
            Mark(1);
            ReturnedBox = Factory.Build<Beta>(input, numerator, denominator);
            Mark(7);
            ObserveBeta(input);
            Result = unchecked(After + Tag);
            return Result;
        }
        catch (ArithmeticException error) when (SelectBeta(error))
        {
            CaughtError = error;
            Mark(9);
            ObserveBeta(input);
            Result = -200;
            return Result;
        }
        finally
        {
            OuterFinally++;
            OtherPreserved = OtherBefore == OtherAfter ? 1 : 0;
            OwnReplaced = PreviousOwn == PublishedBox ? 0 : 1;
            OwnersDistinct = (object?)Box<Alpha>.Published == (object?)Box<Beta>.Published ? 0 : 1;
            Mark(0);
        }
    }
}
```

All rows run in the following order in the same fresh process. A new process
must not be created for each row: that would lose the intended static history.

| ID | Root and arguments | Return | Trace | After | Tag | Item1.Value after mutation | Error |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| G01 | RunAlpha(6, 2) | 9 | 12345670 | 3 | 6 | 7 | none |
| G02 | RunBeta(8, 2) | 12 | 12345670 | 4 | 8 | 9 | none |
| G03 | RunAlpha(7, 0) | -200 | 12348690 | 0 | 7 | 8 | DivideByZeroException |
| G04 | RunBeta(Int32.MinValue, -1) | -200 | 12348690 | 0 | Int32.MinValue | -2147483647 | OverflowException |
| G05 | RunAlpha(-6, 2) | -9 | 12345670 | -3 | -6 | -5 | none |

Each row reads eighteen integer and eleven reference fields after its root.
ConstraintWitness is 31. CtorFinallyAfter and OuterFinally are one. Alias,
OtherPreserved, OwnReplaced, OwnersDistinct and PreviousLink are one. G01 has
OtherPresentBefore zero; the other rows have one. On the three normal rows,
FilterCalls is zero and FinallyAtFilter, PairAtFilter and AfterAtFilter are -1.
On the two fault rows these values are respectively one, zero, one and zero.
Result equals the returned value.

Input and PairFirst are the same nonnull object; PairObject and PublishedBox
are nonnull, distinct allocations. On success ReturnedBox is PublishedBox. On
constructor failure ReturnedBox stays null although PublishedBox is observable.
PreviousOwn and PreviousThroughObject are the identical prior same-owner Box,
including the failed Alpha allocation retained by G05. Both are null on that
owner's first row. OtherBefore and OtherAfter are the identical last Box of the
other closed owner, initially null only for G01. Each new PublishedBox differs
from both prior owners. FilterError and CaughtError are the same nonnull error
on G03/G04 and both null otherwise.

The exact closed Box descriptor includes fixture assembly identity, MVID,
TypeDef 02000005 and the corresponding Alpha/Beta argument. Alpha and Beta have
TypeDefs 02000002 and 02000003. Reference IDs in the passive reader confirm the
cross-row relationships directly; no hash-code or collection-timing surrogate
is used. The actual DivideByZeroException has message `Attempted to divide by
zero.`, HResult -2147352558 and no inner exception. OverflowException has message
`Arithmetic operation resulted in an overflow.`, HResult -2146233066 and no
inner exception. These are actual CLR observations, not a new runtime message
implementation claim.

## 3. Actual physical closure

The fixture has SHA-256
`dac26ec35bfcd49b5f5e6dd0bbe8a958e6d8203348c669559f705ac02a470f31`
and MVID `e2fba111-1b22-455c-b2a9-3dc4cbf99558`. The original provider is the
installed .NET 11 System.Private.CoreLib, SHA-256
`44c059630500c14dff53fea4d8f9fa7b52bc4a2311787ec04d9ec631cfdf1974`,
MVID `c12b3b25-0721-492f-92ae-ae6f3dce20c4`. The provider's own compiled IL is
imported; no hand-written Tuple or Object body is substituted.

| Original provider body | MethodDef | Raw IL SHA-256 |
| --- | --- | --- |
| System.Object..ctor | 06000634 | 684888c0ebb17f374298b65ee2807526c066094c701bcc7ebbe1c1095f494fc1 |
| System.Tuple.Create<T1,T2> | 0600278b | 65d98cd42cf60391f5018579dc371beb390dc4e6cdf5ef78af3cda3d6e23a120 |
| System.Tuple<T1,T2>..ctor | 060027ac | 17642c6fdbddeee5e133269e6f4cc68b0d10299e1b84d1edd781b2937b9ec1f1 |
| System.Tuple<T1,T2>.get_Item1 | 060027aa | 0189bff1805761315c48ecae0860b5fa11a7875bfc08ac151389fd997b309feb |
| System.Tuple<T1,T2>.get_Item2 | 060027ab | 213f9ded3a63988ae43a58cc204efce28bcfb9118b23cab2f6ea299c4f45f53d |

Tuple.Create has eight IL bytes `020373e60a000a2a`; its newobj at offset two
uses MemberRef 0a000ae6 to the original generic Tuple constructor. The method's
two formal arguments become the constructor owner's two arguments. The other
four definitions retain their previously recorded body hashes. Tuple.Create
belongs to the nongeneric System.Tuple factory; its inclusion is not automatic
credit for a selected System.Tuple<T1,T2> member row.

The actual metadata reader finds fourteen fixture method definitions, five
provider definitions, 27 closed contexts and 54 resolved static call edges.
Contexts and call edges describe static reachability, not runtime invocation
counts. The planned eight original-provider calls per input are three Object
constructors, one Tuple factory, one Tuple constructor, two Item1 getters and
one Item2 getter. They remain unmeasured on generated output.

Tuple TypeDef 020001ca declares five InterfaceImpl rows 090002b9–090002bd in
this order: IStructuralEquatable, IStructuralComparable, IComparable,
ITupleInternal and ITuple. ITupleInternal separately declares ITuple through row
090002b3. The recursive metadata graph therefore has six nodes including Tuple,
and five interface definitions. It is not six interfaces or a transitive list
substituted for direct declarations. No interface dispatch body is demanded.

Box<T> and each of ConstraintOnly<T>, Wrap<T> and Build<T> own distinct ordinal
zero parameters. All four actual GenericParam rows have CLI flags 0x14,
ReferenceTypeConstraint plus DefaultConstructorConstraint, with no named type
constraints. The unchanged public enum maps those flags explicitly. The unused
T in ConstraintOnly is deliberate: value parameters and results cannot stand in
for checking its MethodSpec argument. Actual Alpha and Beta public instance
parameterless constructor declarations are present in the same fixed PE.

Box constructor MethodDef 06000006 has 87 IL bytes. Its Object base call is at
offset one, prior Published load at thirteen, readonly Previous store at eighteen,
and publication of this at twenty-four. The try begins at twenty-nine for 36
bytes; finally begins at sixty-five for 21 bytes. Pair is stored at thirty-seven.
Each Run root has 242 bytes: the inner filter protects offset 44 for 58 bytes,
filter starts at 102 and handler at 126 for 38 bytes; the outer finally protects
44 for 120 bytes and handles at 164 for 76 bytes. These are raw PE clauses.

## 4. Producer changes demonstrated on the same input

### Truthful metadata-only interfaces

The predecessor rejects Tuple during its first demanded field closure:
CheckType, AddField, DeclareType, RequireField and BodyBuilder.Infer. The new
MetadataFacts reader instead visits actual InterfaceImpl rows on each owned
TypeDef, resolves each operand with that module and its real formal context,
checks the physical MVID and preserves row order. The existing type worklist
drains inherited interface declarations. It never uses reflection's transitive
GetInterfaces result as the declared-edge list.

Existing DefinedShape Kind=Interface and TypeDefinition.Interfaces represent
the metadata. Owned declarations and Accessibility.NotApplicable references
retain their established distinction. The five interfaces have no demanded
methods, fields or MethodImplementations, and null BaseType/Layout. This does
not erase Tuple's real interface metadata or admit interface values. Executable
signatures, locals, fields, generic arguments, casts and calls still pass the
finite runtime-type gate. Interface dispatch and variance-based assignment
remain separate mechanisms.

### Exact finite generic requirements

GenericConstraints.Type and Method inspect every supplied argument before
normalizing to an open definition. The checks are independent of argument use
in a value signature. A forwarded formal must itself declare the required
reference/default-constructor flags. A concrete reference for new() must be
nonabstract, noninterface and have an actual public instance parameterless
constructor on that exact type. Admitted Int32/Boolean value arguments satisfy
the CLI default-construction requirement without inventing a constructor
MethodDef; the reference requirement remains separate.

The physical ledger records real TypeDef/GenericParam/constructor declarations
without demanding every constructor body. Absence from the demanded Methods
subset is not evidence that the PE lacks a public constructor. Independent
admission must reopen pinned Revisions PE files. The Producer's ledger cannot
serve as its own authority. Named constraints, other value types, unmanaged,
notnull, ref-like lifetime and general new T() execution remain outside this
finite successor profile. Mature rules and earlier independent counterexamples
are retained in the linked generic-constraint research, including its pinned
RuntimeType.cs and TypeVarTypeDesc source map.

### Reference equality after erased upcasts

The source compares Box<Alpha> and Box<Beta> after upcasting both to object.
Roslyn emits no operational upcast; the IL stack still carries the two distinct
closed reference types at ceq. The first new Producer consequently refuses
`PROFILE: ceq operand types`. This is a real import result, retained with its
binary and fixed input, not a target discrepancy.

The corrected EqualityType accepts two Int32 operands or two admitted
reference/null operands. Distinct nonnull references use Object as the common
public C03 operand projection through existing Reference ConvertExpression
nodes, preserving the original object identity and source/effect data.
BinaryExpression then performs reference identity comparison. Equality branches
use the same rule. Scalar/reference mixtures and other unsupported relations
remain outside the profile. No fixture, type name, expected value or Tuple
recognizer chooses this path.

The first new Producer binary is
`140e91980b8e15186a6efa2d232e704b4c26c878847a44e9805456059fa83f3d`.
The successful second binary is
`57f37e7e8dbba41f4dde75bc946cf8c775faad13e11fe0a9b68e6dd26e30efbe`.
Both are linked to the same successor Protocol binary
`fff90686c7f5a7a5c20df1354aaed4afebd1a597d82c45b4930318dc7ea18f47`.
The research envelope is `korda.research.c03-bundle/5-generic-lifetime`, proof
envelope `korda.research.c03-proof/5-generic-lifetime`, and profile
`generic-lifetime-01-sync-i32`. These identify the prospective successor, not a
change to public C03 or acceptance by an older Verifier.

## 5. Independent admission and execution remain open

An initial Verifier build preserves old semantic checks under Protocol 5. Its
SHA is `380e46ec7001c3ee1a671ec8bfd43d89152fe1d208651c35e2daae49ec3fd5a9`.
It is neither the frozen b08a Verifier nor a completed successor. The subsequent
PE/constraint-checking draft fails compilation with CS0119 because a local
Assembly method name collides with a type reference. No admission runs against
either build. Available execution-service screening also interrupts this work,
including a narrowed attempt limited to legitimate source implementation and
positive admission. The work is paused without moving that blocked operation
to another process or treating source preparation as a proof.

Constructor CFG initialization, ordered tracked-this and exact readonly receiver
dataflow are still unimplemented in this successor. Existing EH structure checks
and the runtime's self-receiver readonly guard cannot replace those static rules.
The required implementation composes the historical constructor algorithm with
actual control-flow and EH arms: track the same allocation through executed
aliases, accept exact base/delegating initialization only on its successful edge,
require initialization before each reachable normal return, preserve readonly
declaring-owner and receiver identity, and keep pre-unwind filter search distinct
from finally execution. A future definition must not retroactively justify an
earlier use. Arbitrary CLI patterns outside the proved profile require explicit
refusal or their own algorithm, not a fixture-specific exception.

Only one narrow auxiliary control PE was compiled; its separate metadata reader
did not compile because Entry was ambiguous between two namespaces. It was not
run. No C03 control was generated or admitted, no reflection constraint oracle
process ran, and no new negative coverage is claimed. These two draft compilation
failures are separate from the fixed fixture's successful compilation and CLR run.
The earlier twenty-one object controls whose raw inputs were removed with the
old environment remain prepared historical work, not newly recovered executions.

The successor consumer/runtime sources describe metadata-only interface
descriptors and a conservative additional runtime generic check. That runtime
check would accept new() only with a positive verified demanded public zero-arg
constructor witness; missing witness means unavailable metadata, not proof that
the real type has no constructor. Complete PE facts belong to independent
admission. Only the two Node syntax checks have actually passed. The intended
two target processes, each with five roots and persistent closed-owner state,
remain unexecuted because no valid independent proof exists. No copied-old
baseline is used to bypass that gate.

## 6. Independent passive evidence review

A separate Python reader reopens the actual PE bytes without loading or
executing the assemblies. It checks both raw MVIDs, the nineteen actual MethodDef
rows, signatures, attributes, method headers, IL hashes and EH clauses. It also
reads the relevant raw TypeDef, GenericParam and InterfaceImpl rows, checks actual
public zero-parameter constructor declarations, and compares all five CLR rows
and cross-row reference identities with the original sealed definitions. C03
module/revision/body counts and five metadata-only interfaces are joined to those
inputs. This review passes 1,499 assertions over 458 distinct assets.

The passive reader's first attempt incorrectly parsed the existing decimal F1
length fields in base 36 and failed before writing a result. Its source and
diagnostic are retained. Correcting that reader alone produces the successful
report; it changes no fixture, expected observation, PE, compiler or canonical
input, and starts no target. This is a review-tool failure, not a compiler repair.

### Reproduction identities

| Retained local artifact role | SHA-256 |
| --- | --- |
| Complete fixture source | 560a4618b3e379d03e1d9a601b6cec4f88ab65821ae994ad3e1ed28dc38c93fa |
| Five ordered source definitions | 2da04104ce65bb1740b5b40484e9e2f00f212c57723d409b579e16d25dc927fe |
| Original input seal | 081e1887372790c689b5b27d20bd8465895deeadbd969f3d2195786d7366acb0 |
| Original stage receipt | f44d2909f60753f19b24c09f7a1ba054e5a844517055558b11ae21acf99420cf |
| Same-PE CLR observations | bb96d82de6701f3b0cfdf66e41ee73f915c143602014869a8a7b37ea10743ee8 |
| Actual metadata and closed-call graph | 663989887fbdd5bb50184ac26eafe55dc661061b820938f218c65c13372ac4f2 |
| Frozen-core interface refusal | b1a1c79f65dc20da42dd403fb713be215598cce418ed1bf7d68d4c6fe2cb831f |
| First successor import receipt | 300b514c599c6aecf65e3dca21a8b1be740f66cc83c02a16cbe29fe7db29a35f |
| Second successor import receipt | 52908bbfc0ff391179e11930da05275cd101a794742b6d438aac89fd18a7977f |
| Produced public C03 | 82ee764b281c23e37187d4b1e773834f92a7fd50e72b85df5dd9331cd59aa821 |
| Producer physical ledger | 717327cd0418c6e40903baa99c0f47b998e307a1f97d51b321ef284b67038048 |
| Producer change/result inventory | 7bc9157d6e5f019ade2e1d815a7b200537f3b345e60cf11330cff36ccd0c9012 |
| Independent passive review | e3df59359888f7acbddf975767552abf02ff5886ff8482844a1579179275c21f |
| Passive reader first-attempt record | 37be3a535088b5873402896f2d41f90b3104b9447c746678f4be8edad81aaf8c |


Reproduce the source/expected schedule first, compile the fixture once, and use
that exact PE for both CLR and import. Keep the original installed CoreLib body
hashes and MVID. Record the frozen interface refusal and successor ceq refusal
before applying their general Producer changes. Rebuild the successor from its
explicit source/reference inventory and preserve the actual canonical identity.
Before any new generated execution, complete and independently review the
missing admission and constructor-flow rules, obtain a genuine new proof and
seal a physical call/EH plan. Ordinary and compact outputs must then each run
the five roots in order and compare all scalar, reference, error, owner and
cleanup observations. Review-only asset counts are not target test counts.

## 7. Implementation obligations and coverage boundary

JS-STATIC-IL-IMPORT and JS-IR own truthful declared metadata, generic formal
identity and the general reference-equality projection. JS-TYPE-DISPATCH and
JS-CLOSURES-DELEGATES own closed descriptor substitution and field/static owner
identity; this input adds no interface invocation. JS-EXCEPTIONS and
JS-VALIDATION own the unresolved constructor/EH admission composition and exact
positive/negative proof boundaries. JS-BCL and JS-INTEGRATION must preserve the
original provider-body identities and require actual generated connected
execution before extending current-core claims.

No new member is added to the historical 529-key/524-row BCL union. Object and
Tuple's previously validated definitions retain their historical credit;
Tuple.Create's newly decoded closure is not promoted to execution or selected
member acceptance. All 75 product tasks remain planned candidates with product
implementation unauthorized. This publication preserves concrete input and
Producer progress while keeping the incomplete independent admission, constructor
dataflow and generated behavior visible.
