# DifferenceV1


## Namespace
`OpenFGA\Models`

## Implements
* [DifferenceV1Interface](DifferenceV1Interface)
* JsonSerializable
* [ModelInterface](ModelInterface)

## Constants
| Name | Value | Description |
|------|-------|-------------|
| `OPENAPI_MODEL` | `&#039;v1.Difference&#039;` |  |


## Methods
### getBase


```php
public function getBase(): OpenFGA\Models\UsersetInterface
```



#### Returns
[UsersetInterface](UsersetInterface)

### getSubtract


```php
public function getSubtract(): OpenFGA\Models\UsersetInterface
```



#### Returns
[UsersetInterface](UsersetInterface)

### jsonSerialize


```php
public function jsonSerialize(): array
```



#### Returns
array

### schema

*<small>Implements Models\DifferenceV1Interface</small>*  

```php
public function schema(): OpenFGA\Schema\SchemaInterface
```



#### Returns
[SchemaInterface](SchemaInterface)

