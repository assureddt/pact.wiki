#### [Pact.Impersonation](./Index.md 'Index')
### [Pact.Impersonation](./Pact-Impersonation.md 'Pact.Impersonation')
## IImpersonator Interface
Interface onto execution of an action in an impersonated context (typically file-system)  
Reason for this being here is so we could have separate libraries providing the actual implementation (e.g. for Windows and Linux etc.)  
```csharp
public interface IImpersonator
```
Derived  
&#8627; [WindowsImpersonator](./WindowsImpersonator.md 'Pact.Impersonation.WindowsImpersonator')  
### Methods
- [ExecuteAction(Pact.Impersonation.ImpersonationSettings, System.Action)](./IImpersonator-ExecuteAction(ImpersonationSettings-Action).md 'Pact.Impersonation.IImpersonator.ExecuteAction(Pact.Impersonation.ImpersonationSettings, System.Action)')
