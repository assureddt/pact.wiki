#### [Pact.Cache](Pact.Cache-Index.md 'Pact.Cache-Index')
### [Pact.Cache](Pact.Cache.md 'Pact.Cache')

## DistributedCacheService Class

Provides a wrapper around the default DistributedCache to add common functionality

```csharp
public class DistributedCacheService : Pact.Cache.DistributedCacheBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [DistributedCacheBase](Pact.Cache.DistributedCacheBase.md 'Pact.Cache.DistributedCacheBase') &#129106; DistributedCacheService

| Methods | |
| :--- | :--- |
| [Get&lt;T&gt;(string, JsonSerializerOptions)](Pact.Cache.DistributedCacheService.Get_T_(string,System.Text.Json.JsonSerializerOptions).md 'Pact.Cache.DistributedCacheService.Get<T>(string, System.Text.Json.JsonSerializerOptions)') | Get the value of a specified key and convert it to a reference type |
| [GetAsync&lt;T&gt;(string, JsonSerializerOptions)](Pact.Cache.DistributedCacheService.GetAsync_T_(string,System.Text.Json.JsonSerializerOptions).md 'Pact.Cache.DistributedCacheService.GetAsync<T>(string, System.Text.Json.JsonSerializerOptions)') | Retrieves a reference type from json format against the specified key |
| [GetValue&lt;T&gt;(string)](Pact.Cache.DistributedCacheService.GetValue_T_(string).md 'Pact.Cache.DistributedCacheService.GetValue<T>(string)') | Get the value type of a specified key |
| [GetValueAsync&lt;T&gt;(string)](Pact.Cache.DistributedCacheService.GetValueAsync_T_(string).md 'Pact.Cache.DistributedCacheService.GetValueAsync<T>(string)') | Retrieves a value type against the specified key |
| [Remove(string[])](Pact.Cache.DistributedCacheService.Remove(string[]).md 'Pact.Cache.DistributedCacheService.Remove(string[])') | Remove specified keys |
| [RemoveAsync(string[])](Pact.Cache.DistributedCacheService.RemoveAsync(string[]).md 'Pact.Cache.DistributedCacheService.RemoveAsync(string[])') | Remove specified keys |
| [Set&lt;T&gt;(string, T, DistributedCacheEntryOptions, JsonSerializerOptions)](Pact.Cache.DistributedCacheService.Set_T_(string,T,Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Text.Json.JsonSerializerOptions).md 'Pact.Cache.DistributedCacheService.Set<T>(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions, System.Text.Json.JsonSerializerOptions)') | Convert a reference type to a json string and store it against the specified key |
| [SetAsync&lt;T&gt;(string, T, DistributedCacheEntryOptions, JsonSerializerOptions)](Pact.Cache.DistributedCacheService.SetAsync_T_(string,T,Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Text.Json.JsonSerializerOptions).md 'Pact.Cache.DistributedCacheService.SetAsync<T>(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions, System.Text.Json.JsonSerializerOptions)') | Convert a reference type to a json string and store it against the specified key |
| [SetValue&lt;T&gt;(string, T, DistributedCacheEntryOptions)](Pact.Cache.DistributedCacheService.SetValue_T_(string,T,Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions).md 'Pact.Cache.DistributedCacheService.SetValue<T>(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions)') | Store a value type against the specified key |
| [SetValueAsync&lt;T&gt;(string, T, DistributedCacheEntryOptions)](Pact.Cache.DistributedCacheService.SetValueAsync_T_(string,T,Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions).md 'Pact.Cache.DistributedCacheService.SetValueAsync<T>(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions)') | Store a value type against the specified key |
