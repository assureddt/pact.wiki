#### [Pact.Logging](Pact-Logging-Index 'Pact.Logging-Index')
### [Pact.Logging](Pact-Logging 'Pact.Logging').[LoggingExtensions](Pact-Logging-LoggingExtensions 'Pact.Logging.LoggingExtensions')
## LoggingExtensions.UseSerilogRequestLoggingWithPactDefaults(Microsoft.AspNetCore.Builder.IApplicationBuilder, string[]) Method
Adds Serilog Request logging with some defaults and noise reduction for specified endpoints  
```csharp
public static Microsoft.AspNetCore.Builder.IApplicationBuilder UseSerilogRequestLoggingWithPactDefaults(this Microsoft.AspNetCore.Builder.IApplicationBuilder app, params string[] noisyEndpointPatterns);
```
#### Parameters
<a name='Pact-Logging-LoggingExtensions-UseSerilogRequestLoggingWithPactDefaults(Microsoft-AspNetCore-Builder-IApplicationBuilder-string--)-app'></a>
`app` [Microsoft.AspNetCore.Builder.IApplicationBuilder](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Builder.IApplicationBuilder 'Microsoft.AspNetCore.Builder.IApplicationBuilder')  
  
  
<a name='Pact-Logging-LoggingExtensions-UseSerilogRequestLoggingWithPactDefaults(Microsoft-AspNetCore-Builder-IApplicationBuilder-string--)-noisyEndpointPatterns'></a>
`noisyEndpointPatterns` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Any specific endpoint addresses to log at verbose level only  
  
#### Returns
[Microsoft.AspNetCore.Builder.IApplicationBuilder](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Builder.IApplicationBuilder 'Microsoft.AspNetCore.Builder.IApplicationBuilder')  
