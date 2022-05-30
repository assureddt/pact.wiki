#### [Pact.Logging](Pact.Logging-Index.md 'Pact.Logging-Index')
### [Pact.Logging](Pact.Logging.md 'Pact.Logging').[LoggingExtensions](Pact.Logging.LoggingExtensions.md 'Pact.Logging.LoggingExtensions')

## LoggingExtensions.WithPactDefaults(this RequestLoggingOptions, string[]) Method

Configures log enrichment with noise reduction for specified endpoints

```csharp
public static void WithPactDefaults(this Serilog.AspNetCore.RequestLoggingOptions opts, string[] noisyEndpointPatterns=null);
```
#### Parameters

<a name='Pact.Logging.LoggingExtensions.WithPactDefaults(thisSerilog.AspNetCore.RequestLoggingOptions,string[]).opts'></a>

`opts` [Serilog.AspNetCore.RequestLoggingOptions](https://docs.microsoft.com/en-us/dotnet/api/Serilog.AspNetCore.RequestLoggingOptions 'Serilog.AspNetCore.RequestLoggingOptions')

<a name='Pact.Logging.LoggingExtensions.WithPactDefaults(thisSerilog.AspNetCore.RequestLoggingOptions,string[]).noisyEndpointPatterns'></a>

`noisyEndpointPatterns` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')