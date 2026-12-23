
Interface for expanding relationship graphs in OpenFGA.

This interface defines the contract for requests that expand authorization relationships to show the complete graph of users that have access to a resource through various relationship paths. The expand operation traces all possible authorization paths and returns a tree structure showing how permissions are derived.

Expand operations are particularly useful for:

- Understanding complex authorization chains and inheritance
- Debugging permission issues and unexpected access grants
- Auditing who has access to sensitive resources and why
- Visualizing the authorization graph for administrative purposes
- Analyzing the impact of relationship changes before applying them

The expansion can include direct relationships, inherited permissions, and computed relationships through complex authorization model rules.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [`getConsistency()`](#getconsistency)
  - [`getContextualTuples()`](#getcontextualtuples)
  - [`getModel()`](#getmodel)
  - [`getRequest()`](#getrequest)
  - [`getStore()`](#getstore)
  - [`getTupleKey()`](#gettuplekey)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Requests`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Requests/ExpandRequestInterface.php)


<p><br /></p>

## Implements

- [`RequestInterface`](API-Requests-RequestInterface)


<p><br /></p>

## Related Classes

- [ExpandResponseInterface](API-Responses-ExpandResponseInterface) (response)
- [ExpandRequest](API-Requests-ExpandRequest) (implementation)


<p><br /></p>

## Methods

### getConsistency

```php
public function getConsistency(): Consistency|null
```

Get the read consistency level for the expand operation.

Determines the consistency guarantees for reading authorization data during the expansion. This allows you to balance between read performance and data freshness based on your application's requirements.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/ExpandRequestInterface.php#L46)


<br />

#### Returns

[`Consistency`](API-Models-Enums-Consistency) &#124; `null` — The consistency level for the operation, or null to use the default consistency setting


<br />

### getContextualTuples

```php
public function getContextualTuples(): TupleKeysInterface|null
```

Get additional tuples to consider during the expansion.

Returns a collection of temporary relationship tuples that are added to the authorization data during evaluation. This allows you to test how hypothetical or pending relationship changes would affect the authorization graph without permanently modifying the store.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/ExpandRequestInterface.php#L58)


<br />

#### Returns

[`TupleKeysInterface`](API-Models-Collections-TupleKeysInterface) &#124; `null` — Additional relationship tuples for evaluation, or null if none provided


<br />

### getModel

```php
public function getModel(): string|null
```

Get the authorization model ID to use for the expansion.

Specifies which version of the authorization model should be used when expanding the relationship graph. Using a specific model ID ensures consistent results even when the model is being updated. If not specified, the latest model version will be used.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/ExpandRequestInterface.php#L70)


<br />

#### Returns

`string` &#124; `null` — The authorization model ID for evaluation, or null to use the latest model version


<br />

### getRequest

```php
public function getRequest(StreamFactoryInterface $streamFactory): RequestContext
```

Build a request context for HTTP execution.

Transforms the request object into a standardized HTTP request context that can be executed by the OpenFGA HTTP client. This method handles all aspects of request preparation including parameter serialization, URL construction, header configuration, and body stream creation.

The method validates that all required parameters are present and properly formatted, serializes complex objects to JSON, constructs the appropriate API endpoint URL, and creates the necessary HTTP message body streams.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/RequestInterface.php#L57)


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

- `InvalidArgumentException` — If request parameters are invalid
- `JsonException` — If request serialization fails
- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If request validation fails or required parameters are missing


<br />

### getStore

```php
public function getStore(): string
```

Get the store ID containing the authorization data.

Identifies which OpenFGA store contains the relationship tuples and configuration to use for the expansion. All evaluation will be performed within the context of this specific store.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/ExpandRequestInterface.php#L81)


<br />

#### Returns

`string` — The store ID containing the authorization data


<br />

### getTupleKey

```php
public function getTupleKey(): TupleKeyInterface
```

Get the relationship tuple to expand.

Specifies the starting point for the relationship expansion. This defines the object and relation for which the authorization graph should be expanded. The expansion will show all users and user sets that have the specified relation to the specified object. Only the relation and object are sent, because the API takes no user or condition for an expansion.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/ExpandRequestInterface.php#L94)


<br />

#### Returns

[`TupleKeyInterface`](API-Models-TupleKeyInterface) — The relationship tuple specifying what to expand (object and relation)
