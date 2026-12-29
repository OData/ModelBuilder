# ModelBuilder cleanup and .NET 11 compatibility proposals

**PROPOSAL ONLY - NOT IMPLEMENTED - NOT BENCHMARKED - DO NOT MERGE**

This is a source-backed catalog for a draft, discussion-only PR, not approval to implement or release anything. It identifies 22 opportunities to simplify ModelBuilder, reduce potentially repeated work, and assess .NET 11 compatibility without changing the existing model contract.

**Date:** 2026-12-29. **Repository:** OData/ModelBuilder, `dev-3.x`.
**Pinned base:** `b939b06f7d8d239121fbf04bd7b5716b967e69da`.
All repository links below refer to that revision, not the older ModelBuilder revision in the supplied cross-repository starting document.

Only this proposal document is being added. Product code, tests, project files, pipelines, and packages remain unchanged. No builds, tests, benchmarks, or package restores were performed. Publication of this discussion PR changes Markdown only. Examples are proposed code, checked against source APIs but not compiled or executed.

## Reading guide and boundaries

- **C - Cleanup/modernization:** feasible independently of .NET 11; includes an explicitly optional generated-configuration feature. Reflection snapshots, source generation, spans, `string.Create`, and collection improvements are not new .NET 11 features.
- **N - Genuine .NET 11 compatibility:** assesses an actual SDK/runtime transition or a documented .NET 11 behavior change. It does not imply a demonstrated ModelBuilder defect.
- **Priority:** P1 = establish early; P2 = evaluate after the initial baselines; P3 = exploratory investment.
- **Effort:** S = localized; M = cross-cutting implementation and regression work; L = separate design/tooling investment. These are relative estimates, not delivery commitments.
- Every expected benefit below is **unmeasured**. No latency, allocation, throughput, startup, or package-size saving is claimed.

Preserve mutable configuration, explicit overrides, convention ordering, model aliases, navigation bindings, and CLR annotations. A serialized Conceptual Schema Definition Language (CSDL) comparison alone cannot establish equivalence: runtime annotations are also part of the observable result.

Use operation-scoped raw reflection snapshots, not a process-wide `Type` cache. Do not retain collectible application types globally. Do not cache filtered convention results across configuration changes. Do not reuse attribute instances across conventions or builds without evidence that constructor, inheritance, filtering, and mutation semantics are preserved. Nothing here makes an existing builder thread-safe or reusable after its current one-shot build.

## Catalog at a glance

| ID | Opportunity | Class | Priority / effort |
| --- | --- | --- | --- |
| MB11-01 | Build-scoped raw property snapshots | C | P1 / M |
| MB11-02 | Phase-local ignored-property membership | C | P2 / S-M |
| MB11-03 | Collection-shape discovery without repeated iterator scaffolding | C | P2 / M |
| MB11-04 | Configuration lookups with explicit semantic boundaries | C | P2 / M |
| MB11-05 | Materialize CLR-name fallback matches once | C | P1 / S |
| MB11-06 | Deduplicate reachability work when enqueuing | C | P2 / S-M |
| MB11-07 | Narrow built-in attribute metadata reads | C | P2 / M |
| MB11-08 | Centralize nullability interpretation behind the existing policy | C | P1 / M-L |
| MB11-09 | Make assembly-discovery lifetime explicit | C | P1 / M |
| MB11-10 | Observable partial discovery and focused loader tests | C | P2 / M |
| MB11-11 | Ordered convention dispatch without removing mutation boundaries | C | P2 / M |
| MB11-12 | Lower-camel-case allocation and contract cleanup | C | P2 / S-M |
| MB11-13 | Explicit canonical primitive reverse mapping | C | P2 / M |
| MB11-14 | Opt-in generated explicit model configuration | C | P3 / L |
| MB11-15 | Reproducible strongly typed resource generation | C | P2 / M |
| MB11-16 | Reproducible vocabulary-template generation | C | P2 / M |
| MB11-17 | Portable, isolated public-API baseline checks | C | P1 / M |
| MB11-18 | Differential model tests and a measured discovery baseline | C | P1 / M |
| MB11-19 | Deliberate default-value lexical formatting | C | P1 / M |
| MB11-20 | Separate SDK, runtime, target, and package compatibility lanes | N | P1 / M |
| MB11-21 | Check the .NET 11 custom-Type nullability boundary | N | P1 / M |
| MB11-22 | Numeric, date/time, and URI compatibility probes | N | P1 / M |

## Discovery, collections, and model construction

### MB11-01 - Build-scoped raw property snapshots

- **Evidence:** [ConventionsHelpers.cs:91-118][properties] discovers both the current and base type's properties, using `GetProperties(Public | NonPublic | Instance)` before mutable filters. [ODataConventionModelBuilder.cs:254-300][build-lifecycle] sequences discovery, conventions, `OnModelCreating`, and final model construction.
- **Proposed action:** introduce an internal discovery scope owned by one `GetEdmModel` operation. Store raw `PropertyInfo[]` per type and binding-flag combination; keep ignored-property, read-only, base-type, and structural-validity decisions at their existing consumption points. Release the scope on success and failure. See example A.
- **Expected benefit (unmeasured):** fewer repeated reflection-array requests and reusable raw inputs. The runtime already caches reflection metadata; that is not proof of a useful additional saving.
- **Compatibility risk:** a snapshot of filtered properties would become stale as configuration changes. Custom `Type` implementations can also expose nonstandard reflection behavior; define their snapshot contract before enabling this path universally.
- **Acceptance criterion:** equivalent models and CLR annotations for inherited, hidden, indexed, ignored, and read-only properties in normal and query-composition modes; isolated scopes for two builders and disposal of scope references after failures; measure allocations and build time before retaining the optimization.
- **Classification / priority / effort:** C / P1 / M.

### MB11-02 - Phase-local ignored-property membership

