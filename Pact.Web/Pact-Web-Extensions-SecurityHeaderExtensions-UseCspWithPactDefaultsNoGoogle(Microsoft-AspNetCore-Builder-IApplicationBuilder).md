#### [Pact.Web](Pact-Web-Index 'Pact.Web-Index')
### [Pact.Web.Extensions](Pact-Web-Extensions 'Pact.Web.Extensions').[SecurityHeaderExtensions](Pact-Web-Extensions-SecurityHeaderExtensions 'Pact.Web.Extensions.SecurityHeaderExtensions')
## SecurityHeaderExtensions.UseCspWithPactDefaultsNoGoogle(Microsoft.AspNetCore.Builder.IApplicationBuilder) Method
Adds CSP with:  
* Restrictive Feature Policy  
* No google resource allowance  
* No reporting  
* Script Nonces  
* No Frames  
* Everything else sensibly restrictive  
Should be good for most simple-but-secure sites (that don't use google resources)  
```csharp
public static Microsoft.AspNetCore.Builder.IApplicationBuilder UseCspWithPactDefaultsNoGoogle(this Microsoft.AspNetCore.Builder.IApplicationBuilder app);
```
#### Parameters
<a name='Pact-Web-Extensions-SecurityHeaderExtensions-UseCspWithPactDefaultsNoGoogle(Microsoft-AspNetCore-Builder-IApplicationBuilder)-app'></a>
`app` [Microsoft.AspNetCore.Builder.IApplicationBuilder](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Builder.IApplicationBuilder 'Microsoft.AspNetCore.Builder.IApplicationBuilder')  
  
  
#### Returns
[Microsoft.AspNetCore.Builder.IApplicationBuilder](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Builder.IApplicationBuilder 'Microsoft.AspNetCore.Builder.IApplicationBuilder')  
  
