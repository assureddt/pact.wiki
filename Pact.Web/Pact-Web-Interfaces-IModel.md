#### [Pact.Web](Pact-Web-Index 'Pact.Web-Index')
### [Pact.Web.Interfaces](Pact-Web-Interfaces 'Pact.Web.Interfaces')
## IModel Interface
Provides a basis of what is commonly used in a page model  
This forms the expectations of the model for the built-in Pact error handling module  
(i.e. the resulting error page will implement this, so the layout can rely on these features being available  
```csharp
public interface IModel
```
Derived  
&#8627; [PageModelBase](Pact-Web-Models-PageModelBase 'Pact.Web.Models.PageModelBase')  
### Properties
- [Title](Pact-Web-Interfaces-IModel-Title 'Pact.Web.Interfaces.IModel.Title')
- [Xsrf](Pact-Web-Interfaces-IModel-Xsrf 'Pact.Web.Interfaces.IModel.Xsrf')
### Methods
- [GetAntiXsrfRequestToken(Microsoft.AspNetCore.Http.HttpContext)](Pact-Web-Interfaces-IModel-GetAntiXsrfRequestToken(Microsoft-AspNetCore-Http-HttpContext) 'Pact.Web.Interfaces.IModel.GetAntiXsrfRequestToken(Microsoft.AspNetCore.Http.HttpContext)')
