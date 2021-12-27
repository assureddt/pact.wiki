#### [Pact.Sms](Pact-Sms-Index 'Pact.Sms-Index')
### [Pact.Sms](Pact-Sms 'Pact.Sms')
## ISmsSender Interface
Abstraction for an SMS (and optionally Voice) delivery service  
```csharp
public interface ISmsSender
```

Derived  
&#8627; [TwilioSmsSender](Pact-Sms-TwilioSmsSender 'Pact.Sms.TwilioSmsSender')  

| Properties | |
| :--- | :--- |
| [SupportsVoice](Pact-Sms-ISmsSender-SupportsVoice 'Pact.Sms.ISmsSender.SupportsVoice') | Indicates that the [SendVoiceAsync(string, string)](Pact-Sms-ISmsSender-SendVoiceAsync(string-string) 'Pact.Sms.ISmsSender.SendVoiceAsync(string, string)') call is supported<br/> |

| Methods | |
| :--- | :--- |
| [SendSmsAsync(string, string)](Pact-Sms-ISmsSender-SendSmsAsync(string-string) 'Pact.Sms.ISmsSender.SendSmsAsync(string, string)') | Sends an SMS to the provided number using the underlying delivery service<br/> |
| [SendVoiceAsync(string, string)](Pact-Sms-ISmsSender-SendVoiceAsync(string-string) 'Pact.Sms.ISmsSender.SendVoiceAsync(string, string)') | Negotiates a callback endpoint with a voice message service to communicate an audible message to a user<br/>The callback URL itself typically identifies/includes the content to be communicated when they arrive<br/> |
