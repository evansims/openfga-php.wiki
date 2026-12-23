
A store's AuthZEN configuration: the Policy Decision Point and the endpoints it serves.

OpenFGA returns absolute URLs for the store you asked about, ready to hand to an AuthZEN client or gateway. The policy decision point and the access evaluation endpoint are always present; the other endpoints are present when the server advertises them.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [`fromResponse()`](#fromresponse)
  - [`getAccessEvaluationEndpoint()`](#getaccessevaluationendpoint)
  - [`getAccessEvaluationsEndpoint()`](#getaccessevaluationsendpoint)
  - [`getCapabilities()`](#getcapabilities)
  - [`getPolicyDecisionPoint()`](#getpolicydecisionpoint)
  - [`getSearchActionEndpoint()`](#getsearchactionendpoint)
  - [`getSearchResourceEndpoint()`](#getsearchresourceendpoint)
  - [`getSearchSubjectEndpoint()`](#getsearchsubjectendpoint)
  - [`getSignedMetadata()`](#getsignedmetadata)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\AuthZen\Responses`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ConfigurationResponseInterface.php)


<p><br /></p>

## Implements

- [`ResponseInterface`](API-Responses-ResponseInterface)


<p><br /></p>

## Related Classes

- [ConfigurationResponse](API-AuthZen-Responses-ConfigurationResponse) (implementation)
- [ConfigurationRequestInterface](API-AuthZen-Requests-ConfigurationRequestInterface) (request)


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

### getAccessEvaluationEndpoint

```php
public function getAccessEvaluationEndpoint(): string
```

Get the URL of the access evaluation endpoint.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ConfigurationResponseInterface.php#L41)


<br />

#### Returns

`string` — The URL, for example `https://fga.example.com/stores/01ARZ3NDEKTSV4RRFFQ69G5FAV/access/v1/evaluation`


<br />

### getAccessEvaluationsEndpoint

```php
public function getAccessEvaluationsEndpoint(): string|null
```

Get the URL of the batch evaluations endpoint.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ConfigurationResponseInterface.php#L50)


<br />

#### Returns

`string` &#124; `null` — The URL, or null when the server does not advertise one


<br />

### getCapabilities

```php
public function getCapabilities(): list<string>
```

Get the capabilities the server supports.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ConfigurationResponseInterface.php#L59)


<br />

#### Returns

`list`&lt;`string`&gt; — The capabilities as URNs, empty when the server lists none


<br />

### getPolicyDecisionPoint

```php
public function getPolicyDecisionPoint(): string
```

Get the identifier of the Policy Decision Point.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ConfigurationResponseInterface.php#L69)


<br />

#### Returns

`string` — The PDP identifier, an HTTPS URL such as `https://fga.example.com/stores/01ARZ3NDEKTSV4RRFFQ69G5FAV`


<br />

### getSearchActionEndpoint

```php
public function getSearchActionEndpoint(): string|null
```

Get the URL of the action search endpoint.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ConfigurationResponseInterface.php#L78)


<br />

#### Returns

`string` &#124; `null` — The URL, or null when the server does not advertise one


<br />

### getSearchResourceEndpoint

```php
public function getSearchResourceEndpoint(): string|null
```

Get the URL of the resource search endpoint.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ConfigurationResponseInterface.php#L87)


<br />

#### Returns

`string` &#124; `null` — The URL, or null when the server does not advertise one


<br />

### getSearchSubjectEndpoint

```php
public function getSearchSubjectEndpoint(): string|null
```

Get the URL of the subject search endpoint.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ConfigurationResponseInterface.php#L96)


<br />

#### Returns

`string` &#124; `null` — The URL, or null when the server does not advertise one


<br />

### getSignedMetadata

```php
public function getSignedMetadata(): string|null
```

Get the signed metadata the server published.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ConfigurationResponseInterface.php#L105)


<br />

#### Returns

`string` &#124; `null` — The signed metadata JWT, or null when the server publishes none


<br />

### schema

```php
public static function schema(): SchemaInterface
```

Get the schema definition for this response.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ConfigurationResponseInterface.php#L31)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema that validates the response body
