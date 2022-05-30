#### [Pact.RabbitMQ](Pact.RabbitMQ-Index.md 'Pact.RabbitMQ-Index')
### [Pact.RabbitMQ](Pact.RabbitMQ.md 'Pact.RabbitMQ')

## MessageBusListener<T> Class

A basic class used to listen for events

```csharp
public abstract class MessageBusListener<T> :
Pact.RabbitMQ.IMessageBusListener
    where T : class
```
#### Type parameters

<a name='Pact.RabbitMQ.MessageBusListener_T_.T'></a>

`T`

Type of object received in messages

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; MessageBusListener<T>

Implements [IMessageBusListener](Pact.RabbitMQ.IMessageBusListener.md 'Pact.RabbitMQ.IMessageBusListener')

| Methods | |
| :--- | :--- |
| [ProcessMessage(IServiceProvider, T)](Pact.RabbitMQ.MessageBusListener_T_.ProcessMessage(System.IServiceProvider,T).md 'Pact.RabbitMQ.MessageBusListener<T>.ProcessMessage(System.IServiceProvider, T)') | Message processing handler (non-RPC) |
| [Setup(IMessageBusClient)](Pact.RabbitMQ.MessageBusListener_T_.Setup(Pact.RabbitMQ.IMessageBusClient).md 'Pact.RabbitMQ.MessageBusListener<T>.Setup(Pact.RabbitMQ.IMessageBusClient)') | Set up the message bus listener |
