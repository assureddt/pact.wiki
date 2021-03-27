#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[CollectionExtensions](Pact-Core-Extensions-CollectionExtensions 'Pact.Core.Extensions.CollectionExtensions')
## CollectionExtensions.OrderBy&lt;TEntity&gt;(System.Linq.IQueryable&lt;TEntity&gt;, string) Method
Extends method which allow to sort by string field name.  
Allow to use a relative object definition for sorting (ex:LinkedObject.FieldsName1)  
```csharp
public static System.Linq.IQueryable<TEntity> OrderBy<TEntity>(this System.Linq.IQueryable<TEntity> source, string sortExpression)
    where TEntity : class;
```
#### Type parameters
<a name='Pact-Core-Extensions-CollectionExtensions-OrderBy-TEntity-(System-Linq-IQueryable-TEntity--string)-TEntity'></a>
`TEntity`  
Current Object type for query  
  
#### Parameters
<a name='Pact-Core-Extensions-CollectionExtensions-OrderBy-TEntity-(System-Linq-IQueryable-TEntity--string)-source'></a>
`source` [System.Linq.IQueryable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.IQueryable-1 'System.Linq.IQueryable`1')[TEntity](#Pact-Core-Extensions-CollectionExtensions-OrderBy-TEntity-(System-Linq-IQueryable-TEntity--string)-TEntity 'Pact.Core.Extensions.CollectionExtensions.OrderBy&lt;TEntity&gt;(System.Linq.IQueryable&lt;TEntity&gt;, string).TEntity')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.IQueryable-1 'System.Linq.IQueryable`1')  
list of defined object  
  
<a name='Pact-Core-Extensions-CollectionExtensions-OrderBy-TEntity-(System-Linq-IQueryable-TEntity--string)-sortExpression'></a>
`sortExpression` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
string name of the field we want to sort by  
  
#### Returns
[System.Linq.IQueryable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.IQueryable-1 'System.Linq.IQueryable`1')[TEntity](#Pact-Core-Extensions-CollectionExtensions-OrderBy-TEntity-(System-Linq-IQueryable-TEntity--string)-TEntity 'Pact.Core.Extensions.CollectionExtensions.OrderBy&lt;TEntity&gt;(System.Linq.IQueryable&lt;TEntity&gt;, string).TEntity')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.IQueryable-1 'System.Linq.IQueryable`1')  
Query sorted by sortExpression  
