#### [Pact.Cache](Pact-Cache-Index 'Pact.Cache-Index')
### [Pact.Cache](Pact-Cache 'Pact.Cache').[DistributedCacheBase](Pact-Cache-DistributedCacheBase 'Pact.Cache.DistributedCacheBase')
## DistributedCacheBase.GetOrCreateValue&lt;T&gt;(string, Func&lt;DistributedCacheEntryOptions,T&gt;) Method
Retrieves or creates a value type against the specified key  
```csharp
public System.Nullable<T> GetOrCreateValue<T>(string key, System.Func<Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T> factory)
    where T : struct;
```
#### Type parameters
<a name='Pact-Cache-DistributedCacheBase-GetOrCreateValue-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-T-)-T'></a>
`T`  
  
#### Parameters
<a name='Pact-Cache-DistributedCacheBase-GetOrCreateValue-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-T-)-key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='Pact-Cache-DistributedCacheBase-GetOrCreateValue-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-T-)-factory'></a>
`factory` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions 'Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[T](Pact-Cache-DistributedCacheBase-GetOrCreateValue-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-T-)#Pact-Cache-DistributedCacheBase-GetOrCreateValue-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-T-)-T 'Pact.Cache.DistributedCacheBase.GetOrCreateValue&lt;T&gt;(string, System.Func&lt;Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
  
#### Returns
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[T](Pact-Cache-DistributedCacheBase-GetOrCreateValue-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-T-)#Pact-Cache-DistributedCacheBase-GetOrCreateValue-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-T-)-T 'Pact.Cache.DistributedCacheBase.GetOrCreateValue&lt;T&gt;(string, System.Func&lt;Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  

Implements [GetOrCreateValue<T>(string, Func<DistributedCacheEntryOptions,T>)](Pact-Cache-IDistributedCacheService-GetOrCreateValue-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-T-) 'Pact.Cache.IDistributedCacheService.GetOrCreateValue&lt;T&gt;(string, System.Func&lt;Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T&gt;)')  
### Remarks
Does NOT internally (de)serialize (from)/to JSON
