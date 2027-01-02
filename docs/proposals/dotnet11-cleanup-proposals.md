# ModelBuilder: focused improvements

| Proposal | Value | Main check |
| --- | --- | --- |
| 1. CLR fallback resolution | Enumerate matching types once instead of repeatedly scanning. | Preserve annotations, ambiguity errors, and resolver behavior. |
| 2. Loader failures | Replace yield-then-null-dereference behavior with a clear contract. | Keep partial-load discovery tolerant. |
| 3. Alias-aware nullability | Separate CLR member identity from mutable EDM names. | Preserve existing required/optional and attribute precedence rules. |
| 4. Culture-independent defaults | Emit deliberate EDM lexical values for attribute defaults. | Preserve explicit overrides and supported representations. |
| 5. .NET 11 compatibility | Verify compiler, runtime, and existing package consumption separately. | Include supported custom-Type nullability behavior. |

## Evidence and checks

<details>
<summary>1. CLR fallback resolution</summary>

[CLR fallback][fallback] counts and repeatedly queries a deferred type sequence. Materialize once per lookup while retaining the annotation-first fast path. Use a counting resolver; compare zero, one, and multiple matches, cached null annotations, and exception timing. Do not introduce a global type cache or change assembly snapshot timing.

Proposed local replacement for the deferred sequence:

```csharp
Type[] matchingTypes = GetMatchingTypes(typeName, assembliesResolver).ToArray();
```

</details>

<details>
<summary>2. Loader failures</summary>

[GetLoadedTypes][loader] yields null for a null resolver and then dereferences it when enumeration resumes. Define a deliberate null contract, including failure timing. Fully enumerate test inputs; preserve successfully loaded types and current tolerant handling of partial assembly failures.

</details>

<details>
<summary>3. Alias-aware nullability</summary>

[Nullable-context handling][nullability] compares CLR declared-property names with mutable EDM names. Track CLR member identity separately when aliases change. Compare inherited/generic/hidden members, renamed properties, `[Required]`, `MaybeNull`, and explicit overrides. Do not substitute `NullabilityInfoContext` wholesale or change existing EDM defaults.

</details>

<details>
<summary>4. Culture-independent defaults</summary>

[Attribute defaults][defaults] use parameterless `ToString()` before [model construction][default-consumer]. Define type-specific EDM lexical formatting, not a blanket invariant conversion. Compare boolean, numeric, enum, and temporal values under invariant and comma-decimal cultures; preserve explicitly configured strings and override precedence.

</details>

<details>
<summary>5. .NET 11 compatibility</summary>

The [product][project] targets `net10.0`. Keep its baseline, compile unchanged targets with SDK 11, and execute a `net11.0` consumer of the packed package. Record resolved assets and actual executing runtime; do not equate an SDK upgrade with runtime execution.

[Nullable.GetUnderlyingType callers][underlying-type] also need targeted checks for the [.NET 11 custom-Type change][nullable-change]. Ordinary runtime types are not the failing custom-subclass case. Keep intentional exceptions instead of treating unknown types as nonnullable.

</details>

Examples are proposals, not executed implementations.

[fallback]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Commons/EdmLibHelpers.cs#L167-L207
[loader]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Commons/TypeHelper.cs#L422-L472
[nullability]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Conventions/Attributes/NullableContextAttributeEdmTypeConvention.cs#L44-L96
[defaults]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Conventions/Attributes/DefaultValueAttributeEdmPropertyConvention.cs#L35-L48
[default-consumer]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Helpers/EdmTypeBuilder.cs#L384-L394
[project]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Microsoft.OData.ModelBuilder.csproj#L1-L60
[underlying-type]: https://github.com/OData/ModelBuilder/blob/b939b06f7d8d239121fbf04bd7b5716b967e69da/src/Microsoft.OData.ModelBuilder/Commons/TypeHelper.cs#L253-L256
[nullable-change]: https://learn.microsoft.com/en-us/dotnet/core/compatibility/core-libraries/11/nullable-getunderlyingtype-throws
