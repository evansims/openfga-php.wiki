
Interface for permission check response objects.

This interface defines the contract for responses returned when performing permission checks in OpenFGA. A check response indicates whether a specific user has a particular permission on a given object, based on the authorization model and current relationship data.

Permission checking is the core operation of OpenFGA, allowing applications to make authorization decisions by evaluating user permissions against the defined relationship model and stored tuples.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [`fromResponse()`](#fromresponse)
  - [`getAllowed()`](#getallowed)
  - [`getResolution()`](#getresolution)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Responses`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Responses/CheckResponseInterface.php)


<p><br /></p>

## Implements

- [`ResponseInterface`](API-Responses-ResponseInterface)


<p><br /></p>

## Related Classes

- [CheckResponse](API-Responses-CheckResponse) (implementation)
- [CheckRequestInterface](API-Requests-CheckRequestInterface) (request)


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

### getAllowed

```php
public function getAllowed(): bool|null
```

Get whether the permission check was allowed.

This is the primary result of the permission check operation, indicating whether the specified user has the requested permission on the given object according to the authorization model and current relationship data.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/CheckResponseInterface.php#L43)


<br />

#### Returns

`bool` &#124; `null` — True if permission is granted, false if denied, or null if the result is indeterminate


<br />

### getResolution

```php
public function getResolution(): string|null
```

Get the resolution details for the permission decision.

This provides additional information about how the permission decision was reached, which can be useful for understanding complex authorization logic or debugging permission issues.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/CheckResponseInterface.php#L54)


<br />

#### Returns

`string` &#124; `null` — The resolution details explaining the permission decision, or null if not provided


<br />

### schema

```php
public static function schema(): SchemaInterface
```

Get the schema definition for this response.

This method returns the schema that defines the structure and validation rules for check response data, ensuring consistent parsing and validation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/CheckResponseInterface.php#L32)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition for check response validation