- **Evidence:** [ConventionsHelpers.cs:113-118][properties] evaluates `IgnoredProperties().Any(...)` for each candidate, while [ConventionsHelpers.cs:151-169][ignored] recursively concatenates base-type exclusions.
- **Proposed action:** at a stable discovery phase, construct an ordinal name set for ignored properties and use membership checks instead of repeatedly walking the inherited sequence. If filtering remains deferred, rebuild at the same enumeration boundary; do not capture exclusions before a convention can modify them.
- **Expected benefit (unmeasured):** less repeated traversal for deep hierarchies with many exclusions.
- **Compatibility risk:** changing name-based exclusion to `PropertyInfo` identity would change hidden-property behavior; a long-lived set could miss later removals.
- **Acceptance criterion:** base/derived exclusions, same-name hidden properties, and convention-driven property removal produce the same result and ordering as today; a targeted large-hierarchy experiment establishes whether set construction pays for itself.
- **Classification / priority / effort:** C / P2 / S-M.

### MB11-03 - Collection-shape discovery

- **Evidence:** [TypeHelper.cs:273-301][collection] uses `GetInterfaces().Union(new[] { clrType }).FirstOrDefault(...)`; [TypeHelper.cs:119-152][enumerable] separately handles `Task<T>` and enumerable interfaces. [ODataConventionModelBuilder.cs:712-760][property-kind] treats dynamic dictionaries, primitives, instance annotations, and collections in a specific order. [TypeHelperTest.cs:19-61][collection-tests] already covers several positive and negative collection shapes.
- **Proposed action:** replace iterator scaffolding with an order-preserving loop and consider storing raw interface arrays or proven immutable shape results in MB11-01's scope. Keep task unwrapping and ordinary collection classification as distinct policies rather than blindly merging the two helpers.
- **Expected benefit (unmeasured):** less transient enumeration work and fewer repeated interface-array requests.
- **Compatibility risk:** the first matching interface matters for types implementing multiple `IEnumerable<T>` contracts. `string`, binary arrays, dictionaries, and open-type containers must not be reclassified accidentally.
- **Acceptance criterion:** preserve existing tests; add focused ambiguous-interface, array, task, and dictionary cases before changing classification; compare equivalent EDM property kinds and element nullability.
- **Classification / priority / effort:** C / P2 / M.

### MB11-04 - Configuration lookups with explicit semantic boundaries

- **Evidence:** [ODataModelBuilder.cs:23-27][configuration-fields] owns type dictionaries, but [ODataConventionModelBuilder.cs:1083-1093][structural-lookup] searches structural and enum sequences with `SingleOrDefault`. [ODataModelBuilder.cs:580-606][configuration-lookup] already provides a broader lookup, including primitives and lazy primitive-configuration creation.
- **Proposed action:** use `TryGetValue` for existing contains/indexer pairs. Separately design an internal structural/enum lookup that avoids repeated scans without inheriting the broader method's primitive side effects. Preserve virtual collection overrides or explicitly retain the sequence path for derived builders.
- **Expected benefit (unmeasured):** fewer dictionary probes and repeated type-sequence scans in property classification and graph traversal.
- **Compatibility risk:** bypassing virtual `StructuralTypes`/`EnumTypes`, ignoring nullable-enum normalization, or caching misses while types are still being added changes behavior.
- **Acceptance criterion:** base and derived builders, nullable enums, late registrations, removals, and primitive lookup side effects retain their current outcomes; no new public API is required.
- **Classification / priority / effort:** C / P2 / M.

### MB11-05 - Materialize CLR-name fallback matches once

- **Evidence:** [EdmLibHelpers.cs:167-207][clr-fallback] checks existing `ClrTypeAnnotation` first, then calls `Count()` and repeated `SingleOrDefault()` on a deferred assembly/type query.
- **Proposed action:** materialize that fallback query once per lookup and use the snapshot for ambiguity reporting, annotation assignment, and the return value. Retain the annotation-first fast path and existing no-match caching behavior. See example C.
- **Expected benefit (unmeasured):** fewer assembly/type enumerations when resolving an unannotated EDM type, with one consistent candidate set.
- **Compatibility risk:** materialization fixes the candidate set at one point in time and can affect when resolver exceptions occur. Existing generated models already receive CLR type annotations; do not present this fallback as the normal cost for all models.
- **Acceptance criterion:** annotated, zero-match, one-match, and ambiguous cases preserve return values, error parameter/text, and annotations; a counting resolver verifies one enumeration of the fallback candidate sequence.
- **Classification / priority / effort:** C / P1 / S.

### MB11-06 - Deduplicate reachability work when enqueuing

- **Evidence:** [ODataConventionModelBuilder.cs:946-1033][reachability] checks whether related/base/derived types are visited before enqueueing, but marks the current type visited only after traversing its edges.
- **Proposed action:** use a discovered/enqueued set, seed it with the roots, and enqueue each configuration only when first discovered. Preserve the final reachable set and removal phase; do not combine this with changes to type identity or root selection.
- **Expected benefit (unmeasured):** less repeated queue work for diamond-shaped or densely connected model graphs.
- **Compatibility risk:** traversal order changes can expose assumptions in derived configurations or custom collection enumerators, even when the reachable set is unchanged.
- **Acceptance criterion:** self-reference, cycles, diamonds, multiple roots, collections, and base/derived graphs produce identical retained types, properties, and annotations; instrument dequeue counts and measure a graph with shared targets.
- **Classification / priority / effort:** C / P2 / S-M.

### MB11-07 - Narrow built-in attribute metadata reads

- **Evidence:** [AttributeConvention.cs:46-69][attribute-read] instantiates inherited custom attributes before applying an arbitrary public `AttributeFilter`; [AttributeEdmPropertyConvention.cs:66-70][attribute-apply] invokes this per property/convention. [PropertyConfigurationExtensions.cs:53-67][maybe-null] already reads return-parameter `CustomAttributes` metadata for `MaybeNull`.
- **Proposed action:** evaluate narrowly scoped metadata-only readers for compiler nullability attributes and other explicitly supported built-ins. Snapshot raw descriptors if useful, not shared attribute objects. Leave the public predicate-based path intact unless equivalence is proven.
- **Expected benefit (unmeasured):** potentially fewer unnecessary attribute instantiations and a clearer boundary between immutable metadata and mutable convention application.
- **Compatibility risk:** `CustomAttributeData` is not a drop-in replacement for inherited `GetCustomAttributes`; attribute constructors, inheritance, multiplicity validation, and custom predicates can be observable.
- **Acceptance criterion:** inherited and repeated attributes, constructor-observing attributes, custom predicates, and duplicate-attribute diagnostics retain their existing contract; no attribute-instance reuse is introduced without separate proof.
- **Classification / priority / effort:** C / P2 / M.

