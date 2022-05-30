#### [Pact.Email](Pact.Email-Index.md 'Pact.Email-Index')
### [Pact.Email](Pact.Email.md 'Pact.Email').[EmailSender](Pact.Email.EmailSender.md 'Pact.Email.EmailSender')

## EmailSender.SendEmailAsync(string, string, string, MimePart[]) Method

Compile and send an email using whichever transport service has been registered (or just log if none)

```csharp
public System.Threading.Tasks.Task SendEmailAsync(string recipients, string subject, string message, params MimePart[] attachments);
```
#### Parameters

<a name='Pact.Email.EmailSender.SendEmailAsync(string,string,string,MimePart[]).recipients'></a>

`recipients` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Comma-separated list of recipients

<a name='Pact.Email.EmailSender.SendEmailAsync(string,string,string,MimePart[]).subject'></a>

`subject` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The Subject of the email

<a name='Pact.Email.EmailSender.SendEmailAsync(string,string,string,MimePart[]).message'></a>

`message` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The Body of the email (HTML)

<a name='Pact.Email.EmailSender.SendEmailAsync(string,string,string,MimePart[]).attachments'></a>

`attachments` [MimeKit.MimePart](https://docs.microsoft.com/en-us/dotnet/api/MimeKit.MimePart 'MimeKit.MimePart')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')

Any files to attach

Implements [SendEmailAsync(string, string, string, MimePart[])](Pact.Email.IEmailSender.SendEmailAsync(string,string,string,MimePart[]).md 'Pact.Email.IEmailSender.SendEmailAsync(string, string, string, MimePart[])')

#### Returns
[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')