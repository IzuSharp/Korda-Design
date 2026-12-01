# Typed identity trees and the affected original C10 component

## Decision and evidence boundary

The repeated escaping in the private identity representation is replaced by an explicitly typed canonical tree. The public C03 0.2 record shapes and the retained Contracts assembly remain unchanged. This candidate changes how complete identity strings are constructed, compared, hashed and propagated through the private compiler/publication path. It does not replace identities with hashes or infer structure from a metadata name's prefix.

The standalone codec, actual original-input admission and both generated formats have passed their separate independent reviews. The final generated join binds 1,714 unique assets with no open finding. The completed original C10 disposal evidence remains in `c10-dispose-component-round4.md`; its original CLR observation and five definitions are inherited without replay. ReadAsync and the separate source-backed/context/array/Span obligations retain their own gates.

## 1. Problem measured in actual serialization

The preceding accepted C03 is 48,302,603 bytes. Exact raw UTF-8 token accounting identifies 47,455,215 bytes in its 1,747 complete FramedCanonical string occurrences, representing 70 distinct identities. Occurrences after the first exact token contribute 45,895,273 bytes. These categories overlap the dependency and origin sections and must not be added to their byte counts.

The former private `F1` framing escapes every UTF-16 code unit of every component as four hexadecimal characters. A nested type key is embedded in a defined signature, that signature in a method or field key, and these identities in other compound keys. Each enclosing frame re-escapes the already framed inner string. The longest original constructor key contains 225,602 ASCII characters; its sixty quoted occurrences occupy 13,536,240 bytes of the original C03.

The typed tree retains exactly the same leaf code units while representing each structural boundary directly. Complete identities still appear at each public record use; this candidate introduces neither an object-reference table nor interning across records. The measured reduction therefore addresses nested escaping. Literal duplication remains a separate, visible cost.

## 2. Canonical representation and algorithms

### 2.1 Exact grammar

The canonical scalar is compact ASCII JSON with the following grammar. Integer tags are literal tokens, the strings shown are exact and whitespace is absent.

```text
Identity := [1,"u16hex",Node]
Frame    := [0,Node...]
Text     := [1,"hhhh..."]
Node     := Frame | Text
```

Every `hhhh` group is one original UTF-16 code unit encoded as four lowercase hexadecimal digits. The empty text atom contains an empty string. A frame with no children is `[0]`; a frame with one empty text atom is `[0,[1,""]]`. Original metadata text is not normalized, case-folded, decoded as Unicode scalar values or repaired when it contains an isolated surrogate. A paired surrogate remains two code units in its original order. NUL, quotes, delimiters, combining characters and ordinary text that happens to resemble `F1` or JSON remain leaf text.

Construction makes the distinction explicit. `Text(raw)` creates an immutable text atom. `Child(knownCanonical)` is permitted only at a schema position already known to contain a complete identity; it performs the complete bounded decoder and requires a frame. `Frame(children...)` accepts typed nodes. The ambiguous all-string overload is absent. A caller cannot choose structural interpretation by checking a string prefix.

The decoder validates the complete envelope, exact tags, array shapes, code-unit hex groups and bounds, consumes the entire input, reconstructs the typed tree and requires its canonical encoding to equal the supplied scalar. The complete scalar is then hashed. An accepted prefix or a matching hash alone is insufficient.

### 2.2 Equality, ordering, hashes and limits

Tree equality compares node kinds, child counts, order and exact leaf code units. Canonical equality compares the entire scalar. Raw text ordering is ordinal UTF-16 code-unit ordering, including isolated surrogates; it is not locale or Unicode-normalization ordering. Canonical-string ordering is a separate ordinal order over the representation and is tested separately.

SHA-256 is computed over the complete canonical ASCII scalar's UTF-8 bytes before the enclosing C03 serializer adds JSON quoting and escapes. The public two-field key still stores the canonical scalar and its SHA-256. Nominal resolution retains the full module/symbol identity and existing physical scope. This does not assume a cryptographic hash is a collision-free substitute for identity.

The finite codec bounds are maximum depth 32, 4,096 nodes, 65,536 total leaf code units and 327,680 canonical bytes. The standalone diagnostic F1 projection separately limits its output to 1,048,576 UTF-16 units; that diagnostic operation is removed from the integrated production of research artifacts. Limits are included in the new private profile hash. The finite positive cases do not establish exhaustive rejection of malformed or oversized inputs; no new malformed-control lane was executed.

### 2.3 Explicit component schemas

| Identity component | Text atoms | Structural children |
| --- | --- | --- |
| Module | Scope and all five retained assembly/module identity components | None |
| SymbolReference | None | Complete module key, complete symbol key |
| Top-level type | Type tag, exact namespace, exact metadata name | None |
| Nested type | NestedType tag and exact nested metadata name | Declaring type key |
| Defined signature | Defined tag | Module-qualified definition and ordered closed argument signatures |
| ByRef signature | ByRef tag | Referent signature |
| Generic parameter | VAR/MVAR tag and ordinal | Any schema-defined owner remains structural in the enclosing Term |
| Method | Method tag, name, instance/static discriminator, arity and calling convention | Owner, return signature and ordered parameter signatures |
| Field | Field tag, name and static discriminator | Owner and field signature |
| Closed method context | Existing role tag and separator | Member identity and ordered owner/method argument identities |
| Field storage slot | Existing field tag | Full field symbol and closed declaring-owner identity |

Existing domain spellings remain unchanged. Physical signature names such as `System.Int32` and verifier primitive enum names have distinct existing roles. Runtime's lowercase primitive tag remains distinct from the physical Primitive signature tag. Producer async-use ordering and Verifier runtime lookup retain their different pre-existing schemas. No cosmetic unification changes those identity domains.

The standalone positive relation between a frame containing an empty child frame and one containing the literal text `F1:0:` illustrates why structural intent must be explicit: their diagnostic old projections coincide while the new trees and canonical scalars differ. This is a typed-construction example. It does not claim that all historical F1 strings have an unambiguous recursive decoder or that a particular pair of real metadata declarations previously collided.

## 3. Standalone codec evidence

The sealed 27 positive definitions cover empty frames/atoms, nested frames, ordering, exact delimiters/control units, BMP text, NFC/NFD distinctions, paired and isolated surrogates, full module components and actual physical metadata recipes. Six relations compare equality and diagnostic legacy behavior. Seventeen raw UTF-16 samples produce all 289 ordered-pair comparisons. Nine vectors use explicit metadata recipes, including five physical original keys: the original stream type, nested disposal state type, CanRead method, a state field and the longest constructor method.

The original fixture PE is not executed by this isolated codec workload. One compiler invocation builds the two codec/harness C# sources using 177 explicit references. One CLR process and one Node process each pass all 27 vectors and 784 assertions. The parsed observations agree apart from the declared language/contract-assembly reporting fields. C# performs an actual round trip using the retained Contracts record; JavaScript checks its compatible two-field JSON representation and does not claim to instantiate a CLR record.

The CLR result is 73,054 bytes, SHA-256 `39609e82da5e528a2d7fe36fa34c845302c132f82b5fd15ae402376005774842`; the JS result is 71,736 bytes, SHA-256 `128d3c56955bb56e89927716e69e04c5f81a3dbdc2044b27884c76daeab3bfd5`. All 505 sealed execution inputs remain unchanged. The actual JS loader trace binds two evaluated ESM sources, two application builtins, three import edges and one root resolution. Loader bootstrap identity is recorded separately from evaluated application-source capture.

The longest physical constructor's new scalar is 2,578 ASCII bytes. It has 58 nodes: 16 frames, 42 atoms and 552 leaf UTF-16 units. The prototype's node-depth convention is one-based and reports six; the raw C03 analyzer's root-zero convention reports five for the same tree. Its five frame levels agree with the prior physical shape. The full diagnostic projection exactly reproduces the original 225,602-unit key; this is an observed full-key comparison, not a hash-only comparison.

Independent source review passed 1,818 passive checks over 500 assets. Independent actual raw review passed 40,117 checks over 532 assets, including all trees/code units, recipes, physical bindings, relations, orders, command arrays, actual binaries and loader events. The raw reviewer did not author the prototype; its later extraction work for a separate core was not among this prototype's execution inputs.

## 4. Integration into the finite research core

The tenth isolated core starts from the frozen ninth core's forty source/build files. It extracts the independently reviewed codec kernel and migrates every known identity-building call site to typed Text/Child positions. All forty files in the predecessor core remain unchanged; this separate core contains the migrated copies and the added codec source. The integration is prepared in its own directory; existing binaries, receipts and old attempts are preserved.

The private bundle and proof versions become `korda.research.c03-bundle/10-identity-tree` and `korda.research.c03-proof/10-identity-tree`. The private static-JS recipe is also versioned. The finite profile remains `c10-dispose-01` and the original request scope remains unchanged to isolate the representation change. Public C03 0.2 and Contracts candidate 0.4.0 are unchanged.

Producer reconstructs the new keys from the original PE. Verifier independently reconstructs physical identities and applies its complete typed canonical decoder/hash checks. No old C03 is rewritten to manufacture the new candidate. The request retains `Builds: []`, the same original PE/MVID and the constructor, DisposeAsync and CanRead selectors. Original IL, state-machine bodies, physical signatures, fields, layouts, readonly/ref rules, MethodImpl entries, EH ranges and exact framework member authority remain required.

The integrated C# source sets are six Protocol files, twelve Producer files and twelve Verifier files. Independent integration source review passed 3,605 checks over 618 assets. The reviewer authored the original codec algorithm, so algorithm correctness is inherited from the separate root source and peer actual-raw reports; its independent contribution is extraction, typed call-site migration, physical preservation and proof/build closure.

Each component is compiled once with local csc and fixed references, with no restore or project evaluation. Protocol, Producer and Verifier all exit zero. Producer retains two CS1701 warnings and one CS9236 informational diagnostic. A separate independent review connects all real response files, source/reference sets, saved source images and resulting assemblies: 3,279 checks over 717 assets. It does not describe a successful compile as diagnostic-free or as accepted input admission.

| Component | Sources / references | Actual assembly SHA-256 |
| --- | --- | --- |
| Protocol | 6 / 177 | `98d490c139491b381844d82c8a5e622487dcbd08a4b5e45370e86679d12badf7` |
| Producer | 12 / 180 | `b1876b7f5c1ef8d3cd5e3f6256a1b16dc66081d0284393b37b6d95bf6c2fd732` |
| Verifier | 12 / 178 | `f3ba1420b38753e7c1a50b0de36f2c80bbd82f11b5d0808954ed254cb177f35d` |

Runtime/Consumer changes cover explicit descriptor, field-slot, closed-context and retained adapter identity construction. The two exact-symbol readers in Consumer and the generated runner validate Type, NestedType, Field and Method schemas before recovering their known child/atom components. They do not recursively interpret arbitrary text.

Independent target-source review found F01 before Consumer execution: its trusted Protocol source whitelist still contained five files, while the new Verifier proof included the sixth, `IdentityCodec.cs`. The original source/finding are retained. Adding that exact file closes the omission without weakening role, path, hash, uniqueness or artifact-count checks. Runtime/Consumer/driver review passed 318 checks/95 assets; the new runner delta passed 322/96. The latter reviewer authored the old runner and therefore inherits its earlier independent whole-source gate while independently reviewing only the new author's parser/version delta.

## 5. Actual original-input admission

The first Producer and first Verifier both exit zero. Producer emits a 2,338,627-byte C03, SHA-256 `5da59474509b019e06ef90fc0cd93f113c8467e5eae3e8f7be356a107e1b4ffd`. Verifier accepts the exact same bytes, with two modules and three entry roots. Its 7,893-byte proof has SHA-256 `d824b580b242a2bea065ccedafe8df1d82c82df4b7abbf9d2829d308bd75c3d8`. The respective actual execution gates contain 1,070 and 1,077 unchanged inputs. Neither stage rebuilds or executes the original fixture.

Independent admission review passes 13,043 checks over 1,636 assets. It reads every one of the 1,747 complete SymbolKey occurrences, verifies all seventy distinct typed trees and recomputes their complete canonical hashes. It checks both exact legacy-fold equality and exact equality to trees rebuilt from the old metadata grammar's known child positions. Legacy-fold equality alone would not establish structural equivalence.

All fifteen complete closed runtime contexts are in a one-to-one correspondence. After that identity correspondence, the complete old/new public graph differs at precisely 529 independently explained scalar positions: 485 dependency hashes, twelve empty-ABI/profile fields, one private bundle version, one runtime-catalog hash, fifteen runtime-source hashes and fifteen runtime-source paths. The two actual module hashes, all 619 dependencies, profile/ABI/options/native graphs and proof artifact aggregates are independently recomputed. No unaccounted structural or semantic change remains in this finite comparison.

The candidate retains 73 type records, 22 methods (five original bodies and seventeen bodyless CoreLib headers), eighteen fields, 357 origins, 619 dependencies, 351 expressions and 115 statements. The same five original bodies contain 310 IL bytes and 115 decoded instructions. Static logical-value operations remain twelve loads, twenty-three stores and two explicit copies. Raw PE checks re-read all selected MethodDef/FieldDef rows, full IL, the original catch, both MethodImpl entries and ClassLayout facts.

The proof binds twenty-six artifacts: eight fixed host/runtime/assembly inputs and eighteen source artifacts consisting of six Protocol plus twelve Verifier files. Its trusted source whitelist includes the newly extracted codec. The first passive admission reader treated all bodyless methods as MetadataOnlySlot; RuntimeSubstitution is the other actual bodyless authority. The corrected reader preserves both source versions and the failure trace, without altering the candidate or rerunning a workload.

## 6. Affected publication and generated execution

The first Consumer, first ordinary target and first compact target all exit zero. Consumer's 1,638 sealed inputs and each target's 1,651 inputs are unchanged before and after execution. The manifest is 535,154 bytes, SHA-256 `8860c406f9649a803c779e297d57e25dba71fff20e81a89ce167613f56251e8a`; its recipe hash is `87046e62ee3e830da888de585202d338959abb0bd6fa08bc4af03bc5743b84f4`.

| Actual result in each format | Count |
| --- | ---: |
| Original input rows | 5 |
| Definition comparisons / retained CLR comparisons / runtime invariants | 902 / 902 / 60 |
| External original entries / original body entries / mapped helper calls | 55 / 72 / 95 |
| Typed field reads / CanRead observations | 140 / 35 |
| Async events / EH events / managed and helper frame positions | 39 / 51 / 167 |
| MoveNext catch activations / instrumented task identities / fault dispatches | 17 / 8 / 3 |
| Typed box captures / resumptions / releases | 2 / 2 / 2 |
| Failed comparisons | 0 |

The complete 43-property observations have exactly equal raw JSON values for all 42 properties other than Format. Independent review reconstructs every operation, cumulative before/after snapshot, task/error identity, field read and event. It checks all 29 host operations per case, the actual original catch dispatch and the fresh stack/context at each resumption. Only each case's final recorded state is claimed to have no active box: the second Dispose may complete while the first pending Dispose still owns its box. SetStateMachine remains imported and unentered; four distinct original bodies and fourteen mapped roles are actually entered.

Behavior review passes 18,807 assertions over 1,679 assets. Publication/loader review passes 138,016 over 251; its separately recorded serialization review passes 2,176 over fourteen. The final join adds 5,652 asset and stability assertions and deduplicates to 1,714 assets. Thus the three subreviews contain 158,999 assertion records and the join-inclusive ledger contains 164,651. These are assertion records, not distinct inputs or executions, and nested source gates and the author's analyzer are not counted again.

The publication review reconstructs complete descriptors and IR inventories. NativeReference contains 24 type records, two declarations, eight fields, five methods/bodies, 430 dependencies, thirteen regions and fifty locals. CoreLib contains 49 type records, 28 declarations, ten fields, seventeen methods, no bodies and 189 dependencies. Ordinary/compact lexical token equivalence is checked passively; the reviewer does not rerun Babel, a parser or the Consumer.

The Consumer's actual loader record contains twelve ESM files with captured evaluated bytes and one CommonJS jsesc file with disk-hash evidence only, five builtins and 24 edges. Each actual target loads five ESM files, six builtins and twelve edges. The installed dependency closure separately contains eleven Babel-related packages and 165 files. No evaluated-source claim is made for the CommonJS file. Experimental-loader warnings remain in the actual stderr logs and are not reported as failures or silently removed.

