
Interface for writing relationship tuples to an OpenFGA store.

This interface defines the contract for requests that modify relationship data in OpenFGA stores. It supports both adding new relationships (writes) and removing existing relationships (deletes) in a single atomic operation.

Write operations are transactional, meaning either all changes succeed or all changes are rolled back. This ensures data consistency when making multiple related changes to the authorization graph.

The request allows you to:

- Add new relationship tuples to establish permissions
- Remove existing relationship tuples to revoke permissions
- Perform both operations atomically in a single request
- Specify which authorization model version to use for validation

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [`getDeletes()`](#getdeletes)
  - [`getMaxParallelRequests()`](#getmaxparallelrequests)
  - [`getMaxRetries()`](#getmaxretries)
  - [`getMaxTuplesPerChunk()`](#getmaxtuplesperchunk)
  - [`getModel()`](#getmodel)
  - [`getOnDuplicateWrites()`](#getonduplicatewrites)
  - [`getOnMissingDeletes()`](#getonmissingdeletes)
  - [`getRequest()`](#getrequest)
  - [`getRetryDelaySeconds()`](#getretrydelayseconds)
  - [`getStopOnFirstError()`](#getstoponfirsterror)
  - [`getStore()`](#getstore)
  - [`getWrites()`](#getwrites)
  - [`isTransactional()`](#istransactional)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Requests`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Requests/WriteTuplesRequestInterface.php)


<p><br /></p>

## Implements

- [`RequestInterface`](API-Requests-RequestInterface)


<p><br /></p>

## Related Classes

- [WriteTuplesResponseInterface](API-Responses-WriteTuplesResponseInterface) (response)
- [WriteTuplesRequest](API-Requests-WriteTuplesRequest) (implementation)


<p><br /></p>

## Methods

### getDeletes

```php
public function getDeletes(): TupleKeysInterface|null
```

Get the relationship tuples to delete from the store.

Returns a collection of relationship tuples that should be removed from the authorization store. Each tuple represents a permission or relationship that will be revoked. The deletion is atomic with any write operations specified in the same request. Each tuple is sent by its user, relation and object; a condition on it is not sent, because the API does not take one.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/WriteTuplesRequestInterface.php#L45)


<br />

#### Returns

[`TupleKeysInterface`](API-Models-Collections-TupleKeysInterface) &#124; `null` — Collection of relationship tuples to remove, or null if no deletions are requested


<br />

### getMaxParallelRequests

```php
public function getMaxParallelRequests(): int
```

Get the maximum number of parallel requests for non-transactional mode.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/WriteTuplesRequestInterface.php#L52)


<br />

#### Returns

`int` — Maximum parallel requests (1 for sequential processing)


<br />

### getMaxRetries

```php
public function getMaxRetries(): int
```

Get the maximum number of retries for failed chunks in non-transactional mode.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/WriteTuplesRequestInterface.php#L59)


<br />

#### Returns

`int` — Maximum retry attempts


<br />

### getMaxTuplesPerChunk

```php
public function getMaxTuplesPerChunk(): int
```

Get the maximum number of tuples per chunk for non-transactional mode.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/WriteTuplesRequestInterface.php#L66)


<br />

#### Returns

`int` — Maximum tuples per chunk (up to 100)


<br />

### getModel

```php
public function getModel(): string|null
```

Get the authorization model ID to use for tuple validation.

Specifies which version of the authorization model should be used to validate the relationship tuples being written or deleted. This ensures that all tuples conform to the expected schema and relationship types defined in the model. Null leaves the model out of the request, so the server uses the store's latest model.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/WriteTuplesRequestInterface.php#L80)


<br />

#### Returns

`string` &#124; `null` — The authorization model ID for validating tuple operations, or null for the store's latest model


<br />

### getOnDuplicateWrites

```php
public function getOnDuplicateWrites(): OnDuplicateWrites|null
```

Get how the server treats a write of a tuple that is already stored.

With OnDuplicateWrites::IGNORE, the request sends `on_duplicate: ignore` with its writes, so a tuple already stored with the same condition is skipped instead of failing the request; one stored with a different condition still fails. Error and null send nothing, and the server keeps its default of failing. Every chunk of a non-transactional request carries the same setting.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/WriteTuplesRequestInterface.php#L93)


<br />

#### Returns

[`OnDuplicateWrites`](API-Models-Enums-OnDuplicateWrites) &#124; `null` — The setting, or null for the server's default


<br />

### getOnMissingDeletes

```php
public function getOnMissingDeletes(): OnMissingDeletes|null
```

Get how the server treats a delete of a tuple that does not exist.

With OnMissingDeletes::IGNORE, the request sends `on_missing: ignore` with its deletes, so a tuple missing from the store is skipped instead of failing the request. Error and null send nothing, and the server keeps its default of failing. Every chunk of a non-transactional request carries the same setting.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/WriteTuplesRequestInterface.php#L105)


<br />

#### Returns

[`OnMissingDeletes`](API-Models-Enums-OnMissingDeletes) &#124; `null` — The setting, or null for the server's default


<br />

### getRequest

```php
public function getRequest(StreamFactoryInterface $streamFactory): RequestContext
```

Build a request context for HTTP execution.

Transforms the request object into a standardized HTTP request context that can be executed by the OpenFGA HTTP client. This method handles all aspects of request preparation including parameter serialization, URL construction, header configuration, and body stream creation.

The method validates that all required parameters are present and properly formatted, serializes complex objects to JSON, constructs the appropriate API endpoint URL, and creates the necessary HTTP message body streams.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/RequestInterface.php#L57)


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

### getRetryDelaySeconds

```php
public function getRetryDelaySeconds(): float
```

Get the retry delay in seconds for non-transactional mode.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/WriteTuplesRequestInterface.php#L112)


<br />

#### Returns

`float` — Retry delay in seconds


<br />

### getStopOnFirstError

```php
public function getStopOnFirstError(): bool
```

Check if non-transactional processing should stop on first error.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/WriteTuplesRequestInterface.php#L119)


<br />

#### Returns

`bool` — True to stop on first error, false to continue


<br />

### getStore

```php
public function getStore(): string
```

Get the store ID where tuples will be written.

Identifies the OpenFGA store that contains the authorization data to be modified. All write and delete operations will be performed within the context of this specific store.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/WriteTuplesRequestInterface.php#L130)


<br />

#### Returns

`string` — The store ID containing the authorization data to modify


<br />

### getWrites

```php
public function getWrites(): TupleKeysInterface|null
```

Get the relationship tuples to write to the store.

Returns a collection of relationship tuples that should be added to the authorization store. Each tuple represents a new permission or relationship that will be granted. The write operation is atomic with any delete operations specified in the same request.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/WriteTuplesRequestInterface.php#L142)


<br />

#### Returns

[`TupleKeysInterface`](API-Models-Collections-TupleKeysInterface) &#124; `null` — Collection of relationship tuples to add, or null if no writes are requested


<br />

### isTransactional

```php
public function isTransactional(): bool
```

Check if this request should be executed in transactional mode.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/WriteTuplesRequestInterface.php#L149)


<br />

#### Returns

`bool` — True for transactional mode, false for non-transactional
