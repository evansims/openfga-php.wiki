
Service for filtering and deduplicating tuple operations. This service encapsulates the business logic for handling duplicate tuples in write and delete operations, ensuring that: - No duplicate tuples exist within writes or deletes - Delete operations take precedence over writes when conflicts occur - Order is preserved based on first occurrence

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`filterDuplicates()`](#filterduplicates)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Services`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Services-TupleFilterServiceInterface.php)


<p><br /></p>

## Related Classes

- [TupleFilterService](Services-TupleFilterService) (implementation)


<p><br /></p>

## Methods


<br />

### filterDuplicates

```php
public function filterDuplicates(TupleKeysInterface|null $writes, TupleKeysInterface|null $deletes): array

```

Filter duplicate tuples from writes and deletes collections. This method ensures that: 1. No duplicate tuples exist within the writes collection 2. No duplicate tuples exist within the deletes collection 3. If a tuple appears in both writes and deletes, it&#039;s removed from writes (delete takes precedence to ensure the final state is deletion)

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services-TupleFilterServiceInterface.php#L33)


<br />

#### Parameters

| Name       | Type                                                                           | Description           |
| ---------- | ------------------------------------------------------------------------------ | --------------------- |
| `$writes`  | [`TupleKeysInterface`](Models/Collections-TupleKeysInterface) &#124; `null` | The writes to filter  |
| `$deletes` | [`TupleKeysInterface`](Models/Collections-TupleKeysInterface) &#124; `null` | The deletes to filter |


<br />

#### Returns

`array`
