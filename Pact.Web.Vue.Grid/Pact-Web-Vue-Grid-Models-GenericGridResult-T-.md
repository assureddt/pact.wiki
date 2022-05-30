#### [Pact.Web.Vue.Grid](Pact-Web-Vue-Grid-Index 'Pact.Web.Vue.Grid-Index')
### [Pact.Web.Vue.Grid.Models](Pact-Web-Vue-Grid-Models 'Pact.Web.Vue.Grid.Models')
## GenericGridResult&lt;T&gt; Class
The result object from server side actions  
This is in the format expected by keno ui when serialized to json  
```csharp
public class GenericGridResult<T>
    where T : class
```
#### Type parameters
<a name='Pact-Web-Vue-Grid-Models-GenericGridResult-T--T'></a>
`T`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GenericGridResult&lt;T&gt;  

| Properties | |
| :--- | :--- |
| [Count](Pact-Web-Vue-Grid-Models-GenericGridResult-T--Count 'Pact.Web.Vue.Grid.Models.GenericGridResult&lt;T&gt;.Count') | The total number of records server side before filtering or pagination<br/> |
| [Records](Pact-Web-Vue-Grid-Models-GenericGridResult-T--Records 'Pact.Web.Vue.Grid.Models.GenericGridResult&lt;T&gt;.Records') | The resulting records<br/> |
| [Result](Pact-Web-Vue-Grid-Models-GenericGridResult-T--Result 'Pact.Web.Vue.Grid.Models.GenericGridResult&lt;T&gt;.Result') | String response to the server process <br/> |
