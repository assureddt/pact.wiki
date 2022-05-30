#### [Pact.Kendo](Pact.Kendo-Index.md 'Pact.Kendo-Index')
### [Pact.Kendo](Pact.Kendo.md 'Pact.Kendo').[QueryableExtensions](Pact.Kendo.QueryableExtensions.md 'Pact.Kendo.QueryableExtensions')

## QueryableExtensions.KendoResultAsync<T>(this IQueryable<T>, KendoDataRequest) Method

Kendo data source support for soft delete, text filtering and sorting

```csharp
public static System.Threading.Tasks.Task<Microsoft.AspNetCore.Mvc.JsonResult> KendoResultAsync<T>(this System.Linq.IQueryable<T> source, Pact.Kendo.KendoDataRequest kendoDataRequest)
    where T : class;
```
#### Type parameters

<a name='Pact.Kendo.QueryableExtensions.KendoResultAsync_T_(thisSystem.Linq.IQueryable_T_,Pact.Kendo.KendoDataRequest).T'></a>

`T`
#### Parameters

<a name='Pact.Kendo.QueryableExtensions.KendoResultAsync_T_(thisSystem.Linq.IQueryable_T_,Pact.Kendo.KendoDataRequest).source'></a>

`source` [System.Linq.IQueryable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.IQueryable-1 'System.Linq.IQueryable`1')[T](Pact.Kendo.QueryableExtensions.KendoResultAsync_T_(thisSystem.Linq.IQueryable_T_,Pact.Kendo.KendoDataRequest).md#Pact.Kendo.QueryableExtensions.KendoResultAsync_T_(thisSystem.Linq.IQueryable_T_,Pact.Kendo.KendoDataRequest).T 'Pact.Kendo.QueryableExtensions.KendoResultAsync<T>(this System.Linq.IQueryable<T>, Pact.Kendo.KendoDataRequest).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.IQueryable-1 'System.Linq.IQueryable`1')

<a name='Pact.Kendo.QueryableExtensions.KendoResultAsync_T_(thisSystem.Linq.IQueryable_T_,Pact.Kendo.KendoDataRequest).kendoDataRequest'></a>

`kendoDataRequest` [KendoDataRequest](Pact.Kendo.KendoDataRequest.md 'Pact.Kendo.KendoDataRequest')

#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[Microsoft.AspNetCore.Mvc.JsonResult](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.JsonResult 'Microsoft.AspNetCore.Mvc.JsonResult')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')