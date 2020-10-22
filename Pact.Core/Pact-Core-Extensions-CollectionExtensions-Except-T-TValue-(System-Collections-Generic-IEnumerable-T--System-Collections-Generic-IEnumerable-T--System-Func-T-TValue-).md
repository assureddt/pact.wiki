#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[CollectionExtensions](Pact-Core-Extensions-CollectionExtensions 'Pact.Core.Extensions.CollectionExtensions')
## CollectionExtensions.Except&lt;T,TValue&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Collections.Generic.IEnumerable&lt;T&gt;, System.Func&lt;T,TValue&gt;) Method
Removes a set of objects from a collection based on a specific property value  
```csharp
public static System.Collections.Generic.IEnumerable<T> Except<T,TValue>(this System.Collections.Generic.IEnumerable<T> source, System.Collections.Generic.IEnumerable<T> second, System.Func<T,TValue> projection);
```
#### Type parameters
<a name='Pact-Core-Extensions-CollectionExtensions-Except-T-TValue-(System-Collections-Generic-IEnumerable-T--System-Collections-Generic-IEnumerable-T--System-Func-T-TValue-)-T'></a>
`T`  
The collection type  
  
<a name='Pact-Core-Extensions-CollectionExtensions-Except-T-TValue-(System-Collections-Generic-IEnumerable-T--System-Collections-Generic-IEnumerable-T--System-Func-T-TValue-)-TValue'></a>
`TValue`  
The type of the property to compare  
  
#### Parameters
<a name='Pact-Core-Extensions-CollectionExtensions-Except-T-TValue-(System-Collections-Generic-IEnumerable-T--System-Collections-Generic-IEnumerable-T--System-Func-T-TValue-)-source'></a>
`source` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](#Pact-Core-Extensions-CollectionExtensions-Except-T-TValue-(System-Collections-Generic-IEnumerable-T--System-Collections-Generic-IEnumerable-T--System-Func-T-TValue-)-T 'Pact.Core.Extensions.CollectionExtensions.Except&lt;T,TValue&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Collections.Generic.IEnumerable&lt;T&gt;, System.Func&lt;T,TValue&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The source collection  
  
<a name='Pact-Core-Extensions-CollectionExtensions-Except-T-TValue-(System-Collections-Generic-IEnumerable-T--System-Collections-Generic-IEnumerable-T--System-Func-T-TValue-)-second'></a>
`second` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](#Pact-Core-Extensions-CollectionExtensions-Except-T-TValue-(System-Collections-Generic-IEnumerable-T--System-Collections-Generic-IEnumerable-T--System-Func-T-TValue-)-T 'Pact.Core.Extensions.CollectionExtensions.Except&lt;T,TValue&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Collections.Generic.IEnumerable&lt;T&gt;, System.Func&lt;T,TValue&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The collection of objects to be excluded  
  
<a name='Pact-Core-Extensions-CollectionExtensions-Except-T-TValue-(System-Collections-Generic-IEnumerable-T--System-Collections-Generic-IEnumerable-T--System-Func-T-TValue-)-projection'></a>
`projection` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[T](#Pact-Core-Extensions-CollectionExtensions-Except-T-TValue-(System-Collections-Generic-IEnumerable-T--System-Collections-Generic-IEnumerable-T--System-Func-T-TValue-)-T 'Pact.Core.Extensions.CollectionExtensions.Except&lt;T,TValue&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Collections.Generic.IEnumerable&lt;T&gt;, System.Func&lt;T,TValue&gt;).T')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[TValue](#Pact-Core-Extensions-CollectionExtensions-Except-T-TValue-(System-Collections-Generic-IEnumerable-T--System-Collections-Generic-IEnumerable-T--System-Func-T-TValue-)-TValue 'Pact.Core.Extensions.CollectionExtensions.Except&lt;T,TValue&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Collections.Generic.IEnumerable&lt;T&gt;, System.Func&lt;T,TValue&gt;).TValue')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
The selector function for the distinction property  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](#Pact-Core-Extensions-CollectionExtensions-Except-T-TValue-(System-Collections-Generic-IEnumerable-T--System-Collections-Generic-IEnumerable-T--System-Func-T-TValue-)-T 'Pact.Core.Extensions.CollectionExtensions.Except&lt;T,TValue&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Collections.Generic.IEnumerable&lt;T&gt;, System.Func&lt;T,TValue&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The collection without the specified elements  
