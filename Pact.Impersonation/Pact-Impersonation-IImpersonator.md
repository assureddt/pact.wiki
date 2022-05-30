#### [Pact.Impersonation](Pact-Impersonation-Index 'Pact.Impersonation-Index')
### [Pact.Impersonation](Pact-Impersonation 'Pact.Impersonation')
## IImpersonator Interface
Interface onto execution of an action in an impersonated context (typically file-system)  
Reason for this being here is so we could have separate libraries providing the actual implementation (e.g. for Windows and Linux etc.)  
```csharp
public interface IImpersonator
```

Derived  
&#8627; [WindowsImpersonator](Pact-Impersonation-WindowsImpersonator 'Pact.Impersonation.WindowsImpersonator')  

| Methods | |
| :--- | :--- |
| [Execute&lt;T&gt;(ImpersonationSettings, Func&lt;T&gt;)](Pact-Impersonation-IImpersonator-Execute-T-(Pact-Impersonation-ImpersonationSettings-System-Func-T-) 'Pact.Impersonation.IImpersonator.Execute&lt;T&gt;(Pact.Impersonation.ImpersonationSettings, System.Func&lt;T&gt;)') | Executes the provided action within the impersonated context<br/> |
| [Execute(ImpersonationSettings, Action)](Pact-Impersonation-IImpersonator-Execute(Pact-Impersonation-ImpersonationSettings-System-Action) 'Pact.Impersonation.IImpersonator.Execute(Pact.Impersonation.ImpersonationSettings, System.Action)') | Executes the provided action within the impersonated context<br/> |
| [ExecuteAsync&lt;T&gt;(ImpersonationSettings, Func&lt;Task&lt;T&gt;&gt;)](Pact-Impersonation-IImpersonator-ExecuteAsync-T-(Pact-Impersonation-ImpersonationSettings-System-Func-System-Threading-Tasks-Task-T--) 'Pact.Impersonation.IImpersonator.ExecuteAsync&lt;T&gt;(Pact.Impersonation.ImpersonationSettings, System.Func&lt;System.Threading.Tasks.Task&lt;T&gt;&gt;)') | Executes the provided action within the impersonated context<br/> |
| [ExecuteAsync(ImpersonationSettings, Func&lt;Task&gt;)](Pact-Impersonation-IImpersonator-ExecuteAsync(Pact-Impersonation-ImpersonationSettings-System-Func-System-Threading-Tasks-Task-) 'Pact.Impersonation.IImpersonator.ExecuteAsync(Pact.Impersonation.ImpersonationSettings, System.Func&lt;System.Threading.Tasks.Task&gt;)') | Executes the provided action within the impersonated context<br/> |
