#### [Pact.Cache](Pact-Cache-Index 'Pact.Cache-Index')
### [Pact.Cache](Pact-Cache 'Pact.Cache').[IDistributedCacheService](Pact-Cache-IDistributedCacheService 'Pact.Cache.IDistributedCacheService')
## IDistributedCacheService.SetValueAsync&lt;T&gt;(string, T, DistributedCacheEntryOptions) Method
Store a value type against the specified key  
```csharp
System.Threading.Tasks.Task<System.Nullable<T>> SetValueAsync<T>(string key, T value, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions options)
    where T : struct;
```
#### Type parameters
<a name='Pact-Cache-IDistributedCacheService-SetValueAsync-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions)-T'></a>
`T`  
  
#### Parameters
<a name='Pact-Cache-IDistributedCacheService-SetValueAsync-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions)-key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='Pact-Cache-IDistributedCacheService-SetValueAsync-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions)-value'></a>
`value` [T](Pact-Cache-IDistributedCacheService-SetValueAsync-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions)#Pact-Cache-IDistributedCacheService-SetValueAsync-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions)-T 'Pact.Cache.IDistributedCacheService.SetValueAsync&lt;T&gt;(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions).T')  
  
<a name='Pact-Cache-IDistributedCacheService-SetValueAsync-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions)-options'></a>
`options` [Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions 'Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions')  
  
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[T](Pact-Cache-IDistributedCacheService-SetValueAsync-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions)#Pact-Cache-IDistributedCacheService-SetValueAsync-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions)-T 'Pact.Cache.IDistributedCacheService.SetValueAsync&lt;T&gt;(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
### Remarks
Does NOT internally serialize to JSON
