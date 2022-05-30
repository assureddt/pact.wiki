#### [Pact.Web.Vue.Grid](Pact.Web.Vue.Grid-Index.md 'Pact.Web.Vue.Grid-Index')
### [Pact.Web.Vue.Grid.Controllers](Pact.Web.Vue.Grid.Controllers.md 'Pact.Web.Vue.Grid.Controllers').[BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;](Pact.Web.Vue.Grid.Controllers.BaseCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.md 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController<TDatabaseDTO,TGridRowDTO,TEditDTO>')

## BaseCRUDController<TDatabaseDTO,TGridRowDTO,TEditDTO>.ProcessAdd(TEditDTO, ModelStateDictionary, Func<TDatabaseDTO,Task>) Method

Adds model to database

```csharp
protected System.Threading.Tasks.Task<Microsoft.AspNetCore.Mvc.JsonResult> ProcessAdd(TEditDTO model, Microsoft.AspNetCore.Mvc.ModelBinding.ModelStateDictionary modelState, System.Func<TDatabaseDTO,System.Threading.Tasks.Task> customStep=null);
```
#### Parameters

<a name='Pact.Web.Vue.Grid.Controllers.BaseCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.ProcessAdd(TEditDTO,Microsoft.AspNetCore.Mvc.ModelBinding.ModelStateDictionary,System.Func_TDatabaseDTO,System.Threading.Tasks.Task_).model'></a>

`model` [TEditDTO](Pact.Web.Vue.Grid.Controllers.BaseCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.md#Pact.Web.Vue.Grid.Controllers.BaseCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.TEditDTO 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController<TDatabaseDTO,TGridRowDTO,TEditDTO>.TEditDTO')

item to be created

<a name='Pact.Web.Vue.Grid.Controllers.BaseCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.ProcessAdd(TEditDTO,Microsoft.AspNetCore.Mvc.ModelBinding.ModelStateDictionary,System.Func_TDatabaseDTO,System.Threading.Tasks.Task_).modelState'></a>

`modelState` [Microsoft.AspNetCore.Mvc.ModelBinding.ModelStateDictionary](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.ModelBinding.ModelStateDictionary 'Microsoft.AspNetCore.Mvc.ModelBinding.ModelStateDictionary')

controller model state

<a name='Pact.Web.Vue.Grid.Controllers.BaseCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.ProcessAdd(TEditDTO,Microsoft.AspNetCore.Mvc.ModelBinding.ModelStateDictionary,System.Func_TDatabaseDTO,System.Threading.Tasks.Task_).customStep'></a>

`customStep` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[TDatabaseDTO](Pact.Web.Vue.Grid.Controllers.BaseCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.md#Pact.Web.Vue.Grid.Controllers.BaseCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.TDatabaseDTO 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController<TDatabaseDTO,TGridRowDTO,TEditDTO>.TDatabaseDTO')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')

custom step before data is saved

#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[Microsoft.AspNetCore.Mvc.JsonResult](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.JsonResult 'Microsoft.AspNetCore.Mvc.JsonResult')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')