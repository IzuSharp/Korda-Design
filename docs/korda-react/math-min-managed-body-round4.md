# Original CoreLib Math.Min: selecting an official managed body

The exact installed CoreLib `Math.Min(Int32, Int32)` now runs as an original managed body through the actual Producer, independent Verifier, Consumer and generated JavaScript route. A new nine-input CLR reference and both generated leaf formats pass; the unchanged fourteen-input buffered Read caller also passes both generated formats. Each experimental stage passes its first actual invocation, and complete source, physical admission, publication and behavior evidence has been independently reviewed and joined. This result replaces one finite helper mapping with the original official body; the required next research direction is automatic BCL batches by shared mechanism, described in §12.

## 1. The finite change and its authority

The previous original buffered ReadAsync component called the exact Math member through a finite runtime mapping. This successor selects that same physical method for normal managed-body import. The business PE remains unchanged, and the ordinary Read state machine still chooses the arguments, consumes the result, updates its retained window and completes through its own branches and catch.

The finite profile is `math-min-managed-01`, private bundle/proof suffix `12-math-min-managed`, and request scope `math-min-managed-generated-next-01`. Public C03 0.2, Contracts 0.4.0 and the explicit typed-identity codec are unchanged. The actual admitted component retains the original constructor, Memory ReadAsync, DisposeAsync and CanRead roots and adds the exact Math root. Its five roots and nine original bodies span 754 IL bytes and 274 instructions in two physical modules. Independent admission confirms 114 TypeIds, 35 fields, 48 methods, 875 expressions, 282 statements, 731 origins, 36 CFG entries and 1,517 dependencies. Twelve value families, 26 reference policies and four class-field address captures remain in the finite component. Static C03 copy requirements remain 28 loads, 53 stores and four explicit copies; these are not dynamic copy counts.

| Authority | Exact identity |
| --- | --- |
| Installed framework assembly | `System.Private.CoreLib, Version=11.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e` |
| Module | `System.Private.CoreLib.dll` |
| PE bytes / SHA-256 | 17,857,832 / `44c059630500c14dff53fea4d8f9fa7b52bc4a2311787ec04d9ec631cfdf1974` |
| MVID | `c12b3b25-0721-492f-92ae-ae6f3dce20c4` |
| Owner | nongeneric `System.Math`, TypeDef `0200006b` |
| Selected member | public static `Int32 Min(Int32, Int32)`, MethodDef `060005dd` |
| Raw signature | `0002080808` |
| Method attributes / implementation flags | `0x0096` / `0` |
| Param rows | `08000a9e` and `08000a9f`, sequence 1/2, flags 0; no optional/default metadata |
| Original business PE | SHA-256 `c55e88525dc6cdcc106fa05f28cafbaf72e4e43bec8aafe90effcfa7ac2ad43e`; MVID `2cb24410-f19a-4757-96e4-2ba8601bb8d3` |
| Public Contracts DLL | SHA-256 `7d0009720220cb14860aa0a53a1a05526918bbe2c54676f18d4f6f9602be64bc` |

Complete physical identity is required. A matching name, matching overload count, equal raw IL, a diagnostic name or a digest without the underlying exact identity is insufficient. The unselected Int64 and native-integer overloads do not acquire permission merely because a small instruction sequence might coincide.

## 2. Official source correspondence and preserved transfer history

