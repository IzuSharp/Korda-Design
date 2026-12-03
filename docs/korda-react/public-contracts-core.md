# Core semantic declarations

Direction: Korda-React-01. Declaration candidate 0.4.0. The readonly RVA amendment requires C03 wire 0.3 with an explicit non-evaluating FieldOperand. C07 and C10 retain wire 0.3; other protocols retain independent versions. Historical execution evidence keeps its actual declaration and wire revision.

Read [the compilation and ownership contract](public-contracts.md) first. The
following complete declaration units were compiled together on Linux with C# 15
and warnings as errors. They are normative proposed interface data, not uploaded
experimental algorithms or evidence of product implementation. The same assembly
contains the three declaration documents; no provider object crosses this boundary.

## `Profiles/TargetProfileContracts.cs`

Final proposed assembly: `Korda.JavaScript.Contracts`. Declaration owner: JS-LANGUAGE-COVERAGE.

```csharp
using System.Collections.Immutable;
using Korda.JavaScript.IR;
using Korda.JavaScript.Backend;
using Diagnostic = Korda.JavaScript.IR.Diagnostic;
namespace Korda.JavaScript.Profiles;

public readonly record struct ProfileVersion(uint Major, uint Minor, uint Patch);
public sealed record ReferencePackIdentity(string Name, string Version, ContentHash Content);
public sealed record CompilerPackageIdentity(string PackageId, string Version,
    ContentHash PackageContent, ContentHash CompilerAssembly);
public enum ToolHostOperatingSystem { Linux }
public enum ToolHostArchitecture { X64, Arm64 }
public sealed record ToolHostProfile(ToolHostOperatingSystem OperatingSystem,
    ToolHostArchitecture Architecture, string RuntimeVersion, ContentHash RuntimeBuild);
public readonly record struct HostCapabilityId(string Value);
public sealed record HostCapabilityRequirement(HostCapabilityId Capability,
    string ProviderId, string ProviderVersion, bool Required);
public enum NaNRepresentationPolicy { PreserveObservableBits }
public enum FloatToIntegerPolicy { PinnedRuntimeConversionTable }
public sealed record NumericSemanticsPolicy(int NativeIntegerWidth,
    NaNRepresentationPolicy NaN, FloatToIntegerPolicy FloatToInteger,
    ContentHash ConversionTable, int EnumerableInt32SumVectorLanes,
    int EnumerableInt32SumVectorThreshold, int EnumerableInt64SumVectorLanes,
    int EnumerableInt64SumVectorThreshold);
public enum GlobalizationMode { Invariant, PinnedData }
public sealed record GlobalizationProfile(GlobalizationMode Mode,
    string UnicodeVersion, ContentHash UnicodeData, string? CultureVersion,
    ContentHash? CultureData, string? TimeZoneVersion, ContentHash? TimeZoneData);
public enum ReflectionRetentionMode { DeclaredRoots, CompleteModuleMetadata }
public sealed record ReflectionProfile(ReflectionRetentionMode Retention,
    ImmutableArray<SymbolReference> PreservedSymbols,
    ImmutableArray<ModuleIdentity> PreservedModules, bool DiagnoseUnresolvedLookup);
public enum PortableDependencyLoading { PreparedSynchronousRegistry, ExplicitAsyncPreparation }
public sealed record DynamicLoadScopePolicy(LoadScopeId Scope,
    ImmutableArray<ModuleIdentity> AdmittedModules,
    ImmutableArray<SymbolReference> ExtensibleDispatchRoots,
    PortableDependencyLoading DependencyLoading, ContentHash DependencyManifest);
public sealed record DynamicCodeProfile(bool PortableIlLoading,
    bool ReflectionEmit, ImmutableArray<DynamicLoadScopePolicy> LoadScopes,
    bool RequireVerifiedCode, bool RequireRetainedDependencyClosure);
public sealed record OptimizationProfile(bool PreserveCheckedOperations,
    bool PreserveObservableIdentity, bool PreserveObservableCopies,
    bool PreserveSourceOrigins, bool EnableStructuredRegions,
    int MaximumStructuredSizePercent, int MaximumBlockClones,
    bool EnableBodyReachability, bool EnableGenericSpecialization);
public enum PrimitiveByteOrder { LittleEndian, BigEndian }
public sealed record MemoryProfile(bool ArenaPointers, bool SharedMemoryAtomics,
    PrimitiveByteOrder PrimitiveByteOrder, ulong? MaximumArenaBytes,
    bool EnforceManagedReferenceLifetimes, bool PreserveReadonlyLocations);
public sealed record TargetProfileDefinition(TargetProfileId Id, ProfileVersion Version,
    string LanguageVersion, ReferencePackIdentity ReferencePack,
    CompilerPackageIdentity FrontendPackage, ToolHostProfile ToolHost,
    int EcmaVersion, ModuleFormat DefaultModuleFormat,
    NumericSemanticsPolicy Numerics, MemoryProfile Memory,
    ImmutableArray<HostCapabilityRequirement> HostCapabilities,
    ContentHash LibraryManifest, RuntimeAbiVersion RuntimeAbi,
    string InteropAbiVersion, ContentHash InteropAbi,
    GlobalizationProfile Globalization, ReflectionProfile Reflection,
    DynamicCodeProfile DynamicCode, OptimizationProfile Optimization,
    ContentHash SemanticContent);
public sealed record TargetProfileResolution(TargetProfileDefinition? Profile,
    ImmutableArray<Diagnostic> Diagnostics);
public interface ITargetProfileResolver {
    TargetProfileResolution Resolve(TargetProfileId id, ContentHash? expectedContent);
}
```

## `IR/Identity.cs`

Final proposed assembly: `Korda.JavaScript.Contracts`. Declaration owner: JS-IR.