### MB11-08 - Centralize nullability interpretation behind existing policy

- **Evidence:** [NullableAttributeEdmPropertyConvention.cs:46-65][nullable-flags] reads the first compiler flag; [NullableContextAttributeEdmTypeConvention.cs:44-96][nullable-context] reflects another flag, builds declared-property names, and excludes explicit property metadata. [PropertyConfigurationExtensions.cs:19-105][nullable-policy] adds `MaybeNull` and multiplicity rules. [NullableAttributeEdmPropertyConventionTests.cs:217-250][nullable-tests] already exercises required/nullable/flow-annotation precedence.
- **Proposed action:** put interpretation behind one internal service and compare a `NullabilityInfoContext` prototype with current output. Track CLR member identity separately from a mutable EDM alias when deciding declaration ownership. Retain explicit configuration and `[Required]` precedence, oblivious-state policy, and collection/navigation semantics.
- **Expected benefit (unmeasured):** fewer duplicated metadata rules and easier evaluation of compiler/runtime changes.
- **Compatibility risk:** more complete reflection metadata could silently make existing models stricter, especially inherited/generic properties and collection elements. This is not permission to change public reference-type nullability defaults.
- **Acceptance criterion:** run a differential fixture set covering aliases, inherited/nested contexts, generics, nullable value types, `MaybeNull`, and required/optional overrides; document intentional differences and obtain approval before changing any emitted EDM nullability.
- **Classification / priority / effort:** C / P1 / M-L. `NullabilityInfoContext` predates .NET 11.

### MB11-09 - Make assembly-discovery lifetime explicit

- **Evidence:** [DefaultAssemblyResolver.cs:15-30][assembly-resolver] captures an assembly array per resolver and exposes a shared default instance. [ODataConventionModelBuilder.cs:89-105][resolver-constructor] accepts an application resolver; [ODataConventionModelBuilder.cs:136-146][derived-lazy] creates a lazy derived-type map; [ODataConventionModelBuilder.cs:1115-1153][derived-map] already avoids allocating empty derived-type lists.
- **Proposed action:** document the existing snapshot behavior and provide a recommended explicit resolver pattern with a deliberate model-build lifetime. Evaluate a fresh default snapshot per builder only as a separately reviewed behavior change. Reuse an assembly/type snapshot within the operation where justified.
- **Expected benefit (unmeasured):** more predictable discovery, potentially less scanning when applications select relevant assemblies.
- **Compatibility risk:** changing the default snapshot timing changes which late-loaded types are discovered. Keeping strong references longer can interfere with collectible assembly unloading; narrower discovery can omit valid derived types.
- **Acceptance criterion:** explicit and default resolver behavior is specified for late loading, dynamic assemblies, duplicate assembly inputs, and collectible contexts; test lifetime and inheritance results without adding a global cache.
- **Classification / priority / effort:** C / P1 / M.

### MB11-10 - Observable partial discovery and focused loader tests

- **Evidence:** [TypeHelper.cs:422-472][loaded-types] retains successfully loaded types after `ReflectionTypeLoadException`, skips other failures, and has a null-resolver iterator branch that yields null rather than ending. [TypeHelperTest.cs:294-320][loader-test] contains a commented-out discovery test; [ODataConventionModelBuilderFactory.cs:26-57][test-factory] already offers focused assembly/type fixtures.
- **Proposed action:** specify the internal null-input contract and add executable cases for partial loads, null/dynamic assemblies, and skipped failures. Consider opt-in diagnostics identifying a skipped assembly and exception category without changing the tolerant default or exposing unnecessary application details.
- **Expected benefit (unmeasured):** easier diagnosis of incomplete models and safer discovery refactoring; not a claim that discovery has no existing indirect coverage.
- **Compatibility risk:** throwing where discovery currently skips would break tolerant callers. Diagnostics must be opt-in and avoid retaining application assemblies or dumping full loader details by default.
- **Acceptance criterion:** partial successes remain discoverable, skip behavior remains stable, null input has a deliberate tested outcome, and diagnostics neither change model output nor retain assembly objects after the build.
- **Classification / priority / effort:** C / P2 / M.

### MB11-11 - Ordered convention dispatch with mutation boundaries

- **Evidence:** [ODataConventionModelBuilder.cs:21-71][convention-list] explicitly requires ordered conventions. [ODataConventionModelBuilder.cs:1035-1113][convention-dispatch] repeatedly filters convention categories and takes `Properties.ToArray()` for each property-convention pass.
- **Proposed action:** evaluate precomputed ordered category lists for navigation/operation dispatch. For type/property dispatch, preserve the current interleaving rather than grouping all type conventions before all property conventions. Retain each mutation-safe property snapshot until a convention-specific proof permits removal.
- **Expected benefit (unmeasured):** clearer dispatch policy and possibly less repeated interface filtering.
- **Compatibility risk:** conventions can remove or add configuration; a single cached property list or reordered dispatch can change the model. The static built-in list does not prove that stateful/custom convention interactions or overridden configuration behavior are safe.
- **Acceptance criterion:** required/nullability/key ordering remains unchanged; a convention that removes or renames a property does not invalidate enumeration; navigation and operation callbacks retain their order and application count.
- **Classification / priority / effort:** C / P2 / M.

### MB11-12 - Lower-camel-case allocation and contract cleanup

- **Evidence:** [LowerCamelCaser.cs:81-109][camel] creates a `StringBuilder` and appends a `Substring` for an unchanged suffix. [LowerCamelCaserTest.cs:19-60][camel-tests] records behavior including `MyPI -> mypi` and notes differences from newer Newtonsoft.Json behavior.
- **Proposed action:** prototype a single-result-string implementation using `string.Create`/span copying, while preserving the existing character-based algorithm and virtual customization point. Clarify that the current tests, not another serializer's naming policy, define compatibility. See example D.
- **Expected benefit (unmeasured):** fewer temporary objects for names that require transformation.
- **Compatibility risk:** substituting another camel-case policy or Unicode/rune algorithm can rename public EDM members. Spans are an implementation tool, not a reason to alter output.
- **Acceptance criterion:** retain the current theory cases, option flags, alias behavior, and custom overrides; add focused non-ASCII cases; measure short/common names as well as long acronyms before accepting the change.
- **Classification / priority / effort:** C / P2 / S-M.

