#### [Pact.Impersonation](Pact-Impersonation-Index 'Pact.Impersonation-Index')
### [Pact.Impersonation](Pact-Impersonation 'Pact.Impersonation')
## WindowsImpersonator Class
Windows-specific impersonation implementation  
```csharp
public class WindowsImpersonator :
Pact.Impersonation.IImpersonator
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; WindowsImpersonator  

Implements [IImpersonator](Pact-Impersonation-IImpersonator 'Pact.Impersonation.IImpersonator')  

| Methods | |
| :--- | :--- |
| [Execute&lt;T&gt;(ImpersonationSettings, Func&lt;T&gt;)](Pact-Impersonation-WindowsImpersonator-Execute-T-(Pact-Impersonation-ImpersonationSettings-System-Func-T-) 'Pact.Impersonation.WindowsImpersonator.Execute&lt;T&gt;(Pact.Impersonation.ImpersonationSettings, System.Func&lt;T&gt;)') | Executes the provided action within the impersonated context<br/> |
| [Execute(ImpersonationSettings, Action)](Pact-Impersonation-WindowsImpersonator-Execute(Pact-Impersonation-ImpersonationSettings-System-Action) 'Pact.Impersonation.WindowsImpersonator.Execute(Pact.Impersonation.ImpersonationSettings, System.Action)') | Executes the provided action within the impersonated context<br/> |
| [ExecuteAsync&lt;T&gt;(ImpersonationSettings, Func&lt;Task&lt;T&gt;&gt;)](Pact-Impersonation-WindowsImpersonator-ExecuteAsync-T-(Pact-Impersonation-ImpersonationSettings-System-Func-System-Threading-Tasks-Task-T--) 'Pact.Impersonation.WindowsImpersonator.ExecuteAsync&lt;T&gt;(Pact.Impersonation.ImpersonationSettings, System.Func&lt;System.Threading.Tasks.Task&lt;T&gt;&gt;)') | Executes the provided action within the impersonated context<br/> |
| [ExecuteAsync(ImpersonationSettings, Func&lt;Task&gt;)](Pact-Impersonation-WindowsImpersonator-ExecuteAsync(Pact-Impersonation-ImpersonationSettings-System-Func-System-Threading-Tasks-Task-) 'Pact.Impersonation.WindowsImpersonator.ExecuteAsync(Pact.Impersonation.ImpersonationSettings, System.Func&lt;System.Threading.Tasks.Task&gt;)') | Executes the provided action within the impersonated context<br/> |
