#### [Pact.RabbitMQ](Pact.RabbitMQ-Index.md 'Pact.RabbitMQ-Index')
### [Pact.RabbitMQ](Pact.RabbitMQ.md 'Pact.RabbitMQ').[MessageBusSender](Pact.RabbitMQ.MessageBusSender.md 'Pact.RabbitMQ.MessageBusSender')

## MessageBusSender.Send(object, string, string) Method

Sends a basic fire and forget message

```csharp
public void Send(object item, string exchange, string key);
```
#### Parameters

<a name='Pact.RabbitMQ.MessageBusSender.Send(object,string,string).item'></a>

`item` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')

object to be sent

<a name='Pact.RabbitMQ.MessageBusSender.Send(object,string,string).exchange'></a>

`exchange` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

the bucket to send it too

<a name='Pact.RabbitMQ.MessageBusSender.Send(object,string,string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

the message routing key

Implements [Send(object, string, string)](Pact.RabbitMQ.IMessageBusSender.Send(object,string,string).md 'Pact.RabbitMQ.IMessageBusSender.Send(object, string, string)')