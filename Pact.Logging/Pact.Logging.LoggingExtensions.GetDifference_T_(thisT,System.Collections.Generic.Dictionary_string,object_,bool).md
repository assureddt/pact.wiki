#### [Pact.Logging](Pact.Logging-Index.md 'Pact.Logging-Index')
### [Pact.Logging](Pact.Logging.md 'Pact.Logging').[LoggingExtensions](Pact.Logging.LoggingExtensions.md 'Pact.Logging.LoggingExtensions')

## LoggingExtensions.GetDifference<T>(this T, Dictionary<string,object>, bool) Method

Retrieves a dictionary of all properties between the object & original property dictionary and, where values differ

```csharp
public static System.Collections.Generic.Dictionary<string,Pact.Logging.ObjectChange> GetDifference<T>(this T amended, System.Collections.Generic.Dictionary<string,object> originalProps, bool filtered=true);
```
#### Type parameters

<a name='Pact.Logging.LoggingExtensions.GetDifference_T_(thisT,System.Collections.Generic.Dictionary_string,object_,bool).T'></a>

`T`
#### Parameters

<a name='Pact.Logging.LoggingExtensions.GetDifference_T_(thisT,System.Collections.Generic.Dictionary_string,object_,bool).amended'></a>

`amended` [T](Pact.Logging.LoggingExtensions.GetDifference_T_(thisT,System.Collections.Generic.Dictionary_string,object_,bool).md#Pact.Logging.LoggingExtensions.GetDifference_T_(thisT,System.Collections.Generic.Dictionary_string,object_,bool).T 'Pact.Logging.LoggingExtensions.GetDifference<T>(this T, System.Collections.Generic.Dictionary<string,object>, bool).T')

<a name='Pact.Logging.LoggingExtensions.GetDifference_T_(thisT,System.Collections.Generic.Dictionary_string,object_,bool).originalProps'></a>

`originalProps` [System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')

<a name='Pact.Logging.LoggingExtensions.GetDifference_T_(thisT,System.Collections.Generic.Dictionary_string,object_,bool).filtered'></a>

`filtered` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

By default, this is true, and removes any properties including "password" or "token" in their names

#### Returns
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[Pact.Logging.ObjectChange](https://docs.microsoft.com/en-us/dotnet/api/Pact.Logging.ObjectChange 'Pact.Logging.ObjectChange')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')