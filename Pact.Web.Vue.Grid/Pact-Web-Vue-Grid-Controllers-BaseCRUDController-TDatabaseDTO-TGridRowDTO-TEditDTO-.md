#### [Pact.Web.Vue.Grid](Pact-Web-Vue-Grid-Index 'Pact.Web.Vue.Grid-Index')
### [Pact.Web.Vue.Grid.Controllers](Pact-Web-Vue-Grid-Controllers 'Pact.Web.Vue.Grid.Controllers')
## BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt; Class
Basic CRUD Controller Setup  
```csharp
public abstract class BaseCRUDController<TDatabaseDTO,TGridRowDTO,TEditDTO> : Microsoft.AspNetCore.Mvc.Controller
    where TDatabaseDTO : class, Pact.Web.Vue.Grid.Interfaces.IDatabaseObject
    where TGridRowDTO : class, Pact.Web.Vue.Grid.Interfaces.IGridRow, new()
    where TEditDTO : class, Pact.Web.Vue.Grid.Interfaces.IEdit, new()
```
#### Type parameters
<a name='Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--TDatabaseDTO'></a>
`TDatabaseDTO`  
Type of database object
  
<a name='Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--TGridRowDTO'></a>
`TGridRowDTO`  
Type of grid item
  
<a name='Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--TEditDTO'></a>
`TEditDTO`  
Type of edit item
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Microsoft.AspNetCore.Mvc.ControllerBase](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.ControllerBase 'Microsoft.AspNetCore.Mvc.ControllerBase') &#129106; [Microsoft.AspNetCore.Mvc.Controller](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.Controller 'Microsoft.AspNetCore.Mvc.Controller') &#129106; BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;  

Derived  
&#8627; [BaseCRUDMoveableController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;](Pact-Web-Vue-Grid-Controllers-BaseCRUDMoveableController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO- 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;')  
&#8627; [DefaultCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;](Pact-Web-Vue-Grid-Controllers-DefaultCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO- 'Pact.Web.Vue.Grid.Controllers.DefaultCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;')  

| Properties | |
| :--- | :--- |
| [PostChangeAction](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--PostChangeAction 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;.PostChangeAction') | Used to help setup a general post change function<br/>The general idea this is used for a general action post a data set change like clearing caching.<br/> |

| Methods | |
| :--- | :--- |
| [GetGridDataSet(int, int, string, int, string, Expression&lt;Func&lt;TDatabaseDTO,bool&gt;&gt;)](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--GetGridDataSet(int-int-string-int-string-System-Linq-Expressions-Expression-System-Func-TDatabaseDTO-bool--) 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;.GetGridDataSet(int, int, string, int, string, System.Linq.Expressions.Expression&lt;System.Func&lt;TDatabaseDTO,bool&gt;&gt;)') | Gets a generic grid data set <br/> |
| [ProcessAdd(TEditDTO, ModelStateDictionary, Func&lt;TDatabaseDTO,Task&gt;)](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--ProcessAdd(TEditDTO-Microsoft-AspNetCore-Mvc-ModelBinding-ModelStateDictionary-System-Func-TDatabaseDTO-System-Threading-Tasks-Task-) 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;.ProcessAdd(TEditDTO, Microsoft.AspNetCore.Mvc.ModelBinding.ModelStateDictionary, System.Func&lt;TDatabaseDTO,System.Threading.Tasks.Task&gt;)') | Adds model to database<br/> |
| [ProcessData(int)](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--ProcessData(int) 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;.ProcessData(int)') | Get a single items data on id<br/> |
| [ProcessEdit(TEditDTO, ModelStateDictionary, Func&lt;TDatabaseDTO,Task&gt;)](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--ProcessEdit(TEditDTO-Microsoft-AspNetCore-Mvc-ModelBinding-ModelStateDictionary-System-Func-TDatabaseDTO-System-Threading-Tasks-Task-) 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;.ProcessEdit(TEditDTO, Microsoft.AspNetCore.Mvc.ModelBinding.ModelStateDictionary, System.Func&lt;TDatabaseDTO,System.Threading.Tasks.Task&gt;)') | Edits model<br/> |
| [ProcessRemove(int, Func&lt;TDatabaseDTO,Task&gt;)](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--ProcessRemove(int-System-Func-TDatabaseDTO-System-Threading-Tasks-Task-) 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;.ProcessRemove(int, System.Func&lt;TDatabaseDTO,System.Threading.Tasks.Task&gt;)') | Removes item from database<br/> |
