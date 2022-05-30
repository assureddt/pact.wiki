#### [Pact.Cache](Pact.Cache-Index.md 'Pact.Cache-Index')
### [Pact.Cache](Pact.Cache.md 'Pact.Cache')

## DualLayerCacheService Class

Provides a wrapper around the default DistributedCache to add common functionality

```csharp
public class DualLayerCacheService : Pact.Cache.DistributedCacheBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [DistributedCacheBase](Pact.Cache.DistributedCacheBase.md 'Pact.Cache.DistributedCacheBase') &#129106; DualLayerCacheService

| Methods | |
| :--- | :--- |
| [Get&lt;T&gt;(string, JsonSerializerOptions)](Pact.Cache.DualLayerCacheService.Get_T_(string,System.Text.Json.JsonSerializerOptions).md 'Pact.Cache.DualLayerCacheService.Get<T>(string, System.Text.Json.JsonSerializerOptions)') | Get the value of a specified key and convert it to a reference type |
| [GetAsync&lt;T&gt;(string, JsonSerializerOptions)](Pact.Cache.DualLayerCacheService.GetAsync_T_(string,System.Text.Json.JsonSerializerOptions).md 'Pact.Cache.DualLayerCacheService.GetAsync<T>(string, System.Text.Json.JsonSerializerOptions)') | Retrieves a reference type from json format against the specified key |
| [GetMemoryRetention(DistributedCacheEntryOptions)](Pact.Cache.DualLayerCacheService.GetMemoryRetention(Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions).md 'Pact.Cache.DualLayerCacheService.GetMemoryRetention(Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions)') | Ensures the in-memory retention is not beyond the provided distributed options |
| [GetValue&lt;T&gt;(string)](Pact.Cache.DualLayerCacheService.GetValue_T_(string).md 'Pact.Cache.DualLayerCacheService.GetValue<T>(string)') | Get the value type of a specified key |
| [GetValueAsync&lt;T&gt;(string)](Pact.Cache.DualLayerCacheService.GetValueAsync_T_(string).md 'Pact.Cache.DualLayerCacheService.GetValueAsync<T>(string)') | Retrieves a value type against the specified key |
| [Remove(string[])](Pact.Cache.DualLayerCacheService.Remove(string[]).md 'Pact.Cache.DualLayerCacheService.Remove(string[])') | Remove specified keys |
| [RemoveAsync(string[])](Pact.Cache.DualLayerCacheService.RemoveAsync(string[]).md 'Pact.Cache.DualLayerCacheService.RemoveAsync(string[])') | Remove specified keys |
| [Set&lt;T&gt;(string, T, DistributedCacheEntryOptions, JsonSerializerOptions)](Pact.Cache.DualLayerCacheService.Set_T_(string,T,Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Text.Json.JsonSerializerOptions).md 'Pact.Cache.DualLayerCacheService.Set<T>(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions, System.Text.Json.JsonSerializerOptions)') | Convert a reference type to a json string and store it against the specified key |
| [SetAsync&lt;T&gt;(string, T, DistributedCacheEntryOptions, JsonSerializerOptions)](Pact.Cache.DualLayerCacheService.SetAsync_T_(string,T,Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Text.Json.JsonSerializerOptions).md 'Pact.Cache.DualLayerCacheService.SetAsync<T>(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions, System.Text.Json.JsonSerializerOptions)') | Convert a reference type to a json string and store it against the specified key |
| [SetValue&lt;T&gt;(string, T, DistributedCacheEntryOptions)](Pact.Cache.DualLayerCacheService.SetValue_T_(string,T,Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions).md 'Pact.Cache.DualLayerCacheService.SetValue<T>(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions)') | Store a value type against the specified key |
| [SetValueAsync&lt;T&gt;(string, T, DistributedCacheEntryOptions)](Pact.Cache.DualLayerCacheService.SetValueAsync_T_(string,T,Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions).md 'Pact.Cache.DualLayerCacheService.SetValueAsync<T>(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions)') | Store a value type against the specified key |
