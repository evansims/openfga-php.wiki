
Service interface for authorization operations. This interface defines methods for all authorization operations including permission checks, relationship expansions, and object/user listing. It provides a focused API for authorization decisions separate from store and model management operations.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`batchCheck()`](#batchcheck)
  - [`check()`](#check)
  - [`expand()`](#expand)
  - [`listObjects()`](#listobjects)
  - [`listUsers()`](#listusers)
  - [`streamedListObjects()`](#streamedlistobjects)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Services`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Services/AuthorizationServiceInterface.php)


<p><br /></p>

## Related Classes

- [AuthorizationService](API-Services-AuthorizationService) (implementation)


<p><br /></p>

## Methods

### batchCheck

```php
public function batchCheck(
    StoreInterface|string $store,
    AuthorizationModelInterface|string|null $model,
    BatchCheckItemsInterface $checks,
    Consistency|null $consistency = NULL,
): FailureInterface|SuccessInterface

```

Performs multiple authorization checks in a single batch request. This method allows checking multiple user-object relationships simultaneously for better performance when multiple authorization decisions are needed. Each check in the batch has a correlation ID to map results back to the original requests.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services/AuthorizationServiceInterface.php#L41)


<br />

#### Parameters

| Name           | Type                                                                                                    | Description                                            |
| -------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| `$store`       | [`StoreInterface`](API-Models-StoreInterface) &#124; `string`                                         | The store to check against                             |
| `$model`       | [`AuthorizationModelInterface`](API-Models-AuthorizationModelInterface) &#124; `string` &#124; `null` | The authorization model to use, or null for the        |
| `$checks`      | [`BatchCheckItemsInterface`](API-Models-Collections-BatchCheckItemsInterface)                         | The batch check items with correlation IDs             |
| `$consistency` | [`Consistency`](API-Models-Enums-Consistency) &#124; `null`                                           | Override the default consistency level for every check |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success with BatchCheckResponse, or Failure with error details


<br />

### check

```php
public function check(
    StoreInterface|string $store,
    AuthorizationModelInterface|string|null $model,
    TupleKeyInterface $tupleKey,
    bool|null $trace = NULL,
    object|null $context = NULL,
    TupleKeysInterface|null $contextualTuples = NULL,
    Consistency|null $consistency = NULL,
): FailureInterface|SuccessInterface

```

Checks if a user has a specific relationship with an object. This method verifies whether the specified user has the given relationship (like &#039;reader&#039;, &#039;writer&#039;, or &#039;owner&#039;) with the target object. It&#039;s the core operation for making authorization decisions in your application.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services/AuthorizationServiceInterface.php#L67)


<br />

#### Parameters

| Name                | Type                                                                                                    | Description                                     |
| ------------------- | ------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| `$store`            | [`StoreInterface`](API-Models-StoreInterface) &#124; `string`                                         | The store to check against                      |
| `$model`            | [`AuthorizationModelInterface`](API-Models-AuthorizationModelInterface) &#124; `string` &#124; `null` | The authorization model to use, or null for the |
| `$tupleKey`         | [`TupleKeyInterface`](API-Models-TupleKeyInterface)                                                   | The relationship to check                       |
| `$trace`            | `bool` &#124; `null`                                                                                    | Whether to include a trace in the response      |
| `$context`          | `object` &#124; `null`                                                                                  | Additional context for the check                |
| `$contextualTuples` | [`TupleKeysInterface`](API-Models-Collections-TupleKeysInterface) &#124; `null`                       | Additional tuples for contextual evaluation     |
| `$consistency`      | [`Consistency`](API-Models-Enums-Consistency) &#124; `null`                                           | Override the default consistency level          |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success with CheckResponse, or Failure with error details


<br />

### expand

```php
public function expand(
    StoreInterface|string $store,
    TupleKeyInterface $tupleKey,
    AuthorizationModelInterface|string|null $model = NULL,
    TupleKeysInterface|null $contextualTuples = NULL,
    Consistency|null $consistency = NULL,
): FailureInterface|SuccessInterface

```

Expands a relationship tuple to show all users that have the relationship. This method recursively expands a relationship to reveal all users who have access through direct assignment, group membership, or computed relationships. It&#039;s useful for understanding why a user has a particular permission.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services/AuthorizationServiceInterface.php#L93)


<br />

#### Parameters

| Name                | Type                                                                                                    | Description                                 |
| ------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| `$store`            | [`StoreInterface`](API-Models-StoreInterface) &#124; `string`                                         | The store containing the tuple              |
| `$tupleKey`         | [`TupleKeyInterface`](API-Models-TupleKeyInterface)                                                   | The tuple to expand                         |
| `$model`            | [`AuthorizationModelInterface`](API-Models-AuthorizationModelInterface) &#124; `string` &#124; `null` | The authorization model to use              |
| `$contextualTuples` | [`TupleKeysInterface`](API-Models-Collections-TupleKeysInterface) &#124; `null`                       | Additional tuples for contextual evaluation |
| `$consistency`      | [`Consistency`](API-Models-Enums-Consistency) &#124; `null`                                           | Override the default consistency level      |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success with ExpandResponse, or Failure with error details


<br />

### listObjects

```php
public function listObjects(
    StoreInterface|string $store,
    AuthorizationModelInterface|string|null $model,
    string $type,
    string $relation,
    string $user,
    object|null $context = NULL,
    TupleKeysInterface|null $contextualTuples = NULL,
    Consistency|null $consistency = NULL,
): FailureInterface|SuccessInterface

```

Lists objects that have a specific relationship with a user. This method finds all objects of a given type that the specified user has a particular relationship with. It&#039;s useful for building filtered lists based on user permissions (for example &quot;show all documents the user can read&quot;).

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services/AuthorizationServiceInterface.php#L121)


<br />

#### Parameters

| Name                | Type                                                                                                    | Description                                     |
| ------------------- | ------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| `$store`            | [`StoreInterface`](API-Models-StoreInterface) &#124; `string`                                         | The store to query                              |
| `$model`            | [`AuthorizationModelInterface`](API-Models-AuthorizationModelInterface) &#124; `string` &#124; `null` | The authorization model to use, or null for the |
| `$type`             | `string`                                                                                                | The type of objects to list                     |
| `$relation`         | `string`                                                                                                | The relationship to check                       |
| `$user`             | `string`                                                                                                | The user to check relationships for             |
| `$context`          | `object` &#124; `null`                                                                                  | Additional context for evaluation               |
| `$contextualTuples` | [`TupleKeysInterface`](API-Models-Collections-TupleKeysInterface) &#124; `null`                       | Additional tuples for contextual evaluation     |
| `$consistency`      | [`Consistency`](API-Models-Enums-Consistency) &#124; `null`                                           | Override the default consistency level          |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success with ListObjectsResponse, or Failure with error details


<br />

### listUsers

```php
public function listUsers(
    StoreInterface|string $store,
    AuthorizationModelInterface|string|null $model,
    string $object,
    string $relation,
    UserTypeFiltersInterface $userFilters,
    object|null $context = NULL,
    TupleKeysInterface|null $contextualTuples = NULL,
    Consistency|null $consistency = NULL,
): FailureInterface|SuccessInterface

```

Lists users that have a specific relationship with an object. This method finds all users (and optionally groups) that have a particular relationship with a specific object. It&#039;s useful for auditing access or building user interfaces that show who has permissions.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services/AuthorizationServiceInterface.php#L152)


<br />

#### Parameters

| Name                | Type                                                                                                    | Description                                     |
| ------------------- | ------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| `$store`            | [`StoreInterface`](API-Models-StoreInterface) &#124; `string`                                         | The store to query                              |
| `$model`            | [`AuthorizationModelInterface`](API-Models-AuthorizationModelInterface) &#124; `string` &#124; `null` | The authorization model to use, or null for the |
| `$object`           | `string`                                                                                                | The object to check relationships for           |
| `$relation`         | `string`                                                                                                | The relationship to check                       |
| `$userFilters`      | [`UserTypeFiltersInterface`](API-Models-Collections-UserTypeFiltersInterface)                         | Filters for user types to include               |
| `$context`          | `object` &#124; `null`                                                                                  | Additional context for evaluation               |
| `$contextualTuples` | [`TupleKeysInterface`](API-Models-Collections-TupleKeysInterface) &#124; `null`                       | Additional tuples for contextual evaluation     |
| `$consistency`      | [`Consistency`](API-Models-Enums-Consistency) &#124; `null`                                           | Override the default consistency level          |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success with ListUsersResponse, or Failure with error details


<br />

### streamedListObjects

```php
public function streamedListObjects(
    StoreInterface|string $store,
    AuthorizationModelInterface|string|null $model,
    string $type,
    string $relation,
    string $user,
    object|null $context = NULL,
    TupleKeysInterface|null $contextualTuples = NULL,
    Consistency|null $consistency = NULL,
): FailureInterface|SuccessInterface

```

Lists objects that a user has a specific relationship with using streaming. This method finds all objects of a given type where the specified user has the requested relationship, returning results as a stream for efficient processing of large datasets. The streaming approach is memory-efficient for large result sets.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services/AuthorizationServiceInterface.php#L183)


<br />

#### Parameters

| Name                | Type                                                                                                    | Description                                     |
| ------------------- | ------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| `$store`            | [`StoreInterface`](API-Models-StoreInterface) &#124; `string`                                         | The store to query                              |
| `$model`            | [`AuthorizationModelInterface`](API-Models-AuthorizationModelInterface) &#124; `string` &#124; `null` | The authorization model to use, or null for the |
| `$type`             | `string`                                                                                                | The object type to filter by                    |
| `$relation`         | `string`                                                                                                | The relationship to check                       |
| `$user`             | `string`                                                                                                | The user to check relationships for             |
| `$context`          | `object` &#124; `null`                                                                                  | Additional context for evaluation               |
| `$contextualTuples` | [`TupleKeysInterface`](API-Models-Collections-TupleKeysInterface) &#124; `null`                       | Additional tuples for contextual evaluation     |
| `$consistency`      | [`Consistency`](API-Models-Enums-Consistency) &#124; `null`                                           | Override the default consistency level          |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success with Generator&lt;StreamedListObjectsResponse&gt;, or Failure with error details
