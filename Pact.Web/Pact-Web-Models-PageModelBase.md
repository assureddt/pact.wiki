#### [Pact.Web](Pact-Web-Index 'Pact.Web-Index')
### [Pact.Web.Models](Pact-Web-Models 'Pact.Web.Models')
## PageModelBase Class
Intended to form the base page model if you're opting into the error handling, but you can just implement IModel instead  
Adds some other useful standard functionality to the page model (AntiForgery, Page title, TempData-based alerts and a Forbid response)  
```csharp
public abstract class PageModelBase : Microsoft.AspNetCore.Mvc.RazorPages.PageModel,
Pact.Web.Interfaces.IModel
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Microsoft.AspNetCore.Mvc.RazorPages.PageModel](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.RazorPages.PageModel 'Microsoft.AspNetCore.Mvc.RazorPages.PageModel') &#129106; PageModelBase  

Implements [IModel](Pact-Web-Interfaces-IModel 'Pact.Web.Interfaces.IModel')  
### Properties
- [Error](Pact-Web-Models-PageModelBase-Error 'Pact.Web.Models.PageModelBase.Error')
- [Info](Pact-Web-Models-PageModelBase-Info 'Pact.Web.Models.PageModelBase.Info')
- [Logger](Pact-Web-Models-PageModelBase-Logger 'Pact.Web.Models.PageModelBase.Logger')
- [Success](Pact-Web-Models-PageModelBase-Success 'Pact.Web.Models.PageModelBase.Success')
- [Title](Pact-Web-Models-PageModelBase-Title 'Pact.Web.Models.PageModelBase.Title')
- [Warning](Pact-Web-Models-PageModelBase-Warning 'Pact.Web.Models.PageModelBase.Warning')
- [Xsrf](Pact-Web-Models-PageModelBase-Xsrf 'Pact.Web.Models.PageModelBase.Xsrf')
### Methods
- [Forbid(string)](Pact-Web-Models-PageModelBase-Forbid(string) 'Pact.Web.Models.PageModelBase.Forbid(string)')
- [GetAntiXsrfRequestToken(Microsoft.AspNetCore.Http.HttpContext)](Pact-Web-Models-PageModelBase-GetAntiXsrfRequestToken(Microsoft-AspNetCore-Http-HttpContext) 'Pact.Web.Models.PageModelBase.GetAntiXsrfRequestToken(Microsoft.AspNetCore.Http.HttpContext)')
