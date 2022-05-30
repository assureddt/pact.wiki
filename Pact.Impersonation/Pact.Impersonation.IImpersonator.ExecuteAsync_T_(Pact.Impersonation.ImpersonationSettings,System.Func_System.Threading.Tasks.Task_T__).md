#### [Pact.Impersonation](Pact.Impersonation-Index.md 'Pact.Impersonation-Index')
### [Pact.Impersonation](Pact.Impersonation.md 'Pact.Impersonation').[IImpersonator](Pact.Impersonation.IImpersonator.md 'Pact.Impersonation.IImpersonator')

## IImpersonator.ExecuteAsync<T>(ImpersonationSettings, Func<Task<T>>) Method

Executes the provided action within the impersonated context

```csharp
System.Threading.Tasks.Task<T> ExecuteAsync<T>(Pact.Impersonation.ImpersonationSettings settings, System.Func<System.Threading.Tasks.Task<T>> func);
```
#### Type parameters

<a name='Pact.Impersonation.IImpersonator.ExecuteAsync_T_(Pact.Impersonation.ImpersonationSettings,System.Func_System.Threading.Tasks.Task_T__).T'></a>

`T`
#### Parameters

<a name='Pact.Impersonation.IImpersonator.ExecuteAsync_T_(Pact.Impersonation.ImpersonationSettings,System.Func_System.Threading.Tasks.Task_T__).settings'></a>

`settings` [Pact.Impersonation.ImpersonationSettings](https://docs.microsoft.com/en-us/dotnet/api/Pact.Impersonation.ImpersonationSettings 'Pact.Impersonation.ImpersonationSettings')

Passed on a per-action basis as it's not improbable you may need to impersonate with different credentials

<a name='Pact.Impersonation.IImpersonator.ExecuteAsync_T_(Pact.Impersonation.ImpersonationSettings,System.Func_System.Threading.Tasks.Task_T__).func'></a>

`func` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[T](Pact.Impersonation.IImpersonator.ExecuteAsync_T_(Pact.Impersonation.ImpersonationSettings,System.Func_System.Threading.Tasks.Task_T__).md#Pact.Impersonation.IImpersonator.ExecuteAsync_T_(Pact.Impersonation.ImpersonationSettings,System.Func_System.Threading.Tasks.Task_T__).T 'Pact.Impersonation.IImpersonator.ExecuteAsync<T>(Pact.Impersonation.ImpersonationSettings, System.Func<System.Threading.Tasks.Task<T>>).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')

The function to execute

#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[T](Pact.Impersonation.IImpersonator.ExecuteAsync_T_(Pact.Impersonation.ImpersonationSettings,System.Func_System.Threading.Tasks.Task_T__).md#Pact.Impersonation.IImpersonator.ExecuteAsync_T_(Pact.Impersonation.ImpersonationSettings,System.Func_System.Threading.Tasks.Task_T__).T 'Pact.Impersonation.IImpersonator.ExecuteAsync<T>(Pact.Impersonation.ImpersonationSettings, System.Func<System.Threading.Tasks.Task<T>>).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')