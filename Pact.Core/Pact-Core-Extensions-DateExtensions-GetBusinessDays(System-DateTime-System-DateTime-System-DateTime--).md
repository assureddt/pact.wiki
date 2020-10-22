#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[DateExtensions](Pact-Core-Extensions-DateExtensions 'Pact.Core.Extensions.DateExtensions')
## DateExtensions.GetBusinessDays(System.DateTime, System.DateTime, System.DateTime[]) Method
Returns the precise number of working days between 2 date-times (assuming Monday-Friday working week)  
```csharp
public static double GetBusinessDays(this System.DateTime start, System.DateTime end, params System.DateTime[] holidays);
```
#### Parameters
<a name='Pact-Core-Extensions-DateExtensions-GetBusinessDays(System-DateTime-System-DateTime-System-DateTime--)-start'></a>
`start` [System.DateTime](https://docs.microsoft.com/en-us/dotnet/api/System.DateTime 'System.DateTime')  
Start date  
  
<a name='Pact-Core-Extensions-DateExtensions-GetBusinessDays(System-DateTime-System-DateTime-System-DateTime--)-end'></a>
`end` [System.DateTime](https://docs.microsoft.com/en-us/dotnet/api/System.DateTime 'System.DateTime')  
End date  
  
<a name='Pact-Core-Extensions-DateExtensions-GetBusinessDays(System-DateTime-System-DateTime-System-DateTime--)-holidays'></a>
`holidays` [System.DateTime](https://docs.microsoft.com/en-us/dotnet/api/System.DateTime 'System.DateTime')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Optional collection of holiday dates to add to the exclusion  
  
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
The decimal working days difference between the date-times  
