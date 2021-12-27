#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[CollectionExtensions](Pact-Core-Extensions-CollectionExtensions 'Pact.Core.Extensions.CollectionExtensions')
## CollectionExtensions.NormalizeOrder&lt;T&gt;(ICollection&lt;T&gt;, Expression&lt;Func&lt;T,int&gt;&gt;, int) Method
Normalizes a specified order property value on a collection to be 1-based  
```csharp
public static void NormalizeOrder<T>(this System.Collections.Generic.ICollection<T> collection, System.Linq.Expressions.Expression<System.Func<T,int>> propSelector, int baseIndex=1);
```
#### Type parameters
<a name='Pact-Core-Extensions-CollectionExtensions-NormalizeOrder-T-(System-Collections-Generic-ICollection-T--System-Linq-Expressions-Expression-System-Func-T-int---int)-T'></a>
`T`  
  
#### Parameters
<a name='Pact-Core-Extensions-CollectionExtensions-NormalizeOrder-T-(System-Collections-Generic-ICollection-T--System-Linq-Expressions-Expression-System-Func-T-int---int)-collection'></a>
`collection` [System.Collections.Generic.ICollection&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1')[T](Pact-Core-Extensions-CollectionExtensions-NormalizeOrder-T-(System-Collections-Generic-ICollection-T--System-Linq-Expressions-Expression-System-Func-T-int---int)#Pact-Core-Extensions-CollectionExtensions-NormalizeOrder-T-(System-Collections-Generic-ICollection-T--System-Linq-Expressions-Expression-System-Func-T-int---int)-T 'Pact.Core.Extensions.CollectionExtensions.NormalizeOrder&lt;T&gt;(System.Collections.Generic.ICollection&lt;T&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;T,int&gt;&gt;, int).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1')  
The collection containing the property to be normalized
  
<a name='Pact-Core-Extensions-CollectionExtensions-NormalizeOrder-T-(System-Collections-Generic-ICollection-T--System-Linq-Expressions-Expression-System-Func-T-int---int)-propSelector'></a>
`propSelector` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[T](Pact-Core-Extensions-CollectionExtensions-NormalizeOrder-T-(System-Collections-Generic-ICollection-T--System-Linq-Expressions-Expression-System-Func-T-int---int)#Pact-Core-Extensions-CollectionExtensions-NormalizeOrder-T-(System-Collections-Generic-ICollection-T--System-Linq-Expressions-Expression-System-Func-T-int---int)-T 'Pact.Core.Extensions.CollectionExtensions.NormalizeOrder&lt;T&gt;(System.Collections.Generic.ICollection&lt;T&gt;, System.Linq.Expressions.Expression&lt;System.Func&lt;T,int&gt;&gt;, int).T')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
A selection expression for the integer property being normalized
  
<a name='Pact-Core-Extensions-CollectionExtensions-NormalizeOrder-T-(System-Collections-Generic-ICollection-T--System-Linq-Expressions-Expression-System-Func-T-int---int)-baseIndex'></a>
`baseIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The base number to normalize from
  
