#### [Pact.Web](Pact.Web-Index.md 'Pact.Web-Index')
### [Pact.Web.TempDataService](Pact.Web.TempDataService.md 'Pact.Web.TempDataService')

## ITempDataService Interface

A wrapper service around ITempDataDictionaryFactory to make it easier to store objects

```csharp
public interface ITempDataService
```

Derived  
&#8627; [TempDataService](Pact.Web.TempDataService.TempDataService.md 'Pact.Web.TempDataService.TempDataService')

| Methods | |
| :--- | :--- |
| [Clear()](Pact.Web.TempDataService.ITempDataService.Clear().md 'Pact.Web.TempDataService.ITempDataService.Clear()') | Clears the Temp Data Dictionary |
| [Get&lt;T&gt;(string, JsonSerializerOptions)](Pact.Web.TempDataService.ITempDataService.Get_T_(string,System.Text.Json.JsonSerializerOptions).md 'Pact.Web.TempDataService.ITempDataService.Get<T>(string, System.Text.Json.JsonSerializerOptions)') | Gets a item from the Temp Data Dictionary |
| [GetFromKeyToken&lt;T&gt;(string, string, JsonSerializerOptions)](Pact.Web.TempDataService.ITempDataService.GetFromKeyToken_T_(string,string,System.Text.Json.JsonSerializerOptions).md 'Pact.Web.TempDataService.ITempDataService.GetFromKeyToken<T>(string, string, System.Text.Json.JsonSerializerOptions)') | Gets a value cached from a token |
| [Set&lt;T&gt;(string, T, JsonSerializerOptions)](Pact.Web.TempDataService.ITempDataService.Set_T_(string,T,System.Text.Json.JsonSerializerOptions).md 'Pact.Web.TempDataService.ITempDataService.Set<T>(string, T, System.Text.Json.JsonSerializerOptions)') | Sets item in Temp Data Dictionary |
| [StoreOnKeyToken&lt;T&gt;(string, T, JsonSerializerOptions)](Pact.Web.TempDataService.ITempDataService.StoreOnKeyToken_T_(string,T,System.Text.Json.JsonSerializerOptions).md 'Pact.Web.TempDataService.ITempDataService.StoreOnKeyToken<T>(string, T, System.Text.Json.JsonSerializerOptions)') | Store a value which can be retrieved with a token |
