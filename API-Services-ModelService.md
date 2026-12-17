
Service implementation for managing OpenFGA authorization models. Provides business-focused operations for working with authorization models, including validation, convenience methods, and enhanced error handling. This service abstracts the underlying repository implementation and adds value through additional functionality.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`cloneModel()`](#clonemodel)
  - [`createModel()`](#createmodel)
  - [`findModel()`](#findmodel)
  - [`getLatestModel()`](#getlatestmodel)
  - [`listAllModels()`](#listallmodels)
  - [`validateModel()`](#validatemodel)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Services`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Services/ModelService.php)


<p><br /></p>

## Implements

- [`ModelServiceInterface`](API-Services-ModelServiceInterface)


<p><br /></p>

## Related Classes

- [ModelServiceInterface](API-Services-ModelServiceInterface) (interface)


<p><br /></p>

## Methods

### cloneModel

```php
public function cloneModel(string $modelId): OpenFGA\Results\FailureInterface|OpenFGA\Results\SuccessInterface

```

Clone an authorization model as a new model. Reads the model through the service&#039;s repository and creates a copy of its type definitions, schema version and conditions through that same repository, so the copy gets a new ID in the store that repository serves. To copy a model into another store, read it here and create it with a service for that store. A repository failure is returned as it is. A read that does not answer with a GetAuthorizationModelResponseInterface holding a model is a ClientError::Serialization failure, and nothing is created.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services/ModelService.php#L56)


<br />

#### Parameters

| Name       | Type     | Description                  |
| ---------- | -------- | ---------------------------- |
| `$modelId` | `string` | The ID of the model to clone |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success with what the repository&#039;s create() returns, or Failure


<br />

### createModel

```php
public function createModel(
    OpenFGA\Models\Collections\TypeDefinitionsInterface $typeDefinitions,
    ?OpenFGA\Models\Collections\ConditionsInterface $conditions = NULL,
    OpenFGA\Models\Enums\SchemaVersion $schemaVersion = OpenFGA\Models\Enums\SchemaVersion::V1_1,
): OpenFGA\Results\FailureInterface|OpenFGA\Results\SuccessInterface

```

Create a new authorization model with validation. Creates an immutable authorization model from the provided type definitions and optional conditions. The model is validated before creation to ensure it conforms to OpenFGA&#039;s schema requirements.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services/ModelService.php#L85)


<br />

#### Parameters

| Name               | Type                                                                                | Description                                            |
| ------------------ | ----------------------------------------------------------------------------------- | ------------------------------------------------------ |
| `$typeDefinitions` | [`TypeDefinitionsInterface`](API-Models-Collections-TypeDefinitionsInterface)     | The type definitions for the model                     |
| `$conditions`      | [`ConditionsInterface`](API-Models-Collections-ConditionsInterface) &#124; `null` | Optional conditions for attribute-based access control |
| `$schemaVersion`   | [`SchemaVersion`](API-Models-Enums-SchemaVersion)                                 | The OpenFGA schema version to use                      |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success with the created model, or Failure with validation/creation errors


<br />

### findModel

```php
public function findModel(string $modelId): OpenFGA\Results\FailureInterface|OpenFGA\Results\SuccessInterface

```

Find a specific authorization model by ID. Retrieves a model with enhanced error handling, providing clear messages when models are not found or other errors occur.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services/ModelService.php#L105)


<br />

#### Parameters

| Name       | Type     | Description                        |
| ---------- | -------- | ---------------------------------- |
| `$modelId` | `string` | The unique identifier of the model |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface)

```php
Success with the repository&#039;s GetAuthorizationModelResponseInterface,
or Failure with detailed error information

```


<br />

### getLatestModel

```php
public function getLatestModel(OpenFGA\Models\StoreInterface|string $store): FailureInterface|Success

```

Get the most recent authorization model for a store. Retrieves the latest model version, which is typically the active model being used for authorization decisions. This is a convenience method that avoids needing to list all models and manually find the newest one. A service built over an HttpModelRepository works with that repository&#039;s store only: asking about another store returns a Failure and sends no request.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services/ModelService.php#L123)


<br />

#### Parameters

| Name     | Type                                                            | Description                                                              |
| -------- | --------------------------------------------------------------- | ------------------------------------------------------------------------ |
| `$store` | [`StoreInterface`](API-Models-StoreInterface) &#124; `string` | The store to get the latest model from (for example &#039;store-1&#039;) |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`Success`](API-Results-Success)

```php
Success with the newest AuthorizationModelInterface, or Failure when
the store has no models, is not the repository&#039;s, or the request fails

```


<br />

### listAllModels

```php
public function listAllModels(
    ?string $continuationToken = NULL,
    ?int $pageSize = NULL,
): OpenFGA\Results\FailureInterface|OpenFGA\Results\SuccessInterface

```

List all authorization models for a store. Retrieves all models with automatic pagination handling. This method aggregates results across multiple pages up to the specified limit.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services/ModelService.php#L172)


<br />

#### Parameters

| Name                 | Type                   | Description                                                    |
| -------------------- | ---------------------- | -------------------------------------------------------------- |
| `$continuationToken` | `string` &#124; `null` | Pagination token from a previous response                      |
| `$pageSize`          | `int` &#124; `null`    | Maximum number of models to retrieve (null for server default) |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success with the models collection, or Failure with error details


<br />

### validateModel

```php
public function validateModel(
    OpenFGA\Models\Collections\TypeDefinitionsInterface $typeDefinitions,
    OpenFGA\Models\Enums\SchemaVersion $schemaVersion = OpenFGA\Models\Enums\SchemaVersion::V1_1,
): OpenFGA\Results\FailureInterface|OpenFGA\Results\SuccessInterface

```

Validate type definitions before creating a model. Performs validation on type definitions to catch errors before attempting to create a model. This is useful for providing immediate feedback in user interfaces or validation pipelines.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services/ModelService.php#L185)


<br />

#### Parameters

| Name               | Type                                                                            | Description                            |
| ------------------ | ------------------------------------------------------------------------------- | -------------------------------------- |
| `$typeDefinitions` | [`TypeDefinitionsInterface`](API-Models-Collections-TypeDefinitionsInterface) | The type definitions to validate       |
| `$schemaVersion`   | [`SchemaVersion`](API-Models-Enums-SchemaVersion)                             | The schema version to validate against |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success if valid, or Failure with validation errors
