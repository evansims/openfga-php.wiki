
Request for creating a new OpenFGA store.

Stores provide data isolation for different applications or environments, maintaining separate authorization models, relationship tuples, and providing complete separation from other stores.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`getName()`](#getname)
  - [`getRequest()`](#getrequest)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Requests`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Requests/CreateStoreRequest.php)


<p><br /></p>

## Implements

- [`CreateStoreRequestInterface`](API-Requests-CreateStoreRequestInterface)
- [`RequestInterface`](API-Requests-RequestInterface)


<p><br /></p>

## Related Classes

- [CreateStoreResponse](API-Responses-CreateStoreResponse) (response)
- [CreateStoreRequestInterface](API-Requests-CreateStoreRequestInterface) (interface)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(string $name)
```

Create a new store creation request.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/CreateStoreRequest.php#L40)


<br />

#### Parameters

| Name    | Type     | Description                                          |
| ------- | -------- | ---------------------------------------------------- |
| `$name` | `string` | The descriptive name for the new authorization store |


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the store name is empty
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails


<br />

### getName

```php
public function getName(): string
```

Get the name for the new store.

Returns the human-readable name that will be assigned to the new store. This name is used for identification and administrative purposes and should be descriptive enough to distinguish the store from others in your organization.

The store name:

- Must be a non-empty string
- Should be descriptive and meaningful for administrative purposes
- Is used for display in management interfaces and logging
- Does not need to be globally unique (the store ID serves that purpose)

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/CreateStoreRequest.php#L52)


<br />

#### Returns

`string` — The descriptive name for the new authorization store


<br />

### getRequest

```php
public function getRequest(Psr\Http\Message\StreamFactoryInterface $streamFactory): OpenFGA\Network\RequestContext
```

Build a request context for HTTP execution.

Transforms the request object into a standardized HTTP request context that can be executed by the OpenFGA HTTP client. This method handles all aspects of request preparation including parameter serialization, URL construction, header configuration, and body stream creation.

The method validates that all required parameters are present and properly formatted, serializes complex objects to JSON, constructs the appropriate API endpoint URL, and creates the necessary HTTP message body streams.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/CreateStoreRequest.php#L63)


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

- `JsonException` — If the request body cannot be serialized to JSON
- `InvalidArgumentException` — If request parameters are invalid
- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If request validation fails or required parameters are missing
