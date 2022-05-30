#### [Pact.Logging](Pact.Logging-Index.md 'Pact.Logging-Index')
### [Pact.Logging](Pact.Logging.md 'Pact.Logging').[LoggingExtensions](Pact.Logging.LoggingExtensions.md 'Pact.Logging.LoggingExtensions')

## LoggingExtensions.LogDifference<T>(this ILogger, LogLevel, Dictionary<string,object>, T, string, object[]) Method

Logs all properties on the objects and, where differences exist, denotes the original value with a prefixed key

```csharp
public static void LogDifference<T>(this Microsoft.Extensions.Logging.ILogger logger, Microsoft.Extensions.Logging.LogLevel level, System.Collections.Generic.Dictionary<string,object> original, T updated, string message, params object[] args);
```
#### Type parameters

<a name='Pact.Logging.LoggingExtensions.LogDifference_T_(thisMicrosoft.Extensions.Logging.ILogger,Microsoft.Extensions.Logging.LogLevel,System.Collections.Generic.Dictionary_string,object_,T,string,object[]).T'></a>

`T`
#### Parameters

<a name='Pact.Logging.LoggingExtensions.LogDifference_T_(thisMicrosoft.Extensions.Logging.ILogger,Microsoft.Extensions.Logging.LogLevel,System.Collections.Generic.Dictionary_string,object_,T,string,object[]).logger'></a>

`logger` [Microsoft.Extensions.Logging.ILogger](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Logging.ILogger 'Microsoft.Extensions.Logging.ILogger')

<a name='Pact.Logging.LoggingExtensions.LogDifference_T_(thisMicrosoft.Extensions.Logging.ILogger,Microsoft.Extensions.Logging.LogLevel,System.Collections.Generic.Dictionary_string,object_,T,string,object[]).level'></a>

`level` [Microsoft.Extensions.Logging.LogLevel](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Logging.LogLevel 'Microsoft.Extensions.Logging.LogLevel')

<a name='Pact.Logging.LoggingExtensions.LogDifference_T_(thisMicrosoft.Extensions.Logging.ILogger,Microsoft.Extensions.Logging.LogLevel,System.Collections.Generic.Dictionary_string,object_,T,string,object[]).original'></a>

`original` [System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')

<a name='Pact.Logging.LoggingExtensions.LogDifference_T_(thisMicrosoft.Extensions.Logging.ILogger,Microsoft.Extensions.Logging.LogLevel,System.Collections.Generic.Dictionary_string,object_,T,string,object[]).updated'></a>

`updated` [T](Pact.Logging.LoggingExtensions.LogDifference_T_(thisMicrosoft.Extensions.Logging.ILogger,Microsoft.Extensions.Logging.LogLevel,System.Collections.Generic.Dictionary_string,object_,T,string,object[]).md#Pact.Logging.LoggingExtensions.LogDifference_T_(thisMicrosoft.Extensions.Logging.ILogger,Microsoft.Extensions.Logging.LogLevel,System.Collections.Generic.Dictionary_string,object_,T,string,object[]).T 'Pact.Logging.LoggingExtensions.LogDifference<T>(this Microsoft.Extensions.Logging.ILogger, Microsoft.Extensions.Logging.LogLevel, System.Collections.Generic.Dictionary<string,object>, T, string, object[]).T')

<a name='Pact.Logging.LoggingExtensions.LogDifference_T_(thisMicrosoft.Extensions.Logging.ILogger,Microsoft.Extensions.Logging.LogLevel,System.Collections.Generic.Dictionary_string,object_,T,string,object[]).message'></a>

`message` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

<a name='Pact.Logging.LoggingExtensions.LogDifference_T_(thisMicrosoft.Extensions.Logging.ILogger,Microsoft.Extensions.Logging.LogLevel,System.Collections.Generic.Dictionary_string,object_,T,string,object[]).args'></a>

`args` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')