### MB11-13 - Explicit canonical primitive reverse mapping

- **Evidence:** [EdmLibHelpers.cs:27-94][primitive-map] maps multiple CLR types to the same EDM primitive and explicitly keeps nondefault mappings at the end. [EdmLibHelpers.cs:141-158][primitive-reverse] finds the first equivalent, nullability-compatible CLR mapping by scanning that table.
- **Proposed action:** define a separate explicit canonical reverse map keyed by primitive kind and requested nullability, with the current choices captured first. Keep spatial equivalence and unsupported/untyped fallbacks explicit. An immutable lookup may be considered; replacing a dictionary with a frozen collection alone is not the objective.
- **Expected benefit (unmeasured):** clearer canonical-type policy and potentially cheaper reverse lookup.
- **Compatibility risk:** regrouping the existing entries can change the selected CLR type, including signed/unsigned, `DateTime`/`DateTimeOffset`, and `XElement`/string choices.
- **Acceptance criterion:** enumerate every existing forward mapping and record reverse results for both nullability states before refactoring; preserve those canonical choices and downstream annotations; benchmark before claiming a lookup benefit.
- **Classification / priority / effort:** C / P2 / M.

## Generated configuration, resources, and test infrastructure

### MB11-14 - Opt-in generated explicit model configuration

- **Evidence:** [ODataModelBuilder.cs:180-220][explicit-api] exposes explicit type/set registration; [EntityTypeConfigurationOfTEntityType.cs:116-131][key-api] and [StructuralTypeConfigurationOfTStructuralType.cs:80-91][string-property-api] support explicit members. [EdmModelHelperMethods.cs:435-459][model-annotations] and [EdmModelHelperMethods.cs:503-512][type-annotations] preserve runtime CLR mappings. [ODataConventionModelBuilderTest.cs:2494-2519][callback-test] demonstrates application mutation after conventions.
- **Proposed action:** prototype a separately opted-in generator producing ordinary explicit builder calls for a declared set of known models. Emit diagnostics for unsupported/dynamic/custom-convention semantics rather than silently dropping them. Permit application configuration to run afterward; keep the conventional builder available. Example B is the proposed output shape, not an implemented generator.
- **Expected benefit (unmeasured):** reviewable registration and potentially less runtime discovery for bounded model shapes.
- **Compatibility risk:** explicit configuration does not automatically reproduce attributes, inferred relationships, query restrictions, vocabulary, custom conventions, or mutation timing. Existing APIs still use expressions/reflection and preserve CLR metadata; generated calls are not automatic trimming or NativeAOT support.
- **Acceptance criterion:** generated and conventional representative models agree on approved semantics, including runtime annotations, aliases, restrictions, defaults, inheritance, and bindings; unsupported cases fail with actionable diagnostics or use an explicit fallback. Any trimming/NativeAOT claim requires separate end-to-end application validation, including dependencies.
- **Classification / priority / effort:** C / P3 / L; optional modernization feature, not a .NET 11-only adoption.

### MB11-15 - Reproducible strongly typed resource generation

- **Evidence:** [Microsoft.OData.ModelBuilder.csproj:33-37][resource-project] and [Microsoft.OData.ModelBuilder.csproj:50-53][resource-generator] associate the resource designer with the `.resx` custom tool. [SRResources.Designer.cs:1-59][resource-designer] identifies generated output, a resource-manager cache, and a mutable culture override.
- **Proposed action:** document and pin a reproducible resource-generation tool/version, then add a regeneration comparison for that output. Make changes to generator inputs/tool configuration, not hand edits to generated accessors. Keep localization and resource-base naming unchanged.
- **Expected benefit (unmeasured):** less generator drift and fewer tool-specific manual changes during SDK upgrades.
- **Compatibility risk:** a generator replacement can alter resource keys, access modifiers, culture fallback, exception text, or emitted nullable annotations.
- **Acceptance criterion:** regeneration is deterministic from the checked-in resource input; all referenced keys resolve; representative formatting and culture-fallback tests retain behavior; the resource manager and culture contract remain intact.
- **Classification / priority / effort:** C / P2 / M; not evidence that the resource manager needs a new application cache.

### MB11-16 - Reproducible vocabulary-template generation

- **Evidence:** [VocabularyTermConfigurationExtensions.tt:1-38][vocabulary-template] references an exact `Microsoft.OData.Edm` package/asset path and writes imports gathered in a `HashSet`. [Microsoft.OData.ModelBuilder.csproj:38-42][vocabulary-project] and [Microsoft.OData.ModelBuilder.csproj:57-60][vocabulary-generator] identify the checked-in generated output and custom tool.
- **Proposed action:** make the template's dependency/tool resolution explicit, sort output-only sets where ordering has no semantic role, and add a regeneration-diff check. Keep its dependency pin intentional rather than mechanically tying generation to whichever runtime asset happens to be installed.
- **Expected benefit (unmeasured):** reproducible generated API changes and easier dependency/SDK transitions.
- **Compatibility risk:** changing vocabulary input versions can add or alter public fluent APIs and annotations; sorting semantic model elements without review can introduce unwanted output churn.
- **Acceptance criterion:** two clean regenerations with the same inputs are byte-identical; any vocabulary update has an inspected API-baseline diff and equivalent annotation tests; generation works without silently relying on an IDE-specific package location.
- **Classification / priority / effort:** C / P2 / M.

### MB11-17 - Portable, isolated public-API baseline checks

- **Evidence:** [PublicApiTest.cs:13-54][api-test] uses the current directory, writes a fixed output filename, compares strings ordinally, and prints a Windows `copy /y` update instruction. [PublicApiHelper.cs:39-86][api-helper] loads assemblies, maintains shared helper state, and can call `Environment.Exit(1)`. The test project already embeds an API baseline at [Microsoft.OData.ModelBuilder.Tests.csproj:14-24][api-resource].
- **Proposed action:** preserve the existing baseline gate while isolating output/state, using an explicit assembly location, and reporting load failures through test assertions rather than terminating the host. Define a canonical newline policy and a platform-neutral update workflow before extending OS/runtime lanes.
- **Expected benefit (unmeasured):** more actionable failures and less incidental runner/platform dependence.
- **Compatibility risk:** broad normalization could hide a real API change; parallel use of the current shared dumper state is not automatically safe.
- **Acceptance criterion:** deliberately added/removed/changed public signatures still fail; repeated isolated invocations produce the same baseline on approved platforms; a load failure fails its test without ending unrelated tests; no baseline is automatically accepted.
- **Classification / priority / effort:** C / P1 / M.

