#### [Pact.RabbitMQ](Pact-RabbitMQ-Index 'Pact.RabbitMQ-Index')
### [Pact.RabbitMQ](Pact-RabbitMQ 'Pact.RabbitMQ').[MessageBusListener&lt;T&gt;](Pact-RabbitMQ-MessageBusListener-T- 'Pact.RabbitMQ.MessageBusListener&lt;T&gt;')
## MessageBusListener&lt;T&gt;.ProcessMessage(System.IServiceProvider, T) Method
Message processing handler (non-RPC)  
```csharp
public abstract System.Threading.Tasks.Task ProcessMessage(System.IServiceProvider services, T message);
```
#### Parameters
<a name='Pact-RabbitMQ-MessageBusListener-T--ProcessMessage(System-IServiceProvider-T)-services'></a>
`services` [System.IServiceProvider](https://docs.microsoft.com/en-us/dotnet/api/System.IServiceProvider 'System.IServiceProvider')  
A scoped service provider for this message  
  
<a name='Pact-RabbitMQ-MessageBusListener-T--ProcessMessage(System-IServiceProvider-T)-message'></a>
`message` [T](Pact-RabbitMQ-MessageBusListener-T-#Pact-RabbitMQ-MessageBusListener-T--T 'Pact.RabbitMQ.MessageBusListener&lt;T&gt;.T')  
The message object  
  
#### Returns
[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')  
Task completion result  
