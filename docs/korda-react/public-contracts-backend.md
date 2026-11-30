# Backend and build declarations

Direction: Korda-React-01. Round-three declaration candidate, 0.4.0. C07 and C10 wire schemas are 0.3; C03 remains 0.2 and other protocol schemas retain their independent versions. These backend declaration units are unchanged by the C07 alias amendment.

Read [the compilation and ownership contract](public-contracts.md) first. The
following complete declaration units were compiled together on Linux with C# 15
and warnings as errors. They are normative proposed interface data, not uploaded
experimental algorithms or evidence of product implementation. The same assembly
contains the three declaration documents; no provider object crosses this boundary.

## `Backend/JavaScriptAst.cs`

Final proposed assembly: `Korda.JavaScript.Contracts`. Declaration owner: JS-JS-AST.

```csharp
using System.Collections.Immutable;
using Korda.JavaScript.IR;
using Korda.JavaScript.BindingModel;

namespace Korda.JavaScript.Backend;

public readonly record struct JsNameId(uint Value);
public readonly record struct JsScopeId(uint Value);
public enum ModuleFormat { EsModule, CommonJs, Amd, Umd, Plain }
public sealed record JsNameBinding(JsNameId Id, JsScopeId Scope, string PreferredName,
    SymbolReference? ManagedSymbol, bool Exported, bool MustPreserve);
public sealed record JsProgram(string ModulePath, ModuleFormat Format,
    ImmutableArray<JsNameBinding> Names, ImmutableArray<JsStatement> Statements,
    ContentHash SemanticContent);
public abstract record JsNode(OriginId? Origin);
public abstract record JsExpression(OriginId? Origin) : JsNode(Origin);
public abstract record JsStatement(OriginId? Origin) : JsNode(Origin);
public sealed record JsIdentifier(JsNameId Name, OriginId? Origin) : JsExpression(Origin);
public sealed record JsThis(OriginId? Origin) : JsExpression(Origin);
public sealed record JsSuper(OriginId? Origin) : JsExpression(Origin);
public sealed record JsNull(OriginId? Origin) : JsExpression(Origin);
public sealed record JsBoolean(bool Value, OriginId? Origin) : JsExpression(Origin);
public sealed record JsString(ImmutableArray<ushort> Utf16, OriginId? Origin) : JsExpression(Origin);
public sealed record JsNumber(string Ieee754HexBits, OriginId? Origin) : JsExpression(Origin);
public sealed record JsBigInt(string SignedDecimalDigits, OriginId? Origin) : JsExpression(Origin);
public sealed record JsRegex(NativeUtf16Text Pattern, string Flags, OriginId? Origin) : JsExpression(Origin);
public abstract record JsArrayElement;
public sealed record JsArrayValue(JsExpression Expression, bool Spread) : JsArrayElement;
public sealed record JsArrayHole : JsArrayElement;
public sealed record JsArray(ImmutableArray<JsArrayElement> Elements, OriginId? Origin) : JsExpression(Origin);
public abstract record JsPropertyKey;
public sealed record JsStringKey(NativeUtf16Text Value) : JsPropertyKey;
public sealed record JsComputedKey(JsExpression Value) : JsPropertyKey;
public sealed record JsPrivateKey(JsNameId Name) : JsPropertyKey;
public abstract record JsObjectEntry;
public sealed record JsProperty(JsPropertyKey Key, JsExpression Value) : JsObjectEntry;
public sealed record JsSpreadProperty(JsExpression Value) : JsObjectEntry;
public sealed record JsObject(ImmutableArray<JsObjectEntry> Entries, OriginId? Origin) : JsExpression(Origin);
public sealed record JsMember(JsExpression Receiver, JsPropertyKey Key, bool Optional,
    OriginId? Origin) : JsExpression(Origin);
public sealed record JsArgument(JsExpression Value, bool Spread);
public sealed record JsCall(JsExpression Target, ImmutableArray<JsArgument> Arguments,
    bool Optional, OriginId? Origin) : JsExpression(Origin);
public sealed record JsNew(JsExpression Target, ImmutableArray<JsArgument> Arguments,
    OriginId? Origin) : JsExpression(Origin);
public enum JsUnaryOperator { Plus, Minus, Not, BitwiseNot, TypeOf, Void, Delete }
public enum JsBinaryOperator {
    Add, Subtract, Multiply, Divide, Remainder, Exponent, ShiftLeft, ShiftRight,
    UnsignedShiftRight, BitAnd, BitOr, BitXor, Equal, NotEqual, StrictEqual,
    StrictNotEqual, Less, LessOrEqual, Greater, GreaterOrEqual, In, InstanceOf,
    LogicalAnd, LogicalOr, NullishCoalesce
}
public sealed record JsUnary(JsUnaryOperator Operator, JsExpression Value, OriginId? Origin)
    : JsExpression(Origin);
public sealed record JsBinary(JsBinaryOperator Operator, JsExpression Left,
    JsExpression Right, OriginId? Origin) : JsExpression(Origin);
public enum JsAssignmentOperator { Assign, Add, Subtract, Multiply, Divide,
    Remainder, Exponent, And, Or, Xor, ShiftLeft, ShiftRight, UnsignedShiftRight,
    LogicalAnd, LogicalOr, Nullish }
public sealed record JsAssignment(JsAssignmentOperator Operator, JsExpression Target,
    JsExpression Value, OriginId? Origin) : JsExpression(Origin);
public sealed record JsUpdate(JsExpression Target, bool Increment, bool Prefix,
    OriginId? Origin) : JsExpression(Origin);
public sealed record JsConditional(JsExpression Test, JsExpression WhenTrue,
    JsExpression WhenFalse, OriginId? Origin) : JsExpression(Origin);
public sealed record JsSequence(ImmutableArray<JsExpression> Expressions,
    OriginId? Origin) : JsExpression(Origin);
public sealed record JsAwait(JsExpression Value, OriginId? Origin) : JsExpression(Origin);
public sealed record JsYield(JsExpression? Value, bool Delegate, OriginId? Origin) : JsExpression(Origin);
public sealed record JsParameter(JsNameId Name, JsExpression? Default, bool Rest);
public sealed record JsFunction(JsNameId? Name, ImmutableArray<JsParameter> Parameters,
    JsBlock Body, bool Async, bool Generator, bool Arrow, OriginId? Origin) : JsExpression(Origin);
public sealed record JsDynamicImport(JsExpression Specifier, JsExpression? Options,
    OriginId? Origin) : JsExpression(Origin);
public sealed record JsImportMeta(OriginId? Origin) : JsExpression(Origin);
public sealed record JsTemplate(ImmutableArray<NativeUtf16Text> RawSegments,
    ImmutableArray<JsExpression> Values, JsExpression? Tag, OriginId? Origin) : JsExpression(Origin);

public sealed record JsBlock(ImmutableArray<JsStatement> Statements, OriginId? Origin) : JsStatement(Origin);
public sealed record JsEmpty(OriginId? Origin) : JsStatement(Origin);
public sealed record JsExpressionStatement(JsExpression Expression, OriginId? Origin) : JsStatement(Origin);
public enum JsVariableKind { Const, Let, Var }
public sealed record JsVariable(JsNameId Name, JsExpression? Initializer);
public sealed record JsVariableStatement(JsVariableKind Kind, ImmutableArray<JsVariable> Variables,
    OriginId? Origin) : JsStatement(Origin);
public sealed record JsFunctionDeclaration(JsNameId Name, ImmutableArray<JsParameter> Parameters,
    JsBlock Body, bool Async, bool Generator, OriginId? Origin) : JsStatement(Origin);
public sealed record JsIf(JsExpression Test, JsStatement Then, JsStatement? Else,
    OriginId? Origin) : JsStatement(Origin);
public sealed record JsWhile(JsExpression Test, JsStatement Body, bool DoWhile,
    OriginId? Origin) : JsStatement(Origin);
public sealed record JsFor(JsVariableStatement? Declarations, JsExpression? Initializer,
    JsExpression? Test, JsExpression? Update, JsStatement Body, OriginId? Origin) : JsStatement(Origin);
public sealed record JsForOf(JsVariableKind Kind, JsNameId Variable, JsExpression Iterable,
    JsStatement Body, bool Async, OriginId? Origin) : JsStatement(Origin);
public sealed record JsSwitchCase(JsExpression? Test, ImmutableArray<JsStatement> Statements);
public sealed record JsSwitch(JsExpression Value, ImmutableArray<JsSwitchCase> Cases,
    OriginId? Origin) : JsStatement(Origin);
public sealed record JsReturn(JsExpression? Value, OriginId? Origin) : JsStatement(Origin);
public sealed record JsThrow(JsExpression Value, OriginId? Origin) : JsStatement(Origin);
public sealed record JsBreak(JsNameId? Label, OriginId? Origin) : JsStatement(Origin);
public sealed record JsContinue(JsNameId? Label, OriginId? Origin) : JsStatement(Origin);
public sealed record JsLabeled(JsNameId Label, JsStatement Statement, OriginId? Origin) : JsStatement(Origin);
public sealed record JsTry(JsBlock Body, JsNameId? CatchVariable, JsBlock? Catch,
    JsBlock? Finally, OriginId? Origin) : JsStatement(Origin);
public sealed record JsDebugger(OriginId? Origin) : JsStatement(Origin);
public enum JsClassMemberKind { Constructor, Method, Get, Set, Field, StaticBlock }
public sealed record JsClassMember(JsClassMemberKind Kind, JsPropertyKey? Key,
    bool Static, bool Async, bool Generator, ImmutableArray<JsParameter> Parameters,
    JsBlock? Body, JsExpression? Initializer, OriginId? Origin);
public sealed record JsClass(JsNameId Name, JsExpression? Extends,
    ImmutableArray<JsClassMember> Members, OriginId? Origin) : JsStatement(Origin);
public enum JsImportBindingKind { Named, Default, Namespace }
public sealed record JsImportBinding(JsImportBindingKind Kind, NativeUtf16Text? Imported, JsNameId Local);
public sealed record JsImportAttribute(NativeUtf16Text Key, NativeUtf16Text Value);
public sealed record JsImport(NativeUtf16Text Specifier, ImmutableArray<JsImportBinding> Bindings,
    ImmutableArray<JsImportAttribute> Attributes, OriginId? Origin) : JsStatement(Origin);
public sealed record JsExportBinding(JsNameId Local, NativeUtf16Text Exported);
public sealed record JsExport(ImmutableArray<JsExportBinding> Bindings,
    OriginId? Origin) : JsStatement(Origin);
public sealed record JsReExportBinding(NativeUtf16Text Imported, NativeUtf16Text Exported);
public sealed record JsReExport(NativeUtf16Text From, ImmutableArray<JsReExportBinding> Bindings,
    bool ExportAll, NativeUtf16Text? NamespaceExport, ImmutableArray<JsImportAttribute> Attributes,
    OriginId? Origin) : JsStatement(Origin);
public sealed record JsExportDefault(JsExpression Value, OriginId? Origin) : JsStatement(Origin);

public abstract record DeclarationNode(string Name, OriginId? Origin);
public sealed record TypeAliasDeclaration(string Name, ImmutableArray<BindingTypeId> Parameters,
    BindingTypeId Value, OriginId? Origin) : DeclarationNode(Name, Origin);
public sealed record InterfaceDeclaration(string Name, ImmutableArray<BindingTypeId> Parameters,
    ImmutableArray<BindingTypeId> Bases, BindingShape Shape, OriginId? Origin) : DeclarationNode(Name, Origin);
public sealed record ClassDeclaration(string Name, ImmutableArray<BindingTypeId> Parameters,
    BindingTypeId? Base, ImmutableArray<BindingTypeId> Interfaces, BindingShape Instance,
    BindingShape Static, bool Abstract, OriginId? Origin) : DeclarationNode(Name, Origin);
public sealed record FunctionDeclaration(string Name, ImmutableArray<BindingSignatureId> Overloads,
    OriginId? Origin) : DeclarationNode(Name, Origin);
public sealed record ValueDeclaration(string Name, BindingTypeId Type, bool Readonly,
    OriginId? Origin) : DeclarationNode(Name, Origin);
public sealed record NamespaceDeclaration(string Name, ImmutableArray<DeclarationNode> Members,
    OriginId? Origin) : DeclarationNode(Name, Origin);
public sealed record DeclarationImport(NativeUtf16Text Module, NativeUtf16Text ExportedName,
    string LocalName, bool TypeOnly);
public sealed record DeclarationProgram(string ModulePath, BindingGraph Types,
    ImmutableArray<DeclarationImport> Imports, ImmutableArray<DeclarationNode> Declarations,
    ImmutableArray<NativeUtf16Text> ExportedNames, ContentHash PublicAbiHash);
```

