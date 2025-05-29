# WriteAssertionsRequestInterface


## Namespace
`OpenFGA\Requests`

## Implements
* [RequestInterface](RequestInterface)



## Methods
### getAssertions


```php
public function getAssertions(): AssertionsInterface<AssertionInterface>
```



#### Returns
AssertionsInterface&lt;AssertionInterface&gt;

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
[RequestContext](RequestContext)

### getStore


```php
public function getStore(): string
```



#### Returns
string

