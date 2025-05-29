# GetAuthorizationModelResponse


## Namespace
`OpenFGA\Responses`

## Implements
* [GetAuthorizationModelResponseInterface](GetAuthorizationModelResponseInterface)
* [ResponseInterface](ResponseInterface)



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
| `$validator` | [SchemaValidator](SchemaValidator) |  |

#### Returns
self

### getModel


```php
public function getModel(): ?OpenFGA\Models\AuthorizationModelInterface
```



#### Returns
?[AuthorizationModelInterface](AuthorizationModelInterface)

### schema

*<small>Implements Responses\GetAuthorizationModelResponseInterface</small>*  

```php
public function schema(): OpenFGA\Schema\SchemaInterface
```



#### Returns
[SchemaInterface](SchemaInterface)

