#### [Pact.Impersonation](Pact-Impersonation-Index 'Pact.Impersonation-Index')
## Pact.Impersonation Namespace

| Classes | |
| :--- | :--- |
| [WindowsImpersonator](Pact-Impersonation-WindowsImpersonator 'Pact.Impersonation.WindowsImpersonator') | Windows-specific impersonation implementation<br/> |

| Interfaces | |
| :--- | :--- |
| [IImpersonator](Pact-Impersonation-IImpersonator 'Pact.Impersonation.IImpersonator') | Interface onto execution of an action in an impersonated context (typically file-system)<br/>Reason for this being here is so we could have separate libraries providing the actual implementation (e.g. for Windows and Linux etc.)<br/> |
