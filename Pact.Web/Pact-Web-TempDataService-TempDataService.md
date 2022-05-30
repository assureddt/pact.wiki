#### [Pact.Web](Pact-Web-Index 'Pact.Web-Index')
### [Pact.Web.TempDataService](Pact-Web-TempDataService 'Pact.Web.TempDataService')
## TempDataService Class
A wrapper service around ITempDataDictionaryFactory to make it easier to store objects  
```csharp
public class TempDataService :
Pact.Web.TempDataService.ITempDataService
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TempDataService  

Implements [ITempDataService](Pact-Web-TempDataService-ITempDataService 'Pact.Web.TempDataService.ITempDataService')  

| Methods | |
| :--- | :--- |
| [Clear()](Pact-Web-TempDataService-TempDataService-Clear() 'Pact.Web.TempDataService.TempDataService.Clear()') | Clears the Temp Data Dictionary<br/> |
| [Get&lt;T&gt;(string, JsonSerializerOptions)](Pact-Web-TempDataService-TempDataService-Get-T-(string-System-Text-Json-JsonSerializerOptions) 'Pact.Web.TempDataService.TempDataService.Get&lt;T&gt;(string, System.Text.Json.JsonSerializerOptions)') | Gets a item from the Temp Data Dictionary<br/> |
| [GetFromKeyToken&lt;T&gt;(string, string, JsonSerializerOptions)](Pact-Web-TempDataService-TempDataService-GetFromKeyToken-T-(string-string-System-Text-Json-JsonSerializerOptions) 'Pact.Web.TempDataService.TempDataService.GetFromKeyToken&lt;T&gt;(string, string, System.Text.Json.JsonSerializerOptions)') | Gets a value cached from a token<br/> |
| [Set&lt;T&gt;(string, T, JsonSerializerOptions)](Pact-Web-TempDataService-TempDataService-Set-T-(string-T-System-Text-Json-JsonSerializerOptions) 'Pact.Web.TempDataService.TempDataService.Set&lt;T&gt;(string, T, System.Text.Json.JsonSerializerOptions)') | Sets item in Temp Data Dictionary<br/> |
| [StoreOnKeyToken&lt;T&gt;(string, T, JsonSerializerOptions)](Pact-Web-TempDataService-TempDataService-StoreOnKeyToken-T-(string-T-System-Text-Json-JsonSerializerOptions) 'Pact.Web.TempDataService.TempDataService.StoreOnKeyToken&lt;T&gt;(string, T, System.Text.Json.JsonSerializerOptions)') | Store a value which can be retrieved with a token<br/> |
