#### [Pact.Web](Pact.Web-Index.md 'Pact.Web-Index')
### [Pact.Web.Extensions](Pact.Web.Extensions.md 'Pact.Web.Extensions').[SecurityHeaderExtensions](Pact.Web.Extensions.SecurityHeaderExtensions.md 'Pact.Web.Extensions.SecurityHeaderExtensions')

## SecurityHeaderExtensions.UseCspWithPactDefaultsNoGoogle(this IApplicationBuilder, bool, string) Method

Adds CSP with:  
* Restrictive Feature Policy  
* No google resource allowance  
* No reporting  
* Script Nonces  
* No Frames  
* Everything else sensibly restrictive  
Should be good for most simple-but-secure sites (that don't use google resources)

```csharp
public static Microsoft.AspNetCore.Builder.IApplicationBuilder UseCspWithPactDefaultsNoGoogle(this Microsoft.AspNetCore.Builder.IApplicationBuilder app, bool reportOnly=false, string reportUri=null);
```
#### Parameters

<a name='Pact.Web.Extensions.SecurityHeaderExtensions.UseCspWithPactDefaultsNoGoogle(thisMicrosoft.AspNetCore.Builder.IApplicationBuilder,bool,string).app'></a>

`app` [Microsoft.AspNetCore.Builder.IApplicationBuilder](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Builder.IApplicationBuilder 'Microsoft.AspNetCore.Builder.IApplicationBuilder')

<a name='Pact.Web.Extensions.SecurityHeaderExtensions.UseCspWithPactDefaultsNoGoogle(thisMicrosoft.AspNetCore.Builder.IApplicationBuilder,bool,string).reportOnly'></a>

`reportOnly` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Indicates that CSP should only report errors, not enforce the restrictions

<a name='Pact.Web.Extensions.SecurityHeaderExtensions.UseCspWithPactDefaultsNoGoogle(thisMicrosoft.AspNetCore.Builder.IApplicationBuilder,bool,string).reportUri'></a>

`reportUri` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Provide a https://report-uri.com/ URL to receive CSP reports

#### Returns
[Microsoft.AspNetCore.Builder.IApplicationBuilder](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Builder.IApplicationBuilder 'Microsoft.AspNetCore.Builder.IApplicationBuilder')