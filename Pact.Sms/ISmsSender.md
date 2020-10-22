#### [Pact.Sms](./Index.md 'Index')
### [Pact.Sms](./Pact-Sms.md 'Pact.Sms')
## ISmsSender Interface
Abstraction for an SMS (and optionally Voice) delivery service  
```csharp
public interface ISmsSender
```
Derived  
&#8627; [TwilioSmsSender](./TwilioSmsSender.md 'Pact.Sms.TwilioSmsSender')  
### Properties
- [SupportsVoice](./ISmsSender-SupportsVoice.md 'Pact.Sms.ISmsSender.SupportsVoice')
### Methods
- [SendSmsAsync(string, string)](./ISmsSender-SendSmsAsync(string-string).md 'Pact.Sms.ISmsSender.SendSmsAsync(string, string)')
- [SendVoiceAsync(string, string)](./ISmsSender-SendVoiceAsync(string-string).md 'Pact.Sms.ISmsSender.SendVoiceAsync(string, string)')
