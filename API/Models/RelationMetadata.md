# RelationMetadata


## Namespace
`OpenFGA\Models`

## Implements
* [RelationMetadataInterface](RelationMetadataInterface)
* JsonSerializable
* [ModelInterface](ModelInterface)

## Constants
| Name | Value | Description |
|------|-------|-------------|
| `OPENAPI_MODEL` | `&#039;RelationMetadata&#039;` |  |


## Methods
### getDirectlyRelatedUserTypes


```php
public function getDirectlyRelatedUserTypes(): ?OpenFGA\Models\Collections\RelationReferencesInterface
```



#### Returns
?[RelationReferencesInterface](RelationReferencesInterface)

### getModule


```php
public function getModule(): ?string
```



#### Returns
?string

### getSourceInfo


```php
public function getSourceInfo(): ?OpenFGA\Models\SourceInfoInterface
```



#### Returns
?[SourceInfoInterface](SourceInfoInterface)

### jsonSerialize


```php
public function jsonSerialize(): array
```



#### Returns
array

### schema

*<small>Implements Models\RelationMetadataInterface</small>*  

```php
public function schema(): OpenFGA\Schema\SchemaInterface
```



#### Returns
[SchemaInterface](SchemaInterface)

