#### [Pact.Cache](Pact.Cache-Index.md 'Pact.Cache-Index')
### [Pact.Cache](Pact.Cache.md 'Pact.Cache').[DistributedCacheService](Pact.Cache.DistributedCacheService.md 'Pact.Cache.DistributedCacheService')

## DistributedCacheService.GetValueAsync<T>(string) Method

Retrieves a value type against the specified key

```csharp
public override System.Threading.Tasks.Task<System.Nullable<T>> GetValueAsync<T>(string key)
    where T : struct, System.ValueType, System.ValueType;
```
#### Type parameters

<a name='Pact.Cache.DistributedCacheService.GetValueAsync_T_(string).T'></a>

`T`
#### Parameters

<a name='Pact.Cache.DistributedCacheService.GetValueAsync_T_(string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Implements [GetValueAsync&lt;T&gt;(string)](Pact.Cache.IDistributedCacheService.GetValueAsync_T_(string).md 'Pact.Cache.IDistributedCacheService.GetValueAsync<T>(string)')

#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[T](Pact.Cache.DistributedCacheService.GetValueAsync_T_(string).md#Pact.Cache.DistributedCacheService.GetValueAsync_T_(string).T 'Pact.Cache.DistributedCacheService.GetValueAsync<T>(string).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')

### Remarks
Does NOT internally deserialize from JSON