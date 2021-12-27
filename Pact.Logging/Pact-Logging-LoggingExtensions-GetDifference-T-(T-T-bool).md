#### [Pact.Logging](Pact-Logging-Index 'Pact.Logging-Index')
### [Pact.Logging](Pact-Logging 'Pact.Logging').[LoggingExtensions](Pact-Logging-LoggingExtensions 'Pact.Logging.LoggingExtensions')
## LoggingExtensions.GetDifference&lt;T&gt;(T, T, bool) Method
Retrieves a dictionary of all properties between the two objects and, where values differ, introduces a prefixed key for the original value  
```csharp
public static System.Collections.Generic.Dictionary<string,object> GetDifference<T>(this T amended, T original, bool filtered=true);
```
#### Type parameters
<a name='Pact-Logging-LoggingExtensions-GetDifference-T-(T-T-bool)-T'></a>
`T`  
  
#### Parameters
<a name='Pact-Logging-LoggingExtensions-GetDifference-T-(T-T-bool)-amended'></a>
`amended` [T](Pact-Logging-LoggingExtensions-GetDifference-T-(T-T-bool)#Pact-Logging-LoggingExtensions-GetDifference-T-(T-T-bool)-T 'Pact.Logging.LoggingExtensions.GetDifference&lt;T&gt;(T, T, bool).T')  
  
<a name='Pact-Logging-LoggingExtensions-GetDifference-T-(T-T-bool)-original'></a>
`original` [T](Pact-Logging-LoggingExtensions-GetDifference-T-(T-T-bool)#Pact-Logging-LoggingExtensions-GetDifference-T-(T-T-bool)-T 'Pact.Logging.LoggingExtensions.GetDifference&lt;T&gt;(T, T, bool).T')  
  
<a name='Pact-Logging-LoggingExtensions-GetDifference-T-(T-T-bool)-filtered'></a>
`filtered` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
By default, this is true, and removes any properties including "password" or "token" in their names
  
#### Returns
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')  
