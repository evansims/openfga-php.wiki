
Collection implementation for OpenFGA relation metadata objects. This class provides a concrete implementation for managing keyed collections of relation metadata objects. Relation metadata provides additional context about relations defined in authorization model type definitions, including module information and source file details. The collection uses relation names as keys, enabling efficient retrieval of metadata for specific relations within a type definition.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`add()`](#add)
  - [`count()`](#count)
  - [`current()`](#current)
  - [`get()`](#get)
  - [`has()`](#has)
  - [`isEmpty()`](#isempty)
  - [`jsonSerialize()`](#jsonserialize)
  - [`key()`](#key)
  - [`next()`](#next)
  - [`offsetExists()`](#offsetexists)
  - [`offsetGet()`](#offsetget)
  - [`offsetSet()`](#offsetset)
  - [`offsetUnset()`](#offsetunset)
  - [`rewind()`](#rewind)
  - [`schema()`](#schema)
  - [`toArray()`](#toarray)
  - [`valid()`](#valid)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Models\Collections`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/RelationMetadataCollection.php)


<p><br /></p>

## Implements

- [`KeyedCollectionInterface`](API-Models-Collections-KeyedCollectionInterface)
- `Traversable`
- `JsonSerializable`
- `Iterator`
- `Countable`
- `ArrayAccess`
- [`RelationMetadataCollectionInterface`](API-Models-Collections-RelationMetadataCollectionInterface)


<p><br /></p>

## Related Classes

- [RelationMetadata](API-Models-RelationMetadata) (item)
- [RelationMetadataCollectionInterface](API-Models-Collections-RelationMetadataCollectionInterface) (interface)


<p><br /></p>

## Methods

### add

```php
public function add(string $key, OpenFGA\Models\ModelInterface $item): static

```

Add an item to the collection with the specified key. This method associates an item with a string key, allowing for named access to collection elements similar to an associative array.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L136)


<br />

#### Parameters

| Name    | Type                                               | Description                               |
| ------- | -------------------------------------------------- | ----------------------------------------- |
| `$key`  | `string`                                           | The string key to associate with the item |
| `$item` | [`ModelInterface`](API-Models-ModelInterface) | The item to add to the collection         |


<br />

#### Returns

`static`


<br />

### count

```php
public function count(): int<0, max>

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L153)


<br />

#### Returns

`int`&lt;`0`, `max`&gt;


<br />

### current

```php
public function current(): OpenFGA\Models\ModelInterface

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L166)


<br />

#### Returns

[`ModelInterface`](API-Models-ModelInterface)


<br />

### get

```php
public function get(string $key)

```

Get an item by its string key. This method retrieves the item associated with the specified key. Returns null if no item is found with the given key.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L177)


<br />

#### Parameters

| Name   | Type     | Description                     |
| ------ | -------- | ------------------------------- |
| `$key` | `string` | The key of the item to retrieve |


<br />

### has

```php
public function has(string $key): bool

```

Check if a key exists in the collection. This method determines whether the collection contains an item associated with the specified key.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L186)


<br />

#### Parameters

| Name   | Type     | Description                    |
| ------ | -------- | ------------------------------ |
| `$key` | `string` | The key to check for existence |


<br />

#### Returns

`bool` — True if the key exists, false otherwise


<br />

### isEmpty

```php
public function isEmpty(): bool

```

Check if the collection contains no items. This method provides a convenient way to test whether the collection is empty without needing to check the count.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L195)


<br />

#### Returns

`bool` — True if the collection is empty, false otherwise


<br />

### jsonSerialize

```php
public function jsonSerialize(): array<string, mixed>

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L206)


<br />

#### Returns

`array`&lt;`string`, `mixed`&gt;


<br />

### key

```php
public function key(): string

```

Get the current iterator key. This method returns the current string key in the collection iteration. For keyed collections, this is always a string identifier.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L230)


<br />

#### Returns

`string` — The current iterator key


<br />

### next

```php
public function next(): void

```

Move the iterator to the next position. This method advances the internal iterator pointer to the next key-value pair in the collection.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L245)


<br />

#### Returns

`void`


<br />

### offsetExists

```php
public function offsetExists(mixed $offset): bool

```

Check if an offset exists in the collection. This method determines whether the collection contains an item with the specified key.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L254)


<br />

#### Parameters

| Name      | Type    | Description                    |
| --------- | ------- | ------------------------------ |
| `$offset` | `mixed` | The key to check for existence |


<br />

#### Returns

`bool` — True if the key exists, false otherwise


<br />

### offsetGet

```php
public function offsetGet(mixed $offset): ?OpenFGA\Models\ModelInterface

```

Get an item by its offset key.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L267)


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L284)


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L301)


<br />

#### Parameters

| Name      | Type    | Description |
| --------- | ------- | ----------- |
| `$offset` | `mixed` |             |


<br />

#### Returns

`void`


<br />

### rewind

```php
public function rewind(): void

```

Reset the iterator to the beginning of the collection. This method moves the internal iterator pointer back to the first key-value pair in the collection.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L312)


<br />

#### Returns

`void`


<br />

### schema

*<small>Implements Models\Collections\KeyedCollectionInterface</small>*

```php
public function schema(): CollectionSchemaInterface

```

Get the schema definition for this collection type. Returns the schema that defines the structure and validation rules for this collection, including the expected item type and constraints.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollectionInterface.php#L37)


<br />

#### Returns

`CollectionSchemaInterface` — The collection schema


<br />

### toArray

```php
public function toArray(): array

```

Convert the collection to a standard PHP associative array. This method creates a native PHP associative array containing all items in the collection, preserving their string keys and values.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L321)


<br />

#### Returns

`array` — An associative array containing all collection items


<br />

### valid

```php
public function valid(): bool

```

Check if the current iterator position is valid. This method determines whether the current iterator position points to a valid key-value pair in the collection.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L340)


<br />

#### Returns

`bool` — True if the current position is valid, false otherwise
