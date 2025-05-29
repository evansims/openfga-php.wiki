# TupleKey


## Namespace
`OpenFGA\Models`

## Implements
* [TupleKeyInterface](TupleKeyInterface)
* JsonSerializable
* [ModelInterface](ModelInterface)

## Constants
| Name | Value | Description |
|------|-------|-------------|
| `OPENAPI_MODEL` | `&#039;TupleKey&#039;` |  |


## Methods
### getCondition


```php
public function getCondition(): ?OpenFGA\Models\ConditionInterface
```



#### Returns
?[ConditionInterface](ConditionInterface)

### getObject


```php
public function getObject(): string
```



#### Returns
string

### getRelation


```php
public function getRelation(): string
```



#### Returns
string

### getUser


```php
public function getUser(): string
```



#### Returns
string

### jsonSerialize


```php
public function jsonSerialize(): array
```



#### Returns
array

### schema

*<small>Implements Models\TupleKeyInterface</small>*  

```php
public function schema(): OpenFGA\Schema\SchemaInterface
```



#### Returns
[SchemaInterface](SchemaInterface)

