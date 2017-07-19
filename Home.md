The MicroLite WebApi OData Extension adds support for OData Queries by providing the `MicroLiteODataApiController<T>`.

If you want to enable it, simply derive your controller from the `MicroLiteODataApiController<T>` class:

```csharp
public class CustomerODataController : MicroLiteODataApiController<Customer, int>
{
    public Task<HttpResponseMessage> Get(ODataQueryOptions queryOptions)
    {
        return this.GetEntityResponseAsync(queryOptions);
    }
}
```

## OData Query Support

The following query options are currently supported:

* $select
* $filter
* $skip
* $top
* $orderby
* $count
* $format

Assume the following simple Customer class which we want to use with the `CustomerODataController`:

```csharp
public class Customer
{
    public int CustomerId { get; set; }
    public string Forename { get; set; }
    public string Surname { get; set; }
    public DateTime Joined { get; set; }
}
```

### $select

$select – this allows you to limit which properties are returned in the query, if no $select value is specified, all properties will be included. Property names must be cased correctly.

```
URI: /odata/customer?$select=CustomerId,Forename,Surname
```

would return results such as:

```json
[{ "CustomerId": 1, "Forename": "John", "Surname": "Smith" }, { "CustomerId": 2, "Forename": "Joe", "Surname": "Bloggs" } ]
```

This means that the result set won’t contain properties that you have not specified so you won’t get default values returned in property values which haven’t been retrieved from the database and makes the response payload smaller.

### $filter

$filter - this allows you to constrain the results returned based upon specified predicates, if no $filter value is specified, all results will be returned (up to the maximum supported by the controller).

Return all customers with the surname Smith who joined after 1st Jan 2010:
```
URI /odata/customer?$filter=Joined gt datetime'2010-01-01' and Surname eq 'Smith'
```

MicroLite.Extensions.WebApi.OData currently supports the following filter options:

##### Logical Operators

- [x] eq
- [x] ne
- [x] gt
- [x] ge
- [x] lt
- [x] le
- [x] and
- [x] or
- [x] not

##### Arithmetic Operators

- [x] add
- [x] sub
- [x] mul
- [x] div
- [x] mod

#### Grouping Operators

- [x] `()` Precedence Grouping

##### String Functions

- [x] substringof
- [x] endswith
- [x] startswith
- [ ] length
- [ ] indexof
- [x] replace
- [x] substring
- [x] tolower
- [x] toupper
- [x] trim
- [ ] concat

##### Date Functions

- [x] year
- [x] month
- [x] day
- [ ] hour
- [ ] minute
- [ ] second

##### Math Functions

- [x] round
- [x] floor
- [x] ceiling

##### Type Functions

- [ ] IsOf
- [ ] Cast

### $skip/$top

$skip and $top can be used to constrain the number of results returned to implement paging:
```
URI /odata/customer?$skip=50&$top=50
```

### $orderby

$orderby – this allows you to specify how the results are ordered in the result set.

Sort by Surname ascending and then within each Surname, Joind date descending:
```
URI /odata/customer?$orderby=Surname, Joined desc
```

If not specified, the order will default to ascending. If specified, the order must be asc or desc

### $count

$count – allows you to ask the results to be returned along with a total count of the results. If not specified, no count will be used.

Include in the results a property called count which contains the total number of results:
```
URI /odata/customer?$count=true
```

Do not include a count in the results – this is the default behaviour if not specified:
```
URI /odata/customer?$count=false
```

The query options can be combined to filter results however you like, BUT each option may only appear once.

### $format

$format – allows you to override the format the data should be returned in regardless of the value in the content-type HTTP header:

regardless of the content-type header value, return the results in JSON:
```
URI /odata/customer?$format=json
```

regardless of the content-type header value, return the results in XML:
```
URI /odata/customer?$format=xml
```

## Validating Queries

You can validate the types of query which can be executed against a controller by specifying the Validation

They can be specified exclusive of each other and the $top value can be validated by the `ValidationSettings` in the controller.

```csharp
public CustomerODataController()
{
    // MaxTop will default to 50 if not otherwise specified & will be used to limit the max value 
    // allowed in $top or constrain the results if no $top is specified in the OData query.
    this.ValidationSettings.MaxTop = 100;
}
```

You can also specify the `AllowedFunctions` and `AllowedQueryOptions`. By default, all supported functions and query options are allowed.

Also read the [WebApi OData filtering](http://microliteorm.wordpress.com/2013/09/06/webapi-odata-filtering/) page on the blog to see how to specify the data type for values in an OData query.