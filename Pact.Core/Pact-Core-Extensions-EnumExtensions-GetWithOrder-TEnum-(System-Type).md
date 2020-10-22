#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[EnumExtensions](Pact-Core-Extensions-EnumExtensions 'Pact.Core.Extensions.EnumExtensions')
## EnumExtensions.GetWithOrder&lt;TEnum&gt;(System.Type) Method
Returns all the values in an enum as a collection, respecting the order attribute  
```csharp
public static System.Collections.Generic.IEnumerable<TEnum> GetWithOrder<TEnum>(this System.Type type)
    where TEnum : struct, System.IComparable, System.IFormattable, System.IConvertible;
```
#### Type parameters
<a name='Pact-Core-Extensions-EnumExtensions-GetWithOrder-TEnum-(System-Type)-TEnum'></a>
`TEnum`  
  

Constraints [System.IComparable](https://docs.microsoft.com/en-us/dotnet/api/System.IComparable 'System.IComparable'), [System.IFormattable](https://docs.microsoft.com/en-us/dotnet/api/System.IFormattable 'System.IFormattable'), [System.IConvertible](https://docs.microsoft.com/en-us/dotnet/api/System.IConvertible 'System.IConvertible')  
  
#### Parameters
<a name='Pact-Core-Extensions-EnumExtensions-GetWithOrder-TEnum-(System-Type)-type'></a>
`type` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')  
  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[TEnum](#Pact-Core-Extensions-EnumExtensions-GetWithOrder-TEnum-(System-Type)-TEnum 'Pact.Core.Extensions.EnumExtensions.GetWithOrder&lt;TEnum&gt;(System.Type).TEnum')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
  
