#### [Pact.Logging](Pact.Logging-Index.md 'Pact.Logging-Index')
### [Pact.Logging](Pact.Logging.md 'Pact.Logging').[LoggingExtensions](Pact.Logging.LoggingExtensions.md 'Pact.Logging.LoggingExtensions')

## LoggingExtensions.GetDifference(this Dictionary<string,object>, Dictionary<string,object>) Method

Retrieves a dictionary of all properties between the two dictionaries and, where values differ

```csharp
public static System.Collections.Generic.Dictionary<string,Pact.Logging.ObjectChange> GetDifference(this System.Collections.Generic.Dictionary<string,object> amendedProps, System.Collections.Generic.Dictionary<string,object> originalProps);
```
#### Parameters

<a name='Pact.Logging.LoggingExtensions.GetDifference(thisSystem.Collections.Generic.Dictionary_string,object_,System.Collections.Generic.Dictionary_string,object_).amendedProps'></a>

`amendedProps` [System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')

<a name='Pact.Logging.LoggingExtensions.GetDifference(thisSystem.Collections.Generic.Dictionary_string,object_,System.Collections.Generic.Dictionary_string,object_).originalProps'></a>

`originalProps` [System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')

Accepts null if no original state exists

#### Returns
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[Pact.Logging.ObjectChange](https://docs.microsoft.com/en-us/dotnet/api/Pact.Logging.ObjectChange 'Pact.Logging.ObjectChange')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')