#### [Pact.Web](Pact-Web-Index 'Pact.Web-Index')
### [Pact.Web.TempDataService](Pact-Web-TempDataService 'Pact.Web.TempDataService')
## ITempDataService Interface
A wrapper service around ITempDataDictionaryFactory to make it easier to store objects  
```csharp
public interface ITempDataService
```

Derived  
&#8627; [TempDataService](Pact-Web-TempDataService-TempDataService 'Pact.Web.TempDataService.TempDataService')  

| Methods | |
| :--- | :--- |
| [Clear()](Pact-Web-TempDataService-ITempDataService-Clear() 'Pact.Web.TempDataService.ITempDataService.Clear()') | Clears the Temp Data Dictionary<br/> |
| [Get&lt;T&gt;(string, JsonSerializerOptions)](Pact-Web-TempDataService-ITempDataService-Get-T-(string-System-Text-Json-JsonSerializerOptions) 'Pact.Web.TempDataService.ITempDataService.Get&lt;T&gt;(string, System.Text.Json.JsonSerializerOptions)') | Gets a item from the Temp Data Dictionary<br/> |
| [GetFromKeyToken&lt;T&gt;(string, string, JsonSerializerOptions)](Pact-Web-TempDataService-ITempDataService-GetFromKeyToken-T-(string-string-System-Text-Json-JsonSerializerOptions) 'Pact.Web.TempDataService.ITempDataService.GetFromKeyToken&lt;T&gt;(string, string, System.Text.Json.JsonSerializerOptions)') | Gets a value cached from a token<br/> |
| [Set&lt;T&gt;(string, T, JsonSerializerOptions)](Pact-Web-TempDataService-ITempDataService-Set-T-(string-T-System-Text-Json-JsonSerializerOptions) 'Pact.Web.TempDataService.ITempDataService.Set&lt;T&gt;(string, T, System.Text.Json.JsonSerializerOptions)') | Sets item in Temp Data Dictionary<br/> |
| [StoreOnKeyToken&lt;T&gt;(string, T, JsonSerializerOptions)](Pact-Web-TempDataService-ITempDataService-StoreOnKeyToken-T-(string-T-System-Text-Json-JsonSerializerOptions) 'Pact.Web.TempDataService.ITempDataService.StoreOnKeyToken&lt;T&gt;(string, T, System.Text.Json.JsonSerializerOptions)') | Store a value which can be retrieved with a token<br/> |
