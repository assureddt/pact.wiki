#### [Pact.Impersonation](Pact.Impersonation-Index.md 'Pact.Impersonation-Index')
### [Pact.Impersonation](Pact.Impersonation.md 'Pact.Impersonation')

## IImpersonator Interface

Interface onto execution of an action in an impersonated context (typically file-system)  
Reason for this being here is so we could have separate libraries providing the actual implementation (e.g. for Windows and Linux etc.)

```csharp
public interface IImpersonator
```

Derived  
&#8627; [WindowsImpersonator](Pact.Impersonation.WindowsImpersonator.md 'Pact.Impersonation.WindowsImpersonator')

| Methods | |
| :--- | :--- |
| [Execute(ImpersonationSettings, Action)](Pact.Impersonation.IImpersonator.Execute(Pact.Impersonation.ImpersonationSettings,System.Action).md 'Pact.Impersonation.IImpersonator.Execute(Pact.Impersonation.ImpersonationSettings, System.Action)') | Executes the provided action within the impersonated context |
| [Execute&lt;T&gt;(ImpersonationSettings, Func&lt;T&gt;)](Pact.Impersonation.IImpersonator.Execute_T_(Pact.Impersonation.ImpersonationSettings,System.Func_T_).md 'Pact.Impersonation.IImpersonator.Execute<T>(Pact.Impersonation.ImpersonationSettings, System.Func<T>)') | Executes the provided action within the impersonated context |
| [ExecuteAsync(ImpersonationSettings, Func&lt;Task&gt;)](Pact.Impersonation.IImpersonator.ExecuteAsync(Pact.Impersonation.ImpersonationSettings,System.Func_System.Threading.Tasks.Task_).md 'Pact.Impersonation.IImpersonator.ExecuteAsync(Pact.Impersonation.ImpersonationSettings, System.Func<System.Threading.Tasks.Task>)') | Executes the provided action within the impersonated context |
| [ExecuteAsync&lt;T&gt;(ImpersonationSettings, Func&lt;Task&lt;T&gt;&gt;)](Pact.Impersonation.IImpersonator.ExecuteAsync_T_(Pact.Impersonation.ImpersonationSettings,System.Func_System.Threading.Tasks.Task_T__).md 'Pact.Impersonation.IImpersonator.ExecuteAsync<T>(Pact.Impersonation.ImpersonationSettings, System.Func<System.Threading.Tasks.Task<T>>)') | Executes the provided action within the impersonated context |
