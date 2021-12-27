#### [Pact.RabbitMQ](Pact-RabbitMQ-Index 'Pact.RabbitMQ-Index')
### [Pact.RabbitMQ](Pact-RabbitMQ 'Pact.RabbitMQ')
## MessageBusSender Class
Basic handler for sending messages  
```csharp
public class MessageBusSender :
Pact.RabbitMQ.IMessageBusSender
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; MessageBusSender  

Implements [IMessageBusSender](Pact-RabbitMQ-IMessageBusSender 'Pact.RabbitMQ.IMessageBusSender')  

| Methods | |
| :--- | :--- |
| [Send(object, string, string)](Pact-RabbitMQ-MessageBusSender-Send(object-string-string) 'Pact.RabbitMQ.MessageBusSender.Send(object, string, string)') | Sends a basic fire and forget message<br/> |
| [SendRPCAsync&lt;T&gt;(object, string, string)](Pact-RabbitMQ-MessageBusSender-SendRPCAsync-T-(object-string-string) 'Pact.RabbitMQ.MessageBusSender.SendRPCAsync&lt;T&gt;(object, string, string)') | Sends a message and waits for a response<br/> |
