#### [Pact.Cache](Pact-Cache-Index 'Pact.Cache-Index')
### [Pact.Cache](Pact-Cache 'Pact.Cache')
## DualLayerCacheService Class
Provides a wrapper around the default DistributedCache to add common functionality  
```csharp
public class DualLayerCacheService : Pact.Cache.DistributedCacheBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [DistributedCacheBase](Pact-Cache-DistributedCacheBase 'Pact.Cache.DistributedCacheBase') &#129106; DualLayerCacheService  

| Methods | |
| :--- | :--- |
| [Get&lt;T&gt;(string, JsonSerializerOptions)](Pact-Cache-DualLayerCacheService-Get-T-(string-System-Text-Json-JsonSerializerOptions) 'Pact.Cache.DualLayerCacheService.Get&lt;T&gt;(string, System.Text.Json.JsonSerializerOptions)') | Get the value of a specified key and convert it to a reference type<br/> |
| [GetAsync&lt;T&gt;(string, JsonSerializerOptions)](Pact-Cache-DualLayerCacheService-GetAsync-T-(string-System-Text-Json-JsonSerializerOptions) 'Pact.Cache.DualLayerCacheService.GetAsync&lt;T&gt;(string, System.Text.Json.JsonSerializerOptions)') | Retrieves a reference type from json format against the specified key<br/> |
| [GetMemoryRetention(DistributedCacheEntryOptions)](Pact-Cache-DualLayerCacheService-GetMemoryRetention(Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions) 'Pact.Cache.DualLayerCacheService.GetMemoryRetention(Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions)') | Ensures the in-memory retention is not beyond the provided distributed options<br/> |
| [GetValue&lt;T&gt;(string)](Pact-Cache-DualLayerCacheService-GetValue-T-(string) 'Pact.Cache.DualLayerCacheService.GetValue&lt;T&gt;(string)') | Get the value type of a specified key<br/> |
| [GetValueAsync&lt;T&gt;(string)](Pact-Cache-DualLayerCacheService-GetValueAsync-T-(string) 'Pact.Cache.DualLayerCacheService.GetValueAsync&lt;T&gt;(string)') | Retrieves a value type against the specified key<br/> |
| [Remove(string[])](Pact-Cache-DualLayerCacheService-Remove(string--) 'Pact.Cache.DualLayerCacheService.Remove(string[])') | Remove specified keys<br/> |
| [RemoveAsync(string[])](Pact-Cache-DualLayerCacheService-RemoveAsync(string--) 'Pact.Cache.DualLayerCacheService.RemoveAsync(string[])') | Remove specified keys<br/> |
| [Set&lt;T&gt;(string, T, DistributedCacheEntryOptions, JsonSerializerOptions)](Pact-Cache-DualLayerCacheService-Set-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Text-Json-JsonSerializerOptions) 'Pact.Cache.DualLayerCacheService.Set&lt;T&gt;(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions, System.Text.Json.JsonSerializerOptions)') | Convert a reference type to a json string and store it against the specified key<br/> |
| [SetAsync&lt;T&gt;(string, T, DistributedCacheEntryOptions, JsonSerializerOptions)](Pact-Cache-DualLayerCacheService-SetAsync-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Text-Json-JsonSerializerOptions) 'Pact.Cache.DualLayerCacheService.SetAsync&lt;T&gt;(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions, System.Text.Json.JsonSerializerOptions)') | Convert a reference type to a json string and store it against the specified key<br/> |
| [SetValue&lt;T&gt;(string, T, DistributedCacheEntryOptions)](Pact-Cache-DualLayerCacheService-SetValue-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions) 'Pact.Cache.DualLayerCacheService.SetValue&lt;T&gt;(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions)') | Store a value type against the specified key<br/> |
| [SetValueAsync&lt;T&gt;(string, T, DistributedCacheEntryOptions)](Pact-Cache-DualLayerCacheService-SetValueAsync-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions) 'Pact.Cache.DualLayerCacheService.SetValueAsync&lt;T&gt;(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions)') | Store a value type against the specified key<br/> |
