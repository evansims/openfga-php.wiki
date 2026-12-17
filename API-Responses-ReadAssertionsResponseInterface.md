
Interface for assertions reading response objects. This interface defines the contract for responses returned when reading assertions from an OpenFGA authorization model. Assertions are test cases that validate the behavior of an authorization model by specifying expected permission check results. Assertion reading is used for testing authorization models, validating model behavior, and ensuring that permission logic works as expected during development and deployment.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`getAssertions()`](#getassertions)
  - [`getModel()`](#getmodel)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Responses`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Responses/ReadAssertionsResponseInterface.php)


<p><br /></p>

## Implements

- [`ResponseInterface`](API-Responses-ResponseInterface)


<p><br /></p>

## Related Classes

- [ReadAssertionsResponse](API-Responses-ReadAssertionsResponse) (implementation)
- [ReadAssertionsRequestInterface](API-Requests-ReadAssertionsRequestInterface) (request)


<p><br /></p>

## Methods

### getAssertions

```php
public function getAssertions(): AssertionsInterface|null

```

Get the collection of assertions from the authorization model. Returns a type-safe collection containing the assertion objects associated with the authorization model. Each assertion defines a test case with expected permission check results for validating model behavior.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ReadAssertionsResponseInterface.php#L45)


<br />

#### Returns

[`AssertionsInterface`](API-Models-Collections-AssertionsInterface) &#124; `null` — The collection of assertions, or null if no assertions are defined


<br />

### getModel

```php
public function getModel(): string

```

Get the authorization model identifier for these assertions. Returns the unique identifier of the authorization model that contains these assertions. This ties the assertions to a specific model version for validation and testing purposes.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Responses/ReadAssertionsResponseInterface.php#L56)


<br />

#### Returns

`string` — The authorization model identifier
