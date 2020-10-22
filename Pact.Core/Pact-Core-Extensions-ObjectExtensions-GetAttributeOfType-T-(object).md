#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[ObjectExtensions](Pact-Core-Extensions-ObjectExtensions 'Pact.Core.Extensions.ObjectExtensions')
## ObjectExtensions.GetAttributeOfType&lt;T&gt;(object) Method
Gets an attribute on an object  
```csharp
public static T GetAttributeOfType<T>(this object obj)
    where T : System.Attribute;
```
#### Type parameters
<a name='Pact-Core-Extensions-ObjectExtensions-GetAttributeOfType-T-(object)-T'></a>
`T`  
The type of the attribute you want to retrieve  

Constraints [System.Attribute](https://docs.microsoft.com/en-us/dotnet/api/System.Attribute 'System.Attribute')  
  
#### Parameters
<a name='Pact-Core-Extensions-ObjectExtensions-GetAttributeOfType-T-(object)-obj'></a>
`obj` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
The object  
  
#### Returns
[T](#Pact-Core-Extensions-ObjectExtensions-GetAttributeOfType-T-(object)-T 'Pact.Core.Extensions.ObjectExtensions.GetAttributeOfType&lt;T&gt;(object).T')  
The attribute of type T that exists on the enum value, null if not present  
