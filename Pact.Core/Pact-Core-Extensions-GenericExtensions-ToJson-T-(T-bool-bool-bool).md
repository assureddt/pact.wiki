#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[GenericExtensions](Pact-Core-Extensions-GenericExtensions 'Pact.Core.Extensions.GenericExtensions')
## GenericExtensions.ToJson&lt;T&gt;(T, bool, bool, bool) Method
Returns a Json formatted string representation of the object  
```csharp
public static string ToJson<T>(this T obj, bool indent=false, bool ignoreNull=false, bool stringEscape=true);
```
#### Type parameters
<a name='Pact-Core-Extensions-GenericExtensions-ToJson-T-(T-bool-bool-bool)-T'></a>
`T`  
  
  
#### Parameters
<a name='Pact-Core-Extensions-GenericExtensions-ToJson-T-(T-bool-bool-bool)-obj'></a>
`obj` [T](#Pact-Core-Extensions-GenericExtensions-ToJson-T-(T-bool-bool-bool)-T 'Pact.Core.Extensions.GenericExtensions.ToJson&lt;T&gt;(T, bool, bool, bool).T')  
  
  
<a name='Pact-Core-Extensions-GenericExtensions-ToJson-T-(T-bool-bool-bool)-indent'></a>
`indent` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Prettify the output  
  
<a name='Pact-Core-Extensions-GenericExtensions-ToJson-T-(T-bool-bool-bool)-ignoreNull'></a>
`ignoreNull` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
If true, properties with null values will be omitted from the output  
  
<a name='Pact-Core-Extensions-GenericExtensions-ToJson-T-(T-bool-bool-bool)-stringEscape'></a>
`stringEscape` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
If true, HTML content is escaped  
  
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
