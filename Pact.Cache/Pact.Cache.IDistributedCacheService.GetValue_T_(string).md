#### [Pact.Cache](Pact.Cache-Index.md 'Pact.Cache-Index')
### [Pact.Cache](Pact.Cache.md 'Pact.Cache').[IDistributedCacheService](Pact.Cache.IDistributedCacheService.md 'Pact.Cache.IDistributedCacheService')

## IDistributedCacheService.GetValue<T>(string) Method

Get the value type of a specified key

```csharp
System.Nullable<T> GetValue<T>(string key)
    where T : struct, System.ValueType, System.ValueType;
```
#### Type parameters

<a name='Pact.Cache.IDistributedCacheService.GetValue_T_(string).T'></a>

`T`
#### Parameters

<a name='Pact.Cache.IDistributedCacheService.GetValue_T_(string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

#### Returns
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[T](Pact.Cache.IDistributedCacheService.GetValue_T_(string).md#Pact.Cache.IDistributedCacheService.GetValue_T_(string).T 'Pact.Cache.IDistributedCacheService.GetValue<T>(string).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')

### Remarks
Does NOT internally deserialize from JSON