```csharp
using System.Collections.Immutable;

namespace Korda.JavaScript.IR;

public readonly record struct TypeId(uint Value);
public readonly record struct MethodId(uint Value);
public readonly record struct FieldId(uint Value);
public readonly record struct NodeId(uint Value);
public readonly record struct OriginId(uint Value);
public readonly record struct LocalId(uint Value);
public readonly record struct RegionId(uint Value);
public readonly record struct BlockId(uint Value);
public readonly record struct HandlerId(uint Value);
public readonly record struct ExceptionRegionId(uint Value);
public readonly record struct LifetimeScopeId(uint Value);
public readonly record struct SourceFileId(uint Value);
public readonly record struct LoadScopeId(string Value);
public readonly record struct TargetProfileId(string Value);
public readonly record struct IrSchemaVersion(uint Major, uint Minor);
public readonly record struct RuntimeAbiVersion(uint Major, uint Minor);
public readonly record struct ContentHash(string Sha256);
public readonly record struct PassId(string Value);
public readonly record struct IntrinsicId(string Authority, string Name, uint Version);

public sealed record AssemblyIdentity(
    string Name, string Version, string Culture, string PublicKeyToken);
public sealed record ModuleIdentity(
    LoadScopeId Scope, AssemblyIdentity Assembly, string ModuleName);
public sealed record PlanOwner(ModuleIdentity Module, MethodId Method,
    ContentHash BodyHash, IrSchemaVersion Schema);
public sealed record SymbolKey(string Canonical, string Sha256);
public sealed record SymbolReference(ModuleIdentity Module, SymbolKey Key);
public enum DispatchKind { Static, DirectInstance, Virtual, Interface, Constrained, FunctionPointer }
public enum RefKind { None, Ref, Out, In, RefReadOnly }
public enum ValueCategory { Value, Location, ManagedRef }
public enum CheckedMode { Unchecked, Checked }
public enum NullabilityAnnotation { Oblivious, NotAnnotated, Annotated }
public enum VarianceKind { Invariant, Covariant, Contravariant }

public sealed record MethodReference(
    SymbolReference Definition,
    ImmutableArray<TypeId> TypeArguments,
    ImmutableArray<TypeId> MethodArguments,
    DispatchKind Dispatch,
    TypeId? ConstrainedReceiverType);
public sealed record FieldReference(
    SymbolReference Definition, ImmutableArray<TypeId> TypeArguments);
public sealed record ManagedTypeKey(
    SymbolReference Definition, ImmutableArray<ManagedTypeKey> Arguments);

public sealed record SourceFile(
    SourceFileId Id, string ProjectRelativePath, ContentHash Content,
    ImmutableArray<int> Utf16LineStarts, int Utf16Length);
public readonly record struct SourceSpan(SourceFileId File, int StartUtf16, int LengthUtf16);
public sealed record QualifiedOrigin(ModuleIdentity Module, OriginId Origin);
public sealed record QualifiedSourceSpan(ModuleIdentity Module, SourceSpan Span);
public enum OriginReason {
    Source, ArgumentTemporary, Copy, ClosureCell, PatternDecision, AwaitResume,
    IteratorResume, FilterDispatch, Cleanup, Inline, MetadataImport, StaticIlImport
}
public sealed record BinaryOrigin(ContentHash Assembly, int MethodToken, int IlOffset);
public sealed record SourceOrigin(
    OriginId Id, SourceSpan? Span, SymbolReference? Symbol,
    OriginReason Reason, ImmutableArray<OriginId> Parents, BinaryOrigin? Binary);
public sealed record OriginTable(ImmutableArray<SourceOrigin> Entries);

public enum DiagnosticSeverity { Info, Warning, Error }
public sealed record Diagnostic(
    string Code, DiagnosticSeverity Severity, string Message, QualifiedOrigin? Origin,
    ImmutableArray<QualifiedOrigin> RelatedOrigins, string Contract,
    ImmutableArray<SymbolReference> DependencyPath);

[Flags]
public enum EffectSet : uint {
    None=0, Read=1, Write=2, Allocate=4, Throw=8, Suspend=16,
    HostCall=32, TypeInitialization=64, Unknown=128
}
public sealed record ExpressionInfo(
    TypeId Type, ValueCategory Category, CheckedMode Checked,
    EffectSet Effects, OriginId Origin);
public sealed record ArgumentBinding(
    int ParameterOrdinal, int SourceOrder, RefKind RefKind,
    NodeId ValueOrLocation, bool IsDefaulted, bool IsExpandedParams);

public enum SignaturePathKind { ByRefElement, PointerElement, ArrayElement,
    GenericArgument, FunctionReturn, FunctionParameter }
public sealed record SignaturePathElement(SignaturePathKind Kind, int Ordinal);
public sealed record CustomModifierOccurrence(ImmutableArray<SignaturePathElement> Position,
    bool Required, TypeId ModifierType);
public sealed record ParameterDefinition(
    int Ordinal, string Name, TypeId Type, RefKind RefKind, bool Scoped,
    bool IsParams, bool IsOptional, ConstantValue? DefaultValue,
    ImmutableArray<CustomModifierOccurrence> CustomModifiers, OriginId Origin);
public sealed record MethodSignature(
    TypeId ReturnType, RefKind ReturnRefKind, bool IsStatic,
    ImmutableArray<ParameterDefinition> Parameters,
    ImmutableArray<GenericParameterDefinition> GenericParameters,
    ImmutableArray<string> CallingConventions,
    ImmutableArray<CustomModifierOccurrence> ReturnCustomModifiers,
    int? VarArgSentinelOrdinal);
public sealed record GenericParameterDefinition(
    SymbolReference Owner, int Ordinal, string Name, VarianceKind Variance,
    GenericConstraintFlags Flags, ImmutableArray<TypeId> TypeConstraints);
[Flags]
public enum GenericConstraintFlags : ushort {
    None=0, ReferenceType=1, ValueType=2, Unmanaged=4, NotNull=8,
    DefaultConstructor=16, AllowsRefStruct=32, DefaultConstraint=64
}
public enum GenericContextSlotKind {
    TypeDescriptor, Copy, Equality, Hash, DefaultValue, Constructor,
    StaticStorage, InterfaceSlot, VirtualSlot
}
public sealed record GenericContextSlot(
    int Ordinal, GenericContextSlotKind Kind, TypeId Type, SymbolReference? Member);
public sealed record GenericContextShape(ImmutableArray<GenericContextSlot> Slots);
public sealed record DispatchSlot(
    SymbolReference Declaration, SymbolReference? Interface,
    ImmutableArray<TypeId> InterfaceArguments, int Arity);

public abstract record ConstantValue;
public sealed record IntegerConstant(int Width, bool Signed, string HexBits) : ConstantValue;
public sealed record FloatingConstant(int Width, string HexBits) : ConstantValue;
public sealed record DecimalConstant(uint Low, uint Middle, uint High, uint Flags) : ConstantValue;
public sealed record BooleanConstant(bool Value) : ConstantValue;
public sealed record CharacterConstant(ushort Utf16Unit) : ConstantValue;
public enum StringCreationKind { LiteralInterned, Fresh, EmptyCanonical }
public sealed record StringConstant(ImmutableArray<ushort> Utf16, StringCreationKind Creation) : ConstantValue;
public sealed record EnumConstant(TypeId EnumType, IntegerConstant Underlying) : ConstantValue;
public sealed record NullConstant : ConstantValue;
public sealed record TypeConstant(TypeId Type) : ConstantValue;
public sealed record ArrayConstant(TypeId ElementType,
    ImmutableArray<ConstantValue> Values) : ConstantValue;
```

## `IR/IrModel.cs`

Final proposed assembly: `Korda.JavaScript.Contracts`. Declaration owner: JS-IR. JS-LOWERING consumes and reviews this declaration.

