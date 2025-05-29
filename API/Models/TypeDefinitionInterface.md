# TypeDefinitionInterface


## Namespace
`OpenFGA\Models`

## Implements
* [ModelInterface](ModelInterface)
* JsonSerializable



## Methods
### getMetadata


```php
public function getMetadata(): ?OpenFGA\Models\MetadataInterface
```



#### Returns
?[MetadataInterface](MetadataInterface)

### getRelations


```php
public function getRelations(): null|TypeDefinitionRelationsInterface<UsersetInterface>
```



#### Returns
null | TypeDefinitionRelationsInterface&lt;[UsersetInterface](UsersetInterface)&gt;

### getType


```php
public function getType(): string
```



#### Returns
string

### jsonSerialize


```php
public function jsonSerialize(): array
```



#### Returns
array

