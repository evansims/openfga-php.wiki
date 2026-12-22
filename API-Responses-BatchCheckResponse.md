
Response containing the results of a batch authorization check. This response contains a map of correlation IDs to check results, allowing you to match each result back to the original check request using the correlation ID that was provided in the batch request.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`fromResponse()`](#fromresponse)
  - [`getResult()`](#getresult)
  - [`getResultForCorrelationId()`](#getresultforcorrelationid)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Responses`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Responses/BatchCheckResponse.php)


<p><br /></p>

## Implements

- [`BatchCheckResponseInterface`](API-Responses-BatchCheckResponseInterface)
- [`ResponseInterface`](API-Responses-ResponseInterface)


<p><br /></p>

## Related Classes

- [BatchCheckResponseInterface](API-Responses-BatchCheckResponseInterface) (interface)
- [BatchCheckRequest](API-Requests-BatchCheckRequest) (request)


<p><br /></p>

## Methods

### fromResponse

*<small>Implements Responses\BatchCheckResponseInterface</small>*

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

### getResult

```php
public function getResult(): array

```

Get the results map from correlation IDs to check results. Each key in the map is a correlation ID from the original request, and each value is the result of that specific check. PHP turns a correlation ID that is a decimal integer, such as &#039;42&#039;, into an int key. Reading `$result[&#039;42&#039;]` still finds it, but cast the key to a string when you loop over the map.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/BatchCheckResponse.php#L101)


<br />

#### Returns

`array` — Map of correlation ID to check result


<br />

### getResultForCorrelationId

```php
public function getResultForCorrelationId(string $correlationId): ?OpenFGA\Models\BatchCheckSingleResultInterface

```

Get the result for a specific correlation ID. Returns the check result for the given correlation ID, or null if no result exists for that ID.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/BatchCheckResponse.php#L110)


<br />

#### Parameters

| Name             | Type     | Description                   |
| ---------------- | -------- | ----------------------------- |
| `$correlationId` | `string` | The correlation ID to look up |


<br />

#### Returns

[`BatchCheckSingleResultInterface`](API-Models-BatchCheckSingleResultInterface) &#124; `null`