This is an affected identity/linking regression of the five previously defined disposal cases. It adds zero new business definitions and zero new CLR reference executions. The retained CLR result remains the reference; the exact accepted candidate, proof, current publication, evaluated source bytes and original casebook must all bind the new actual target observations. No new BCL-member credit follows from executing the same physical members under a new representation.

## 7. Exact file-size result and remaining costs

| Raw accepted C03 category | Previous bytes | Typed-tree bytes |
| --- | ---: | ---: |
| Complete C03 | 48,302,603 | 2,338,627 |
| FramedCanonical quoted string tokens | 47,455,215 | 1,491,200 |
| Identity occurrences after first exact token | 45,895,273 | 1,439,403 |
| Property-name tokens | 348,215 | 348,215 |
| Structural JSON punctuation | 97,811 | 97,811 |
| Number literals | 9,839 | 9,839 |
| Boolean/null literals | 6,980 | 6,980 |
| Whitespace | 0 | 0 |

The full file is smaller by 45,963,976 bytes, or 95.158383%. The two file sizes have a ratio of approximately 20.6543. These are actual uncompressed artifacts from separate original-PE admissions, not an estimate obtained by rewriting old output.

The new raw byte partition is exact: all string-value tokens total 1,875,782 bytes, and the remaining categories above sum to the full file. The 1,747 identity occurrences and 70 distinct identity scalars are unchanged. The identities still occupy 63.763909% of the new file; after-first duplication still occupies 61.549063%. A structural encoding resolves repeated nested escaping while leaving repeated complete references visible.

The longest scalar remains the constructor's 2,578-byte typed tree. Its actual enclosing C03 string token is 3,010 bytes, including quotes and 430 bytes of JSON escape expansion. Sixty occurrences therefore occupy 180,600 bytes, rather than 13,536,240. The scalar hash concerns the inner canonical ASCII bytes; the token accounting concerns the exact outer serialized bytes. These two byte lengths must not be interchanged.

| Actual publication artifact | Previous bytes | Typed-tree bytes |
| --- | ---: | ---: |
| manifest | 17,589,405 | 535,154 |
| runtime | 91,115 | 91,382 |
| identity | 784 | 6,036 |
| NativeReference/ordinary | 15,981,873 | 291,109 |
| NativeReference/compact | 15,962,070 | 271,306 |
| System.Private.CoreLib/ordinary | 11,558,448 | 270,485 |
| System.Private.CoreLib/compact | 11,548,874 | 260,911 |
| **Seven-file total** | **72,732,569** | **1,726,383** |

The seven publication files are smaller by 71,006,186 bytes, or 97.626396%. Runtime grows by 267 bytes and the identity utility by 5,252 bytes; the proof separately grows from 7,622 to 7,893 bytes. These increases are included honestly in the comparison. Ordinary observation bytes fall from the prior full recording to 3,791,722 bytes, and compact to 3,791,721; observation size is still recording overhead, not the target program's memory usage.


The analyzer only reads accepted raw bytes, performs full typed-tree/hash checks and records exact token spans. Its first passive reader expected a nonexistent discriminator/hash field; the actual public key is the two-field Canonical/Sha256 record. That reader source/error is preserved and corrected without changing any input or executing a workload. The separate independent serialization reader verifies all exact raw token spans, the complete byte partition and all seventy trees/1,747 occurrences against its own flat tokenizer and parsed-object cursor. It passes 2,176 checks over fourteen fixed assets on its first passive run.

No process-memory, retained-heap, allocation, GC, latency, throughput, compressed-size or speed result is inferred. The codec is bounded and complete within its stated domain, but the finite positive execution set is not an exhaustive malformed-input or collision proof.

## 8. Reproduction and formal handoff

### 8.1 Immutable independent review seals

| Review | SHA-256 |
| --- | --- |
| Standalone codec source | `e6b760b24b9d97b32795a860d4de6636cde409c8166ab98667e6b97d92788abf` |
| Standalone codec actual raw | `47c625a02f4ef904bcc35642b7a1947795e661736638fc5c12521fa4d0593d32` |
| Compiler integration source | `3f542d3bde9b8b0b51ee2c30f8d4fe15b73a0c7bd79d97ec9f0b59b33d0ef5ef` |
| Actual three-build closure | `f362388975b7821c7629d256fe04e52a6eb36946c6b4993fe49e7c3ae8c29c3d` |
| Runtime/Consumer/driver source | `37673e692ccc2572940aa9e94e6a7a1a880be8cb74b4bdcb1a9b500b7e22cf3a` |
| New runner delta source | `00983820d0bc53affdf838db03cb2a7a97b09ccd7d2ad87dde8af45af8ab3815` |
| Actual admission | `3dbb9646745c6fc07bfad515486448d9c9f2f18cd8b896bc9ba1fd26fed502ad` |
| Generated behavior | `1e4828acc774bce728fc70e66bf2c48e5e87b7f6d904d66f305ad187ebe7e132` |
| Publication and actual loader | `25b4dfc33f85f71a41b02e7b02d42cf9fcb4fef2fbeed95131c54a2a43a4606c` |
| Independent serialization | `0cf528440298197f35cda34877538e8a965dc40abcee872cd87a67a874513f7a` |
| Final generated join | `dd93e3e2873348594f6676db1aa770790ac87815fa1206f392f94671a2ec57cd` |

The codec algorithm owner independently reviews only the later integration and actual generated path that other authors changed; the original codec algorithm and original native harness are inherited through separate independent reports. The new runner-delta reviewer inherits the previous independent full-runner review because that reviewer authored the predecessor runner. Publication and behavior scopes remain separate. No author preparation is relabeled as independent acceptance.

### 8.2 Exact retained artifact identities

| Artifact | Bytes | SHA-256 |
| --- | ---: | --- |
| Original fixed PE | 66,560 | `c55e88525dc6cdcc106fa05f28cafbaf72e4e43bec8aafe90effcfa7ac2ad43e` |
| Retained Contracts | 1,350,144 | `7d0009720220cb14860aa0a53a1a05526918bbe2c54676f18d4f6f9602be64bc` |
| Original C10 business source | 3,491 | `eec8423f30dbda85389206c6748393fc7cfb0fc35b1df48f8e450d3610fd6f99` |
| Codec definitions | 340,511 | `087de4af99614c7761763517e5a5048c4e129b49769c0e79bc46c813ac0e3eca` |
| New original-input request | 2,442 | `5721eaed8e6ad188d6603a9433b60a25c1d854bb13b07b3a38bfdc47741f2f76` |
| canonical | 2,338,627 | `5da59474509b019e06ef90fc0cd93f113c8467e5eae3e8f7be356a107e1b4ffd` |
| proof | 7,893 | `d824b580b242a2bea065ccedafe8df1d82c82df4b7abbf9d2829d308bd75c3d8` |
| manifest | 535,154 | `8860c406f9649a803c779e297d57e25dba71fff20e81a89ce167613f56251e8a` |
| runtime | 91,382 | `2d18121b56530986cfbcd5fe664650d4d6842a4e3ea0df37063921f0f63297e5` |
| identity | 6,036 | `128c7e7a4bf24938f76009bb71476d0e9b921b75bf6f1994df2cadd9656b5ac7` |
| NativeReference/ordinary | 291,109 | `f8129f8128db4358a59201b2949deb0c80dba8a617e55b59640d4597ded0553a` |
| NativeReference/compact | 271,306 | `61ccb9e2690f59cf0f5b2410826b1b4fdd5edf441388ecd0dc85f286737ad705` |
| System.Private.CoreLib/ordinary | 270,485 | `492c291f3de76bddce5e4f6bc475209293db1006c30ef0f6998e33963ef44ca1` |
| System.Private.CoreLib/compact | 260,911 | `63217890c316a66c1ca8e2903ef4b2d8ef281ce6f75791b05f37c6be866299cb` |

The fixture MVID remains `2cb24410-f19a-4757-96e4-2ba8601bb8d3`. The retained CoreLib remains `44c059630500c14dff53fea4d8f9fa7b52bc4a2311787ec04d9ec631cfdf1974`, MVID `c12b3b25-0721-492f-92ae-ae6f3dce20c4`. The exact Node executable is v24.22.3, SHA-256 `acbe4b8d9153b841ed0697cbfc4f93e767386620edb745ab9358306c0a6f31aa`. Exact response files, local runtime configs, source/ref inventories and saved build images are bound by the corresponding independent build/raw reports. Temporary harnesses, implementation sources, output modules, binaries and raw reports stay outside this repository.

### 8.3 Actual executed command vectors

These are the actual argv arrays from retained receipts, not future execution credit. The source sets and response files are fixed by the reviewed closure. Existing attempt paths are immutable and must not be overwritten; a deliberate future reproduction needs a fresh output directory and new input seals. No command below rebuilds the original business PE.

**Standalone 01-compile**

```json
[
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll",
  "-noconfig",
  "@/workspace/scratch/fb50e887a06b/research/identity-codec-next-01/attempt-01/compile.rsp"
]
```

**Standalone 02-clr**

```json
[
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
  "/workspace/scratch/fb50e887a06b/research/identity-codec-next-01/attempt-01/bin/IdentityCodecPrototype.dll",
  "/workspace/scratch/fb50e887a06b/research/identity-codec-next-01/vectors.json",
  "/workspace/scratch/fb50e887a06b/research/identity-codec-next-01/attempt-01/observed-clr.json"
]
```

**Standalone 03-js**

```json
[
  "/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node",
  "--experimental-loader",
  "/workspace/scratch/fb50e887a06b/research/identity-codec-next-01/recording-loader.mjs",
  "/workspace/scratch/fb50e887a06b/research/identity-codec-next-01/run-vectors.mjs",
  "/workspace/scratch/fb50e887a06b/research/identity-codec-next-01/vectors.json",
  "/workspace/scratch/fb50e887a06b/research/identity-codec-next-01/attempt-01/observed-js.json"
]
```

**Core protocol compilation**

```json
[
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll",
  "/noconfig",
  "@/workspace/scratch/fb50e887a06b/research/identity-tree-core-01/protocol/compile.rsp"
]
```

**Core producer compilation**

```json
[
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll",
  "/noconfig",
  "@/workspace/scratch/fb50e887a06b/research/identity-tree-core-01/producer/compile.rsp"
]
```

**Core verifier compilation**

```json
[
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/sdk/11.0.100/Roslyn/bincore/csc.dll",
  "/noconfig",
  "@/workspace/scratch/fb50e887a06b/research/identity-tree-core-01/verifier/compile.rsp"
]
```

**Actual producer**

```json
[
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
  "/workspace/scratch/fb50e887a06b/research/identity-tree-core-01/producer/bin/Release/net11.0/Producer.dll",
  "/workspace/scratch/fb50e887a06b/research/identity-tree-generated-next-01/request.json",
  "/workspace/scratch/fb50e887a06b/research/identity-tree-generated-next-01/producer-attempt-01/import"
]
```

**Actual verifier**

```json
[
  "/workspace/scratch/1edf5171db7e/tools/dotnet11/dotnet",
  "/workspace/scratch/fb50e887a06b/research/identity-tree-core-01/verifier/bin/Release/net11.0/Verifier.dll",
  "/workspace/scratch/fb50e887a06b/research/identity-tree-generated-next-01/producer-attempt-01/import/canonical.json",
  "/workspace/scratch/fb50e887a06b/research/identity-tree-generated-next-01/verifier-attempt-01/verified"
]
```

**Actual consumer**

```json
[
  "/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node",
  "--experimental-loader",
  "/workspace/scratch/fb50e887a06b/research/native-callable-affected-01/execution/capture-loader.mjs",
  "/workspace/scratch/fb50e887a06b/research/identity-tree-core-01/consumer.mjs",
  "/workspace/scratch/fb50e887a06b/research/identity-tree-generated-next-01/verifier-attempt-01/verified/canonical.c03.json",
  "/workspace/scratch/fb50e887a06b/research/identity-tree-generated-next-01/consumer-attempt-01/publication",
  "/workspace/scratch/fb50e887a06b/research/identity-tree-generated-next-01/verifier-attempt-01/verified/proof.json"
]
```

**Actual ordinary**

```json
[
  "/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node",
  "--experimental-loader",
  "/workspace/scratch/fb50e887a06b/research/native-callable-affected-01/execution/capture-loader.mjs",
  "/workspace/scratch/fb50e887a06b/research/identity-tree-generated-next-01/run-generated.mjs",
  "/workspace/scratch/fb50e887a06b/research/identity-tree-generated-next-01/consumer-attempt-01/publication/manifest.json",
  "/workspace/scratch/fb50e887a06b/research/identity-tree-generated-next-01/verifier-attempt-01/verified/canonical.c03.json",
  "/workspace/scratch/fb50e887a06b/research/identity-tree-generated-next-01/verifier-attempt-01/verified/proof.json",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-reference-next-01/cases.json",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-reference-next-01/attempt-01/observed.json",
  "ordinary",
  "/workspace/scratch/fb50e887a06b/research/identity-tree-generated-next-01/ordinary-attempt-01/observed.json"
]
```

**Actual compact**

```json
[
  "/opt/codex/runtimes/codex-primary-runtime/dependencies/node/bin/node",
  "--experimental-loader",
  "/workspace/scratch/fb50e887a06b/research/native-callable-affected-01/execution/capture-loader.mjs",
  "/workspace/scratch/fb50e887a06b/research/identity-tree-generated-next-01/run-generated.mjs",
  "/workspace/scratch/fb50e887a06b/research/identity-tree-generated-next-01/consumer-attempt-01/publication/manifest.json",
  "/workspace/scratch/fb50e887a06b/research/identity-tree-generated-next-01/verifier-attempt-01/verified/canonical.c03.json",
  "/workspace/scratch/fb50e887a06b/research/identity-tree-generated-next-01/verifier-attempt-01/verified/proof.json",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-reference-next-01/cases.json",
  "/workspace/scratch/fb50e887a06b/research/c10-dispose-reference-next-01/attempt-01/observed.json",
  "compact",
  "/workspace/scratch/fb50e887a06b/research/identity-tree-generated-next-01/compact-attempt-01/observed.json"
]
```

All eleven command vectors describe exactly one standalone build, one codec CLR process, one codec JS process, three integrated component compilations and the first Producer/Verifier/Consumer/ordinary/compact processes. The compiler executable comes from SDK 11.0.100 and the reference process from runtime 11.0.0 with roll-forward disabled. Loader-log environment and exact before/after seals are in the corresponding execution gate; they are not inferred from argv alone. No old fixture reference or old suite is rerun.


The exact case definitions below are source-defined inputs and expectations. Their historical `SourceOnly` and boundary text describe their preparation state; later executions are established by the separate receipts and reviewed observations above. The original C10 business input and its five disposal definitions are inherited exactly from the preceding article, avoiding a second business oracle. The new full request is included to make root selection, fixed inputs and runtime-source binding explicit.

### 8.4 Complete standalone positive definitions

