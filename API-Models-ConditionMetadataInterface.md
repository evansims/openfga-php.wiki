
Defines metadata information for conditions in OpenFGA authorization models.

ConditionMetadata provides organizational and debugging information about conditions, including the module where they're defined and source file information. This helps with model analysis, debugging, and development tooling when working with complex authorization conditions.

Use this interface when building tools that need to inspect or manipulate condition metadata in authorization models.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [`getModule()`](#getmodule)
  - [`getSourceInfo()`](#getsourceinfo)
  - [`jsonSerialize()`](#jsonserialize)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Models`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/ConditionMetadataInterface.php)


<p><br /></p>

## Implements

- [`ModelInterface`](API-Models-ModelInterface)
- `JsonSerializable`


<p><br /></p>

## Related Classes

- [ConditionMetadata](API-Models-ConditionMetadata) (implementation)


<p><br /></p>

## Methods

### getModule

```php
public function getModule(): string
```

Get the module name where the condition is defined.

This provides organizational information about which module or namespace contains the condition definition, helping with debugging and understanding the model structure.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/ConditionMetadataInterface.php#L31)


<br />

#### Returns

`string` — The module name containing the condition


<br />

### getSourceInfo

```php
public function getSourceInfo(): SourceInfoInterface
```

Get source file information for debugging and tooling.

This provides information about the source file where the condition was originally defined, which is useful for development tools, debugging, and error reporting.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/ConditionMetadataInterface.php#L42)


<br />

#### Returns

[`SourceInfoInterface`](API-Models-SourceInfoInterface) — The source file information


<br />

### jsonSerialize

```php
public function jsonSerialize(): array
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/ConditionMetadataInterface.php#L48)


<br />

#### Returns

`array{module: string, source_info: array{file: string}}`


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
