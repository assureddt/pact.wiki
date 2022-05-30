#### [Pact.Localization](Pact-Localization-Index 'Pact.Localization-Index')
### [Pact.Localization](Pact-Localization 'Pact.Localization')
## DynamicLocalizationMiddleware Class
Enables automatic setting of the culture for [Microsoft.AspNetCore.Http.HttpRequest](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Http.HttpRequest 'Microsoft.AspNetCore.Http.HttpRequest')s based on information  
sent by the client in headers and logic provided by the application.  
```csharp
public class DynamicLocalizationMiddleware
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; DynamicLocalizationMiddleware  

| Constructors | |
| :--- | :--- |
| [DynamicLocalizationMiddleware(RequestDelegate, IOptions&lt;RequestLocalizationOptions&gt;)](Pact-Localization-DynamicLocalizationMiddleware-DynamicLocalizationMiddleware(Microsoft-AspNetCore-Http-RequestDelegate-Microsoft-Extensions-Options-IOptions-Microsoft-AspNetCore-Builder-RequestLocalizationOptions-) 'Pact.Localization.DynamicLocalizationMiddleware.DynamicLocalizationMiddleware(Microsoft.AspNetCore.Http.RequestDelegate, Microsoft.Extensions.Options.IOptions&lt;Microsoft.AspNetCore.Builder.RequestLocalizationOptions&gt;)') | This implementation is derived from the built-in [Microsoft.AspNetCore.Localization.RequestLocalizationMiddleware](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Localization.RequestLocalizationMiddleware 'Microsoft.AspNetCore.Localization.RequestLocalizationMiddleware').<br/>Rather than adopting a static "Supported Cultures" list from the options, we'll instead be picking up the available cultures based on the request<br/>You'll need to inject a service based on the ISupportedCulturesResolver interface that will be provide that logic<br/>NOTE: probably want this placed towards the bottom of the middleware stack to ensure the HttpContext is furnished with an Identity by the time it arrives<br/> |

| Methods | |
| :--- | :--- |
| [InvokeAsync(HttpContext)](Pact-Localization-DynamicLocalizationMiddleware-InvokeAsync(Microsoft-AspNetCore-Http-HttpContext) 'Pact.Localization.DynamicLocalizationMiddleware.InvokeAsync(Microsoft.AspNetCore.Http.HttpContext)') | Invokes the logic of the middleware.<br/> |
