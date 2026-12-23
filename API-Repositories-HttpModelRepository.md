
HTTP implementation of the model repository.

This repository handles authorization model operations via HTTP requests to the OpenFGA API. It converts domain objects to API requests, sends them via the HTTP service, and transforms responses back to domain objects. Supports creating, retrieving, and listing authorization models within a store.

Authorization models define the permission structure for your application - the types of objects, the relationships between them, and the rules that govern access. Models are immutable once created; to update permissions, you create a new model version.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`create()`](#create)
  - [`get()`](#get)
  - [`getStoreId()`](#getstoreid)
  - [`list()`](#list)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Repositories`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Repositories/HttpModelRepository.php)


<p><br /></p>

## Implements

- [`ModelRepositoryInterface`](API-Repositories-ModelRepositoryInterface)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(HttpServiceInterface $httpService, SchemaValidatorInterface $validator, string $storeId)
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Repositories/HttpModelRepository.php#L54)


<br />

#### Parameters

| Name           | Type                                                                 | Description                       |
| -------------- | -------------------------------------------------------------------- | --------------------------------- |
| `$httpService` | [`HttpServiceInterface`](API-Services-HttpServiceInterface)        | Service for making HTTP requests  |
| `$validator`   | [`SchemaValidatorInterface`](API-Schemas-SchemaValidatorInterface) | Validator for API responses       |
| `$storeId`     | `string`                                                             | The store ID for model operations |


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the store ID is empty
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails


<br />

### create

```php
public function create(
    OpenFGA\Models\Collections\TypeDefinitionsInterface $typeDefinitions,
    OpenFGA\Models\Enums\SchemaVersion $schemaVersion = OpenFGA\Models\Enums\SchemaVersion::V1_1,
    ?OpenFGA\Models\Collections\ConditionsInterface $conditions = null,
): OpenFGA\Results\FailureInterface|OpenFGA\Results\SuccessInterface
```

Create a new authorization model in the store.

Creates an immutable authorization model that defines your application's permission structure. The model includes type definitions for objects and the relationships between them, and optionally conditions for dynamic permissions.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Repositories/HttpModelRepository.php#L68)


<br />

#### Parameters

| Name               | Type                                                                                | Description                                        |
| ------------------ | ----------------------------------------------------------------------------------- | -------------------------------------------------- |
| `$typeDefinitions` | [`TypeDefinitionsInterface`](API-Models-Collections-TypeDefinitionsInterface)     | Object types and their relationship definitions    |
| `$schemaVersion`   | [`SchemaVersion`](API-Models-Enums-SchemaVersion)                                 | The schema version for the model (defaults to 1.1) |
| `$conditions`      | [`ConditionsInterface`](API-Models-Collections-ConditionsInterface) &#124; `null` | Optional conditions for dynamic permissions        |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success with the created AuthorizationModelInterface, or Failure with error details


<br />

### get

```php
public function get(string $modelId): OpenFGA\Results\FailureInterface|OpenFGA\Results\SuccessInterface
```

Get a specific authorization model by ID.

Retrieves the complete authorization model including all type definitions, relationships, and conditions. Models are immutable, so the returned model will never change once created.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Repositories/HttpModelRepository.php#L106)


<br />

#### Parameters

| Name       | Type     | Description                                      |
| ---------- | -------- | ------------------------------------------------ |
| `$modelId` | `string` | The unique identifier of the authorization model |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success with the GetAuthorizationModelResponseInterface, or Failure with error details


<br />

### getStoreId

```php
public function getStoreId(): string
```

Get the ID of the store this repository works with.

Every request the repository sends goes to this store, so a caller can check it before acting on a store ID it was given.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Repositories/HttpModelRepository.php#L143)


<br />

#### Returns

`string` — The store ID (for example '01HVMMBCMGZNT3SED4Z17ECXCA')


<br />

### list

```php
public function list(
    ?int $pageSize = null,
    ?string $continuationToken = null,
): OpenFGA\Results\FailureInterface|OpenFGA\Results\SuccessInterface
```

List authorization models in the store.

Returns a paginated list of authorization models, ordered by creation time (newest first). Use pagination parameters to retrieve large lists efficiently.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Repositories/HttpModelRepository.php#L152)


<br />

#### Parameters

| Name                 | Type                   | Description                                 |
| -------------------- | ---------------------- | ------------------------------------------- |
| `$pageSize`          | `int` &#124; `null`    | Maximum number of models to return (1-100)  |
| `$continuationToken` | `string` &#124; `null` | Token from previous response for pagination |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success with a ListAuthorizationModelsResponseInterface, or Failure with error details
