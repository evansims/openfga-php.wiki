
Request for retrieving store information by its ID.

This request fetches the details of a specific store, including its name and metadata. It's useful for store management, displaying store information, and validating store existence before performing operations.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`getRequest()`](#getrequest)
  - [`getStore()`](#getstore)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Requests`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Requests/GetStoreRequest.php)


<p><br /></p>

## Implements

- [`GetStoreRequestInterface`](API-Requests-GetStoreRequestInterface)
- [`RequestInterface`](API-Requests-RequestInterface)


<p><br /></p>

## Related Classes

- [GetStoreResponse](API-Responses-GetStoreResponse) (response)
- [GetStoreRequestInterface](API-Requests-GetStoreRequestInterface) (interface)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(string $store)
```

Create a new store retrieval request.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/GetStoreRequest.php#L37)


<br />

#### Parameters

| Name     | Type     | Description                     |
| -------- | -------- | ------------------------------- |
| `$store` | `string` | The ID of the store to retrieve |


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the store ID is empty, "." or ".."
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails


<br />

### getRequest

```php
public function getRequest(Psr\Http\Message\StreamFactoryInterface $streamFactory): OpenFGA\Network\RequestContext
```

Build a request context for HTTP execution.

Transforms the request object into a standardized HTTP request context that can be executed by the OpenFGA HTTP client. This method handles all aspects of request preparation including parameter serialization, URL construction, header configuration, and body stream creation.

The method validates that all required parameters are present and properly formatted, serializes complex objects to JSON, constructs the appropriate API endpoint URL, and creates the necessary HTTP message body streams.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/GetStoreRequest.php#L51)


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


<br />

### getStore

```php
public function getStore(): string
```

Get the ID of the store to retrieve.

Returns the unique identifier of the store whose information should be fetched. This will return metadata about the store including its name, creation timestamp, and other administrative details.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/GetStoreRequest.php#L65)


<br />

#### Returns

`string` — The unique identifier of the store to retrieve information for
