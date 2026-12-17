
Repository interface for managing OpenFGA authorization model assertions. This interface provides data access operations for working with assertions, which are test cases that validate the behavior of authorization models. Implementations handle the underlying storage and retrieval mechanisms.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Methods](#methods)

- [`read()`](#read)
  - [`write()`](#write)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Repositories`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Repositories/AssertionRepositoryInterface.php)


<p><br /></p>

## Methods

### read

```php
public function read(string $authorizationModelId): FailureInterface|SuccessInterface

```

Read assertions from an authorization model. Retrieves all test assertions defined for the specified authorization model. Assertions validate that the model behaves correctly for specific scenarios.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Repositories/AssertionRepositoryInterface.php#L31)


<br />

#### Parameters

| Name                    | Type     | Description                                      |
| ----------------------- | -------- | ------------------------------------------------ |
| `$authorizationModelId` | `string` | The authorization model ID containing assertions |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface)

```php
Success with the ReadAssertionsResponseInterface, or Failure with error
details

```


<br />

### write

```php
public function write(string $authorizationModelId, AssertionsInterface $assertions): FailureInterface|SuccessInterface

```

Write assertions to an authorization model. Updates the test assertions for the specified authorization model. This replaces any existing assertions with the provided collection.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Repositories/AssertionRepositoryInterface.php#L43)


<br />

#### Parameters

| Name                    | Type                                                                  | Description                          |
| ----------------------- | --------------------------------------------------------------------- | ------------------------------------ |
| `$authorizationModelId` | `string`                                                              | The authorization model ID to update |
| `$assertions`           | [`AssertionsInterface`](API-Models-Collections-AssertionsInterface) | The assertions to write              |


<br />

#### Returns

[`FailureInterface`](API-Results-FailureInterface) &#124; [`SuccessInterface`](API-Results-SuccessInterface) — Success if written, or Failure with error details
