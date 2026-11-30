# Interop, wire and evidence declarations

Direction: Korda-React-01. Declaration candidate 0.4.0. C07 and C10 wire schemas
are independently 0.3; C03 remains 0.2. Earlier declaration and wire evidence
retains its recorded version.

Read [the compilation and ownership contract](public-contracts.md) first. The
following complete declaration units were compiled together on Linux with C# 15
and warnings as errors. They are normative proposed interface data, not uploaded
experimental algorithms or evidence of product implementation. The same assembly
contains the three declaration documents; no provider object crosses this boundary.

## `Binding/BindingContracts.cs`

Final proposed assembly: `Korda.JavaScript.Contracts`. Declaration owner: JS-BINDING-IR.

```csharp
using System;
using System.Collections.Immutable;
using System.Threading;
using System.Threading.Tasks;

namespace Korda.JavaScript.BindingModel;

// C07 IDs are stable semantic identities, never C03 module-local IR indexes.
public readonly record struct BindingTypeId(string Value);
public readonly record struct BindingSymbolId(string Value);
public readonly record struct BindingModuleId(string Value);
public readonly record struct BindingScopeId(string Value);
public readonly record struct BindingSignatureId(string Value);
public readonly record struct BindingContentHash(string Sha256);
// Protocol text that is observable by JavaScript is a sequence of UTF-16 units.
// Do not serialize it through a JSON string decoder that rejects lone surrogates.
public sealed record NativeUtf16Text(ImmutableArray<ushort> CodeUnits);
public sealed record BindingOrigin(string InputKey, int Utf16Start, int Utf16Length);
public sealed record BindingInput(string Key, string PackageName, string PackageVersion,
    string Integrity, string RelativePath, BindingContentHash Content);
public sealed record BindingToolIdentity(string Package, string Version, string Integrity,
    string AdapterVersion, BindingContentHash AdapterHash);
public enum BindingModuleKind { None, CommonJs, Amd, Umd, System, Es2015, Es2020,
    Es2022, EsNext, Node16, Node18, Node20, NodeNext, Preserve }
public enum BindingModuleResolution { Classic, Node10, Node16, NodeNext, Bundler }
public enum BindingEcmaScriptTarget { Es3, Es5, Es2015, Es2016, Es2017, Es2018,
    Es2019, Es2020, Es2021, Es2022, Es2023, Es2024, Es2025, EsNext }
public enum BindingJsxMode { None, Preserve, React, ReactNative, ReactJsx, ReactJsxDev }
public sealed record BindingConfigInput(string InputKey, BindingContentHash Content);
public sealed record BindingPathMapping(string Pattern, ImmutableArray<string> Targets);
public abstract record BindingOptionValue;
public sealed record BooleanOption(bool Value) : BindingOptionValue;
public sealed record IntegerOption(int Value) : BindingOptionValue;
public sealed record StringOption(string Value) : BindingOptionValue;
public sealed record StringArrayOption(ImmutableArray<string> Values) : BindingOptionValue;
public sealed record BindingAdditionalOption(string Name, BindingOptionValue Value);
public sealed record BindingResolutionConfig(BindingModuleKind Module,
    BindingModuleResolution ModuleResolution, BindingEcmaScriptTarget Target,
    BindingJsxMode Jsx, string? JsxImportSource, string ProjectRootKey,
    ImmutableArray<BindingConfigInput> ConfigurationInputs,
    ImmutableArray<string> LibraryInputKeys, ImmutableArray<string> Types,
    ImmutableArray<string> TypeRoots, string? BaseUrl,
    ImmutableArray<BindingPathMapping> Paths, ImmutableArray<string> RootDirectories,
    ImmutableArray<string> CustomConditions, bool Strict, bool StrictNullChecks,
    bool StrictFunctionTypes, bool StrictBindCallApply, bool NoImplicitAny,
    bool ExactOptionalPropertyTypes, bool NoUncheckedIndexedAccess,
    bool ResolvePackageJsonExports, bool ResolvePackageJsonImports,
    bool PreserveSymlinks, bool EsModuleInterop, bool AllowSyntheticDefaultImports,
    bool ResolveJsonModule, bool VerbatimModuleSyntax,
    ImmutableArray<BindingAdditionalOption> AdditionalOptions,
    BindingContentHash CompleteOptionsHash);
public enum ResolutionMode { Import, Require, Global }
public sealed record BindingModule(BindingModuleId Id, NativeUtf16Text Specifier, string ResolvedInput,
    ResolutionMode Mode, ImmutableArray<string> Conditions, ImmutableArray<BindingExport> Exports,
    bool? HasSideEffects, BindingContentHash Content);
public sealed record BindingExport(NativeUtf16Text Name, BindingSymbolId Symbol, bool IsDefault, bool IsTypeOnly);
public enum BindingSymbolKind { Alias, Namespace, Interface, Class, Function, Variable, Enum, Property, Parameter }
public sealed record BindingSymbol(BindingSymbolId Id, string CanonicalKey, BindingSymbolKind Kind,
    BindingTypeId Type, ImmutableArray<BindingOrigin> Origins, ImmutableArray<BindingSymbolId> MergedDeclarations);

public abstract record BindingType(BindingTypeId Id, ImmutableArray<BindingOrigin> Origins);
public enum NativePrimitive { String, Number, Boolean, BigInt, Null, Undefined, Void, Never, Unknown, ExplicitAny, NonPrimitiveObject }
public sealed record PrimitiveType(BindingTypeId Id, ImmutableArray<BindingOrigin> Origins,
    NativePrimitive Primitive) : BindingType(Id, Origins);
public abstract record NativeLiteral;
public sealed record StringLiteral(NativeUtf16Text Value) : NativeLiteral;
public sealed record NumberLiteral(long Ieee754Bits) : NativeLiteral;
public sealed record BooleanLiteral(bool Value) : NativeLiteral;
public sealed record BigIntLiteral(string SignedDecimalDigits) : NativeLiteral;
public sealed record LiteralType(BindingTypeId Id, ImmutableArray<BindingOrigin> Origins,
    NativeLiteral Value) : BindingType(Id, Origins);
public sealed record SymbolType(BindingTypeId Id, ImmutableArray<BindingOrigin> Origins,
    BindingSymbolId? UniqueSymbol) : BindingType(Id, Origins);
public sealed record UnionType(BindingTypeId Id, ImmutableArray<BindingOrigin> Origins,
    ImmutableArray<BindingTypeId> Alternatives) : BindingType(Id, Origins);
public sealed record IntersectionType(BindingTypeId Id, ImmutableArray<BindingOrigin> Origins,
    ImmutableArray<BindingTypeId> Constituents, BindingShape EffectiveShape) : BindingType(Id, Origins);
public sealed record ObjectType(BindingTypeId Id, ImmutableArray<BindingOrigin> Origins,
    BindingShape Shape, ImmutableArray<BindingTypeId> TypeParameters) : BindingType(Id, Origins);
public sealed record ArrayType(BindingTypeId Id, ImmutableArray<BindingOrigin> Origins,
    BindingTypeId Element, bool Readonly) : BindingType(Id, Origins);
public enum TupleElementKind { Required, Optional, Rest, Variadic }
public sealed record TupleElement(string? Label, BindingTypeId Type, TupleElementKind Kind);
public sealed record TupleType(BindingTypeId Id, ImmutableArray<BindingOrigin> Origins,
    ImmutableArray<TupleElement> Elements, bool Readonly) : BindingType(Id, Origins);
public sealed record GenericParameterType(BindingTypeId Id, ImmutableArray<BindingOrigin> Origins,
    BindingScopeId Scope, int Position, string Name, BindingTypeId? Constraint,
    BindingTypeId? Default) : BindingType(Id, Origins);
// A declaration binder survives even when the Checker erases every parameter
// from its target. This record introduces no JavaScript runtime wrapper.
public sealed record GenericAliasType(BindingTypeId Id, ImmutableArray<BindingOrigin> Origins,
    BindingSymbolId Definition, BindingScopeId Scope,
    ImmutableArray<BindingTypeId> TypeParameters, BindingTypeId Target) : BindingType(Id, Origins);
public sealed record NamedInstantiationType(BindingTypeId Id, ImmutableArray<BindingOrigin> Origins,
    BindingSymbolId Definition, ImmutableArray<BindingTypeId> Arguments,
    BindingTypeId? ExpandedType) : BindingType(Id, Origins);
public sealed record ConditionalType(BindingTypeId Id, ImmutableArray<BindingOrigin> Origins,
    BindingTypeId Check, BindingTypeId Extends, BindingTypeId WhenTrue, BindingTypeId WhenFalse,
    bool Distributive, ImmutableArray<BindingTypeId> InferredParameters) : BindingType(Id, Origins);
public enum ModifierAction { Preserve, Add, Remove }
public sealed record MappedType(BindingTypeId Id, ImmutableArray<BindingOrigin> Origins,
    BindingTypeId Parameter, BindingTypeId Constraint, BindingTypeId? NameExpression,
    BindingTypeId ValueExpression, ModifierAction Optionality, ModifierAction Readonly,
    BindingTypeId? ClosedShape) : BindingType(Id, Origins);
public sealed record IndexedAccessType(BindingTypeId Id, ImmutableArray<BindingOrigin> Origins,
    BindingTypeId Object, BindingTypeId Index) : BindingType(Id, Origins);
public sealed record KeyOfType(BindingTypeId Id, ImmutableArray<BindingOrigin> Origins,
    BindingTypeId Operand) : BindingType(Id, Origins);
public sealed record TypeQueryType(BindingTypeId Id, ImmutableArray<BindingOrigin> Origins,
    BindingSymbolId ValueSymbol, ImmutableArray<BindingTypeId> Arguments,
    BindingTypeId ResolvedType) : BindingType(Id, Origins);
public sealed record TemplateLiteralType(BindingTypeId Id, ImmutableArray<BindingOrigin> Origins,
    ImmutableArray<NativeUtf16Text> TextSegments, ImmutableArray<BindingTypeId> Interpolations) : BindingType(Id, Origins);
public enum IntrinsicStringMapping { Uppercase, Lowercase, Capitalize, Uncapitalize }
public sealed record StringMappingType(BindingTypeId Id, ImmutableArray<BindingOrigin> Origins,
    IntrinsicStringMapping Operation, BindingTypeId Operand) : BindingType(Id, Origins);
public sealed record SubstitutionType(BindingTypeId Id, ImmutableArray<BindingOrigin> Origins,
    BindingTypeId Base, BindingTypeId Constraint) : BindingType(Id, Origins);

public abstract record NativePropertyKey;
public sealed record StringPropertyKey(NativeUtf16Text Value) : NativePropertyKey;
public sealed record UniqueSymbolPropertyKey(BindingSymbolId Symbol) : NativePropertyKey;
public sealed record BindingProperty(NativePropertyKey Key, bool CanOmit,
    BindingTypeId ReadType, BindingTypeId? WriteType, bool Readonly,
    ImmutableArray<BindingOrigin> Origins);
public sealed record BindingIndexSignature(BindingTypeId Key, BindingTypeId ReadType,
    BindingTypeId? WriteType, ImmutableArray<BindingOrigin> Origins);
public sealed record BindingShape(ImmutableArray<BindingProperty> Properties,
    ImmutableArray<BindingSignatureId> Calls, ImmutableArray<BindingSignatureId> Constructors,
    ImmutableArray<BindingIndexSignature> Indexers);
public enum BindingCallKind { Function, Method, Constructor }
public sealed record BindingParameter(string Name, BindingTypeId Type, bool CanOmit,
    bool IsRest, ImmutableArray<BindingOrigin> Origins);
public enum BindingPredicateKind { IsParameter, IsThis, AssertsParameter, AssertsThis }
public sealed record BindingPredicate(BindingPredicateKind Kind, int? ParameterPosition, BindingTypeId? Type);
public sealed record BindingSignature(BindingSignatureId Id, BindingCallKind Kind,
    BindingScopeId Scope, ImmutableArray<BindingTypeId> TypeParameters, BindingTypeId? ThisType,
    ImmutableArray<BindingParameter> Parameters, BindingTypeId ReturnType,
    BindingPredicate? Predicate, ImmutableArray<BindingOrigin> Origins);

public enum BindingDiagnosticSeverity { Info, Warning, Error }
public sealed record BindingDiagnostic(string Code, BindingDiagnosticSeverity Severity,
    string Message, ImmutableArray<BindingOrigin> Origins, ImmutableArray<string> ExpansionPath);
public sealed record BindingGraph(string SchemaVersion, BindingToolIdentity Extractor,
    BindingResolutionConfig Resolution,
    ImmutableArray<BindingInput> Inputs, ImmutableArray<BindingModule> Modules,
    ImmutableArray<BindingSymbol> Symbols, ImmutableArray<BindingType> Types,
    ImmutableArray<BindingSignature> Signatures, ImmutableArray<BindingDiagnostic> Diagnostics,
    BindingContentHash Content, BindingContentHash PublicShape);
public sealed record BindingRootRequest(NativeUtf16Text ModuleSpecifier, NativeUtf16Text ExportName, ResolutionMode Mode);
public sealed record ClosedProjectionRequest(BindingSymbolId Definition,
    ImmutableArray<BindingTypeId> TypeArguments, ImmutableArray<NativeUtf16Text> SelectedMembers,
    BindingContentHash InputGraph);
public sealed record ExtractionBudget(int MaxNodes, int MaxDepth, TimeSpan Deadline);
public sealed record BindingExtractionRequest(string RequestId, ImmutableArray<BindingRootRequest> Roots,
    ImmutableArray<BindingInput> Inputs, BindingResolutionConfig Resolution,
    ImmutableArray<ClosedProjectionRequest> Projections, ExtractionBudget Budget);
public sealed record BindingExtractionResult(string RequestId, BindingGraph? Graph,
    ImmutableArray<BindingDiagnostic> Diagnostics, bool Cancelled);
public interface IBindingExtractor
{
    ValueTask<BindingExtractionResult> ExtractAsync(BindingExtractionRequest request, CancellationToken cancellationToken);
}
```