## `Backend/BackendContracts.cs`

Final proposed assembly: `Korda.JavaScript.Contracts`. Declaration owner: JS-EMITTER. JS-MODULE-LINK and JS-INCREMENTAL consume and review this declaration.

```csharp
using System.Collections.Immutable;
using Korda.JavaScript.IR;
using Korda.JavaScript.Interop;
using Korda.JavaScript.Portability;

namespace Korda.JavaScript.Backend;

public enum ArtifactKind { JavaScript, Declaration, SourceMap, Metadata, Asset, Manifest }
public sealed record OutputArtifact(string RelativePath, ArtifactKind Kind,
    ContentHash Content, long ByteLength, string MediaType);
public sealed record ArtifactManifest(string SchemaVersion, string GenerationId,
    ModuleIdentity Module, TargetProfileId Profile, ContentHash ResolvedProfile, RuntimeAbiVersion RuntimeAbi,
    ImmutableArray<OutputArtifact> Outputs, ImmutableArray<ModuleIdentity> Dependencies,
    ContentHash PublicAbi, ContentHash ManifestHash);
public sealed record ArtifactContent(OutputArtifact Artifact, ImmutableArray<byte> Bytes);
public sealed record ToolIdentity(string Name, string Version, ContentHash Content,
    string Integrity, string AdapterVersion);
public sealed record ProtocolVersion(uint Major, uint Minor);
public sealed record WorkerHello(ProtocolVersion Protocol, ToolIdentity Tool,
    string AstSchema, ImmutableArray<string> Features, int MaximumFrameBytes);
public sealed record WorkerRequestHeader(string RequestId, ProtocolVersion Protocol,
    string GenerationId, TargetProfileId Profile, ContentHash InputHash);
public enum SourceMapMode { None, External, Inline }
public sealed record EmitOptions(bool Minify, bool PreserveNames, bool Development,
    SourceMapMode Maps, bool IncludeSourcesContent, string EcmaScriptTarget,
    SourceExposurePolicy SourceExposure);
public sealed record SourceMapInput(SourceFile File, ImmutableArray<byte> AllowedUtf8Content);
public sealed record EmissionUnit(ModuleIdentity Identity,
    ImmutableArray<JsProgram> Programs, ImmutableArray<DeclarationProgram> Declarations,
    OriginTable Origins, ImmutableArray<SourceMapInput> Sources);
public sealed record EmissionRequest(WorkerRequestHeader Header,
    ImmutableArray<EmissionUnit> Units, EmitOptions Options);
public sealed record EmissionResult(string RequestId, bool Cancelled,
    ImmutableArray<ArtifactContent> Artifacts, ImmutableArray<Diagnostic> Diagnostics,
    ToolIdentity Printer, ContentHash InputHash);
public interface IJavaScriptEmitter {
    ValueTask<WorkerHello> StartAsync(CancellationToken cancellation);
    ValueTask<EmissionResult> EmitAsync(EmissionRequest request, CancellationToken cancellation);
}
public sealed record AstLoweringRequest(VerifiedModule Module,
    ImmutableArray<ControlFlowPlan> ControlFlow, PublicAbiModel PublicAbi,
    ModuleFormat Format, EmitOptions Options);
public sealed record AstLoweringResult(ImmutableArray<JsProgram> Programs,
    ImmutableArray<DeclarationProgram> Declarations, ImmutableArray<Diagnostic> Diagnostics);
public interface IJavaScriptAstLowerer {
    AstLoweringResult Lower(AstLoweringRequest request, CancellationToken cancellation);
}
public enum RootKind { EntryPoint, PublicExport, Reflection, Callback, SideEffect, Codec, TypeInitializer }
public sealed record LinkRoot(SymbolReference Symbol, RootKind Kind, QualifiedOrigin Origin);
public sealed record LinkRequest(ImmutableArray<VerifiedModule> Modules,
    ImmutableArray<LinkRoot> Roots, TargetProfileId Profile, RuntimeAbiVersion Abi,
    ImmutableArray<NativeCapability> Capabilities, bool Optimize);
public sealed record ReachabilityReason(SymbolReference Reached, SymbolReference? From,
    DependencyKind Kind, QualifiedOrigin Origin);
public sealed record LinkResult(ImmutableArray<VerifiedModule> Modules,
    ImmutableArray<ReachabilityReason> Reachability, ImmutableArray<Diagnostic> Diagnostics,
    ContentHash LinkHash);
public interface IModuleLinker {
    LinkResult Link(LinkRequest request, CancellationToken cancellation);
}
public enum CacheArtifactKind { BoundModule, LoweredModule, LinkedModule, Ast, EmittedArtifacts }
public sealed record PassFingerprint(PassId Pass, string Version, ContentHash Implementation);
public sealed record DependencyFingerprint(SymbolReference Symbol, DependencyKind Kind,
    ContentHash ObservedContent);
public sealed record CacheFingerprint(ContentHash Sources, ContentHash References,
    ContentHash Options, ContentHash Profile, ContentHash Roots, ContentHash Origins,
    ContentHash BindingGraph, ContentHash PublicAbi,
    ImmutableArray<PassFingerprint> Passes, ImmutableArray<ToolIdentity> Providers,
    ImmutableArray<DependencyFingerprint> Dependencies);
public sealed record SemanticCacheKey(CacheArtifactKind Kind, ModuleIdentity Module,
    CacheFingerprint Fingerprint, IrSchemaVersion IrSchema, RuntimeAbiVersion RuntimeAbi);
public sealed record CacheEntry(SemanticCacheKey Key, ContentHash Payload,
    SemanticDependencyTable Dependencies, ImmutableArray<OutputArtifact> Artifacts,
    string WriterVersion, bool Complete);
public sealed record CacheLookup(CacheEntry? Entry, ImmutableArray<Diagnostic> Diagnostics);
public interface ISemanticArtifactCache {
    ValueTask<CacheLookup> TryReadAsync(SemanticCacheKey key, CancellationToken cancellation);
    ValueTask PublishAsync(CacheEntry entry, ReadOnlyMemory<byte> payload,
        CancellationToken cancellation);
}
public sealed record DependencyChange(SymbolReference Symbol, DependencyKind Kind,
    ContentHash Before, ContentHash After);
public sealed record InvalidationReason(SymbolReference Consumer, DependencyChange Change,
    ImmutableArray<SymbolReference> DependencyPath);
public sealed record InvalidationResult(ImmutableArray<ModuleIdentity> DirtyModules,
    ImmutableArray<InvalidationReason> Reasons);
public interface IInvalidationPlanner {
    InvalidationResult Plan(ImmutableArray<CacheEntry> previous,
        ImmutableArray<DependencyChange> changes);
}
```

