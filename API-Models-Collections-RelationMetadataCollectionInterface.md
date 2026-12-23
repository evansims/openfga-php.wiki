
Collection interface for OpenFGA relation metadata objects.

This interface defines a keyed collection that holds relation metadata objects, which provide additional information about the relations defined in authorization model type definitions. Relation metadata includes details such as the module name and source file information for authorization models.

The collection is keyed by relation names, allowing efficient access to metadata for specific relations within a type definition.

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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/RelationMetadataCollectionInterface.php)


<p><br /></p>

## Implements

- [`KeyedCollectionInterface`](API-Models-Collections-KeyedCollectionInterface)
- `Traversable`
- `JsonSerializable`
- `Iterator`
- `Countable`
- `ArrayAccess`


<p><br /></p>

## Related Classes

- [RelationMetadataCollection](API-Models-Collections-RelationMetadataCollection) (implementation)
- [RelationMetadataInterface](API-Models-RelationMetadataInterface) (item)


<p><br /></p>

## Methods

### add

```php
public function add(string $key, OpenFGA\Models\RelationMetadataInterface $item): static
```

Add an item to the collection with the specified key.

This method associates an item with a string key, allowing for named access to collection elements similar to an associative array.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollectionInterface.php#L52)


<br />

#### Parameters

| Name    | Type                                                                     | Description                               |
| ------- | ------------------------------------------------------------------------ | ----------------------------------------- |
| `$key`  | `string`                                                                 | The string key to associate with the item |
| `$item` | [`RelationMetadataInterface`](API-Models-RelationMetadataInterface) | The item to add to the collection         |


<br />

#### Returns

`$this` — The collection instance for method chaining


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the item is not of the expected type


<br />

### count

```php
public function count(): int<0, max>
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollectionInterface.php#L58)


<br />

#### Returns

`int`&lt;`0`, `max`&gt;


<br />

### current

```php
public function current(): OpenFGA\Models\RelationMetadataInterface
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollectionInterface.php#L67)


<br />

#### Returns

[`RelationMetadataInterface`](API-Models-RelationMetadataInterface)


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the current key is invalid


<br />

### get

```php
public function get(string $key): OpenFGA\Models\RelationMetadataInterface|null
```

Get an item by its string key.

This method retrieves the item associated with the specified key. Returns null if no item is found with the given key.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollectionInterface.php#L78)


<br />

#### Parameters

| Name   | Type     | Description                     |
| ------ | -------- | ------------------------------- |
| `$key` | `string` | The key of the item to retrieve |


<br />

#### Returns

[`RelationMetadataInterface`](API-Models-RelationMetadataInterface) &#124; `null` — The item associated with the key, or null if not found


<br />

### has

```php
public function has(string $key): bool
```

Check if a key exists in the collection.

This method determines whether the collection contains an item associated with the specified key.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollectionInterface.php#L89)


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

Check if the collection contains no items.

This method provides a convenient way to test whether the collection is empty without needing to check the count.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollectionInterface.php#L99)


<br />

#### Returns

`bool` — True if the collection is empty, false otherwise


<br />

### jsonSerialize

```php
public function jsonSerialize(): array<string, mixed>
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollectionInterface.php#L105)


<br />

#### Returns

`array`&lt;`string`, `mixed`&gt;


<br />

### key

```php
public function key(): string
```

Get the current iterator key.

This method returns the current string key in the collection iteration. For keyed collections, this is always a string identifier.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollectionInterface.php#L118)


<br />

#### Returns

`string` — The current iterator key


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the key is not a string


<br />

### next

```php
public function next(): void
```

Move the iterator to the next position.

This method advances the internal iterator pointer to the next key-value pair in the collection.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollectionInterface.php#L127)


<br />

#### Returns

`void`


<br />

### offsetExists

```php
public function offsetExists(mixed $offset): bool
```

Check if an offset exists in the collection.

This method determines whether the collection contains an item with the specified key.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollectionInterface.php#L139)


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
public function offsetGet(mixed $offset): OpenFGA\Models\RelationMetadataInterface|null
```

Get an item by its offset key.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollectionInterface.php#L149)


<br />

#### Parameters

| Name      | Type    | Description |
| --------- | ------- | ----------- |
| `$offset` | `mixed` |             |


<br />

#### Returns

[`RelationMetadataInterface`](API-Models-RelationMetadataInterface) &#124; `null`


<br />

### offsetSet

```php
public function offsetSet(string|null $offset, OpenFGA\Models\RelationMetadataInterface $value): void
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollectionInterface.php#L158)


<br />

#### Parameters

| Name      | Type                                                                     | Description |
| --------- | ------------------------------------------------------------------------ | ----------- |
| `$offset` | `string` &#124; `null`                                                   |             |
| `$value`  | [`RelationMetadataInterface`](API-Models-RelationMetadataInterface) |             |


<br />

#### Returns

`void`


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the value is not of the expected type


<br />

### offsetUnset

```php
public function offsetUnset(mixed $offset): void
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollectionInterface.php#L164)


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

Reset the iterator to the beginning of the collection.

This method moves the internal iterator pointer back to the first key-value pair in the collection.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollectionInterface.php#L173)


<br />

#### Returns

`void`


<br />

### schema

```php
public static function schema(): CollectionSchemaInterface
```

Get the schema definition for this collection type.

Returns the schema that defines the structure and validation rules for this collection, including the expected item type and constraints.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollectionInterface.php#L37)


<br />

#### Returns

[`CollectionSchemaInterface`](API-Schemas-CollectionSchemaInterface) — The collection schema


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the item type is not properly defined


<br />

### toArray

```php
public function toArray(): array<string, OpenFGA\Models\RelationMetadataInterface>
```

Convert the collection to a standard PHP associative array.

This method creates a native PHP associative array containing all items in the collection, preserving their string keys and values.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollectionInterface.php#L183)


<br />

#### Returns

`array`&lt;`string`, [`RelationMetadataInterface`](API-Models-RelationMetadataInterface)&gt; — An associative array containing all collection items


<br />

### valid

```php
public function valid(): bool
```

Check if the current iterator position is valid.

This method determines whether the current iterator position points to a valid key-value pair in the collection.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollectionInterface.php#L194)


<br />

#### Returns

`bool` — True if the current position is valid, false otherwise
