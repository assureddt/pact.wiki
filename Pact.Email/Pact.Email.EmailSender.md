#### [Pact.Email](Pact.Email-Index.md 'Pact.Email-Index')
### [Pact.Email](Pact.Email.md 'Pact.Email')

## EmailSender Class

Provides sending functionality

```csharp
public class EmailSender :
Pact.Email.IEmailSender
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; EmailSender

Implements [IEmailSender](Pact.Email.IEmailSender.md 'Pact.Email.IEmailSender')

| Methods | |
| :--- | :--- |
| [SendEmailAsync(string, string, string, MailboxAddress, MailboxAddress, MimePart[])](Pact.Email.EmailSender.SendEmailAsync(string,string,string,MailboxAddress,MailboxAddress,MimePart[]).md 'Pact.Email.EmailSender.SendEmailAsync(string, string, string, MailboxAddress, MailboxAddress, MimePart[])') | Compile and send an email using whichever transport service has been registered (or just log if none) |
| [SendEmailAsync(string, string, string, MailboxAddress, MimePart[])](Pact.Email.EmailSender.SendEmailAsync(string,string,string,MailboxAddress,MimePart[]).md 'Pact.Email.EmailSender.SendEmailAsync(string, string, string, MailboxAddress, MimePart[])') | Compile and send an email using whichever transport service has been registered (or just log if none) |
| [SendEmailAsync(string, string, string, MimePart[])](Pact.Email.EmailSender.SendEmailAsync(string,string,string,MimePart[]).md 'Pact.Email.EmailSender.SendEmailAsync(string, string, string, MimePart[])') | Compile and send an email using whichever transport service has been registered (or just log if none) |
