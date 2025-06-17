
Service interface for managing OpenFGA relationship tuples. This service provides business-focused operations for working with relationship tuples, which represent the core relationships in your authorization model. Tuples define who has what relationship to which objects, forming the foundation of your permission system. ## Core Operations The service supports tuple management with enhanced functionality: - Write tuples with validation and duplicate filtering - Read tuples with flexible filtering and pagination - Delete tuples safely with existence checking - Track tuple changes over time for auditing ## Batch Operations For high-throughput scenarios, the service provides: - Batch writes for multiple tuples in a single operation - Transaction support for atomicity guarantees - Automatic chunking to respect API limits - Duplicate filtering to optimize performance ## Usage Example ```php $tupleService = new TupleService($tupleRepository); Write a single tuple $result = $tupleService-&gt;write( $store, &#039;user:anne&#039;, &#039;reader&#039;, &#039;document:budget-2024&#039; ); Read tuples with filters $tuples = $tupleService-&gt;read( $store, user: &#039;user:anne&#039;, relation: &#039;reader&#039; )-&gt;unwrap(); Write multiple tuples $batch = $tupleService-&gt;writeBatch($store, $tupleKeys)-&gt;unwrap(); ```

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`delete()`](#delete)
  - [`deleteBatch()`](#deletebatch)
  - [`exists()`](#exists)
  - [`getStatistics()`](#getstatistics)
  - [`listChanges()`](#listchanges)
  - [`read()`](#read)
  - [`write()`](#write)
  - [`writeBatch()`](#writebatch)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Services`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Services-TupleServiceInterface.php)


<p><br /></p>

## Related Classes

- [TupleService](Services-TupleService) (implementation)


<p><br /></p>

## Methods


<br />

### delete

```php
public function delete(
    StoreInterface|string $store,
    string $user,
    string $relation,
    string $object,
    bool $confirmExists = false,
): FailureInterface|SuccessInterface

```

Delete a single relationship tuple. Removes the specified relationship, with optional existence checking to provide better error messages when the tuple doesn&#039;t exist.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services-TupleServiceInterface.php#L79)


<br />

#### Parameters

| Name             | Type                                                         | Description                                                    |
| ---------------- | ------------------------------------------------------------ | -------------------------------------------------------------- |
| `$store`         | [`StoreInterface`](Models-StoreInterface) &#124; `string` | The store containing the tuple                                 |
| `$user`          | `string`                                                     | The user identifier                                            |
| `$relation`      | `string`                                                     | The relationship type                                          |
| `$object`        | `string`                                                     | The object identifier                                          |
| `$confirmExists` | `bool`                                                       | Whether to check tuple exists before deletion (default: false) |


<br />

#### Returns

[`FailureInterface`](Results-FailureInterface) &#124; [`SuccessInterface`](Results-SuccessInterface) — Success if deleted, or Failure with error details


<br />

### deleteBatch

```php
public function deleteBatch(
    StoreInterface|string $store,
    TupleKeysInterface $tupleKeys,
    bool $transactional = true,
    bool $confirmExists = false,
): FailureInterface|SuccessInterface

```

Delete multiple relationship tuples in a batch operation. Efficiently removes multiple tuples, with automatic chunking and optional existence checking for better error reporting.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services-TupleServiceInterface.php#L99)


<br />

#### Parameters

| Name             | Type                                                             | Description                                                    |
| ---------------- | ---------------------------------------------------------------- | -------------------------------------------------------------- |
| `$store`         | [`StoreInterface`](Models-StoreInterface) &#124; `string`     | The store containing the tuples                                |
| `$tupleKeys`     | [`TupleKeysInterface`](Models/Collections-TupleKeysInterface) | The tuples to delete                                           |
| `$transactional` | `bool`                                                           | Whether to use transactional deletes (default: true)           |
| `$confirmExists` | `bool`                                                           | Whether to check tuples exist before deletion (default: false) |


<br />

#### Returns

[`FailureInterface`](Results-FailureInterface) &#124; [`SuccessInterface`](Results-SuccessInterface) — Success if all deleted, or Failure with error details


<br />

### exists

```php
public function exists(
    StoreInterface|string $store,
    string $user,
    string $relation,
    string $object,
): FailureInterface|SuccessInterface

```

Check if a specific tuple exists in the store. Efficiently verifies tuple existence without retrieving all matching tuples. Useful for validation before operations or conditional logic.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services-TupleServiceInterface.php#L118)


<br />

#### Parameters

| Name        | Type                                                         | Description           |
| ----------- | ------------------------------------------------------------ | --------------------- |
| `$store`    | [`StoreInterface`](Models-StoreInterface) &#124; `string` | The store to check    |
| `$user`     | `string`                                                     | The user identifier   |
| `$relation` | `string`                                                     | The relationship type |
| `$object`   | `string`                                                     | The object identifier |


<br />

#### Returns

[`FailureInterface`](Results-FailureInterface) &#124; [`SuccessInterface`](Results-SuccessInterface) — Success with true/false, or Failure with error details


<br />

### getStatistics

```php
public function getStatistics(StoreInterface|string $store): FailureInterface|SuccessInterface

```

Get statistics about tuples in the store. Provides insights into the tuple distribution and counts by type and relation, useful for monitoring and capacity planning.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services-TupleServiceInterface.php#L134)


<br />

#### Parameters

| Name     | Type                                                         | Description          |
| -------- | ------------------------------------------------------------ | -------------------- |
| `$store` | [`StoreInterface`](Models-StoreInterface) &#124; `string` | The store to analyze |


<br />

#### Returns

[`FailureInterface`](Results-FailureInterface) &#124; [`SuccessInterface`](Results-SuccessInterface) — Success with statistics array, or Failure with error details


<br />

### listChanges

```php
public function listChanges(
    StoreInterface|string $store,
    string|null $type = NULL,
    DateTimeImmutable|null $startTime = NULL,
    string|null $continuationToken = NULL,
    int|null $pageSize = NULL,
): FailureInterface|SuccessInterface

```

List changes to tuples over time for auditing purposes. Retrieves a chronological log of tuple changes (writes and deletes) within the specified time range, useful for compliance and debugging.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services-TupleServiceInterface.php#L151)


<br />

#### Parameters

| Name                 | Type                                                         | Description                                          |
| -------------------- | ------------------------------------------------------------ | ---------------------------------------------------- |
| `$store`             | [`StoreInterface`](Models-StoreInterface) &#124; `string` | The store to list changes from                       |
| `$type`              | `string` &#124; `null`                                       | Filter by object type (optional)                     |
| `$startTime`         | `DateTimeImmutable` &#124; `null`                            | Start time for changes (optional)                    |
| `$continuationToken` | `string` &#124; `null`                                       | Token for pagination (optional)                      |
| `$pageSize`          | `int` &#124; `null`                                          | Maximum number of changes to retrieve (default: 100) |


<br />

#### Returns

[`FailureInterface`](Results-FailureInterface) &#124; [`SuccessInterface`](Results-SuccessInterface) — Success with changes collection, or Failure with error details


<br />

### read

```php
public function read(
    StoreInterface|string $store,
    TupleKeyInterface|null $tupleKey = NULL,
    string|null $continuationToken = NULL,
    int|null $pageSize = NULL,
    Consistency|null $consistency = NULL,
): FailureInterface|SuccessInterface

```

Read relationship tuples with optional filtering. Retrieves tuples matching the specified criteria, with automatic pagination handling for large result sets.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services-TupleServiceInterface.php#L172)


<br />

#### Parameters

| Name                 | Type                                                             | Description                                         |
| -------------------- | ---------------------------------------------------------------- | --------------------------------------------------- |
| `$store`             | [`StoreInterface`](Models-StoreInterface) &#124; `string`     | The store to read from                              |
| `$tupleKey`          | [`TupleKeyInterface`](Models-TupleKeyInterface) &#124; `null` | The tuple key to filter by (optional)               |
| `$continuationToken` | `string` &#124; `null`                                           | Token for pagination (optional)                     |
| `$pageSize`          | `int` &#124; `null`                                              | Maximum number of tuples to retrieve (null for all) |
| `$consistency`       | [`Consistency`](Models/Enums-Consistency) &#124; `null`       | Read consistency level (optional)                   |


<br />

#### Returns

[`FailureInterface`](Results-FailureInterface) &#124; [`SuccessInterface`](Results-SuccessInterface) — Success with tuples collection, or Failure with error details


<br />

### write

```php
public function write(
    StoreInterface|string $store,
    string $user,
    string $relation,
    string $object,
): FailureInterface|SuccessInterface

```

Write a single relationship tuple. Creates a relationship between a user and an object with the specified relation. This is the most common operation for establishing permissions.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services-TupleServiceInterface.php#L192)


<br />

#### Parameters

| Name        | Type                                                         | Description                                                                |
| ----------- | ------------------------------------------------------------ | -------------------------------------------------------------------------- |
| `$store`    | [`StoreInterface`](Models-StoreInterface) &#124; `string` | The store where the tuple will be written                                  |
| `$user`     | `string`                                                     | The user identifier (for example &#039;user:anne&#039;)                    |
| `$relation` | `string`                                                     | The relationship type (for example &#039;reader&#039;, &#039;writer&#039;) |
| `$object`   | `string`                                                     | The object identifier (for example &#039;document:budget-2024&#039;)       |


<br />

#### Returns

[`FailureInterface`](Results-FailureInterface) &#124; [`SuccessInterface`](Results-SuccessInterface) — Success if written, or Failure with error details


<br />

### writeBatch

```php
public function writeBatch(
    StoreInterface|string $store,
    AuthorizationModelInterface|string $model,
    TupleKeysInterface|null $writes = NULL,
    TupleKeysInterface|null $deletes = NULL,
    bool $transactional = true,
    int $maxParallelRequests = 1,
    int $maxTuplesPerChunk = 100,
    int $maxRetries = 0,
    float $retryDelaySeconds = 1.0,
    bool $stopOnFirstError = false,
): FailureInterface|SuccessInterface

```

Write multiple relationship tuples in a batch operation. Efficiently writes multiple tuples, with automatic chunking to respect API limits and optional duplicate filtering for performance optimization.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services-TupleServiceInterface.php#L217)


<br />

#### Parameters

| Name                   | Type                                                                                   | Description                                         |
| ---------------------- | -------------------------------------------------------------------------------------- | --------------------------------------------------- |
| `$store`               | [`StoreInterface`](Models-StoreInterface) &#124; `string`                           | The store where tuples will be written              |
| `$model`               | [`AuthorizationModelInterface`](Models-AuthorizationModelInterface) &#124; `string` | The authorization model to use                      |
| `$writes`              | [`TupleKeysInterface`](Models/Collections-TupleKeysInterface) &#124; `null`         | The tuples to write (optional)                      |
| `$deletes`             | [`TupleKeysInterface`](Models/Collections-TupleKeysInterface) &#124; `null`         | The tuples to delete (optional)                     |
| `$transactional`       | `bool`                                                                                 | Whether to use transactional writes (default: true) |
| `$maxParallelRequests` | `int`                                                                                  | Maximum parallel requests (default: 1)              |
| `$maxTuplesPerChunk`   | `int`                                                                                  | Maximum tuples per chunk (default: 100)             |
| `$maxRetries`          | `int`                                                                                  | Maximum retries (default: 0)                        |
| `$retryDelaySeconds`   | `float`                                                                                | Retry delay in seconds (default: 1.0)               |
| `$stopOnFirstError`    | `bool`                                                                                 | Whether to stop on first error (default: false)     |


<br />

#### Returns

[`FailureInterface`](Results-FailureInterface) &#124; [`SuccessInterface`](Results-SuccessInterface) — Success if all written, or Failure with error details
