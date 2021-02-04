#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[StringExtensions](Pact-Core-Extensions-StringExtensions 'Pact.Core.Extensions.StringExtensions')
## StringExtensions.ParseIntegerArray(string) Method
Convenience extension to get an array of integers from a comma/semi-colon delimited string  
```csharp
public static int[] ParseIntegerArray(this string value);
```
#### Parameters
<a name='Pact-Core-Extensions-StringExtensions-ParseIntegerArray(string)-value'></a>
`value` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The source string  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
An array of integers found, in the order they were parsed  
### Remarks
Will throw a format exception if any characters other than integers, whitespace or designated separators are parsed  
