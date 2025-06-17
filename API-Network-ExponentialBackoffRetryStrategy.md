
Exponential backoff retry strategy implementation. This strategy implements exponential backoff with jitter for retrying failed operations. It increases the delay between retries exponentially to reduce load on the server during failure scenarios, while adding random jitter to prevent thundering herd problems.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Network-ExponentialBackoffRetryStrategy.php)


<p><br /></p>

## Implements

- [`RetryStrategyInterface`](RetryStrategyInterface)


<p><br /></p>

## Methods


<br />

### execute

```php
public function execute(callable $operation, array $config = []): mixed

```

Execute an operation with retry logic. Executes the given operation and retries it according to the strategy&#039;s implementation if it fails. The strategy determines when to retry, how long to wait between retries, and when to give up.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Network-ExponentialBackoffRetryStrategy.php#L65)


<br />

#### Parameters

| Name         | Type       | Description |
| ------------ | ---------- | ----------- |
| `$operation` | `callable` |             |
| `$config`    | `array`    |             |


<br />

#### Returns

`mixed` — The result of the successful operation


<br />

### getRetryDelay

```php
public function getRetryDelay(int $attempt, array $config = []): int

```

Get the delay before the next retry attempt.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Network-ExponentialBackoffRetryStrategy.php#L98)


<br />

#### Parameters

| Name       | Type    | Description                          |
| ---------- | ------- | ------------------------------------ |
| `$attempt` | `int`   | The current attempt number (1-based) |
| `$config`  | `array` |                                      |


<br />

#### Returns

`int` — The delay in milliseconds


<br />

### isRetryable

```php
public function isRetryable(Throwable $exception): bool

```

Determine if an exception is retryable.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Network-ExponentialBackoffRetryStrategy.php#L125)


<br />

#### Parameters

| Name         | Type        | Description            |
| ------------ | ----------- | ---------------------- |
| `$exception` | `Throwable` | The exception to check |


<br />

#### Returns

`bool` — True if the operation should be retried, false otherwise