```csharp
using System.Collections.Immutable;
using Korda.JavaScript.Interop;

namespace Korda.JavaScript.IR;

public enum PrimitiveKind {
    Void, Boolean, Char, SByte, Byte, Int16, UInt16, Int32, UInt32, Int64, UInt64,
    Int128, UInt128, NativeInt, NativeUInt, Half, Single, Double, Decimal, String,
    Object, TypedReference, ManagedVarArgPack
}
public enum DefinedTypeKind { Class, Interface, Struct, Enum, Delegate }
public abstract record TypeShape;
public sealed record PrimitiveShape(PrimitiveKind Kind) : TypeShape;
public sealed record DefinedShape(SymbolReference Definition, DefinedTypeKind Kind,
    ImmutableArray<TypeId> Arguments) : TypeShape;
public sealed record ParameterShape(GenericParameterDefinition Parameter) : TypeShape;
public sealed record ArrayShape(TypeId Element, int Rank, bool IsVector) : TypeShape;
public sealed record NullableShape(TypeId Underlying) : TypeShape;
public sealed record TupleShape(TypeId Underlying, ImmutableArray<string?> Names) : TypeShape;
public sealed record ReferenceShape(TypeId Referent, RefKind Kind,
    LifetimeScopeId Lifetime) : TypeShape;
public sealed record PointerShape(TypeId Element, bool IsFunctionPointer,
    MethodSignature? Signature) : TypeShape;
public sealed record DelegateShape(MethodSignature Signature, GenericContextShape Context) : TypeShape;
public sealed record ExternalShape(NativeBindingId Binding,
    Korda.JavaScript.BindingModel.BindingTypeId NativeType,
    bool AllowsNull, bool AllowsUndefined) : TypeShape;
public enum LayoutKind { Auto, Sequential, Explicit }
public sealed record TypeLayout(LayoutKind Kind, int Packing, int? DeclaredSize,
    ImmutableArray<FieldLayout> Fields, int? InlineArrayLength);
public sealed record FieldLayout(FieldId Field, int? ByteOffset);
public enum ManagedAccessibility { NotApplicable, CompilerControlled, Private, FamilyAndAssembly, Assembly, Family, FamilyOrAssembly, Public }
[Flags]
public enum ManagedTypeAttributes : uint {
    None=0, Abstract=2, Sealed=4, Readonly=8, ByRefLike=16,
    BeforeFieldInit=32, InlineArray=64, TypeEquivalent=128, FileLocal=256
}
public sealed record TypeDefinition(TypeId Id, TypeShape Shape,
    NullabilityAnnotation Nullability, TypeId? BaseType,
    ImmutableArray<TypeId> Interfaces, ImmutableArray<FieldId> Fields,
    ImmutableArray<MethodId> Methods, ImmutableArray<GenericParameterDefinition> Parameters,
    ImmutableArray<MethodImplementation> MethodImplementations,
    ManagedTypeAttributes Attributes, ManagedAccessibility Accessibility, TypeLayout? Layout, MethodId? StaticInitializer,
    OriginId Origin);
public sealed record MethodImplementation(MethodReference Declaration, MethodReference Body);
[Flags]
public enum MethodAttributes : uint {
    None=0, Abstract=2, Virtual=4, Final=8, NewSlot=16,
    Constructor=32, StaticConstructor=64, Async=128, Iterator=256,
    Extern=512, Readonly=1024, CompilerGenerated=2048, PlatformInvoke=4096, HideBySignature=8192, SpecialName=16384
}
public enum MethodCodeKind { ManagedIl, Native, Runtime, OptimizedIl }
[Flags]
public enum MethodImplementationFlags : uint {
    None=0, NoInlining=1, NoOptimization=2, AggressiveInlining=4,
    AggressiveOptimization=8, InternalCall=16, Synchronized=32,
    PreserveSignature=64, ForwardReference=128
}
public sealed record MethodExecutionInfo(MethodCodeKind CodeKind, bool IsUnmanaged,
    MethodImplementationFlags Flags, uint UnrecognizedMetadataBits);
public sealed record MethodDefinition(MethodId Id, SymbolKey Key,
    MethodSignature Signature, GenericContextShape GenericContext,
    DispatchSlot? Slot, RegionBody? Body, OriginId Origin, MethodAttributes Attributes,
    ManagedAccessibility Accessibility, MethodExecutionInfo Execution);
[Flags]
public enum FieldAttributes : uint {
    None=0, Static=1, Readonly=2, Volatile=4, ThreadStatic=8,
    Literal=16, FixedBuffer=32, CompilerGenerated=64, SpecialName=128
}
public sealed record FieldRvaData(ImmutableArray<byte> Bytes, ContentHash Content);
public sealed record FieldDefinition(FieldId Id, SymbolKey Key, TypeId DeclaringType,
    TypeId Type, FieldAttributes Attributes, ManagedAccessibility Accessibility, ConstantValue? Constant,
    int? FixedBufferLength, ImmutableArray<CustomModifierOccurrence> CustomModifiers,
    FieldRvaData? InitialData, OriginId Origin);
public sealed record LocalDefinition(LocalId Id, TypeId Type, string? Name,
    RefKind RefKind, bool IsPinned, LifetimeScopeId Lifetime, OriginId Origin);

public abstract record IrExpression(NodeId Id, ExpressionInfo Info);
public sealed record ConstantExpression(NodeId Id, ExpressionInfo Info, ConstantValue Value)
    : IrExpression(Id, Info);
public sealed record LocalExpression(NodeId Id, ExpressionInfo Info, LocalId Local)
    : IrExpression(Id, Info);
public sealed record ParameterExpression(NodeId Id, ExpressionInfo Info, int Ordinal)
    : IrExpression(Id, Info);
public sealed record ThisExpression(NodeId Id, ExpressionInfo Info) : IrExpression(Id, Info);
public enum UnaryOperator { Identity, Negate, LogicalNot, BitwiseNot, Increment, Decrement }
public enum BinaryOperator {
    Add, Subtract, Multiply, Divide, Remainder, ShiftLeft, ShiftRight, UnsignedShiftRight,
    BitAnd, BitOr, ExclusiveOr, Equal, NotEqual, Less, LessOrEqual, Greater, GreaterOrEqual,
    ConditionalAnd, ConditionalOr, Coalesce
}
public sealed record UnaryExpression(NodeId Id, ExpressionInfo Info, UnaryOperator Operator,
    NodeId Operand, MethodReference? UserOperator, bool Lifted) : IrExpression(Id, Info);
public sealed record BinaryExpression(NodeId Id, ExpressionInfo Info, BinaryOperator Operator,
    NodeId Left, NodeId Right, MethodReference? UserOperator, bool Lifted,
    bool LiftedToNull) : IrExpression(Id, Info);
public enum ConversionKind {
    Identity, Numeric, Reference, Nullable, Boxing, Unboxing, UserDefined,
    Pointer, Tuple, Delegate, NativeBoundary
}
public sealed record ConvertExpression(NodeId Id, ExpressionInfo Info, NodeId Operand,
    ConversionKind Conversion, MethodReference? UserConversion, NativeConversionId? Boundary)
    : IrExpression(Id, Info);
public sealed record FieldExpression(NodeId Id, ExpressionInfo Info, NodeId? Receiver,
    FieldReference Field) : IrExpression(Id, Info);
public sealed record ArrayElementExpression(NodeId Id, ExpressionInfo Info, NodeId Array,
    ImmutableArray<NodeId> Indices) : IrExpression(Id, Info);
public sealed record LoadExpression(NodeId Id, ExpressionInfo Info, NodeId Location,
    bool Volatile, bool CopyRequired) : IrExpression(Id, Info);
public sealed record StoreExpression(NodeId Id, ExpressionInfo Info, NodeId Location,
    NodeId Value, bool Volatile, bool CopyRequired) : IrExpression(Id, Info);
public sealed record CopyExpression(NodeId Id, ExpressionInfo Info, NodeId Value,
    TypeId CopyType) : IrExpression(Id, Info);
public sealed record CallExpression(NodeId Id, ExpressionInfo Info, NodeId? Receiver,
    MethodReference Method, ImmutableArray<ArgumentBinding> Arguments,
    ImmutableArray<NodeId> EvaluationOrder, bool IsTailCandidate) : IrExpression(Id, Info);
public sealed record NewObjectExpression(NodeId Id, ExpressionInfo Info,
    MethodReference Constructor, ImmutableArray<ArgumentBinding> Arguments,
    ImmutableArray<NodeId> EvaluationOrder, ImmutableArray<InitializerOperation> Initializers)
    : IrExpression(Id, Info);
public sealed record NewArrayExpression(NodeId Id, ExpressionInfo Info, TypeId ElementType,
    ImmutableArray<NodeId> Lengths, ImmutableArray<NodeId> Initializers) : IrExpression(Id, Info);
public sealed record ConditionalExpression(NodeId Id, ExpressionInfo Info, NodeId Condition,
    RegionBody WhenTrue, NodeId TrueValue, RegionBody WhenFalse, NodeId FalseValue)
    : IrExpression(Id, Info);
public sealed record TypeOperationExpression(NodeId Id, ExpressionInfo Info,
    TypeOperationKind Operation, TypeId OperandType, NodeId? Value) : IrExpression(Id, Info);
public enum TypeOperationKind { TypeOf, SizeOf, Default, IsInstance, AsInstance, EnsureInitialized }
public sealed record DelegateExpression(NodeId Id, ExpressionInfo Info, NodeId? Receiver,
    MethodReference Target, ImmutableArray<CaptureBinding> Captures) : IrExpression(Id, Info);
public enum CaptureKind { ValueCopy, SharedLocation, ThisReference }
public sealed record CaptureBinding(LocalId Local, CaptureKind Kind, NodeId Value,
    FieldReference Storage);
public enum InitializerOperationKind { Field, Property, CollectionAdd, Spread }
public sealed record InitializerOperation(InitializerOperationKind Kind, int SourceOrdinal,
    FieldReference? Field, MethodReference? Method, ImmutableArray<NodeId> Arguments,
    OriginId Origin);
public sealed record IntrinsicExpression(NodeId Id, ExpressionInfo Info, IntrinsicCall Call)
    : IrExpression(Id, Info);
public sealed record IntrinsicCall(IntrinsicId Kind, ImmutableArray<IntrinsicOperand> Operands,
    IntrinsicMetadata Metadata, ExpressionInfo Info);
public abstract record IntrinsicOperand;
public sealed record ValueOperand(NodeId Value) : IntrinsicOperand;
public sealed record TypeOperand(TypeId Type) : IntrinsicOperand;
public sealed record MethodOperand(MethodReference Method) : IntrinsicOperand;
public sealed record FieldOperand(FieldReference Field) : IntrinsicOperand;
public sealed record ConstantOperand(ConstantValue Value) : IntrinsicOperand;
public abstract record IntrinsicMetadata;
public sealed record EmptyIntrinsicMetadata : IntrinsicMetadata;
public sealed record NativeCallMetadata(NativeCallPlan Plan) : IntrinsicMetadata;
public sealed record RuntimeIntrinsicMetadata(SymbolReference Helper,
    RuntimeAbiVersion Abi, ImmutableArray<TypeId> TypeArguments) : IntrinsicMetadata;

public abstract record IrStatement(NodeId Id, OriginId Origin);
public sealed record EvaluateStatement(NodeId Id, OriginId Origin, NodeId Expression)
    : IrStatement(Id, Origin);
public sealed record DeclareStatement(NodeId Id, OriginId Origin, LocalId Local,
    NodeId? Initializer) : IrStatement(Id, Origin);
public sealed record BlockStatement(NodeId Id, OriginId Origin, RegionBody Body)
    : IrStatement(Id, Origin);
public sealed record IfStatement(NodeId Id, OriginId Origin, NodeId Condition,
    RegionBody Then, RegionBody? Else) : IrStatement(Id, Origin);
public enum LoopKind { While, DoWhile, For }
public sealed record LoopStatement(NodeId Id, OriginId Origin, LoopKind Kind,
    RegionBody Initializer, RegionBody ConditionBody, NodeId? Condition,
    RegionBody Body, RegionBody Increment, BlockId BreakTarget, BlockId ContinueTarget)
    : IrStatement(Id, Origin);
public sealed record SwitchArm(ImmutableArray<ConstantValue> Labels,
    bool IsDefault, RegionBody Body);
public sealed record SwitchStatement(NodeId Id, OriginId Origin, NodeId Value,
    ImmutableArray<SwitchArm> Arms, BlockId BreakTarget) : IrStatement(Id, Origin);
public readonly record struct DecisionId(uint Value);
public abstract record PatternTest;
public sealed record PatternNullTest(NodeId Value, bool IsNull) : PatternTest;
public sealed record PatternTypeTest(NodeId Value, TypeId Type) : PatternTest;
public sealed record PatternValueTest(NodeId Value, ConstantValue Constant,
    MethodReference? Equality) : PatternTest;
public sealed record PatternRelationalTest(NodeId Value, BinaryOperator Relation,
    ConstantValue Constant, MethodReference? Operator) : PatternTest;
public sealed record PatternLengthTest(NodeId Value, int Length, bool AtLeast,
    MethodReference LengthGetter) : PatternTest;
public abstract record DecisionNode(DecisionId Id, OriginId Origin);
public sealed record DecisionTest(DecisionId Id, OriginId Origin, PatternTest Test,
    DecisionId WhenTrue, DecisionId WhenFalse) : DecisionNode(Id, Origin);
public sealed record DecisionEvaluate(DecisionId Id, OriginId Origin, NodeId Expression,
    LocalId Destination, DecisionId Next) : DecisionNode(Id, Origin);
public sealed record DecisionGuard(DecisionId Id, OriginId Origin, RegionBody Evaluation,
    NodeId Condition, DecisionId WhenTrue, DecisionId WhenFalse) : DecisionNode(Id, Origin);
public sealed record DecisionLeaf(DecisionId Id, OriginId Origin, BlockId Target)
    : DecisionNode(Id, Origin);
public sealed record PatternDecisionDag(DecisionId Entry, ImmutableArray<DecisionNode> Nodes);
public sealed record PatternSwitchStatement(NodeId Id, OriginId Origin, NodeId Input,
    PatternDecisionDag Decision, ImmutableArray<RegionBody> Arms, BlockId BreakTarget)
    : IrStatement(Id, Origin);
public sealed record ReturnStatement(NodeId Id, OriginId Origin, NodeId? Value,
    RefKind RefKind) : IrStatement(Id, Origin);
public sealed record ThrowStatement(NodeId Id, OriginId Origin, NodeId? Exception,
    bool IsRethrow) : IrStatement(Id, Origin);
public sealed record LabelStatement(NodeId Id, OriginId Origin, BlockId Label) : IrStatement(Id, Origin);
public sealed record GotoStatement(NodeId Id, OriginId Origin, BlockId Target,
    ImmutableArray<ExceptionRegionId> ExitRegions) : IrStatement(Id, Origin);
public sealed record FilterPlan(RegionBody Body, NodeId BooleanResult);
public sealed record CatchClause(HandlerId Id, TypeId? ExceptionType,
    LocalId? ExceptionLocal, FilterPlan? Filter, RegionBody Body);
public sealed record ExceptionRegion(ExceptionRegionId Id, ExceptionRegionId? Parent,
    RegionBody ProtectedBody, ImmutableArray<CatchClause> Clauses,
    RegionBody? FinallyBody, RegionBody? FaultBody);
public sealed record TryStatement(NodeId Id, OriginId Origin, ExceptionRegion ExceptionRegion)
    : IrStatement(Id, Origin);
public sealed record UsingStatement(NodeId Id, OriginId Origin, LocalId Resource,
    NodeId Initializer, MethodReference Dispose, bool IsAsync, RegionBody Body)
    : IrStatement(Id, Origin);
public sealed record LockStatement(NodeId Id, OriginId Origin, NodeId Gate,
    MethodReference Enter, MethodReference Exit, RegionBody Body) : IrStatement(Id, Origin);
public sealed record ForeachStatement(NodeId Id, OriginId Origin, NodeId Collection,
    LocalId Enumerator, LocalId IterationVariable, MethodReference GetEnumerator,
    MethodReference MoveNext, MethodReference Current, MethodReference? Dispose,
    bool IsAsync, RefKind ElementRefKind, RegionBody Body) : IrStatement(Id, Origin);
public sealed record AwaitStatement(NodeId Id, OriginId Origin, NodeId Awaitable,
    LocalId Awaiter, LocalId? Result, MethodReference GetAwaiter,
    MethodReference IsCompleted, MethodReference GetResult, MethodReference Schedule,
    bool UsesUnsafeContinuation) : IrStatement(Id, Origin);
public sealed record YieldStatement(NodeId Id, OriginId Origin, NodeId? Value,
    bool IsBreak) : IrStatement(Id, Origin);
public sealed record RegionBody(RegionId Id, LifetimeScopeId Lifetime,
    ImmutableArray<LocalDefinition> Locals, ImmutableArray<IrExpression> Expressions,
    ImmutableArray<IrStatement> Statements);

public enum DependencyKind {
    Signature, TypeShape, MethodBody, InlineBody, Constant, GenericContext,
    DispatchSlot, StaticInitializer, RuntimeAbi, NativeBinding, PublicAbi,
    ReflectionRoot, Codec, SourceExposure, ToolProtocol
}
public sealed record SemanticDependency(SymbolReference Consumer, SymbolReference Provider,
    DependencyKind Kind, ContentHash RequiredContent, OriginId Origin);
public sealed record SemanticDependencyTable(ImmutableArray<SemanticDependency> Entries);
public sealed record BoundModule(ModuleIdentity Identity, TargetProfileId Profile,
    IrSchemaVersion Schema, ImmutableArray<TypeDefinition> Types,
    ImmutableArray<MethodDefinition> Methods, ImmutableArray<FieldDefinition> Fields,
    ImmutableArray<SourceFile> Sources, OriginTable Origins,
    SemanticDependencyTable Dependencies, MetadataModel Metadata, PublicAbiModel PublicAbi,
    ImmutableArray<ExternalBinding> ExternalBindings);

public enum AttributeNamedTarget { Field, Property }
public sealed record AttributeNamedArgument(AttributeNamedTarget Target,
    SymbolReference Member, ConstantValue Value);
public sealed record AttributeApplication(MethodReference Constructor,
    ImmutableArray<ConstantValue> Arguments,
    ImmutableArray<AttributeNamedArgument> NamedArguments, OriginId Origin);
public sealed record PropertyDefinition(SymbolReference Symbol, TypeId DeclaringType,
    TypeId PropertyType, ImmutableArray<ParameterDefinition> IndexParameters,
    MethodReference? Getter, MethodReference? Setter,
    ImmutableArray<CustomModifierOccurrence> CustomModifiers,
    ImmutableArray<AttributeApplication> Attributes, OriginId Origin);
public sealed record EventDefinition(SymbolReference Symbol, TypeId DeclaringType,
    TypeId HandlerType, MethodReference Add, MethodReference Remove,
    MethodReference? Raise, ImmutableArray<AttributeApplication> Attributes,
    OriginId Origin);
public sealed record MemberMetadata(SymbolReference Symbol, string DisplayName,
    ImmutableArray<AttributeApplication> Attributes,
    ImmutableArray<ParameterMetadata> Parameters, bool ReflectionRoot);
public sealed record ParameterMetadata(int Ordinal,
    ImmutableArray<AttributeApplication> Attributes);
public sealed record TypeMetadata(TypeId Type, string Namespace, string Name,
    TypeId? DeclaringType, ImmutableArray<AttributeApplication> Attributes,
    ImmutableArray<PropertyDefinition> Properties, ImmutableArray<EventDefinition> Events);
public sealed record MetadataModel(ImmutableArray<TypeMetadata> Types,
    ImmutableArray<MemberMetadata> Members, ImmutableArray<AttributeApplication> AssemblyAttributes,
    ImmutableArray<AttributeApplication> ModuleAttributes, ContentHash Content);

public readonly record struct Capability(string Value);
public sealed record CapabilitySet(ImmutableSortedSet<string> Values);
public enum AnalysisKind { ControlFlow, Dominance, Liveness, Escape, Effects, Reachability, GenericContext, SourceMap }
public sealed record AnalysisKindSet(ImmutableHashSet<AnalysisKind> Values);
public sealed record VerifiedModule(BoundModule Module, CapabilitySet Capabilities,
    ContentHash SemanticHash);
public enum RegionEmissionKind { Structured, LocalDispatcher }
public sealed record RegionControlPlan(RegionId Region, RegionEmissionKind Mode,
    ImmutableArray<BlockId> StateOrder);
public sealed record LeavePlan(NodeId Transfer, ImmutableArray<ExceptionRegionId> ExitPath,
    BlockId? Target, NodeId? SavedReturnValue);
public sealed record ControlFlowPlan(MethodId Method, ContentHash BodyHash,
    ImmutableArray<RegionControlPlan> Regions, ImmutableArray<LeavePlan> Leaves);
public sealed record PassDescriptor(PassId Id, string ImplementationVersion,
    CapabilitySet Requires, CapabilitySet Provides, CapabilitySet Removes,
    AnalysisKindSet Invalidates);
public interface ISymbolResolver {
    TypeDefinition ResolveType(TypeId type);
    MethodDefinition ResolveMethod(MethodReference method);
    FieldDefinition ResolveField(FieldReference field);
}
public interface IDiagnosticSink { void Report(Diagnostic diagnostic); }
public sealed record ControlFlowBlock(BlockId Id, RegionId Region,
    ImmutableArray<NodeId> Nodes, ImmutableArray<BlockId> Successors,
    ImmutableArray<BlockId> ExceptionalSuccessors);
public sealed record DominanceEntry(BlockId Block, BlockId? ImmediateDominator,
    ImmutableArray<BlockId> Frontier);
public sealed record BlockLiveness(BlockId Block, ImmutableArray<LocalId> LiveIn,
    ImmutableArray<LocalId> LiveOut);
public enum EscapeDisposition { Local, Returned, Stored, Captured, HostBoundary, Unknown }
public sealed record EscapeEntry(NodeId Node, EscapeDisposition Disposition,
    bool IdentityObserved, bool CopyObserved);
public sealed record NodeEffect(NodeId Node, EffectSet Effects);
public abstract record AnalysisEntry(MethodId Method, ContentHash BodyHash, AnalysisKind Kind);
public sealed record ControlFlowAnalysis(MethodId Method, ContentHash BodyHash,
    ImmutableArray<ControlFlowBlock> Blocks, ControlFlowPlan Plan)
    : AnalysisEntry(Method, BodyHash, AnalysisKind.ControlFlow);
public sealed record DominanceAnalysis(MethodId Method, ContentHash BodyHash,
    ImmutableArray<DominanceEntry> Entries) : AnalysisEntry(Method, BodyHash, AnalysisKind.Dominance);
public sealed record LivenessAnalysis(MethodId Method, ContentHash BodyHash,
    ImmutableArray<BlockLiveness> Entries) : AnalysisEntry(Method, BodyHash, AnalysisKind.Liveness);
public sealed record EscapeAnalysis(MethodId Method, ContentHash BodyHash,
    ImmutableArray<EscapeEntry> Entries) : AnalysisEntry(Method, BodyHash, AnalysisKind.Escape);
public sealed record EffectAnalysis(MethodId Method, ContentHash BodyHash,
    ImmutableArray<NodeEffect> Entries) : AnalysisEntry(Method, BodyHash, AnalysisKind.Effects);
public sealed record GenericContextAnalysis(MethodId Method, ContentHash BodyHash,
    GenericContextShape Context) : AnalysisEntry(Method, BodyHash, AnalysisKind.GenericContext);
public sealed record ReachabilityAnalysis(MethodId Method, ContentHash BodyHash,
    ImmutableArray<SymbolReference> Reached) : AnalysisEntry(Method, BodyHash, AnalysisKind.Reachability);
public sealed record SourceMapAnalysis(MethodId Method, ContentHash BodyHash,
    ImmutableArray<OriginId> Origins) : AnalysisEntry(Method, BodyHash, AnalysisKind.SourceMap);
public interface IAnalysisCache {
    AnalysisEntry? Find(MethodId method, ContentHash bodyHash, AnalysisKind kind);
    void Store(AnalysisEntry entry);
    void Invalidate(MethodId method, AnalysisKindSet kinds);
}
public sealed record PassContext(TargetProfileId Profile, RuntimeAbiVersion RuntimeAbi,
    ISymbolResolver Symbols, IDiagnosticSink Diagnostics, IAnalysisCache Analyses);
public sealed record ProofRecord(string Rule, ContentHash Before, ContentHash After,
    ImmutableArray<NodeId> Nodes, ImmutableArray<OriginId> Origins);
public sealed record PassMetric(string Name, long Count);
public sealed record PassResult(BoundModule Module, ImmutableArray<Diagnostic> Diagnostics,
    SemanticDependencyTable Dependencies, ImmutableArray<ProofRecord> Proofs,
    ImmutableArray<PassMetric> Metrics);
public interface IIrPass {
    PassDescriptor Descriptor { get; }
    PassResult Run(BoundModule module, PassContext context, CancellationToken token);
}
```

