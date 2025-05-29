# ListObjectsRequest


## Namespace
`OpenFGA\Requests`

## Implements
* [ListObjectsRequestInterface](ListObjectsRequestInterface)
* [RequestInterface](RequestInterface)



## Methods
### getConsistency


```php
public function getConsistency(): ?OpenFGA\Models\Enums\Consistency
```



#### Returns
?Consistency

### getContext


```php
public function getContext(): ?object
```



#### Returns
?object

### getContextualTuples


```php
public function getContextualTuples(): ?OpenFGA\Models\Collections\TupleKeysInterface
```



#### Returns
?[TupleKeysInterface](TupleKeysInterface)

### getModel


```php
public function getModel(): ?string
```



#### Returns
?string

### getRelation


```php
public function getRelation(): string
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

### getType


```php
public function getType(): string
```



#### Returns
string

### getUser


```php
public function getUser(): string
```



#### Returns
string

