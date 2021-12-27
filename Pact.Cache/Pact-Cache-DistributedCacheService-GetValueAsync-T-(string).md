#### [Pact.Cache](Pact-Cache-Index 'Pact.Cache-Index')
### [Pact.Cache](Pact-Cache 'Pact.Cache').[DistributedCacheService](Pact-Cache-DistributedCacheService 'Pact.Cache.DistributedCacheService')
## DistributedCacheService.GetValueAsync&lt;T&gt;(string) Method
Retrieves a value type against the specified key  
```csharp
public override System.Threading.Tasks.Task<System.Nullable<T>> GetValueAsync<T>(string key)
    where T : struct;
```
#### Type parameters
<a name='Pact-Cache-DistributedCacheService-GetValueAsync-T-(string)-T'></a>
`T`  
  
#### Parameters
<a name='Pact-Cache-DistributedCacheService-GetValueAsync-T-(string)-key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[T](Pact-Cache-DistributedCacheService-GetValueAsync-T-(string)#Pact-Cache-DistributedCacheService-GetValueAsync-T-(string)-T 'Pact.Cache.DistributedCacheService.GetValueAsync&lt;T&gt;(string).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  

Implements [GetValueAsync<T>(string)](Pact-Cache-IDistributedCacheService-GetValueAsync-T-(string) 'Pact.Cache.IDistributedCacheService.GetValueAsync&lt;T&gt;(string)')  
### Remarks
Does NOT internally deserialize from JSON
