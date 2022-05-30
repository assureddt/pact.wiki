#### [Pact.RabbitMQ](Pact.RabbitMQ-Index.md 'Pact.RabbitMQ-Index')
### [Pact.RabbitMQ](Pact.RabbitMQ.md 'Pact.RabbitMQ').[MessageBusRPCListener&lt;T1,T2&gt;](Pact.RabbitMQ.MessageBusRPCListener_T1,T2_.md 'Pact.RabbitMQ.MessageBusRPCListener<T1,T2>')

## MessageBusRPCListener<T1,T2>.ProcessMessage(IServiceProvider, T1) Method

Message processing handler (RPC)

```csharp
public abstract System.Threading.Tasks.Task<T2> ProcessMessage(System.IServiceProvider services, T1 message);
```
#### Parameters

<a name='Pact.RabbitMQ.MessageBusRPCListener_T1,T2_.ProcessMessage(System.IServiceProvider,T1).services'></a>

`services` [System.IServiceProvider](https://docs.microsoft.com/en-us/dotnet/api/System.IServiceProvider 'System.IServiceProvider')

A scoped service provider for this message

<a name='Pact.RabbitMQ.MessageBusRPCListener_T1,T2_.ProcessMessage(System.IServiceProvider,T1).message'></a>

`message` [T1](Pact.RabbitMQ.MessageBusRPCListener_T1,T2_.md#Pact.RabbitMQ.MessageBusRPCListener_T1,T2_.T1 'Pact.RabbitMQ.MessageBusRPCListener<T1,T2>.T1')

The message object

#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[T2](Pact.RabbitMQ.MessageBusRPCListener_T1,T2_.md#Pact.RabbitMQ.MessageBusRPCListener_T1,T2_.T2 'Pact.RabbitMQ.MessageBusRPCListener<T1,T2>.T2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
The result object of the message call