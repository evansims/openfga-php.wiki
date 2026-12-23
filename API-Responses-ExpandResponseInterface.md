
Interface for relationship expansion response objects.

This interface defines the contract for responses returned when expanding relationships in OpenFGA. An expand response contains a tree structure that shows all the users and usersets that have a particular relationship with an object, providing a comprehensive view of the authorization graph.

Relationship expansion is useful for understanding complex authorization structures, debugging permission issues, and visualizing how relationships are resolved.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [`fromResponse()`](#fromresponse)
  - [`getTree()`](#gettree)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Responses`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Responses/ExpandResponseInterface.php)


<p><br /></p>

## Implements

- [`ResponseInterface`](API-Responses-ResponseInterface)


<p><br /></p>

## Related Classes

- [ExpandResponse](API-Responses-ExpandResponse) (implementation)
- [ExpandRequestInterface](API-Requests-ExpandRequestInterface) (request)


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

### getTree

```php
public function getTree(): UsersetTreeInterface|null
```

Get the expansion tree for the queried relationship.

Returns a hierarchical tree structure that represents all users and usersets that have the specified relationship with the target object. The tree shows both direct relationships and computed relationships through other relations.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ExpandResponseInterface.php#L45)


<br />

#### Returns

[`UsersetTreeInterface`](API-Models-UsersetTreeInterface) &#124; `null` — The relationship expansion tree, or null if no relationships found


<br />

### schema

```php
public static function schema(): SchemaInterface
```

Get the schema definition for this response.

Returns the schema that defines the structure and validation rules for relationship expansion response data, ensuring consistent parsing and validation of API responses.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ExpandResponseInterface.php#L34)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition for response validation
