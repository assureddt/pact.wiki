#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[CollectionExtensions](Pact-Core-Extensions-CollectionExtensions 'Pact.Core.Extensions.CollectionExtensions')
## CollectionExtensions.Flatten&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Func&lt;T,System.Collections.Generic.IEnumerable&lt;T&gt;&gt;) Method
Flattens a hierarchical tree of objects containing specified child collections  
```csharp
public static System.Collections.Generic.IEnumerable<T> Flatten<T>(this System.Collections.Generic.IEnumerable<T> source, System.Func<T,System.Collections.Generic.IEnumerable<T>> selector);
```
#### Type parameters
<a name='Pact-Core-Extensions-CollectionExtensions-Flatten-T-(System-Collections-Generic-IEnumerable-T--System-Func-T-System-Collections-Generic-IEnumerable-T--)-T'></a>
`T`  
  
  
#### Parameters
<a name='Pact-Core-Extensions-CollectionExtensions-Flatten-T-(System-Collections-Generic-IEnumerable-T--System-Func-T-System-Collections-Generic-IEnumerable-T--)-source'></a>
`source` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](#Pact-Core-Extensions-CollectionExtensions-Flatten-T-(System-Collections-Generic-IEnumerable-T--System-Func-T-System-Collections-Generic-IEnumerable-T--)-T 'Pact.Core.Extensions.CollectionExtensions.Flatten&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Func&lt;T,System.Collections.Generic.IEnumerable&lt;T&gt;&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The top level nodes  
  
<a name='Pact-Core-Extensions-CollectionExtensions-Flatten-T-(System-Collections-Generic-IEnumerable-T--System-Func-T-System-Collections-Generic-IEnumerable-T--)-selector'></a>
`selector` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[T](#Pact-Core-Extensions-CollectionExtensions-Flatten-T-(System-Collections-Generic-IEnumerable-T--System-Func-T-System-Collections-Generic-IEnumerable-T--)-T 'Pact.Core.Extensions.CollectionExtensions.Flatten&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Func&lt;T,System.Collections.Generic.IEnumerable&lt;T&gt;&gt;).T')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](#Pact-Core-Extensions-CollectionExtensions-Flatten-T-(System-Collections-Generic-IEnumerable-T--System-Func-T-System-Collections-Generic-IEnumerable-T--)-T 'Pact.Core.Extensions.CollectionExtensions.Flatten&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Func&lt;T,System.Collections.Generic.IEnumerable&lt;T&gt;&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
A selector function for the child collection in each node  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](#Pact-Core-Extensions-CollectionExtensions-Flatten-T-(System-Collections-Generic-IEnumerable-T--System-Func-T-System-Collections-Generic-IEnumerable-T--)-T 'Pact.Core.Extensions.CollectionExtensions.Flatten&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Func&lt;T,System.Collections.Generic.IEnumerable&lt;T&gt;&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A flat collection of all objects in the tree (not necessarily distinct)  
