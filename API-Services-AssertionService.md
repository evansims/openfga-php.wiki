
Service implementation for managing OpenFGA authorization model assertions. Provides business-focused operations for working with assertions, which are test cases that validate the behavior of authorization models. This service abstracts the underlying repository implementation and adds value through validation, convenience methods, and enhanced error handling.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`clearAssertions()`](#clearassertions)
  - [`executeAssertions()`](#executeassertions)
  - [`getAssertionStatistics()`](#getassertionstatistics)
  - [`readAssertions()`](#readassertions)
  - [`validateAssertions()`](#validateassertions)
  - [`writeAssertions()`](#writeassertions)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Services`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Services-AssertionService.php)


<p><br /></p>

## Implements

- [`AssertionServiceInterface`](AssertionServiceInterface)


<p><br /></p>

## Related Classes

- [AssertionServiceInterface](Services-AssertionServiceInterface) (interface)


<p><br /></p>

## Methods


<br />

### clearAssertions

```php
public function clearAssertions(
    string $authorizationModelId,
): OpenFGA\Results\FailureInterface|OpenFGA\Results\SuccessInterface

```

Clear all assertions from an authorization model. Removes all test assertions from the specified authorization model. This is useful when completely restructuring test cases or during development iterations.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services-AssertionService.php#L49)


<br />

#### Parameters

| Name                    | Type     | Description                      |
| ----------------------- | -------- | -------------------------------- |
| `$authorizationModelId` | `string` | The authorization model to clear |


<br />

#### Returns

[`FailureInterface`](Results-FailureInterface) &#124; [`SuccessInterface`](Results-SuccessInterface) — Success if cleared, or Failure with error details


<br />

### executeAssertions

```php
public function executeAssertions(
    string $authorizationModelId,
    OpenFGA\Models\Collections\AssertionsInterface $assertions,
): OpenFGA\Results\Failure|OpenFGA\Results\Success|OpenFGA\Results\SuccessInterface

```

Execute assertions against the authorization model. Runs the specified assertions and returns the results, comparing expected outcomes with actual authorization check results. This helps verify that your authorization model works correctly.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services-AssertionService.php#L64)


<br />

#### Parameters

| Name                    | Type                                                               | Description                     |
| ----------------------- | ------------------------------------------------------------------ | ------------------------------- |
| `$authorizationModelId` | `string`                                                           | The authorization model to test |
| `$assertions`           | [`AssertionsInterface`](Models/Collections-AssertionsInterface) | The assertions to execute       |


<br />

#### Returns

[`Failure`](Results-Failure) &#124; [`Success`](Results-Success) &#124; [`SuccessInterface`](Results-SuccessInterface) — Success with test results, or Failure with execution errors


<br />

### getAssertionStatistics

```php
public function getAssertionStatistics(
    OpenFGA\Models\StoreInterface|string $store,
    string $authorizationModelId,
): OpenFGA\Results\FailureInterface|OpenFGA\Results\SuccessInterface

```

Get assertion execution statistics. Provides insights into assertion test results, including pass/fail counts, execution times, and common failure patterns. Useful for monitoring authorization model health and test coverage.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services-AssertionService.php#L114)


<br />

#### Parameters

| Name                    | Type                                                         | Description                        |
| ----------------------- | ------------------------------------------------------------ | ---------------------------------- |
| `$store`                | [`StoreInterface`](Models-StoreInterface) &#124; `string` | The store to analyze               |
| `$authorizationModelId` | `string`                                                     | The authorization model to analyze |


<br />

#### Returns

[`FailureInterface`](Results-FailureInterface) &#124; [`SuccessInterface`](Results-SuccessInterface) — Success with statistics, or Failure with error details


<br />

### readAssertions

```php
public function readAssertions(
    string $authorizationModelId,
): OpenFGA\Results\FailureInterface|OpenFGA\Results\SuccessInterface

```

Read assertions from an authorization model. Retrieves all test assertions defined in the specified authorization model. Assertions validate that the model behaves correctly for specific scenarios.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services-AssertionService.php#L152)


<br />

#### Parameters

| Name                    | Type     | Description                                      |
| ----------------------- | -------- | ------------------------------------------------ |
| `$authorizationModelId` | `string` | The authorization model ID containing assertions |


<br />

#### Returns

[`FailureInterface`](Results-FailureInterface) &#124; [`SuccessInterface`](Results-SuccessInterface) — Success with assertions collection, or Failure with error details


<br />

### validateAssertions

```php
public function validateAssertions(
    OpenFGA\Models\Collections\AssertionsInterface $assertions,
    string $authorizationModelId,
): OpenFGA\Results\Failure|OpenFGA\Results\Success|OpenFGA\Results\SuccessInterface

```

Validate assertion syntax and logic. Checks that assertions are properly formatted and reference valid types and relations from the authorization model. This helps catch errors before deploying assertions to production.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services-AssertionService.php#L167)


<br />

#### Parameters

| Name                    | Type                                                               | Description                                 |
| ----------------------- | ------------------------------------------------------------------ | ------------------------------------------- |
| `$assertions`           | [`AssertionsInterface`](Models/Collections-AssertionsInterface) | The assertions to validate                  |
| `$authorizationModelId` | `string`                                                           | The authorization model to validate against |


<br />

#### Returns

[`Failure`](Results-Failure) &#124; [`Success`](Results-Success) &#124; [`SuccessInterface`](Results-SuccessInterface) — Success if valid, or Failure with validation errors


<br />

### writeAssertions

```php
public function writeAssertions(
    string $authorizationModelId,
    OpenFGA\Models\Collections\AssertionsInterface $assertions,
): OpenFGA\Results\FailureInterface|OpenFGA\Results\SuccessInterface

```

Write assertions to an authorization model. Updates the test assertions for the specified authorization model. Assertions help validate that your authorization model works as expected by defining specific test cases and their expected outcomes.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services-AssertionService.php#L202)


<br />

#### Parameters

| Name                    | Type                                                               | Description                          |
| ----------------------- | ------------------------------------------------------------------ | ------------------------------------ |
| `$authorizationModelId` | `string`                                                           | The authorization model ID to update |
| `$assertions`           | [`AssertionsInterface`](Models/Collections-AssertionsInterface) | The assertions to write              |


<br />

#### Returns

[`FailureInterface`](Results-FailureInterface) &#124; [`SuccessInterface`](Results-SuccessInterface) — Success if written, or Failure with error details
