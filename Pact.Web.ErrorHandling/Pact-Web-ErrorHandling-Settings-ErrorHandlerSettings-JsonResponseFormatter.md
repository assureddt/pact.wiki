#### [Pact.Web.ErrorHandling](Pact-Web-ErrorHandling-Index 'Pact.Web.ErrorHandling-Index')
### [Pact.Web.ErrorHandling.Settings](Pact-Web-ErrorHandling-Settings 'Pact.Web.ErrorHandling.Settings').[ErrorHandlerSettings](Pact-Web-ErrorHandling-Settings-ErrorHandlerSettings 'Pact.Web.ErrorHandling.Settings.ErrorHandlerSettings')
## ErrorHandlerSettings.JsonResponseFormatter Property
Determines the response body returned for Json responses  
```csharp
public System.Func<Pact.Web.ErrorHandling.Interfaces.IErrorDetails,object> JsonResponseFormatter { get; set; }
```
#### Property Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Pact.Web.ErrorHandling.Interfaces.IErrorDetails](https://docs.microsoft.com/en-us/dotnet/api/Pact.Web.ErrorHandling.Interfaces.IErrorDetails 'Pact.Web.ErrorHandling.Interfaces.IErrorDetails')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
### Example
JsonResponseFormatter = model => new {result = "ERROR", message = model.Details, code = model.Code};  
