#### [Pact.Web.Vue.Grid](Pact.Web.Vue.Grid-Index.md 'Pact.Web.Vue.Grid-Index')
### [Pact.Web.Vue.Grid.Controllers](Pact.Web.Vue.Grid.Controllers.md 'Pact.Web.Vue.Grid.Controllers').[BaseCRUDMoveableController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;](Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.md 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO>')

## BaseCRUDMoveableController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO>.ProcessMoveUp(TMoveableDatabaseDTO, TMoveableDatabaseDTO) Method

Moves item up

```csharp
protected System.Threading.Tasks.Task<Microsoft.AspNetCore.Mvc.JsonResult> ProcessMoveUp(TMoveableDatabaseDTO original, TMoveableDatabaseDTO? swapped);
```
#### Parameters

<a name='Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.ProcessMoveUp(TMoveableDatabaseDTO,TMoveableDatabaseDTO).original'></a>

`original` [TMoveableDatabaseDTO](Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.md#Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.TMoveableDatabaseDTO 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO>.TMoveableDatabaseDTO')

item being moved up

<a name='Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.ProcessMoveUp(TMoveableDatabaseDTO,TMoveableDatabaseDTO).swapped'></a>

`swapped` [TMoveableDatabaseDTO](Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.md#Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.TMoveableDatabaseDTO 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO>.TMoveableDatabaseDTO')

item being moved down

#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[Microsoft.AspNetCore.Mvc.JsonResult](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.JsonResult 'Microsoft.AspNetCore.Mvc.JsonResult')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')