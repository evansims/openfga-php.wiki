

## Namespace
`OpenFGA\Responses`

## Implements
* [ListUsersResponseInterface](Responses-ListUsersResponseInterface)
* [ResponseInterface](Responses-ResponseInterface)



## Methods
### fromResponse

*<small>Implements Responses\ListUsersResponseInterface</small>*  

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

### getUsers


```php
public function getUsers(): OpenFGA\Models\Collections\UsersInterface
```



#### Returns
[UsersInterface](Models/Collections-UsersInterface)

### schema

*<small>Implements Responses\ListUsersResponseInterface</small>*  

```php
public function schema(): OpenFGA\Schema\SchemaInterface
```



#### Returns
[SchemaInterface](Schema-SchemaInterface)

