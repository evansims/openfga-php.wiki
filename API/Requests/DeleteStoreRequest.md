# DeleteStoreRequest


## Namespace
`OpenFGA\Requests`

## Implements
* [DeleteStoreRequestInterface](DeleteStoreRequestInterface)
* [RequestInterface](RequestInterface)



## Methods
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

