#### [Pact.Impersonation](Pact.Impersonation-Index.md 'Pact.Impersonation-Index')
### [Pact.Impersonation](Pact.Impersonation.md 'Pact.Impersonation').[IImpersonator](Pact.Impersonation.IImpersonator.md 'Pact.Impersonation.IImpersonator')

## IImpersonator.ExecuteAsync(ImpersonationSettings, Func<Task>) Method

Executes the provided action within the impersonated context

```csharp
System.Threading.Tasks.Task ExecuteAsync(Pact.Impersonation.ImpersonationSettings settings, System.Func<System.Threading.Tasks.Task> func);
```
#### Parameters

<a name='Pact.Impersonation.IImpersonator.ExecuteAsync(Pact.Impersonation.ImpersonationSettings,System.Func_System.Threading.Tasks.Task_).settings'></a>

`settings` [Pact.Impersonation.ImpersonationSettings](https://docs.microsoft.com/en-us/dotnet/api/Pact.Impersonation.ImpersonationSettings 'Pact.Impersonation.ImpersonationSettings')

Passed on a per-action basis as it's not improbable you may need to impersonate with different credentials

<a name='Pact.Impersonation.IImpersonator.ExecuteAsync(Pact.Impersonation.ImpersonationSettings,System.Func_System.Threading.Tasks.Task_).func'></a>

`func` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')

The function to execute

#### Returns
[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')