#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Helpers](Pact-Core-Helpers 'Pact.Core.Helpers').[StopwatchHelper](Pact-Core-Helpers-StopwatchHelper 'Pact.Core.Helpers.StopwatchHelper')
## StopwatchHelper.TimeAsync(System.Func&lt;System.Threading.Tasks.Task&gt;) Method
Helper to wrap an asynchronous function in a stopwatch in order to time it  
```csharp
public static System.Threading.Tasks.Task<System.TimeSpan> TimeAsync(System.Func<System.Threading.Tasks.Task> func);
```
#### Parameters
<a name='Pact-Core-Helpers-StopwatchHelper-TimeAsync(System-Func-System-Threading-Tasks-Task-)-func'></a>
`func` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')  
The asynchronous function to be timed  
  
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
How long the function took to execute  
