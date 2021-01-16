#### [Pact.Sms](Pact-Sms-Index 'Pact.Sms-Index')
### [Pact.Sms](Pact-Sms 'Pact.Sms')
## TwilioSmsSender Class
An SMS & Voice service implementation using Twilio (https://www.twilio.com/)  
For docs on implementing the voice endpoint, refer to: https://www.twilio.com/docs/voice/tutorials/how-to-respond-to-incoming-phone-calls-csharp  
```csharp
public class TwilioSmsSender :
Pact.Sms.ISmsSender
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TwilioSmsSender  

Implements [ISmsSender](Pact-Sms-ISmsSender 'Pact.Sms.ISmsSender')  
### Properties
- [SupportsVoice](Pact-Sms-TwilioSmsSender-SupportsVoice 'Pact.Sms.TwilioSmsSender.SupportsVoice')
### Methods
- [SendSmsAsync(string, string)](Pact-Sms-TwilioSmsSender-SendSmsAsync(string-string) 'Pact.Sms.TwilioSmsSender.SendSmsAsync(string, string)')
- [SendVoiceAsync(string, string)](Pact-Sms-TwilioSmsSender-SendVoiceAsync(string-string) 'Pact.Sms.TwilioSmsSender.SendVoiceAsync(string, string)')
