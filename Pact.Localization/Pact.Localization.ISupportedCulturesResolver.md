#### [Pact.Localization](Pact.Localization-Index.md 'Pact.Localization-Index')
### [Pact.Localization](Pact.Localization.md 'Pact.Localization')

## ISupportedCulturesResolver Interface

Used by [DynamicLocalizationMiddleware](Pact.Localization.DynamicLocalizationMiddleware.md 'Pact.Localization.DynamicLocalizationMiddleware') to allow the application to define how the set of supported cultures are resolved for an HttpContext

```csharp
public interface ISupportedCulturesResolver
```

| Methods | |
| :--- | :--- |
| [GetSupportedCulturesAsync(HttpContext)](Pact.Localization.ISupportedCulturesResolver.GetSupportedCulturesAsync(Microsoft.AspNetCore.Http.HttpContext).md 'Pact.Localization.ISupportedCulturesResolver.GetSupportedCulturesAsync(Microsoft.AspNetCore.Http.HttpContext)') | Determines the list of cultures available for selection for a context (likely based on the authenticated user) |
