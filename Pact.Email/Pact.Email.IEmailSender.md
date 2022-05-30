#### [Pact.Email](Pact.Email-Index.md 'Pact.Email-Index')
### [Pact.Email](Pact.Email.md 'Pact.Email')

## IEmailSender Interface

Provides sending functionality

```csharp
public interface IEmailSender
```

Derived  
&#8627; [EmailSender](Pact.Email.EmailSender.md 'Pact.Email.EmailSender')

| Methods | |
| :--- | :--- |
| [SendEmailAsync(string, string, string, MailboxAddress, MailboxAddress, MimePart[])](Pact.Email.IEmailSender.SendEmailAsync(string,string,string,MailboxAddress,MailboxAddress,MimePart[]).md 'Pact.Email.IEmailSender.SendEmailAsync(string, string, string, MailboxAddress, MailboxAddress, MimePart[])') | Compile and send an email using whichever transport service has been registered (or just log if none) |
| [SendEmailAsync(string, string, string, MailboxAddress, MimePart[])](Pact.Email.IEmailSender.SendEmailAsync(string,string,string,MailboxAddress,MimePart[]).md 'Pact.Email.IEmailSender.SendEmailAsync(string, string, string, MailboxAddress, MimePart[])') | Compile and send an email using whichever transport service has been registered (or just log if none) |
| [SendEmailAsync(string, string, string, MimePart[])](Pact.Email.IEmailSender.SendEmailAsync(string,string,string,MimePart[]).md 'Pact.Email.IEmailSender.SendEmailAsync(string, string, string, MimePart[])') | Compile and send an email using whichever transport service has been registered (or just log if none) |
