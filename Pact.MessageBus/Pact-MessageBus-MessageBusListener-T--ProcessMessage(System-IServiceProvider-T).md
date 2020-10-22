#### [Pact.MessageBus](Pact-MessageBus-Index 'Pact.MessageBus-Index')
### [Pact.MessageBus](Pact-MessageBus 'Pact.MessageBus').[MessageBusListener&lt;T&gt;](Pact-MessageBus-MessageBusListener-T- 'Pact.MessageBus.MessageBusListener&lt;T&gt;')
## MessageBusListener&lt;T&gt;.ProcessMessage(System.IServiceProvider, T) Method
Message processing handler (non-RPC)  
```csharp
public abstract System.Threading.Tasks.Task ProcessMessage(System.IServiceProvider services, T message);
```
#### Parameters
<a name='Pact-MessageBus-MessageBusListener-T--ProcessMessage(System-IServiceProvider-T)-services'></a>
`services` [System.IServiceProvider](https://docs.microsoft.com/en-us/dotnet/api/System.IServiceProvider 'System.IServiceProvider')  
A scoped service provider for this message  
  
<a name='Pact-MessageBus-MessageBusListener-T--ProcessMessage(System-IServiceProvider-T)-message'></a>
`message` [T](Pact-MessageBus-MessageBusListener-T-#Pact-MessageBus-MessageBusListener-T--T 'Pact.MessageBus.MessageBusListener&lt;T&gt;.T')  
The message object  
  
#### Returns
[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')  
Task completion result  
