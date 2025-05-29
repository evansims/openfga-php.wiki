

## Namespace
`OpenFGA\Responses`

## Implements
* [CreateAuthorizationModelResponseInterface](Responses-CreateAuthorizationModelResponseInterface)
* [ResponseInterface](Responses-ResponseInterface)



## Methods
### fromResponse

*<small>Implements Responses\CreateAuthorizationModelResponseInterface</small>*  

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
public function getModel(): string
```



#### Returns
string

### schema

*<small>Implements Responses\CreateAuthorizationModelResponseInterface</small>*  

```php
public function schema(): OpenFGA\Schema\SchemaInterface
```



#### Returns
[SchemaInterface](Schema-SchemaInterface)

