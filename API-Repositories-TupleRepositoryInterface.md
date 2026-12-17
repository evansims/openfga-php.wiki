
Repository contract for relationship tuple operations. This interface defines the contract for managing relationship tuples within an OpenFGA store. Tuples represent relationships between users and objects (for example &quot;user:anne is reader of document:budget&quot;), forming the core data that drives authorization decisions. The repository supports both transactional and non-transactional operations for different scale and consistency requirements. All methods return Result objects following the Result pattern, allowing for consistent error handling without exceptions.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Methods](#methods)

- [`delete()`](#delete)
  - [`listChanges()`](#listchanges)
  - [`read()`](#read)
  - [`write()`](#write)
  - [`writeAndDelete()`](#writeanddelete)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Repositories`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Repositories/TupleRepositoryInterface.php)


<p><br /></p>

## Methods

### delete

```php
public function delete(
    StoreInterface $store,
    AuthorizationModelInterface|null $model,
    TupleKeysInterface $tuples,
    bool $transactional = true,
    array<string, mixed> $options = [],
    OnMissingDeletes|null $onMissingDeletes = NULL,
): FailureInterface|SuccessInterface

```

Delete relationship tuples from the store. Removes existing relationship tuples from the store. Like write operations, supports both transactional and non-transactional modes with the same constraints and options.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Repositories/TupleRepositoryInterface.php#L47)


<br />

#### Parameters

| Name                | Type                                                                                    | Description                                          |
| ------------------- | --------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| `$store`            | [`StoreInterface`](API-Models-StoreInterface)                                         | The store containing the tuples                      |
| `$model`            | [`AuthorizationModelInterface`](API-Models-AuthorizationModelInterface) &#124; `null` | The authorization model to validate against, or null |
| `$tuples`           | [`TupleKeysInterface`](API-Models-Collections-TupleKeysInterface)                     | The tuples to delete                                 |
| `$transactional`    | `bool`                                                                                  | Whether to use transactional mode (default: true)    |
| `$options`          | `array`&lt;`string`, `mixed`&gt;                                                        |                                                      |
| `$onMissingDeletes` | [`OnMissingDeletes`](API-Models-Enums-OnMissingDeletes) &#124; `null`                 | How the server treats a tuple that does not exist;   |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success with WriteTuplesResponse containing operation results, or Failure with error details


<br />

### listChanges

```php
public function listChanges(
    StoreInterface $store,
    string|null $type = NULL,
    DateTimeImmutable|null $startTime = NULL,
    string|null $continuationToken = NULL,
    int|null $pageSize = NULL,
): FailureInterface|SuccessInterface

```

List changes to relationship tuples over time. Retrieves a chronological log of tuple changes (writes and deletes) within the store. Useful for auditing, synchronization, or understanding how relationships evolved. Results can be filtered by object type and time range.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Repositories/TupleRepositoryInterface.php#L72)


<br />

#### Parameters

| Name                 | Type                                            | Description                                              |
| -------------------- | ----------------------------------------------- | -------------------------------------------------------- |
| `$store`             | [`StoreInterface`](API-Models-StoreInterface) | The store to query                                       |
| `$type`              | `string` &#124; `null`                          | Filter by object type (for example &quot;document&quot;) |
| `$startTime`         | `DateTimeImmutable` &#124; `null`               | Filter changes after this time                           |
| `$continuationToken` | `string` &#124; `null`                          | Token from previous response for pagination              |
| `$pageSize`          | `int` &#124; `null`                             | Maximum number of changes to return                      |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success with ListTupleChangesResponse containing change history, or Failure with error details


<br />

### read

```php
public function read(
    StoreInterface $store,
    TupleKeyInterface $filter,
    string|null $continuationToken = NULL,
    int|null $pageSize = NULL,
    Consistency|null $consistency = NULL,
): FailureInterface|SuccessInterface

```

Read relationship tuples from the store. Retrieves tuples matching the specified filter criteria. The filter uses partial matching - you can specify any combination of user, relation, and object to narrow results. Results are paginated for efficient retrieval of large datasets.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Repositories/TupleRepositoryInterface.php#L96)


<br />

#### Parameters

| Name                 | Type                                                          | Description                                 |
| -------------------- | ------------------------------------------------------------- | ------------------------------------------- |
| `$store`             | [`StoreInterface`](API-Models-StoreInterface)               | The store containing the tuples             |
| `$filter`            | [`TupleKeyInterface`](API-Models-TupleKeyInterface)         | Filter criteria for tuple matching          |
| `$continuationToken` | `string` &#124; `null`                                        | Token from previous response for pagination |
| `$pageSize`          | `int` &#124; `null`                                           | Maximum number of tuples to return (1-100)  |
| `$consistency`       | [`Consistency`](API-Models-Enums-Consistency) &#124; `null` | Override the default consistency level      |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success with ReadTuplesResponse containing matching tuples, or Failure with error details


<br />

### write

```php
public function write(
    StoreInterface $store,
    AuthorizationModelInterface|null $model,
    TupleKeysInterface $tuples,
    bool $transactional = true,
    array<string, mixed> $options = [],
    OnDuplicateWrites|null $onDuplicateWrites = NULL,
): FailureInterface|SuccessInterface

```

Write relationship tuples to the store. Creates new relationship tuples in the store. Supports both transactional mode (all-or-nothing, limited to 100 tuples) and non-transactional mode for larger batches with configurable parallelism and retry behavior.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Repositories/TupleRepositoryInterface.php#L134)


<br />

#### Parameters

| Name                 | Type                                                                                    | Description                                          |
| -------------------- | --------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| `$store`             | [`StoreInterface`](API-Models-StoreInterface)                                         | The store to write tuples to                         |
| `$model`             | [`AuthorizationModelInterface`](API-Models-AuthorizationModelInterface) &#124; `null` | The authorization model to validate against, or null |
| `$tuples`            | [`TupleKeysInterface`](API-Models-Collections-TupleKeysInterface)                     | The tuples to write                                  |
| `$transactional`     | `bool`                                                                                  | Whether to use transactional mode (default: true)    |
| `$options`           | `array`&lt;`string`, `mixed`&gt;                                                        |                                                      |
| `$onDuplicateWrites` | [`OnDuplicateWrites`](API-Models-Enums-OnDuplicateWrites) &#124; `null`               | How the server treats a tuple already stored; null   |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success with WriteTuplesResponse containing operation results, or Failure with error details


<br />

### writeAndDelete

```php
public function writeAndDelete(
    StoreInterface $store,
    AuthorizationModelInterface|null $model,
    TupleKeysInterface|null $writes = NULL,
    TupleKeysInterface|null $deletes = NULL,
    bool $transactional = true,
    array<string, mixed> $options = [],
    OnDuplicateWrites|null $onDuplicateWrites = NULL,
    OnMissingDeletes|null $onMissingDeletes = NULL,
): FailureInterface|SuccessInterface

```

Write and delete relationship tuples in a single operation. Combines write and delete operations for efficiency, especially useful when you need to atomically replace relationships. In transactional mode, all operations succeed or fail together. In non-transactional mode, operations are batched for optimal performance.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Repositories/TupleRepositoryInterface.php#L167)


<br />

#### Parameters

| Name                 | Type                                                                                    | Description                                          |
| -------------------- | --------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| `$store`             | [`StoreInterface`](API-Models-StoreInterface)                                         | The store to operate on                              |
| `$model`             | [`AuthorizationModelInterface`](API-Models-AuthorizationModelInterface) &#124; `null` | The authorization model to validate against, or null |
| `$writes`            | [`TupleKeysInterface`](API-Models-Collections-TupleKeysInterface) &#124; `null`       | Tuples to write (optional)                           |
| `$deletes`           | [`TupleKeysInterface`](API-Models-Collections-TupleKeysInterface) &#124; `null`       | Tuples to delete (optional)                          |
| `$transactional`     | `bool`                                                                                  | Whether to use transactional mode (default: true)    |
| `$options`           | `array`&lt;`string`, `mixed`&gt;                                                        |                                                      |
| `$onDuplicateWrites` | [`OnDuplicateWrites`](API-Models-Enums-OnDuplicateWrites) &#124; `null`               | How the server treats a write of a tuple already     |
| `$onMissingDeletes`  | [`OnMissingDeletes`](API-Models-Enums-OnMissingDeletes) &#124; `null`                 | How the server treats a delete of a tuple that       |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success with WriteTuplesResponse containing operation results, or Failure with error details
