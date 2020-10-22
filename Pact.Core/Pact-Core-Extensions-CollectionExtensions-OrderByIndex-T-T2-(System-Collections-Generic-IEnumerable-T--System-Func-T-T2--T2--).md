#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[CollectionExtensions](Pact-Core-Extensions-CollectionExtensions 'Pact.Core.Extensions.CollectionExtensions')
## CollectionExtensions.OrderByIndex&lt;T,T2&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Func&lt;T,T2&gt;, T2[]) Method
Order a collection to follow the index order defined in another collection  
```csharp
public static System.Collections.Generic.IEnumerable<T> OrderByIndex<T,T2>(this System.Collections.Generic.IEnumerable<T> source, System.Func<T,T2> innerIdSelector, T2[] index);
```
#### Type parameters
<a name='Pact-Core-Extensions-CollectionExtensions-OrderByIndex-T-T2-(System-Collections-Generic-IEnumerable-T--System-Func-T-T2--T2--)-T'></a>
`T`  
The collection type  
  
<a name='Pact-Core-Extensions-CollectionExtensions-OrderByIndex-T-T2-(System-Collections-Generic-IEnumerable-T--System-Func-T-T2--T2--)-T2'></a>
`T2`  
The index type  
  
#### Parameters
<a name='Pact-Core-Extensions-CollectionExtensions-OrderByIndex-T-T2-(System-Collections-Generic-IEnumerable-T--System-Func-T-T2--T2--)-source'></a>
`source` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](#Pact-Core-Extensions-CollectionExtensions-OrderByIndex-T-T2-(System-Collections-Generic-IEnumerable-T--System-Func-T-T2--T2--)-T 'Pact.Core.Extensions.CollectionExtensions.OrderByIndex&lt;T,T2&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Func&lt;T,T2&gt;, T2[]).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The collection to reorder  
  
<a name='Pact-Core-Extensions-CollectionExtensions-OrderByIndex-T-T2-(System-Collections-Generic-IEnumerable-T--System-Func-T-T2--T2--)-innerIdSelector'></a>
`innerIdSelector` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[T](#Pact-Core-Extensions-CollectionExtensions-OrderByIndex-T-T2-(System-Collections-Generic-IEnumerable-T--System-Func-T-T2--T2--)-T 'Pact.Core.Extensions.CollectionExtensions.OrderByIndex&lt;T,T2&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Func&lt;T,T2&gt;, T2[]).T')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[T2](#Pact-Core-Extensions-CollectionExtensions-OrderByIndex-T-T2-(System-Collections-Generic-IEnumerable-T--System-Func-T-T2--T2--)-T2 'Pact.Core.Extensions.CollectionExtensions.OrderByIndex&lt;T,T2&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Func&lt;T,T2&gt;, T2[]).T2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
The selector function for the index field in the collection  
  
<a name='Pact-Core-Extensions-CollectionExtensions-OrderByIndex-T-T2-(System-Collections-Generic-IEnumerable-T--System-Func-T-T2--T2--)-index'></a>
`index` [T2](#Pact-Core-Extensions-CollectionExtensions-OrderByIndex-T-T2-(System-Collections-Generic-IEnumerable-T--System-Func-T-T2--T2--)-T2 'Pact.Core.Extensions.CollectionExtensions.OrderByIndex&lt;T,T2&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Func&lt;T,T2&gt;, T2[]).T2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The index defining the desired order  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](#Pact-Core-Extensions-CollectionExtensions-OrderByIndex-T-T2-(System-Collections-Generic-IEnumerable-T--System-Func-T-T2--T2--)-T 'Pact.Core.Extensions.CollectionExtensions.OrderByIndex&lt;T,T2&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Func&lt;T,T2&gt;, T2[]).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The re-ordered collection  