```json
{
  "Identity": "identity-codec-next-01/positive-vectors/1",
  "SourceOnly": true,
  "Limits": {
    "MaxDepth": 32,
    "MaxNodes": 4096,
    "MaxCodeUnits": 65536,
    "MaxCanonicalBytes": 327680,
    "MaxLegacyUnits": 1048576
  },
  "Vectors": [
    {
      "Id": "empty-frame",
      "Input": [
        0
      ],
      "MetadataRecipe": null,
      "PhysicalBinding": null,
      "Expected": {
        "Canonical": "[1,\"u16hex\",[0]]",
        "CanonicalSha256": "7b5a6ba79a38db9907c902c0900082d9320511c74cc508bf1195e17ff6119467",
        "Shape": {
          "Nodes": 1,
          "Frames": 1,
          "Atoms": 0,
          "CodeUnits": 0,
          "MaxDepth": 1,
          "CanonicalBytes": 16
        },
        "LegacyCodeUnits": 5,
        "LegacyUtf16LeSha256": "19e4537561dd1d0acdf800661eadfeab8dd0bdb936ccb59423214f7f44add4d4",
        "PhysicalLegacyExact": null
      }
    },
    {
      "Id": "empty-atom",
      "Input": [
        1,
        []
      ],
      "MetadataRecipe": null,
      "PhysicalBinding": null,
      "Expected": {
        "Canonical": "[1,\"u16hex\",[1,\"\"]]",
        "CanonicalSha256": "5532219c746dfde08360553b09578e2719889580b80b321a3e869bc18babb22e",
        "Shape": {
          "Nodes": 1,
          "Frames": 0,
          "Atoms": 1,
          "CodeUnits": 0,
          "MaxDepth": 1,
          "CanonicalBytes": 19
        },
        "LegacyCodeUnits": 0,
        "LegacyUtf16LeSha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
        "PhysicalLegacyExact": null
      }
    },
    {
      "Id": "one-empty-atom",
      "Input": [
        0,
        [
          1,
          []
        ]
      ],
      "MetadataRecipe": null,
      "PhysicalBinding": null,
      "Expected": {
        "Canonical": "[1,\"u16hex\",[0,[1,\"\"]]]",
        "CanonicalSha256": "5d1e27608748b57fa5f80fb9fb5412c12581a1a1cbc8b3e2e5dbd5718fabd16e",
        "Shape": {
          "Nodes": 2,
          "Frames": 1,
          "Atoms": 1,
          "CodeUnits": 0,
          "MaxDepth": 2,
          "CanonicalBytes": 23
        },
        "LegacyCodeUnits": 7,
        "LegacyUtf16LeSha256": "4dba058482c84abd0f62eb40ae758968fb192a22a44cde3b0f9559fa02d329bf",
        "PhysicalLegacyExact": null
      }
    },
    {
      "Id": "one-empty-child-frame",
      "Input": [
        0,
        [
          0
        ]
      ],
      "MetadataRecipe": null,
      "PhysicalBinding": null,
      "Expected": {
        "Canonical": "[1,\"u16hex\",[0,[0]]]",
        "CanonicalSha256": "4935e4cc1fe21cb0570c5b54c332f2a90d4bdafb0e6de161cc8728448f6c611d",
        "Shape": {
          "Nodes": 2,
          "Frames": 2,
          "Atoms": 0,
          "CodeUnits": 0,
          "MaxDepth": 2,
          "CanonicalBytes": 20
        },
        "LegacyCodeUnits": 27,
        "LegacyUtf16LeSha256": "be71dd7fe36e764a22c6a5d9148087a33c12bdb166ce22764505704100da5806",
        "PhysicalLegacyExact": null
      }
    },
    {
      "Id": "literal-f1-child-text",
      "Input": [
        0,
        [
          1,
          [
            70,
            49,
            58,
            48,
            58
          ]
        ]
      ],
      "MetadataRecipe": null,
      "PhysicalBinding": null,
      "Expected": {
        "Canonical": "[1,\"u16hex\",[0,[1,\"00460031003a0030003a\"]]]",
        "CanonicalSha256": "68a919a625264f3a9007039d970ebb3238a59590b7fd5a28ddb8ec785d87a69f",
        "Shape": {
          "Nodes": 2,
          "Frames": 1,
          "Atoms": 1,
          "CodeUnits": 5,
          "MaxDepth": 2,
          "CanonicalBytes": 43
        },
        "LegacyCodeUnits": 27,
        "LegacyUtf16LeSha256": "be71dd7fe36e764a22c6a5d9148087a33c12bdb166ce22764505704100da5806",
        "PhysicalLegacyExact": null
      }
    },
    {
      "Id": "literal-json-child-text",
      "Input": [
        0,
        [
          1,
          [
            91,
            49,
            44,
            34,
            117,
            49,
            54,
            104,
            101,
            120,
            34,
            44,
            91,
            48,
            93,
            93
          ]
        ]
      ],
      "MetadataRecipe": null,
      "PhysicalBinding": null,
      "Expected": {
        "Canonical": "[1,\"u16hex\",[0,[1,\"005b0031002c00220075003100360068006500780022002c005b0030005d005d\"]]]",
        "CanonicalSha256": "b87aa3c48cefd480fe88114c084da7556d3fb55c2676c53167ac623a40738f67",
        "Shape": {
          "Nodes": 2,
          "Frames": 1,
          "Atoms": 1,
          "CodeUnits": 16,
          "MaxDepth": 2,
          "CanonicalBytes": 87
        },
        "LegacyCodeUnits": 72,
        "LegacyUtf16LeSha256": "a4c53579481c9f4981233f0b9907a757c3b74440eab4d93a9c9910608724d636",
        "PhysicalLegacyExact": null
      }
    },
    {
      "Id": "delimiters-quotes-controls",
      "Input": [
        1,
        [
          58,
          48,
          10,
          0,
          34,
          92,
          9,
          13,
          127
        ]
      ],
      "MetadataRecipe": null,
      "PhysicalBinding": null,
      "Expected": {
        "Canonical": "[1,\"u16hex\",[1,\"003a0030000a00000022005c0009000d007f\"]]",
        "CanonicalSha256": "0e706ba5f3c0eaa76ad39697cda55837386ebfdbb5e0c9bf2a47f48f82a0ad04",
        "Shape": {
          "Nodes": 1,
          "Frames": 0,
          "Atoms": 1,
          "CodeUnits": 9,
          "MaxDepth": 1,
          "CanonicalBytes": 55
        },
        "LegacyCodeUnits": 9,
        "LegacyUtf16LeSha256": "3fba4ba825a997dd5085e4214fb95f012b43b94c01ce404c0ac7f106ea9b1c4d",
        "PhysicalLegacyExact": null
      }
    },
    {
      "Id": "bmp-sample",
      "Input": [
        1,
        [
          20013,
          25991,
          233
        ]
      ],
      "MetadataRecipe": null,
      "PhysicalBinding": null,
      "Expected": {
        "Canonical": "[1,\"u16hex\",[1,\"4e2d658700e9\"]]",
        "CanonicalSha256": "87f7f9ad013fd7e3afc60fddac460deda5f99b6776a7d74a1d184d3bb248be37",
        "Shape": {
          "Nodes": 1,
          "Frames": 0,
          "Atoms": 1,
          "CodeUnits": 3,
          "MaxDepth": 1,
          "CanonicalBytes": 31
        },
        "LegacyCodeUnits": 3,
        "LegacyUtf16LeSha256": "2d8533cd9f02ee7b2f5bce2b4180e8949de3bb9cc98e595bc7939907ef6d8031",
        "PhysicalLegacyExact": null
      }
    },
    {
      "Id": "nfc-eacute",
      "Input": [
        1,
        [
          233
        ]
      ],
      "MetadataRecipe": null,
      "PhysicalBinding": null,
      "Expected": {
        "Canonical": "[1,\"u16hex\",[1,\"00e9\"]]",
        "CanonicalSha256": "80fa3b2829ce587c63e8f1f6ebfb5e16a79708a62da06a2ebba14f64c0e55dcc",
        "Shape": {
          "Nodes": 1,
          "Frames": 0,
          "Atoms": 1,
          "CodeUnits": 1,
          "MaxDepth": 1,
          "CanonicalBytes": 23
        },
        "LegacyCodeUnits": 1,
        "LegacyUtf16LeSha256": "63e3c807f93f669a2625f37ee673726c36ef3e99b6b7db02c910be25087e0f9c",
        "PhysicalLegacyExact": null
      }
    },
    {
      "Id": "nfd-eacute",
      "Input": [
        1,
        [
          101,
          769
        ]
      ],
      "MetadataRecipe": null,
      "PhysicalBinding": null,
      "Expected": {
        "Canonical": "[1,\"u16hex\",[1,\"00650301\"]]",
        "CanonicalSha256": "80efe95a9ed0dc67313603f18b24a31156deb1d69bc8009a0053285e26e67b8f",
        "Shape": {
          "Nodes": 1,
          "Frames": 0,
          "Atoms": 1,
          "CodeUnits": 2,
          "MaxDepth": 1,
          "CanonicalBytes": 27
        },
        "LegacyCodeUnits": 2,
        "LegacyUtf16LeSha256": "0daf794b411b8bce66b31dc3737050ca125b449f1fbfcac54dd165fb519ea152",
        "PhysicalLegacyExact": null
      }
    },
    {
      "Id": "paired-surrogate",
      "Input": [
        1,
        [
          55357,
          56832
        ]
      ],
      "MetadataRecipe": null,
      "PhysicalBinding": null,
      "Expected": {
        "Canonical": "[1,\"u16hex\",[1,\"d83dde00\"]]",
        "CanonicalSha256": "cdecb3f15b6c14554c9bcc5fe81039ebfeb0e840a74059b2a9d23dcb7fecbcd7",
        "Shape": {
          "Nodes": 1,
          "Frames": 0,
          "Atoms": 1,
          "CodeUnits": 2,
          "MaxDepth": 1,
          "CanonicalBytes": 27
        },
        "LegacyCodeUnits": 2,
        "LegacyUtf16LeSha256": "81c96284b596ed3155a3f0f11da0dd13494dc91618323a3bff4c9701229015cc",
        "PhysicalLegacyExact": null
      }
    },
    {
      "Id": "lone-high",
      "Input": [
        1,
        [
          55357
        ]
      ],
      "MetadataRecipe": null,
      "PhysicalBinding": null,
      "Expected": {
        "Canonical": "[1,\"u16hex\",[1,\"d83d\"]]",
        "CanonicalSha256": "c3244a3ccfcac856b8ae9079069ad2256dde37fc2af11eff02777922d4de61df",
        "Shape": {
          "Nodes": 1,
          "Frames": 0,
          "Atoms": 1,
          "CodeUnits": 1,
          "MaxDepth": 1,
          "CanonicalBytes": 23
        },
        "LegacyCodeUnits": 1,
        "LegacyUtf16LeSha256": "c960f09cfe75e9a56f97b04ec02553be742dc5a00d66b06e0adf8f9187242385",
        "PhysicalLegacyExact": null
      }
    },
    {
      "Id": "lone-low",
      "Input": [
        1,
        [
          56832
        ]
      ],
      "MetadataRecipe": null,
      "PhysicalBinding": null,
      "Expected": {
        "Canonical": "[1,\"u16hex\",[1,\"de00\"]]",
        "CanonicalSha256": "3201760d15d27cdf46801242d0ff65bc6b9ae603ca2cf045c5fee72c53c434e7",
        "Shape": {
          "Nodes": 1,
          "Frames": 0,
          "Atoms": 1,
          "CodeUnits": 1,
          "MaxDepth": 1,
          "CanonicalBytes": 23
        },
        "LegacyCodeUnits": 1,
        "LegacyUtf16LeSha256": "c8d4f509baf51eddf1028d6a1eb27c44046ec1db82d3b795fd123607277068e8",
        "PhysicalLegacyExact": null
      }
    },
    {
      "Id": "surrogate-unit-sequence",
      "Input": [
        1,
        [
          55296,
          57343,
          55296,
          65,
          56320,
          56319,
          57343
        ]
      ],
      "MetadataRecipe": null,
      "PhysicalBinding": null,
      "Expected": {
        "Canonical": "[1,\"u16hex\",[1,\"d800dfffd8000041dc00dbffdfff\"]]",
        "CanonicalSha256": "b33db40234d47b426ff071b61b8cb81f4d6326ea96ea8d475f0649449ad6b615",
        "Shape": {
          "Nodes": 1,
          "Frames": 0,
          "Atoms": 1,
          "CodeUnits": 7,
          "MaxDepth": 1,
          "CanonicalBytes": 47
        },
        "LegacyCodeUnits": 7,
        "LegacyUtf16LeSha256": "7f43dffaa00e2e769f8aac2e856cca4fe846275cdb16b9ba415ebe538033530c",
        "PhysicalLegacyExact": null
      }
    },
    {
      "Id": "boundary-units",
      "Input": [
        1,
        [
          0,
          55295,
          55296,
          56319,
          56320,
          57343,
          57344,
          65535
        ]
      ],
      "MetadataRecipe": null,
      "PhysicalBinding": null,
      "Expected": {
        "Canonical": "[1,\"u16hex\",[1,\"0000d7ffd800dbffdc00dfffe000ffff\"]]",
        "CanonicalSha256": "5ef76aafec951317584ba35d37e32085cf29bcdd4d83d9e7226db26ab7bc8b29",
        "Shape": {
          "Nodes": 1,
          "Frames": 0,
          "Atoms": 1,
          "CodeUnits": 8,
          "MaxDepth": 1,
          "CanonicalBytes": 51
        },
        "LegacyCodeUnits": 8,
        "LegacyUtf16LeSha256": "b77ecd38a947e82860796523df32e85c594c0e64e3203452a6232ceae356c982",
        "PhysicalLegacyExact": null
      }
    },
    {
      "Id": "ordered-a-b",
      "Input": [
        0,
        [
          1,
          [
            65
          ]
        ],
        [
          1,
          [
            66
          ]
        ]
      ],
      "MetadataRecipe": null,
      "PhysicalBinding": null,
      "Expected": {
        "Canonical": "[1,\"u16hex\",[0,[1,\"0041\"],[1,\"0042\"]]]",
        "CanonicalSha256": "f58f83fde7e4383949c08a5763ae743df9330da021a3e1d59ac4b98f330c272d",
        "Shape": {
          "Nodes": 3,
          "Frames": 1,
          "Atoms": 2,
          "CodeUnits": 2,
          "MaxDepth": 2,
          "CanonicalBytes": 38
        },
        "LegacyCodeUnits": 17,
        "LegacyUtf16LeSha256": "086f8a41e92c21b063044ff02e354924bb94ab343e6e4be25ff56d6000dfce97",
        "PhysicalLegacyExact": null
      }
    },
    {
      "Id": "ordered-b-a",
      "Input": [
        0,
        [
          1,
          [
            66
          ]
        ],
        [
          1,
          [
            65
          ]
        ]
      ],
      "MetadataRecipe": null,
      "PhysicalBinding": null,
      "Expected": {
        "Canonical": "[1,\"u16hex\",[0,[1,\"0042\"],[1,\"0041\"]]]",
        "CanonicalSha256": "a95007c896be8865d71d5d1d93e51da531f5d72fb13d17553726d97cb8095cf7",
        "Shape": {
          "Nodes": 3,
          "Frames": 1,
          "Atoms": 2,
          "CodeUnits": 2,
          "MaxDepth": 2,
          "CanonicalBytes": 38
        },
        "LegacyCodeUnits": 17,
        "LegacyUtf16LeSha256": "ed325cb35d4d7c97c07bef9d4d51ce94126381e725ce85d0addec0a181815854",
        "PhysicalLegacyExact": null
      }
    },
    {
      "Id": "deep-eight",
      "Input": [
        0,
        [
          0,
          [
            0,
            [
              0,
              [
                0,
                [
                  0,
                  [
                    0,
                    [
                      0,
                      [
                        1,
                        [
                          120
                        ]
                      ]
                    ]
                  ]
                ]
              ]
            ]
          ]
        ]
      ],
      "MetadataRecipe": null,
      "PhysicalBinding": null,
      "Expected": {
        "Canonical": "[1,\"u16hex\",[0,[0,[0,[0,[0,[0,[0,[0,[1,\"0078\"]]]]]]]]]]",
        "CanonicalSha256": "59ded7b935d21318e8048cdcbfcdf8c0a4a35a7b332045a668a122f98a7de9cd",
        "Shape": {
          "Nodes": 9,
          "Frames": 8,
          "Atoms": 1,
          "CodeUnits": 1,
          "MaxDepth": 9,
          "CanonicalBytes": 55
        },
        "LegacyCodeUnits": 224279,
        "LegacyUtf16LeSha256": "de80a6c5b3ed6e2c30b45cfc216d7d7d397aa311ab308eafeec9bcd839ab46c6",
        "PhysicalLegacyExact": null
      }
    },
    {
      "Id": "metadata-type",
      "Input": [
        0,
        [
          1,
          [
            84,
            121,
            112,
            101
          ]
        ],
        [
          1,
          [
            82,
            101,
            116,
            97,
            105,
            110,
            101,
            100,
            82,
            101,
            97,
            100,
            78,
            101,
            120,
            116,
            48,
            49
          ]
        ],
        [
          1,
          [
            78,
            97,
            116,
            105,
            118,
            101,
            67,
            49,
            48,
            66,
            111,
            100,
            121,
            83,
            116,
            114,
            101,
            97,
            109
          ]
        ]
      ],
      "MetadataRecipe": {
        "Kind": "Type",
        "Namespace": [
          82,
          101,
          116,
          97,
          105,
          110,
          101,
          100,
          82,
          101,
          97,
          100,
          78,
          101,
          120,
          116,
          48,
          49
        ],
        "Name": [
          78,
          97,
          116,
          105,
          118,
          101,
          67,
          49,
          48,
          66,
          111,
          100,
          121,
          83,
          116,
          114,
          101,
          97,
          109
        ]
      },
      "PhysicalBinding": {
        "Kind": "TypeDef",
        "Pe": {
          "path": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll",
          "realPath": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll",
          "sha256": "c55e88525dc6cdcc106fa05f28cafbaf72e4e43bec8aafe90effcfa7ac2ad43e",
          "bytes": 66560
        },
        "Token": "0x02000014",
        "Canonical": "F1:3:4:005400790070006518:00520065007400610069006e006500640052006500610064004e0065007800740030003119:004e006100740069007600650043003100300042006f0064007900530074007200650061006d",
        "Sha256": "3db2100050c085f3b536744b4c69c033635883857c1778bfd6be377381f8e8e7",
        "Name": "RetainedReadNext01.NativeC10BodyStream"
      },
      "Expected": {
        "Canonical": "[1,\"u16hex\",[0,[1,\"0054007900700065\"],[1,\"00520065007400610069006e006500640052006500610064004e00650078007400300031\"],[1,\"004e006100740069007600650043003100300042006f0064007900530074007200650061006d\"]]]",
        "CanonicalSha256": "c3d8a1f135d5965c5ac5306e741c38900973da702bae5f554582ea1835ec16f0",
        "Shape": {
          "Nodes": 4,
          "Frames": 1,
          "Atoms": 3,
          "CodeUnits": 41,
          "MaxDepth": 2,
          "CanonicalBytes": 201
        },
        "LegacyCodeUnits": 177,
        "LegacyUtf16LeSha256": "89098485ca9a5449041059e4f83fd6be602e630eb31165add18ac0610ba3cd52",
        "PhysicalLegacyExact": true
      }
    },
    {
      "Id": "metadata-nested-type",
      "Input": [
        0,
        [
          1,
          [
            78,
            101,
            115,
            116,
            101,
            100,
            84,
            121,
            112,
            101
          ]
        ],
        [
          0,
          [
            1,
            [
              84,
              121,
              112,
              101
            ]
          ],
          [
            1,
            [
              82,
              101,
              116,
              97,
              105,
              110,
              101,
              100,
              82,
              101,
              97,
              100,
              78,
              101,
              120,
              116,
              48,
              49
            ]
          ],
          [
            1,
            [
              78,
              97,
              116,
              105,
              118,
              101,
              67,
              49,
              48,
              66,
              111,
              100,
              121,
              83,
              116,
              114,
              101,
              97,
              109
            ]
          ]
        ],
        [
          1,
          [
            60,
            68,
            105,
            115,
            112,
            111,
            115,
            101,
            65,
            115,
            121,
            110,
            99,
            62,
            100,
            95,
            95,
            54
          ]
        ]
      ],
      "MetadataRecipe": {
        "Kind": "NestedType",
        "Owner": {
          "Kind": "Type",
          "Namespace": [
            82,
            101,
            116,
            97,
            105,
            110,
            101,
            100,
            82,
            101,
            97,
            100,
            78,
            101,
            120,
            116,
            48,
            49
          ],
          "Name": [
            78,
            97,
            116,
            105,
            118,
            101,
            67,
            49,
            48,
            66,
            111,
            100,
            121,
            83,
            116,
            114,
            101,
            97,
            109
          ]
        },
        "Name": [
          60,
          68,
          105,
          115,
          112,
          111,
          115,
          101,
          65,
          115,
          121,
          110,
          99,
          62,
          100,
          95,
          95,
          54
        ]
      },
      "PhysicalBinding": {
        "Kind": "TypeDef",
        "Pe": {
          "path": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll",
          "realPath": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll",
          "sha256": "c55e88525dc6cdcc106fa05f28cafbaf72e4e43bec8aafe90effcfa7ac2ad43e",
          "bytes": 66560
        },
        "Token": "0x02000020",
        "Canonical": "F1:3:10:004e006500730074006500640054007900700065177:00460031003a0033003a0034003a003000300035003400300030003700390030003000370030003000300036003500310038003a00300030003500320030003000360035003000300037003400300030003600310030003000360039003000300036006500300030003600350030003000360034003000300035003200300030003600350030003000360031003000300036003400300030003400650030003000360035003000300037003800300030003700340030003000330030003000300033003100310039003a003000300034006500300030003600310030003000370034003000300036003900300030003700360030003000360035003000300034003300300030003300310030003000330030003000300034003200300030003600660030003000360034003000300037003900300030003500330030003000370034003000300037003200300030003600350030003000360031003000300036006418:003c0044006900730070006f00730065004100730079006e0063003e0064005f005f0036",
        "Sha256": "2f4a94f15090e0e5054bfea4e805d3c559bcfdf4053133894a8ece28d714f99c",
        "Name": "RetainedReadNext01.NativeC10BodyStream+<DisposeAsync>d__6"
      },
      "Expected": {
        "Canonical": "[1,\"u16hex\",[0,[1,\"004e006500730074006500640054007900700065\"],[0,[1,\"0054007900700065\"],[1,\"00520065007400610069006e006500640052006500610064004e00650078007400300031\"],[1,\"004e006100740069007600650043003100300042006f0064007900530074007200650061006d\"]],[1,\"003c0044006900730070006f00730065004100730079006e0063003e0064005f005f0036\"]]]",
        "CanonicalSha256": "c46f9fdba241912c3fc494196861a89e4d34fba71a5b128a377ebe2e2b0a022f",
        "Shape": {
          "Nodes": 7,
          "Frames": 2,
          "Atoms": 5,
          "CodeUnits": 69,
          "MaxDepth": 3,
          "CanonicalBytes": 331
        },
        "LegacyCodeUnits": 835,
        "LegacyUtf16LeSha256": "cc7864b54208875e49e009651bbcbf635563bc445854127f3733a4956e6c211c",
        "PhysicalLegacyExact": true
      }
    },
    {
      "Id": "metadata-can-read",
      "Input": [
        0,
        [
          1,
          [
            77,
            101,
            116,
            104,
            111,
            100
          ]
        ],
        [
          0,
          [
            1,
            [
              84,
              121,
              112,
              101
            ]
          ],
          [
            1,
            [
              82,
              101,
              116,
              97,
              105,
              110,
              101,
              100,
              82,
              101,
              97,
              100,
              78,
              101,
              120,
              116,
              48,
              49
            ]
          ],
          [
            1,
            [
              78,
              97,
              116,
              105,
              118,
              101,
              67,
              49,
              48,
              66,
              111,
              100,
              121,
              83,
              116,
              114,
              101,
              97,
              109
            ]
          ]
        ],
        [
          1,
          [
            103,
            101,
            116,
            95,
            67,
            97,
            110,
            82,
            101,
            97,
            100
          ]
        ],
        [
          1,
          [
            72,
            97,
            115,
            84,
            104,
            105,
            115
          ]
        ],
        [
          1,
          [
            48
          ]
        ],
        [
          1,
          [
            83,
            116,
            97,
            110,
            100,
            97,
            114,
            100,
            44,
            32,
            72,
            97,
            115,
            84,
            104,
            105,
            115
          ]
        ],
        [
          0,
          [
            1,
            [
              80,
              114,
              105,
              109,
              105,
              116,
              105,
              118,
              101
            ]
          ],
          [
            1,
            [
              83,
              121,
              115,
              116,
              101,
              109,
              46,
              66,
              111,
              111,
              108,
              101,
              97,
              110
            ]
          ]
        ]
      ],
      "MetadataRecipe": {
        "Kind": "Method",
        "Owner": {
          "Kind": "Type",
          "Namespace": [
            82,
            101,
            116,
            97,
            105,
            110,
            101,
            100,
            82,
            101,
            97,
            100,
            78,
            101,
            120,
            116,
            48,
            49
          ],
          "Name": [
            78,
            97,
            116,
            105,
            118,
            101,
            67,
            49,
            48,
            66,
            111,
            100,
            121,
            83,
            116,
            114,
            101,
            97,
            109
          ]
        },
        "Name": [
          103,
          101,
          116,
          95,
          67,
          97,
          110,
          82,
          101,
          97,
          100
        ],
        "IsStatic": false,
        "GenericArity": 0,
        "Convention": [
          83,
          116,
          97,
          110,
          100,
          97,
          114,
          100,
          44,
          32,
          72,
          97,
          115,
          84,
          104,
          105,
          115
        ],
        "Return": {
          "Kind": "Primitive",
          "FullName": [
            83,
            121,
            115,
            116,
            101,
            109,
            46,
            66,
            111,
            111,
            108,
            101,
            97,
            110
          ]
        },
        "Parameters": []
      },
      "PhysicalBinding": {
        "Kind": "MethodDef",
        "Pe": {
          "path": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll",
          "realPath": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll",
          "sha256": "c55e88525dc6cdcc106fa05f28cafbaf72e4e43bec8aafe90effcfa7ac2ad43e",
          "bytes": 66560
        },
        "Token": "0x060000c5",
        "Canonical": "F1:7:6:004d006500740068006f0064177:00460031003a0033003a0034003a003000300035003400300030003700390030003000370030003000300036003500310038003a00300030003500320030003000360035003000300037003400300030003600310030003000360039003000300036006500300030003600350030003000360034003000300035003200300030003600350030003000360031003000300036003400300030003400650030003000360035003000300037003800300030003700340030003000330030003000300033003100310039003a003000300034006500300030003600310030003000370034003000300036003900300030003700360030003000360035003000300034003300300030003300310030003000330030003000300034003200300030003600660030003000360034003000300037003900300030003500330030003000370034003000300037003200300030003600350030003000360031003000300036006411:006700650074005f00430061006e00520065006100647:00480061007300540068006900731:003017:005300740061006e0064006100720064002c00200048006100730054006800690073102:00460031003a0032003a0039003a00300030003500300030003000370032003000300036003900300030003600640030003000360039003000300037003400300030003600390030003000370036003000300036003500310034003a00300030003500330030003000370039003000300037003300300030003700340030003000360035003000300036006400300030003200650030003000340032003000300036006600300030003600660030003000360063003000300036003500300030003600310030003000360065",
        "Sha256": "31576653b37b1458265173bd3b04ba389468f499d14b6226ce742ef9407c96bd",
        "RawSignature": "200002",
        "Name": "get_CanRead"
      },
      "Expected": {
        "Canonical": "[1,\"u16hex\",[0,[1,\"004d006500740068006f0064\"],[0,[1,\"0054007900700065\"],[1,\"00520065007400610069006e006500640052006500610064004e00650078007400300031\"],[1,\"004e006100740069007600650043003100300042006f0064007900530074007200650061006d\"]],[1,\"006700650074005f00430061006e0052006500610064\"],[1,\"0048006100730054006800690073\"],[1,\"0030\"],[1,\"005300740061006e0064006100720064002c00200048006100730054006800690073\"],[0,[1,\"005000720069006d00690074006900760065\"],[1,\"00530079007300740065006d002e0042006f006f006c00650061006e\"]]]]",
        "CanonicalSha256": "0627cb66cc94d1dae17899a7f2ca4c0e59881c7c09740fb6f9002f84bb5caf57",
        "Shape": {
          "Nodes": 13,
          "Frames": 3,
          "Atoms": 10,
          "CodeUnits": 106,
          "MaxDepth": 3,
          "CanonicalBytes": 518
        },
        "LegacyCodeUnits": 1309,
        "LegacyUtf16LeSha256": "929919f151d0d101ae94c4e57e082ff4b7511c2fcac0cc7b27b48d9d76a7e927",
        "PhysicalLegacyExact": true
      }
    },
    {
      "Id": "metadata-state-field",
      "Input": [
        0,
        [
          1,
          [
            70,
            105,
            101,
            108,
            100
          ]
        ],
        [
          0,
          [
            1,
            [
              78,
              101,
              115,
              116,
              101,
              100,
              84,
              121,
              112,
              101
            ]
          ],
          [
            0,
            [
              1,
              [
                84,
                121,
                112,
                101
              ]
            ],
            [
              1,
              [
                82,
                101,
                116,
                97,
                105,
                110,
                101,
                100,
                82,
                101,
                97,
                100,
                78,
                101,
                120,
                116,
                48,
                49
              ]
            ],
            [
              1,
              [
                78,
                97,
                116,
                105,
                118,
                101,
                67,
                49,
                48,
                66,
                111,
                100,
                121,
                83,
                116,
                114,
                101,
                97,
                109
              ]
            ]
          ],
          [
            1,
            [
              60,
              68,
              105,
              115,
              112,
              111,
              115,
              101,
              65,
              115,
              121,
              110,
              99,
              62,
              100,
              95,
              95,
              54
            ]
          ]
        ],
        [
          1,
          [
            60,
            62,
            49,
            95,
            95,
            115,
            116,
            97,
            116,
            101
          ]
        ],
        [
          1,
          [
            73,
            110,
            115,
            116,
            97,
            110,
            99,
            101
          ]
        ],
        [
          0,
          [
            1,
            [
              80,
              114,
              105,
              109,
              105,
              116,
              105,
              118,
              101
            ]
          ],
          [
            1,
            [
              83,
              121,
              115,
              116,
              101,
              109,
              46,
              73,
              110,
              116,
              51,
              50
            ]
          ]
        ]
      ],
      "MetadataRecipe": {
        "Kind": "Field",
        "Owner": {
          "Kind": "NestedType",
          "Owner": {
            "Kind": "Type",
            "Namespace": [
              82,
              101,
              116,
              97,
              105,
              110,
              101,
              100,
              82,
              101,
              97,
              100,
              78,
              101,
              120,
              116,
              48,
              49
            ],
            "Name": [
              78,
              97,
              116,
              105,
              118,
              101,
              67,
              49,
              48,
              66,
              111,
              100,
              121,
              83,
              116,
              114,
              101,
              97,
              109
            ]
          },
          "Name": [
            60,
            68,
            105,
            115,
            112,
            111,
            115,
            101,
            65,
            115,
            121,
            110,
            99,
            62,
            100,
            95,
            95,
            54
          ]
        },
        "Name": [
          60,
          62,
          49,
          95,
          95,
          115,
          116,
          97,
          116,
          101
        ],
        "IsStatic": false,
        "FieldType": {
          "Kind": "Primitive",
          "FullName": [
            83,
            121,
            115,
            116,
            101,
            109,
            46,
            73,
            110,
            116,
            51,
            50
          ]
        }
      },
      "PhysicalBinding": {
        "Kind": "Field",
        "Pe": {
          "path": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll",
          "realPath": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll",
          "sha256": "c55e88525dc6cdcc106fa05f28cafbaf72e4e43bec8aafe90effcfa7ac2ad43e",
          "bytes": 66560
        },
        "Token": "0x040000e7",
        "Canonical": "F1:5:5:004600690065006c0064835:00460031003a0033003a00310030003a0030003000340065003000300036003500300030003700330030003000370034003000300036003500300030003600340030003000350034003000300037003900300030003700300030003000360035003100370037003a00300030003400360030003000330031003000300033006100300030003300330030003000330061003000300033003400300030003300610030003000330030003000300033003000300030003300350030003000330034003000300033003000300030003300300030003000330037003000300033003900300030003300300030003000330030003000300033003700300030003300300030003000330030003000300033003000300030003300360030003000330035003000300033003100300030003300380030003000330061003000300033003000300030003300300030003000330035003000300033003200300030003300300030003000330030003000300033003600300030003300350030003000330030003000300033003000300030003300370030003000330034003000300033003000300030003300300030003000330036003000300033003100300030003300300030003000330030003000300033003600300030003300390030003000330030003000300033003000300030003300360030003000360035003000300033003000300030003300300030003000330036003000300033003500300030003300300030003000330030003000300033003600300030003300340030003000330030003000300033003000300030003300350030003000330032003000300033003000300030003300300030003000330036003000300033003500300030003300300030003000330030003000300033003600300030003300310030003000330030003000300033003000300030003300360030003000330034003000300033003000300030003300300030003000330034003000300036003500300030003300300030003000330030003000300033003600300030003300350030003000330030003000300033003000300030003300370030003000330038003000300033003000300030003300300030003000330037003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330031003000300033003100300030003300390030003000330061003000300033003000300030003300300030003000330034003000300036003500300030003300300030003000330030003000300033003600300030003300310030003000330030003000300033003000300030003300370030003000330034003000300033003000300030003300300030003000330036003000300033003900300030003300300030003000330030003000300033003700300030003300360030003000330030003000300033003000300030003300360030003000330035003000300033003000300030003300300030003000330034003000300033003300300030003300300030003000330030003000300033003300300030003300310030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330034003000300033003200300030003300300030003000330030003000300033003600300030003600360030003000330030003000300033003000300030003300360030003000330034003000300033003000300030003300300030003000330037003000300033003900300030003300300030003000330030003000300033003500300030003300330030003000330030003000300033003000300030003300370030003000330034003000300033003000300030003300300030003000330037003000300033003200300030003300300030003000330030003000300033003600300030003300350030003000330030003000300033003000300030003300360030003000330031003000300033003000300030003300300030003000330036003000300036003400310038003a00300030003300630030003000340034003000300036003900300030003700330030003000370030003000300036006600300030003700330030003000360035003000300034003100300030003700330030003000370039003000300036006500300030003600330030003000330065003000300036003400300030003500660030003000350066003000300033003610:003c003e0031005f005f007300740061007400658:0049006e007300740061006e0063006594:00460031003a0032003a0039003a00300030003500300030003000370032003000300036003900300030003600640030003000360039003000300037003400300030003600390030003000370036003000300036003500310032003a003000300035003300300030003700390030003000370033003000300037003400300030003600350030003000360064003000300032006500300030003400390030003000360065003000300037003400300030003300330030003000330032",
        "Sha256": "77d70ee84db90da4dfd5b854728cff121fc1b219a2e45b20923be2bb75b219df",
        "RawSignature": "0608",
        "Name": "<>1__state"
      },
      "Expected": {
        "Canonical": "[1,\"u16hex\",[0,[1,\"004600690065006c0064\"],[0,[1,\"004e006500730074006500640054007900700065\"],[0,[1,\"0054007900700065\"],[1,\"00520065007400610069006e006500640052006500610064004e00650078007400300031\"],[1,\"004e006100740069007600650043003100300042006f0064007900530074007200650061006d\"]],[1,\"003c0044006900730070006f00730065004100730079006e0063003e0064005f005f0036\"]],[1,\"003c003e0031005f005f00730074006100740065\"],[1,\"0049006e007300740061006e00630065\"],[0,[1,\"005000720069006d00690074006900760065\"],[1,\"00530079007300740065006d002e0049006e007400330032\"]]]]",
        "CanonicalSha256": "1e86a6c7c1577a3bf344f74841bf056eefab2fd16d8238f17e2263dbfd8bb89b",
        "Shape": {
          "Nodes": 14,
          "Frames": 4,
          "Atoms": 10,
          "CodeUnits": 113,
          "MaxDepth": 4,
          "CanonicalBytes": 550
        },
        "LegacyCodeUnits": 3827,
        "LegacyUtf16LeSha256": "f263bdc017ee66d9fe6c0faa71bd0c5e13c5ee944c2f2d43efbe6b040b8d430a",
        "PhysicalLegacyExact": true
      }
    },
    {
      "Id": "native-module-components",
      "Input": [
        0,
        [
          1,
          [
            99,
            49,
            48,
            45,
            100,
            105,
            115,
            112,
            111,
            115,
            101,
            45,
            103,
            101,
            110,
            101,
            114,
            97,
            116,
            101,
            100,
            45,
            110,
            101,
            120,
            116,
            45,
            48,
            49
          ]
        ],
        [
          1,
          [
            78,
            97,
            116,
            105,
            118,
            101,
            82,
            101,
            102,
            101,
            114,
            101,
            110,
            99,
            101
          ]
        ],
        [
          1,
          [
            48,
            46,
            48,
            46,
            48,
            46,
            48
          ]
        ],
        [
          1,
          []
        ],
        [
          1,
          []
        ],
        [
          1,
          [
            78,
            97,
            116,
            105,
            118,
            101,
            82,
            101,
            102,
            101,
            114,
            101,
            110,
            99,
            101,
            46,
            100,
            108,
            108
          ]
        ]
      ],
      "MetadataRecipe": {
        "Kind": "Module",
        "Parts": [
          [
            99,
            49,
            48,
            45,
            100,
            105,
            115,
            112,
            111,
            115,
            101,
            45,
            103,
            101,
            110,
            101,
            114,
            97,
            116,
            101,
            100,
            45,
            110,
            101,
            120,
            116,
            45,
            48,
            49
          ],
          [
            78,
            97,
            116,
            105,
            118,
            101,
            82,
            101,
            102,
            101,
            114,
            101,
            110,
            99,
            101
          ],
          [
            48,
            46,
            48,
            46,
            48,
            46,
            48
          ],
          [],
          [],
          [
            78,
            97,
            116,
            105,
            118,
            101,
            82,
            101,
            102,
            101,
            114,
            101,
            110,
            99,
            101,
            46,
            100,
            108,
            108
          ]
        ]
      },
      "PhysicalBinding": null,
      "Expected": {
        "Canonical": "[1,\"u16hex\",[0,[1,\"006300310030002d0064006900730070006f00730065002d00670065006e006500720061007400650064002d006e006500780074002d00300031\"],[1,\"004e00610074006900760065005200650066006500720065006e00630065\"],[1,\"0030002e0030002e0030002e0030\"],[1,\"\"],[1,\"\"],[1,\"004e00610074006900760065005200650066006500720065006e00630065002e0064006c006c\"]]]",
        "CanonicalSha256": "2ec9193dacb0ace7cf85022c1f62d5cda5e53bbf140b2bd4b0980dd1538759f2",
        "Shape": {
          "Nodes": 7,
          "Frames": 1,
          "Atoms": 6,
          "CodeUnits": 70,
          "MaxDepth": 2,
          "CanonicalBytes": 338
        },
        "LegacyCodeUnits": 300,
        "LegacyUtf16LeSha256": "9e58b243bdf32e4c010b420db8ad8fdfab67d2a98c0e63aef92630f3f1fcad6b",
        "PhysicalLegacyExact": null
      }
    },
    {
      "Id": "corelib-module-components",
      "Input": [
        0,
        [
          1,
          [
            99,
            49,
            48,
            45,
            100,
            105,
            115,
            112,
            111,
            115,
            101,
            45,
            103,
            101,
            110,
            101,
            114,
            97,
            116,
            101,
            100,
            45,
            110,
            101,
            120,
            116,
            45,
            48,
            49
          ]
        ],
        [
          1,
          [
            83,
            121,
            115,
            116,
            101,
            109,
            46,
            80,
            114,
            105,
            118,
            97,
            116,
            101,
            46,
            67,
            111,
            114,
            101,
            76,
            105,
            98
          ]
        ],
        [
          1,
          [
            49,
            49,
            46,
            48,
            46,
            48,
            46,
            48
          ]
        ],
        [
          1,
          []
        ],
        [
          1,
          [
            55,
            99,
            101,
            99,
            56,
            53,
            100,
            55,
            98,
            101,
            97,
            55,
            55,
            57,
            56,
            101
          ]
        ],
        [
          1,
          [
            83,
            121,
            115,
            116,
            101,
            109,
            46,
            80,
            114,
            105,
            118,
            97,
            116,
            101,
            46,
            67,
            111,
            114,
            101,
            76,
            105,
            98,
            46,
            100,
            108,
            108
          ]
        ]
      ],
      "MetadataRecipe": {
        "Kind": "Module",
        "Parts": [
          [
            99,
            49,
            48,
            45,
            100,
            105,
            115,
            112,
            111,
            115,
            101,
            45,
            103,
            101,
            110,
            101,
            114,
            97,
            116,
            101,
            100,
            45,
            110,
            101,
            120,
            116,
            45,
            48,
            49
          ],
          [
            83,
            121,
            115,
            116,
            101,
            109,
            46,
            80,
            114,
            105,
            118,
            97,
            116,
            101,
            46,
            67,
            111,
            114,
            101,
            76,
            105,
            98
          ],
          [
            49,
            49,
            46,
            48,
            46,
            48,
            46,
            48
          ],
          [],
          [
            55,
            99,
            101,
            99,
            56,
            53,
            100,
            55,
            98,
            101,
            97,
            55,
            55,
            57,
            56,
            101
          ],
          [
            83,
            121,
            115,
            116,
            101,
            109,
            46,
            80,
            114,
            105,
            118,
            97,
            116,
            101,
            46,
            67,
            111,
            114,
            101,
            76,
            105,
            98,
            46,
            100,
            108,
            108
          ]
        ]
      },
      "PhysicalBinding": null,
      "Expected": {
        "Canonical": "[1,\"u16hex\",[0,[1,\"006300310030002d0064006900730070006f00730065002d00670065006e006500720061007400650064002d006e006500780074002d00300031\"],[1,\"00530079007300740065006d002e0050007200690076006100740065002e0043006f00720065004c00690062\"],[1,\"00310031002e0030002e0030002e0030\"],[1,\"\"],[1,\"0037006300650063003800350064003700620065006100370037003900380065\"],[1,\"00530079007300740065006d002e0050007200690076006100740065002e0043006f00720065004c00690062002e0064006c006c\"]]]",
        "CanonicalSha256": "5d0ed6e75b8b41eadd2aee23655b1530c2560f3e359b08766d3063b529b2d032",
        "Shape": {
          "Nodes": 7,
          "Frames": 1,
          "Atoms": 6,
          "CodeUnits": 101,
          "MaxDepth": 2,
          "CanonicalBytes": 462
        },
        "LegacyCodeUnits": 425,
        "LegacyUtf16LeSha256": "8cae8c2c82b2c7a3bb1d8d0e1da7a8e6c2d6e61062e538c5988536b610ba3bc3",
        "PhysicalLegacyExact": null
      }
    },
    {
      "Id": "metadata-state-symbol-reference",
      "Input": [
        0,
        [
          0,
          [
            1,
            [
              99,
              49,
              48,
              45,
              100,
              105,
              115,
              112,
              111,
              115,
              101,
              45,
              103,
              101,
              110,
              101,
              114,
              97,
              116,
              101,
              100,
              45,
              110,
              101,
              120,
              116,
              45,
              48,
              49
            ]
          ],
          [
            1,
            [
              78,
              97,
              116,
              105,
              118,
              101,
              82,
              101,
              102,
              101,
              114,
              101,
              110,
              99,
              101
            ]
          ],
          [
            1,
            [
              48,
              46,
              48,
              46,
              48,
              46,
              48
            ]
          ],
          [
            1,
            []
          ],
          [
            1,
            []
          ],
          [
            1,
            [
              78,
              97,
              116,
              105,
              118,
              101,
              82,
              101,
              102,
              101,
              114,
              101,
              110,
              99,
              101,
              46,
              100,
              108,
              108
            ]
          ]
        ],
        [
          0,
          [
            1,
            [
              78,
              101,
              115,
              116,
              101,
              100,
              84,
              121,
              112,
              101
            ]
          ],
          [
            0,
            [
              1,
              [
                84,
                121,
                112,
                101
              ]
            ],
            [
              1,
              [
                82,
                101,
                116,
                97,
                105,
                110,
                101,
                100,
                82,
                101,
                97,
                100,
                78,
                101,
                120,
                116,
                48,
                49
              ]
            ],
            [
              1,
              [
                78,
                97,
                116,
                105,
                118,
                101,
                67,
                49,
                48,
                66,
                111,
                100,
                121,
                83,
                116,
                114,
                101,
                97,
                109
              ]
            ]
          ],
          [
            1,
            [
              60,
              68,
              105,
              115,
              112,
              111,
              115,
              101,
              65,
              115,
              121,
              110,
              99,
              62,
              100,
              95,
              95,
              54
            ]
          ]
        ]
      ],
      "MetadataRecipe": {
        "Kind": "SymbolReference",
        "Module": {
          "Kind": "Module",
          "Parts": [
            [
              99,
              49,
              48,
              45,
              100,
              105,
              115,
              112,
              111,
              115,
              101,
              45,
              103,
              101,
              110,
              101,
              114,
              97,
              116,
              101,
              100,
              45,
              110,
              101,
              120,
              116,
              45,
              48,
              49
            ],
            [
              78,
              97,
              116,
              105,
              118,
              101,
              82,
              101,
              102,
              101,
              114,
              101,
              110,
              99,
              101
            ],
            [
              48,
              46,
              48,
              46,
              48,
              46,
              48
            ],
            [],
            [],
            [
              78,
              97,
              116,
              105,
              118,
              101,
              82,
              101,
              102,
              101,
              114,
              101,
              110,
              99,
              101,
              46,
              100,
              108,
              108
            ]
          ]
        },
        "Symbol": {
          "Kind": "NestedType",
          "Owner": {
            "Kind": "Type",
            "Namespace": [
              82,
              101,
              116,
              97,
              105,
              110,
              101,
              100,
              82,
              101,
              97,
              100,
              78,
              101,
              120,
              116,
              48,
              49
            ],
            "Name": [
              78,
              97,
              116,
              105,
              118,
              101,
              67,
              49,
              48,
              66,
              111,
              100,
              121,
              83,
              116,
              114,
              101,
              97,
              109
            ]
          },
          "Name": [
            60,
            68,
            105,
            115,
            112,
            111,
            115,
            101,
            65,
            115,
            121,
            110,
            99,
            62,
            100,
            95,
            95,
            54
          ]
        }
      },
      "PhysicalBinding": null,
      "Expected": {
        "Canonical": "[1,\"u16hex\",[0,[0,[1,\"006300310030002d0064006900730070006f00730065002d00670065006e006500720061007400650064002d006e006500780074002d00300031\"],[1,\"004e00610074006900760065005200650066006500720065006e00630065\"],[1,\"0030002e0030002e0030002e0030\"],[1,\"\"],[1,\"\"],[1,\"004e00610074006900760065005200650066006500720065006e00630065002e0064006c006c\"]],[0,[1,\"004e006500730074006500640054007900700065\"],[0,[1,\"0054007900700065\"],[1,\"00520065007400610069006e006500640052006500610064004e00650078007400300031\"],[1,\"004e006100740069007600650043003100300042006f0064007900530074007200650061006d\"]],[1,\"003c0044006900730070006f00730065004100730079006e0063003e0064005f005f0036\"]]]]",
        "CanonicalSha256": "44583d7e44dfe018d115d5400da7932bb5ae803826e507686bc4d0f32c72563f",
        "Shape": {
          "Nodes": 15,
          "Frames": 4,
          "Atoms": 11,
          "CodeUnits": 139,
          "MaxDepth": 4,
          "CanonicalBytes": 661
        },
        "LegacyCodeUnits": 4553,
        "LegacyUtf16LeSha256": "bb885ab149a6dd58752d8fbfbe6823fb0c325ab0bd0a624068f7ff7e633d7e51",
        "PhysicalLegacyExact": null
      }
    },
    {
      "Id": "metadata-closed-enumerable-signature",
      "Input": [
        0,
        [
          1,
          [
            68,
            101,
            102,
            105,
            110,
            101,
            100
          ]
        ],
        [
          0,
          [
            0,
            [
              1,
              [
                99,
                49,
                48,
                45,
                100,
                105,
                115,
                112,
                111,
                115,
                101,
                45,
                103,
                101,
                110,
                101,
                114,
                97,
                116,
                101,
                100,
                45,
                110,
                101,
                120,
                116,
                45,
                48,
                49
              ]
            ],
            [
              1,
              [
                83,
                121,
                115,
                116,
                101,
                109,
                46,
                80,
                114,
                105,
                118,
                97,
                116,
                101,
                46,
                67,
                111,
                114,
                101,
                76,
                105,
                98
              ]
            ],
            [
              1,
              [
                49,
                49,
                46,
                48,
                46,
                48,
                46,
                48
              ]
            ],
            [
              1,
              []
            ],
            [
              1,
              [
                55,
                99,
                101,
                99,
                56,
                53,
                100,
                55,
                98,
                101,
                97,
                55,
                55,
                57,
                56,
                101
              ]
            ],
            [
              1,
              [
                83,
                121,
                115,
                116,
                101,
                109,
                46,
                80,
                114,
                105,
                118,
                97,
                116,
                101,
                46,
                67,
                111,
                114,
                101,
                76,
                105,
                98,
                46,
                100,
                108,
                108
              ]
            ]
          ],
          [
            0,
            [
              1,
              [
                84,
                121,
                112,
                101
              ]
            ],
            [
              1,
              [
                83,
                121,
                115,
                116,
                101,
                109,
                46,
                67,
                111,
                108,
                108,
                101,
                99,
                116,
                105,
                111,
                110,
                115,
                46,
                71,
                101,
                110,
                101,
                114,
                105,
                99
              ]
            ],
            [
              1,
              [
                73,
                65,
                115,
                121,
                110,
                99,
                69,
                110,
                117,
                109,
                101,
                114,
                97,
                98,
                108,
                101,
                96,
                49
              ]
            ]
          ]
        ],
        [
          0,
          [
            1,
            [
              68,
              101,
              102,
              105,
              110,
              101,
              100
            ]
          ],
          [
            0,
            [
              0,
              [
                1,
                [
                  99,
                  49,
                  48,
                  45,
                  100,
                  105,
                  115,
                  112,
                  111,
                  115,
                  101,
                  45,
                  103,
                  101,
                  110,
                  101,
                  114,
                  97,
                  116,
                  101,
                  100,
                  45,
                  110,
                  101,
                  120,
                  116,
                  45,
                  48,
                  49
                ]
              ],
              [
                1,
                [
                  83,
                  121,
                  115,
                  116,
                  101,
                  109,
                  46,
                  80,
                  114,
                  105,
                  118,
                  97,
                  116,
                  101,
                  46,
                  67,
                  111,
                  114,
                  101,
                  76,
                  105,
                  98
                ]
              ],
              [
                1,
                [
                  49,
                  49,
                  46,
                  48,
                  46,
                  48,
                  46,
                  48
                ]
              ],
              [
                1,
                []
              ],
              [
                1,
                [
                  55,
                  99,
                  101,
                  99,
                  56,
                  53,
                  100,
                  55,
                  98,
                  101,
                  97,
                  55,
                  55,
                  57,
                  56,
                  101
                ]
              ],
              [
                1,
                [
                  83,
                  121,
                  115,
                  116,
                  101,
                  109,
                  46,
                  80,
                  114,
                  105,
                  118,
                  97,
                  116,
                  101,
                  46,
                  67,
                  111,
                  114,
                  101,
                  76,
                  105,
                  98,
                  46,
                  100,
                  108,
                  108
                ]
              ]
            ],
            [
              0,
              [
                1,
                [
                  84,
                  121,
                  112,
                  101
                ]
              ],
              [
                1,
                [
                  83,
                  121,
                  115,
                  116,
                  101,
                  109
                ]
              ],
              [
                1,
                [
                  82,
                  101,
                  97,
                  100,
                  79,
                  110,
                  108,
                  121,
                  77,
                  101,
                  109,
                  111,
                  114,
                  121,
                  96,
                  49
                ]
              ]
            ]
          ],
          [
            0,
            [
              1,
              [
                80,
                114,
                105,
                109,
                105,
                116,
                105,
                118,
                101
              ]
            ],
            [
              1,
              [
                83,
                121,
                115,
                116,
                101,
                109,
                46,
                66,
                121,
                116,
                101
              ]
            ]
          ]
        ]
      ],
      "MetadataRecipe": {
        "Kind": "Defined",
        "Definition": {
          "Kind": "SymbolReference",
          "Module": {
            "Kind": "Module",
            "Parts": [
              [
                99,
                49,
                48,
                45,
                100,
                105,
                115,
                112,
                111,
                115,
                101,
                45,
                103,
                101,
                110,
                101,
                114,
                97,
                116,
                101,
                100,
                45,
                110,
                101,
                120,
                116,
                45,
                48,
                49
              ],
              [
                83,
                121,
                115,
                116,
                101,
                109,
                46,
                80,
                114,
                105,
                118,
                97,
                116,
                101,
                46,
                67,
                111,
                114,
                101,
                76,
                105,
                98
              ],
              [
                49,
                49,
                46,
                48,
                46,
                48,
                46,
                48
              ],
              [],
              [
                55,
                99,
                101,
                99,
                56,
                53,
                100,
                55,
                98,
                101,
                97,
                55,
                55,
                57,
                56,
                101
              ],
              [
                83,
                121,
                115,
                116,
                101,
                109,
                46,
                80,
                114,
                105,
                118,
                97,
                116,
                101,
                46,
                67,
                111,
                114,
                101,
                76,
                105,
                98,
                46,
                100,
                108,
                108
              ]
            ]
          },
          "Symbol": {
            "Kind": "Type",
            "Namespace": [
              83,
              121,
              115,
              116,
              101,
              109,
              46,
              67,
              111,
              108,
              108,
              101,
              99,
              116,
              105,
              111,
              110,
              115,
              46,
              71,
              101,
              110,
              101,
              114,
              105,
              99
            ],
            "Name": [
              73,
              65,
              115,
              121,
              110,
              99,
              69,
              110,
              117,
              109,
              101,
              114,
              97,
              98,
              108,
              101,
              96,
              49
            ]
          }
        },
        "Arguments": [
          {
            "Kind": "Defined",
            "Definition": {
              "Kind": "SymbolReference",
              "Module": {
                "Kind": "Module",
                "Parts": [
                  [
                    99,
                    49,
                    48,
                    45,
                    100,
                    105,
                    115,
                    112,
                    111,
                    115,
                    101,
                    45,
                    103,
                    101,
                    110,
                    101,
                    114,
                    97,
                    116,
                    101,
                    100,
                    45,
                    110,
                    101,
                    120,
                    116,
                    45,
                    48,
                    49
                  ],
                  [
                    83,
                    121,
                    115,
                    116,
                    101,
                    109,
                    46,
                    80,
                    114,
                    105,
                    118,
                    97,
                    116,
                    101,
                    46,
                    67,
                    111,
                    114,
                    101,
                    76,
                    105,
                    98
                  ],
                  [
                    49,
                    49,
                    46,
                    48,
                    46,
                    48,
                    46,
                    48
                  ],
                  [],
                  [
                    55,
                    99,
                    101,
                    99,
                    56,
                    53,
                    100,
                    55,
                    98,
                    101,
                    97,
                    55,
                    55,
                    57,
                    56,
                    101
                  ],
                  [
                    83,
                    121,
                    115,
                    116,
                    101,
                    109,
                    46,
                    80,
                    114,
                    105,
                    118,
                    97,
                    116,
                    101,
                    46,
                    67,
                    111,
                    114,
                    101,
                    76,
                    105,
                    98,
                    46,
                    100,
                    108,
                    108
                  ]
                ]
              },
              "Symbol": {
                "Kind": "Type",
                "Namespace": [
                  83,
                  121,
                  115,
                  116,
                  101,
                  109
                ],
                "Name": [
                  82,
                  101,
                  97,
                  100,
                  79,
                  110,
                  108,
                  121,
                  77,
                  101,
                  109,
                  111,
                  114,
                  121,
                  96,
                  49
                ]
              }
            },
            "Arguments": [
              {
                "Kind": "Primitive",
                "FullName": [
                  83,
                  121,
                  115,
                  116,
                  101,
                  109,
                  46,
                  66,
                  121,
                  116,
                  101
                ]
              }
            ]
          }
        ]
      },
      "PhysicalBinding": null,
      "Expected": {
        "Canonical": "[1,\"u16hex\",[0,[1,\"0044006500660069006e00650064\"],[0,[0,[1,\"006300310030002d0064006900730070006f00730065002d00670065006e006500720061007400650064002d006e006500780074002d00300031\"],[1,\"00530079007300740065006d002e0050007200690076006100740065002e0043006f00720065004c00690062\"],[1,\"00310031002e0030002e0030002e0030\"],[1,\"\"],[1,\"0037006300650063003800350064003700620065006100370037003900380065\"],[1,\"00530079007300740065006d002e0050007200690076006100740065002e0043006f00720065004c00690062002e0064006c006c\"]],[0,[1,\"0054007900700065\"],[1,\"00530079007300740065006d002e0043006f006c006c0065006300740069006f006e0073002e00470065006e0065007200690063\"],[1,\"0049004100730079006e00630045006e0075006d0065007200610062006c006500600031\"]]],[0,[1,\"0044006500660069006e00650064\"],[0,[0,[1,\"006300310030002d0064006900730070006f00730065002d00670065006e006500720061007400650064002d006e006500780074002d00300031\"],[1,\"00530079007300740065006d002e0050007200690076006100740065002e0043006f00720065004c00690062\"],[1,\"00310031002e0030002e0030002e0030\"],[1,\"\"],[1,\"0037006300650063003800350064003700620065006100370037003900380065\"],[1,\"00530079007300740065006d002e0050007200690076006100740065002e0043006f00720065004c00690062002e0064006c006c\"]],[0,[1,\"0054007900700065\"],[1,\"00530079007300740065006d\"],[1,\"0052006500610064004f006e006c0079004d0065006d006f0072007900600031\"]]],[0,[1,\"005000720069006d00690074006900760065\"],[1,\"00530079007300740065006d002e0042007900740065\"]]]]]",
        "CanonicalSha256": "375f7a6b454fd53f6153c0cbab8d86618eb9a71243eecb61cd8f22463111a46f",
        "Shape": {
          "Nodes": 31,
          "Frames": 9,
          "Atoms": 22,
          "CodeUnits": 310,
          "MaxDepth": 5,
          "CanonicalBytes": 1442
        },
        "LegacyCodeUnits": 46621,
        "LegacyUtf16LeSha256": "ea2da49ff6de87dc76a6dc6523fea5ca9079a5d496464182b922d449bfc684d2",
        "PhysicalLegacyExact": null
      }
    },
    {
      "Id": "metadata-constructor-longest",
      "Input": [
        0,
        [
          1,
          [
            77,
            101,
            116,
            104,
            111,
            100
          ]
        ],
        [
          0,
          [
            1,
            [
              84,
              121,
              112,
              101
            ]
          ],
          [
            1,
            [
              82,
              101,
              116,
              97,
              105,
              110,
              101,
              100,
              82,
              101,
              97,
              100,
              78,
              101,
              120,
              116,
              48,
              49
            ]
          ],
          [
            1,
            [
              78,
              97,
              116,
              105,
              118,
              101,
              67,
              49,
              48,
              66,
              111,
              100,
              121,
              83,
              116,
              114,
              101,
              97,
              109
            ]
          ]
        ],
        [
          1,
          [
            46,
            99,
            116,
            111,
            114
          ]
        ],
        [
          1,
          [
            72,
            97,
            115,
            84,
            104,
            105,
            115
          ]
        ],
        [
          1,
          [
            48
          ]
        ],
        [
          1,
          [
            83,
            116,
            97,
            110,
            100,
            97,
            114,
            100,
            44,
            32,
            72,
            97,
            115,
            84,
            104,
            105,
            115
          ]
        ],
        [
          0,
          [
            1,
            [
              80,
              114,
              105,
              109,
              105,
              116,
              105,
              118,
              101
            ]
          ],
          [
            1,
            [
              83,
              121,
              115,
              116,
              101,
              109,
              46,
              86,
              111,
              105,
              100
            ]
          ]
        ],
        [
          0,
          [
            1,
            [
              68,
              101,
              102,
              105,
              110,
              101,
              100
            ]
          ],
          [
            0,
            [
              0,
              [
                1,
                [
                  99,
                  49,
                  48,
                  45,
                  100,
                  105,
                  115,
                  112,
                  111,
                  115,
                  101,
                  45,
                  103,
                  101,
                  110,
                  101,
                  114,
                  97,
                  116,
                  101,
                  100,
                  45,
                  110,
                  101,
                  120,
                  116,
                  45,
                  48,
                  49
                ]
              ],
              [
                1,
                [
                  83,
                  121,
                  115,
                  116,
                  101,
                  109,
                  46,
                  80,
                  114,
                  105,
                  118,
                  97,
                  116,
                  101,
                  46,
                  67,
                  111,
                  114,
                  101,
                  76,
                  105,
                  98
                ]
              ],
              [
                1,
                [
                  49,
                  49,
                  46,
                  48,
                  46,
                  48,
                  46,
                  48
                ]
              ],
              [
                1,
                []
              ],
              [
                1,
                [
                  55,
                  99,
                  101,
                  99,
                  56,
                  53,
                  100,
                  55,
                  98,
                  101,
                  97,
                  55,
                  55,
                  57,
                  56,
                  101
                ]
              ],
              [
                1,
                [
                  83,
                  121,
                  115,
                  116,
                  101,
                  109,
                  46,
                  80,
                  114,
                  105,
                  118,
                  97,
                  116,
                  101,
                  46,
                  67,
                  111,
                  114,
                  101,
                  76,
                  105,
                  98,
                  46,
                  100,
                  108,
                  108
                ]
              ]
            ],
            [
              0,
              [
                1,
                [
                  84,
                  121,
                  112,
                  101
                ]
              ],
              [
                1,
                [
                  83,
                  121,
                  115,
                  116,
                  101,
                  109,
                  46,
                  67,
                  111,
                  108,
                  108,
                  101,
                  99,
                  116,
                  105,
                  111,
                  110,
                  115,
                  46,
                  71,
                  101,
                  110,
                  101,
                  114,
                  105,
                  99
                ]
              ],
              [
                1,
                [
                  73,
                  65,
                  115,
                  121,
                  110,
                  99,
                  69,
                  110,
                  117,
                  109,
                  101,
                  114,
                  97,
                  98,
                  108,
                  101,
                  96,
                  49
                ]
              ]
            ]
          ],
          [
            0,
            [
              1,
              [
                68,
                101,
                102,
                105,
                110,
                101,
                100
              ]
            ],
            [
              0,
              [
                0,
                [
                  1,
                  [
                    99,
                    49,
                    48,
                    45,
                    100,
                    105,
                    115,
                    112,
                    111,
                    115,
                    101,
                    45,
                    103,
                    101,
                    110,
                    101,
                    114,
                    97,
                    116,
                    101,
                    100,
                    45,
                    110,
                    101,
                    120,
                    116,
                    45,
                    48,
                    49
                  ]
                ],
                [
                  1,
                  [
                    83,
                    121,
                    115,
                    116,
                    101,
                    109,
                    46,
                    80,
                    114,
                    105,
                    118,
                    97,
                    116,
                    101,
                    46,
                    67,
                    111,
                    114,
                    101,
                    76,
                    105,
                    98
                  ]
                ],
                [
                  1,
                  [
                    49,
                    49,
                    46,
                    48,
                    46,
                    48,
                    46,
                    48
                  ]
                ],
                [
                  1,
                  []
                ],
                [
                  1,
                  [
                    55,
                    99,
                    101,
                    99,
                    56,
                    53,
                    100,
                    55,
                    98,
                    101,
                    97,
                    55,
                    55,
                    57,
                    56,
                    101
                  ]
                ],
                [
                  1,
                  [
                    83,
                    121,
                    115,
                    116,
                    101,
                    109,
                    46,
                    80,
                    114,
                    105,
                    118,
                    97,
                    116,
                    101,
                    46,
                    67,
                    111,
                    114,
                    101,
                    76,
                    105,
                    98,
                    46,
                    100,
                    108,
                    108
                  ]
                ]
              ],
              [
                0,
                [
                  1,
                  [
                    84,
                    121,
                    112,
                    101
                  ]
                ],
                [
                  1,
                  [
                    83,
                    121,
                    115,
                    116,
                    101,
                    109
                  ]
                ],
                [
                  1,
                  [
                    82,
                    101,
                    97,
                    100,
                    79,
                    110,
                    108,
                    121,
                    77,
                    101,
                    109,
                    111,
                    114,
                    121,
                    96,
                    49
                  ]
                ]
              ]
            ],
            [
              0,
              [
                1,
                [
                  80,
                  114,
                  105,
                  109,
                  105,
                  116,
                  105,
                  118,
                  101
                ]
              ],
              [
                1,
                [
                  83,
                  121,
                  115,
                  116,
                  101,
                  109,
                  46,
                  66,
                  121,
                  116,
                  101
                ]
              ]
            ]
          ]
        ],
        [
          0,
          [
            1,
            [
              68,
              101,
              102,
              105,
              110,
              101,
              100
            ]
          ],
          [
            0,
            [
              0,
              [
                1,
                [
                  99,
                  49,
                  48,
                  45,
                  100,
                  105,
                  115,
                  112,
                  111,
                  115,
                  101,
                  45,
                  103,
                  101,
                  110,
                  101,
                  114,
                  97,
                  116,
                  101,
                  100,
                  45,
                  110,
                  101,
                  120,
                  116,
                  45,
                  48,
                  49
                ]
              ],
              [
                1,
                [
                  83,
                  121,
                  115,
                  116,
                  101,
                  109,
                  46,
                  80,
                  114,
                  105,
                  118,
                  97,
                  116,
                  101,
                  46,
                  67,
                  111,
                  114,
                  101,
                  76,
                  105,
                  98
                ]
              ],
              [
                1,
                [
                  49,
                  49,
                  46,
                  48,
                  46,
                  48,
                  46,
                  48
                ]
              ],
              [
                1,
                []
              ],
              [
                1,
                [
                  55,
                  99,
                  101,
                  99,
                  56,
                  53,
                  100,
                  55,
                  98,
                  101,
                  97,
                  55,
                  55,
                  57,
                  56,
                  101
                ]
              ],
              [
                1,
                [
                  83,
                  121,
                  115,
                  116,
                  101,
                  109,
                  46,
                  80,
                  114,
                  105,
                  118,
                  97,
                  116,
                  101,
                  46,
                  67,
                  111,
                  114,
                  101,
                  76,
                  105,
                  98,
                  46,
                  100,
                  108,
                  108
                ]
              ]
            ],
            [
              0,
              [
                1,
                [
                  84,
                  121,
                  112,
                  101
                ]
              ],
              [
                1,
                [
                  83,
                  121,
                  115,
                  116,
                  101,
                  109,
                  46,
                  84,
                  104,
                  114,
                  101,
                  97,
                  100,
                  105,
                  110,
                  103
                ]
              ],
              [
                1,
                [
                  67,
                  97,
                  110,
                  99,
                  101,
                  108,
                  108,
                  97,
                  116,
                  105,
                  111,
                  110,
                  84,
                  111,
                  107,
                  101,
                  110
                ]
              ]
            ]
          ]
        ]
      ],
      "MetadataRecipe": {
        "Kind": "Method",
        "Owner": {
          "Kind": "Type",
          "Namespace": [
            82,
            101,
            116,
            97,
            105,
            110,
            101,
            100,
            82,
            101,
            97,
            100,
            78,
            101,
            120,
            116,
            48,
            49
          ],
          "Name": [
            78,
            97,
            116,
            105,
            118,
            101,
            67,
            49,
            48,
            66,
            111,
            100,
            121,
            83,
            116,
            114,
            101,
            97,
            109
          ]
        },
        "Name": [
          46,
          99,
          116,
          111,
          114
        ],
        "IsStatic": false,
        "GenericArity": 0,
        "Convention": [
          83,
          116,
          97,
          110,
          100,
          97,
          114,
          100,
          44,
          32,
          72,
          97,
          115,
          84,
          104,
          105,
          115
        ],
        "Return": {
          "Kind": "Primitive",
          "FullName": [
            83,
            121,
            115,
            116,
            101,
            109,
            46,
            86,
            111,
            105,
            100
          ]
        },
        "Parameters": [
          {
            "Kind": "Defined",
            "Definition": {
              "Kind": "SymbolReference",
              "Module": {
                "Kind": "Module",
                "Parts": [
                  [
                    99,
                    49,
                    48,
                    45,
                    100,
                    105,
                    115,
                    112,
                    111,
                    115,
                    101,
                    45,
                    103,
                    101,
                    110,
                    101,
                    114,
                    97,
                    116,
                    101,
                    100,
                    45,
                    110,
                    101,
                    120,
                    116,
                    45,
                    48,
                    49
                  ],
                  [
                    83,
                    121,
                    115,
                    116,
                    101,
                    109,
                    46,
                    80,
                    114,
                    105,
                    118,
                    97,
                    116,
                    101,
                    46,
                    67,
                    111,
                    114,
                    101,
                    76,
                    105,
                    98
                  ],
                  [
                    49,
                    49,
                    46,
                    48,
                    46,
                    48,
                    46,
                    48
                  ],
                  [],
                  [
                    55,
                    99,
                    101,
                    99,
                    56,
                    53,
                    100,
                    55,
                    98,
                    101,
                    97,
                    55,
                    55,
                    57,
                    56,
                    101
                  ],
                  [
                    83,
                    121,
                    115,
                    116,
                    101,
                    109,
                    46,
                    80,
                    114,
                    105,
                    118,
                    97,
                    116,
                    101,
                    46,
                    67,
                    111,
                    114,
                    101,
                    76,
                    105,
                    98,
                    46,
                    100,
                    108,
                    108
                  ]
                ]
              },
              "Symbol": {
                "Kind": "Type",
                "Namespace": [
                  83,
                  121,
                  115,
                  116,
                  101,
                  109,
                  46,
                  67,
                  111,
                  108,
                  108,
                  101,
                  99,
                  116,
                  105,
                  111,
                  110,
                  115,
                  46,
                  71,
                  101,
                  110,
                  101,
                  114,
                  105,
                  99
                ],
                "Name": [
                  73,
                  65,
                  115,
                  121,
                  110,
                  99,
                  69,
                  110,
                  117,
                  109,
                  101,
                  114,
                  97,
                  98,
                  108,
                  101,
                  96,
                  49
                ]
              }
            },
            "Arguments": [
              {
                "Kind": "Defined",
                "Definition": {
                  "Kind": "SymbolReference",
                  "Module": {
                    "Kind": "Module",
                    "Parts": [
                      [
                        99,
                        49,
                        48,
                        45,
                        100,
                        105,
                        115,
                        112,
                        111,
                        115,
                        101,
                        45,
                        103,
                        101,
                        110,
                        101,
                        114,
                        97,
                        116,
                        101,
                        100,
                        45,
                        110,
                        101,
                        120,
                        116,
                        45,
                        48,
                        49
                      ],
                      [
                        83,
                        121,
                        115,
                        116,
                        101,
                        109,
                        46,
                        80,
                        114,
                        105,
                        118,
                        97,
                        116,
                        101,
                        46,
                        67,
                        111,
                        114,
                        101,
                        76,
                        105,
                        98
                      ],
                      [
                        49,
                        49,
                        46,
                        48,
                        46,
                        48,
                        46,
                        48
                      ],
                      [],
                      [
                        55,
                        99,
                        101,
                        99,
                        56,
                        53,
                        100,
                        55,
                        98,
                        101,
                        97,
                        55,
                        55,
                        57,
                        56,
                        101
                      ],
                      [
                        83,
                        121,
                        115,
                        116,
                        101,
                        109,
                        46,
                        80,
                        114,
                        105,
                        118,
                        97,
                        116,
                        101,
                        46,
                        67,
                        111,
                        114,
                        101,
                        76,
                        105,
                        98,
                        46,
                        100,
                        108,
                        108
                      ]
                    ]
                  },
                  "Symbol": {
                    "Kind": "Type",
                    "Namespace": [
                      83,
                      121,
                      115,
                      116,
                      101,
                      109
                    ],
                    "Name": [
                      82,
                      101,
                      97,
                      100,
                      79,
                      110,
                      108,
                      121,
                      77,
                      101,
                      109,
                      111,
                      114,
                      121,
                      96,
                      49
                    ]
                  }
                },
                "Arguments": [
                  {
                    "Kind": "Primitive",
                    "FullName": [
                      83,
                      121,
                      115,
                      116,
                      101,
                      109,
                      46,
                      66,
                      121,
                      116,
                      101
                    ]
                  }
                ]
              }
            ]
          },
          {
            "Kind": "Defined",
            "Definition": {
              "Kind": "SymbolReference",
              "Module": {
                "Kind": "Module",
                "Parts": [
                  [
                    99,
                    49,
                    48,
                    45,
                    100,
                    105,
                    115,
                    112,
                    111,
                    115,
                    101,
                    45,
                    103,
                    101,
                    110,
                    101,
                    114,
                    97,
                    116,
                    101,
                    100,
                    45,
                    110,
                    101,
                    120,
                    116,
                    45,
                    48,
                    49
                  ],
                  [
                    83,
                    121,
                    115,
                    116,
                    101,
                    109,
                    46,
                    80,
                    114,
                    105,
                    118,
                    97,
                    116,
                    101,
                    46,
                    67,
                    111,
                    114,
                    101,
                    76,
                    105,
                    98
                  ],
                  [
                    49,
                    49,
                    46,
                    48,
                    46,
                    48,
                    46,
                    48
                  ],
                  [],
                  [
                    55,
                    99,
                    101,
                    99,
                    56,
                    53,
                    100,
                    55,
                    98,
                    101,
                    97,
                    55,
                    55,
                    57,
                    56,
                    101
                  ],
                  [
                    83,
                    121,
                    115,
                    116,
                    101,
                    109,
                    46,
                    80,
                    114,
                    105,
                    118,
                    97,
                    116,
                    101,
                    46,
                    67,
                    111,
                    114,
                    101,
                    76,
                    105,
                    98,
                    46,
                    100,
                    108,
                    108
                  ]
                ]
              },
              "Symbol": {
                "Kind": "Type",
                "Namespace": [
                  83,
                  121,
                  115,
                  116,
                  101,
                  109,
                  46,
                  84,
                  104,
                  114,
                  101,
                  97,
                  100,
                  105,
                  110,
                  103
                ],
                "Name": [
                  67,
                  97,
                  110,
                  99,
                  101,
                  108,
                  108,
                  97,
                  116,
                  105,
                  111,
                  110,
                  84,
                  111,
                  107,
                  101,
                  110
                ]
              }
            },
            "Arguments": []
          }
        ]
      },
      "PhysicalBinding": {
        "Kind": "MethodDef",
        "Pe": {
          "path": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll",
          "realPath": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/attempt-01/bin/NativeReference.dll",
          "sha256": "c55e88525dc6cdcc106fa05f28cafbaf72e4e43bec8aafe90effcfa7ac2ad43e",
          "bytes": 66560
        },
        "Token": "0x060000c1",
        "Canonical": "F1:9:6:004d006500740068006f0064177:00460031003a0033003a0034003a003000300035003400300030003700390030003000370030003000300036003500310038003a00300030003500320030003000360035003000300037003400300030003600310030003000360039003000300036006500300030003600350030003000360034003000300035003200300030003600350030003000360031003000300036003400300030003400650030003000360035003000300037003800300030003700340030003000330030003000300033003100310039003a00300030003400650030003000360031003000300037003400300030003600390030003000370036003000300036003500300030003400330030003000330031003000300033003000300030003400320030003000360066003000300036003400300030003700390030003000350033003000300037003400300030003700320030003000360035003000300036003100300030003600645:002e00630074006f00727:00480061007300540068006900731:003017:005300740061006e0064006100720064002c0020004800610073005400680069007390:00460031003a0032003a0039003a00300030003500300030003000370032003000300036003900300030003600640030003000360039003000300037003400300030003600390030003000370036003000300036003500310031003a0030003000350033003000300037003900300030003700330030003000370034003000300036003500300030003600640030003000320065003000300035003600300030003600660030003000360039003000300036003446621:00460031003a0033003a0037003a00300030003400340030003000360035003000300036003600300030003600390030003000360065003000300036003500300030003600340032003500330033003a00300030003400360030003000330031003000300033006100300030003300320030003000330061003000300033003400300030003300320030003000330035003000300033006100300030003300300030003000330030003000300033003400300030003300360030003000330030003000300033003000300030003300330030003000330031003000300033003000300030003300300030003000330033003000300036003100300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000360031003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003300300030003300390030003000330030003000300033003000300030003300330030003000360031003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300310030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330036003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330039003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300360030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300360030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300360030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330031003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330036003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003600300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003800300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300360030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300310030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003300300030003600310030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003900300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003600300030003300340030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300360030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330039003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300310030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003600300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330036003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330034003000300033003000300030003300300030003000330036003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300390030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330033003000300033003800300030003300300030003000330030003000300033003300300030003600310030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330031003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003100300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003600300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330036003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300360030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000360031003000300033003000300030003300300030003000330033003000300033003100300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000360031003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300380030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300310030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300390030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330038003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300036003100300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330039003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330036003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003600300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300390030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003100300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330036003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300360030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300360030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003900300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300360030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003600300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300360030003000330033003000300033003200300030003300300030003000330035003000300033006100300030003300300030003000330030003000300033003400300030003300360030003000330030003000300033003000300030003300330030003000330031003000300033003000300030003300300030003000330033003000300036003100300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000360031003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003600310030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003900300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000360031003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300390030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300360030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330036003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300360030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330036003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003600300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330039003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330036003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003600300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330036003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330036003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003900300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330031003000300033003000300030003300300030003000330033003000300033003800300030003300300030003000330030003000300033003300300030003600310030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300330030003000330039003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330034003000300033003000300030003300300030003000330033003000300033003100300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330039003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330036003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330036003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300360030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330031003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003600300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300310039003100310031003a0030003000340036003000300033003100300030003300610030003000330033003000300033006100300030003300370030003000330061003000300033003000300030003300300030003000330034003000300033003400300030003300300030003000330030003000300033003600300030003300350030003000330030003000300033003000300030003300360030003000330036003000300033003000300030003300300030003000330036003000300033003900300030003300300030003000330030003000300033003600300030003600350030003000330030003000300033003000300030003300360030003000330035003000300033003000300030003300300030003000330036003000300033003400300030003300320030003000330031003000300033003700300030003300370030003000330061003000300033003000300030003300300030003000330034003000300033003600300030003300300030003000330030003000300033003300300030003300310030003000330030003000300033003000300030003300330030003000360031003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003300300030003600310030003000330030003000300033003000300030003300330030003000330034003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000360031003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330034003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300310030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300360030003000330031003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003600300030003300310030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003900300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003600300030003300310030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003100300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300390030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300310030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330038003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003100300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330036003000300033003100300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330039003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300390030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003100300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003900300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330038003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330036003000300033003100300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300310030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330031003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003600300030003300310030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330031003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003600300030003300310030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003800300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003100300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003900300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300380030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300360030003000330031003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300390030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003900300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330031003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330039003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330031003000300033003000300030003300300030003000330033003000300033003100300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000360031003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330034003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300310030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300360030003000330031003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003600300030003300310030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330036003000300033003100300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330039003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330036003000300033003100300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330039003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300310030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330036003000300033003100300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003100300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330039003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330039003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300310030003000330039003000300033003000300030003300610030003000330030003000300033003000300030003300340030003000330036003000300033003000300030003300300030003000330033003000300033003100300030003300300030003000330030003000300033003300300030003600310030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330033003000300036003100300030003300300030003000330030003000300033003300300030003300390030003000330030003000300033003000300030003300330030003000360031003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330039003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330036003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300390030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003900300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003100300030003300300030003000330030003000300033003300300030003300310030003000330030003000300033003000300030003300330030003000360031003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300390030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300360030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330036003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330039003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300359468:00460031003a0032003a0037003a00300030003400340030003000360035003000300036003600300030003600390030003000360065003000300036003500300030003600340032003300350037003a00300030003400360030003000330031003000300033006100300030003300320030003000330061003000300033003400300030003300320030003000330035003000300033006100300030003300300030003000330030003000300033003400300030003300360030003000330030003000300033003000300030003300330030003000330031003000300033003000300030003300300030003000330033003000300036003100300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000360031003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003300300030003300390030003000330030003000300033003000300030003300330030003000360031003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300310030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330036003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330039003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300360030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300360030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300360030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330031003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330036003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003600300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003800300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300360030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300310030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003300300030003600310030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003900300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003600300030003300340030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300360030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330039003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300310030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003600300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330036003000300033003600300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330034003000300033003000300030003300300030003000330036003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300390030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330033003000300033003800300030003300300030003000330030003000300033003300300030003600310030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330031003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003100300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003600300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330036003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300360030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000360031003000300033003000300030003300300030003000330033003000300033003100300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000360031003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300380030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300310030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300390030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330038003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300036003100300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330039003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330036003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003600300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300390030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003100300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330036003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300360030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300360030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003900300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300320030003000330030003000300033003000300030003300360030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003600300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300360030003000330033003000300033003100300030003300360030003000330031003000300033006100300030003300300030003000330030003000300033003400300030003300360030003000330030003000300033003000300030003300330030003000330031003000300033003000300030003300300030003000330033003000300036003100300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000360031003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003600310030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003900300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003100300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000360031003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300390030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300370030003000330030003000300033003000300030003300330030003000330033003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300360030003000330034003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330032003000300033003000300030003300300030003000330036003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330038003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003200300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330031003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300390030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300360030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330033003000300033003700300030003300300030003000330030003000300033003300300030003300310030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300036003100300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330031003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330036003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330035003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330036003000300033003300300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003600300030003300330030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300330030003000330031003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330037003000300033003000300030003300300030003000330033003000300033003400300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300390030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300360030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330036003000300033003500300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003500300030003300300030003000330030003000300033003300300030003300340030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300360030003000330036003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330036003000300033003000300030003300300030003000330036003000300033003200300030003300300030003000330030003000300033003300300030003300300030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003600300030003300300030003000330030003000300033003300300030003300350030003000330030003000300033003000300030003300330030003000330030003000300033003000300030003300300030003000330033003000300033003000300030003300300030003000330030003000300033003300300030003300360030003000330030003000300033003000300030003300360030003000330035",
        "Sha256": "bb65eff1f5da803720d3bd325c4388f621d412d59c0c9fd5d6e318f6ca72df69",
        "RawSignature": "20020115128149011511814501051180dd",
        "Name": ".ctor"
      },
      "Expected": {
        "Canonical": "[1,\"u16hex\",[0,[1,\"004d006500740068006f0064\"],[0,[1,\"0054007900700065\"],[1,\"00520065007400610069006e006500640052006500610064004e00650078007400300031\"],[1,\"004e006100740069007600650043003100300042006f0064007900530074007200650061006d\"]],[1,\"002e00630074006f0072\"],[1,\"0048006100730054006800690073\"],[1,\"0030\"],[1,\"005300740061006e0064006100720064002c00200048006100730054006800690073\"],[0,[1,\"005000720069006d00690074006900760065\"],[1,\"00530079007300740065006d002e0056006f00690064\"]],[0,[1,\"0044006500660069006e00650064\"],[0,[0,[1,\"006300310030002d0064006900730070006f00730065002d00670065006e006500720061007400650064002d006e006500780074002d00300031\"],[1,\"00530079007300740065006d002e0050007200690076006100740065002e0043006f00720065004c00690062\"],[1,\"00310031002e0030002e0030002e0030\"],[1,\"\"],[1,\"0037006300650063003800350064003700620065006100370037003900380065\"],[1,\"00530079007300740065006d002e0050007200690076006100740065002e0043006f00720065004c00690062002e0064006c006c\"]],[0,[1,\"0054007900700065\"],[1,\"00530079007300740065006d002e0043006f006c006c0065006300740069006f006e0073002e00470065006e0065007200690063\"],[1,\"0049004100730079006e00630045006e0075006d0065007200610062006c006500600031\"]]],[0,[1,\"0044006500660069006e00650064\"],[0,[0,[1,\"006300310030002d0064006900730070006f00730065002d00670065006e006500720061007400650064002d006e006500780074002d00300031\"],[1,\"00530079007300740065006d002e0050007200690076006100740065002e0043006f00720065004c00690062\"],[1,\"00310031002e0030002e0030002e0030\"],[1,\"\"],[1,\"0037006300650063003800350064003700620065006100370037003900380065\"],[1,\"00530079007300740065006d002e0050007200690076006100740065002e0043006f00720065004c00690062002e0064006c006c\"]],[0,[1,\"0054007900700065\"],[1,\"00530079007300740065006d\"],[1,\"0052006500610064004f006e006c0079004d0065006d006f0072007900600031\"]]],[0,[1,\"005000720069006d00690074006900760065\"],[1,\"00530079007300740065006d002e0042007900740065\"]]]],[0,[1,\"0044006500660069006e00650064\"],[0,[0,[1,\"006300310030002d0064006900730070006f00730065002d00670065006e006500720061007400650064002d006e006500780074002d00300031\"],[1,\"00530079007300740065006d002e0050007200690076006100740065002e0043006f00720065004c00690062\"],[1,\"00310031002e0030002e0030002e0030\"],[1,\"\"],[1,\"0037006300650063003800350064003700620065006100370037003900380065\"],[1,\"00530079007300740065006d002e0050007200690076006100740065002e0043006f00720065004c00690062002e0064006c006c\"]],[0,[1,\"0054007900700065\"],[1,\"00530079007300740065006d002e0054006800720065006100640069006e0067\"],[1,\"00430061006e00630065006c006c006100740069006f006e0054006f006b0065006e\"]]]]]]",
        "CanonicalSha256": "7dd640c295de449c2a76237a7d409f1027e07ce3f90b52233f03a8ad77a701e6",
        "Shape": {
          "Nodes": 58,
          "Frames": 16,
          "Atoms": 42,
          "CodeUnits": 552,
          "MaxDepth": 6,
          "CanonicalBytes": 2578
        },
        "LegacyCodeUnits": 225602,
        "LegacyUtf16LeSha256": "b981d18f63adc96d8838dac077385c31af94986160f87ed041d04f3780b2fd86",
        "PhysicalLegacyExact": true
      }
    }
  ],
  "Relations": [
    {
      "Left": "empty-frame",
      "Right": "empty-atom",
      "TreeEqual": false,
      "CanonicalEqual": false,
      "LegacyEqual": false
    },
    {
      "Left": "one-empty-child-frame",
      "Right": "literal-f1-child-text",
      "TreeEqual": false,
      "CanonicalEqual": false,
      "LegacyEqual": true
    },
    {
      "Left": "nfc-eacute",
      "Right": "nfd-eacute",
      "TreeEqual": false,
      "CanonicalEqual": false,
      "LegacyEqual": false
    },
    {
      "Left": "ordered-a-b",
      "Right": "ordered-b-a",
      "TreeEqual": false,
      "CanonicalEqual": false,
      "LegacyEqual": false
    },
    {
      "Left": "paired-surrogate",
      "Right": "lone-high",
      "TreeEqual": false,
      "CanonicalEqual": false,
      "LegacyEqual": false
    },
    {
      "Left": "lone-high",
      "Right": "lone-low",
      "TreeEqual": false,
      "CanonicalEqual": false,
      "LegacyEqual": false
    }
  ],
  "Utf16OrderSamples": [
    {
      "Id": "maximum",
      "Units": [
        65535
      ]
    },
    {
      "Id": "post-surrogate",
      "Units": [
        57344
      ]
    },
    {
      "Id": "last-low",
      "Units": [
        57343
      ]
    },
    {
      "Id": "first-low",
      "Units": [
        56320
      ]
    },
    {
      "Id": "last-high",
      "Units": [
        56319
      ]
    },
    {
      "Id": "emoji",
      "Units": [
        55357,
        56832
      ]
    },
    {
      "Id": "first-pair",
      "Units": [
        55296,
        56320
      ]
    },
    {
      "Id": "first-high",
      "Units": [
        55296
      ]
    },
    {
      "Id": "pre-surrogate",
      "Units": [
        55295
      ]
    },
    {
      "Id": "chinese",
      "Units": [
        20013,
        25991
      ]
    },
    {
      "Id": "nfc",
      "Units": [
        233
      ]
    },
    {
      "Id": "nfd",
      "Units": [
        101,
        769
      ]
    },
    {
      "Id": "a",
      "Units": [
        97
      ]
    },
    {
      "Id": "B",
      "Units": [
        66
      ]
    },
    {
      "Id": "A",
      "Units": [
        65
      ]
    },
    {
      "Id": "nul",
      "Units": [
        0
      ]
    },
    {
      "Id": "empty",
      "Units": []
    }
  ],
  "ExpectedUtf16Order": [
    "empty",
    "nul",
    "A",
    "B",
    "a",
    "nfd",
    "nfc",
    "chinese",
    "pre-surrogate",
    "first-high",
    "first-pair",
    "emoji",
    "last-high",
    "first-low",
    "last-low",
    "post-surrogate",
    "maximum"
  ],
  "ExpectedCanonicalOrder": [
    "deep-eight",
    "metadata-state-symbol-reference",
    "one-empty-child-frame",
    "one-empty-atom",
    "ordered-a-b",
    "ordered-b-a",
    "metadata-closed-enumerable-signature",
    "literal-f1-child-text",
    "metadata-state-field",
    "metadata-constructor-longest",
    "metadata-can-read",
    "metadata-nested-type",
    "metadata-type",
    "literal-json-child-text",
    "native-module-components",
    "corelib-module-components",
    "empty-frame",
    "empty-atom",
    "boundary-units",
    "delimiters-quotes-controls",
    "nfd-eacute",
    "nfc-eacute",
    "bmp-sample",
    "surrogate-unit-sequence",
    "lone-high",
    "paired-surrogate",
    "lone-low"
  ],
  "ExpectedVectorCount": 27,
  "ExpectedRelationCount": 6,
  "ExpectedUtf16SampleCount": 17,
  "Sources": [
    {
      "path": "/workspace/scratch/fb50e887a06b/research/c10-dispose-generated-next-01/verifier-attempt-03/verified/canonical.c03.json",
      "realPath": "/workspace/scratch/fb50e887a06b/research/c10-dispose-generated-next-01/verifier-attempt-03/verified/canonical.c03.json",
      "sha256": "59ee52cd41a6efd8f27e2b621ad9173affef0b02f6a13021f57536848455e6f5",
      "bytes": 48302603
    },
    {
      "path": "/workspace/scratch/fb50e887a06b/research/c10-dispose-generated-next-01/producer-attempt-01/import/physical-ledger.json",
      "realPath": "/workspace/scratch/fb50e887a06b/research/c10-dispose-generated-next-01/producer-attempt-01/import/physical-ledger.json",
      "sha256": "c2597976f13d1c57a54c7bfdafc75fb7e8abc804fd6d7fc41310f9913cc15e3d",
      "bytes": 10074987
    },
    {
      "path": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/metadata-02/metadata.json",
      "realPath": "/workspace/scratch/fb50e887a06b/research/full-stack-retained-read-next-01/metadata-02/metadata.json",
      "sha256": "59722c73a8a577027f4578466bfdae0c5568387360e001c99067f1fb1871f581",
      "bytes": 1995509
    },
    {
      "path": "/workspace/scratch/fb50e887a06b/research/reviews/c10-dispose-compiler-source-01/physical-review-02.json",
      "realPath": "/workspace/scratch/fb50e887a06b/research/reviews/c10-dispose-compiler-source-01/physical-review-02.json",
      "sha256": "439fd933c5f9a9169cf52f8beba31189b7f47f4413a6eb581923e452f84faa4f",
      "bytes": 45186
    }
  ],
  "ExpectationAuthority": "Author-defined finite expectations from explicit typed components and grammar arithmetic; not an observed C# or JavaScript result.",
  "Boundary": "Five actual public metadata keys plus four explicit component recipes; not all 70 identities, no C03 emission, no admission or target result, no full-file or runtime-performance claim."
}
```

