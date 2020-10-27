#### [Pact.RabbitMQ](Pact-RabbitMQ-Index 'Pact.RabbitMQ-Index')
### [Pact.RabbitMQ](Pact-RabbitMQ 'Pact.RabbitMQ').[IMessageBusSender](Pact-RabbitMQ-IMessageBusSender 'Pact.RabbitMQ.IMessageBusSender')
## IMessageBusSender.Send(object, string, string) Method
Sends a basic fire and forget message  
```csharp
void Send(object item, string exchange, string key);
```
#### Parameters
<a name='Pact-RabbitMQ-IMessageBusSender-Send(object-string-string)-item'></a>
`item` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
object to be sent  
  
<a name='Pact-RabbitMQ-IMessageBusSender-Send(object-string-string)-exchange'></a>
`exchange` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
the bucket to send it too  
  
<a name='Pact-RabbitMQ-IMessageBusSender-Send(object-string-string)-key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
the message routing key  
  
