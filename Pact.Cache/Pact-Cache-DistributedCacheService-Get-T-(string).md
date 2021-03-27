#### [Pact.Cache](Pact-Cache-Index 'Pact.Cache-Index')
### [Pact.Cache](Pact-Cache 'Pact.Cache').[DistributedCacheService](Pact-Cache-DistributedCacheService 'Pact.Cache.DistributedCacheService')
## DistributedCacheService.Get&lt;T&gt;(string) Method
Get the value of a specified key and convert it to a reference type  
```csharp
public T Get<T>(string key)
    where T : class;
```
#### Type parameters
<a name='Pact-Cache-DistributedCacheService-Get-T-(string)-T'></a>
`T`  
  
  
#### Parameters
<a name='Pact-Cache-DistributedCacheService-Get-T-(string)-key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
#### Returns
[T](#Pact-Cache-DistributedCacheService-Get-T-(string)-T 'Pact.Cache.DistributedCacheService.Get&lt;T&gt;(string).T')  
  
### Remarks
Internally deserializes from JSON  