### MB11-18 - Differential model tests and measured discovery baseline

- **Evidence:** [TypeHelperTest.cs:19-61][collection-tests], [NullableAttributeEdmPropertyConventionTests.cs:217-250][nullable-tests], and [ODataConventionModelBuilderTest.cs:2494-2519][callback-test] already cover shape, precedence, and post-convention mutation separately. [EdmModelHelperMethods.cs:435-459][model-annotations] shows non-CSDL runtime annotations that a serialized snapshot would miss.
- **Proposed action:** build a focused differential fixture shared by discovery/collection/generation experiments, plus a separate opt-in measurement harness. Cover small, wide, inherited, shared-graph, attribute-heavy, aliased, and explicit models; create a fresh builder for each measured build.
- **Expected benefit (unmeasured):** evidence for deciding which optimizations matter and a common semantic safety net, not an assertion that the existing suite is insufficient overall.
- **Compatibility risk:** comparing only serialized metadata misses CLR identity/query annotations; noisy timing thresholds can make correctness CI unreliable. Global caches or reused one-shot builders would invalidate measurements.
- **Acceptance criterion:** compare CSDL and CLR type/property/enum mappings, bindings, vocabulary/query restrictions, nullability, and defaults; record runtime/SDK, cold/warm conditions, allocated bytes and distributions; keep performance experiments separate from deterministic correctness gates.
- **Classification / priority / effort:** C / P1 / M.

### MB11-19 - Deliberate default-value lexical formatting

- **Evidence:** [DefaultValueAttributeEdmPropertyConvention.cs:35-48][default-format] uses parameterless `Value.ToString()` for primitive and enum defaults while protecting explicitly added properties. [EdmTypeBuilder.cs:384-394][default-consumer] passes the configured string into the EDM property. [DefaultValueAttributeEdmPropertyConventionTests.cs:49-82][default-tests] already covers simple defaults and explicit override protection.
- **Proposed action:** define EDM-type-aware lexical formatting for attribute-derived defaults, using the EDM dependency's supported literal facilities where appropriate. Separate strings/enums from numeric/temporal formatting; do not replace everything with a blanket invariant `ToString`, which is not an EDM literal specification.
- **Expected benefit (unmeasured):** more predictable metadata across application cultures and clearer handling of unsupported defaults.
- **Compatibility risk:** existing consumers may observe different default strings; null, booleans, enum aliases, floating special values, date/time precision, and custom converted attributes need deliberate policy.
- **Acceptance criterion:** compare metadata and dependency parsing under invariant, `en-US`, and comma-decimal cultures; cover supported numeric/temporal/string/enum forms; preserve explicitly configured strings and override precedence; document approved differences. This source pattern is not a measured .NET 11 regression.
- **Classification / priority / effort:** C / P1 / M.

## Actual .NET 11 transition work

### MB11-20 - Separate SDK, runtime, target, and package compatibility lanes

- **Evidence:** product and test projects currently target `net10.0` at [Microsoft.OData.ModelBuilder.csproj:3-5][product-target] and [Microsoft.OData.ModelBuilder.Tests.csproj:3-5][test-target]. [azure-pipelines-rolling.yml:1-34][rolling-triggers] already has push/PR coverage plus an always-running weekly schedule including `dev-3.x`; [azure-pipelines-rolling.yml:88-118][rolling-tests] builds/tests with .NET 10. [azure-pipelines-nightly.yml:9-25][nightly-triggers] already has weekday and always-running weekly schedules. [azure-pipelines-nightly.yml:282-285][nuget-tool] already specifies NuGet 7.x, minimum 7.6.0.
- **Proposed action:** extend, do not replace, those improvements with a nonpublishing compatibility matrix separating SDK/compiler selection from runtime execution and package consumption. Start with the existing package/target; add a `net11.0` consumer fixture and only propose a library `net11.0` asset when justified by an actual API/benefit.
- **Expected benefit (unmeasured):** attributable SDK/runtime/dependency failures rather than an ambiguous "built on .NET 11" result.
- **Compatibility risk:** installing SDK 11 alone does not run `net10.0` tests on runtime 11. Uncontrolled major roll-forward or retargeting can mask asset-selection and test-host differences; OS expansion also depends on signing/template infrastructure.
- **Acceptance criterion:** record SDK and runtime versions in each lane; distinguish SDK 10/runtime 10 baseline, SDK 11 targeting existing assets with runtime 10, and runtime 11 package-consumer execution; retain present schedules/gates and keep validation separate from signing/publishing.
- **Classification / priority / effort:** N / P1 / M. This proposal does not claim missing CI coverage or successful .NET 11 execution.

### MB11-21 - Check the .NET 11 custom-Type nullability boundary

- **Evidence:** [TypeHelper.cs:93-103][innermost-type] and [TypeHelper.cs:253-256][underlying-type] call `Nullable.GetUnderlyingType`; [EdmLibHelpers.cs:598-601][edm-nullability] uses it too. By contrast, [TypeHelper.cs:389-402][helper-nullability] checks generic shape. The official [.NET 11 change][ref-nullable-type] routes `Nullable.GetUnderlyingType` through a new virtual method; custom `Type` subclasses without the override can throw.
- **Proposed action:** assess the supported boundary for runtime types, delegating/reflection-only types, and application/test `Type` subclasses. Update a custom subclass only if it is in scope and its .NET 11 contract requires it; do not blanket-catch the new exception and turn "unknown" into "not nullable".
- **Expected benefit (unmeasured):** earlier discovery of a concrete runtime-transition incompatibility and consistent documented expectations.
- **Compatibility risk:** ordinary runtime `Type` instances are not the affected custom-subclass case. Unifying the two helper strategies without tests could change behavior in other reflection universes.
- **Acceptance criterion:** execute targeted ordinary/nullable/custom-Type fixtures on .NET 10 and 11, including an override-aware fixture; classify supported/unsupported cases and retain intentional exceptions. No ModelBuilder failure is demonstrated by this document.
- **Classification / priority / effort:** N / P1 / M.

