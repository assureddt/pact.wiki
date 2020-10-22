#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[StringExtensions](Pact-Core-Extensions-StringExtensions 'Pact.Core.Extensions.StringExtensions')
## StringExtensions.GetLines(string, int, int) Method
Simplifies a big string into a series of lines of maximum specified length, with ellipsis applied at the end of the overall max length (breaks and reassembles on whitespace characters)  
```csharp
public static string[] GetLines(this string value, int wrapAt, int maxLength=250);
```
#### Parameters
<a name='Pact-Core-Extensions-StringExtensions-GetLines(string-int-int)-value'></a>
`value` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The full string  
  
<a name='Pact-Core-Extensions-StringExtensions-GetLines(string-int-int)-wrapAt'></a>
`wrapAt` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Maximum length of each line  
  
<a name='Pact-Core-Extensions-StringExtensions-GetLines(string-int-int)-maxLength'></a>
`maxLength` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Capped overall length of the string (excess results in ellipsis)  
  
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
