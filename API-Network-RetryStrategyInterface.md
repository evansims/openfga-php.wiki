
Interface for implementing retry strategies. This interface defines the contract for different retry strategies that can be used when operations fail. Implementations can provide various retry algorithms such as exponential backoff, linear retry, or custom strategies based on specific requirements.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Methods](#methods)

- [`execute()`](#execute)
  - [`getRetryDelay()`](#getretrydelay)
  - [`isRetryable()`](#isretryable)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Network`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Network/RetryStrategyInterface.php)


<p><br /></p>

## Methods

### execute

```php
public function execute(callable $operation, array<string, mixed> $config = []): T

```

Execute an operation with retry logic. Executes the given operation and retries it according to the strategy&#039;s implementation if it fails. The strategy determines when to retry, how long to wait between retries, and when to give up. The SDK calls this only for a request that is safe to repeat, and passes two config keys: `request`, the PSR-7 request with its credentials redacted, and `max_retries`, the number of retries left of the request&#039;s `httpMaxRetries` budget, which response retries share. A strategy must call the operation at most `max_retries` + 1 times, so a request is never sent more often than `httpMaxRetries` allows.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Network/RetryStrategyInterface.php#L45)


<br />

#### Parameters

| Name         | Type                             | Description |
| ------------ | -------------------------------- | ----------- |
| `$operation` | `callable`                       |             |
| `$config`    | `array`&lt;`string`, `mixed`&gt; |             |


<br />

#### Returns

`T` — The result of the successful operation


<br />

### getRetryDelay

```php
public function getRetryDelay(int $attempt, array<string, mixed> $config = []): int

```

Get the delay before the next retry attempt.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Network/RetryStrategyInterface.php#L54)


<br />

#### Parameters

| Name       | Type                             | Description                          |
| ---------- | -------------------------------- | ------------------------------------ |
| `$attempt` | `int`                            | The current attempt number (1-based) |
| `$config`  | `array`&lt;`string`, `mixed`&gt; |                                      |


<br />

#### Returns

`int` — The delay in milliseconds


<br />

### isRetryable

```php
public function isRetryable(Throwable $exception): bool

```

Determine if an exception is retryable.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Network/RetryStrategyInterface.php#L62)


<br />

#### Parameters

| Name         | Type        | Description            |
| ------------ | ----------- | ---------------------- |
| `$exception` | `Throwable` | The exception to check |


<br />

#### Returns

`bool` — True if the operation should be retried, false otherwise
