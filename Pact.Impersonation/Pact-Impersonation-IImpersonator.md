#### [Pact.Impersonation](Pact-Impersonation-Index 'Pact.Impersonation-Index')
### [Pact.Impersonation](Pact-Impersonation 'Pact.Impersonation')
## IImpersonator Interface
Interface onto execution of an action in an impersonated context (typically file-system)  
Reason for this being here is so we could have separate libraries providing the actual implementation (e.g. for Windows and Linux etc.)  
```csharp
public interface IImpersonator
```
Derived  
&#8627; [WindowsImpersonator](Pact-Impersonation-WindowsImpersonator 'Pact.Impersonation.WindowsImpersonator')  
### Methods
- [ExecuteAction(Pact.Impersonation.ImpersonationSettings, System.Action)](Pact-Impersonation-IImpersonator-ExecuteAction(Pact-Impersonation-ImpersonationSettings-System-Action) 'Pact.Impersonation.IImpersonator.ExecuteAction(Pact.Impersonation.ImpersonationSettings, System.Action)')
