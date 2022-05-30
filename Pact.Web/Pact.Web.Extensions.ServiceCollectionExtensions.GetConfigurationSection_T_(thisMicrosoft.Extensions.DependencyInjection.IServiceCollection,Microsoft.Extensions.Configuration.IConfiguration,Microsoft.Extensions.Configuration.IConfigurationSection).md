#### [Pact.Web](Pact.Web-Index.md 'Pact.Web-Index')
### [Pact.Web.Extensions](Pact.Web.Extensions.md 'Pact.Web.Extensions').[ServiceCollectionExtensions](Pact.Web.Extensions.ServiceCollectionExtensions.md 'Pact.Web.Extensions.ServiceCollectionExtensions')

## ServiceCollectionExtensions.GetConfigurationSection<T>(this IServiceCollection, IConfiguration, IConfigurationSection) Method

Retrieves a strongly-typed named section from the configuration, but also registers it with Configure internally.  
This override assumes the name of the configuration section matches the type name of the configuration object.

```csharp
public static T GetConfigurationSection<T>(this Microsoft.Extensions.DependencyInjection.IServiceCollection services, Microsoft.Extensions.Configuration.IConfiguration configuration, out Microsoft.Extensions.Configuration.IConfigurationSection section)
    where T : class;
```
#### Type parameters

<a name='Pact.Web.Extensions.ServiceCollectionExtensions.GetConfigurationSection_T_(thisMicrosoft.Extensions.DependencyInjection.IServiceCollection,Microsoft.Extensions.Configuration.IConfiguration,Microsoft.Extensions.Configuration.IConfigurationSection).T'></a>

`T`
#### Parameters

<a name='Pact.Web.Extensions.ServiceCollectionExtensions.GetConfigurationSection_T_(thisMicrosoft.Extensions.DependencyInjection.IServiceCollection,Microsoft.Extensions.Configuration.IConfiguration,Microsoft.Extensions.Configuration.IConfigurationSection).services'></a>

`services` [Microsoft.Extensions.DependencyInjection.IServiceCollection](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.DependencyInjection.IServiceCollection 'Microsoft.Extensions.DependencyInjection.IServiceCollection')

The service collection

<a name='Pact.Web.Extensions.ServiceCollectionExtensions.GetConfigurationSection_T_(thisMicrosoft.Extensions.DependencyInjection.IServiceCollection,Microsoft.Extensions.Configuration.IConfiguration,Microsoft.Extensions.Configuration.IConfigurationSection).configuration'></a>

`configuration` [Microsoft.Extensions.Configuration.IConfiguration](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Configuration.IConfiguration 'Microsoft.Extensions.Configuration.IConfiguration')

The configuration

<a name='Pact.Web.Extensions.ServiceCollectionExtensions.GetConfigurationSection_T_(thisMicrosoft.Extensions.DependencyInjection.IServiceCollection,Microsoft.Extensions.Configuration.IConfiguration,Microsoft.Extensions.Configuration.IConfigurationSection).section'></a>

`section` [Microsoft.Extensions.Configuration.IConfigurationSection](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Extensions.Configuration.IConfigurationSection 'Microsoft.Extensions.Configuration.IConfigurationSection')

Optional output of the configuration section itself (may be useful for binding)

#### Returns
[T](Pact.Web.Extensions.ServiceCollectionExtensions.GetConfigurationSection_T_(thisMicrosoft.Extensions.DependencyInjection.IServiceCollection,Microsoft.Extensions.Configuration.IConfiguration,Microsoft.Extensions.Configuration.IConfigurationSection).md#Pact.Web.Extensions.ServiceCollectionExtensions.GetConfigurationSection_T_(thisMicrosoft.Extensions.DependencyInjection.IServiceCollection,Microsoft.Extensions.Configuration.IConfiguration,Microsoft.Extensions.Configuration.IConfigurationSection).T 'Pact.Web.Extensions.ServiceCollectionExtensions.GetConfigurationSection<T>(this Microsoft.Extensions.DependencyInjection.IServiceCollection, Microsoft.Extensions.Configuration.IConfiguration, Microsoft.Extensions.Configuration.IConfigurationSection).T')  
A strongly-typed configuration object