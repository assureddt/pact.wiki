#### [Pact.Web.Vue.Grid](Pact-Web-Vue-Grid-Index 'Pact.Web.Vue.Grid-Index')
### [Pact.Web.Vue.Grid.Controllers](Pact-Web-Vue-Grid-Controllers 'Pact.Web.Vue.Grid.Controllers').[BaseCRUDController&lt;DatabaseDTO,GridRowDTO,EditDTO&gt;](Pact-Web-Vue-Grid-Controllers-BaseCRUDController-DatabaseDTO-GridRowDTO-EditDTO- 'Pact.Web.Vue.Grid.Controllers.BaseCRUDController&lt;DatabaseDTO,GridRowDTO,EditDTO&gt;')
## BaseCRUDController&lt;DatabaseDTO,GridRowDTO,EditDTO&gt;.PostChangeAction Property
Used to help setup a general post change function  
The general idea this is used for a general action post a dataset change like clearing caching.  
```csharp
public System.Func<System.Threading.Tasks.Task> PostChangeAction { get; set; }
```
#### Property Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')  
