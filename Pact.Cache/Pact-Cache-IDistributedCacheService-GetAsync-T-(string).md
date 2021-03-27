#### [Pact.Cache](Pact-Cache-Index 'Pact.Cache-Index')
### [Pact.Cache](Pact-Cache 'Pact.Cache').[IDistributedCacheService](Pact-Cache-IDistributedCacheService 'Pact.Cache.IDistributedCacheService')
## IDistributedCacheService.GetAsync&lt;T&gt;(string) Method
Retrieves a reference type from json format against the specified key  
```csharp
System.Threading.Tasks.Task<T> GetAsync<T>(string key)
    where T : class;
```
#### Type parameters
<a name='Pact-Cache-IDistributedCacheService-GetAsync-T-(string)-T'></a>
`T`  
  
  
#### Parameters
<a name='Pact-Cache-IDistributedCacheService-GetAsync-T-(string)-key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[T](#Pact-Cache-IDistributedCacheService-GetAsync-T-(string)-T 'Pact.Cache.IDistributedCacheService.GetAsync&lt;T&gt;(string).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
  
### Remarks
Internally deserializes from JSON  
