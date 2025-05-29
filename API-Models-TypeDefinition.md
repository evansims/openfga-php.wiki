

## Namespace
`OpenFGA\Models`

## Implements
* [TypeDefinitionInterface](Models-TypeDefinitionInterface)
* JsonSerializable
* [ModelInterface](Models-ModelInterface)

## Constants
| Name | Value | Description |
|------|-------|-------------|
| `OPENAPI_MODEL` | `&#039;TypeDefinition&#039;` |  |


## Methods
### getMetadata


```php
public function getMetadata(): ?OpenFGA\Models\MetadataInterface
```



#### Returns
?[MetadataInterface](Models-MetadataInterface)

### getRelations


```php
public function getRelations(): ?OpenFGA\Models\Collections\TypeDefinitionRelationsInterface
```



#### Returns
?[TypeDefinitionRelationsInterface](Models/Collections-TypeDefinitionRelationsInterface)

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

### schema

*<small>Implements Models\TypeDefinitionInterface</small>*  

```php
public function schema(): OpenFGA\Schema\SchemaInterface
```



#### Returns
[SchemaInterface](Schema-SchemaInterface)

