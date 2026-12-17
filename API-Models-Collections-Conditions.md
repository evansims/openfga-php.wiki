
Collection implementation for OpenFGA condition objects. This class provides a concrete implementation for managing collections of condition objects that enable context-aware authorization decisions in OpenFGA authorization models. Conditions allow for dynamic access control based on runtime attributes and environmental factors. Each condition in the collection defines an expression, parameters, and metadata that determine how authorization decisions should be evaluated when specific contextual criteria are met. You build and read the collection as a list, and it is sent to the API as a map keyed by each condition&#039;s name. A model reads its conditions from that map in the order the server sends them. Since a name keys the map, the collection refuses a condition whose name it already holds.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`add()`](#add)
  - [`clear()`](#clear)
  - [`count()`](#count)
  - [`current()`](#current)
  - [`every()`](#every)
  - [`filter()`](#filter)
  - [`first()`](#first)
  - [`get()`](#get)
  - [`isEmpty()`](#isempty)
  - [`jsonSerialize()`](#jsonserialize)
  - [`key()`](#key)
  - [`next()`](#next)
  - [`offsetExists()`](#offsetexists)
  - [`offsetGet()`](#offsetget)
  - [`offsetSet()`](#offsetset)
  - [`offsetUnset()`](#offsetunset)
  - [`reduce()`](#reduce)
  - [`rewind()`](#rewind)
  - [`schema()`](#schema)
  - [`some()`](#some)
  - [`toArray()`](#toarray)
  - [`valid()`](#valid)
  - [`withItems()`](#withitems)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Models\Collections`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/Conditions.php)


<p><br /></p>

## Implements

- [`IndexedCollectionInterface`](API-Models-Collections-IndexedCollectionInterface)
- `Traversable`
- `JsonSerializable`
- `Iterator`
- `Countable`
- `ArrayAccess`
- [`ConditionsInterface`](API-Models-Collections-ConditionsInterface)


<p><br /></p>

## Related Classes

- [ConditionsInterface](API-Models-Collections-ConditionsInterface) (interface)


<p><br /></p>

## Methods

### add

```php
public function add(mixed $item): static

```

Add an item to the end of the collection. This method appends a new model object to the collection, automatically assigning it the next available integer index. The item is validated to ensure it matches the expected type for this collection, maintaining type safety throughout the authorization data processing pipeline. This operation modifies the current collection instance directly, making it suitable for building collections incrementally. For immutable operations, use the `withItems()` method instead, which creates new collection instances without modifying the original.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/Conditions.php#L75)


<br />

#### Parameters

| Name    | Type  | Description                                       |
| ------- | ----- | ------------------------------------------------- |
| `$item` | mixed | The OpenFGA model object to add to the collection |


<br />

#### Returns

`static`


<br />

### clear

```php
public function clear(): void

```

Remove all items from the collection. This method empties the collection, resetting it to its initial state with no items and a count of zero.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L157)


<br />

#### Returns

`void`


<br />

### count

```php
public function count(): int<0, max>

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L169)


<br />

#### Returns

`int`&lt;`0`, `max`&gt;


<br />

### current

```php
public function current(): OpenFGA\Models\ModelInterface

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L182)


<br />

#### Returns

[`ModelInterface`](API-Models-ModelInterface)


<br />

### every

```php
public function every(callable $callback): bool

```

Check if all items in the collection match the given condition. This method tests whether all items in the collection satisfy the provided callback function. Returns true if all items pass the test, false if any item fails.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L193)


<br />

#### Parameters

| Name        | Type       | Description |
| ----------- | ---------- | ----------- |
| `$callback` | `callable` |             |


<br />

#### Returns

`bool` — True if all items match the condition, false otherwise


<br />

### filter

```php
public function filter(callable $callback): static

```

Create a new collection containing only items that match the condition. This method creates a new collection containing only the items from the current collection that satisfy the provided callback function.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L214)


<br />

#### Parameters

| Name        | Type       | Description |
| ----------- | ---------- | ----------- |
| `$callback` | `callable` |             |


<br />

#### Returns

`static` — A new collection containing only the matching items


<br />

### first

```php
public function first(?callable $callback = NULL)

```

Get the first item in the collection, optionally matching a condition. When called without a callback, returns the first item in the collection. When called with a callback, returns the first item that satisfies the condition.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L231)


<br />

#### Parameters

| Name        | Type                     | Description |
| ----------- | ------------------------ | ----------- |
| `$callback` | `callable` &#124; `null` |             |


<br />

### get

```php
public function get(int $offset)

```

Get an item by its position in the collection. This method retrieves the item at the specified index position. Returns null if the index is out of bounds.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L250)


<br />

#### Parameters

| Name      | Type  | Description                                |
| --------- | ----- | ------------------------------------------ |
| `$offset` | `int` | The index position of the item to retrieve |


<br />

### isEmpty

```php
public function isEmpty(): bool

```

Check if the collection contains no items. This method provides a convenient way to test whether the collection is empty without needing to check the count.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L259)


<br />

#### Returns

`bool` — True if the collection is empty, false otherwise


<br />

### jsonSerialize

```php
public function jsonSerialize(): array

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/Conditions.php#L88)


<br />

#### Returns

`array`


<br />

### key

```php
public function key(): int

```

Get the current iterator key. This method returns the current position in the collection iteration, which is always an integer for indexed collections.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L284)


<br />

#### Returns

`int` — The current iterator position


<br />

### next

```php
public function next(): void

```

Move the iterator to the next position. This method advances the internal iterator pointer to the next item in the collection sequence.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L299)


<br />

#### Returns

`void`


<br />

### offsetExists

```php
public function offsetExists(mixed $offset): bool

```

Check if an offset exists in the collection. This method determines whether the collection contains an item at the specified offset position.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L308)


<br />

#### Parameters

| Name      | Type    | Description                       |
| --------- | ------- | --------------------------------- |
| `$offset` | `mixed` | The offset to check for existence |


<br />

#### Returns

`bool` — True if the offset exists, false otherwise


<br />

### offsetGet

```php
public function offsetGet(mixed $offset): ?OpenFGA\Models\ModelInterface

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L321)


<br />

#### Parameters

| Name      | Type    | Description |
| --------- | ------- | ----------- |
| `$offset` | `mixed` |             |


<br />

#### Returns

[`ModelInterface`](API-Models-ModelInterface) &#124; `null`


<br />

### offsetSet

```php
public function offsetSet(mixed $offset, mixed $value): void

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/Conditions.php#L111)


<br />

#### Parameters

| Name      | Type    | Description |
| --------- | ------- | ----------- |
| `$offset` | `mixed` |             |
| `$value`  | `mixed` |             |


<br />

#### Returns

`void`


<br />

### offsetUnset

```php
public function offsetUnset(mixed $offset): void

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L355)


<br />

#### Parameters

| Name      | Type    | Description |
| --------- | ------- | ----------- |
| `$offset` | `mixed` |             |


<br />

#### Returns

`void`


<br />

### reduce

```php
public function reduce(mixed $initial, callable $callback): mixed

```

Reduce the collection to a single value using a callback function. This method iteratively applies a callback function to accumulate the collection items into a single value, starting with an initial value.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L372)


<br />

#### Parameters

| Name        | Type       | Description                              |
| ----------- | ---------- | ---------------------------------------- |
| `$initial`  | `mixed`    | The initial value to start the reduction |
| `$callback` | `callable` |                                          |


<br />

#### Returns

`mixed` — The final accumulated value


<br />

### rewind

```php
public function rewind(): void

```

Reset the iterator to the beginning of the collection. This method moves the internal iterator pointer back to the first item in the collection.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L387)


<br />

#### Returns

`void`


<br />

### schema

*<small>Implements Models\Collections\IndexedCollectionInterface</small>*

```php
public function schema(): CollectionSchemaInterface

```

Get the schema definition for this collection type. Returns the schema that defines the structure, validation rules, and serialization behavior for this collection type. The schema specifies the expected item type, validation constraints, and transformation rules that ensure all items in the collection conform to OpenFGA data requirements. Collection schemas enable: - Type validation for all added items - Consistent serialization across different contexts - API compatibility verification - Runtime type checking and error reporting The schema system ensures that authorization data maintains integrity throughout processing, preventing type mismatches that could lead to authorization failures or security vulnerabilities.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollectionInterface.php#L74)


<br />

#### Returns

`CollectionSchemaInterface` — The schema definition containing validation rules and type constraints for this collection


<br />

### some

```php
public function some(callable $callback): bool

```

Check if at least one item in the collection matches the given condition. This method tests whether at least one item in the collection satisfies the provided callback function. Returns true if any item passes the test, false if all items fail.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L396)


<br />

#### Parameters

| Name        | Type       | Description |
| ----------- | ---------- | ----------- |
| `$callback` | `callable` |             |


<br />

#### Returns

`bool` — True if any item matches the condition, false otherwise


<br />

### toArray

```php
public function toArray(): array

```

Convert the collection to a standard PHP array. This method creates a native PHP array containing all items in the collection, preserving their order and indexes.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L411)


<br />

#### Returns

`array` — A standard PHP array containing all collection items


<br />

### valid

```php
public function valid(): bool

```

Check if the current iterator position is valid. This method determines whether the current iterator position points to a valid item in the collection.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L420)


<br />

#### Returns

`bool` — True if the current position is valid, false otherwise


<br />

### withItems

```php
public function withItems(mixed $items): static

```

Create a new collection with the specified items. This method creates a fresh collection instance containing only the provided items, leaving the original collection unchanged.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L435)


<br />

#### Parameters

| Name     | Type  | Description |
| -------- | ----- | ----------- |
| `$items` | mixed |             |


<br />

#### Returns

`static` — A new collection instance containing the specified items
