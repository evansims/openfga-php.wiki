
Represents a specific user object with type and identifier.

A UserObject provides a structured way to represent users in your authorization system with both a type (like "user," "service," "bot") and a unique identifier. This allows for clear categorization of different kinds of entities that can have permissions in your system.

Use this when you need to represent users in a structured format rather than simple string identifiers.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Constants](#constants)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`getId()`](#getid)
  - [`getType()`](#gettype)
  - [`jsonSerialize()`](#jsonserialize)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Models`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/UserObject.php)


<p><br /></p>

## Implements

- [`UserObjectInterface`](API-Models-UserObjectInterface)
- `Stringable`
- `JsonSerializable`
- [`ModelInterface`](API-Models-ModelInterface)


<p><br /></p>

## Related Classes

- [UserObjectInterface](API-Models-UserObjectInterface) (interface)


<p><br /></p>

## Constants

| Name            | Value        | Description |
| --------------- | ------------ | ----------- |
| `OPENAPI_MODEL` | `UserObject` |             |


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(string $type, string $id)
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UserObject.php#L31)


<br />

#### Parameters

| Name    | Type     | Description                              |
| ------- | -------- | ---------------------------------------- |
| `$type` | `string` | The type of the user object              |
| `$id`   | `string` | The unique identifier of the user object |


<br />

### getId

```php
public function getId(): string
```

Get the unique identifier of the user object.

The ID is unique within the context of the object type and represents the specific instance of the typed object.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UserObject.php#L69)


<br />

#### Returns

`string` — The object identifier


<br />

### getType

```php
public function getType(): string
```

Get the type of the user object.

The type defines the category or class of the object (for example 'user', 'group', 'organization') and must be defined in the authorization model.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UserObject.php#L78)


<br />

#### Returns

`string` — The object type


<br />

### jsonSerialize

```php
public function jsonSerialize(): array
```

Serialize the user object to its JSON representation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UserObject.php#L87)


<br />

#### Returns

`array{type: string, id: string}` — The serialized user object data


<br />

### schema

```php
public static function schema(): OpenFGA\Schemas\SchemaInterface
```

Get the schema definition for this model.

This method returns the schema that defines the structure, validation rules, and serialization behavior for this model class. The schema is used for data validation, transformation, and ensuring consistency across API operations with the OpenFGA service.

Each model's schema defines:

- Required and optional properties
- Data types and format constraints
- Nested object relationships
- Validation rules and business logic constraints

The schema system enables the SDK to automatically validate incoming data, transform between different representations, and ensure compliance with the OpenFGA API specification.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UserObject.php#L54)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition containing validation rules and property specifications for this model
