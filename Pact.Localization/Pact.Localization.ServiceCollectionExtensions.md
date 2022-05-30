#### [Pact.Localization](Pact.Localization-Index.md 'Pact.Localization-Index')
### [Pact.Localization](Pact.Localization.md 'Pact.Localization')

## ServiceCollectionExtensions Class

```csharp
public static class ServiceCollectionExtensions
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ServiceCollectionExtensions

| Methods | |
| :--- | :--- |
| [UseDynamicRequestLocalization(this IApplicationBuilder)](Pact.Localization.ServiceCollectionExtensions.UseDynamicRequestLocalization(thisMicrosoft.AspNetCore.Builder.IApplicationBuilder).md 'Pact.Localization.ServiceCollectionExtensions.UseDynamicRequestLocalization(this Microsoft.AspNetCore.Builder.IApplicationBuilder)') | Adds the [DynamicLocalizationMiddleware](Pact.Localization.DynamicLocalizationMiddleware.md 'Pact.Localization.DynamicLocalizationMiddleware') to automatically set culture information for<br/>requests based on information provided by the client.<br/>NOTE: probably want this placed towards the bottom of the middleware stack to ensure the HttpContext is furnished with an Identity by the time it arrives |
| [UseDynamicRequestLocalization(this IApplicationBuilder, RequestLocalizationOptions)](Pact.Localization.ServiceCollectionExtensions.UseDynamicRequestLocalization(thisMicrosoft.AspNetCore.Builder.IApplicationBuilder,Microsoft.AspNetCore.Builder.RequestLocalizationOptions).md 'Pact.Localization.ServiceCollectionExtensions.UseDynamicRequestLocalization(this Microsoft.AspNetCore.Builder.IApplicationBuilder, Microsoft.AspNetCore.Builder.RequestLocalizationOptions)') | Adds the [DynamicLocalizationMiddleware](Pact.Localization.DynamicLocalizationMiddleware.md 'Pact.Localization.DynamicLocalizationMiddleware') to automatically set culture information for<br/>requests based on information provided by the client.<br/>NOTE: probably want this placed towards the bottom of the middleware stack to ensure the HttpContext is furnished with an Identity by the time it arrives |
| [UseDynamicRequestLocalization(this IApplicationBuilder, Action&lt;RequestLocalizationOptions&gt;)](Pact.Localization.ServiceCollectionExtensions.UseDynamicRequestLocalization(thisMicrosoft.AspNetCore.Builder.IApplicationBuilder,System.Action_Microsoft.AspNetCore.Builder.RequestLocalizationOptions_).md 'Pact.Localization.ServiceCollectionExtensions.UseDynamicRequestLocalization(this Microsoft.AspNetCore.Builder.IApplicationBuilder, System.Action<Microsoft.AspNetCore.Builder.RequestLocalizationOptions>)') | Adds the [DynamicLocalizationMiddleware](Pact.Localization.DynamicLocalizationMiddleware.md 'Pact.Localization.DynamicLocalizationMiddleware') to automatically set culture information for<br/>requests based on information provided by the client.<br/>NOTE: probably want this placed towards the bottom of the middleware stack to ensure the HttpContext is furnished with an Identity by the time it arrives |
