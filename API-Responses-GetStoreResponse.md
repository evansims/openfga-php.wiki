
Response containing detailed information about a specific store.

This response provides comprehensive store metadata including its unique identifier, name, and timestamps for creation, updates, and deletion (if applicable). Use this to retrieve information about an authorization store.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`fromResponse()`](#fromresponse)
  - [`getCreatedAt()`](#getcreatedat)
  - [`getDeletedAt()`](#getdeletedat)
  - [`getId()`](#getid)
  - [`getName()`](#getname)
  - [`getStore()`](#getstore)
  - [`getUpdatedAt()`](#getupdatedat)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Responses`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Responses/GetStoreResponse.php)


<p><br /></p>

## Implements

- [`GetStoreResponseInterface`](API-Responses-GetStoreResponseInterface)
- [`ResponseInterface`](API-Responses-ResponseInterface)


<p><br /></p>

## Related Classes

- [GetStoreResponseInterface](API-Responses-GetStoreResponseInterface) (interface)
- [GetStoreRequest](API-Requests-GetStoreRequest) (request)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(
    string $id,
    string $name,
    DateTimeImmutable $createdAt,
    DateTimeImmutable $updatedAt,
    ?DateTimeImmutable $deletedAt = null,
)
```

Create a new get store response instance.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/GetStoreResponse.php#L40)


<br />

#### Parameters

| Name         | Type                              | Description                                             |
| ------------ | --------------------------------- | ------------------------------------------------------- |
| `$id`        | `string`                          | The unique identifier of the store                      |
| `$name`      | `string`                          | The human-readable name of the store                    |
| `$createdAt` | `DateTimeImmutable`               | The timestamp when the store was created                |
| `$updatedAt` | `DateTimeImmutable`               | The timestamp when the store was last updated           |
| `$deletedAt` | `DateTimeImmutable` &#124; `null` | The timestamp when the store was deleted, if applicable |


<br />

### fromResponse

```php
public static function fromResponse(
    Psr\Http\Message\ResponseInterface $response,
    Psr\Http\Message\RequestInterface $request,
    OpenFGA\Schemas\SchemaValidatorInterface $validator,
): OpenFGA\Responses\GetStoreResponseInterface
```

Create a response instance from an HTTP response.

This method transforms a raw HTTP response from the OpenFGA API into a structured response object, validating and parsing the response data according to the expected schema. It handles both successful responses by parsing and validating the data, and error responses by throwing appropriate exceptions.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/GetStoreResponse.php#L58)


<br />

#### Parameters

| Name         | Type                                                                 | Description                                               |
| ------------ | -------------------------------------------------------------------- | --------------------------------------------------------- |
| `$response`  | `Psr\Http\Message\ResponseInterface`                                 | The raw HTTP response from the OpenFGA API                |
| `$request`   | `Psr\Http\Message\RequestInterface`                                  | The original HTTP request that generated this response    |
| `$validator` | [`SchemaValidatorInterface`](API-Schemas-SchemaValidatorInterface) | Schema validator for parsing and validating response data |


<br />

#### Returns

[`GetStoreResponseInterface`](API-Responses-GetStoreResponseInterface) — The parsed and validated response instance containing the API response data


<br />

#### Throws

- `InvalidArgumentException` — If message translation parameters are invalid
- [`NetworkException`](API-Exceptions-NetworkException) — If the API returns an error response
- `ReflectionException` — If exception location capture fails
- [`SerializationException`](API-Exceptions-SerializationException) — If JSON parsing or schema validation fails
- [`ClientThrowable`](API-Exceptions-ClientThrowable) — When network-related errors, client-side errors, or response parsing failures occur


<br />

### getCreatedAt

```php
public function getCreatedAt(): DateTimeImmutable
```

Get the timestamp when the store was created.

Returns the exact moment when the store was successfully created in the OpenFGA system. This timestamp is immutable and set by the server upon store creation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/GetStoreResponse.php#L101)


<br />

#### Returns

`DateTimeImmutable` — The creation timestamp of the store


<br />

### getDeletedAt

```php
public function getDeletedAt(): ?DateTimeImmutable
```

Get the timestamp when the store was deleted, if applicable.

Returns the deletion timestamp for soft-deleted stores, or null if the store is active. This is used for stores that have been marked for deletion but may still be accessible for a grace period.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/GetStoreResponse.php#L110)


<br />

#### Returns

`DateTimeImmutable` &#124; `null` — The deletion timestamp, or null if the store is not deleted


<br />

### getId

```php
public function getId(): string
```

Get the unique identifier of the store.

Returns the system-generated unique identifier for the store. This ID is used in all API operations to reference this specific store.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/GetStoreResponse.php#L119)


<br />

#### Returns

`string` — The unique store identifier


<br />

### getName

```php
public function getName(): string
```

Get the human-readable name of the store.

Returns the descriptive name that was assigned to the store during creation or last update. This name is used for identification and administrative purposes.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/GetStoreResponse.php#L128)


<br />

#### Returns

`string` — The descriptive name of the store


<br />

### getStore

```php
public function getStore(): OpenFGA\Models\StoreInterface
```

Get the complete store object.

Returns the full store object containing all store metadata and configuration. This provides access to the complete store data structure including any additional properties beyond the individual accessor methods.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/GetStoreResponse.php#L137)


<br />

#### Returns

[`StoreInterface`](API-Models-StoreInterface) — The complete store object


<br />

### getUpdatedAt

```php
public function getUpdatedAt(): DateTimeImmutable
```

Get the timestamp when the store was last updated.

Returns the timestamp of the most recent modification to the store's metadata or configuration. This is updated whenever store properties are changed.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/GetStoreResponse.php#L152)


<br />

#### Returns

`DateTimeImmutable` — The last update timestamp of the store


<br />

### schema

```php
public static function schema(): OpenFGA\Schemas\SchemaInterface
```

Get the schema definition for this response.

Returns the schema that defines the structure and validation rules for store retrieval response data, ensuring consistent parsing and validation of API responses.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/GetStoreResponse.php#L83)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition for response validation
