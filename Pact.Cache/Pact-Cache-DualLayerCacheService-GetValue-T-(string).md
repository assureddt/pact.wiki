#### [Pact.Cache](Pact-Cache-Index 'Pact.Cache-Index')
### [Pact.Cache](Pact-Cache 'Pact.Cache').[DualLayerCacheService](Pact-Cache-DualLayerCacheService 'Pact.Cache.DualLayerCacheService')
## DualLayerCacheService.GetValue&lt;T&gt;(string) Method
Get the value type of a specified key  
```csharp
public override System.Nullable<T> GetValue<T>(string key)
    where T : struct;
```
#### Type parameters
<a name='Pact-Cache-DualLayerCacheService-GetValue-T-(string)-T'></a>
`T`  
  
#### Parameters
<a name='Pact-Cache-DualLayerCacheService-GetValue-T-(string)-key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
#### Returns
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[T](Pact-Cache-DualLayerCacheService-GetValue-T-(string)#Pact-Cache-DualLayerCacheService-GetValue-T-(string)-T 'Pact.Cache.DualLayerCacheService.GetValue&lt;T&gt;(string).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  

Implements [GetValue<T>(string)](Pact-Cache-IDistributedCacheService-GetValue-T-(string) 'Pact.Cache.IDistributedCacheService.GetValue&lt;T&gt;(string)')  
### Remarks
Does NOT internally deserialize from JSON
