#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[DateExtensions](Pact-Core-Extensions-DateExtensions 'Pact.Core.Extensions.DateExtensions')
## DateExtensions.GetBusinessDays(System.DateTime, System.DateTime, System.TimeSpan, System.TimeSpan, System.DateTime[]) Method
Returns the precise number of working days between 2 date-times (assuming Monday-Friday working week), factoring in actual working hours  
```csharp
public static System.TimeSpan GetBusinessDays(this System.DateTime start, System.DateTime end, System.TimeSpan workdayStartTime, System.TimeSpan workdayEndTime, params System.DateTime[] holidays);
```
#### Parameters
<a name='Pact-Core-Extensions-DateExtensions-GetBusinessDays(System-DateTime-System-DateTime-System-TimeSpan-System-TimeSpan-System-DateTime--)-start'></a>
`start` [System.DateTime](https://docs.microsoft.com/en-us/dotnet/api/System.DateTime 'System.DateTime')  
Start date  
  
<a name='Pact-Core-Extensions-DateExtensions-GetBusinessDays(System-DateTime-System-DateTime-System-TimeSpan-System-TimeSpan-System-DateTime--)-end'></a>
`end` [System.DateTime](https://docs.microsoft.com/en-us/dotnet/api/System.DateTime 'System.DateTime')  
End date  
  
<a name='Pact-Core-Extensions-DateExtensions-GetBusinessDays(System-DateTime-System-DateTime-System-TimeSpan-System-TimeSpan-System-DateTime--)-workdayStartTime'></a>
`workdayStartTime` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The time the working day starts  
  
<a name='Pact-Core-Extensions-DateExtensions-GetBusinessDays(System-DateTime-System-DateTime-System-TimeSpan-System-TimeSpan-System-DateTime--)-workdayEndTime'></a>
`workdayEndTime` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The time the working day ends  
  
<a name='Pact-Core-Extensions-DateExtensions-GetBusinessDays(System-DateTime-System-DateTime-System-TimeSpan-System-TimeSpan-System-DateTime--)-holidays'></a>
`holidays` [System.DateTime](https://docs.microsoft.com/en-us/dotnet/api/System.DateTime 'System.DateTime')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Optional collection of holiday dates to add to the exclusion  
  
#### Returns
[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The timespan difference between the date-times  
