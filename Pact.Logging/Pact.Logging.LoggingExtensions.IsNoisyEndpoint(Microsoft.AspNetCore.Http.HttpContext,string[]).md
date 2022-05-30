#### [Pact.Logging](Pact.Logging-Index.md 'Pact.Logging-Index')
### [Pact.Logging](Pact.Logging.md 'Pact.Logging').[LoggingExtensions](Pact.Logging.LoggingExtensions.md 'Pact.Logging.LoggingExtensions')

## LoggingExtensions.IsNoisyEndpoint(HttpContext, string[]) Method

Checks if the endpoint matches any of the provided patterns

```csharp
private static bool IsNoisyEndpoint(Microsoft.AspNetCore.Http.HttpContext ctx, string[] patterns);
```
#### Parameters

<a name='Pact.Logging.LoggingExtensions.IsNoisyEndpoint(Microsoft.AspNetCore.Http.HttpContext,string[]).ctx'></a>

`ctx` [Microsoft.AspNetCore.Http.HttpContext](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Http.HttpContext 'Microsoft.AspNetCore.Http.HttpContext')

<a name='Pact.Logging.LoggingExtensions.IsNoisyEndpoint(Microsoft.AspNetCore.Http.HttpContext,string[]).patterns'></a>

`patterns` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')