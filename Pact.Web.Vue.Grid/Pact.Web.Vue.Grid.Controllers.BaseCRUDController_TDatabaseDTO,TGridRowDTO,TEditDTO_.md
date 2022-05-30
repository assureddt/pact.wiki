#### [Pact.Web.Vue.Grid](Pact.Web.Vue.Grid-Index.md 'Pact.Web.Vue.Grid-Index')
### [Pact.Web.Vue.Grid.Controllers](Pact.Web.Vue.Grid.Controllers.md 'Pact.Web.Vue.Grid.Controllers')

## BaseCRUDController<TDatabaseDTO,TGridRowDTO,TEditDTO> Class

Basic CRUD Controller Setup

```csharp
public abstract class BaseCRUDController<TDatabaseDTO,TGridRowDTO,TEditDTO> : Microsoft.AspNetCore.Mvc.Controller
    where TDatabaseDTO : class, Pact.Web.Vue.Grid.Interfaces.IDatabaseObject
    where TGridRowDTO : class, Pact.Web.Vue.Grid.Interfaces.IGridRow, new()
    where TEditDTO : class, Pact.Web.Vue.Grid.Interfaces.IEdit, new()
```
#### Type parameters

<a name='Pact.Web.Vue.Grid.Controllers.BaseCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.TDatabaseDTO'></a>

`TDatabaseDTO`

Type of database object

<a name='Pact.Web.Vue.Grid.Controllers.BaseCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.TGridRowDTO'></a>

`TGridRowDTO`

Type of grid item

<a name='Pact.Web.Vue.Grid.Controllers.BaseCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.TEditDTO'></a>

`TEditDTO`

Type of edit item

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Microsoft.AspNetCore.Mvc.ControllerBase](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.ControllerBase 'Microsoft.AspNetCore.Mvc.ControllerBase') &#129106; [Microsoft.AspNetCore.Mvc.Controller](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.Controller 'Microsoft.AspNetCore.Mvc.Controller') &#129106; BaseCRUDController<TDatabaseDTO,TGridRowDTO,TEditDTO>

Derived  
&#8627; [BaseCRUDMoveableController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;](Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController_TMoveableDatabaseDTO,TGridRowDTO,TEditDTO_.md 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController<TMoveableDatabaseDTO,TGridRowDTO,TEditDTO>')  
&#8627; [DefaultCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;](Pact.Web.Vue.Grid.Controllers.DefaultCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.md 'Pact.Web.Vue.Grid.Controllers.DefaultCRUDController<TDatabaseDTO,TGridRowDTO,TEditDTO>')

| Properties | |
| :--- | :--- |
| [PostChangeAction](Pact.Web.Vue.Grid.Controllers.BaseCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.PostChangeAction.md 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController<TDatabaseDTO,TGridRowDTO,TEditDTO>.PostChangeAction') | Used to help setup a general post change function<br/>The general idea this is used for a general action post a data set change like clearing caching. |

| Methods | |
| :--- | :--- |
| [GetGridDataSet(int, int, string, int, string, Expression&lt;Func&lt;TDatabaseDTO,bool&gt;&gt;)](Pact.Web.Vue.Grid.Controllers.BaseCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.GetGridDataSet(int,int,string,int,string,System.Linq.Expressions.Expression_System.Func_TDatabaseDTO,bool__).md 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController<TDatabaseDTO,TGridRowDTO,TEditDTO>.GetGridDataSet(int, int, string, int, string, System.Linq.Expressions.Expression<System.Func<TDatabaseDTO,bool>>)') | Gets a generic grid data set |
| [ProcessAdd(TEditDTO, ModelStateDictionary, Func&lt;TDatabaseDTO,Task&gt;)](Pact.Web.Vue.Grid.Controllers.BaseCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.ProcessAdd(TEditDTO,Microsoft.AspNetCore.Mvc.ModelBinding.ModelStateDictionary,System.Func_TDatabaseDTO,System.Threading.Tasks.Task_).md 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController<TDatabaseDTO,TGridRowDTO,TEditDTO>.ProcessAdd(TEditDTO, Microsoft.AspNetCore.Mvc.ModelBinding.ModelStateDictionary, System.Func<TDatabaseDTO,System.Threading.Tasks.Task>)') | Adds model to database |
| [ProcessData(int)](Pact.Web.Vue.Grid.Controllers.BaseCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.ProcessData(int).md 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController<TDatabaseDTO,TGridRowDTO,TEditDTO>.ProcessData(int)') | Get a single items data on id |
| [ProcessEdit(TEditDTO, ModelStateDictionary, Func&lt;TDatabaseDTO,Task&gt;)](Pact.Web.Vue.Grid.Controllers.BaseCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.ProcessEdit(TEditDTO,Microsoft.AspNetCore.Mvc.ModelBinding.ModelStateDictionary,System.Func_TDatabaseDTO,System.Threading.Tasks.Task_).md 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController<TDatabaseDTO,TGridRowDTO,TEditDTO>.ProcessEdit(TEditDTO, Microsoft.AspNetCore.Mvc.ModelBinding.ModelStateDictionary, System.Func<TDatabaseDTO,System.Threading.Tasks.Task>)') | Edits model |
| [ProcessRemove(int, Func&lt;TDatabaseDTO,Task&gt;)](Pact.Web.Vue.Grid.Controllers.BaseCRUDController_TDatabaseDTO,TGridRowDTO,TEditDTO_.ProcessRemove(int,System.Func_TDatabaseDTO,System.Threading.Tasks.Task_).md 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController<TDatabaseDTO,TGridRowDTO,TEditDTO>.ProcessRemove(int, System.Func<TDatabaseDTO,System.Threading.Tasks.Task>)') | Removes item from database |
