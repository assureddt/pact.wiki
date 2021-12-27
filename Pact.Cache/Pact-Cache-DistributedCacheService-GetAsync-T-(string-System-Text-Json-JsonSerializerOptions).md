#### [Pact.Cache](Pact-Cache-Index 'Pact.Cache-Index')
### [Pact.Cache](Pact-Cache 'Pact.Cache').[DistributedCacheService](Pact-Cache-DistributedCacheService 'Pact.Cache.DistributedCacheService')
## DistributedCacheService.GetAsync&lt;T&gt;(string, JsonSerializerOptions) Method
Retrieves a reference type from json format against the specified key  
```csharp
public override System.Threading.Tasks.Task<T> GetAsync<T>(string key, System.Text.Json.JsonSerializerOptions jsonOptions=null)
    where T : class;
```
#### Type parameters
<a name='Pact-Cache-DistributedCacheService-GetAsync-T-(string-System-Text-Json-JsonSerializerOptions)-T'></a>
`T`  
  
#### Parameters
<a name='Pact-Cache-DistributedCacheService-GetAsync-T-(string-System-Text-Json-JsonSerializerOptions)-key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='Pact-Cache-DistributedCacheService-GetAsync-T-(string-System-Text-Json-JsonSerializerOptions)-jsonOptions'></a>
`jsonOptions` [System.Text.Json.JsonSerializerOptions](https://docs.microsoft.com/en-us/dotnet/api/System.Text.Json.JsonSerializerOptions 'System.Text.Json.JsonSerializerOptions')  
Optional options to override the default STJ ones
  
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[T](Pact-Cache-DistributedCacheService-GetAsync-T-(string-System-Text-Json-JsonSerializerOptions)#Pact-Cache-DistributedCacheService-GetAsync-T-(string-System-Text-Json-JsonSerializerOptions)-T 'Pact.Cache.DistributedCacheService.GetAsync&lt;T&gt;(string, System.Text.Json.JsonSerializerOptions).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  

Implements [GetAsync<T>(string, JsonSerializerOptions)](Pact-Cache-IDistributedCacheService-GetAsync-T-(string-System-Text-Json-JsonSerializerOptions) 'Pact.Cache.IDistributedCacheService.GetAsync&lt;T&gt;(string, System.Text.Json.JsonSerializerOptions)')  
### Remarks
Internally deserializes from JSON