## `Interop/InteropContracts.cs`

Final proposed assembly: `Korda.JavaScript.Contracts`. Declaration owner: JS-INTEROP.

```csharp
using System;
using System.Collections.Immutable;
using Korda.JavaScript.BindingModel;
using Korda.JavaScript.IR;

namespace Korda.JavaScript.Interop;

public readonly record struct NativeConversionId(string Value);
public readonly record struct NativeBindingId(string Value);
public readonly record struct NativeCallbackContractId(string Value);
public readonly record struct NativeCapability(string Value);
public enum NativeImportKind { Named, Default, Namespace, CommonJsExport, Global, DynamicNamespace }
public enum NativeMemberKind { Function, Constructor, InstanceMethod, PropertyGet, PropertySet, IndexGet, IndexSet }
public enum NativeReceiverPolicy { None, Preserve, ExplicitThis, BoundHandle }
public sealed record NativeImport(BindingModuleId Module, NativeImportKind Kind,
    ImmutableArray<NativePropertyKey> ExportPath);
public sealed record ExternalBinding(NativeBindingId Id, SymbolReference ManagedSymbol,
    NativeImport Import, NativeMemberKind MemberKind, NativeReceiverPolicy Receiver,
    ImmutableArray<BindingSignatureId> Signatures, ImmutableArray<NativeCapability> Capabilities,
    ImmutableArray<NativeConversionId> Conversions, OriginId Origin);

public enum NativePresence { Present, ExplicitUndefined, Omitted, RuntimeOptional }
public enum NativeSpread { None, Array, Iterable, ManagedEnumerable }
// Values reference real C03 nodes. SourceOrdinal is not native parameter order.
public sealed record NativeEvaluation(int SourceOrdinal, NodeId Value, TypeId ManagedType,
    NativeConversionId Conversion, OriginId Origin);
public sealed record NativeArgument(int NativePosition, int? EvaluationIndex,
    NativePresence Presence, NativeSpread Spread);
public enum NativeExceptionPolicy { ForeignBoundary, PureNoReentryReader }
public enum NativeLifetimeKind { BorrowedCall, ReturnedValue, Subscription, AsyncCompletion }
public sealed record NativeLifetime(NativeLifetimeKind Kind, NativeCallbackContractId? Callback,
    MethodReference? Release, bool KeepStrongRootUntilRelease);
public sealed record NativeCallPlan(NativeBindingId Binding, BindingSignatureId Signature,
    int? ReceiverEvaluationIndex, ImmutableArray<NativeEvaluation> Evaluations,
    ImmutableArray<NativeArgument> Arguments, NativeConversionId ResultConversion,
    NativeExceptionPolicy ExceptionPolicy, ImmutableArray<NativeLifetime> Lifetimes,
    ImmutableArray<NativeCapability> Capabilities, OriginId Origin);

public sealed record ScopedNativeCallPlan(PlanOwner Owner, NativeCallPlan Plan);

public enum NativeConversionDirection { ManagedToNative, NativeToManaged }
public abstract record NativeConversion(NativeConversionId Id, NativeConversionDirection Direction,
    TypeId ManagedType, BindingTypeId NativeType);
public sealed record IdentityConversion(NativeConversionId Id, NativeConversionDirection Direction,
    TypeId ManagedType, BindingTypeId NativeType) : NativeConversion(Id, Direction, ManagedType, NativeType);
public enum ManagedStringBoundary { FreshNonemptyCanonicalEmpty, ExplicitIntern, PreserveIdentityByContract }
public sealed record StringConversion(NativeConversionId Id, NativeConversionDirection Direction,
    TypeId ManagedType, BindingTypeId NativeType, ManagedStringBoundary Identity,
    MethodReference Helper) : NativeConversion(Id, Direction, ManagedType, NativeType);
public enum NativeNumericRepresentation { Number, BigInt, DecimalBits }
public sealed record NumericConversion(NativeConversionId Id, NativeConversionDirection Direction,
    TypeId ManagedType, BindingTypeId NativeType, NativeNumericRepresentation Representation,
    bool CheckRange, bool PreserveNegativeZero, MethodReference? Helper)
    : NativeConversion(Id, Direction, ManagedType, NativeType);
public sealed record OptionalConversion(NativeConversionId Id, NativeConversionDirection Direction,
    TypeId ManagedType, BindingTypeId NativeType, NativeConversionId Inner,
    bool AllowUndefinedWrite, bool CanOmit, bool PreserveNestedState)
    : NativeConversion(Id, Direction, ManagedType, NativeType);
public enum NativeArrayOwnership { Copy, SharedView, BorrowedReadonly }
public sealed record ArrayConversion(NativeConversionId Id, NativeConversionDirection Direction,
    TypeId ManagedType, BindingTypeId NativeType, NativeConversionId Element,
    NativeArrayOwnership Ownership, MethodReference? Helper)
    : NativeConversion(Id, Direction, ManagedType, NativeType);
public sealed record DelegateConversion(NativeConversionId Id, NativeConversionDirection Direction,
    TypeId ManagedType, BindingTypeId NativeType, NativeCallbackContractId Contract)
    : NativeConversion(Id, Direction, ManagedType, NativeType);
public sealed record StructuralViewConversion(NativeConversionId Id, NativeConversionDirection Direction,
    TypeId ManagedType, BindingTypeId NativeType, MethodReference Validate,
    MethodReference GetOrCreateWeakTypedView, bool PreserveManagedDescriptor)
    : NativeConversion(Id, Direction, ManagedType, NativeType);
public enum PromiseCancellation { None, ExplicitAbortSignal, ExplicitTokenAdapter }
public sealed record PromiseConversion(NativeConversionId Id, NativeConversionDirection Direction,
    TypeId ManagedType, BindingTypeId NativeType, NativeConversionId Result,
    PromiseCancellation Cancellation, MethodReference Adapter, MethodReference Release)
    : NativeConversion(Id, Direction, ManagedType, NativeType);
public sealed record NativeCallbackContract(NativeCallbackContractId Id,
    BindingSignatureId Signature, ImmutableArray<NativeConversionId> Parameters,
    NativeConversionId Result, NativeReceiverPolicy Receiver, bool InstallsForeignCallbackBarrier,
    bool PreserveDelegateInvocationIdentity, ImmutableArray<NativeLifetime> Lifetimes);

public enum AbiExportKind { Function, Class, Value, Namespace, TypeOnly }
public enum AbiRepresentation { Transparent, ManagedClassFacade, ValueFacade, TypedBox, TypeToken }
public sealed record PublicAbiExport(NativeUtf16Text Name, AbiExportKind Kind, SymbolReference ManagedSymbol,
    BindingTypeId NativeType, AbiRepresentation Representation,
    ImmutableArray<NativeConversionId> Adapters, bool ForeignEntry,
    ImmutableArray<SymbolReference> RequiredRoots, OriginId Origin);
public sealed record PublicAbiModel(string SchemaVersion, ModuleIdentity Module,
    string TargetProfileHash, BindingGraph NativeTypes, ImmutableArray<PublicAbiExport> Exports,
    ImmutableArray<NativeConversion> Conversions, ImmutableArray<NativeCallbackContract> Callbacks,
    ImmutableArray<SymbolReference> RootsBeforeDce, string ContentHash);
```

