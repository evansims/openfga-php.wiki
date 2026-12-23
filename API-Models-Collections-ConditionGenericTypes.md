
The generic types of a condition parameter's list or map type, in order.

A `list<string>` parameter has one generic type, `string`; a `map<int>` parameter has one, `int`. The API sends and receives them as a list, so build this collection from a list such as `[new ConditionParameter(TypeName::STRING)]`.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [Constructor](#constructor)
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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/ConditionGenericTypes.php)


<p><br /></p>

## Implements

- [`IndexedCollectionInterface`](API-Models-Collections-IndexedCollectionInterface)
- `Traversable`
- `JsonSerializable`
- `Iterator`
- `Countable`
- `ArrayAccess`
- [`ConditionGenericTypesInterface`](API-Models-Collections-ConditionGenericTypesInterface)


<p><br /></p>

## Related Classes

- [ConditionGenericTypesInterface](API-Models-Collections-ConditionGenericTypesInterface) (interface)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(
    iterable<OpenFGA\Models\ConditionParameterInterface>|OpenFGA\Models\ConditionParameterInterface ...$items,
)
```

Create a collection from models, in order.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L77)


<br />

#### Parameters

| Name     | Type                                                                                                                                                                               | Description                                                    |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| `$items` | `iterable`&lt;[`ConditionParameterInterface`](API-Models-ConditionParameterInterface)&gt; &#124; [`ConditionParameterInterface`](API-Models-ConditionParameterInterface) | The models, each on its own or in an iterable such as an array |


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If an item is not of the type the collection holds
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails


<br />

### add

```php
public function add(mixed $item): static
```

Add an item to the end of the collection.

This method appends a new model object to the collection, automatically assigning it the next available integer index. The item is validated to ensure it matches the expected type for this collection, maintaining type safety throughout the authorization data processing pipeline.

This operation modifies the current collection instance directly, making it suitable for building collections incrementally. For immutable operations, use the `withItems()` method instead, which creates new collection instances without modifying the original.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L151)


<br />

#### Parameters

| Name    | Type                                                                         | Description                                       |
| ------- | ---------------------------------------------------------------------------- | ------------------------------------------------- |
| `$item` | [`ConditionParameterInterface`](API-Models-ConditionParameterInterface) | The OpenFGA model object to add to the collection |


<br />

#### Returns

`$this` — The same collection instance for method chaining


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the item is not an instance of the expected type
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails


<br />

### clear

```php
public function clear(): void
```

Remove all items from the collection.

This method empties the collection, resetting it to its initial state with no items and a count of zero.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L167)


<br />

#### Returns

`void`


<br />

### count

```php
public function count(): int<0, max>
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L180)


<br />

#### Returns

`int`&lt;`0`, `max`&gt;


<br />

### current

```php
public function current(): OpenFGA\Models\ModelInterface
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L193)


<br />

#### Returns

[`ConditionParameterInterface`](API-Models-ConditionParameterInterface)


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the current position key is not an integer
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails


<br />

### every

```php
public function every(callable $callback): bool
```

Check if all items in the collection match the given condition.

This method tests whether all items in the collection satisfy the provided callback function. Returns true if all items pass the test, false if any item fails.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L204)


<br />

#### Parameters

| Name        | Type                                          | Description                                           |
| ----------- | --------------------------------------------- | ----------------------------------------------------- |
| `$callback` | `callable(ConditionParameterInterface): bool` | A function that tests each item and returns a boolean |


<br />

#### Returns

`bool` — True if all items match the condition, false otherwise


<br />

### filter

```php
public function filter(callable $callback): static
```

Create a new collection containing only items that match the condition.

This method creates a new collection containing only the items from the current collection that satisfy the provided callback function.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L225)


<br />

#### Parameters

| Name        | Type                                          | Description                                           |
| ----------- | --------------------------------------------- | ----------------------------------------------------- |
| `$callback` | `callable(ConditionParameterInterface): bool` | A function that tests each item and returns a boolean |


<br />

#### Returns

`static` — A new collection containing only the matching items


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the filtered items fail validation during construction
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails


<br />

### first

```php
public function first(?callable $callback = null)
```

Get the first item in the collection, optionally matching a condition.

When called without a callback, returns the first item in the collection. When called with a callback, returns the first item that satisfies the condition.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L242)


<br />

#### Parameters

| Name        | Type                                                        | Description                         |
| ----------- | ----------------------------------------------------------- | ----------------------------------- |
| `$callback` | `callable(ConditionParameterInterface): bool` &#124; `null` | Optional function to test each item |


<br />

#### Returns

[`ConditionParameterInterface`](API-Models-ConditionParameterInterface) &#124; `null` — The first matching item, or null if none found


<br />

### get

```php
public function get(int $offset)
```

Get an item by its position in the collection.

This method retrieves the item at the specified index position. Returns null if the index is out of bounds.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L261)


<br />

#### Parameters

| Name      | Type  | Description                                |
| --------- | ----- | ------------------------------------------ |
| `$offset` | `int` | The index position of the item to retrieve |


<br />

#### Returns

[`ConditionParameterInterface`](API-Models-ConditionParameterInterface) &#124; `null` — The item at the specified position, or null if not found


<br />

### isEmpty

```php
public function isEmpty(): bool
```

Check if the collection contains no items.

This method provides a convenient way to test whether the collection is empty without needing to check the count.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L270)


<br />

#### Returns

`bool` — True if the collection is empty, false otherwise


<br />

### jsonSerialize

```php
public function jsonSerialize(): array
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L279)


