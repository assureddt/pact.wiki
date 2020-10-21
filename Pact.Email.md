<a name='assembly'></a>
# Pact.Email

## Contents

- [EmailSender](#T-Pact-Email-EmailSender 'Pact.Email.EmailSender')
- [IEmailSender](#T-Pact-Email-IEmailSender 'Pact.Email.IEmailSender')
  - [SendEmailAsync(recipients,subject,message,attachments)](#M-Pact-Email-IEmailSender-SendEmailAsync-System-String,System-String,System-String,MimeKit-MimePart[]- 'Pact.Email.IEmailSender.SendEmailAsync(System.String,System.String,System.String,MimeKit.MimePart[])')
- [IMaildropProvider](#T-Pact-Email-IMaildropProvider 'Pact.Email.IMaildropProvider')
  - [GetStreamWriter()](#M-Pact-Email-IMaildropProvider-GetStreamWriter 'Pact.Email.IMaildropProvider.GetStreamWriter')
- [MaildropProvider](#T-Pact-Email-MaildropProvider 'Pact.Email.MaildropProvider')

<a name='T-Pact-Email-EmailSender'></a>
## EmailSender `type`

##### Namespace

Pact.Email

##### Summary

*Inherit from parent.*

<a name='T-Pact-Email-IEmailSender'></a>
## IEmailSender `type`

##### Namespace

Pact.Email

##### Summary

Provides sending functionality

<a name='M-Pact-Email-IEmailSender-SendEmailAsync-System-String,System-String,System-String,MimeKit-MimePart[]-'></a>
### SendEmailAsync(recipients,subject,message,attachments) `method`

##### Summary

Compile and send an email using whichever transport service has been registered (or just log if none)

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| recipients | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Comma-separated list of recipients |
| subject | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The Subject of the email |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The Body of the email (HTML) |
| attachments | [MimeKit.MimePart[]](#T-MimeKit-MimePart[] 'MimeKit.MimePart[]') | Any files to attach |

<a name='T-Pact-Email-IMaildropProvider'></a>
## IMaildropProvider `type`

##### Namespace

Pact.Email

##### Summary

Optionally used by the EmailSender service to write email data to the file system

<a name='M-Pact-Email-IMaildropProvider-GetStreamWriter'></a>
### GetStreamWriter() `method`

##### Summary

Prepare a stream for writing the email data

##### Returns



##### Parameters

This method has no parameters.

<a name='T-Pact-Email-MaildropProvider'></a>
## MaildropProvider `type`

##### Namespace

Pact.Email

##### Summary

*Inherit from parent.*
