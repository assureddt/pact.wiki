<a name='assembly'></a>
# Pact.Kendo

## Contents

- [EnumerableExtensions](#T-Pact-Kendo-EnumerableExtensions 'Pact.Kendo.EnumerableExtensions')
  - [KendoResult\`\`1(source,r)](#M-Pact-Kendo-EnumerableExtensions-KendoResult``1-System-Collections-Generic-IEnumerable{``0},Pact-Kendo-KendoDataRequest- 'Pact.Kendo.EnumerableExtensions.KendoResult``1(System.Collections.Generic.IEnumerable{``0},Pact.Kendo.KendoDataRequest)')
  - [Kendo\`\`1(source,r)](#M-Pact-Kendo-EnumerableExtensions-Kendo``1-System-Collections-Generic-IEnumerable{``0},Pact-Kendo-KendoDataRequest- 'Pact.Kendo.EnumerableExtensions.Kendo``1(System.Collections.Generic.IEnumerable{``0},Pact.Kendo.KendoDataRequest)')
  - [OrderBy\`\`1(source,sortExpression)](#M-Pact-Kendo-EnumerableExtensions-OrderBy``1-System-Collections-Generic-IEnumerable{``0},System-String- 'Pact.Kendo.EnumerableExtensions.OrderBy``1(System.Collections.Generic.IEnumerable{``0},System.String)')
  - [SoftDelete\`\`1(source)](#M-Pact-Kendo-EnumerableExtensions-SoftDelete``1-System-Collections-Generic-IEnumerable{``0}- 'Pact.Kendo.EnumerableExtensions.SoftDelete``1(System.Collections.Generic.IEnumerable{``0})')
  - [TextFilter\`\`1(source,search)](#M-Pact-Kendo-EnumerableExtensions-TextFilter``1-System-Collections-Generic-IEnumerable{``0},System-String- 'Pact.Kendo.EnumerableExtensions.TextFilter``1(System.Collections.Generic.IEnumerable{``0},System.String)')
- [FilterAttribute](#T-Pact-Kendo-FilterAttribute 'Pact.Kendo.FilterAttribute')
- [IgnoreFilterAttribute](#T-Pact-Kendo-IgnoreFilterAttribute 'Pact.Kendo.IgnoreFilterAttribute')
- [QueryableExtensions](#T-Pact-Kendo-QueryableExtensions 'Pact.Kendo.QueryableExtensions')
  - [KendoResultAsync\`\`1(source,r)](#M-Pact-Kendo-QueryableExtensions-KendoResultAsync``1-System-Linq-IQueryable{``0},Pact-Kendo-KendoDataRequest- 'Pact.Kendo.QueryableExtensions.KendoResultAsync``1(System.Linq.IQueryable{``0},Pact.Kendo.KendoDataRequest)')
  - [Kendo\`\`1(source,r)](#M-Pact-Kendo-QueryableExtensions-Kendo``1-System-Linq-IQueryable{``0},Pact-Kendo-KendoDataRequest- 'Pact.Kendo.QueryableExtensions.Kendo``1(System.Linq.IQueryable{``0},Pact.Kendo.KendoDataRequest)')
  - [SoftDelete\`\`1(source)](#M-Pact-Kendo-QueryableExtensions-SoftDelete``1-System-Linq-IQueryable{``0}- 'Pact.Kendo.QueryableExtensions.SoftDelete``1(System.Linq.IQueryable{``0})')
  - [TextFilter\`\`1(source,search)](#M-Pact-Kendo-QueryableExtensions-TextFilter``1-System-Linq-IQueryable{``0},System-String- 'Pact.Kendo.QueryableExtensions.TextFilter``1(System.Linq.IQueryable{``0},System.String)')
- [SortExtender](#T-Pact-Kendo-SortExtender 'Pact.Kendo.SortExtender')
  - [OrderBy\`\`1(source,sortExpression)](#M-Pact-Kendo-SortExtender-OrderBy``1-System-Linq-IQueryable{``0},System-String- 'Pact.Kendo.SortExtender.OrderBy``1(System.Linq.IQueryable{``0},System.String)')
  - [ThenBy\`\`1(source,sortExpression)](#M-Pact-Kendo-SortExtender-ThenBy``1-System-Linq-IQueryable{``0},System-String- 'Pact.Kendo.SortExtender.ThenBy``1(System.Linq.IQueryable{``0},System.String)')

<a name='T-Pact-Kendo-EnumerableExtensions'></a>
## EnumerableExtensions `type`

##### Namespace

Pact.Kendo

<a name='M-Pact-Kendo-EnumerableExtensions-KendoResult``1-System-Collections-Generic-IEnumerable{``0},Pact-Kendo-KendoDataRequest-'></a>
### KendoResult\`\`1(source,r) `method`

##### Summary



##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.Collections.Generic.IEnumerable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{``0}') |  |
| r | [Pact.Kendo.KendoDataRequest](#T-Pact-Kendo-KendoDataRequest 'Pact.Kendo.KendoDataRequest') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Pact-Kendo-EnumerableExtensions-Kendo``1-System-Collections-Generic-IEnumerable{``0},Pact-Kendo-KendoDataRequest-'></a>
### Kendo\`\`1(source,r) `method`

##### Summary

Kendo data source support for soft delete, text filtering and sorting

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.Collections.Generic.IEnumerable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{``0}') |  |
| r | [Pact.Kendo.KendoDataRequest](#T-Pact-Kendo-KendoDataRequest 'Pact.Kendo.KendoDataRequest') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Pact-Kendo-EnumerableExtensions-OrderBy``1-System-Collections-Generic-IEnumerable{``0},System-String-'></a>
### OrderBy\`\`1(source,sortExpression) `method`

##### Summary

Extends method which allow to sort by string field name.
Allow to use a relative object definition for sorting (ex:LinkedObject.FieldsName1)

##### Returns

Query sorted by sortExpression

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.Collections.Generic.IEnumerable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{``0}') | list of defined object |
| sortExpression | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | string name of the field we want to sort by |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | Current Object type for query |

<a name='M-Pact-Kendo-EnumerableExtensions-SoftDelete``1-System-Collections-Generic-IEnumerable{``0}-'></a>
### SoftDelete\`\`1(source) `method`

##### Summary

Removes soft delete item if the "SoftDelete" property is present and false

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.Collections.Generic.IEnumerable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{``0}') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Pact-Kendo-EnumerableExtensions-TextFilter``1-System-Collections-Generic-IEnumerable{``0},System-String-'></a>
### TextFilter\`\`1(source,search) `method`

##### Summary

Checks if any of the string properties on the object contain the search term

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.Collections.Generic.IEnumerable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{``0}') |  |
| search | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='T-Pact-Kendo-FilterAttribute'></a>
## FilterAttribute `type`

##### Namespace

Pact.Kendo

##### Summary

If present on a property we ignore

<a name='T-Pact-Kendo-IgnoreFilterAttribute'></a>
## IgnoreFilterAttribute `type`

##### Namespace

Pact.Kendo

##### Summary

If present on a property we ignore

<a name='T-Pact-Kendo-QueryableExtensions'></a>
## QueryableExtensions `type`

##### Namespace

Pact.Kendo

<a name='M-Pact-Kendo-QueryableExtensions-KendoResultAsync``1-System-Linq-IQueryable{``0},Pact-Kendo-KendoDataRequest-'></a>
### KendoResultAsync\`\`1(source,r) `method`

##### Summary



##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.Linq.IQueryable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.IQueryable 'System.Linq.IQueryable{``0}') |  |
| r | [Pact.Kendo.KendoDataRequest](#T-Pact-Kendo-KendoDataRequest 'Pact.Kendo.KendoDataRequest') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Pact-Kendo-QueryableExtensions-Kendo``1-System-Linq-IQueryable{``0},Pact-Kendo-KendoDataRequest-'></a>
### Kendo\`\`1(source,r) `method`

##### Summary

Kendo data source support for soft delete, text filtering and sorting

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.Linq.IQueryable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.IQueryable 'System.Linq.IQueryable{``0}') |  |
| r | [Pact.Kendo.KendoDataRequest](#T-Pact-Kendo-KendoDataRequest 'Pact.Kendo.KendoDataRequest') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Pact-Kendo-QueryableExtensions-SoftDelete``1-System-Linq-IQueryable{``0}-'></a>
### SoftDelete\`\`1(source) `method`

##### Summary

Removes soft delete item if the "SoftDelete" property is present and false

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.Linq.IQueryable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.IQueryable 'System.Linq.IQueryable{``0}') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='M-Pact-Kendo-QueryableExtensions-TextFilter``1-System-Linq-IQueryable{``0},System-String-'></a>
### TextFilter\`\`1(source,search) `method`

##### Summary

Checks if any of the string properties on the object contain the search term

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.Linq.IQueryable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.IQueryable 'System.Linq.IQueryable{``0}') |  |
| search | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T |  |

<a name='T-Pact-Kendo-SortExtender'></a>
## SortExtender `type`

##### Namespace

Pact.Kendo

<a name='M-Pact-Kendo-SortExtender-OrderBy``1-System-Linq-IQueryable{``0},System-String-'></a>
### OrderBy\`\`1(source,sortExpression) `method`

##### Summary

Extends method which allow to sort by string field name.
Allow to use a relative object definition for sorting (ex:LinkedObject.FieldsName1)

##### Returns

Query sorted by sortExpression

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.Linq.IQueryable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.IQueryable 'System.Linq.IQueryable{``0}') | list of defined object |
| sortExpression | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | string name of the field we want to sort by |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TEntity | Current Object type for query |

<a name='M-Pact-Kendo-SortExtender-ThenBy``1-System-Linq-IQueryable{``0},System-String-'></a>
### ThenBy\`\`1(source,sortExpression) `method`

##### Summary

Allow to add another sorting on a query with a string representation of the field to sort by.

##### Returns

Query sorted by sortExpression

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.Linq.IQueryable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.IQueryable 'System.Linq.IQueryable{``0}') | list of defined object |
| sortExpression | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | string name of the field we want to sort by |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TEntity | Current Object type for query |