The retained official source is [System/Math.cs at the fixed dotnet/runtime commit](https://github.com/dotnet/runtime/blob/deae2e32bf0e018e09d64597b7c59b62b73bb3ce/src/libraries/System.Private.CoreLib/src/System/Math.cs).

| Source item | Fixed value |
| --- | --- |
| Repository / commit | `dotnet/runtime` / `deae2e32bf0e018e09d64597b7c59b62b73bb3ce` |
| Path | `src/libraries/System.Private.CoreLib/src/System/Math.cs` |
| Git blob | `2e7340a1c4a7d99b86cf76a765c156c320ecc95c` |
| Retained UTF-8 bytes / SHA-256 | 59,559 / `8e5f665f900788f11907c536e924b07ec169e6c57c4fc960e6c5ee88bb4c4819` |
| Source receipt SHA-256 | `870903dcdd5ad77229e3d96162ba8116258bc2909cb9d460e60a72d903ee0cad` |
| Source mapping receipt SHA-256 | `661e8cc52c1ef7f51579c647fedfd6759b34d586d028aabf11efd2523338f659` |

The selected overload is:

```csharp
[Intrinsic]
[NonVersionable]
public static int Min(int val1, int val2)
{
    return (val1 <= val2) ? val1 : val2;
}
```

The installed CoreLib remains the binary authority. The statement corresponds to the physical signed comparison and two returns below; the retained source does not prove a reproducible build of that installed binary. The source attributes also do not establish whether a particular CLR invocation was inlined, intrinsified or entered as a separately observable native body.

The first source transfer had one additional terminal newline: 59,560 bytes, SHA-256 `54f086eb8da7fdc3d4b76234184292da049e766d587a25e35ee9d5086c419005`. That original transfer is preserved. Removing only the extra newline produced the exact Git blob and the 59,559-byte source above. This is a recorded transfer correction, not an upstream source edit. The preceding leaf preparation correctly recorded that a Math.cs copy was absent at that earlier stage; its historical text is retained.

## 3. The complete physical body

The original RVA is 8,696,672; its header begins at file offset 8,631,136. The tiny header byte is `22`, with implicit MaxStack 8 and no InitLocals. There are no locals, exception clauses, outgoing calls or Math type initializer. The actual stack peak is two values. The raw IL is `02033102032a022a`, eight bytes with SHA-256 `ca1b05b9933583ccdd296f2d398d41e4ef980b6f57f88f4ed0311c8f74860b31`.

| IL offset | Original instruction | Stack and transfer meaning |
| ---: | --- | --- |
| 0 | `ldarg.0` | Push the first Int32 parameter. |
| 1 | `ldarg.1` | Push the second Int32 parameter. |
| 2 | `ble.s 6` | Pop right then left; branch to 6 when signed left is less than or equal to signed right. Both successors have an empty evaluation stack. |
| 4 | `ldarg.1` | On the false edge, push the second parameter. |
| 5 | `ret` | Return that typed Int32 value. |
| 6 | `ldarg.0` | On the true edge, push the first parameter. |
| 7 | `ret` | Return that typed Int32 value. |

This selection needs signed Int32 ordering, the exact true target 6 and false fallthrough 4, both parameter lineages, and both typed returns. It does not use subtraction to decide order, so the opposite extrema need no overflowing arithmetic. Equal input values verify the result scalar but cannot reveal which of two equal scalar arguments was returned. The physical branch and later independent projection, rather than equality output alone, establish the original operand selection.

The existing Read MoveNext MethodDef `060000fa` contains the original `call` at IL offset **250**. Its MemberRef is `0a000142`, named `[System.Runtime]System.Math::Min` with raw signature `0002080808` and no generic arguments. The fixed System.Runtime facade's ExportedType `2700016b` forwards Math to System.Private.CoreLib. The resolved target is the exact `060005dd` member above. This existing call site and the new direct root must identify one shared physical method, rather than creating a second synthetic implementation.

## 4. Selected managed permission and ordinary import

The independently reviewed Producer has a separate selected-managed-body permission. It resolves the fixed CoreLib owner and MethodDef, checks the complete assembly/module/PE/MVID identity, exact typed signature and header, entire IL, no-locals/no-EH/no-outgoing-call shape and no-cctor owner. This permission determines which framework body may enter the normal importer; it does not calculate a Min result or manufacture a public body.

The permission remains distinct from a runtime mapping and from a bodyless declaration or interface slot. Once selected, the method enters the existing pending-method queue and ordinary BodyBuilder. The existing physical IL decoder, parameter and return projection, stack handling and public expression/statement construction remain responsible for its body. Unselected CoreLib bodies remain outside this finite profile. The independently implemented Verifier reconstructs that same authority and complete physical projection without importing or running Producer code; the actual independent admission review confirms the resulting public graph.

Exact CoreLib root resolution also matters. The original business MemberRef resolves through the process's shared CoreLib. The direct root resolves its explicit file only after requested and loaded assembly identities, both PE hashes and the loaded MVID agree. The same actual CoreLib module consequently supplies both routes. The request already registers files mentioned by Roots, so it does not add a duplicate CoreLib entry to Assemblies. The direct selected root requires all physical selectors; the legacy unpinned static-root branch cannot select this permission.

Selected-owner initialization follows the normal initializer decision after checking the physical no-cctor condition. The retained runtime-owned type boundary is not used to waive initializer reasoning. No unrelated Math constants or other overloads become executable dependencies. The completed CLR source/raw gates independently establish the selected physical no-cctor fact; the completed independent compiler/admission gates check that the public projection and dependency decisions preserve it.

The article author wrote Protocol/Producer. Its author seal is provenance; the separate independent compiler source review `a8e90866959aba9b4043bcf2b07d30c433923a7c35143604649d13e0c8e3e220` and complete actual admission review `b85b827d9b0bfb4b1f45201eacc4e56440d438005ff77b763bc78a0177a3b326` establish the corresponding acceptance. The same author reviewed root-authored publication/loader fidelity; that review does not self-certify Producer or runner expectations.

## 5. Effects, dependencies and the retained type policy

The admitted catalog removes only the `math.min-int32` member mapping. The other **37 exact helper roles** retain their existing physical member identities, closed contexts, signatures, runtime implementation authority and declared effects. Removing one mapping neither compiles their official CoreLib bodies nor expands their accepted contracts.

Read MoveNext's call to the selected Min body becomes an ordinary `MethodBody` dependency. It has no Min-method RuntimeAbi mapping edge or helper implementation hash. The exact partial Math reference type policy is retained, including its nominal identity; a **type-policy RuntimeAbi dependency on the Math Type symbol** is still appropriate. These two dependency kinds must not be conflated by deleting every Math-related RuntimeAbi record or by leaving a method substitution hidden behind the retained type policy.

Distinguish a helper's own declared effects from the complete CallExpression effects, which also include receiver and argument evaluation. The old Math helper declared `None`, but its actual old CallExpression 413 had `Read` effects. The new ordinary call has conservative `Read | Write | Throw | TypeInitialization`. Its direct StoreExpression 414 changes from `Read | Write` to that same conservative set. Complete independent comparison of the original eight bodies finds exactly these two effect changes; four other preserved calls keep their original combined effects. Whole-call effects need not equal the callee helper's own effects.

This step adds no general purity inference, constant folding or cross-call effect optimization. The comparison inside Min is an ordinary typed Boolean `LessOrEqual` with original operand order. The normal initializer decision remains explicit even though this exact owner has no initializer.

The independently admitted finite Verifier extension is signed Int32 `ble` / `ble.s` projection: decode independently, pop and preserve right/left lineages, verify their types, require an empty residual stack, reconstruct the Boolean comparison and exact transfer arms, and account for every expression, statement, CFG block and return at the original IL origin. Unsigned, floating-point and reference comparison families do not receive acceptance from this selection. The existing ordinary empty-stack CFG rules and all physical metadata/header/dependency checks remain in force.

## 6. Runtime and Consumer source boundary

The independent Runtime/Consumer source review has passed 240 new checks over 35 direct assets, report SHA-256 `77d69eb8c4e947fd1a5cb27bf10a168c4d1c7fa0983a6996b4fbbccb434815ca`. It inherits the prior independent C11 semantic and provenance gates without counting them as new assertions or rerunning them.

The entire Runtime delta is deletion of one 69-byte Math helper branch. All other bytes are unchanged. The complete Consumer delta is twelve exact substitutions: profile, recipe, removal of that permitted role, seven Verifier source/binary/project/build path relocations, and two private protocol versions. No Math result, token-specific code generator or alternate business state machine is added.

The unchanged Consumer body-first route emits real admitted bodies as `ManagedIl`. Ordinary static calls preserve evaluation order and exact symbol/context, require a null receiver, check Int32 arguments and returned value, count the managed-body entry separately from runtime helpers, and unwind the existing frame. The retained partial Math type policy can provide its class descriptor; the runtime-owned allocation restriction applies to `newObject`, not ordinary static invocation. Existing `<=`, conditional, label, goto and return emission handles the required projection. These source mechanisms now join the actual independently admitted C03 and complete generated behavior evidence in §10.

The Consumer still binds the canonical bytes, current Protocol and Verifier DLLs, complete exact proof artifacts, current Runtime implementation and package/identity recipe. Its Verifier source discovery is dynamic over the selected directory rather than a stale fixed source count. The original C11 files and all prior results are immutable.

## 7. Nine complete new CLR definitions and observations

The nine-definition casebook is 11,583 bytes with SHA-256 `2efbd82c48e39b71d1a6bf0caebaf7230f4cd92bf1f277da849ebc4dc59fb6e2`. The complete casebook and physical input definition appear in the appendix. Expectations were sealed before CLR invocation.

| Definition | Left | Right | Expected / CLR / both generated results | Distinction |
| --- | ---: | ---: | ---: | --- |
| `MATH-MIN-I32-01` | -2147483648 | 2147483647 | -2147483648 | Opposite extrema; first argument selected. |
| `MATH-MIN-I32-02` | 2147483647 | -2147483648 | -2147483648 | Reversed extrema; second argument selected. |
| `MATH-MIN-I32-03` | -1 | 0 | -1 | Signed negative precedes zero. |
| `MATH-MIN-I32-04` | 0 | -1 | -1 | Same signed distinction with reversed arguments. |
| `MATH-MIN-I32-05` | -2147483648 | -2147483648 | -2147483648 | Equal minimum values. |
| `MATH-MIN-I32-06` | 2147483647 | 2147483647 | 2147483647 | Equal maximum values. |
| `MATH-MIN-I32-07` | 0 | 0 | 0 | Zero is an existing typed result, not missing output. |
| `MATH-MIN-I32-08` | -5 | -2 | -5 | Two negative values in ascending order. |
| `MATH-MIN-I32-09` | -2 | -5 | -5 | The same negative values reversed. |

The reference binds a typed `Func<int,int,int>` to the exact physical MethodInfo. The actual row records Id, both actual arguments, returned result and actual boxed result type, the MethodDef/owner/MVID/raw-signature identity, static null delegate target, same-method binding, boxed-return-type agreement and exception type. Its actual row is journaled before the comparison reads the Expected record. No manually calculated Min result supplies that row.

There are twelve top-level fields per complete CLR row. Exact object-property sets, the Arguments array extent and elements, and all four ResultType properties yield **19 comparisons per row, 171 total**. Zero is preserved as Int32 zero; ExceptionType is null for every completed row. The reference has attempted nine and returned nine typed-delegate calls. Those counters are not IL-body/JIT/native-code instrumentation and do not measure allocations, collection, inlining or performance.

### Actual reference execution and independent gates

One new harness compilation and one CLR reference process both exit zero. The compilation emits no stdout or stderr; the reference has empty stderr and its retained stdout agrees with the raw summary. All 572 input pins and the five post-compilation, pre-CLR binary/input pins are unchanged. The nine raw rows pass all 171 comparisons and 38 ordered binding/input checks. The finite loaded managed-assembly snapshot contains nineteen items: eighteen fixed framework files and the new harness.

The snapshot is taken after rows and before final serialization. It is not a process-lifetime load-event stream or native-library trace. The seven direct AssemblyRef identities are independently joined to pinned files and the actual snapshot. The source-to-response-file, actual compiler invocation, resulting binary, runtime argv and loaded binary identities are retained without claiming an independent reimplementation of the compiler.

| Completed reference artifact | Bytes | SHA-256 |
| --- | ---: | --- |
| Native source independent review | 3,585,703 | `e2b7e1fb1ca67dd89b50194946e95b9edfe405e49879b80967b84895e0e18d75` |
| Native raw independent review | 2,613,683 | `f8209413d8e846e715bcb338382588e7c917267e660450d8746be383656db7dc` |
| Actual reference execution receipt | 4,149 | `3d465eba105b6e8b892a7944c046e28e5f971269a0ec813bbd147cb7e8eca8db` |
| Complete observed reference | 37,551 | `d5deffdda0de5b32b5da2a6c03018eef82691062dbce2ce9b13cdca638b2ade0` |
| Actual row journal | 5,165 | `a7929b4971278d1e02bbe72e8d7cfcb67c910500f0281cd3ab84bcc524945e97` |
| Actual reference DLL | 49,152 | `6e1d89eca6b6c6cf691a8b3df0c6675aeea7bc37c1ad8a4a0f43565d12461f3d` |
| Exact compile response file | 23,515 | `af8075a8572b34439514345d962e3c67f85850b9cf66c50b3ec350eadf86b6c9` |

The source review passes 33,159 checks over 568 assets; the later raw review passes 11,455 new checks over 594 assets. Their assertion counts are not additional inputs or executions. The raw reviewer did not author the harness, casebook, preparation or driver and ran no workload during review.

The first passive source reader incorrectly compared a set-derived eight-file role list using its own arbitrary order. The correction checks eight unique exact members as a set; truly ordered case, argv and reference records keep their order checks. Both reader sources, failure and correction are preserved. The second source reader passed; the new raw reader passed on its first run. This history is neither a product rejection, a malformed input nor a compiler/CLR retry.

## 8. Actual generated direct-leaf results

Ordinary and compact leaf executions use the same nine fixed definitions and the complete common observation `Id`, `Arguments`, `Result`, `ExceptionType`. Exact object-property sets, Id, Arguments extent and both operands, returned value and exception give seven comparisons per row. **Each actual format passes 63 definition comparisons, 63 original-CLR comparisons and 96 separately specified runtime/identity invariants.** Each enters the actual managed Min body nine times and no helper. All results in the case table match in both formats; ExceptionType is null.

CLR-specific result-type/delegate/boxed-binding fields remain CLR-only observations. They are not fabricated as JavaScript capabilities. Complete physical C03/native identity and the actual Runtime Int32 result are separate checks. The native 171 comparisons and generated 63-per-authority projection describe different declared observation schemas.

The generated row is journaled from the actual compiled publication before expected observations are compared. The original body and ordinary call determine each result. The independent source and behavior reviewers check the full runner logic, nine rows, counters, identity and input/output boundary. All 38 non-Format top-level values in the two raw leaf outputs are byte-identical; the format discriminator is the only difference.

## 9. Necessary affected Read coverage and fixed inherited definitions

The affected caller is the existing original `060000fa` Read MoveNext call at IL 250. Its fourteen complete input definitions, original business source, observation schema and exact CLR results are inherited from [the complete published C11 article at Design commit `3159b5073778500cd20fb79bf0a609816f1aed95`](https://github.com/IzuSharp/Korda-Design/blob/3159b5073778500cd20fb79bf0a609816f1aed95/docs/korda-react/c10-readasync-component-round4.md). That article is 559,805 bytes with SHA-256 `ae56ced901d030a9caeb687890161aa09c888b4b2a2b9e7da7a447f8e8869e1c`. Its fourteen-definition casebook is fixed at `2993c0c2159fe70c8be2402bc59b98264c44433877e9169f5aed0bd00b1db1b3`.

The full existing casebook is inherited by this immutable reference rather than copied into a second article. Its definitions cover empty/closed/canceled guard order, empty-chunk looping, partial reads and repeated EOF, inline and pending Boolean completion including false/zero, source faults/direct throws and same-instance retry, distinct cancellation identities, and overlapping Byte windows in both directions. No definition, expected row or original CLR result is changed for this successor.

Both actual formats pass all fourteen complete rows. The count is **14,494 total comparisons across the fourteen rows against definitions and another 14,494 against the retained original CLR**, plus 274 runtime invariants per format. It is not 14,494 comparisons for each individual row. The exact per-row counts against either authority are:

| Retained definition | Comparisons per authority in each format |
| --- | ---: |
| `C10-READ-01` | 1,625 |
| `C10-READ-02` | 509 |
| `C10-READ-03` | 250 |
| `C10-READ-04` | 2,907 |
| `C10-READ-05` | 507 |
| `C10-READ-06` | 983 |
| `C10-READ-07` | 934 |
| `C10-READ-08` | 1,292 |
| `C10-READ-09` | 938 |
| `C10-READ-10` | 1,317 |
| `C10-READ-11` | 950 |
| `C10-READ-12` | 891 |
| `C10-READ-13` | 891 |
| `C10-READ-14` | 500 |
| **Total** | **14,494** |

Complete field/window/Task/async/EH observations and source-consumption order remain covered. These are fourteen unchanged definitions under a new framework-body boundary, with no new Read CLR reference.

Actual counts confirm the preserved source prediction: 34 Min calls move from helper to managed body, so each affected format records **334 body entries and 738 helper entries, 1,072 total**, with 251 external entries. Each has the complete 768 original-field / 1,023 window-field observations, 99 async observations, 149 EH observations and nineteen typed Task observations. All 39 non-Format top-level raw values are byte-identical between ordinary and compact output.

The 1,072 total comes from actual body/helper entry counters with independently reviewed one-frame-per-entry semantics. All 49 actual EH activation frame IDs are matched against their complete expected sequences. The raw files do not contain a separate 1,072-record call-enter/leave stream. Entry counters, real EH frame IDs and the source-derived expected call sequence are separate evidence.

No old Dispose-only target is replayed. The Runtime delta only removes the Math helper, and that separate path does not call Min; its Task/Memory bytes are unchanged. Both direct-leaf and both necessary affected Read formats have actual first-pass results under the same admitted publication, with complete independent publication and behavior reviews. No old CLR, provider, other-overload or unrelated historical suite was rerun.

## 10. Completed research evidence and actual publication

All actual experimental stages below pass on their first invocation. Producer and Verifier each have one success stdout line and empty stderr. Consumer and targets retain the standard experimental-loader warning without discarding stderr. Every original input seal remains unchanged. Three fresh compiler components were each compiled once through the true csc commands in §11. Producer compilation retained two CS1701 warnings for the Microsoft.CodeAnalysis and Microsoft.CodeAnalysis.CSharp System.Runtime 10.0-to-11.0 reference assumptions, plus Program.cs(46,91) CS9236 informational lambda-binding diagnostics. They did not change the exit-0 outcome; the complete compiler output remains in the build evidence.

| Actual stage | Outcome | Unchanged input pins | Execution receipt SHA-256 |
| --- | --- | ---: | --- |
| Producer | first invocation, exit 0 | 2,757 | `0a9574fb3f37a594b5b1ccbe4fd052ea093594062a6827a8c7e7e9c70ac4518d` |
| Verifier | first invocation, exit 0 | 2,764 | `9cbf06a015e02f89171429416cd1e64681fe8ec324beae870b6913aa945172f3` |
| Consumer | first invocation, exit 0 | 2,800 | `dc1b87bfb080db34951a8d328a149af551aa6165f6613d2effbcb445422acefa` |
| LeafOrdinary | first invocation, exit 0 | 2,813 | `76f03462e19817357bf8f734b07b59c853dbb98e28182f0ea0fb8de2af7284c4` |
| LeafCompact | first invocation, exit 0 | 2,813 | `113a3826ed3a3e225d23189977ef6c784c539ea00f8ed2ffa9584d11b0796cb1` |
| ReadOrdinary | first invocation, exit 0 | 2,813 | `5c01d00377c1e2406a3c6c1754e9f022c3e5ef82184b0420b1beedb8d51204ea` |
| ReadCompact | first invocation, exit 0 | 2,813 | `0acfbf255f6c6a03b0adcc02c6267dee10a3f701e067fd7f2e1464554b9c1e13` |

| Generated format | Rows | Definition comparisons | CLR comparisons | Runtime invariants | Body / helper entries | Full raw bytes / SHA-256 |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Leaf ordinary | 9 | 63 | 63 | 96 | 9 / 0 | 119,394 / `3be1086f54a699b183c1d5525b2ba2daf5d9781f2213c41e7831dee5f564f977` |
| Leaf compact | 9 | 63 | 63 | 96 | 9 / 0 | 119,393 / `5b57e381419b6acc305d9499d64691260a3f967f74f3fa1f5ced2ad53f77c6fe` |
| Read ordinary | 14 | 14,494 | 14,494 | 274 | 334 / 738 | 76,069,323 / `f1ec323fadb8f4a184353824e097e28594c4c0f8dd9c0cdb8d2ddf6f241f8895` |
| Read compact | 14 | 14,494 | 14,494 | 274 | 334 / 738 | 76,069,322 / `ee69a37696011ab2c99a4c104bb02baaa24739dd97ebc233b7300d90b5a98ad9` |

The exact accepted canonical is **5,695,070 bytes**, SHA-256 `bba62d2e646cc070181098e3f27559435c1b38faa6ee5c2a888aaf1bd40adc59`. The proof is **8,539 bytes**, SHA-256 `aaeba170f28ebec9bf915762510ac120adc6e6c9548fe079fc80886b6745782c`, with all 27 current source/project/build/identity/binary roles: six Protocol sources, thirteen Verifier sources and eight other artifacts. The physical graph has nine bodies / 754 IL bytes / 274 instructions, 875 expressions, 282 statements, 731 origins and 36 CFG entries. Its 37 helper contexts and 1,517 dependencies retain their exact distinction from the selected managed Math body. Static copy requirements remain 28 loads / 53 stores / four explicit copies.

### Independent authorities and review history

| Independent research layer | Assertions / assets | Report SHA-256 |
| --- | --- | --- |
| Native source | 33,159 / 568 | `e2b7e1fb1ca67dd89b50194946e95b9edfe405e49879b80967b84895e0e18d75` |
| Native raw | 11,455 / 594 | `f8209413d8e846e715bcb338382588e7c917267e660450d8746be383656db7dc` |
| Compiler source | 12,051 / 2,529 | `a8e90866959aba9b4043bcf2b07d30c433923a7c35143604649d13e0c8e3e220` |
| Actual build closure | 7,197 / 2,630 | `a9ca32bff3f5cbfd4d5e30d9ce3633c9f8dbe886bf39e724d3a43da6188f6018` |
| Runtime/Consumer source | 240 / 35 | `77d69eb8c4e947fd1a5cb27bf10a168c4d1c7fa0983a6996b4fbbccb434815ca` |
| Runner/driver source | 8,991 / 2,506 | `91e0614d42cd1efbe9f2a66badc5a8f125a0143db8655d6c5a71b0d944c363f8` |
| Physical admission | 42,586 projection + 32,400 join = 74,986 / 2,798 | `b85b827d9b0bfb4b1f45201eacc4e56440d438005ff77b763bc78a0177a3b326` |
| Publication/loader/serialization | 297,081 / 337 | `fa314012857798ec41c1d932a1db6a9ee5d758e4b223dba8772591c34f6ca00e` |
| Complete generated behavior | 1,046,470 / 2,859 | `ac5ad27a3d93108a6f8e46cad35e76b36154af819a7f3e6b4c02bcfd2d934382` |
| Final evidence join | 1,343,551 peer + 45,928 join = 1,389,479 / 2,903 | `5f77d2e744d20084d3285eed6736b783e072786a960985165e9af948e7a3b9cc` |

The final 1,389,479 records are 1,343,551 peer assertions plus 45,928 new join assertions; 2,903 assets are unique in the final join. Serialization is already included in the publication peer count. Source/build/native/admission counts are not added again, and none of these assertion totals denotes additional inputs, methods or workload executions.

Preserve the complete reader histories separately from product outcomes:

- Native source: the first passive reader imposed arbitrary order on a set-derived eight-role list. Exact unique-set membership corrected it; the second source reader passed. The native raw reader passed first time.
- Compiler source: a draft reader requested nonexistent `EnableDefaultCompileItems`. The correction reads the existing `EnableDefaultItems=false` property and keeps the same explicit compile membership and all product source bytes.
- Admission: the fourth passive projection read passed after three reviewer-only corrections—callee versus total call effects, declaration owner derived through `Type.Methods`, and complete parsing of all nine nested `ManagedFrameworkBody` profile properties. The original P1/V1 canonical/proof never changed.
- Generated behavior: the first new reader treated an already-generated output as a before-execution input. The second uses the fixed I/O roles and passes. The publication reader passed on its first invocation.
- Final join: the first reader guessed `details.json` after the actual stage/raw joins. The second reads the behavior report's exact `details-attempt-02.json` pin. Both sources and the first failure remain retained.

These are preserved reader corrections, not product rejections, malformed-input coverage or workload retries. Each compiler, CLR, P/V, Consumer and target experiment still ran only once.

### Seven exact publication files

The actual recipe fingerprint is `6d0f68b685da8065b5c41de2651ec5cc2654b2c4182f2210d739b12d3d124f5e`.

| Publication file | Exact bytes | SHA-256 |
| --- | ---: | --- |
| `identity.mjs` | 6,036 | `128c7e7a4bf24938f76009bb71476d0e9b921b75bf6f1994df2cadd9656b5ac7` |
| `manifest.json` | 1,087,058 | `0b04b72bfdee91e2fcd5d173b34312813b5d6ca50839165a01061f0eae73ce81` |
| `module-000-d508f85504ef.compact.mjs` | 593,753 | `1ae6f99d5170337008f9a776c1844982d49e1ac312c383d52e3dee06639d0675` |
| `module-000-d508f85504ef.mjs` | 640,794 | `d53686920ca9a48a541eb1082e7f00c4f9b1cf3356984adba6402aba4aad87f9` |
| `module-001-3f8796355732.compact.mjs` | 561,919 | `5f8d047a83eb7cc7653c1de512c2ae0474be75734fa2ce9631c644b101c478f2` |
| `module-001-3f8796355732.mjs` | 581,135 | `ee4711fda4d9b0f4ea1578701016abbf2001d97ae7698fa007bb290b1e8db535` |
| `runtime.mjs` | 113,410 | `ec5d620551be0a36591444c82e7199f96434acbf008d6bc9e34508b8c06f3d6a` |
| **Seven-file total** | **3,584,105** | Exact sum of the seven rows |

Both complete ordinary/compact module token streams agree, and their literal descriptors equal accepted public C03. After the two recipe substitutions, the full Runtime delta is fourteen deleted tokens forming seven exact redundant outer-parenthesis pairs. Required inner grouping remains. This is a bounded complete lexical comparison, not a new JavaScript AST parse. The identity module is a byte-for-byte copy of the unchanged C11 identity implementation.

The declared Babel closure has eleven packages and 165 files, all enumerated and hashed. Actual Consumer loading contains twelve ESM files with both disk and returned-source hashes matched, plus one CommonJS `jsesc.js` disk match, five builtins and 24 resolution edges. The CJS returned source is null, so no evaluated-source comparison is claimed there. Each of the four targets loads exactly five ESM files with both hashes matched, six builtins and twelve resolution edges. Builtin source bytes are not separately captured; the observed edges are bound to the exact Node executable.

Raw UTF8 accounting covers the whole C03 file: 226,125 punctuation bytes, 803,376 property-name token bytes, 4,626,079 string-value token bytes, 25,182 number bytes, 14,308 Boolean/null bytes and zero whitespace. The 4,088 Canonical occurrences represent 125 distinct full values and occupy 3,709,266 outer quoted-token bytes; they overlap the string-value category and are not added to it. Every token's raw span and full typed identity are retained. The longest constructor scalar is 2,638 ASCII bytes / 3,070 outer JSON bytes, including 430 escape bytes, and occurs sixty times. These are serialized-byte/tree facts, not memory or speed measurements. C03 is 49,853 bytes larger and publication files 43,486 bytes larger than C11, with changed scope/body/source contents; no codec optimization or equivalent-workload performance result is inferred.

The Producer/Protocol author does not independently certify that work. Separate compiler/build/admission reviewers provide those authorities. The publication reviewer wrote Producer but independently reviewed root-authored Runtime/Consumer output; complete runner behavior has another reviewer. The behavior reviewer wrote native harnesses and Verifier, so their native/compiler/admission authority is inherited from separate reviewers. Root wrote Runtime/Consumer/runners and joins their independent evidence rather than recertifying those mechanisms.

This table contains completed research gates only. Formal-document review and append confirmation belong to the independent review history; the eventual published Design commit/tree/CI are bound by Plan and publication receipts. This article does not embed its own future commit or a self-referential formal-review hash.

## 11. Reproduction method and retained commands

Reproduction requires the fixed installed PE and complete physical selector, sealed nine-input casebook, original business PE and fixed fourteen-input authority, exact public Contracts and private profile, complete SDK/build inputs, and independently reviewed current source roles. The temporary reference implementation, compiler experiment sources, executable harnesses, logs and generated artifacts remain outside the formal documentation repository. The definitions and commands below identify the experiment without embedding that implementation.

For the completed native stage, bind the actual MethodInfo by module/token and verify the entire signature/header/body before creating the typed delegate. For each case, call with the sealed input operands, record the actual full row before consulting Expected, retain raw exceptions, and compare every recursive property and array extent. Bind the real compiler response file, resulting DLL and runtimeconfig, actual argv, before/after seals and finite loaded snapshot. Independent review joins those existing bytes without replaying the workload.

The completed successor used independently reviewed fresh compiler components and the unchanged original input under the exact request. Independent physical reconstruction admitted the corresponding canonical/proof pair; Consumer bound those bytes, the current sources/binaries and declared dependencies. Both leaf formats and both affected Read formats then produced actual observations for complete comparison. The exact argv, input/output roles, response files, source-to-binary closure, stdout/stderr and loaded-source records are retained. These records describe completed work and are not an instruction to repeat unchanged successful stages.

The following two argv arrays are copied from the completed native execution receipt. They describe already executed commands, not a request to rerun them:

```json
[
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll",
  "-noconfig",
  "@/workspace/scratch/fb50e887a06b/research/math-min-reference-next-01/attempt-01/compile.rsp"
]
```

```json
[
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
  "/workspace/scratch/fb50e887a06b/research/math-min-reference-next-01/attempt-01/bin/NativeMathMinReference.dll",
  "/workspace/scratch/fb50e887a06b/research/math-min-reference-next-01/input-definition.json",
  "/workspace/scratch/fb50e887a06b/research/math-min-reference-next-01/attempt-01/observed.json"
]
```

### Actual successor csc and execution commands

The object below contains the ten additional actual argv arrays, making twelve with the two native arrays above. `ProtocolCsc`, `ProducerCsc` and `VerifierCsc` are copied from the real local csc receipts, not outer Python build-wrapper commands. Their response files and source/reference inventories are pinned by independent build review. These literal paths record the actual isolated execution environment.

| Component | Actual csc receipt SHA-256 | Response-file bytes / SHA-256 | Resulting DLL SHA-256 |
| --- | --- | --- | --- |
| Protocol | `34d398781ef7e2d61eed058cd06441c308b59071747eb24f9071601e298c70a0` | 25,452 / `392c2a9c3612fd6820524bbbafc0d8a9a48df094744a4ff7f2c876ff98d65346` | `9127ddaa3af90cbacd06db26f126f93aad2dc1ec2ac2a19eade6fde29dda50aa` |
| Producer | `5fa9e834bdf9385780b5077c1ed027d2b63218ee75910b2ce8c12fede4f27307` | 26,452 / `0ab1620b25f83e91b986abb54c7772dca91a388d51a3889b2ddcedb2da34fd76` | `7e2724a7f987a0d158b4eb33629c293185dda10d97fbda5c3f5c6f687a36cb27` |
| Verifier | `81270e0dc342665d71cea2821614db19ce2601d05a3c2d9b52337a62cf8149e7` | 26,239 / `e11c75a876ffb790a85303aaaa76f18ccb7e6c8812d824080a5d0b72487ff42a` | `f94afa90b204f80e3897b2b4ecbc65f3ac8f746f90484da6d4a1404cd7fabe24` |

```json
{
  "ProtocolCsc": [
    "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
    "/workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll",
    "/noconfig",
    "@/workspace/scratch/fb50e887a06b/research/math-min-managed-core-01/protocol/compile.rsp"
  ],
  "ProducerCsc": [
    "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
    "/workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll",
    "/noconfig",
    "@/workspace/scratch/fb50e887a06b/research/math-min-managed-core-01/producer/compile.rsp"
  ],
  "VerifierCsc": [
    "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
    "/workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll",
    "/noconfig",
    "@/workspace/scratch/fb50e887a06b/research/math-min-managed-core-01/verifier/compile.rsp"
  ],
  "Producer": [
    "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-core-01/producer/bin/Release/net11.0/Producer.dll",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/request.json",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/producer-01/import"
  ],
  "Verifier": [
    "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-core-01/verifier/bin/Release/net11.0/Verifier.dll",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/producer-01/import/canonical.json",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/verifier-01/verified"
  ],
  "Consumer": [
    "/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node",
    "--experimental-loader",
    "/workspace/scratch/fb50e887a06b/research/native-callable-affected-01/execution/capture-loader.mjs",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-core-01/consumer.mjs",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/verifier-01/verified/canonical.c03.json",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/consumer-attempt-01/publication",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/verifier-01/verified/proof.json"
  ],
  "LeafOrdinary": [
    "/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node",
    "--experimental-loader",
    "/workspace/scratch/fb50e887a06b/research/native-callable-affected-01/execution/capture-loader.mjs",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/run-leaf.mjs",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/consumer-attempt-01/publication/manifest.json",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/verifier-01/verified/canonical.c03.json",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/verifier-01/verified/proof.json",
    "/workspace/scratch/fb50e887a06b/research/math-min-reference-next-01/cases.json",
    "/workspace/scratch/fb50e887a06b/research/math-min-reference-next-01/attempt-01/observed.json",
    "ordinary",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/leaf-ordinary-01/observed.json"
  ],
  "LeafCompact": [
    "/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node",
    "--experimental-loader",
    "/workspace/scratch/fb50e887a06b/research/native-callable-affected-01/execution/capture-loader.mjs",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/run-leaf.mjs",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/consumer-attempt-01/publication/manifest.json",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/verifier-01/verified/canonical.c03.json",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/verifier-01/verified/proof.json",
    "/workspace/scratch/fb50e887a06b/research/math-min-reference-next-01/cases.json",
    "/workspace/scratch/fb50e887a06b/research/math-min-reference-next-01/attempt-01/observed.json",
    "compact",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/leaf-compact-01/observed.json"
  ],
  "ReadOrdinary": [
    "/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node",
    "--experimental-loader",
    "/workspace/scratch/fb50e887a06b/research/native-callable-affected-01/execution/capture-loader.mjs",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/run-read-affected.mjs",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/consumer-attempt-01/publication/manifest.json",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/verifier-01/verified/canonical.c03.json",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/verifier-01/verified/proof.json",
    "/workspace/scratch/fb50e887a06b/research/c10-readasync-reference-next-02/cases.json",
    "/workspace/scratch/fb50e887a06b/research/c10-readasync-reference-next-02/attempt-01/observed.json",
    "ordinary",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/read-ordinary-01/observed.json"
  ],
  "ReadCompact": [
    "/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node",
    "--experimental-loader",
    "/workspace/scratch/fb50e887a06b/research/native-callable-affected-01/execution/capture-loader.mjs",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/run-read-affected.mjs",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/consumer-attempt-01/publication/manifest.json",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/verifier-01/verified/canonical.c03.json",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/verifier-01/verified/proof.json",
    "/workspace/scratch/fb50e887a06b/research/c10-readasync-reference-next-02/cases.json",
    "/workspace/scratch/fb50e887a06b/research/c10-readasync-reference-next-02/attempt-01/observed.json",
    "compact",
    "/workspace/scratch/fb50e887a06b/research/math-min-managed-generated-next-01/read-compact-01/observed.json"
  ]
}
```

## 12. Limits and required next batch research

This completed finite profile admits one exact nongeneric official framework body without outgoing body closure. It does not establish general CoreLib source compilation, binary rebuild equivalence, other Min overloads, floating/NaN behavior, generic Math, broad Span/MemoryManager or HTTP/serializer closure. Retained official source and necessary host adapters keep their own separate contracts. There is no allocation, GC, code-size optimization or performance conclusion.

The maintained historical BCL union remains 529 keys / 524 rows. The exact Int32 Min had B03 `T/S/O` evidence but no `R3` original-body credit; the five Min entries in the historical R4 64-MethodDef original-body table are other overloads. This C12 increment supplies new ordinary-body and affected-caller evidence for this exact Int32 member. Its separate no-repeat ledger records it as the seventy-first explicit body-stage record; this does not retroactively change the maintained BCL evidence union or automatically update that union's figures.

The user's required next execution direction is **full automatic BCL batch research**. Each batch must attempt at least **1,000 distinct real MethodDefs**, normally thousands; there must be no repeated full workflow for each simple method and no expansion of a simple-method/token-specific whitelist. Group failures by shared IL, public IR, Runtime, generic context, dispatch, memory and host mechanisms. Fix a general mechanism once and automatically apply it to the whole eligible set. Only a genuinely new underlying mechanism may justify a minimal focused experiment. Once that mechanism is resolved, return immediately to the batch.

Use [the formal BCL closure](bcl-closure-round4.md) and [member inventory with all B01–B34 family links](bcl-members.md#curated-target-selection-and-family-navigation). The selected inventory is 206 types, 11,076 declaration rows and 1,544 linked accessors: 12,620 declaration/accessor targets. The historical static body closure documents 30,762 real MethodDefs and 380,720 reason-labelled dependencies. Those edges are metadata/IL/initializer dependencies, not calls, tests or successes. Its raw graph is unavailable in this recovered environment; the 30,762 / 380,720 figures remain documented-not-recounted, and no graph is fabricated from totals.

A new **author-only, zero-workload preparation** recounts all 12,620 targets from the 34 formal packets and projects 27 selected reference assemblies to runtime metadata. It identifies 10,856 method/accessor entries, 10,660 unique physical joins, 196 unknown method joins and 1,764 non-method declarations. Property/field/event/pseudo rows are retained in their correct categories, not counted as executed methods. Deferring 71 already-known original-body records leaves a queue of 10,589 distinct methods.

The first prepared manifest is **2,048 distinct MethodDefs across all 34 families**: 1,895 managed IL bodies, 111 abstract/interface slots, 26 InternalCall and sixteen runtime-supplied entries. It is not 2,048 executed IL bodies. The first-manifest SHA-256 is `a661bcfc0fdda73b21047b6589867cad3fa1fa7ffa74e69564d0680674cba0e2`, 7,592,082 bytes. The author readback is `ea47a28f423e86ecec9ebfc9d9343942838bc82ad21e6cd5b6e8167f8385abae`, 55,322 checks / 489 pins; it is **not an independent source gate**. All compiler/CLR/Producer/Verifier/Consumer/target invocation counters in that prepared snapshot are zero. The formal closure source is SHA-256 `2474db9eea55914c4cbc3b4120c8e9886e0438692bd119bf00ff3b4f3eb56e1b`, and the member-index source is `8c0ddda4292f90dffc00aa09d67b94d1365377e5c68d40041fddf36570422595`. Complete packet/assembly/source pins remain in the preparation, without embedding its temporary implementation here.

Documentation-ID projection cannot substitute for complete physical Verifier identity. The 196 unknown joins, absent original graph, ungenerated closed-generic contexts/constraint closure and unrecomputed transitive opcode/dispatch/host closure are explicit remaining work. Do not call an inventory parser an executed compiler pipeline or independent certification of its author's selector.

The next batch must share source/build preparation, admission, generation, official-test reuse, differential testing and independent evidence while retaining each method's exact physical selector, complete input definition and actual stage result. The driver must save a result for every selected root and continue the remaining queue when one member is unsupported or fails; the first failure must not terminate the 2,048-member batch. Common input and source seals may be shared across the batch. Count attempted, imported, admitted, generated, executed and compared methods separately. Record unsupported and failed operations at the actual stage, preserving evidence instead of silently removing those methods or promoting them to later-stage credit. Index completed experiments by **physical identity + mechanism version + stage**, with their sealed definitions and inputs, and reuse unchanged successful stages. A mechanism change calls for its necessary affected validation, not unrelated completed experiments.

Public C03/Contracts, 75 planned candidates without implementation authority, dependency graph 74/438/506/20 and the maintained BCL union 529/524 remain unchanged. The required next batch is research execution, not a claim of already-completed batch support or product implementation, merge, package or deployment authority.

## Appendix A. Complete new native casebook

The following fence reproduces the complete 11,583-byte casebook. It includes all nine literal definitions, all twelve expected CLR fields and nested ResultType properties, the exact per-row comparison counts and the instrumentation boundary.

```json
{
  "Identity": "math-min-reference-next-01/nine-fixed-int32-definitions/1",
  "Definitions": 9,
  "MethodDef": "0x060005dd",
  "OwnerTypeDef": "0x0200006b",
  "RawSignature": "0002080808",
  "Cases": [
    {
      "Id": "MATH-MIN-I32-01",
      "Left": -2147483648,
      "Right": 2147483647,
      "Intent": "Opposite extrema; signed order must select the negative first operand.",
      "IdentityIntent": "Exact fixed CoreLib Math.Min(Int32,Int32), not another Min overload or a host implementation; equality inputs do not identify which equal scalar operand returned.",
      "Expected": {
        "Id": "MATH-MIN-I32-01",
        "Arguments": [
          -2147483648,
          2147483647
        ],
        "Result": -2147483648,
        "ResultType": {
          "FullName": "System.Int32",
          "AssemblyFullName": "System.Private.CoreLib, Version=11.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e",
          "ModuleName": "System.Private.CoreLib.dll",
          "ModuleMvid": "c12b3b25-0721-492f-92ae-ae6f3dce20c4"
        },
        "MethodDef": "0x060005dd",
        "OwnerTypeDef": "0x0200006b",
        "CoreLibMvid": "c12b3b25-0721-492f-92ae-ae6f3dce20c4",
        "RawSignature": "0002080808",
        "DelegateTargetIsNull": true,
        "DelegateMethodMatchesBinding": true,
        "BoxedResultTypeMatchesReturnType": true,
        "ExceptionType": null
      },
      "ExpectedComparisonCount": 19
    },
    {
      "Id": "MATH-MIN-I32-02",
      "Left": 2147483647,
      "Right": -2147483648,
      "Intent": "Reversed opposite extrema; signed order must select the negative second operand.",
      "IdentityIntent": "Exact fixed CoreLib Math.Min(Int32,Int32), not another Min overload or a host implementation; equality inputs do not identify which equal scalar operand returned.",
      "Expected": {
        "Id": "MATH-MIN-I32-02",
        "Arguments": [
          2147483647,
          -2147483648
        ],
        "Result": -2147483648,
        "ResultType": {
          "FullName": "System.Int32",
          "AssemblyFullName": "System.Private.CoreLib, Version=11.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e",
          "ModuleName": "System.Private.CoreLib.dll",
          "ModuleMvid": "c12b3b25-0721-492f-92ae-ae6f3dce20c4"
        },
        "MethodDef": "0x060005dd",
        "OwnerTypeDef": "0x0200006b",
        "CoreLibMvid": "c12b3b25-0721-492f-92ae-ae6f3dce20c4",
        "RawSignature": "0002080808",
        "DelegateTargetIsNull": true,
        "DelegateMethodMatchesBinding": true,
        "BoxedResultTypeMatchesReturnType": true,
        "ExceptionType": null
      },
      "ExpectedComparisonCount": 19
    },
    {
      "Id": "MATH-MIN-I32-03",
      "Left": -1,
      "Right": 0,
      "Intent": "Negative then zero; distinguish signed order from unsigned ordering.",
      "IdentityIntent": "Exact fixed CoreLib Math.Min(Int32,Int32), not another Min overload or a host implementation; equality inputs do not identify which equal scalar operand returned.",
      "Expected": {
        "Id": "MATH-MIN-I32-03",
        "Arguments": [
          -1,
          0
        ],
        "Result": -1,
        "ResultType": {
          "FullName": "System.Int32",
          "AssemblyFullName": "System.Private.CoreLib, Version=11.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e",
          "ModuleName": "System.Private.CoreLib.dll",
          "ModuleMvid": "c12b3b25-0721-492f-92ae-ae6f3dce20c4"
        },
        "MethodDef": "0x060005dd",
        "OwnerTypeDef": "0x0200006b",
        "CoreLibMvid": "c12b3b25-0721-492f-92ae-ae6f3dce20c4",
        "RawSignature": "0002080808",
        "DelegateTargetIsNull": true,
        "DelegateMethodMatchesBinding": true,
        "BoxedResultTypeMatchesReturnType": true,
        "ExceptionType": null
      },
      "ExpectedComparisonCount": 19
    },
    {
      "Id": "MATH-MIN-I32-04",
      "Left": 0,
      "Right": -1,
      "Intent": "Zero then negative; distinguish reversed signed order from unsigned ordering.",
      "IdentityIntent": "Exact fixed CoreLib Math.Min(Int32,Int32), not another Min overload or a host implementation; equality inputs do not identify which equal scalar operand returned.",
      "Expected": {
        "Id": "MATH-MIN-I32-04",
        "Arguments": [
          0,
          -1
        ],
        "Result": -1,
        "ResultType": {
          "FullName": "System.Int32",
          "AssemblyFullName": "System.Private.CoreLib, Version=11.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e",
          "ModuleName": "System.Private.CoreLib.dll",
          "ModuleMvid": "c12b3b25-0721-492f-92ae-ae6f3dce20c4"
        },
        "MethodDef": "0x060005dd",
        "OwnerTypeDef": "0x0200006b",
        "CoreLibMvid": "c12b3b25-0721-492f-92ae-ae6f3dce20c4",
        "RawSignature": "0002080808",
        "DelegateTargetIsNull": true,
        "DelegateMethodMatchesBinding": true,
        "BoxedResultTypeMatchesReturnType": true,
        "ExceptionType": null
      },
      "ExpectedComparisonCount": 19
    },
    {
      "Id": "MATH-MIN-I32-05",
      "Left": -2147483648,
      "Right": -2147483648,
      "Intent": "Equal minimum values; retain the exact Int32 result without overflow arithmetic.",
      "IdentityIntent": "Exact fixed CoreLib Math.Min(Int32,Int32), not another Min overload or a host implementation; equality inputs do not identify which equal scalar operand returned.",
      "Expected": {
        "Id": "MATH-MIN-I32-05",
        "Arguments": [
          -2147483648,
          -2147483648
        ],
        "Result": -2147483648,
        "ResultType": {
          "FullName": "System.Int32",
          "AssemblyFullName": "System.Private.CoreLib, Version=11.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e",
          "ModuleName": "System.Private.CoreLib.dll",
          "ModuleMvid": "c12b3b25-0721-492f-92ae-ae6f3dce20c4"
        },
        "MethodDef": "0x060005dd",
        "OwnerTypeDef": "0x0200006b",
        "CoreLibMvid": "c12b3b25-0721-492f-92ae-ae6f3dce20c4",
        "RawSignature": "0002080808",
        "DelegateTargetIsNull": true,
        "DelegateMethodMatchesBinding": true,
        "BoxedResultTypeMatchesReturnType": true,
        "ExceptionType": null
      },
      "ExpectedComparisonCount": 19
    },
    {
      "Id": "MATH-MIN-I32-06",
      "Left": 2147483647,
      "Right": 2147483647,
      "Intent": "Equal maximum values; retain the exact Int32 result without narrowing.",
      "IdentityIntent": "Exact fixed CoreLib Math.Min(Int32,Int32), not another Min overload or a host implementation; equality inputs do not identify which equal scalar operand returned.",
      "Expected": {
        "Id": "MATH-MIN-I32-06",
        "Arguments": [
          2147483647,
          2147483647
        ],
        "Result": 2147483647,
        "ResultType": {
          "FullName": "System.Int32",
          "AssemblyFullName": "System.Private.CoreLib, Version=11.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e",
          "ModuleName": "System.Private.CoreLib.dll",
          "ModuleMvid": "c12b3b25-0721-492f-92ae-ae6f3dce20c4"
        },
        "MethodDef": "0x060005dd",
        "OwnerTypeDef": "0x0200006b",
        "CoreLibMvid": "c12b3b25-0721-492f-92ae-ae6f3dce20c4",
        "RawSignature": "0002080808",
        "DelegateTargetIsNull": true,
        "DelegateMethodMatchesBinding": true,
        "BoxedResultTypeMatchesReturnType": true,
        "ExceptionType": null
      },
      "ExpectedComparisonCount": 19
    },
    {
      "Id": "MATH-MIN-I32-07",
      "Left": 0,
      "Right": 0,
      "Intent": "Equal zeros; zero is a valid typed result, not an absent observation.",
      "IdentityIntent": "Exact fixed CoreLib Math.Min(Int32,Int32), not another Min overload or a host implementation; equality inputs do not identify which equal scalar operand returned.",
      "Expected": {
        "Id": "MATH-MIN-I32-07",
        "Arguments": [
          0,
          0
        ],
        "Result": 0,
        "ResultType": {
          "FullName": "System.Int32",
          "AssemblyFullName": "System.Private.CoreLib, Version=11.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e",
          "ModuleName": "System.Private.CoreLib.dll",
          "ModuleMvid": "c12b3b25-0721-492f-92ae-ae6f3dce20c4"
        },
        "MethodDef": "0x060005dd",
        "OwnerTypeDef": "0x0200006b",
        "CoreLibMvid": "c12b3b25-0721-492f-92ae-ae6f3dce20c4",
        "RawSignature": "0002080808",
        "DelegateTargetIsNull": true,
        "DelegateMethodMatchesBinding": true,
        "BoxedResultTypeMatchesReturnType": true,
        "ExceptionType": null
      },
      "ExpectedComparisonCount": 19
    },
    {
      "Id": "MATH-MIN-I32-08",
      "Left": -5,
      "Right": -2,
      "Intent": "Two negative values in ascending order; preserve signed magnitude ordering.",
      "IdentityIntent": "Exact fixed CoreLib Math.Min(Int32,Int32), not another Min overload or a host implementation; equality inputs do not identify which equal scalar operand returned.",
      "Expected": {
        "Id": "MATH-MIN-I32-08",
        "Arguments": [
          -5,
          -2
        ],
        "Result": -5,
        "ResultType": {
          "FullName": "System.Int32",
          "AssemblyFullName": "System.Private.CoreLib, Version=11.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e",
          "ModuleName": "System.Private.CoreLib.dll",
          "ModuleMvid": "c12b3b25-0721-492f-92ae-ae6f3dce20c4"
        },
        "MethodDef": "0x060005dd",
        "OwnerTypeDef": "0x0200006b",
        "CoreLibMvid": "c12b3b25-0721-492f-92ae-ae6f3dce20c4",
        "RawSignature": "0002080808",
        "DelegateTargetIsNull": true,
        "DelegateMethodMatchesBinding": true,
        "BoxedResultTypeMatchesReturnType": true,
        "ExceptionType": null
      },
      "ExpectedComparisonCount": 19
    },
    {
      "Id": "MATH-MIN-I32-09",
      "Left": -2,
      "Right": -5,
      "Intent": "The same negative values reversed; select the second operand.",
      "IdentityIntent": "Exact fixed CoreLib Math.Min(Int32,Int32), not another Min overload or a host implementation; equality inputs do not identify which equal scalar operand returned.",
      "Expected": {
        "Id": "MATH-MIN-I32-09",
        "Arguments": [
          -2,
          -5
        ],
        "Result": -5,
        "ResultType": {
          "FullName": "System.Int32",
          "AssemblyFullName": "System.Private.CoreLib, Version=11.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e",
          "ModuleName": "System.Private.CoreLib.dll",
          "ModuleMvid": "c12b3b25-0721-492f-92ae-ae6f3dce20c4"
        },
        "MethodDef": "0x060005dd",
        "OwnerTypeDef": "0x0200006b",
        "CoreLibMvid": "c12b3b25-0721-492f-92ae-ae6f3dce20c4",
        "RawSignature": "0002080808",
        "DelegateTargetIsNull": true,
        "DelegateMethodMatchesBinding": true,
        "BoxedResultTypeMatchesReturnType": true,
        "ExceptionType": null
      },
      "ExpectedComparisonCount": 19
    }
  ],
  "ExpectedComparisonCount": 171,
  "ExpectedTypedDelegateCallsAttempted": 9,
  "ExpectedTypedDelegateCallsReturned": 9,
  "ExpectedBodyEntryInstrumentation": false,
  "Boundary": "Nine new exact signed-negative/extreme/equality inputs only. Literal expectations and full typed observations are sealed before any CLR invocation. No JIT/native dynamic method-body count, old provider/other-overload replay or C11/generated acceptance is implied."
}
```

## Appendix B. Complete native physical input definition

The exact 2,312-byte input definition has SHA-256 `4356234cdeb63d31cfbe21e96beccec0edd9d58b366c6b3d573debcf599f7912`. File paths identify the retained local experiment. Reproduction elsewhere must resolve the same pinned bytes rather than treating those paths as identity.

```json
{
  "Identity": "math-min-reference-next-01/fixed-corelib-input/1",
  "CoreLib": {
    "Path": "/workspace/scratch/1edf5171db7e/tools/dotnet11/shared/Microsoft.NETCore.App/11.0.0/System.Private.CoreLib.dll",
    "RealPath": "/workspace/scratch/1edf5171db7e/tools/dotnet11/shared/Microsoft.NETCore.App/11.0.0/System.Private.CoreLib.dll",
    "Sha256": "44c059630500c14dff53fea4d8f9fa7b52bc4a2311787ec04d9ec631cfdf1974",
    "Bytes": 17857832
  },
  "CoreLibAssemblyFullName": "System.Private.CoreLib, Version=11.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e",
  "CoreLibMvid": "c12b3b25-0721-492f-92ae-ae6f3dce20c4",
  "Cases": {
    "Path": "/workspace/scratch/fb50e887a06b/research/math-min-reference-next-01/cases.json",
    "RealPath": "/workspace/scratch/fb50e887a06b/research/math-min-reference-next-01/cases.json",
    "Sha256": "2efbd82c48e39b71d1a6bf0caebaf7230f4cd92bf1f277da849ebc4dc59fb6e2",
    "Bytes": 11583
  },
  "SelectedPhysicalPreparation": {
    "Path": "/workspace/scratch/fb50e887a06b/research/c11-official-leaf-preparation-01/selected-physical.json",
    "RealPath": "/workspace/scratch/fb50e887a06b/research/c11-official-leaf-preparation-01/selected-physical.json",
    "Sha256": "7f9e334b84612554d515f13f800b73f6446b04f31fd20b4134a8f12b104f27b5",
    "Bytes": 68262
  },
  "Method": {
    "MethodDef": "0x060005dd",
    "OwnerTypeDef": "0x0200006b",
    "OwnerFullName": "System.Math",
    "Name": "Min",
    "ReturnType": "System.Int32",
    "ParameterTypes": [
      "System.Int32",
      "System.Int32"
    ],
    "RawSignature": "0002080808",
    "Attributes": 150,
    "ImplementationFlags": 0,
    "Rva": 8696672,
    "BodyHeader": {
      "kind": "Tiny",
      "raw": "22",
      "fileOffset": 8631136,
      "rva": 8696672,
      "maxStack": 8,
      "initLocals": false,
      "localSignature": null
    },
    "IlBytes": 8,
    "RawIl": "02033102032a022a",
    "IlSha256": "ca1b05b9933583ccdd296f2d398d41e4ef980b6f57f88f4ed0311c8f74860b31",
    "InstructionCount": 7
  },
  "Boundary": "New exact original-CoreLib CLR reference source only. Nine specified Int32 cases; direct typed delegate values/types/physical binding only. No JIT/native-body entry instrumentation, CoreLib rebuild, C11 mutation, generated execution, paused generic lane or prior suite replay."
}
```

## Appendix C. Complete successor import request

The exact prepared request is 3,875 bytes with SHA-256 `3aa1aacd86521ff65e0da902bd1de374f170706e85415fb28ac34ad0ef1a79b5`. Builds remains empty, the original four roots and Assembly list are unchanged, and the fifth root has the complete exact selector. The fence is the exact input definition. Its actual Producer/Verifier acceptance is established separately by the execution and independent admission evidence in §10.

```json
{
  "Profile": "math-min-managed-01",
  "Scope": "math-min-managed-generated-next-01",
  "Builds": [],
  "Assemblies": [
    "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll",
    "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/Korda.JavaScript.Contracts.dll"
  ],
  "Roots": [
    {
      "Name": "Create",
      "Assembly": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll",
      "Type": "RetainedReadNext01.NativeC10BodyStream",
      "Method": ".ctor",
      "Parameters": [
        "System.Collections.Generic.IAsyncEnumerable`1[[System.ReadOnlyMemory`1[[System.Byte, System.Private.CoreLib, Version=11.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e]], System.Private.CoreLib, Version=11.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e]]",
        "System.Threading.CancellationToken"
      ],
      "Returns": "System.Void",
      "PeSha256": "c55e88525dc6cdcc106fa05f28cafbaf72e4e43bec8aafe90effcfa7ac2ad43e",
      "MetadataMvid": "2cb24410-f19a-4757-96e4-2ba8601bb8d3",
      "MethodDefToken": 100663489,
      "RawSignature": "20020115128149011511814501051180dd"
    },
    {
      "Name": "Read",
      "Assembly": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll",
      "Type": "RetainedReadNext01.NativeC10BodyStream",
      "Method": "ReadAsync",
      "Parameters": [
        "System.Memory`1[[System.Byte, System.Private.CoreLib, Version=11.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e]]",
        "System.Threading.CancellationToken"
      ],
      "Returns": "System.Threading.Tasks.ValueTask`1[[System.Int32, System.Private.CoreLib, Version=11.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e]]",
      "PeSha256": "c55e88525dc6cdcc106fa05f28cafbaf72e4e43bec8aafe90effcfa7ac2ad43e",
      "MetadataMvid": "2cb24410-f19a-4757-96e4-2ba8601bb8d3",
      "MethodDefToken": 100663490,
      "RawSignature": "2002151180ed0108151180fd01051180dd"
    },
    {
      "Name": "Dispose",
      "Assembly": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll",
      "Type": "RetainedReadNext01.NativeC10BodyStream",
      "Method": "DisposeAsync",
      "Parameters": [],
      "Returns": "System.Threading.Tasks.ValueTask",
      "PeSha256": "c55e88525dc6cdcc106fa05f28cafbaf72e4e43bec8aafe90effcfa7ac2ad43e",
      "MetadataMvid": "2cb24410-f19a-4757-96e4-2ba8601bb8d3",
      "MethodDefToken": 100663491,
      "RawSignature": "2000118101"
    },
    {
      "Name": "CanRead",
      "Assembly": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll",
      "Type": "RetainedReadNext01.NativeC10BodyStream",
      "Method": "get_CanRead",
      "Parameters": [],
      "Returns": "System.Boolean",
      "PeSha256": "c55e88525dc6cdcc106fa05f28cafbaf72e4e43bec8aafe90effcfa7ac2ad43e",
      "MetadataMvid": "2cb24410-f19a-4757-96e4-2ba8601bb8d3",
      "MethodDefToken": 100663493,
      "RawSignature": "200002"
    },
    {
      "Name": "MathMinInt32",
      "Assembly": "/workspace/scratch/1edf5171db7e/tools/dotnet11/shared/Microsoft.NETCore.App/11.0.0/System.Private.CoreLib.dll",
      "Type": "System.Math",
      "Method": "Min",
      "Parameters": [
        "System.Int32",
        "System.Int32"
      ],
      "Returns": "System.Int32",
      "PeSha256": "44c059630500c14dff53fea4d8f9fa7b52bc4a2311787ec04d9ec631cfdf1974",
      "MetadataMvid": "c12b3b25-0721-492f-92ae-ae6f3dce20c4",
      "MethodDefToken": 100664797,
      "RawSignature": "0002080808"
    }
  ],
  "RuntimeSource": "/workspace/scratch/fb50e887a06b/research/math-min-managed-core-01/runtime-template.mjs"
}
```

## Appendix D. Complete common generated projection contract

The 1,138-byte comparison contract has SHA-256 `da2ae1c00ffbd8c555bf696cac46ed9a4fc3baaf5ec26e52802723d263084236`. Native-only properties remain explicit; generated physical identity and typed-result invariants are separate from the seven-value common row comparison.

```json
{
  "identity": "math-min-managed-generated-next-01/direct-common-observation-projection/1",
  "nativeCasebook": {
    "path": "/workspace/scratch/fb50e887a06b/research/math-min-reference-next-01/cases.json",
    "sha256": "2efbd82c48e39b71d1a6bf0caebaf7230f4cd92bf1f277da849ebc4dc59fb6e2"
  },
  "definitions": 9,
  "comparisonProperties": [
    "Id",
    "Arguments",
    "Result",
    "ExceptionType"
  ],
  "completeComparisonsPerRow": 7,
  "completeDefinitionComparisons": 63,
  "completeClrComparisons": 63,
  "retainedNativeOnlyProperties": [
    "ResultType",
    "MethodDef",
    "OwnerTypeDef",
    "CoreLibMvid",
    "RawSignature",
    "DelegateTargetIsNull",
    "DelegateMethodMatchesBinding",
    "BoxedResultTypeMatchesReturnType"
  ],
  "boundary": "Generated common rows compare actual Id, two input Int32 values, result and absent exception with full object/array extent. Physical and runtime typed-result evidence is checked independently as identity/invariants. CLR delegate/boxed-result metadata is not fabricated as JS behavior. Nine original definitions only; native full171 comparisons remain native evidence."
}
```
