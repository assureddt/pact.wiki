#### [Pact.Web](Pact.Web-Index.md 'Pact.Web-Index')
### [Pact.Web.TempDataService](Pact.Web.TempDataService.md 'Pact.Web.TempDataService')

## TempDataService Class

A wrapper service around ITempDataDictionaryFactory to make it easier to store objects

```csharp
public class TempDataService :
Pact.Web.TempDataService.ITempDataService
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TempDataService

Implements [ITempDataService](Pact.Web.TempDataService.ITempDataService.md 'Pact.Web.TempDataService.ITempDataService')

| Methods | |
| :--- | :--- |
| [Clear()](Pact.Web.TempDataService.TempDataService.Clear().md 'Pact.Web.TempDataService.TempDataService.Clear()') | Clears the Temp Data Dictionary |
| [Get&lt;T&gt;(string, JsonSerializerOptions)](Pact.Web.TempDataService.TempDataService.Get_T_(string,System.Text.Json.JsonSerializerOptions).md 'Pact.Web.TempDataService.TempDataService.Get<T>(string, System.Text.Json.JsonSerializerOptions)') | Gets a item from the Temp Data Dictionary |
| [GetFromKeyToken&lt;T&gt;(string, string, JsonSerializerOptions)](Pact.Web.TempDataService.TempDataService.GetFromKeyToken_T_(string,string,System.Text.Json.JsonSerializerOptions).md 'Pact.Web.TempDataService.TempDataService.GetFromKeyToken<T>(string, string, System.Text.Json.JsonSerializerOptions)') | Gets a value cached from a token |
| [Set&lt;T&gt;(string, T, JsonSerializerOptions)](Pact.Web.TempDataService.TempDataService.Set_T_(string,T,System.Text.Json.JsonSerializerOptions).md 'Pact.Web.TempDataService.TempDataService.Set<T>(string, T, System.Text.Json.JsonSerializerOptions)') | Sets item in Temp Data Dictionary |
| [StoreOnKeyToken&lt;T&gt;(string, T, JsonSerializerOptions)](Pact.Web.TempDataService.TempDataService.StoreOnKeyToken_T_(string,T,System.Text.Json.JsonSerializerOptions).md 'Pact.Web.TempDataService.TempDataService.StoreOnKeyToken<T>(string, T, System.Text.Json.JsonSerializerOptions)') | Store a value which can be retrieved with a token |
