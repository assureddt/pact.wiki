#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[GenericExtensions](Pact-Core-Extensions-GenericExtensions 'Pact.Core.Extensions.GenericExtensions')
## GenericExtensions.GetPropertyValue&lt;T,TValue&gt;(T, System.Linq.Expressions.Expression&lt;System.Func&lt;T,TValue&gt;&gt;) Method
Get a property value via an expression (involves reflection)  
```csharp
public static TValue GetPropertyValue<T,TValue>(this T target, System.Linq.Expressions.Expression<System.Func<T,TValue>> propSelector);
```
#### Type parameters
<a name='Pact-Core-Extensions-GenericExtensions-GetPropertyValue-T-TValue-(T-System-Linq-Expressions-Expression-System-Func-T-TValue--)-T'></a>
`T`  
  
  
<a name='Pact-Core-Extensions-GenericExtensions-GetPropertyValue-T-TValue-(T-System-Linq-Expressions-Expression-System-Func-T-TValue--)-TValue'></a>
`TValue`  
  
  
#### Parameters
<a name='Pact-Core-Extensions-GenericExtensions-GetPropertyValue-T-TValue-(T-System-Linq-Expressions-Expression-System-Func-T-TValue--)-target'></a>
`target` [T](#Pact-Core-Extensions-GenericExtensions-GetPropertyValue-T-TValue-(T-System-Linq-Expressions-Expression-System-Func-T-TValue--)-T 'Pact.Core.Extensions.GenericExtensions.GetPropertyValue&lt;T,TValue&gt;(T, System.Linq.Expressions.Expression&lt;System.Func&lt;T,TValue&gt;&gt;).T')  
  
  
<a name='Pact-Core-Extensions-GenericExtensions-GetPropertyValue-T-TValue-(T-System-Linq-Expressions-Expression-System-Func-T-TValue--)-propSelector'></a>
`propSelector` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[T](#Pact-Core-Extensions-GenericExtensions-GetPropertyValue-T-TValue-(T-System-Linq-Expressions-Expression-System-Func-T-TValue--)-T 'Pact.Core.Extensions.GenericExtensions.GetPropertyValue&lt;T,TValue&gt;(T, System.Linq.Expressions.Expression&lt;System.Func&lt;T,TValue&gt;&gt;).T')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[TValue](#Pact-Core-Extensions-GenericExtensions-GetPropertyValue-T-TValue-(T-System-Linq-Expressions-Expression-System-Func-T-TValue--)-TValue 'Pact.Core.Extensions.GenericExtensions.GetPropertyValue&lt;T,TValue&gt;(T, System.Linq.Expressions.Expression&lt;System.Func&lt;T,TValue&gt;&gt;).TValue')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
  
  
#### Returns
[TValue](#Pact-Core-Extensions-GenericExtensions-GetPropertyValue-T-TValue-(T-System-Linq-Expressions-Expression-System-Func-T-TValue--)-TValue 'Pact.Core.Extensions.GenericExtensions.GetPropertyValue&lt;T,TValue&gt;(T, System.Linq.Expressions.Expression&lt;System.Func&lt;T,TValue&gt;&gt;).TValue')  
  
