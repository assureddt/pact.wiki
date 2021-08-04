#### [Pact.Impersonation](Pact-Impersonation-Index 'Pact.Impersonation-Index')
### [Pact.Impersonation](Pact-Impersonation 'Pact.Impersonation').[IImpersonator](Pact-Impersonation-IImpersonator 'Pact.Impersonation.IImpersonator')
## IImpersonator.Execute(Pact.Impersonation.ImpersonationSettings, System.Action) Method
Executes the provided action within the impersonated context  
```csharp
void Execute(Pact.Impersonation.ImpersonationSettings settings, System.Action action);
```
#### Parameters
<a name='Pact-Impersonation-IImpersonator-Execute(Pact-Impersonation-ImpersonationSettings-System-Action)-settings'></a>
`settings` [Pact.Impersonation.ImpersonationSettings](https://docs.microsoft.com/en-us/dotnet/api/Pact.Impersonation.ImpersonationSettings 'Pact.Impersonation.ImpersonationSettings')  
Passed on a per-action basis as it's not improbable you may need to impersonate with different credentials  
  
<a name='Pact-Impersonation-IImpersonator-Execute(Pact-Impersonation-ImpersonationSettings-System-Action)-action'></a>
`action` [System.Action](https://docs.microsoft.com/en-us/dotnet/api/System.Action 'System.Action')  
The action to execute  
  
