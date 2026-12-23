
The answers to a batch of AuthZEN access evaluations, decoded from the server's response.

A response without evaluations reads as no results.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`fromResponse()`](#fromresponse)
  - [`getEvaluations()`](#getevaluations)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\AuthZen\Responses`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/EvaluationsResponse.php)


<p><br /></p>

## Implements

- [`EvaluationsResponseInterface`](API-AuthZen-Responses-EvaluationsResponseInterface)
- [`ResponseInterface`](API-Responses-ResponseInterface)


<p><br /></p>

## Related Classes

- [EvaluationsResponseInterface](API-AuthZen-Responses-EvaluationsResponseInterface) (interface)
- [EvaluationsRequest](API-AuthZen-Requests-EvaluationsRequest) (request)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(EvaluationResultsInterface|null $evaluations = null)
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/EvaluationsResponse.php#L40)


<br />

#### Parameters

| Name           | Type                                                                                                         | Description                                                         |
| -------------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------- |
| `$evaluations` | [`EvaluationResultsInterface`](API-AuthZen-Models-Collections-EvaluationResultsInterface) &#124; `null` | The results in the order the server returned them, or null for none |


<br />

### fromResponse

```php
public static function fromResponse(
    Psr\Http\Message\ResponseInterface $response,
    Psr\Http\Message\RequestInterface $request,
    OpenFGA\Schemas\SchemaValidatorInterface $validator,
): OpenFGA\AuthZen\Responses\EvaluationsResponseInterface
```

Create a response instance from an HTTP response.

This method transforms a raw HTTP response from the OpenFGA API into a structured response object, validating and parsing the response data according to the expected schema. It handles both successful responses by parsing and validating the data, and error responses by throwing appropriate exceptions.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/EvaluationsResponse.php#L56)


<br />

#### Parameters

| Name         | Type                                                                    | Description                                               |
| ------------ | ----------------------------------------------------------------------- | --------------------------------------------------------- |
| `$response`  | `Psr\Http\Message\ResponseInterface`                                    | The raw HTTP response from the OpenFGA API                |
| `$request`   | `Psr\Http\Message\RequestInterface`                                     | The original HTTP request that generated this response    |
| `$validator` | [`SchemaValidatorInterface`](API-Schemas-SchemaValidatorInterface) | Schema validator for parsing and validating response data |


<br />

#### Returns

[`EvaluationsResponseInterface`](API-AuthZen-Responses-EvaluationsResponseInterface) — The parsed and validated response instance containing the API response data


<br />

#### Throws

- `InvalidArgumentException` — If message translation parameters are invalid
- [`NetworkException`](API-Exceptions-NetworkException) — If the API returns an error response, such as 404 when AuthZEN is not enabled
- `ReflectionException` — If exception location capture fails
- [`SerializationException`](API-Exceptions-SerializationException) — If JSON parsing or schema validation fails
- [`ClientThrowable`](API-Exceptions-ClientThrowable) — When network-related errors, client-side errors, or response parsing failures occur


<br />

### getEvaluations

```php
public function getEvaluations(): OpenFGA\AuthZen\Models\Collections\EvaluationResultsInterface
```

Get the answer to each evaluation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/EvaluationsResponse.php#L104)


<br />

#### Returns

[`EvaluationResultsInterface`](API-AuthZen-Models-Collections-EvaluationResultsInterface) — The results, in the order the server returned them, which is the order of the evaluations


<br />

### schema

```php
public static function schema(): OpenFGA\Schemas\SchemaInterface
```

Get the schema definition for this response.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/EvaluationsResponse.php#L83)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema that validates the response body
