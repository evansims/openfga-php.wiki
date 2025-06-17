
Represents a single property definition within a schema. This class defines the validation rules, type information, and metadata for individual properties of OpenFGA model objects. Each property specifies how a field should be validated, transformed, and mapped during object creation. Properties support various data types including primitives (string, int, bool), complex objects, arrays, and collections, with optional validation constraints such as required status, default values, format restrictions, and enumeration limits.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`getClassName()`](#getclassname)
  - [`getDefault()`](#getdefault)
  - [`getEnum()`](#getenum)
  - [`getFormat()`](#getformat)
  - [`getItems()`](#getitems)
  - [`getName()`](#getname)
  - [`getParameterName()`](#getparametername)
  - [`getType()`](#gettype)
  - [`isRequired()`](#isrequired)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Schemas`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Schemas-SchemaProperty.php)


<p><br /></p>

## Implements

- [`SchemaPropertyInterface`](SchemaPropertyInterface)


<p><br /></p>

## Related Classes

- [SchemaPropertyInterface](Schemas-SchemaPropertyInterface) (interface)


<p><br /></p>

## Methods


<br />

### getClassName

```php
public function getClassName(): ?string

```

Get the fully qualified class name for object types.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas-SchemaProperty.php#L53)


<br />

#### Returns

`string` &#124; `null`


<br />

### getDefault

```php
public function getDefault(): mixed

```

Get the default value to use when property is missing.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas-SchemaProperty.php#L62)


<br />

#### Returns

`mixed` — Default value for optional properties


<br />

### getEnum

```php
public function getEnum(): ?array

```

Get the array of allowed values for enumeration validation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas-SchemaProperty.php#L71)


<br />

#### Returns

`array` &#124; `null` — Array of allowed values or null if not an enumeration


<br />

### getFormat

```php
public function getFormat(): ?string

```

Get the additional format constraint for this property.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas-SchemaProperty.php#L80)


<br />

#### Returns

`string` &#124; `null` — Format constraint (for example &#039;date&#039;, &#039;datetime&#039;) or null if none


<br />

### getItems

```php
public function getItems(): ?array

```

Get the type specification for array items.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas-SchemaProperty.php#L89)


<br />

#### Returns

`array` &#124; `null`


<br />

### getName

```php
public function getName(): string

```

Get the property name as it appears in the data.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas-SchemaProperty.php#L98)


<br />

#### Returns

`string` — The property name


<br />

### getParameterName

```php
public function getParameterName(): ?string

```

Get the alternative parameter name for constructor mapping.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas-SchemaProperty.php#L107)


<br />

#### Returns

`string` &#124; `null` — Alternative parameter name or null if using default mapping


<br />

### getType

```php
public function getType(): string

```

Get the data type for this property.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas-SchemaProperty.php#L116)


<br />

#### Returns

`string` — The data type (string, integer, boolean, array, object, etc.)


<br />

### isRequired

```php
public function isRequired(): bool

```

Check if this property is required for validation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Schemas-SchemaProperty.php#L125)


<br />

#### Returns

`bool` — True if the property is required, false otherwise
