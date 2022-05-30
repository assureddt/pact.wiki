#### [Pact.Web](Pact.Web-Index.md 'Pact.Web-Index')
### [Pact.Web.Extensions](Pact.Web.Extensions.md 'Pact.Web.Extensions').[ApplicationBuilderExtensions](Pact.Web.Extensions.ApplicationBuilderExtensions.md 'Pact.Web.Extensions.ApplicationBuilderExtensions')

## ApplicationBuilderExtensions.UseStaticFilesWithMaxAge(this IApplicationBuilder, TimeSpan) Method

Convenience extension for Static Files with the Max Age Cache Control header set

```csharp
public static Microsoft.AspNetCore.Builder.IApplicationBuilder UseStaticFilesWithMaxAge(this Microsoft.AspNetCore.Builder.IApplicationBuilder app, System.TimeSpan timeSpan);
```
#### Parameters

<a name='Pact.Web.Extensions.ApplicationBuilderExtensions.UseStaticFilesWithMaxAge(thisMicrosoft.AspNetCore.Builder.IApplicationBuilder,System.TimeSpan).app'></a>

`app` [Microsoft.AspNetCore.Builder.IApplicationBuilder](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Builder.IApplicationBuilder 'Microsoft.AspNetCore.Builder.IApplicationBuilder')

The application builder

<a name='Pact.Web.Extensions.ApplicationBuilderExtensions.UseStaticFilesWithMaxAge(thisMicrosoft.AspNetCore.Builder.IApplicationBuilder,System.TimeSpan).timeSpan'></a>

`timeSpan` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')

TimeSpan to set the Max Age with

#### Returns
[Microsoft.AspNetCore.Builder.IApplicationBuilder](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Builder.IApplicationBuilder 'Microsoft.AspNetCore.Builder.IApplicationBuilder')  
The application builder for fluent usage