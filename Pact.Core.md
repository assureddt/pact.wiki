<a name='assembly'></a>
# Pact.Core

## Contents

- [CollectionExtensions](#T-Pact-Core-Extensions-CollectionExtensions 'Pact.Core.Extensions.CollectionExtensions')
  - [CartesianProduct\`\`1(sequences)](#M-Pact-Core-Extensions-CollectionExtensions-CartesianProduct``1-System-Collections-Generic-IEnumerable{System-Collections-Generic-IEnumerable{``0}}- 'Pact.Core.Extensions.CollectionExtensions.CartesianProduct``1(System.Collections.Generic.IEnumerable{System.Collections.Generic.IEnumerable{``0}})')
  - [Distinct\`\`2(source,projection)](#M-Pact-Core-Extensions-CollectionExtensions-Distinct``2-System-Collections-Generic-IEnumerable{``0},System-Func{``0,``1}- 'Pact.Core.Extensions.CollectionExtensions.Distinct``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1})')
  - [Except\`\`2(source,second,projection)](#M-Pact-Core-Extensions-CollectionExtensions-Except``2-System-Collections-Generic-IEnumerable{``0},System-Collections-Generic-IEnumerable{``0},System-Func{``0,``1}- 'Pact.Core.Extensions.CollectionExtensions.Except``2(System.Collections.Generic.IEnumerable{``0},System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1})')
  - [Flatten\`\`1(source,selector)](#M-Pact-Core-Extensions-CollectionExtensions-Flatten``1-System-Collections-Generic-IEnumerable{``0},System-Func{``0,System-Collections-Generic-IEnumerable{``0}}- 'Pact.Core.Extensions.CollectionExtensions.Flatten``1(System.Collections.Generic.IEnumerable{``0},System.Func{``0,System.Collections.Generic.IEnumerable{``0}})')
  - [FormatListForTooltip\`\`1(this,propSelector,preventWrap,listClass)](#M-Pact-Core-Extensions-CollectionExtensions-FormatListForTooltip``1-System-Collections-Generic-IEnumerable{``0},System-Func{``0,System-String},System-Boolean,System-String- 'Pact.Core.Extensions.CollectionExtensions.FormatListForTooltip``1(System.Collections.Generic.IEnumerable{``0},System.Func{``0,System.String},System.Boolean,System.String)')
  - [NormalizeOrder\`\`1(collection,propSelector,baseIndex)](#M-Pact-Core-Extensions-CollectionExtensions-NormalizeOrder``1-System-Collections-Generic-ICollection{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Int32}},System-Int32- 'Pact.Core.Extensions.CollectionExtensions.NormalizeOrder``1(System.Collections.Generic.ICollection{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Int32}},System.Int32)')
  - [OrderByIndex\`\`2(source,innerIdSelector,index)](#M-Pact-Core-Extensions-CollectionExtensions-OrderByIndex``2-System-Collections-Generic-IEnumerable{``0},System-Func{``0,``1},``1[]- 'Pact.Core.Extensions.CollectionExtensions.OrderByIndex``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1},``1[])')
  - [PropertyCsv\`\`1(this,propSelector,separator)](#M-Pact-Core-Extensions-CollectionExtensions-PropertyCsv``1-System-Collections-Generic-ICollection{``0},System-Func{``0,System-String},System-String- 'Pact.Core.Extensions.CollectionExtensions.PropertyCsv``1(System.Collections.Generic.ICollection{``0},System.Func{``0,System.String},System.String)')
  - [Shuffle\`\`1(list)](#M-Pact-Core-Extensions-CollectionExtensions-Shuffle``1-System-Collections-Generic-IList{``0}- 'Pact.Core.Extensions.CollectionExtensions.Shuffle``1(System.Collections.Generic.IList{``0})')
- [ColorExtensions](#T-Pact-Core-Extensions-ColorExtensions 'Pact.Core.Extensions.ColorExtensions')
  - [GetRandomKnownColors(number)](#M-Pact-Core-Extensions-ColorExtensions-GetRandomKnownColors-System-Int32- 'Pact.Core.Extensions.ColorExtensions.GetRandomKnownColors(System.Int32)')
  - [ToCssHex(value,withAlpha)](#M-Pact-Core-Extensions-ColorExtensions-ToCssHex-System-Drawing-Color,System-Boolean- 'Pact.Core.Extensions.ColorExtensions.ToCssHex(System.Drawing.Color,System.Boolean)')
- [ComparableExtensions](#T-Pact-Core-Extensions-ComparableExtensions 'Pact.Core.Extensions.ComparableExtensions')
  - [IsInRange\`\`1(value,lower,upper,comparison)](#M-Pact-Core-Extensions-ComparableExtensions-IsInRange``1-``0,``0,``0,Pact-Core-Extensions-ComparableExtensions-RangeExtremityInclusion- 'Pact.Core.Extensions.ComparableExtensions.IsInRange``1(``0,``0,``0,Pact.Core.Extensions.ComparableExtensions.RangeExtremityInclusion)')
- [DateExtensions](#T-Pact-Core-Extensions-DateExtensions 'Pact.Core.Extensions.DateExtensions')
  - [Earliest(dt)](#M-Pact-Core-Extensions-DateExtensions-Earliest-System-DateTime[]- 'Pact.Core.Extensions.DateExtensions.Earliest(System.DateTime[])')
  - [GetBusinessDays(start,end,holidays)](#M-Pact-Core-Extensions-DateExtensions-GetBusinessDays-System-DateTime,System-DateTime,System-DateTime[]- 'Pact.Core.Extensions.DateExtensions.GetBusinessDays(System.DateTime,System.DateTime,System.DateTime[])')
  - [GetBusinessDays(start,end,workdayStartTime,workdayEndTime,holidays)](#M-Pact-Core-Extensions-DateExtensions-GetBusinessDays-System-DateTime,System-DateTime,System-TimeSpan,System-TimeSpan,System-DateTime[]- 'Pact.Core.Extensions.DateExtensions.GetBusinessDays(System.DateTime,System.DateTime,System.TimeSpan,System.TimeSpan,System.DateTime[])')
  - [Latest(dt)](#M-Pact-Core-Extensions-DateExtensions-Latest-System-DateTime[]- 'Pact.Core.Extensions.DateExtensions.Latest(System.DateTime[])')
- [EnumExtensions](#T-Pact-Core-Extensions-EnumExtensions 'Pact.Core.Extensions.EnumExtensions')
  - [GetWithOrder\`\`1(type)](#M-Pact-Core-Extensions-EnumExtensions-GetWithOrder``1-System-Type- 'Pact.Core.Extensions.EnumExtensions.GetWithOrder``1(System.Type)')
  - [Values\`\`1()](#M-Pact-Core-Extensions-EnumExtensions-Values``1 'Pact.Core.Extensions.EnumExtensions.Values``1')
- [GenericExtensions](#T-Pact-Core-Extensions-GenericExtensions 'Pact.Core.Extensions.GenericExtensions')
  - [GetPropertyValue\`\`2(target,propSelector)](#M-Pact-Core-Extensions-GenericExtensions-GetPropertyValue``2-``0,System-Linq-Expressions-Expression{System-Func{``0,``1}}- 'Pact.Core.Extensions.GenericExtensions.GetPropertyValue``2(``0,System.Linq.Expressions.Expression{System.Func{``0,``1}})')
  - [SetPropertyValue\`\`2(target,propSelector,value)](#M-Pact-Core-Extensions-GenericExtensions-SetPropertyValue``2-``0,System-Linq-Expressions-Expression{System-Func{``0,``1}},``1- 'Pact.Core.Extensions.GenericExtensions.SetPropertyValue``2(``0,System.Linq.Expressions.Expression{System.Func{``0,``1}},``1)')
  - [ToJson\`\`1(obj,indent,ignoreNull,stringEscape)](#M-Pact-Core-Extensions-GenericExtensions-ToJson``1-``0,System-Boolean,System-Boolean,System-Boolean- 'Pact.Core.Extensions.GenericExtensions.ToJson``1(``0,System.Boolean,System.Boolean,System.Boolean)')
- [HostBuilderExtensions](#T-Pact-Core-Extensions-HostBuilderExtensions 'Pact.Core.Extensions.HostBuilderExtensions')
  - [ConfigureSharedSettings(builder,args)](#M-Pact-Core-Extensions-HostBuilderExtensions-ConfigureSharedSettings-Microsoft-Extensions-Hosting-IHostBuilder,System-String[]- 'Pact.Core.Extensions.HostBuilderExtensions.ConfigureSharedSettings(Microsoft.Extensions.Hosting.IHostBuilder,System.String[])')
- [HttpClientExtensions](#T-Pact-Core-Extensions-HttpClientExtensions 'Pact.Core.Extensions.HttpClientExtensions')
  - [PostAsJsonAsync\`\`1(httpClient,url,data)](#M-Pact-Core-Extensions-HttpClientExtensions-PostAsJsonAsync``1-System-Net-Http-HttpClient,System-String,``0- 'Pact.Core.Extensions.HttpClientExtensions.PostAsJsonAsync``1(System.Net.Http.HttpClient,System.String,``0)')
  - [PutAsJsonAsync\`\`1(httpClient,url,data)](#M-Pact-Core-Extensions-HttpClientExtensions-PutAsJsonAsync``1-System-Net-Http-HttpClient,System-String,``0- 'Pact.Core.Extensions.HttpClientExtensions.PutAsJsonAsync``1(System.Net.Http.HttpClient,System.String,``0)')
- [HttpContentExtensions](#T-Pact-Core-Extensions-HttpContentExtensions 'Pact.Core.Extensions.HttpContentExtensions')
  - [ReadAsJsonAsync\`\`1(content)](#M-Pact-Core-Extensions-HttpContentExtensions-ReadAsJsonAsync``1-System-Net-Http-HttpContent- 'Pact.Core.Extensions.HttpContentExtensions.ReadAsJsonAsync``1(System.Net.Http.HttpContent)')
- [HttpContextExtensions](#T-Pact-Core-Extensions-HttpContextExtensions 'Pact.Core.Extensions.HttpContextExtensions')
  - [IsLocal(ctx)](#M-Pact-Core-Extensions-HttpContextExtensions-IsLocal-Microsoft-AspNetCore-Http-HttpContext- 'Pact.Core.Extensions.HttpContextExtensions.IsLocal(Microsoft.AspNetCore.Http.HttpContext)')
  - [IsSafe(context,safeIps)](#M-Pact-Core-Extensions-HttpContextExtensions-IsSafe-Microsoft-AspNetCore-Http-HttpContext,System-String[]- 'Pact.Core.Extensions.HttpContextExtensions.IsSafe(Microsoft.AspNetCore.Http.HttpContext,System.String[])')
- [HttpRequestExtensions](#T-Pact-Core-Extensions-HttpRequestExtensions 'Pact.Core.Extensions.HttpRequestExtensions')
  - [IsAjaxRequest(request)](#M-Pact-Core-Extensions-HttpRequestExtensions-IsAjaxRequest-Microsoft-AspNetCore-Http-HttpRequest- 'Pact.Core.Extensions.HttpRequestExtensions.IsAjaxRequest(Microsoft.AspNetCore.Http.HttpRequest)')
- [MemberInfoExtensions](#T-Pact-Core-Extensions-MemberInfoExtensions 'Pact.Core.Extensions.MemberInfoExtensions')
  - [GetAttributeOfType\`\`1(memInfo)](#M-Pact-Core-Extensions-MemberInfoExtensions-GetAttributeOfType``1-System-Reflection-MemberInfo- 'Pact.Core.Extensions.MemberInfoExtensions.GetAttributeOfType``1(System.Reflection.MemberInfo)')
  - [GetDescription(memInfo)](#M-Pact-Core-Extensions-MemberInfoExtensions-GetDescription-System-Reflection-MemberInfo- 'Pact.Core.Extensions.MemberInfoExtensions.GetDescription(System.Reflection.MemberInfo)')
  - [GetName(memInfo)](#M-Pact-Core-Extensions-MemberInfoExtensions-GetName-System-Reflection-MemberInfo- 'Pact.Core.Extensions.MemberInfoExtensions.GetName(System.Reflection.MemberInfo)')
  - [GetOrder(memInfo)](#M-Pact-Core-Extensions-MemberInfoExtensions-GetOrder-System-Reflection-MemberInfo- 'Pact.Core.Extensions.MemberInfoExtensions.GetOrder(System.Reflection.MemberInfo)')
- [ObjectExtensions](#T-Pact-Core-Extensions-ObjectExtensions 'Pact.Core.Extensions.ObjectExtensions')
  - [GetAttributeOfType\`\`1(obj)](#M-Pact-Core-Extensions-ObjectExtensions-GetAttributeOfType``1-System-Object- 'Pact.Core.Extensions.ObjectExtensions.GetAttributeOfType``1(System.Object)')
  - [GetDescription(obj)](#M-Pact-Core-Extensions-ObjectExtensions-GetDescription-System-Object- 'Pact.Core.Extensions.ObjectExtensions.GetDescription(System.Object)')
  - [GetName(obj)](#M-Pact-Core-Extensions-ObjectExtensions-GetName-System-Object- 'Pact.Core.Extensions.ObjectExtensions.GetName(System.Object)')
  - [GetOrder(obj)](#M-Pact-Core-Extensions-ObjectExtensions-GetOrder-System-Object- 'Pact.Core.Extensions.ObjectExtensions.GetOrder(System.Object)')
- [StringExtensions](#T-Pact-Core-Extensions-StringExtensions 'Pact.Core.Extensions.StringExtensions')
  - [Ellipsis(source,maximum)](#M-Pact-Core-Extensions-StringExtensions-Ellipsis-System-String,System-Int32- 'Pact.Core.Extensions.StringExtensions.Ellipsis(System.String,System.Int32)')
  - [FromJson\`\`1(value,relaxedArrayEnclosure)](#M-Pact-Core-Extensions-StringExtensions-FromJson``1-System-String,System-Boolean- 'Pact.Core.Extensions.StringExtensions.FromJson``1(System.String,System.Boolean)')
  - [GetEmailAddresses(input)](#M-Pact-Core-Extensions-StringExtensions-GetEmailAddresses-System-String- 'Pact.Core.Extensions.StringExtensions.GetEmailAddresses(System.String)')
  - [GetLines(value,wrapAt,maxLength)](#M-Pact-Core-Extensions-StringExtensions-GetLines-System-String,System-Int32,System-Int32- 'Pact.Core.Extensions.StringExtensions.GetLines(System.String,System.Int32,System.Int32)')
  - [IsBasicUppercaseLetter(c)](#M-Pact-Core-Extensions-StringExtensions-IsBasicUppercaseLetter-System-Char- 'Pact.Core.Extensions.StringExtensions.IsBasicUppercaseLetter(System.Char)')
  - [MakeSafeFilename(filename,replaceChar)](#M-Pact-Core-Extensions-StringExtensions-MakeSafeFilename-System-String,System-Char- 'Pact.Core.Extensions.StringExtensions.MakeSafeFilename(System.String,System.Char)')
  - [Masked(source,count,invert)](#M-Pact-Core-Extensions-StringExtensions-Masked-System-String,System-Int32,System-Boolean- 'Pact.Core.Extensions.StringExtensions.Masked(System.String,System.Int32,System.Boolean)')
  - [Masked(source,start,count,invert)](#M-Pact-Core-Extensions-StringExtensions-Masked-System-String,System-Int32,System-Int32,System-Boolean- 'Pact.Core.Extensions.StringExtensions.Masked(System.String,System.Int32,System.Int32,System.Boolean)')
  - [Masked(source,maskValue,start,count,invert)](#M-Pact-Core-Extensions-StringExtensions-Masked-System-String,System-Char,System-Int32,System-Int32,System-Boolean- 'Pact.Core.Extensions.StringExtensions.Masked(System.String,System.Char,System.Int32,System.Int32,System.Boolean)')
  - [StripNonAlphaNumeric(value,replacement)](#M-Pact-Core-Extensions-StringExtensions-StripNonAlphaNumeric-System-String,System-String- 'Pact.Core.Extensions.StringExtensions.StripNonAlphaNumeric(System.String,System.String)')
  - [ToNullable\`\`1(s)](#M-Pact-Core-Extensions-StringExtensions-ToNullable``1-System-String- 'Pact.Core.Extensions.StringExtensions.ToNullable``1(System.String)')

<a name='T-Pact-Core-Extensions-CollectionExtensions'></a>
## CollectionExtensions `type`

##### Namespace

Pact.Core.Extensions

<a name='M-Pact-Core-Extensions-CollectionExtensions-CartesianProduct``1-System-Collections-Generic-IEnumerable{System-Collections-Generic-IEnumerable{``0}}-'></a>
### CartesianProduct\`\`1(sequences) `method`

##### Summary

Fancy means of getting a set of all permutations from a set of values passed in, from here: https://blogs.msdn.microsoft.com/ericlippert/2010/06/28/computing-a-cartesian-product-with-linq/
e.g.
[
    [1, 2],
    [1, 2]
]
=>
[[1, 1], [1, 2], [2, 1], [2, 2]]

##### Returns

The cartesian product set

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sequences | [System.Collections.Generic.IEnumerable{System.Collections.Generic.IEnumerable{\`\`0}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.IEnumerable{``0}}') | The seed set |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Pact-Core-Extensions-CollectionExtensions-Distinct``2-System-Collections-Generic-IEnumerable{``0},System-Func{``0,``1}-'></a>
### Distinct\`\`2(source,projection) `method`

##### Summary

Determines object distinction purely based on a specified property (i.e. not object equality comparison)

##### Returns

The distinct collection

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.Collections.Generic.IEnumerable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{``0}') | The source collection |
| projection | [System.Func{\`\`0,\`\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{``0,``1}') | The selector function for the distinction property |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The collection type |
| TValue | The type of the property to compare |

<a name='M-Pact-Core-Extensions-CollectionExtensions-Except``2-System-Collections-Generic-IEnumerable{``0},System-Collections-Generic-IEnumerable{``0},System-Func{``0,``1}-'></a>
### Except\`\`2(source,second,projection) `method`

##### Summary

Removes a set of objects from a collection based on a specific property value

##### Returns

The collection without the specified elements

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.Collections.Generic.IEnumerable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{``0}') | The source collection |
| second | [System.Collections.Generic.IEnumerable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{``0}') | The collection of objects to be excluded |
| projection | [System.Func{\`\`0,\`\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{``0,``1}') | The selector function for the distinction property |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The collection type |
| TValue | The type of the property to compare |

<a name='M-Pact-Core-Extensions-CollectionExtensions-Flatten``1-System-Collections-Generic-IEnumerable{``0},System-Func{``0,System-Collections-Generic-IEnumerable{``0}}-'></a>
### Flatten\`\`1(source,selector) `method`

##### Summary

Flattens a hierarchical tree of objects containing specified child collections

##### Returns

A flat collection of all objects in the tree (not necessarily distinct)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.Collections.Generic.IEnumerable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{``0}') | The top level nodes |
| selector | [System.Func{\`\`0,System.Collections.Generic.IEnumerable{\`\`0}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{``0,System.Collections.Generic.IEnumerable{``0}}') | A selector function for the child collection in each node |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Pact-Core-Extensions-CollectionExtensions-FormatListForTooltip``1-System-Collections-Generic-IEnumerable{``0},System-Func{``0,System-String},System-Boolean,System-String-'></a>
### FormatListForTooltip\`\`1(this,propSelector,preventWrap,listClass) `method`

##### Summary

Formats an unordered HTML list for the designated property in a collection

##### Returns

The raw HTML string

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| this | [System.Collections.Generic.IEnumerable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{``0}') | The collection to extract the list from |
| propSelector | [System.Func{\`\`0,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{``0,System.String}') | A selector function for the property to display |
| preventWrap | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Introduces non-breaking spaces to the items |
| listClass | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | An optional CSS class to apply to the unordered list element |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Pact-Core-Extensions-CollectionExtensions-NormalizeOrder``1-System-Collections-Generic-ICollection{``0},System-Linq-Expressions-Expression{System-Func{``0,System-Int32}},System-Int32-'></a>
### NormalizeOrder\`\`1(collection,propSelector,baseIndex) `method`

##### Summary

Normalizes a specified order property value on a collection to be 1-based

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| collection | [System.Collections.Generic.ICollection{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection 'System.Collections.Generic.ICollection{``0}') | The collection containing the property to be normalized |
| propSelector | [System.Linq.Expressions.Expression{System.Func{\`\`0,System.Int32}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,System.Int32}}') | A selection expression for the integer property being normalized |
| baseIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The base number to normalize from |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Pact-Core-Extensions-CollectionExtensions-OrderByIndex``2-System-Collections-Generic-IEnumerable{``0},System-Func{``0,``1},``1[]-'></a>
### OrderByIndex\`\`2(source,innerIdSelector,index) `method`

##### Summary

Order a collection to follow the index order defined in another collection

##### Returns

The re-ordered collection

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.Collections.Generic.IEnumerable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{``0}') | The collection to reorder |
| innerIdSelector | [System.Func{\`\`0,\`\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{``0,``1}') | The selector function for the index field in the collection |
| index | [\`\`1[]](#T-``1[] '``1[]') | The index defining the desired order |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The collection type |
| T2 | The index type |

<a name='M-Pact-Core-Extensions-CollectionExtensions-PropertyCsv``1-System-Collections-Generic-ICollection{``0},System-Func{``0,System-String},System-String-'></a>
### PropertyCsv\`\`1(this,propSelector,separator) `method`

##### Summary

Abbreviation for a quick CSV from a specified property in a collection

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| this | [System.Collections.Generic.ICollection{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection 'System.Collections.Generic.ICollection{``0}') | The collection to use |
| propSelector | [System.Func{\`\`0,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{``0,System.String}') | A selector function for the property to include, returning a string |
| separator | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The separator string to use |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Pact-Core-Extensions-CollectionExtensions-Shuffle``1-System-Collections-Generic-IList{``0}-'></a>
### Shuffle\`\`1(list) `method`

##### Summary

Random re-ordering of a collection

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| list | [System.Collections.Generic.IList{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{``0}') | Th collection |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='T-Pact-Core-Extensions-ColorExtensions'></a>
## ColorExtensions `type`

##### Namespace

Pact.Core.Extensions

<a name='M-Pact-Core-Extensions-ColorExtensions-GetRandomKnownColors-System-Int32-'></a>
### GetRandomKnownColors(number) `method`

##### Summary

Gets a specific number of distinct random known colors

##### Returns

The list of colors

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| number | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | How many you want |

<a name='M-Pact-Core-Extensions-ColorExtensions-ToCssHex-System-Drawing-Color,System-Boolean-'></a>
### ToCssHex(value,withAlpha) `method`

##### Summary

Formats the color as a hash-prefixed hex value (for CSS)

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Drawing.Color](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Drawing.Color 'System.Drawing.Color') | The color |
| withAlpha | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to include the alpha channel |

<a name='T-Pact-Core-Extensions-ComparableExtensions'></a>
## ComparableExtensions `type`

##### Namespace

Pact.Core.Extensions

<a name='M-Pact-Core-Extensions-ComparableExtensions-IsInRange``1-``0,``0,``0,Pact-Core-Extensions-ComparableExtensions-RangeExtremityInclusion-'></a>
### IsInRange\`\`1(value,lower,upper,comparison) `method`

##### Summary

Determines if a value falls in a defined range based on inclusivity criteria

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`\`0](#T-``0 '``0') | The value to be checked |
| lower | [\`\`0](#T-``0 '``0') | The lower extent of the range |
| upper | [\`\`0](#T-``0 '``0') | The upper extent of the range |
| comparison | [Pact.Core.Extensions.ComparableExtensions.RangeExtremityInclusion](#T-Pact-Core-Extensions-ComparableExtensions-RangeExtremityInclusion 'Pact.Core.Extensions.ComparableExtensions.RangeExtremityInclusion') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='T-Pact-Core-Extensions-DateExtensions'></a>
## DateExtensions `type`

##### Namespace

Pact.Core.Extensions

<a name='M-Pact-Core-Extensions-DateExtensions-Earliest-System-DateTime[]-'></a>
### Earliest(dt) `method`

##### Summary

Returns the earliest of 2 dates

##### Returns

Whichever is the earliest

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime[] 'System.DateTime[]') |  |

<a name='M-Pact-Core-Extensions-DateExtensions-GetBusinessDays-System-DateTime,System-DateTime,System-DateTime[]-'></a>
### GetBusinessDays(start,end,holidays) `method`

##### Summary

Returns the precise number of working days between 2 date-times (assuming Monday-Friday working week)

##### Returns

The decimal working days difference between the date-times

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| start | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | Start date |
| end | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | End date |
| holidays | [System.DateTime[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime[] 'System.DateTime[]') | Optional collection of holiday dates to add to the exclusion |

<a name='M-Pact-Core-Extensions-DateExtensions-GetBusinessDays-System-DateTime,System-DateTime,System-TimeSpan,System-TimeSpan,System-DateTime[]-'></a>
### GetBusinessDays(start,end,workdayStartTime,workdayEndTime,holidays) `method`

##### Summary

Returns the precise number of working days between 2 date-times (assuming Monday-Friday working week), factoring in actual working hours

##### Returns

The timespan difference between the date-times

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| start | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | Start date |
| end | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | End date |
| workdayStartTime | [System.TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan') | The time the working day starts |
| workdayEndTime | [System.TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan') | The time the working day ends |
| holidays | [System.DateTime[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime[] 'System.DateTime[]') | Optional collection of holiday dates to add to the exclusion |

<a name='M-Pact-Core-Extensions-DateExtensions-Latest-System-DateTime[]-'></a>
### Latest(dt) `method`

##### Summary

Returns the latest of 2 dates

##### Returns

Whichever is the latest

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dt | [System.DateTime[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime[] 'System.DateTime[]') |  |

<a name='T-Pact-Core-Extensions-EnumExtensions'></a>
## EnumExtensions `type`

##### Namespace

Pact.Core.Extensions

<a name='M-Pact-Core-Extensions-EnumExtensions-GetWithOrder``1-System-Type-'></a>
### GetWithOrder\`\`1(type) `method`

##### Summary

Returns all the values in an enum as a collection, respecting the order attribute

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [System.Type](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Type 'System.Type') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TEnum |  |

<a name='M-Pact-Core-Extensions-EnumExtensions-Values``1'></a>
### Values\`\`1() `method`

##### Summary

Returns all the values in an enum as a collection, respecting the order attribute

##### Returns



##### Parameters

This method has no parameters.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TEnum |  |

<a name='T-Pact-Core-Extensions-GenericExtensions'></a>
## GenericExtensions `type`

##### Namespace

Pact.Core.Extensions

<a name='M-Pact-Core-Extensions-GenericExtensions-GetPropertyValue``2-``0,System-Linq-Expressions-Expression{System-Func{``0,``1}}-'></a>
### GetPropertyValue\`\`2(target,propSelector) `method`

##### Summary

Get a property value via an expression (involves reflection)

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| target | [\`\`0](#T-``0 '``0') |  |
| propSelector | [System.Linq.Expressions.Expression{System.Func{\`\`0,\`\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,``1}}') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |
| TValue |  |

<a name='M-Pact-Core-Extensions-GenericExtensions-SetPropertyValue``2-``0,System-Linq-Expressions-Expression{System-Func{``0,``1}},``1-'></a>
### SetPropertyValue\`\`2(target,propSelector,value) `method`

##### Summary

Set a property value via an expression (involves reflection)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| target | [\`\`0](#T-``0 '``0') |  |
| propSelector | [System.Linq.Expressions.Expression{System.Func{\`\`0,\`\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,``1}}') |  |
| value | [\`\`1](#T-``1 '``1') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |
| TValue |  |

<a name='M-Pact-Core-Extensions-GenericExtensions-ToJson``1-``0,System-Boolean,System-Boolean,System-Boolean-'></a>
### ToJson\`\`1(obj,indent,ignoreNull,stringEscape) `method`

##### Summary

Returns a Json formatted string representation of the object

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [\`\`0](#T-``0 '``0') |  |
| indent | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Prettify the output |
| ignoreNull | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | If true, properties with null values will be omitted from the output |
| stringEscape | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | If true, HTML content is escaped |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='T-Pact-Core-Extensions-HostBuilderExtensions'></a>
## HostBuilderExtensions `type`

##### Namespace

Pact.Core.Extensions

<a name='M-Pact-Core-Extensions-HostBuilderExtensions-ConfigureSharedSettings-Microsoft-Extensions-Hosting-IHostBuilder,System-String[]-'></a>
### ConfigureSharedSettings(builder,args) `method`

##### Summary

Adds "sharedsettings(.*).json" as the initial source of settings (intended to be a single origin in the project to reduce need for common settings in appsettings.json)

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| builder | [Microsoft.Extensions.Hosting.IHostBuilder](#T-Microsoft-Extensions-Hosting-IHostBuilder 'Microsoft.Extensions.Hosting.IHostBuilder') |  |
| args | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') |  |

<a name='T-Pact-Core-Extensions-HttpClientExtensions'></a>
## HttpClientExtensions `type`

##### Namespace

Pact.Core.Extensions

<a name='M-Pact-Core-Extensions-HttpClientExtensions-PostAsJsonAsync``1-System-Net-Http-HttpClient,System-String,``0-'></a>
### PostAsJsonAsync\`\`1(httpClient,url,data) `method`

##### Summary

Basic POST object to url as Json

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| httpClient | [System.Net.Http.HttpClient](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpClient 'System.Net.Http.HttpClient') |  |
| url | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| data | [\`\`0](#T-``0 '``0') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Pact-Core-Extensions-HttpClientExtensions-PutAsJsonAsync``1-System-Net-Http-HttpClient,System-String,``0-'></a>
### PutAsJsonAsync\`\`1(httpClient,url,data) `method`

##### Summary

Basic PUT object to url as Json

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| httpClient | [System.Net.Http.HttpClient](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpClient 'System.Net.Http.HttpClient') |  |
| url | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| data | [\`\`0](#T-``0 '``0') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='T-Pact-Core-Extensions-HttpContentExtensions'></a>
## HttpContentExtensions `type`

##### Namespace

Pact.Core.Extensions

<a name='M-Pact-Core-Extensions-HttpContentExtensions-ReadAsJsonAsync``1-System-Net-Http-HttpContent-'></a>
### ReadAsJsonAsync\`\`1(content) `method`

##### Summary

Read HTTP Content as Json object

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| content | [System.Net.Http.HttpContent](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpContent 'System.Net.Http.HttpContent') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='T-Pact-Core-Extensions-HttpContextExtensions'></a>
## HttpContextExtensions `type`

##### Namespace

Pact.Core.Extensions

<a name='M-Pact-Core-Extensions-HttpContextExtensions-IsLocal-Microsoft-AspNetCore-Http-HttpContext-'></a>
### IsLocal(ctx) `method`

##### Summary

Compares remote and local endpoints of the connection to determine locality

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ctx | [Microsoft.AspNetCore.Http.HttpContext](#T-Microsoft-AspNetCore-Http-HttpContext 'Microsoft.AspNetCore.Http.HttpContext') |  |

<a name='M-Pact-Core-Extensions-HttpContextExtensions-IsSafe-Microsoft-AspNetCore-Http-HttpContext,System-String[]-'></a>
### IsSafe(context,safeIps) `method`

##### Summary

Compares the remote IP of the context to a provided set of "Safe" IPs

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| context | [Microsoft.AspNetCore.Http.HttpContext](#T-Microsoft-AspNetCore-Http-HttpContext 'Microsoft.AspNetCore.Http.HttpContext') |  |
| safeIps | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') |  |

<a name='T-Pact-Core-Extensions-HttpRequestExtensions'></a>
## HttpRequestExtensions `type`

##### Namespace

Pact.Core.Extensions

<a name='M-Pact-Core-Extensions-HttpRequestExtensions-IsAjaxRequest-Microsoft-AspNetCore-Http-HttpRequest-'></a>
### IsAjaxRequest(request) `method`

##### Summary

Determines whether the specified HTTP request is an AJAX request.

##### Returns

true if the specified HTTP request is an AJAX request; otherwise, false.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| request | [Microsoft.AspNetCore.Http.HttpRequest](#T-Microsoft-AspNetCore-Http-HttpRequest 'Microsoft.AspNetCore.Http.HttpRequest') | The HTTP request. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | The `request` parameter is null (Nothing in Visual Basic). |

<a name='T-Pact-Core-Extensions-MemberInfoExtensions'></a>
## MemberInfoExtensions `type`

##### Namespace

Pact.Core.Extensions

<a name='M-Pact-Core-Extensions-MemberInfoExtensions-GetAttributeOfType``1-System-Reflection-MemberInfo-'></a>
### GetAttributeOfType\`\`1(memInfo) `method`

##### Summary

Gets an attribute from member info

##### Returns

The attribute of type T that exists on the enum value, null if not present

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| memInfo | [System.Reflection.MemberInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.MemberInfo 'System.Reflection.MemberInfo') | The member info |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the attribute you want to retrieve |

<a name='M-Pact-Core-Extensions-MemberInfoExtensions-GetDescription-System-Reflection-MemberInfo-'></a>
### GetDescription(memInfo) `method`

##### Summary

Gets Description attribute metadata for member info, falling back to some alternatives if absent

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| memInfo | [System.Reflection.MemberInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.MemberInfo 'System.Reflection.MemberInfo') | The member info |

<a name='M-Pact-Core-Extensions-MemberInfoExtensions-GetName-System-Reflection-MemberInfo-'></a>
### GetName(memInfo) `method`

##### Summary

Gets Name attribute metadata for member info, falling back to some alternatives if absent

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| memInfo | [System.Reflection.MemberInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.MemberInfo 'System.Reflection.MemberInfo') | The member info |

<a name='M-Pact-Core-Extensions-MemberInfoExtensions-GetOrder-System-Reflection-MemberInfo-'></a>
### GetOrder(memInfo) `method`

##### Summary

Gets Order attribute metadata for member info

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| memInfo | [System.Reflection.MemberInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.MemberInfo 'System.Reflection.MemberInfo') | The member info |

<a name='T-Pact-Core-Extensions-ObjectExtensions'></a>
## ObjectExtensions `type`

##### Namespace

Pact.Core.Extensions

<a name='M-Pact-Core-Extensions-ObjectExtensions-GetAttributeOfType``1-System-Object-'></a>
### GetAttributeOfType\`\`1(obj) `method`

##### Summary

Gets an attribute on an object

##### Returns

The attribute of type T that exists on the enum value, null if not present

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the attribute you want to retrieve |

<a name='M-Pact-Core-Extensions-ObjectExtensions-GetDescription-System-Object-'></a>
### GetDescription(obj) `method`

##### Summary

Gets Description attribute metadata for an object, falling back to some alternatives if absent

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') |  |

<a name='M-Pact-Core-Extensions-ObjectExtensions-GetName-System-Object-'></a>
### GetName(obj) `method`

##### Summary

Gets Name attribute metadata for an object, falling back to some alternatives if absent

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') |  |

<a name='M-Pact-Core-Extensions-ObjectExtensions-GetOrder-System-Object-'></a>
### GetOrder(obj) `method`

##### Summary

Gets Order attribute metadata for an object

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') |  |

<a name='T-Pact-Core-Extensions-StringExtensions'></a>
## StringExtensions `type`

##### Namespace

Pact.Core.Extensions

<a name='M-Pact-Core-Extensions-StringExtensions-Ellipsis-System-String,System-Int32-'></a>
### Ellipsis(source,maximum) `method`

##### Summary

Truncates a long string to a specified length and includes an ellipsis string at the end

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| maximum | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') |  |

<a name='M-Pact-Core-Extensions-StringExtensions-FromJson``1-System-String,System-Boolean-'></a>
### FromJson\`\`1(value,relaxedArrayEnclosure) `method`

##### Summary

Converts a Json string to its representative object of the defined type

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| relaxedArrayEnclosure | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | If true, isn't picky about square brackets wrapping a comma-separated list of objects |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Pact-Core-Extensions-StringExtensions-GetEmailAddresses-System-String-'></a>
### GetEmailAddresses(input) `method`

##### Summary

Extracts clean email addresses from a csv-style string that may contain descriptional info

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| input | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-Pact-Core-Extensions-StringExtensions-GetLines-System-String,System-Int32,System-Int32-'></a>
### GetLines(value,wrapAt,maxLength) `method`

##### Summary

Simplifies a big string into a series of lines of maximum specified length, with ellipsis applied at the end of the overall max length (breaks and reassembles on whitespace characters)

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full string |
| wrapAt | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Maximum length of each line |
| maxLength | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Capped overall length of the string (excess results in ellipsis) |

<a name='M-Pact-Core-Extensions-StringExtensions-IsBasicUppercaseLetter-System-Char-'></a>
### IsBasicUppercaseLetter(c) `method`

##### Summary

Simple check for pure A-Z

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| c | [System.Char](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char 'System.Char') |  |

<a name='M-Pact-Core-Extensions-StringExtensions-MakeSafeFilename-System-String,System-Char-'></a>
### MakeSafeFilename(filename,replaceChar) `method`

##### Summary

Replaces invalid filename characters in a string

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| filename | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| replaceChar | [System.Char](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char 'System.Char') |  |

<a name='M-Pact-Core-Extensions-StringExtensions-Masked-System-String,System-Int32,System-Boolean-'></a>
### Masked(source,count,invert) `method`

##### Summary

Masks a character range in a string

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') |  |
| invert | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') |  |

<a name='M-Pact-Core-Extensions-StringExtensions-Masked-System-String,System-Int32,System-Int32,System-Boolean-'></a>
### Masked(source,start,count,invert) `method`

##### Summary

Masks a character range in a string

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| start | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') |  |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') |  |
| invert | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') |  |

<a name='M-Pact-Core-Extensions-StringExtensions-Masked-System-String,System-Char,System-Int32,System-Int32,System-Boolean-'></a>
### Masked(source,maskValue,start,count,invert) `method`

##### Summary

Masks a character range in a string

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| maskValue | [System.Char](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Char 'System.Char') |  |
| start | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') |  |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') |  |
| invert | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') |  |

<a name='M-Pact-Core-Extensions-StringExtensions-StripNonAlphaNumeric-System-String,System-String-'></a>
### StripNonAlphaNumeric(value,replacement) `method`

##### Summary

Replaces all but the alphanumerics from the string

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| replacement | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | string to use for the replacements |

<a name='M-Pact-Core-Extensions-StringExtensions-ToNullable``1-System-String-'></a>
### ToNullable\`\`1(s) `method`

##### Summary

Converts a string to a nullable type.  If the conversion wasn't possible, returns null

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| s | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The source string |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The desired type |
