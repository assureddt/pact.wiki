#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[CollectionExtensions](Pact-Core-Extensions-CollectionExtensions 'Pact.Core.Extensions.CollectionExtensions')
## CollectionExtensions.ThenBy&lt;TEntity&gt;(System.Linq.IQueryable&lt;TEntity&gt;, string) Method
Allow to add another sorting on a query with a string representation of the field to sort by.  
```csharp
public static System.Linq.IQueryable<TEntity> ThenBy<TEntity>(this System.Linq.IQueryable<TEntity> source, string sortExpression)
    where TEntity : class;
```
#### Type parameters
<a name='Pact-Core-Extensions-CollectionExtensions-ThenBy-TEntity-(System-Linq-IQueryable-TEntity--string)-TEntity'></a>
`TEntity`  
Current Object type for query  
  
#### Parameters
<a name='Pact-Core-Extensions-CollectionExtensions-ThenBy-TEntity-(System-Linq-IQueryable-TEntity--string)-source'></a>
`source` [System.Linq.IQueryable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.IQueryable-1 'System.Linq.IQueryable`1')[TEntity](#Pact-Core-Extensions-CollectionExtensions-ThenBy-TEntity-(System-Linq-IQueryable-TEntity--string)-TEntity 'Pact.Core.Extensions.CollectionExtensions.ThenBy&lt;TEntity&gt;(System.Linq.IQueryable&lt;TEntity&gt;, string).TEntity')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.IQueryable-1 'System.Linq.IQueryable`1')  
list of defined object  
  
<a name='Pact-Core-Extensions-CollectionExtensions-ThenBy-TEntity-(System-Linq-IQueryable-TEntity--string)-sortExpression'></a>
`sortExpression` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
string name of the field we want to sort by  
  
#### Returns
[System.Linq.IQueryable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.IQueryable-1 'System.Linq.IQueryable`1')[TEntity](#Pact-Core-Extensions-CollectionExtensions-ThenBy-TEntity-(System-Linq-IQueryable-TEntity--string)-TEntity 'Pact.Core.Extensions.CollectionExtensions.ThenBy&lt;TEntity&gt;(System.Linq.IQueryable&lt;TEntity&gt;, string).TEntity')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.IQueryable-1 'System.Linq.IQueryable`1')  
Query sorted by sortExpression  
