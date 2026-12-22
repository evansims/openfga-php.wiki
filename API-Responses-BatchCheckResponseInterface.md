
Response containing the results of a batch authorization check. This response contains a map of correlation IDs to check results, allowing you to match each result back to the original check request using the correlation ID that was provided in the batch request.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`getResult()`](#getresult)
  - [`getResultForCorrelationId()`](#getresultforcorrelationid)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Responses`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Responses/BatchCheckResponseInterface.php)


<p><br /></p>

## Implements

- [`ResponseInterface`](API-Responses-ResponseInterface)


<p><br /></p>

## Related Classes

- [BatchCheckResponse](API-Responses-BatchCheckResponse) (implementation)
- [BatchCheckRequestInterface](API-Requests-BatchCheckRequestInterface) (request)


<p><br /></p>

## Methods

### getResult

```php
public function getResult(): array<array-key, BatchCheckSingleResultInterface>

```

Get the results map from correlation IDs to check results. Each key in the map is a correlation ID from the original request, and each value is the result of that specific check. PHP turns a correlation ID that is a decimal integer, such as &#039;42&#039;, into an int key. Reading `$result[&#039;42&#039;]` still finds it, but cast the key to a string when you loop over the map.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/BatchCheckResponseInterface.php#L31)


<br />

#### Returns

`array`&lt;`array-key`, [`BatchCheckSingleResultInterface`](API-Models-BatchCheckSingleResultInterface)&gt; — Map of correlation ID to check result


<br />

### getResultForCorrelationId

```php
public function getResultForCorrelationId(string $correlationId): ?OpenFGA\Models\BatchCheckSingleResultInterface

```

Get the result for a specific correlation ID. Returns the check result for the given correlation ID, or null if no result exists for that ID.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/BatchCheckResponseInterface.php#L42)


<br />

#### Parameters

| Name             | Type     | Description                   |
| ---------------- | -------- | ----------------------------- |
| `$correlationId` | `string` | The correlation ID to look up |


<br />

#### Returns

[`BatchCheckSingleResultInterface`](API-Models-BatchCheckSingleResultInterface) &#124; `null`
