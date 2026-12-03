# Conformance, integration and performance contract

Status: proposed **JS-C13 candidate version 0.2.0**, Korda-React-01.
Complete canonical declarations are in
[public-contracts-ecosystem.md](public-contracts-ecosystem.md); domain fixtures
consume that protocol rather than defining a parallel report schema.
The research records bounded evidence; future implementation acceptance requires
maintained product suites. Green document CI, fixture counts and successful React
rendering are not substitutes for language or runtime conformance.

## 1. Separate proof dimensions

| Lane | Oracle / actual execution | What a pass accepts |
| --- | --- | --- |
| Language | Same C# source compiled by pinned .NET and the actual Korda source path | Observable internal C# behavior for the named features |
| BCL | Same member calls/inputs against .NET and the implemented JS BCL member | The specific symbol-level compatibility entry |
| JS import | Generated C# facade/call plan with actual JS/npm runtime | Module, receiver, argument, optionality, callback and ownership behavior |
| JS/TS export | Actual emitted JS plus generated declarations, native consumers and TS6/TS7 strict checks | Honest public boundary and declarations, separately from internal C# support |
| Module | Owned IR/graph/ABI fixtures against the actual module under test | That module's protocol/invariants; not a full compiler |
| React/npm | Compiled public C# authoring against equivalent direct React/JS app | Named interaction/lifecycle/third-party behavior |
| Full Stack | Generated client/codec against managed and Native AOT servers | Wire/transport compatibility and explicit lifecycle paths |
| Tooling | Public build commands, maps, watch, browser/Node and fresh packages | Normal developer workflow for the tested environment |

Each coverage row records four language/library/import/export states independently.
A function can work internally while its raw ref return has no direct JS ABI.
A TS typecheck cannot prove a decimal operation or struct copy. A manually
constructed AST cannot prove that the frontend produced it correctly.

## 2. One maintained harness protocol

JS-VALIDATION owns `tests/JavaScript/Conformance/run.mjs`, the manifest/report
schemas, .NET oracle launcher, Node/browser launchers and comparators. Domain
owners add fixtures only under their allocated `Fixtures/<domain>/` and their
owned unit-test project. They do not fork the runner or silently change controls.

The future product command is:

```bash
node tests/JavaScript/Conformance/run.mjs \
  --suite numerics --configuration Release --require-generated
```

The same flags select foundation, harness, frontend, declarations, locations, decimal, patterns,
exceptions, async, iterators, collections, text, regex, time-globalization,
io-host, math, bcl, portable-il, dynamic, language, ir, lowering,
module-link, dce, js-ast, emitter, incremental, interop, ts-extract, binding-ir,
binding-generator, dom, node, react, react-ecosystem, wire-model, wire-codecs,
client, server, shared, build, vite, debug, packages, integration, performance
and acceptance suites. Round-two owner splits additionally register static-il-import,
type-dispatch, closures-delegates, memory-spans, tasks-cancellation,
metadata-reflection, expression-trees, dynamic-binder, sequence-collections,
hash-collections, ordered-collections, persistent-collections,
concurrent-collections, linq, unicode, encoding, calendar, collation,
regex-parser, regex-engine, binding-projection, react-lowering, npm-conformance,
json-reader, json-writer, wire-materialization and source-maps. The final pinned
Plan packets define each suite's ownership and actual dependency gates.
`--suite all` expands an explicit suite registry; it does not discover arbitrary
scripts and execute them. `--profile Browser|Node|Portable` restricts host lanes.
The runner rejects unknown options, unavailable required tools and empty suites.

`--require-generated` checks provenance for a case claiming compiled/generated
output: source hashes, compiler/component revision, build invocation, manifest and
emitted artifact hashes must connect. Replacing its generated body with handwritten
JS fails. Module fixtures that intentionally start at an IR or type graph declare
that lane; they cannot increment the source-compilation pass count.

The case manifest contains schemaVersion, caseId, capabilityIds, axis, lane,
profile, input files/hashes, compiler/options, upstream provenance, expected
result/error/trace, comparator and required modes. A report contains actual tool
identities, generated artifact hashes, observation, assertion count, status and
reason. Status is pass, fail, skipped_with_reason or environment_blocked; missing
tools and unsupported cases never become pass.

The .NET oracle is independently compiled from the same fixture inputs with
explicit language/runtime settings. Tests of unspecified or implementation-defined
behavior declare the permitted result set/profile instead of treating one runtime
observation as a universal language requirement.

## 3. Observation formats and semantic traps

Use a tagged observation tree rather than JSON's native numeric limitations:

- Int64/UInt64/Int128/BigInteger use exact decimal strings and width tags.
- float/double carry IEEE bit strings; NaN comparison policy is case-specific.
  Include negative zero, infinity, subnormal and rounding boundaries.
