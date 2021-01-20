#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[StopwatchExtensions](Pact-Core-Extensions-StopwatchExtensions 'Pact.Core.Extensions.StopwatchExtensions')
## StopwatchExtensions.Time(System.Action) Method
Helper to wrap an action in a stopwatch in order to time it  
```csharp
public static System.TimeSpan Time(System.Action action);
```
#### Parameters
<a name='Pact-Core-Extensions-StopwatchExtensions-Time(System-Action)-action'></a>
`action` [System.Action](https://docs.microsoft.com/en-us/dotnet/api/System.Action 'System.Action')  
The action to be timed  
  
#### Returns
[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
How long the action took to execute  
