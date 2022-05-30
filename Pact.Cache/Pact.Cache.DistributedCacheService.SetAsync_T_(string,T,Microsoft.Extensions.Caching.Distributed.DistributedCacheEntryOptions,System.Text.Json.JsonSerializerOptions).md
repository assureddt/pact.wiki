#### [Pact.Cache](Pact.Cache-Index.md 'Pact.Cache-Index')
### [Pact.Cache](Pact.Cache.md 'Pact.Cache').[DistributedCacheService](Pact.Cache.DistributedCacheService.md 'Pact.Cache.DistributedCacheService')

## DistributedCacheService.SetAsync<T>(string, T, DistributedCacheEntryOptions, JsonSerializerOptions) Method

Convert a reference type to a json string and store it against the specified key

```csharp
public override System.Threading.Tasks.Task<T> SetAsync<T>(string key, T value, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions options, System.Text.Json.JsonSerializerOptions jsonOptions=null)
    where T : class;
```
#### Type parameters

<a name='Pact.Cache.DistributedCacheService.SetAsync_T_(string,T,Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Text.Json.JsonSerializerOptions).T'></a>

`T`
#### Parameters

<a name='Pact.Cache.DistributedCacheService.SetAsync_T_(string,T,Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Text.Json.JsonSerializerOptions).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

<a name='Pact.Cache.DistributedCacheService.SetAsync_T_(string,T,Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Text.Json.JsonSerializerOptions).value'></a>

`value` [T](Pact.Cache.DistributedCacheService.SetAsync_T_(string,T,Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Text.Json.JsonSerializerOptions).md#Pact.Cache.DistributedCacheService.SetAsync_T_(string,T,Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Text.Json.JsonSerializerOptions).T 'Pact.Cache.DistributedCacheService.SetAsync<T>(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions, System.Text.Json.JsonSerializerOptions).T')

<a name='Pact.Cache.DistributedCacheService.SetAsync_T_(string,T,Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Text.Json.JsonSerializerOptions).options'></a>

`options` [Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions 'Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions')

<a name='Pact.Cache.DistributedCacheService.SetAsync_T_(string,T,Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Text.Json.JsonSerializerOptions).jsonOptions'></a>

`jsonOptions` [System.Text.Json.JsonSerializerOptions](https://docs.microsoft.com/en-us/dotnet/api/System.Text.Json.JsonSerializerOptions 'System.Text.Json.JsonSerializerOptions')

Optional options to override the default STJ ones

Implements [SetAsync&lt;T&gt;(string, T, DistributedCacheEntryOptions, JsonSerializerOptions)](Pact.Cache.IDistributedCacheService.SetAsync_T_(string,T,Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Text.Json.JsonSerializerOptions).md 'Pact.Cache.IDistributedCacheService.SetAsync<T>(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions, System.Text.Json.JsonSerializerOptions)')

#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[T](Pact.Cache.DistributedCacheService.SetAsync_T_(string,T,Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Text.Json.JsonSerializerOptions).md#Pact.Cache.DistributedCacheService.SetAsync_T_(string,T,Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Text.Json.JsonSerializerOptions).T 'Pact.Cache.DistributedCacheService.SetAsync<T>(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions, System.Text.Json.JsonSerializerOptions).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')

### Remarks
Internally serializes to JSON