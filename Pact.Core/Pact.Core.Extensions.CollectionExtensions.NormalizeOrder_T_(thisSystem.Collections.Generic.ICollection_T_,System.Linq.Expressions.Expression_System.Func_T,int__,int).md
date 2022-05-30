#### [Pact.Core](Pact.Core-Index.md 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact.Core.Extensions.md 'Pact.Core.Extensions').[CollectionExtensions](Pact.Core.Extensions.CollectionExtensions.md 'Pact.Core.Extensions.CollectionExtensions')

## CollectionExtensions.NormalizeOrder<T>(this ICollection<T>, Expression<Func<T,int>>, int) Method

Normalizes a specified order property value on a collection to be 1-based

```csharp
public static void NormalizeOrder<T>(this System.Collections.Generic.ICollection<T> collection, System.Linq.Expressions.Expression<System.Func<T,int>> propSelector, int baseIndex=1);
```
#### Type parameters

<a name='Pact.Core.Extensions.CollectionExtensions.NormalizeOrder_T_(thisSystem.Collections.Generic.ICollection_T_,System.Linq.Expressions.Expression_System.Func_T,int__,int).T'></a>

`T`
#### Parameters

<a name='Pact.Core.Extensions.CollectionExtensions.NormalizeOrder_T_(thisSystem.Collections.Generic.ICollection_T_,System.Linq.Expressions.Expression_System.Func_T,int__,int).collection'></a>

`collection` [System.Collections.Generic.ICollection&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1')[T](Pact.Core.Extensions.CollectionExtensions.NormalizeOrder_T_(thisSystem.Collections.Generic.ICollection_T_,System.Linq.Expressions.Expression_System.Func_T,int__,int).md#Pact.Core.Extensions.CollectionExtensions.NormalizeOrder_T_(thisSystem.Collections.Generic.ICollection_T_,System.Linq.Expressions.Expression_System.Func_T,int__,int).T 'Pact.Core.Extensions.CollectionExtensions.NormalizeOrder<T>(this System.Collections.Generic.ICollection<T>, System.Linq.Expressions.Expression<System.Func<T,int>>, int).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1')

The collection containing the property to be normalized

<a name='Pact.Core.Extensions.CollectionExtensions.NormalizeOrder_T_(thisSystem.Collections.Generic.ICollection_T_,System.Linq.Expressions.Expression_System.Func_T,int__,int).propSelector'></a>

`propSelector` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[T](Pact.Core.Extensions.CollectionExtensions.NormalizeOrder_T_(thisSystem.Collections.Generic.ICollection_T_,System.Linq.Expressions.Expression_System.Func_T,int__,int).md#Pact.Core.Extensions.CollectionExtensions.NormalizeOrder_T_(thisSystem.Collections.Generic.ICollection_T_,System.Linq.Expressions.Expression_System.Func_T,int__,int).T 'Pact.Core.Extensions.CollectionExtensions.NormalizeOrder<T>(this System.Collections.Generic.ICollection<T>, System.Linq.Expressions.Expression<System.Func<T,int>>, int).T')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')

A selection expression for the integer property being normalized

<a name='Pact.Core.Extensions.CollectionExtensions.NormalizeOrder_T_(thisSystem.Collections.Generic.ICollection_T_,System.Linq.Expressions.Expression_System.Func_T,int__,int).baseIndex'></a>

`baseIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

The base number to normalize from