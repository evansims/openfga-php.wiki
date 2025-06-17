
Default implementation of TupleFilterServiceInterface. Provides efficient duplicate filtering for tuple operations using hash-based lookups to ensure O(n) complexity.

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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Services-TupleFilterService.php)


<p><br /></p>

## Implements

- [`TupleFilterServiceInterface`](TupleFilterServiceInterface)


<p><br /></p>

## Related Classes

- [TupleFilterServiceInterface](Services-TupleFilterServiceInterface) (interface)


<p><br /></p>

## Methods


<br />

### filterDuplicates

```php
public function filterDuplicates(
    ?OpenFGA\Models\Collections\TupleKeysInterface $writes,
    ?OpenFGA\Models\Collections\TupleKeysInterface $deletes,
): array

```

Filter duplicate tuples from writes and deletes collections. This method ensures that: 1. No duplicate tuples exist within the writes collection 2. No duplicate tuples exist within the deletes collection 3. If a tuple appears in both writes and deletes, it&#039;s removed from writes (delete takes precedence to ensure the final state is deletion)

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services-TupleFilterService.php#L26)


<br />

#### Parameters

| Name       | Type                                                                           | Description           |
| ---------- | ------------------------------------------------------------------------------ | --------------------- |
| `$writes`  | [`TupleKeysInterface`](Models/Collections-TupleKeysInterface) &#124; `null` | The writes to filter  |
| `$deletes` | [`TupleKeysInterface`](Models/Collections-TupleKeysInterface) &#124; `null` | The deletes to filter |


<br />

#### Returns

`array`
