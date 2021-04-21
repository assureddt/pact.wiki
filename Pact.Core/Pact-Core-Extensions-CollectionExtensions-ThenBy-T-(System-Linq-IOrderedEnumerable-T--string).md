#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[CollectionExtensions](Pact-Core-Extensions-CollectionExtensions 'Pact.Core.Extensions.CollectionExtensions')
## CollectionExtensions.ThenBy&lt;T&gt;(System.Linq.IOrderedEnumerable&lt;T&gt;, string) Method
Extends method which allow to sort further by additional string field name.  
Allow to use a relative object definition for sorting (ex:LinkedObject.FieldsName1)  
```csharp
public static System.Linq.IOrderedEnumerable<T> ThenBy<T>(this System.Linq.IOrderedEnumerable<T> source, string sortExpression)
    where T : class;
```
#### Type parameters
<a name='Pact-Core-Extensions-CollectionExtensions-ThenBy-T-(System-Linq-IOrderedEnumerable-T--string)-T'></a>
`T`  
Current Object type for query  
  
#### Parameters
<a name='Pact-Core-Extensions-CollectionExtensions-ThenBy-T-(System-Linq-IOrderedEnumerable-T--string)-source'></a>
`source` [System.Linq.IOrderedEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.IOrderedEnumerable-1 'System.Linq.IOrderedEnumerable`1')[T](#Pact-Core-Extensions-CollectionExtensions-ThenBy-T-(System-Linq-IOrderedEnumerable-T--string)-T 'Pact.Core.Extensions.CollectionExtensions.ThenBy&lt;T&gt;(System.Linq.IOrderedEnumerable&lt;T&gt;, string).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.IOrderedEnumerable-1 'System.Linq.IOrderedEnumerable`1')  
list of defined object  
  
<a name='Pact-Core-Extensions-CollectionExtensions-ThenBy-T-(System-Linq-IOrderedEnumerable-T--string)-sortExpression'></a>
`sortExpression` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
string name of the field we want to sort by  
  
#### Returns
[System.Linq.IOrderedEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.IOrderedEnumerable-1 'System.Linq.IOrderedEnumerable`1')[T](#Pact-Core-Extensions-CollectionExtensions-ThenBy-T-(System-Linq-IOrderedEnumerable-T--string)-T 'Pact.Core.Extensions.CollectionExtensions.ThenBy&lt;T&gt;(System.Linq.IOrderedEnumerable&lt;T&gt;, string).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.IOrderedEnumerable-1 'System.Linq.IOrderedEnumerable`1')  
Query sorted by sortExpression  