### 8.5 Complete original-input request

```json
{
  "Profile": "c10-dispose-01",
  "Scope": "c10-dispose-generated-next-01",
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
    }
  ],
  "RuntimeSource": "/workspace/scratch/fb50e887a06b/research/identity-tree-core-01/runtime-template.mjs"
}
```

### 8.6 Original business source, unchanged

The complete source below produces the retained original PE. This round neither compiles nor executes it again. Its ReadAsync method remains a follow-on source obligation; only the already specified constructor, DisposeAsync and CanRead roots enter the identity-only admission.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Text.Json;
using System.Threading;
using System.Threading.Tasks;
using Korda.JavaScript.Wire;

namespace RetainedReadNext01;

// Concrete future combined input, compiled for source/metadata only in this
// reconstruction stage. It is not executed or admitted as generated code.
// The public C10 SendAsync really returns ValueTask<HttpResponse>, not Task.
public static class C10ClientInput
{
    public static async Task<Early?> ReadAsync(IHttpTransport transport, HttpRequest request,
        RetainedScope retained, CancellationToken cancellation)
    {
        HttpResponse response = await transport.SendAsync(request, cancellation).ConfigureAwait(false);
        try
        {
            await using var bytes = new NativeC10BodyStream(response.ReadBodyAsync(cancellation), cancellation);
            return await JsonSerializer.DeserializeAsync(bytes, retained.TypeInfo, cancellation).ConfigureAwait(false);
        }
        finally { await response.DisposeAsync().ConfigureAwait(false); }
    }
}

