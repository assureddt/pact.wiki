#### [Pact.Web](Pact.Web-Index.md 'Pact.Web-Index')
### [Pact.Web.Models](Pact.Web.Models.md 'Pact.Web.Models')

## PageModelBase Class

Provides a few standard things

```csharp
public abstract class PageModelBase : Microsoft.AspNetCore.Mvc.RazorPages.PageModel,
Pact.Web.Interfaces.ITitleModel,
Pact.Web.Interfaces.IAlertsModel
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Microsoft.AspNetCore.Mvc.RazorPages.PageModel](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.RazorPages.PageModel 'Microsoft.AspNetCore.Mvc.RazorPages.PageModel') &#129106; PageModelBase

Implements [ITitleModel](Pact.Web.Interfaces.ITitleModel.md 'Pact.Web.Interfaces.ITitleModel'), [IAlertsModel](Pact.Web.Interfaces.IAlertsModel.md 'Pact.Web.Interfaces.IAlertsModel')

| Properties | |
| :--- | :--- |
| [Error](Pact.Web.Models.PageModelBase.Error.md 'Pact.Web.Models.PageModelBase.Error') | An error message, held in TempData |
| [Info](Pact.Web.Models.PageModelBase.Info.md 'Pact.Web.Models.PageModelBase.Info') | An informative message, held in TempData |
| [Success](Pact.Web.Models.PageModelBase.Success.md 'Pact.Web.Models.PageModelBase.Success') | A success message, held in TempData |
| [Title](Pact.Web.Models.PageModelBase.Title.md 'Pact.Web.Models.PageModelBase.Title') | A page title for presentation |
| [Warning](Pact.Web.Models.PageModelBase.Warning.md 'Pact.Web.Models.PageModelBase.Warning') | An warning message, held in TempData |

| Methods | |
| :--- | :--- |
| [Forbid(string)](Pact.Web.Models.PageModelBase.Forbid(string).md 'Pact.Web.Models.PageModelBase.Forbid(string)') | Adds a simple Forbid response option to the default Razor Pages model |
