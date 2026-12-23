
Request for listing all available stores with pagination support.

This request retrieves a paginated list of stores accessible to the authenticated user or application. It's useful for store selection interfaces, administrative dashboards, and multi-tenant applications.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`getContinuationToken()`](#getcontinuationtoken)
  - [`getName()`](#getname)
  - [`getPageSize()`](#getpagesize)
  - [`getRequest()`](#getrequest)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Requests`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Requests/ListStoresRequest.php)


<p><br /></p>

## Implements

- [`ListStoresRequestInterface`](API-Requests-ListStoresRequestInterface)
- [`RequestInterface`](API-Requests-RequestInterface)


<p><br /></p>

## Related Classes

- [ListStoresResponse](API-Responses-ListStoresResponse) (response)
- [ListStoresRequestInterface](API-Requests-ListStoresRequestInterface) (interface)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(string|null $continuationToken = null, int|null $pageSize = null, string|null $name = null)
```

Create a new stores listing request.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/ListStoresRequest.php#L39)


<br />

#### Parameters

| Name                 | Type                   | Description                                                        |
| -------------------- | ---------------------- | ------------------------------------------------------------------ |
| `$continuationToken` | `string` &#124; `null` | Token for pagination to get the next page of results               |
| `$pageSize`          | `int` &#124; `null`    | Maximum number of stores to return per page                        |
| `$name`              | `string` &#124; `null` | Return only the stores with exactly this name; '' is sent as it is |


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the continuation token is empty (but not null)
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails


<br />

### getContinuationToken

```php
public function getContinuationToken(): ?string
```

Get the continuation token for paginated results.

Returns the pagination token from a previous list stores operation to continue retrieving results from where the last request left off. This enables efficient pagination through large numbers of stores without missing or duplicating entries.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/ListStoresRequest.php#L53)


<br />

#### Returns

`string` &#124; `null` — The continuation token from a previous operation, or null for the first page


<br />

### getName

```php
public function getName(): ?string
```

Get the store name to filter by.

When set, the server returns only the stores with exactly this name, which saves paging through every store to find one. An empty string is sent as an empty filter rather than dropped.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/ListStoresRequest.php#L62)


<br />

#### Returns

`string` &#124; `null` — The store name to match, for example 'acme-production', or null to list every store


<br />

### getPageSize

```php
public function getPageSize(): ?int
```

Get the maximum number of stores to return per page.

Specifies the page size for paginated results. This controls how many stores are returned in a single response. Smaller page sizes reduce memory usage and latency, while larger page sizes reduce the number of API calls needed to retrieve all stores.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/ListStoresRequest.php#L71)


<br />

#### Returns

`int` &#124; `null` — The maximum number of stores to return per page, or null to use the default page size


<br />

### getRequest

```php
public function getRequest(Psr\Http\Message\StreamFactoryInterface $streamFactory): OpenFGA\Network\RequestContext
```

Build a request context for HTTP execution.

Transforms the request object into a standardized HTTP request context that can be executed by the OpenFGA HTTP client. This method handles all aspects of request preparation including parameter serialization, URL construction, header configuration, and body stream creation.

The method validates that all required parameters are present and properly formatted, serializes complex objects to JSON, constructs the appropriate API endpoint URL, and creates the necessary HTTP message body streams.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/ListStoresRequest.php#L80)


<br />

#### Parameters

| Name             | Type                                      | Description                                                                 |
| ---------------- | ----------------------------------------- | --------------------------------------------------------------------------- |
| `$streamFactory` | `Psr\Http\Message\StreamFactoryInterface` | PSR-7 stream factory for creating request body streams from serialized data |


<br />

#### Returns

[`RequestContext`](API-Network-RequestContext) — The prepared request context containing HTTP method, URL, headers, and body ready for execution


<br />

#### Throws

- `InvalidArgumentException` — If request parameters are invalid
- `JsonException` — If request serialization fails
- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If request validation fails or required parameters are missing
