# AssertionInterface


## Namespace
`OpenFGA\Models`

## Implements
* [ModelInterface](ModelInterface)
* JsonSerializable



## Methods
### getContext


```php
public function getContext(): null|array<string, mixed>
```



#### Returns
null | array&lt;string, mixed&gt;

### getContextualTuples


```php
public function getContextualTuples(): null|TupleKeysInterface<TupleKeyInterface>
```



#### Returns
null | TupleKeysInterface&lt;[TupleKeyInterface](TupleKeyInterface)&gt;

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

