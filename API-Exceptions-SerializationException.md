
Serialization-related exception for the OpenFGA SDK.

Thrown when data serialization, deserialization, or validation errors occur while processing API requests and responses. This includes JSON parsing failures, schema validation errors, and data type conversion issues. Provides detailed context about the serialization failure.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`context()`](#context)
  - [`getCode()`](#getcode)
  - [`getFile()`](#getfile)
  - [`getLine()`](#getline)
  - [`getMessage()`](#getmessage)
  - [`getPrevious()`](#getprevious)
  - [`getTrace()`](#gettrace)
  - [`getTraceAsString()`](#gettraceasstring)
  - [`kind()`](#kind)
  - [`previous()`](#previous)
  - [`request()`](#request)
  - [`response()`](#response)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Exceptions`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Exceptions/SerializationException.php)


<p><br /></p>

## Implements

- `Stringable`
- `Throwable`
- [`ClientThrowable`](API-Exceptions-ClientThrowable)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(
    SerializationError $kind,
    RequestInterface|null $request = null,
    ResponseInterface|null $response = null,
    array<string, mixed> $context = [],
    Throwable|null $previous = null,
)
```

Create a new SerializationException instance.

Constructs a SerializationException with the specified error type and context. The exception message is automatically generated from the error type unless a custom message is provided in the context.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Exceptions/SerializationException.php#L40)


<br />

#### Parameters

| Name        | Type                                               | Description                                                  |
| ----------- | -------------------------------------------------- | ------------------------------------------------------------ |
| `$kind`     | [`SerializationError`](API-Exceptions-SerializationError)      | the type of serialization error that occurred                |
| `$request`  | `Psr\Http\Message\RequestInterface` &#124; `null`  | the HTTP request that triggered the exception, if applicable |
| `$response` | `Psr\Http\Message\ResponseInterface` &#124; `null` | the HTTP response received, if applicable                    |
| `$context`  | `array`&lt;`string`, `mixed`&gt;                   | additional context for the exception                         |
| `$previous` | `Throwable` &#124; `null`                          | the previous throwable used for exception chaining, if any   |


<br />

#### Throws

- `InvalidArgumentException` — If message translation parameters are invalid


<br />

### context

```php
public function context(): array<string, mixed>
```

Get additional context information about the exception.

Provides access to contextual data that was available when the exception occurred, such as parameter values, configuration details, API response data, or other relevant debugging information. This context is essential for understanding the circumstances that led to the error and can be used for logging, debugging, and error reporting.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Exceptions/ExceptionTrait.php#L32)


<br />

#### Returns

`array`&lt;`string`, `mixed`&gt; — Associative array of context data including parameter values, error details, and debugging information


<br />

### getCode

```php
public function getCode()
```


<br />

### getFile

```php
public function getFile(): string
```


<br />

#### Returns

`string`


<br />

### getLine

```php
public function getLine(): int
```


<br />

#### Returns

`int`


<br />

### getMessage

```php
public function getMessage(): string
```


<br />

#### Returns

`string`


<br />

### getPrevious

```php
public function getPrevious(): ?Throwable
```


<br />

#### Returns

`Throwable` &#124; `null`


<br />

### getTrace

```php
public function getTrace(): array
```


<br />

#### Returns

`array`


<br />

### getTraceAsString

```php
public function getTraceAsString(): string
```


<br />

#### Returns

`string`


<br />

### kind

```php
public function kind(): OpenFGA\Exceptions\ClientError|OpenFGA\Exceptions\AuthenticationError|OpenFGA\Exceptions\ConfigurationError|OpenFGA\Exceptions\NetworkError|OpenFGA\Exceptions\SerializationError
```

Get the specific error category for this exception.

Returns the error classification that indicates the general category of the problem (authentication, configuration, network, etc.), allowing for categorized error handling and reporting. This categorization helps applications implement appropriate retry logic, user messaging, and error recovery strategies based on the type of failure.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Exceptions/ExceptionTrait.php#L40)


<br />

#### Returns

[`AuthenticationError`](API-Exceptions-AuthenticationError) &#124; [`ClientError`](API-Exceptions-ClientError) &#124; [`ConfigurationError`](API-Exceptions-ConfigurationError) &#124; [`NetworkError`](API-Exceptions-NetworkError) &#124; [`SerializationError`](API-Exceptions-SerializationError) — The error category enum indicating the type of failure


<br />

### previous

```php
public function previous(): ?Throwable
```

Get the previous exception that caused this one.

Provides access to the exception chain for cases where this exception was triggered by another underlying exception. This maintains the full context of error propagation and is essential for root cause analysis when exceptions are wrapped or transformed during processing.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Exceptions/ExceptionTrait.php#L48)


<br />

#### Returns

`Throwable` &#124; `null` — The previous exception in the chain, or null if this is the root exception


<br />

### request

```php
public function request(): ?Psr\Http\Message\RequestInterface
```

Get the HTTP request associated with this exception.

Returns the PSR-7 HTTP request that was being processed when this exception occurred. This is particularly useful for debugging API call failures, allowing developers to inspect the request URL, headers, body, and method that led to the error condition.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Exceptions/ExceptionTrait.php#L56)


<br />

#### Returns

`Psr\Http\Message\RequestInterface` &#124; `null` — The PSR-7 HTTP request that triggered the exception, or null if not applicable


<br />

### response

```php
public function response(): ?Psr\Http\Message\ResponseInterface
```

Get the HTTP response associated with this exception.

Returns the PSR-7 HTTP response that was received when this exception occurred, providing access to status codes, headers, and response body for debugging. This is especially valuable for understanding API-level failures and can contain detailed error messages from the OpenFGA service.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Exceptions/ExceptionTrait.php#L64)


<br />

#### Returns

`Psr\Http\Message\ResponseInterface` &#124; `null` — The PSR-7 HTTP response received from the API, or null if no response was received