## `React/ReactModel.cs`

Final proposed assembly: `Korda.JavaScript.Contracts`. Declaration owner: JS-REACT.

```csharp
using System.Collections.Immutable;
using Korda.JavaScript.BindingModel;
using Korda.JavaScript.IR;

namespace Korda.JavaScript.React;

public enum PropsOperationKind { Field, Spread, Children, Key }
public sealed record PropsOperation(PropsOperationKind Kind, int SourceOrdinal,
    NativePropertyKey? Key, NodeId Value, BindingTypeId NativeType, OriginId Origin);
public enum PropsOwnership { FreshUnique, SnapshotRequired }
public sealed record ElementPlan(NodeId Component, TypeId PropsType,
    ImmutableArray<PropsOperation> Operations, PropsOwnership Ownership,
    bool StaticChildren, OriginId Origin);

public sealed record ScopedElementPlan(PlanOwner Owner, ElementPlan Plan);
```

## `Host/HostContracts.cs`

Final proposed assembly: `Korda.JavaScript.Contracts`. Declaration owner: JS-DOM. JS-NODE consumes this shared declaration.

```csharp
using System.Collections.Immutable;
using Korda.JavaScript.BindingModel;
using Korda.JavaScript.IR;

namespace Korda.JavaScript.Interop;

public enum JavaScriptHost { BrowserMain, DedicatedWorker, ServiceWorker, Node }
public sealed record HostCapability(string Name, bool SecureContextRequired,
    bool PermissionRequired, string? AvailabilityProbe);
public sealed record EnvironmentProfile(string Id, string Version, JavaScriptHost Host,
    string OperatingSystem, string Architecture, string EcmaScriptTarget,
    ImmutableArray<string> AmbientLibraries, ImmutableArray<string> ResolutionConditions,
    ImmutableArray<HostCapability> Capabilities, string RuntimeVersion);
public sealed record HostBinding(SymbolReference ManagedSymbol, BindingSymbolId NativeSymbol,
    ImmutableArray<JavaScriptHost> Hosts, ImmutableArray<string> Capabilities,
    NativeBindingId NativeBinding, OriginId Origin);
```

