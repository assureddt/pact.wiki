<a name='assembly'></a>
# Pact.Impersonation

## Contents

- [IImpersonator](#T-Pact-Impersonation-IImpersonator 'Pact.Impersonation.IImpersonator')
  - [ExecuteAction(settings,action)](#M-Pact-Impersonation-IImpersonator-ExecuteAction-Pact-Impersonation-ImpersonationSettings,System-Action- 'Pact.Impersonation.IImpersonator.ExecuteAction(Pact.Impersonation.ImpersonationSettings,System.Action)')
- [WindowsImpersonator](#T-Pact-Impersonation-WindowsImpersonator 'Pact.Impersonation.WindowsImpersonator')

<a name='T-Pact-Impersonation-IImpersonator'></a>
## IImpersonator `type`

##### Namespace

Pact.Impersonation

##### Summary

Interface onto execution of an action in an impersonated context (typically file-system)
Reason for this being here is so we could have separate libraries providing the actual implementation (e.g. for Windows and Linux etc.)

<a name='M-Pact-Impersonation-IImpersonator-ExecuteAction-Pact-Impersonation-ImpersonationSettings,System-Action-'></a>
### ExecuteAction(settings,action) `method`

##### Summary

Executes the provided action within the impersonated context

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| settings | [Pact.Impersonation.ImpersonationSettings](#T-Pact-Impersonation-ImpersonationSettings 'Pact.Impersonation.ImpersonationSettings') | Passed on a per-action basis as it's not improbable you may need to impersonate with different credentials |
| action | [System.Action](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action') | The action to execute |

<a name='T-Pact-Impersonation-WindowsImpersonator'></a>
## WindowsImpersonator `type`

##### Namespace

Pact.Impersonation

##### Summary

*Inherit from parent.*

##### Summary

Windows-specific impersonation implementation
Jonny: Was going to try and make this so we can support async.
https://github.com/dotnet/runtime/issues/24009
This can't be done until the above ticket has been implement in .net 5.0 (or whatever its going to be called)
