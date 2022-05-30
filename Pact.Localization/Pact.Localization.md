#### [Pact.Localization](Pact.Localization-Index.md 'Pact.Localization-Index')

## Pact.Localization Namespace

| Classes | |
| :--- | :--- |
| [DynamicLocalizationMiddleware](Pact.Localization.DynamicLocalizationMiddleware.md 'Pact.Localization.DynamicLocalizationMiddleware') | Enables automatic setting of the culture for [Microsoft.AspNetCore.Http.HttpRequest](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Http.HttpRequest 'Microsoft.AspNetCore.Http.HttpRequest')s based on information<br/>sent by the client in headers and logic provided by the application. |
| [ServiceCollectionExtensions](Pact.Localization.ServiceCollectionExtensions.md 'Pact.Localization.ServiceCollectionExtensions') | |

| Interfaces | |
| :--- | :--- |
| [ISupportedCulturesResolver](Pact.Localization.ISupportedCulturesResolver.md 'Pact.Localization.ISupportedCulturesResolver') | Used by [DynamicLocalizationMiddleware](Pact.Localization.DynamicLocalizationMiddleware.md 'Pact.Localization.DynamicLocalizationMiddleware') to allow the application to define how the set of supported cultures are resolved for an HttpContext |
