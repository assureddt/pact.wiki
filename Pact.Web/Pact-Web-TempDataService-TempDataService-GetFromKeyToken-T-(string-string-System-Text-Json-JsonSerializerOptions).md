#### [Pact.Web](Pact-Web-Index 'Pact.Web-Index')
### [Pact.Web.TempDataService](Pact-Web-TempDataService 'Pact.Web.TempDataService').[TempDataService](Pact-Web-TempDataService-TempDataService 'Pact.Web.TempDataService.TempDataService')
## TempDataService.GetFromKeyToken&lt;T&gt;(string, string, JsonSerializerOptions) Method
Gets a value cached from a token  
```csharp
public T GetFromKeyToken<T>(string key, string token, System.Text.Json.JsonSerializerOptions jsonOptions=null)
    where T : class;
```
#### Type parameters
<a name='Pact-Web-TempDataService-TempDataService-GetFromKeyToken-T-(string-string-System-Text-Json-JsonSerializerOptions)-T'></a>
`T`  
  
#### Parameters
<a name='Pact-Web-TempDataService-TempDataService-GetFromKeyToken-T-(string-string-System-Text-Json-JsonSerializerOptions)-key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Separator key
  
<a name='Pact-Web-TempDataService-TempDataService-GetFromKeyToken-T-(string-string-System-Text-Json-JsonSerializerOptions)-token'></a>
`token` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Token to retrieve the value on
  
<a name='Pact-Web-TempDataService-TempDataService-GetFromKeyToken-T-(string-string-System-Text-Json-JsonSerializerOptions)-jsonOptions'></a>
`jsonOptions` [System.Text.Json.JsonSerializerOptions](https://docs.microsoft.com/en-us/dotnet/api/System.Text.Json.JsonSerializerOptions 'System.Text.Json.JsonSerializerOptions')  
  
#### Returns
[T](Pact-Web-TempDataService-TempDataService-GetFromKeyToken-T-(string-string-System-Text-Json-JsonSerializerOptions)#Pact-Web-TempDataService-TempDataService-GetFromKeyToken-T-(string-string-System-Text-Json-JsonSerializerOptions)-T 'Pact.Web.TempDataService.TempDataService.GetFromKeyToken&lt;T&gt;(string, string, System.Text.Json.JsonSerializerOptions).T')  

Implements [GetFromKeyToken<T>(string, string, JsonSerializerOptions)](Pact-Web-TempDataService-ITempDataService-GetFromKeyToken-T-(string-string-System-Text-Json-JsonSerializerOptions) 'Pact.Web.TempDataService.ITempDataService.GetFromKeyToken&lt;T&gt;(string, string, System.Text.Json.JsonSerializerOptions)')  
