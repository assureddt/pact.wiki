#### [Pact.RabbitMQ](Pact-RabbitMQ-Index 'Pact.RabbitMQ-Index')
### [Pact.RabbitMQ](Pact-RabbitMQ 'Pact.RabbitMQ').[MessageBusSender](Pact-RabbitMQ-MessageBusSender 'Pact.RabbitMQ.MessageBusSender')
## MessageBusSender.SendRPCAsync&lt;T&gt;(object, string, string) Method
Sends a message and waits for a response  
```csharp
public System.Threading.Tasks.Task<T> SendRPCAsync<T>(object item, string exchange, string key)
    where T : class;
```
#### Type parameters
<a name='Pact-RabbitMQ-MessageBusSender-SendRPCAsync-T-(object-string-string)-T'></a>
`T`  
Expected return type
  
#### Parameters
<a name='Pact-RabbitMQ-MessageBusSender-SendRPCAsync-T-(object-string-string)-item'></a>
`item` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
object to be sent
  
<a name='Pact-RabbitMQ-MessageBusSender-SendRPCAsync-T-(object-string-string)-exchange'></a>
`exchange` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
the bucket to send it too
  
<a name='Pact-RabbitMQ-MessageBusSender-SendRPCAsync-T-(object-string-string)-key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
the message routing key
  
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[T](Pact-RabbitMQ-MessageBusSender-SendRPCAsync-T-(object-string-string)#Pact-RabbitMQ-MessageBusSender-SendRPCAsync-T-(object-string-string)-T 'Pact.RabbitMQ.MessageBusSender.SendRPCAsync&lt;T&gt;(object, string, string).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
instance of T

Implements [SendRPCAsync<T>(object, string, string)](Pact-RabbitMQ-IMessageBusSender-SendRPCAsync-T-(object-string-string) 'Pact.RabbitMQ.IMessageBusSender.SendRPCAsync&lt;T&gt;(object, string, string)')  
