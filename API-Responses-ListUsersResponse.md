
Response containing a list of users that have a specific relationship with an object.

This response provides a collection of users (including user objects, usersets, and typed wildcards) that have the specified relationship with the target object. Use this to discover who has access to resources in your authorization system.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`fromResponse()`](#fromresponse)
  - [`getUsers()`](#getusers)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Responses`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Responses/ListUsersResponse.php)


<p><br /></p>

## Implements

- [`ListUsersResponseInterface`](API-Responses-ListUsersResponseInterface)
- [`ResponseInterface`](API-Responses-ResponseInterface)


<p><br /></p>

## Related Classes

- [ListUsersResponseInterface](API-Responses-ListUsersResponseInterface) (interface)
- [ListUsersRequest](API-Requests-ListUsersRequest) (request)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(UsersInterface $users)
```

Create a new list users response instance.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ListUsersResponse.php#L36)


<br />

#### Parameters

| Name     | Type                                                        | Description                                                                  |
| -------- | ----------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `$users` | [`UsersInterface`](API-Models-Collections-UsersInterface) | The collection of users that have the specified relationship with the object |


<br />

### fromResponse

```php
public static function fromResponse(
    Psr\Http\Message\ResponseInterface $response,
    Psr\Http\Message\RequestInterface $request,
    OpenFGA\Schemas\SchemaValidatorInterface $validator,
): OpenFGA\Responses\ListUsersResponseInterface
```

Create a response instance from an HTTP response.

This method transforms a raw HTTP response from the OpenFGA API into a structured response object, validating and parsing the response data according to the expected schema. It handles both successful responses by parsing and validating the data, and error responses by throwing appropriate exceptions.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ListUsersResponse.php#L50)


<br />

#### Parameters

| Name         | Type                                                                 | Description                                               |
| ------------ | -------------------------------------------------------------------- | --------------------------------------------------------- |
| `$response`  | `Psr\Http\Message\ResponseInterface`                                 | The raw HTTP response from the OpenFGA API                |
| `$request`   | `Psr\Http\Message\RequestInterface`                                  | The original HTTP request that generated this response    |
| `$validator` | [`SchemaValidatorInterface`](API-Schemas-SchemaValidatorInterface) | Schema validator for parsing and validating response data |


<br />

#### Returns

[`ListUsersResponseInterface`](API-Responses-ListUsersResponseInterface) — The parsed and validated response instance containing the API response data


<br />

#### Throws

- `InvalidArgumentException` — If message translation parameters are invalid
- [`NetworkException`](API-Exceptions-NetworkException) — If the API returns an error response
- `ReflectionException` — If exception location capture fails
- [`SerializationException`](API-Exceptions-SerializationException) — If JSON parsing or schema validation fails
- [`ClientThrowable`](API-Exceptions-ClientThrowable) — When network-related errors, client-side errors, or response parsing failures occur


<br />

### getUsers

```php
public function getUsers(): OpenFGA\Models\Collections\UsersInterface
```

Get the collection of users with the specified relationship.

Returns a type-safe collection containing the user objects that have the queried relationship with the specified object. Each user represents an entity that has been granted the specified permission or relationship.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ListUsersResponse.php#L97)


<br />

#### Returns

[`UsersInterface`](API-Models-Collections-UsersInterface) — The collection of users with the relationship


<br />

### schema

```php
public static function schema(): OpenFGA\Schemas\SchemaInterface
```

Get the schema definition for this response.

Returns the schema that defines the structure and validation rules for user listing response data, ensuring consistent parsing and validation of API responses.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ListUsersResponse.php#L83)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition for response validation