- Decimal carries GetBits words when testing representation; wire-text tests use
  their separately declared zero-sign/scale policy.
- Objects use stable observation-local identity tokens, type descriptors and
  field values. Never compare different-process addresses.
- Exceptions include semantic type, relevant parameter/error data and effect
  trace. Localized message wording is checked only by an explicit culture test.
- Async/iteration record start, completion, continuation, cancellation, disposal
  and yield events. A final value alone misses ordering and lifetime failures.

Core counterexamples are mandatory: checked/unchecked overflow and division;
struct copies across assignment/argument/return/boxing; ref aliases and readonly
defensive copies; generic static isolation; named argument evaluation order;
compound receiver/index single evaluation; filters before finally; exceptions
inside filters; lazy enumeration and early disposal; completed-await synchronous
continuation; custom awaiters/builders; callbacks crossing JS and C# twice;
nullable boxing and comparer/NaN behavior; user operator overload identity.

Every pass runs valid/invalid invariant tests at its boundary. Differential
tests run unoptimized and optimized modes with identical inputs. A normal result
plus a wrong thrown exception is a failure. Optimization must not erase a
potentially throwing operation, observable getter or type initializer.

## 4. Upstream tests and source evidence

Each adapted fixture records source repository, immutable commit, exact file/test
method, license, changed harness assertions and platform-specific exclusions.
Roslyn IL snapshots are replaced with executable observations, not mechanically
declared equivalent. Runtime tests with OS/CLR requirements retain an explicit
profile classification. No whole directory counts as an executed upstream suite.

The present local evidence includes actual source-to-IR numeric cases, decimal
and semantic models, Kotlin compiler/KLIB/stdlib/import/export tests, actual
TS Checker and declaration consumers, compiled C# Props, real React/npm behavior,
wire codecs, Native AOT servers, shared business rules and real browser tooling.
Their first-round counts and limits remain in semantic-validation.md,
kotlin-validation.md, npm-validation.md and full-stack-validation.md. The separate
round-two records are [language](language-validation-round2.md),
[BCL](bcl-validation.md), [npm/Props/exports](npm-round2-validation.md),
[Full Stack](full-stack-validation-round2.md) and
[source debugging](toolchain-validation-round2.md). These ledgers separate source
scenarios, inputs, emitted variants, host executions, exact members, attempted
invocations and asserted behavior. A current-provider rebuild is required before
old output can be reused as evidence after a semantic/provider change.

Research model tests are useful design evidence. Product acceptance migrates them
into actual compiled public-path fixtures. It does not relabel a hand-lowered
state machine as a compiler-generated state machine.

## 5. Integration matrix and failure cases

JS-INTEGRATION owns combined fixtures with real modules:

| Scenario | Required observations |
| --- | --- |
| React-free library | .NET/Node results, genuine exports, strict declarations, no React/decimal helper when unused |
| Shared pricing/invoice app | Same C# rules on both targets, generated HTTP client, exact numeric/date/binary codec, managed and Native AOT server |
| Managed DTO materialization | Actual compiled constructors/init/setters/callbacks, duplicate and required phases, managed string identity, nested pull-token errors and ReadCore-versus-direct EH traces; separate full-input and continuation modes |
| Stateful React form and list | Required/init/optional Props, generic items, stable keys, events, refs/effects cleanup, memo/lazy/context/portal, direct React comparison |
| Real Radix and TanStack | Generated bindings, controlled popup/focus, typed query states/cache/select/abort, no object/any fallback |
| Node tool | Actual filesystem/events/Buffer/stream behavior, package conditions and wrong-host rejection |
| SSR/hydration | Server/browser profile builds, escaped markup, compatible data/IDs and zero unexpected hydration diagnostics |
| Library boundary | Two separately compiled semantic modules, generic/inline/dispatch dependencies, TS consumer and incompatible ABI negative |
| Development/deployment | Local build/test/dev/production, map chain, refresh eligibility/state, original-source debugging and fresh package consumers |

Negative scenarios include unsupported imports, missing semantic artifact,
invalid optional write, wrong callback type, unbound TS conditional, invalid
wire member, cancellation before/after response, malformed partial stream,
server-only generated call, source/map exposure, stale worker response, bad cache,
duplicate output ownership and protocol version mismatch.

The operating-system scope is Linux only. Record the actual Linux architecture,
runtime and browser build for each run; Node and browser lanes are distinct.
First-round execution used Linux and one Chromium build. Additional Linux browser
claims require their own evidence. Other operating-system ports are outside the
current work and are not remaining acceptance prerequisites.

## 6. Performance comparison policy

The goal is close performance to equivalently written JS/TS while preserving the
same semantics. Compare the same input, numeric width, checks, copies, callbacks,
React build, npm version, network work and lifecycle. A C# decimal operation is
not comparable to an unchecked JS Number addition. A wrapper that does less
validation or skips disposal is not a valid control.

