#### [Pact.Cache](Pact-Cache-Index 'Pact.Cache-Index')
### [Pact.Cache](Pact-Cache 'Pact.Cache').[IDistributedCacheService](Pact-Cache-IDistributedCacheService 'Pact.Cache.IDistributedCacheService')
## IDistributedCacheService.GetOrCreateAsync&lt;T&gt;(string, Func&lt;DistributedCacheEntryOptions,Task&lt;T&gt;&gt;, JsonSerializerOptions) Method
Retrieves or creates a reference type in json format against the specified key  
```csharp
System.Threading.Tasks.Task<T> GetOrCreateAsync<T>(string key, System.Func<Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task<T>> factory, System.Text.Json.JsonSerializerOptions jsonOptions=null)
    where T : class;
```
#### Type parameters
<a name='Pact-Cache-IDistributedCacheService-GetOrCreateAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T---System-Text-Json-JsonSerializerOptions)-T'></a>
`T`  
  
#### Parameters
<a name='Pact-Cache-IDistributedCacheService-GetOrCreateAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T---System-Text-Json-JsonSerializerOptions)-key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='Pact-Cache-IDistributedCacheService-GetOrCreateAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T---System-Text-Json-JsonSerializerOptions)-factory'></a>
`factory` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions 'Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[T](Pact-Cache-IDistributedCacheService-GetOrCreateAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T---System-Text-Json-JsonSerializerOptions)#Pact-Cache-IDistributedCacheService-GetOrCreateAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T---System-Text-Json-JsonSerializerOptions)-T 'Pact.Cache.IDistributedCacheService.GetOrCreateAsync&lt;T&gt;(string, System.Func&lt;Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task&lt;T&gt;&gt;, System.Text.Json.JsonSerializerOptions).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
  
<a name='Pact-Cache-IDistributedCacheService-GetOrCreateAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T---System-Text-Json-JsonSerializerOptions)-jsonOptions'></a>
`jsonOptions` [System.Text.Json.JsonSerializerOptions](https://docs.microsoft.com/en-us/dotnet/api/System.Text.Json.JsonSerializerOptions 'System.Text.Json.JsonSerializerOptions')  
Optional options to override the default STJ ones
  
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[T](Pact-Cache-IDistributedCacheService-GetOrCreateAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T---System-Text-Json-JsonSerializerOptions)#Pact-Cache-IDistributedCacheService-GetOrCreateAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T---System-Text-Json-JsonSerializerOptions)-T 'Pact.Cache.IDistributedCacheService.GetOrCreateAsync&lt;T&gt;(string, System.Func&lt;Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task&lt;T&gt;&gt;, System.Text.Json.JsonSerializerOptions).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
### Remarks
Internally (de)serializes (from)/to JSON
