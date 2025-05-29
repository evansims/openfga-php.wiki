# Node


## Namespace
`OpenFGA\Models`

## Implements
* [NodeInterface](NodeInterface)
* JsonSerializable
* [ModelInterface](ModelInterface)

## Constants
| Name | Value | Description |
|------|-------|-------------|
| `OPENAPI_MODEL` | `&#039;Node&#039;` |  |


## Methods
### getDifference


```php
public function getDifference(): ?OpenFGA\Models\UsersetTreeDifferenceInterface
```



#### Returns
?[UsersetTreeDifferenceInterface](UsersetTreeDifferenceInterface)

### getIntersection


```php
public function getIntersection(): ?OpenFGA\Models\NodeInterface
```



#### Returns
?[NodeInterface](NodeInterface)

### getLeaf


```php
public function getLeaf(): ?OpenFGA\Models\LeafInterface
```



#### Returns
?[LeafInterface](LeafInterface)

### getName


```php
public function getName(): string
```



#### Returns
string

### getUnion


```php
public function getUnion(): ?OpenFGA\Models\NodeInterface
```



#### Returns
?[NodeInterface](NodeInterface)

### jsonSerialize


```php
public function jsonSerialize(): array
```



#### Returns
array

### schema

*<small>Implements Models\NodeInterface</small>*  

```php
public function schema(): OpenFGA\Schema\SchemaInterface
```



#### Returns
[SchemaInterface](SchemaInterface)

