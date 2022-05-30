#### [Pact.RabbitMQ](Pact.RabbitMQ-Index.md 'Pact.RabbitMQ-Index')
### [Pact.RabbitMQ](Pact.RabbitMQ.md 'Pact.RabbitMQ').[MessageBusClient](Pact.RabbitMQ.MessageBusClient.md 'Pact.RabbitMQ.MessageBusClient')

## MessageBusClient.SendError(byte[], string) Method

Sends errors to the defined error exchange

```csharp
public void SendError(byte[] data, string originalKey);
```
#### Parameters

<a name='Pact.RabbitMQ.MessageBusClient.SendError(byte[],string).data'></a>

`data` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')

<a name='Pact.RabbitMQ.MessageBusClient.SendError(byte[],string).originalKey'></a>

`originalKey` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Implements [SendError(byte[], string)](Pact.RabbitMQ.IMessageBusClient.SendError(byte[],string).md 'Pact.RabbitMQ.IMessageBusClient.SendError(byte[], string)')