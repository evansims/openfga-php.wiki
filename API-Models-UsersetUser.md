
Represents a user reference through a userset relationship.

UsersetUser defines a user specification in the format "object#relation" where users are identified through their relationship to an object rather than direct user identifiers. This enables dynamic user groups based on relationships.

Use this when you need to reference users through relationship-based groups rather than explicit user lists.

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
  - [`getRelation()`](#getrelation)
  - [`getType()`](#gettype)
  - [`jsonSerialize()`](#jsonserialize)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Models`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetUser.php)


<p><br /></p>

## Implements

- [`UsersetUserInterface`](API-Models-UsersetUserInterface)
- `JsonSerializable`
- [`ModelInterface`](API-Models-ModelInterface)


<p><br /></p>

## Related Classes

- [UsersetUserInterface](API-Models-UsersetUserInterface) (interface)


<p><br /></p>

## Constants

| Name            | Value         | Description |
| --------------- | ------------- | ----------- |
| `OPENAPI_MODEL` | `UsersetUser` |             |


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(string $type, string $id, string $relation)
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetUser.php#L32)


<br />

#### Parameters

| Name        | Type     | Description                               |
| ----------- | -------- | ----------------------------------------- |
| `$type`     | `string` | The type of the userset user              |
| `$id`       | `string` | The unique identifier of the userset user |
| `$relation` | `string` | The relation for the userset user         |


<br />

### getId

```php
public function getId(): string
```

Get the object identifier in the userset reference.

This represents the specific object instance that the userset refers to. For example, in "group:eng#member," this would return "eng."

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetUser.php#L59)


<br />

#### Returns

`string` — The object identifier


<br />

### getRelation

```php
public function getRelation(): string
```

Get the relation name in the userset reference.

This represents the specific relation on the referenced object that defines the userset. For example, in "group:eng#member," this would return "member."

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetUser.php#L68)


<br />

#### Returns

`string` — The relation name


<br />

### getType

```php
public function getType(): string
```

Get the object type in the userset reference.

This represents the type of object that the userset refers to. For example, in "group:eng#member," this would return "group."

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetUser.php#L77)


<br />

#### Returns

`string` — The object type


<br />

### jsonSerialize

```php
public function jsonSerialize(): array
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetUser.php#L86)


<br />

#### Returns

`array{type: string, id: string, relation: string}`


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetUser.php#L43)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition containing validation rules and property specifications for this model
