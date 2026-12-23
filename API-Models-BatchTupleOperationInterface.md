
Interface for batch tuple operations.

Defines the contract for organizing tuple writes and deletes into batches that can be processed efficiently while respecting API limitations.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleOperationInterface.php)


<p><br /></p>

## Implements

- [`ModelInterface`](API-Models-ModelInterface)
- `JsonSerializable`


<p><br /></p>

## Related Classes

- [BatchTupleOperation](API-Models-BatchTupleOperation) (implementation)


<p><br /></p>

## Methods

### chunk

```php
public function chunk(int $chunkSize = 100): array<BatchTupleOperationInterface>
```

Split this operation into smaller chunks that respect API limits.

If the operation doesn't require chunking, returns an array containing only this operation. Otherwise, splits the writes and deletes across multiple operations to stay within the specified chunk size.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleOperationInterface.php#L37)


<br />

#### Parameters

| Name         | Type  | Description                                   |
| ------------ | ----- | --------------------------------------------- |
| `$chunkSize` | `int` | Maximum tuples per chunk (default: API limit) |


<br />

#### Returns

`array`&lt;[`BatchTupleOperationInterface`](API-Models-BatchTupleOperationInterface)&gt; — Array of operations, each within the chunk size


<br />

### getDeletes

```php
public function getDeletes(): TupleKeysInterface|null
```

Get the tuples to delete in this operation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleOperationInterface.php#L44)


<br />

#### Returns

[`TupleKeysInterface`](API-Models-Collections-TupleKeysInterface) &#124; `null` — Collection of tuples to delete, or null if none


<br />

### getTotalOperations

```php
public function getTotalOperations(): int
```

Get the total number of operations (writes + deletes).

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleOperationInterface.php#L51)


<br />

#### Returns

`int` — Total count of tuples to be processed


<br />

### getWrites

```php
public function getWrites(): TupleKeysInterface|null
```

Get the tuples to write in this operation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleOperationInterface.php#L58)


<br />

#### Returns

[`TupleKeysInterface`](API-Models-Collections-TupleKeysInterface) &#124; `null` — Collection of tuples to write, or null if none


<br />

### isEmpty

```php
public function isEmpty(): bool
```

Check if this operation is empty (no writes or deletes).

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleOperationInterface.php#L65)


<br />

#### Returns

`bool` — True if no operations are defined


<br />

### jsonSerialize

```php
public function jsonSerialize()
```


<br />

### requiresChunking

```php
public function requiresChunking(int $chunkSize = 100): bool
```

Check if this operation requires chunking due to size limits.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleOperationInterface.php#L73)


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

```php
public static function schema(): SchemaInterface
```

Get the JSON schema for this model.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/BatchTupleOperationInterface.php#L25)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition
