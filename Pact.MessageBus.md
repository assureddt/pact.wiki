<a name='assembly'></a>
# Pact.MessageBus

## Contents

- [IMessageBusListener](#T-Pact-MessageBus-IMessageBusListener 'Pact.MessageBus.IMessageBusListener')
  - [Setup(client)](#M-Pact-MessageBus-IMessageBusListener-Setup-Pact-MessageBus-IMessageBusClient- 'Pact.MessageBus.IMessageBusListener.Setup(Pact.MessageBus.IMessageBusClient)')
- [IMessageBusSender](#T-Pact-MessageBus-IMessageBusSender 'Pact.MessageBus.IMessageBusSender')
  - [Send(item,exchange,key)](#M-Pact-MessageBus-IMessageBusSender-Send-System-Object,System-String,System-String- 'Pact.MessageBus.IMessageBusSender.Send(System.Object,System.String,System.String)')
  - [SendRPCAsync\`\`1(item,exchange,key)](#M-Pact-MessageBus-IMessageBusSender-SendRPCAsync``1-System-Object,System-String,System-String- 'Pact.MessageBus.IMessageBusSender.SendRPCAsync``1(System.Object,System.String,System.String)')
- [MessageBusListener\`1](#T-Pact-MessageBus-MessageBusListener`1 'Pact.MessageBus.MessageBusListener`1')
  - [ProcessMessage(services,message)](#M-Pact-MessageBus-MessageBusListener`1-ProcessMessage-System-IServiceProvider,`0- 'Pact.MessageBus.MessageBusListener`1.ProcessMessage(System.IServiceProvider,`0)')
- [MessageBusRPCListener\`2](#T-Pact-MessageBus-MessageBusRPCListener`2 'Pact.MessageBus.MessageBusRPCListener`2')
  - [ProcessMessage(services,message)](#M-Pact-MessageBus-MessageBusRPCListener`2-ProcessMessage-System-IServiceProvider,`0- 'Pact.MessageBus.MessageBusRPCListener`2.ProcessMessage(System.IServiceProvider,`0)')
- [ServiceCollectionExtensions](#T-Pact-MessageBus-ServiceCollectionExtensions 'Pact.MessageBus.ServiceCollectionExtensions')
  - [AddMessageBusClient(services)](#M-Pact-MessageBus-ServiceCollectionExtensions-AddMessageBusClient-Microsoft-Extensions-DependencyInjection-IServiceCollection- 'Pact.MessageBus.ServiceCollectionExtensions.AddMessageBusClient(Microsoft.Extensions.DependencyInjection.IServiceCollection)')
  - [AddMessageBusService(services)](#M-Pact-MessageBus-ServiceCollectionExtensions-AddMessageBusService-Microsoft-Extensions-DependencyInjection-IServiceCollection- 'Pact.MessageBus.ServiceCollectionExtensions.AddMessageBusService(Microsoft.Extensions.DependencyInjection.IServiceCollection)')

<a name='T-Pact-MessageBus-IMessageBusListener'></a>
## IMessageBusListener `type`

##### Namespace

Pact.MessageBus

<a name='M-Pact-MessageBus-IMessageBusListener-Setup-Pact-MessageBus-IMessageBusClient-'></a>
### Setup(client) `method`

##### Summary

Set up the message bus listener

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| client | [Pact.MessageBus.IMessageBusClient](#T-Pact-MessageBus-IMessageBusClient 'Pact.MessageBus.IMessageBusClient') |  |

<a name='T-Pact-MessageBus-IMessageBusSender'></a>
## IMessageBusSender `type`

##### Namespace

Pact.MessageBus

<a name='M-Pact-MessageBus-IMessageBusSender-Send-System-Object,System-String,System-String-'></a>
### Send(item,exchange,key) `method`

##### Summary

Sends the item to the key and exchange combination

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') |  |
| exchange | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-Pact-MessageBus-IMessageBusSender-SendRPCAsync``1-System-Object,System-String,System-String-'></a>
### SendRPCAsync\`\`1(item,exchange,key) `method`

##### Summary

Sends the item to the key and exchange combination and waits for a response

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') |  |
| exchange | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='T-Pact-MessageBus-MessageBusListener`1'></a>
## MessageBusListener\`1 `type`

##### Namespace

Pact.MessageBus

<a name='M-Pact-MessageBus-MessageBusListener`1-ProcessMessage-System-IServiceProvider,`0-'></a>
### ProcessMessage(services,message) `method`

##### Summary

Message processing handler (non-RPC)

##### Returns

Task completion result

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| services | [System.IServiceProvider](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IServiceProvider 'System.IServiceProvider') | A scoped service provider for this message |
| message | [\`0](#T-`0 '`0') | The message object |

<a name='T-Pact-MessageBus-MessageBusRPCListener`2'></a>
## MessageBusRPCListener\`2 `type`

##### Namespace

Pact.MessageBus

<a name='M-Pact-MessageBus-MessageBusRPCListener`2-ProcessMessage-System-IServiceProvider,`0-'></a>
### ProcessMessage(services,message) `method`

##### Summary

Message processing handler (RPC)

##### Returns

The result object of the message call

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| services | [System.IServiceProvider](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IServiceProvider 'System.IServiceProvider') | A scoped service provider for this message |
| message | [\`0](#T-`0 '`0') | The message object |

<a name='T-Pact-MessageBus-ServiceCollectionExtensions'></a>
## ServiceCollectionExtensions `type`

##### Namespace

Pact.MessageBus

<a name='M-Pact-MessageBus-ServiceCollectionExtensions-AddMessageBusClient-Microsoft-Extensions-DependencyInjection-IServiceCollection-'></a>
### AddMessageBusClient(services) `method`

##### Summary

Sets up message bus service with required dependencies

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| services | [Microsoft.Extensions.DependencyInjection.IServiceCollection](#T-Microsoft-Extensions-DependencyInjection-IServiceCollection 'Microsoft.Extensions.DependencyInjection.IServiceCollection') |  |

<a name='M-Pact-MessageBus-ServiceCollectionExtensions-AddMessageBusService-Microsoft-Extensions-DependencyInjection-IServiceCollection-'></a>
### AddMessageBusService(services) `method`

##### Summary

Sets up message bus service with required dependencies

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| services | [Microsoft.Extensions.DependencyInjection.IServiceCollection](#T-Microsoft-Extensions-DependencyInjection-IServiceCollection 'Microsoft.Extensions.DependencyInjection.IServiceCollection') |  |
