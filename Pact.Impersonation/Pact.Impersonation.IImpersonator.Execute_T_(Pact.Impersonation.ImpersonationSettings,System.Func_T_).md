#### [Pact.Impersonation](Pact.Impersonation-Index.md 'Pact.Impersonation-Index')
### [Pact.Impersonation](Pact.Impersonation.md 'Pact.Impersonation').[IImpersonator](Pact.Impersonation.IImpersonator.md 'Pact.Impersonation.IImpersonator')

## IImpersonator.Execute<T>(ImpersonationSettings, Func<T>) Method

Executes the provided action within the impersonated context

```csharp
T Execute<T>(Pact.Impersonation.ImpersonationSettings settings, System.Func<T> func);
```
#### Type parameters

<a name='Pact.Impersonation.IImpersonator.Execute_T_(Pact.Impersonation.ImpersonationSettings,System.Func_T_).T'></a>

`T`
#### Parameters

<a name='Pact.Impersonation.IImpersonator.Execute_T_(Pact.Impersonation.ImpersonationSettings,System.Func_T_).settings'></a>

`settings` [Pact.Impersonation.ImpersonationSettings](https://docs.microsoft.com/en-us/dotnet/api/Pact.Impersonation.ImpersonationSettings 'Pact.Impersonation.ImpersonationSettings')

Passed on a per-action basis as it's not improbable you may need to impersonate with different credentials

<a name='Pact.Impersonation.IImpersonator.Execute_T_(Pact.Impersonation.ImpersonationSettings,System.Func_T_).func'></a>

`func` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')[T](Pact.Impersonation.IImpersonator.Execute_T_(Pact.Impersonation.ImpersonationSettings,System.Func_T_).md#Pact.Impersonation.IImpersonator.Execute_T_(Pact.Impersonation.ImpersonationSettings,System.Func_T_).T 'Pact.Impersonation.IImpersonator.Execute<T>(Pact.Impersonation.ImpersonationSettings, System.Func<T>).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')

The function to execute

#### Returns
[T](Pact.Impersonation.IImpersonator.Execute_T_(Pact.Impersonation.ImpersonationSettings,System.Func_T_).md#Pact.Impersonation.IImpersonator.Execute_T_(Pact.Impersonation.ImpersonationSettings,System.Func_T_).T 'Pact.Impersonation.IImpersonator.Execute<T>(Pact.Impersonation.ImpersonationSettings, System.Func<T>).T')