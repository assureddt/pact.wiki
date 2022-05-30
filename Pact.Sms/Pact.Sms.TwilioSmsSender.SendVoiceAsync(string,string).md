#### [Pact.Sms](Pact.Sms-Index.md 'Pact.Sms-Index')
### [Pact.Sms](Pact.Sms.md 'Pact.Sms').[TwilioSmsSender](Pact.Sms.TwilioSmsSender.md 'Pact.Sms.TwilioSmsSender')

## TwilioSmsSender.SendVoiceAsync(string, string) Method

Negotiates a callback endpoint with a voice message service to communicate an audible message to a user  
The callback URL itself typically identifies/includes the content to be communicated when they arrive

```csharp
public System.Threading.Tasks.Task SendVoiceAsync(string number, string callbackUrl);
```
#### Parameters

<a name='Pact.Sms.TwilioSmsSender.SendVoiceAsync(string,string).number'></a>

`number` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

<a name='Pact.Sms.TwilioSmsSender.SendVoiceAsync(string,string).callbackUrl'></a>

`callbackUrl` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Implements [SendVoiceAsync(string, string)](Pact.Sms.ISmsSender.SendVoiceAsync(string,string).md 'Pact.Sms.ISmsSender.SendVoiceAsync(string, string)')

#### Returns
[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')