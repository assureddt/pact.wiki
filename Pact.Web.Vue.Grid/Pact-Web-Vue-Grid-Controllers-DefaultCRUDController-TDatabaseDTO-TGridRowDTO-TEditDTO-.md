#### [Pact.Web.Vue.Grid](Pact-Web-Vue-Grid-Index 'Pact.Web.Vue.Grid-Index')
### [Pact.Web.Vue.Grid.Controllers](Pact-Web-Vue-Grid-Controllers 'Pact.Web.Vue.Grid.Controllers')
## DefaultCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt; Class
Default CRUD Setup  
```csharp
public abstract class DefaultCRUDController<TDatabaseDTO,TGridRowDTO,TEditDTO> : Pact.Web.Vue.Grid.Controllers.BaseCRUDController<TDatabaseDTO, TGridRowDTO, TEditDTO>
    where TDatabaseDTO : class, Pact.Web.Vue.Grid.Interfaces.IDatabaseObject
    where TGridRowDTO : class, Pact.Web.Vue.Grid.Interfaces.IGridRow, new()
    where TEditDTO : class, Pact.Web.Vue.Grid.Interfaces.IEdit, new()
```
#### Type parameters
<a name='Pact-Web-Vue-Grid-Controllers-DefaultCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--TDatabaseDTO'></a>
`TDatabaseDTO`  
Type of database object
  
<a name='Pact-Web-Vue-Grid-Controllers-DefaultCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--TGridRowDTO'></a>
`TGridRowDTO`  
Type of grid item
  
<a name='Pact-Web-Vue-Grid-Controllers-DefaultCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--TEditDTO'></a>
`TEditDTO`  
Type of edit item
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Microsoft.AspNetCore.Mvc.ControllerBase](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.ControllerBase 'Microsoft.AspNetCore.Mvc.ControllerBase') &#129106; [Microsoft.AspNetCore.Mvc.Controller](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.Controller 'Microsoft.AspNetCore.Mvc.Controller') &#129106; [Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO- 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;')[TDatabaseDTO](Pact-Web-Vue-Grid-Controllers-DefaultCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO-#Pact-Web-Vue-Grid-Controllers-DefaultCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--TDatabaseDTO 'Pact.Web.Vue.Grid.Controllers.DefaultCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;.TDatabaseDTO')[,](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO- 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;')[TGridRowDTO](Pact-Web-Vue-Grid-Controllers-DefaultCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO-#Pact-Web-Vue-Grid-Controllers-DefaultCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--TGridRowDTO 'Pact.Web.Vue.Grid.Controllers.DefaultCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;.TGridRowDTO')[,](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO- 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;')[TEditDTO](Pact-Web-Vue-Grid-Controllers-DefaultCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO-#Pact-Web-Vue-Grid-Controllers-DefaultCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--TEditDTO 'Pact.Web.Vue.Grid.Controllers.DefaultCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;.TEditDTO')[&gt;](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO- 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;') &#129106; DefaultCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;  