Measure these independent campaigns:

| Campaign | Required sizes/workloads | Reported quantities |
| --- | --- | --- |
| Compiler | 16/128/1024 source files with deterministic call/type/generic graphs | Frontend/pass/link/print time, peak memory, clean/no-op/edit builds |
| Incremental | Private-body, public-signature, inline-body, generator, reference and codec edits | Invalidated modules/reasons, writes, work/time and clean equivalence |
| Runtime | Arithmetic, decimal, structs, dictionaries/LINQ, exceptions, async/iterators | Result checksum, latency, allocation/retention and helper imports |
| Interop | Direct native call, receiver call, callback registration/removal, Promise adaptation | Adapter call/allocation counts, paired latency and identity |
| React | 100/1000/10000-node initial render and 1%/10% updates, form interactions | Commit time, render count, extra objects, retained memory, interaction latency |
| Payload/startup | Minimal library, React app, full shared app | Raw/minified/gzip/brotli bytes, parse/startup and helper composition |
| Full Stack | Small/large DTO, binary and streaming with matched codecs | Encode/decode/transport overhead, first-item latency, allocation and cleanup |

Use production builds for runtime/browser measurements. Exclude fixture setup
from steady-state timers but report cold initialization separately. Warm comparable
paths equivalently; rotate their execution order. Run two fresh processes with
at least nine paired measured rounds each. Each batch lasts long enough to exceed
timer quantization and includes a consumed checksum so work cannot disappear.
Record all valid samples, median and interval; do not rerun until a desired ranking
appears.

Heap snapshots/profiles and browser GC evidence are diagnostic, not a promise of
no GC. Prefer structural allocation instrumentation for known generated wrappers
and retained-object checks after repeated setup/cleanup. JS engines can optimize
allocations away, so source-level allocation counts and observed heap results are
reported separately.

## 7. Frozen candidate budgets and escalation

These are implementation acceptance budgets, not measured product results:

- Transparent fresh Props, primitive native calls and known handles add **zero
  extra wrapper objects or interpreter dispatch** where the representation is
  lossless and C# identity/boxing/nominal metadata observations do not require a
  wrapper. Compare with the equivalent direct JSX/native call. Normal React
  elements/Props/children allocations remain; a semantically required wrapper is
  measured against an equivalently faithful control, never removed to meet a budget.
- Key-free initializer Props emit one fresh Props object; a reused/mutable source
  requires the documented snapshot. Compare against a direct control doing that
  same snapshot rather than hiding its cost.
- For transparent numeric/native-call and Props construction microbenchmarks,
  the median paired latency ratio must be <= 1.10 in both valid campaigns.
  An interval overlapping the threshold is measurement-unresolved, not a pass.
- End-to-end React/codec/client matched workloads use <= 1.15 median additional
  latency as a candidate gate. External network/server time is separated so it
  cannot conceal client overhead.
- No-op builds write zero unchanged module artifacts and perform zero semantic
  recompilation. Edit invalidation must equal the conservative dependency slice;
  unnecessary whole-program invalidation fails even if the small sample is fast.
- Runtime/package bytes must be attributable to reachable capabilities.
  React-free/decimal-free/import-free fixtures must exclude those dependencies.
  Unexplained growth > 5% versus the frozen previous accepted release requires
  review; the initial product baseline is measured and frozen before optimization.
- Compiler throughput/memory regression > 15% against the same accepted corpus,
  machine and toolchain is a failure until explained and approved as an explicit
  budget change. Initial absolute latency numbers are reported rather than
  fabricated from these research probes.
- Repeated mount/unmount, cancellation and stream disposal must not retain
  per-operation resources. Storage growth must match live semantic state rather
  than operation history.

A budget miss triggers attribution, owner fix or an explicit documented design
revision. It does not authorize dropping C# semantics or changing the control.
The local arithmetic median ratios near 1 and one-run bundle/build numbers do not
accept these product budgets.

## 8. Completion and scope of document CI

JS-LANGUAGE-COVERAGE reconciles every stable C# inventory item and BCL symbol
manifest with fixtures, explicit profile limits and unresolved diagnostics.
JS-ACCEPTANCE requires all selected module/integration/performance gates, complete
coverage records, source/license provenance and package/tooling evidence.

Research completion is narrower: source-backed implementable architecture,
necessary bounded experiments, independent review, a concrete parallel plan and
honest remaining product gates. This study does not implement or accept the
future product.

Design/Plan document CI checks document/graph/schema/reference integrity only.
It must remain path-classified and affected-only. It never installs compiler/npm
products, starts databases or uploads experiment artifacts for this documentation
task. Actual selected checks and self-test results are recorded in Plan's handoff.
