#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[ComparableExtensions](Pact-Core-Extensions-ComparableExtensions 'Pact.Core.Extensions.ComparableExtensions')
## ComparableExtensions.IsInRange&lt;T&gt;(T, T, T, Pact.Core.Extensions.ComparableExtensions.RangeExtremityInclusion) Method
Determines if a value falls in a defined range based on inclusivity criteria  
```csharp
public static bool IsInRange<T>(this T value, T lower, T upper, Pact.Core.Extensions.ComparableExtensions.RangeExtremityInclusion comparison=Pact.Core.Extensions.ComparableExtensions.RangeExtremityInclusion.Inclusive)
    where T : System.IComparable;
```
#### Type parameters
<a name='Pact-Core-Extensions-ComparableExtensions-IsInRange-T-(T-T-T-Pact-Core-Extensions-ComparableExtensions-RangeExtremityInclusion)-T'></a>
`T`  
  

Constraints [System.IComparable](https://docs.microsoft.com/en-us/dotnet/api/System.IComparable 'System.IComparable')  
  
#### Parameters
<a name='Pact-Core-Extensions-ComparableExtensions-IsInRange-T-(T-T-T-Pact-Core-Extensions-ComparableExtensions-RangeExtremityInclusion)-value'></a>
`value` [T](#Pact-Core-Extensions-ComparableExtensions-IsInRange-T-(T-T-T-Pact-Core-Extensions-ComparableExtensions-RangeExtremityInclusion)-T 'Pact.Core.Extensions.ComparableExtensions.IsInRange&lt;T&gt;(T, T, T, Pact.Core.Extensions.ComparableExtensions.RangeExtremityInclusion).T')  
The value to be checked  
  
<a name='Pact-Core-Extensions-ComparableExtensions-IsInRange-T-(T-T-T-Pact-Core-Extensions-ComparableExtensions-RangeExtremityInclusion)-lower'></a>
`lower` [T](#Pact-Core-Extensions-ComparableExtensions-IsInRange-T-(T-T-T-Pact-Core-Extensions-ComparableExtensions-RangeExtremityInclusion)-T 'Pact.Core.Extensions.ComparableExtensions.IsInRange&lt;T&gt;(T, T, T, Pact.Core.Extensions.ComparableExtensions.RangeExtremityInclusion).T')  
The lower extent of the range  
  
<a name='Pact-Core-Extensions-ComparableExtensions-IsInRange-T-(T-T-T-Pact-Core-Extensions-ComparableExtensions-RangeExtremityInclusion)-upper'></a>
`upper` [T](#Pact-Core-Extensions-ComparableExtensions-IsInRange-T-(T-T-T-Pact-Core-Extensions-ComparableExtensions-RangeExtremityInclusion)-T 'Pact.Core.Extensions.ComparableExtensions.IsInRange&lt;T&gt;(T, T, T, Pact.Core.Extensions.ComparableExtensions.RangeExtremityInclusion).T')  
The upper extent of the range  
  
<a name='Pact-Core-Extensions-ComparableExtensions-IsInRange-T-(T-T-T-Pact-Core-Extensions-ComparableExtensions-RangeExtremityInclusion)-comparison'></a>
`comparison` [Pact.Core.Extensions.ComparableExtensions.RangeExtremityInclusion](https://docs.microsoft.com/en-us/dotnet/api/Pact.Core.Extensions.ComparableExtensions.RangeExtremityInclusion 'Pact.Core.Extensions.ComparableExtensions.RangeExtremityInclusion')  
  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
