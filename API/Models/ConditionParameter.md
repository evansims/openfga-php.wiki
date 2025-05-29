# ConditionParameter


## Namespace
`OpenFGA\Models`

## Implements
* [ConditionParameterInterface](ConditionParameterInterface)
* JsonSerializable
* [ModelInterface](ModelInterface)

## Constants
| Name | Value | Description |
|------|-------|-------------|
| `OPENAPI_MODEL` | `&#039;ConditionParamTypeRef&#039;` |  |


## Methods
### getGenericTypes


```php
public function getGenericTypes(): ?OpenFGA\Models\Collections\ConditionParametersInterface
```



#### Returns
?[ConditionParametersInterface](ConditionParametersInterface)

### getTypeName


```php
public function getTypeName(): OpenFGA\Models\Enums\TypeName
```



#### Returns
TypeName

### jsonSerialize


```php
public function jsonSerialize(): array
```



#### Returns
array

### schema

*<small>Implements Models\ConditionParameterInterface</small>*  

```php
public function schema(): OpenFGA\Schema\SchemaInterface
```



#### Returns
[SchemaInterface](SchemaInterface)

