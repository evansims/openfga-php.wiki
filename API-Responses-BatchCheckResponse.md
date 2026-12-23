
Response containing the results of a batch authorization check.

This response contains a map of correlation IDs to check results, allowing you to match each result back to the original check request using the correlation ID that was provided in the batch request.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`fromResponse()`](#fromresponse)
  - [`getResult()`](#getresult)
  - [`getResultForCorrelationId()`](#getresultforcorrelationid)
  - [`schema()`](#schema)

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

### Constructor

```php
public function __construct(array<array-key, BatchCheckSingleResultInterface> $result = [])
```

Create a new batch check response instance.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/BatchCheckResponse.php#L37)


<br />

#### Parameters

| Name      | Type                                                                                                          | Description                           |
| --------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| `$result` | `array`&lt;`array-key`, [`BatchCheckSingleResultInterface`](API-Models-BatchCheckSingleResultInterface)&gt; | Map of correlation ID to check result |


<br />

### fromResponse

```php
public static function fromResponse(
    Psr\Http\Message\ResponseInterface $response,
    Psr\Http\Message\RequestInterface $request,
    OpenFGA\Schemas\SchemaValidatorInterface $validator,
): static
```

Create a response instance from an HTTP response.

This method transforms a raw HTTP response from the OpenFGA API into a structured response object, validating and parsing the response data according to the expected schema. It handles both successful responses by parsing and validating the data, and error responses by throwing appropriate exceptions.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/BatchCheckResponse.php#L51)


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

- `InvalidArgumentException` — If message translation parameters are invalid
- [`NetworkException`](API-Exceptions-NetworkException) — If the API returns an error response
- `ReflectionException` — If exception location capture fails
- [`SerializationException`](API-Exceptions-SerializationException) — If JSON parsing or schema validation fails
- [`ClientThrowable`](API-Exceptions-ClientThrowable) — When network-related errors, client-side errors, or response parsing failures occur


<br />

### getResult

```php
public function getResult(): array
```

Get the results map from correlation IDs to check results.

Each key in the map is a correlation ID from the original request, and each value is the result of that specific check. PHP turns a correlation ID that is a decimal integer, such as '42', into an int key. Reading `$result['42']` still finds it, but cast the key to a string when you loop over the map.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/BatchCheckResponse.php#L101)


<br />

#### Returns

`array`&lt;`array-key`, [`BatchCheckSingleResultInterface`](API-Models-BatchCheckSingleResultInterface)&gt; — Map of correlation ID to check result


<br />

### getResultForCorrelationId

```php
public function getResultForCorrelationId(string $correlationId): ?OpenFGA\Models\BatchCheckSingleResultInterface
```

Get the result for a specific correlation ID.

Returns the check result for the given correlation ID, or null if no result exists for that ID.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/BatchCheckResponse.php#L110)


<br />

#### Parameters

| Name             | Type     | Description                   |
| ---------------- | -------- | ----------------------------- |
| `$correlationId` | `string` | The correlation ID to look up |


<br />

#### Returns

[`BatchCheckSingleResultInterface`](API-Models-BatchCheckSingleResultInterface) &#124; `null` — The check result or null if not found


<br />

### schema

```php
public static function schema(): OpenFGA\Schemas\SchemaInterface
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/BatchCheckResponse.php#L87)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface)


<br />

#### Throws

- `ReflectionException` — If schema reflection fails
