
Represents a node in a userset tree structure. Nodes are fundamental building blocks in OpenFGA&#039;s authorization model that represent different types of relationships and operations within the access control evaluation tree.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`getDifference()`](#getdifference)
  - [`getIntersection()`](#getintersection)
  - [`getLeaf()`](#getleaf)
  - [`getName()`](#getname)
  - [`getUnion()`](#getunion)
  - [`jsonSerialize()`](#jsonserialize)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Models`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Models/NodeInterface.php)


<p><br /></p>

## Implements

- [`ModelInterface`](API-Models-ModelInterface)
- `JsonSerializable`


<p><br /></p>

## Related Classes

- [Node](API-Models-Node) (implementation)


<p><br /></p>

## Methods

### getDifference

```php
public function getDifference(): ?OpenFGA\Models\UsersetTreeDifferenceInterface

```

Get the difference operation for this node. The difference operation represents a set subtraction where users from one set are excluded from another set.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/NodeInterface.php#L26)


<br />

#### Returns

[`UsersetTreeDifferenceInterface`](API-Models-UsersetTreeDifferenceInterface) &#124; `null`


<br />

### getIntersection

```php
public function getIntersection(): NodeUnionInterface|self|null

```

Get the intersection operation for this node. The intersection operation represents the common elements between multiple usersets in the authorization tree.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/NodeInterface.php#L36)


<br />

#### Returns

[`NodeUnionInterface`](API-Models-NodeUnionInterface) &#124; `self` &#124; `null` — The intersection node or null if not applicable


<br />

### getLeaf

```php
public function getLeaf(): ?OpenFGA\Models\LeafInterface

```

Get the leaf node if this is a terminal node. Leaf nodes represent the actual users, computed usersets, or tuple-to-userset relationships at the end of the evaluation tree.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/NodeInterface.php#L46)


<br />

#### Returns

[`LeafInterface`](API-Models-LeafInterface) &#124; `null`


<br />

### getName

```php
public function getName(): string

```

Get the name identifier for this node. The name is used to identify the node within the authorization model and corresponds to relation names or other identifiers.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/NodeInterface.php#L56)


<br />

#### Returns

`string` — The node name


<br />

### getUnion

```php
public function getUnion(): NodeUnionInterface|self|null

```

Get the union operation for this node. The union operation represents the combination of multiple usersets where users from any of the sets are included in the result.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/NodeInterface.php#L66)


<br />

#### Returns

[`NodeUnionInterface`](API-Models-NodeUnionInterface) &#124; `self` &#124; `null` — The union node or null if not applicable


<br />

### jsonSerialize

```php
public function jsonSerialize(): array<string, mixed>

```

Serialize the node to its JSON representation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Models/NodeInterface.php#L74)


<br />

#### Returns

`array`&lt;`string`, `mixed`&gt; — The serialized node data
