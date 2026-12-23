
HTTP client interface for sending HTTP requests.

This interface abstracts the HTTP client implementation, allowing different HTTP clients to be used interchangeably. It follows the PSR-18 HTTP Client standard for compatibility.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Methods](#methods)
  - [`send()`](#send)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Network`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Network/HttpClientInterface.php)


<p><br /></p>

## Methods

### send

```php
public function send(RequestInterface $request): ResponseInterface
```

Send an HTTP request and return the response.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Network/HttpClientInterface.php#L28)


<br />

#### Parameters

| Name       | Type                                | Description              |
| ---------- | ----------------------------------- | ------------------------ |
| `$request` | `Psr\Http\Message\RequestInterface` | The HTTP request to send |


<br />

#### Returns

`Psr\Http\Message\ResponseInterface` — The HTTP response


<br />

#### Throws

- `Psr\Http\Client\ClientExceptionInterface` — If an error happens during processing the request