## `Frontend/FrontendContracts.cs`

Final proposed assembly: `Korda.JavaScript.Contracts`. Declaration owner: JS-FRONTEND. JS-STATIC-IL-IMPORT and JS-PORTABLE-IL consume and review this declaration.

```csharp
using System.Collections.Immutable;
using Korda.JavaScript.IR;
using Korda.JavaScript.Interop;
using Diagnostic = Korda.JavaScript.IR.Diagnostic;
namespace Korda.JavaScript.Frontend;

public enum FrontendRoute { HybridEmitStaticIl, SourceOperations, StaticPortableIl }
public enum SourceEncoding { Utf8, Utf16LittleEndian, Utf16BigEndian }
public sealed record SourceInput(SourceFileId Id, string ProjectRelativePath,
    ContentHash Content, SourceEncoding Encoding, ReadOnlyMemory<byte> Bytes);
public sealed record ReferenceInput(ModuleIdentity Identity, ContentHash Content,
    ReadOnlyMemory<byte> PortableExecutable, bool IsReferenceOnly);
public sealed record GeneratorInput(SymbolReference GeneratorType, ContentHash Assembly,
    ImmutableArray<SourceInput> AdditionalFiles,
    ImmutableSortedDictionary<string,string> Options);
public sealed record CompilationSettings(string LanguageVersion, bool AllowUnsafe,
    bool CheckOverflow, bool NullableEnabled, bool Optimize,
    ImmutableArray<string> Defines, ImmutableSortedDictionary<string,string> DiagnosticOptions);
public sealed record FrontendRequest(ModuleIdentity Identity, TargetProfileId Profile,
    IrSchemaVersion Schema, RuntimeAbiVersion RuntimeAbi,
    CompilationSettings Settings, ImmutableArray<SourceInput> Sources,
    ImmutableArray<ReferenceInput> References, ImmutableArray<GeneratorInput> Generators,
    FrontendRoute Route);

// Pre-Emit signatures use stable symbolic shapes; they never borrow importer-local IDs.
public abstract record SourceTypeReference;
public sealed record SourceDefinedType(SymbolReference Definition,
    ImmutableArray<SourceTypeReference> Arguments) : SourceTypeReference;
public sealed record SourceParameterType(SymbolReference Owner, int Ordinal,
    bool MethodParameter) : SourceTypeReference;
public sealed record SourceArrayType(SourceTypeReference Element, int Rank,
    bool IsVector) : SourceTypeReference;
public sealed record SourceReferenceType(SourceTypeReference Referent,
    RefKind RefKind) : SourceTypeReference;
public sealed record SourcePointerType(SourceTypeReference Element) : SourceTypeReference;
public sealed record SourceCustomModifier(bool Required, SourceTypeReference Modifier);
public sealed record SourceModifiedType(SourceTypeReference Type,
    ImmutableArray<SourceCustomModifier> Modifiers) : SourceTypeReference;
public sealed record SourceFunctionParameter(SourceTypeReference Type, RefKind RefKind);
public sealed record SourceFunctionPointerType(SourceTypeReference ReturnType,
    RefKind ReturnRefKind, ImmutableArray<SourceFunctionParameter> Parameters,
    ImmutableArray<string> CallingConventions) : SourceTypeReference;
public sealed record SourceMethodReference(SymbolReference Definition,
    ImmutableArray<SourceTypeReference> TypeArguments,
    ImmutableArray<SourceTypeReference> MethodArguments, DispatchKind Dispatch,
    SourceTypeReference? ConstrainedReceiverType);
// A source call occurrence identity is not a managed type/member identity.
public readonly record struct SourceCallSiteId(ContentHash Value);
public enum SourceArgumentPresence { Explicit, DefaultValue, ExpandedParams }
public abstract record SourceConstantValue;
public sealed record SourceIntegerConstant(IntegerConstant Value) : SourceConstantValue;
public sealed record SourceFloatingConstant(FloatingConstant Value) : SourceConstantValue;
public sealed record SourceDecimalConstant(DecimalConstant Value) : SourceConstantValue;
public sealed record SourceBooleanConstant(bool Value) : SourceConstantValue;
public sealed record SourceCharacterConstant(ushort Utf16Unit) : SourceConstantValue;
public sealed record SourceStringConstant(ImmutableArray<ushort> Utf16,
    StringCreationKind Creation) : SourceConstantValue;
public sealed record SourceNullConstant : SourceConstantValue;
public sealed record SourceEnumConstant(SourceTypeReference Type,
    IntegerConstant Underlying) : SourceConstantValue;
public sealed record SourceTypeConstant(SourceTypeReference Type) : SourceConstantValue;
public sealed record SourceArrayConstant(SourceTypeReference ElementType,
    ImmutableArray<SourceConstantValue> Values) : SourceConstantValue;
public sealed record NativeSourceArgument(int ParameterOrdinal, int? SourceOrdinal,
    SourceArgumentPresence Presence, SourceTypeReference BoundType, RefKind RefKind,
    SourceConstantValue? BoundDefault, OriginId Origin);
public sealed record NativeSourceCallSite(SourceCallSiteId Id,
    SymbolReference EnclosingSourceMethod, SourceMethodReference SelectedTarget,
    NativeBindingId Binding, ImmutableArray<NativeSourceArgument> Arguments,
    OriginId Origin, ContentHash SourceSnapshot, ContentHash SemanticContent);
public sealed record EmittedSourceCarrier(SourceCallSiteId Site,
    SymbolReference MarkerMethod, ContentHash MarkerMetadata,
    ImmutableArray<BinaryOrigin> ActualUses);
public sealed record SourceSemanticPlans(ModuleIdentity Module,
    ImmutableArray<SourceFile> Sources, OriginTable Origins,
    ImmutableArray<NativeSourceCallSite> NativeCalls,
    ImmutableArray<EmittedSourceCarrier> Carriers, ContentHash Content);
public sealed record SourceTypeImport(SourceTypeReference Source, TypeId Imported);
// Owner/anchor/imported origin are created only after entering the real canonical module.
public sealed record SourcePlanConsumption(SourceCallSiteId Site, PlanOwner Owner,
    NodeId Anchor, OriginId SourceOrigin, OriginId ImportedOrigin,
    ImmutableArray<SourceTypeImport> TypeImports, ContentHash SourcePlan,
    ContentHash VerifiedCarrier);

public enum SemanticFactKind { BoundSymbol, SelectedOverload, Constant, Conversion,
    TypeInference, DefiniteAssignment, NullableFlow, RefEscape, GeneratorOutput }
public sealed record SemanticFact(SemanticFactKind Kind, OriginId Origin,
    SymbolReference? Symbol, TypeId? Type, ConstantValue? Constant,
    ImmutableArray<SymbolReference> CandidateSymbols, string Rule);
public sealed record FrontendEvidence(FrontendRoute Route, string RoslynVersion,
    ContentHash RoslynAssembly, ImmutableArray<ContentHash> SourceHashes,
    ContentHash? EmittedAssembly, ContentHash? PortablePdb,
    ImmutableArray<SemanticFact> Facts, ImmutableArray<SourcePlanConsumption> ConsumedSourcePlans);
public sealed record MemberRequirement(SymbolReference Member, OriginId Origin,
    MethodSignature? Signature, EffectSet Effects, string Reason);
public sealed record FrontendResult(BoundModule? Module,
    ImmutableArray<Diagnostic> Diagnostics, ImmutableArray<MemberRequirement> Requirements,
    FrontendEvidence Evidence);
public interface ICSharpFrontend {
    ValueTask<FrontendResult> CompileAsync(FrontendRequest request, CancellationToken cancellation);
}
public sealed record StaticIlRequest(ModuleIdentity Identity, TargetProfileId Profile,
    IrSchemaVersion Schema, RuntimeAbiVersion RuntimeAbi, ContentHash PeHash,
    ReadOnlyMemory<byte> PortableExecutable, ContentHash? PdbHash,
    ReadOnlyMemory<byte> PortablePdb, ImmutableArray<ReferenceInput> References,
    ImmutableArray<SymbolReference> Roots, SourceSemanticPlans? SourcePlans);
public interface IStaticIlFrontend {
    ValueTask<FrontendResult> ImportAsync(StaticIlRequest request, CancellationToken cancellation);
}
public enum IlVerificationCategory { Value, ManagedReference, NativePointer, FunctionPointer, Null }
public sealed record IlStackSlot(TypeId Type, IlVerificationCategory Category,
    RefKind RefKind, LifetimeScopeId Lifetime);
public sealed record IlBlockInput(BlockId Block, int IlOffset,
    ImmutableArray<IlStackSlot> Stack);
public sealed record IlVerificationResult(bool Valid,
    ImmutableArray<IlBlockInput> Inputs, ImmutableArray<Diagnostic> Diagnostics,
    ImmutableArray<ProofRecord> Proofs);
public abstract record DecodedIlOperand;
public sealed record IlNoOperand : DecodedIlOperand;
public sealed record IlConstantOperand(ConstantValue Value) : DecodedIlOperand;
public sealed record IlIndexOperand(int Index) : DecodedIlOperand;
public sealed record IlBranchOperand(int TargetOffset) : DecodedIlOperand;
public sealed record IlSwitchOperand(ImmutableArray<int> TargetOffsets) : DecodedIlOperand;
public sealed record IlTypeOperand(int MetadataToken, TypeId Type) : DecodedIlOperand;
public sealed record IlMethodOperand(int MetadataToken, MethodReference Method) : DecodedIlOperand;
public sealed record IlFieldOperand(int MetadataToken, FieldReference Field) : DecodedIlOperand;
public sealed record IlSignatureOperand(int MetadataToken, MethodSignature Signature) : DecodedIlOperand;
public sealed record DecodedIlInstruction(int Offset, int NextOffset, ushort Opcode,
    DecodedIlOperand Operand, OriginId Origin);
public enum IlExceptionClauseKind { Catch, Filter, Finally, Fault }
public sealed record DecodedIlExceptionClause(IlExceptionClauseKind Kind,
    int TryStart, int TryEnd, int HandlerStart, int HandlerEnd,
    int? FilterStart, TypeId? CatchType);
public sealed record DecodedIlMethod(MethodReference Method, MethodSignature Signature,
    TypeId DeclaringType, ImmutableArray<LocalDefinition> Locals,
    bool InitializeLocals, int DeclaredMaxStack, int CodeSize,
    ImmutableArray<DecodedIlInstruction> Instructions,
    ImmutableArray<DecodedIlExceptionClause> ExceptionClauses,
    BinaryOrigin Binary, ContentHash BodyContent);
public interface IStaticIlVerifier {
    IlVerificationResult Verify(DecodedIlMethod method, ISymbolResolver symbols,
        CancellationToken cancellation);
}
```

