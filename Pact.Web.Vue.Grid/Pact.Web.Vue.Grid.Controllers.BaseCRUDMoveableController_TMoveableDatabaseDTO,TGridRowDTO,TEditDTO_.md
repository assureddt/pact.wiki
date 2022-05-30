#### [Pact.Web.Vue.Grid](Pact.Web.Vue.Grid-Index.md 'Pact.Web.Vue.Grid-Index')
### [Pact.Web.Vue.Grid.Controllers](Pact.Web.Vue.Grid.Controllers.md 'Pact.Web.Vue.Grid.Controllers')

## BaseCRUDMoveableController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO> Class

Basic CRUD Controller Setup

```csharp
public abstract class BaseCRUDMoveableController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO> : Pact.Web.Vue.Grid.Controllers.BaseCRUDController<TMoveableDatabaseDTO, TGridRowDTO, TEditDTO>
    where TMoveableDatabaseDTO : class, Pact.Web.Vue.Grid.Interfaces.IMoveable
    where TGridRowDTO : class, Pact.Web.Vue.Grid.Interfaces.IGridRow, new()
    where TEditDTO : class, Pact.Web.Vue.Grid.Interfaces.IEdit, new()
```
#### Type parameters

<a name='Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.TMoveableDatabaseDTO'></a>

`TMoveableDatabaseDTO`

Type of moveable database object

<a name='Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.TGridRowDTO'></a>

`TGridRowDTO`

Type of grid item

<a name='Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.TEditDTO'></a>

`TEditDTO`

Type of edit item

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Microsoft.AspNetCore.Mvc.ControllerBase](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.ControllerBase 'Microsoft.AspNetCore.Mvc.ControllerBase') &#129106; [Microsoft.AspNetCore.Mvc.Controller](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.Controller 'Microsoft.AspNetCore.Mvc.Controller') &#129106; [Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;](Pact.Web.Vue.Grid.Controllers.BaseCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.md 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController<TDatabaseDTO,TGridRowDTO,TEditDTO>')[TMoveableDatabaseDTO](Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.md#Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.TMoveableDatabaseDTO 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO>.TMoveableDatabaseDTO')[,](Pact.Web.Vue.Grid.Controllers.BaseCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.md 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController<TDatabaseDTO,TGridRowDTO,TEditDTO>')[TGridRowDTO](Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.md#Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.TGridRowDTO 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO>.TGridRowDTO')[,](Pact.Web.Vue.Grid.Controllers.BaseCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.md 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController<TDatabaseDTO,TGridRowDTO,TEditDTO>')[TEditDTO](Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.md#Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.TEditDTO 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO>.TEditDTO')[&gt;](Pact.Web.Vue.Grid.Controllers.BaseCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.md 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController<TDatabaseDTO,TGridRowDTO,TEditDTO>') &#129106; BaseCRUDMoveableController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO>

Derived  
&#8627; [DefaultMoveableCRUDController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;](Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.md 'Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO>')

| Methods | |
| :--- | :--- |
| [ProcessMoveDown(TMoveableDatabaseDTO, TMoveableDatabaseDTO, int)](Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.ProcessMoveDown(TMoveableDatabaseDTO,TMoveableDatabaseDTO,int).md 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO>.ProcessMoveDown(TMoveableDatabaseDTO, TMoveableDatabaseDTO, int)') | Moves item down |
| [ProcessMoveUp(TMoveableDatabaseDTO, TMoveableDatabaseDTO)](Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.ProcessMoveUp(TMoveableDatabaseDTO,TMoveableDatabaseDTO).md 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO>.ProcessMoveUp(TMoveableDatabaseDTO, TMoveableDatabaseDTO)') | Moves item up |
| [ProcessReordering(List&lt;TMoveableDatabaseDTO&gt;)](Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.ProcessReordering(System.Collections.Generic.List_TMoveableDatabaseDTO_).md 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO>.ProcessReordering(System.Collections.Generic.List<TMoveableDatabaseDTO>)') | Updates numeric order on list of items |
