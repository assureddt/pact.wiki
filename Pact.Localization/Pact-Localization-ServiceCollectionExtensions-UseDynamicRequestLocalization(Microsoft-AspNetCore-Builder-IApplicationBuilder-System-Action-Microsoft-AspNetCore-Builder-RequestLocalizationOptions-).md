#### [Pact.Localization](Pact-Localization-Index 'Pact.Localization-Index')
### [Pact.Localization](Pact-Localization 'Pact.Localization').[ServiceCollectionExtensions](Pact-Localization-ServiceCollectionExtensions 'Pact.Localization.ServiceCollectionExtensions')
## ServiceCollectionExtensions.UseDynamicRequestLocalization(Microsoft.AspNetCore.Builder.IApplicationBuilder, System.Action&lt;Microsoft.AspNetCore.Builder.RequestLocalizationOptions&gt;) Method
Adds the [DynamicLocalizationMiddleware](Pact-Localization-DynamicLocalizationMiddleware 'Pact.Localization.DynamicLocalizationMiddleware') to automatically set culture information for  
requests based on information provided by the client.  
NOTE: probably want this placed towards the bottom of the middleware stack to ensure the HttpContext is furnished with an Identity by the time it arrives  
```csharp
public static Microsoft.AspNetCore.Builder.IApplicationBuilder UseDynamicRequestLocalization(this Microsoft.AspNetCore.Builder.IApplicationBuilder app, System.Action<Microsoft.AspNetCore.Builder.RequestLocalizationOptions> optionsAction);
```
#### Parameters
<a name='Pact-Localization-ServiceCollectionExtensions-UseDynamicRequestLocalization(Microsoft-AspNetCore-Builder-IApplicationBuilder-System-Action-Microsoft-AspNetCore-Builder-RequestLocalizationOptions-)-app'></a>
`app` [Microsoft.AspNetCore.Builder.IApplicationBuilder](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Builder.IApplicationBuilder 'Microsoft.AspNetCore.Builder.IApplicationBuilder')  
The [Microsoft.AspNetCore.Builder.IApplicationBuilder](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Builder.IApplicationBuilder 'Microsoft.AspNetCore.Builder.IApplicationBuilder').  
  
<a name='Pact-Localization-ServiceCollectionExtensions-UseDynamicRequestLocalization(Microsoft-AspNetCore-Builder-IApplicationBuilder-System-Action-Microsoft-AspNetCore-Builder-RequestLocalizationOptions-)-optionsAction'></a>
`optionsAction` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[Microsoft.AspNetCore.Builder.RequestLocalizationOptions](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Builder.RequestLocalizationOptions 'Microsoft.AspNetCore.Builder.RequestLocalizationOptions')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
  
  
#### Returns
[Microsoft.AspNetCore.Builder.IApplicationBuilder](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Builder.IApplicationBuilder 'Microsoft.AspNetCore.Builder.IApplicationBuilder')  
The [Microsoft.AspNetCore.Builder.IApplicationBuilder](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Builder.IApplicationBuilder 'Microsoft.AspNetCore.Builder.IApplicationBuilder').  
### Remarks
This will going to instantiate a new [Microsoft.AspNetCore.Builder.RequestLocalizationOptions](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Builder.RequestLocalizationOptions 'Microsoft.AspNetCore.Builder.RequestLocalizationOptions') that doesn't come from the services.  
