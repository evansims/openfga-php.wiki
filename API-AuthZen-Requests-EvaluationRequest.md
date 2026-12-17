
Request for an AuthZEN access evaluation: may this subject perform this action on this resource? The request is sent to `POST /stores/{store_id}/access/v1/evaluation`. A model ID, when given, is sent as the `Openfga-Authorization-Model-Id` header.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`getAction()`](#getaction)
  - [`getContext()`](#getcontext)
  - [`getModel()`](#getmodel)
  - [`getRequest()`](#getrequest)
  - [`getResource()`](#getresource)
  - [`getStore()`](#getstore)
  - [`getSubject()`](#getsubject)

</details>


<p><br /></p>

## Namespace

`OpenFGA\AuthZen\Requests`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/EvaluationRequest.php)


<p><br /></p>

## Implements

- [`EvaluationRequestInterface`](API-AuthZen-Requests-EvaluationRequestInterface)
- [`RequestInterface`](API-Requests-RequestInterface)


<p><br /></p>

## Related Classes

- [EvaluationResponse](API-AuthZen-Responses-EvaluationResponse) (response)
- [EvaluationRequestInterface](API-AuthZen-Requests-EvaluationRequestInterface) (interface)


<p><br /></p>

## Methods

### getAction

```php
public function getAction(): OpenFGA\AuthZen\Models\ActionInterface

```

Get the action the subject wants to perform.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/EvaluationRequest.php#L75)


<br />

#### Returns

[`ActionInterface`](API-AuthZen-Models-ActionInterface) — The action, whose name is a relation in your model, for example `viewer`


<br />

### getContext

```php
public function getContext(): ?object

```

Get the values for conditions in your model.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/EvaluationRequest.php#L86)


<br />

#### Returns

`object` &#124; `null` — The context, for example `(object) [&#039;ip&#039; =&gt; &#039;10.0.0.1&#039;]`, or null when none is sent


<br />

### getModel

```php
public function getModel(): ?string

```

Get the authorization model the evaluation is pinned to. The model ID is sent as the `Openfga-Authorization-Model-Id` header.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/EvaluationRequest.php#L97)


<br />

#### Returns

`string` &#124; `null` — The authorization model ID, or null for the store&#039;s latest model


<br />

### getRequest

```php
public function getRequest(Psr\Http\Message\StreamFactoryInterface $streamFactory): OpenFGA\Network\RequestContext

```

Build a request context for HTTP execution. Transforms the request object into a standardized HTTP request context that can be executed by the OpenFGA HTTP client. This method handles all aspects of request preparation including parameter serialization, URL construction, header configuration, and body stream creation. The method validates that all required parameters are present and properly formatted, serializes complex objects to JSON, constructs the appropriate API endpoint URL, and creates the necessary HTTP message body streams.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/EvaluationRequest.php#L110)


<br />

#### Parameters

| Name             | Type                     | Description                                                                 |
| ---------------- | ------------------------ | --------------------------------------------------------------------------- |
| `$streamFactory` | `StreamFactoryInterface` | PSR-7 stream factory for creating request body streams from serialized data |


<br />

#### Returns

[`RequestContext`](API-Network-RequestContext) — The prepared request context containing HTTP method, URL, headers, and body ready for execution


<br />

### getResource

```php
public function getResource(): OpenFGA\AuthZen\Models\ResourceInterface

```

Get the resource the subject wants to act on.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/EvaluationRequest.php#L135)


<br />

#### Returns

[`ResourceInterface`](API-AuthZen-Models-ResourceInterface) — The resource, for example `document` `roadmap`


<br />

### getStore

```php
public function getStore(): string

```

Get the store to evaluate in.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/EvaluationRequest.php#L146)


<br />

#### Returns

`string` — The store ID


<br />

### getSubject

```php
public function getSubject(): OpenFGA\AuthZen\Models\SubjectInterface

```

Get the subject asking for access.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/EvaluationRequest.php#L157)


<br />

#### Returns

[`SubjectInterface`](API-AuthZen-Models-SubjectInterface) — The subject, for example `user` `anne`
