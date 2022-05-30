#### [Pact.Cache](Pact.Cache-Index.md 'Pact.Cache-Index')
### [Pact.Cache](Pact.Cache.md 'Pact.Cache').[DualLayerCacheService](Pact.Cache.DualLayerCacheService.md 'Pact.Cache.DualLayerCacheService')

## DualLayerCacheService.GetAsync<T>(string, JsonSerializerOptions) Method

Retrieves a reference type from json format against the specified key

```csharp
public override System.Threading.Tasks.Task<T> GetAsync<T>(string key, System.Text.Json.JsonSerializerOptions jsonOptions=null)
    where T : class;
```
#### Type parameters

<a name='Pact.Cache.DualLayerCacheService.GetAsync_T_(string,System.Text.Json.JsonSerializerOptions).T'></a>

`T`
#### Parameters

<a name='Pact.Cache.DualLayerCacheService.GetAsync_T_(string,System.Text.Json.JsonSerializerOptions).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

<a name='Pact.Cache.DualLayerCacheService.GetAsync_T_(string,System.Text.Json.JsonSerializerOptions).jsonOptions'></a>

`jsonOptions` [System.Text.Json.JsonSerializerOptions](https://docs.microsoft.com/en-us/dotnet/api/System.Text.Json.JsonSerializerOptions 'System.Text.Json.JsonSerializerOptions')

Optional options to override the default STJ ones

Implements [GetAsync&lt;T&gt;(string, JsonSerializerOptions)](Pact.Cache.IDistributedCacheService.GetAsync_T_(string,System.Text.Json.JsonSerializerOptions).md 'Pact.Cache.IDistributedCacheService.GetAsync<T>(string, System.Text.Json.JsonSerializerOptions)')

#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[T](Pact.Cache.DualLayerCacheService.GetAsync_T_(string,System.Text.Json.JsonSerializerOptions).md#Pact.Cache.DualLayerCacheService.GetAsync_T_(string,System.Text.Json.JsonSerializerOptions).T 'Pact.Cache.DualLayerCacheService.GetAsync<T>(string, System.Text.Json.JsonSerializerOptions).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')

### Remarks
Internally deserializes from JSON