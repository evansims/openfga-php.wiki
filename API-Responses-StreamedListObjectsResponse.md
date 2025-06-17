
Response containing streaming objects that a user has a specific relationship with. This response processes a streaming HTTP response and yields object identifiers as they are received from the server. This allows for memory-efficient processing of large result sets without loading the entire dataset into memory.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`fromResponse()`](#fromresponse)
  - [`getObject()`](#getobject)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Responses`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Responses-StreamedListObjectsResponse.php)


<p><br /></p>

## Implements

- [`StreamedListObjectsResponseInterface`](StreamedListObjectsResponseInterface)


<p><br /></p>

## Related Classes

- [StreamedListObjectsResponseInterface](Responses-StreamedListObjectsResponseInterface) (interface)
- [StreamedListObjectsRequest](Requests-StreamedListObjectsRequest) (request)


<p><br /></p>

## Methods


<br />

### fromResponse

*<small>Implements Responses\StreamedListObjectsResponseInterface</small>*

```php
public function fromResponse(
    HttpResponseInterface $response,
    HttpRequestInterface $request,
    SchemaValidatorInterface $validator,
): Generator<int, StreamedListObjectsResponseInterface>

```

Create a streaming response from an HTTP response. Processes the streaming HTTP response and returns a Generator that yields individual object identifiers as they are received from the server.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses-StreamedListObjectsResponseInterface.php#L42)


<br />

#### Parameters

| Name         | Type                       | Description                              |
| ------------ | -------------------------- | ---------------------------------------- |
| `$response`  | `HttpResponseInterface`    | The HTTP response from the API           |
| `$request`   | `HttpRequestInterface`     | The original HTTP request                |
| `$validator` | `SchemaValidatorInterface` | Schema validator for response validation |


<br />

#### Returns

`Generator`&lt;`int`, [`StreamedListObjectsResponseInterface`](StreamedListObjectsResponseInterface)&gt; — Generator yielding response objects


<br />

### getObject

```php
public function getObject(): string

```

Get a single object identifier from a streamed response chunk.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses-StreamedListObjectsResponse.php#L128)


<br />

#### Returns

`string` — The object identifier
