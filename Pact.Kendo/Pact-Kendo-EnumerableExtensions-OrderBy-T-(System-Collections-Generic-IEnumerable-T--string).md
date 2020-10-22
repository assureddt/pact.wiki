#### [Pact.Kendo](Pact-Kendo-Index 'Pact.Kendo-Index')
### [Pact.Kendo](Pact-Kendo 'Pact.Kendo').[EnumerableExtensions](Pact-Kendo-EnumerableExtensions 'Pact.Kendo.EnumerableExtensions')
## EnumerableExtensions.OrderBy&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, string) Method
Extends method which allow to sort by string field name.  
Allow to use a relative object definition for sorting (ex:LinkedObject.FieldsName1)  
```csharp
public static System.Collections.Generic.IEnumerable<T> OrderBy<T>(this System.Collections.Generic.IEnumerable<T> source, string sortExpression)
    where T : class;
```
#### Type parameters
<a name='Pact-Kendo-EnumerableExtensions-OrderBy-T-(System-Collections-Generic-IEnumerable-T--string)-T'></a>
`T`  
Current Object type for query  
  
#### Parameters
<a name='Pact-Kendo-EnumerableExtensions-OrderBy-T-(System-Collections-Generic-IEnumerable-T--string)-source'></a>
`source` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](#Pact-Kendo-EnumerableExtensions-OrderBy-T-(System-Collections-Generic-IEnumerable-T--string)-T 'Pact.Kendo.EnumerableExtensions.OrderBy&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, string).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
list of defined object  
  
<a name='Pact-Kendo-EnumerableExtensions-OrderBy-T-(System-Collections-Generic-IEnumerable-T--string)-sortExpression'></a>
`sortExpression` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
string name of the field we want to sort by  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](#Pact-Kendo-EnumerableExtensions-OrderBy-T-(System-Collections-Generic-IEnumerable-T--string)-T 'Pact.Kendo.EnumerableExtensions.OrderBy&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, string).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
Query sorted by sortExpression  
