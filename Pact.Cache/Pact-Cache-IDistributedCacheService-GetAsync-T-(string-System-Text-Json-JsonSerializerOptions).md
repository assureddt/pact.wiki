#### [Pact.Cache](Pact-Cache-Index 'Pact.Cache-Index')
### [Pact.Cache](Pact-Cache 'Pact.Cache').[IDistributedCacheService](Pact-Cache-IDistributedCacheService 'Pact.Cache.IDistributedCacheService')
## IDistributedCacheService.GetAsync&lt;T&gt;(string, JsonSerializerOptions) Method
Retrieves a reference type from json format against the specified key  
```csharp
System.Threading.Tasks.Task<T> GetAsync<T>(string key, System.Text.Json.JsonSerializerOptions jsonOptions=null)
    where T : class;
```
#### Type parameters
<a name='Pact-Cache-IDistributedCacheService-GetAsync-T-(string-System-Text-Json-JsonSerializerOptions)-T'></a>
`T`  
  
#### Parameters
<a name='Pact-Cache-IDistributedCacheService-GetAsync-T-(string-System-Text-Json-JsonSerializerOptions)-key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='Pact-Cache-IDistributedCacheService-GetAsync-T-(string-System-Text-Json-JsonSerializerOptions)-jsonOptions'></a>
`jsonOptions` [System.Text.Json.JsonSerializerOptions](https://docs.microsoft.com/en-us/dotnet/api/System.Text.Json.JsonSerializerOptions 'System.Text.Json.JsonSerializerOptions')  
Optional options to override the default STJ ones
  
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[T](Pact-Cache-IDistributedCacheService-GetAsync-T-(string-System-Text-Json-JsonSerializerOptions)#Pact-Cache-IDistributedCacheService-GetAsync-T-(string-System-Text-Json-JsonSerializerOptions)-T 'Pact.Cache.IDistributedCacheService.GetAsync&lt;T&gt;(string, System.Text.Json.JsonSerializerOptions).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
### Remarks
Internally deserializes from JSON
