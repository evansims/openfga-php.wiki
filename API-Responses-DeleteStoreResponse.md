

## Namespace
`OpenFGA\Responses`

## Implements
* [DeleteStoreResponseInterface](Responses-DeleteStoreResponseInterface)
* [ResponseInterface](Responses-ResponseInterface)



## Methods
### fromResponse

*<small>Implements Responses\DeleteStoreResponseInterface</small>*  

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

