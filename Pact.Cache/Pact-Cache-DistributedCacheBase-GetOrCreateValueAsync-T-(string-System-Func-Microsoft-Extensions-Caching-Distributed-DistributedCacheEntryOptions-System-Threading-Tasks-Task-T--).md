#### [Pact.Cache](Pact-Cache-Index 'Pact.Cache-Index')
### [Pact.Cache](Pact-Cache 'Pact.Cache').[DistributedCacheBase](Pact-Cache-DistributedCacheBase 'Pact.Cache.DistributedCacheBase')
## DistributedCacheBase.GetOrCreateValueAsync&lt;T&gt;(string, Func&lt;DistributedCacheEntryOptions,Task&lt;T&gt;&gt;) Method
Retrieves or creates a value type against the specified key  
```csharp
public System.Threading.Tasks.Task<System.Nullable<T>> GetOrCreateValueAsync<T>(string key, System.Func<Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task<T>> factory)
    where T : struct;
```
#### Type parameters
<a name='Pact-Cache-DistributedCacheBase-GetOrCreateValueAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T--)-T'></a>
`T`  
  
#### Parameters
<a name='Pact-Cache-DistributedCacheBase-GetOrCreateValueAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T--)-key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='Pact-Cache-DistributedCacheBase-GetOrCreateValueAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T--)-factory'></a>
`factory` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions 'Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[T](Pact-Cache-DistributedCacheBase-GetOrCreateValueAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T--)#Pact-Cache-DistributedCacheBase-GetOrCreateValueAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T--)-T 'Pact.Cache.DistributedCacheBase.GetOrCreateValueAsync&lt;T&gt;(string, System.Func&lt;Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task&lt;T&gt;&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
  
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[T](Pact-Cache-DistributedCacheBase-GetOrCreateValueAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T--)#Pact-Cache-DistributedCacheBase-GetOrCreateValueAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T--)-T 'Pact.Cache.DistributedCacheBase.GetOrCreateValueAsync&lt;T&gt;(string, System.Func&lt;Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task&lt;T&gt;&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  

Implements [GetOrCreateValueAsync<T>(string, Func<DistributedCacheEntryOptions,Task<T>>)](Pact-Cache-IDistributedCacheService-GetOrCreateValueAsync-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Threading-Tasks-Task-T--) 'Pact.Cache.IDistributedCacheService.GetOrCreateValueAsync&lt;T&gt;(string, System.Func&lt;Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task&lt;T&gt;&gt;)')  
### Remarks
Does NOT internally (de)serialize (from)/to JSON
