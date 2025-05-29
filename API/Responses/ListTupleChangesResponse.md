# ListTupleChangesResponse


## Namespace
`OpenFGA\Responses`

## Implements
* [ListTupleChangesResponseInterface](ListTupleChangesResponseInterface)
* [ResponseInterface](ResponseInterface)



## Methods
### fromResponse

*<small>Implements Responses\ListTupleChangesResponseInterface</small>*  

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

### getChanges


```php
public function getChanges(): OpenFGA\Models\Collections\TupleChangesInterface
```



#### Returns
[TupleChangesInterface](TupleChangesInterface)

### getContinuationToken


```php
public function getContinuationToken(): ?string
```



#### Returns
?string

### schema

*<small>Implements Responses\ListTupleChangesResponseInterface</small>*  

```php
public function schema(): OpenFGA\Schema\SchemaInterface
```



#### Returns
[SchemaInterface](SchemaInterface)

