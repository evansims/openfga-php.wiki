
Default implementation of TupleFilterServiceInterface.

Deduplicates writes on the whole tuple key, condition included, and deletes on user, relation and object, the fields a delete sends. A write is cancelled only by a delete with the same whole key, even when that delete is a duplicate that is not sent. A write whose tuple is deleted only with other conditions, or without one, and a second write of one tuple with another condition, or without one, are refused before anything is sent. Each pass uses hash-based lookups, so filtering is O(n).

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [`filterDuplicates()`](#filterduplicates)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Services`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Services/TupleFilterService.php)


<p><br /></p>

## Implements

- [`TupleFilterServiceInterface`](API-Services-TupleFilterServiceInterface)


<p><br /></p>

## Related Classes

- [TupleFilterServiceInterface](API-Services-TupleFilterServiceInterface) (interface)


<p><br /></p>

## Methods

### filterDuplicates

```php
public function filterDuplicates(
    ?OpenFGA\Models\Collections\TupleKeysInterface $writes,
    ?OpenFGA\Models\Collections\TupleKeysInterface $deletes,
): array
```

Filter duplicate tuples from writes and deletes collections.

Two writes with the same user, relation, object and condition become one, the first kept, while two writes of one tuple with different conditions, or one with a condition and one without, are refused: write the tuple once. Two deletes with the same user, relation and object become one, the first kept, whatever their conditions. A write is removed when a delete has the same user, relation, object and condition, so the final state is deletion, even when that delete is a duplicate that is not sent. A write whose tuple is deleted only with other conditions, or without a condition, is refused: delete the tuple in one request and write it in the next. Empty results are returned as null.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services/TupleFilterService.php#L39)


<br />

#### Parameters

| Name       | Type                                                                              | Description                   |
| ---------- | --------------------------------------------------------------------------------- | ----------------------------- |
| `$writes`  | [`TupleKeysInterface`](API-Models-Collections-TupleKeysInterface) &#124; `null` | The writes, such as user:anne |
| `$deletes` | [`TupleKeysInterface`](API-Models-Collections-TupleKeysInterface) &#124; `null` | The deletes, such as user:bob |


<br />

#### Returns

`array{0: TupleKeysInterface|null, 1: TupleKeysInterface|null}` — Filtered writes and deletes, null if empty


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If a write and a delete, or two writes, of one tuple have different conditions
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails
