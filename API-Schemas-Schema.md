
JSON schema definition for validating and transforming data structures.

This schema defines validation rules and transformation logic for converting raw API response data into strongly typed model objects. It specifies property types, validation constraints, and mapping rules for accurate data processing.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`getClassName()`](#getclassname)
  - [`getProperties()`](#getproperties)
  - [`getProperty()`](#getproperty)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Schemas`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Schemas/Schema.php)


<p><br /></p>

## Implements

- [`SchemaInterface`](API-Schemas-SchemaInterface)


<p><br /></p>

## Related Classes

- [SchemaInterface](API-Schemas-SchemaInterface) (interface)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(string $className, array<SchemaProperty> $properties = [])
```

Create a new schema definition for a specific class.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/Schema.php#L31)


<br />

#### Parameters

| Name          | Type                                                 | Description                                          |
| ------------- | ---------------------------------------------------- | ---------------------------------------------------- |
| `$className`  | `string`                                             | The fully qualified class name this schema defines   |
| `$properties` | `array`&lt;[`SchemaProperty`](API-Schemas-SchemaProperty)&gt; | Array of schema properties to include in this schema |


<br />

### getClassName

```php
public function getClassName(): string
```

Get the fully qualified class name this schema defines.

This method returns the class name that this schema describes, which is used during validation and object instantiation to ensure the correct model class is created.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/Schema.php#L44)


<br />

#### Returns

`string` — The fully qualified class name for the model this schema defines


<br />

### getProperties

```php
public function getProperties(): array
```

Get all properties defined in this schema.

This method returns a comprehensive collection of all properties that make up this schema, including their validation rules, types, and default values. Each property defines how a specific field should be validated and processed.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/Schema.php#L53)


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/Schema.php#L62)


<br />

#### Parameters

| Name    | Type     | Description                          |
| ------- | -------- | ------------------------------------ |
| `$name` | `string` | The name of the property to retrieve |


<br />

#### Returns

[`SchemaProperty`](API-Schemas-SchemaProperty) &#124; `null` — The property definition if it exists, or null if the property is not defined in this schema
