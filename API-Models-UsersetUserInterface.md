
Defines the contract for userset user specifications.

A userset user represents a reference to users through a userset relationship, typically in the format "object#relation" where object is the entity and relation defines which users are included. This allows dynamic user groups based on relationships rather than static user lists.

Use this when you need to reference users through relationship-based groups in your authorization model.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetUserInterface.php)


<p><br /></p>

## Implements

- [`ModelInterface`](API-Models-ModelInterface)
- `JsonSerializable`


<p><br /></p>

## Related Classes

- [UsersetUser](API-Models-UsersetUser) (implementation)


<p><br /></p>

## Methods

### getId

```php
public function getId(): string
```

Get the object identifier in the userset reference.

This represents the specific object instance that the userset refers to. For example, in "group:eng#member," this would return "eng."

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetUserInterface.php#L30)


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetUserInterface.php#L40)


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetUserInterface.php#L50)


<br />

#### Returns

`string` — The object type


<br />

### jsonSerialize

```php
public function jsonSerialize(): array
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetUserInterface.php#L56)


<br />

#### Returns

`array{type: string, id: string, relation: string}`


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
