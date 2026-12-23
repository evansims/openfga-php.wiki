
Represents a type definition in your authorization model.

A TypeDefinition defines an object type (like "document," "folder," "user") and specifies the relations that can exist for objects of this type. Each relation defines how users can be related to objects, such as "owner," "editor," or "viewer" relationships.

Use this when defining the schema of object types and their allowed relationships in your authorization model.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Constants](#constants)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`getMetadata()`](#getmetadata)
  - [`getRelations()`](#getrelations)
  - [`getType()`](#gettype)
  - [`jsonSerialize()`](#jsonserialize)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Models`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/TypeDefinition.php)


<p><br /></p>

## Implements

- [`TypeDefinitionInterface`](API-Models-TypeDefinitionInterface)
- `JsonSerializable`
- [`ModelInterface`](API-Models-ModelInterface)


<p><br /></p>

## Related Classes

- [TypeDefinitionInterface](API-Models-TypeDefinitionInterface) (interface)
- [TypeDefinitions](API-Models-Collections-TypeDefinitions) (collection)


<p><br /></p>

## Constants

| Name            | Value            | Description |
| --------------- | ---------------- | ----------- |
| `OPENAPI_MODEL` | `TypeDefinition` |             |


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(
    string $type,
    TypeDefinitionRelationsInterface|null $relations = null,
    MetadataInterface|null $metadata = null,
)
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/TypeDefinition.php#L34)


<br />

#### Parameters

| Name         | Type                                                                                                          | Description                                                                                               |
| ------------ | ------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `$type`      | `string`                                                                                                      | The object type this definition is for, for example `'document'`                                          |
| `$relations` | [`TypeDefinitionRelationsInterface`](API-Models-Collections-TypeDefinitionRelationsInterface) &#124; `null` | The type's relations by name, each with the userset that has it, or null for none                         |
| `$metadata`  | [`MetadataInterface`](API-Models-MetadataInterface) &#124; `null`                                                     | The metadata of each relation, and the module and source file when the model is modular, or null for none |


<br />

### getMetadata

```php
public function getMetadata(): ?OpenFGA\Models\MetadataInterface
```

Get the metadata associated with this type definition.

Metadata provides additional context, documentation, and configuration information for the type definition. This can include source file information, module details, and other development-time context.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/TypeDefinition.php#L61)


<br />

#### Returns

[`MetadataInterface`](API-Models-MetadataInterface) &#124; `null` — The metadata, or null if not specified


<br />

### getRelations

```php
public function getRelations(): ?OpenFGA\Models\Collections\TypeDefinitionRelationsInterface
```

Get the collection of relations defined for this type.

Relations define the authorized relationships that can exist between objects of this type and other entities in the system.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/TypeDefinition.php#L70)


<br />

#### Returns

[`TypeDefinitionRelationsInterface`](API-Models-Collections-TypeDefinitionRelationsInterface) &#124; `null` — The relations collection or null if no relations are defined


<br />

### getType

```php
public function getType(): string
```

Get the name of this type.

The type name uniquely identifies this type definition within the authorization model. Common examples include "user," "document," "folder," "organization," etc.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/TypeDefinition.php#L79)


<br />

#### Returns

`string` — The unique type name


<br />

### jsonSerialize

```php
public function jsonSerialize(): array
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/TypeDefinition.php#L88)


<br />

#### Returns

`array`&lt;`string`, `mixed`&gt;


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/TypeDefinition.php#L45)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition containing validation rules and property specifications for this model
