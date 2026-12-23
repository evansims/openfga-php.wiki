
Interface for tuple changes listing response objects.

This interface defines the contract for responses returned when listing changes to relationship tuples in OpenFGA. The response includes a collection of tuple changes and pagination support for handling large change sets efficiently.

Tuple change listing is essential for auditing authorization modifications, implementing change feeds, and tracking the evolution of relationship data over time.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [`fromResponse()`](#fromresponse)
  - [`getChanges()`](#getchanges)
  - [`getContinuationToken()`](#getcontinuationtoken)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Responses`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Responses/ListTupleChangesResponseInterface.php)


<p><br /></p>

## Implements

- [`ResponseInterface`](API-Responses-ResponseInterface)


<p><br /></p>

## Related Classes

- [ListTupleChangesResponse](API-Responses-ListTupleChangesResponse) (implementation)
- [ListTupleChangesRequestInterface](API-Requests-ListTupleChangesRequestInterface) (request)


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

### getChanges

```php
public function getChanges(): TupleChangesInterface
```

Get the collection of tuple changes.

Returns a type-safe collection containing the tuple change objects from the current page of results. Each change represents a modification (insert or delete) to the relationship data, including timestamps and operation details.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ListTupleChangesResponseInterface.php#L45)


<br />

#### Returns

[`TupleChangesInterface`](API-Models-Collections-TupleChangesInterface) — The collection of tuple changes


<br />

### getContinuationToken

```php
public function getContinuationToken(): string|null
```

Get the continuation token for pagination.

Returns a token that can be used to retrieve the next page of results when the total number of tuple changes exceeds the page size limit. If null, there are no more results to fetch.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ListTupleChangesResponseInterface.php#L56)


<br />

#### Returns

`string` &#124; `null` — The continuation token for fetching more results, or null if no more pages exist


<br />

### schema

```php
public static function schema(): SchemaInterface
```

Get the schema definition for this response.

Returns the schema that defines the structure and validation rules for tuple changes listing response data, ensuring consistent parsing and validation of API responses.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ListTupleChangesResponseInterface.php#L34)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition for response validation
