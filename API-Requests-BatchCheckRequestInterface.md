
Request for performing multiple authorization checks in a single batch. This request allows checking multiple user-object relationships simultaneously for better performance when multiple authorization decisions are needed. Each check in the batch has a correlation ID to map results back to the original requests. The batch check operation supports the same features as individual checks: contextual tuples, custom contexts, and detailed error information.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`getChecks()`](#getchecks)
  - [`getRequest()`](#getrequest)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Requests`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Requests-BatchCheckRequestInterface.php)


<p><br /></p>

## Implements

- [`RequestInterface`](RequestInterface)


<p><br /></p>

## Related Classes

- [BatchCheckResponseInterface](Responses-BatchCheckResponseInterface) (response)
- [BatchCheckRequest](Requests-BatchCheckRequest) (implementation)


<p><br /></p>

## Methods


<br />

### getChecks

```php
public function getChecks(): BatchCheckItemsInterface

```

Get the collection of checks to perform in this batch. Each item contains a tuple key to check and a correlation ID to map the result back to this specific check.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-BatchCheckRequestInterface.php#L33)


<br />

#### Returns

[`BatchCheckItemsInterface`](Models/Collections-BatchCheckItemsInterface) — The batch check items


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
