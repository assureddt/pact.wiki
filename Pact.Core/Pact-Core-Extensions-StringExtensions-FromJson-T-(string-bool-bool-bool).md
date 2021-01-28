#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[StringExtensions](Pact-Core-Extensions-StringExtensions 'Pact.Core.Extensions.StringExtensions')
## StringExtensions.FromJson&lt;T&gt;(string, bool, bool, bool) Method
Converts a Json string to its representative object of the defined type  
```csharp
public static T FromJson<T>(this string value, bool relaxedArrayEnclosure=false, bool caseInsensitive=true, bool ignoreNull=false);
```
#### Type parameters
<a name='Pact-Core-Extensions-StringExtensions-FromJson-T-(string-bool-bool-bool)-T'></a>
`T`  
  
  
#### Parameters
<a name='Pact-Core-Extensions-StringExtensions-FromJson-T-(string-bool-bool-bool)-value'></a>
`value` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
<a name='Pact-Core-Extensions-StringExtensions-FromJson-T-(string-bool-bool-bool)-relaxedArrayEnclosure'></a>
`relaxedArrayEnclosure` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
If true, isn't picky about square brackets wrapping a comma-separated list of objects  
  
<a name='Pact-Core-Extensions-StringExtensions-FromJson-T-(string-bool-bool-bool)-caseInsensitive'></a>
`caseInsensitive` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Ignore character casing of property names (ignored by Newtonsoft - always insensitive)  
  
<a name='Pact-Core-Extensions-StringExtensions-FromJson-T-(string-bool-bool-bool)-ignoreNull'></a>
`ignoreNull` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Ignore null values  
  
#### Returns
[T](#Pact-Core-Extensions-StringExtensions-FromJson-T-(string-bool-bool-bool)-T 'Pact.Core.Extensions.StringExtensions.FromJson&lt;T&gt;(string, bool, bool, bool).T')  
  
### Remarks
Internally, this uses either Newtonsoft or System.Text.Json, depending on [Serializer](Pact-Core-JsonSerialization-Serializer 'Pact.Core.JsonSerialization.Serializer'). Defaults to STJ.  
