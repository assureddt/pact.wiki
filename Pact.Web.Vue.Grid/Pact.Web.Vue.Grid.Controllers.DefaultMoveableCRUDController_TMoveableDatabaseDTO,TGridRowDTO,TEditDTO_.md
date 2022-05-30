#### [Pact.Web.Vue.Grid](Pact.Web.Vue.Grid-Index.md 'Pact.Web.Vue.Grid-Index')
### [Pact.Web.Vue.Grid.Controllers](Pact.Web.Vue.Grid.Controllers.md 'Pact.Web.Vue.Grid.Controllers')

## DefaultMoveableCRUDController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO> Class

Default Moveable CRUD Setup

```csharp
public abstract class DefaultMoveableCRUDController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO> : Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController<TMoveableDatabaseDTO, TGridRowDTO, TEditDTO>
    where TMoveableDatabaseDTO : class, Pact.Web.Vue.Grid.Interfaces.IMoveable
    where TGridRowDTO : class, Pact.Web.Vue.Grid.Interfaces.IGridRow, new()
    where TEditDTO : class, Pact.Web.Vue.Grid.Interfaces.IEdit, new()
```
#### Type parameters

<a name='Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.TMoveableDatabaseDTO'></a>

`TMoveableDatabaseDTO`

Type of moveable database object

<a name='Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.TGridRowDTO'></a>

`TGridRowDTO`

Type of grid item

<a name='Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.TEditDTO'></a>

`TEditDTO`

Type of edit item

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Microsoft.AspNetCore.Mvc.ControllerBase](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.ControllerBase 'Microsoft.AspNetCore.Mvc.ControllerBase') &#129106; [Microsoft.AspNetCore.Mvc.Controller](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.Controller 'Microsoft.AspNetCore.Mvc.Controller') &#129106; [Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;](Pact.Web.Vue.Grid.Controllers.BaseCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.md 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController<TDatabaseDTO,TGridRowDTO,TEditDTO>')[TMoveableDatabaseDTO](Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.md#Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.TMoveableDatabaseDTO 'Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO>.TMoveableDatabaseDTO')[,](Pact.Web.Vue.Grid.Controllers.BaseCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.md 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController<TDatabaseDTO,TGridRowDTO,TEditDTO>')[TGridRowDTO](Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.md#Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.TGridRowDTO 'Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO>.TGridRowDTO')[,](Pact.Web.Vue.Grid.Controllers.BaseCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.md 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController<TDatabaseDTO,TGridRowDTO,TEditDTO>')[TEditDTO](Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.md#Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.TEditDTO 'Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO>.TEditDTO')[&gt;](Pact.Web.Vue.Grid.Controllers.BaseCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.md 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController<TDatabaseDTO,TGridRowDTO,TEditDTO>') &#129106; [Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController&lt;](Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.md 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO>')[TMoveableDatabaseDTO](Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.md#Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.TMoveableDatabaseDTO 'Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO>.TMoveableDatabaseDTO')[,](Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.md 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO>')[TGridRowDTO](Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.md#Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.TGridRowDTO 'Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO>.TGridRowDTO')[,](Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.md 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO>')[TEditDTO](Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.md#Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.TEditDTO 'Pact.Web.Vue.Grid.Controllers.DefaultMoveableCRUDController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO>.TEditDTO')[&gt;](Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.md 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO>') &#129106; DefaultMoveableCRUDController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO>