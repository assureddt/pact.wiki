#### [Pact.Impersonation](Pact.Impersonation-Index.md 'Pact.Impersonation-Index')
### [Pact.Impersonation](Pact.Impersonation.md 'Pact.Impersonation').[WindowsImpersonator](Pact.Impersonation.WindowsImpersonator.md 'Pact.Impersonation.WindowsImpersonator')

## WindowsImpersonator.ExecuteAsync(ImpersonationSettings, Func<Task>) Method

Executes the provided action within the impersonated context

```csharp
public System.Threading.Tasks.Task ExecuteAsync(Pact.Impersonation.ImpersonationSettings settings, System.Func<System.Threading.Tasks.Task> func);
```
#### Parameters

<a name='Pact.Impersonation.WindowsImpersonator.ExecuteAsync(Pact.Impersonation.ImpersonationSettings,System.Func_System.Threading.Tasks.Task_).settings'></a>

`settings` [Pact.Impersonation.ImpersonationSettings](https://docs.microsoft.com/en-us/dotnet/api/Pact.Impersonation.ImpersonationSettings 'Pact.Impersonation.ImpersonationSettings')

Passed on a per-action basis as it's not improbable you may need to impersonate with different credentials

<a name='Pact.Impersonation.WindowsImpersonator.ExecuteAsync(Pact.Impersonation.ImpersonationSettings,System.Func_System.Threading.Tasks.Task_).func'></a>

`func` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')

The function to execute

Implements [ExecuteAsync(ImpersonationSettings, Func&lt;Task&gt;)](Pact.Impersonation.IImpersonator.ExecuteAsync(Pact.Impersonation.ImpersonationSettings,System.Func_System.Threading.Tasks.Task_).md 'Pact.Impersonation.IImpersonator.ExecuteAsync(Pact.Impersonation.ImpersonationSettings, System.Func<System.Threading.Tasks.Task>)')

#### Returns
[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')