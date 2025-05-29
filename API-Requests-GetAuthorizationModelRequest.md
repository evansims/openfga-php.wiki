

## Namespace
`OpenFGA\Requests`

## Implements
* [GetAuthorizationModelRequestInterface](Requests-GetAuthorizationModelRequestInterface)
* [RequestInterface](Requests-RequestInterface)



## Methods
### getModel


```php
public function getModel(): string
```



#### Returns
string

### getRequest


```php
public function getRequest(Psr\Http\Message\StreamFactoryInterface $streamFactory): OpenFGA\Network\RequestContext
```


#### Parameters
| Name | Type | Description |
|------|------|-------------|
| `$streamFactory` | StreamFactoryInterface |  |

#### Returns
[RequestContext](Network-RequestContext)

### getStore


```php
public function getStore(): string
```



#### Returns
string

