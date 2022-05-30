#### [Pact.Cache](Pact.Cache-Index.md 'Pact.Cache-Index')
### [Pact.Cache](Pact.Cache.md 'Pact.Cache').[DistributedCacheService](Pact.Cache.DistributedCacheService.md 'Pact.Cache.DistributedCacheService')

## DistributedCacheService.Get<T>(string, JsonSerializerOptions) Method

Get the value of a specified key and convert it to a reference type

```csharp
public override T Get<T>(string key, System.Text.Json.JsonSerializerOptions jsonOptions=null)
    where T : class;
```
#### Type parameters

<a name='Pact.Cache.DistributedCacheService.Get_T_(string,System.Text.Json.JsonSerializerOptions).T'></a>

`T`
#### Parameters

<a name='Pact.Cache.DistributedCacheService.Get_T_(string,System.Text.Json.JsonSerializerOptions).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

<a name='Pact.Cache.DistributedCacheService.Get_T_(string,System.Text.Json.JsonSerializerOptions).jsonOptions'></a>

`jsonOptions` [System.Text.Json.JsonSerializerOptions](https://docs.microsoft.com/en-us/dotnet/api/System.Text.Json.JsonSerializerOptions 'System.Text.Json.JsonSerializerOptions')

Optional options to override the default STJ ones

Implements [Get&lt;T&gt;(string, JsonSerializerOptions)](Pact.Cache.IDistributedCacheService.Get_T_(string,System.Text.Json.JsonSerializerOptions).md 'Pact.Cache.IDistributedCacheService.Get<T>(string, System.Text.Json.JsonSerializerOptions)')

#### Returns
[T](Pact.Cache.DistributedCacheService.Get_T_(string,System.Text.Json.JsonSerializerOptions).md#Pact.Cache.DistributedCacheService.Get_T_(string,System.Text.Json.JsonSerializerOptions).T 'Pact.Cache.DistributedCacheService.Get<T>(string, System.Text.Json.JsonSerializerOptions).T')

### Remarks
Internally deserializes from JSON