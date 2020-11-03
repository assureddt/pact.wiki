#### [Pact.Web.ErrorHandling](Pact-Web-ErrorHandling-Index 'Pact.Web.ErrorHandling-Index')
### [Pact.Web.ErrorHandling.Models](Pact-Web-ErrorHandling-Models 'Pact.Web.ErrorHandling.Models')
## PageModelBase Class
Intended to form the base page model if you're opting into the error handling  
Adds some other useful standard functionality to the page model (AntiForgery, Page title, TempData-based alerts and a Forbid response)  
```csharp
public abstract class PageModelBase : Microsoft.AspNetCore.Mvc.RazorPages.PageModel,
Pact.Web.ErrorHandling.Interfaces.IModel
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Microsoft.AspNetCore.Mvc.RazorPages.PageModel](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.RazorPages.PageModel 'Microsoft.AspNetCore.Mvc.RazorPages.PageModel') &#129106; PageModelBase  

Implements [Pact.Web.ErrorHandling.Interfaces.IModel](https://docs.microsoft.com/en-us/dotnet/api/Pact.Web.ErrorHandling.Interfaces.IModel 'Pact.Web.ErrorHandling.Interfaces.IModel')  
