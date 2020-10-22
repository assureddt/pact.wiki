#### [Pact.MessageBus](Pact-MessageBus-Index 'Pact.MessageBus-Index')
### [Pact.MessageBus](Pact-MessageBus 'Pact.MessageBus').[IMessageBusSender](Pact-MessageBus-IMessageBusSender 'Pact.MessageBus.IMessageBusSender')
## IMessageBusSender.SendRPCAsync&lt;T&gt;(object, string, string) Method
Sends the item to the key and exchange combination and waits for a response  
```csharp
System.Threading.Tasks.Task<T> SendRPCAsync<T>(object item, string exchange, string key)
    where T : class;
```
#### Type parameters
<a name='Pact-MessageBus-IMessageBusSender-SendRPCAsync-T-(object-string-string)-T'></a>
`T`  
  
  
#### Parameters
<a name='Pact-MessageBus-IMessageBusSender-SendRPCAsync-T-(object-string-string)-item'></a>
`item` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
  
  
<a name='Pact-MessageBus-IMessageBusSender-SendRPCAsync-T-(object-string-string)-exchange'></a>
`exchange` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
<a name='Pact-MessageBus-IMessageBusSender-SendRPCAsync-T-(object-string-string)-key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[T](#Pact-MessageBus-IMessageBusSender-SendRPCAsync-T-(object-string-string)-T 'Pact.MessageBus.IMessageBusSender.SendRPCAsync&lt;T&gt;(object, string, string).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
  
