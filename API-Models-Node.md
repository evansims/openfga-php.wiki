

## Namespace
`OpenFGA\Models`

## Implements
* [NodeInterface](Models-NodeInterface)
* JsonSerializable
* [ModelInterface](Models-ModelInterface)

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
?[UsersetTreeDifferenceInterface](Models-UsersetTreeDifferenceInterface)

### getIntersection


```php
public function getIntersection(): ?OpenFGA\Models\NodeInterface
```



#### Returns
?[NodeInterface](Models-NodeInterface)

### getLeaf


```php
public function getLeaf(): ?OpenFGA\Models\LeafInterface
```



#### Returns
?[LeafInterface](Models-LeafInterface)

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
?[NodeInterface](Models-NodeInterface)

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
[SchemaInterface](Schema-SchemaInterface)

