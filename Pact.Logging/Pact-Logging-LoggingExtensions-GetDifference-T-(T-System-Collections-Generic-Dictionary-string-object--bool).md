#### [Pact.Logging](Pact-Logging-Index 'Pact.Logging-Index')
### [Pact.Logging](Pact-Logging 'Pact.Logging').[LoggingExtensions](Pact-Logging-LoggingExtensions 'Pact.Logging.LoggingExtensions')
## LoggingExtensions.GetDifference&lt;T&gt;(T, Dictionary&lt;string,object&gt;, bool) Method
Retrieves a dictionary of all properties between the object & original property dictionary and, where values differ, introduces a prefixed key for the original value  
```csharp
public static System.Collections.Generic.Dictionary<string,object> GetDifference<T>(this T amended, System.Collections.Generic.Dictionary<string,object> originalProps, bool filtered=true);
```
#### Type parameters
<a name='Pact-Logging-LoggingExtensions-GetDifference-T-(T-System-Collections-Generic-Dictionary-string-object--bool)-T'></a>
`T`  
  
#### Parameters
<a name='Pact-Logging-LoggingExtensions-GetDifference-T-(T-System-Collections-Generic-Dictionary-string-object--bool)-amended'></a>
`amended` [T](Pact-Logging-LoggingExtensions-GetDifference-T-(T-System-Collections-Generic-Dictionary-string-object--bool)#Pact-Logging-LoggingExtensions-GetDifference-T-(T-System-Collections-Generic-Dictionary-string-object--bool)-T 'Pact.Logging.LoggingExtensions.GetDifference&lt;T&gt;(T, System.Collections.Generic.Dictionary&lt;string,object&gt;, bool).T')  
  
<a name='Pact-Logging-LoggingExtensions-GetDifference-T-(T-System-Collections-Generic-Dictionary-string-object--bool)-originalProps'></a>
`originalProps` [System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')  
  
<a name='Pact-Logging-LoggingExtensions-GetDifference-T-(T-System-Collections-Generic-Dictionary-string-object--bool)-filtered'></a>
`filtered` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
By default, this is true, and removes any properties including "password" or "token" in their names
  
#### Returns
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')  
