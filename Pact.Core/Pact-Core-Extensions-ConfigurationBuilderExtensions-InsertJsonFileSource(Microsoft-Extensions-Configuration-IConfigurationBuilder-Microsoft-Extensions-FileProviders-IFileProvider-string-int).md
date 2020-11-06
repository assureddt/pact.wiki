#### [Pact.Core](Pact-Core-Index 'Pact.Core-Index')
### [Pact.Core.Extensions](Pact-Core-Extensions 'Pact.Core.Extensions').[ConfigurationBuilderExtensions](Pact-Core-Extensions-ConfigurationBuilderExtensions 'Pact.Core.Extensions.ConfigurationBuilderExtensions')
## ConfigurationBuilderExtensions.InsertJsonFileSource(Microsoft.Extensions.Configuration.IConfigurationBuilder, Microsoft.Extensions.FileProviders.IFileProvider, string, int) Method
Inserts a named json file source to the configuration at the designated index  
```csharp
public static Microsoft.Extensions.Configuration.IConfigurationBuilder InsertJsonFileSource(this Microsoft.Extensions.Configuration.IConfigurationBuilder config, Microsoft.Extensions.FileProviders.IFileProvider provider, string filename, int index=1);
```
#### Parameters
<a name='Pact-Core-Extensions-ConfigurationBuilderExtensions-InsertJsonFileSource(Microsoft-Extensions-Configuration-IConfigurationBuilder-Microsoft-Extensions-FileProviders-IFileProvider-string-int)-config'></a>
`config` [Microsoft.Extensions.Configuration.IConfigurationBuilder](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Configuration.IConfigurationBuilder 'Microsoft.Extensions.Configuration.IConfigurationBuilder')  
The configuration builder  
  
<a name='Pact-Core-Extensions-ConfigurationBuilderExtensions-InsertJsonFileSource(Microsoft-Extensions-Configuration-IConfigurationBuilder-Microsoft-Extensions-FileProviders-IFileProvider-string-int)-provider'></a>
`provider` [Microsoft.Extensions.FileProviders.IFileProvider](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.FileProviders.IFileProvider 'Microsoft.Extensions.FileProviders.IFileProvider')  
The resolved file provider  
  
<a name='Pact-Core-Extensions-ConfigurationBuilderExtensions-InsertJsonFileSource(Microsoft-Extensions-Configuration-IConfigurationBuilder-Microsoft-Extensions-FileProviders-IFileProvider-string-int)-filename'></a>
`filename` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The filename  
  
<a name='Pact-Core-Extensions-ConfigurationBuilderExtensions-InsertJsonFileSource(Microsoft-Extensions-Configuration-IConfigurationBuilder-Microsoft-Extensions-FileProviders-IFileProvider-string-int)-index'></a>
`index` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Where to insert (default 1)  
  
#### Returns
[Microsoft.Extensions.Configuration.IConfigurationBuilder](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Configuration.IConfigurationBuilder 'Microsoft.Extensions.Configuration.IConfigurationBuilder')  
  
