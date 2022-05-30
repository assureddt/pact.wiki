#### [Pact.Sms](Pact.Sms-Index.md 'Pact.Sms-Index')
### [Pact.Sms](Pact.Sms.md 'Pact.Sms')

## TwilioSmsSender Class

An SMS & Voice service implementation using Twilio (https://www.twilio.com/)  
For docs on implementing the voice endpoint, refer to: https://www.twilio.com/docs/voice/tutorials/how-to-respond-to-incoming-phone-calls-csharp

```csharp
public class TwilioSmsSender :
Pact.Sms.ISmsSender
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TwilioSmsSender

Implements [ISmsSender](Pact.Sms.ISmsSender.md 'Pact.Sms.ISmsSender')

| Properties | |
| :--- | :--- |
| [SupportsVoice](Pact.Sms.TwilioSmsSender.SupportsVoice.md 'Pact.Sms.TwilioSmsSender.SupportsVoice') | Indicates that the [SendVoiceAsync(string, string)](Pact.Sms.ISmsSender.SendVoiceAsync(string,string).md 'Pact.Sms.ISmsSender.SendVoiceAsync(string, string)') call is supported |

| Methods | |
| :--- | :--- |
| [SendSmsAsync(string, string)](Pact.Sms.TwilioSmsSender.SendSmsAsync(string,string).md 'Pact.Sms.TwilioSmsSender.SendSmsAsync(string, string)') | Sends an SMS to the provided number using the underlying delivery service |
| [SendVoiceAsync(string, string)](Pact.Sms.TwilioSmsSender.SendVoiceAsync(string,string).md 'Pact.Sms.TwilioSmsSender.SendVoiceAsync(string, string)') | Negotiates a callback endpoint with a voice message service to communicate an audible message to a user<br/>The callback URL itself typically identifies/includes the content to be communicated when they arrive |
