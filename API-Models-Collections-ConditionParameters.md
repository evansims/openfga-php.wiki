
The typed parameters of a condition, keyed by parameter name.

A condition's CEL expression refers to its parameters by name, so the API takes them as a map from each name to its type. Key the array you pass by parameter name, the way you write them in the DSL: `condition in_region(region: string)` becomes `['region' => new ConditionParameter(TypeName::STRING)]`.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [Constructor](#constructor)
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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/ConditionParameters.php)


<p><br /></p>

## Implements

- [`KeyedCollectionInterface`](API-Models-Collections-KeyedCollectionInterface)
- `Traversable`
- `JsonSerializable`
- `Iterator`
- `Countable`
- `ArrayAccess`
- [`ConditionParametersInterface`](API-Models-Collections-ConditionParametersInterface)


<p><br /></p>

## Related Classes

- [ConditionParametersInterface](API-Models-Collections-ConditionParametersInterface) (interface)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(array<array-key, ConditionParameterInterface> $items)
```

Create the parameters of a condition from an array keyed by parameter name.

A list, an empty name, or any key PHP stores as an integer (such as `'1'`), is refused: the API needs every parameter's name, and a parameter without one would be dropped when the condition is sent.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/ConditionParameters.php#L52)


<br />

#### Parameters

| Name     | Type                                                                                                     | Description                                                                            |
| -------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `$items` | `array`&lt;`array-key`, [`ConditionParameterInterface`](API-Models-ConditionParameterInterface)&gt; | The parameters, keyed by name, for example `['region' => new ConditionParameter(...)]` |


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If a key is not a parameter name, or an item is not a condition parameter
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails


<br />

### add

```php
public function add(string $key, OpenFGA\Models\ModelInterface $item): static
```

Add an item to the collection with the specified key.

This method associates an item with a string key, allowing for named access to collection elements similar to an associative array.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/ConditionParameters.php#L71)


<br />

#### Parameters

| Name    | Type                                                                         | Description                               |
| ------- | ---------------------------------------------------------------------------- | ----------------------------------------- |
| `$key`  | `string`                                                                     | The string key to associate with the item |
| `$item` | [`ConditionParameterInterface`](API-Models-ConditionParameterInterface) | The item to add to the collection         |


<br />

#### Returns

`$this` — The collection instance for method chaining


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the name is not a parameter name, or the item is not a condition parameter
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails


<br />

### count

```php
public function count(): int<0, max>
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L163)


<br />

#### Returns

`int`&lt;`0`, `max`&gt;


<br />

### current

```php
public function current(): OpenFGA\Models\ModelInterface
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L176)


<br />

#### Returns

[`ConditionParameterInterface`](API-Models-ConditionParameterInterface)


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the current key is not a string
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails


<br />

### get

```php
public function get(string $key)
```

Get an item by its string key.

This method retrieves the item associated with the specified key. Returns null if no item is found with the given key.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L187)


<br />

#### Parameters

| Name   | Type     | Description                     |
| ------ | -------- | ------------------------------- |
| `$key` | `string` | The key of the item to retrieve |


<br />

#### Returns

[`ConditionParameterInterface`](API-Models-ConditionParameterInterface) &#124; `null` — The item associated with the key, or null if not found


<br />

### has

```php
public function has(string $key): bool
```

Check if a key exists in the collection.

This method determines whether the collection contains an item associated with the specified key.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L196)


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L205)


<br />

#### Returns

`bool` — True if the collection is empty, false otherwise


<br />

### jsonSerialize

```php
public function jsonSerialize(): array<string, mixed>
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L216)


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L240)


<br />

#### Returns

`string` — The current iterator key


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the current key is not a string
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails


<br />

### next

```php
public function next(): void
```

Move the iterator to the next position.

This method advances the internal iterator pointer to the next key-value pair in the collection.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L255)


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L268)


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L281)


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/ConditionParameters.php#L88)


<br />

#### Parameters

| Name      | Type                                                                         | Description |
| --------- | ---------------------------------------------------------------------------- | ----------- |
| `$offset` | `string` &#124; `null`                                                       |             |
| `$value`  | [`ConditionParameterInterface`](API-Models-ConditionParameterInterface) |             |


<br />

#### Returns

`void`


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the offset is not a parameter name, or the value is not a condition parameter
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails


<br />

### offsetUnset

```php
public function offsetUnset(mixed $offset): void
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L316)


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L328)


<br />

#### Returns

`void`


<br />

### schema

```php
public static function schema(): OpenFGA\Schemas\CollectionSchemaInterface
```

Get the schema definition for this collection type.

Returns the schema that defines the structure and validation rules for this collection, including the expected item type and constraints.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L110)


<br />

#### Returns

[`CollectionSchemaInterface`](API-Schemas-CollectionSchemaInterface) — The collection schema


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If item type is not defined or invalid
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails


<br />

### toArray

```php
public function toArray(): array
```

Convert the collection to a standard PHP associative array.

This method creates a native PHP associative array containing all items in the collection, preserving their string keys and values.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L338)


<br />

#### Returns

`array`&lt;`string`, [`ConditionParameterInterface`](API-Models-ConditionParameterInterface)&gt; — An associative array containing all collection items


<br />

### valid

```php
public function valid(): bool
```

Check if the current iterator position is valid.

This method determines whether the current iterator position points to a valid key-value pair in the collection.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Collections/KeyedCollection.php#L357)


<br />

#### Returns

`bool` — True if the current position is valid, false otherwise
