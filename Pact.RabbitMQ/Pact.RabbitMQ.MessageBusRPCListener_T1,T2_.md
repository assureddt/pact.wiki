#### [Pact.RabbitMQ](Pact.RabbitMQ-Index.md 'Pact.RabbitMQ-Index')
### [Pact.RabbitMQ](Pact.RabbitMQ.md 'Pact.RabbitMQ')

## MessageBusRPCListener<T1,T2> Class

A basic class used to listen for RPC events

```csharp
public abstract class MessageBusRPCListener<T1,T2> :
Pact.RabbitMQ.IMessageBusListener
    where T1 : class
    where T2 : class
```
#### Type parameters

<a name='Pact.RabbitMQ.MessageBusRPCListener_T1,T2_.T1'></a>

`T1`

Type of object received in messages

<a name='Pact.RabbitMQ.MessageBusRPCListener_T1,T2_.T2'></a>

`T2`

Type of object sent as a response

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; MessageBusRPCListener<T1,T2>

Implements [IMessageBusListener](Pact.RabbitMQ.IMessageBusListener.md 'Pact.RabbitMQ.IMessageBusListener')

| Methods | |
| :--- | :--- |
| [ProcessMessage(IServiceProvider, T1)](Pact.RabbitMQ.MessageBusRPCListener_T1,T2_.ProcessMessage(System.IServiceProvider,T1).md 'Pact.RabbitMQ.MessageBusRPCListener<T1,T2>.ProcessMessage(System.IServiceProvider, T1)') | Message processing handler (RPC) |
