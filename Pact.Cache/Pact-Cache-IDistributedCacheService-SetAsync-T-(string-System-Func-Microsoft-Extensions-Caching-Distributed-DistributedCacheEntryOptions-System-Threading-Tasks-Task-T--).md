#### [Pact.Cache](Pact-Cache-Index 'Pact.Cache-Index')
### [Pact.Cache](Pact-Cache 'Pact.Cache').[IDistributedCacheService](Pact-Cache-IDistributedCacheService 'Pact.Cache.IDistributedCacheService')
## IDistributedCacheService.SetAsync&lt;T&gt;(string, System.Func&lt;Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task&lt;T&gt;&gt;) Method
Convert a reference type to a json string and store it against the specified key  
```csharp
System.Threading.Tasks.Task<T> SetAsync<T>(string key, System.Func<Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task<T>> factory)
    where T : class;
```
#### Type parameters
<a name='Pact-Cache-IDistributedCacheService-SetAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T--)-T'></a>
`T`  
  
  
#### Parameters
<a name='Pact-Cache-IDistributedCacheService-SetAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T--)-key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
<a name='Pact-Cache-IDistributedCacheService-SetAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T--)-factory'></a>
`factory` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions 'Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[T](#Pact-Cache-IDistributedCacheService-SetAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T--)-T 'Pact.Cache.IDistributedCacheService.SetAsync&lt;T&gt;(string, System.Func&lt;Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task&lt;T&gt;&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
  
  
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[T](#Pact-Cache-IDistributedCacheService-SetAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T--)-T 'Pact.Cache.IDistributedCacheService.SetAsync&lt;T&gt;(string, System.Func&lt;Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task&lt;T&gt;&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
  
### Remarks
Internally serializes to JSON  