## `Wire/WireContracts.cs`

Final proposed assembly: `Korda.JavaScript.Contracts`. Declaration owner: JS-WIRE-MODEL. JS-WIRE-CODECS and JS-CLIENT consume and review this declaration.

```csharp
using System.Collections.Immutable;
using Korda.JavaScript.IR;

namespace Korda.JavaScript.Wire;

public readonly record struct WireTypeId(string Value);
public sealed record WireUtf16Text(ImmutableArray<ushort> CodeUnits);
public sealed record ContractOrigin(SymbolReference Symbol, string ProjectRelativePath,
    int Utf16Start, int Utf16Length);
// Wire artifacts precede C03 interning; closed arguments use stable managed keys.
public sealed record WireMethodReference(SymbolReference Definition,
    ImmutableArray<ManagedTypeKey> TypeArguments, ImmutableArray<ManagedTypeKey> MethodArguments,
    DispatchKind Dispatch, ManagedTypeKey? ConstrainedReceiverType);
public sealed record WireFieldReference(SymbolReference Definition,
    ImmutableArray<ManagedTypeKey> TypeArguments);
public enum WireServiceLifetime { SerializerOptions, RootOperation }
public sealed record WireServiceReference(string RegistrationId, ManagedTypeKey ServiceType,
    WireServiceLifetime Lifetime, ContentHash Configuration, ContentHash Implementation);
public abstract record WireReceiverPlan;
public sealed record CurrentObjectWireReceiver : WireReceiverPlan;
public sealed record ServiceWireReceiver(WireServiceReference Service) : WireReceiverPlan;
public enum WireCallValueSource {
    CurrentObject, MemberValue, JsonReader, JsonWriter, DeclaredValueType,
    SerializerOptions, ConstructorArgument, ReferenceId, ReferenceValue, ReferenceExists,
    RetainedService
}
public sealed record WireCallArgument(int ParameterOrdinal, WireCallValueSource Source,
    int? ConstructorArgumentOrdinal, RefKind RefKind, WireServiceReference? Service);
// Null receiver means a static call, never an inferred DTO/service receiver.
// Argument roles are bound to the exact closed signature before C03 interning.
// A closed static delegate binds its retained target as a parameter argument,
// not as a receiver. RetainedService keeps that binding explicit even if the
// registered value is null; Delegate.Target == null alone cannot prove openness.
public sealed record WireCallable(WireMethodReference Method, WireReceiverPlan? Receiver,
    ImmutableArray<WireCallArgument> Arguments);
// Nonempty invocation list in .NET delegate order. Stop on exception; preserve
// the last result and shared ref arguments. A single accessor is a one-item list.
public sealed record WireDelegatePlan(ImmutableArray<WireCallable> InvocationList);
public enum WireServiceActivation { RetainedConfiguration, EffectiveTypeContract, RootOperation }
public enum WireServiceFailurePolicy { DoNotCache, CaptureAndReplay }
public enum WireServicePublicationPolicy { ExclusiveRegistration, FirstPublishedEntry }
// Activation has a closed legality matrix; these policies are not independent knobs.
// The reference remains immutable identity, not the live instance or captured state.
public sealed record WireServiceBindingPlan(WireServiceReference Service,
    WireServiceActivation Activation, ManagedTypeKey? MetadataType,
    WireDelegatePlan? Factory, WireServiceFailurePolicy Failure,
    WireServicePublicationPolicy Publication);
public sealed record WireTypeHierarchy(ManagedTypeKey Type, ManagedTypeKey? BaseType,
    ImmutableArray<ManagedTypeKey> Interfaces, bool IsInterface, bool IsAbstract);
public enum WireScalarKind {
    Boolean, Int8, UInt8, Int16, UInt16, Int32, UInt32, Int64DecimalString,
    UInt64DecimalString, Int128DecimalString, UInt128DecimalString, BigIntegerDecimalString,
    SingleNumber, DoubleNumber, DecimalString, Character, String, GuidString,
    DateOnlyString, TimeOnlyString, DateTimeString, DateTimeOffsetString,
    TimeSpanString, BinaryBase64
}
public abstract record WireType(WireTypeId Id, ManagedTypeKey ManagedType);
public sealed record ScalarWireType(WireTypeId Id, ManagedTypeKey ManagedType,
    WireScalarKind Scalar, string Format) : WireType(Id, ManagedType);
public sealed record EnumWireCase(WireUtf16Text Name, string IntegerBits);
public sealed record EnumWireType(WireTypeId Id, ManagedTypeKey ManagedType,
    ImmutableArray<EnumWireCase> Cases, bool IsFlags, bool AllowUnknown,
    bool EncodeNumeric) : WireType(Id, ManagedType);
public sealed record ObjectWireType(WireTypeId Id, ManagedTypeKey ManagedType,
    ImmutableArray<WireProperty> Properties, bool RejectUnknownMembers) : WireType(Id, ManagedType);
public abstract record WireDiscriminatorValue;
public sealed record StringWireDiscriminator(WireUtf16Text Value) : WireDiscriminatorValue;
public sealed record Int32WireDiscriminator(int Value) : WireDiscriminatorValue;
public sealed record TaggedWireCase(WireDiscriminatorValue Tag, WireTypeId Type);
public abstract record UnknownTaggedCasePlan;
public sealed record RejectUnknownTaggedCase : UnknownTaggedCasePlan;
public sealed record FallbackTaggedCase(WireTypeId Type, string? CodecId) : UnknownTaggedCasePlan;
public sealed record TaggedUnionWireType(WireTypeId Id, ManagedTypeKey ManagedType,
    WireUtf16Text Discriminator, ImmutableArray<TaggedWireCase> Cases,
    UnknownTaggedCasePlan UnknownCase) : WireType(Id, ManagedType);
public enum UnknownPolymorphicReadHandling { Fail, UseBaseContract }
public enum UnknownDerivedWriteHandling { Fail, BaseContract, NearestDeclaredAncestor }
public sealed record PolymorphicWireCase(ManagedTypeKey RuntimeType, WireTypeId Contract,
    WireDiscriminatorValue? Discriminator);
public enum ClassifierReaderPolicy { IndependentValueCopy }
public enum ClassifierReadAheadPolicy { CompleteCurrentObjectWhenNonFinal }
public enum ClassifierReferencePolicy { BypassWhenPreservingAndLeadingRef }
public sealed record JsonTypeClassifierPlan(WireDelegatePlan Classifier,
    ClassifierReaderPolicy Reader, ClassifierReadAheadPolicy ReadAhead,
    ClassifierReferencePolicy References, ContentHash Configuration);
// Null classifier results throw JsonException; unknown returned types use ReadUnknown
// with NotSupportedException on Fail. User exceptions use the ordinary serializer scope.
// On a final input block the classifier runs without a completeness pre-probe;
// malformed/truncated final input is observed by its real reader operations.
public sealed record PolymorphicWireType(WireTypeId Id, ManagedTypeKey ManagedType,
    WireTypeId BaseContract, WireUtf16Text DiscriminatorProperty,
    ImmutableArray<PolymorphicWireCase> Cases, UnknownPolymorphicReadHandling ReadUnknown,
    UnknownDerivedWriteHandling WriteUnknown, JsonTypeClassifierPlan? Classifier)
    : WireType(Id, ManagedType);
public sealed record ListWireType(WireTypeId Id, ManagedTypeKey ManagedType,
    WireTypeId Element) : WireType(Id, ManagedType);
public sealed record MapWireType(WireTypeId Id, ManagedTypeKey ManagedType,
    WireTypeId Key, WireTypeId Value, string KeyCodec) : WireType(Id, ManagedType);
public sealed record NullableWireType(WireTypeId Id, ManagedTypeKey ManagedType,
    WireTypeId Underlying) : WireType(Id, ManagedType);
public sealed record ReferenceWireType(WireTypeId Id, ManagedTypeKey ManagedType,
    WireTypeId Target) : WireType(Id, ManagedType);
public enum WireNullPolicy { Reject, Allow, IgnoreOnRead }
public enum WireIgnoreCondition { Never, WhenNull, WhenDefault, Always }
public abstract record WireDefault;
public sealed record LeaveConstructedMemberUnchanged : WireDefault;
public sealed record UseConstructorParameterDefault(ConstantValue Value) : WireDefault;
public sealed record UseManagedDefault(ManagedTypeKey Type) : WireDefault;
public sealed record RejectMissing : WireDefault;
public sealed record WireProperty(SymbolReference ClrMember, WireUtf16Text JsonName, WireTypeId Type,
    bool RequiredOnRead, bool RequiredOnWrite, WireNullPolicy NullPolicy,
    WireDefault ReadDefault, WireIgnoreCondition WriteIgnore, string? CodecId);
public enum CodecReadNullPolicy { ReturnManagedDefault, InvokeCodec }
public enum CodecWriteNullPolicy { WriteJsonNull, InvokeCodec }
public enum CodecMetadataPolicy { FrameworkEnvelope, CodecOwnsValueShape }
public enum CodecCallbackPolicy { FrameworkCallbacks, CodecOwnsCallbacks }
public enum CodecReadAheadPolicy { None, CompleteValueBeforeInvocation }
public sealed record CodecRequirement(string Id, string Version, ManagedTypeKey ValueType,
    WireCallable Read, WireCallable Write, CodecReadNullPolicy ReadNull,
    CodecWriteNullPolicy WriteNull, CodecMetadataPolicy Metadata,
    CodecCallbackPolicy Callbacks, CodecReadAheadPolicy ReadAhead,
    ImmutableArray<string> Capabilities, ContentHash Configuration, ContentHash Content);

public abstract record ReferencePlan;
public sealed record NoReferencePlan : ReferencePlan;
public sealed record IgnoreCyclesReferencePlan : ReferencePlan;
public sealed record PreserveReferencePlan : ReferencePlan;
public enum RegisteredResolverIdentity { FreshPerRoot, FactoryDetermined }
public sealed record ReferenceResolverAdapterPlan(string Id, ManagedTypeKey ResolverType,
    WireCallable CreateReadResolver, WireCallable CreateWriteResolver,
    WireMethodReference AddReference, WireMethodReference GetReference,
    WireMethodReference ResolveReference, RegisteredResolverIdentity Identity,
    ContentHash Configuration, ContentHash Implementation);
public sealed record RegisteredReferencePlan(ReferenceResolverAdapterPlan Adapter) : ReferencePlan;
public enum ReferenceFactorySchedule { OncePerRootOperation }
public enum JsonMetadataOrder { LeadingOnly, OutOfOrderWithFullObjectReadAhead }
public enum JsonMetadataDuplicatePolicy { RejectRepeatedOrConflicting }
public enum JsonReferenceObjectPolicy { RefMustBeOnlyProperty }
public enum JsonValuesMetadataPolicy { OtherMetadataRequiredAndExclusiveArrayPayload }
public sealed record MetadataScanPlan(JsonMetadataOrder Order,
    JsonMetadataDuplicatePolicy Duplicates, JsonReferenceObjectPolicy ReferenceObject,
    JsonValuesMetadataPolicy Values, bool ReserveDollarPrefixedProperties);
// The scan is active for preservation/registered reference handling, a declared
// discriminator, or a classifier. Plain objects with NoReferencePlan do not reserve
// '$' property names merely because this dormant scan policy contains that flag.
// Out-of-order completeness pre-probes apply only to non-final input. A final
// block runs normal metadata parsing after classification, including its errors.
public enum JsonStreamBufferingMode { FillCapacityOrEndOfStream, AdaptiveEnumerable }
public sealed record JsonStreamInputPolicy(int RequestedInitialBufferBytes,
    JsonStreamBufferingMode Mode, int UnsuccessfulReadThreshold,
    string CapacityPolicyId, ContentHash Configuration, ContentHash Implementation);
// A network read chunk is not a reader input block. The selected adapter fills,
// shifts and grows according to this versioned policy; pooled capacity can exceed
// the requested size. It supplies the actual EOF-derived IsFinalBlock. Direct
// final-value entry points retain their supplied final flag and do not buffer.
// Input policy and options are part of graph/artifact content identity because
// classifier effects can precede malformed-final-input errors.
public sealed record GraphTraversalPlan(ReferencePlan References,
    ReferenceFactorySchedule ResolverFactory, int MaximumDepth,
    MetadataScanPlan Metadata, JsonStreamInputPolicy StreamInput, ContentHash Configuration);
public enum JsonMetadataContainer { None, Object, Enumerable, Dictionary }
public enum ReferenceRegistrationPhase {
    None, AfterCreatorBeforeDeserializing, AfterBufferedCreatorBeforeDeserializing
}
public enum BufferedReferenceMetadataPolicy { Normal, RejectNestedIdOrRefWhileParentIdPending }
public sealed record MetadataTypePlan(JsonMetadataContainer Container,
    bool ConverterCanHaveMetadata, bool IsValueType,
    ReferenceRegistrationPhase RegisterReference, BufferedReferenceMetadataPolicy BufferedReferences);

public enum MaterializationMode { BufferedSynchronous, StreamingContinuation }
public enum ConstructionStrategy { EarlyObject, BufferedCreator, PopulateExisting, RegisteredAdapter }
public enum SerializerGenerationMode { Metadata, SerializeHandler }
public sealed record SerializerBehaviorVersion(string RuntimeVersion, ContentHash RuntimeSource,
    string GeneratorVersion, ContentHash GeneratorSource, SerializerGenerationMode GenerationMode,
    bool RespectRequiredConstructorParameters, bool AllowDuplicateProperties,
    bool PropertyNameCaseInsensitive, bool RespectNullableAnnotations,
    bool AllowOutOfOrderMetadataProperties);
public sealed record ConstructorSlot(int Ordinal, string ParameterName, WireUtf16Text JsonName,
    ManagedTypeKey ManagedType, WireTypeId WireType, WireDefault Default,
    bool RequiredWhenRespectConstructor, bool IsMemberInitializer, string? CodecId);
public enum MemberAccessorWriteKind { Setter, InitAccessor }
public abstract record MemberWriteTarget;
public sealed record FieldMemberWriteTarget(WireFieldReference Field,
    WireReceiverPlan Receiver) : MemberWriteTarget;
public sealed record AccessorMemberWriteTarget(MemberAccessorWriteKind Kind,
    WireDelegatePlan Write) : MemberWriteTarget;
public sealed record PopulateMemberWriteTarget(MemberValueReadTarget ExistingValue)
    : MemberWriteTarget;
public sealed record CreationInitializer(int SourceOrdinal, int ArgumentOrdinal,
    MemberWriteTarget Target, ContractOrigin Origin);
public sealed record MemberReadPlan(WireUtf16Text JsonName, WireTypeId WireType,
    string? CodecId, int? ConstructorArgument, MemberWriteTarget? Write,
    WireNullPolicy NullPolicy, bool Required, bool IgnoreOnRead, WireDefault Missing);
public sealed record SerializerCallbacks(WireDelegatePlan? OnDeserializing,
    WireDelegatePlan? OnDeserialized, WireDelegatePlan? OnSerializing,
    WireDelegatePlan? OnSerialized);
public enum RequiredCheckPhase { BeforeCreator, AfterCallbacks }
public enum DuplicateCheckPhase { BeforeConversion, AfterAssignment }
public enum DeferredValueMode { ReplayRawSlice, ConvertedValue }
public sealed record AssignmentSchedule(RequiredCheckPhase Required,
    DuplicateCheckPhase Duplicate, DeferredValueMode Deferred,
    bool PreserveEncounterOrder, bool ValidateTrailingInputAfterCallbacks);
public enum SerializerExceptionAction {
    RethrowSame, AttachPathAndRethrow, WrapAsJsonException, WrapAsNotSupportedException
}
public enum SerializerExceptionCondition {
    Always, FrameworkMarked, MissingJsonPath, MessageMissingPathMarker
}
public sealed record SerializerExceptionRule(ManagedTypeKey Match,
    SerializerExceptionAction Action, SerializerExceptionCondition Condition);
public sealed record SerializerExceptionPolicy(ImmutableArray<SerializerExceptionRule> Rules,
    bool ManagedReadCoreScope, bool ManagedWriteCoreScope, bool PreserveForeignBarrier);
public abstract record WireCreationTarget;
// Allocate the exact closed constructed type and invoke its instance constructor.
// Arguments come from ConstructionPlan.Arguments by ordinal, not property names.
public sealed record ConstructorWireCreationTarget(WireMethodReference Constructor)
    : WireCreationTarget;
public sealed record FactoryWireCreationTarget(WireDelegatePlan Factory)
    : WireCreationTarget;
public sealed record ConstructionPlan(WireTypeId TargetType, ManagedTypeKey ManagedType,
    SerializerBehaviorVersion Behavior, MaterializationMode Mode,
    ConstructionStrategy Strategy, WireCreationTarget? Creator,
    ImmutableArray<ConstructorSlot> Arguments,
    ImmutableArray<CreationInitializer> CreationInitializers,
    ImmutableArray<MemberReadPlan> Members, SerializerCallbacks Callbacks,
    AssignmentSchedule Schedule, SerializerExceptionPolicy Exceptions,
    GraphTraversalPlan Graph, MetadataTypePlan Metadata, WireTypeId? Polymorphism);

public abstract record MemberValueReadTarget;
public sealed record FieldMemberValueReadTarget(WireFieldReference Field,
    WireReceiverPlan Receiver) : MemberValueReadTarget;
public sealed record AccessorMemberValueReadTarget(WireDelegatePlan Read)
    : MemberValueReadTarget;
public sealed record PropertySerializationPlan(int Ordinal, WireUtf16Text JsonName,
    WireTypeId WireType, MemberValueReadTarget Read, WireIgnoreCondition Ignore,
    WireDelegatePlan? ShouldSerialize, string? CodecId, bool Required, WireNullPolicy NullPolicy,
    ContractOrigin Origin);
public enum SerializationMode { BufferedSynchronous, StreamingContinuation }
public sealed record SerializationPlan(WireTypeId TargetType, ManagedTypeKey ManagedType,
    SerializerBehaviorVersion Behavior, SerializationMode Mode,
    ImmutableArray<PropertySerializationPlan> Properties,
    SerializerCallbacks Callbacks, SerializerExceptionPolicy Exceptions,
    GraphTraversalPlan Graph, MetadataTypePlan Metadata, WireTypeId? Polymorphism);

public abstract record RoutePart;
public sealed record RouteLiteral(string Value) : RoutePart;
public sealed record RouteParameterPart(string Name, string? Constraint,
    bool Optional, bool CatchAll) : RoutePart;
public sealed record RouteTemplate(ImmutableArray<RoutePart> Parts);
public enum WireParameterSource { Path, Query, Header, Cookie }
public enum ParameterStyle { Simple, Form, SpaceDelimited, PipeDelimited, DeepObject }
public sealed record WireParameter(string ClrName, string WireName,
    WireParameterSource Source, WireTypeId Type, bool Required, ParameterStyle Style,
    bool Explode, int DeclarationOrder, string? CodecId);
public sealed record WireBody(string MediaType, WireTypeId Type, bool Required, string? CodecId);
public sealed record WireResponseDescriptor(int? StatusCode, string? StatusClass,
    WireBody? Body, ImmutableArray<WireParameter> Headers, bool IsError);
public enum StreamingMode { None, Ndjson, ServerSentEvents, Binary }
public sealed record WireOperation(string OperationId, string HttpMethod, RouteTemplate Route,
    ImmutableArray<WireParameter> Parameters, WireBody? RequestBody,
    ImmutableArray<WireResponseDescriptor> Responses, StreamingMode Streaming,
    ImmutableArray<ContractOrigin> Origins);
public sealed record WireContractBundle(string SchemaVersion, string ContractId,
    string ContentHash, ImmutableArray<WireType> Types,
    ImmutableArray<WireOperation> Operations, ImmutableArray<CodecRequirement> Codecs,
    ImmutableArray<ConstructionPlan> Construction, ImmutableArray<SerializationPlan> Serialization,
    ImmutableArray<WireTypeHierarchy> TypeHierarchy,
    ImmutableArray<WireServiceBindingPlan> Services,
    ImmutableArray<ContractOrigin> Origins);
public sealed record WireExtractionRequest(ModuleIdentity ContractModule,
    ImmutableArray<SymbolReference> Roots, SerializerBehaviorVersion Serializer,
    TargetProfileId Profile);
public sealed record WireExtractionResult(WireContractBundle? Bundle,
    ImmutableArray<Diagnostic> Diagnostics);
public interface IWireContractExtractor {
    WireExtractionResult Extract(WireExtractionRequest request, CancellationToken cancellation);
}
public sealed record CodecBuildRequest(WireContractBundle Bundle, VerifiedModule Contracts,
    ImmutableArray<WireTypeId> ReadRoots, ImmutableArray<WireTypeId> WriteRoots);
public sealed record CodecBuildResult(BoundModule? Module,
    ImmutableArray<SymbolReference> EntryPoints, ImmutableArray<Diagnostic> Diagnostics);
public interface IWireCodecBuilder {
    CodecBuildResult Build(CodecBuildRequest request, CancellationToken cancellation);
}

public enum JsonTokenKind { None, StartObject, EndObject, StartArray, EndArray,
    PropertyName, String, Number, True, False, Null, Comment }
public enum JsonReadStatus { Token, NeedMoreData, EndOfInput }
public enum JsonCommentPolicy { Reject, Skip, Return }
public sealed record JsonReaderOptions(int MaximumDepth, JsonCommentPolicy Comments,
    bool AllowTrailingCommas, bool AllowMultipleValues);
public sealed record JsonReaderState(long LineNumber, long BytePositionInLine,
    long TotalBytesConsumed, JsonTokenKind Previous, bool IsRootComplete,
    ImmutableArray<JsonContainerState> Containers, JsonReaderOptions Options);
public sealed record JsonContainerState(bool IsObject, bool ExpectsProperty,
    bool ExpectsSeparator, bool AfterComma);
public readonly record struct JsonToken(JsonTokenKind Kind, long StartByte,
    long EndByte, int Depth, ReadOnlyMemory<byte> RawValue, bool IsEscaped);
public readonly record struct JsonReaderIdentity(ulong Value);
public readonly record struct JsonInputLeaseId(ulong Value);
// Bytes stay immutable while any retained lease is alive. Retain creates another
// owned lease; Dispose releases only that ownership. A pooled producer cannot
// recycle or overwrite the memory until the final ownership is released.
public interface IJsonInputLease : IDisposable {
    JsonInputLeaseId Identity { get; }
    ReadOnlyMemory<byte> Bytes { get; }
    IJsonInputLease Retain();
}
public enum JsonSkipStatus { Complete, NeedMoreData }
public sealed record JsonReaderCheckpoint(JsonReaderIdentity Reader, ulong InputRevision,
    JsonReaderState State, JsonToken Current, int OffsetInBlock, bool IsFinalBlock);
public interface IJsonTokenReader : IDisposable {
    JsonReaderIdentity Identity { get; }
    ulong InputRevision { get; }
    JsonToken Current { get; }
    JsonReaderState State { get; }
    bool IsFinalBlock { get; }
    // New reader identity, independent cursor/token/container stack, same options.
    // The copy retains its own ownership of the current immutable input lease.
    IJsonTokenReader CopyValue();
    // Retains the new lease, releases this reader's old ownership and increments
    // its revision. Old checkpoints from this reader become invalid. Other live
    // copies retain their old input and cursor. The supplier may release its own
    // ownership after this call. NeedMoreData copies are disposed before awaiting
    // refill; resumption never restores a checkpoint from a superseded revision.
    void Supply(IJsonInputLease unconsumedAndNewData, bool isFinalBlock);
    JsonReadStatus Read();
    JsonReaderCheckpoint SavePosition();
    void RestorePosition(JsonReaderCheckpoint checkpoint);
    // TrySkip semantics: non-final input is permitted and NeedMoreData restores
    // this reader's cursor/state. Malformed input still throws JsonException.
    JsonSkipStatus TrySkipValue();
    // Skip semantics: reject !IsFinalBlock before any token movement, even when
    // the current value already fits. Preserve the framework-marked exception
    // for the ordinary managed ReadCore catch/wrap policy.
    void SkipValue();
    string GetString();
    bool TryGetInt32(out int value);
    bool TryGetInt64(out long value);
    bool TryGetDouble(out double value);
}
public interface IJsonWireWriter {
    void WriteStartObject(); void WriteEndObject();
    void WriteStartArray(); void WriteEndArray();
    void WritePropertyName(string name); void WriteString(string value);
    void WriteNull(); void WriteBoolean(bool value);
    void WriteInt32(int value); void WriteInt64(long value);
    void WriteSingle(float value); void WriteDouble(double value);
    void WriteDecimal(decimal value);
    ValueTask FlushAsync(CancellationToken cancellation);
}
public sealed record HttpHeader(string Name, ImmutableArray<string> Values);
public sealed record HttpRequest(string Method, Uri Uri, ImmutableArray<HttpHeader> Headers,
    IAsyncEnumerable<ReadOnlyMemory<byte>>? Body, string? ContentType);
public abstract class HttpResponse : IAsyncDisposable {
    public abstract int StatusCode { get; }
    public abstract ImmutableArray<HttpHeader> Headers { get; }
    public abstract IAsyncEnumerable<ReadOnlyMemory<byte>> ReadBodyAsync(CancellationToken cancellation);
    public abstract ValueTask DisposeAsync();
}
public interface IHttpTransport {
    ValueTask<HttpResponse> SendAsync(HttpRequest request, CancellationToken cancellation);
}
```