<br />

#### Returns

`array`&lt;`int` &#124; `string`, `mixed`&gt;


<br />

### key

```php
public function key(): int
```

Get the current iterator key.

This method returns the current position in the collection iteration, which is always an integer for indexed collections.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L295)


<br />

#### Returns

`int` — The current iterator position


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the current position key is not an integer
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails


<br />

### next

```php
public function next(): void
```

Move the iterator to the next position.

This method advances the internal iterator pointer to the next item in the collection sequence.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L310)


<br />

#### Returns

`void`


<br />

### offsetExists

```php
public function offsetExists(mixed $offset): bool
```

Check if an offset exists in the collection.

This method determines whether the collection contains an item at the specified offset position.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L323)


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L336)


<br />

#### Parameters

| Name      | Type    | Description |
| --------- | ------- | ----------- |
| `$offset` | `mixed` |             |


<br />

#### Returns

[`ConditionParameterInterface`](API-Models-ConditionParameterInterface) &#124; `null`


<br />

### offsetSet

```php
public function offsetSet(mixed $offset, mixed $value): void
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L353)


<br />

#### Parameters

| Name      | Type                                                                         | Description |
| --------- | ---------------------------------------------------------------------------- | ----------- |
| `$offset` | `int` &#124; `string` &#124; `null`                                          |             |
| `$value`  | [`ConditionParameterInterface`](API-Models-ConditionParameterInterface) |             |


<br />

#### Returns

`void`


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the value is not an instance of the expected type
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails


<br />

### offsetUnset

```php
public function offsetUnset(mixed $offset): void
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L372)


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

Reduce the collection to a single value using a callback function.

This method iteratively applies a callback function to accumulate the collection items into a single value, starting with an initial value.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L390)


<br />

#### Parameters

| Name        | Type                                          | Description                                              |
| ----------- | --------------------------------------------- | -------------------------------------------------------- |
| `$initial`  | `U`                                           | The initial value to start the reduction                 |
| `$callback` | `callable(U, ConditionParameterInterface): U` | A function that accepts the accumulator and current item |


<br />

#### Returns

`U` — The final accumulated value


<br />

### rewind

```php
public function rewind(): void
```

Reset the iterator to the beginning of the collection.

This method moves the internal iterator pointer back to the first item in the collection.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L405)


<br />

#### Returns

`void`


<br />

### schema

```php
public static function schema(): OpenFGA\Schemas\CollectionSchemaInterface
```

Get the schema definition for this collection type.

Returns the schema that defines the structure, validation rules, and serialization behavior for this collection type. The schema specifies the expected item type, validation constraints, and transformation rules that ensure all items in the collection conform to OpenFGA data requirements.

Collection schemas enable:

- Type validation for all added items
- Consistent serialization across different contexts
- API compatibility verification
- Runtime type checking and error reporting

The schema system ensures that authorization data maintains integrity throughout processing, preventing type mismatches that could lead to authorization failures or security vulnerabilities.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L108)


<br />

#### Returns

[`CollectionSchemaInterface`](API-Schemas-CollectionSchemaInterface) — The schema definition containing validation rules and type constraints for this collection


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If item type is not defined or invalid
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails


<br />

### some

```php
public function some(callable $callback): bool
```

Check if at least one item in the collection matches the given condition.

This method tests whether at least one item in the collection satisfies the provided callback function. Returns true if any item passes the test, false if all items fail.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L415)


<br />

#### Parameters

| Name        | Type                                          | Description                                           |
| ----------- | --------------------------------------------- | ----------------------------------------------------- |
| `$callback` | `callable(ConditionParameterInterface): bool` | A function that tests each item and returns a boolean |


<br />

#### Returns

`bool` — True if any item matches the condition, false otherwise


<br />

### toArray

```php
public function toArray(): array
```

Convert the collection to a standard PHP array.

This method creates a native PHP array containing all items in the collection, preserving their order and indexes.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L430)


<br />

#### Returns

`array`&lt;`int` &#124; `string`, [`ConditionParameterInterface`](API-Models-ConditionParameterInterface)&gt; — A standard PHP array containing all collection items


<br />

### valid

```php
public function valid(): bool
```

Check if the current iterator position is valid.

This method determines whether the current iterator position points to a valid item in the collection.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L439)


<br />

#### Returns

`bool` — True if the current position is valid, false otherwise


<br />

### withItems

```php
public function withItems(mixed ...$items): static
```

Copy the collection and add items to the copy.

The copy holds this collection's items followed by the provided ones. Unlike add(), this leaves the collection itself unchanged.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/IndexedCollection.php#L452)


<br />

#### Parameters

| Name     | Type                                                                                                                                                                               | Description              |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------ |
| `$items` | `iterable`&lt;[`ConditionParameterInterface`](API-Models-ConditionParameterInterface)&gt; &#124; [`ConditionParameterInterface`](API-Models-ConditionParameterInterface) | Items to add to the copy |


<br />

#### Returns

`static` — A new collection holding the items of both


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If any items fail validation during addition
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails
- [`ClientException`](API-Exceptions-ClientException) — If any item is not of the expected type
