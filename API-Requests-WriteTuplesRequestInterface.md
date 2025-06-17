
Interface for writing relationship tuples to an OpenFGA store. This interface defines the contract for requests that modify relationship data in OpenFGA stores. It supports both adding new relationships (writes) and removing existing relationships (deletes) in a single atomic operation. Write operations are transactional, meaning either all changes succeed or all changes are rolled back. This ensures data consistency when making multiple related changes to the authorization graph. The request allows you to: - Add new relationship tuples to establish permissions - Remove existing relationship tuples to revoke permissions - Perform both operations atomically in a single request - Specify which authorization model version to use for validation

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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequestInterface.php)


<p><br /></p>

## Implements

- [`RequestInterface`](RequestInterface)


<p><br /></p>

## Related Classes

- [WriteTuplesResponseInterface](Responses-WriteTuplesResponseInterface) (response)
- [WriteTuplesRequest](Requests-WriteTuplesRequest) (implementation)


<p><br /></p>

## Methods


<br />

### getDeletes

```php
public function getDeletes(): TupleKeysInterface|null

```

Get the relationship tuples to delete from the store. Returns a collection of relationship tuples that should be removed from the authorization store. Each tuple represents a permission or relationship that will be revoked. The deletion is atomic with any write operations specified in the same request.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequestInterface.php#L43)


<br />

#### Returns

[`TupleKeysInterface`](Models/Collections-TupleKeysInterface) &#124; `null` — Collection of relationship tuples to remove, or null if no deletions are requested


<br />

### getMaxParallelRequests

```php
public function getMaxParallelRequests(): int

```

Get the maximum number of parallel requests for non-transactional mode.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequestInterface.php#L50)


<br />

#### Returns

`int` — Maximum parallel requests (1 for sequential processing)


<br />

### getMaxRetries

```php
public function getMaxRetries(): int

```

Get the maximum number of retries for failed chunks in non-transactional mode.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequestInterface.php#L57)


<br />

#### Returns

`int` — Maximum retry attempts


<br />

### getMaxTuplesPerChunk

```php
public function getMaxTuplesPerChunk(): int

```

Get the maximum number of tuples per chunk for non-transactional mode.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequestInterface.php#L64)


<br />

#### Returns

`int` — Maximum tuples per chunk (up to 100)


<br />

### getModel

```php
public function getModel(): string

```

Get the authorization model ID to use for tuple validation. Specifies which version of the authorization model should be used to validate the relationship tuples being written or deleted. This ensures that all tuples conform to the expected schema and relationship types defined in the model.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequestInterface.php#L76)


<br />

#### Returns

`string` — The authorization model ID for validating tuple operations


<br />

### getRequest

```php
public function getRequest(StreamFactoryInterface $streamFactory): RequestContext

```

Build a request context for HTTP execution. Transforms the request object into a standardized HTTP request context that can be executed by the OpenFGA HTTP client. This method handles all aspects of request preparation including parameter serialization, URL construction, header configuration, and body stream creation. The method validates that all required parameters are present and properly formatted, serializes complex objects to JSON, constructs the appropriate API endpoint URL, and creates the necessary HTTP message body streams.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-RequestInterface.php#L57)


<br />

#### Parameters

| Name             | Type                     | Description                                                                 |
| ---------------- | ------------------------ | --------------------------------------------------------------------------- |
| `$streamFactory` | `StreamFactoryInterface` | PSR-7 stream factory for creating request body streams from serialized data |


<br />

#### Returns

`RequestContext` — The prepared request context containing HTTP method, URL, headers, and body ready for execution


<br />

### getRetryDelaySeconds

```php
public function getRetryDelaySeconds(): float

```

Get the retry delay in seconds for non-transactional mode.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequestInterface.php#L83)


<br />

#### Returns

`float` — Retry delay in seconds


<br />

### getStopOnFirstError

```php
public function getStopOnFirstError(): bool

```

Check if non-transactional processing should stop on first error.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequestInterface.php#L90)


<br />

#### Returns

`bool` — True to stop on first error, false to continue


<br />

### getStore

```php
public function getStore(): string

```

Get the store ID where tuples will be written. Identifies the OpenFGA store that contains the authorization data to be modified. All write and delete operations will be performed within the context of this specific store.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequestInterface.php#L101)


<br />

#### Returns

`string` — The store ID containing the authorization data to modify


<br />

### getWrites

```php
public function getWrites(): TupleKeysInterface|null

```

Get the relationship tuples to write to the store. Returns a collection of relationship tuples that should be added to the authorization store. Each tuple represents a new permission or relationship that will be granted. The write operation is atomic with any delete operations specified in the same request.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequestInterface.php#L113)


<br />

#### Returns

[`TupleKeysInterface`](Models/Collections-TupleKeysInterface) &#124; `null` — Collection of relationship tuples to add, or null if no writes are requested


<br />

### isTransactional

```php
public function isTransactional(): bool

```

Check if this request should be executed in transactional mode.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequestInterface.php#L120)


<br />

#### Returns

`bool` — True for transactional mode, false for non-transactional
