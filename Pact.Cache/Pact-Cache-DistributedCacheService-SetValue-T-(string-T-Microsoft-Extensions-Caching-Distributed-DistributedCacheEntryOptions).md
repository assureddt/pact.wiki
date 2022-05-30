#### [Pact.Cache](Pact-Cache-Index 'Pact.Cache-Index')
### [Pact.Cache](Pact-Cache 'Pact.Cache').[DistributedCacheService](Pact-Cache-DistributedCacheService 'Pact.Cache.DistributedCacheService')
## DistributedCacheService.SetValue&lt;T&gt;(string, T, DistributedCacheEntryOptions) Method
Store a value type against the specified key  
```csharp
public override System.Nullable<T> SetValue<T>(string key, T value, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions options)
    where T : struct;
```
#### Type parameters
<a name='Pact-Cache-DistributedCacheService-SetValue-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions)-T'></a>
`T`  
  
#### Parameters
<a name='Pact-Cache-DistributedCacheService-SetValue-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions)-key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='Pact-Cache-DistributedCacheService-SetValue-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions)-value'></a>
`value` [T](Pact-Cache-DistributedCacheService-SetValue-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions)#Pact-Cache-DistributedCacheService-SetValue-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions)-T 'Pact.Cache.DistributedCacheService.SetValue&lt;T&gt;(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions).T')  
  
<a name='Pact-Cache-DistributedCacheService-SetValue-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions)-options'></a>
`options` [Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions 'Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions')  
  
#### Returns
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[T](Pact-Cache-DistributedCacheService-SetValue-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions)#Pact-Cache-DistributedCacheService-SetValue-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions)-T 'Pact.Cache.DistributedCacheService.SetValue&lt;T&gt;(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  

Implements [SetValue<T>(string, T, DistributedCacheEntryOptions)](Pact-Cache-IDistributedCacheService-SetValue-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions) 'Pact.Cache.IDistributedCacheService.SetValue&lt;T&gt;(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions)')  
### Remarks
Does NOT internally serialize to JSON
