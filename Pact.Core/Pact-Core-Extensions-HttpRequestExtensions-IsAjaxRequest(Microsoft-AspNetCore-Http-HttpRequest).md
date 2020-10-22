#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[HttpRequestExtensions](Pact-Core-Extensions-HttpRequestExtensions 'Pact.Core.Extensions.HttpRequestExtensions')
## HttpRequestExtensions.IsAjaxRequest(Microsoft.AspNetCore.Http.HttpRequest) Method
Determines whether the specified HTTP request is an AJAX request.  
```csharp
public static bool IsAjaxRequest(this Microsoft.AspNetCore.Http.HttpRequest request);
```
#### Parameters
<a name='Pact-Core-Extensions-HttpRequestExtensions-IsAjaxRequest(Microsoft-AspNetCore-Http-HttpRequest)-request'></a>
`request` [Microsoft.AspNetCore.Http.HttpRequest](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Http.HttpRequest 'Microsoft.AspNetCore.Http.HttpRequest')  
The HTTP request.  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the specified HTTP request is an AJAX request; otherwise, false.  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
The [request](#Pact-Core-Extensions-HttpRequestExtensions-IsAjaxRequest(Microsoft-AspNetCore-Http-HttpRequest)-request 'Pact.Core.Extensions.HttpRequestExtensions.IsAjaxRequest(Microsoft.AspNetCore.Http.HttpRequest).request') parameter is null (Nothing in Visual Basic).  
