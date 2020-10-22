#### [Pact.Impersonation](./Index.md 'Index')
### [Pact.Impersonation](./Pact-Impersonation.md 'Pact.Impersonation')
## WindowsImpersonator Class
Windows-specific impersonation implementation  
Jonny: Was going to try and make this so we can support async.  
https://github.com/dotnet/runtime/issues/24009  
This can't be done until the above ticket has been implement in .net 5.0 (or whatever its going to be called)  
```csharp
public class WindowsImpersonator :
IImpersonator
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; WindowsImpersonator  

Implements [IImpersonator](./IImpersonator.md 'Pact.Impersonation.IImpersonator')  
