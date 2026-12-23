
The answer to an AuthZEN access evaluation, decoded from the server's response.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`fromResponse()`](#fromresponse)
  - [`getContext()`](#getcontext)
  - [`getDecision()`](#getdecision)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\AuthZen\Responses`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/EvaluationResponse.php)


<p><br /></p>

## Implements

- [`EvaluationResponseInterface`](API-AuthZen-Responses-EvaluationResponseInterface)
- [`ResponseInterface`](API-Responses-ResponseInterface)


<p><br /></p>

## Related Classes

- [EvaluationResponseInterface](API-AuthZen-Responses-EvaluationResponseInterface) (interface)
- [EvaluationRequest](API-AuthZen-Requests-EvaluationRequest) (request)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(bool $decision, array<string, mixed>|null $context = null)
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/EvaluationResponse.php#L34)


<br />

#### Parameters

| Name        | Type                                           | Description                                                     |
| ----------- | ---------------------------------------------- | --------------------------------------------------------------- |
| `$decision` | `bool`                                         | Whether the subject may perform the action on the resource      |
| `$context`  | `array`&lt;`string`, `mixed`&gt; &#124; `null` | Details the server returned with the decision, or null for none |


<br />

### fromResponse

```php
public static function fromResponse(
    Psr\Http\Message\ResponseInterface $response,
    Psr\Http\Message\RequestInterface $request,
    OpenFGA\Schemas\SchemaValidatorInterface $validator,
): OpenFGA\AuthZen\Responses\EvaluationResponseInterface
```

Create a response instance from an HTTP response.

This method transforms a raw HTTP response from the OpenFGA API into a structured response object, validating and parsing the response data according to the expected schema. It handles both successful responses by parsing and validating the data, and error responses by throwing appropriate exceptions.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/EvaluationResponse.php#L51)


<br />

#### Parameters

| Name         | Type                                                                    | Description                                               |
| ------------ | ----------------------------------------------------------------------- | --------------------------------------------------------- |
| `$response`  | `Psr\Http\Message\ResponseInterface`                                    | The raw HTTP response from the OpenFGA API                |
| `$request`   | `Psr\Http\Message\RequestInterface`                                     | The original HTTP request that generated this response    |
| `$validator` | [`SchemaValidatorInterface`](API-Schemas-SchemaValidatorInterface) | Schema validator for parsing and validating response data |


<br />

#### Returns

[`EvaluationResponseInterface`](API-AuthZen-Responses-EvaluationResponseInterface) — The parsed and validated response instance containing the API response data


<br />

#### Throws

- `InvalidArgumentException` — If message translation parameters are invalid
- [`NetworkException`](API-Exceptions-NetworkException) — If the API returns an error response, such as 404 when AuthZEN is not enabled
- `ReflectionException` — If exception location capture fails
- [`SerializationException`](API-Exceptions-SerializationException) — If JSON parsing or schema validation fails
- [`ClientThrowable`](API-Exceptions-ClientThrowable) — When network-related errors, client-side errors, or response parsing failures occur


<br />

### getContext

```php
public function getContext(): ?array
```

Get the details the server returned with the decision.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/EvaluationResponse.php#L93)


<br />

#### Returns

`array`&lt;`string`, `mixed`&gt; &#124; `null` — The context, for example `['id' => 'evaluation-1']`, or null when none was returned


<br />

### getDecision

```php
public function getDecision(): bool
```

Get whether the subject may perform the action on the resource.

A response without a decision reads as a denial.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/EvaluationResponse.php#L104)


<br />

#### Returns

`bool` — True when access is permitted, false when it is denied


<br />

### schema

```php
public static function schema(): OpenFGA\Schemas\SchemaInterface
```

Get the schema definition for this response.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/EvaluationResponse.php#L76)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema that validates the response body
