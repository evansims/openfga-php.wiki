# Assertion


## Namespace
`OpenFGA\Models`

## Implements
* [AssertionInterface](AssertionInterface)
* JsonSerializable
* [ModelInterface](ModelInterface)

## Constants
| Name | Value | Description |
|------|-------|-------------|
| `OPENAPI_MODEL` | `&#039;Assertion&#039;` |  |


## Methods
### getContext


```php
public function getContext(): ?array
```



#### Returns
?array

### getContextualTuples


```php
public function getContextualTuples(): ?OpenFGA\Models\Collections\TupleKeysInterface
```



#### Returns
?[TupleKeysInterface](TupleKeysInterface)

### getExpectation


```php
public function getExpectation(): bool
```



#### Returns
bool

### getTupleKey


```php
public function getTupleKey(): OpenFGA\Models\AssertionTupleKeyInterface
```



#### Returns
[AssertionTupleKeyInterface](AssertionTupleKeyInterface)

### jsonSerialize


```php
public function jsonSerialize(): array
```



#### Returns
array

### schema

*<small>Implements Models\AssertionInterface</small>*  

```php
public function schema(): OpenFGA\Schema\SchemaInterface
```



#### Returns
[SchemaInterface](SchemaInterface)

