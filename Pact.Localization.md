<a name='assembly'></a>
# Pact.Localization

## Contents

- [DynamicLocalizationMiddleware](#T-Pact-Localization-DynamicLocalizationMiddleware 'Pact.Localization.DynamicLocalizationMiddleware')
  - [#ctor(next,options)](#M-Pact-Localization-DynamicLocalizationMiddleware-#ctor-Microsoft-AspNetCore-Http-RequestDelegate,Microsoft-Extensions-Options-IOptions{Microsoft-AspNetCore-Builder-RequestLocalizationOptions}- 'Pact.Localization.DynamicLocalizationMiddleware.#ctor(Microsoft.AspNetCore.Http.RequestDelegate,Microsoft.Extensions.Options.IOptions{Microsoft.AspNetCore.Builder.RequestLocalizationOptions})')
  - [InvokeAsync(context)](#M-Pact-Localization-DynamicLocalizationMiddleware-InvokeAsync-Microsoft-AspNetCore-Http-HttpContext- 'Pact.Localization.DynamicLocalizationMiddleware.InvokeAsync(Microsoft.AspNetCore.Http.HttpContext)')
- [ISupportedCulturesResolver](#T-Pact-Localization-ISupportedCulturesResolver 'Pact.Localization.ISupportedCulturesResolver')
  - [GetSupportedCulturesAsync(context)](#M-Pact-Localization-ISupportedCulturesResolver-GetSupportedCulturesAsync-Microsoft-AspNetCore-Http-HttpContext- 'Pact.Localization.ISupportedCulturesResolver.GetSupportedCulturesAsync(Microsoft.AspNetCore.Http.HttpContext)')
- [ServiceCollectionExtensions](#T-Pact-Localization-ServiceCollectionExtensions 'Pact.Localization.ServiceCollectionExtensions')
  - [UseDynamicRequestLocalization(app)](#M-Pact-Localization-ServiceCollectionExtensions-UseDynamicRequestLocalization-Microsoft-AspNetCore-Builder-IApplicationBuilder- 'Pact.Localization.ServiceCollectionExtensions.UseDynamicRequestLocalization(Microsoft.AspNetCore.Builder.IApplicationBuilder)')
  - [UseDynamicRequestLocalization(app,options)](#M-Pact-Localization-ServiceCollectionExtensions-UseDynamicRequestLocalization-Microsoft-AspNetCore-Builder-IApplicationBuilder,Microsoft-AspNetCore-Builder-RequestLocalizationOptions- 'Pact.Localization.ServiceCollectionExtensions.UseDynamicRequestLocalization(Microsoft.AspNetCore.Builder.IApplicationBuilder,Microsoft.AspNetCore.Builder.RequestLocalizationOptions)')
  - [UseDynamicRequestLocalization(app,optionsAction)](#M-Pact-Localization-ServiceCollectionExtensions-UseDynamicRequestLocalization-Microsoft-AspNetCore-Builder-IApplicationBuilder,System-Action{Microsoft-AspNetCore-Builder-RequestLocalizationOptions}- 'Pact.Localization.ServiceCollectionExtensions.UseDynamicRequestLocalization(Microsoft.AspNetCore.Builder.IApplicationBuilder,System.Action{Microsoft.AspNetCore.Builder.RequestLocalizationOptions})')

<a name='T-Pact-Localization-DynamicLocalizationMiddleware'></a>
## DynamicLocalizationMiddleware `type`

##### Namespace

Pact.Localization

##### Summary

Enables automatic setting of the culture for [HttpRequest](#T-Microsoft-AspNetCore-Http-HttpRequest 'Microsoft.AspNetCore.Http.HttpRequest')s based on information
sent by the client in headers and logic provided by the application.

<a name='M-Pact-Localization-DynamicLocalizationMiddleware-#ctor-Microsoft-AspNetCore-Http-RequestDelegate,Microsoft-Extensions-Options-IOptions{Microsoft-AspNetCore-Builder-RequestLocalizationOptions}-'></a>
### #ctor(next,options) `constructor`

##### Summary

This implementation is derived from the built-in [RequestLocalizationMiddleware](#T-Microsoft-AspNetCore-Localization-RequestLocalizationMiddleware 'Microsoft.AspNetCore.Localization.RequestLocalizationMiddleware').
Rather than adopting a static "Supported Cultures" list from the options, we'll instead be picking up the available cultures based on the request
You'll need to inject a service based on the ISupportedCulturesResolver interface that will be provide that logic
NOTE: probably want this placed towards the bottom of the middleware stack to ensure the HttpContext is furnished with an Identity by the time it arrives

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| next | [Microsoft.AspNetCore.Http.RequestDelegate](#T-Microsoft-AspNetCore-Http-RequestDelegate 'Microsoft.AspNetCore.Http.RequestDelegate') | The [RequestDelegate](#T-Microsoft-AspNetCore-Http-RequestDelegate 'Microsoft.AspNetCore.Http.RequestDelegate') representing the next middleware in the pipeline. |
| options | [Microsoft.Extensions.Options.IOptions{Microsoft.AspNetCore.Builder.RequestLocalizationOptions}](#T-Microsoft-Extensions-Options-IOptions{Microsoft-AspNetCore-Builder-RequestLocalizationOptions} 'Microsoft.Extensions.Options.IOptions{Microsoft.AspNetCore.Builder.RequestLocalizationOptions}') | The [RequestLocalizationOptions](#T-Microsoft-AspNetCore-Builder-RequestLocalizationOptions 'Microsoft.AspNetCore.Builder.RequestLocalizationOptions') representing the options for the
[RequestLocalizationOptions](#T-Microsoft-AspNetCore-Builder-RequestLocalizationOptions 'Microsoft.AspNetCore.Builder.RequestLocalizationOptions'). |

<a name='M-Pact-Localization-DynamicLocalizationMiddleware-InvokeAsync-Microsoft-AspNetCore-Http-HttpContext-'></a>
### InvokeAsync(context) `method`

##### Summary

Invokes the logic of the middleware.

##### Returns

A [Task](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.Task 'System.Threading.Tasks.Task') that completes when the middleware has completed processing.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| context | [Microsoft.AspNetCore.Http.HttpContext](#T-Microsoft-AspNetCore-Http-HttpContext 'Microsoft.AspNetCore.Http.HttpContext') | The [HttpContext](#T-Microsoft-AspNetCore-Http-HttpContext 'Microsoft.AspNetCore.Http.HttpContext'). |

<a name='T-Pact-Localization-ISupportedCulturesResolver'></a>
## ISupportedCulturesResolver `type`

##### Namespace

Pact.Localization

##### Summary

Used by [DynamicLocalizationMiddleware](#T-Pact-Localization-DynamicLocalizationMiddleware 'Pact.Localization.DynamicLocalizationMiddleware') to allow the application to define how the set of supported cultures are resolved for an HttpContext

<a name='M-Pact-Localization-ISupportedCulturesResolver-GetSupportedCulturesAsync-Microsoft-AspNetCore-Http-HttpContext-'></a>
### GetSupportedCulturesAsync(context) `method`

##### Summary

Determines the list of cultures available for selection for a context (likely based on the authenticated user)

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| context | [Microsoft.AspNetCore.Http.HttpContext](#T-Microsoft-AspNetCore-Http-HttpContext 'Microsoft.AspNetCore.Http.HttpContext') |  |

<a name='T-Pact-Localization-ServiceCollectionExtensions'></a>
## ServiceCollectionExtensions `type`

##### Namespace

Pact.Localization

<a name='M-Pact-Localization-ServiceCollectionExtensions-UseDynamicRequestLocalization-Microsoft-AspNetCore-Builder-IApplicationBuilder-'></a>
### UseDynamicRequestLocalization(app) `method`

##### Summary

Adds the [DynamicLocalizationMiddleware](#T-Pact-Localization-DynamicLocalizationMiddleware 'Pact.Localization.DynamicLocalizationMiddleware') to automatically set culture information for
requests based on information provided by the client.
NOTE: probably want this placed towards the bottom of the middleware stack to ensure the HttpContext is furnished with an Identity by the time it arrives

##### Returns

The [IApplicationBuilder](#T-Microsoft-AspNetCore-Builder-IApplicationBuilder 'Microsoft.AspNetCore.Builder.IApplicationBuilder').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| app | [Microsoft.AspNetCore.Builder.IApplicationBuilder](#T-Microsoft-AspNetCore-Builder-IApplicationBuilder 'Microsoft.AspNetCore.Builder.IApplicationBuilder') | The [IApplicationBuilder](#T-Microsoft-AspNetCore-Builder-IApplicationBuilder 'Microsoft.AspNetCore.Builder.IApplicationBuilder'). |

<a name='M-Pact-Localization-ServiceCollectionExtensions-UseDynamicRequestLocalization-Microsoft-AspNetCore-Builder-IApplicationBuilder,Microsoft-AspNetCore-Builder-RequestLocalizationOptions-'></a>
### UseDynamicRequestLocalization(app,options) `method`

##### Summary

Adds the [DynamicLocalizationMiddleware](#T-Pact-Localization-DynamicLocalizationMiddleware 'Pact.Localization.DynamicLocalizationMiddleware') to automatically set culture information for
requests based on information provided by the client.
NOTE: probably want this placed towards the bottom of the middleware stack to ensure the HttpContext is furnished with an Identity by the time it arrives

##### Returns

The [IApplicationBuilder](#T-Microsoft-AspNetCore-Builder-IApplicationBuilder 'Microsoft.AspNetCore.Builder.IApplicationBuilder').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| app | [Microsoft.AspNetCore.Builder.IApplicationBuilder](#T-Microsoft-AspNetCore-Builder-IApplicationBuilder 'Microsoft.AspNetCore.Builder.IApplicationBuilder') | The [IApplicationBuilder](#T-Microsoft-AspNetCore-Builder-IApplicationBuilder 'Microsoft.AspNetCore.Builder.IApplicationBuilder'). |
| options | [Microsoft.AspNetCore.Builder.RequestLocalizationOptions](#T-Microsoft-AspNetCore-Builder-RequestLocalizationOptions 'Microsoft.AspNetCore.Builder.RequestLocalizationOptions') | The [RequestLocalizationOptions](#T-Microsoft-AspNetCore-Builder-RequestLocalizationOptions 'Microsoft.AspNetCore.Builder.RequestLocalizationOptions') to configure the middleware with. |

<a name='M-Pact-Localization-ServiceCollectionExtensions-UseDynamicRequestLocalization-Microsoft-AspNetCore-Builder-IApplicationBuilder,System-Action{Microsoft-AspNetCore-Builder-RequestLocalizationOptions}-'></a>
### UseDynamicRequestLocalization(app,optionsAction) `method`

##### Summary

Adds the [DynamicLocalizationMiddleware](#T-Pact-Localization-DynamicLocalizationMiddleware 'Pact.Localization.DynamicLocalizationMiddleware') to automatically set culture information for
requests based on information provided by the client.
NOTE: probably want this placed towards the bottom of the middleware stack to ensure the HttpContext is furnished with an Identity by the time it arrives

##### Returns

The [IApplicationBuilder](#T-Microsoft-AspNetCore-Builder-IApplicationBuilder 'Microsoft.AspNetCore.Builder.IApplicationBuilder').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| app | [Microsoft.AspNetCore.Builder.IApplicationBuilder](#T-Microsoft-AspNetCore-Builder-IApplicationBuilder 'Microsoft.AspNetCore.Builder.IApplicationBuilder') | The [IApplicationBuilder](#T-Microsoft-AspNetCore-Builder-IApplicationBuilder 'Microsoft.AspNetCore.Builder.IApplicationBuilder'). |
| optionsAction | [System.Action{Microsoft.AspNetCore.Builder.RequestLocalizationOptions}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{Microsoft.AspNetCore.Builder.RequestLocalizationOptions}') |  |

##### Remarks

This will going to instantiate a new [RequestLocalizationOptions](#T-Microsoft-AspNetCore-Builder-RequestLocalizationOptions 'Microsoft.AspNetCore.Builder.RequestLocalizationOptions') that doesn't come from the services.
