
Interface for user listing response objects.

This interface defines the contract for responses returned when listing users that have a specific relationship with an object in OpenFGA. This is the inverse of permission checking - instead of asking "can this user access this object?," it asks "which users can access this object?"

User listing is particularly useful for building administrative interfaces, access reports, and user management features that need to display who has access to specific resources.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [`fromResponse()`](#fromresponse)
  - [`getUsers()`](#getusers)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Responses`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Responses/ListUsersResponseInterface.php)


<p><br /></p>

## Implements

- [`ResponseInterface`](API-Responses-ResponseInterface)


<p><br /></p>

## Related Classes

- [ListUsersResponse](API-Responses-ListUsersResponse) (implementation)
- [ListUsersRequestInterface](API-Requests-ListUsersRequestInterface) (request)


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

### getUsers

```php
public function getUsers(): UsersInterface
```

Get the collection of users with the specified relationship.

Returns a type-safe collection containing the user objects that have the queried relationship with the specified object. Each user represents an entity that has been granted the specified permission or relationship.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ListUsersResponseInterface.php#L46)


<br />

#### Returns

[`UsersInterface`](API-Models-Collections-UsersInterface) — The collection of users with the relationship


<br />

### schema

```php
public static function schema(): SchemaInterface
```

Get the schema definition for this response.

Returns the schema that defines the structure and validation rules for user listing response data, ensuring consistent parsing and validation of API responses.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ListUsersResponseInterface.php#L35)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition for response validation
