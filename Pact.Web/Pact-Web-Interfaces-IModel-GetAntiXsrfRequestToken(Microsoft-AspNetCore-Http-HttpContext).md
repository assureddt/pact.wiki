#### [Pact.Web](Pact-Web-Index 'Pact.Web-Index')
### [Pact.Web.Interfaces](Pact-Web-Interfaces 'Pact.Web.Interfaces').[IModel](Pact-Web-Interfaces-IModel 'Pact.Web.Interfaces.IModel')
## IModel.GetAntiXsrfRequestToken(Microsoft.AspNetCore.Http.HttpContext) Method
Provides a default implementation of how the anti-forgery token service is used to retrieve the tokens  
Unlikely to need a custom implementation  
```csharp
Microsoft.AspNetCore.Antiforgery.AntiforgeryTokenSet GetAntiXsrfRequestToken(Microsoft.AspNetCore.Http.HttpContext context);
```
#### Parameters
<a name='Pact-Web-Interfaces-IModel-GetAntiXsrfRequestToken(Microsoft-AspNetCore-Http-HttpContext)-context'></a>
`context` [Microsoft.AspNetCore.Http.HttpContext](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Http.HttpContext 'Microsoft.AspNetCore.Http.HttpContext')  
The Http Context of the current request  
  
#### Returns
[Microsoft.AspNetCore.Antiforgery.AntiforgeryTokenSet](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Antiforgery.AntiforgeryTokenSet 'Microsoft.AspNetCore.Antiforgery.AntiforgeryTokenSet')  
An Anti-forgery token set  
