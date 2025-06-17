
Interface for authorization check request specifications. This interface defines the contract for creating authorization check requests that determine whether a user has a specific relationship with an object. It&#039;s the core interface for implementing permission verification in applications.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`getAuthorizationModel()`](#getauthorizationmodel)
  - [`getConsistency()`](#getconsistency)
  - [`getContext()`](#getcontext)
  - [`getContextualTuples()`](#getcontextualtuples)
  - [`getRequest()`](#getrequest)
  - [`getStore()`](#getstore)
  - [`getTrace()`](#gettrace)
  - [`getTupleKey()`](#gettuplekey)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Requests`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Requests-CheckRequestInterface.php)


<p><br /></p>

## Implements

- [`RequestInterface`](RequestInterface)


<p><br /></p>

## Related Classes

- [CheckResponseInterface](Responses-CheckResponseInterface) (response)
- [CheckRequest](Requests-CheckRequest) (implementation)


<p><br /></p>

## Methods


<br />

### getAuthorizationModel

```php
public function getAuthorizationModel(): string

```

Get the authorization model ID to use for the check. This specifies which version of the authorization model should be used when evaluating the permission check. Using a specific model ID ensures consistent results.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-CheckRequestInterface.php#L30)


<br />

#### Returns

`string` — The authorization model ID for permission evaluation


<br />

### getConsistency

```php
public function getConsistency(): Consistency|null

```

Get the consistency level for the check operation. This determines the read consistency requirement for the check operation, allowing you to balance between read performance and data consistency based on your application&#039;s needs.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-CheckRequestInterface.php#L40)


<br />

#### Returns

[`Consistency`](Models/Enums-Consistency) &#124; `null` — The consistency level, or null to use the default consistency setting


<br />

### getContext

```php
public function getContext(): object|null

```

Get additional context data for conditional evaluation. This provides contextual information that can be used in conditional expressions within the authorization model, enabling dynamic permission evaluation based on runtime data.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-CheckRequestInterface.php#L50)


<br />

#### Returns

`object` &#124; `null` — The context object containing additional data for evaluation, or null if no context is provided


<br />

### getContextualTuples

```php
public function getContextualTuples(): TupleKeysInterface|null

```

Get additional tuples to consider during the check. These contextual tuples are temporarily added to the authorization data during evaluation, allowing you to test permission scenarios with hypothetical or pending relationship changes.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-CheckRequestInterface.php#L60)


<br />

#### Returns

[`TupleKeysInterface`](Models/Collections-TupleKeysInterface) &#124; `null` — Additional relationship tuples for evaluation, or null if none provided


<br />

### getRequest

```php
public function getRequest(StreamFactoryInterface $streamFactory): RequestContext

```

Build a request context for HTTP execution. Transforms the request object into a standardized HTTP request context that can be executed by the OpenFGA HTTP client. This method handles all aspects of request preparation including parameter serialization, URL construction, header configuration, and body stream creation. The method validates that all required parameters are present and properly formatted, serializes complex objects to JSON, constructs the appropriate API endpoint URL, and creates the necessary HTTP message body streams.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-RequestInterface.php#L57)


<br />

#### Parameters

| Name             | Type                     | Description                                                                 |
| ---------------- | ------------------------ | --------------------------------------------------------------------------- |
| `$streamFactory` | `StreamFactoryInterface` | PSR-7 stream factory for creating request body streams from serialized data |


<br />

#### Returns

`RequestContext` — The prepared request context containing HTTP method, URL, headers, and body ready for execution


<br />

### getStore

```php
public function getStore(): string

```

Get the store ID containing the authorization data. This identifies which OpenFGA store contains the relationship tuples and configuration to use for the permission check.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-CheckRequestInterface.php#L70)


<br />

#### Returns

`string` — The store ID containing the authorization data


<br />

### getTrace

```php
public function getTrace(): bool|null

```

Get whether to include evaluation trace in the response. When enabled, the response will include detailed information about how the permission decision was reached, which is useful for debugging authorization logic.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-CheckRequestInterface.php#L80)


<br />

#### Returns

`bool` &#124; `null` — Whether to include trace information, or null to use the default setting


<br />

### getTupleKey

```php
public function getTupleKey(): TupleKeyInterface

```

Get the relationship tuple to check for permission. This defines the specific relationship (user, object, relation) to evaluate for authorization. For example, checking if &quot;user:alice&quot; has &quot;can_view&quot; permission on &quot;document:readme.&quot;

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests-CheckRequestInterface.php#L90)


<br />

#### Returns

[`TupleKeyInterface`](Models-TupleKeyInterface) — The relationship tuple specifying what permission to check
