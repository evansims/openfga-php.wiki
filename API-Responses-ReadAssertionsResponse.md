
Response containing test assertions associated with an authorization model.

This response provides access to test assertions that validate authorization model behavior. These assertions define expected outcomes for specific authorization scenarios and help ensure model correctness.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`fromResponse()`](#fromresponse)
  - [`getAssertions()`](#getassertions)
  - [`getModel()`](#getmodel)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Responses`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Responses/ReadAssertionsResponse.php)


<p><br /></p>

## Implements

- [`ReadAssertionsResponseInterface`](API-Responses-ReadAssertionsResponseInterface)
- [`ResponseInterface`](API-Responses-ResponseInterface)


<p><br /></p>

## Related Classes

- [ReadAssertionsResponseInterface](API-Responses-ReadAssertionsResponseInterface) (interface)
- [ReadAssertionsRequest](API-Requests-ReadAssertionsRequest) (request)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(?OpenFGA\Models\Collections\AssertionsInterface $assertions, string $model)
```

Create a new read assertions response instance.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ReadAssertionsResponse.php#L36)


<br />

#### Parameters

| Name          | Type                                                                                | Description                                                                        |
| ------------- | ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `$assertions` | [`AssertionsInterface`](API-Models-Collections-AssertionsInterface) &#124; `null` | The collection of assertions from the authorization model, or null if none defined |
| `$model`      | `string`                                                                            | The authorization model identifier containing these assertions                     |


<br />

### fromResponse

```php
public static function fromResponse(
    Psr\Http\Message\ResponseInterface $response,
    Psr\Http\Message\RequestInterface $request,
    OpenFGA\Schemas\SchemaValidatorInterface $validator,
): OpenFGA\Responses\ReadAssertionsResponseInterface
```

Create a response instance from an HTTP response.

This method transforms a raw HTTP response from the OpenFGA API into a structured response object, validating and parsing the response data according to the expected schema. It handles both successful responses by parsing and validating the data, and error responses by throwing appropriate exceptions.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ReadAssertionsResponse.php#L51)


<br />

#### Parameters

| Name         | Type                                                                 | Description                                               |
| ------------ | -------------------------------------------------------------------- | --------------------------------------------------------- |
| `$response`  | `Psr\Http\Message\ResponseInterface`                                 | The raw HTTP response from the OpenFGA API                |
| `$request`   | `Psr\Http\Message\RequestInterface`                                  | The original HTTP request that generated this response    |
| `$validator` | [`SchemaValidatorInterface`](API-Schemas-SchemaValidatorInterface) | Schema validator for parsing and validating response data |


<br />

#### Returns

[`ReadAssertionsResponseInterface`](API-Responses-ReadAssertionsResponseInterface) — The parsed and validated response instance containing the API response data


<br />

#### Throws

- `InvalidArgumentException` — If message translation parameters are invalid
- [`NetworkException`](API-Exceptions-NetworkException) — If the API returns an error response
- `ReflectionException` — If exception location capture fails
- [`SerializationException`](API-Exceptions-SerializationException) — If JSON parsing or schema validation fails
- [`ClientThrowable`](API-Exceptions-ClientThrowable) — When network-related errors, client-side errors, or response parsing failures occur


<br />

### getAssertions

```php
public function getAssertions(): ?OpenFGA\Models\Collections\AssertionsInterface
```

Get the collection of assertions from the authorization model.

Returns a type-safe collection containing the assertion objects associated with the authorization model. Each assertion defines a test case with expected permission check results for validating model behavior.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ReadAssertionsResponse.php#L96)


<br />

#### Returns

[`AssertionsInterface`](API-Models-Collections-AssertionsInterface) &#124; `null` — The collection of assertions, or null if no assertions are defined


<br />

### getModel

```php
public function getModel(): string
```

Get the authorization model identifier for these assertions.

Returns the unique identifier of the authorization model that contains these assertions. This ties the assertions to a specific model version for validation and testing purposes.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ReadAssertionsResponse.php#L105)


<br />

#### Returns

`string` — The authorization model identifier


<br />

### schema

```php
public static function schema(): OpenFGA\Schemas\SchemaInterface
```

Get the schema definition for this response.

Returns the schema that defines the structure and validation rules for assertions reading response data, ensuring consistent parsing and validation of API responses.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ReadAssertionsResponse.php#L81)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition for response validation
