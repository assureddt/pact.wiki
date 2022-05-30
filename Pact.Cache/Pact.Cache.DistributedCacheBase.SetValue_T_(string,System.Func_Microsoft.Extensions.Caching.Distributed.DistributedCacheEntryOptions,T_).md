#### [Pact.Cache](Pact.Cache-Index.md 'Pact.Cache-Index')
### [Pact.Cache](Pact.Cache.md 'Pact.Cache').[DistributedCacheBase](Pact.Cache.DistributedCacheBase.md 'Pact.Cache.DistributedCacheBase')

## DistributedCacheBase.SetValue<T>(string, Func<DistributedCacheEntryOptions,T>) Method

Store a value type against the specified key

```csharp
public System.Nullable<T> SetValue<T>(string key, System.Func<Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T> factory)
    where T : struct, System.ValueType, System.ValueType;
```
#### Type parameters

<a name='Pact.Cache.DistributedCacheBase.SetValue_T_(string,System.Func_Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T_).T'></a>

`T`
#### Parameters

<a name='Pact.Cache.DistributedCacheBase.SetValue_T_(string,System.Func_Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T_).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

<a name='Pact.Cache.DistributedCacheBase.SetValue_T_(string,System.Func_Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T_).factory'></a>

`factory` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions 'Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[T](Pact.Cache.DistributedCacheBase.SetValue_T_(string,System.Func_Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T_).md#Pact.Cache.DistributedCacheBase.SetValue_T_(string,System.Func_Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T_).T 'Pact.Cache.DistributedCacheBase.SetValue<T>(string, System.Func<Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T>).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')

Implements [SetValue&lt;T&gt;(string, Func&lt;DistributedCacheEntryOptions,T&gt;)](Pact.Cache.IDistributedCacheService.SetValue_T_(string,System.Func_Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T_).md 'Pact.Cache.IDistributedCacheService.SetValue<T>(string, System.Func<Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T>)')

#### Returns
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[T](Pact.Cache.DistributedCacheBase.SetValue_T_(string,System.Func_Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T_).md#Pact.Cache.DistributedCacheBase.SetValue_T_(string,System.Func_Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T_).T 'Pact.Cache.DistributedCacheBase.SetValue<T>(string, System.Func<Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T>).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')

### Remarks
Does NOT internally serialize to JSON