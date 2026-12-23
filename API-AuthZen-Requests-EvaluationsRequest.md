
Request for a batch of AuthZEN access evaluations that share defaults.

The request is sent to `POST /stores/{store_id}/access/v1/evaluations`. The defaults are sent once, each evaluation with only what it sets, and the semantic, when given, as `options.evaluations_semantic`. A model ID, when given, is sent as the `Openfga-Authorization-Model-Id` header.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`getAction()`](#getaction)
  - [`getContext()`](#getcontext)
  - [`getEvaluations()`](#getevaluations)
  - [`getModel()`](#getmodel)
  - [`getRequest()`](#getrequest)
  - [`getResource()`](#getresource)
  - [`getSemantic()`](#getsemantic)
  - [`getStore()`](#getstore)
  - [`getSubject()`](#getsubject)

</details>


<p><br /></p>

## Namespace

`OpenFGA\AuthZen\Requests`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/EvaluationsRequest.php)


<p><br /></p>

## Implements

- [`EvaluationsRequestInterface`](API-AuthZen-Requests-EvaluationsRequestInterface)
- [`RequestInterface`](API-Requests-RequestInterface)


<p><br /></p>

## Related Classes

- [EvaluationsResponse](API-AuthZen-Responses-EvaluationsResponse) (response)
- [EvaluationsRequestInterface](API-AuthZen-Requests-EvaluationsRequestInterface) (interface)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(
    string $store,
    EvaluationItemsInterface $evaluations,
    SubjectInterface|null $subject = null,
    ActionInterface|null $action = null,
    ResourceInterface|null $resource = null,
    object|null $context = null,
    EvaluationsSemantic|null $semantic = null,
    string|null $model = null,
)
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/EvaluationsRequest.php#L58)


<br />

#### Parameters

| Name           | Type                                                                                       | Description                                                                                                                       |
| -------------- | ------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------- |
| `$store`       | `string`                                                                                   | The store ID                                                                                                                      |
| `$evaluations` | [`EvaluationItemsInterface`](API-AuthZen-Models-Collections-EvaluationItemsInterface) | The evaluations, each setting only what differs from the defaults, for example `new EvaluationItem(action: new Action('editor'))` |
| `$subject`     | [`SubjectInterface`](API-AuthZen-Models-SubjectInterface) &#124; `null`               | The subject every evaluation uses unless it sets its own                                                                          |
| `$action`      | [`ActionInterface`](API-AuthZen-Models-ActionInterface) &#124; `null`                 | The action every evaluation uses unless it sets its own                                                                           |
| `$resource`    | [`ResourceInterface`](API-AuthZen-Models-ResourceInterface) &#124; `null`             | The resource every evaluation uses unless it sets its own                                                                         |
| `$context`     | `object` &#124; `null`                                                                     | Values for conditions every evaluation uses unless it sets its own; sent as `json_encode()` writes it, as for `check()`           |
| `$semantic`    | [`EvaluationsSemantic`](API-AuthZen-Models-Enums-EvaluationsSemantic) &#124; `null`   | How the server proceeds after each decision, or null for its default of running every evaluation                                  |
| `$model`       | `string` &#124; `null`                                                                     | The authorization model ID, or null for the store's latest model                                                                  |


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the store ID or the model ID (when given) is empty, or the store ID is "." or ".."
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails


<br />

### getAction

```php
public function getAction(): ?OpenFGA\AuthZen\Models\ActionInterface
```

Get the action every evaluation uses unless it sets its own.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/EvaluationsRequest.php#L85)


<br />

#### Returns

[`ActionInterface`](API-AuthZen-Models-ActionInterface) &#124; `null` — The default action, or null when there is none


<br />

### getContext

```php
public function getContext(): ?object
```

Get the values for conditions in your model.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/EvaluationsRequest.php#L96)


<br />

#### Returns

`object` &#124; `null` — The context, for example `(object) ['ip' => '10.0.0.1']`, or null when none is sent


<br />

### getEvaluations

```php
public function getEvaluations(): OpenFGA\AuthZen\Models\Collections\EvaluationItemsInterface
```

Get the evaluations to run.

Each evaluation sets only what differs from the request, and the results come back in the same order.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/EvaluationsRequest.php#L107)


<br />

#### Returns

[`EvaluationItemsInterface`](API-AuthZen-Models-Collections-EvaluationItemsInterface) — The evaluations


<br />

### getModel

```php
public function getModel(): ?string
```

Get the authorization model the request is pinned to.

The model ID is sent as the `Openfga-Authorization-Model-Id` header.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/EvaluationsRequest.php#L118)


<br />

#### Returns

`string` &#124; `null` — The authorization model ID, or null for the store's latest model


<br />

### getRequest

```php
public function getRequest(Psr\Http\Message\StreamFactoryInterface $streamFactory): OpenFGA\Network\RequestContext
```

Build a request context for HTTP execution.

Transforms the request object into a standardized HTTP request context that can be executed by the OpenFGA HTTP client. This method handles all aspects of request preparation including parameter serialization, URL construction, header configuration, and body stream creation.

The method validates that all required parameters are present and properly formatted, serializes complex objects to JSON, constructs the appropriate API endpoint URL, and creates the necessary HTTP message body streams.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/EvaluationsRequest.php#L131)


<br />

#### Parameters

| Name             | Type                                      | Description                                                                 |
| ---------------- | ----------------------------------------- | --------------------------------------------------------------------------- |
| `$streamFactory` | `Psr\Http\Message\StreamFactoryInterface` | PSR-7 stream factory for creating request body streams from serialized data |


<br />

#### Returns

[`RequestContext`](API-Network-RequestContext) — The prepared request context containing HTTP method, URL, headers, and body ready for execution


<br />

#### Throws

- `JsonException` — If the body cannot be encoded as JSON
- `InvalidArgumentException` — If request parameters are invalid
- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If request validation fails or required parameters are missing


<br />

### getResource

```php
public function getResource(): ?OpenFGA\AuthZen\Models\ResourceInterface
```

Get the resource every evaluation uses unless it sets its own.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/EvaluationsRequest.php#L158)


<br />

#### Returns

[`ResourceInterface`](API-AuthZen-Models-ResourceInterface) &#124; `null` — The default resource, or null when there is none


<br />

### getSemantic

```php
public function getSemantic(): ?OpenFGA\AuthZen\Models\Enums\EvaluationsSemantic
```

Get how the server proceeds after each decision.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/EvaluationsRequest.php#L169)


<br />

#### Returns

[`EvaluationsSemantic`](API-AuthZen-Models-Enums-EvaluationsSemantic) &#124; `null` — The semantic, or null for the server's default of running every evaluation


<br />

### getStore

```php
public function getStore(): string
```

Get the store to query.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/EvaluationsRequest.php#L180)


<br />

#### Returns

`string` — The store ID


<br />

### getSubject

```php
public function getSubject(): ?OpenFGA\AuthZen\Models\SubjectInterface
```

Get the subject every evaluation uses unless it sets its own.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/EvaluationsRequest.php#L191)


<br />

#### Returns

[`SubjectInterface`](API-AuthZen-Models-SubjectInterface) &#124; `null` — The default subject, or null when there is none
