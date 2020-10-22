#### [Pact.Core](./Index.md 'Index')
### [Pact.Core.Extensions](./Pact-Core-Extensions.md 'Pact.Core.Extensions').[MemberInfoExtensions](./MemberInfoExtensions.md 'Pact.Core.Extensions.MemberInfoExtensions')
## MemberInfoExtensions.GetAttributeOfType&lt;T&gt;(System.Reflection.MemberInfo) Method
Gets an attribute from member info  
```csharp
public static T GetAttributeOfType<T>(this System.Reflection.MemberInfo memInfo);
```
#### Type parameters
<a name='Pact-Core-Extensions-MemberInfoExtensions-GetAttributeOfType-T-(System-Reflection-MemberInfo)-T'></a>
`T`  
The type of the attribute you want to retrieve  
  
#### Parameters
<a name='Pact-Core-Extensions-MemberInfoExtensions-GetAttributeOfType-T-(System-Reflection-MemberInfo)-memInfo'></a>
`memInfo` [System.Reflection.MemberInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Reflection.MemberInfo 'System.Reflection.MemberInfo')  
The member info  
  
#### Returns
[T](#Pact-Core-Extensions-MemberInfoExtensions-GetAttributeOfType-T-(System-Reflection-MemberInfo)-T 'Pact.Core.Extensions.MemberInfoExtensions.GetAttributeOfType&lt;T&gt;(System.Reflection.MemberInfo).T')  
The attribute of type T that exists on the enum value, null if not present  
