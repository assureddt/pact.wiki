#### [Pact.Cache](Pact-Cache-Index 'Pact.Cache-Index')
### [Pact.Cache](Pact-Cache 'Pact.Cache').[IDistributedCacheService](Pact-Cache-IDistributedCacheService 'Pact.Cache.IDistributedCacheService')
## IDistributedCacheService.Set&lt;T&gt;(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions) Method
Convert a reference type to a json string and store it against the specified key  
```csharp
T Set<T>(string key, T value, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions options)
    where T : class;
```
#### Type parameters
<a name='Pact-Cache-IDistributedCacheService-Set-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions)-T'></a>
`T`  
  
  
#### Parameters
<a name='Pact-Cache-IDistributedCacheService-Set-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions)-key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
<a name='Pact-Cache-IDistributedCacheService-Set-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions)-value'></a>
`value` [T](#Pact-Cache-IDistributedCacheService-Set-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions)-T 'Pact.Cache.IDistributedCacheService.Set&lt;T&gt;(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions).T')  
  
  
<a name='Pact-Cache-IDistributedCacheService-Set-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions)-options'></a>
`options` [Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions 'Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions')  
  
  
#### Returns
[T](#Pact-Cache-IDistributedCacheService-Set-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions)-T 'Pact.Cache.IDistributedCacheService.Set&lt;T&gt;(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions).T')  
  
### Remarks
Internally serializes to JSON  
