#### [Pact.Web](Pact-Web-Index 'Pact.Web-Index')
### [Pact.Web.Extensions](Pact-Web-Extensions 'Pact.Web.Extensions').[ServiceCollectionExtensions](Pact-Web-Extensions-ServiceCollectionExtensions 'Pact.Web.Extensions.ServiceCollectionExtensions')
## ServiceCollectionExtensions.GetConfigurationSection&lt;T&gt;(IServiceCollection, IConfiguration, string, IConfigurationSection) Method
Retrieves a strongly-typed named section from the configuration, but also registers it with Configure internally.  
```csharp
public static T GetConfigurationSection<T>(this Microsoft.Extensions.DependencyInjection.IServiceCollection services, Microsoft.Extensions.Configuration.IConfiguration configuration, string key, out Microsoft.Extensions.Configuration.IConfigurationSection section)
    where T : class;
```
#### Type parameters
<a name='Pact-Web-Extensions-ServiceCollectionExtensions-GetConfigurationSection-T-(Microsoft-Extensions-DependencyInjection-IServiceCollection-Microsoft-Extensions-Configuration-IConfiguration-string-Microsoft-Extensions-Configuration-IConfigurationSection)-T'></a>
`T`  
  
#### Parameters
<a name='Pact-Web-Extensions-ServiceCollectionExtensions-GetConfigurationSection-T-(Microsoft-Extensions-DependencyInjection-IServiceCollection-Microsoft-Extensions-Configuration-IConfiguration-string-Microsoft-Extensions-Configuration-IConfigurationSection)-services'></a>
`services` [Microsoft.Extensions.DependencyInjection.IServiceCollection](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.DependencyInjection.IServiceCollection 'Microsoft.Extensions.DependencyInjection.IServiceCollection')  
The service collection
  
<a name='Pact-Web-Extensions-ServiceCollectionExtensions-GetConfigurationSection-T-(Microsoft-Extensions-DependencyInjection-IServiceCollection-Microsoft-Extensions-Configuration-IConfiguration-string-Microsoft-Extensions-Configuration-IConfigurationSection)-configuration'></a>
`configuration` [Microsoft.Extensions.Configuration.IConfiguration](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Configuration.IConfiguration 'Microsoft.Extensions.Configuration.IConfiguration')  
The configuration
  
<a name='Pact-Web-Extensions-ServiceCollectionExtensions-GetConfigurationSection-T-(Microsoft-Extensions-DependencyInjection-IServiceCollection-Microsoft-Extensions-Configuration-IConfiguration-string-Microsoft-Extensions-Configuration-IConfigurationSection)-key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of the configuration section to extract
  
<a name='Pact-Web-Extensions-ServiceCollectionExtensions-GetConfigurationSection-T-(Microsoft-Extensions-DependencyInjection-IServiceCollection-Microsoft-Extensions-Configuration-IConfiguration-string-Microsoft-Extensions-Configuration-IConfigurationSection)-section'></a>
`section` [Microsoft.Extensions.Configuration.IConfigurationSection](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Configuration.IConfigurationSection 'Microsoft.Extensions.Configuration.IConfigurationSection')  
Optional output of the configuration section itself (may be useful for binding)
  
#### Returns
[T](Pact-Web-Extensions-ServiceCollectionExtensions-GetConfigurationSection-T-(Microsoft-Extensions-DependencyInjection-IServiceCollection-Microsoft-Extensions-Configuration-IConfiguration-string-Microsoft-Extensions-Configuration-IConfigurationSection)#Pact-Web-Extensions-ServiceCollectionExtensions-GetConfigurationSection-T-(Microsoft-Extensions-DependencyInjection-IServiceCollection-Microsoft-Extensions-Configuration-IConfiguration-string-Microsoft-Extensions-Configuration-IConfigurationSection)-T 'Pact.Web.Extensions.ServiceCollectionExtensions.GetConfigurationSection&lt;T&gt;(Microsoft.Extensions.DependencyInjection.IServiceCollection, Microsoft.Extensions.Configuration.IConfiguration, string, Microsoft.Extensions.Configuration.IConfigurationSection).T')  
A strongly-typed configuration object
