#### [Pact.Impersonation](Pact-Impersonation-Index 'Pact.Impersonation-Index')
### [Pact.Impersonation](Pact-Impersonation 'Pact.Impersonation')
## WindowsImpersonator Class
Windows-specific impersonation implementation  
Jonny: Was going to try and make this so we can support async.  
https://github.com/dotnet/runtime/issues/24009  
This can't be done until the above ticket has been implement in .net 5.0 (or whatever its going to be called)  
```csharp
public class WindowsImpersonator :
Pact.Impersonation.IImpersonator
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; WindowsImpersonator  

Implements [IImpersonator](Pact-Impersonation-IImpersonator 'Pact.Impersonation.IImpersonator')  
### Methods
- [ExecuteAction(Pact.Impersonation.ImpersonationSettings, System.Action)](Pact-Impersonation-WindowsImpersonator-ExecuteAction(Pact-Impersonation-ImpersonationSettings-System-Action) 'Pact.Impersonation.WindowsImpersonator.ExecuteAction(Pact.Impersonation.ImpersonationSettings, System.Action)')
