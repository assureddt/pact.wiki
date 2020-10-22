#### [Pact.Sms](Pact-Sms-Index 'Pact.Sms-Index')
### [Pact.Sms](Pact-Sms 'Pact.Sms')
## ISmsSender Interface
Abstraction for an SMS (and optionally Voice) delivery service  
```csharp
public interface ISmsSender
```
Derived  
&#8627; [TwilioSmsSender](Pact-Sms-TwilioSmsSender 'Pact.Sms.TwilioSmsSender')  
### Properties
- [SupportsVoice](Pact-Sms-ISmsSender-SupportsVoice 'Pact.Sms.ISmsSender.SupportsVoice')
### Methods
- [SendSmsAsync(string, string)](Pact-Sms-ISmsSender-SendSmsAsync(string-string) 'Pact.Sms.ISmsSender.SendSmsAsync(string, string)')
- [SendVoiceAsync(string, string)](Pact-Sms-ISmsSender-SendVoiceAsync(string-string) 'Pact.Sms.ISmsSender.SendVoiceAsync(string, string)')
