#### [Pact.Cache](Pact-Cache-Index 'Pact.Cache-Index')
### [Pact.Cache](Pact-Cache 'Pact.Cache').[DistributedCacheBase](Pact-Cache-DistributedCacheBase 'Pact.Cache.DistributedCacheBase')
## DistributedCacheBase.SetAsync&lt;T&gt;(string, Func&lt;DistributedCacheEntryOptions,Task&lt;T&gt;&gt;, JsonSerializerOptions) Method
Convert a reference type to a json string and store it against the specified key  
```csharp
public System.Threading.Tasks.Task<T> SetAsync<T>(string key, System.Func<Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task<T>> factory, System.Text.Json.JsonSerializerOptions jsonOptions=null)
    where T : class;
```
#### Type parameters
<a name='Pact-Cache-DistributedCacheBase-SetAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T---System-Text-Json-JsonSerializerOptions)-T'></a>
`T`  
  
#### Parameters
<a name='Pact-Cache-DistributedCacheBase-SetAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T---System-Text-Json-JsonSerializerOptions)-key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='Pact-Cache-DistributedCacheBase-SetAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T---System-Text-Json-JsonSerializerOptions)-factory'></a>
`factory` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions 'Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[T](Pact-Cache-DistributedCacheBase-SetAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T---System-Text-Json-JsonSerializerOptions)#Pact-Cache-DistributedCacheBase-SetAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T---System-Text-Json-JsonSerializerOptions)-T 'Pact.Cache.DistributedCacheBase.SetAsync&lt;T&gt;(string, System.Func&lt;Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task&lt;T&gt;&gt;, System.Text.Json.JsonSerializerOptions).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
  
<a name='Pact-Cache-DistributedCacheBase-SetAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T---System-Text-Json-JsonSerializerOptions)-jsonOptions'></a>
`jsonOptions` [System.Text.Json.JsonSerializerOptions](https://docs.microsoft.com/en-us/dotnet/api/System.Text.Json.JsonSerializerOptions 'System.Text.Json.JsonSerializerOptions')  
Optional options to override the default STJ ones
  
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[T](Pact-Cache-DistributedCacheBase-SetAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T---System-Text-Json-JsonSerializerOptions)#Pact-Cache-DistributedCacheBase-SetAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T---System-Text-Json-JsonSerializerOptions)-T 'Pact.Cache.DistributedCacheBase.SetAsync&lt;T&gt;(string, System.Func&lt;Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task&lt;T&gt;&gt;, System.Text.Json.JsonSerializerOptions).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  

Implements [SetAsync<T>(string, Func<DistributedCacheEntryOptions,Task<T>>, JsonSerializerOptions)](Pact-Cache-IDistributedCacheService-SetAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T---System-Text-Json-JsonSerializerOptions) 'Pact.Cache.IDistributedCacheService.SetAsync&lt;T&gt;(string, System.Func&lt;Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task&lt;T&gt;&gt;, System.Text.Json.JsonSerializerOptions)')  
### Remarks
Internally serializes to JSON
