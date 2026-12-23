
Request for listing objects that a user has a specific relationship with.

This request finds all objects of a given type where the specified user has the requested relationship. It's useful for building resource lists, dashboards, or any interface that shows what a user can access.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`getConsistency()`](#getconsistency)
  - [`getContext()`](#getcontext)
  - [`getContextualTuples()`](#getcontextualtuples)
  - [`getModel()`](#getmodel)
  - [`getRelation()`](#getrelation)
  - [`getRequest()`](#getrequest)
  - [`getStore()`](#getstore)
  - [`getType()`](#gettype)
  - [`getUser()`](#getuser)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Requests`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Requests/ListObjectsRequest.php)


<p><br /></p>

## Implements

- [`ListObjectsRequestInterface`](API-Requests-ListObjectsRequestInterface)
- [`RequestInterface`](API-Requests-RequestInterface)


<p><br /></p>

## Related Classes

- [ListObjectsResponse](API-Responses-ListObjectsResponse) (response)
- [ListObjectsRequestInterface](API-Requests-ListObjectsRequestInterface) (interface)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(
    string $store,
    string $type,
    string $relation,
    string $user,
    ?string $model = null,
    ?object $context = null,
    ?OpenFGA\Models\Collections\TupleKeysInterface $contextualTuples = null,
    ?OpenFGA\Models\Enums\Consistency $consistency = null,
)
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/ListObjectsRequest.php#L50)


<br />

#### Parameters

| Name                | Type                                                                              | Description                        |
| ------------------- | --------------------------------------------------------------------------------- | ---------------------------------- |
| `$store`            | `string`                                                                          | The store ID                       |
| `$type`             | `string`                                                                          | The object type                    |
| `$relation`         | `string`                                                                          | The relation                       |
| `$user`             | `string`                                                                          | The user                           |
| `$model`            | `string` &#124; `null`                                                            | Authorization model ID (optional)  |
| `$context`          | `object` &#124; `null`                                                            | Context object (optional)          |
| `$contextualTuples` | [`TupleKeysInterface`](API-Models-Collections-TupleKeysInterface) &#124; `null` | Contextual tuples (optional)       |
| `$consistency`      | [`Consistency`](API-Models-Enums-Consistency) &#124; `null`                     | Consistency requirement (optional) |


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the store ID, type, relation, user, or model ID (when provided) is empty, or the store ID is "." or ".."
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails


<br />

### getConsistency

```php
public function getConsistency(): ?OpenFGA\Models\Enums\Consistency
```

Get the read consistency level for the list operation.

Determines the consistency guarantees for reading authorization data during the list operation. This allows you to balance between read performance and data freshness based on your application's requirements.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/ListObjectsRequest.php#L87)


<br />

#### Returns

[`Consistency`](API-Models-Enums-Consistency) &#124; `null` — The consistency level for the operation, or null to use the default consistency setting


<br />

### getContext

```php
public function getContext(): ?object
```

Get additional context data for conditional evaluation.

Provides contextual information that can be used in conditional expressions within the authorization model. This enables dynamic permission evaluation based on runtime data such as time-based access, location restrictions, or resource attributes.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/ListObjectsRequest.php#L96)


<br />

#### Returns

`object` &#124; `null` — The context object containing additional data for evaluation, or null if no context is provided


<br />

### getContextualTuples

```php
public function getContextualTuples(): ?OpenFGA\Models\Collections\TupleKeysInterface
```

Get additional tuples to consider during the list operation.

Returns a collection of temporary relationship tuples that are added to the authorization data during evaluation. This allows you to test access scenarios with hypothetical or pending relationship changes without permanently modifying the store.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/ListObjectsRequest.php#L105)


<br />

#### Returns

[`TupleKeysInterface`](API-Models-Collections-TupleKeysInterface) &#124; `null` — Additional relationship tuples for evaluation, or null if none provided


<br />

### getModel

```php
public function getModel(): ?string
```

Get the authorization model ID to use for the list operation.

Specifies which version of the authorization model should be used when evaluating object access. Using a specific model ID ensures consistent results even when the model is being updated. If not specified, the latest model version will be used.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/ListObjectsRequest.php#L114)


<br />

#### Returns

`string` &#124; `null` — The authorization model ID for evaluation, or null to use the latest model version


<br />

### getRelation

```php
public function getRelation(): string
```

Get the relation to check for object access.

Specifies the relationship type to evaluate when determining object access. For example, "can_view," "can_edit," or "owner." This defines what type of permission or relationship is being queried.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/ListObjectsRequest.php#L123)


<br />

#### Returns

`string` — The relation name to check for object access


<br />

### getRequest

```php
public function getRequest(Psr\Http\Message\StreamFactoryInterface $streamFactory): OpenFGA\Network\RequestContext
```

Build a request context for HTTP execution.

Transforms the request object into a standardized HTTP request context that can be executed by the OpenFGA HTTP client. This method handles all aspects of request preparation including parameter serialization, URL construction, header configuration, and body stream creation.

The method validates that all required parameters are present and properly formatted, serializes complex objects to JSON, constructs the appropriate API endpoint URL, and creates the necessary HTTP message body streams.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/ListObjectsRequest.php#L134)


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

- `JsonException` — If request serialization fails
- `InvalidArgumentException` — If request parameters are invalid
- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If request validation fails or required parameters are missing


<br />

### getStore

```php
public function getStore(): string
```

Get the store ID containing the authorization data.

Identifies which OpenFGA store contains the relationship tuples and configuration to use for the list operation. All evaluation will be performed within the context of this specific store.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/ListObjectsRequest.php#L162)


<br />

#### Returns

`string` — The store ID containing the authorization data


<br />

### getType

```php
public function getType(): string
```

Get the object type to filter results by.

Specifies the type of objects to include in the results. Only objects of this type will be considered when determining what the user can access. For example, "document," "folder," or "repository."

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/ListObjectsRequest.php#L171)


<br />

#### Returns

`string` — The object type to filter results by


<br />

### getUser

```php
public function getUser(): string
```

Get the user to check object access for.

Identifies the user for whom object access is being evaluated. This can be a direct user identifier or a userset expression. The operation will return all objects of the specified type that this user can access through the specified relation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/ListObjectsRequest.php#L180)


<br />

#### Returns

`string` — The user identifier or userset to check object access for
