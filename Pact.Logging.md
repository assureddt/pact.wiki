<a name='assembly'></a>
# Pact.Logging

## Contents

- [LoggingExtensions](#T-Pact-Logging-LoggingExtensions 'Pact.Logging.LoggingExtensions')
  - [EnrichFromContext(diagnosticContext,httpContext)](#M-Pact-Logging-LoggingExtensions-EnrichFromContext-Serilog-IDiagnosticContext,Microsoft-AspNetCore-Http-HttpContext- 'Pact.Logging.LoggingExtensions.EnrichFromContext(Serilog.IDiagnosticContext,Microsoft.AspNetCore.Http.HttpContext)')
  - [EnrichFromFilterContext(diagnosticContext,context)](#M-Pact-Logging-LoggingExtensions-EnrichFromFilterContext-Serilog-IDiagnosticContext,Microsoft-AspNetCore-Mvc-Filters-FilterContext- 'Pact.Logging.LoggingExtensions.EnrichFromFilterContext(Serilog.IDiagnosticContext,Microsoft.AspNetCore.Mvc.Filters.FilterContext)')
  - [FullMethodName(obj,memberName)](#M-Pact-Logging-LoggingExtensions-FullMethodName-System-Object,System-String- 'Pact.Logging.LoggingExtensions.FullMethodName(System.Object,System.String)')
  - [GetDifference(amendedProps,originalProps)](#M-Pact-Logging-LoggingExtensions-GetDifference-System-Collections-Generic-Dictionary{System-String,System-Object},System-Collections-Generic-Dictionary{System-String,System-Object}- 'Pact.Logging.LoggingExtensions.GetDifference(System.Collections.Generic.Dictionary{System.String,System.Object},System.Collections.Generic.Dictionary{System.String,System.Object})')
  - [GetDifference\`\`1(amended,original,filtered)](#M-Pact-Logging-LoggingExtensions-GetDifference``1-``0,``0,System-Boolean- 'Pact.Logging.LoggingExtensions.GetDifference``1(``0,``0,System.Boolean)')
  - [GetLogPropertyDictionary(obj,filtered)](#M-Pact-Logging-LoggingExtensions-GetLogPropertyDictionary-System-Object,System-Boolean- 'Pact.Logging.LoggingExtensions.GetLogPropertyDictionary(System.Object,System.Boolean)')
  - [IsNoisyEndpoint(ctx,patterns)](#M-Pact-Logging-LoggingExtensions-IsNoisyEndpoint-Microsoft-AspNetCore-Http-HttpContext,System-String[]- 'Pact.Logging.LoggingExtensions.IsNoisyEndpoint(Microsoft.AspNetCore.Http.HttpContext,System.String[])')
  - [LogDifference\`\`1(logger,original,updated,message,args)](#M-Pact-Logging-LoggingExtensions-LogDifference``1-Microsoft-Extensions-Logging-ILogger,System-Collections-Generic-Dictionary{System-String,System-Object},``0,System-String,System-Object[]- 'Pact.Logging.LoggingExtensions.LogDifference``1(Microsoft.Extensions.Logging.ILogger,System.Collections.Generic.Dictionary{System.String,System.Object},``0,System.String,System.Object[])')
  - [MatchesEndpointPattern(ctx,name)](#M-Pact-Logging-LoggingExtensions-MatchesEndpointPattern-Microsoft-AspNetCore-Http-HttpContext,System-String- 'Pact.Logging.LoggingExtensions.MatchesEndpointPattern(Microsoft.AspNetCore.Http.HttpContext,System.String)')
  - [MethodName(obj,memberName)](#M-Pact-Logging-LoggingExtensions-MethodName-System-Object,System-String- 'Pact.Logging.LoggingExtensions.MethodName(System.Object,System.String)')
  - [WithPactDefaults(opts,noisyEndpointPatterns)](#M-Pact-Logging-LoggingExtensions-WithPactDefaults-Serilog-AspNetCore-RequestLoggingOptions,System-String[]- 'Pact.Logging.LoggingExtensions.WithPactDefaults(Serilog.AspNetCore.RequestLoggingOptions,System.String[])')

<a name='T-Pact-Logging-LoggingExtensions'></a>
## LoggingExtensions `type`

##### Namespace

Pact.Logging

<a name='M-Pact-Logging-LoggingExtensions-EnrichFromContext-Serilog-IDiagnosticContext,Microsoft-AspNetCore-Http-HttpContext-'></a>
### EnrichFromContext(diagnosticContext,httpContext) `method`

##### Summary

HttpContext log enrichments used in most cases

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| diagnosticContext | [Serilog.IDiagnosticContext](#T-Serilog-IDiagnosticContext 'Serilog.IDiagnosticContext') |  |
| httpContext | [Microsoft.AspNetCore.Http.HttpContext](#T-Microsoft-AspNetCore-Http-HttpContext 'Microsoft.AspNetCore.Http.HttpContext') |  |

<a name='M-Pact-Logging-LoggingExtensions-EnrichFromFilterContext-Serilog-IDiagnosticContext,Microsoft-AspNetCore-Mvc-Filters-FilterContext-'></a>
### EnrichFromFilterContext(diagnosticContext,context) `method`

##### Summary

FilterContext log enrichments used on action filters etc.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| diagnosticContext | [Serilog.IDiagnosticContext](#T-Serilog-IDiagnosticContext 'Serilog.IDiagnosticContext') |  |
| context | [Microsoft.AspNetCore.Mvc.Filters.FilterContext](#T-Microsoft-AspNetCore-Mvc-Filters-FilterContext 'Microsoft.AspNetCore.Mvc.Filters.FilterContext') |  |

<a name='M-Pact-Logging-LoggingExtensions-FullMethodName-System-Object,System-String-'></a>
### FullMethodName(obj,memberName) `method`

##### Summary

Helper to get the fully qualified calling method name

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') |  |
| memberName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-Pact-Logging-LoggingExtensions-GetDifference-System-Collections-Generic-Dictionary{System-String,System-Object},System-Collections-Generic-Dictionary{System-String,System-Object}-'></a>
### GetDifference(amendedProps,originalProps) `method`

##### Summary

Retrieves a dictionary of all properties between the two dictionaries and, where values differ, introduces a prefixed key for the original value

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| amendedProps | [System.Collections.Generic.Dictionary{System.String,System.Object}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Dictionary 'System.Collections.Generic.Dictionary{System.String,System.Object}') |  |
| originalProps | [System.Collections.Generic.Dictionary{System.String,System.Object}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Dictionary 'System.Collections.Generic.Dictionary{System.String,System.Object}') |  |

<a name='M-Pact-Logging-LoggingExtensions-GetDifference``1-``0,``0,System-Boolean-'></a>
### GetDifference\`\`1(amended,original,filtered) `method`

##### Summary

Retrieves a dictionary of all properties between the two objects and, where values differ, introduces a prefixed key for the original value

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| amended | [\`\`0](#T-``0 '``0') |  |
| original | [\`\`0](#T-``0 '``0') |  |
| filtered | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | By default, this is true, and removes any properties including "password" or "token" in their names |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Pact-Logging-LoggingExtensions-GetLogPropertyDictionary-System-Object,System-Boolean-'></a>
### GetLogPropertyDictionary(obj,filtered) `method`

##### Summary

Retrieves a dictionary of the values of all public properties we may want to log from an object

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') |  |
| filtered | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | By default, this is true, and removes any properties including "password" or "token" in their names |

<a name='M-Pact-Logging-LoggingExtensions-IsNoisyEndpoint-Microsoft-AspNetCore-Http-HttpContext,System-String[]-'></a>
### IsNoisyEndpoint(ctx,patterns) `method`

##### Summary

Checks if the endpoint matches any of the provided patterns

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ctx | [Microsoft.AspNetCore.Http.HttpContext](#T-Microsoft-AspNetCore-Http-HttpContext 'Microsoft.AspNetCore.Http.HttpContext') |  |
| patterns | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') |  |

<a name='M-Pact-Logging-LoggingExtensions-LogDifference``1-Microsoft-Extensions-Logging-ILogger,System-Collections-Generic-Dictionary{System-String,System-Object},``0,System-String,System-Object[]-'></a>
### LogDifference\`\`1(logger,original,updated,message,args) `method`

##### Summary

Logs all properties on the objects and, where differences exist, denotes the original value with a prefixed key

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| logger | [Microsoft.Extensions.Logging.ILogger](#T-Microsoft-Extensions-Logging-ILogger 'Microsoft.Extensions.Logging.ILogger') |  |
| original | [System.Collections.Generic.Dictionary{System.String,System.Object}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Dictionary 'System.Collections.Generic.Dictionary{System.String,System.Object}') |  |
| updated | [\`\`0](#T-``0 '``0') |  |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| args | [System.Object[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object[] 'System.Object[]') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Pact-Logging-LoggingExtensions-MatchesEndpointPattern-Microsoft-AspNetCore-Http-HttpContext,System-String-'></a>
### MatchesEndpointPattern(ctx,name) `method`

##### Summary

Checks if the endpoint matches this pattern

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ctx | [Microsoft.AspNetCore.Http.HttpContext](#T-Microsoft-AspNetCore-Http-HttpContext 'Microsoft.AspNetCore.Http.HttpContext') |  |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-Pact-Logging-LoggingExtensions-MethodName-System-Object,System-String-'></a>
### MethodName(obj,memberName) `method`

##### Summary

Helper to get the basic calling method name

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') |  |
| memberName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-Pact-Logging-LoggingExtensions-WithPactDefaults-Serilog-AspNetCore-RequestLoggingOptions,System-String[]-'></a>
### WithPactDefaults(opts,noisyEndpointPatterns) `method`

##### Summary

Configures log enrichment with noise reduction for specified endpoints

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| opts | [Serilog.AspNetCore.RequestLoggingOptions](#T-Serilog-AspNetCore-RequestLoggingOptions 'Serilog.AspNetCore.RequestLoggingOptions') |  |
| noisyEndpointPatterns | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') |  |
