#### [Pact.RabbitMQ](Pact-RabbitMQ-Index 'Pact.RabbitMQ-Index')
### [Pact.RabbitMQ](Pact-RabbitMQ 'Pact.RabbitMQ')
## MessageBusListener&lt;T&gt; Class
A basic class used to listen for events  
```csharp
public abstract class MessageBusListener<T> :
Pact.RabbitMQ.IMessageBusListener
    where T : class
```
#### Type parameters
<a name='Pact-RabbitMQ-MessageBusListener-T--T'></a>
`T`  
Type of object received in messages
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; MessageBusListener&lt;T&gt;  

Implements [IMessageBusListener](Pact-RabbitMQ-IMessageBusListener 'Pact.RabbitMQ.IMessageBusListener')  

| Methods | |
| :--- | :--- |
| [ProcessMessage(IServiceProvider, T)](Pact-RabbitMQ-MessageBusListener-T--ProcessMessage(System-IServiceProvider-T) 'Pact.RabbitMQ.MessageBusListener&lt;T&gt;.ProcessMessage(System.IServiceProvider, T)') | Message processing handler (non-RPC)<br/> |
| [Setup(IMessageBusClient)](Pact-RabbitMQ-MessageBusListener-T--Setup(Pact-RabbitMQ-IMessageBusClient) 'Pact.RabbitMQ.MessageBusListener&lt;T&gt;.Setup(Pact.RabbitMQ.IMessageBusClient)') | Set up the message bus listener<br/> |
