# Metadata


## Namespace
`OpenFGA\Models`

## Implements
* [MetadataInterface](MetadataInterface)
* JsonSerializable
* [ModelInterface](ModelInterface)



## Methods
### getModule


```php
public function getModule(): ?string
```



#### Returns
?string

### getRelations


```php
public function getRelations(): ?OpenFGA\Models\Collections\RelationMetadataCollection
```



#### Returns
?[RelationMetadataCollection](RelationMetadataCollection)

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

*<small>Implements Models\MetadataInterface</small>*  

```php
public function schema(): OpenFGA\Schema\SchemaInterface
```



#### Returns
[SchemaInterface](SchemaInterface)

