#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[HttpContextExtensions](Pact-Core-Extensions-HttpContextExtensions 'Pact.Core.Extensions.HttpContextExtensions')
## HttpContextExtensions.IsSafe(Microsoft.AspNetCore.Http.HttpContext, string[]) Method
Compares the remote IP of the context to a provided set of "Safe" IPs  
```csharp
public static bool IsSafe(this Microsoft.AspNetCore.Http.HttpContext context, params string[] safeIps);
```
#### Parameters
<a name='Pact-Core-Extensions-HttpContextExtensions-IsSafe(Microsoft-AspNetCore-Http-HttpContext-string--)-context'></a>
`context` [Microsoft.AspNetCore.Http.HttpContext](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.AspNetCore.Http.HttpContext 'Microsoft.AspNetCore.Http.HttpContext')  
  
  
<a name='Pact-Core-Extensions-HttpContextExtensions-IsSafe(Microsoft-AspNetCore-Http-HttpContext-string--)-safeIps'></a>
`safeIps` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
