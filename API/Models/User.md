# User


## Namespace
`OpenFGA\Models`

## Implements
* [UserInterface](UserInterface)
* JsonSerializable
* [ModelInterface](ModelInterface)



## Methods
### getDifference


```php
public function getDifference(): ?OpenFGA\Models\DifferenceV1Interface
```



#### Returns
?[DifferenceV1Interface](DifferenceV1Interface)

### getObject


```php
public function getObject(): ?object
```



#### Returns
?object

### getUserset


```php
public function getUserset(): ?OpenFGA\Models\UsersetUserInterface
```



#### Returns
?[UsersetUserInterface](UsersetUserInterface)

### getWildcard


```php
public function getWildcard(): ?OpenFGA\Models\TypedWildcardInterface
```



#### Returns
?[TypedWildcardInterface](TypedWildcardInterface)

### jsonSerialize


```php
public function jsonSerialize(): array
```



#### Returns
array

### schema

*<small>Implements Models\UserInterface</small>*  

```php
public function schema(): OpenFGA\Schema\SchemaInterface
```



#### Returns
[SchemaInterface](SchemaInterface)

