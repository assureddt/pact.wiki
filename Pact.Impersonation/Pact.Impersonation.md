#### [Pact.Impersonation](Pact.Impersonation-Index.md 'Pact.Impersonation-Index')

## Pact.Impersonation Namespace

| Classes | |
| :--- | :--- |
| [WindowsImpersonator](Pact.Impersonation.WindowsImpersonator.md 'Pact.Impersonation.WindowsImpersonator') | Windows-specific impersonation implementation |

| Interfaces | |
| :--- | :--- |
| [IImpersonator](Pact.Impersonation.IImpersonator.md 'Pact.Impersonation.IImpersonator') | Interface onto execution of an action in an impersonated context (typically file-system)<br/>Reason for this being here is so we could have separate libraries providing the actual implementation (e.g. for Windows and Linux etc.) |