### MB11-22 - Numeric, date/time, and URI compatibility probes

- **Evidence:** [EdmLibHelpers.cs:27-94][primitive-map] maps numeric, date, and time CLR types; [DefaultValueAttributeEdmPropertyConvention.cs:35-48][default-format] converts attribute values to strings; [EdmTypeBuilder.cs:529-550][enum-conversion] converts enum values to `Int64`. [ODataConventionModelBuilderTest.cs:3408-3436][date-tests] already tests `DateOnly`/`TimeOnly` configuration. [ActionConfigurationTest.cs:474-499][uri-test] demonstrates an application-supplied URI-producing link delegate.
- **Proposed action:** create a compatibility checklist tied to reachable conversion/default/link paths: (1) compare decimal/floating-point conversion results when such a conversion actually occurs, including SDK constant folding; (2) verify date/time configuration and separately trace dependency/application parsing before testing invalid style/format arguments; (3) compare relative-URI normalization and malformed-host handling at actual link-delegate boundaries.
- **Expected benefit (unmeasured):** scoped migration guidance and regression fixtures that distinguish runtime behavior from ModelBuilder policy.
- **Compatibility risk:** ModelBuilder mapping a CLR type does not establish that it calls the changed API. The inspected paths do not demonstrate `DateOnly.TryParse`/`TimeOnly.TryParseExact`, decimal-to-floating conversion, or `UriBuilder.Host` failures. URI delegates are application code; do not add a competing parser or suppress expected runtime exceptions.
- **Acceptance criterion:** use the official [numeric][ref-numeric], [date/time][ref-date], and [URI][ref-uri] changes to trace each probe; report an observed difference with a minimal reachable example, or record "not applicable here". Preserve approved valid model/link behavior and explain intentional runtime differences rather than restoring old malformed-input acceptance.
- **Classification / priority / effort:** N / P1 / M; compatibility checks, not demonstrated bugs or a vulnerability investigation.

## Four detailed current/proposed examples

These are discussion examples, not applied changes. Complete helper/type examples below can be placed in an appropriate C# project; the replacement method in example C belongs in the existing internal helper. They have not been compiled, executed, or benchmarked.

### A. Snapshot raw reflection, not mutable model decisions (MB11-01)

**Current:** [property discovery][properties] calls reflection for the structural type and its base, then filters against mutable ignored/read-only configuration.

**Proposed internal helper:** retain the exact binding flags in the cache key so a declared-only nullability query cannot accidentally reuse the broader discovery array.

```csharp
using System;
using System.Collections.Generic;
using System.Reflection;

internal sealed class ModelDiscoveryScope
{
    private readonly Dictionary<(Type Type, BindingFlags Flags), PropertyInfo[]> properties = new();

    internal IReadOnlyList<PropertyInfo> GetProperties(Type type, BindingFlags flags)
    {
        ArgumentNullException.ThrowIfNull(type);
        var key = (type, flags);
        if (!properties.TryGetValue(key, out PropertyInfo[] result))
        {
            result = type.GetProperties(flags);
            properties.Add(key, result);
        }

        return result;
    }
}
```

Create the scope inside the build operation and pass it through internal discovery. Replace only the raw `GetProperties` source; reapply the current predicates and base-property subtraction at their existing points. Do not expose or modify the cached array.

**Observable contract:** ignoring a base property during a later permitted phase still changes the model; building a second model of the same CLR type with different configuration never reuses the first model's filtered result. Count raw reflection requests in an instrumented fixture, then measure whether the scope itself is worthwhile. The helper is deliberately not concurrent and does not make the builder concurrent.

### B. Generate ordinary explicit configuration (MB11-14)

**Current:** a conventional builder discovers keys/properties from a registered entity set. **Proposed:** an opted-in generator emits calls to the existing explicit builder APIs for a known model, with the application still able to customize configuration.

This complete example shows both shapes; `ConfigureGenerated` is illustrative output, not an available generated method in the product.

```csharp
using System;
using System.ComponentModel.DataAnnotations;
using Microsoft.OData.Edm;
using Microsoft.OData.ModelBuilder;

namespace ProposalExamples
{
    public sealed class Product
    {
        public int Id { get; set; }

        [Required]
        public string Name { get; set; } = string.Empty;
    }

    public static class ProductModels
    {
        public static IEdmModel BuildConventional()
        {
            var builder = new ODataConventionModelBuilder
            {
                Namespace = "Catalog",
                ContainerName = "CatalogContainer"
            };
            builder.EntitySet<Product>("Products");
            return builder.GetEdmModel();
        }

        public static void ConfigureGenerated(ODataModelBuilder builder)
        {
            ArgumentNullException.ThrowIfNull(builder);
            builder.Namespace = "Catalog";
            builder.ContainerName = "CatalogContainer";
            var product = builder.EntityType<Product>();
            product.HasKey(p => p.Id);
            product.Property(p => p.Name).IsRequired();
            builder.EntitySet<Product>("Products");
        }

        public static IEdmModel BuildExplicit(Action<ODataModelBuilder> customize)
        {
            var builder = new ODataModelBuilder();
            ConfigureGenerated(builder);
            customize?.Invoke(builder);
            return builder.GetEdmModel();
        }
    }
}
```

**Expected model shape to verify:** `Catalog.Product`, required `Id` key, required string `Name`, and a `Products` entity set in `CatalogContainer`. Compare runtime CLR annotations as well as serialized shape; do not promise full model equivalence from this small example.

The application callback remains a real mutation point, but is not a replacement for the conventional builder's `OnModelCreating` timing or arbitrary conventions. A generator must translate supported conventions explicitly, diagnose unsupported cases, or retain an intentional conventional path. The current model-construction pipeline supplies CLR type annotations and property annotations where required by aliases; bypassing it would lose important runtime information.

This does not remove all reflection, root every member for trimming, or establish NativeAOT support for ModelBuilder, OData.Edm, serializers, and application link factories.

