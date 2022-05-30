#### [Pact.Cache](Pact-Cache-Index 'Pact.Cache-Index')
### [Pact.Cache](Pact-Cache 'Pact.Cache').[DistributedCacheBase](Pact-Cache-DistributedCacheBase 'Pact.Cache.DistributedCacheBase')
## DistributedCacheBase.GetOrCreate&lt;T&gt;(string, Func&lt;DistributedCacheEntryOptions,T&gt;, JsonSerializerOptions) Method
Retrieves or creates a reference type in json format against the specified key  
```csharp
public T GetOrCreate<T>(string key, System.Func<Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T> factory, System.Text.Json.JsonSerializerOptions jsonOptions=null)
    where T : class;
```
#### Type parameters
<a name='Pact-Cache-DistributedCacheBase-GetOrCreate-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-T--System-Text-Json-JsonSerializerOptions)-T'></a>
`T`  
  
#### Parameters
<a name='Pact-Cache-DistributedCacheBase-GetOrCreate-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-T--System-Text-Json-JsonSerializerOptions)-key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='Pact-Cache-DistributedCacheBase-GetOrCreate-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-T--System-Text-Json-JsonSerializerOptions)-factory'></a>
`factory` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions 'Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[T](Pact-Cache-DistributedCacheBase-GetOrCreate-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-T--System-Text-Json-JsonSerializerOptions)#Pact-Cache-DistributedCacheBase-GetOrCreate-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-T--System-Text-Json-JsonSerializerOptions)-T 'Pact.Cache.DistributedCacheBase.GetOrCreate&lt;T&gt;(string, System.Func&lt;Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T&gt;, System.Text.Json.JsonSerializerOptions).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
  
<a name='Pact-Cache-DistributedCacheBase-GetOrCreate-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-T--System-Text-Json-JsonSerializerOptions)-jsonOptions'></a>
`jsonOptions` [System.Text.Json.JsonSerializerOptions](https://docs.microsoft.com/en-us/dotnet/api/System.Text.Json.JsonSerializerOptions 'System.Text.Json.JsonSerializerOptions')  
Optional options to override the default STJ ones
  
#### Returns
[T](Pact-Cache-DistributedCacheBase-GetOrCreate-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-T--System-Text-Json-JsonSerializerOptions)#Pact-Cache-DistributedCacheBase-GetOrCreate-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-T--System-Text-Json-JsonSerializerOptions)-T 'Pact.Cache.DistributedCacheBase.GetOrCreate&lt;T&gt;(string, System.Func&lt;Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T&gt;, System.Text.Json.JsonSerializerOptions).T')  

Implements [GetOrCreate<T>(string, Func<DistributedCacheEntryOptions,T>, JsonSerializerOptions)](Pact-Cache-IDistributedCacheService-GetOrCreate-T-(string-System-Func-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-T--System-Text-Json-JsonSerializerOptions) 'Pact.Cache.IDistributedCacheService.GetOrCreate&lt;T&gt;(string, System.Func&lt;Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,T&gt;, System.Text.Json.JsonSerializerOptions)')  
### Remarks
Internally (de)serializes (from)/to JSON
