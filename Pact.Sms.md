<a name='assembly'></a>
# Pact.Sms

## Contents

- [ISmsSender](#T-Pact-Sms-ISmsSender 'Pact.Sms.ISmsSender')
  - [SupportsVoice](#P-Pact-Sms-ISmsSender-SupportsVoice 'Pact.Sms.ISmsSender.SupportsVoice')
  - [SendSmsAsync(number,message)](#M-Pact-Sms-ISmsSender-SendSmsAsync-System-String,System-String- 'Pact.Sms.ISmsSender.SendSmsAsync(System.String,System.String)')
  - [SendVoiceAsync(number,callbackUrl)](#M-Pact-Sms-ISmsSender-SendVoiceAsync-System-String,System-String- 'Pact.Sms.ISmsSender.SendVoiceAsync(System.String,System.String)')

<a name='T-Pact-Sms-ISmsSender'></a>
## ISmsSender `type`

##### Namespace

Pact.Sms

##### Summary

Abstraction for an SMS (and optionally Voice) delivery service

<a name='P-Pact-Sms-ISmsSender-SupportsVoice'></a>
### SupportsVoice `property`

##### Summary

Indicates that the [SendVoiceAsync](#M-Pact-Sms-ISmsSender-SendVoiceAsync-System-String,System-String- 'Pact.Sms.ISmsSender.SendVoiceAsync(System.String,System.String)') call is supported

<a name='M-Pact-Sms-ISmsSender-SendSmsAsync-System-String,System-String-'></a>
### SendSmsAsync(number,message) `method`

##### Summary

Sends an SMS to the provided number using the underlying delivery service

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| number | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-Pact-Sms-ISmsSender-SendVoiceAsync-System-String,System-String-'></a>
### SendVoiceAsync(number,callbackUrl) `method`

##### Summary

Negotiates a callback endpoint with a voice message service to communicate an audible message to a user
The callback URL itself typically identifies/includes the content to be communicated when they arrive

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| number | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| callbackUrl | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