### C. Take one snapshot of fallback CLR matches (MB11-05)

**Current:** after the annotation check, the deferred `GetMatchingTypes` result is counted, queried to create an annotation, and queried again for the return value. Each enumeration can revisit resolver assemblies.

**Proposed replacement of the existing overload in `EdmLibHelpers`:**

```csharp
public static Type GetClrType(this IEdmModel edmModel, IEdmType edmType, IAssemblyResolver assembliesResolver)
{
    IEdmSchemaType edmSchemaType = edmType as IEdmSchemaType;
    Contract.Assert(edmSchemaType != null);

    ClrTypeAnnotation annotation = edmModel.GetAnnotationValue<ClrTypeAnnotation>(edmSchemaType);
    if (annotation != null)
    {
        return annotation.ClrType;
    }

    string typeName = edmSchemaType.FullName();
    Type[] matchingTypes = GetMatchingTypes(typeName, assembliesResolver).ToArray();
    if (matchingTypes.Length > 1)
    {
        throw Error.Argument(
            "edmTypeReference", SRResources.MultipleMatchingClrTypesForEdmType, typeName, String.Join(",", matchingTypes.Select(type => type.AssemblyQualifiedName)));
    }

    Type clrType = matchingTypes.SingleOrDefault();
    edmModel.SetAnnotationValue<ClrTypeAnnotation>(
        edmSchemaType, new ClrTypeAnnotation(clrType));
    return clrType;
}
```

The existing file already imports the required types. **Expected behavior:** an existing annotation avoids scanning; no match returns/caches null as today; one match returns/caches that `Type`; multiple matches retain the existing ambiguity error. Verify exception timing with a custom resolver. This is deliberately not a cross-model type-name cache, and it does not remove the annotation-first fast path.

### D. Keep the camel-case contract while changing allocation strategy (MB11-12)

**Current:** `StringBuilder` accumulates converted characters and a suffix `Substring`. The existing test contract deliberately differs from some serializer naming policies.

**Proposed algorithm experiment:** the following standalone helper expresses a one-result-string alternative. A product change would stay inside the existing virtual method and preserve its overrides/options.

```csharp
using System;

internal static class ProposedCamelCase
{
    internal static string Convert(string name)
    {
        if (String.IsNullOrEmpty(name) || !Char.IsUpper(name[0]))
        {
            return name;
        }

        return string.Create(name.Length, name, static (destination, source) =>
        {
            source.AsSpan().CopyTo(destination);
            for (int index = 0; index < source.Length; index++)
            {
                if (index != 0 &&
                    index + 1 < source.Length &&
                    !Char.IsUpper(source[index + 1]))
                {
                    break;
                }

                destination[index] = Char.ToLowerInvariant(source[index]);
            }
        });
    }
}
```

| Input | Current and proposed output to verify |
| --- | --- |
| `URLValue` | `urlValue` |
| `IOStream` | `ioStream` |
| `MyPI` | `mypi` |
| `ID1` | `iD1` |
| `yourID` | `yourID` |
| empty or null | unchanged |

Compare all existing theory cases and non-ASCII inputs before measuring. A changed public member name is not an acceptable trade for fewer allocations. Neither `string.Create` nor spans require .NET 11.

## Suggested discussion order and implementation gates

1. Agree on semantic baselines, discovery lifetime, and the SDK/runtime matrix (MB11-08, 09, 17, 18, 20-22).
2. Evaluate contained changes independently: materialized fallback matches, ignored-name membership, and naming allocation (MB11-05, 02, 12). Do not combine unrelated optimizations in one measurement.
3. Use evidence from those experiments before expanding into raw discovery snapshots, lookup/queue changes, metadata readers, or convention dispatch (MB11-01, 03, 04, 06, 07, 11, 13).
4. Review lexical-default compatibility and reproducible generation separately (MB11-15, 16, 19). Treat MB11-14 as a separate optional feature design with its own support boundary.

The implementation gate for every accepted proposal is: approved observable contract, focused tests that can fail on the relevant regression, existing applicable suite and API-baseline checks, and actual measurements for performance claims. No performance threshold or compatibility success is established here.

For CI specifically, preserve the present weekly/weekday coverage, authentication/feed setup, analysis gates, and NuGet tool policy. Compatibility-only jobs must not sign or publish. Selecting a newer SDK, running on a newer runtime, retargeting the library, and verifying a packed package in a consumer are four distinct decisions.

**Draft PR title:** `[DO NOT MERGE] .NET 11 and cleanup proposals (discussion only)`. Publication authorizes review of this document, not implementation, merging, or a release.

## Official references

Consulted on 2026-12-29; Microsoft documentation is live and can change. Repository evidence remains pinned to the base above.

