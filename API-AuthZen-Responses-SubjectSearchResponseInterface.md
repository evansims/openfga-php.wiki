
The subjects an AuthZEN subject search found, a page at a time.

Read `getResults()` for the subjects in this page and `getPage()` for the token of the next one. An empty next token means this is the last page. The SDK does not fetch further pages for you.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/SubjectSearchResponseInterface.php)


<p><br /></p>

## Implements

- [`ResponseInterface`](API-Responses-ResponseInterface)


<p><br /></p>

## Related Classes

- [SubjectSearchResponse](API-AuthZen-Responses-SubjectSearchResponse) (implementation)
- [SubjectSearchRequestInterface](API-AuthZen-Requests-SubjectSearchRequestInterface) (request)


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

| Name         | Type                                                                    | Description                                               |
| ------------ | ----------------------------------------------------------------------- | --------------------------------------------------------- |
| `$response`  | `Psr\Http\Message\ResponseInterface`                                    | The raw HTTP response from the OpenFGA API                |
| `$request`   | `Psr\Http\Message\RequestInterface`                                     | The original HTTP request that generated this response    |
| `$validator` | [`SchemaValidatorInterface`](API-Schemas-SchemaValidatorInterface) | Schema validator for parsing and validating response data |


<br />

#### Returns

`static` — The parsed and validated response instance containing the API response data


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — When network-related errors, client-side errors, or response parsing failures occur


<br />

### getPage

```php
public function getPage(): PageInterface|null
```

Get the paging details of this page.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/SubjectSearchResponseInterface.php#L42)


<br />

#### Returns

[`PageInterface`](API-AuthZen-Models-PageInterface) &#124; `null` — The page, whose next token is empty on the last page, or null when the server does not page its results


<br />

### getResults

```php
public function getResults(): SubjectsInterface
```

Get the subjects in this page.

Each subject may perform the searched action on the searched resource.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/SubjectSearchResponseInterface.php#L53)


<br />

#### Returns

[`SubjectsInterface`](API-AuthZen-Models-Collections-SubjectsInterface) — The subjects, empty when nothing matched


<br />

### schema

```php
public static function schema(): SchemaInterface
```

Get the schema definition for this response.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/SubjectSearchResponseInterface.php#L32)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema that validates the response body
