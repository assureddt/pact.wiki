#### [Pact.Impersonation](Pact-Impersonation-Index 'Pact.Impersonation-Index')
### [Pact.Impersonation](Pact-Impersonation 'Pact.Impersonation').[WindowsImpersonator](Pact-Impersonation-WindowsImpersonator 'Pact.Impersonation.WindowsImpersonator')
## WindowsImpersonator.Execute&lt;T&gt;(ImpersonationSettings, Func&lt;T&gt;) Method
Executes the provided action within the impersonated context  
```csharp
public T Execute<T>(Pact.Impersonation.ImpersonationSettings settings, System.Func<T> func);
```
#### Type parameters
<a name='Pact-Impersonation-WindowsImpersonator-Execute-T-(Pact-Impersonation-ImpersonationSettings-System-Func-T-)-T'></a>
`T`  
  
#### Parameters
<a name='Pact-Impersonation-WindowsImpersonator-Execute-T-(Pact-Impersonation-ImpersonationSettings-System-Func-T-)-settings'></a>
`settings` [Pact.Impersonation.ImpersonationSettings](https://docs.microsoft.com/en-us/dotnet/api/Pact.Impersonation.ImpersonationSettings 'Pact.Impersonation.ImpersonationSettings')  
Passed on a per-action basis as it's not improbable you may need to impersonate with different credentials
  
<a name='Pact-Impersonation-WindowsImpersonator-Execute-T-(Pact-Impersonation-ImpersonationSettings-System-Func-T-)-func'></a>
`func` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')[T](Pact-Impersonation-WindowsImpersonator-Execute-T-(Pact-Impersonation-ImpersonationSettings-System-Func-T-)#Pact-Impersonation-WindowsImpersonator-Execute-T-(Pact-Impersonation-ImpersonationSettings-System-Func-T-)-T 'Pact.Impersonation.WindowsImpersonator.Execute&lt;T&gt;(Pact.Impersonation.ImpersonationSettings, System.Func&lt;T&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')  
The function to execute
  
#### Returns
[T](Pact-Impersonation-WindowsImpersonator-Execute-T-(Pact-Impersonation-ImpersonationSettings-System-Func-T-)#Pact-Impersonation-WindowsImpersonator-Execute-T-(Pact-Impersonation-ImpersonationSettings-System-Func-T-)-T 'Pact.Impersonation.WindowsImpersonator.Execute&lt;T&gt;(Pact.Impersonation.ImpersonationSettings, System.Func&lt;T&gt;).T')  

Implements [Execute<T>(ImpersonationSettings, Func<T>)](Pact-Impersonation-IImpersonator-Execute-T-(Pact-Impersonation-ImpersonationSettings-System-Func-T-) 'Pact.Impersonation.IImpersonator.Execute&lt;T&gt;(Pact.Impersonation.ImpersonationSettings, System.Func&lt;T&gt;)')  
