
HTTP implementation of assertion repository for OpenFGA API communication.

This repository handles assertion operations by communicating with the OpenFGA HTTP API. It transforms business operations into HTTP requests and responses, handling serialization, deserialization, and error management.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`read()`](#read)
  - [`write()`](#write)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Repositories`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Repositories/HttpAssertionRepository.php)


<p><br /></p>

## Implements

- [`AssertionRepositoryInterface`](API-Repositories-AssertionRepositoryInterface)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(HttpServiceInterface $httpService, SchemaValidatorInterface $validator, string $storeId)
```

Create a new HTTP assertion repository instance.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Repositories/HttpAssertionRepository.php#L37)


<br />

#### Parameters

| Name           | Type                                                                 | Description                              |
| -------------- | -------------------------------------------------------------------- | ---------------------------------------- |
| `$httpService` | [`HttpServiceInterface`](API-Services-HttpServiceInterface)        | HTTP service for API communication       |
| `$validator`   | [`SchemaValidatorInterface`](API-Schemas-SchemaValidatorInterface) | Schema validator for response validation |
| `$storeId`     | `string`                                                             | Store ID for scoped operations           |


<br />

### read

```php
public function read(
    string $authorizationModelId,
): OpenFGA\Results\Failure|OpenFGA\Results\Success|OpenFGA\Results\SuccessInterface
```

Read assertions from an authorization model.

Retrieves all test assertions defined for the specified authorization model. Assertions validate that the model behaves correctly for specific scenarios.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Repositories/HttpAssertionRepository.php#L48)


<br />

#### Parameters

| Name                    | Type     | Description                                      |
| ----------------------- | -------- | ------------------------------------------------ |
| `$authorizationModelId` | `string` | The authorization model ID containing assertions |


<br />

#### Returns

[`Failure`](API-Results-Failure) &#124; [`Success`](API-Results-Success) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success with the ReadAssertionsResponseInterface, or Failure with error details


<br />

### write

```php
public function write(
    string $authorizationModelId,
    OpenFGA\Models\Collections\AssertionsInterface $assertions,
): OpenFGA\Results\Failure|OpenFGA\Results\Success|OpenFGA\Results\SuccessInterface
```

Write assertions to an authorization model.

Updates the test assertions for the specified authorization model. This replaces any existing assertions with the provided collection.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Repositories/HttpAssertionRepository.php#L80)


<br />

#### Parameters

| Name                    | Type                                                                  | Description                          |
| ----------------------- | --------------------------------------------------------------------- | ------------------------------------ |
| `$authorizationModelId` | `string`                                                              | The authorization model ID to update |
| `$assertions`           | [`AssertionsInterface`](API-Models-Collections-AssertionsInterface) | The assertions to write              |


<br />

#### Returns

[`Failure`](API-Results-Failure) &#124; [`Success`](API-Results-Success) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success if written, or Failure with error details
