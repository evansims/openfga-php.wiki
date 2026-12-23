
Fluent builder for creating JSON schemas for data validation and transformation.

This builder provides a fluent API for defining validation schemas for model classes, supporting various data types, formats, and validation constraints. It's used internally by the SDK to validate API responses and ensure data integrity.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [Constructor](#constructor)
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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Schemas/SchemaBuilder.php)


<p><br /></p>

## Implements

- [`SchemaBuilderInterface`](API-Schemas-SchemaBuilderInterface)


<p><br /></p>

## Related Classes

- [SchemaBuilderInterface](API-Schemas-SchemaBuilderInterface) (interface)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(string $className)
```

Create a new schema builder for the specified class.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/SchemaBuilder.php#L30)


<br />

#### Parameters

| Name         | Type           | Description                                          |
| ------------ | -------------- | ---------------------------------------------------- |
| `$className` | `class-string` | The fully qualified class name to build a schema for |


<br />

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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/SchemaBuilder.php#L39)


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
public function boolean(string $name, bool $required = false, mixed $default = null): self
```

Add a boolean property to the schema.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/SchemaBuilder.php#L56)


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
public function date(string $name, bool $required = false, mixed $default = null): self
```

Add a date property to the schema.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/SchemaBuilder.php#L72)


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
public function datetime(string $name, bool $required = false, mixed $default = null): self
```

Add a datetime property to the schema.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/SchemaBuilder.php#L89)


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
public function integer(string $name, bool $required = false, mixed $default = null): self
```

Add an integer property to the schema.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/SchemaBuilder.php#L106)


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
public function number(string $name, bool $required = false, mixed $default = null): self
```

Add a number (float) property to the schema.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/SchemaBuilder.php#L122)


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/SchemaBuilder.php#L138)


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
public function register(): OpenFGA\Schemas\Schema
```

Build and register the schema.

Creates a Schema instance with all defined properties and registers it in the SchemaRegistry for use in validation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/SchemaBuilder.php#L154)


<br />

#### Returns

[`Schema`](API-Schemas-Schema) — The built and registered schema


<br />

### string

```php
public function string(
    string $name,
    bool $required = false,
    ?string $format = null,
    ?array $enum = null,
    mixed $default = null,
): self
```

Add a string property to the schema.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas/SchemaBuilder.php#L166)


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
