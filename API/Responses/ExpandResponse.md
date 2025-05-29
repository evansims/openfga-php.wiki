# ExpandResponse


## Namespace
`OpenFGA\Responses`

## Implements
* [ExpandResponseInterface](ExpandResponseInterface)
* [ResponseInterface](ResponseInterface)



## Methods
### fromResponse

*<small>Implements Responses\ExpandResponseInterface</small>*  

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

### getTree


```php
public function getTree(): ?OpenFGA\Models\UsersetTreeInterface
```



#### Returns
?[UsersetTreeInterface](UsersetTreeInterface)

### schema

*<small>Implements Responses\ExpandResponseInterface</small>*  

```php
public function schema(): OpenFGA\Schema\SchemaInterface
```



#### Returns
[SchemaInterface](SchemaInterface)

