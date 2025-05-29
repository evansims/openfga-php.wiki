

## Namespace
`OpenFGA\Responses`

## Implements
* [GetStoreResponseInterface](Responses-GetStoreResponseInterface)
* [ResponseInterface](Responses-ResponseInterface)



## Methods
### fromResponse

*<small>Implements Responses\GetStoreResponseInterface</small>*  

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

### getCreatedAt


```php
public function getCreatedAt(): DateTimeImmutable
```



#### Returns
DateTimeImmutable

### getDeletedAt


```php
public function getDeletedAt(): ?DateTimeImmutable
```



#### Returns
?DateTimeImmutable

### getId


```php
public function getId(): string
```



#### Returns
string

### getName


```php
public function getName(): string
```



#### Returns
string

### getStore


```php
public function getStore(): OpenFGA\Models\StoreInterface
```



#### Returns
[StoreInterface](Models-StoreInterface)

### getUpdatedAt


```php
public function getUpdatedAt(): DateTimeImmutable
```



#### Returns
DateTimeImmutable

### schema

*<small>Implements Responses\GetStoreResponseInterface</small>*  

```php
public function schema(): OpenFGA\Schema\SchemaInterface
```



#### Returns
[SchemaInterface](Schema-SchemaInterface)

