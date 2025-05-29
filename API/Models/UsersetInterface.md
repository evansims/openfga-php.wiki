# UsersetInterface


## Namespace
`OpenFGA\Models`

## Implements
* [ModelInterface](ModelInterface)
* JsonSerializable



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
public function getIntersection(): null|UsersetsInterface<UsersetInterface>
```



#### Returns
null | UsersetsInterface&lt;[UsersetInterface](UsersetInterface)&gt;

### getTupleToUserset


```php
public function getTupleToUserset(): ?OpenFGA\Models\TupleToUsersetV1Interface
```



#### Returns
?[TupleToUsersetV1Interface](TupleToUsersetV1Interface)

### getUnion


```php
public function getUnion(): null|UsersetsInterface<UsersetInterface>
```



#### Returns
null | UsersetsInterface&lt;[UsersetInterface](UsersetInterface)&gt;

### jsonSerialize


```php
public function jsonSerialize(): array
```



#### Returns
array

