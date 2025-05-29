# Leaf


## Namespace
`OpenFGA\Models`

## Implements
* [LeafInterface](LeafInterface)
* JsonSerializable
* [ModelInterface](ModelInterface)

## Constants
| Name | Value | Description |
|------|-------|-------------|
| `OPENAPI_MODEL` | `&#039;Leaf&#039;` |  |


## Methods
### getComputed


```php
public function getComputed(): ?OpenFGA\Models\ComputedInterface
```



#### Returns
?[ComputedInterface](ComputedInterface)

### getTupleToUserset


```php
public function getTupleToUserset(): ?OpenFGA\Models\UsersetTreeTupleToUsersetInterface
```



#### Returns
?[UsersetTreeTupleToUsersetInterface](UsersetTreeTupleToUsersetInterface)

### getUsers


```php
public function getUsers(): ?OpenFGA\Models\Collections\UsersListInterface
```



#### Returns
?[UsersListInterface](UsersListInterface)

### jsonSerialize


```php
public function jsonSerialize(): array
```



#### Returns
array

### schema

*<small>Implements Models\LeafInterface</small>*  

```php
public function schema(): OpenFGA\Schema\SchemaInterface
```



#### Returns
[SchemaInterface](SchemaInterface)

