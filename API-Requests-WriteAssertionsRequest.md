
Request for writing test assertions to validate authorization model behavior.

This request stores test assertions that define expected authorization outcomes for specific scenarios. Assertions are used to validate that authorization models behave correctly and can be run as part of testing and validation workflows.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`getAssertions()`](#getassertions)
  - [`getModel()`](#getmodel)
  - [`getRequest()`](#getrequest)
  - [`getStore()`](#getstore)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Requests`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Requests/WriteAssertionsRequest.php)


<p><br /></p>

## Implements

- [`WriteAssertionsRequestInterface`](API-Requests-WriteAssertionsRequestInterface)
- [`RequestInterface`](API-Requests-RequestInterface)


<p><br /></p>

## Related Classes

- [WriteAssertionsResponse](API-Responses-WriteAssertionsResponse) (response)
- [WriteAssertionsRequestInterface](API-Requests-WriteAssertionsRequestInterface) (interface)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(AssertionsInterface $assertions, string $store, string $model)
```

Create a new assertions writing request.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/WriteAssertionsRequest.php#L43)


<br />

#### Parameters

| Name          | Type                                                                  | Description                                               |
| ------------- | --------------------------------------------------------------------- | --------------------------------------------------------- |
| `$assertions` | [`AssertionsInterface`](API-Models-Collections-AssertionsInterface) | The collection of assertions to write                     |
| `$store`      | `string`                                                              | The ID of the store to write assertions to                |
| `$model`      | `string`                                                              | The ID of the authorization model to write assertions for |


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If the store ID or model ID is empty, "." or ".."
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails


<br />

### getAssertions

```php
public function getAssertions(): OpenFGA\Models\Collections\AssertionsInterface
```

Get the test assertions to write to the authorization model.

Returns a collection of assertions that define test scenarios for the authorization model. Each assertion specifies a permission check and its expected outcome, creating a comprehensive test suite that verifies the model's behavior across various scenarios.

Assertions help ensure that:

- Permission checks return expected results
- Model changes don't introduce regressions
- Complex authorization logic works correctly
- Edge cases and special scenarios are properly handled
- Documentation of expected behavior is maintained

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/WriteAssertionsRequest.php#L65)


<br />

#### Returns

[`AssertionsInterface`](API-Models-Collections-AssertionsInterface) — Collection of test assertions to validate authorization model behavior


<br />

### getModel

```php
public function getModel(): string
```

Get the authorization model ID to associate assertions with.

Specifies which version of the authorization model these assertions should be tied to. Assertions are version-specific, allowing you to maintain different test suites for different model versions and ensure that tests remain relevant as your authorization schema evolves.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/WriteAssertionsRequest.php#L74)


<br />

#### Returns

`string` — The authorization model ID that these assertions will test


<br />

### getRequest

```php
public function getRequest(Psr\Http\Message\StreamFactoryInterface $streamFactory): OpenFGA\Network\RequestContext
```

Build a request context for HTTP execution.

Transforms the request object into a standardized HTTP request context that can be executed by the OpenFGA HTTP client. This method handles all aspects of request preparation including parameter serialization, URL construction, header configuration, and body stream creation.

The method validates that all required parameters are present and properly formatted, serializes complex objects to JSON, constructs the appropriate API endpoint URL, and creates the necessary HTTP message body streams.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/WriteAssertionsRequest.php#L85)


<br />

#### Parameters

| Name             | Type                                      | Description                                                                 |
| ---------------- | ----------------------------------------- | --------------------------------------------------------------------------- |
| `$streamFactory` | `Psr\Http\Message\StreamFactoryInterface` | PSR-7 stream factory for creating request body streams from serialized data |


<br />

#### Returns

[`RequestContext`](API-Network-RequestContext) — The prepared request context containing HTTP method, URL, headers, and body ready for execution


<br />

#### Throws

- `JsonException` — If request serialization fails
- `InvalidArgumentException` — If request parameters are invalid
- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If request validation fails or required parameters are missing


<br />

### getStore

```php
public function getStore(): string
```

Get the store ID where assertions will be written.

Identifies the OpenFGA store that contains the authorization model and where the test assertions will be stored. Assertions are stored alongside the model they test, providing a complete testing framework within each store.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Requests/WriteAssertionsRequest.php#L104)


<br />

#### Returns

`string` — The store ID where the test assertions will be written