## `Portability/SharedContracts.cs`

Final proposed assembly: `Korda.JavaScript.Contracts`. Declaration owner: JS-SHARED.

```csharp
using System.Collections.Immutable;
using Korda.JavaScript.IR;

namespace Korda.JavaScript.Portability;

public enum ExposureDecision { Include, Omit, Reject }
public enum SourceExposureMode { NoEmbeddedSource, ClientSymbolsOnly, ExplicitWholeFile }
public sealed record SourceExposurePolicy(SourceExposureMode Mode,
    ImmutableArray<string> AllowedProjectPaths, ImmutableArray<string> ForbiddenProjectPaths,
    bool RejectUnclassifiedGeneratedSource, ContentHash PolicyHash);
public sealed record CapabilityRequirement(string Capability, SymbolReference Introducer,
    ImmutableArray<SymbolReference> DependencyPath, QualifiedOrigin Origin);
public sealed record SharedRoot(SymbolReference Symbol, bool PublicExport, QualifiedOrigin Origin);
public sealed record SharedClosureRequest(ImmutableArray<SharedRoot> Roots,
    ImmutableArray<BoundModule> Modules, TargetProfileId Target,
    SourceExposurePolicy SourceExposure, ImmutableArray<string> AllowedCapabilities);
public sealed record SharedClosureResult(ImmutableArray<SymbolReference> AdmittedSymbols,
    ImmutableArray<CapabilityRequirement> Requirements, ImmutableArray<Diagnostic> Diagnostics,
    ImmutableArray<SourceExposureEntry> Sources, ContentHash ClosureHash);
public sealed record SourceExposureEntry(ModuleIdentity Module, SourceFileId File, ExposureDecision Decision,
    ImmutableArray<SourceSpan> AllowedSpans, string Reason);
public interface ISharedClosureAnalyzer {
    SharedClosureResult Analyze(SharedClosureRequest request, CancellationToken cancellation);
}
```