// Native-only bridge to the original STJ Stream entry. It does not implement
// a generated JSON codec, DTO body, Fetch adapter, or C10 ownership verifier.
internal sealed class NativeC10BodyStream : Stream
{
    private readonly IAsyncEnumerator<ReadOnlyMemory<byte>> _source;
    private ReadOnlyMemory<byte> _current;
    private bool _ended, _closed;
    internal NativeC10BodyStream(IAsyncEnumerable<ReadOnlyMemory<byte>> source, CancellationToken cancellation) =>
        _source = source.GetAsyncEnumerator(cancellation);
    public override async ValueTask<int> ReadAsync(Memory<byte> destination, CancellationToken cancellation = default)
    {
        ObjectDisposedException.ThrowIf(_closed, this);
        cancellation.ThrowIfCancellationRequested();
        if (destination.IsEmpty) return 0;
        while (_current.IsEmpty && !_ended)
        {
            if (!await _source.MoveNextAsync().ConfigureAwait(false)) _ended = true;
            else _current = _source.Current;
        }
        int count = Math.Min(destination.Length, _current.Length);
        _current.Slice(0, count).CopyTo(destination);
        _current = _current.Slice(count);
        return count;
    }
    public override async ValueTask DisposeAsync()
    {
        if (_closed) return;
        _closed = true; _current = default;
        await _source.DisposeAsync().ConfigureAwait(false);
        GC.SuppressFinalize(this);
    }
    public override Task<int> ReadAsync(byte[] buffer, int offset, int count, CancellationToken cancellation) =>
        ReadAsync(buffer.AsMemory(offset, count), cancellation).AsTask();
    public override bool CanRead => !_closed;
    public override bool CanSeek => false;
    public override bool CanWrite => false;
    public override long Length => throw new NotSupportedException();
    public override long Position { get => throw new NotSupportedException(); set => throw new NotSupportedException(); }
    public override void Flush() => throw new NotSupportedException();
    public override int Read(byte[] buffer, int offset, int count) => throw new NotSupportedException();
    public override long Seek(long offset, SeekOrigin origin) => throw new NotSupportedException();
    public override void SetLength(long value) => throw new NotSupportedException();
    public override void Write(byte[] buffer, int offset, int count) => throw new NotSupportedException();
}
```


## 9. Follow-on obligations

ReadAsync adds result-bearing generic ValueTasks/builders, live class-field locations, a real loop, writable Memory windows and explicit cancellation distinctions. Its original three bodies remain outside this identity-only admission. Source-backed ValueTask, arbitrary scheduling/context, broader array/Span/MemoryManager semantics, the byte-array overload and full serializer/HTTP composition continue to require their own evidence.

All 75 implementation tasks remain planned candidates and product implementation authorization remains false. The dependency graph remains 74 start edges, 438 acceptance edges, 506 distinct edges and a 20-node longest path. The historical 529-key/524-row BCL union remains unchanged. This increment changes formal design evidence and implementation obligations; it does not authorize product implementation, merge, deployment or package publication.
