#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[StringExtensions](Pact-Core-Extensions-StringExtensions 'Pact.Core.Extensions.StringExtensions')
## StringExtensions.FromJson&lt;T&gt;(string, bool) Method
Converts a Json string to its representative object of the defined type  
```csharp
public static T FromJson<T>(this string value, bool relaxedArrayEnclosure=false);
```
#### Type parameters
<a name='Pact-Core-Extensions-StringExtensions-FromJson-T-(string-bool)-T'></a>
`T`  
  
  
#### Parameters
<a name='Pact-Core-Extensions-StringExtensions-FromJson-T-(string-bool)-value'></a>
`value` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
<a name='Pact-Core-Extensions-StringExtensions-FromJson-T-(string-bool)-relaxedArrayEnclosure'></a>
`relaxedArrayEnclosure` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
If true, isn't picky about square brackets wrapping a comma-separated list of objects  
  
#### Returns
[T](#Pact-Core-Extensions-StringExtensions-FromJson-T-(string-bool)-T 'Pact.Core.Extensions.StringExtensions.FromJson&lt;T&gt;(string, bool).T')  
  