## `Runtime/RuntimeContracts.cs`

Final proposed assembly: `Korda.JavaScript.Contracts`. Declaration owner: JS-BCL. Semantic runtime tasks consume and review this declaration.

```csharp
using System.Collections.Immutable;
using Korda.JavaScript.IR;
namespace Korda.JavaScript.Runtime.Contracts;

public readonly record struct RuntimeHelperId(string Authority,string Name,uint Version);
public enum RuntimeTypeRepresentation { NativePrimitive, ManagedString, ManagedObject,
    CopiedStruct, TypedBox, ManagedReference, NativeBoundaryValue, ArenaPointer,
    Delegate, Task, Enumerator }
public enum HelperCallBoundary { Managed, ForeignCall, ForeignEntry }
public enum CopyPolicy { Identity, FieldwiseValueCopy, GenericDictionary, RegisteredValuePolicy }
public sealed record RuntimeTypePolicy(TypeId Type, RuntimeTypeRepresentation Representation,
    CopyPolicy Copy, RuntimeHelperId? DefaultValue, RuntimeHelperId? Copier,
    RuntimeHelperId? Equality, RuntimeHelperId? Hash, RuntimeHelperId? Constructor,
    ImmutableArray<RuntimeHelperId> Dependencies,
    ImmutableArray<MethodImplementation> DispatchImplementations, bool IdentityObservable);
public sealed record RuntimeHelperSignature(RuntimeHelperId Id, MethodSignature Signature,
    HelperCallBoundary Boundary, EffectSet Effects, RuntimeAbiVersion Abi,
    ImmutableArray<RuntimeHelperId> Dependencies);
public sealed record RuntimeMemberImplementation(SymbolReference ManagedMember,
    RuntimeHelperSignature Helper, ImmutableArray<TypeId> TypeArguments,
    ImmutableArray<TypeId> MethodArguments, ContentHash Implementation,
    string SourceAuthority, string SourcePath, string SourceSymbol);
public interface IRuntimeHelperCatalog {
    RuntimeHelperSignature Resolve(RuntimeHelperId id);
    RuntimeMemberImplementation? Find(SymbolReference member,
        ImmutableArray<TypeId> typeArguments, ImmutableArray<TypeId> methodArguments);
    RuntimeTypePolicy ResolveTypePolicy(TypeId type);
}
public readonly record struct ExceptionActivationId(ulong Value);
public readonly record struct RuntimeObjectHandle(ulong Value);
public readonly record struct DispatchTokenId(ulong Value);
public enum ExceptionActivationPhase { ProtectedBody, Filter, Catch, Finally, Fault, Inactive }
public enum ExceptionActivationAttachment { Attached, Detached }
public enum HandlerKind { TypedCatch, Filter, AsyncCompletion }
public enum SearchBarrierKind { Filter, ForeignCall, ForeignEntry }
public sealed record RuntimeHandler(HandlerId Id, HandlerKind Kind, TypeId? ExceptionType,
    MethodReference? Filter, MethodReference Body);
// Owner scopes local region/handler/type IDs and closed MethodReference arguments.
// Origin is diagnostic provenance and may belong to a different module after inlining.
public sealed record ExceptionActivationDefinition(PlanOwner Owner, ExceptionRegionId Region,
    ImmutableArray<RuntimeHandler> Handlers, MethodReference? Finally,
    MethodReference? Fault, QualifiedOrigin Origin);
public sealed record ExceptionActivationState(ExceptionActivationId Id,
    ExceptionActivationId? Parent, ExceptionActivationDefinition Definition,
    ExceptionActivationPhase Phase, ExceptionActivationAttachment Attachment, RuntimeObjectHandle? Frame,
    DispatchTokenId? SelectedTransfer);
public sealed record ExceptionDispatchState(DispatchTokenId Id,
    RuntimeObjectHandle Exception, ExceptionActivationId? SelectedActivation,
    HandlerId? SelectedHandler, QualifiedOrigin ThrowOrigin,
    ImmutableArray<QualifiedOrigin> RethrowHistory);
// Target is local to Owner's exact method/body/schema, independently of cleanup frames.
// Each Cleanup activation resolves its own definition owner. Resumption rejects stale owners.
public sealed record PendingTransfer(PlanOwner Owner, BlockId? Target, RuntimeObjectHandle? ReturnValue,
    ExceptionDispatchState? Exception, ImmutableArray<ExceptionActivationId> Cleanup);
// Suspension detaches only the current MoveNext segment. It preserves logical IDs,
// Phase, SelectedTransfer, and cleanup state. Resume reconnects Parent to the
// current managed caller chain; it never revives a previous caller activation.
public sealed record SuspendedActivationSegment(ImmutableArray<ExceptionActivationState> Activations,
    PendingTransfer? Transfer, ExceptionActivationId? AsyncCompletion);
public enum ManagedTaskStatus { Pending, Succeeded, Faulted, Canceled }
public sealed record AwaitProtocol(MethodReference GetAwaiter, MethodReference IsCompleted,
    MethodReference Schedule, MethodReference GetResult, bool UnsafeContinuation);
public sealed record AsyncBuilderProtocol(MethodReference Create, MethodReference Start,
    MethodReference AwaitOnCompleted, MethodReference AwaitUnsafeOnCompleted,
    MethodReference SetResult, MethodReference SetException,
    MethodReference SetStateMachine, MethodReference? GetTask);
public sealed record StateMachineLayout(TypeId StateMachineType, FieldId State,
    ImmutableArray<FieldId> Spills, ImmutableArray<FieldId> Awaiters,
    FieldId? Builder, FieldId? Current, FieldId? PendingTransfer);
public sealed record RuntimeHelperRequirement(RuntimeHelperId Helper,
    OriginId Origin, SymbolReference Consumer, string Reason);
```
