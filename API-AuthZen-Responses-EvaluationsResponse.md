
The answers to a batch of AuthZEN access evaluations, decoded from the server&#039;s response. A response without evaluations reads as no results.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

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

### fromResponse

*<small>Implements AuthZen\Responses\EvaluationsResponseInterface</small>*

```php
public function fromResponse(
    HttpResponseInterface $response,
    HttpRequestInterface $request,
    SchemaValidatorInterface $validator,
): static

```

Create a response instance from an HTTP response. This method transforms a raw HTTP response from the OpenFGA API into a structured response object, validating and parsing the response data according to the expected schema. It handles both successful responses by parsing and validating the data, and error responses by throwing appropriate exceptions.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ResponseInterface.php#L44)


<br />

#### Parameters

| Name         | Type                       | Description                                               |
| ------------ | -------------------------- | --------------------------------------------------------- |
| `$response`  | `HttpResponseInterface`    | The raw HTTP response from the OpenFGA API                |
| `$request`   | `HttpRequestInterface`     | The original HTTP request that generated this response    |
| `$validator` | `SchemaValidatorInterface` | Schema validator for parsing and validating response data |


<br />

#### Returns

`static` — The parsed and validated response instance containing the API response data


<br />

### getEvaluations

```php
public function getEvaluations(): OpenFGA\AuthZen\Models\Collections\EvaluationResultsInterface

```

Get the answer to each evaluation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/EvaluationsResponse.php#L104)


<br />

#### Returns

[`EvaluationResultsInterface`](API-AuthZen-Models-Collections-EvaluationResultsInterface)

```php
The results, in the order the server returned them, which is the order of
the evaluations

```


<br />

### schema

*<small>Implements AuthZen\Responses\EvaluationsResponseInterface</small>*

```php
public function schema(): SchemaInterface

```

Get the schema definition for this response.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/EvaluationsResponseInterface.php#L31)


<br />

#### Returns

`SchemaInterface` — The schema that validates the response body
