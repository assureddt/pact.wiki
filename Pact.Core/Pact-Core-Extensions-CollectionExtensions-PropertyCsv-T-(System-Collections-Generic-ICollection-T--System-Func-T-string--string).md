#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[CollectionExtensions](Pact-Core-Extensions-CollectionExtensions 'Pact.Core.Extensions.CollectionExtensions')
## CollectionExtensions.PropertyCsv&lt;T&gt;(System.Collections.Generic.ICollection&lt;T&gt;, System.Func&lt;T,string&gt;, string) Method
Abbreviation for a quick CSV from a specified property in a collection  
```csharp
public static string PropertyCsv<T>(this System.Collections.Generic.ICollection<T> @this, System.Func<T,string> propSelector, string separator=";");
```
#### Type parameters
<a name='Pact-Core-Extensions-CollectionExtensions-PropertyCsv-T-(System-Collections-Generic-ICollection-T--System-Func-T-string--string)-T'></a>
`T`  
  
  
#### Parameters
<a name='Pact-Core-Extensions-CollectionExtensions-PropertyCsv-T-(System-Collections-Generic-ICollection-T--System-Func-T-string--string)-this'></a>
`this` [System.Collections.Generic.ICollection&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1')[T](#Pact-Core-Extensions-CollectionExtensions-PropertyCsv-T-(System-Collections-Generic-ICollection-T--System-Func-T-string--string)-T 'Pact.Core.Extensions.CollectionExtensions.PropertyCsv&lt;T&gt;(System.Collections.Generic.ICollection&lt;T&gt;, System.Func&lt;T,string&gt;, string).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1')  
The collection to use  
  
<a name='Pact-Core-Extensions-CollectionExtensions-PropertyCsv-T-(System-Collections-Generic-ICollection-T--System-Func-T-string--string)-propSelector'></a>
`propSelector` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[T](#Pact-Core-Extensions-CollectionExtensions-PropertyCsv-T-(System-Collections-Generic-ICollection-T--System-Func-T-string--string)-T 'Pact.Core.Extensions.CollectionExtensions.PropertyCsv&lt;T&gt;(System.Collections.Generic.ICollection&lt;T&gt;, System.Func&lt;T,string&gt;, string).T')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
A selector function for the property to include, returning a string  
  
<a name='Pact-Core-Extensions-CollectionExtensions-PropertyCsv-T-(System-Collections-Generic-ICollection-T--System-Func-T-string--string)-separator'></a>
`separator` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The separator string to use  
  
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
