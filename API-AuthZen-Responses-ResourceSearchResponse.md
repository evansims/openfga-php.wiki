
The resources an AuthZEN resource search found, decoded from the server&#039;s response. A response without results reads as no results, and one without a page as unpaged.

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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ResourceSearchResponse.php)


<p><br /></p>

## Implements

- [`ResourceSearchResponseInterface`](API-AuthZen-Responses-ResourceSearchResponseInterface)
- [`ResponseInterface`](API-Responses-ResponseInterface)


<p><br /></p>

## Related Classes

- [ResourceSearchResponseInterface](API-AuthZen-Responses-ResourceSearchResponseInterface) (interface)
- [ResourceSearchRequest](API-AuthZen-Requests-ResourceSearchRequest) (request)


<p><br /></p>

## Methods

### fromResponse

*<small>Implements AuthZen\Responses\ResourceSearchResponseInterface</small>*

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

### getPage

```php
public function getPage(): ?OpenFGA\AuthZen\Models\PageInterface

```

Get the paging details of this page.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ResourceSearchResponse.php#L103)


<br />

#### Returns

[`PageInterface`](API-AuthZen-Models-PageInterface) &#124; `null`

```php
The page, whose next token is empty on the last page, or null when the server does
not page its results

```


<br />

### getResults

```php
public function getResults(): OpenFGA\AuthZen\Models\Collections\ResourcesInterface

```

Get the resources in this page. The searched subject may perform the searched action on each resource.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ResourceSearchResponse.php#L114)


<br />

#### Returns

[`ResourcesInterface`](API-AuthZen-Models-Collections-ResourcesInterface) — The resources, empty when nothing matched


<br />

### schema

*<small>Implements AuthZen\Responses\ResourceSearchResponseInterface</small>*

```php
public function schema(): SchemaInterface

```

Get the schema definition for this response.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ResourceSearchResponseInterface.php#L32)


<br />

#### Returns

`SchemaInterface` — The schema that validates the response body
