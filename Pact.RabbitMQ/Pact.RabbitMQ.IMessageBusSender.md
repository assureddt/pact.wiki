#### [Pact.RabbitMQ](Pact.RabbitMQ-Index.md 'Pact.RabbitMQ-Index')
### [Pact.RabbitMQ](Pact.RabbitMQ.md 'Pact.RabbitMQ')

## IMessageBusSender Interface

Defines handler for sending messages

```csharp
public interface IMessageBusSender
```

Derived  
&#8627; [FakeMessageBusSender](Pact.RabbitMQ.Fakes.FakeMessageBusSender.md 'Pact.RabbitMQ.Fakes.FakeMessageBusSender')  
&#8627; [MessageBusSender](Pact.RabbitMQ.MessageBusSender.md 'Pact.RabbitMQ.MessageBusSender')

| Methods | |
| :--- | :--- |
| [Send(object, string, string)](Pact.RabbitMQ.IMessageBusSender.Send(object,string,string).md 'Pact.RabbitMQ.IMessageBusSender.Send(object, string, string)') | Sends a basic fire and forget message |
| [SendRPCAsync&lt;T&gt;(object, string, string)](Pact.RabbitMQ.IMessageBusSender.SendRPCAsync_T_(object,string,string).md 'Pact.RabbitMQ.IMessageBusSender.SendRPCAsync<T>(object, string, string)') | Sends a message and waits for a response |
