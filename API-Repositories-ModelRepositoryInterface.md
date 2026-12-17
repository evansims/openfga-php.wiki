
Repository contract for authorization model operations. This interface defines the contract for managing authorization models within an OpenFGA store. Authorization models define the permission structure for your application - the types of objects, the relationships between them, and the rules that govern access. Models are immutable once created; to update permissions, you create a new model version. All methods return Result objects following the Result pattern, allowing for consistent error handling without exceptions.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Methods](#methods)

- [`create()`](#create)
  - [`get()`](#get)
  - [`list()`](#list)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Repositories`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Repositories/ModelRepositoryInterface.php)


<p><br /></p>

## Methods

### create

```php
public function create(
    TypeDefinitionsInterface $typeDefinitions,
    SchemaVersion $schemaVersion = OpenFGA\Models\Enums\SchemaVersion::V1_1,
    ConditionsInterface|null $conditions = NULL,
): FailureInterface|SuccessInterface

```

Create a new authorization model in the store. Creates an immutable authorization model that defines your application&#039;s permission structure. The model includes type definitions for objects and the relationships between them, and optionally conditions for dynamic permissions.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Repositories/ModelRepositoryInterface.php#L40)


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
public function get(string $modelId): FailureInterface|SuccessInterface

```

Get a specific authorization model by ID. Retrieves the complete authorization model including all type definitions, relationships, and conditions. Models are immutable, so the returned model will never change once created.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Repositories/ModelRepositoryInterface.php#L59)


<br />

#### Parameters

| Name       | Type     | Description                                      |
| ---------- | -------- | ------------------------------------------------ |
| `$modelId` | `string` | The unique identifier of the authorization model |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface)

```php
Success with the GetAuthorizationModelResponseInterface, or Failure
with error details

```


<br />

### list

```php
public function list(
    int|null $pageSize = NULL,
    string|null $continuationToken = NULL,
): FailureInterface|SuccessInterface

```

List authorization models in the store. Returns a paginated list of authorization models, ordered by creation time (newest first). Use pagination parameters to retrieve large lists efficiently.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Repositories/ModelRepositoryInterface.php#L74)


<br />

#### Parameters

| Name                 | Type                   | Description                                 |
| -------------------- | ---------------------- | ------------------------------------------- |
| `$pageSize`          | `int` &#124; `null`    | Maximum number of models to return (1-100)  |
| `$continuationToken` | `string` &#124; `null` | Token from previous response for pagination |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface)

```php
Success with a ListAuthorizationModelsResponseInterface, or Failure
with error details

```

