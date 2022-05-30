#### [Pact.Logging](Pact.Logging-Index.md 'Pact.Logging-Index')
### [Pact.Logging](Pact.Logging.md 'Pact.Logging').[LoggingExtensions](Pact.Logging.LoggingExtensions.md 'Pact.Logging.LoggingExtensions')

## LoggingExtensions.GetLogPropertyDictionary(this object, bool) Method

Retrieves a dictionary of the values of all public properties we may want to log from an object

```csharp
public static System.Collections.Generic.Dictionary<string,object> GetLogPropertyDictionary(this object obj, bool filtered=true);
```
#### Parameters

<a name='Pact.Logging.LoggingExtensions.GetLogPropertyDictionary(thisobject,bool).obj'></a>

`obj` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')

<a name='Pact.Logging.LoggingExtensions.GetLogPropertyDictionary(thisobject,bool).filtered'></a>

`filtered` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

By default, this is true, and removes any properties including "password" or "token" in their names

#### Returns
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')