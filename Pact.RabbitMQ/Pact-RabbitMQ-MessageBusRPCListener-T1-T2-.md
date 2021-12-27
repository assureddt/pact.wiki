#### [Pact.RabbitMQ](Pact-RabbitMQ-Index 'Pact.RabbitMQ-Index')
### [Pact.RabbitMQ](Pact-RabbitMQ 'Pact.RabbitMQ')
## MessageBusRPCListener&lt;T1,T2&gt; Class
A basic class used to listen for RPC events  
```csharp
public abstract class MessageBusRPCListener<T1,T2> :
Pact.RabbitMQ.IMessageBusListener
    where T1 : class
    where T2 : class
```
#### Type parameters
<a name='Pact-RabbitMQ-MessageBusRPCListener-T1-T2--T1'></a>
`T1`  
Type of object received in messages
  
<a name='Pact-RabbitMQ-MessageBusRPCListener-T1-T2--T2'></a>
`T2`  
Type of object sent as a response
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; MessageBusRPCListener&lt;T1,T2&gt;  

Implements [IMessageBusListener](Pact-RabbitMQ-IMessageBusListener 'Pact.RabbitMQ.IMessageBusListener')  

| Methods | |
| :--- | :--- |
| [ProcessMessage(IServiceProvider, T1)](Pact-RabbitMQ-MessageBusRPCListener-T1-T2--ProcessMessage(System-IServiceProvider-T1) 'Pact.RabbitMQ.MessageBusRPCListener&lt;T1,T2&gt;.ProcessMessage(System.IServiceProvider, T1)') | Message processing handler (RPC)<br/> |
