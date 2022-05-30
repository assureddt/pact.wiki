#### [Pact.RabbitMQ](Pact.RabbitMQ-Index.md 'Pact.RabbitMQ-Index')
### [Pact.RabbitMQ](Pact.RabbitMQ.md 'Pact.RabbitMQ')

## MessageBusSender Class

Basic handler for sending messages

```csharp
public class MessageBusSender :
Pact.RabbitMQ.IMessageBusSender
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; MessageBusSender

Implements [IMessageBusSender](Pact.RabbitMQ.IMessageBusSender.md 'Pact.RabbitMQ.IMessageBusSender')

| Methods | |
| :--- | :--- |
| [Send(object, string, string)](Pact.RabbitMQ.MessageBusSender.Send(object,string,string).md 'Pact.RabbitMQ.MessageBusSender.Send(object, string, string)') | Sends a basic fire and forget message |
| [SendRPCAsync&lt;T&gt;(object, string, string)](Pact.RabbitMQ.MessageBusSender.SendRPCAsync_T_(object,string,string).md 'Pact.RabbitMQ.MessageBusSender.SendRPCAsync<T>(object, string, string)') | Sends a message and waits for a response |
