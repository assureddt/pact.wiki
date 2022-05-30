#### [Pact.Web.Vue.Grid](Pact.Web.Vue.Grid-Index.md 'Pact.Web.Vue.Grid-Index')
### [Pact.Web.Vue.Grid.Models](Pact.Web.Vue.Grid.Models.md 'Pact.Web.Vue.Grid.Models')

## GenericGridResult<T> Class

The result object from server side actions  
This is in the format expected by keno ui when serialized to json

```csharp
public class GenericGridResult<T>
    where T : class
```
#### Type parameters

<a name='Pact.Web.Vue.Grid.Models.GenericGridResult_T_.T'></a>

`T`

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GenericGridResult<T>

| Properties | |
| :--- | :--- |
| [Count](Pact.Web.Vue.Grid.Models.GenericGridResult_T_.Count.md 'Pact.Web.Vue.Grid.Models.GenericGridResult<T>.Count') | The total number of records server side before filtering or pagination |
| [Records](Pact.Web.Vue.Grid.Models.GenericGridResult_T_.Records.md 'Pact.Web.Vue.Grid.Models.GenericGridResult<T>.Records') | The resulting records |
| [Result](Pact.Web.Vue.Grid.Models.GenericGridResult_T_.Result.md 'Pact.Web.Vue.Grid.Models.GenericGridResult<T>.Result') | String response to the server process |
