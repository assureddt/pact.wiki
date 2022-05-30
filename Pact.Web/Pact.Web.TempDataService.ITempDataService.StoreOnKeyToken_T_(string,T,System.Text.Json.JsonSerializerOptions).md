#### [Pact.Web](Pact.Web-Index.md 'Pact.Web-Index')
### [Pact.Web.TempDataService](Pact.Web.TempDataService.md 'Pact.Web.TempDataService').[ITempDataService](Pact.Web.TempDataService.ITempDataService.md 'Pact.Web.TempDataService.ITempDataService')

## ITempDataService.StoreOnKeyToken<T>(string, T, JsonSerializerOptions) Method

Store a value which can be retrieved with a token

```csharp
string StoreOnKeyToken<T>(string key, T value, System.Text.Json.JsonSerializerOptions jsonOptions=null)
    where T : class;
```
#### Type parameters

<a name='Pact.Web.TempDataService.ITempDataService.StoreOnKeyToken_T_(string,T,System.Text.Json.JsonSerializerOptions).T'></a>

`T`
#### Parameters

<a name='Pact.Web.TempDataService.ITempDataService.StoreOnKeyToken_T_(string,T,System.Text.Json.JsonSerializerOptions).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Separator key

<a name='Pact.Web.TempDataService.ITempDataService.StoreOnKeyToken_T_(string,T,System.Text.Json.JsonSerializerOptions).value'></a>

`value` [T](Pact.Web.TempDataService.ITempDataService.StoreOnKeyToken_T_(string,T,System.Text.Json.JsonSerializerOptions).md#Pact.Web.TempDataService.ITempDataService.StoreOnKeyToken_T_(string,T,System.Text.Json.JsonSerializerOptions).T 'Pact.Web.TempDataService.ITempDataService.StoreOnKeyToken<T>(string, T, System.Text.Json.JsonSerializerOptions).T')

Item to be cached

<a name='Pact.Web.TempDataService.ITempDataService.StoreOnKeyToken_T_(string,T,System.Text.Json.JsonSerializerOptions).jsonOptions'></a>

`jsonOptions` [System.Text.Json.JsonSerializerOptions](https://docs.microsoft.com/en-us/dotnet/api/System.Text.Json.JsonSerializerOptions 'System.Text.Json.JsonSerializerOptions')

#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')