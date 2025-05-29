# Userset


## Namespace
`OpenFGA\Models`

## Implements
* [UsersetInterface](UsersetInterface)
* JsonSerializable
* [ModelInterface](ModelInterface)

## Constants
| Name | Value | Description |
|------|-------|-------------|
| `OPENAPI_TYPE` | `&#039;Userset&#039;` |  |


## Methods
### getComputedUserset


```php
public function getComputedUserset(): ?OpenFGA\Models\ObjectRelationInterface
```



#### Returns
?[ObjectRelationInterface](ObjectRelationInterface)

### getDifference


```php
public function getDifference(): ?OpenFGA\Models\DifferenceV1Interface
```



#### Returns
?[DifferenceV1Interface](DifferenceV1Interface)

### getDirect


```php
public function getDirect(): ?object
```



#### Returns
?object

### getIntersection


```php
public function getIntersection(): ?OpenFGA\Models\Collections\UsersetsInterface
```



#### Returns
?[UsersetsInterface](UsersetsInterface)

### getTupleToUserset


```php
public function getTupleToUserset(): ?OpenFGA\Models\TupleToUsersetV1Interface
```



#### Returns
?[TupleToUsersetV1Interface](TupleToUsersetV1Interface)

### getUnion


```php
public function getUnion(): ?OpenFGA\Models\Collections\UsersetsInterface
```



#### Returns
?[UsersetsInterface](UsersetsInterface)

### jsonSerialize


```php
public function jsonSerialize(): array
```



#### Returns
array

### schema

*<small>Implements Models\UsersetInterface</small>*  

```php
public function schema(): OpenFGA\Schema\SchemaInterface
```



#### Returns
[SchemaInterface](SchemaInterface)

