
Represents metadata associated with OpenFGA authorization model components.

Metadata provides additional context and configuration information for authorization model elements. This includes module organization, relation-specific metadata, and source code information for debugging and development purposes.

Metadata helps with model organization, documentation, and tooling support for complex authorization models.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/MetadataInterface.php)


<p><br /></p>

## Implements

- [`ModelInterface`](API-Models-ModelInterface)
- `JsonSerializable`


<p><br /></p>

## Related Classes

- [Metadata](API-Models-Metadata) (implementation)


<p><br /></p>

## Methods

### getModule

```php
public function getModule(): string|null
```

Get the module name for this metadata.

Modules provide a way to organize and namespace authorization model components, similar to packages in programming languages. This helps with model organization and prevents naming conflicts in large authorization systems.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/MetadataInterface.php#L33)


<br />

#### Returns

`string` &#124; `null` — The module name, or null if not specified


<br />

### getRelations

```php
public function getRelations(): RelationMetadataCollection|null
```

Get the collection of relation metadata.

Relation metadata provides additional configuration and context for specific relations within a type definition. This can include documentation, constraints, or other relation-specific settings that enhance the authorization model.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/MetadataInterface.php#L45)


<br />

#### Returns

[`RelationMetadataCollection`](API-Models-Collections-RelationMetadataCollection) &#124; `null` — The relation metadata collection, or null if not specified


<br />

### getSourceInfo

```php
public function getSourceInfo(): SourceInfoInterface|null
```

Get the source code information for this metadata.

Source information provides debugging and development context by tracking where authorization model elements were defined. This is particularly useful for development tools and error reporting.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/MetadataInterface.php#L56)


<br />

#### Returns

[`SourceInfoInterface`](API-Models-SourceInfoInterface) &#124; `null` — The source information, or null if not available


<br />

### jsonSerialize

```php
public function jsonSerialize(): array
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/MetadataInterface.php#L62)


<br />

#### Returns

`array{module?: string, relations?: array<string, mixed>, source_info?: array{file?: string}}`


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
