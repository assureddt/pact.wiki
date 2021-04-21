#### [Pact.Web.Vue.Grid](Pact-Web-Vue-Grid-Index 'Pact.Web.Vue.Grid-Index')
### [Pact.Web.Vue.Grid.Controllers](Pact-Web-Vue-Grid-Controllers 'Pact.Web.Vue.Grid.Controllers')
## BaseCRUDController&lt;DatabaseDTO,GridRowDTO,EditDTO&gt; Class
```csharp
public abstract class BaseCRUDController<DatabaseDTO,GridRowDTO,EditDTO> : Microsoft.AspNetCore.Mvc.Controller
    where DatabaseDTO : class, Pact.Web.Vue.Grid.Interfaces.IDatabaseObject
    where GridRowDTO : class, Pact.Web.Vue.Grid.Interfaces.IGridRow, new()
    where EditDTO : class, Pact.Web.Vue.Grid.Interfaces.IEdit, new()
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Microsoft.AspNetCore.Mvc.ControllerBase](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.ControllerBase 'Microsoft.AspNetCore.Mvc.ControllerBase') &#129106; [Microsoft.AspNetCore.Mvc.Controller](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.Controller 'Microsoft.AspNetCore.Mvc.Controller') &#129106; BaseCRUDController&lt;DatabaseDTO,GridRowDTO,EditDTO&gt;  
#### Type parameters
<a name='Pact-Web-Vue-Grid-Controllers-BaseCRUDController-DatabaseDTO-GridRowDTO-EditDTO--DatabaseDTO'></a>
`DatabaseDTO`  

Constraints [Pact.Web.Vue.Grid.Interfaces.IDatabaseObject](https://docs.microsoft.com/en-us/dotnet/api/Pact.Web.Vue.Grid.Interfaces.IDatabaseObject 'Pact.Web.Vue.Grid.Interfaces.IDatabaseObject')  
  
<a name='Pact-Web-Vue-Grid-Controllers-BaseCRUDController-DatabaseDTO-GridRowDTO-EditDTO--GridRowDTO'></a>
`GridRowDTO`  

Constraints [Pact.Web.Vue.Grid.Interfaces.IGridRow](https://docs.microsoft.com/en-us/dotnet/api/Pact.Web.Vue.Grid.Interfaces.IGridRow 'Pact.Web.Vue.Grid.Interfaces.IGridRow')  
  
<a name='Pact-Web-Vue-Grid-Controllers-BaseCRUDController-DatabaseDTO-GridRowDTO-EditDTO--EditDTO'></a>
`EditDTO`  

Constraints [Pact.Web.Vue.Grid.Interfaces.IEdit](https://docs.microsoft.com/en-us/dotnet/api/Pact.Web.Vue.Grid.Interfaces.IEdit 'Pact.Web.Vue.Grid.Interfaces.IEdit')  
  
### Properties
- [PostChangeAction](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-DatabaseDTO-GridRowDTO-EditDTO--PostChangeAction 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;DatabaseDTO,GridRowDTO,EditDTO&gt;.PostChangeAction')
