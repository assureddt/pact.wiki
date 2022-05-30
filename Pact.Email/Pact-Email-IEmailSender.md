#### [Pact.Email](Pact-Email-Index 'Pact.Email-Index')
### [Pact.Email](Pact-Email 'Pact.Email')
## IEmailSender Interface
Provides sending functionality  
```csharp
public interface IEmailSender
```

Derived  
&#8627; [EmailSender](Pact-Email-EmailSender 'Pact.Email.EmailSender')  

| Methods | |
| :--- | :--- |
| [SendEmailAsync(string, string, string, MailboxAddress, MailboxAddress, MimePart[])](Pact-Email-IEmailSender-SendEmailAsync(string-string-string-MailboxAddress-MailboxAddress-MimePart--) 'Pact.Email.IEmailSender.SendEmailAsync(string, string, string, MailboxAddress, MailboxAddress, MimePart[])') | Compile and send an email using whichever transport service has been registered (or just log if none)<br/> |
| [SendEmailAsync(string, string, string, MailboxAddress, MimePart[])](Pact-Email-IEmailSender-SendEmailAsync(string-string-string-MailboxAddress-MimePart--) 'Pact.Email.IEmailSender.SendEmailAsync(string, string, string, MailboxAddress, MimePart[])') | Compile and send an email using whichever transport service has been registered (or just log if none)<br/> |
| [SendEmailAsync(string, string, string, MimePart[])](Pact-Email-IEmailSender-SendEmailAsync(string-string-string-MimePart--) 'Pact.Email.IEmailSender.SendEmailAsync(string, string, string, MimePart[])') | Compile and send an email using whichever transport service has been registered (or just log if none)<br/> |
