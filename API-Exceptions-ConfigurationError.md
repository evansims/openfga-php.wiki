
Configuration error types for the OpenFGA SDK. Defines specific configuration-related failures that can occur when setting up or using the SDK, typically related to missing required PSR HTTP components or invalid configuration parameters. Each case provides a factory method to create the corresponding ConfigurationException. Configuration errors usually occur during SDK initialization when required dependencies are missing or improperly configured. These errors indicate that the SDK cannot operate properly due to missing PSR-7/PSR-17/PSR-18 components or invalid configuration settings.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Constants](#constants)
- [Cases](#cases)
- [Methods](#methods)

- [`exception()`](#exception)
  - [`getRequiredPsrInterface()`](#getrequiredpsrinterface)
  - [`isHttpComponentMissing()`](#ishttpcomponentmissing)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Exceptions`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Exceptions/ConfigurationError.php)


<p><br /></p>

## Implements

- `UnitEnum`
- `BackedEnum`


<p><br /></p>

## Constants

| Name                         | Value                           | Description |
| ---------------------------- | ------------------------------- | ----------- |
| `HttpClientMissing`          | `http_client_missing`           |             |
| `HttpRequestFactoryMissing`  | `http_request_factory_missing`  |             |
| `HttpResponseFactoryMissing` | `http_response_factory_missing` |             |
| `HttpStreamFactoryMissing`   | `http_stream_factory_missing`   |             |
| `InvalidLanguage`            | `invalid_language`              |             |
| `InvalidRetryCount`          | `invalid_retry_count`           |             |
| `InvalidUrl`                 | `invalid_url`                   |             |


<p><br /></p>

## Cases

| Name                         | Value                           | Description |
| ---------------------------- | ------------------------------- | ----------- |
| `HttpClientMissing`          | `http_client_missing`           |             |
| `HttpRequestFactoryMissing`  | `http_request_factory_missing`  |             |
| `HttpResponseFactoryMissing` | `http_response_factory_missing` |             |
| `HttpStreamFactoryMissing`   | `http_stream_factory_missing`   |             |
| `InvalidLanguage`            | `invalid_language`              |             |
| `InvalidRetryCount`          | `invalid_retry_count`           |             |
| `InvalidUrl`                 | `invalid_url`                   |             |


<p><br /></p>

## Methods

### exception

```php
public function exception(
    RequestInterface|null $request = NULL,
    ResponseInterface|null $response = NULL,
    array<string, mixed> $context = [],
    Throwable|null $prev = NULL,
): ConfigurationException

```

Create a new ConfigurationException for this error type. Factory method that creates a ConfigurationException instance with the current error type and provided context information. This provides a convenient way to generate typed exceptions with proper error categorization and rich debugging context for OpenFGA configuration failures. The exception will automatically capture the correct file and line location where this method was called (typically where `throw` occurs), ensuring debuggers show the actual throw location rather than this factory method.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Exceptions/ConfigurationError.php#L68)


<br />

#### Parameters

| Name        | Type                                                                   | Description                                                                             |
| ----------- | ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `$request`  | [`RequestInterface`](API-Requests-RequestInterface) &#124; `null`    | The PSR-7 HTTP request being processed when configuration error occurred, if applicable |
| `$response` | [`ResponseInterface`](API-Responses-ResponseInterface) &#124; `null` | The PSR-7 HTTP response received, if applicable                                         |
| `$context`  | `array`&lt;`string`, `mixed`&gt;                                       |                                                                                         |
| `$prev`     | `Throwable` &#124; `null`                                              | The previous throwable used for exception chaining, if any                              |


<br />

#### Returns

[`ConfigurationException`](API-Exceptions-ConfigurationException) — The newly created ConfigurationException instance with comprehensive error context


<br />

### getRequiredPsrInterface

```php
public function getRequiredPsrInterface(): string

```

Get the recommended PSR interface for this configuration error. Provides the specific PSR interface name that should be implemented to resolve this configuration error, useful for error messages and documentation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Exceptions/ConfigurationError.php#L88)


<br />

#### Returns

`string` — The PSR interface name


<br />

### isHttpComponentMissing

```php
public function isHttpComponentMissing(): bool

```

Check if this configuration error is related to missing PSR HTTP components. Useful for providing specific error handling and setup guidance when PSR HTTP dependencies are not properly configured.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Exceptions/ConfigurationError.php#L109)


<br />

#### Returns

`bool` — True if the error is related to missing HTTP components, false otherwise
