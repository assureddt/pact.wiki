#### [Pact.Web.Vue.Grid](Pact-Web-Vue-Grid-Index 'Pact.Web.Vue.Grid-Index')
### [Pact.Web.Vue.Grid.Controllers](Pact-Web-Vue-Grid-Controllers 'Pact.Web.Vue.Grid.Controllers').[BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO- 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;')
## BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;.GetGridDataSet(int, int, string, int, string, System.Linq.Expressions.Expression&lt;System.Func&lt;TDatabaseDTO,bool&gt;&gt;) Method
Gets a generic grid data set  
```csharp
protected System.Threading.Tasks.Task<Microsoft.AspNetCore.Mvc.JsonResult> GetGridDataSet(int page, int size, string order, int direction, string filter, System.Linq.Expressions.Expression<System.Func<TDatabaseDTO,bool>> whereClause=null);
```
#### Parameters
<a name='Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--GetGridDataSet(int-int-string-int-string-System-Linq-Expressions-Expression-System-Func-TDatabaseDTO-bool--)-page'></a>
`page` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
page of data to return  
  
<a name='Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--GetGridDataSet(int-int-string-int-string-System-Linq-Expressions-Expression-System-Func-TDatabaseDTO-bool--)-size'></a>
`size` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
size of paged data set  
  
<a name='Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--GetGridDataSet(int-int-string-int-string-System-Linq-Expressions-Expression-System-Func-TDatabaseDTO-bool--)-order'></a>
`order` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
column to order data set by  
  
<a name='Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--GetGridDataSet(int-int-string-int-string-System-Linq-Expressions-Expression-System-Func-TDatabaseDTO-bool--)-direction'></a>
`direction` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
order of sort 'ASC' or 'DESC'  
  
<a name='Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--GetGridDataSet(int-int-string-int-string-System-Linq-Expressions-Expression-System-Func-TDatabaseDTO-bool--)-filter'></a>
`filter` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
generic text filter applied to source data set  
  
<a name='Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--GetGridDataSet(int-int-string-int-string-System-Linq-Expressions-Expression-System-Func-TDatabaseDTO-bool--)-whereClause'></a>
`whereClause` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[TDatabaseDTO](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO-#Pact-Web-Vue-Grid-Controllers-BaseCRUDController-TDatabaseDTO-TGridRowDTO-TEditDTO--TDatabaseDTO 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;TDatabaseDTO,TGridRowDTO,TEditDTO&gt;.TDatabaseDTO')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
extra sql where clause  
  
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[Microsoft.AspNetCore.Mvc.JsonResult](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.JsonResult 'Microsoft.AspNetCore.Mvc.JsonResult')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
  
