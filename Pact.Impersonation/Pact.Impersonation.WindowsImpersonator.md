#### [Pact.Impersonation](Pact.Impersonation-Index.md 'Pact.Impersonation-Index')
### [Pact.Impersonation](Pact.Impersonation.md 'Pact.Impersonation')

## WindowsImpersonator Class

Windows-specific impersonation implementation

```csharp
public class WindowsImpersonator :
Pact.Impersonation.IImpersonator
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; WindowsImpersonator

Implements [IImpersonator](Pact.Impersonation.IImpersonator.md 'Pact.Impersonation.IImpersonator')

| Methods | |
| :--- | :--- |
| [Execute(ImpersonationSettings, Action)](Pact.Impersonation.WindowsImpersonator.Execute(Pact.Impersonation.ImpersonationSettings,System.Action).md 'Pact.Impersonation.WindowsImpersonator.Execute(Pact.Impersonation.ImpersonationSettings, System.Action)') | Executes the provided action within the impersonated context |
| [Execute&lt;T&gt;(ImpersonationSettings, Func&lt;T&gt;)](Pact.Impersonation.WindowsImpersonator.Execute_T_(Pact.Impersonation.ImpersonationSettings,System.Func_T_).md 'Pact.Impersonation.WindowsImpersonator.Execute<T>(Pact.Impersonation.ImpersonationSettings, System.Func<T>)') | Executes the provided action within the impersonated context |
| [ExecuteAsync(ImpersonationSettings, Func&lt;Task&gt;)](Pact.Impersonation.WindowsImpersonator.ExecuteAsync(Pact.Impersonation.ImpersonationSettings,System.Func_System.Threading.Tasks.Task_).md 'Pact.Impersonation.WindowsImpersonator.ExecuteAsync(Pact.Impersonation.ImpersonationSettings, System.Func<System.Threading.Tasks.Task>)') | Executes the provided action within the impersonated context |
| [ExecuteAsync&lt;T&gt;(ImpersonationSettings, Func&lt;Task&lt;T&gt;&gt;)](Pact.Impersonation.WindowsImpersonator.ExecuteAsync_T_(Pact.Impersonation.ImpersonationSettings,System.Func_System.Threading.Tasks.Task_T__).md 'Pact.Impersonation.WindowsImpersonator.ExecuteAsync<T>(Pact.Impersonation.ImpersonationSettings, System.Func<System.Threading.Tasks.Task<T>>)') | Executes the provided action within the impersonated context |
