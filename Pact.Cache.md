<a name='assembly'></a>
# Pact.Cache

## Contents

- [DistributedCacheService](#T-Pact-Cache-DistributedCacheService 'Pact.Cache.DistributedCacheService')
- [IDistributedCacheService](#T-Pact-Cache-IDistributedCacheService 'Pact.Cache.IDistributedCacheService')
  - [Get(key)](#M-Pact-Cache-IDistributedCacheService-Get-System-String- 'Pact.Cache.IDistributedCacheService.Get(System.String)')
  - [GetAsync(key)](#M-Pact-Cache-IDistributedCacheService-GetAsync-System-String- 'Pact.Cache.IDistributedCacheService.GetAsync(System.String)')
  - [GetAsync\`\`1(key)](#M-Pact-Cache-IDistributedCacheService-GetAsync``1-System-String- 'Pact.Cache.IDistributedCacheService.GetAsync``1(System.String)')
  - [GetOrCreate(key,factory)](#M-Pact-Cache-IDistributedCacheService-GetOrCreate-System-String,System-Func{Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions,System-String}- 'Pact.Cache.IDistributedCacheService.GetOrCreate(System.String,System.Func{Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.String})')
  - [GetOrCreateAsync(key,factory)](#M-Pact-Cache-IDistributedCacheService-GetOrCreateAsync-System-String,System-Func{Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions,System-Threading-Tasks-Task{System-String}}- 'Pact.Cache.IDistributedCacheService.GetOrCreateAsync(System.String,System.Func{Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task{System.String}})')
  - [GetOrCreateAsync\`\`1(key,factory)](#M-Pact-Cache-IDistributedCacheService-GetOrCreateAsync``1-System-String,System-Func{Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions,System-Threading-Tasks-Task{``0}}- 'Pact.Cache.IDistributedCacheService.GetOrCreateAsync``1(System.String,System.Func{Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task{``0}})')
  - [GetOrCreate\`\`1(key,factory)](#M-Pact-Cache-IDistributedCacheService-GetOrCreate``1-System-String,System-Func{Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions,``0}- 'Pact.Cache.IDistributedCacheService.GetOrCreate``1(System.String,System.Func{Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,``0})')
  - [Get\`\`1(key)](#M-Pact-Cache-IDistributedCacheService-Get``1-System-String- 'Pact.Cache.IDistributedCacheService.Get``1(System.String)')
  - [Remove(keys)](#M-Pact-Cache-IDistributedCacheService-Remove-System-String[]- 'Pact.Cache.IDistributedCacheService.Remove(System.String[])')
  - [RemoveAsync(keys)](#M-Pact-Cache-IDistributedCacheService-RemoveAsync-System-String[]- 'Pact.Cache.IDistributedCacheService.RemoveAsync(System.String[])')
  - [Set(key,value,options)](#M-Pact-Cache-IDistributedCacheService-Set-System-String,System-String,Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions- 'Pact.Cache.IDistributedCacheService.Set(System.String,System.String,Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions)')
  - [Set(key,factory)](#M-Pact-Cache-IDistributedCacheService-Set-System-String,System-Func{Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions,System-String}- 'Pact.Cache.IDistributedCacheService.Set(System.String,System.Func{Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.String})')
  - [SetAsync(key,value,options)](#M-Pact-Cache-IDistributedCacheService-SetAsync-System-String,System-String,Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions- 'Pact.Cache.IDistributedCacheService.SetAsync(System.String,System.String,Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions)')
  - [SetAsync(key,factory)](#M-Pact-Cache-IDistributedCacheService-SetAsync-System-String,System-Func{Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions,System-Threading-Tasks-Task{System-String}}- 'Pact.Cache.IDistributedCacheService.SetAsync(System.String,System.Func{Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task{System.String}})')
  - [SetAsync\`\`1(key,value,options)](#M-Pact-Cache-IDistributedCacheService-SetAsync``1-System-String,``0,Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions- 'Pact.Cache.IDistributedCacheService.SetAsync``1(System.String,``0,Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions)')
  - [SetAsync\`\`1(key,factory)](#M-Pact-Cache-IDistributedCacheService-SetAsync``1-System-String,System-Func{Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions,System-Threading-Tasks-Task{``0}}- 'Pact.Cache.IDistributedCacheService.SetAsync``1(System.String,System.Func{Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task{``0}})')
  - [Set\`\`1(key,value,options)](#M-Pact-Cache-IDistributedCacheService-Set``1-System-String,``0,Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions- 'Pact.Cache.IDistributedCacheService.Set``1(System.String,``0,Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions)')
  - [Set\`\`1(key,factory)](#M-Pact-Cache-IDistributedCacheService-Set``1-System-String,System-Func{Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions,``0}- 'Pact.Cache.IDistributedCacheService.Set``1(System.String,System.Func{Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,``0})')

<a name='T-Pact-Cache-DistributedCacheService'></a>
## DistributedCacheService `type`

##### Namespace

Pact.Cache

##### Summary

*Inherit from parent.*

<a name='T-Pact-Cache-IDistributedCacheService'></a>
## IDistributedCacheService `type`

##### Namespace

Pact.Cache

##### Summary

Provides a wrapper around the default DistributedCache to add common functionality

<a name='M-Pact-Cache-IDistributedCacheService-Get-System-String-'></a>
### Get(key) `method`

##### Summary

Get the string value of a specified key

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-Pact-Cache-IDistributedCacheService-GetAsync-System-String-'></a>
### GetAsync(key) `method`

##### Summary

Retrieves an string value against the specified key

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-Pact-Cache-IDistributedCacheService-GetAsync``1-System-String-'></a>
### GetAsync\`\`1(key) `method`

##### Summary

Retrieves an object from json format against the specified key

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Pact-Cache-IDistributedCacheService-GetOrCreate-System-String,System-Func{Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions,System-String}-'></a>
### GetOrCreate(key,factory) `method`

##### Summary

Retrieves or creates a string value against the specified key

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| factory | [System.Func{Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.String}') |  |

<a name='M-Pact-Cache-IDistributedCacheService-GetOrCreateAsync-System-String,System-Func{Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions,System-Threading-Tasks-Task{System-String}}-'></a>
### GetOrCreateAsync(key,factory) `method`

##### Summary

Retrieves or creates a string value against the specified key

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| factory | [System.Func{Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task{System.String}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task{System.String}}') |  |

<a name='M-Pact-Cache-IDistributedCacheService-GetOrCreateAsync``1-System-String,System-Func{Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions,System-Threading-Tasks-Task{``0}}-'></a>
### GetOrCreateAsync\`\`1(key,factory) `method`

##### Summary

Retrieves or creates an object in json format against the specified key

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| factory | [System.Func{Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task{\`\`0}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task{``0}}') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Pact-Cache-IDistributedCacheService-GetOrCreate``1-System-String,System-Func{Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions,``0}-'></a>
### GetOrCreate\`\`1(key,factory) `method`

##### Summary

Retrieves or creates an object in json format against the specified key

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| factory | [System.Func{Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,``0}') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Pact-Cache-IDistributedCacheService-Get``1-System-String-'></a>
### Get\`\`1(key) `method`

##### Summary

Get the value of a specified key and convert it to an object

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Pact-Cache-IDistributedCacheService-Remove-System-String[]-'></a>
### Remove(keys) `method`

##### Summary

Remove specified keys

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keys | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') |  |

<a name='M-Pact-Cache-IDistributedCacheService-RemoveAsync-System-String[]-'></a>
### RemoveAsync(keys) `method`

##### Summary

Remove specified keys

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keys | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') |  |

<a name='M-Pact-Cache-IDistributedCacheService-Set-System-String,System-String,Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-'></a>
### Set(key,value,options) `method`

##### Summary

Store a string value against the specified key

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| options | [Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions](#T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions 'Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions') |  |

<a name='M-Pact-Cache-IDistributedCacheService-Set-System-String,System-Func{Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions,System-String}-'></a>
### Set(key,factory) `method`

##### Summary

Store a string value against the specified key

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| factory | [System.Func{Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.String}') |  |

<a name='M-Pact-Cache-IDistributedCacheService-SetAsync-System-String,System-String,Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-'></a>
### SetAsync(key,value,options) `method`

##### Summary

Store a string value against the specified key

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| options | [Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions](#T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions 'Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions') |  |

<a name='M-Pact-Cache-IDistributedCacheService-SetAsync-System-String,System-Func{Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions,System-Threading-Tasks-Task{System-String}}-'></a>
### SetAsync(key,factory) `method`

##### Summary

Store a string value against the specified key

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| factory | [System.Func{Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task{System.String}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task{System.String}}') |  |

<a name='M-Pact-Cache-IDistributedCacheService-SetAsync``1-System-String,``0,Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-'></a>
### SetAsync\`\`1(key,value,options) `method`

##### Summary

Convert an object to a json string and store it against the specified key

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| value | [\`\`0](#T-``0 '``0') |  |
| options | [Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions](#T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions 'Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Pact-Cache-IDistributedCacheService-SetAsync``1-System-String,System-Func{Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions,System-Threading-Tasks-Task{``0}}-'></a>
### SetAsync\`\`1(key,factory) `method`

##### Summary

Convert an object to a json string and store it against the specified key

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| factory | [System.Func{Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task{\`\`0}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,System.Threading.Tasks.Task{``0}}') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Pact-Cache-IDistributedCacheService-Set``1-System-String,``0,Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions-'></a>
### Set\`\`1(key,value,options) `method`

##### Summary

Convert an object to a json string and store it against the specified key

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| value | [\`\`0](#T-``0 '``0') |  |
| options | [Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions](#T-Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions 'Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Pact-Cache-IDistributedCacheService-Set``1-System-String,System-Func{Microsoft-Extensions-Caching-Distributed-DistributedCacheEntryOptions,``0}-'></a>
### Set\`\`1(key,factory) `method`

##### Summary

Convert an object to a json string and store it against the specified key

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| factory | [System.Func{Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{Microsoft.Extensions.Caching.Distributed.DistributedCacheEntryOptions,``0}') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |
