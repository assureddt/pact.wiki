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

Implements [Pact.Web.Interfaces.IModel](https://docs.microsoft.com/en-us/dotnet/api/Pact.Web.Interfaces.IModel 'Pact.Web.Interfaces.IModel')  
