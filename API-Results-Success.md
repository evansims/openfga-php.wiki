
Concrete implementation of a successful result containing a value.

This class represents the successful outcome of an operation, storing the resulting value and providing type-safe access through the Result pattern's fluent interface.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [Constructor](#constructor)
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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Results/Success.php)


<p><br /></p>

## Implements

- [`ResultInterface`](API-Results-ResultInterface)
- [`SuccessInterface`](API-Results-SuccessInterface)


<p><br /></p>

## Related Classes

- [SuccessInterface](API-Results-SuccessInterface) (interface)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(mixed $value)
```

Creates a new successful result containing the provided value.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Results/Success.php#L29)


<br />

#### Parameters

| Name     | Type    | Description                                  |
| -------- | ------- | -------------------------------------------- |
| `$value` | `mixed` | The successful value to store in this result |


<br />

### err

```php
public function err(): never
```

Retrieves the error from a failed result.

This method should only be called on Failure results. Use failed() to check the result type before calling this method to avoid exceptions.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Results/Success.php#L41)


<br />

#### Returns

`never` — The error that caused the failure


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — Always throws since successes have no error
- `InvalidArgumentException` — If message translation parameters are invalid
- `ReflectionException` — If exception location capture fails


<br />

### failed

```php
public function failed(): bool
```

Determines if this result represents a failure.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Results/Success.php#L50)


<br />

#### Returns

`bool` — True if this is a Failure result, false if it's a Success


<br />

### failure

```php
public function failure(callable $fn): OpenFGA\Results\ResultInterface
```

Executes a callback when the result is a failure and continues the chain.

The callback receives the error as its parameter and is only executed for Failure results. This method always returns the original result unchanged.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Results/Success.php#L59)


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
public function recover(callable $fn): OpenFGA\Results\ResultInterface
```

Recovers from a failure by transforming it into a success or different failure.

The callback is only executed for Failure results and can return either a new Result or a plain value (which becomes a Success). Success results pass through unchanged.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Results/Success.php#L68)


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
public function rethrow(?Throwable $throwable = null): OpenFGA\Results\ResultInterface
```

Throws the contained error or continues the chain.

For Failure results, this throws either the provided throwable or the contained error. For Success results, this method has no effect and returns the result unchanged.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Results/Success.php#L77)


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Results/Success.php#L86)


<br />

#### Returns

`bool` — True if this is a Success result, false if it's a Failure


<br />

### success

```php
public function success(callable $fn): OpenFGA\Results\ResultInterface
```

Executes a callback when the result is a success and continues the chain.

The callback receives the success value (specific response interface) as its parameter and is only executed for Success results. This method always returns the original result unchanged.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Results/Success.php#L95)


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
public function then(callable $fn): OpenFGA\Results\ResultInterface
```

Transforms a successful result using a callback and continues the chain.

The callback is only executed for Success results and receives the specific response interface as its parameter. It can return either a new Result or a plain value (which becomes a Success). Failure results pass through unchanged.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Results/Success.php#L108)


<br />

#### Parameters

| Name  | Type                                        | Description                                        |
| ----- | ------------------------------------------- | -------------------------------------------------- |
| `$fn` | `callable(mixed): (mixed\|ResultInterface)` | Transformation function for the response interface |


<br />

#### Returns

[`ResultInterface`](API-Results-ResultInterface) — The transformed result or original failure


<br />

#### Throws

- `Throwable` — Any exception thrown by the transformation callback


<br />

### unwrap

```php
public function unwrap(?callable $fn = null): mixed
```

Extracts the value from the result or applies a transformation.

Without a callback, this returns the success value (specific response interface) or throws the failure error. With a callback, the function is called with either the response interface or failure error, and its return value is returned instead of throwing.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Results/Result.php#L22)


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Results/Success.php#L124)


<br />

#### Returns

`mixed` — The response interface (for example CheckResponseInterface, StoreInterface)


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — When called on a Failure result
