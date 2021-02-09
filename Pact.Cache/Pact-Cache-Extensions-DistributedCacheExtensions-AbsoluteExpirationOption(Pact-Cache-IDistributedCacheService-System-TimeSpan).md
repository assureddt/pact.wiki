#### [Pact.Cache](Pact-Cache-Index 'Pact.Cache-Index')
### [Pact.Cache.Extensions](Pact-Cache-Extensions 'Pact.Cache.Extensions').[DistributedCacheExtensions](Pact-Cache-Extensions-DistributedCacheExtensions 'Pact.Cache.Extensions.DistributedCacheExtensions')
## DistributedCacheExtensions.AbsoluteExpirationOption(Pact.Cache.IDistributedCacheService, System.TimeSpan) Method
Creates a DistributedCacheEntryOptions set to expire on a given timespan from now  
```csharp
public static Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions AbsoluteExpirationOption(this Pact.Cache.IDistributedCacheService _, System.TimeSpan cacheTime);
```
#### Parameters
<a name='Pact-Cache-Extensions-DistributedCacheExtensions-AbsoluteExpirationOption(Pact-Cache-IDistributedCacheService-System-TimeSpan)-_'></a>
`_` [IDistributedCacheService](Pact-Cache-IDistributedCacheService 'Pact.Cache.IDistributedCacheService')  
  
<a name='Pact-Cache-Extensions-DistributedCacheExtensions-AbsoluteExpirationOption(Pact-Cache-IDistributedCacheService-System-TimeSpan)-cacheTime'></a>
`cacheTime` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The time from now the cache time will expire  
  
#### Returns
[Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions 'Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions')  
  