## `Validation/ValidationContracts.cs`

Final proposed assembly: `Korda.JavaScript.Contracts`. Declaration owner: JS-VALIDATION.

```csharp
using System.Collections.Immutable;
using Korda.JavaScript.IR;
using Korda.JavaScript.Backend;

namespace Korda.JavaScript.Validation;

public enum CoverageAxis { Language, LibraryMembers, JavaScriptImports,
    JavaScriptTypeScriptExports, NpmProjection, ReactProps, FullStack, ToolchainOptimization }
public enum EvidenceLane { DotNetOnly, SemanticExtraction, OwnedIr, GeneratedUnoptimized,
    GeneratedOptimized, UpstreamTest, SourceAlgorithmPort, ManualModel, CompileTimeBinding,
    NativeBoundary, FullIntegration, SourceInspection }
public enum CaseStatus { Pass, Fail, SkippedWithReason, EnvironmentBlocked }
public enum CoverageState { Unverified, PartialEvidence, VerifiedForDeclaredScope,
    Falsified, EnvironmentBlocked, DemonstratedPlatformLimit }
public sealed record InputFile(string RelativePath, ContentHash Content);
public sealed record UpstreamTestOrigin(string Repository, string Revision, string Path,
    string TestName, string License, string Adaptation);
public sealed record FixtureMode(string Name, string Host, bool Optimized,
    ImmutableArray<string> Arguments);
public enum ComparisonKind { Exact, TraceOrder, BitPattern, IdentityGraph,
    AllowedSet, Diagnostic, StatisticalBudget }
public sealed record CaseManifest(string SchemaVersion, string CaseId,
    ImmutableArray<string> Capabilities, CoverageAxis Axis, EvidenceLane Lane,
    TargetProfileId Profile, ImmutableArray<InputFile> Inputs,
    ImmutableArray<FixtureMode> RequiredModes, ImmutableArray<UpstreamTestOrigin> Upstream,
    ComparisonKind Comparator, ImmutableArray<Observation> Expected,
    bool RequireGenerated, string DistinctScenarioId);
public abstract record Observation(string Name);
public sealed record ExactValueObservation(string Name, ConstantValue Value) : Observation(Name);
public sealed record TextObservation(string Name, string Value) : Observation(Name);
public sealed record NullObservation(string Name) : Observation(Name);
public sealed record SequenceObservation(string Name, ImmutableArray<Observation> Items) : Observation(Name);
public sealed record TraceEvent(long Sequence, string Kind, string Label,
    ImmutableArray<Observation> Values);
public sealed record TraceObservation(string Name, ImmutableArray<TraceEvent> Events) : Observation(Name);
public sealed record IdentityNode(string Id, string Type, ImmutableArray<string> References);
public sealed record IdentityRelation(string Left, string Right, bool Equal);
public sealed record IdentityObservation(string Name, ImmutableArray<IdentityNode> Nodes,
    ImmutableArray<IdentityRelation> Relations) : Observation(Name);
public sealed record ExceptionObservation(string Name, string Type, string? Parameter,
    string? Path, string Identity, ImmutableArray<TraceEvent> Trace) : Observation(Name);
public sealed record DiagnosticObservation(string Name, string Code,
    DiagnosticSeverity Severity, QualifiedSourceSpan? Location) : Observation(Name);
public sealed record CompilerLineage(string Route, ImmutableArray<InputFile> Sources,
    ToolIdentity Compiler, ToolIdentity Runtime, ContentHash Options,
    ContentHash SemanticIr, ContentHash LoweredIr, ContentHash GeneratedArtifact,
    ImmutableArray<ContentHash> Helpers, ImmutableArray<ContentHash> SourceMaps);
public sealed record CaseReport(string SchemaVersion, string CaseId, string Mode,
    CaseStatus Status, string? Reason, CoverageAxis Axis, EvidenceLane Lane,
    string OperatingSystem, string Architecture, ImmutableArray<ToolIdentity> Tools,
    CompilerLineage? Compiler, ImmutableArray<Observation> Observed,
    int Assertions, string DistinctScenarioId, ContentHash Manifest);
public sealed record CoverageRow(string Capability, CoverageAxis Axis,
    CoverageState State, ImmutableArray<string> Cases,
    ImmutableArray<string> MissingObligations, string LimitationEvidence);
public sealed record ComparisonResult(bool Equal, ImmutableArray<string> Differences);
public interface IObservationComparer {
    ComparisonResult Compare(CaseManifest manifest, CaseReport report);
}
public interface IConformanceRunner {
    ValueTask<CaseReport> RunAsync(CaseManifest manifest, FixtureMode mode,
        CancellationToken cancellation);
}
```

