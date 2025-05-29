# DslTransformer


## Namespace
`OpenFGA\Language`

## Implements
* [DslTransformerInterface](DslTransformerInterface)



## Methods
### fromDsl

*<small>Implements Language\DslTransformerInterface</small>*  

```php
public function fromDsl(string $dsl, OpenFGA\Schema\SchemaValidator $validator): OpenFGA\Models\AuthorizationModelInterface
```


#### Parameters
| Name | Type | Description |
|------|------|-------------|
| `$dsl` | string |  |
| `$validator` | [SchemaValidator](SchemaValidator) |  |

#### Returns
[AuthorizationModelInterface](AuthorizationModelInterface)

### toDsl

*<small>Implements Language\DslTransformerInterface</small>*  

```php
public function toDsl(OpenFGA\Models\AuthorizationModelInterface $model): string
```


#### Parameters
| Name | Type | Description |
|------|------|-------------|
| `$model` | [AuthorizationModelInterface](AuthorizationModelInterface) |  |

#### Returns
string

