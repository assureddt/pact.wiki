#### [Pact.MessageBus](Pact-MessageBus-Index 'Pact.MessageBus-Index')
### [Pact.MessageBus](Pact-MessageBus 'Pact.MessageBus').[MessageBusRPCListener&lt;T1,T2&gt;](Pact-MessageBus-MessageBusRPCListener-T1-T2- 'Pact.MessageBus.MessageBusRPCListener&lt;T1,T2&gt;')
## MessageBusRPCListener&lt;T1,T2&gt;.ProcessMessage(System.IServiceProvider, T1) Method
Message processing handler (RPC)  
```csharp
public abstract System.Threading.Tasks.Task<T2> ProcessMessage(System.IServiceProvider services, T1 message);
```
#### Parameters
<a name='Pact-MessageBus-MessageBusRPCListener-T1-T2--ProcessMessage(System-IServiceProvider-T1)-services'></a>
`services` [System.IServiceProvider](https://docs.microsoft.com/en-us/dotnet/api/System.IServiceProvider 'System.IServiceProvider')  
A scoped service provider for this message  
  
<a name='Pact-MessageBus-MessageBusRPCListener-T1-T2--ProcessMessage(System-IServiceProvider-T1)-message'></a>
`message` [T1](Pact-MessageBus-MessageBusRPCListener-T1-T2-#Pact-MessageBus-MessageBusRPCListener-T1-T2--T1 'Pact.MessageBus.MessageBusRPCListener&lt;T1,T2&gt;.T1')  
The message object  
  
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[T2](Pact-MessageBus-MessageBusRPCListener-T1-T2-#Pact-MessageBus-MessageBusRPCListener-T1-T2--T2 'Pact.MessageBus.MessageBusRPCListener&lt;T1,T2&gt;.T2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
The result object of the message call  
