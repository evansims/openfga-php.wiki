
Contains metadata information about type definitions in your authorization model.

Metadata provides additional context about how your authorization types behave, including module information, relation constraints, and source details. This information helps with model validation, debugging, and understanding the structure of your authorization system.

Use this when you need insights into the properties and constraints of your authorization model's type definitions.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Constants](#constants)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`getModule()`](#getmodule)
  - [`getRelations()`](#getrelations)
  - [`getSourceInfo()`](#getsourceinfo)
  - [`jsonSerialize()`](#jsonserialize)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Models`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/Metadata.php)


<p><br /></p>

## Implements

- [`MetadataInterface`](API-Models-MetadataInterface)
- `JsonSerializable`
- [`ModelInterface`](API-Models-ModelInterface)


<p><br /></p>

## Related Classes

- [MetadataInterface](API-Models-MetadataInterface) (interface)


<p><br /></p>

## Constants

| Name            | Value      | Description |
| --------------- | ---------- | ----------- |
| `OPENAPI_MODEL` | `Metadata` |             |


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(
    string|null $module = null,
    RelationMetadataCollection|null $relations = null,
    SourceInfoInterface|null $sourceInfo = null,
)
```

Create new metadata for a type definition.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Metadata.php#L35)


<br />

#### Parameters

| Name          | Type                                                                                              | Description                               |
| ------------- | ------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| `$module`     | `string` &#124; `null`                                                                            | Optional module name for organization     |
| `$relations`  | [`RelationMetadataCollection`](API-Models-Collections-RelationMetadataCollection) &#124; `null` | Optional collection of relation metadata  |
| `$sourceInfo` | [`SourceInfoInterface`](API-Models-SourceInfoInterface) &#124; `null`                                     | Optional source information for debugging |


<br />

### getModule

```php
public function getModule(): ?string
```

Get the module name for this metadata.

Modules provide a way to organize and namespace authorization model components, similar to packages in programming languages. This helps with model organization and prevents naming conflicts in large authorization systems.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Metadata.php#L62)


<br />

#### Returns

`string` &#124; `null` — The module name, or null if not specified


<br />

### getRelations

```php
public function getRelations(): ?OpenFGA\Models\Collections\RelationMetadataCollection
```

Get the collection of relation metadata.

Relation metadata provides additional configuration and context for specific relations within a type definition. This can include documentation, constraints, or other relation-specific settings that enhance the authorization model.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Metadata.php#L71)


<br />

#### Returns

[`RelationMetadataCollection`](API-Models-Collections-RelationMetadataCollection) &#124; `null` — The relation metadata collection, or null if not specified


<br />

### getSourceInfo

```php
public function getSourceInfo(): ?OpenFGA\Models\SourceInfoInterface
```

Get the source code information for this metadata.

Source information provides debugging and development context by tracking where authorization model elements were defined. This is particularly useful for development tools and error reporting.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Metadata.php#L80)


<br />

#### Returns

[`SourceInfoInterface`](API-Models-SourceInfoInterface) &#124; `null` — The source information, or null if not available


<br />

### jsonSerialize

```php
public function jsonSerialize(): array
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Metadata.php#L89)


<br />

#### Returns

`array{module?: string, relations?: array<string, mixed>, source_info?: array{file?: string}}`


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Metadata.php#L46)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition containing validation rules and property specifications for this model
