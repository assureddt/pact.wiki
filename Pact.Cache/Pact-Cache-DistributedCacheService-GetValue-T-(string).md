#### [Pact.Cache](Pact-Cache-Index 'Pact.Cache-Index')
### [Pact.Cache](Pact-Cache 'Pact.Cache').[DistributedCacheService](Pact-Cache-DistributedCacheService 'Pact.Cache.DistributedCacheService')
## DistributedCacheService.GetValue&lt;T&gt;(string) Method
Get the value type of a specified key  
```csharp
public override System.Nullable<T> GetValue<T>(string key)
    where T : struct;
```
#### Type parameters
<a name='Pact-Cache-DistributedCacheService-GetValue-T-(string)-T'></a>
`T`  
  
#### Parameters
<a name='Pact-Cache-DistributedCacheService-GetValue-T-(string)-key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
#### Returns
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[T](Pact-Cache-DistributedCacheService-GetValue-T-(string)#Pact-Cache-DistributedCacheService-GetValue-T-(string)-T 'Pact.Cache.DistributedCacheService.GetValue&lt;T&gt;(string).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  

Implements [GetValue<T>(string)](Pact-Cache-IDistributedCacheService-GetValue-T-(string) 'Pact.Cache.IDistributedCacheService.GetValue&lt;T&gt;(string)')  
### Remarks
Does NOT internally deserialize from JSON
