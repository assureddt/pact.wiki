#### [Pact.Web.Vue.Grid](Pact-Web-Vue-Grid-Index 'Pact.Web.Vue.Grid-Index')
### [Pact.Web.Vue.Grid.Controllers](Pact-Web-Vue-Grid-Controllers 'Pact.Web.Vue.Grid.Controllers')
## DefaultMoveableCRUDController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt; Class
Default Moveable CRUD Setup  
```csharp
public abstract class DefaultMoveableCRUDController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO> : Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController<TMoveableDatabaseDTO, TGridRowDTO, TEditDTO>
    where TMoveableDatabaseDTO : class, Pact.Web.Vue.Grid.Interfaces.IMoveable
    where TGridRowDTO : class, Pact.Web.Vue.Grid.Interfaces.IGridRow, new()
    where TEditDTO : class, Pact.Web.Vue.Grid.Interfaces.IEdit, new()
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Microsoft.AspNetCore.Mvc.ControllerBase](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.ControllerBase 'Microsoft.AspNetCore.Mvc.ControllerBase') &#129106; [Microsoft.AspNetCore.Mvc.Controller](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.Controller 'Microsoft.AspNetCore.Mvc.Controller') &#129106; [Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO- 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;')[TMoveableDatabaseDTO](#Pact-Web-Vue-Grid-Controllers-DefaultMoveableCRUDController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO--TMoveableDatabaseDTO 'Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;.TMoveableDatabaseDTO')[,](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO- 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;')[TGridRowDTO](#Pact-Web-Vue-Grid-Controllers-DefaultMoveableCRUDController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO--TGridRowDTO 'Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;.TGridRowDTO')[,](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO- 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;')[TEditDTO](#Pact-Web-Vue-Grid-Controllers-DefaultMoveableCRUDController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO--TEditDTO 'Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;.TEditDTO')[&gt;](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO- 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;') &#129106; [Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController&lt;](Pact-Web-Vue-Grid-Controllers-BaseCRUDMoveableController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO- 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;')[TMoveableDatabaseDTO](#Pact-Web-Vue-Grid-Controllers-DefaultMoveableCRUDController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO--TMoveableDatabaseDTO 'Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;.TMoveableDatabaseDTO')[,](Pact-Web-Vue-Grid-Controllers-BaseCRUDMoveableController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO- 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;')[TGridRowDTO](#Pact-Web-Vue-Grid-Controllers-DefaultMoveableCRUDController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO--TGridRowDTO 'Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;.TGridRowDTO')[,](Pact-Web-Vue-Grid-Controllers-BaseCRUDMoveableController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO- 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;')[TEditDTO](#Pact-Web-Vue-Grid-Controllers-DefaultMoveableCRUDController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO--TEditDTO 'Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;.TEditDTO')[&gt;](Pact-Web-Vue-Grid-Controllers-BaseCRUDMoveableController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO- 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;') &#129106; DefaultMoveableCRUDController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;  
#### Type parameters
<a name='Pact-Web-Vue-Grid-Controllers-DefaultMoveableCRUDController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO--TMoveableDatabaseDTO'></a>
`TMoveableDatabaseDTO`  
Type of moveable database object  

Constraints [Pact.Web.Vue.Grid.Interfaces.IMoveable](https://docs.microsoft.com/en-us/dotnet/api/Pact.Web.Vue.Grid.Interfaces.IMoveable 'Pact.Web.Vue.Grid.Interfaces.IMoveable')  
  
<a name='Pact-Web-Vue-Grid-Controllers-DefaultMoveableCRUDController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO--TGridRowDTO'></a>
`TGridRowDTO`  
Type of grid item  

Constraints [Pact.Web.Vue.Grid.Interfaces.IGridRow](https://docs.microsoft.com/en-us/dotnet/api/Pact.Web.Vue.Grid.Interfaces.IGridRow 'Pact.Web.Vue.Grid.Interfaces.IGridRow')  
  
<a name='Pact-Web-Vue-Grid-Controllers-DefaultMoveableCRUDController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO--TEditDTO'></a>
`TEditDTO`  
Type of edit item  

Constraints [Pact.Web.Vue.Grid.Interfaces.IEdit](https://docs.microsoft.com/en-us/dotnet/api/Pact.Web.Vue.Grid.Interfaces.IEdit 'Pact.Web.Vue.Grid.Interfaces.IEdit')  
  
