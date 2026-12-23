
Represents a node in the authorization evaluation tree structure.

When OpenFGA evaluates complex authorization rules, it builds a tree of nodes representing different evaluation paths. Each node can contain unions, intersections, differences, or leaf computations that contribute to the final authorization decision.

This is the fundamental building block for representing how authorization decisions are computed and provides insight into the evaluation process.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Constants](#constants)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`getDifference()`](#getdifference)
  - [`getIntersection()`](#getintersection)
  - [`getLeaf()`](#getleaf)
  - [`getName()`](#getname)
  - [`getUnion()`](#getunion)
  - [`jsonSerialize()`](#jsonserialize)
  - [`schema()`](#schema)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Models`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/Node.php)


<p><br /></p>

## Implements

- [`NodeInterface`](API-Models-NodeInterface)
- `JsonSerializable`
- [`ModelInterface`](API-Models-ModelInterface)


<p><br /></p>

## Related Classes

- [NodeInterface](API-Models-NodeInterface) (interface)
- [Nodes](API-Models-Collections-Nodes) (collection)


<p><br /></p>

## Constants

| Name            | Value  | Description |
| --------------- | ------ | ----------- |
| `OPENAPI_MODEL` | `Node` |             |


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(
    string $name,
    LeafInterface|null $leaf = null,
    UsersetTreeDifferenceInterface|null $difference = null,
    NodeInterface|NodeUnionInterface|null $union = null,
    NodeInterface|NodeUnionInterface|null $intersection = null,
)
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Node.php#L33)


<br />

#### Parameters

| Name            | Type                                                                                                   | Description                     |
| --------------- | ------------------------------------------------------------------------------------------------------ | ------------------------------- |
| `$name`         | `string`                                                                                               | The name of the node            |
| `$leaf`         | [`LeafInterface`](API-Models-LeafInterface) &#124; `null`                                                      | Optional leaf node              |
| `$difference`   | [`UsersetTreeDifferenceInterface`](API-Models-UsersetTreeDifferenceInterface) &#124; `null`                    | Optional difference operation   |
| `$union`        | [`NodeInterface`](API-Models-NodeInterface) &#124; [`NodeUnionInterface`](API-Models-NodeUnionInterface) &#124; `null` | Optional union operation        |
| `$intersection` | [`NodeInterface`](API-Models-NodeInterface) &#124; [`NodeUnionInterface`](API-Models-NodeUnionInterface) &#124; `null` | Optional intersection operation |


<br />

### getDifference

```php
public function getDifference(): ?OpenFGA\Models\UsersetTreeDifferenceInterface
```

Get the difference operation for this node.

The difference operation represents a set subtraction where users from one set are excluded from another set.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Node.php#L64)


<br />

#### Returns

[`UsersetTreeDifferenceInterface`](API-Models-UsersetTreeDifferenceInterface) &#124; `null` — The difference operation or null if not applicable


<br />

### getIntersection

```php
public function getIntersection(): OpenFGA\Models\NodeInterface|OpenFGA\Models\NodeUnionInterface|null
```

Get the intersection operation for this node.

The intersection operation represents the common elements between multiple usersets in the authorization tree.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Node.php#L73)


<br />

#### Returns

[`NodeInterface`](API-Models-NodeInterface) &#124; [`NodeUnionInterface`](API-Models-NodeUnionInterface) &#124; `null` — The intersection node or null if not applicable


<br />

### getLeaf

```php
public function getLeaf(): ?OpenFGA\Models\LeafInterface
```

Get the leaf node if this is a terminal node.

Leaf nodes represent the actual users, computed usersets, or tuple-to-userset relationships at the end of the evaluation tree.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Node.php#L82)


<br />

#### Returns

[`LeafInterface`](API-Models-LeafInterface) &#124; `null` — The leaf node or null if this is not a leaf


<br />

### getName

```php
public function getName(): string
```

Get the name identifier for this node.

The name is used to identify the node within the authorization model and corresponds to relation names or other identifiers.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Node.php#L91)


<br />

#### Returns

`string` — The node name


<br />

### getUnion

```php
public function getUnion(): OpenFGA\Models\NodeInterface|OpenFGA\Models\NodeUnionInterface|null
```

Get the union operation for this node.

The union operation represents the combination of multiple usersets where users from any of the sets are included in the result.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Node.php#L100)


<br />

#### Returns

[`NodeInterface`](API-Models-NodeInterface) &#124; [`NodeUnionInterface`](API-Models-NodeUnionInterface) &#124; `null` — The union node or null if not applicable


<br />

### jsonSerialize

```php
public function jsonSerialize(): array
```

Serialize the node to its JSON representation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Node.php#L109)


<br />

#### Returns

`array`&lt;`string`, `mixed`&gt; — The serialized node data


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/Node.php#L46)


<br />

#### Returns

[`SchemaInterface`](API-Schemas-SchemaInterface) — The schema definition containing validation rules and property specifications for this model
