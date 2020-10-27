#### [Pact.RabbitMQ](Pact-RabbitMQ-Index 'Pact.RabbitMQ-Index')
### [Pact.RabbitMQ](Pact-RabbitMQ 'Pact.RabbitMQ').[MessageBusRPCListener&lt;T1,T2&gt;](Pact-RabbitMQ-MessageBusRPCListener-T1-T2- 'Pact.RabbitMQ.MessageBusRPCListener&lt;T1,T2&gt;')
## MessageBusRPCListener&lt;T1,T2&gt;.ProcessMessage(System.IServiceProvider, T1) Method
Message processing handler (RPC)  
```csharp
public abstract System.Threading.Tasks.Task<T2> ProcessMessage(System.IServiceProvider services, T1 message);
```
#### Parameters
<a name='Pact-RabbitMQ-MessageBusRPCListener-T1-T2--ProcessMessage(System-IServiceProvider-T1)-services'></a>
`services` [System.IServiceProvider](https://docs.microsoft.com/en-us/dotnet/api/System.IServiceProvider 'System.IServiceProvider')  
A scoped service provider for this message  
  
<a name='Pact-RabbitMQ-MessageBusRPCListener-T1-T2--ProcessMessage(System-IServiceProvider-T1)-message'></a>
`message` [T1](Pact-RabbitMQ-MessageBusRPCListener-T1-T2-#Pact-RabbitMQ-MessageBusRPCListener-T1-T2--T1 'Pact.RabbitMQ.MessageBusRPCListener&lt;T1,T2&gt;.T1')  
The message object  
  
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[T2](Pact-RabbitMQ-MessageBusRPCListener-T1-T2-#Pact-RabbitMQ-MessageBusRPCListener-T1-T2--T2 'Pact.RabbitMQ.MessageBusRPCListener&lt;T1,T2&gt;.T2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
The result object of the message call  
