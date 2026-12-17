
Interface for authorization models listing response objects. This interface defines the contract for responses returned when listing authorization models from an OpenFGA store. The response includes a collection of authorization models and pagination support for handling large numbers of models efficiently. Authorization model listing is useful for administrative operations, model versioning management, and allowing users to select from available model versions.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`getContinuationToken()`](#getcontinuationtoken)
  - [`getModels()`](#getmodels)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Responses`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Responses/ListAuthorizationModelsResponseInterface.php)


<p><br /></p>

## Implements

- [`ResponseInterface`](API-Responses-ResponseInterface)


<p><br /></p>

## Related Classes

- [ListAuthorizationModelsResponse](API-Responses-ListAuthorizationModelsResponse) (implementation)
- [ListAuthorizationModelsRequestInterface](API-Requests-ListAuthorizationModelsRequestInterface) (request)


<p><br /></p>

## Methods

### getContinuationToken

```php
public function getContinuationToken(): string|null

```

Get the continuation token for pagination. Returns a token that can be used to retrieve the next page of results when the total number of authorization models exceeds the page size limit. If null, there are no more results to fetch.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ListAuthorizationModelsResponseInterface.php#L44)


<br />

#### Returns

`string` &#124; `null` — The continuation token for fetching more results, or null if no more pages exist


<br />

### getModels

```php
public function getModels(): AuthorizationModelsInterface

```

Get the collection of authorization models. Returns a type-safe collection containing the authorization model objects from the current page of results. Each model includes its ID, type definitions, schema version, and any conditions.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ListAuthorizationModelsResponseInterface.php#L55)


<br />

#### Returns

[`AuthorizationModelsInterface`](API-Models-Collections-AuthorizationModelsInterface) — The collection of authorization models
