# RelationMetadataInterface


## Namespace
`OpenFGA\Models`

## Implements
* [ModelInterface](ModelInterface)
* JsonSerializable



## Methods
### getDirectlyRelatedUserTypes


```php
public function getDirectlyRelatedUserTypes(): null|RelationReferencesInterface<RelationReferenceInterface>
```



#### Returns
null | RelationReferencesInterface&lt;[RelationReferenceInterface](RelationReferenceInterface)&gt;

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

