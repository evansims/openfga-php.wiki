
Finds the subjects that may perform an action on a resource, the AuthZEN way. This is AuthZEN&#039;s Subject Search API: give a resource, an action and the type of subject to find, such as every `user` who is a `viewer` of `document` `roadmap`. Results come a page at a time.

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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/SubjectSearchRequestInterface.php)


<p><br /></p>

## Implements

- [`RequestInterface`](API-Requests-RequestInterface)


<p><br /></p>

## Related Classes

- [SubjectSearchResponseInterface](API-AuthZen-Responses-SubjectSearchResponseInterface) (response)
- [SubjectSearchRequest](API-AuthZen-Requests-SubjectSearchRequest) (implementation)


<p><br /></p>

## Methods

### getAction

```php
public function getAction(): ActionInterface

```

Get the action the subjects may perform.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/SubjectSearchRequestInterface.php#L30)


<br />

#### Returns

`ActionInterface` — The action, whose name is a relation in your model, for example `viewer`


<br />

### getContext

```php
public function getContext(): object|null

```

Get the values for conditions in your model.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/SubjectSearchRequestInterface.php#L39)


<br />

#### Returns

`object` &#124; `null` — The context, for example `(object) [&#039;ip&#039; =&gt; &#039;10.0.0.1&#039;]`, or null when none is sent


<br />

### getModel

```php
public function getModel(): string|null

```

Get the authorization model the request is pinned to. The model ID is sent as the `Openfga-Authorization-Model-Id` header.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/SubjectSearchRequestInterface.php#L50)


<br />

#### Returns

`string` &#124; `null` — The authorization model ID, or null for the store&#039;s latest model


<br />

### getPageLimit

```php
public function getPageLimit(): int|null

```

Get the most results the page may hold.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/SubjectSearchRequestInterface.php#L59)


<br />

#### Returns

`int` &#124; `null` — The page limit, or null for the server&#039;s default


<br />

### getPageToken

```php
public function getPageToken(): string|null

```

Get the token of the page to fetch. Pass the next token of the previous page to fetch the page after it.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/SubjectSearchRequestInterface.php#L70)


<br />

#### Returns

`string` &#124; `null` — The page token, or null for the first page


<br />

### getRequest

```php
public function getRequest(StreamFactoryInterface $streamFactory): RequestContext

```

Build a request context for HTTP execution. Transforms the request object into a standardized HTTP request context that can be executed by the OpenFGA HTTP client. This method handles all aspects of request preparation including parameter serialization, URL construction, header configuration, and body stream creation. The method validates that all required parameters are present and properly formatted, serializes complex objects to JSON, constructs the appropriate API endpoint URL, and creates the necessary HTTP message body streams.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/RequestInterface.php#L57)


<br />

#### Parameters

| Name             | Type                     | Description                                                                 |
| ---------------- | ------------------------ | --------------------------------------------------------------------------- |
| `$streamFactory` | `StreamFactoryInterface` | PSR-7 stream factory for creating request body streams from serialized data |


<br />

#### Returns

`RequestContext` — The prepared request context containing HTTP method, URL, headers, and body ready for execution


<br />

### getResource

```php
public function getResource(): ResourceInterface

```

Get the resource the subjects may act on.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/SubjectSearchRequestInterface.php#L79)


<br />

#### Returns

`ResourceInterface` — The resource, for example `document` `roadmap`


<br />

### getStore

```php
public function getStore(): string

```

Get the store to query.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/SubjectSearchRequestInterface.php#L88)


<br />

#### Returns

`string` — The store ID


<br />

### getSubject

```php
public function getSubject(): SubjectFilterInterface

```

Get the type of subject to find.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Requests/SubjectSearchRequestInterface.php#L97)


<br />

#### Returns

`SubjectFilterInterface` — The subject filter, for example the type `user`