- [.NET 11 breaking-change index](https://learn.microsoft.com/en-us/dotnet/core/compatibility/11): distinguishes source, binary, and behavioral changes; not proof that this repository is affected by each listed change.
- [.NET SDK, MSBuild, and Visual Studio versioning](https://learn.microsoft.com/en-us/dotnet/core/porting/versioning-sdk-msbuild-vs): SDK selection is distinct from application target/runtime.
- [`NullabilityInfoContext`, .NET 10 view](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.nullabilityinfocontext?view=net-10.0): an existing reflection API to evaluate, not a .NET 11 invention.
- [Native AOT deployment overview](https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/): generation of registration calls alone does not establish deployment support.
- [Nullable.GetUnderlyingType and custom Type subclasses][ref-nullable-type].
- [Decimal and BigInteger floating-point conversion changes][ref-numeric].
- [DateOnly/TimeOnly parsing argument validation changes][ref-date]: invalid styles or format arguments, not a claim that all malformed date text now throws.
- [URI parsing and UriBuilder validation changes][ref-uri]: scope probes to actual application/dependency call paths.

## Pinned source references

[properties]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Helpers/ConventionsHelpers.cs#L91-L118
[ignored]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Helpers/ConventionsHelpers.cs#L151-L169
[build-lifecycle]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/ODataConventionModelBuilder.cs#L254-L300
[collection]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Commons/TypeHelper.cs#L273-L301
[enumerable]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Commons/TypeHelper.cs#L119-L152
[property-kind]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/ODataConventionModelBuilder.cs#L712-L760
[collection-tests]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/test/Microsoft.OData.ModelBuilder.Tests/Commons/TypeHelperTest.cs#L19-L61
[configuration-fields]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/ODataModelBuilder.cs#L23-L27
[structural-lookup]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/ODataConventionModelBuilder.cs#L1083-L1093
[configuration-lookup]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/ODataModelBuilder.cs#L580-L606
[clr-fallback]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Commons/EdmLibHelpers.cs#L167-L207
[reachability]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/ODataConventionModelBuilder.cs#L946-L1033
[attribute-read]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Conventions/Attributes/AttributeConvention.cs#L46-L69
[attribute-apply]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Conventions/Attributes/AttributeEdmPropertyConvention.cs#L66-L70
[maybe-null]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Property/PropertyConfigurationExtensions.cs#L53-L67
[nullable-flags]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Conventions/Attributes/NullableAttributeEdmPropertyConvention.cs#L46-L65
[nullable-context]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Conventions/Attributes/NullableContextAttributeEdmTypeConvention.cs#L44-L96
[nullable-policy]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Property/PropertyConfigurationExtensions.cs#L19-L105
[nullable-tests]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/test/Microsoft.OData.ModelBuilder.Tests/Conventions/Attributes/NullableAttributeEdmPropertyConventionTests.cs#L217-L250
[assembly-resolver]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Helpers/DefaultAssemblyResolver.cs#L15-L30
[resolver-constructor]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/ODataConventionModelBuilder.cs#L89-L105
[derived-lazy]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/ODataConventionModelBuilder.cs#L136-L146
[derived-map]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/ODataConventionModelBuilder.cs#L1115-L1153
[loaded-types]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Commons/TypeHelper.cs#L422-L472
[loader-test]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/test/Microsoft.OData.ModelBuilder.Tests/Commons/TypeHelperTest.cs#L294-L320
[test-factory]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/test/Microsoft.OData.ModelBuilder.Tests/Commons/ODataConventionModelBuilderFactory.cs#L26-L57
[convention-list]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/ODataConventionModelBuilder.cs#L21-L71
[convention-dispatch]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/ODataConventionModelBuilder.cs#L1035-L1113
[camel]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/LowerCamelCaser.cs#L81-L109
[camel-tests]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/test/Microsoft.OData.ModelBuilder.Tests/LowerCamelCaserTest.cs#L19-L60
[primitive-map]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Commons/EdmLibHelpers.cs#L27-L94
[primitive-reverse]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Commons/EdmLibHelpers.cs#L141-L158
[explicit-api]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/ODataModelBuilder.cs#L180-L220
[key-api]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Types/EntityTypeConfigurationOfTEntityType.cs#L116-L131
[string-property-api]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Types/StructuralTypeConfigurationOfTStructuralType.cs#L80-L91
[model-annotations]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Helpers/EdmModelHelperMethods.cs#L435-L459
[type-annotations]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Helpers/EdmModelHelperMethods.cs#L503-L512
[callback-test]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/test/Microsoft.OData.ModelBuilder.Tests/ODataConventionModelBuilderTest.cs#L2494-L2519
[resource-project]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Microsoft.OData.ModelBuilder.csproj#L33-L37
[resource-generator]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Microsoft.OData.ModelBuilder.csproj#L50-L53
[resource-designer]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/SRResources.Designer.cs#L1-L59
[vocabulary-template]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Vocabularies/VocabularyTermConfigurationExtensions.tt#L1-L38
[vocabulary-project]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Microsoft.OData.ModelBuilder.csproj#L38-L42
[vocabulary-generator]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Microsoft.OData.ModelBuilder.csproj#L57-L60
[api-test]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/test/Microsoft.OData.ModelBuilder.Tests/PublicApi/PublicApiTest.cs#L13-L54
[api-helper]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/test/Microsoft.OData.ModelBuilder.Tests/PublicApi/PublicApiHelper.cs#L39-L86
[api-resource]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/test/Microsoft.OData.ModelBuilder.Tests/Microsoft.OData.ModelBuilder.Tests.csproj#L14-L24
[default-format]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Conventions/Attributes/DefaultValueAttributeEdmPropertyConvention.cs#L35-L48
[default-consumer]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Helpers/EdmTypeBuilder.cs#L384-L394
[default-tests]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/test/Microsoft.OData.ModelBuilder.Tests/Conventions/Attributes/DefaultValueAttributeEdmPropertyConventionTests.cs#L49-L82
[product-target]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Microsoft.OData.ModelBuilder.csproj#L3-L5
[test-target]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/test/Microsoft.OData.ModelBuilder.Tests/Microsoft.OData.ModelBuilder.Tests.csproj#L3-L5
[rolling-triggers]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/build/azure-pipelines-rolling.yml#L1-L34
[rolling-tests]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/build/azure-pipelines-rolling.yml#L88-L118
[nightly-triggers]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/build/azure-pipelines-nightly.yml#L9-L25
[nuget-tool]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/build/azure-pipelines-nightly.yml#L282-L285
[innermost-type]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Commons/TypeHelper.cs#L93-L103
[underlying-type]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Commons/TypeHelper.cs#L253-L256
[edm-nullability]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Commons/EdmLibHelpers.cs#L598-L601
[helper-nullability]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Commons/TypeHelper.cs#L389-L402
[enum-conversion]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Helpers/EdmTypeBuilder.cs#L529-L550
[date-tests]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/test/Microsoft.OData.ModelBuilder.Tests/ODataConventionModelBuilderTest.cs#L3408-L3436
[uri-test]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/test/Microsoft.OData.ModelBuilder.Tests/Operations/ActionConfigurationTest.cs#L474-L499
[ref-nullable-type]: https://learn.microsoft.com/en-us/dotnet/core/compatibility/core-libraries/11/nullable-getunderlyingtype-throws
[ref-numeric]: https://learn.microsoft.com/en-us/dotnet/core/compatibility/core-libraries/11/decimal-biginteger-floating-point-conversions
[ref-date]: https://learn.microsoft.com/en-us/dotnet/core/compatibility/core-libraries/11/dateonly-timeonly-tryparse-argumentexception
[ref-uri]: https://learn.microsoft.com/en-us/dotnet/core/compatibility/networking/11/uri-parsing-validation
