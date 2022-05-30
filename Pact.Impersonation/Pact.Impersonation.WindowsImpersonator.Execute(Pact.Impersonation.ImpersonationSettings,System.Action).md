#### [Pact.Impersonation](Pact.Impersonation-Index.md 'Pact.Impersonation-Index')
### [Pact.Impersonation](Pact.Impersonation.md 'Pact.Impersonation').[WindowsImpersonator](Pact.Impersonation.WindowsImpersonator.md 'Pact.Impersonation.WindowsImpersonator')

## WindowsImpersonator.Execute(ImpersonationSettings, Action) Method

Executes the provided action within the impersonated context

```csharp
public void Execute(Pact.Impersonation.ImpersonationSettings settings, System.Action action);
```
#### Parameters

<a name='Pact.Impersonation.WindowsImpersonator.Execute(Pact.Impersonation.ImpersonationSettings,System.Action).settings'></a>

`settings` [Pact.Impersonation.ImpersonationSettings](https://docs.microsoft.com/en-us/dotnet/api/Pact.Impersonation.ImpersonationSettings 'Pact.Impersonation.ImpersonationSettings')

Passed on a per-action basis as it's not improbable you may need to impersonate with different credentials

<a name='Pact.Impersonation.WindowsImpersonator.Execute(Pact.Impersonation.ImpersonationSettings,System.Action).action'></a>

`action` [System.Action](https://docs.microsoft.com/en-us/dotnet/api/System.Action 'System.Action')

The action to execute

Implements [Execute(ImpersonationSettings, Action)](Pact.Impersonation.IImpersonator.Execute(Pact.Impersonation.ImpersonationSettings,System.Action).md 'Pact.Impersonation.IImpersonator.Execute(Pact.Impersonation.ImpersonationSettings, System.Action)')