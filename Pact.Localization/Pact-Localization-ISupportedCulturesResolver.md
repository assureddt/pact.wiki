#### [Pact.Localization](Pact-Localization-Index 'Pact.Localization-Index')
### [Pact.Localization](Pact-Localization 'Pact.Localization')
## ISupportedCulturesResolver Interface
Used by [DynamicLocalizationMiddleware](Pact-Localization-DynamicLocalizationMiddleware 'Pact.Localization.DynamicLocalizationMiddleware') to allow the application to define how the set of supported cultures are resolved for an HttpContext  
```csharp
public interface ISupportedCulturesResolver
```

| Methods | |
| :--- | :--- |
| [GetSupportedCulturesAsync(HttpContext)](Pact-Localization-ISupportedCulturesResolver-GetSupportedCulturesAsync(Microsoft-AspNetCore-Http-HttpContext) 'Pact.Localization.ISupportedCulturesResolver.GetSupportedCulturesAsync(Microsoft.AspNetCore.Http.HttpContext)') | Determines the list of cultures available for selection for a context (likely based on the authenticated user)<br/> |
