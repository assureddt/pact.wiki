#### [Pact.Cache](Pact.Cache-Index.md 'Pact.Cache-Index')
### [Pact.Cache](Pact.Cache.md 'Pact.Cache').[IDistributedCacheService](Pact.Cache.IDistributedCacheService.md 'Pact.Cache.IDistributedCacheService')

## IDistributedCacheService.GetOrCreate<T>(string, Func<DistributedCacheEntryOptions,T>, JsonSerializerOptions) Method

Retrieves or creates a reference type in json format against the specified key

```csharp
T GetOrCreate<T>(string key, System.Func<Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T> factory, System.Text.Json.JsonSerializerOptions jsonOptions=null)
    where T : class;
```
#### Type parameters

<a name='Pact.Cache.IDistributedCacheService.GetOrCreate_T_(string,System.Func_Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T_,System.Text.Json.JsonSerializerOptions).T'></a>

`T`
#### Parameters

<a name='Pact.Cache.IDistributedCacheService.GetOrCreate_T_(string,System.Func_Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T_,System.Text.Json.JsonSerializerOptions).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

<a name='Pact.Cache.IDistributedCacheService.GetOrCreate_T_(string,System.Func_Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T_,System.Text.Json.JsonSerializerOptions).factory'></a>

`factory` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions 'Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[T](Pact.Cache.IDistributedCacheService.GetOrCreate_T_(string,System.Func_Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T_,System.Text.Json.JsonSerializerOptions).md#Pact.Cache.IDistributedCacheService.GetOrCreate_T_(string,System.Func_Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T_,System.Text.Json.JsonSerializerOptions).T 'Pact.Cache.IDistributedCacheService.GetOrCreate<T>(string, System.Func<Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T>, System.Text.Json.JsonSerializerOptions).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')

<a name='Pact.Cache.IDistributedCacheService.GetOrCreate_T_(string,System.Func_Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T_,System.Text.Json.JsonSerializerOptions).jsonOptions'></a>

`jsonOptions` [System.Text.Json.JsonSerializerOptions](https://docs.microsoft.com/en-us/dotnet/api/System.Text.Json.JsonSerializerOptions 'System.Text.Json.JsonSerializerOptions')

Optional options to override the default STJ ones

#### Returns
[T](Pact.Cache.IDistributedCacheService.GetOrCreate_T_(string,System.Func_Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T_,System.Text.Json.JsonSerializerOptions).md#Pact.Cache.IDistributedCacheService.GetOrCreate_T_(string,System.Func_Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T_,System.Text.Json.JsonSerializerOptions).T 'Pact.Cache.IDistributedCacheService.GetOrCreate<T>(string, System.Func<Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T>, System.Text.Json.JsonSerializerOptions).T')

### Remarks
Internally (de)serializes (from)/to JSON