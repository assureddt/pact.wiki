#### [Pact.Cache](Pact-Cache-Index 'Pact.Cache-Index')
### [Pact.Cache](Pact-Cache 'Pact.Cache').[IDistributedCacheService](Pact-Cache-IDistributedCacheService 'Pact.Cache.IDistributedCacheService')
## IDistributedCacheService.Get&lt;T&gt;(string) Method
Get the value of a specified key and convert it to a reference type  
```csharp
T Get<T>(string key)
    where T : class;
```
#### Type parameters
<a name='Pact-Cache-IDistributedCacheService-Get-T-(string)-T'></a>
`T`  
  
  
#### Parameters
<a name='Pact-Cache-IDistributedCacheService-Get-T-(string)-key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
#### Returns
[T](#Pact-Cache-IDistributedCacheService-Get-T-(string)-T 'Pact.Cache.IDistributedCacheService.Get&lt;T&gt;(string).T')  
  
### Remarks
Internally deserializes from JSON  
