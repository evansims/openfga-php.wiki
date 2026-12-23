
Represents the subject side of an AuthZEN subject search: the type of subject you want back.

A subject search asks which subjects of a type may perform an action on a resource, so the filter needs only that type. An id may be sent, but the search ignores it.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [`getId()`](#getid)
  - [`getProperties()`](#getproperties)
  - [`getType()`](#gettype)
  - [`jsonSerialize()`](#jsonserialize)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\AuthZen\Models`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/SubjectFilterInterface.php)


<p><br /></p>

## Implements

- [`ModelInterface`](API-Models-ModelInterface)
- `JsonSerializable`


<p><br /></p>

## Related Classes

- [SubjectFilter](API-AuthZen-Models-SubjectFilter) (implementation)


<p><br /></p>

## Methods

### getId

```php
public function getId(): string|null
```

Get the subject identifier sent with the filter.

The AuthZEN search ignores it; the filter matches every subject of its type.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/SubjectFilterInterface.php#L32)


<br />

#### Returns

`string` &#124; `null` — The identifier, for example `'anne'`, or null when none was given


<br />

### getProperties

```php
public function getProperties(): array<string, mixed>|null
```

Get the attributes sent with the filter.

Properties carry extra facts about the filter, such as `['department' => 'sales']`. They are always sent as a JSON object, `{}` included.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/SubjectFilterInterface.php#L44)


<br />

#### Returns

`array`&lt;`string`, `mixed`&gt; &#124; `null` — The properties, or null when none were given


<br />

### getType

```php
public function getType(): string
```

Get the type of subject the search returns.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/SubjectFilterInterface.php#L53)


<br />

#### Returns

`string` — The type, for example `'user'`


<br />

### jsonSerialize

```php
public function jsonSerialize(): array<string, mixed>
```

Serialize the filter for JSON encoding.

The filter is written as its type and, when they are set, its id and properties; properties are always written as a JSON object.

[View source](https://github.com/evansims/openfga-php/blob/main/src/AuthZen/Models/SubjectFilterInterface.php#L66)


<br />

#### Returns

`array`&lt;`string`, `mixed`&gt; — The serialized filter, for example `['type' => 'user']`


<br />

### schema

```php
public static function schema(): SchemaInterface
```

Get the schema definition for this model.

This method returns the schema that defines the structure, validation rules, and serialization behavior for this model class. The schema is used for data validation, transformation, and ensuring consistency across API operations with the OpenFGA service.

Each model's schema defines:

- Required and optional properties
- Data types and format constraints
- Nested object relationships
- Validation rules and business logic constraints

The schema system enables the SDK to automatically validate incoming data, transform between different representations, and ensure compliance with the OpenFGA API specification.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/ModelInterface.php#L52)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition containing validation rules and property specifications for this model
