<a name='assembly'></a>
# Pact.Web

## Contents

- [HtmlHelperExtensions](#T-Pact-Web-Extensions-HtmlHelperExtensions 'Pact.Web.Extensions.HtmlHelperExtensions')
  - [DescriptionFor\`\`2(html,expression)](#M-Pact-Web-Extensions-HtmlHelperExtensions-DescriptionFor``2-Microsoft-AspNetCore-Mvc-Rendering-IHtmlHelper{``0},System-Linq-Expressions-Expression{System-Func{``0,``1}}- 'Pact.Web.Extensions.HtmlHelperExtensions.DescriptionFor``2(Microsoft.AspNetCore.Mvc.Rendering.IHtmlHelper{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}})')
- [SelectListItemExtensions](#T-Pact-Web-Extensions-SelectListItemExtensions 'Pact.Web.Extensions.SelectListItemExtensions')
  - [GetDefaultIfNotValid(value,options)](#M-Pact-Web-Extensions-SelectListItemExtensions-GetDefaultIfNotValid-System-String,System-Collections-Generic-ICollection{Microsoft-AspNetCore-Mvc-Rendering-SelectListItem}- 'Pact.Web.Extensions.SelectListItemExtensions.GetDefaultIfNotValid(System.String,System.Collections.Generic.ICollection{Microsoft.AspNetCore.Mvc.Rendering.SelectListItem})')
  - [GetDefaultIfNotValid\`\`1(value,options)](#M-Pact-Web-Extensions-SelectListItemExtensions-GetDefaultIfNotValid``1-System-Nullable{``0},System-Collections-Generic-ICollection{Microsoft-AspNetCore-Mvc-Rendering-SelectListItem}- 'Pact.Web.Extensions.SelectListItemExtensions.GetDefaultIfNotValid``1(System.Nullable{``0},System.Collections.Generic.ICollection{Microsoft.AspNetCore.Mvc.Rendering.SelectListItem})')
  - [GetDefaultIfNotValid\`\`1(value,options)](#M-Pact-Web-Extensions-SelectListItemExtensions-GetDefaultIfNotValid``1-``0,System-Collections-Generic-ICollection{Microsoft-AspNetCore-Mvc-Rendering-SelectListItem}- 'Pact.Web.Extensions.SelectListItemExtensions.GetDefaultIfNotValid``1(``0,System.Collections.Generic.ICollection{Microsoft.AspNetCore.Mvc.Rendering.SelectListItem})')
  - [WithDefault(this,description)](#M-Pact-Web-Extensions-SelectListItemExtensions-WithDefault-System-Collections-Generic-ICollection{Microsoft-AspNetCore-Mvc-Rendering-SelectListItem},System-String- 'Pact.Web.Extensions.SelectListItemExtensions.WithDefault(System.Collections.Generic.ICollection{Microsoft.AspNetCore.Mvc.Rendering.SelectListItem},System.String)')
- [SessionExtensions](#T-Pact-Web-Extensions-SessionExtensions 'Pact.Web.Extensions.SessionExtensions')
  - [Get\`\`1(session,key)](#M-Pact-Web-Extensions-SessionExtensions-Get``1-Microsoft-AspNetCore-Http-ISession,System-String- 'Pact.Web.Extensions.SessionExtensions.Get``1(Microsoft.AspNetCore.Http.ISession,System.String)')
  - [Set\`\`1(session,key,value)](#M-Pact-Web-Extensions-SessionExtensions-Set``1-Microsoft-AspNetCore-Http-ISession,System-String,``0- 'Pact.Web.Extensions.SessionExtensions.Set``1(Microsoft.AspNetCore.Http.ISession,System.String,``0)')
- [StringExtensions](#T-Pact-Web-Extensions-StringExtensions 'Pact.Web.Extensions.StringExtensions')
  - [ForJs(html,content)](#M-Pact-Web-Extensions-StringExtensions-ForJs-Microsoft-AspNetCore-Mvc-Rendering-IHtmlHelper,System-String- 'Pact.Web.Extensions.StringExtensions.ForJs(Microsoft.AspNetCore.Mvc.Rendering.IHtmlHelper,System.String)')
  - [ForJs(html,content)](#M-Pact-Web-Extensions-StringExtensions-ForJs-Microsoft-AspNetCore-Mvc-Rendering-IHtmlHelper,Microsoft-AspNetCore-Html-HtmlString- 'Pact.Web.Extensions.StringExtensions.ForJs(Microsoft.AspNetCore.Mvc.Rendering.IHtmlHelper,Microsoft.AspNetCore.Html.HtmlString)')
  - [MakeSafeAttachmentHeader(filename,replaceChar)](#M-Pact-Web-Extensions-StringExtensions-MakeSafeAttachmentHeader-System-String,System-Char- 'Pact.Web.Extensions.StringExtensions.MakeSafeAttachmentHeader(System.String,System.Char)')

<a name='T-Pact-Web-Extensions-HtmlHelperExtensions'></a>
## HtmlHelperExtensions `type`

##### Namespace

Pact.Web.Extensions

<a name='M-Pact-Web-Extensions-HtmlHelperExtensions-DescriptionFor``2-Microsoft-AspNetCore-Mvc-Rendering-IHtmlHelper{``0},System-Linq-Expressions-Expression{System-Func{``0,``1}}-'></a>
### DescriptionFor\`\`2(html,expression) `method`

##### Summary

Similar to IdFor etc., just using display attribute for description

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| html | [Microsoft.AspNetCore.Mvc.Rendering.IHtmlHelper{\`\`0}](#T-Microsoft-AspNetCore-Mvc-Rendering-IHtmlHelper{``0} 'Microsoft.AspNetCore.Mvc.Rendering.IHtmlHelper{``0}') |  |
| expression | [System.Linq.Expressions.Expression{System.Func{\`\`0,\`\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,``1}}') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TModel |  |
| TValue |  |

<a name='T-Pact-Web-Extensions-SelectListItemExtensions'></a>
## SelectListItemExtensions `type`

##### Namespace

Pact.Web.Extensions

<a name='M-Pact-Web-Extensions-SelectListItemExtensions-GetDefaultIfNotValid-System-String,System-Collections-Generic-ICollection{Microsoft-AspNetCore-Mvc-Rendering-SelectListItem}-'></a>
### GetDefaultIfNotValid(value,options) `method`

##### Summary

Returns the first option value if the one passed is not present in the collection

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| options | [System.Collections.Generic.ICollection{Microsoft.AspNetCore.Mvc.Rendering.SelectListItem}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection 'System.Collections.Generic.ICollection{Microsoft.AspNetCore.Mvc.Rendering.SelectListItem}') |  |

<a name='M-Pact-Web-Extensions-SelectListItemExtensions-GetDefaultIfNotValid``1-System-Nullable{``0},System-Collections-Generic-ICollection{Microsoft-AspNetCore-Mvc-Rendering-SelectListItem}-'></a>
### GetDefaultIfNotValid\`\`1(value,options) `method`

##### Summary

Returns the first option value if the one passed is not present in the collection

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Nullable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable 'System.Nullable{``0}') |  |
| options | [System.Collections.Generic.ICollection{Microsoft.AspNetCore.Mvc.Rendering.SelectListItem}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection 'System.Collections.Generic.ICollection{Microsoft.AspNetCore.Mvc.Rendering.SelectListItem}') |  |

<a name='M-Pact-Web-Extensions-SelectListItemExtensions-GetDefaultIfNotValid``1-``0,System-Collections-Generic-ICollection{Microsoft-AspNetCore-Mvc-Rendering-SelectListItem}-'></a>
### GetDefaultIfNotValid\`\`1(value,options) `method`

##### Summary

Returns the first option value if the one passed is not present in the collection

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`\`0](#T-``0 '``0') |  |
| options | [System.Collections.Generic.ICollection{Microsoft.AspNetCore.Mvc.Rendering.SelectListItem}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection 'System.Collections.Generic.ICollection{Microsoft.AspNetCore.Mvc.Rendering.SelectListItem}') |  |

<a name='M-Pact-Web-Extensions-SelectListItemExtensions-WithDefault-System-Collections-Generic-ICollection{Microsoft-AspNetCore-Mvc-Rendering-SelectListItem},System-String-'></a>
### WithDefault(this,description) `method`

##### Summary

Insert a default option with empty value at the start of the list

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| this | [System.Collections.Generic.ICollection{Microsoft.AspNetCore.Mvc.Rendering.SelectListItem}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection 'System.Collections.Generic.ICollection{Microsoft.AspNetCore.Mvc.Rendering.SelectListItem}') |  |
| description | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='T-Pact-Web-Extensions-SessionExtensions'></a>
## SessionExtensions `type`

##### Namespace

Pact.Web.Extensions

<a name='M-Pact-Web-Extensions-SessionExtensions-Get``1-Microsoft-AspNetCore-Http-ISession,System-String-'></a>
### Get\`\`1(session,key) `method`

##### Summary

Deserialize a json object from the session

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| session | [Microsoft.AspNetCore.Http.ISession](#T-Microsoft-AspNetCore-Http-ISession 'Microsoft.AspNetCore.Http.ISession') |  |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Pact-Web-Extensions-SessionExtensions-Set``1-Microsoft-AspNetCore-Http-ISession,System-String,``0-'></a>
### Set\`\`1(session,key,value) `method`

##### Summary

Serialize a json value to the session

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| session | [Microsoft.AspNetCore.Http.ISession](#T-Microsoft-AspNetCore-Http-ISession 'Microsoft.AspNetCore.Http.ISession') |  |
| key | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| value | [\`\`0](#T-``0 '``0') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='T-Pact-Web-Extensions-StringExtensions'></a>
## StringExtensions `type`

##### Namespace

Pact.Web.Extensions

<a name='M-Pact-Web-Extensions-StringExtensions-ForJs-Microsoft-AspNetCore-Mvc-Rendering-IHtmlHelper,System-String-'></a>
### ForJs(html,content) `method`

##### Summary

Wraps a string with double-quotes whilst escaping the internal quotes for passing into javascript

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| html | [Microsoft.AspNetCore.Mvc.Rendering.IHtmlHelper](#T-Microsoft-AspNetCore-Mvc-Rendering-IHtmlHelper 'Microsoft.AspNetCore.Mvc.Rendering.IHtmlHelper') |  |
| content | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-Pact-Web-Extensions-StringExtensions-ForJs-Microsoft-AspNetCore-Mvc-Rendering-IHtmlHelper,Microsoft-AspNetCore-Html-HtmlString-'></a>
### ForJs(html,content) `method`

##### Summary

Wraps a string with double-quotes whilst escaping the internal quotes for passing into javascript

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| html | [Microsoft.AspNetCore.Mvc.Rendering.IHtmlHelper](#T-Microsoft-AspNetCore-Mvc-Rendering-IHtmlHelper 'Microsoft.AspNetCore.Mvc.Rendering.IHtmlHelper') |  |
| content | [Microsoft.AspNetCore.Html.HtmlString](#T-Microsoft-AspNetCore-Html-HtmlString 'Microsoft.AspNetCore.Html.HtmlString') |  |

<a name='M-Pact-Web-Extensions-StringExtensions-MakeSafeAttachmentHeader-System-String,System-Char-'></a>
### MakeSafeAttachmentHeader(filename,replaceChar) `method`

##### Summary

Prepares the content of the attachment header with safe escaping

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| filename | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| replaceChar | [System.Char](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char 'System.Char') |  |
