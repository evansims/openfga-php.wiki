
Interface for authorization model creation response objects.

This interface defines the contract for responses returned when creating new authorization models in OpenFGA. An authorization model creation response contains the unique identifier of the newly created model, which can be used for subsequent operations.

Authorization models define the relationship types, object types, and permission logic that govern how authorization decisions are made within a store. They are versioned, allowing you to evolve your permission structure over time.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [`fromResponse()`](#fromresponse)
  - [`getModel()`](#getmodel)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Responses`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Responses/CreateAuthorizationModelResponseInterface.php)


<p><br /></p>

## Implements

- [`ResponseInterface`](API-Responses-ResponseInterface)


<p><br /></p>

## Related Classes

- [CreateAuthorizationModelResponse](API-Responses-CreateAuthorizationModelResponse) (implementation)
- [CreateAuthorizationModelRequestInterface](API-Requests-CreateAuthorizationModelRequestInterface) (request)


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

### getModel

```php
public function getModel(): string
```

Get the unique identifier of the created authorization model.

Returns the system-generated unique identifier for the newly created authorization model. This ID is used in subsequent API operations to reference this specific model version for authorization checks and other operations.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/CreateAuthorizationModelResponseInterface.php#L43)


<br />

#### Returns

`string` — The unique authorization model identifier


<br />

### schema

```php
public static function schema(): SchemaInterface
```

Get the schema definition for this response.

Returns the schema that defines the structure and validation rules for authorization model creation response data, ensuring consistent parsing and validation of API responses.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/CreateAuthorizationModelResponseInterface.php#L32)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition for response validation
