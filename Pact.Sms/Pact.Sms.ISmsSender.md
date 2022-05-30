#### [Pact.Sms](Pact.Sms-Index.md 'Pact.Sms-Index')
### [Pact.Sms](Pact.Sms.md 'Pact.Sms')

## ISmsSender Interface

Abstraction for an SMS (and optionally Voice) delivery service

```csharp
public interface ISmsSender
```

Derived  
&#8627; [TwilioSmsSender](Pact.Sms.TwilioSmsSender.md 'Pact.Sms.TwilioSmsSender')

| Properties | |
| :--- | :--- |
| [SupportsVoice](Pact.Sms.ISmsSender.SupportsVoice.md 'Pact.Sms.ISmsSender.SupportsVoice') | Indicates that the [SendVoiceAsync(string, string)](Pact.Sms.ISmsSender.SendVoiceAsync(string,string).md 'Pact.Sms.ISmsSender.SendVoiceAsync(string, string)') call is supported |

| Methods | |
| :--- | :--- |
| [SendSmsAsync(string, string)](Pact.Sms.ISmsSender.SendSmsAsync(string,string).md 'Pact.Sms.ISmsSender.SendSmsAsync(string, string)') | Sends an SMS to the provided number using the underlying delivery service |
| [SendVoiceAsync(string, string)](Pact.Sms.ISmsSender.SendVoiceAsync(string,string).md 'Pact.Sms.ISmsSender.SendVoiceAsync(string, string)') | Negotiates a callback endpoint with a voice message service to communicate an audible message to a user<br/>The callback URL itself typically identifies/includes the content to be communicated when they arrive |
