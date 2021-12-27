#### [Pact.Cache](Pact-Cache-Index 'Pact.Cache-Index')
### [Pact.Cache](Pact-Cache 'Pact.Cache')
## DistributedCacheService Class
Provides a wrapper around the default DistributedCache to add common functionality  
```csharp
public class DistributedCacheService : Pact.Cache.DistributedCacheBase
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [DistributedCacheBase](Pact-Cache-DistributedCacheBase 'Pact.Cache.DistributedCacheBase') &#129106; DistributedCacheService  

| Methods | |
| :--- | :--- |
| [Get&lt;T&gt;(string, JsonSerializerOptions)](Pact-Cache-DistributedCacheService-Get-T-(string-System-Text-Json-JsonSerializerOptions) 'Pact.Cache.DistributedCacheService.Get&lt;T&gt;(string, System.Text.Json.JsonSerializerOptions)') | Get the value of a specified key and convert it to a reference type<br/> |
| [GetAsync&lt;T&gt;(string, JsonSerializerOptions)](Pact-Cache-DistributedCacheService-GetAsync-T-(string-System-Text-Json-JsonSerializerOptions) 'Pact.Cache.DistributedCacheService.GetAsync&lt;T&gt;(string, System.Text.Json.JsonSerializerOptions)') | Retrieves a reference type from json format against the specified key<br/> |
| [GetValue&lt;T&gt;(string)](Pact-Cache-DistributedCacheService-GetValue-T-(string) 'Pact.Cache.DistributedCacheService.GetValue&lt;T&gt;(string)') | Get the value type of a specified key<br/> |
| [GetValueAsync&lt;T&gt;(string)](Pact-Cache-DistributedCacheService-GetValueAsync-T-(string) 'Pact.Cache.DistributedCacheService.GetValueAsync&lt;T&gt;(string)') | Retrieves a value type against the specified key<br/> |
| [Remove(string[])](Pact-Cache-DistributedCacheService-Remove(string--) 'Pact.Cache.DistributedCacheService.Remove(string[])') | Remove specified keys<br/> |
| [RemoveAsync(string[])](Pact-Cache-DistributedCacheService-RemoveAsync(string--) 'Pact.Cache.DistributedCacheService.RemoveAsync(string[])') | Remove specified keys<br/> |
| [Set&lt;T&gt;(string, T, DistributedCacheEntryOptions, JsonSerializerOptions)](Pact-Cache-DistributedCacheService-Set-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Text-Json-JsonSerializerOptions) 'Pact.Cache.DistributedCacheService.Set&lt;T&gt;(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions, System.Text.Json.JsonSerializerOptions)') | Convert a reference type to a json string and store it against the specified key<br/> |
| [SetAsync&lt;T&gt;(string, T, DistributedCacheEntryOptions, JsonSerializerOptions)](Pact-Cache-DistributedCacheService-SetAsync-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-System-Text-Json-JsonSerializerOptions) 'Pact.Cache.DistributedCacheService.SetAsync&lt;T&gt;(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions, System.Text.Json.JsonSerializerOptions)') | Convert a reference type to a json string and store it against the specified key<br/> |
| [SetValue&lt;T&gt;(string, T, DistributedCacheEntryOptions)](Pact-Cache-DistributedCacheService-SetValue-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions) 'Pact.Cache.DistributedCacheService.SetValue&lt;T&gt;(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions)') | Store a value type against the specified key<br/> |
| [SetValueAsync&lt;T&gt;(string, T, DistributedCacheEntryOptions)](Pact-Cache-DistributedCacheService-SetValueAsync-T-(string-T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions) 'Pact.Cache.DistributedCacheService.SetValueAsync&lt;T&gt;(string, T, Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions)') | Store a value type against the specified key<br/> |
