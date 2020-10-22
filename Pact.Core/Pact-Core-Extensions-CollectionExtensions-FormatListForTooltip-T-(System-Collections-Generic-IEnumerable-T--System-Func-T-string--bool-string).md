#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[CollectionExtensions](Pact-Core-Extensions-CollectionExtensions 'Pact.Core.Extensions.CollectionExtensions')
## CollectionExtensions.FormatListForTooltip&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Func&lt;T,string&gt;, bool, string) Method
Formats an unordered HTML list for the designated property in a collection  
```csharp
public static string FormatListForTooltip<T>(this System.Collections.Generic.IEnumerable<T> @this, System.Func<T,string> propSelector, bool preventWrap=true, string listClass=null);
```
#### Type parameters
<a name='Pact-Core-Extensions-CollectionExtensions-FormatListForTooltip-T-(System-Collections-Generic-IEnumerable-T--System-Func-T-string--bool-string)-T'></a>
`T`  
  
  
#### Parameters
<a name='Pact-Core-Extensions-CollectionExtensions-FormatListForTooltip-T-(System-Collections-Generic-IEnumerable-T--System-Func-T-string--bool-string)-this'></a>
`this` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](#Pact-Core-Extensions-CollectionExtensions-FormatListForTooltip-T-(System-Collections-Generic-IEnumerable-T--System-Func-T-string--bool-string)-T 'Pact.Core.Extensions.CollectionExtensions.FormatListForTooltip&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Func&lt;T,string&gt;, bool, string).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The collection to extract the list from  
  
<a name='Pact-Core-Extensions-CollectionExtensions-FormatListForTooltip-T-(System-Collections-Generic-IEnumerable-T--System-Func-T-string--bool-string)-propSelector'></a>
`propSelector` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[T](#Pact-Core-Extensions-CollectionExtensions-FormatListForTooltip-T-(System-Collections-Generic-IEnumerable-T--System-Func-T-string--bool-string)-T 'Pact.Core.Extensions.CollectionExtensions.FormatListForTooltip&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Func&lt;T,string&gt;, bool, string).T')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
A selector function for the property to display  
  
<a name='Pact-Core-Extensions-CollectionExtensions-FormatListForTooltip-T-(System-Collections-Generic-IEnumerable-T--System-Func-T-string--bool-string)-preventWrap'></a>
`preventWrap` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Introduces non-breaking spaces to the items  
  
<a name='Pact-Core-Extensions-CollectionExtensions-FormatListForTooltip-T-(System-Collections-Generic-IEnumerable-T--System-Func-T-string--bool-string)-listClass'></a>
`listClass` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
An optional CSS class to apply to the unordered list element  
  
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The raw HTML string  
