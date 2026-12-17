
Request for performing multiple authorization checks in a single batch. This request allows checking multiple user-object relationships simultaneously for better performance when multiple authorization decisions are needed. Each check in the batch has a correlation ID to map results back to the original requests.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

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

### getChecks

```php
public function getChecks(): OpenFGA\Models\Collections\BatchCheckItemsInterface

```

Get the collection of checks to perform in this batch. Each item contains a tuple key to check and a correlation ID to map the result back to this specific check.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/BatchCheckRequest.php#L68)


<br />

#### Returns

[`BatchCheckItemsInterface`](API-Models-Collections-BatchCheckItemsInterface) — The batch check items


<br />

### getConsistency

```php
public function getConsistency(): ?OpenFGA\Models\Enums\Consistency

```

Get the consistency level for every check in this batch. Use Consistency::HIGHER_CONSISTENCY when the checks must see tuples you just wrote, or Consistency::MINIMIZE_LATENCY when speed matters more than freshness.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/BatchCheckRequest.php#L77)


<br />

#### Returns

[`Consistency`](API-Models-Enums-Consistency) &#124; `null` — The consistency level, or null to use the server&#039;s default


<br />

### getModel

```php
public function getModel(): ?string

```

Get the authorization model ID every check in this batch is evaluated against. Pin a model ID for results that stay the same while the model changes, or leave it null to have the server use the store&#039;s latest model.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/BatchCheckRequest.php#L86)


<br />

#### Returns

`string` &#124; `null` — The authorization model ID, or null for the store&#039;s latest model


<br />

### getRequest

```php
public function getRequest(Psr\Http\Message\StreamFactoryInterface $streamFactory): OpenFGA\Network\RequestContext

```

Build a request context for HTTP execution. Transforms the request object into a standardized HTTP request context that can be executed by the OpenFGA HTTP client. This method handles all aspects of request preparation including parameter serialization, URL construction, header configuration, and body stream creation. The method validates that all required parameters are present and properly formatted, serializes complex objects to JSON, constructs the appropriate API endpoint URL, and creates the necessary HTTP message body streams.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/BatchCheckRequest.php#L95)


<br />

#### Parameters

| Name             | Type                     | Description                                                                 |
| ---------------- | ------------------------ | --------------------------------------------------------------------------- |
| `$streamFactory` | `StreamFactoryInterface` | PSR-7 stream factory for creating request body streams from serialized data |


<br />

#### Returns

[`RequestContext`](API-Network-RequestContext) — The prepared request context containing HTTP method, URL, headers, and body ready for execution
