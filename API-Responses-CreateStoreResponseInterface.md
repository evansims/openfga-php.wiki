
Interface for store creation response objects.

This interface defines the contract for responses returned when creating new authorization stores in OpenFGA. A store creation response contains the newly created store's metadata including its unique identifier, name, and timestamps.

Store creation is the foundational operation for establishing an authorization domain where you can define relationship models, write authorization tuples, and perform permission checks.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [`fromResponse()`](#fromresponse)
  - [`getCreatedAt()`](#getcreatedat)
  - [`getId()`](#getid)
  - [`getName()`](#getname)
  - [`getUpdatedAt()`](#getupdatedat)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Responses`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Responses/CreateStoreResponseInterface.php)


<p><br /></p>

## Implements

- [`ResponseInterface`](API-Responses-ResponseInterface)


<p><br /></p>

## Related Classes

- [CreateStoreResponse](API-Responses-CreateStoreResponse) (implementation)
- [CreateStoreRequestInterface](API-Requests-CreateStoreRequestInterface) (request)


<p><br /></p>

## Methods

### fromResponse

```php
public static function fromResponse(
    Psr\Http\Message\ResponseInterface $response,
    Psr\Http\Message\RequestInterface $request,
    SchemaValidatorInterface $validator,
): static
```

Create a response instance from an HTTP response.

This method transforms a raw HTTP response from the OpenFGA API into a structured response object, validating and parsing the response data according to the expected schema. It handles both successful responses by parsing and validating the data, and error responses by throwing appropriate exceptions.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ResponseInterface.php#L44)


<br />

#### Parameters

| Name         | Type                                                                 | Description                                               |
| ------------ | -------------------------------------------------------------------- | --------------------------------------------------------- |
| `$response`  | `Psr\Http\Message\ResponseInterface`                                 | The raw HTTP response from the OpenFGA API                |
| `$request`   | `Psr\Http\Message\RequestInterface`                                  | The original HTTP request that generated this response    |
| `$validator` | [`SchemaValidatorInterface`](API-Schemas-SchemaValidatorInterface) | Schema validator for parsing and validating response data |


<br />

#### Returns

`static` — The parsed and validated response instance containing the API response data


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — When network-related errors, client-side errors, or response parsing failures occur


<br />

### getCreatedAt

```php
public function getCreatedAt(): DateTimeImmutable
```

Get the timestamp when the store was created.

Returns the exact moment when the store was successfully created in the OpenFGA system. This timestamp is immutable and set by the server upon store creation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/CreateStoreResponseInterface.php#L42)


<br />

#### Returns

`DateTimeImmutable` — The creation timestamp of the store


<br />

### getId

```php
public function getId(): string
```

Get the unique identifier of the created store.

Returns the system-generated unique identifier for the newly created store. This ID is used in all subsequent API operations to reference this specific store.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/CreateStoreResponseInterface.php#L52)


<br />

#### Returns

`string` — The unique store identifier


<br />

### getName

```php
public function getName(): string
```

Get the human-readable name of the created store.

Returns the descriptive name that was assigned to the store during creation. This name is used for identification and administrative purposes.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/CreateStoreResponseInterface.php#L62)


<br />

#### Returns

`string` — The descriptive name of the store


<br />

### getUpdatedAt

```php
public function getUpdatedAt(): DateTimeImmutable
```

Get the timestamp when the store was last updated.

Returns the timestamp of the most recent modification to the store's metadata. For newly created stores, this will typically match the creation timestamp.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/CreateStoreResponseInterface.php#L72)


<br />

#### Returns

`DateTimeImmutable` — The last update timestamp of the store


<br />

### schema

```php
public static function schema(): SchemaInterface
```

Get the schema definition for this response.

Returns the schema that defines the structure and validation rules for store creation response data, ensuring consistent parsing and validation of API responses.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/CreateStoreResponseInterface.php#L32)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition for response validation
