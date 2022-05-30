#### [Pact.Email](Pact-Email-Index 'Pact.Email-Index')
### [Pact.Email](Pact-Email 'Pact.Email').[EmailSender](Pact-Email-EmailSender 'Pact.Email.EmailSender')
## EmailSender.SendEmailAsync(string, string, string, MailboxAddress, MimePart[]) Method
Compile and send an email using whichever transport service has been registered (or just log if none)  
```csharp
public System.Threading.Tasks.Task SendEmailAsync(string recipients, string subject, string message, MailboxAddress from, params MimePart[] attachments);
```
#### Parameters
<a name='Pact-Email-EmailSender-SendEmailAsync(string-string-string-MailboxAddress-MimePart--)-recipients'></a>
`recipients` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='Pact-Email-EmailSender-SendEmailAsync(string-string-string-MailboxAddress-MimePart--)-subject'></a>
`subject` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='Pact-Email-EmailSender-SendEmailAsync(string-string-string-MailboxAddress-MimePart--)-message'></a>
`message` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='Pact-Email-EmailSender-SendEmailAsync(string-string-string-MailboxAddress-MimePart--)-from'></a>
`from` [MimeKit.MailboxAddress](https://docs.microsoft.com/en-us/dotnet/api/MimeKit.MailboxAddress 'MimeKit.MailboxAddress')  
  
<a name='Pact-Email-EmailSender-SendEmailAsync(string-string-string-MailboxAddress-MimePart--)-attachments'></a>
`attachments` [MimeKit.MimePart](https://docs.microsoft.com/en-us/dotnet/api/MimeKit.MimePart 'MimeKit.MimePart')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
#### Returns
[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')  

Implements [SendEmailAsync(string, string, string, MailboxAddress, MimePart[])](Pact-Email-IEmailSender-SendEmailAsync(string-string-string-MailboxAddress-MimePart--) 'Pact.Email.IEmailSender.SendEmailAsync(string, string, string, MailboxAddress, MimePart[])')  
