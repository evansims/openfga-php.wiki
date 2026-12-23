
Request for performing multiple authorization checks in a single batch.

This request allows checking multiple user-object relationships simultaneously for better performance when multiple authorization decisions are needed. Each check in the batch has a correlation ID to map results back to the original requests.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`getChecks()`](#getchecks)
  - [`getConsistency()`](#getconsistency)
  - [`getModel()`](#getmodel)
  - [`getRequest()`](#getrequest)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Requests`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Requests/BatchCheckRequest.php)


<p><br /></p>

## Implements

- [`BatchCheckRequestInterface`](API-Requests-BatchCheckRequestInterface)
- [`RequestInterface`](API-Requests-RequestInterface)


<p><br /></p>

## Related Classes

- [BatchCheckResponse](API-Responses-BatchCheckResponse) (response)
- [BatchCheckRequestInterface](API-Requests-BatchCheckRequestInterface) (interface)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(
    string $store,
    string|null $model,
    BatchCheckItemsInterface $checks,
    Consistency|null $consistency = null,
)
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/BatchCheckRequest.php#L44)


<br />

#### Parameters

| Name           | Type                                                                            | Description                                                      |
| -------------- | ------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| `$store`       | `string`                                                                        | The store ID                                                     |
| `$model`       | `string` &#124; `null`                                                          | The authorization model ID, or null for the store's latest model |
| `$checks`      | [`BatchCheckItemsInterface`](API-Models-Collections-BatchCheckItemsInterface) | The batch check items                                            |
| `$consistency` | [`Consistency`](API-Models-Enums-Consistency) &#124; `null`                   | The consistency level for every check, or null for the default   |


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the store ID is empty, "." or "..", the model ID is an empty string, or there is no check
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails


<br />

### getChecks

```php
public function getChecks(): OpenFGA\Models\Collections\BatchCheckItemsInterface
```

Get the collection of checks to perform in this batch.

Each item contains a tuple key to check and a correlation ID to map the result back to this specific check.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/BatchCheckRequest.php#L69)


<br />

#### Returns

[`BatchCheckItemsInterface`](API-Models-Collections-BatchCheckItemsInterface) — The batch check items


<br />

### getConsistency

```php
public function getConsistency(): ?OpenFGA\Models\Enums\Consistency
```

Get the consistency level for every check in this batch.

Use Consistency::HIGHER_CONSISTENCY when the checks must see tuples you just wrote, or Consistency::MINIMIZE_LATENCY when speed matters more than freshness.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/BatchCheckRequest.php#L78)


<br />

#### Returns

[`Consistency`](API-Models-Enums-Consistency) &#124; `null` — The consistency level, or null to use the server's default


<br />

### getModel

```php
public function getModel(): ?string
```

Get the authorization model ID every check in this batch is evaluated against.

Pin a model ID for results that stay the same while the model changes, or leave it null to have the server use the store's latest model.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/BatchCheckRequest.php#L87)


<br />

#### Returns

`string` &#124; `null` — The authorization model ID, or null for the store's latest model


<br />

### getRequest

```php
public function getRequest(Psr\Http\Message\StreamFactoryInterface $streamFactory): OpenFGA\Network\RequestContext
```

Build a request context for HTTP execution.

Transforms the request object into a standardized HTTP request context that can be executed by the OpenFGA HTTP client. This method handles all aspects of request preparation including parameter serialization, URL construction, header configuration, and body stream creation.

The method validates that all required parameters are present and properly formatted, serializes complex objects to JSON, constructs the appropriate API endpoint URL, and creates the necessary HTTP message body streams.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/BatchCheckRequest.php#L96)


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
