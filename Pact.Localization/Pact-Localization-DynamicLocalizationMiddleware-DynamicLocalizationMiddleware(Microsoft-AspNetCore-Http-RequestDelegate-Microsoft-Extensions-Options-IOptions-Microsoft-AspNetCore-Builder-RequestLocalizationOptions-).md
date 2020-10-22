#### [Pact.Localization](Pact-Localization-Index 'Pact.Localization-Index')
### [Pact.Localization](Pact-Localization 'Pact.Localization').[DynamicLocalizationMiddleware](Pact-Localization-DynamicLocalizationMiddleware 'Pact.Localization.DynamicLocalizationMiddleware')
## DynamicLocalizationMiddleware(Microsoft.AspNetCore.Http.RequestDelegate, Microsoft.Extensions.Options.IOptions&lt;Microsoft.AspNetCore.Builder.RequestLocalizationOptions&gt;) Constructor
This implementation is derived from the built-in [Microsoft.AspNetCore.Localization.RequestLocalizationMiddleware](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Localization.RequestLocalizationMiddleware 'Microsoft.AspNetCore.Localization.RequestLocalizationMiddleware').  
Rather than adopting a static "Supported Cultures" list from the options, we'll instead be picking up the available cultures based on the request  
You'll need to inject a service based on the ISupportedCulturesResolver interface that will be provide that logic  
NOTE: probably want this placed towards the bottom of the middleware stack to ensure the HttpContext is furnished with an Identity by the time it arrives  
```csharp
public DynamicLocalizationMiddleware(Microsoft.AspNetCore.Http.RequestDelegate next, Microsoft.Extensions.Options.IOptions<Microsoft.AspNetCore.Builder.RequestLocalizationOptions> options);
```
#### Parameters
<a name='Pact-Localization-DynamicLocalizationMiddleware-DynamicLocalizationMiddleware(Microsoft-AspNetCore-Http-RequestDelegate-Microsoft-Extensions-Options-IOptions-Microsoft-AspNetCore-Builder-RequestLocalizationOptions-)-next'></a>
`next` [Microsoft.AspNetCore.Http.RequestDelegate](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Http.RequestDelegate 'Microsoft.AspNetCore.Http.RequestDelegate')  
The [Microsoft.AspNetCore.Http.RequestDelegate](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Http.RequestDelegate 'Microsoft.AspNetCore.Http.RequestDelegate') representing the next middleware in the pipeline.  
  
<a name='Pact-Localization-DynamicLocalizationMiddleware-DynamicLocalizationMiddleware(Microsoft-AspNetCore-Http-RequestDelegate-Microsoft-Extensions-Options-IOptions-Microsoft-AspNetCore-Builder-RequestLocalizationOptions-)-options'></a>
`options` [Microsoft.Extensions.Options.IOptions&lt;](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Options.IOptions-1 'Microsoft.Extensions.Options.IOptions`1')[Microsoft.AspNetCore.Builder.RequestLocalizationOptions](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Builder.RequestLocalizationOptions 'Microsoft.AspNetCore.Builder.RequestLocalizationOptions')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Options.IOptions-1 'Microsoft.Extensions.Options.IOptions`1')  
The [Microsoft.AspNetCore.Builder.RequestLocalizationOptions](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Builder.RequestLocalizationOptions 'Microsoft.AspNetCore.Builder.RequestLocalizationOptions') representing the options for the  
            [Microsoft.AspNetCore.Builder.RequestLocalizationOptions](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Builder.RequestLocalizationOptions 'Microsoft.AspNetCore.Builder.RequestLocalizationOptions').  
  
