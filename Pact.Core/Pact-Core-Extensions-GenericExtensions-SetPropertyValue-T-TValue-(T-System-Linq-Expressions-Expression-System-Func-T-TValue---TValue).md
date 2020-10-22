#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[GenericExtensions](Pact-Core-Extensions-GenericExtensions 'Pact.Core.Extensions.GenericExtensions')
## GenericExtensions.SetPropertyValue&lt;T,TValue&gt;(T, System.Linq.Expressions.Expression&lt;System.Func&lt;T,TValue&gt;&gt;, TValue) Method
Set a property value via an expression (involves reflection)  
```csharp
public static void SetPropertyValue<T,TValue>(this T target, System.Linq.Expressions.Expression<System.Func<T,TValue>> propSelector, TValue value);
```
#### Type parameters
<a name='Pact-Core-Extensions-GenericExtensions-SetPropertyValue-T-TValue-(T-System-Linq-Expressions-Expression-System-Func-T-TValue---TValue)-T'></a>
`T`  
  
  
<a name='Pact-Core-Extensions-GenericExtensions-SetPropertyValue-T-TValue-(T-System-Linq-Expressions-Expression-System-Func-T-TValue---TValue)-TValue'></a>
`TValue`  
  
  
#### Parameters
<a name='Pact-Core-Extensions-GenericExtensions-SetPropertyValue-T-TValue-(T-System-Linq-Expressions-Expression-System-Func-T-TValue---TValue)-target'></a>
`target` [T](#Pact-Core-Extensions-GenericExtensions-SetPropertyValue-T-TValue-(T-System-Linq-Expressions-Expression-System-Func-T-TValue---TValue)-T 'Pact.Core.Extensions.GenericExtensions.SetPropertyValue&lt;T,TValue&gt;(T, System.Linq.Expressions.Expression&lt;System.Func&lt;T,TValue&gt;&gt;, TValue).T')  
  
  
<a name='Pact-Core-Extensions-GenericExtensions-SetPropertyValue-T-TValue-(T-System-Linq-Expressions-Expression-System-Func-T-TValue---TValue)-propSelector'></a>
`propSelector` [System.Linq.Expressions.Expression&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[T](#Pact-Core-Extensions-GenericExtensions-SetPropertyValue-T-TValue-(T-System-Linq-Expressions-Expression-System-Func-T-TValue---TValue)-T 'Pact.Core.Extensions.GenericExtensions.SetPropertyValue&lt;T,TValue&gt;(T, System.Linq.Expressions.Expression&lt;System.Func&lt;T,TValue&gt;&gt;, TValue).T')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[TValue](#Pact-Core-Extensions-GenericExtensions-SetPropertyValue-T-TValue-(T-System-Linq-Expressions-Expression-System-Func-T-TValue---TValue)-TValue 'Pact.Core.Extensions.GenericExtensions.SetPropertyValue&lt;T,TValue&gt;(T, System.Linq.Expressions.Expression&lt;System.Func&lt;T,TValue&gt;&gt;, TValue).TValue')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Linq.Expressions.Expression-1 'System.Linq.Expressions.Expression`1')  
  
  
<a name='Pact-Core-Extensions-GenericExtensions-SetPropertyValue-T-TValue-(T-System-Linq-Expressions-Expression-System-Func-T-TValue---TValue)-value'></a>
`value` [TValue](#Pact-Core-Extensions-GenericExtensions-SetPropertyValue-T-TValue-(T-System-Linq-Expressions-Expression-System-Func-T-TValue---TValue)-TValue 'Pact.Core.Extensions.GenericExtensions.SetPropertyValue&lt;T,TValue&gt;(T, System.Linq.Expressions.Expression&lt;System.Func&lt;T,TValue&gt;&gt;, TValue).TValue')  
  
  
