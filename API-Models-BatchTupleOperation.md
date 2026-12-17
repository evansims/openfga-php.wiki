
Represents a batch tuple operation containing both writes and deletes. This model organizes tuple operations for batch processing, allowing you to specify both tuples to write and tuples to delete in a single operation. The batch processor will automatically chunk these operations to respect API limits while maintaining the grouping of related changes.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Constants](#constants)
- [Methods](#methods)

- [`chunk()`](#chunk)
  - [`getDeletes()`](#getdeletes)
  - [`getTotalOperations()`](#gettotaloperations)
  - [`getWrites()`](#getwrites)
  - [`isEmpty()`](#isempty)
  - [`jsonSerialize()`](#jsonserialize)
  - [`requiresChunking()`](#requireschunking)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Models`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleOperation.php)


<p><br /></p>

## Implements

- [`BatchTupleOperationInterface`](API-Models-BatchTupleOperationInterface)
- `JsonSerializable`
- [`ModelInterface`](API-Models-ModelInterface)


<p><br /></p>

## Related Classes

- [BatchTupleOperationInterface](API-Models-BatchTupleOperationInterface) (interface)


<p><br /></p>

## Constants

| Name                     | Value                 | Description                                       |
| ------------------------ | --------------------- | ------------------------------------------------- |
| `MAX_TUPLES_PER_REQUEST` | `100`                 | Maximum number of tuples allowed per API request. |
| `OPENAPI_MODEL`          | `BatchTupleOperation` |                                                   |


<p><br /></p>

## Methods

### chunk

```php
public function chunk(int $chunkSize = 100): array

```

Split this operation into smaller chunks that respect API limits. If the operation doesn&#039;t require chunking, returns an array containing only this operation. Otherwise, splits the writes and deletes across multiple operations to stay within the specified chunk size.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleOperation.php#L71)


<br />

#### Parameters

| Name         | Type  | Description                                   |
| ------------ | ----- | --------------------------------------------- |
| `$chunkSize` | `int` | Maximum tuples per chunk (default: API limit) |


<br />

#### Returns

`array` — Array of operations, each within the chunk size


<br />

### getDeletes

```php
public function getDeletes(): ?OpenFGA\Models\Collections\TupleKeysInterface

```

Get the tuples to delete in this operation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleOperation.php#L132)


<br />

#### Returns

[`TupleKeysInterface`](API-Models-Collections-TupleKeysInterface) &#124; `null` — Collection of tuples to delete, or null if none


<br />

### getTotalOperations

```php
public function getTotalOperations(): int

```

Get the total number of operations (writes + deletes).

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleOperation.php#L141)


<br />

#### Returns

`int` — Total count of tuples to be processed


<br />

### getWrites

```php
public function getWrites(): ?OpenFGA\Models\Collections\TupleKeysInterface

```

Get the tuples to write in this operation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleOperation.php#L153)


<br />

#### Returns

[`TupleKeysInterface`](API-Models-Collections-TupleKeysInterface) &#124; `null` — Collection of tuples to write, or null if none


<br />

### isEmpty

```php
public function isEmpty(): bool

```

Check if this operation is empty (no writes or deletes).

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleOperation.php#L162)


<br />

#### Returns

`bool` — True if no operations are defined


<br />

### jsonSerialize

```php
public function jsonSerialize(): array<string, mixed>

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleOperation.php#L176)


<br />

#### Returns

`array`&lt;`string`, `mixed`&gt;


<br />

### requiresChunking

```php
public function requiresChunking(int $chunkSize = 100): bool

```

Check if this operation requires chunking due to size limits.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleOperation.php#L188)


<br />

#### Parameters

| Name         | Type  | Description                                   |
| ------------ | ----- | --------------------------------------------- |
| `$chunkSize` | `int` | Maximum tuples per chunk (default: API limit) |


<br />

#### Returns

`bool` — True if the operation exceeds the specified chunk size


<br />

### schema

*<small>Implements Models\BatchTupleOperationInterface</small>*

```php
public function schema(): SchemaInterface

```

Get the JSON schema for this model.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleOperationInterface.php#L25)


<br />

#### Returns

`SchemaInterface` — The schema definition
