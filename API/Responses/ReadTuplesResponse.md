# ReadTuplesResponse


## Namespace
`OpenFGA\Responses`

## Implements
* [ReadTuplesResponseInterface](ReadTuplesResponseInterface)
* [ResponseInterface](ResponseInterface)



## Methods
### fromResponse

*<small>Implements Responses\ReadTuplesResponseInterface</small>*  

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

### getContinuationToken


```php
public function getContinuationToken(): ?string
```



#### Returns
?string

### getTuples


```php
public function getTuples(): OpenFGA\Models\Collections\TuplesInterface
```



#### Returns
[TuplesInterface](TuplesInterface)

### schema

*<small>Implements Responses\ReadTuplesResponseInterface</small>*  

```php
public function schema(): OpenFGA\Schema\SchemaInterface
```



#### Returns
[SchemaInterface](SchemaInterface)

