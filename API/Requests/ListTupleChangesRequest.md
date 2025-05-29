# ListTupleChangesRequest


## Namespace
`OpenFGA\Requests`

## Implements
* [ListTupleChangesRequestInterface](ListTupleChangesRequestInterface)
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

### getStartTime


```php
public function getStartTime(): ?DateTimeImmutable
```



#### Returns
?DateTimeImmutable

### getStore


```php
public function getStore(): string
```



#### Returns
string

### getType


```php
public function getType(): ?string
```



#### Returns
?string

