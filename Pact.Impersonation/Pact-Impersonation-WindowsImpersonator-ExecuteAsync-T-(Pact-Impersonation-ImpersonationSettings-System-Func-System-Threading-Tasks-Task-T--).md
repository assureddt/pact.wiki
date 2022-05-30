#### [Pact.Impersonation](Pact-Impersonation-Index 'Pact.Impersonation-Index')
### [Pact.Impersonation](Pact-Impersonation 'Pact.Impersonation').[WindowsImpersonator](Pact-Impersonation-WindowsImpersonator 'Pact.Impersonation.WindowsImpersonator')
## WindowsImpersonator.ExecuteAsync&lt;T&gt;(ImpersonationSettings, Func&lt;Task&lt;T&gt;&gt;) Method
Executes the provided action within the impersonated context  
```csharp
public System.Threading.Tasks.Task<T> ExecuteAsync<T>(Pact.Impersonation.ImpersonationSettings settings, System.Func<System.Threading.Tasks.Task<T>> func);
```
#### Type parameters
<a name='Pact-Impersonation-WindowsImpersonator-ExecuteAsync-T-(Pact-Impersonation-ImpersonationSettings-System-Func-System-Threading-Tasks-Task-T--)-T'></a>
`T`  
  
#### Parameters
<a name='Pact-Impersonation-WindowsImpersonator-ExecuteAsync-T-(Pact-Impersonation-ImpersonationSettings-System-Func-System-Threading-Tasks-Task-T--)-settings'></a>
`settings` [Pact.Impersonation.ImpersonationSettings](https://docs.microsoft.com/en-us/dotnet/api/Pact.Impersonation.ImpersonationSettings 'Pact.Impersonation.ImpersonationSettings')  
Passed on a per-action basis as it's not improbable you may need to impersonate with different credentials
  
<a name='Pact-Impersonation-WindowsImpersonator-ExecuteAsync-T-(Pact-Impersonation-ImpersonationSettings-System-Func-System-Threading-Tasks-Task-T--)-func'></a>
`func` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[T](Pact-Impersonation-WindowsImpersonator-ExecuteAsync-T-(Pact-Impersonation-ImpersonationSettings-System-Func-System-Threading-Tasks-Task-T--)#Pact-Impersonation-WindowsImpersonator-ExecuteAsync-T-(Pact-Impersonation-ImpersonationSettings-System-Func-System-Threading-Tasks-Task-T--)-T 'Pact.Impersonation.WindowsImpersonator.ExecuteAsync&lt;T&gt;(Pact.Impersonation.ImpersonationSettings, System.Func&lt;System.Threading.Tasks.Task&lt;T&gt;&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')  
The function to execute
  
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[T](Pact-Impersonation-WindowsImpersonator-ExecuteAsync-T-(Pact-Impersonation-ImpersonationSettings-System-Func-System-Threading-Tasks-Task-T--)#Pact-Impersonation-WindowsImpersonator-ExecuteAsync-T-(Pact-Impersonation-ImpersonationSettings-System-Func-System-Threading-Tasks-Task-T--)-T 'Pact.Impersonation.WindowsImpersonator.ExecuteAsync&lt;T&gt;(Pact.Impersonation.ImpersonationSettings, System.Func&lt;System.Threading.Tasks.Task&lt;T&gt;&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  

Implements [ExecuteAsync<T>(ImpersonationSettings, Func<Task<T>>)](Pact-Impersonation-IImpersonator-ExecuteAsync-T-(Pact-Impersonation-ImpersonationSettings-System-Func-System-Threading-Tasks-Task-T--) 'Pact.Impersonation.IImpersonator.ExecuteAsync&lt;T&gt;(Pact.Impersonation.ImpersonationSettings, System.Func&lt;System.Threading.Tasks.Task&lt;T&gt;&gt;)')  
