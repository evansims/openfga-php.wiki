
Represents a set difference operation between two usersets. In authorization models, you sometimes need to grant access to one group of users while explicitly excluding another group. DifferenceV1 calculates the difference between a base userset and a subtract userset, effectively giving you &quot;all users in base except those in subtract.&quot; For example, you might want to grant access to all employees except those in a specific department, or all document viewers except the document owner.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Constants](#constants)
- [Methods](#methods)

- [`getBase()`](#getbase)
  - [`getSubtract()`](#getsubtract)
  - [`jsonSerialize()`](#jsonserialize)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Models`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/DifferenceV1.php)


<p><br /></p>

## Implements

- [`DifferenceV1Interface`](API-Models-DifferenceV1Interface)
- `JsonSerializable`
- [`ModelInterface`](API-Models-ModelInterface)


<p><br /></p>

## Related Classes

- [DifferenceV1Interface](API-Models-DifferenceV1Interface) (interface)


<p><br /></p>

## Constants

| Name            | Value           | Description |
| --------------- | --------------- | ----------- |
| `OPENAPI_MODEL` | `v1.Difference` |             |


<p><br /></p>

## Methods

### getBase

```php
public function getBase(): OpenFGA\Models\UsersetInterface

```

Get the base userset from which users will be subtracted. This represents the initial set of users or relationships from which the subtract userset will be removed to compute the final difference.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/DifferenceV1.php#L56)


<br />

#### Returns

[`UsersetInterface`](API-Models-UsersetInterface) — The base userset for the difference operation


<br />

### getSubtract

```php
public function getSubtract(): OpenFGA\Models\UsersetInterface

```

Get the userset of users to subtract from the base userset. This represents the set of users or relationships that should be removed from the base userset to compute the final result of the difference operation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/DifferenceV1.php#L65)


<br />

#### Returns

[`UsersetInterface`](API-Models-UsersetInterface) — The userset to subtract from the base


<br />

### jsonSerialize

```php
public function jsonSerialize(): array

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/DifferenceV1.php#L74)


<br />

#### Returns

`array`


<br />

### schema

*<small>Implements Models\DifferenceV1Interface</small>*

```php
public function schema(): SchemaInterface

```

Get the schema definition for this model. This method returns the schema that defines the structure, validation rules, and serialization behavior for this model class. The schema is used for data validation, transformation, and ensuring consistency across API operations with the OpenFGA service. Each model&#039;s schema defines: - Required and optional properties - Data types and format constraints - Nested object relationships - Validation rules and business logic constraints The schema system enables the SDK to automatically validate incoming data, transform between different representations, and ensure compliance with the OpenFGA API specification.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/ModelInterface.php#L52)


<br />

#### Returns

`SchemaInterface` — The schema definition containing validation rules and property specifications for this model
