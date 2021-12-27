#### [Pact.RabbitMQ](Pact-RabbitMQ-Index 'Pact.RabbitMQ-Index')
### [Pact.RabbitMQ](Pact-RabbitMQ 'Pact.RabbitMQ')
## IMessageBusSender Interface
Defines handler for sending messages  
```csharp
public interface IMessageBusSender
```

Derived  
&#8627; [FakeMessageBusSender](Pact-RabbitMQ-Fakes-FakeMessageBusSender 'Pact.RabbitMQ.Fakes.FakeMessageBusSender')  
&#8627; [MessageBusSender](Pact-RabbitMQ-MessageBusSender 'Pact.RabbitMQ.MessageBusSender')  

| Methods | |
| :--- | :--- |
| [Send(object, string, string)](Pact-RabbitMQ-IMessageBusSender-Send(object-string-string) 'Pact.RabbitMQ.IMessageBusSender.Send(object, string, string)') | Sends a basic fire and forget message<br/> |
| [SendRPCAsync&lt;T&gt;(object, string, string)](Pact-RabbitMQ-IMessageBusSender-SendRPCAsync-T-(object-string-string) 'Pact.RabbitMQ.IMessageBusSender.SendRPCAsync&lt;T&gt;(object, string, string)') | Sends a message and waits for a response<br/> |