## `Build/BuildContracts.cs`

Final proposed assembly: `Korda.JavaScript.Contracts`. Declaration owner: JS-BUILD. JS-VITE and JS-DEBUG consume and review this declaration.

```csharp
using System.Collections.Immutable;
using Korda.JavaScript.IR;
using Korda.JavaScript.Frontend;
using Korda.JavaScript.Backend;
using Korda.JavaScript.Interop;
using Korda.JavaScript.Portability;

namespace Korda.JavaScript.Build;

public sealed record ProjectInput(string ProjectKey, string CanonicalProjectPath,
    ImmutableArray<SourceInput> Sources, ImmutableArray<ReferenceInput> References,
    ImmutableArray<GeneratorInput> Generators,
    ImmutableSortedDictionary<string,string> EvaluatedProperties,
    ImmutableArray<ContentHash> BindingManifests, ContentHash NpmLock,
    ContentHash SnapshotHash);
public enum BuildConfiguration { Debug, Release }
public sealed record BuildDestination(string CanonicalOutputRoot, string GenerationId,
    string OwnershipKey);
public sealed record BuildRequest(string RequestId, ProjectInput Snapshot,
    EnvironmentProfile Environment, TargetProfileId Profile,
    CompilationSettings Compilation, BuildConfiguration Configuration,
    ImmutableArray<LinkRoot> Roots, SourceExposurePolicy Exposure,
    EmitOptions Emission, BuildDestination Destination);
public sealed record BuildTiming(string Stage, TimeSpan Duration);
public sealed record CacheCounters(int Hits, int Misses, int Invalidated, int Rebuilt);
public sealed record BuildResult(string RequestId, bool Success, bool Cancelled,
    ArtifactManifest? Manifest, ImmutableArray<Diagnostic> Diagnostics,
    ImmutableArray<ModuleIdentity> ChangedModules,
    ImmutableArray<InvalidationReason> Invalidations,
    ImmutableArray<BuildTiming> Timings, CacheCounters Cache);
public sealed record WatchRequest(BuildRequest Initial, TimeSpan Debounce,
    ImmutableArray<string> WatchProjectRoots);
public abstract record BuildEvent(string RequestId, long Sequence);
public sealed record BuildStarted(string RequestId, long Sequence, ContentHash Snapshot)
    : BuildEvent(RequestId, Sequence);
public sealed record BuildDiagnostic(string RequestId, long Sequence, Diagnostic Diagnostic)
    : BuildEvent(RequestId, Sequence);
public sealed record BuildCompleted(string RequestId, long Sequence, BuildResult Result)
    : BuildEvent(RequestId, Sequence);
public sealed record BuildSuperseded(string RequestId, long Sequence, string NewRequestId)
    : BuildEvent(RequestId, Sequence);
public interface IJavaScriptBuildService {
    ValueTask<BuildResult> BuildAsync(BuildRequest request, CancellationToken cancellation);
    IAsyncEnumerable<BuildEvent> WatchAsync(WatchRequest request, CancellationToken cancellation);
}
public enum RefreshEligibility { PreserveState, ResetComponent, FullReload }
public sealed record RefreshBoundary(SymbolReference Component, string ModulePath,
    string HookSignature, RefreshEligibility Eligibility, string Reason);
public sealed record DevelopmentUpdate(string GenerationId, ContentHash Manifest,
    ImmutableArray<string> ChangedModules, ImmutableArray<RefreshBoundary> Boundaries,
    bool FullReload, ImmutableArray<Diagnostic> Diagnostics);
public interface IDevelopmentArtifactSource {
    ValueTask<ArtifactContent?> ReadAsync(string generationId, string relativePath,
        CancellationToken cancellation);
    IAsyncEnumerable<DevelopmentUpdate> UpdatesAsync(CancellationToken cancellation);
}
public sealed record DebugLocation(string GeneratedFile, int GeneratedLine,
    int GeneratedColumn, SourceSpan Original, OriginId Origin);
public enum DebugVariableKind { Local, Parameter, This, Captured, Hoisted }
public abstract record DebugStorage;
public sealed record DebugGeneratedName(string Name) : DebugStorage;
public sealed record DebugFieldStorage(DebugStorage Target, string FieldName) : DebugStorage;
public sealed record DebugElementStorage(DebugStorage Target, int Index) : DebugStorage;
public sealed record DebugConstantStorage(ConstantValue Value) : DebugStorage;
public sealed record DebugUnavailableStorage(string Reason) : DebugStorage;
public sealed record DebugGeneratedRange(string GeneratedFile, int StartLine,
    int StartColumn, int EndLine, int EndColumn);
public sealed record DebugVariable(DebugVariableKind Kind, LocalId? Local,
    int? ParameterOrdinal, string SourceName, TypeId Type, DebugStorage Storage,
    ImmutableArray<SourceSpan> SourceScopes, ImmutableArray<DebugGeneratedRange> LiveRanges);
public sealed record DebugScope(MethodReference Method, ImmutableArray<DebugVariable> Variables,
    ImmutableArray<DebugLocation> Locations);
public sealed record DebugManifest(ModuleIdentity Module, ContentHash Artifact, RuntimeAbiVersion Abi,
    ImmutableArray<DebugScope> Scopes, OriginTable Origins);
```
