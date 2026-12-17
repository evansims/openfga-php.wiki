
Request for an AuthZEN subject search: which subjects of a type may perform this action on this resource? The request is sent to `POST /stores/{store_id}/access/v1/search/subject`. A page token or limit, when given, is sent as `page`; a model ID, when given, as the `Openfga-Authorization-Model-Id` header. The SDK fetches one page per request: pass the next token of a page to fetch the page after it.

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
  - [`getPageLimit()`](#getpagelimit)
  - [`getPageToken()`](#getpagetoken)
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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/SubjectSearchRequest.php)


<p><br /></p>

## Implements

- [`SubjectSearchRequestInterface`](API-AuthZen-Requests-SubjectSearchRequestInterface)
- [`RequestInterface`](API-Requests-RequestInterface)


<p><br /></p>

## Related Classes

- [SubjectSearchResponse](API-AuthZen-Responses-SubjectSearchResponse) (response)
- [SubjectSearchRequestInterface](API-AuthZen-Requests-SubjectSearchRequestInterface) (interface)


<p><br /></p>

## Methods

### getAction

```php
public function getAction(): OpenFGA\AuthZen\Models\ActionInterface

```

Get the action the subjects may perform.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/SubjectSearchRequest.php#L84)


<br />

#### Returns

[`ActionInterface`](API-AuthZen-Models-ActionInterface) — The action, whose name is a relation in your model, for example `viewer`


<br />

### getContext

```php
public function getContext(): ?object

```

Get the values for conditions in your model.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/SubjectSearchRequest.php#L95)


<br />

#### Returns

`object` &#124; `null` — The context, for example `(object) [&#039;ip&#039; =&gt; &#039;10.0.0.1&#039;]`, or null when none is sent


<br />

### getModel

```php
public function getModel(): ?string

```

Get the authorization model the request is pinned to. The model ID is sent as the `Openfga-Authorization-Model-Id` header.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/SubjectSearchRequest.php#L106)


<br />

#### Returns

`string` &#124; `null` — The authorization model ID, or null for the store&#039;s latest model


<br />

### getPageLimit

```php
public function getPageLimit(): ?int

```

Get the most results the page may hold.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/SubjectSearchRequest.php#L117)


<br />

#### Returns

`int` &#124; `null` — The page limit, or null for the server&#039;s default


<br />

### getPageToken

```php
public function getPageToken(): ?string

```

Get the token of the page to fetch. Pass the next token of the previous page to fetch the page after it.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/SubjectSearchRequest.php#L128)


<br />

#### Returns

`string` &#124; `null` — The page token, or null for the first page


<br />

### getRequest

```php
public function getRequest(Psr\Http\Message\StreamFactoryInterface $streamFactory): OpenFGA\Network\RequestContext

```

Build a request context for HTTP execution. Transforms the request object into a standardized HTTP request context that can be executed by the OpenFGA HTTP client. This method handles all aspects of request preparation including parameter serialization, URL construction, header configuration, and body stream creation. The method validates that all required parameters are present and properly formatted, serializes complex objects to JSON, constructs the appropriate API endpoint URL, and creates the necessary HTTP message body streams.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/SubjectSearchRequest.php#L141)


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

Get the resource the subjects may act on.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/SubjectSearchRequest.php#L167)


<br />

#### Returns

[`ResourceInterface`](API-AuthZen-Models-ResourceInterface) — The resource, for example `document` `roadmap`


<br />

### getStore

```php
public function getStore(): string

```

Get the store to query.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/SubjectSearchRequest.php#L178)


<br />

#### Returns

`string` — The store ID


<br />

### getSubject

```php
public function getSubject(): OpenFGA\AuthZen\Models\SubjectFilterInterface

```

Get the type of subject to find.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/SubjectSearchRequest.php#L189)


<br />

#### Returns

[`SubjectFilterInterface`](API-AuthZen-Models-SubjectFilterInterface) — The subject filter, for example the type `user`
