#### [Pact.Web.Vue.Grid](Pact-Web-Vue-Grid-Index 'Pact.Web.Vue.Grid-Index')
### [Pact.Web.Vue.Grid.Controllers](Pact-Web-Vue-Grid-Controllers 'Pact.Web.Vue.Grid.Controllers').[BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO- 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;')
## BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;.ProcessAdd(TEditDTO, ModelStateDictionary, Func&lt;TDatabaseDTO,Task&gt;) Method
Adds model to database  
```csharp
protected System.Threading.Tasks.Task<Microsoft.AspNetCore.Mvc.JsonResult> ProcessAdd(TEditDTO model, Microsoft.AspNetCore.Mvc.ModelBinding.ModelStateDictionary modelState, System.Func<TDatabaseDTO,System.Threading.Tasks.Task> customStep=null);
```
#### Parameters
<a name='Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--ProcessAdd(TEditDTO-Microsoft-AspNetCore-Mvc-ModelBinding-ModelStateDictionary-System-Func-TDatabaseDTO-System-Threading-Tasks-Task-)-model'></a>
`model` [TEditDTO](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO-#Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--TEditDTO 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;.TEditDTO')  
item to be created
  
<a name='Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--ProcessAdd(TEditDTO-Microsoft-AspNetCore-Mvc-ModelBinding-ModelStateDictionary-System-Func-TDatabaseDTO-System-Threading-Tasks-Task-)-modelState'></a>
`modelState` [Microsoft.AspNetCore.Mvc.ModelBinding.ModelStateDictionary](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.ModelBinding.ModelStateDictionary 'Microsoft.AspNetCore.Mvc.ModelBinding.ModelStateDictionary')  
controller model state
  
<a name='Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--ProcessAdd(TEditDTO-Microsoft-AspNetCore-Mvc-ModelBinding-ModelStateDictionary-System-Func-TDatabaseDTO-System-Threading-Tasks-Task-)-customStep'></a>
`customStep` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[TDatabaseDTO](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO-#Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--TDatabaseDTO 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;.TDatabaseDTO')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
custom step before data is saved
  
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[Microsoft.AspNetCore.Mvc.JsonResult](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.JsonResult 'Microsoft.AspNetCore.Mvc.JsonResult')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
