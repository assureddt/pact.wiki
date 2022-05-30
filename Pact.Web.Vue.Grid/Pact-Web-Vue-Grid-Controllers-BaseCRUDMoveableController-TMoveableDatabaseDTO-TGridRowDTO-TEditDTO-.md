#### [Pact.Web.Vue.Grid](Pact-Web-Vue-Grid-Index 'Pact.Web.Vue.Grid-Index')
### [Pact.Web.Vue.Grid.Controllers](Pact-Web-Vue-Grid-Controllers 'Pact.Web.Vue.Grid.Controllers')
## BaseCRUDMoveableController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt; Class
Basic CRUD Controller Setup  
```csharp
public abstract class BaseCRUDMoveableController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO> : Pact.Web.Vue.Grid.Controllers.BaseCRUDController<TMoveableDatabaseDTO, TGridRowDTO, TEditDTO>
    where TMoveableDatabaseDTO : class, Pact.Web.Vue.Grid.Interfaces.IMoveable
    where TGridRowDTO : class, Pact.Web.Vue.Grid.Interfaces.IGridRow, new()
    where TEditDTO : class, Pact.Web.Vue.Grid.Interfaces.IEdit, new()
```
#### Type parameters
<a name='Pact-Web-Vue-Grid-Controllers-BaseCRUDMoveableController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO--TMoveableDatabaseDTO'></a>
`TMoveableDatabaseDTO`  
Type of moveable database object
  
<a name='Pact-Web-Vue-Grid-Controllers-BaseCRUDMoveableController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO--TGridRowDTO'></a>
`TGridRowDTO`  
Type of grid item
  
<a name='Pact-Web-Vue-Grid-Controllers-BaseCRUDMoveableController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO--TEditDTO'></a>
`TEditDTO`  
Type of edit item
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Microsoft.AspNetCore.Mvc.ControllerBase](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.ControllerBase 'Microsoft.AspNetCore.Mvc.ControllerBase') &#129106; [Microsoft.AspNetCore.Mvc.Controller](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.Controller 'Microsoft.AspNetCore.Mvc.Controller') &#129106; [Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO- 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;')[TMoveableDatabaseDTO](Pact-Web-Vue-Grid-Controllers-BaseCRUDMoveableController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO-#Pact-Web-Vue-Grid-Controllers-BaseCRUDMoveableController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO--TMoveableDatabaseDTO 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;.TMoveableDatabaseDTO')[,](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO- 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;')[TGridRowDTO](Pact-Web-Vue-Grid-Controllers-BaseCRUDMoveableController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO-#Pact-Web-Vue-Grid-Controllers-BaseCRUDMoveableController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO--TGridRowDTO 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;.TGridRowDTO')[,](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO- 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;')[TEditDTO](Pact-Web-Vue-Grid-Controllers-BaseCRUDMoveableController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO-#Pact-Web-Vue-Grid-Controllers-BaseCRUDMoveableController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO--TEditDTO 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;.TEditDTO')[&gt;](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO- 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;') &#129106; BaseCRUDMoveableController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;  

Derived  
&#8627; [DefaultMoveableCRUDController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;](Pact-Web-Vue-Grid-Controllers-DefaultMoveableCRUDController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO- 'Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;')  

| Methods | |
| :--- | :--- |
| [ProcessMoveDown(TMoveableDatabaseDTO, TMoveableDatabaseDTO?, int)](Pact-Web-Vue-Grid-Controllers-BaseCRUDMoveableController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO--ProcessMoveDown(TMoveableDatabaseDTO-TMoveableDatabaseDTO--int) 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;.ProcessMoveDown(TMoveableDatabaseDTO, TMoveableDatabaseDTO?, int)') | Moves item down<br/> |
| [ProcessMoveUp(TMoveableDatabaseDTO, TMoveableDatabaseDTO?)](Pact-Web-Vue-Grid-Controllers-BaseCRUDMoveableController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO--ProcessMoveUp(TMoveableDatabaseDTO-TMoveableDatabaseDTO-) 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;.ProcessMoveUp(TMoveableDatabaseDTO, TMoveableDatabaseDTO?)') | Moves item up<br/> |
| [ProcessReordering(List&lt;TMoveableDatabaseDTO&gt;)](Pact-Web-Vue-Grid-Controllers-BaseCRUDMoveableController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO--ProcessReordering(System-Collections-Generic-List-TMoveableDatabaseDTO-) 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;.ProcessReordering(System.Collections.Generic.List&lt;TMoveableDatabaseDTO&gt;)') | Updates numeric order on list of items<br/> |
