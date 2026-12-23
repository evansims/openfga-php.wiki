
Response containing a list of objects that a user has a specific relationship with.

This response provides an array of object identifiers that the specified user has the given relationship with. Use this to discover what resources a user can access in your authorization system.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`fromResponse()`](#fromresponse)
  - [`getObjects()`](#getobjects)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Responses`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Responses/ListObjectsResponse.php)


<p><br /></p>

## Implements

- [`ListObjectsResponseInterface`](API-Responses-ListObjectsResponseInterface)
- [`ResponseInterface`](API-Responses-ResponseInterface)


<p><br /></p>

## Related Classes

- [ListObjectsResponseInterface](API-Responses-ListObjectsResponseInterface) (interface)
- [ListObjectsRequest](API-Requests-ListObjectsRequest) (request)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(array<int, string> $objects)
```

Create a new list objects response instance.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ListObjectsResponse.php#L34)


<br />

#### Parameters

| Name       | Type                           | Description                                                    |
| ---------- | ------------------------------ | -------------------------------------------------------------- |
| `$objects` | `array`&lt;`int`, `string`&gt; | The array of object identifiers returned by the list operation |


<br />

### fromResponse

```php
public static function fromResponse(
    Psr\Http\Message\ResponseInterface $response,
    Psr\Http\Message\RequestInterface $request,
    OpenFGA\Schemas\SchemaValidatorInterface $validator,
): OpenFGA\Responses\ListObjectsResponseInterface
```

Create a response instance from an HTTP response.

This method transforms a raw HTTP response from the OpenFGA API into a structured response object, validating and parsing the response data according to the expected schema. It handles both successful responses by parsing and validating the data, and error responses by throwing appropriate exceptions.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ListObjectsResponse.php#L48)


<br />

#### Parameters

| Name         | Type                                                                 | Description                                               |
| ------------ | -------------------------------------------------------------------- | --------------------------------------------------------- |
| `$response`  | `Psr\Http\Message\ResponseInterface`                                 | The raw HTTP response from the OpenFGA API                |
| `$request`   | `Psr\Http\Message\RequestInterface`                                  | The original HTTP request that generated this response    |
| `$validator` | [`SchemaValidatorInterface`](API-Schemas-SchemaValidatorInterface) | Schema validator for parsing and validating response data |


<br />

#### Returns

[`ListObjectsResponseInterface`](API-Responses-ListObjectsResponseInterface) — The parsed and validated response instance containing the API response data


<br />

#### Throws

- `InvalidArgumentException` — If message translation parameters are invalid
- [`NetworkException`](API-Exceptions-NetworkException) — If the API returns an error response
- `ReflectionException` — If exception location capture fails
- [`SerializationException`](API-Exceptions-SerializationException) — If JSON parsing or schema validation fails
- [`ClientThrowable`](API-Exceptions-ClientThrowable) — When network-related errors, client-side errors, or response parsing failures occur


<br />

### getObjects

```php
public function getObjects(): array
```

Get the array of object identifiers the user has access to.

Returns an array of object identifiers that the queried user has the specified relationship with. Each string represents an object ID of the requested type that the user can access through the specified relation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ListObjectsResponse.php#L87)


<br />

#### Returns

`array`&lt;`int`, `string`&gt; — Array of object identifiers the user has access to


<br />

### schema

```php
public static function schema(): OpenFGA\Schemas\SchemaInterface
```

Get the schema definition for this response.

Returns the schema that defines the structure and validation rules for object listing response data, ensuring consistent parsing and validation of API responses.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ListObjectsResponse.php#L73)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition for response validation
