

## Namespace
`OpenFGA\Responses`

## Implements
* [GetAuthorizationModelResponseInterface](Responses-GetAuthorizationModelResponseInterface)
* [ResponseInterface](Responses-ResponseInterface)



## Methods
### fromResponse

*<small>Implements Responses\GetAuthorizationModelResponseInterface</small>*  

```php
public function fromResponse(Psr\Http\Message\ResponseInterface $response, Psr\Http\Message\RequestInterface $request, OpenFGA\Schema\SchemaValidator $validator): self
```


#### Parameters
| Name | Type | Description |
|------|------|-------------|
| `$response` | Psr\Http\Message\ResponseInterface |  |
| `$request` | Psr\Http\Message\RequestInterface |  |
| `$validator` | [SchemaValidator](Schema-SchemaValidator) |  |

#### Returns
self

### getModel


```php
public function getModel(): ?OpenFGA\Models\AuthorizationModelInterface
```



#### Returns
?[AuthorizationModelInterface](Models-AuthorizationModelInterface)

### schema

*<small>Implements Responses\GetAuthorizationModelResponseInterface</small>*  

```php
public function schema(): OpenFGA\Schema\SchemaInterface
```



#### Returns
[SchemaInterface](Schema-SchemaInterface)

