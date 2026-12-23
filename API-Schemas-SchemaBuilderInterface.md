
Interface for building schema definitions using the builder pattern.

This interface provides a fluent API for constructing schema definitions that describe the structure and validation rules for OpenFGA model objects. The builder pattern allows for easy, readable schema creation with method chaining.

Schema builders support all common data types including strings, integers, booleans, dates, arrays, and complex objects. Each property can be configured with validation rules such as required status, default values, format constraints, and enumeration restrictions.

Example usage:

```php
$schema = $builder
    ->string('name', required: true)
    ->integer('age', required: false, default: 0)
    ->object('address', Address::class, required: true)
    ->register();
```

The built schemas are automatically registered in the SchemaRegistry for use during validation and object transformation throughout the OpenFGA system.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [`array()`](#array)
  - [`boolean()`](#boolean)
  - [`date()`](#date)
  - [`datetime()`](#datetime)
  - [`integer()`](#integer)
  - [`number()`](#number)
  - [`object()`](#object)
  - [`register()`](#register)
  - [`string()`](#string)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Schemas`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Schemas/SchemaBuilderInterface.php)


<p><br /></p>

## Related Classes

- [SchemaBuilder](API-Schemas-SchemaBuilder) (implementation)


<p><br /></p>

## Methods

### array

```php
public function array(
    string $name,
    array $items,
    bool $required = false,
    mixed $default = null,
): self
```

Add an array property to the schema.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/SchemaBuilderInterface.php#L46)


<br />

#### Parameters

| Name        | Type                                            | Description                           |
| ----------- | ----------------------------------------------- | ------------------------------------- |
| `$name`     | `string`                                        | The property name                     |
| `$items`    | `array{type: string, className?: class-string}` | Array item type specification         |
| `$required` | `bool`                                          | Whether the property is required      |
| `$default`  | `mixed`                                         | Default value for optional properties |


<br />

#### Returns

`self` — Returns the builder instance for method chaining


<br />

### boolean

```php
public function boolean(string $name, bool $required = false, mixed|null $default = null): self
```

Add a boolean property to the schema.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/SchemaBuilderInterface.php#L56)


<br />

#### Parameters

| Name        | Type                  | Description                           |
| ----------- | --------------------- | ------------------------------------- |
| `$name`     | `string`              | The property name                     |
| `$required` | `bool`                | Whether the property is required      |
| `$default`  | `mixed` &#124; `null` | Default value for optional properties |


<br />

#### Returns

`self` — Returns the builder instance for method chaining


<br />

### date

```php
public function date(string $name, bool $required = false, mixed|null $default = null): self
```

Add a date property to the schema.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/SchemaBuilderInterface.php#L66)


<br />

#### Parameters

| Name        | Type                  | Description                           |
| ----------- | --------------------- | ------------------------------------- |
| `$name`     | `string`              | The property name                     |
| `$required` | `bool`                | Whether the property is required      |
| `$default`  | `mixed` &#124; `null` | Default value for optional properties |


<br />

#### Returns

`self` — Returns the builder instance for method chaining


<br />

### datetime

```php
public function datetime(string $name, bool $required = false, mixed|null $default = null): self
```

Add a datetime property to the schema.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/SchemaBuilderInterface.php#L76)


<br />

#### Parameters

| Name        | Type                  | Description                           |
| ----------- | --------------------- | ------------------------------------- |
| `$name`     | `string`              | The property name                     |
| `$required` | `bool`                | Whether the property is required      |
| `$default`  | `mixed` &#124; `null` | Default value for optional properties |


<br />

#### Returns

`self` — Returns the builder instance for method chaining


<br />

### integer

```php
public function integer(string $name, bool $required = false, mixed|null $default = null): self
```

Add an integer property to the schema.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/SchemaBuilderInterface.php#L86)


<br />

#### Parameters

| Name        | Type                  | Description                           |
| ----------- | --------------------- | ------------------------------------- |
| `$name`     | `string`              | The property name                     |
| `$required` | `bool`                | Whether the property is required      |
| `$default`  | `mixed` &#124; `null` | Default value for optional properties |


<br />

#### Returns

`self` — Returns the builder instance for method chaining


<br />

### number

```php
public function number(string $name, bool $required = false, mixed|null $default = null): self
```

Add a number (float) property to the schema.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/SchemaBuilderInterface.php#L96)


<br />

#### Parameters

| Name        | Type                  | Description                           |
| ----------- | --------------------- | ------------------------------------- |
| `$name`     | `string`              | The property name                     |
| `$required` | `bool`                | Whether the property is required      |
| `$default`  | `mixed` &#124; `null` | Default value for optional properties |


<br />

#### Returns

`self` — Returns the builder instance for method chaining


<br />

### object

```php
public function object(string $name, string $className, bool $required = false): self
```

Add an object property to the schema.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/SchemaBuilderInterface.php#L106)


<br />

#### Parameters

| Name         | Type           | Description                            |
| ------------ | -------------- | -------------------------------------- |
| `$name`      | `string`       | The property name                      |
| `$className` | `class-string` | The class name for the object property |
| `$required`  | `bool`         | Whether the property is required       |


<br />

#### Returns

`self` — Returns the builder instance for method chaining


<br />

### register

```php
public function register(): Schema
```

Build and register the schema.

Creates a Schema instance with all defined properties and registers it in the SchemaRegistry for use in validation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/SchemaBuilderInterface.php#L116)


<br />

#### Returns

[`Schema`](API-Schemas-Schema) — The built and registered schema


<br />

### string

```php
public function string(
    string $name,
    bool $required = false,
    string|null $format = null,
    array<string>|null $enum = null,
    mixed $default = null,
): self
```

Add a string property to the schema.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/SchemaBuilderInterface.php#L128)


<br />

#### Parameters

| Name        | Type                                  | Description                                               |
| ----------- | ------------------------------------- | --------------------------------------------------------- |
| `$name`     | `string`                              | The property name                                         |
| `$required` | `bool`                                | Whether the property is required                          |
| `$format`   | `string` &#124; `null`                | String format constraint (for example 'date', 'datetime') |
| `$enum`     | `array`&lt;`string`&gt; &#124; `null` | Array of allowed string values                            |
| `$default`  | `mixed`                               | Default value for optional properties                     |


<br />

#### Returns

`self` — Returns the builder instance for method chaining
