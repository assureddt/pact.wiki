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
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Microsoft.AspNetCore.Mvc.ControllerBase](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.ControllerBase 'Microsoft.AspNetCore.Mvc.ControllerBase') &#129106; [Microsoft.AspNetCore.Mvc.Controller](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.Controller 'Microsoft.AspNetCore.Mvc.Controller') &#129106; BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;  

Derived  
&#8627; [BaseCRUDMoveableController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;](Pact-Web-Vue-Grid-Controllers-BaseCRUDMoveableController-TMoveableDatabaseDTO-TGridRowDTO-TEditDTO- 'Pact.Web.Vue.Grid.Controllers.BaseCRUDMoveableController&lt;TMoveableDatabaseDTO,TGridRowDTO,TEditDTO&gt;')  
&#8627; [DefaultCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;](Pact-Web-Vue-Grid-Controllers-DefaultCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO- 'Pact.Web.Vue.Grid.Controllers.DefaultCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;')  
#### Type parameters
<a name='Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--TDatabaseDTO'></a>
`TDatabaseDTO`  
Type of database object  

Constraints [Pact.Web.Vue.Grid.Interfaces.IDatabaseObject](https://docs.microsoft.com/en-us/dotnet/api/Pact.Web.Vue.Grid.Interfaces.IDatabaseObject 'Pact.Web.Vue.Grid.Interfaces.IDatabaseObject')  
  
<a name='Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--TGridRowDTO'></a>
`TGridRowDTO`  
Type of grid item  

Constraints [Pact.Web.Vue.Grid.Interfaces.IGridRow](https://docs.microsoft.com/en-us/dotnet/api/Pact.Web.Vue.Grid.Interfaces.IGridRow 'Pact.Web.Vue.Grid.Interfaces.IGridRow')  
  
<a name='Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--TEditDTO'></a>
`TEditDTO`  
Type of edit item  

Constraints [Pact.Web.Vue.Grid.Interfaces.IEdit](https://docs.microsoft.com/en-us/dotnet/api/Pact.Web.Vue.Grid.Interfaces.IEdit 'Pact.Web.Vue.Grid.Interfaces.IEdit')  
  
### Properties
- [PostChangeAction](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--PostChangeAction 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;.PostChangeAction')
### Methods
- [GetGridDataSet(int, int, string, int, string, System.Linq.Expressions.Expression&lt;System.Func&lt;TDatabaseDTO,bool&gt;&gt;)](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--GetGridDataSet(int-int-string-int-string-System-Linq-Expressions-Expression-System-Func-TDatabaseDTO-bool--) 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;.GetGridDataSet(int, int, string, int, string, System.Linq.Expressions.Expression&lt;System.Func&lt;TDatabaseDTO,bool&gt;&gt;)')
- [ProcessAdd(TEditDTO, Microsoft.AspNetCore.Mvc.ModelBinding.ModelStateDictionary, System.Func&lt;TDatabaseDTO,System.Threading.Tasks.Task&gt;)](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--ProcessAdd(TEditDTO-Microsoft-AspNetCore-Mvc-ModelBinding-ModelStateDictionary-System-Func-TDatabaseDTO-System-Threading-Tasks-Task-) 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;.ProcessAdd(TEditDTO, Microsoft.AspNetCore.Mvc.ModelBinding.ModelStateDictionary, System.Func&lt;TDatabaseDTO,System.Threading.Tasks.Task&gt;)')
- [ProcessData(int)](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--ProcessData(int) 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;.ProcessData(int)')
- [ProcessEdit(TEditDTO, Microsoft.AspNetCore.Mvc.ModelBinding.ModelStateDictionary, System.Func&lt;TDatabaseDTO,System.Threading.Tasks.Task&gt;)](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--ProcessEdit(TEditDTO-Microsoft-AspNetCore-Mvc-ModelBinding-ModelStateDictionary-System-Func-TDatabaseDTO-System-Threading-Tasks-Task-) 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;.ProcessEdit(TEditDTO, Microsoft.AspNetCore.Mvc.ModelBinding.ModelStateDictionary, System.Func&lt;TDatabaseDTO,System.Threading.Tasks.Task&gt;)')
- [ProcessRemove(int, System.Func&lt;TDatabaseDTO,System.Threading.Tasks.Task&gt;)](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--ProcessRemove(int-System-Func-TDatabaseDTO-System-Threading-Tasks-Task-) 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;.ProcessRemove(int, System.Func&lt;TDatabaseDTO,System.Threading.Tasks.Task&gt;)')
