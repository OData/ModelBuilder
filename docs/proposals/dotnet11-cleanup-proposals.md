# ModelBuilder cleanup and .NET 11 compatibility proposals

## Review first

| Proposal | Change and value | Main review question |
| --- | --- | --- |
| [2. CLR resolution](#mb-2) | Enumerate fallback matches once; make assembly snapshots explicit. | Are ambiguity, annotations, and late-loading behavior preserved? |
| [3. Loader failures](#mb-3) | Replace yield-then-null-dereference behavior with a deliberate null contract. | When should failure occur, and must partial discovery remain tolerant? |
| [5. Nullability](#mb-5) | Centralize metadata interpretation and distinguish CLR names from aliases. | Are existing required/optional rules retained? |
| [10. .NET 11 compatibility](#mb-10) | Separate compiler, runtime, and packed-package consumer checks. | Does the existing asset build and behave correctly on each lane? |

## Next decisions

| Proposal | Change and value | Main review question |
| --- | --- | --- |
| [1. Discovery scope](#mb-1) | Reuse raw reflection inputs during one model build. | Does it save meaningful work without caching mutable decisions? |
| [4. Graph/dispatch](#mb-4) | Reduce repeated lookups and queue entries. | Are virtual overrides, convention order, and retained types unchanged? |
| [6. Naming](#mb-6) | Remove intermediate camel-case allocations. | Are all existing names and overrides unchanged? |
| [7. Primitive/default values](#mb-7) | Make reverse mappings and lexical defaults explicit. | Are CLR identity, cultures, and explicit defaults preserved? |
| [8. Generation](#mb-8) | Make resource/T4 output reproducible; explore bounded explicit registration. | Are generated APIs and runtime model annotations equivalent? |
| [9. Validation tooling](#mb-9) | Isolate API checks and compare model semantics beyond CSDL. | Can checks fail accurately without terminating unrelated tests? |

## Evidence and examples

<a name="mb-1"></a>
<details>
<summary><strong>1. Scope reflection snapshots to one model build</strong></summary>


**Source:** [property discovery][properties] repeatedly requests raw properties, then applies mutable exclusions and read-only rules; [ignored properties][ignored] walks entity inheritance. [Collection discovery][collection] combines interfaces with the type through `Union`; [task/enumerable discovery][enumerable] has a different policy.

**Action/benefit:** introduce an operation-owned scope containing raw property/interface arrays and an ordinal ignored-name set built at a stable enumeration boundary. Replace collection iterator scaffolding with an order-preserving loop, checking interfaces before the type itself; keep task unwrapping separate. Measure reduced reflection/traversal work against the runtime's existing caching before retaining extra caches.

**Gates:** reapply structural-validity, read-only, ignored-property and base-property subtraction rules at their existing consumption points; never cache filtered results across mutations. Preserve name-based exclusions for hidden properties and the first matching `IEnumerable<T>` interface. Cover arrays, ambiguous interfaces, strings, binary properties, dictionaries and tasks. Release scope references on success/failure without global `Type` retention; define the custom-Type snapshot boundary and preserve the [one-shot lifecycle][build-lifecycle], query-composition mode and callback timing.

Proposed raw-property helper:

```csharp
using System;
using System.Collections.Generic;
using System.Reflection;

internal sealed class ModelDiscoveryScope
{
    private readonly Dictionary<ValueTuple<Type, BindingFlags>, PropertyInfo[]> properties = new();

    internal IReadOnlyList<PropertyInfo> GetProperties(Type type, BindingFlags flags)
    {
        ArgumentNullException.ThrowIfNull(type);
        ValueTuple<Type, BindingFlags> key = new(type, flags);
        if (!properties.TryGetValue(key, out PropertyInfo[] result))
        {
            result = type.GetProperties(flags);
            properties.Add(key, result);
        }
        return result;
    }
}
```

Create and pass this scope within `GetEdmModel`; consumers must not modify or expose the backing arrays. Keeping binding flags in the key prevents a declared-only nullability query from reusing a broader discovery result.

</details>

<a name="mb-2"></a>
<details>
<summary><strong>2. Resolve fallback CLR matches once; make assembly lifetime explicit</strong></summary>


**Source:** [CLR fallback][clr-fallback] checks `ClrTypeAnnotation` first, then counts and repeatedly queries a deferred assembly/type sequence. The [default resolver][assembly-resolver] captures assemblies at resolver construction, while conventional builders share its default instance. The [derived-type map][derived-map] is already lazy and avoids empty lists.

**Action/benefit:** materialize fallback matches once per lookup for a consistent candidate set and less repeated scanning. Recommend an explicit resolver scoped to the intended discovery lifetime; share raw assembly/type inputs only within that scope. Review a fresh default snapshot separately because it changes late-loading behavior. Already annotated models retain their fast path.

Proposed replacement inside the existing `EdmLibHelpers` overload:

```csharp
public static Type GetClrType(this IEdmModel edmModel, IEdmType edmType,
    IAssemblyResolver assembliesResolver)
{
    IEdmSchemaType edmSchemaType = edmType as IEdmSchemaType;
    Contract.Assert(edmSchemaType != null);
    ClrTypeAnnotation annotation = edmModel.GetAnnotationValue<ClrTypeAnnotation>(edmSchemaType);
    if (annotation != null)
    {
        return annotation.ClrType;
    }

    string typeName = edmSchemaType.FullName();
    Type[] matches = GetMatchingTypes(typeName, assembliesResolver).ToArray();
    if (matches.Length > 1)
    {
        throw Error.Argument(
            "edmTypeReference", SRResources.MultipleMatchingClrTypesForEdmType, typeName, String.Join(",", matches.Select(type => type.AssemblyQualifiedName)));
    }

    Type clrType = matches.SingleOrDefault();
    edmModel.SetAnnotationValue<ClrTypeAnnotation>(edmSchemaType, new ClrTypeAnnotation(clrType));
    return clrType;
}
```

The existing file supplies imports and internal helpers.

**Gates:** annotated/zero/one/multiple-match cases must retain results, null annotations and ambiguity diagnostics. Use a counting resolver to check enumeration count and exception timing. Test explicit/default snapshots, late loading, duplicate assembly inputs and collectible contexts; do not silently narrow valid derived-type discovery.

</details>

<a name="mb-3"></a>
<details>
<summary><strong>3. Fix and test loader failure boundaries</strong></summary>


**Source:** [GetLoadedTypes][loaded-types] keeps successful types from `ReflectionTypeLoadException` and skips other assembly failures. Its null-resolver branch yields a null item **and then continues into a null dereference** when enumeration resumes. A [direct loader test][loader-test] is commented out; builder constructors separately reject null resolvers.

**Action/benefit:** replace that internal null-input behavior with a deliberate contract, preferably `ArgumentNullException`, specifying call-time versus enumeration-time failure. Add focused fixtures for deterministic failure and incomplete-model diagnosis. Optional diagnostics can identify skipped assemblies and exception categories while retaining tolerant discovery.

**Gates:** fully enumerate the null-input case, not merely its first item. Cover partial loads with null entries, visibility filtering, null/dynamic assemblies and other skipped failures. Preserve successful discoveries and tolerant defaults. Diagnostics must be opt-in, avoid full loader-detail disclosure by default and not retain assemblies after use.

</details>

<a name="mb-4"></a>
<details>
<summary><strong>4. Reduce model-graph work without changing dispatch semantics</strong></summary>


**Source:** [configuration lookup][configuration-lookup] uses contains/indexer pairs and can lazily create primitive configurations. The narrower [structural/enum lookup][structural-lookup] scans virtual sequences. [Reachability pruning][reachability] marks visited configurations only after traversing edges, allowing duplicate queue entries. [Convention dispatch][convention-dispatch] interleaves type/property callbacks and snapshots properties per convention.

**Action/benefit:** use `TryGetValue` for existing dictionary probe pairs; separately design a structural/enum-only lookup preserving virtual overrides and nullable-enum normalization. Seed a discovered set from explicit roots and enqueue each configuration only once. Precompute ordered navigation/operation categories only if measurement justifies it, preserving the [ordered list][convention-list] and type/property interleaving. These changes target fewer probes, scans and duplicate graph visits.

**Gates:** do not cache misses while registration remains mutable or replace the narrow lookup with a primitive-creating API. Test derived builders, late additions/removals, cycles, self-reference, diamonds, multiple roots and inheritance. Keep property snapshots where conventions can mutate configuration; verify callback order/count and the final retained model, not queue counts alone.

</details>

<a name="mb-5"></a>
<details>
<summary><strong>5. Centralize nullability metadata while preserving the existing policy</strong></summary>


**Source:** [property nullability][nullable-flags] reads the first compiler flag; [context nullability][nullable-context] compares CLR declared-property names with mutable EDM property names. The [shared policy][nullable-policy] handles `MaybeNull` and navigation multiplicity. [Existing tests][nullable-tests] already fix precedence for `Required`, `MaybeNull`, `AllowNull`, `NotNull` and `DisallowNull`.

**Action/benefit:** centralize interpretation for an auditable policy and fewer repeated reads. Separate CLR declaration identity from EDM aliases, including names changed by `DataMember` before nullable-context dispatch. Evaluate metadata-only compiler-attribute readers and compare a [`NullabilityInfoContext`][ref-nullability] prototype with current output rather than substituting it wholesale.

**Gates:** cover alias, inherited/hidden and constructed-generic members. Distinguish [`ReadState`][ref-read-state] from [`WriteState`][ref-write-state]: current tests leave nullable `[NotNull]` properties nullable and do not make `[AllowNull]`/`[DisallowNull]` determine EDM nullability. Preserve explicit configuration, `[Required]`, oblivious/unknown metadata, `MaybeNull`, collection and navigation policy. Keep public `AttributeFilter` behavior on the [attribute-instance path][attribute-read], including inheritance, duplicate diagnostics and observable constructors; do not reuse mutable attribute instances.

An existing-API probe for comparing read/write metadata, not an EDM policy implementation:

```csharp
#nullable enable
using System.Diagnostics.CodeAnalysis;
using System.Reflection;

public sealed class NullabilityProbe
{
    [AllowNull]
    public string Name { get; set; } = string.Empty;
}

public static class ProbeReader
{
    public static NullabilityInfo Inspect() =>
        new NullabilityInfoContext().Create(typeof(NullabilityProbe).GetProperty("Name")!);
}
```

Use the probe alongside the existing EDM expectations; approve any intentional metadata change separately.

</details>

<a name="mb-6"></a>
<details>
<summary><strong>6. Preserve the lower-camel-case naming contract with fewer intermediates</strong></summary>


**Source:** [LowerCamelCaser][camel] uses `StringBuilder` plus a suffix `Substring`; [tests][camel-tests] preserve rules that differ from some serializer naming policies.

**Action/benefit:** experiment with [`string.Create`][ref-string-create] inside the existing virtual method to eliminate intermediate builder/suffix allocations, preserving options, overrides and model member names.

Proposed standalone algorithm:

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
                if (index != 0 && index + 1 < source.Length && !Char.IsUpper(source[index + 1]))
                {
                    break;
                }
                destination[index] = Char.ToLowerInvariant(source[index]);
            }
        });
    }
}
```

**Gates:** retain `URLValue -> urlValue`, `IOStream -> ioStream`, `MyPI -> mypi`, `ID1 -> iD1`, and unchanged `yourID`, empty and null inputs. Compare all existing cases, non-ASCII input and reflected/explicit/attribute names before measuring allocations. This API does not require .NET 11.

</details>

<a name="mb-7"></a>
<details>
<summary><strong>7. Make primitive reverse mapping and default strings deliberate</strong></summary>


**Source:** the [forward primitive map][primitive-map] has multiple CLR representations per EDM kind and intentionally places nondefault mappings last. [Reverse lookup][primitive-reverse] selects the first equivalent, nullability-compatible entry. [Attribute defaults][default-format] use parameterless `Value.ToString()`; [model construction][default-consumer] passes that string into the EDM property.

**Action/benefit:** record canonical reverse choices explicitly, keyed by primitive kind and nullability, for stable CLR identity. Independently define EDM-type-aware lexical formatting for culture-independent attribute defaults, leaving explicit strings untouched.

**Gates:** enumerate current reverse results for both nullability states, including spatial, untyped and unsupported paths. Preserve `DateTimeOffset` versus `DateTime`, signed/unsigned and string/`XElement` choices.

For defaults, compare invariant, `en-US` and comma-decimal cultures; cover booleans, enums/flags, null attributes, floating special values and temporal precision. Retain [explicit override protection][default-tests]. [`XmlConvert.ToString`][ref-xml-convert] offers typed XML lexical conversions for booleans and decimals, but is not a universal EDM-default formatter: validate each selected representation through the supported EDM dependency before adopting it.

Concrete candidate comparisons: `true.ToString()` produces `True`, whereas `XmlConvert.ToString(true)` produces `true`; a decimal default must not acquire a culture-specific comma. Strings, enums and date/time types need their own approved policies, not a blanket invariant `ToString`.

</details>

<a name="mb-8"></a>
<details>
<summary><strong>8. Make generated artifacts reproducible</strong></summary>


**Source:** the [project][product-project] identifies resource and vocabulary custom tools and checked-in outputs. The [resource designer][resource-designer] already caches `ResourceManager` and exposes a culture override. The [vocabulary template][vocabulary-template] hard-codes the `Microsoft.OData.Edm` 9.0.0 `net10.0` asset and emits imports from a `HashSet`.

**Action/benefit:** pin reproducible resource/T4 tooling and dependency resolution, sort output-only import sets, and add regeneration-diff checks for reviewable changes without implicit IDE/package-location dependencies. Update inputs/tool configuration rather than generated accessors.

**Gates:** two regenerations from identical inputs must be byte-identical. Preserve resource keys, base name, access modifiers, culture fallback and formatting. Review vocabulary updates against public-API baselines and annotation tests; do not sort semantic elements indiscriminately or automatically substitute the newest dependency asset.

**Optional generated configuration:** prototype opt-in output for bounded, known models using existing [type/set registration][explicit-api], [key][key-api] and [property][string-property-api] APIs, making registration reviewable and potentially reducing discovery. Diagnose unsupported/custom conventions or select an explicit conventional fallback; never silently omit them. Reuse the existing construction path to preserve [CLR type/property/enum annotations][model-annotations]. Differentially verify aliases, restrictions, defaults, inheritance, bindings and customization timing; a post-generation callback is not equivalent to `OnModelCreating`. This is neither a claim of full convention equivalence nor reflection-free, trimming or NativeAOT support.

</details>

<a name="mb-9"></a>
<details>
<summary><strong>9. Isolate public-API checks and differential model validation</strong></summary>


**Source:** [PublicApiTest][api-test] relies on the current directory and a fixed output filename. [PublicApiHelper][api-helper] maintains shared dumper state and calls `Environment.Exit(1)` on load failure; the [test project][test-project] embeds the baseline. [Model annotations][model-annotations] include CLR mappings, query settings, restrictions and dictionary/container metadata absent from serialized CSDL.

**Action/benefit:** locate the product assembly explicitly, isolate dumper state/output and fail the relevant test instead of terminating the host. Define canonical newline handling and a platform-neutral, manually reviewed baseline-update workflow; share differential fixtures across refactorings. This makes failures attributable to signature/model changes rather than runner layout or interference.

**Gates:** added/removed/changed public signatures must still fail; do not broadly normalize away API differences or auto-accept baselines. Compare CSDL **and** CLR type/property/enum mappings, aliases, bindings, restrictions, query settings, nullability and defaults. Cover small/wide/inherited/shared-graph/attribute-heavy models and post-convention mutation.

Keep performance measurements separate from deterministic correctness CI. Use a fresh one-shot builder per sample, record SDK/runtime and cold/warm conditions, and compare allocated bytes and timing distributions. No measured saving is established by these proposals.

</details>

<a name="mb-10"></a>
<details>
<summary><strong>10. Separate .NET 11 SDK, runtime and package-consumer checks</strong></summary>


**Source:** [product][product-project] and [tests][test-project] target `net10.0`. The [rolling pipeline][rolling-pipeline] already covers pushes, PRs and an always-running weekly schedule; the [nightly pipeline][nightly-pipeline] has weekday/weekly schedules and a NuGet 7.x publishing policy.

**Action/benefit:** add nonpublishing lanes to distinguish [SDK/MSBuild][ref-sdk] failures from runtime/package asset-selection failures: SDK 10/runtime 10 with existing `net10.0` projects as baseline; SDK 11 targeting unchanged `net10.0` projects on runtime 10; and an SDK 11-built `net11.0` consumer exercising the packed existing package on runtime 11.

**Gates:** pin/record SDK and actual executing runtime, inspect resolved package assets and verify the consumer exercises model construction. Installing SDK 11 alone does not move `net10.0` tests onto runtime 11. Avoid uncontrolled major roll-forward; propose a library `net11.0` asset only for a demonstrated need. Retain feed authentication, analysis gates, schedules and publishing-tool policy; compatibility jobs must not sign or publish.

### Target the documented custom-Type nullability change

**Source:** [TypeHelper][underlying-type] and [EdmLibHelpers][edm-nullability] call `Nullable.GetUnderlyingType`; another [helper][helper-nullability] instead compares generic shape. The official [.NET 11 change][ref-nullable-type] forwards to `Type.GetNullableUnderlyingType()`.

**Action:** test ordinary runtime types, supported reflection universes and genuinely custom `Type` subclasses against the current model policy.

**Gates:** a direct custom subclass without an implementation can now throw `NotSupportedException`. Framework-supplied implementations, including `TypeDelegator`, reflection-emit types and `MetadataLoadContext` types, override the method; do not label them generically broken. Correct cross-universe recognition can also return an underlying type where the old implementation returned null, so compare the generic-shape helper rather than assuming equivalence. Add an override only to an owned/supported custom subclass, and only in a .NET 11-targeted fixture. Do not catch the exception and silently treat an unknown type as nonnullable.

</details>

## Sources

Repository citations pin `OData/ModelBuilder` to `b939b06f7d8d239121fbf04bd7b5716b967e69da` (`dev-3.x`). Official API/change references were checked on 2026-12-30. Examples are proposed, not compiled or executed.

[properties]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Helpers/ConventionsHelpers.cs#L91-L118
[ignored]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Helpers/ConventionsHelpers.cs#L151-L169
[collection]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Commons/TypeHelper.cs#L273-L301
[enumerable]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Commons/TypeHelper.cs#L119-L152
[build-lifecycle]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/ODataConventionModelBuilder.cs#L254-L300
[clr-fallback]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Commons/EdmLibHelpers.cs#L167-L207
[assembly-resolver]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Helpers/DefaultAssemblyResolver.cs#L15-L30
[derived-map]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/ODataConventionModelBuilder.cs#L1115-L1153
[loaded-types]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Commons/TypeHelper.cs#L422-L472
[loader-test]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/test/Microsoft.OData.ModelBuilder.Tests/Commons/TypeHelperTest.cs#L294-L320
[configuration-lookup]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/ODataModelBuilder.cs#L580-L606
[structural-lookup]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/ODataConventionModelBuilder.cs#L1083-L1093
[reachability]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/ODataConventionModelBuilder.cs#L946-L1033
[convention-dispatch]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/ODataConventionModelBuilder.cs#L1035-L1113
[convention-list]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/ODataConventionModelBuilder.cs#L21-L71
[nullable-flags]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Conventions/Attributes/NullableAttributeEdmPropertyConvention.cs#L46-L65
[nullable-context]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Conventions/Attributes/NullableContextAttributeEdmTypeConvention.cs#L44-L96
[nullable-policy]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Property/PropertyConfigurationExtensions.cs#L19-L105
[nullable-tests]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/test/Microsoft.OData.ModelBuilder.Tests/Conventions/Attributes/NullableAttributeEdmPropertyConventionTests.cs#L217-L268
[attribute-read]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Conventions/Attributes/AttributeConvention.cs#L46-L69
[camel]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/LowerCamelCaser.cs#L81-L109
[camel-tests]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/test/Microsoft.OData.ModelBuilder.Tests/LowerCamelCaserTest.cs#L19-L60
[primitive-map]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Commons/EdmLibHelpers.cs#L27-L94
[primitive-reverse]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Commons/EdmLibHelpers.cs#L141-L158
[default-format]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Conventions/Attributes/DefaultValueAttributeEdmPropertyConvention.cs#L35-L48
[default-consumer]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Helpers/EdmTypeBuilder.cs#L384-L394
[default-tests]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/test/Microsoft.OData.ModelBuilder.Tests/Conventions/Attributes/DefaultValueAttributeEdmPropertyConventionTests.cs#L49-L82
[product-project]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Microsoft.OData.ModelBuilder.csproj#L1-L60
[resource-designer]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/SRResources.Designer.cs#L1-L59
[vocabulary-template]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Vocabularies/VocabularyTermConfigurationExtensions.tt#L1-L38
[explicit-api]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/ODataModelBuilder.cs#L180-L220
[key-api]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Types/EntityTypeConfigurationOfTEntityType.cs#L116-L131
[string-property-api]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Types/StructuralTypeConfigurationOfTStructuralType.cs#L80-L91
[api-test]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/test/Microsoft.OData.ModelBuilder.Tests/PublicApi/PublicApiTest.cs#L13-L54
[api-helper]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/test/Microsoft.OData.ModelBuilder.Tests/PublicApi/PublicApiHelper.cs#L39-L86
[test-project]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/test/Microsoft.OData.ModelBuilder.Tests/Microsoft.OData.ModelBuilder.Tests.csproj#L1-L24
[model-annotations]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Helpers/EdmModelHelperMethods.cs#L435-L459
[rolling-pipeline]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/build/azure-pipelines-rolling.yml#L1-L118
[nightly-pipeline]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/build/azure-pipelines-nightly.yml#L1-L285
[underlying-type]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Commons/TypeHelper.cs#L253-L256
[edm-nullability]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Commons/EdmLibHelpers.cs#L598-L601
[helper-nullability]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Commons/TypeHelper.cs#L389-L402
[ref-nullability]: https://learn.microsoft.com/en-us/dotnet/api/system.reflection.nullabilityinfocontext?view=net-10.0
[ref-read-state]: https://learn.microsoft.com/en-us/dotnet/api/system.reflection.nullabilityinfo.readstate?view=net-10.0
[ref-write-state]: https://learn.microsoft.com/en-us/dotnet/api/system.reflection.nullabilityinfo.writestate?view=net-10.0
[ref-string-create]: https://learn.microsoft.com/en-us/dotnet/api/system.string.create?view=net-10.0
[ref-xml-convert]: https://learn.microsoft.com/en-us/dotnet/api/system.xml.xmlconvert.tostring?view=net-10.0
[ref-sdk]: https://learn.microsoft.com/en-us/dotnet/core/porting/versioning-sdk-msbuild-vs
[ref-nullable-type]: https://learn.microsoft.com/en-us/dotnet/core/compatibility/core-libraries/11/nullable-getunderlyingtype-throws
