#### [Pact.RabbitMQ](Pact.RabbitMQ-Index.md 'Pact.RabbitMQ-Index')
### [Pact.RabbitMQ](Pact.RabbitMQ.md 'Pact.RabbitMQ').[MessageBusListener&lt;T&gt;](Pact.RabbitMQ.MessageBusListener_T_.md 'Pact.RabbitMQ.MessageBusListener<T>')

## MessageBusListener<T>.ProcessMessage(IServiceProvider, T) Method

Message processing handler (non-RPC)

```csharp
public abstract System.Threading.Tasks.Task ProcessMessage(System.IServiceProvider services, T message);
```
#### Parameters

<a name='Pact.RabbitMQ.MessageBusListener_T_.ProcessMessage(System.IServiceProvider,T).services'></a>

`services` [System.IServiceProvider](https://docs.microsoft.com/en-us/dotnet/api/System.IServiceProvider 'System.IServiceProvider')

A scoped service provider for this message

<a name='Pact.RabbitMQ.MessageBusListener_T_.ProcessMessage(System.IServiceProvider,T).message'></a>

`message` [T](Pact.RabbitMQ.MessageBusListener_T_.md#Pact.RabbitMQ.MessageBusListener_T_.T 'Pact.RabbitMQ.MessageBusListener<T>.T')

The message object

#### Returns
[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')  
Task completion result