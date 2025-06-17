
Request for writing and deleting relationship tuples in OpenFGA. This request enables batch creation and deletion of relationship tuples, supporting both transactional (all-or-nothing) and non-transactional (independent operations) modes. Transactional mode ensures atomic changes, while non-transactional mode allows for parallel processing with detailed success/failure tracking.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`chunk()`](#chunk)
  - [`getDeletes()`](#getdeletes)
  - [`getMaxParallelRequests()`](#getmaxparallelrequests)
  - [`getMaxRetries()`](#getmaxretries)
  - [`getMaxTuplesPerChunk()`](#getmaxtuplesperchunk)
  - [`getModel()`](#getmodel)
  - [`getRequest()`](#getrequest)
  - [`getRetryDelaySeconds()`](#getretrydelayseconds)
  - [`getStopOnFirstError()`](#getstoponfirsterror)
  - [`getStore()`](#getstore)
  - [`getTotalOperations()`](#gettotaloperations)
  - [`getWrites()`](#getwrites)
  - [`isEmpty()`](#isempty)
  - [`isTransactional()`](#istransactional)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Requests`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequest.php)


<p><br /></p>

## Implements

- [`WriteTuplesRequestInterface`](WriteTuplesRequestInterface)
- [`RequestInterface`](RequestInterface)


<p><br /></p>

## Related Classes

- [WriteTuplesResponse](Responses-WriteTuplesResponse) (response)
- [WriteTuplesRequestInterface](Requests-WriteTuplesRequestInterface) (interface)


<p><br /></p>

## Methods


<br />

### chunk

```php
public function chunk(int $chunkSize): array<WriteTuplesRequest>

```

Split this request into smaller chunks for non-transactional processing.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequest.php#L95)


<br />

#### Parameters

| Name         | Type  | Description                      |
| ------------ | ----- | -------------------------------- |
| `$chunkSize` | `int` | Maximum tuples per chunk (1-100) |


<br />

#### Returns

`array&lt;[`WriteTuplesRequest`](WriteTuplesRequest)&gt;` — Array of chunked requests


<br />

### getDeletes

```php
public function getDeletes(): ?OpenFGA\Models\Collections\TupleKeysInterface

```

Get the relationship tuples to delete from the store. Returns a collection of relationship tuples that should be removed from the authorization store. Each tuple represents a permission or relationship that will be revoked. The deletion is atomic with any write operations specified in the same request.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequest.php#L165)


<br />

#### Returns

[`TupleKeysInterface`](Models/Collections-TupleKeysInterface) &#124; `null` — Collection of relationship tuples to remove, or null if no deletions are requested


<br />

### getMaxParallelRequests

```php
public function getMaxParallelRequests(): int

```

Get the maximum number of parallel requests for non-transactional mode.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequest.php#L174)


<br />

#### Returns

`int` — Maximum parallel requests (1 for sequential processing)


<br />

### getMaxRetries

```php
public function getMaxRetries(): int

```

Get the maximum number of retries for failed chunks in non-transactional mode.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequest.php#L183)


<br />

#### Returns

`int` — Maximum retry attempts


<br />

### getMaxTuplesPerChunk

```php
public function getMaxTuplesPerChunk(): int

```

Get the maximum number of tuples per chunk for non-transactional mode.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequest.php#L192)


<br />

#### Returns

`int` — Maximum tuples per chunk (up to 100)


<br />

### getModel

```php
public function getModel(): string

```

Get the authorization model ID to use for tuple validation. Specifies which version of the authorization model should be used to validate the relationship tuples being written or deleted. This ensures that all tuples conform to the expected schema and relationship types defined in the model.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequest.php#L201)


<br />

#### Returns

`string` — The authorization model ID for validating tuple operations


<br />

### getRequest

```php
public function getRequest(Psr\Http\Message\StreamFactoryInterface $streamFactory): OpenFGA\Network\RequestContext

```

Build a request context for HTTP execution. Transforms the request object into a standardized HTTP request context that can be executed by the OpenFGA HTTP client. This method handles all aspects of request preparation including parameter serialization, URL construction, header configuration, and body stream creation. The method validates that all required parameters are present and properly formatted, serializes complex objects to JSON, constructs the appropriate API endpoint URL, and creates the necessary HTTP message body streams.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequest.php#L212)


<br />

#### Parameters

| Name             | Type                     | Description                                                                 |
| ---------------- | ------------------------ | --------------------------------------------------------------------------- |
| `$streamFactory` | `StreamFactoryInterface` | PSR-7 stream factory for creating request body streams from serialized data |


<br />

#### Returns

[`RequestContext`](Network-RequestContext) — The prepared request context containing HTTP method, URL, headers, and body ready for execution


<br />

### getRetryDelaySeconds

```php
public function getRetryDelaySeconds(): float

```

Get the retry delay in seconds for non-transactional mode.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequest.php#L233)


<br />

#### Returns

`float` — Retry delay in seconds


<br />

### getStopOnFirstError

```php
public function getStopOnFirstError(): bool

```

Check if non-transactional processing should stop on first error.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequest.php#L242)


<br />

#### Returns

`bool` — True to stop on first error, false to continue


<br />

### getStore

```php
public function getStore(): string

```

Get the store ID where tuples will be written. Identifies the OpenFGA store that contains the authorization data to be modified. All write and delete operations will be performed within the context of this specific store.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequest.php#L251)


<br />

#### Returns

`string` — The store ID containing the authorization data to modify


<br />

### getTotalOperations

```php
public function getTotalOperations(): int

```

Get the total number of tuple operations in this request.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequest.php#L261)


<br />

#### Returns

`int` — Total count of write and delete operations


<br />

### getWrites

```php
public function getWrites(): ?OpenFGA\Models\Collections\TupleKeysInterface

```

Get the relationship tuples to write to the store. Returns a collection of relationship tuples that should be added to the authorization store. Each tuple represents a new permission or relationship that will be granted. The write operation is atomic with any delete operations specified in the same request.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequest.php#L273)


<br />

#### Returns

[`TupleKeysInterface`](Models/Collections-TupleKeysInterface) &#124; `null` — Collection of relationship tuples to add, or null if no writes are requested


<br />

### isEmpty

```php
public function isEmpty(): bool

```

Check if this request contains any operations.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequest.php#L283)


<br />

#### Returns

`bool` — True if the request has no operations


<br />

### isTransactional

```php
public function isTransactional(): bool

```

Check if this request should be executed in transactional mode.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-WriteTuplesRequest.php#L292)


<br />

#### Returns

`bool` — True for transactional mode, false for non-transactional
