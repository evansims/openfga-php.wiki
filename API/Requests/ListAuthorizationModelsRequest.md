# ListAuthorizationModelsRequest


## Namespace
`OpenFGA\Requests`

## Implements
* [ListAuthorizationModelsRequestInterface](ListAuthorizationModelsRequestInterface)
* [RequestInterface](RequestInterface)



## Methods
### getContinuationToken


```php
public function getContinuationToken(): ?string
```



#### Returns
?string

### getPageSize


```php
public function getPageSize(): ?int
```



#### Returns
?int

### getRequest


```php
public function getRequest(Psr\Http\Message\StreamFactoryInterface $streamFactory): OpenFGA\Network\RequestContext
```


#### Parameters
| Name | Type | Description |
|------|------|-------------|
| `$streamFactory` | StreamFactoryInterface |  |

#### Returns
[RequestContext](RequestContext)

### getStore


```php
public function getStore(): string
```



#### Returns
string

