#### [Pact.Web](Pact.Web-Index.md 'Pact.Web-Index')
### [Pact.Web.Extensions](Pact.Web.Extensions.md 'Pact.Web.Extensions').[ServiceCollectionExtensions](Pact.Web.Extensions.ServiceCollectionExtensions.md 'Pact.Web.Extensions.ServiceCollectionExtensions')

## ServiceCollectionExtensions.GetConfigurationSection<T>(this IServiceCollection, IConfiguration, string) Method

Retrieves a strongly-typed named section from the configuration, but also registers it with Configure internally.

```csharp
public static T GetConfigurationSection<T>(this Microsoft.Extensions.DependencyInjection.IServiceCollection services, Microsoft.Extensions.Configuration.IConfiguration configuration, string key)
    where T : class;
```
#### Type parameters

<a name='Pact.Web.Extensions.ServiceCollectionExtensions.GetConfigurationSection_T_(thisMicrosoft.Extensions.DependencyInjection.IServiceCollection,Microsoft.Extensions.Configuration.IConfiguration,string).T'></a>

`T`
#### Parameters

<a name='Pact.Web.Extensions.ServiceCollectionExtensions.GetConfigurationSection_T_(thisMicrosoft.Extensions.DependencyInjection.IServiceCollection,Microsoft.Extensions.Configuration.IConfiguration,string).services'></a>

`services` [Microsoft.Extensions.DependencyInjection.IServiceCollection](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.DependencyInjection.IServiceCollection 'Microsoft.Extensions.DependencyInjection.IServiceCollection')

The service collection

<a name='Pact.Web.Extensions.ServiceCollectionExtensions.GetConfigurationSection_T_(thisMicrosoft.Extensions.DependencyInjection.IServiceCollection,Microsoft.Extensions.Configuration.IConfiguration,string).configuration'></a>

`configuration` [Microsoft.Extensions.Configuration.IConfiguration](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Configuration.IConfiguration 'Microsoft.Extensions.Configuration.IConfiguration')

The configuration

<a name='Pact.Web.Extensions.ServiceCollectionExtensions.GetConfigurationSection_T_(thisMicrosoft.Extensions.DependencyInjection.IServiceCollection,Microsoft.Extensions.Configuration.IConfiguration,string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The name of the configuration section to extract

#### Returns
[T](Pact.Web.Extensions.ServiceCollectionExtensions.GetConfigurationSection_T_(thisMicrosoft.Extensions.DependencyInjection.IServiceCollection,Microsoft.Extensions.Configuration.IConfiguration,string).md#Pact.Web.Extensions.ServiceCollectionExtensions.GetConfigurationSection_T_(thisMicrosoft.Extensions.DependencyInjection.IServiceCollection,Microsoft.Extensions.Configuration.IConfiguration,string).T 'Pact.Web.Extensions.ServiceCollectionExtensions.GetConfigurationSection<T>(this Microsoft.Extensions.DependencyInjection.IServiceCollection, Microsoft.Extensions.Configuration.IConfiguration, string).T')  
A strongly-typed configuration object