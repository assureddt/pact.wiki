#### [Pact.Logging](Pact.Logging-Index.md 'Pact.Logging-Index')
### [Pact.Logging](Pact.Logging.md 'Pact.Logging').[LoggingExtensions](Pact.Logging.LoggingExtensions.md 'Pact.Logging.LoggingExtensions')

## LoggingExtensions.GetDifference<T>(this T, T, bool) Method

Retrieves a dictionary of all properties between the two objects and, where values differ

```csharp
public static System.Collections.Generic.Dictionary<string,Pact.Logging.ObjectChange> GetDifference<T>(this T amended, T original, bool filtered=true);
```
#### Type parameters

<a name='Pact.Logging.LoggingExtensions.GetDifference_T_(thisT,T,bool).T'></a>

`T`
#### Parameters

<a name='Pact.Logging.LoggingExtensions.GetDifference_T_(thisT,T,bool).amended'></a>

`amended` [T](Pact.Logging.LoggingExtensions.GetDifference_T_(thisT,T,bool).md#Pact.Logging.LoggingExtensions.GetDifference_T_(thisT,T,bool).T 'Pact.Logging.LoggingExtensions.GetDifference<T>(this T, T, bool).T')

<a name='Pact.Logging.LoggingExtensions.GetDifference_T_(thisT,T,bool).original'></a>

`original` [T](Pact.Logging.LoggingExtensions.GetDifference_T_(thisT,T,bool).md#Pact.Logging.LoggingExtensions.GetDifference_T_(thisT,T,bool).T 'Pact.Logging.LoggingExtensions.GetDifference<T>(this T, T, bool).T')

<a name='Pact.Logging.LoggingExtensions.GetDifference_T_(thisT,T,bool).filtered'></a>

`filtered` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

By default, this is true, and removes any properties including "password" or "token" in their names

#### Returns
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[Pact.Logging.ObjectChange](https://docs.microsoft.com/en-us/dotnet/api/Pact.Logging.ObjectChange 'Pact.Logging.ObjectChange')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')