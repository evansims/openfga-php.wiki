
Schema definition specifically for validating and transforming collection data structures.

This specialized schema handles arrays of objects, providing validation rules for collections while ensuring each item conforms to the specified item type. It supports wrapper keys for nested collection data and optional item requirements.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`getClassName()`](#getclassname)
  - [`getItemType()`](#getitemtype)
  - [`getProperties()`](#getproperties)
  - [`getProperty()`](#getproperty)
  - [`getWrapperKey()`](#getwrapperkey)
  - [`requiresItems()`](#requiresitems)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Schemas`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Schemas/CollectionSchema.php)


<p><br /></p>

## Implements

- [`CollectionSchemaInterface`](API-Schemas-CollectionSchemaInterface)
- [`SchemaInterface`](API-Schemas-SchemaInterface)


<p><br /></p>

## Related Classes

- [CollectionSchemaInterface](API-Schemas-CollectionSchemaInterface) (interface)
- [Schema](API-Schemas-Schema) (item)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(
    string $className,
    string $itemType,
    bool $requireItems = false,
    string|null $wrapperKey = null,
)
```

Create a new collection schema definition.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/CollectionSchema.php#L37)


<br />

#### Parameters

| Name            | Type                   | Description                                                                                                          |
| --------------- | ---------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `$className`    | `class-string`         | The fully qualified collection class name this schema defines                                                        |
| `$itemType`     | `class-string`         | The fully qualified class name for individual items in the collection                                                |
| `$requireItems` | `bool`                 | Whether the collection must contain at least one item for validation to pass                                         |
| `$wrapperKey`   | `string` &#124; `null` | Optional wrapper key for collections that expect data nested under a specific key (for example 'child' for Usersets) |


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If className or itemType are not valid, autoloadable classes
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails


<br />

### getClassName

```php
public function getClassName(): string
```

Get the fully qualified class name this schema defines.

This method returns the class name that this schema describes, which is used during validation and object instantiation to ensure the correct model class is created.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/CollectionSchema.php#L56)


<br />

#### Returns

`string` — The fully qualified class name for the model this schema defines


<br />

### getItemType

```php
public function getItemType(): string
```

Get the type of each item in the collection.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/CollectionSchema.php#L65)


<br />

#### Returns

`class-string`


<br />

#### Throws

- `InvalidArgumentException` — If the item type is invalid
- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the item type cannot be determined


<br />

### getProperties

```php
public function getProperties(): array
```

Get all properties defined in this schema.

This method returns a comprehensive collection of all properties that make up this schema, including their validation rules, types, and default values. Each property defines how a specific field should be validated and processed.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/CollectionSchema.php#L74)


<br />

#### Returns

`array`&lt;`string`, [`SchemaProperty`](API-Schemas-SchemaProperty)&gt; — An associative array of property names to their schema property definitions


<br />

### getProperty

```php
public function getProperty(string $name): ?OpenFGA\Schemas\SchemaProperty
```

Get a specific property definition by name.

This method retrieves the schema definition for a particular property, allowing you to access its validation rules, type information, and other metadata for individual fields.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/CollectionSchema.php#L84)


<br />

#### Parameters

| Name    | Type     | Description                          |
| ------- | -------- | ------------------------------------ |
| `$name` | `string` | The name of the property to retrieve |


<br />

#### Returns

[`SchemaProperty`](API-Schemas-SchemaProperty) &#124; `null` — The property definition if it exists, or null if the property is not defined in this schema


<br />

### getWrapperKey

```php
public function getWrapperKey(): ?string
```

Get the wrapper key for the collection data if any.

Some collections expect data wrapped in a specific key (for example, Usersets uses 'child').

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/CollectionSchema.php#L94)


<br />

#### Returns

`string` &#124; `null` — The wrapper key or null if data is not wrapped


<br />

### requiresItems

```php
public function requiresItems(): bool
```

Whether the collection requires at least one item.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/CollectionSchema.php#L103)


<br />

#### Returns

`bool` — True if the collection must contain at least one item, false if empty collections are allowed
