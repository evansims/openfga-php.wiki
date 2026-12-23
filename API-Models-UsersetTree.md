
Represents the evaluation tree for determining user access.

When OpenFGA evaluates whether a user has access to an object, it builds a tree structure showing all the authorization paths that were considered. The UsersetTree contains this evaluation tree with a root node that represents the starting point of the access evaluation.

This is primarily used for debugging authorization decisions and understanding why access was granted or denied in complex permission scenarios.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Constants](#constants)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`getRoot()`](#getroot)
  - [`jsonSerialize()`](#jsonserialize)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Models`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetTree.php)


<p><br /></p>

## Implements

- [`UsersetTreeInterface`](API-Models-UsersetTreeInterface)
- `JsonSerializable`
- [`ModelInterface`](API-Models-ModelInterface)


<p><br /></p>

## Related Classes

- [UsersetTreeInterface](API-Models-UsersetTreeInterface) (interface)


<p><br /></p>

## Constants

| Name            | Value         | Description |
| --------------- | ------------- | ----------- |
| `OPENAPI_MODEL` | `UsersetTree` |             |


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(NodeInterface $root)
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetTree.php#L30)


<br />

#### Parameters

| Name    | Type                                | Description                       |
| ------- | ----------------------------------- | --------------------------------- |
| `$root` | [`NodeInterface`](API-Models-NodeInterface) | The root node of the userset tree |


<br />

### getRoot

```php
public function getRoot(): OpenFGA\Models\NodeInterface
```

Get the root node of the userset tree structure.

This returns the top-level node that represents the entry point for userset expansion. The tree structure allows for complex authorization logic including unions, intersections, and difference operations.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetTree.php#L53)


<br />

#### Returns

[`NodeInterface`](API-Models-NodeInterface) — The root node of the userset tree


<br />

### jsonSerialize

```php
public function jsonSerialize(): array
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetTree.php#L62)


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/UsersetTree.php#L39)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition containing validation rules and property specifications for this model
