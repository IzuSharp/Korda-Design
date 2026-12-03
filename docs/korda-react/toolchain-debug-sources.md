# Versioned debugger recovery: upstream sources and evidence boundaries

Status: inspected upstream algorithms plus actual Linux Chromium controls for
TG-R3-10. No V8 implementation is copied into the product and no engine patch is
claimed. Execution evidence is in
[toolchain-validation-round3.md §12](toolchain-validation-round3.md#12-tg-r3-10-versioned-late-attach-recovery-without-reload);
the bounded adapter algorithm is in
[toolchain.md §9.6](toolchain.md#96-versioned-late-attach-recovery).

## Exact upstream identity

The actual CDP Browser.getVersion response reports HeadlessChrome/158.0.8127.0,
revision `df5c5abe6527926adf7ebf8540a8e6a0f9df7945`, protocol 1.3 and V8 15.8.62.
Retrieve [Chromium DEPS at that revision][chromium-deps]: its v8_revision selects
`50e276f4a8110c6458b7a8db41bd0ab91298741d`. The retrieved DEPS file has SHA-256
`17ae29665b32b69d29bbcfa07596532cc4af3d6dde636d0849a473f6a2facb13`.
[The selected V8 version header][v8-version] declares major 15, minor 8, build 62,
patch 0 and a non-candidate release. That header's hash is
`29112552527ff76065ff4faab03e0a21ce20c033203729742031dbf5ccb689eb`.
This connects the reported browser revision to pinned official source. It does
not independently rebuild or attest the distributed Chromium binary.

Sixteen pinned V8 files are retained with URL, complete-file hash and byte count
in the local source receipt
`ca3f9d90a33420a288a0219eba5076d9540b06746bec99cc57ec722903b0f0fa`.
Inspection concentrates on the symbols below; a complete-file hash is not a claim
that every function in that file has been audited or executed. V8 source carries
its BSD-style license notice. The separate official
[Sparkplug explanation](https://v8.dev/blog/sparkplug) supplies background on
baseline compilation and interpreter-compatible frames, not a diagnosis of this
specific build.

## Inspected call paths

| Source at the selected V8 pin | Inspected symbols | Supported conclusion |
| --- | --- | --- |
| [Inspector debugger adapter][inspector-debugger] and [debug interface][debug-interface] | V8DebuggerAgentImpl::setBreakpointOnFunctionCall, SetFunctionBreakpoint | The inspector resolves an actual remote JS function and forwards its SharedFunctionInfo to the debug implementation. A breakpoint on a builtin and one on an ordinary user function need not take the same preparation path |
| [Debug implementation][v8-debug] | CanBreakAtEntry, SetBreakpointForFunction, PrepareFunctionForDebugExecution | Native/API functions can use the entry-break path. Its preparation deoptimizes globally and discards all baseline code; the ordinary source path deoptimizes the selected shared function. The prepared flag can short-circuit repeated preparation |
| [Debug implementation][v8-debug] and [heap iterator][v8-heap] | DiscardBaselineCode, DiscardAllBaselineCode, HeapObjectIterator | The targeted path flushes the selected shared metadata and walks heap JSFunction objects to update matching baseline functions. The global path updates all baseline functions and flushes shared baseline metadata. The iterator makes the heap iterable before walking spaces |
| [Inspector heap adapter][inspector-heap] and [debug interface][debug-interface] | collectGarbage, GCTask::Run, ForceGarbageCollection | The request posts a non-nestable foreground task. That task collects with no embedder heap pointers, ultimately calls LowMemoryNotification and sends success afterward. This is an actual GC operation, not a breakpoint-only cache refresh |
| [Function state][js-function-inl] and [collection processing][mark-compact] | NeedsResetDueToFlushedBaselineCode, ResetIfCodeFlushed, ProcessFlushedJSFunctions | The engine has explicit checks and reset paths for a function whose attached baseline code outlives shared baseline metadata. Their applicability depends on the actual code-flush mode and live objects; the recovery experiment does not prove which reset branch ran |
| [Marking visitor][marking-visitor] | VisitJSDispatchTableEntry, VisitJSFunction, ShouldFlushBaselineCode | Code references, dispatch handles and function liveness participate in collection. Keeping one unrelated marker alive is insufficient evidence about all callable objects or weak associations |
| [Baseline batch compiler][baseline-batch] and [flags][v8-flags] | BaselineCompilerTask::Install, concurrent_sparkplug, baseline_batch_compilation, always_sparkplug | Background-generated code is rechecked on the main thread before installation. A background race cannot be asserted solely because Sparkplug is involved. The explicit no-concurrent/no-batch controls still miss in the installed artifact |

The selected debug.cc hash is
`3aa57f81f9bf2e2e4e4404508278ffc45608774c9f6673926fe30a2cc0ca1619`;
the inspector heap adapter is
`bf1263240633724bb5d030412ec66b715db3233656de21334c9659792af6a1eb`.
These exact algorithms explain why a temporary builtin breakpoint is a useful
control and why awaiting GC completion differs from sleeping. They do not prove
that the whole target heap was in one particular code state when the missed pause
occurred.

## Facts, discriminating controls and remaining hypothesis

The installed artifact misses after warming under normal flags, while a
post-binding GC or temporary Math.max function breakpoint restores actual C#
pauses. Three repetitions each of delay, no-op protocol traffic and extra entry
calls do not restore them. Direct known-location binding rules out a dependence
on the broad possible-location query in this fixture. Disabling concurrent
baseline compilation or batching also does not restore them.

An independently extracted ordinary Core body reproduces the miss and both
recoveries under normal flags, using a small JS runtime substitute. Retaining
every actual run closure in that substitute makes source pauses work before the
recovery. A different handwritten reduction reproduces only under the explicit
forced-Sparkplug profile when GC occurs before attachment; collecting again after
binding restores it. Default-flag controls for that handwritten source still
pause. Source shape, tier state, closure liveness and operation order therefore
remain part of the experiment definition.

An interaction between baseline-code state, closure liveness and debugger
preparation is a supported investigation direction. A stale dispatch entry or a
missed function update is a hypothesis. No instrumented V8 build, internal
dispatch-table observation or verified upstream fix is present in this evidence.
Do not promote that hypothesis to an established engine defect, and do not change
compiler semantics on its basis.

The recovery keeps only the tested strong identities and observable values.
It can still affect weak-reference reachability, finalizer scheduling, internal
caches, memory use, latency and subsequent tiering. A WeakMap check whose key is
also strongly held does not prove behavior for an otherwise unreachable key.
The product adapter must expose the operation as an explicit, versioned debug
action and require a later actual source pause before reporting confirmation.

[chromium-deps]: https://chromium.googlesource.com/chromium/src/+/df5c5abe6527926adf7ebf8540a8e6a0f9df7945/DEPS
[v8-version]: https://chromium.googlesource.com/v8/v8/+/50e276f4a8110c6458b7a8db41bd0ab91298741d/include/v8-version.h
[v8-debug]: https://chromium.googlesource.com/v8/v8/+/50e276f4a8110c6458b7a8db41bd0ab91298741d/src/debug/debug.cc
[inspector-debugger]: https://chromium.googlesource.com/v8/v8/+/50e276f4a8110c6458b7a8db41bd0ab91298741d/src/inspector/v8-debugger-agent-impl.cc
[debug-interface]: https://chromium.googlesource.com/v8/v8/+/50e276f4a8110c6458b7a8db41bd0ab91298741d/src/debug/debug-interface.cc
[inspector-heap]: https://chromium.googlesource.com/v8/v8/+/50e276f4a8110c6458b7a8db41bd0ab91298741d/src/inspector/v8-heap-profiler-agent-impl.cc
[v8-heap]: https://chromium.googlesource.com/v8/v8/+/50e276f4a8110c6458b7a8db41bd0ab91298741d/src/heap/heap.cc
[js-function-inl]: https://chromium.googlesource.com/v8/v8/+/50e276f4a8110c6458b7a8db41bd0ab91298741d/src/objects/js-function-inl.h
[mark-compact]: https://chromium.googlesource.com/v8/v8/+/50e276f4a8110c6458b7a8db41bd0ab91298741d/src/heap/mark-compact.cc
[marking-visitor]: https://chromium.googlesource.com/v8/v8/+/50e276f4a8110c6458b7a8db41bd0ab91298741d/src/heap/marking-visitor-inl.h
[baseline-batch]: https://chromium.googlesource.com/v8/v8/+/50e276f4a8110c6458b7a8db41bd0ab91298741d/src/baseline/baseline-batch-compiler.cc
[v8-flags]: https://chromium.googlesource.com/v8/v8/+/50e276f4a8110c6458b7a8db41bd0ab91298741d/src/flags/flag-definitions.h
