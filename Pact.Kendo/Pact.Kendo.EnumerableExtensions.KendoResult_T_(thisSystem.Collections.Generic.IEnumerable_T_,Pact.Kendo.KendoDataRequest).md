#### [Pact.Kendo](Pact.Kendo-Index.md 'Pact.Kendo-Index')
### [Pact.Kendo](Pact.Kendo.md 'Pact.Kendo').[EnumerableExtensions](Pact.Kendo.EnumerableExtensions.md 'Pact.Kendo.EnumerableExtensions')

## EnumerableExtensions.KendoResult<T>(this IEnumerable<T>, KendoDataRequest) Method

Formats data source into json result kendo ui expects  
Applies pagination

```csharp
public static Microsoft.AspNetCore.Mvc.JsonResult KendoResult<T>(this System.Collections.Generic.IEnumerable<T> source, Pact.Kendo.KendoDataRequest kendoDataRequest)
    where T : class;
```
#### Type parameters

<a name='Pact.Kendo.EnumerableExtensions.KendoResult_T_(thisSystem.Collections.Generic.IEnumerable_T_,Pact.Kendo.KendoDataRequest).T'></a>

`T`
#### Parameters

<a name='Pact.Kendo.EnumerableExtensions.KendoResult_T_(thisSystem.Collections.Generic.IEnumerable_T_,Pact.Kendo.KendoDataRequest).source'></a>

`source` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](Pact.Kendo.EnumerableExtensions.KendoResult_T_(thisSystem.Collections.Generic.IEnumerable_T_,Pact.Kendo.KendoDataRequest).md#Pact.Kendo.EnumerableExtensions.KendoResult_T_(thisSystem.Collections.Generic.IEnumerable_T_,Pact.Kendo.KendoDataRequest).T 'Pact.Kendo.EnumerableExtensions.KendoResult<T>(this System.Collections.Generic.IEnumerable<T>, Pact.Kendo.KendoDataRequest).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')

<a name='Pact.Kendo.EnumerableExtensions.KendoResult_T_(thisSystem.Collections.Generic.IEnumerable_T_,Pact.Kendo.KendoDataRequest).kendoDataRequest'></a>

`kendoDataRequest` [KendoDataRequest](Pact.Kendo.KendoDataRequest.md 'Pact.Kendo.KendoDataRequest')

filer and pagination options

#### Returns
[Microsoft.AspNetCore.Mvc.JsonResult](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Mvc.JsonResult 'Microsoft.AspNetCore.Mvc.JsonResult')