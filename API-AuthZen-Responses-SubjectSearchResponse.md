
The subjects an AuthZEN subject search found, decoded from the server's response.

A response without results reads as no results, and one without a page as unpaged.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`fromResponse()`](#fromresponse)
  - [`getPage()`](#getpage)
  - [`getResults()`](#getresults)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\AuthZen\Responses`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/SubjectSearchResponse.php)


<p><br /></p>

## Implements

- [`SubjectSearchResponseInterface`](API-AuthZen-Responses-SubjectSearchResponseInterface)
- [`ResponseInterface`](API-Responses-ResponseInterface)


<p><br /></p>

## Related Classes

- [SubjectSearchResponseInterface](API-AuthZen-Responses-SubjectSearchResponseInterface) (interface)
- [SubjectSearchRequest](API-AuthZen-Requests-SubjectSearchRequest) (request)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(SubjectsInterface|null $results = null, PageInterface|null $page = null)
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/SubjectSearchResponse.php#L40)


<br />

#### Parameters

| Name       | Type                                                                                       | Description                                                           |
| ---------- | ------------------------------------------------------------------------------------------ | --------------------------------------------------------------------- |
| `$results` | [`SubjectsInterface`](API-AuthZen-Models-Collections-SubjectsInterface) &#124; `null` | The subjects in this page, or null for none                           |
| `$page`    | [`PageInterface`](API-AuthZen-Models-PageInterface) &#124; `null`                     | The paging details, or null when the server does not page its results |


<br />

### fromResponse

```php
public static function fromResponse(
    Psr\Http\Message\ResponseInterface $response,
    Psr\Http\Message\RequestInterface $request,
    OpenFGA\Schemas\SchemaValidatorInterface $validator,
): OpenFGA\AuthZen\Responses\SubjectSearchResponseInterface
```

Create a response instance from an HTTP response.

This method transforms a raw HTTP response from the OpenFGA API into a structured response object, validating and parsing the response data according to the expected schema. It handles both successful responses by parsing and validating the data, and error responses by throwing appropriate exceptions.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/SubjectSearchResponse.php#L58)


<br />

#### Parameters

| Name         | Type                                                                    | Description                                               |
| ------------ | ----------------------------------------------------------------------- | --------------------------------------------------------- |
| `$response`  | `Psr\Http\Message\ResponseInterface`                                    | The raw HTTP response from the OpenFGA API                |
| `$request`   | `Psr\Http\Message\RequestInterface`                                     | The original HTTP request that generated this response    |
| `$validator` | [`SchemaValidatorInterface`](API-Schemas-SchemaValidatorInterface) | Schema validator for parsing and validating response data |


<br />

#### Returns

[`SubjectSearchResponseInterface`](API-AuthZen-Responses-SubjectSearchResponseInterface) — The parsed and validated response instance containing the API response data


<br />

#### Throws

- `InvalidArgumentException` — If message translation parameters are invalid
- [`NetworkException`](API-Exceptions-NetworkException) — If the API returns an error response, such as 404 when AuthZEN is not enabled
- `ReflectionException` — If exception location capture fails
- [`SerializationException`](API-Exceptions-SerializationException) — If JSON parsing or schema validation fails
- [`ClientThrowable`](API-Exceptions-ClientThrowable) — When network-related errors, client-side errors, or response parsing failures occur


<br />

### getPage

```php
public function getPage(): ?OpenFGA\AuthZen\Models\PageInterface
```

Get the paging details of this page.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/SubjectSearchResponse.php#L103)


<br />

#### Returns

[`PageInterface`](API-AuthZen-Models-PageInterface) &#124; `null` — The page, whose next token is empty on the last page, or null when the server does not page its results


<br />

### getResults

```php
public function getResults(): OpenFGA\AuthZen\Models\Collections\SubjectsInterface
```

Get the subjects in this page.

Each subject may perform the searched action on the searched resource.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/SubjectSearchResponse.php#L114)


<br />

#### Returns

[`SubjectsInterface`](API-AuthZen-Models-Collections-SubjectsInterface) — The subjects, empty when nothing matched


<br />

### schema

```php
public static function schema(): OpenFGA\Schemas\SchemaInterface
```

Get the schema definition for this response.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/SubjectSearchResponse.php#L86)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema that validates the response body
