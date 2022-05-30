#### [Pact.Web](Pact-Web-Index 'Pact.Web-Index')
### [Pact.Web.Interfaces](Pact-Web-Interfaces 'Pact.Web.Interfaces')
## IAlertsModel Interface
Ease-of access interface on a page model for adding alert messages (in the 4 standard Bootstrap formats).  
The expectation is that these will be held in TempData via the [TempData] attribute for use in the layout following a redirect  
```csharp
public interface IAlertsModel
```

Derived  
&#8627; [PageModelBase](Pact-Web-Models-PageModelBase 'Pact.Web.Models.PageModelBase')  

| Properties | |
| :--- | :--- |
| [Error](Pact-Web-Interfaces-IAlertsModel-Error 'Pact.Web.Interfaces.IAlertsModel.Error') | An error message<br/> |
| [Info](Pact-Web-Interfaces-IAlertsModel-Info 'Pact.Web.Interfaces.IAlertsModel.Info') | An informative message<br/> |
| [Success](Pact-Web-Interfaces-IAlertsModel-Success 'Pact.Web.Interfaces.IAlertsModel.Success') | A success message<br/> |
| [Warning](Pact-Web-Interfaces-IAlertsModel-Warning 'Pact.Web.Interfaces.IAlertsModel.Warning') | A warning message<br/> |
