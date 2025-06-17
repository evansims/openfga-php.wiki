
Handles batch processing of write tuple requests. This class encapsulates the logic for processing write tuple requests in both transactional and non-transactional modes. It handles chunking, parallel execution, retries, and error aggregation.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Methods](#methods)

- [`getLastRequest()`](#getlastrequest)
  - [`getLastResponse()`](#getlastresponse)
  - [`process()`](#process)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Network`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Network-BatchRequestProcessor.php)


<p><br /></p>

## Methods


<br />

### getLastRequest

```php
public function getLastRequest(): ?Psr\Http\Message\RequestInterface

```

Get the last HTTP request made.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Network-BatchRequestProcessor.php#L42)


<br />

#### Returns

`Psr\Http\Message\RequestInterface` &#124; `null`


<br />

### getLastResponse

```php
public function getLastResponse(): ?Psr\Http\Message\ResponseInterface

```

Get the last HTTP response received.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Network-BatchRequestProcessor.php#L50)


<br />

#### Returns

`Psr\Http\Message\ResponseInterface` &#124; `null`


<br />

### process

```php
public function process(WriteTuplesRequest $request): SuccessInterface

```

Process a write tuples request.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Network-BatchRequestProcessor.php#L64)


<br />

#### Parameters

| Name       | Type                                                   | Description            |
| ---------- | ------------------------------------------------------ | ---------------------- |
| `$request` | [`WriteTuplesRequest`](Requests-WriteTuplesRequest) | The request to process |


<br />

#### Returns

[`SuccessInterface`](Results-SuccessInterface) — Always returns Success with WriteTuplesResponse
