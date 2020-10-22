#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[CollectionExtensions](Pact-Core-Extensions-CollectionExtensions 'Pact.Core.Extensions.CollectionExtensions')
## CollectionExtensions.CartesianProduct&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;System.Collections.Generic.IEnumerable&lt;T&gt;&gt;) Method
Fancy means of getting a set of all permutations from a set of values passed in, from here: https://blogs.msdn.microsoft.com/ericlippert/2010/06/28/computing-a-cartesian-product-with-linq/  
e.g.  
[  
    [1, 2],  
    [1, 2]  
]  
=>  
[[1, 1], [1, 2], [2, 1], [2, 2]]  
```csharp
public static System.Collections.Generic.IEnumerable<System.Collections.Generic.IEnumerable<T>> CartesianProduct<T>(this System.Collections.Generic.IEnumerable<System.Collections.Generic.IEnumerable<T>> sequences);
```
#### Type parameters
<a name='Pact-Core-Extensions-CollectionExtensions-CartesianProduct-T-(System-Collections-Generic-IEnumerable-System-Collections-Generic-IEnumerable-T--)-T'></a>
`T`  
  
  
#### Parameters
<a name='Pact-Core-Extensions-CollectionExtensions-CartesianProduct-T-(System-Collections-Generic-IEnumerable-System-Collections-Generic-IEnumerable-T--)-sequences'></a>
`sequences` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](#Pact-Core-Extensions-CollectionExtensions-CartesianProduct-T-(System-Collections-Generic-IEnumerable-System-Collections-Generic-IEnumerable-T--)-T 'Pact.Core.Extensions.CollectionExtensions.CartesianProduct&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;System.Collections.Generic.IEnumerable&lt;T&gt;&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The seed set  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](#Pact-Core-Extensions-CollectionExtensions-CartesianProduct-T-(System-Collections-Generic-IEnumerable-System-Collections-Generic-IEnumerable-T--)-T 'Pact.Core.Extensions.CollectionExtensions.CartesianProduct&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;System.Collections.Generic.IEnumerable&lt;T&gt;&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The cartesian product set  
