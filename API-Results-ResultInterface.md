
Represents the result of an operation that can either succeed or fail.

The Result pattern provides a safe and composable way to handle operations that might fail without using exceptions for control flow. Results can be chained together using fluent methods, making error handling explicit and predictable.


<p><br /></p>

## Working with Result Types

Each Result contains either a success value (specific response interface) or a failure error (Throwable). The specific types are documented in each method's @return annotation.


<p><br /></p>

## Common Usage Patterns

### Simple Value Extraction

```php
$result = $client->check($store, $model, $tupleKey);
if ($result->succeeded()) {
    $response = $result->val(); // Returns CheckResponseInterface
    $allowed = $response->getAllowed();
}
```


<br />

### Fluent Error Handling

```php
$allowed = $client->check($store, $model, $tupleKey)
    ->success(fn($response) => logger()->info('Check succeeded'))
    ->failure(fn($error) => logger()->error('Check failed: ' . $error->getMessage()))
    ->then(fn($response) => $response->getAllowed())
    ->recover(fn($error) => false) // Default to not allowed on error
    ->unwrap();
```


<br />

### Safe Unwrapping with Default Values

```php
$store = $client->getStore($storeId)
    ->unwrap(fn($result) => $result instanceof GetStoreResponseInterface ? $result->getStore() : null);
```


<br />

### Transforming Results

```php
$storeNames = $client->listStores()
    ->then(fn($response) => array_map(
        fn($store) => $store->getName(),
        $response->getStores()->toArray()
    ))
    ->unwrap();
```

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Methods](#methods)
  - [`err()`](#err)
  - [`failed()`](#failed)
  - [`failure()`](#failure)
  - [`recover()`](#recover)
  - [`rethrow()`](#rethrow)
  - [`succeeded()`](#succeeded)
  - [`success()`](#success)
  - [`then()`](#then)
  - [`unwrap()`](#unwrap)
  - [`val()`](#val)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Results`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Results/ResultInterface.php)


<p><br /></p>

## Methods

### err

```php
public function err(): Throwable
```

Retrieves the error from a failed result.

This method should only be called on Failure results. Use failed() to check the result type before calling this method to avoid exceptions.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Results/ResultInterface.php#L71)


<br />

#### Returns

`Throwable` — The error that caused the failure


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — When called on a Success result


<br />

### failed

```php
public function failed(): bool
```

Determines if this result represents a failure.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Results/ResultInterface.php#L78)


<br />

#### Returns

`bool` — True if this is a Failure result, false if it's a Success


<br />

### failure

```php
public function failure(callable $fn): ResultInterface
```

Executes a callback when the result is a failure and continues the chain.

The callback receives the error as its parameter and is only executed for Failure results. This method always returns the original result unchanged.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Results/ResultInterface.php#L89)


<br />

#### Parameters

| Name  | Type                        | Description                                   |
| ----- | --------------------------- | --------------------------------------------- |
| `$fn` | `callable(Throwable): void` | Callback to execute with the error on failure |


<br />

#### Returns

[`ResultInterface`](API-Results-ResultInterface) — The original result for method chaining


<br />

### recover

```php
public function recover(callable $fn): ResultInterface
```

Recovers from a failure by transforming it into a success or different failure.

The callback is only executed for Failure results and can return either a new Result or a plain value (which becomes a Success). Success results pass through unchanged.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Results/ResultInterface.php#L100)


<br />

#### Parameters

| Name  | Type                                            | Description                                 |
| ----- | ----------------------------------------------- | ------------------------------------------- |
| `$fn` | `callable(Throwable): (mixed\|ResultInterface)` | Recovery function that transforms the error |


<br />

#### Returns

[`ResultInterface`](API-Results-ResultInterface) — The recovered result or original success


<br />

### rethrow

```php
public function rethrow(Throwable|null $throwable = null): ResultInterface
```

Throws the contained error or continues the chain.

For Failure results, this throws either the provided throwable or the contained error. For Success results, this method has no effect and returns the result unchanged.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Results/ResultInterface.php#L114)


<br />

#### Parameters

| Name         | Type                      | Description                                                |
| ------------ | ------------------------- | ---------------------------------------------------------- |
| `$throwable` | `Throwable` &#124; `null` | Optional throwable to throw instead of the contained error |


<br />

#### Returns

[`ResultInterface`](API-Results-ResultInterface) — The original result for method chaining


<br />

#### Throws

- `Throwable` — The contained error or provided throwable for Failure results


<br />

### succeeded

```php
public function succeeded(): bool
```

Determines if this result represents a success.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Results/ResultInterface.php#L121)


<br />

#### Returns

`bool` — True if this is a Success result, false if it's a Failure


<br />

### success

```php
public function success(callable $fn): ResultInterface
```

Executes a callback when the result is a success and continues the chain.

The callback receives the success value (specific response interface) as its parameter and is only executed for Success results. This method always returns the original result unchanged.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Results/ResultInterface.php#L132)


<br />

#### Parameters

| Name  | Type                    | Description                                                |
| ----- | ----------------------- | ---------------------------------------------------------- |
| `$fn` | `callable(mixed): void` | Callback to execute with the response interface on success |


<br />

#### Returns

[`ResultInterface`](API-Results-ResultInterface) — The original result for method chaining


<br />

### then

```php
public function then(callable $fn): ResultInterface
```

Transforms a successful result using a callback and continues the chain.

The callback is only executed for Success results and receives the specific response interface as its parameter. It can return either a new Result or a plain value (which becomes a Success). Failure results pass through unchanged.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Results/ResultInterface.php#L144)


<br />

#### Parameters

| Name  | Type                                        | Description                                        |
| ----- | ------------------------------------------- | -------------------------------------------------- |
| `$fn` | `callable(mixed): (mixed\|ResultInterface)` | Transformation function for the response interface |


<br />

#### Returns

[`ResultInterface`](API-Results-ResultInterface) — The transformed result or original failure


<br />

### unwrap

```php
public function unwrap(?callable $fn = null): mixed
```

Extracts the value from the result or applies a transformation.

Without a callback, this returns the success value (specific response interface) or throws the failure error. With a callback, the function is called with either the response interface or failure error, and its return value is returned instead of throwing.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Results/ResultInterface.php#L159)


<br />

#### Parameters

| Name  | Type                                              | Description                                     |
| ----- | ------------------------------------------------- | ----------------------------------------------- |
| `$fn` | `callable(mixed\|Throwable): mixed` &#124; `null` | Optional transformation function for the result |


<br />

#### Returns

`mixed` — The response interface, callback result, or throws the error


<br />

#### Throws

- `Throwable` — When called on a Failure result without a callback


<br />

### val

```php
public function val(): mixed
```

Retrieves the value from a successful result.

This method should only be called on Success results. Use succeeded() to check the result type before calling this method to avoid exceptions. Returns the specific response interface documented in the calling method's @return annotation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Results/ResultInterface.php#L172)


<br />

#### Returns

`mixed` — The response interface (for example CheckResponseInterface, StoreInterface)


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — When called on a Failure result