## `Packaging/PackageContracts.cs`

Final proposed assembly: `Korda.JavaScript.Contracts`. Declaration owner: JS-PACKAGES.

```csharp
using System.Collections.Immutable;
using Korda.JavaScript.IR;
using Korda.JavaScript.Backend;

namespace Korda.JavaScript.Packaging;

public enum PackageEcosystem { NuGet, Npm, GitSource }
public sealed record PackageIdentity(PackageEcosystem Ecosystem, string Name,
    string Version, string Integrity, ContentHash Content);
public sealed record VersionRangeParser(PackageIdentity Package, string RuleSet);
public sealed record VersionRange(PackageEcosystem Ecosystem, string Expression,
    VersionRangeParser Parser, bool IncludePrerelease);
public sealed record PeerRequirement(string Package, VersionRange Versions,
    bool Optional, ImmutableArray<string> ResolutionConditions);
public sealed record BindingPackageManifest(string SchemaVersion, PackageIdentity Facade,
    PackageIdentity NativePackage, ImmutableArray<PeerRequirement> Peers,
    RuntimeAbiVersion RuntimeAbi, IrSchemaVersion IrSchema,
    ImmutableArray<string> Capabilities, ImmutableArray<OutputArtifact> Artifacts,
    ContentHash BindingGraph, ContentHash PublicShape, ContentHash Options);
public enum ReuseMode { DirectDependency, SourcePort, AlgorithmAdaptation, TestAdaptation, DesignReference }
public sealed record SourceReuse(string Id, string Repository, string Revision,
    string Path, string Symbol, string License, ContentHash SourceContent,
    ReuseMode Mode, string LocalOwner, ImmutableArray<string> RequiredChanges,
    ImmutableArray<string> AdaptedTests, ImmutableArray<string> RemainingGaps);
public sealed record ReuseLedger(string SchemaVersion, ImmutableArray<SourceReuse> Entries,
    ImmutableArray<PackageIdentity> Toolchain, ContentHash Content);
public sealed record CompatibilityRequest(BindingPackageManifest Consumer,
    BindingPackageManifest Provider, TargetProfileId Profile,
    ImmutableArray<PackageIdentity> ResolvedNativePackages);
public sealed record CompatibilityResult(bool Compatible,
    ImmutableArray<Diagnostic> Diagnostics, ImmutableArray<PeerRequirement> UnresolvedPeers);
public interface IPackageCompatibilityChecker {
    CompatibilityResult Check(CompatibilityRequest request);
}
```
