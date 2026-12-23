
A store's AuthZEN configuration, decoded from the server's response.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [Constructor](#constructor)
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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ConfigurationResponse.php)


<p><br /></p>

## Implements

- [`ConfigurationResponseInterface`](API-AuthZen-Responses-ConfigurationResponseInterface)
- [`ResponseInterface`](API-Responses-ResponseInterface)


<p><br /></p>

## Related Classes

- [ConfigurationResponseInterface](API-AuthZen-Responses-ConfigurationResponseInterface) (interface)
- [ConfigurationRequest](API-AuthZen-Requests-ConfigurationRequest) (request)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(
    string $policyDecisionPoint,
    string $accessEvaluationEndpoint,
    string|null $accessEvaluationsEndpoint = null,
    string|null $searchSubjectEndpoint = null,
    string|null $searchResourceEndpoint = null,
    string|null $searchActionEndpoint = null,
    list<string> $capabilities = [],
    string|null $signedMetadata = null,
)
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ConfigurationResponse.php#L40)


<br />

#### Parameters

| Name                         | Type                   | Description                                                 |
| ---------------------------- | ---------------------- | ----------------------------------------------------------- |
| `$policyDecisionPoint`       | `string`               | The PDP identifier, an HTTPS URL                            |
| `$accessEvaluationEndpoint`  | `string`               | The URL of the access evaluation endpoint                   |
| `$accessEvaluationsEndpoint` | `string` &#124; `null` | The URL of the batch evaluations endpoint, or null for none |
| `$searchSubjectEndpoint`     | `string` &#124; `null` | The URL of the subject search endpoint, or null for none    |
| `$searchResourceEndpoint`    | `string` &#124; `null` | The URL of the resource search endpoint, or null for none   |
| `$searchActionEndpoint`      | `string` &#124; `null` | The URL of the action search endpoint, or null for none     |
| `$capabilities`              | `list`&lt;`string`&gt; | The capabilities the server supports, as URNs               |
| `$signedMetadata`            | `string` &#124; `null` | The signed metadata JWT, or null for none                   |


<br />

### fromResponse

```php
public static function fromResponse(
    Psr\Http\Message\ResponseInterface $response,
    Psr\Http\Message\RequestInterface $request,
    OpenFGA\Schemas\SchemaValidatorInterface $validator,
): OpenFGA\AuthZen\Responses\ConfigurationResponseInterface
```

Create a response instance from an HTTP response.

This method transforms a raw HTTP response from the OpenFGA API into a structured response object, validating and parsing the response data according to the expected schema. It handles both successful responses by parsing and validating the data, and error responses by throwing appropriate exceptions.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ConfigurationResponse.php#L63)


<br />

#### Parameters

| Name         | Type                                                                    | Description                                               |
| ------------ | ----------------------------------------------------------------------- | --------------------------------------------------------- |
| `$response`  | `Psr\Http\Message\ResponseInterface`                                    | The raw HTTP response from the OpenFGA API                |
| `$request`   | `Psr\Http\Message\RequestInterface`                                     | The original HTTP request that generated this response    |
| `$validator` | [`SchemaValidatorInterface`](API-Schemas-SchemaValidatorInterface) | Schema validator for parsing and validating response data |


<br />

#### Returns

[`ConfigurationResponseInterface`](API-AuthZen-Responses-ConfigurationResponseInterface) — The parsed and validated response instance containing the API response data


<br />

#### Throws

- `InvalidArgumentException` — If message translation parameters are invalid
- [`NetworkException`](API-Exceptions-NetworkException) — If the API returns an error response, such as 404 when AuthZEN is not enabled
- `ReflectionException` — If exception location capture fails
- [`SerializationException`](API-Exceptions-SerializationException) — If JSON parsing or schema validation fails
- [`ClientThrowable`](API-Exceptions-ClientThrowable) — When network-related errors, client-side errors, or response parsing failures occur


<br />

### getAccessEvaluationEndpoint

```php
public function getAccessEvaluationEndpoint(): string
```

Get the URL of the access evaluation endpoint.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ConfigurationResponse.php#L117)


<br />

#### Returns

`string` — The URL, for example `https://fga.example.com/stores/01ARZ3NDEKTSV4RRFFQ69G5FAV/access/v1/evaluation`


<br />

### getAccessEvaluationsEndpoint

```php
public function getAccessEvaluationsEndpoint(): ?string
```

Get the URL of the batch evaluations endpoint.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ConfigurationResponse.php#L128)


<br />

#### Returns

`string` &#124; `null` — The URL, or null when the server does not advertise one


<br />

### getCapabilities

```php
public function getCapabilities(): array
```

Get the capabilities the server supports.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ConfigurationResponse.php#L139)


<br />

#### Returns

`list`&lt;`string`&gt; — The capabilities as URNs, empty when the server lists none


<br />

### getPolicyDecisionPoint

```php
public function getPolicyDecisionPoint(): string
```

Get the identifier of the Policy Decision Point.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ConfigurationResponse.php#L150)


<br />

#### Returns

`string` — The PDP identifier, an HTTPS URL such as `https://fga.example.com/stores/01ARZ3NDEKTSV4RRFFQ69G5FAV`


<br />

### getSearchActionEndpoint

```php
public function getSearchActionEndpoint(): ?string
```

Get the URL of the action search endpoint.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ConfigurationResponse.php#L161)


<br />

#### Returns

`string` &#124; `null` — The URL, or null when the server does not advertise one


<br />

### getSearchResourceEndpoint

```php
public function getSearchResourceEndpoint(): ?string
```

Get the URL of the resource search endpoint.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ConfigurationResponse.php#L172)


<br />

#### Returns

`string` &#124; `null` — The URL, or null when the server does not advertise one


<br />

### getSearchSubjectEndpoint

```php
public function getSearchSubjectEndpoint(): ?string
```

Get the URL of the subject search endpoint.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ConfigurationResponse.php#L183)


<br />

#### Returns

`string` &#124; `null` — The URL, or null when the server does not advertise one


<br />

### getSignedMetadata

```php
public function getSignedMetadata(): ?string
```

Get the signed metadata the server published.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ConfigurationResponse.php#L194)


<br />

#### Returns

`string` &#124; `null` — The signed metadata JWT, or null when the server publishes none


<br />

### schema

```php
public static function schema(): OpenFGA\Schemas\SchemaInterface
```

Get the schema definition for this response.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Responses/ConfigurationResponse.php#L88)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema that validates the response body
